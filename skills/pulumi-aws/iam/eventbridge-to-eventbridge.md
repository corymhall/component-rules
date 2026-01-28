# EventBridge Rule to EventBridge Bus

IAM policy for EventBridge rule forwarding events to another event bus.

## Applies when

- EventBridge rule targets another event bus (cross-account or cross-region)

## Policy type

**IAM Role Policy** on the EventBridge rule's role.

## Actions

### Write

```
events:PutEvents
```

## Resources

- `${targetEventBus.arn}`

## Example

```ts
const targetBus = new aws.cloudwatch.EventBus("target", { /* ... other config */ });
const ruleRole = new aws.iam.Role("ruleRole", { /* ... other config */ });
const rule = new aws.cloudwatch.EventRule("forward", { /* ... other config */ });
const target = new aws.cloudwatch.EventTarget("bus", { rule: rule.name, arn: targetBus.arn, roleArn: ruleRole.arn });

const policy = new aws.iam.RolePolicy("eventBridgeAccess", {
  role: ruleRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: "events:PutEvents",
      Resource: targetBus.arn,
    }],
  }),
});
```
