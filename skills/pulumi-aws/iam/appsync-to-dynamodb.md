# AppSync DataSource to DynamoDB

IAM policy for AppSync data source accessing DynamoDB.

## Applies when

- AppSync resolver uses DynamoDB data source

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

- `${table.arn}`
- `${table.arn}/index/*`

## Example

```ts
const table = new aws.dynamodb.Table("data", { /* ... other config */ });
const dataSourceRole = new aws.iam.Role("dataSourceRole", { /* ... other config */ });
const dataSource = new aws.appsync.DataSource("ddb", { serviceRoleArn: dataSourceRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("dynamoAccess", {
  role: dataSourceRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: [
        "dynamodb:GetItem",
        "dynamodb:Query",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:DeleteItem",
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
