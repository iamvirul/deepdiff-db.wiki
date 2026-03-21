# Conflict Resolution

A **conflict** occurs when the same row (identified by primary key) exists in both the production and development databases, but with different content. DeepDiff DB cannot automatically decide which version is correct — it depends on your intent.

---

## What Is a Conflict?

```
Production:  users row id=42  →  { name: "Alice", email: "alice@old.com", role: "user" }
Development: users row id=42  →  { name: "Alice", email: "alice@new.com", role: "admin" }

Hash mismatch → CONFLICT
```

This row was updated in both environments independently. Simply inserting the dev version would silently overwrite the production value.

---

## Resolution Strategies

### `ours` — Keep Production

The production value wins. The conflicting row is **not included** in the migration pack. After apply, the row remains as it is in production.

**Use when:** Dev's change to this row was a side effect of testing and should not go to production.

### `theirs` — Use Development

The development value wins. The conflicting row **is included** in the migration pack as an `INSERT` (overwriting the production row).

**Use when:** Dev intentionally updated this row and it should replace the production value.

### `manual` — Requires Human Review

The conflict is flagged and **blocks pack generation** until it is resolved. The operator must inspect both versions and choose.

**Use when:** You want to review every conflict before any automated decision is made. This is the default strategy.

---

## Configuration

Strategies are set in `deepdiffdb.yaml`:

```yaml
conflict_resolution:
  default_strategy: manual     # applies to all tables not explicitly listed

  tables:
    config:
      strategy: theirs         # always use dev version for config table
    feature_flags:
      strategy: theirs
    audit_log:
      strategy: ours           # never overwrite production audit entries
    users:
      strategy: manual         # always review user data conflicts
```

### Strategy Precedence

1. Table-specific override (if defined)
2. `default_strategy` (fallback)
3. `manual` (if nothing configured)

---

## resolve-conflicts Command

For `manual` conflicts, use the interactive resolution command:

```bash
deepdiff-db resolve-conflicts --config deepdiffdb.yaml
```

This presents each conflict side-by-side:

```
Conflict 1 of 3: table=users, key=42
─────────────────────────────────────────
  Field     │ Production          │ Development
  ──────────┼─────────────────────┼──────────────────────
  name      │ Alice               │ Alice
  email     │ alice@old.com       │ alice@new.com
  role      │ user                │ admin
─────────────────────────────────────────
  [1] Keep production (ours)
  [2] Use development (theirs)
  [3] Skip for now
> _
```

Resolutions are saved to `resolutions.json` in the output directory and applied when `gen-pack` is run.

**Auto-resolve mode** (apply default strategy to all conflicts without prompting):

```bash
deepdiff-db resolve-conflicts --config deepdiffdb.yaml --auto
```

---

## Resolution Persistence

After running `resolve-conflicts`, resolutions are saved to `./diff-output/resolutions.json`:

```json
{
  "resolutions": [
    { "table": "users", "key": "42", "decision": "use_dev" },
    { "table": "config", "key": "site_name", "decision": "keep_prod" }
  ]
}
```

`gen-pack` reads this file automatically and applies the decisions.

---

## Unresolved Conflicts Block Pack Generation

If any `manual` conflicts remain unresolved when `gen-pack` is run:

```
Error: unresolved conflicts detected
  users:  3 conflicts
  orders: 1 conflict

Suggestion: Run 'deepdiff-db resolve-conflicts --config deepdiffdb.yaml'
            to review and resolve conflicts before generating a pack.
```

---

## Conflict Summary in Reports

The `summary.txt` and HTML report both include a conflict section:

```
Conflict Summary
================
Total conflicts:      4
Auto-resolved:        2  (strategy: theirs)
Pending review:       2  (strategy: manual)

Tables with conflicts:
  users:   2 (1 auto-resolved, 1 pending)
  config:  2 (1 auto-resolved, 1 pending)
```
