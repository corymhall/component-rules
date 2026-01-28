# EventBridge Rule to SNS

SNS topic policy allowing EventBridge to publish messages.

## Applies when

- EventBridge rule targets an SNS topic
- Using `aws.cloudwatch.EventRule` with SNS target

## Policy type

**SNS Topic Policy** - resource-based policy on the SNS topic.

## Example

```ts
const topic = new aws.sns.Topic("alerts", { /* ... other config */ });
const rule = new aws.cloudwatch.EventRule("ec2State", { /* ... other config */ });
const target = new aws.cloudwatch.EventTarget("notify", { rule: rule.name, arn: topic.arn });

const topicPolicy = new aws.sns.TopicPolicy("allowEventbridge", {
  arn: topic.arn,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Principal: { Service: "events.amazonaws.com" },
      Action: "sns:Publish",
      Resource: topic.arn,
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

- The `Condition` block scopes the permission to a specific rule
- Always use `ArnEquals` condition to prevent other rules from publishing
