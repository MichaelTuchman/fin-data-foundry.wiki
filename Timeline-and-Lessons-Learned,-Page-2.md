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

---
## 07-05-26

### Decision
Generalize the canonical transaction contract to support institutions that store the meaningful transaction description in a column other than "Description."

### Rationale
Fulton Bank stores the meaningful transaction text in the `Memo` column, while its `Description` column contains a bank-generated transaction classification (for example, `WITHDRAWAL` or `POS PUR`).

The canonical field `description` was redefined to mean the meaningful transaction description regardless of the source column name. A new canonical field, `source_transaction_type`, was introduced to preserve bank-generated transaction classifications.

### Lesson Learned
Canonical field names describe semantic meaning, not source column names.

---
### Decision
Extend the canonical schema to support separate debit and credit amount columns.

### Rationale
Fulton exports separate `Amount Debit` and `Amount Credit` columns instead of a single signed amount.

The canonical schema was expanded with `debit_amount` and `credit_amount` while preserving compatibility with layouts that provide a single signed `amount`.

### Lesson Learned
New source layouts should be accommodated by extending the canonical contract rather than introducing bank-specific SQL.

---

### Decision
Add `debit_amount_convention` to `metadata_layout_controls`.

### Rationale
Institutions may represent debit amounts using different sign conventions. Fulton exports debit amounts as negative values, while other institutions may export them as positive values.

The debit sign convention is therefore a property of the layout rather than the account itself.

### Lesson Learned
File interpretation rules belong in `metadata_layout_controls`. Account metadata describes the account, while layout metadata describes how to interpret a particular file layout.

---

### Decision
Continue separating lexical cleaning from semantic normalization.

### Rationale
Bank-generated phrases such as `POS PUR`, `REGION 1 POS`, and similar tokens have semantic meaning and should not be removed during deterministic cleaning. They belong in the semantic normalization stage after transaction typing.

### Lesson Learned
Lexical cleanup should remain deterministic and metadata-independent. Semantic interpretation should occur only after transaction typing.

---

### Decision
Defer implementation of metadata-driven semantic normalization.

### Rationale
Athena SQL is well suited for deterministic transformations but becomes cumbersome for ordered, metadata-driven normalization rules involving multiple regular-expression replacements.

### Lesson Learned
Not every capability belongs in the SQL pipeline. A future metadata-driven normalization engine may be better implemented in R or Python while preserving Athena as the canonical ingestion and typing pipeline.

---

### Decision
Reserve canonical field names.

### Rationale
Fulton demonstrated that source column names cannot be assumed to correspond to canonical meanings.

Reserved canonical field names define the semantic contract of Finance Foundry and are independent of the names used by individual financial institutions.

### Lesson Learned
Users map source columns to canonical meanings. Source column names should never determine canonical semantics.

---

### Decision
Treat metadata schema evolution as an extension of the Finance Foundry contract.

### Rationale
Supporting Fulton required extending the metadata schema rather than introducing institution-specific SQL. New concepts such as `debit_amount`, `credit_amount`, `source_transaction_type`, and `debit_amount_convention` became explicit parts of the canonical contract.

### Lesson Learned
Extending the metadata schema is a normal part of evolving the Finance Foundry contract. New concepts should be introduced deliberately, documented, and expressed through metadata whenever possible.
