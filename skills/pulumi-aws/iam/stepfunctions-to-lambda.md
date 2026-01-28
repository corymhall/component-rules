# Step Functions to Lambda

IAM policy for Step Functions state machine invoking Lambda functions.

## Applies when

- State machine uses Lambda Task states

## Actions

### Write

```
lambda:InvokeFunction
lambda:InvokeAsync
```

## Resources

- `${function.arn}`

## Example

```ts
const fn = new aws.lambda.Function("task", { /* ... other config */ });
const sfnRole = new aws.iam.Role("sfnRole", { /* ... other config */ });
const stateMachine = new aws.sfn.StateMachine("workflow", { roleArn: sfnRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("lambdaAccess", {
  role: sfnRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: ["lambda:InvokeFunction", "lambda:InvokeAsync"],
      Resource: fn.arn,
    }],
  }),
});
```
