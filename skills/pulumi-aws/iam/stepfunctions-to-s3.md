# Step Functions to S3

IAM policy for Step Functions state machine accessing S3.

## Applies when

- State machine uses S3 service integration

## Actions

### Read

```
s3:GetObject
s3:GetObjectAcl
s3:GetObjectVersion
s3:ListBucket
s3:ListBucketVersions
```

### Write

```
s3:PutObject
s3:DeleteObject
s3:DeleteObjectVersion
s3:AbortMultipartUpload
```

## Resources

- `${bucket.arn}` - Bucket-level operations
- `${bucket.arn}/*` - Object-level operations

## Example

```ts
const bucket = new aws.s3.Bucket("data", { /* ... other config */ });
const sfnRole = new aws.iam.Role("sfnRole", { /* ... other config */ });
const stateMachine = new aws.sfn.StateMachine("workflow", { roleArn: sfnRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("s3Access", {
  role: sfnRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket",
        // ... other actions as needed
      ],
      Resource: [
        bucket.arn,
        pulumi.interpolate`${bucket.arn}/*`,
      ],
    }],
  }),
});
```
