# S3 Bucket to Lambda

Lambda permission allowing S3 to invoke a Lambda function.

## Applies when

- S3 bucket notifications trigger Lambda

## Policy type

**Lambda Permission** - resource-based policy on the Lambda function.

## Example

```ts
const fn = new aws.lambda.Function("handler", { /* ... other config */ });
const bucket = new aws.s3.Bucket("data", { /* ... other config */ });

const permission = new aws.lambda.Permission("s3", {
  action: "lambda:InvokeFunction",
  function: fn.name,
  principal: "s3.amazonaws.com",
  sourceArn: bucket.arn,
  sourceAccount: aws.getCallerIdentityOutput().accountId,
});

const notification = new aws.s3.BucketNotification("notify", {
  bucket: bucket.id,
  lambdaFunctions: [{
    lambdaFunctionArn: fn.arn,
    events: ["s3:ObjectCreated:*"],
  }],
}, { dependsOn: [permission] });
```

## Notes

- Include `sourceAccount` to prevent cross-account confusion deputy attacks
- Create permission before bucket notification
