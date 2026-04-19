# CLI Reference

## Global Flags

These flags apply to all commands:

| Flag | Default | Description |
|------|---------|-------------|
| `--config` | `deepdiffdb.yaml` | Path to config file |
| `--verbose` | `false` | Enable verbose output (sets log level to debug) |
| `--log-level` | `info` | Log level: `debug`, `info`, `warn`, `error` |
| `--log-format` | `text` | Log format: `text` or `json` |
| `--log-file` | — | Write logs to this file in addition to stdout |

---

## Commands

### `check`

Validates configuration, tests database connectivity, and verifies all tables have primary keys.

```bash
deepdiff-db check --config deepdiffdb.yaml
```

**What it does:**
1. Loads and validates the config file
2. Opens connections to both prod and dev databases
3. Runs `CheckPrimaryKeys` on both databases
4. Prints a summary of connectivity and PK status

**Example output:**
```
✓ Config loaded: deepdiffdb.yaml
✓ Connected to prod: mysql://prod-db.example.com:3306/myapp
✓ Connected to dev:  mysql://localhost:3306/myapp
✓ Primary keys: all 12 tables have primary keys
```

---

### `schema-diff`

Compares the schema (structure) of prod and dev databases without touching row data.

```bash
deepdiff-db schema-diff --config deepdiffdb.yaml
```

| Flag | Default | Description |
|------|---------|-------------|
| `--output-dir` | — | Override `output.dir` from config at runtime. Useful for pre-commit hooks and CI runners that redirect output to a temp directory without editing the config file. |
| `--quiet` | `false` | Suppress progress bars, metrics summary, and informational stdout output. Automatically raises the effective log level from `info` → `warn` so the tool is fully silent on success. Explicit `--log-level debug` overrides this. |

**CI / pre-commit usage:**
```bash
# Fully silent on success — non-zero exit on drift
deepdiffdb schema-diff --config deepdiffdb.yaml --quiet

# Write output to a temp dir, then clean up (pre-commit hooks)
deepdiffdb schema-diff --config deepdiffdb.yaml \
  --output-dir /tmp/deepdiff-$$ \
  --quiet
```

**Output files:**
- `{output_dir}/schema_diff.json`
- `{output_dir}/schema_diff.txt`

**Example output:**
```
Schema Diff
===========
Tables in prod not in dev:  old_audit_log
Tables in dev not in prod:  feature_flags

Modified tables (2):
  users
    + column: phone varchar(20) nullable
    ~ column: email varchar(100) → varchar(255)
  products
    + index: idx_products_category (category_id)
```

---

### `schema-migrate`

Generates an executable SQL migration script to bring production schema in sync with dev.

```bash
deepdiff-db schema-migrate --config deepdiffdb.yaml
deepdiff-db schema-migrate --config deepdiffdb.yaml --dry-run
```

| Flag | Description |
|------|-------------|
| `--dry-run` | Print migration SQL to stdout without writing to file |

**Output files:**
- `{output_dir}/schema_migration.sql`

**Example output:**
```sql
-- DeepDiff DB Schema Migration
-- Generated: 2024-01-15T10:30:00Z

ALTER TABLE `users` ADD COLUMN `phone` varchar(20) NULL;
ALTER TABLE `users` MODIFY COLUMN `email` varchar(255) NOT NULL;
ALTER TABLE `products` ADD INDEX `idx_products_category` (`category_id`);

-- DROP TABLE `old_audit_log`;  ← commented out (AllowDropTable = false)
```

---

### `diff`

Runs a full comparison: schema diff + row-level hash comparison across all tables.

```bash
deepdiff-db diff --config deepdiffdb.yaml
deepdiff-db diff --config deepdiffdb.yaml --html --batch-size 5000 --parallel 4
```

| Flag | Default | Description |
|------|---------|-------------|
| `--html` | `false` | Generate interactive HTML report |
| `--batch-size` | `10000` | Rows per page in keyset pagination (0 = load all) |
| `--parallel` | `1` | Max tables to hash concurrently |

**Output files:**
- `{output_dir}/schema_diff.json` + `.txt`
- `{output_dir}/content_diff.json`
- `{output_dir}/conflicts.json`
- `{output_dir}/summary.txt`
- `{output_dir}/report.html` (if `--html`)

**Example output:**
```
Hashing prod tables...
  ✓ users         (12,450 rows)   2.1s
  ✓ orders        (89,231 rows)  14.3s
  ✓ products      (1,204 rows)    0.4s

Hashing dev tables...
  ✓ users         (12,452 rows)   2.0s
  ✓ orders        (89,231 rows)  14.1s
  ✓ products      (1,209 rows)    0.4s

Results:
  users:    +2 added, 0 removed, 1 conflict
  orders:   0 added, 0 removed
  products: +5 added, 0 removed

Conflicts: 1  (run resolve-conflicts to review)
Report: ./diff-output/report.html
```

