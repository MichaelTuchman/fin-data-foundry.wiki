Once your metadata for account, layout, and layout columns are uploaded to your S3 finances bucket, you may begin uploading data.  When doing so, you must obey naming conventions for putting dates in filenames.   The system uses this information to find the appropriate layout for each date, NOT the data in the file.   This is to avoid a circular dependency that we don't know where the date will be in the file  yet.

# File Name Date Parsing

## Purpose

Financial Foundry uses file names to derive the date range covered by a raw CSV file.

This allows layout selection to happen before transaction columns are interpreted.

The system should not rely on transaction dates inside the file to determine the applicable layout.

---

## Core Rule

Each raw file name should contain enough date information to infer a file coverage period:

```text
file_start_yyyymm
file_end_yyyymm
```

These values are derived from the file name.

---

## Supported File Name Date Patterns

### Single Month

Example:

```text
wf_202501.csv
```

Interpretation:

```text
file_start_yyyymm = 202501
file_end_yyyymm   = 202501
```

---

### Month Range

Example:

```text
fulton_2025_01_2026_01.csv
```

Interpretation:

```text
file_start_yyyymm = 202501
file_end_yyyymm   = 202601
```

---

### Full Year

Example:

```text
wf_2025.csv
```

Interpretation:

```text
file_start_yyyymm = 202501
file_end_yyyymm   = 202512
```

---

### Quarter

Example:

```text
wf_2025_Q1.csv
```

Interpretation:

```text
file_start_yyyymm = 202501
file_end_yyyymm   = 202503
```

Quarter mappings:

| Quarter | Start Month | End Month |
|---|---:|---:|
| Q1 | 01 | 03 |
| Q2 | 04 | 06 |
| Q3 | 07 | 09 |
| Q4 | 10 | 12 |

Examples:

```text
wf_2025_Q2.csv → 202504 to 202506
wf_2025_Q3.csv → 202507 to 202509
wf_2025_Q4.csv → 202510 to 202512
```

---

## Design Principle

File date parsing is part of file context.

It should happen before layout selection and before column interpretation.

The intended flow is:

```text
raw file path
    ↓
infer source_system and account_id
    ↓
parse file_start_yyyymm and file_end_yyyymm
    ↓
select applicable layout
    ↓
apply layout column mappings
    ↓
create canonical transaction records
```

---

## Notes

Single-month files do not need to repeat the month twice.

This is valid:

```text
wf_202501.csv
```

This is not required:

```text
wf_202501_202501.csv
```


The system should normalize both forms internally.

## Fallback Rule

If a file name does not contain a recognizable year, month, quarter, or date range, Financial Foundry may fall back to assuming that `col01` contains a transaction date.

This fallback exists only for legacy or irregular files. New files should include date information in the file name whenever possible.