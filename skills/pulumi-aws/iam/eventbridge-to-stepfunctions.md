# EventBridge Rule to Step Functions

IAM policy for EventBridge rule starting Step Functions executions.

## Applies when

- EventBridge rule targets a Step Functions state machine

## Policy type

**IAM Role Policy** on the EventBridge rule's role.

## Actions

### Write

```
states:StartExecution
```

## Resources

- `${stateMachine.arn}`

## Example

```ts
const stateMachine = new aws.sfn.StateMachine("workflow", { /* ... other config */ });
const ruleRole = new aws.iam.Role("ruleRole", { /* ... other config */ });
const rule = new aws.cloudwatch.EventRule("trigger", { /* ... other config */ });
const target = new aws.cloudwatch.EventTarget("sfn", { rule: rule.name, arn: stateMachine.arn, roleArn: ruleRole.arn });

const policy = new aws.iam.RolePolicy("sfnAccess", {
  role: ruleRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: "states:StartExecution",
      Resource: stateMachine.arn,
    }],
  }),
});
```
