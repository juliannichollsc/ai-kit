# Environments and Deploy

## One stack per environment, one account per environment

Deploy the same template as `orders-development`, `orders-staging`,
`orders-production`, ideally in separate AWS accounts. Environment-specific values
live in `samconfig.toml`, not in `--parameter-overrides` typed in a terminal or
scattered through CI YAML.

## samconfig.toml

```toml
version = 0.1

[default.global.parameters]
stack_name = "orders"

[default.build.parameters]
cached = true
parallel = true

[default.validate.parameters]
lint = true

[development.deploy.parameters]
stack_name = "orders-development"
region = "us-east-1"
capabilities = "CAPABILITY_IAM CAPABILITY_NAMED_IAM"
resolve_s3 = true
s3_prefix = "orders"
confirm_changeset = false
fail_on_empty_changeset = false
parameter_overrides = "Environment=development AllowedOrigin=https://dev.app.example.com"
tags = "Project=orders Environment=development"

[production.deploy.parameters]
stack_name = "orders-production"
region = "us-east-1"
capabilities = "CAPABILITY_IAM CAPABILITY_NAMED_IAM"
resolve_s3 = true
s3_prefix = "orders"
confirm_changeset = false
fail_on_empty_changeset = false
parameter_overrides = "Environment=production AllowedOrigin=https://app.example.com"
tags = "Project=orders Environment=production"
```

```bash
sam validate --lint
sam build                                   # cached + parallel from [default.build]
sam deploy --config-env development
```

- `fail_on_empty_changeset = false` keeps CI green when nothing changed.
- `confirm_changeset = false` is required in CI (no TTY). Review happens earlier:
  the PR job creates a change set with `--no-execute-changeset` and posts it.
- Never put secret values in `parameter_overrides` — the file is committed.

## Build

- `sam build --cached --parallel` rebuilds only changed functions.
- Native Python deps (psycopg2, cryptography) must match the Lambda architecture.
  Use `--use-container` or wheels like `psycopg2-binary`/`psycopg[binary]` built for
  `manylinux` and the target arch (`arm64` vs `x86_64`).
- Node functions: commit `package-lock.json`; SAM runs `npm ci`-equivalent installs.
  Consider `Metadata: { BuildMethod: esbuild }` to bundle and tree-shake.

## Local execution

```bash
sam local invoke OrdersConsumerFunction -e events/sqs-orders.json --env-vars env.local.json
sam local start-api
```

A lighter pattern for Python: a `run_local.py` per function that loads `.env`,
pre-populates the secrets cache, builds a sample event and calls the handler
directly. Keep `.env` git-ignored and ship a `.env.template` with placeholder keys only.

## CI deploy with GitHub OIDC

```yaml
name: deploy
on:
  push:
    branches: [main, develop]

permissions:
  id-token: write
  contents: read

concurrency:
  group: sam-${{ github.ref_name }}
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ github.ref_name == 'main' && 'production' || 'development' }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - uses: actions/setup-node@v4
        with: { node-version: "22" }
      - uses: aws-actions/setup-sam@v2
        with: { use-installer: true }
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.DEPLOY_ROLE_ARN }}
          aws-region: us-east-1
      - run: sam validate --lint
      - run: sam build
      - run: sam deploy --config-env ${{ github.ref_name == 'main' && 'production' || 'development' }}
```

- The deploy role trusts only this repository and the matching GitHub Environment
  (`repo:acme/orders-backend:environment:production`). Production requires reviewers.
- No long-lived access keys, no personal access tokens unless a reusable workflow in
  another private repo truly needs them — prefer a GitHub App token scoped to that repo.
- Pin third-party actions to a tag or SHA; pin reusable workflows to a tag, not `@main`.

## Pull-request change set

```bash
sam deploy --config-env production --no-execute-changeset \
  | tee changeset.txt
```

Post `changeset.txt` as a PR comment. Replacements of stateful resources (tables,
queues, buckets) must be called out explicitly by the reviewer.

## Stateful resources

Add `DeletionPolicy: Retain` and `UpdateReplacePolicy: Retain` to DynamoDB tables,
S3 buckets and queues holding unprocessed work. A stack delete or a replacing update
must never take data with it.

## Rollback

- CloudFormation rolls back failed deploys automatically; check `UPDATE_ROLLBACK_FAILED`
  and resolve with `continue-update-rollback`.
- For behavioral rollback, redeploy the previous Git SHA. Gradual traffic shifting
  with `AutoPublishAlias` + `DeploymentPreference: { Type: Canary10Percent5Minutes }`
  and CloudWatch alarms gives automatic rollback for API functions.
