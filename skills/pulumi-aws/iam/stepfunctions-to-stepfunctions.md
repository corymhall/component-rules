# Step Functions to Step Functions

IAM policy for Step Functions state machine invoking another state machine.

## Applies when

- State machine starts or monitors another state machine execution
- Using nested workflows or workflow orchestration

## Actions

### Read

```
states:DescribeExecution
events:DescribeRule
```

### Write

```
states:StartExecution
states:StopExecution
events:PutTargets
events:PutRule
```

## Resources

- `${targetStateMachine.arn}` - For StartExecution
- `arn:aws:states:${region}:${account}:execution:${targetStateMachine.name}:*` - For execution operations
- `arn:aws:events:${region}:${account}:rule/StepFunctionsGetEventsForStepFunctionsExecutionRule` - For sync executions

## Example

```ts
const targetStateMachine = new aws.sfn.StateMachine("child", { /* ... other config */ });
const sfnRole = new aws.iam.Role("sfnRole", { /* ... other config */ });
const parentStateMachine = new aws.sfn.StateMachine("parent", { roleArn: sfnRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("sfnAccess", {
  role: sfnRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [
      {
        Effect: "Allow",
        Action: "states:StartExecution",
        Resource: targetStateMachine.arn,
      },
      {
        Effect: "Allow",
        Action: ["states:DescribeExecution", "states:StopExecution"],
        Resource: pulumi.interpolate`arn:aws:states:*:*:execution:${targetStateMachine.name}:*`,
      },
      {
        Effect: "Allow",
        Action: ["events:PutTargets", "events:PutRule", "events:DescribeRule"],
        Resource: "arn:aws:events:*:*:rule/StepFunctionsGetEventsForStepFunctionsExecutionRule",
      },
    ],
  }),
});
```

## Notes

- The EventBridge rule is auto-created by Step Functions for sync execution callbacks
- Deploy IAM policy before the parent state machine to avoid authorization errors
