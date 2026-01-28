# AppSync GraphQL API to Lambda

Lambda permission allowing AppSync to invoke a Lambda function directly.

## Applies when

- AppSync uses Lambda as a direct resolver (not via data source)
- Using Lambda resolvers with `@function` directive

## Policy type

**Lambda Permission** - resource-based policy on the Lambda function.

## Example

```ts
const fn = new aws.lambda.Function("resolver", { /* ... other config */ });
const api = new aws.appsync.GraphQLApi("api", { /* ... other config */ });

const permission = new aws.lambda.Permission("appsync", {
  action: "lambda:InvokeFunction",
  function: fn.name,
  principal: "appsync.amazonaws.com",
  sourceArn: pulumi.interpolate`arn:aws:appsync:${aws.getRegionOutput().name}:${aws.getCallerIdentityOutput().accountId}:apis/${api.id}`,
});
```

## Notes

- For data source-based Lambda access, use IAM role policy instead - see [appsync-to-lambda.md](appsync-to-lambda.md)
