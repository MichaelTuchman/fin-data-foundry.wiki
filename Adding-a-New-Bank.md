# Adding a New Bank

This guide explains how to onboard a new bank into the fin-data-foundry system.

The process is entirely metadata-driven—no pipeline changes are required.

---

## Overview

To add a new bank:

1. Upload raw CSV files
2. Define metadata mappings
3. Validate ingestion
4. Query standardized output

---

## Step 1 — Upload Files

Upload CSV exports to:

```
s3://your-finance-data/raw/<bank>/
```

Example:

```
s3://your-finance-data/raw/chase/
```

The folder name becomes the `source_system`.

---

## Step 2 — Define Metadata

Add rows to `layout_cols.csv` describing the file layout.

Each row should define:

- `source_system` → bank identifier (e.g., chase)
- `layout_id` → layout version
- `effective_start_dt` / `effective_end_dt` → date range
- `column_position` → column index (1-based)
- `canonical_field` → standardized field name

Example mapping:

```
chase,CHASE_LAYOUT_A,2020-01-01,,1,transaction_date
chase,CHASE_LAYOUT_A,2020-01-01,,2,description
chase,CHASE_LAYOUT_A,2020-01-01,,3,amount
```

---

## Step 3 — Validate Raw Data

Check that files are visible:

```sql
SELECT "$path", col01
FROM finances.raw_csv
WHERE "$path" LIKE '%/chase/%'
LIMIT 20;
```

Confirm:
- rows are returned
- data appears correctly parsed

---

## Step 4 — Validate Metadata Join

Ensure metadata is being applied:

```sql
SELECT source_system, layout_id, COUNT(*)
FROM finances.stg_bank_normalized_long
WHERE source_system = 'chase'
GROUP BY source_system, layout_id;
```

If this returns rows, metadata is working.

---

## Step 5 — Query Final Output

```sql
SELECT *
FROM finances.mart_bank_transactions
WHERE source_system = 'chase'
LIMIT 50;
```

You should now see standardized transactions.

---

## Notes

- No changes to SQL pipeline are required
- Multiple layouts per bank are supported
- Layout changes over time are handled via effective dates

---
## Creating Layout Controls

Layout controls determine which layout is assigned to a file based on:

- source_system
- account_id
- file_start_dt
- file_end_dt

When creating layout controls:

1. Think in terms of file coverage periods rather than institution history.
2. Ensure every expected file period maps to exactly one layout.
3. Ensure no file period maps to zero layouts.
4. Blank layout_valid_to means "valid until further notice".

### Validation

After creating or modifying layout controls, run:

```sql
select
    source_system,
    account_id,
    file_start_dt,
    file_end_dt,
    count(*) as n
from finances.file_context
group by
    source_system,
    account_id,
    file_start_dt,
    file_end_dt
order by
    source_system,
    account_id,
    file_start_dt;
```

Review the resulting file periods and verify that each period is covered by exactly one layout control record.
```
---

## Summary

Adding a new bank consists of:

```
Upload data → Define metadata → Query output

**The pipeline automatically adapts based on metadata.**

The key insight is that layout controls are not just metadata. _They are effectively a routing table for the pipeline. A mistake there can make entire files disappear even when every downstream layer is working correctly._

