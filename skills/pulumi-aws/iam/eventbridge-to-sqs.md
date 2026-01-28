# EventBridge Rule to SQS

SQS queue policy allowing EventBridge to send messages.

## Applies when

- EventBridge rule targets an SQS queue

## Policy type

**SQS Queue Policy** - resource-based policy on the SQS queue.

## Example

```ts
const queue = new aws.sqs.Queue("events", { /* ... other config */ });
const rule = new aws.cloudwatch.EventRule("trigger", { /* ... other config */ });
const target = new aws.cloudwatch.EventTarget("sqs", { rule: rule.name, arn: queue.arn });

const queuePolicy = new aws.sqs.QueuePolicy("allowEventbridge", {
  queueUrl: queue.url,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Principal: { Service: "events.amazonaws.com" },
      Action: "sqs:SendMessage",
      Resource: queue.arn,
      Condition: {
        ArnEquals: {
          "aws:SourceArn": rule.arn,
        },
      },
    }],
  }),
});
```

## Notes

- Use `Condition` to scope access to specific rules
