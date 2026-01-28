# Lambda to Step Functions

IAM policy for Lambda function interacting with Step Functions state machines.

## Applies when

- Lambda starts or monitors Step Functions executions

## Actions

### Read

```
states:DescribeStateMachine
states:ListExecutions
states:DescribeExecution
states:DescribeStateMachineForExecution
states:GetExecutionHistory
```

### Write

```
states:StartExecution
states:StartSyncExecution
states:StopExecution
```

## Resources

- `${stateMachine.arn}` - For StartExecution, DescribeStateMachine
- `arn:aws:states:${region}:${account}:execution:${stateMachine.name}:*` - For execution operations

## Example

```ts
const stateMachine = new aws.sfn.StateMachine("workflow", { /* ... other config */ });
const lambdaRole = new aws.iam.Role("lambdaRole", { /* ... other config */ });
const fn = new aws.lambda.Function("handler", { role: lambdaRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("sfnAccess", {
  role: lambdaRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [
      {
        Effect: "Allow",
        Action: ["states:StartExecution", "states:StartSyncExecution"],
        Resource: stateMachine.arn,
      },
      {
        Effect: "Allow",
        Action: ["states:StopExecution", "states:DescribeExecution"],
        Resource: pulumi.interpolate`arn:aws:states:*:*:execution:${stateMachine.name}:*`,
      },
    ],
  }),
});
```
