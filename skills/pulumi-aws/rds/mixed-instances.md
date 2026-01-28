# Mixed provisioned and serverless clusters

How to configure clusters with both provisioned and serverless v2 instances.

## Applies when

- Combining provisioned and serverless instances in one cluster
- Adding serverless readers to an existing provisioned cluster

## Guidance

### Required configuration

Add `serverlessv2ScalingConfiguration` to the cluster whenever any serverless instance exists.

### Sizing for failover

If a serverless reader is in tier 0-1 (failover candidate), ensure `maxCapacity` can handle writer load:

- Rule of thumb: `maxACU × 2GB ≥ provisioned writer memory`
- Example: db.r6g.large has 16GB → need maxCapacity ≥ 8 ACUs

### Reducing replica lag

For write-heavy workloads with serverless readers in tier 2-15, a higher `minCapacity` helps readers keep up with replication.

### Common patterns

| Pattern | Writer | Failover reader | Scale-out readers |
|---------|--------|-----------------|-------------------|
| Provisioned + serverless scale-out | Provisioned | Provisioned (same size) | Serverless tier 2+ |
| All serverless | Serverless | Serverless tier 1 | Serverless tier 2+ |
| Serverless writer + provisioned failover | Serverless | Provisioned (sized for max write load) | Serverless tier 2+ |

## Example

```ts
const cluster = new aws.rds.Cluster("db", {
  // ... other config
  serverlessv2ScalingConfiguration: {
    minCapacity: 1,
    maxCapacity: 32,  // sized to match provisioned writer
  },
});

const writer = new aws.rds.ClusterInstance("writer", {
  // ... other config
  instanceClass: "db.r6g.large",  // provisioned
  promotionTier: 0,
});

const failoverReader = new aws.rds.ClusterInstance("failover", {
  // ... other config
  instanceClass: "db.r6g.large",  // provisioned, matches writer
  promotionTier: 1,
}, { dependsOn: [writer] });

const serverlessReader = new aws.rds.ClusterInstance("serverless", {
  // ... other config
  instanceClass: "db.serverless",
  promotionTier: 2,  // scales independently for read load
}, { dependsOn: [writer] });
```

## References

- [Evaluate Aurora Serverless v2 for your provisioned Aurora clusters](https://aws.amazon.com/blogs/database/evaluate-amazon-aurora-serverless-v2-for-your-provisioned-aurora-clusters/)
