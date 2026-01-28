# Engine and version support

How to select the correct Aurora engine version for Serverless v2.

## Applies when

- Creating Aurora Serverless v2 clusters
- Adding serverless instances to existing clusters
- User asks about serverless compatibility

## Guidance

### Choosing a version

1. **No version specified** → Use the latest supported version for the engine
2. **User requested specific version** → Verify it supports Serverless v2; if not, inform the user and suggest alternatives
3. **Existing cluster** → Check current version compatibility before adding serverless instances

### Finding supported versions

Query available Serverless v2 versions for a region. The `--db-instance-class` is always `db.serverless`:

```bash
# Aurora MySQL
aws rds describe-orderable-db-instance-options --engine aurora-mysql \
  --db-instance-class db.serverless --region us-east-1 \
  --query 'OrderableDBInstanceOptions[].[EngineVersion]' --output text

# Aurora PostgreSQL
aws rds describe-orderable-db-instance-options --engine aurora-postgresql \
  --db-instance-class db.serverless --region us-east-1 \
  --query 'OrderableDBInstanceOptions[].[EngineVersion]' --output text
```

No output = Serverless v2 unavailable for that region/engine.

### Upgrading existing clusters

If a cluster's current version doesn't support Serverless v2, an upgrade path exists. See [Upgrading to Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.upgrade.html) for upgrade procedures and considerations.

## References

- [Aurora Serverless v2 requirements](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.requirements.html)
- [Upgrading to Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.upgrade.html)
