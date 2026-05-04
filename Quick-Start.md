# Quick Start

This guide walks through the minimal setup required to ingest and query financial data.

---

## 1. Create S3 Structure

```
s3://your-finance-data/
raw/
    _bank1
    _bank2
    .
    .
    .

metadata/
```

---

## 2. Upload Data

- Upload bank CSV files to:
```
raw/<bank>/
```

---


## 3. Upload Metadata
-upload 
`metadata/layout_cols.csv`

This defines how raw columns map to standardized fields.  (A page outlining this will be built shortly)


This defines how raw columns map to standardized fields.

---

## 4. Create Raw Table

Run:

```sql
CREATE EXTERNAL TABLE finances.raw_csv (
    col01 string,
    col02 string,
    col03 string,
    col04 string,
    col05 string,
    col06 string,
    col07 string,
    col08 string,
    col09 string,
    col10 string
)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.OpenCSVSerde'
LOCATION 's3://your-finance-data/raw/';
```

This is NOT a mistake - we should be pointing to the raw data, not any particular bank.  This removes the need for too many UNION queries.

---

## 5. Verify Ingestion
```sql
SELECT "$path", col01
FROM finances.raw_csv
LIMIT 20;
```
----

## 6. Query your standardized output. 

You now have a unified transaction dataset.

