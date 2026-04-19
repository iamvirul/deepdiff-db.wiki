# CI/CD Integration

DeepDiff DB is designed to run inside CI pipelines. Ready-to-use examples for GitHub Actions, GitLab CI, Jenkins, and pre-commit hooks are in [`examples/cicd/`](https://github.com/iamvirul/deepdiff-db/tree/main/examples/cicd).

---

## GitHub Actions

### Using the official Action

DeepDiff DB is available as a GitHub Action on the [GitHub Marketplace](https://github.com/marketplace/actions/deepdiff-db):

```yaml
- uses: iamvirul/deepdiff-db@v1
```

#### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `command` | No | `diff` | Command to run: `check`, `schema-diff`, `schema-migrate`, `diff`, `gen-pack`, `apply`, `resolve-conflicts` |
| `config` | No | `deepdiffdb.yaml` | Path to config file |
| `version` | No | `latest` | Version to install, e.g. `v1.3.0` |
| `args` | No | `""` | Extra CLI flags, e.g. `--html --batch-size 5000` |
| `pack` | No | `""` | Path to migration pack (required for `apply` command) |
| `upload-artifacts` | No | `true` | Upload output files as a workflow artifact |
| `artifact-name` | No | `deepdiff-db-output` | Name for the uploaded artifact bundle |

#### Outputs

| Output | Description |
|--------|-------------|
| `summary` | Path to `summary.txt` |
| `migration-pack` | Path to `migration_pack.sql` |
| `report` | Path to `report.html` (only when `--html` is passed) |
| `output-dir` | Path to the output directory |

---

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

### Config file with secrets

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

---

## GitLab CI

```yaml
db-diff:
  stage: test
  image: alpine:3.20
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
  script:
    - apk add --no-cache curl tar jq
    - |
      VERSION=$(curl -fsSL https://api.github.com/repos/iamvirul/deepdiff-db/releases/latest \
        | jq -r '.tag_name')
      curl -fsSL \
        "https://github.com/iamvirul/deepdiff-db/releases/download/${VERSION}/deepdiffdb_${VERSION}_linux_amd64.tar.gz" \
        | tar -xz deepdiffdb && mv deepdiffdb /usr/local/bin/
    - deepdiffdb diff --config deepdiffdb.yaml || true
  after_script:
    - |
      if [ -f diff-output/schema_diff.json ]; then
        TABLES=$(jq '[.tables[] | select(.has_differences == true)] | length' \
          diff-output/schema_diff.json 2>/dev/null || echo 0)
        curl -s --request POST \
          --header "PRIVATE-TOKEN: ${GITLAB_API_TOKEN}" \
          --data-urlencode "body=**DeepDiff DB**: ${TABLES} schema change(s). See artifacts." \
          "${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/merge_requests/${CI_MERGE_REQUEST_IID}/notes" \
          > /dev/null || true
      fi
  artifacts:
    paths: [diff-output/]
    expire_in: 7 days
```

See [`examples/cicd/gitlab-ci.yml`](https://github.com/iamvirul/deepdiff-db/blob/main/examples/cicd/gitlab-ci.yml) for the full example.

---

## Jenkins

The `Jenkinsfile` example uses a Declarative Pipeline. It marks the build `UNSTABLE` on drift rather than `FAILED`, so downstream stages (e.g. deploy, notify) can still run.

```groovy
pipeline {
    agent { label 'linux' }

    stages {
        stage('Schema Diff') {
            steps {
                sh 'deepdiffdb schema-diff --config deepdiffdb.yaml || true'
            }
        }

        stage('Data Diff') {
            steps {
                sh 'deepdiffdb diff --config deepdiffdb.yaml || true'
            }
        }

        stage('Evaluate Results') {
            steps {
                script {
                    def driftCount = sh(
                        script: "jq '[.tables[] | select(.has_differences == true)] | length' diff-output/schema_diff.json",
                        returnStdout: true
                    ).trim().toInteger()

                    if (driftCount > 0) {
                        currentBuild.result = 'UNSTABLE'
                    }
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'diff-output/**', allowEmptyArchive: true
            sh 'rm -f deepdiffdb.yaml'   // remove generated config with credentials
        }
    }
}
```

See [`examples/cicd/Jenkinsfile`](https://github.com/iamvirul/deepdiff-db/blob/main/examples/cicd/Jenkinsfile) for the full example including masked credential injection and binary install step.

---

## Pre-commit hooks

Block commits when unexpected schema drift is detected.

### Manual install

```bash
cp examples/cicd/pre-commit-hook.sh .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

The hook runs `schema-diff --quiet --output-dir <tmpdir>` — fully silent on success, clear error message on drift. Set `DEEPDIFFDB_ALLOW_DRIFT=1` to warn instead of block.

### With the pre-commit framework

DeepDiff DB ships a `.pre-commit-hooks.yaml` at the repo root, so you can reference it directly:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/iamvirul/deepdiff-db
    rev: v1.3.0   # pin to a release tag
    hooks:
      - id: deepdiff-db-schema
        # Optional: override the config path
        # args: [--config, path/to/deepdiffdb.yaml]
```

The hook triggers on `.sql`, `.go`, `.py`, `.ts`, `.js`, `.rb`, and `.java` file changes. Set `DEEPDIFFDB_CONFIG` to point at a non-default config path.

---

## Tips

- **Pin the version** — use `v1.3.0` instead of `latest` to avoid unexpected upgrades.
- **Cache the binary** — use your CI platform's cache action to avoid re-downloading on every run.
- **Silent schema gate** — `schema-diff --quiet` exits `0` on no drift, non-zero on drift, with zero terminal output on success.
- **Temp output dirs** — use `--output-dir /tmp/deepdiff-$$` so ephemeral runners don't need a persistent workspace.
- **Docker** — for a hermetic environment: `docker run ghcr.io/iamvirul/deepdiff-db:latest diff`.
- **Skip GitHub auth in CI** — always pass `--skip-auth` to `version init`; use `--author "ci/<platform>"` on `version commit`.
