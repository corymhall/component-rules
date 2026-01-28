# Lambda to DynamoDB

IAM policy for Lambda function accessing a DynamoDB table.

## Applies when

- Lambda reads from or writes to DynamoDB
- Using `aws.lambda.Function` or `aws.lambda.CallbackFunction`

## Actions

### Read

```
dynamodb:GetItem
dynamodb:Query
dynamodb:Scan
dynamodb:BatchGetItem
dynamodb:ConditionCheckItem
dynamodb:PartiQLSelect
```

### Write

```
dynamodb:PutItem
dynamodb:UpdateItem
dynamodb:DeleteItem
dynamodb:BatchWriteItem
dynamodb:PartiQLDelete
dynamodb:PartiQLInsert
dynamodb:PartiQLUpdate
```

## Resources

- `${table.arn}` - The table itself
- `${table.arn}/index/*` - All GSIs and LSIs

## Example

```ts
const table = new aws.dynamodb.Table("data", { /* ... other config */ });
const lambdaRole = new aws.iam.Role("lambdaRole", { /* ... other config */ });
const fn = new aws.lambda.Function("handler", { role: lambdaRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("dynamoAccess", {
  role: lambdaRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: [
        "dynamodb:GetItem",
        "dynamodb:Query",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        // ... other actions as needed
      ],
      Resource: [
        table.arn,
        pulumi.interpolate`${table.arn}/index/*`,
      ],
    }],
  }),
});
```
