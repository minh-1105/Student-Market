# Student Market media pipeline IaC

`media-pipeline.yaml` is an AWS SAM/CloudFormation template for the deploy-time
image pipeline. It does not create anything until an operator explicitly runs a
deployment command.

The stack contains:

- a versioned, encrypted, private S3 media bucket with ACLs disabled;
- CORS for exact frontend origins and lifecycle cleanup for incomplete uploads
  and noncurrent versions;
- a .NET 8 image processor invoked only for `ObjectCreated` events under `raw/`;
- a least-privilege execution role that reads `raw/*` and writes `processed/*`;
- structured JSON logs with bounded retention, error/throttle/duration alarms,
  and an encrypted failure queue with a depth alarm;
- CloudFront with OAC and a bucket policy that permits reads only under
  `processed/*`;
- optional S3 access logs, CloudTrail S3 data events, and detailed S3 request
  metrics. These are disabled by default because they add storage, request,
  CloudTrail, and CloudWatch charges.

The template deliberately does not expire current `raw/*` objects. Product
retention and recovery requirements must be approved before adding that rule.

## Local build and validation

Run these commands from the workspace root:

```powershell
sam build --template-file .\aws\iac\media-pipeline.yaml
sam validate --lint --template-file .\aws\iac\media-pipeline.yaml
```

`sam validate --lint` performs local schema and lint validation. Security and
compliance validation with `cfn-guard` remains a separate check; do not treat a
successful SAM validation as proof that an account can deploy the stack.

## Deployment inputs to decide later

Before a future deployment, replace the local defaults and review a change set:

- `Environment`;
- `FrontendOrigins` with HTTPS production origins;
- log and version retention;
- reserved concurrency;
- whether paid audit logging and detailed S3 metrics are required.

The deployed API must use the stack outputs:

- `MediaStorage__BucketName=<MediaBucketName>`;
- `MediaStorage__Region=<stack-region>`;
- `MediaStorage__ServiceUrl=`;
- `MediaStorage__ForcePathStyle=false`;
- `MediaStorage__CloudFrontBaseUrl=<CloudFrontBaseUrl>`.

Use an IAM/Lambda execution role for AWS credentials. Never copy LocalStack's
`test` credentials or endpoint into an AWS environment.

## API stack (`api.yaml`)

`api.yaml` deploys the ASP.NET Core API as a .NET 8 Lambda (executable-assembly
hosting via `AddAWSLambdaHosting(LambdaEventSource.HttpApi)`) behind an API
Gateway HTTP API. Deploy `media-pipeline.yaml` first, then pass its outputs:

```powershell
sam build --template-file .\aws\iac\api.yaml
sam deploy --template-file .\.aws-sam\build\template.yaml `
  --stack-name student-market-dev --capabilities CAPABILITY_IAM --guided
```

Parameters:

| Parameter | Value |
|---|---|
| `DbConnectionString` | Npgsql connection string to RDS/PostgreSQL (NoEcho). |
| `JwtSecretKey` | Random secret, >= 32 chars (NoEcho). |
| `MediaBucketName`, `CloudFrontBaseUrl` | Outputs of the media stack. |
| `FrontendOrigins` | Comma-separated HTTPS frontend origins (API CORS). |
| `SubnetIds`, `SecurityGroupIds` | Private subnets/SG that reach RDS; empty = no VPC. |
| `SkipDatabaseSeed` | `false` runs pending EF migrations + base seed on cold start. |

Notes:

- Secrets are passed as Lambda environment variables (encrypted at rest). Move
  them to Secrets Manager/SSM once the account allows it.
- A Lambda inside a VPC has no internet/S3 access without a NAT gateway or an
  S3 gateway endpoint. Presigning is local, but `POST .../images/confirm` calls
  S3 `HeadObject` on `raw/*`, so add an S3 gateway endpoint (free) to the VPC.
- SignalR (`/hubs/chat`) does not work through HTTP API + Lambda: WebSockets
  are unsupported and hub connections are per-instance. The hub runs on ECS
  Fargate instead (`realtime.yaml`, design in `../realtime-fargate.md`):
  CloudFront `/hubs/*` -> ALB (CloudFront prefix list + `X-Origin-Verify`) ->
  one ARM64 task. Opt-in (~$40/month): `Production/deploy.ps1 -Only realtime`.

## Auto deploy from GitHub

The backend repo `AWS-Final-Project-Season-4/student-flea-market-be` deploys the API stack (`student-market-dev`)
on every push to its `main` (`.github/workflows/deploy-api.yml` there; also runnable by hand: Actions → Deploy API →
Run workflow):

1. `dotnet test`. A red test stops the deploy.
2. EF migrations: `dotnet ef database update` against Supabase, with the connection string read from SSM
   (`/student-market/dev/api/ConnectionStrings/DefaultConnection`, masked in the log). Migrations run before the new
   code goes live, so keep them backward compatible (add first, drop in a later release).
3. `sam build` of `aws/iac/api.yaml` from this repo (sparse checkout) and `sam deploy`, keeping the parameters of
   the deployed stack (CORS origins, SMTP user, Google client ID, origin verify are never reset).
4. Smoke test through CloudFront: `/health`, `/api/Items/categories`, `/api/Items/search` and one item detail
   (these query the database, so a schema mismatch turns the run red).
5. Realtime hub, only when `student-market-dev-realtime` exists: the image is built in CodeBuild
   (`student-market-dev-build`), then only the stack's `ImageTag` changes (previous template, other parameters kept).

AWS access goes through GitHub OIDC (`github-deploy.yaml`, stack `student-market-dev-github-deploy`): the role
`student-market-dev-github-deploy` can be assumed only by workflows of the backend repo on `main` (matched by the
immutable OIDC subject with owner/repo IDs, parameter `GitHubSubjectPrefix`; read it with
`gh api repos/<owner>/<repo>/actions/oidc/customization/sub`) and can only change the API stack's own resources, read the DB connection string, run the image build and
roll the realtime hub to a new image.
No AWS keys are stored in GitHub. One-time setup (done):

```powershell
aws cloudformation deploy --template-file .\aws\iac\github-deploy.yaml --stack-name student-market-dev-github-deploy `
  --capabilities CAPABILITY_NAMED_IAM --profile student-market --region ap-southeast-1 `
  --parameter-overrides GitHubSubjectPrefix=repo:AWS-Final-Project-Season-4@338390776/student-flea-market-be@1406637413
```

The role ARN and artifact bucket are written directly in the backend workflow (not secrets).

Not automated:
- Secrets (`Production/deploy.ps1 -Only api` writes SSM) and the edge and media stacks (`deploy.ps1 -Only edge|media`).
- Creating or deleting the realtime stack (`deploy.ps1 -Only realtime` / `teardown.ps1 -Only realtime`), and changes
  to `aws/iac/realtime.yaml` (CI reuses the deployed template).
- Changes to `aws/iac/api.yaml` here are picked up on the next backend deploy (or run the backend workflow by hand).
