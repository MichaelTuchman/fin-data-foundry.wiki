# Troubleshooting

## Symptom: Rows appear in `file_context` but do not appear in `layout_match`

### Possible Causes

- Missing row in `metadata_layout_controls`
- `layout_valid_from` / `layout_valid_to` do not cover the file date range
- Unsupported filename pattern prevents correct date derivation

### Examples

```text
amh_202010_et_prior.csv
```

was not recognized by the file-context parser.

Renaming to:

```text
amh_201901_202010.csv
```

allowed the existing date-range parser to determine the correct file dates.

### Diagnostic Queries

Compare counts between:

```text
file_context
layout_match
```

and verify:

```text
source_system
account_id
layout_valid_from
layout_valid_to
file_start_dt
file_end_dt
```

---

## Symptom: Rows appear in `layout_match` but disappear before `trans_analy`

### Possible Causes

- Invalid canonical field names
- Missing required fields
- Validation failures

### Examples

AMEX Gold metadata used:

```text
date
```

instead of:

```text
transaction_date
```

As a result, rows reached `canon_long` but could not be constructed into transactions.

### Diagnostic Queries

Inspect:

```text
metadata_layout_cols
```

Verify canonical fields match expected names:

```text
transaction_date
description
amount
check_number
status
```

---

## Symptom: Valid dates fail validation

### Possible Causes

- Incorrect validation rule
- Validation rule altered during normalization
- Date parsing logic defect

### Examples

The validation rule:

```text
%m/%d/%Y
```

was converted to:

```text
%m/%d/%y
```

by:

```sql
lower(validation_rule)
```

causing valid dates such as:

```text
01/01/2024
```

to fail validation.

### Diagnostic Queries

Inspect:

```text
validation_type
validation_rule
raw_value
validation_passed
```

for affected rows.

---

## Symptom: Description fields fail validation unexpectedly

### Possible Causes

- Blank validation metadata treated as failure
- Validation CASE statement does not correctly handle null or blank validation types

### Examples

Descriptions such as:

```text
KINDLE SVCS...
WIZARD101...
AMERICAN AIRLINES...
```

failed validation despite having no validation rule.

### Diagnostic Queries

Review:

```text
validation_type
validation_rule
```

for description fields and verify blank validation metadata defaults to pass.

---

## Symptom: Rows disappear during institution onboarding

### Possible Causes

- Incorrect column mappings
- Wrong canonical field assignment
- Invalid layout metadata

### Examples

AMEX Hilton metadata mapped:

```text
Card Member
```

to:

```text
amount
```

instead of mapping:

```text
Amount
```

to:

```text
amount
```

Result:

```text
amount = MICHAEL F TUCHMAN
```

and all rows failed validation.

### Diagnostic Queries

Inspect source columns in:

```text
layout_match
```

and compare against:

```text
metadata_layout_cols
```

---

## Symptom: Header rows appear in transaction processing

### Possible Causes

- Header rows treated as data during ingestion

### Examples

```text
Date
Description
Amount
```

appearing in `canon_long`.

### Expected Behavior

Header rows may survive through:

```text
raw_csv
file_context
layout_match
canon_long
```

and should be removed naturally before:

```text
trans_analy
```

because required-field validation fails.

### Diagnostic Queries

Look for:

```text
transaction_date = Date
description      = Description
amount           = Amount
```

Rows matching this pattern are usually header rows.

---

## Symptom: Rows appear duplicated

### Possible Causes

- Legitimate business duplicates
- Multiple purchases with identical business attributes

### Examples

Two airline tickets purchased simultaneously may have identical:

```text
transaction_date
description
amount
```

while representing separate transactions.

### Important

Do not treat:

```text
transaction_date
description
amount
```

as a transaction key.

Transaction identity is preserved using source-row provenance.

### Diagnostic Queries

Group by:

```text
transaction_date
description
amount
```

to identify possible duplicates, but do not automatically collapse them.

---

## Symptom: Metadata queries fail with date conversion errors

### Possible Causes

- Sentinel values used instead of missing values

### Examples

```text
NA
```

stored in:

```text
layout_valid_to
```

causes:

```text
Value cannot be cast to date
```

errors.

### Resolution

Use blank values for missing metadata.

Do not use:

```text
NA
N/A
UNKNOWN
```

as substitutes for null.

---

## Symptom: New institution requires extensive debugging

### Possible Causes

- Metadata defects rather than code defects

### Recommended Onboarding Checklist

Verify:

- filename format
- file date derivation
- layout matching
- canonical field mappings
- validation types
- validation rules
- required flags

before investigating transformation logic.

### Lesson Learned

Most onboarding failures originate in metadata configuration rather than processing code.