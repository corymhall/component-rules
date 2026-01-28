# SNS Topic to SQS Queue

SQS queue policy allowing SNS to deliver messages.

## Applies when

- SNS topic subscription targets an SQS queue
- Fan-out pattern: one SNS topic to multiple SQS queues

## Policy type

**SQS Queue Policy** - resource-based policy on the SQS queue.

## Example

```ts
const topic = new aws.sns.Topic("events", { /* ... other config */ });
const queue = new aws.sqs.Queue("processor", { /* ... other config */ });

const queuePolicy = new aws.sqs.QueuePolicy("allowSns", {
  queueUrl: queue.url,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Principal: { Service: "sns.amazonaws.com" },
      Action: "sqs:SendMessage",
      Resource: queue.arn,
      Condition: {
        ArnEquals: {
          "aws:SourceArn": topic.arn,
        },
      },
    }],
  }),
});

const subscription = new aws.sns.TopicSubscription("toQueue", {
  topic: topic.arn,
  protocol: "sqs",
  endpoint: queue.arn,
}, { dependsOn: [queuePolicy] });  // policy must exist first
```

## Notes

- Create the queue policy before the subscription to avoid delivery failures
- Use `dependsOn` to enforce ordering
- The `Condition` block prevents other topics from sending to this queue
