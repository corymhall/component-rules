# Lambda to SQS

IAM policy for Lambda function accessing an SQS queue.

## Applies when

- Lambda sends messages to or receives messages from SQS
- Lambda manually polling (not event source mapping)

## Actions

### Read

```
sqs:ReceiveMessage
sqs:GetQueueAttributes
```

### Write

```
sqs:SendMessage
sqs:DeleteMessage
sqs:ChangeMessageVisibility
sqs:PurgeQueue
```

## Resources

- `${queue.arn}`

## Example

```ts
const queue = new aws.sqs.Queue("tasks", { /* ... other config */ });
const lambdaRole = new aws.iam.Role("lambdaRole", { /* ... other config */ });
const fn = new aws.lambda.Function("handler", { role: lambdaRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("sqsAccess", {
  role: lambdaRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: [
        "sqs:SendMessage",
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        // ... other actions as needed
      ],
      Resource: queue.arn,
    }],
  }),
});
```

## Notes

- For event-driven processing (SQS triggers Lambda), see [sqs-to-lambda.md](sqs-to-lambda.md)
