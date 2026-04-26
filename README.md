# ClickHouse vs Snowflake — GitHub Events Benchmark

![status](https://img.shields.io/badge/status-work--in--progress-yellow)
![license](https://img.shields.io/badge/license-MIT-blue)

Side-by-side benchmark of **ClickHouse Cloud** and **Snowflake** on the public **GitHub Events** dataset, comparing latency, cost-per-query, and developer ergonomics on identical workloads.

> Build-in-public: this repo is updated as the project progresses. Final write-up will include 3 charts + an architecture diagram.

## Methodology (short)

- **Dataset:** GitHub Events (~3.1B rows). Subset of ~500M rows used to keep Snowflake credits bounded.
- **ClickHouse Cloud:** managed, region `germanywestcentral` (Azure, Frankfurt).
- **Snowflake:** XS warehouse (`BENCHMARK_XS`), region `eu-central-1` (AWS, Frankfurt). Cross-cloud, same metro.
- **Queries (5):** top-N, high-cardinality group-by, time-series rollup, regex/text, join-heavy.
- **Metrics:** latency p50/p95, bytes scanned, $/query.

See [`docs/methodology.md`](docs/methodology.md) and [`docs/architecture.md`](docs/architecture.md) for details.

## Repo layout

```
src/
  load_clickhouse.py     # load GitHub Events into ClickHouse
  load_snowflake.py      # load same data into Snowflake (schema parity)
  benchmark.py           # run all queries N times, capture latency + cost
  queries/               # 5 benchmark queries, one .sql per query
notebooks/
  results.ipynb          # charts + analysis
docs/
  architecture.md
  methodology.md
results/                 # gitignored output (parquet)
```

## Getting started

```bash
cp .env.example .env
# fill in ClickHouse + Snowflake credentials
pip install -e .
python src/load_clickhouse.py
python src/load_snowflake.py
python src/benchmark.py
```

## License

MIT — see [LICENSE](LICENSE).
