# Promotion tiers and failover

How to configure promotion tiers for failover safety with serverless v2.

## Applies when

- Configuring reader instances
- Planning for failover
- Mixing serverless and provisioned instances

## Guidance

### Tier behavior

| Tier | Failover priority | Serverless v2 scaling |
|------|-------------------|----------------------|
| 0 | Highest (writer) | Scales with writer |
| 1 | High | Scales with writer |
| 2-15 | Lower | Scales independently with read load |

### Failover-safe configuration

- Place at least one reader in tier 0-1 to ensure it can handle writer load on failover
- Serverless readers in tier 0-1 automatically scale with the writer
- Provisioned readers in tier 0-1 should match or exceed writer capacity

### When readers are only in tier 2+

If all readers are serverless in tier 2-15, they scale based on read load only. On failover, the promoted reader may be undersized for write load. Either:
- Move one serverless reader to tier 1
- Add a provisioned reader sized for writer load in tier 1

### Serverless in highest populated tier > 1

Aurora promotes from the highest-populated tier. If serverless instances are in the highest tier and that tier is > 1, they become failover targets but won't scale with the writer. This can cause availability issues on failover.

Example problem: provisioned writer (tier 0), serverless readers (tier 2). The serverless readers are failover targets but scale with read load, not writer load.

Fix: add a failover-ready instance in tier 0-1 (serverless with `scaleWithWriter` behavior, or provisioned matching writer size).

## Example

```ts
const writer = new aws.rds.ClusterInstance("writer", {
  // ... other config
  promotionTier: 0,  // writer
});

const failoverReader = new aws.rds.ClusterInstance("failover", {
  // ... other config
  promotionTier: 1,  // scales with writer, failover candidate
}, { dependsOn: [writer] });

const loadReader = new aws.rds.ClusterInstance("load", {
  // ... other config
  promotionTier: 2,  // scales independently, not a failover target
}, { dependsOn: [writer] });
```
