# Lambda to S3

IAM policy for Lambda function accessing an S3 bucket.

## Applies when

- Lambda reads from or writes to S3
- Using `aws.lambda.Function` or `aws.lambda.CallbackFunction`

## Actions

### Read

```
s3:GetObject
s3:GetObjectAcl
s3:GetObjectVersion
s3:GetObjectVersionAcl
s3:ListBucket
s3:ListBucketVersions
s3:ListBucketMultipartUploads
s3:ListMultipartUploadParts
```

### Write

```
s3:PutObject
s3:DeleteObject
s3:DeleteObjectVersion
s3:AbortMultipartUpload
s3:RestoreObject
```

## Resources

- `${bucket.arn}` - Bucket-level operations (ListBucket)
- `${bucket.arn}/*` - Object-level operations (GetObject, PutObject)

## Example

```ts
const bucket = new aws.s3.Bucket("data", { /* ... other config */ });
const lambdaRole = new aws.iam.Role("lambdaRole", { /* ... other config */ });
const fn = new aws.lambda.Function("handler", { role: lambdaRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("s3Access", {
  role: lambdaRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: [
        "s3:GetObject",
        "s3:ListBucket",
        "s3:PutObject",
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

## Notes

- `ListBucket` requires the bucket ARN, not the object ARN
- For read-only access, omit write actions
- Consider using S3 bucket policies for cross-account access instead
