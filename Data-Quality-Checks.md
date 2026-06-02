# Finance Foundry - Metadata and Data Quality Checks

## Purpose

These checks should be run before a layout is promoted to approved status and periodically as part of pipeline validation. The goal is to catch metadata errors, file naming issues, data quality problems, and pipeline integrity issues before they affect transaction processing.

---

# 1. Layout Metadata Checks

## Duplicate Canonical Field Assignments

A layout should not map the same canonical field more than once.

Unique key:

- source_system
- layout_id
- effective_start_dt
- canonical_field

Example failure:

| canonical_field | column_position |
|----------------|----------------|
| amount | 4 |
| amount | 7 |

---

## Duplicate Column Positions

A physical column should only have one meaning.

Unique key:

- source_system
- layout_id
- effective_start_dt
- column_position

---

## Overlapping Effective Dates

Two layouts for the same source/account combination should never be active for the same file period.

Example:

| layout | start_dt | end_dt |
|----------|------------|------------|
| WF_LAYOUT_A | 2024-01-01 | 2026-01-01 |
| WF_LAYOUT_B | 2025-06-01 | 9999-12-31 |

These layouts overlap and should be rejected.

---

## Missing Required Canonical Fields

Every layout must contain the minimum required fields.

Current candidates:

- transaction_date
- description
- amount

Additional fields may become required in future versions.

---

## Invalid Canonical Field Names

Reject any canonical field not present in the approved vocabulary.

Examples of invalid values:

- trans_date
- amt
- money

Examples of valid values:

- transaction_date
- amount

---

## Invalid Regular Expressions

Every regex stored in metadata should compile successfully.

Example failure:

    target of repeat operator not specified

No layout should be promoted if any regex fails compilation.

---

## Active Layout Count

For any source/account/month combination:

Expected:

    count(active_layouts) = 1

Failures:

    count(active_layouts) = 0
    count(active_layouts) > 1

---

# 2. File Naming Checks

## Source Matches File Name

Example:

    raw/bhg/bhg_mc/bhg_202101.csv

The filename prefix should match the source folder.

Valid:

    bhg_202101.csv

Invalid:

    wellsfargo_202101.csv

---

## File Month Is Parsable

Verify that YYYYMM exists and is valid.

Valid:

    bhg_202101.csv

Invalid:

    bhg_january.csv
    bhg_202113.csv

---

## Account Folder Exists

Expected structure:

    raw/
      source/
        account_id/
          source_yyyymm.csv

All three levels must exist.

---

# 3. Raw Data Checks

## Header Row Detection

Detect rows that appear to contain column names rather than transaction data.

Examples:

    Date
    Description
    Amount

---

## Blank Row Detection

Identify rows where all columns are empty.

---

## Column Count Consistency

Within a file, the number of columns should remain reasonably consistent.

Large deviations should be flagged.

---

## Required Field Presence

After layout application:

- transaction_date
- description
- amount

should not all be null.

Rows missing all required fields should be rejected.

---

# 4. Canonical Transaction Checks

## Date Parse Success

Every transaction_date should parse successfully.

Failed parses should be flagged.

---

## Amount Parse Success

Amounts should convert cleanly to:

    decimal(18,2)

Failed conversions should be flagged.

---

## Future Date Detection

Flag transactions dated significantly in the future.

---

## Extremely Old Date Detection

Flag suspicious dates such as:

    1900-01-01
    1800-01-01

Useful for detecting sentinel values and metadata errors.

---

## Suspicious Amount Detection

Examples:

    999999999.99
    -999999999.99

Not necessarily invalid, but worthy of review.

---

# 5. Pipeline Integrity Checks

## Orphan Files

Files exist in raw storage but no matching layout can be found.

These files cannot be processed.

---

## Orphan Layouts

Layouts exist but do not match any files.

May indicate obsolete metadata.

---

## Multiple Layouts Selected

For a given file:

    count(selected_layouts) > 1

Should never occur.

---

## No Layout Selected

For a given file:

    count(selected_layouts) = 0

Should never occur.

---

## Layout Table Contamination

Validate table contents before use.

Expected:

### layout

Contains one row per layout definition.

### layout_cols

Contains one row per column definition.

Examples of contamination:

- layout rows loaded into layout_cols
- layout_cols rows loaded into layout

This check would have caught the accidental upload of layout_cols data into the layout table.

---

# Priority Checks

The following checks should be implemented first:

1. Overlapping Effective Dates
2. Active Layout Count
3. Missing Required Canonical Fields
4. Orphan Files
5. Invalid Regex Compilation
6. Layout Table Contamination

These checks eliminate the majority of catastrophic metadata failures discovered during initial Finance Foundry development.

---

# Future Enhancements

Potential future checks:

- Duplicate transaction detection
- Merchant normalization coverage metrics
- Classification rule conflicts
- Source/account registration validation
- Metadata version consistency
- Automated layout certification reports
- AI-generated layout review recommendations