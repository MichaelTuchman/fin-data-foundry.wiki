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

## Decision

Treat file-level metadata (such as source system, account ID, and date range) as a responsibility of `vw_raw_csv_file_context`.

Downstream views should consume these derived fields and should not reference `$path` directly.

## Rationale

The introduction of additional views and joins exposed a hidden assumption in the design: `$path` belongs to a specific underlying table, not to the logical row after multiple datasets have been combined.

As the pipeline grew more complex, references to `$path` became ambiguous, causing query failures and creating tight coupling between downstream logic and physical file storage details.

By extracting file metadata once and exposing it as ordinary columns, downstream views become independent of S3 implementation details and can operate on business concepts rather than file paths.

## Lesson Learned

Physical storage metadata should be translated into business metadata at the earliest practical layer.

A fact should have a single owner. Once information has been derived from `$path`, all subsequent processing should use the derived columns rather than re-interpreting the file path.

This reduces ambiguity, prevents duplicated logic, and makes the pipeline more resilient as additional views and joins are introduced.

## Decision

Introduce dedicated layers to isolate system-generated metadata before deriving business context.

The pipeline now separates:

- `raw_boundary` for Athena-generated metadata (`source_file_path`)
- `raw_serial` for temporary row serialization (`raw_row_serial`)

before any file naming conventions are interpreted.

## Rationale

`source_file_path` and `raw_row_serial` are implementation details of the ingestion process. They are useful for identifying files and preserving row identity during transformations, but they are not business concepts.

By isolating these fields early, subsequent layers can operate on business-oriented concepts derived from the file naming convention:

- `source_system`
- `account_id`
- `file_start_dt`
- `file_end_dt`

As a result, layout resolution is based on business metadata rather than Athena-specific metadata or transformation mechanics.

## Lesson Learned

Separate technical metadata from business metadata as early as possible.

System-generated identifiers such as file paths and temporary row serializations should be resolved in dedicated boundary layers. Downstream logic should operate on business concepts whenever possible.

This creates cleaner layer responsibilities, reduces coupling to Athena-specific behavior, and makes the layout resolution process easier to understand and maintain.

# June 6 through June 11

# Decision

## Layout Selection and Layout Definition Are Separate Responsibilities

### Rationale

We originally used metadata_layouts to determine both what a layout was and when it should be applied.

As the system matured, it became clear that these are different concerns. One metadata structure determines which layout applies to a file, while another defines what each column means.

### Lesson Learned

A metadata object should have a single responsibility. Selecting a layout and defining a layout are different responsibilities and should be represented separately.

# Decision

## Key Metadata by Source System and Account

### Rationale

Layout behavior was initially associated primarily with source systems. As additional accounts were introduced, it became apparent that accounts from the same institution could evolve independently.

### Lesson Learned

When metadata varies at the account level, account identity must be part of the metadata key. Do not assume all accounts from the same source system behave identically.

# Decision

## Introduce Validation Type and Validation Rule

### Rationale

Regular expressions were originally used for all validation tasks, including dates. Date validation exposed a mismatch because date formats are not naturally expressed as regular expressions.

### Lesson Learned

Different kinds of validation should not be forced into the same representation. Metadata should describe the type of validation being performed, not just the validation rule itself.

# Decision

## Preserve Regular Expressions as a Validation Mechanism

### Rationale

Date formats motivated the introduction of validation_type, but many fields are still naturally expressed using regular expressions.

### Lesson Learned

New abstractions should extend existing capabilities rather than replace them prematurely. Preserve simple mechanisms until there is a clear reason to retire them.

# Decision

## Make Canonical Long the Validation Layer

### Rationale

Validation logic was beginning to appear in multiple places. The long representation is the first layer where raw values and metadata meet.

### Lesson Learned

Validation should occur at the earliest layer that possesses both the raw data and the metadata required to interpret it.

# Decision

## Propagate Context Through the Pipeline

### Rationale

Attributes such as source_system, account_id, account_type, institution, and layout_id become increasingly valuable downstream.

### Lesson Learned

Context is inexpensive to carry forward and expensive to reconstruct later. Preserve useful metadata throughout the pipeline whenever practical.

