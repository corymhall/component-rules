# Lambda to Lambda

IAM policy for Lambda function invoking another Lambda function.

## Applies when

- Lambda directly invokes another Lambda function

## Actions

### Write

```
lambda:InvokeFunction
lambda:InvokeAsync
```

## Resources

- `${targetFunction.arn}`

## Example

```ts
const targetFn = new aws.lambda.Function("target", { /* ... other config */ });
const lambdaRole = new aws.iam.Role("lambdaRole", { /* ... other config */ });
const callerFn = new aws.lambda.Function("caller", { role: lambdaRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("invokeAccess", {
  role: lambdaRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: ["lambda:InvokeFunction", "lambda:InvokeAsync"],
      Resource: targetFn.arn,
    }],
  }),
});
```
