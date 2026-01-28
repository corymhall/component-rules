# Serverless v2 capacity

How to configure capacity ranges for Aurora Serverless v2.

## Applies when

- Configuring serverless v2 instances
- Setting up auto-pause

## Guidance

### Capacity bounds

Set `serverlessv2ScalingConfiguration` on the cluster:

- **minCapacity**: 0-256 ACUs (use 0.5+ unless auto-pause is supported)
- **maxCapacity**: 1-256 ACUs (must be >= minCapacity)
- **Increments**: 0.5 ACU only (0.5, 1, 1.5, 2, 2.5, etc.)

### Choosing minCapacity

Higher values provide:
- **Faster scale-up** — scaling rate depends on current capacity; low capacity = slow scale-up
- **Better cache retention** — prevents buffer cache eviction during scale-down
- **Feature support** — some features have minimums:
  - Performance Insights: 2 ACUs
  - Global databases: 8 ACUs (primary region)
- **Reduced replica lag** — for write-heavy workloads with serverless readers in tier 2-15

Lower values provide cost savings during idle periods.

### Choosing maxCapacity

- Primary use: **budget control** — caps how high the instance can scale
- Size for peak expected load; can always increase later

### Auto-pause

Only available on supported engine versions. Set minCapacity=0 and configure duration between 300-86400 seconds.

## Example

```ts
const cluster = new aws.rds.Cluster("db", {
  // ... other config
  serverlessv2ScalingConfiguration: {
    minCapacity: 0.5,  // 0.5 ACU minimum for always-on
    maxCapacity: 8,    // scale up to 8 ACUs under load
  },
});
```
