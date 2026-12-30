---
layout: post
title: "Harmonizing Three City APIs Into One Databricks Medallion Pipeline"
date: 2026-12-29
categories: [databricks, data-engineering]
---

Most portfolio tutorials start with a single clean CSV. Real-world data engineering looks more like **three different municipal portals, three different date formats, and incomplete fields you have to handle honestly.**

Here's what I built — and learned — while unifying live open data from **Vancouver, Surrey, and Burnaby** using **Databricks Serverless, Delta Lake, and Asset Bundles (`databricks.yml`)**.

## 1. Two completely different API patterns
- **City of Vancouver** uses **Opendatasoft Explore v2.1** (JSON export endpoints) covering building permits (53K+ rows), business licences (208K+ rows), and 22 local area polygons.
- **City of Surrey** and **City of Burnaby** use **ArcGIS REST FeatureServer / MapServer** endpoints with `resultOffset` / `resultRecordCount` pagination (`maxRecordCount` between 1,000 and 2,000).

Writing one small shared Python module (`ingestion_utils.py`) with retry/backoff, explicit Spark `StructType` schemas, and unified audit logging (`metro_ingestion_audit`) kept all four Bronze notebooks concise and reliable.

## 2. Three date formats in one Silver table
- **Vancouver:** ISO `YYYY-MM-DD`
- **Surrey permits:** Compact string `YYYYMMDD` (e.g., `20261207`)
- **Burnaby licences:** Unix epoch milliseconds (e.g., `1775026800000`)

Standardizing all three inside Bronze/Silver meant downstream Gold queries stay simple and bug-free.

## 3. Data honesty beats guessing
Two choices I'm glad I made:
- **`NULL` ≠ `0` for `dwelling_units`:** Surrey publishes `DwellingUnits` on building permits; Vancouver does not. Keeping Vancouver `NULL` prevents silently skewing unit totals.
- **`MERGE` vs. `SNAPSHOT_REPLACE`:** Surrey's permit API only exposes a rolling recent window (~2.3K rows), so `MERGE INTO` preserves historical permits as daily runs accumulate. Meanwhile, Surrey's business directory has no status column, so `SNAPSHOT_REPLACE` with a SHA-256 `record_hash` prevents closed businesses from lingering forever as "active."

## 4. Turning tables into something useful
Beyond a Databricks dashboard, I added an automated task (`gold_recent_leads`) to the 7-task daily Asset Bundle DAG. Every morning at 07:00 UTC, it produces a clean HTML + CSV digest of newly issued commercial TI, multiplex, and demolition permits — **~198 high-value leads (~$532M declared value)** in a 30-day window.

Code: [databricks-medallion-margin-audit](https://github.com/omhjog-prog/databricks-medallion-margin-audit)
