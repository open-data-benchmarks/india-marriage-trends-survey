# India Marriage & Demographic Trends Survey Dataset

> Sociological survey covering regional demographics, education, urban/rural splits, and marriage patterns — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-10,000-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`10,000` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/india-marriage-trends-survey/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `marriage_data_india.parquet` | 10,000 | 0.05 MB | [Download Parquet](https://github.com/open-data-benchmarks/india-marriage-trends-survey/re |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `marriage_data_india.parquet` | 10,000 | 0.05 MB | ID, Marriage_Type, Age_at_Marriage, Gender, Education_Level |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/india-marriage-trends-survey/releases/download/v2026.12/marriage_data_india.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("marriage_data_india.parquet")
```

## Schema Preview (`marriage_data_india.parquet`)

| Column | Parquet Type |
| --- | --- |
| `ID` | `VARCHAR` |
| `Marriage_Type` | `VARCHAR` |
| `Age_at_Marriage` | `VARCHAR` |
| `Gender` | `VARCHAR` |
| `Education_Level` | `VARCHAR` |
| `Caste_Match` | `VARCHAR` |
| `Religion` | `VARCHAR` |
| `Parental_Approval` | `VARCHAR` |
| `Urban_Rural` | `VARCHAR` |
| `Dowry_Exchanged` | `VARCHAR` |
| `Marital_Satisfaction` | `VARCHAR` |
| `Divorce_Status` | `VARCHAR` |
| `Children_Count` | `VARCHAR` |
| `Income_Level` | `VARCHAR` |
| `Years_Since_Marriage` | `VARCHAR` |
| `Spouse_Working` | `VARCHAR` |
| `Inter-Caste` | `VARCHAR` |
| `Inter-Religion` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-indmar-d&utm_source=github&utm_medium=dataset&utm_campaign=india-marriage-trends-survey) for structured `reddit` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset ak0212/marriage-trends-in-india-love-vs-arranged and original public platform records) and enriched with reproducible refresh tooling._
