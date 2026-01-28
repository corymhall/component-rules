# Rule title

First paragraph: what this rule helps with (e.g., "How to configure X for Y").

## Applies when

- Situations where this guidance is relevant

## Guidance

- Decision points and recommendations
- Use Pulumi resource names (e.g., `aws.rds.Cluster`, `aws.s3.Bucket`)
- Tables work well for comparing options

## Example

```ts
const resource = new aws.service.Resource("name", {
  // ... other config
  relevantProperty: "value",  // only show properties this rule covers
});
```

## References

- Links to AWS docs or related rules (optional)
