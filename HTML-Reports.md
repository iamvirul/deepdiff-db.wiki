# HTML Reports

DeepDiff DB can generate an interactive HTML report summarizing all differences found between your databases. Pass `--html` to `diff` or `gen-pack` to enable it.

```bash
deepdiff-db diff --config deepdiffdb.yaml --html
# Output: ./diff-output/report.html
```

---

## Report Structure

The report is a single self-contained HTML file (no external dependencies) organized into four tabs:

### Tab 1: Schema Diff

- Summary counts: tables added, removed, modified
- Collapsible per-table sections showing:
  - Added/removed/modified columns (with type details)
  - Added/removed indexes
  - Added/removed foreign keys

### Tab 2: Data Diff

- Per-table row change counts: added, removed, updated
- Total rows scanned across all tables
- Summary chart

### Tab 3: Conflicts

- Full list of conflicting rows
- Side-by-side comparison: Production value vs. Development value
- Resolution status badges:
  - `auto: ours` — kept production
  - `auto: theirs` — using development
  - `pending` — requires manual review

### Tab 4: Migration SQL

- Complete preview of the generated `migration_pack.sql`
- Syntax highlighted
- Copyable to clipboard

---

## Report Data Model

```go
type ReportData struct {
    GeneratedAt time.Time
    Version     string
    ProdDB      string
    DevDB       string

    Summary ReportSummary

    SchemaDiff     *schema.DiffResult
    DataDiff       *content.DataDiff
    Conflicts      *content.Conflicts
    ResolutionInfo *ResolutionInfo
    MigrationSQL   string

    // Pre-processed display data
    SchemaChanges  []SchemaChangeDisplay
    TableDiffs     []TableDiffDisplay
    ConflictItems  []ConflictDisplay
}

type ReportSummary struct {
    TablesScanned       int
    SchemaStatus        string   // "in sync" or "drift detected"
    TotalAdded          int
    TotalRemoved        int
    TotalConflicts      int
    AutoResolvedCount   int
    PendingCount        int
}
```

---

## PDF Export

Open `report.html` in any browser and use **File → Print → Save as PDF** to produce a printable PDF. The report is styled for print with appropriate page breaks.

---

## Sharing Reports

Since the HTML file is fully self-contained (all styles and data embedded inline), you can:
- Email the file directly
- Attach it to a PR or ticket
- Host it on any static file server
- Check it into git as an audit artifact

No server required — it opens directly in a browser.

---

## Example: CI Integration

Generate and archive a diff report on every deployment:

```yaml
# .github/workflows/deploy.yml
- name: Run DeepDiff DB
  run: |
    deepdiff-db diff \
      --config deepdiffdb.yaml \
      --html \
      --batch-size 10000

- name: Archive diff report
  uses: actions/upload-artifact@v4
  with:
    name: db-diff-report
    path: diff-output/report.html
```
