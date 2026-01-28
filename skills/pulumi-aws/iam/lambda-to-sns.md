# Lambda to SNS

IAM policy for Lambda function publishing to an SNS topic.

## Applies when

- Lambda publishes messages to SNS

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
const lambdaRole = new aws.iam.Role("lambdaRole", { /* ... other config */ });
const fn = new aws.lambda.Function("handler", { role: lambdaRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("snsAccess", {
  role: lambdaRole.name,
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
