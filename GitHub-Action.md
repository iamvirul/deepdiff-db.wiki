# GitHub Action

DeepDiff DB is available as a GitHub Action on the [GitHub Marketplace](https://github.com/marketplace/actions/deepdiff-db).

Use it in any workflow with:

```yaml
- uses: iamvirul/deepdiff-db@v1
```

---

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `command` | No | `diff` | Command to run: `check`, `schema-diff`, `schema-migrate`, `diff`, `gen-pack`, `apply`, `resolve-conflicts` |
| `config` | No | `deepdiffdb.yaml` | Path to config file |
| `version` | No | `latest` | Version to install, e.g. `v1.0.0` |
| `args` | No | `""` | Extra CLI flags, e.g. `--html --batch-size 5000` |
| `pack` | No | `""` | Path to migration pack (required for `apply` command) |
| `upload-artifacts` | No | `true` | Upload output files as a workflow artifact |
| `artifact-name` | No | `deepdiff-db-output` | Name for the uploaded artifact bundle |

## Outputs

| Output | Description |
|--------|-------------|
| `summary` | Path to `summary.txt` |
| `migration-pack` | Path to `migration_pack.sql` |
| `report` | Path to `report.html` (only when `--html` is passed) |
| `output-dir` | Path to the output directory |

---

## Examples

### PR diff check — comment on every pull request

```yaml
name: Database Diff Check

on:
  pull_request:
    branches: [main]

jobs:
  db-diff:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run database diff
        id: diff
        uses: iamvirul/deepdiff-db@v1
        with:
          command: diff
          config: deepdiffdb.yaml
          args: --html
        env:
          PROD_DB_PASSWORD: ${{ secrets.PROD_DB_PASSWORD }}
          DEV_DB_PASSWORD:  ${{ secrets.DEV_DB_PASSWORD }}

      - name: Comment summary on PR
        if: always()
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const summary = fs.existsSync('${{ steps.diff.outputs.summary }}')
              ? fs.readFileSync('${{ steps.diff.outputs.summary }}', 'utf8')
              : 'No summary generated.';
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: '## DeepDiff DB Report\n```\n' + summary + '\n```'
            });
```

---

### Schema drift detection — block merge on drift

```yaml
name: Schema Drift Gate

on:
  pull_request:
    branches: [main]

jobs:
  schema-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Check schema drift
        uses: iamvirul/deepdiff-db@v1
        with:
          command: schema-diff
          config: deepdiffdb.yaml
        env:
          PROD_DB_PASSWORD: ${{ secrets.PROD_DB_PASSWORD }}
          DEV_DB_PASSWORD:  ${{ secrets.DEV_DB_PASSWORD }}
```

If schema drift is detected, `schema-diff` exits non-zero and the workflow step fails — blocking the PR merge.

---

### Generate and upload migration pack on merge to main

```yaml
name: Generate Migration Pack

on:
  push:
    branches: [main]

jobs:
  gen-pack:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Generate migration pack
        id: pack
        uses: iamvirul/deepdiff-db@v1
        with:
          command: gen-pack
          config: deepdiffdb.yaml
          args: --html
          artifact-name: migration-pack-${{ github.sha }}
        env:
          PROD_DB_PASSWORD: ${{ secrets.PROD_DB_PASSWORD }}
          DEV_DB_PASSWORD:  ${{ secrets.DEV_DB_PASSWORD }}
```

The migration pack and HTML report are uploaded as a workflow artifact and available for download from the Actions run page.

---

### Dry-run apply — validate SQL before deployment

```yaml
name: Validate Migration Pack

on:
  workflow_dispatch:
    inputs:
      pack_path:
        description: Path to migration_pack.sql
        required: true

jobs:
  dry-run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Dry-run apply
        uses: iamvirul/deepdiff-db@v1
        with:
          command: apply
          config: deepdiffdb.yaml
          pack: ${{ github.event.inputs.pack_path }}
          args: --dry-run
          upload-artifacts: "false"
        env:
          PROD_DB_PASSWORD: ${{ secrets.PROD_DB_PASSWORD }}
```

---

### Pin to a specific version

```yaml
- uses: iamvirul/deepdiff-db@v1.0.0
  with:
    command: diff
    config: deepdiffdb.yaml
```

---

## Config file with secrets

Store DB passwords as GitHub Actions secrets and reference them via environment variable substitution in the config:

```yaml
# deepdiffdb.yaml
prod:
  driver: mysql
  host: prod-db.internal
  port: 3306
  user: deepdiff_ro
  password: ${PROD_DB_PASSWORD}
  database: myapp

dev:
  driver: mysql
  host: dev-db.internal
  port: 3306
  user: root
  password: ${DEV_DB_PASSWORD}
  database: myapp
```

```yaml
# workflow step
- uses: iamvirul/deepdiff-db@v1
  with:
    command: diff
    config: deepdiffdb.yaml
  env:
    PROD_DB_PASSWORD: ${{ secrets.PROD_DB_PASSWORD }}
    DEV_DB_PASSWORD:  ${{ secrets.DEV_DB_PASSWORD }}
```
