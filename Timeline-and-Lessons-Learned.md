# 2026-05-31

## Decision

Resolved a circular dependency between layout selection and data interpretation.

All source files must include a date in the filename so that layouts can be selected before any file contents are examined.

## Rationale

Layout selection requires contextual information that must be available before the layout itself can be applied. Using filename dates allows layout resolution to occur without inspecting the data.

## Lesson Learned

Metadata required to interpret data must be available before interpretation begins.

## Process lesson Learned

When a new idea appears,
decide whether it is required for the current milestone.
If not, record it and keep moving.

---

# 2026-05-31

## Decision

Removed the `active` flag from layout metadata.

## Rationale

Layout validity is fully described by:

- `effective_start_dt`
- `effective_end_dt`

Maintaining an additional `active` flag duplicates information and creates opportunities for inconsistency.

## Lesson Learned

Do not store the same fact twice.

This has become a recurring architectural principle throughout the project.

---

# 2026-06-01

## Decision

Adopted a schema-on-read architecture rather than bank-specific ingestion pipelines.

## Original Direction

Separate ingestion logic for each institution:

- Wells Fargo parser
- Chase parser
- Discover parser
- etc.

## Final Direction

A generic ingestion layer:

text
raw_csv
(col01-col10)

Combined with metadata-driven interpretation.

## Rationale

Preserving source data in a generic format reduces complexity, minimizes bank-specific code, and allows new institutions to be onboarded through metadata rather than software changes.

## Lesson Learned

Preserve information first. Interpret it later.

This may be the most important architectural decision in the project.

# 2026-06-03
## Decision

Deferred household-level financial semantics from the transaction normalization layer.

## Rationale

Questions such as:

expense versus transfer
liability sign inversion
payment matching
household cash flow

depend on business interpretation rather than source data normalization.

These concerns belong in a reporting or analysis layer, not in transaction ingestion.

## Lesson Learned

When a proposed change alters business meaning, first determine which layer owns that meaning. Only then modify the code.

# 2026-06-06

## Lesson Learned
Hidden engine metadata should be captured once at the ingestion boundary and converted into normal data before any downstream transformation logic.
