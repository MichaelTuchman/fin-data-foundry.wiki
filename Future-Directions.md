### Metadata Bootstrapper

A planned extension is a metadata bootstrapper that scans uploaded bank CSV files and generates a first-draft `layout_cols.csv`.

The bootstrapper would profile column patterns, detect likely dates, amounts, descriptions, and account fields, then propose layout metadata for review.

This would make onboarding new banks faster while keeping humans in control of the final metadata.

create metadata_transactions_analysis.csv as the Finance Foundry equivalent of define.xml. This table will define final variables, types, labels, derivations, and expected business semantics. The SQL views should eventually be generated or validated from this metadata, rather than hand-coded.

TRANSACTIONS
  transaction_date : date
  description      : varchar
  amount_reported  : decimal(18,2)
  amount           : decimal(18,2), derived using account_type
  account_type     : asset/liability