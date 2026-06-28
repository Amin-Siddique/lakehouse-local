# Lakehouse Local

Run a complete lakehouse stack locally in 30 seconds. No cloud account needed.

```bash
docker compose up
```

Open http://localhost:8888 and start writing SQL.

## What You Get

- **Apache Spark 3.5** with Delta Lake 3.0
- **SQL Editor** with autocomplete and syntax highlighting
- **Unity Catalog Mock** - test RBAC, lineage, and governance locally
- **Sample Data** - TPC-H dataset pre-loaded for learning
- **dbt Integration** - test your dbt models without cloud costs
- **Jupyter Notebooks** - for PySpark exploration

## Why?

| Problem | Lakehouse Local Solves It |
|---------|---------------------------|
| "I want to learn Databricks but it costs $$$" | Free, runs on your laptop |
| "I need to test dbt models before pushing to prod" | Full Delta Lake locally |
| "CI/CD needs a Spark environment" | Docker-based, runs in GitHub Actions |
| "I'm preparing for data engineering interviews" | Use with [data-eng-problems](https://github.com/Amin-Siddique/data-eng-problems) |

## Quick Start

### Prerequisites

- Docker Desktop (4GB+ RAM allocated)
- That's it.

### Run

```bash
# Clone the repo
git clone https://github.com/Amin-Siddique/lakehouse-local.git
cd lakehouse-local

# Start everything
docker compose up -d

# Check status
docker compose ps
```

### Access

| Service | URL | Purpose |
|---------|-----|---------|
| SQL Editor | http://localhost:8888 | Write and run SQL |
| Spark UI | http://localhost:4040 | Monitor jobs |
| Jupyter | http://localhost:8889 | PySpark notebooks |
| Catalog API | http://localhost:8080 | Unity Catalog mock |

### First Query

```sql
-- See available tables
SHOW TABLES IN samples;

-- Query TPC-H data
SELECT 
    l_shipmode,
    COUNT(*) as order_count,
    SUM(l_extendedprice) as revenue
FROM samples.tpch.lineitem
GROUP BY l_shipmode
ORDER BY revenue DESC;

-- Create your own Delta table
CREATE TABLE my_catalog.my_schema.test (
    id INT,
    name STRING,
    created_at TIMESTAMP
) USING DELTA;

INSERT INTO my_catalog.my_schema.test VALUES 
    (1, 'Alice', current_timestamp()),
    (2, 'Bob', current_timestamp());

-- Time travel works!
SELECT * FROM my_catalog.my_schema.test VERSION AS OF 0;
```

## Features

### Delta Lake

Full Delta Lake support including:
- ACID transactions
- Time travel (`VERSION AS OF`, `TIMESTAMP AS OF`)
- Schema evolution
- `OPTIMIZE` and `VACUUM`
- Change Data Feed (CDF)
- Liquid clustering (Delta 3.0+)

### Unity Catalog Mock

Test governance features locally:

```sql
-- Create catalog and schema
CREATE CATALOG IF NOT EXISTS dev;
CREATE SCHEMA IF NOT EXISTS dev.bronze;

-- Grant permissions (mock - for testing workflows)
GRANT SELECT ON TABLE dev.bronze.orders TO `analyst@company.com`;

-- View lineage
SELECT * FROM system.access.table_lineage 
WHERE target_table = 'dev.bronze.orders';
```

### dbt Integration

```bash
# In your dbt project, set profile to use local lakehouse
# profiles.yml
lakehouse_local:
  target: dev
  outputs:
    dev:
      type: spark
      method: http
      host: localhost
      port: 10000
      schema: dev
      
# Run dbt
dbt run --profiles-dir .
```

### Sample Data

Pre-loaded datasets for learning:

| Dataset | Tables | Size | Use Case |
|---------|--------|------|----------|
| TPC-H | 8 tables | ~1GB | Analytics queries |
| NYC Taxi | 1 table | ~100MB | Time series |
| E-commerce | 5 tables | ~50MB | Star schema practice |

## Interview Practice Mode

```bash
# Start with interview problems loaded
docker compose --profile interview up -d
```

Access http://localhost:8888/problems for curated data engineering challenges:

1. **Fix the Skewed Join** - Optimize a join with 100:1 data skew
2. **Incremental Load** - Build an incremental pipeline with watermarks
3. **SCD Type 2** - Implement slowly changing dimensions
4. **Data Quality** - Find and fix data quality issues
5. **Optimize Query** - Make a query 10x faster

Each problem includes:
- Problem statement
- Pre-loaded test data
- Expected output
- Hints
- Solution

## Configuration

### Resource Limits

Edit `docker-compose.yml` to adjust resources:

```yaml
services:
  spark:
    deploy:
      resources:
        limits:
          memory: 4G  # Increase for larger datasets
          cpus: '2'
```

### Persistent Storage

Data persists in Docker volumes by default. To reset:

```bash
docker compose down -v  # Removes all data
docker compose up -d
```

### Custom Data

Mount your own data:

```yaml
# docker-compose.override.yml
services:
  spark:
    volumes:
      - ./my-data:/opt/spark/data/custom
```

Then query it:

```sql
CREATE TABLE my_catalog.raw.custom_data
USING DELTA
AS SELECT * FROM parquet.`/opt/spark/data/custom/`;
```

## Roadmap

- [x] Core Spark + Delta Lake
- [x] SQL Editor UI
- [x] Sample datasets
- [ ] Full Unity Catalog mock (row-level security, column masking)
- [ ] dbt adapter with local testing
- [ ] GitHub Actions integration
- [ ] VS Code extension
- [ ] Interview problem bank (50+ problems)
- [ ] Leaderboard for interview mode

## Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).

Especially looking for:
- Interview problems with solutions
- Sample datasets
- dbt integration improvements
- UI enhancements

## License

Apache 2.0 - see [LICENSE](LICENSE).

---

Built by [Amin Siddique](https://github.com/Amin-Siddique) | Star this repo if it helps you!
