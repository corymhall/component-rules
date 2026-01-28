# EventBridge Rule to Lambda

Lambda permission allowing EventBridge to invoke a Lambda function.

## Applies when

- EventBridge rule targets a Lambda function
- Using `aws.cloudwatch.EventRule` or `aws.cloudwatch.EventTarget`

## Policy type

**Lambda Permission** - resource-based policy on the Lambda function, not an IAM role policy.

## Example

```ts
const fn = new aws.lambda.Function("handler", { /* ... other config */ });
const rule = new aws.cloudwatch.EventRule("schedule", { /* ... other config */ });
const target = new aws.cloudwatch.EventTarget("invoke", { rule: rule.name, arn: fn.arn });

const permission = new aws.lambda.Permission("eventbridge", {
  action: "lambda:InvokeFunction",
  function: fn.name,
  principal: "events.amazonaws.com",
  sourceArn: rule.arn,
});
```

## Notes

- The `sourceArn` scopes the permission to a specific rule
- Without `sourceArn`, any EventBridge rule in the account could invoke the function
- For cross-account invocation, add `sourceAccount`
