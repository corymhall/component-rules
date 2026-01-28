# API Gateway to Lambda

Lambda permission allowing API Gateway to invoke a Lambda function.

## Applies when

- API Gateway (REST or HTTP) routes to Lambda
- Using `aws.apigateway.RestApi` or `aws.apigatewayv2.Api`

## Policy type

**Lambda Permission** - resource-based policy on the Lambda function.

## Example (REST API)

```ts
const fn = new aws.lambda.Function("handler", { /* ... other config */ });
const api = new aws.apigateway.RestApi("api", { /* ... other config */ });

const permission = new aws.lambda.Permission("apigateway", {
  action: "lambda:InvokeFunction",
  function: fn.name,
  principal: "apigateway.amazonaws.com",
  sourceArn: pulumi.interpolate`${api.executionArn}/*`,
});
```

## Example (HTTP API)

```ts
const fn = new aws.lambda.Function("handler", { /* ... other config */ });
const api = new aws.apigatewayv2.Api("api", { /* ... other config */ });

const permission = new aws.lambda.Permission("apigateway", {
  action: "lambda:InvokeFunction",
  function: fn.name,
  principal: "apigateway.amazonaws.com",
  sourceArn: pulumi.interpolate`arn:aws:execute-api:${aws.getRegionOutput().name}:${aws.getCallerIdentityOutput().accountId}:${api.id}/*`,
});
```

## Notes

- Use `/*` suffix to allow all routes and stages
- Narrow with `/${stage}/${method}/${path}` for specific routes
