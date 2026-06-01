# Environment Configuration

## S3 Bucket Names

Current Athena DDL files contain hardcoded S3 locations such as:

```sql
LOCATION 's3://mftfinances/metadata/layouts/'
```

These locations reflect the author's current AWS environment and should be considered deployment-specific configuration rather than part of the Financial Foundry architecture.

Future versions of Financial Foundry may support parameterized or template-based deployment.

When deploying to a different AWS account or S3 bucket, review all Athena DDL files and update LOCATION clauses accordingly.

## Design Principle

Logical schema and deployment configuration should remain separate whenever practical.

Examples of deployment-specific configuration include:

- S3 bucket names
- AWS account identifiers
- Athena workgroups
- Glue catalog names

Examples of logical schema include:

- metadata_layouts
- metadata_layout_cols
- metadata_accounts
- canonical transaction views
```