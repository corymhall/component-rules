# Lambda to EventBridge

IAM policy for Lambda function putting events to EventBridge.

## Applies when

- Lambda publishes custom events to an EventBridge event bus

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
const lambdaRole = new aws.iam.Role("lambdaRole", { /* ... other config */ });
const fn = new aws.lambda.Function("handler", { role: lambdaRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("eventBridgeAccess", {
  role: lambdaRole.name,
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

## Notes

- For the default event bus, use `arn:aws:events:${region}:${account}:event-bus/default`
