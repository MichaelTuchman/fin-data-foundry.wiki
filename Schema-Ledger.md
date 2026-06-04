| Object | Grain | Key Columns | Carries Account Metadata? | Notes |
|---|---|---|---|---|
| raw_csv | one raw file row | source_path, source_row_number | no | raw col01-col10 |
| vw_raw_csv_file_context | one raw file row | source_path, source_row_number | should be yes | should join accounts |
| layout_cols | one metadata field per layout column | source_system, layout_id, column_position | no | maps column position to canonical field |
| vw_transactions_canonical_long | one canonical field per transaction row | source_path, source_row_number, canonical_field | should be yes | should carry account metadata |
| vw_transactions_wide | one transaction row | source_path, source_row_number | should be yes | pivots long to wide |
| vw_transactions_analysis | one transaction row | source_path, source_row_number | yes | typed dates/amounts and sign normalization |