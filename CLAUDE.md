# ClickHouse vs Snowflake — Benchmark Project

## Goal
Compare ClickHouse Cloud and Snowflake on identical workloads using the public **GitHub Events** dataset. Outputs:
1. Public GitHub repo (build-in-public).
2. ~400-word LinkedIn post + 3 charts + 1 architecture diagram.
3. Upwork portfolio writeup.

## Key decisions (locked)
- **Dataset:** GitHub Events (~3.1B rows total). Start with **~500M row subset** to keep Snowflake credits sane.
- **ClickHouse:** ClickHouse Cloud (managed) — region `germanywestcentral` (Azure, Frankfurt).
- **Snowflake:** XS warehouse only — region `eu-central-1` (AWS, Frankfurt). Cross-cloud, same metro — note in methodology.
- **Auth:** Snowflake via Snowflake Labs MCP, key-pair auth, no passphrase. ClickHouse via HTTPS + curl/Python.
- **Repo visibility:** public from day 1.
- **Post format:** ~400 words, 3 charts (latency, $/query, decision matrix) + 1 architecture diagram.
- **Queries:** 5 — top-N, high-cardinality group-by, time-series rollup, regex/text, join-heavy.

## Connection details
- **Snowflake MCP:** configured in `.mcp.json`. Account `qf08284.eu-central-1`, user `S_GENAI_DBT_DAVID`, role `ACCOUNTADMIN`, warehouse `BENCHMARK_XS`, database `CLICKHOUSE_DEMO`. Key: `C:/Users/DavidAbdelmalek/.ssh/snowflake-genai/rsa_key.p8` (no passphrase).
- **ClickHouse Cloud:** host `n6w0vfsw5y.germanywestcentral.azure.clickhouse.cloud`, port `8443`, user `default`. Password was shared in chat — **must be rotated** before repo goes public; store in gitignored `.env`.

## Progress

### ✅ Step 0 — Planning & decisions
All key decisions locked (see above).

### ✅ Step 1 — ClickHouse Cloud connectivity verified
Tested with `curl --user default:<pwd> https://...:8443` running `SELECT version()`. Returned ClickHouse `25.12.1.1497`. Working.

### ✅ Step 2a — Snowflake MCP installed & connected
- Project `.mcp.json`, `.devops-pipelines/snowflake_mcp_config.yaml`, and `.claude/settings.local.json` created (mirrors NextPharma project pattern).
- `/mcp` shows `snowflake √ connected` when Claude launched from project root.

### ✅ Step 2b — Snowflake connectivity smoke test
Verified via MCP `run_snowflake_query`: version `10.14.103`, region `AWS_EU_CENTRAL_1`, role `ACCOUNTADMIN`.

### ✅ Step 3 — Create Snowflake objects
Created via MCP `create_object` (mode `if_not_exists`):
- Warehouse `BENCHMARK_XS` — X-Small, `auto_suspend=1` (minutes), `auto_resume=true`, initially suspended. Note: the MCP `create_object` API takes `auto_suspend` in **minutes**, not seconds — 1 min is the minimum.
- Database `CLICKHOUSE_DEMO`.
- Schema `CLICKHOUSE_DEMO.GITHUB_EVENTS`.

Verified with `list_objects`. Note: `SHOW` statements are blocked by the MCP statement-permission config — use `list_objects` instead.

### ⏳ Step 4 — Repo scaffold (NEXT)
Structure to create at project root:
```
clickhouse-vs-snowflake/
├── README.md            (work-in-progress badge, build-in-public)
├── .gitignore           (.env, results/, __pycache__/, .venv/)
├── .env.example
├── pyproject.toml       (or requirements.txt)
├── src/
│   ├── load_clickhouse.py
│   ├── load_snowflake.py
│   ├── benchmark.py
│   └── queries/
│       ├── q1_top_n.sql
│       ├── q2_high_cardinality.sql
│       ├── q3_time_series.sql
│       ├── q4_text_regex.sql
│       └── q5_joins.sql
├── notebooks/
│   └── results.ipynb
├── results/             (gitignored output)
├── docs/
│   ├── architecture.md
│   └── methodology.md
└── LICENSE              (MIT)
```
Initialize git, push to GitHub as `clickhouse-vs-snowflake-githubevents` (or chosen name) — public.

### ⏳ Step 5 — Load GitHub Events sample on both warehouses
- ClickHouse: load via `s3()` table function from ClickHouse's public bucket. Reference: https://clickhouse.com/docs/en/getting-started/example-datasets/github-events
- Snowflake: same source, via external stage on S3 + `COPY INTO`. Schema parity check (column types, row counts must match).
- Target: ~500M rows. Verify `SELECT count(*)` matches on both sides.

### ⏳ Step 6 — Benchmark harness
Python harness that runs each of 5 queries N times on each warehouse, captures: latency p50/p95, bytes scanned, cost (Snowflake credits × $3/credit + ClickHouse Cloud rate). Output → `results/results.parquet`.

### ⏳ Step 7 — Charts + writeup
- Notebook produces 3 charts (latency bar, $/query bar, decision matrix) + architecture diagram.
- Draft 400-word LinkedIn post.
- Draft Upwork portfolio writeup.

## Pickup instructions for new sessions
1. Launch Claude Code from this directory: `cd <this folder> && claude`.
2. Confirm `/mcp` shows `snowflake √ connected`.
3. Read this file for state — start at the first ⏳ step.
4. Update this file as steps complete (✅) — keep it the single source of truth.

## Open items
- [ ] Rotate ClickHouse Cloud password before repo goes public.
- [ ] Confirm GitHub repo name: `clickhouse-vs-snowflake-githubevents`?
- [ ] Confirm GitHub username/org for repo creation.
