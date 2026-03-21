# Content Layer

The content layer (`internal/content/`) handles everything related to data: hashing rows, diffing hash maps, generating migration packs, applying packs, and ignoring columns.

---

## Row Hashing

### HashTable

```go
func HashTable(
    ctx context.Context,
    db *sql.DB,
    driver string,
    tbl schema.Table,
    ignoreFn func(table, col string) bool,
    batchSize int,
) (map[string]string, error)
```

Returns a map of `compositePKKey → sha256Hash` for every row in the table.

**Hash computation:**

```
row = { id: 42, name: "Alice", email: "alice@example.com", updated_at: "2024-01-01" }
ignored columns = { updated_at }

hash input = "42" + "|" + "Alice" + "|" + "alice@example.com"
hash = sha256(hash_input)
```

NULL values are represented as the string `"NULL"` for deterministic hashing.

**Composite PKs:**

```
table: order_items  PK: (order_id, product_id)
key = "1001|42"
```

### Keyset Pagination

When `batchSize > 0` (default: 10,000), rows are streamed in pages to bound memory usage.

**Single PK:**
```sql
-- Page 1
SELECT * FROM orders ORDER BY id LIMIT 10000

-- Page 2
SELECT * FROM orders WHERE id > 9999 ORDER BY id LIMIT 10000

-- Page N...
```

**Composite PK:**
```sql
-- Page 2 (cursor at order_id=100, line_num=5)
SELECT * FROM order_items
WHERE (order_id > 100) OR (order_id = 100 AND line_num > 5)
ORDER BY order_id, line_num
LIMIT 10000
```

**Memory profile:**
- Peak memory = O(batchSize), not O(table size)
- GC hint (`runtime.GC()`) between pages for large tables
- Progress bar shown for tables with > 10,000 rows

**Driver-specific pagination:**

| Driver | Syntax |
|--------|--------|
| MySQL, PostgreSQL, SQLite | `LIMIT n` |
| MSSQL | `ORDER BY pk OFFSET 0 ROWS FETCH NEXT n ROWS ONLY` |
| Oracle | `FETCH NEXT n ROWS ONLY` |

---

## Data Diffing

### BuildDataDiff

```go
func BuildDataDiff(
    prodSchema, devSchema *schema.Schema,
    prodHashes, devHashes map[string]map[string]string,
) (*DataDiff, *Conflicts)
```

For each table, compares hash maps:

```
prodHashes["users"] = { "1": "aaa", "2": "bbb", "3": "ccc" }
devHashes["users"]  = { "1": "aaa", "2": "xxx", "4": "ddd" }

Result:
  Added   = ["4"]          (in dev, not prod)
  Removed = ["3"]          (in prod, not dev)
  Updated = ["2"]          (same key, different hash → conflict)
```

`Updated` rows become `Conflicts` — rows that exist in both databases but have different content. They require explicit resolution before a migration pack can be generated.

---

## Migration Pack Generation

### GeneratePack

```go
func GeneratePack(
    ctx context.Context,
    prodDriver string,
    devDB *sql.DB,
    devDatabase string,
    prodSchema, devSchema *schema.Schema,
    schemaDiff *schema.DiffResult,
    diff *DataDiff,
    ignoreFn func(table, col string) bool,
    outDir string,
) error
```

Generates `migration_pack.sql` — a complete, executable SQL file that will bring production in sync with dev.

**Pack structure:**

```sql
-- DeepDiff DB Migration Pack
-- Generated: 2024-01-15T10:30:00Z

-- Disable foreign key checks
SET FOREIGN_KEY_CHECKS = 0;  -- MySQL
-- (MSSQL: ALTER TABLE orders NOCHECK CONSTRAINT ALL)

-- Table: users
DELETE FROM `users` WHERE `id` IN (3, 7, 12);

INSERT INTO `users` (`id`, `name`, `email`) VALUES
  (4, 'Bob', 'bob@example.com'),
  (8, 'Carol', 'carol@example.com');

-- Re-enable foreign key checks
SET FOREIGN_KEY_CHECKS = 1;
```

**For conflict-resolved rows:**
- `ours` → row omitted from pack (keep prod value)
- `theirs` → row included as INSERT (overwrite with dev value)
- `manual` → pack generation fails if any unresolved conflicts remain

**Batching:** INSERT statements are batched at 1000 rows each to avoid oversized statements.

**Checkpoint:** State is saved after each table is processed, enabling resume.

---

## Pack Application

### ApplyPack

```go
func ApplyPack(ctx context.Context, db *sql.DB, packPath string, dryRun bool) error
```

Executes a migration pack against the target database.

**Dry run mode:**
```
For each statement in pack:
  db.PrepareContext(ctx, statement)  -- validates SQL syntax
  (never executed)
```

**Live mode:**
```
BEGIN TRANSACTION
  For each statement in pack:
    db.ExecContext(ctx, statement)
    checkpoint.Update(executedCount++)
    if err: ROLLBACK + return error
COMMIT
```

**Checkpoint:** Every 100 statements, progress is saved to the checkpoint file. On resume, already-executed statements are skipped.

**Rollback guarantee:** The `ROLLBACK` is deferred — if the process crashes after COMMIT starts but before it finishes, the database transaction semantics ensure atomicity.

---

## Column Ignoring

### IgnoreMatcher

```go
func IgnoreMatcher(patterns []string) func(table, col string) bool
```

Returns a predicate that returns `true` for any `(table, column)` pair that should be excluded from hashing.

**Pattern formats:**

| Pattern | Matches |
|---------|---------|
| `updated_at` | Column named `updated_at` in any table |
| `users.updated_at` | Column `updated_at` in table `users` only |
| `*.created_at` | Column `created_at` in all tables (glob) |
| `audit_*.*` | Any column in tables starting with `audit_` |

Matching is case-insensitive. Standard `filepath.Match` glob rules apply.

---

## Reports

`WriteReports` produces three files:

**`content_diff.json`:**
```json
{
  "tables": [
    {
      "table": "users",
      "added": ["4", "8"],
      "removed": ["3"],
      "updated": ["2"]
    }
  ]
}
```

**`conflicts.json`:**
```json
{
  "conflicts": [
    {
      "table": "users",
      "key": "2",
      "prod_hash": "bbb...",
      "dev_hash": "xxx..."
    }
  ]
}
```

**`summary.txt`:**
```
DeepDiff DB Summary
===================
Tables scanned:   12
Schema status:    in sync

Data Changes:
  users:    +2 added, -1 removed, 1 conflict
  products: +5 added

Conflicts requiring resolution: 1
Migration pack: ./diff-output/migration_pack.sql
```
