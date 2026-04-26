# Methodology

## Dataset
GitHub Events public archive. Subset: ~500M rows (full dataset is ~3.1B). Same row count and schema on both warehouses, verified via `SELECT count(*)`.

## Loading
- **ClickHouse:** `s3()` table function from ClickHouse's public bucket.
- **Snowflake:** external stage on the same S3 source + `COPY INTO`.

## Query suite
1. **Top-N** — most active repos by event count.
2. **High-cardinality group-by** — events per actor.
3. **Time-series rollup** — events per hour over a window.
4. **Regex / text** — pattern match on commit messages or repo names.
5. **Join-heavy** — actor × repo × event-type three-way join.

## Execution
Each query run **N times** (cold + warm) on each warehouse via the Python harness in `src/benchmark.py`. Captured: latency p50/p95, bytes scanned, query duration.

## Cost model
- **Snowflake:** credits used × $3/credit (standard list).
- **ClickHouse Cloud:** compute hours × tier rate.

## Caveats
- Cross-cloud (Azure Frankfurt vs AWS Frankfurt) — same metro, different provider.
- Snowflake XS only; no comparison across warehouse sizes.
- Result caches disabled where supported.
