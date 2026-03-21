# Driver Support

DeepDiff DB supports five database engines. The driver abstraction layer (`internal/drivers/`) provides a unified interface — the rest of the application is driver-agnostic after connection is established.

---

## Supported Databases

| Driver value | Database | Go Driver |
|-------------|----------|-----------|
| `mysql` | MySQL 5.7+, 8.0+, MariaDB | `github.com/go-sql-driver/mysql` |
| `postgres` / `postgresql` | PostgreSQL 12+ | `github.com/jackc/pgx/v5` (pgx stdlib) |
| `sqlite` | SQLite 3 | `modernc.org/sqlite` (pure Go, no CGo) |
| `mssql` | SQL Server 2017+ | `github.com/microsoft/go-mssqldb` |
| `oracle` | Oracle 19c+ | `github.com/sijms/go-ora/v2` |

---

## Configuration

```yaml
prod:
  driver: mysql
  host: prod-db.example.com
  port: 3306
  user: readonly_user
  password: secret
  database: myapp

dev:
  driver: mysql
  host: localhost
  port: 3306
  user: root
  password: root
  database: myapp
```

For SQLite, use the file path as `database`:

```yaml
prod:
  driver: sqlite
  database: /var/data/production.db

dev:
  driver: sqlite
  database: ./dev.db
```

---

## DSN Formats

DSNs are constructed internally by `drivers.BuildDSN(cfg)`. You never write DSNs manually.

### MySQL
```
user:password@tcp(host:port)/database?parseTime=true&charset=utf8mb4&collation=utf8mb4_unicode_ci
```
Credentials are URL-encoded to safely handle special characters.

### PostgreSQL
```
host=host port=port user=user password=password dbname=database sslmode=disable
```

### SQLite
```
/path/to/database.db
```
For in-memory (testing): `:memory:`

### MSSQL
```
sqlserver://user:password@host:port?database=database
```
Default port: 1433

### Oracle
```
oracle://user:password@host:port/service_name
```
Default port: 1521

---

## Connection Pool Configuration

All connections use the same pool settings:

| Setting | Value |
|---------|-------|
| `MaxOpenConns` | 10 |
| `MaxIdleConns` | 5 |
| `ConnMaxLifetime` | 5 minutes |
| `ConnMaxIdleTime` | 2 minutes |

---

## Connection Retry

`drivers.Open()` retries failed connections with exponential backoff:

```
Attempt 1: immediate
Attempt 2: 1s delay
Attempt 3: 2s delay
→ Error: connection refused — check host, port, and credentials
```

Retry config:
- Max attempts: 3
- Base delay: 1s
- Max delay: 30s
- Jitter: ±20%

---

## Driver-Specific Behaviours

### Schema Introspection

Each driver uses native system catalog queries:

- **MySQL**: `information_schema` — full support for columns, indexes, FKs, defaults
- **PostgreSQL**: `information_schema` — full support; sequences handled separately
- **SQLite**: `PRAGMA table_info()`, `PRAGMA foreign_key_list()`, `PRAGMA index_list()` — limited FK support
- **MSSQL**: `information_schema` + `sys.` catalogs
- **Oracle**: `ALL_TABLES`, `ALL_TAB_COLUMNS`, `ALL_CONSTRAINTS`

### SQL Generation

Generated migration SQL is driver-specific:

| Feature | MySQL | PostgreSQL | SQLite | MSSQL | Oracle |
|---------|-------|-----------|--------|-------|--------|
| Identifier quotes | `` `name` `` | `"name"` | `"name"` | `[name]` | `"name"` |
| Modify column | `MODIFY COLUMN` | `ALTER COLUMN TYPE` | Recreate | `ALTER COLUMN` | `MODIFY` |
| Disable FK checks | `SET FOREIGN_KEY_CHECKS=0` | Deferred | `PRAGMA foreign_keys=OFF` | `NOCHECK CONSTRAINT ALL` | Comment |
| Pagination | `LIMIT n` | `LIMIT n` | `LIMIT n` | `FETCH NEXT n ROWS` | `FETCH NEXT n ROWS` |
| Auto increment | `AUTO_INCREMENT` | `SERIAL` / `GENERATED` | `AUTOINCREMENT` | `IDENTITY` | `GENERATED AS IDENTITY` |

### NULL Handling

NULL column values are serialized as the string `"NULL"` for consistent SHA-256 hashing across all drivers.

---

## Adding a New Driver

1. Add the driver import to `internal/drivers/imports.go` with a justification comment
2. Add DSN construction case to `drivers.BuildDSN()`
3. Add introspection queries to `internal/schema/introspect.go`
4. Add cursor query generation to `internal/content/cursor.go`
5. Add migration SQL generation cases to `internal/schema/migrate.go`
6. Add FK disable/enable SQL to `internal/content/pack.go`
7. Add integration tests in `tests/schema/` with the new driver's test container
