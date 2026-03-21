# Data Flow

## End-to-End Workflow

This page traces the complete path of a `deepdiff-db diff` + `gen-pack` + `apply` run from CLI invocation to production database update.

---

## Step-by-Step Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│  1. CLI Invocation                                                  │
│     deepdiff-db diff --config deepdiffdb.yaml --html               │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│  2. Load & Validate Config                                          │
│     pkg/config.Load(path)                                           │
│     • Parse YAML                                                    │
│     • Apply defaults (output dir, batch size, etc.)                 │
│     • Validate required fields                                      │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│  3. Initialize Context                                              │
│     • Logger  (structured, JSON/text, optional file output)         │
│     • Progress Manager  (bars + spinners)                           │
│     • Checkpoint Manager  (for resume support)                      │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│  4. Open Database Connections                                       │
│     drivers.Open(ctx, prodCfg)  →  *sql.DB (prod)                  │
│     drivers.Open(ctx, devCfg)   →  *sql.DB (dev)                   │
│     • Build driver-specific DSN                                     │
│     • Retry with exponential backoff (up to 3 attempts)             │
│     • Configure pool: maxOpen=10, maxIdle=5, maxLifetime=5min       │
│     • Ping to verify connectivity                                   │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│  5. Validate Primary Keys                                           │
│     schema.CheckPrimaryKeys(ctx, db, driver, database, ignore)      │
│     • Queries all tables in the database                            │
│     • Errors on any table without a primary key                     │
│     • Required for stable keyset pagination                         │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│  6. Load Schemas                                                    │
│     schema.LoadSchema(ctx, db, driver, database, ignoreTables)      │
│     Runs for both prod and dev databases in parallel                │
│                                                                     │
│     MySQL:      SELECT from information_schema.*                    │
│     PostgreSQL: SELECT from information_schema.*                    │
│     SQLite:     PRAGMA table_info(), foreign_key_list()             │
│     MSSQL:      SELECT from information_schema.*                    │
│     Oracle:     SELECT from ALL_TABLES, ALL_TAB_COLUMNS             │
│                                                                     │
│     Returns: Schema{ Tables{ columns, PKs, indexes, FKs } }         │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│  7. Compare Schemas                                                 │
│     schema.DiffSchemas(prodSchema, devSchema)                       │
│     • Missing tables (in prod, not in dev)                          │
│     • Added tables (in dev, not in prod)                            │
│     • Per-table: added/removed columns, type mismatches             │
│     • Index differences                                             │
│     • Foreign key differences                                       │
│     Output: schema_diff.json, schema_diff.txt                       │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│  8. Hash Production Tables                                          │
│     hashTablesParallel(ctx, prodDB, ...)                            │
│     For each table (bounded concurrency via semaphore):             │
│       content.HashTable(ctx, db, driver, table, ignoreFn, batchSz) │
│                                                                     │
│       Keyset pagination (batchSize > 0):                           │
│         Page 1: SELECT ... ORDER BY pk LIMIT N                      │
│         Page 2: SELECT ... WHERE pk > lastVal ORDER BY pk LIMIT N   │
│         ...until no rows returned                                   │
│                                                                     │
│       Full load (batchSize = 0):                                    │
│         SELECT ... ORDER BY pk  (single query)                      │
│                                                                     │
│       Per row: hash = SHA-256(col1|col2|...|colN)                   │
│       Returns: map[pkKey]hash                                       │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│  9. Hash Development Tables                                         │
│     Same as step 8, against dev database                            │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│  10. Build Data Diff                                                │
│      content.BuildDataDiff(prodSchema, devSchema, prodH, devH)      │
│      Per table:                                                     │
│        Added   = keys in devHashes   not in prodHashes              │
│        Removed = keys in prodHashes  not in devHashes               │
│        Updated = keys in both with   different hashes               │
│        Conflicts = Updated rows (same key, different content)       │
│      Output: content_diff.json, conflicts.json, summary.txt         │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│  11. (Optional) Generate HTML Report                                │
│      html.GenerateReport(reportData)                                │
│      Output: report.html                                            │
│      Tabs: Schema Diff │ Data Diff │ Conflicts │ Migration SQL       │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
               ┌───────────────┴────────────────┐
               │  gen-pack command continues     │
               ▼                                │
┌──────────────────────────────┐               │
│  12. Apply Conflict Resolution│               │
│  resolve.Conflicts(c, cfg)   │               │
│  • ours   → keep prod value  │               │
│  • theirs → use dev value    │               │
│  • manual → flag for review  │               │
└──────────────┬───────────────┘               │
               │                               │
┌──────────────▼──────────────────────────────────────────────────────┐
│  13. Generate Migration Pack                                        │
│      content.GeneratePack(ctx, ...)                                 │
│      For each table with changes:                                   │
│        • Disable FK checks (driver-specific)                        │
│        • DELETE removed rows                                        │
│        • Fetch added/updated rows from dev database                 │
│        • INSERT in batches of 1000                                  │
│        • Re-enable FK checks                                        │
│      Output: migration_pack.sql                                     │
│      Checkpoint after each table                                    │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
               ┌───────────────┴────────────────┐
               │  apply command continues        │
               ▼                                │
┌──────────────────────────────┐               │
│  14. Apply Pack              │               │
│  content.ApplyPack(ctx, ...) │               │
│  --dry-run: PrepareContext   │               │
│    validates syntax only     │               │
│  live: BEGIN TRANSACTION     │               │
│    Execute each statement    │               │
│    Checkpoint every 100      │               │
│    COMMIT on success         │               │
│    ROLLBACK on any error     │               │
└──────────────────────────────┘               │
                                               │
┌──────────────────────────────────────────────┘
│  15. Cleanup & Summary
│      • Delete checkpoint (on success)
│      • Print summary: tables scanned, rows added/removed/updated
│      • Print output directory path
└─────────────────────────────────────────────────────────────────────
```

---

## Output Files

After a full `diff` + `gen-pack` run, the output directory (`./diff-output` by default) contains:

| File | Format | Description |
|------|--------|-------------|
| `schema_diff.json` | JSON | Machine-readable schema differences |
| `schema_diff.txt` | Text | Human-readable schema diff summary |
| `content_diff.json` | JSON | Added/removed/updated row counts per table |
| `conflicts.json` | JSON | All conflicting rows (same key, different hash) |
| `summary.txt` | Text | Aggregate statistics |
| `migration_pack.sql` | SQL | Executable migration — DELETE + INSERT statements |
| `report.html` | HTML | Interactive report (only with `--html` flag) |
| `.deepdiffdb_checkpoint.json` | JSON | Resume state (deleted on success) |

---

## Parallel Table Hashing

Tables are hashed in parallel using a bounded goroutine pool:

```
Tables: [orders, products, users, config, categories]
MaxParallel: 3

Time →
  orders    ████████████
  products  ████████
  users            ████████████
  config           ████
  categories           ████████
```

- Controlled by `performance.max_parallel_tables` in config
- Semaphore prevents unbounded goroutine creation
- Each table gets its own progress bar
- Errors in any table cancel remaining work (via `errgroup`)

---

## Resume Flow

If a `gen-pack` or `apply` is interrupted:

```
1. Checkpoint file exists at .deepdiffdb_checkpoint.json
2. Run same command with --resume flag
3. CheckpointManager.Load() reads state
4. Config hash validated (must match current config)
5. Already-completed tables skipped
6. Processing resumes from last incomplete table / statement
```

See [Checkpoint & Resume](Checkpoint-and-Resume) for details.
