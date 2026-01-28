# Workload-driven instance choices

How to choose between provisioned and serverless v2 based on workload patterns.

## Applies when

- Deciding instance types for writer and readers
- User describes their workload characteristics

## Guidance

### Matching instance type to workload

| Workload pattern | Recommendation |
|------------------|----------------|
| Steady, predictable load | Provisioned |
| Spiky, bursty, or variable | Serverless v2 |
| Steady writes, variable reads | Provisioned writer + serverless v2 readers |

### Decision points

- **No workload info provided**: Ask about traffic patterns, or default to serverless v2 for flexibility
- **Currently using provisioned auto-scaling**: Serverless v2 readers may be simpler and more responsive
- **Cost-sensitive with idle periods**: Serverless v2 scales to near-zero; provisioned pays for idle capacity

## References

- [Evaluate Aurora Serverless v2 for your provisioned Aurora clusters](https://aws.amazon.com/blogs/database/evaluate-amazon-aurora-serverless-v2-for-your-provisioned-aurora-clusters/)
