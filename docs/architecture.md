# Architecture

```
                ┌──────────────────────────────┐
                │  GitHub Events public S3      │
                └──────────────┬───────────────┘
                               │
              ┌────────────────┴────────────────┐
              │                                  │
              ▼                                  ▼
   ┌────────────────────┐            ┌────────────────────────┐
   │ ClickHouse Cloud    │            │ Snowflake               │
   │ Azure / Frankfurt   │            │ AWS / Frankfurt         │
   │ germanywestcentral  │            │ eu-central-1            │
   │                     │            │ Warehouse: BENCHMARK_XS │
   └─────────┬───────────┘            └────────────┬────────────┘
             │                                     │
             └─────────────────┬───────────────────┘
                               ▼
                   ┌─────────────────────┐
                   │  benchmark.py       │
                   │  (Python harness)   │
                   └──────────┬──────────┘
                              │
                              ▼
                   ┌─────────────────────┐
                   │ results.parquet     │
                   │ + notebook charts   │
                   └─────────────────────┘
```
