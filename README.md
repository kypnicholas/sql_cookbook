# SQL Cookbook

Learn PostgreSQL with the Chinook sample music store. Start with a track search, follow sales across tables, then compare how PostgreSQL executes different solutions. The workbook targets PostgreSQL on Supabase and can also be explored locally.

## Start here

| I want to… | First step |
| --- | --- |
| Read without a database | Open the [schema](#read-the-schema), then predict which tracks the [first exercise](#first-exercise) will return. |
| Run a query | Use a practice database with Chinook loaded, or [prepare a local copy](#prepare-a-local-copy). |
| Continue a topic | Find its task ID, deliverables and status in the [roadmap](SQL_COOKBOOK_ROADMAP.md). |
| Review the evidence | Read the [testing guide](tests/README.md) before interpreting a pass, failure or missing result. |

## First exercise

**Which tracks contain “love” anywhere in their name, regardless of case?**

With read access to the sample data, run just the final statement from [A1 · Simple SELECTs and filters](queries/001_select_filters.pgsql) in your SQL editor.

```sql
SELECT name, composer
FROM public.track
WHERE name ILIKE '%love%';
```

`ILIKE` ignores case. Each `%` matches zero or more characters, so the word can occur anywhere in the title. Expect two columns and **114 matching tracks** with the unmodified seed in this repository. The order can vary. If your editor limits displayed rows, verify the count separately.

```sql
SELECT COUNT(*) AS matching_tracks
FROM public.track
WHERE name ILIKE '%love%';
```

Try removing the first `%`. Predict which matches disappear before running the new query. Then compare the text filter with the invoice amount filter in A1.

## Prepare a local copy

If you already have a compatible practice database on Supabase, use its SQL editor for the read-only exercise. Do not reload the schema or seed over an existing database.

For a new local copy, use PostgreSQL with the `psql` client and an **empty, disposable database** named `chinook_practice` on localhost. Use a role allowed to create tables there. Run these commands from the repository root. Check the first result before continuing. It should identify your practice database and the `public` schema.

```sh
psql -X -h localhost -d chinook_practice -c "SELECT current_database(), current_schema();"
```

```sh
psql -X -h localhost -d chinook_practice -v ON_ERROR_STOP=1 -1 -f migrations/001_create_schema.sql -f seeds/001_seed_data.sql
psql -X -h localhost -d chinook_practice -c "SELECT COUNT(*) FROM public.track;"
```

The [schema migration](migrations/001_create_schema.sql) creates the tables and indexes. The [seed](seeds/001_seed_data.sql) fills them. Expect **3,503 tracks**. The first command applies both files in one transaction. If a table already exists, stop and check the target. Avoid applying every migration or seed as a batch.

The [Chinook source script](seeds/Chinook_PostgreSql.sql) identifies Luis Rocha's Chinook 1.4.5 and links its license. That script and the [cleaned copy](seeds/Chinook_PostgreSql.cleaned.sql) are reference inputs, not extra steps in the split setup above.

## Read the schema

[![Chinook tables and relationships](Chinook%20DB%20schema.png)](Chinook%20DB%20schema.png)

Start at `track`. Follow `album_id` to `album` and `artist_id` to `artist`. To ask who bought a track, follow `track_id` into `invoice_line`, then `invoice_id` to `invoice` and `customer_id` to `customer`. One track can appear on many invoice lines.

The image shows the baseline model. Later experiments such as [composer normalization](migrations/021_normalize_composer.sql) introduce objects outside this view. Check the exercise prerequisites before running them.

## Choose a learning path

```mermaid
flowchart TD
    A["A · Filter rows"] --> B["B · Join tables"]
    B --> C["C · Group and aggregate"]
    C --> D["D · Compare rows with windows"]
    C --> E["E · Build multi-step queries"]
    D --> F["F · Transform data"]
    E --> F
    B --> G["G · Investigate indexes"]
    G --> H["H · Compare query plans"]
```

This is a suggested route through selected topics. The [roadmap](SQL_COOKBOOK_ROADMAP.md) is the only progress checklist and defines what counts as done.

| Question | Worked example |
| --- | --- |
| Which tracks were never purchased? | [B7 anti-joins](queries/007_anti_join.pgsql) and [the recorded plan](queries/007_anti_join_perf_explain.md) |
| How can one query return several subtotal levels? | [C10 grouping sets](queries/010_grouping_sets.pgsql) and [worked combinations](queries/010_grouping_sets_combinations_explain.md) |
| How do ties and running totals work? | [D13 ranking](queries/013_rank_window.pgsql) and [D15 running totals](queries/015_running_totals.pgsql) |
| Did the index help? | [G23 benchmark query](queries/023_targeted_index_benchmark_check.pgsql) and [analysis](analysis/023_targeted_index_benchmark.md) |
| What changed between execution plans? | [H27 SQL](queries/027_explain_query.sql) and [plan comparison](analysis/027_explain_notes.md). The comparison removes a customer join. Do not attribute that difference to the attempted date index. |

## Check your work

A completed exercise, a generated test and a passing result are three different claims. The [testing guide](tests/README.md#coverage-at-a-glance) explains why H27 is absent from automatic discovery and why the historical report contains a B7-SUP failure.

Read each file before executing it. Later exercises can change data, request extensions or run maintenance commands. Use an isolated practice database. Keep credentials and private results out of this public repository.

When contributing, preserve task IDs, explain the query and follow the roadmap's [definition of done](SQL_COOKBOOK_ROADMAP.md#definition-of-done-per-checkbox). AI contributors should also read [AGENTS.md](AGENTS.md) and [project memory](PROJECT_MEMORY.md).
