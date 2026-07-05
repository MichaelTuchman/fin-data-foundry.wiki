I'm adding a second page, of these.  Eventually, I will boil this down.

# 2026-06-19

## Decision

Canonical field names must be treated as a formal contract between metadata and downstream transformations.

## Rationale

AMEX transactions successfully reached `canon_long` but disappeared before `trans_analy`.

Investigation showed that the AMEX Gold layout used:

```text
date
```

### Date
2026-07-05

### Decision
Generalize the canonical transaction contract to support banks whose meaningful transaction description is not stored in a column named "Description", and to support banks that provide separate debit and credit amount columns instead of a single signed amount.

### Rationale
The Fulton National Bank export demonstrated that the canonical schema had made two implicit assumptions:

- The source column named "Description" always contained the meaningful transaction description.
- Every institution provided a single signed amount field.

Neither assumption proved to be universally true. Fulton stores the meaningful transaction text in the "Memo" column and provides separate debit and credit amount fields. Rather than introducing bank-specific SQL, the canonical schema was expanded to express these concepts explicitly through metadata.

### Lesson Learned
Canonical field names should describe the semantic role of the data within Finance Foundry, not the source institution's column names. When a new institution exposes a previously unrecognized concept, the preferred solution is to enrich the canonical contract rather than introduce source-specific logic.

instead of:

```text
transaction_date
```

The data, validation rules, and joins were all correct. The failure occurred because downstream views expected a different canonical field name.

## Lesson Learned

In a metadata-driven system, semantic mismatches can be as damaging as coding errors.

When rows disappear after `canon_long`, verify that canonical field names exactly match those expected by downstream transformations.

# 2026-06-19

## Decision

Missing metadata values must be exported as blank values rather than sentinel values.

## Rationale

The R Shiny metadata maintenance application exported missing `layout_valid_to` values as:

```text
NA
```

This caused Athena date conversion failures and complicated diagnostic queries.

## Lesson Learned

Represent missing values consistently at system boundaries.

A downstream consumer should not require special handling for sentinel values such as `NA`.

# 2026-06-19

## Decision

Historical catch-up files must use supported filename patterns.

## Rationale

The file:

```text
amh_202010_et_prior.csv
```

could not be interpreted by the file-context logic because `_et_prior` was not part of the supported filename grammar.

Renaming the file to:

```text
amh_201901_202010.csv
```

allowed the existing date-range parser to derive the correct file start and end dates.

## Lesson Learned

Avoid institution-specific filename conventions.

Historical files should be represented using existing date-range filename patterns whenever possible.

# 2026-06-19

## Decision

Header rows are permitted to survive until the final transaction construction stage.

## Rationale

AMEX files contained one header row per file:

```text
Date
Description
Amount
```

These rows appeared in `canon_long` and were initially mistaken for lost transactions.

Investigation confirmed that they were correctly removed before `trans_analy`.

## Lesson Learned

Header rows appearing in `canon_long` are not necessarily a defect.

The expected behavior is for invalid header rows to be filtered during transaction construction.

# 2026-06-19

## Decision

Institution onboarding requires metadata verification in addition to data verification.

## Rationale

The Hilton AMEX layout mapped:

```text
Card Member
```

to the canonical field:

```text
amount
```

As a result, transaction rows were dropped even though the source data was valid.

The pipeline correctly identified the problem; the metadata definition was incorrect.

## Lesson Learned

When onboarding a new institution, verify:

- filename interpretation
- layout matching
- canonical field mapping
- validation rules

before investigating transformation logic.

Many onboarding failures originate in metadata rather than code.

# 2026-06-19

## Decision

Non-canonical source fields may be preserved in metadata mappings.

## Rationale

AMEX Hilton exports contain fields such as:

```text
Card Member
Account #
```

that are not currently used by transaction analysis.

These fields can still be represented in `metadata_layout_cols` and carried through `canon_long` without affecting downstream processing.

## Lesson Learned

Canonical fields should represent analytical requirements, but source-specific fields may still be preserved to maintain traceability and support future use cases.

# 2026-06-19

## Decision

Validation metadata should preserve the original case of validation rules.

## Rationale

`canon_long` converted `validation_rule` to lowercase:

```sql
lower(trim(BOTH FROM c.validation_rule))
```

This transformed:

```text
%m/%d/%Y
```

into:

```text
%m/%d/%y
```

causing valid AMEX dates to fail validation.

## Lesson Learned

Validation types may safely be normalized for comparison purposes, but validation rules themselves are executable metadata and should not be altered during ingestion.