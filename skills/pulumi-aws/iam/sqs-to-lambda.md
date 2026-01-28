# SQS Queue to Lambda (Event Source Mapping)

IAM policy and event source mapping for Lambda processing SQS messages.

## Applies when

- Lambda processes messages from an SQS queue
- Queue triggers Lambda automatically (not Lambda polling manually)

## Policy type

**IAM Role Policy** on the Lambda function's role + **Event Source Mapping**.

## Actions

```
sqs:ReceiveMessage      # Read messages
sqs:GetQueueAttributes  # Get queue metadata
sqs:DeleteMessage       # Remove processed messages
```

## Example

```ts
const queue = new aws.sqs.Queue("work", { /* ... other config */ });
const lambdaRole = new aws.iam.Role("lambdaRole", { /* ... other config */ });
const fn = new aws.lambda.Function("processor", { role: lambdaRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("sqsAccess", {
  role: lambdaRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: [
        "sqs:ReceiveMessage",
        "sqs:GetQueueAttributes",
        "sqs:DeleteMessage",
      ],
      Resource: queue.arn,
    }],
  }),
});

const eventSource = new aws.lambda.EventSourceMapping("trigger", {
  eventSourceArn: queue.arn,
  functionName: fn.name,
});
```

## Notes

- Lambda automatically deletes messages after successful processing
- Failed messages go to DLQ if configured, otherwise return to queue
- No Lambda Permission needed - this uses IAM role, not resource-based policy
