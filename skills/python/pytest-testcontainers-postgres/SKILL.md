---
name: pytest-testcontainers-postgres
description: >
  Integration tests for Python services against a real, ephemeral PostgreSQL
  started by testcontainers and loaded from a versioned bootstrap.sql (schema
  dump + reference data). Covers the dump loader (COPY blocks, psql
  meta-commands), injecting DB config before importing models, per-test
  isolation with SQLAlchemy 2 external-transaction rollback, the regenerate
  script, dev-only dependencies, an opt-in pre-commit hook and CI. Use when
  writing conftest.py, DB integration tests, or when schema/migrations/triggers
  change and tests must follow.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# pytest + testcontainers + PostgreSQL

Mocking the database hides the bugs that matter most: constraints, triggers,
stored procedures, `ON CONFLICT` behavior, numeric precision, locking. Run those
tests against a real Postgres of the **same major version** as production.

## Reference docs

| Topic | Read |
|---|---|
| bootstrap.sql generation and loader, isolation recipe, full conftest | `docs/bootstrap-and-isolation.md` |

## 1. Layout

```
requirements-dev.txt          # pytest, testcontainers[postgres], psycopg2-binary
scripts/
  gen_bootstrap_sql.sh        # regenerates every tests/**/bootstrap.sql
  run_db_tests.sh             # runs all DB suites; checks Docker first
src/orders-ingest/
  pytest.ini
  tests/
    conftest.py
    bootstrap.sql             # GENERATED — do not edit by hand
    test_upsert.py
```

Test dependencies live in a root `requirements-dev.txt` and are **never** added
to a Lambda's `requirements.txt` — they would ship in the deployment package.

## 2. Why a schema dump instead of `create_all()`

`Base.metadata.create_all()` builds tables from the ORM models: it misses
triggers, stored procedures, check constraints written in SQL, partial indexes,
sequences' current values and reference rows. Tests then pass against a schema
that production does not have.

A `pg_dump --schema-only` of a database migrated to head, plus `--data-only`
for **reference tables** (statuses, types, settings), reproduces the real thing.

Rule: **regenerate `bootstrap.sql` whenever a migration, trigger, stored
procedure or reference seed changes.** Drift is silent otherwise. Enforce it in
review: a PR touching `migrations/` or `sql/` without a `bootstrap.sql` diff is
suspect. Better: in CI, migrate an empty database to head, dump it and fail if
the result differs from the committed file.

## 3. Fixture scopes

| Fixture | Scope | Purpose |
|---|---|---|
| `pg_container` | session | Start Postgres once, load bootstrap.sql, inject config |
| `engine` | session | One engine for the whole run |
| `db` | function | Connection + outer transaction + session; rolled back after each test |

Starting one container per test is slow (seconds each). One per session plus
transactional rollback per test is fast and isolated.

## 4. Inject configuration before importing models

If `models.py` builds its engine at import time from a config resolver, the
container's host/port must be injected **before** the first `import models`:

```python
@pytest.fixture(scope="session")
def pg_container():
    with PostgresContainer("postgres:16-alpine", username="test",
                           password="test", dbname="app") as pg:
        import util
        util.set_local_config({
            "DB_HOST_SSM": pg.get_container_host_ip(),
            "DB_PORT_SSM": str(pg.get_exposed_port(5432)),
            "DB_USER_SSM": "test", "DB_PASSWORD_SSM": "test", "DB_NAME_SSM": "app",
        })
        load_bootstrap(pg)          # docs/bootstrap-and-isolation.md
        yield pg
```

Import `models`, services and the handler **inside** fixtures and tests, never
at the top of `conftest.py`. A cleaner long-term fix is an engine factory
(`get_engine()`) instead of an import-time engine.

## 5. Isolation: roll back the connection, not just the session

`session.rollback()` alone is not enough when the code under test calls
`session.commit()` — the data is already committed and leaks into the next test.
Bind the session to a connection with an outer transaction and use
`join_transaction_mode="create_savepoint"` (SQLAlchemy 2.x): the code's commits
become savepoint releases, and the outer rollback discards everything.

See the full fixture in the reference doc.

## 6. Running locally and in CI

```bash
pip install -r requirements-dev.txt
cd src/orders-ingest && python -m pytest -v
bash scripts/run_db_tests.sh          # all suites, fails fast if Docker is down
```

CI (GitHub Actions `ubuntu-latest` has Docker):

```yaml
- uses: actions/setup-python@v5
  with: { python-version: "3.12" }
- run: pip install -r requirements-dev.txt -r src/orders-ingest/requirements.txt
- run: python -m pytest src/orders-ingest/tests -v --junitxml=report.xml
```

## 7. Opt-in pre-commit hook

DB suites need Docker and take tens of seconds — make the hook **opt-in** and
scoped to the files that can break them:

```yaml
repos:
  - repo: local
    hooks:
      - id: db-tests
        name: DB integration tests (testcontainers)
        entry: bash scripts/run_db_tests.sh
        language: system
        pass_filenames: false
        files: ^(src/orders-ingest/(models|services/|migrations/)|sql/|src/orders-ingest/tests/)
```

`run_db_tests.sh` checks `docker info` first and exits with a clear message plus
the bypass (`git commit --no-verify`). CI remains the enforcing gate.

## Checklist

- [ ] Postgres image major version matches production
- [ ] bootstrap.sql generated by script, header says "do not edit", regenerated on schema changes
- [ ] Loader handles `COPY … FROM stdin` blocks and strips psql meta-commands
- [ ] DB config injected before importing models; no top-level model imports in conftest
- [ ] Per-test isolation via outer transaction + `create_savepoint`
- [ ] Test deps only in `requirements-dev.txt`
- [ ] Hook is opt-in, scoped by `files:`, checks Docker; CI runs the suite
- [ ] Fixtures and seeds contain fake data only
