# SQL query tests

[First exercise and database setup](../README.md#first-exercise) · [Learning roadmap](../SQL_COOKBOOK_ROADMAP.md) · [Historical report](../artifacts/query_test_report.md)

Use the generator to see which exercises the workbook can discover. Use the runner only after reviewing the selected SQL and confirming a disposable PostgreSQL target.

## Coverage at a glance

These counts describe the [source snapshot at ee7ae8d](https://github.com/kypnicholas/sql_cookbook/tree/ee7ae8d2e36d8566a7ef83439d6909e9a9c79d73). Recheck them when the query files or test definitions change.

| Question | Evidence | What it tells you |
| --- | --- | --- |
| Is the exercise complete? | [Roadmap](../SQL_COOKBOOK_ROADMAP.md) | The author records deliverables here. H27 is checked off even though its SQL file is outside discovery. |
| Can the generator find it? | [Generator](../scripts/generate_query_test_specs.py) | It finds 27 top-level `queries/*.pgsql` files, including the supplementary B7-SUP file. It skips nested files and [H27](../queries/027_explain_query.sql), which ends in `.sql`. |
| Is it configured to run? | [Checked-in specification](query_test_specs.json) | 19 enabled entries through E18, including B7-SUP. E19 through G26 are absent from this snapshot. The runner reads the supplied specification without rescanning the folder. |
| What passed on a particular run? | [Markdown](../artifacts/query_test_report.md) and [JSON](../artifacts/query_test_report.json) reports from 19 May 2026 | 18 passed and one failed. [B7-SUP](#why-b7-sup-fails) stopped at its first statement. The reports describe that run only. |

The discovery count and the roadmap's completed-task count happen to match. They cover different sets. H27 has its own [before plan](../analysis/027_explain_before.json), [after plan](../analysis/027_explain_after.json) and [analysis](../analysis/027_explain_notes.md).

## How the tests work

```mermaid
flowchart TD
    Q["Top-level .pgsql files"] --> G["Read task headers"]
    O["Existing output file"] -->|Preserve selected fields| G
    G --> S["JSON specification"]
    S -->|Enabled entries| R["Python runner"]
    R --> T["Execute file and roll back"]
    R --> K["Check SQL text for keywords"]
    T --> A["Run custom checks separately"]
    A --> V["Evaluate results"]
    K --> V
    V --> M["Markdown and JSON reports"]
```

### 1. Inspect discovery without a database

Use Python 3.9 or newer from the repository root. The generator needs only the Python standard library. Choose a **new output path** outside the checkout for a discovery-only preview.

```sh
python scripts/generate_query_test_specs.py --out ../cookbook-discovery.json
```

Expect 27 entries at the snapshot above. This writes a file and executes no SQL. A new output starts with defaults, so it will not include the checked-in A1 custom checks.

To preview an update while preserving the existing overrides, start with a copy in a fresh directory. In PowerShell, run

```powershell
$review = Join-Path ([System.IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString())
New-Item -ItemType Directory -Path $review | Out-Null
Copy-Item tests/query_test_specs.json "$review/spec.json"
python scripts/generate_query_test_specs.py --out "$review/spec.json"
git diff --no-index -- tests/query_test_specs.json "$review/spec.json"
```

A diff exit code of 1 means the files differ. Check the file list and assertions as well as the timestamp. For an intentional refresh of the tracked spec, the default command is `python scripts/generate_query_test_specs.py`. Review its diff before running any SQL.

- The generator matches existing entries by `query_file` in the **output file**. It preserves `enabled` and the `custom_assertions` list. It rebuilds the baseline `assertions` object, including `must_return_rows`. Review manual edits to that object after regeneration.
- Use the exact headers `-- Task ID:`, `-- Title:` and `-- Deliverables:`. The parser splits deliverables on commas or semicolons. At this snapshot, the eight files E19–G26 use singular or lettered labels. They produce specs with **no generated deliverable keyword checks**.
- A newly discovered file defaults to enabled. [E19](../queries/019_pivot.pgsql) includes extension creation and [F20](../queries/020_dedup.pgsql) includes a delete against a separate practice table. Review permissions, table prerequisites and side effects before using an expanded spec.

### 2. Run the reviewed specification

Use a disposable practice database with the [Chinook baseline](../README.md#prepare-a-local-copy). Install Psycopg 3 in a separate Python environment. The runner requires an accessible PostgreSQL database.

```sh
python -m pip install "psycopg[binary]"
python scripts/run_query_tests.py --help
```

Provide `DATABASE_URL` privately through your local environment or secret manager. Confirm the intended database and role before execution. For Supabase, use the matching host, port, database username and SSL settings for your project's direct or pooler connection. Keep SSL enabled for hosted connections. Do not mix the two connection profiles or use API keys as database passwords. Never print or commit connection values.

To run the **checked-in 19-entry specification** while keeping the historical reports intact, use fresh paths for both outputs. The example uses the PowerShell review directory created above.

```powershell
python scripts/run_query_tests.py --spec tests/query_test_specs.json --json-out "$review/results.json" --md-out "$review/results.md"
$LASTEXITCODE
```

Expect exit code 1 if any test fails. For a completed run, inspect the summary, failure details and enabled entries. A connection or setup error can stop execution before new reports exist. Check the output path and timestamp before relying on an old file.

The [Python runner](../scripts/run_query_tests.py) defaults to `artifacts/query_test_report.json` and `artifacts/query_test_report.md`. Its `--dsn` option overrides the environment but can expose connection values in process arguments. The [PowerShell wrapper](../scripts/run_query_tests.ps1) regenerates the spec first, passes a connection argument and uses the default reports. Prefer the explicit Python commands above when comparing snapshots.

## What a pass means

| Check | Limit |
| --- | --- |
| `must_execute` and `min_successful_statements` | Check statement execution and the configured minimum. Neither compares the returned data to an expected answer. |
| `must_return_rows` | Optional and false by default. When enabled, at least one recognised statement must yield a row. The runner checks the statement prefix and fetches at most 1,000 rows. Leading comments can hide the prefix. |
| `deliverable_keywords` | Searches raw SQL text, including comments. A header can satisfy a keyword check even if the query logic is wrong. |
| `custom_assertions` | Each enabled check executes its own SQL and evaluates the first column of its first row. Return a Boolean. Disabled checks are marked skipped and provide no validation. |

For example, A1 has five enabled custom checks in the tracked spec. The following condition checks that matching tracks exist in the sample data. It does not compare the solution's output with an answer key.

```sql
SELECT EXISTS (SELECT 1 FROM public.track WHERE name ILIKE '%love%');
```

## Why B7-SUP fails

The runner executes each query file with autocommit off and rolls back before evaluating its custom SQL in a separate transaction. This separates the checks from uncommitted changes made by the exercise. Rollback is not a general safety guarantee for arbitrary SQL.

[The supplementary benchmark](../queries/007_anti_join_perf.pgsql) starts with two `VACUUM ANALYZE` statements. PostgreSQL rejects `VACUUM` inside this transaction. The [recorded run](../artifacts/query_test_report.md) failed on statement 1 before either plan ran. `--continue-on-error` does not move maintenance outside the transaction.

For the comparison, review [the plan notes](../queries/007_anti_join_perf_explain.md) and select just the two read-only `EXPLAIN (ANALYZE, BUFFERS, VERBOSE)` queries on an isolated database. They execute the underlying SELECTs. If maintenance is needed, a permitted operator must run it separately outside a transaction block. Keep [the B7 answer](../queries/007_anti_join.pgsql) distinct from B7-SUP.

## Maintaining the evidence

Regenerate a preview when adding or renaming an exercise. Compare discovered paths, enabled flags, custom checks and actual results before updating the roadmap. Review outputs for sensitive connection or error details before sharing them.

The [Supabase keepalive workflow](../.github/workflows/supabase-keepalive.yml) checks the HTTP status of one album request. It does not run the Python tests or verify exercise completion.
