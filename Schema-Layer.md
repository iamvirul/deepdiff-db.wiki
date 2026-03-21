# Schema Layer

The schema layer (`internal/schema/`) handles everything related to database structure: introspecting live schemas, diffing two schemas, generating migration SQL, and validating primary keys.

---

## Core Types

```go
type Column struct {
    Name         string
    DataType     string
    IsNullable   bool
    DefaultValue *string
}

type Index struct {
    Name     string
    Columns  []string
    IsUnique bool
}

type ForeignKey struct {
    Name               string
    ReferencedTable    string
    Columns            []string
    ReferencedColumns  []string
    OnDelete           string  // CASCADE, SET NULL, RESTRICT, etc.
    OnUpdate           string
}

type Table struct {
    Name        string
    Columns     map[string]Column
    PrimaryKey  []string
    Indexes     map[string]Index
    ForeignKeys map[string]ForeignKey
}

type Schema struct {
    Tables map[string]Table
}
```

---

## LoadSchema

```go
func LoadSchema(ctx context.Context, db *sql.DB, driver, database string, ignoreTables []string) (*Schema, error)
```

Introspects a live database and returns a normalized `*Schema`. The implementation is driver-specific:

| Driver | Source |
|--------|--------|
| MySQL | `information_schema.COLUMNS`, `information_schema.TABLE_CONSTRAINTS`, `information_schema.KEY_COLUMN_USAGE`, `information_schema.STATISTICS` |
| PostgreSQL | `information_schema.columns`, `information_schema.table_constraints`, `information_schema.referential_constraints` |
| SQLite | `PRAGMA table_info(name)`, `PRAGMA foreign_key_list(name)`, `PRAGMA index_list(name)` |
| MSSQL | `information_schema.COLUMNS`, `information_schema.TABLE_CONSTRAINTS` |
| Oracle | `ALL_TABLES`, `ALL_TAB_COLUMNS`, `ALL_CONSTRAINTS`, `ALL_CONS_COLUMNS` |

All drivers produce the same normalized `Schema` struct — the rest of the application is driver-agnostic after this point.

---

## DiffSchemas

```go
func DiffSchemas(prod, dev *Schema) *DiffResult
```

Compares two schemas and returns a structured diff:

```go
type DiffResult struct {
    MissingTables []string          // In prod, not in dev
    AddedTables   []string          // In dev, not in prod
    TableDiffs    map[string]TableDiff
}

type TableDiff struct {
    Table         string
    AddedColumns  []Column
    RemovedColumns []Column
    ModifiedColumns []ColumnDiff
    AddedIndexes  []Index
    RemovedIndexes []Index
    AddedForeignKeys []ForeignKey
    RemovedForeignKeys []ForeignKey
}
```

**What it detects:**

- Tables present in prod but missing from dev (may need DROP)
- Tables in dev but missing from prod (need CREATE)
- Per-table column additions, removals, type changes, nullable changes, default value changes
- Index additions and removals
- Foreign key additions and removals

---

## GenerateMigration

```go
func GenerateMigration(diff *DiffResult, driver string, opts MigrationOptions) string
```

Converts a `DiffResult` into an executable SQL migration script.

```go
type MigrationOptions struct {
    AllowDropColumn      bool
    AllowDropTable       bool
    AllowDropIndex       bool
    AllowDropForeignKey  bool
    AllowModifyPrimaryKey bool
    ConfirmDestructive   bool
}
```

**Operation order** (respects FK constraints):

```
1. DROP FOREIGN KEYS     (must drop before dropping referenced tables/indexes)
2. DROP INDEXES          (must drop before dropping columns)
3. DROP COLUMNS          (gated by AllowDropColumn)
4. DROP TABLES           (gated by AllowDropTable; topologically ordered)
5. CREATE TABLES         (topologically ordered — referenced tables first)
6. ADD COLUMNS
7. MODIFY COLUMNS        (type changes, nullable, defaults)
8. ADD INDEXES
9. ADD FOREIGN KEYS      (added last — referenced tables must exist)
```

**Safety defaults:**

- DROP operations are **commented out** unless the corresponding `allow_*` flag is `true`
- If `confirm_destructive: true`, a `-- WARNING: destructive operation` comment is prepended

**Driver-specific SQL:**

| Operation | MySQL | PostgreSQL | SQLite | MSSQL |
|-----------|-------|-----------|--------|-------|
| Modify column | `MODIFY COLUMN` | `ALTER COLUMN ... TYPE` | Recreate table | `ALTER COLUMN` |
| Add FK | `ADD CONSTRAINT ... FOREIGN KEY` | Same | Not supported | Same |
| Identifier quoting | `` `name` `` | `"name"` | `"name"` | `[name]` |

---

## Ordering (FK-Safe Topological Sort)

`ordering.go` implements topological sort on the foreign key dependency graph to ensure:

1. When **creating** tables, referenced tables are created first
2. When **dropping** tables, dependent tables (those with FKs pointing in) are dropped first

```
Example FK graph:
  orders → customers
  orders → products
  order_items → orders
  order_items → products

CREATE order: customers, products, orders, order_items
DROP order:   order_items, orders, customers, products
```

If circular FK references are detected, the sort falls back to alphabetical ordering and logs a warning.

---

## CheckPrimaryKeys

```go
func CheckPrimaryKeys(ctx context.Context, db *sql.DB, driver, database string, ignoreTables []string) ([]string, error)
```

Queries all tables and returns the names of any tables that lack a primary key.

DeepDiff DB requires primary keys on all tables because:
- Keyset pagination needs a stable, unique cursor
- Row identity (for diff and pack generation) is defined by primary key
- Without a PK, "updated" rows cannot be identified

Tables can be excluded from this check via the `ignore.tables` config.

---

## WriteReports

Writes two files to the output directory:

**`schema_diff.json`** — Machine-readable:
```json
{
  "missing_tables": ["old_table"],
  "added_tables": ["new_feature_table"],
  "table_diffs": {
    "users": {
      "added_columns": [{ "name": "phone", "data_type": "varchar(20)" }],
      "modified_columns": [{ "name": "email", "old_type": "varchar(100)", "new_type": "varchar(255)" }]
    }
  }
}
```

**`schema_diff.txt`** — Human-readable:
```
Schema Diff Summary
===================
Missing tables (1): old_table
Added tables (1):   new_feature_table

Table: users
  Added columns:
    + phone  varchar(20)  nullable
  Modified columns:
    ~ email  varchar(100) → varchar(255)
```
