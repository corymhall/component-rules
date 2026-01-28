# SNS Topic to Lambda

Lambda permission allowing SNS to invoke a Lambda function.

## Applies when

- SNS topic subscription targets a Lambda function

## Policy type

**Lambda Permission** - resource-based policy on the Lambda function.

## Example

```ts
const fn = new aws.lambda.Function("handler", { /* ... other config */ });
const topic = new aws.sns.Topic("events", { /* ... other config */ });

const permission = new aws.lambda.Permission("sns", {
  action: "lambda:InvokeFunction",
  function: fn.name,
  principal: "sns.amazonaws.com",
  sourceArn: topic.arn,
});

const subscription = new aws.sns.TopicSubscription("toLambda", {
  topic: topic.arn,
  protocol: "lambda",
  endpoint: fn.arn,
}, { dependsOn: [permission] });
```

## Notes

- Create permission before subscription to avoid delivery failures
