# Connecting AWS resources

How to create IAM permissions for service-to-service communication in Pulumi.

## Applies when

- Granting one AWS resource access to another
- Setting up event-driven architectures (EventBridge, SNS, SQS triggers)
- Configuring Lambda to access data stores (DynamoDB, S3, SQS)

## Policy types

| Type | When used | Example |
|------|-----------|---------|
| **IAM Role Policy** | Source has a role needing permissions | Lambda → DynamoDB |
| **Lambda Permission** | Service invokes Lambda | API Gateway → Lambda |
| **SNS Topic Policy** | Service publishes to SNS | EventBridge → SNS |
| **SQS Queue Policy** | Service sends to SQS | SNS → SQS |

## Connection matrix

### Lambda / Step Functions (IAM Role Policy)

| Source | Destination | Access | Details |
|--------|-------------|--------|---------|
| Lambda | DynamoDB | Read, Write | [lambda-to-dynamodb.md](lambda-to-dynamodb.md) |
| Lambda | S3 | Read, Write | [lambda-to-s3.md](lambda-to-s3.md) |
| Lambda | SQS | Read, Write | [lambda-to-sqs.md](lambda-to-sqs.md) |
| Lambda | SNS | Write | [lambda-to-sns.md](lambda-to-sns.md) |
| Lambda | Step Functions | Read, Write | [lambda-to-stepfunctions.md](lambda-to-stepfunctions.md) |
| Lambda | EventBridge | Write | [lambda-to-eventbridge.md](lambda-to-eventbridge.md) |
| Lambda | Lambda | Write | [lambda-to-lambda.md](lambda-to-lambda.md) |
| Lambda | Location PlaceIndex | Read | [lambda-to-location.md](lambda-to-location.md) |
| Step Functions | Lambda | Write | [stepfunctions-to-lambda.md](stepfunctions-to-lambda.md) |
| Step Functions | DynamoDB | Read, Write | [stepfunctions-to-dynamodb.md](stepfunctions-to-dynamodb.md) |
| Step Functions | S3 | Read, Write | [stepfunctions-to-s3.md](stepfunctions-to-s3.md) |
| Step Functions | SQS | Write | [stepfunctions-to-sqs.md](stepfunctions-to-sqs.md) |
| Step Functions | SNS | Write | [stepfunctions-to-sns.md](stepfunctions-to-sns.md) |
| Step Functions | Step Functions | Read, Write | [stepfunctions-to-stepfunctions.md](stepfunctions-to-stepfunctions.md) |
| Step Functions | EventBridge | Write | [stepfunctions-to-eventbridge.md](stepfunctions-to-eventbridge.md) |
| AppSync DataSource | DynamoDB | Read, Write | [appsync-to-dynamodb.md](appsync-to-dynamodb.md) |
| AppSync DataSource | Lambda | Write | [appsync-to-lambda.md](appsync-to-lambda.md) |
| AppSync DataSource | EventBridge | Write | [appsync-to-eventbridge.md](appsync-to-eventbridge.md) |
| EventBridge Rule | Step Functions | Write | [eventbridge-to-stepfunctions.md](eventbridge-to-stepfunctions.md) |
| EventBridge Rule | EventBridge Bus | Write | [eventbridge-to-eventbridge.md](eventbridge-to-eventbridge.md) |

### Lambda Permission (resource-based policy on Lambda)

| Source | Destination | Details |
|--------|-------------|---------|
| API Gateway (REST) | Lambda | [apigateway-to-lambda.md](apigateway-to-lambda.md) |
| API Gateway (HTTP) | Lambda | [apigateway-to-lambda.md](apigateway-to-lambda.md) |
| EventBridge Rule | Lambda | [eventbridge-to-lambda.md](eventbridge-to-lambda.md) |
| SNS Topic | Lambda | [sns-to-lambda.md](sns-to-lambda.md) |
| S3 Bucket | Lambda | [s3-to-lambda.md](s3-to-lambda.md) |
| AppSync GraphQL API | Lambda | [appsync-graphql-to-lambda.md](appsync-graphql-to-lambda.md) |

### SNS Topic Policy (resource-based policy on SNS)

| Source | Destination | Details |
|--------|-------------|---------|
| EventBridge Rule | SNS Topic | [eventbridge-to-sns.md](eventbridge-to-sns.md) |

### SQS Queue Policy (resource-based policy on SQS)

| Source | Destination | Details |
|--------|-------------|---------|
| EventBridge Rule | SQS Queue | [eventbridge-to-sqs.md](eventbridge-to-sqs.md) |
| SNS Topic | SQS Queue | [sns-to-sqs.md](sns-to-sqs.md) |

## Event source mappings

Some connections require both IAM permissions AND an event source mapping:

| Source | Destination | Notes |
|--------|-------------|-------|
| DynamoDB Streams | Lambda | Lambda needs stream read permissions + `aws.lambda.EventSourceMapping` |
| SQS | Lambda | Lambda needs queue read/delete permissions + `aws.lambda.EventSourceMapping` |

See [dynamodb-to-lambda.md](dynamodb-to-lambda.md) and [sqs-to-lambda.md](sqs-to-lambda.md) for details.
