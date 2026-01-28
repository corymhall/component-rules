# Step Functions to SQS

IAM policy for Step Functions state machine sending messages to SQS.

## Applies when

- State machine uses SQS service integration

## Actions

### Write

```
sqs:SendMessage
```

## Resources

- `${queue.arn}`

## Example

```ts
const queue = new aws.sqs.Queue("tasks", { /* ... other config */ });
const sfnRole = new aws.iam.Role("sfnRole", { /* ... other config */ });
const stateMachine = new aws.sfn.StateMachine("workflow", { roleArn: sfnRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("sqsAccess", {
  role: sfnRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: "sqs:SendMessage",
      Resource: queue.arn,
    }],
  }),
});
```

## Notes

- Step Functions SQS integration only supports SendMessage
