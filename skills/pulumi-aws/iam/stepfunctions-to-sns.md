# Step Functions to SNS

IAM policy for Step Functions state machine publishing to SNS.

## Applies when

- State machine uses SNS service integration

## Actions

### Write

```
sns:Publish
```

## Resources

- `${topic.arn}`

## Example

```ts
const topic = new aws.sns.Topic("notifications", { /* ... other config */ });
const sfnRole = new aws.iam.Role("sfnRole", { /* ... other config */ });
const stateMachine = new aws.sfn.StateMachine("workflow", { roleArn: sfnRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("snsAccess", {
  role: sfnRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: "sns:Publish",
      Resource: topic.arn,
    }],
  }),
});
```