# Decision

## Metadata Is Data, Not Code

### Rationale

As metadata editing became more frequent, requiring Git commits for every metadata change became cumbersome. Metadata increasingly behaved like operational configuration rather than application source code.

### Lesson Learned

Store system behavior in source control, but allow operational metadata to evolve independently when appropriate.

# Decision

## Prioritize Traceability Over Auditability

### Rationale

The immediate requirement is to explain how a transaction was interpreted, transformed, and analyzed. Tracking every metadata edit provides less value than tracing the lineage of a transaction.

### Lesson Learned

Build observability for business outcomes before building audit trails for administrative actions.

# Decision

## Validation Terminology Should Reflect Intent

### Rationale

Names such as expected_pattern and row_pattern_passed became misleading once non-regex validation methods were introduced.

### Lesson Learned

Metadata names should describe business meaning rather than implementation details.

# Decision

## The Effort Required to Understand a Value Should Not Grow Linearly With the Number of Transformations

### Rationale

Repeated debugging sessions exposed how difficult it was to determine why a value appeared in its final form.

### Lesson Learned

Observability is a first-class requirement. Every transformation layer should make it easier—not harder—to explain the origin and interpretation of a value.

# 2026-06-14

## Decision

Account identity is defined by the S3 directory structure:

(source_system, account_id)

where:

raw/wf/jc/
raw/bhg/mc/
raw/jtb/mc/

produces:

wf,jc
bhg,mc
jtb,mc

Metadata tables must use the same business keys as those derived from file_context.

## Rationale

A significant amount of debugging effort was spent investigating layout matching failures that ultimately stemmed from inconsistent interpretations of account_id.

Some metadata assumed values such as:

bhg_mc
jtb_mc

while file_context derived:

mc

from the S3 path structure.

The pipeline behaved correctly, but joins failed because different layers assigned different meanings to the same key.

## Lesson Learned

Business keys must have a single declared meaning throughout the system.

When a key is derived from file paths, metadata must conform to the derived value rather than introducing alternative representations.


# 2026-06-14

## Decision

Blank layout_valid_to represents an open-ended validity period.

The layout remains valid until explicitly superseded.

## Rationale

The original implementation interpreted a blank layout_valid_to as current_date.

This caused JTB files to disappear from layout_match because the file's derived coverage period extended beyond the day the query was executed.

The metadata meaning and SQL implementation had diverged.

## Lesson Learned

Metadata semantics must be implemented directly.

If a blank value has business meaning, express that meaning explicitly rather than approximating it with a surrogate value.


# 2026-06-14

## Decision

file_context is the primary observability layer for row omission defects.

## Rationale

Missing rows initially appeared to be problems in layout matching and downstream transformations.

By examining file_context grouped by source_system, account_id, file_start_dt, and file_end_dt, the causes became visible:

- BHG rows disappeared due to S3 path changes.
- WF rows disappeared due to layout validity boundaries.
- JTB rows disappeared due to interpretation of open-ended dates.

The downstream layers were only reflecting omissions that had already occurred.

## Lesson Learned

When row counts do not reconcile, begin investigation at file_context.

It is the first layer where file discovery, account identity, and file date interpretation become visible and explainable.

## Decision

Layout controls are assigned based on file coverage periods, not historical knowledge of when a bank introduced a format.

## Rationale

A historical catch-up file spanning many years failed layout matching even though the underlying file structure was compatible with the layout.

The problem was not the layout itself but the validity boundaries used to select it.

## Lesson Learned

When creating layout controls, think in terms of:

"What file date ranges should use this layout?"

rather than:

"When did the institution introduce this layout?"

# Discovering the Requirements that we did not state up front:

None of these were obvious on day 1:

* Layouts change over time.
* Files can cover a month, quarter, year, or arbitrary date range.
* Account identity is encoded in S3 paths.
* Historical catch-up files exist.
* Blank end dates have business meaning.
* Header rows will coexist with data rows.
* Regex validation must be metadata-driven.
* Observability must exist at every layer.
* The system must explain omissions, not leave us to play detective. 
