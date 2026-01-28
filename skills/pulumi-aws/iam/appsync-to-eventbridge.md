# AppSync DataSource to EventBridge

IAM policy for AppSync data source putting events to EventBridge.

## Applies when

- AppSync resolver publishes events to EventBridge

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
const dataSourceRole = new aws.iam.Role("dataSourceRole", { /* ... other config */ });
const dataSource = new aws.appsync.DataSource("events", { serviceRoleArn: dataSourceRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("eventBridgeAccess", {
  role: dataSourceRole.name,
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
