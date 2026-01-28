# DynamoDB Streams to Lambda (Event Source Mapping)

IAM policy and event source mapping for Lambda processing DynamoDB stream events.

## Applies when

- Lambda processes DynamoDB table changes (inserts, updates, deletes)
- Table has streams enabled

## Policy type

**IAM Role Policy** on the Lambda function's role + **Event Source Mapping**.

## Actions

```
dynamodb:DescribeStream
dynamodb:GetRecords
dynamodb:GetShardIterator
dynamodb:ListStreams
```

## Resources

- `${table.arn}/stream/*` - The stream ARN (not the table ARN)

## Example

```ts
const table = new aws.dynamodb.Table("data", {
  streamEnabled: true,
  streamViewType: "NEW_AND_OLD_IMAGES",
  // ... other config
});
const lambdaRole = new aws.iam.Role("lambdaRole", { /* ... other config */ });
const fn = new aws.lambda.Function("processor", { role: lambdaRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("streamAccess", {
  role: lambdaRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: [
        "dynamodb:DescribeStream",
        "dynamodb:GetRecords",
        "dynamodb:GetShardIterator",
        "dynamodb:ListStreams",
      ],
      Resource: pulumi.interpolate`${table.arn}/stream/*`,
    }],
  }),
});

const eventSource = new aws.lambda.EventSourceMapping("trigger", {
  eventSourceArn: table.streamArn,
  functionName: fn.name,
  startingPosition: "LATEST",
});
```

## Notes

- Enable streams on the table with `streamEnabled: true`
- `streamViewType` controls what data is included: `KEYS_ONLY`, `NEW_IMAGE`, `OLD_IMAGE`, `NEW_AND_OLD_IMAGES`
- Use `startingPosition: "LATEST"` for new events only, `"TRIM_HORIZON"` to process existing events