---

### `gen-pack`

Generates a migration pack (executable SQL) to apply data changes from dev to prod.

```bash
deepdiff-db gen-pack --config deepdiffdb.yaml
deepdiff-db gen-pack --config deepdiffdb.yaml --html --resume
```

| Flag | Default | Description |
|------|---------|-------------|
| `--html` | `false` | Generate interactive HTML report |
| `--batch-size` | `10000` | Rows per page in keyset pagination |
| `--parallel` | `1` | Max tables to hash concurrently |
| `--resume` | `false` | Resume from checkpoint |

**Prerequisite:** All conflicts must be resolved (run `resolve-conflicts` first if any exist).

**Output files:**
- All files from `diff`, plus:
- `{output_dir}/migration_pack.sql`

---

### `apply`

Executes a migration pack against the production database.

```bash
# Validate syntax first (safe — no changes made)
deepdiff-db apply --pack ./diff-output/migration_pack.sql --config deepdiffdb.yaml --dry-run

# Apply for real
deepdiff-db apply --pack ./diff-output/migration_pack.sql --config deepdiffdb.yaml

# Resume interrupted apply
deepdiff-db apply --pack ./diff-output/migration_pack.sql --config deepdiffdb.yaml --resume
```

| Flag | Default | Description |
|------|---------|-------------|
| `--pack` | — | **Required.** Path to migration pack SQL file |
| `--dry-run` | `false` | Validate SQL syntax without executing |
| `--resume` | `false` | Resume from checkpoint |

**Dry run output:**
```
Dry run: validating migration pack...
  Statements validated: 1,247
  ✓ All statements are syntactically valid
  (no changes made to database)
```

**Live output:**
```
Applying migration pack...
  Progress: 1247 / 1247 statements
  ✓ Migration applied successfully
  Transaction committed.
```

**On error:**
```
Error: statement 483 failed: Duplicate entry '42' for key 'PRIMARY'
  SQL: INSERT INTO `users` (`id`, ...) VALUES (42, ...)
  → Transaction rolled back. No changes were made.
```

---

### `resolve-conflicts`

Interactively resolves conflicts found during `diff` or `gen-pack`.

```bash
deepdiff-db resolve-conflicts --config deepdiffdb.yaml
deepdiff-db resolve-conflicts --config deepdiffdb.yaml --auto
```

| Flag | Default | Description |
|------|---------|-------------|
| `--auto` | `false` | Apply config strategies automatically without prompting |

See [Conflict Resolution](Conflict-Resolution) for full details.

---

### `version`

Git-like versioning for database diffs. Stores schema and data diff snapshots as commits so you can browse history, compare any two points in time, manage branches, and generate rollback SQL — all without a live database connection after the commit is taken.

```bash
deepdiffdb version <subcommand> [flags]
```

| Subcommand | Description |
|---|---|
| `version init` | Initialise a `.deepdiffdb/` repository in the current directory |
| `version commit` | Run a full diff and store the result as a new commit |
| `version log` | Show commit history from newest to oldest |
| `version diff <h1> <h2>` | Compare schema evolution between two commits |
| `version rollback <hash>` | Generate rollback SQL to undo the changes in a commit |
| `version branch [<name>]` | List branches, or create a new one |
| `version checkout <branch>` | Switch to a branch |
| `version tree` | Show ASCII commit graph for all branches |

See [Git-Like Versioning](Git-Like-Versioning) for the full reference, workflow examples, and storage layout details.

**Quick example:**

```bash
# Initialise once — authenticate with GitHub for verified authorship
deepdiffdb version init
# → prompts GitHub device flow; stores identity in .deepdiffdb/config

# Commit a baseline snapshot on main (author set automatically from config)
deepdiffdb version commit --message "V1: baseline"

# Create and switch to a feature branch
deepdiffdb version branch feature
deepdiffdb version checkout feature

# Commit experimental schema change on the feature branch
deepdiffdb version commit --message "V2: add reviews table"

# Switch back to main
deepdiffdb version checkout main

# Visualise the full branch history
deepdiffdb version tree

# Generate rollback SQL for any commit
deepdiffdb version rollback --out rollback_v2.sql <hash>
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | General error (see stderr / log output) |
| `2` | Config validation error |
| `3` | Connection error |
| `4` | Schema drift detected (when checking) |
| `5` | Unresolved conflicts |

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `DEEPDIFFDB_CONFIG` | Default config file path (overridden by `--config`) |
| `DEEPDIFFDB_LOG_LEVEL` | Default log level (overridden by `--log-level`) |
