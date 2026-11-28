# movies_lambda

AWS Lambda written in Go that searches for movies in a DynamoDB table (`Movies`) by title.

## How it works

- Exposes a handler compatible with **Lambda Function URL** (`events.LambdaFunctionURLRequest`).
- Receives the `title` query parameter.
- Validates input:
  - `400` if the query string is empty.
  - `400` if `title` is empty.
  - `400` if `title` is shorter than 3 characters.
- Searches DynamoDB using `Scan` with filter `contains(#Title, :Title)` on the `TitleToSearch` attribute, using the lowercased title.
- Returns `200` with a JSON array of results, or `500` on internal errors.

### Response format

Each movie has this shape:

```json
[
  {
    "Title": "Movie title",
    "Location": "storage/location",
    "Kind": "movie"
  }
]
```

## Requirements

- [Go](https://golang.org/doc/install) for local development and tests.
- [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html) for SAM build/local workflows.
- [Terraform](https://developer.hashicorp.com/terraform/install) to deploy the infrastructure defined in `terraform/`.
- AWS credentials with permissions for Lambda, IAM, S3, and DynamoDB as needed by your environment.

## Development

### Build

```bash
make
```

This runs `sam build` using `template.yaml`.

### Tests

```bash
cd movies_lambda && go test -v ./...
```

### Local run with SAM

```bash
sam local start-api
```

The SAM template defines the `GET /search` endpoint. Example:

```bash
curl "http://localhost:3000/search?title=alien"
```

## CI/CD

Deployment is handled by CircleCI (`.circleci/config.yml`):

1. **test**: downloads Go dependencies, runs tests, runs `sam build`, and executes `terraform plan`.
2. **deploy**: on the `master` branch, applies Terraform using the SAM build artifact.

## Notes

- Search uses `Scan` on the `Movies` table; performance depends on table size.
- `wire.go` allows mocked implementations in testing mode via the `TESTING` environment variable.
- The project includes both SAM and Terraform configuration; use the one that matches your deployment workflow.
