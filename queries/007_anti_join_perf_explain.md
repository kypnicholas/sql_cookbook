# B7-SUP — Reading an anti-join plan

Which tracks have no corresponding invoice line? The [B7 exercise](007_anti_join.pgsql) asks the question. The [supplementary benchmark](007_anti_join_perf.pgsql) compares two ways of answering it.

## Before running the comparison

The file starts with two `VACUUM ANALYZE` commands. The [test runner](../tests/README.md#why-b7-sup-fails) runs statements in a transaction. The [historical report](../artifacts/query_test_report.md) records a failure at the first `VACUUM`, before either query plan was measured. The plan below is a separate example. It does not establish that maintenance ran.

On a disposable Chinook database, select just the two `EXPLAIN` statements in the benchmark. `ANALYZE` in an execution plan runs the underlying query. If the database needs maintenance, handle it separately with the necessary permissions outside a transaction block.

## Recorded LEFT JOIN plan

The first query keeps each track whose join found no invoice line.

```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT t.*
FROM public.track t
LEFT JOIN public.invoice_line il ON t.track_id = il.track_id
WHERE il.track_id IS NULL;
```


```text
Hash Anti Join  (cost=65.40..174.53 rows=1519 width=70) (actual time=0.684..1.716 rows=1519 loops=1)
  Output: t.track_id, t.name, t.album_id, t.media_type_id, t.genre_id, t.composer, t.milliseconds, t.bytes, t.unit_price
  Hash Cond: (t.track_id = il.track_id)
  Buffers: shared hit=60
  ->  Seq Scan on public.track t  (cost=0.00..80.03 rows=3503 width=70) (actual time=0.016..0.331 rows=3503 loops=1)
    Output: t.track_id, t.name, t.album_id, t.media_type_id, t.genre_id, t.composer, t.milliseconds, t.bytes, t.unit_price
    Buffers: shared hit=45
  ->  Hash  (cost=37.40..37.40 rows=2240 width=4) (actual time=0.646..0.647 rows=2240 loops=1)
    Output: il.track_id
    Buckets: 4096  Batches: 1  Memory Usage: 111kB
    Buffers: shared hit=15
    ->  Seq Scan on public.invoice_line il  (cost=0.00..37.40 rows=2240 width=4) (actual time=0.011..0.265 rows=2240 loops=1)
      Output: il.track_id
      Buffers: shared hit=15
Query Identifier: -5238514743289128790
Planning:
  Buffers: shared hit=291
Planning Time: 0.864 ms
Execution Time: 1.821 ms
```


## Reading the result

- **Result** The Hash Anti Join returned 1,519 tracks. PostgreSQL scanned 3,503 tracks and built a hash table from 2,240 invoice lines. A track can occur on multiple lines, so subtracting the input counts would give the wrong answer.
- **Cost of this run** The output records 60 shared buffer hits, 111 kB of hash memory and 1.821 ms execution time. These measurements belong to this sample and environment.
- **Index context** The [baseline schema](../migrations/001_create_schema.sql) already creates `invoice_line_track_id_idx` on `invoice_line(track_id)`. A sequential scan here does not imply a missing index. Check the actual schema before considering an index experiment.

## Compare with NOT EXISTS

Run the other plan against the same snapshot. Check the two SELECTs return the same track IDs before comparing the join type, actual rows, buffers and execution time. Record repeated measurements under similar conditions. If both plans choose a hash anti-join, the two spellings can lead to the same execution strategy.
