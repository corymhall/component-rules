# AppSync DataSource to Lambda

IAM policy for AppSync data source invoking Lambda.

## Applies when

- AppSync resolver uses Lambda data source

## Actions

### Write

```
lambda:InvokeFunction
lambda:InvokeAsync
```

## Resources

- `${function.arn}`
- `${function.arn}:*` - For versioned invocations

## Example

```ts
const fn = new aws.lambda.Function("resolver", { /* ... other config */ });
const dataSourceRole = new aws.iam.Role("dataSourceRole", { /* ... other config */ });
const dataSource = new aws.appsync.DataSource("lambda", { serviceRoleArn: dataSourceRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("lambdaAccess", {
  role: dataSourceRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: ["lambda:InvokeFunction", "lambda:InvokeAsync"],
      Resource: [
        fn.arn,
        pulumi.interpolate`${fn.arn}:*`,
      ],
    }],
  }),
});
```
