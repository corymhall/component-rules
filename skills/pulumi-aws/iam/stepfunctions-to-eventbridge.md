# Step Functions to EventBridge

IAM policy for Step Functions state machine putting events to EventBridge.

## Applies when

- State machine publishes custom events to an EventBridge event bus

## Actions

### Write

```
events:PutEvents
```

## Resources

- `${eventBus.arn}`

## Example

```ts
const eventBus = new aws.cloudwatch.EventBus("custom", { /* ... other config */ });
const sfnRole = new aws.iam.Role("sfnRole", { /* ... other config */ });
const stateMachine = new aws.sfn.StateMachine("workflow", { roleArn: sfnRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("eventBridgeAccess", {
  role: sfnRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: "events:PutEvents",
      Resource: eventBus.arn,
    }],
  }),
});
```
