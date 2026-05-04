# Architecture

## Overview

fin-data-foundry is built on a simple but powerful idea:

> Separate data ingestion from data interpretation.

Raw financial data is ingested without assumptions, and metadata defines how it should be transformed into a standardized format.

---

## Core Data Flow

```
S3 (raw CSV files)
    ↓
raw_csv (all columns as STRING)
    ↓
source_system (derived from file path)
    ↓
layout_cols (metadata)
    ↓
normalized views
    ↓
mart_bank_transactions (final output)
```

---

## Key Components

### 1. Raw Table (`raw_csv`)

- Reads all CSV files from a single S3 prefix
- All columns are defined as STRING
- No schema assumptions are made
- Supports multiple banks and formats simultaneously

---

### 2. Source System Identification

The source system is derived from the S3 path:

```sql
regexp_extract("$path", 'raw/([^/]+)/', 1)
```

Example:

```
raw/wf/file.csv → wf
```

---

### 3. Metadata Table (`layout_cols`)

The metadata layer defines how raw data is interpreted.

Key fields include:

- `source_system` – identifies the bank
- `layout_id` – version of the layout
- `effective_start_dt` / `effective_end_dt` – control layout selection
- `column_position` – maps raw columns
- `canonical_field` – standardized field name

---

### 4. Layout Selection

Layouts are applied using effective date ranges:

```
effective_start_dt ≤ file_date < effective_end_dt
```

- NULL start date → unbounded past
- NULL end date → current layout

---

### 5. Transformation Layer (Views)

Views are used to:

- remove header rows
- assign row identifiers
- unpivot column data
- apply metadata mappings
- reshape data into canonical form

All transformations are performed at query time (schema-on-read).

---

### 6. Final Output (`mart_bank_transactions`)

The final view provides a standardized transaction dataset:

- consistent field names
- typed values (dates, amounts)
- normalized structure across all sources

Only sources with defined metadata are included.

---

## Design Principles

### Schema-on-Read

No assumptions are made at ingestion. Structure is applied dynamically using metadata.

---

### Metadata-Driven Logic

All transformation rules are defined in data, not code.

---

### Single Pipeline

All sources are processed through one unified pipeline.

---

### Forward Compatibility

New banks and new formats can be added without modifying the pipeline.

---

## Summary

fin-data-foundry transforms:

```
raw, inconsistent CSV data
```

into:

```
a clean, unified transaction dataset
```

using metadata as the control layer.
