# Resource mapping for serverless v2

How to structure Pulumi resources for Aurora Serverless v2.

## Applies when

- Creating Aurora Serverless v2 clusters
- Adding serverless instances to existing clusters

## Guidance

### Resource structure

1. **Cluster** (`aws.rds.Cluster`): Add `serverlessv2ScalingConfiguration` when any serverless instance exists
2. **Writer** (`aws.rds.ClusterInstance`): One required, `promotionTier: 0`
3. **Readers** (`aws.rds.ClusterInstance`): Optional, tiers 1-15

### Writer ordering

The first `ClusterInstance` created becomes the writer. To ensure the intended instance is the writer, add `dependsOn` to all readers:

```ts
const reader = new aws.rds.ClusterInstance("reader", {
  // ...
}, { dependsOn: [writer] });
```

### Instance class settings

- Serverless v2: `instanceClass: "db.serverless"`
- Provisioned: Use standard classes like `"db.r6g.large"`

These are mutually exclusive—an instance is either serverless or provisioned based on its class.

## Example

```ts
const cluster = new aws.rds.Cluster("db", {
  // ... other config
  serverlessv2ScalingConfiguration: {
    minCapacity: 0.5,
    maxCapacity: 4,
  },
});

const writer = new aws.rds.ClusterInstance("writer", {
  clusterIdentifier: cluster.id,
  instanceClass: "db.serverless",  // serverless v2
  promotionTier: 0,
  // ... other config
});

const reader = new aws.rds.ClusterInstance("reader", {
  clusterIdentifier: cluster.id,
  instanceClass: "db.serverless",  // can mix with provisioned
  promotionTier: 2,
  // ... other config
}, { dependsOn: [writer] });
```
