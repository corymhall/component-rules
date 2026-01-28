# Lambda to Location Service

IAM policy for Lambda function accessing Amazon Location Service place index.

## Applies when

- Lambda performs geocoding or place searches

## Actions

### Read

```
geo:DescribePlaceIndex
geo:GetPlace
geo:SearchPlaceIndexForPosition
geo:SearchPlaceIndexForSuggestions
geo:SearchPlaceIndexForText
```

## Resources

- `${placeIndex.arn}`

## Example

```ts
const placeIndex = new aws.location.PlaceIndex("places", { /* ... other config */ });
const lambdaRole = new aws.iam.Role("lambdaRole", { /* ... other config */ });
const fn = new aws.lambda.Function("handler", { role: lambdaRole.arn, /* ... other config */ });

const policy = new aws.iam.RolePolicy("locationAccess", {
  role: lambdaRole.name,
  policy: pulumi.jsonStringify({
    Version: "2012-10-17",
    Statement: [{
      Effect: "Allow",
      Action: [
        "geo:SearchPlaceIndexForText",
        "geo:SearchPlaceIndexForPosition",
        // ... other actions as needed
      ],
      Resource: placeIndex.indexArn,
    }],
  }),
});
```
