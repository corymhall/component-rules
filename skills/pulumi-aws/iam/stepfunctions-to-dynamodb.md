# Step Functions to DynamoDB

IAM policy for Step Functions state machine accessing DynamoDB.

## Applies when

- State machine uses DynamoDB service integration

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
const sfnRole = new aws.iam.Role("sfnRole", { /* ... other config */ });
const stateMachine = new aws.sfn.StateMachine("workflow", { roleArn: sfnRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("dynamoAccess", {
  role: sfnRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: [
        "dynamodb:GetItem",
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
