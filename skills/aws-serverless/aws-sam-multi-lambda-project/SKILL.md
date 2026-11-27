---
name: aws-sam-multi-lambda-project
description: >
  Structure and conventions for an AWS SAM repository that deploys many Lambdas
  (Python and/or Node) from a single template: per-function folders and deps,
  Globals, SSM-path parameters, environment conditions, explicit least-privilege
  roles, VPC only where needed, timezone-aware schedules, log retention, and
  per-environment samconfig. Use when creating or reviewing template.yaml,
  samconfig.toml, adding a new Lambda, wiring secrets, or setting up SAM CI deploys.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# AWS SAM — Multi-Lambda Project

One `template.yaml`, many functions, one stack per environment. It scales well to
~20 functions if the template stays disciplined; past that, split by bounded
context into nested applications or separate stacks.

## Reference docs

| Topic | Read |
|---|---|
| Compact, complete template showing every section in order | `docs/template-anatomy.md` |
| samconfig per environment, build/validate flags, CI deploy via OIDC | `docs/environments-and-deploy.md` |

## 1. Repository layout

```
template.yaml
samconfig.toml
src/
  orders-ingest/        # Python: lambda_function.py, requirements.txt, services/, models.py
  orders-webhook/       # Node 22 ESM: index.js, package.json, utils/
  shared/               # only if packaged as a Lambda Layer — never imported by relative path
tests/ or src/<fn>/tests/
requirements-dev.txt    # pytest, testcontainers… never inside a function's requirements.txt
```

- Each function owns its dependency manifest. `CodeUri: src/<fn>/` packages only that folder.
- Dev/test dependencies stay out of function manifests — they bloat the zip and cold start.
- Code shared between functions goes in a **Layer** or a published package. Copy-pasted
  `util.py` / `logger.py` across ten folders drifts within months.

## 2. Globals

```yaml
Globals:
  Function:
    Runtime: python3.12
    Architectures: [arm64]          # cheaper, faster for most workloads; check native deps
    Timeout: 30
    MemorySize: 512
    Tracing: Active
    LoggingConfig:
      LogFormat: JSON
      ApplicationLogLevel: INFO
      SystemLogLevel: WARN
    Environment:
      Variables:
        APP_ENV: !Ref Environment
        POWERTOOLS_SERVICE_NAME: orders
    Tags:
      Project: orders
      Environment: !Ref Environment
      ManagedBy: sam
```

Override per function only what differs (runtime, timeout, memory). Native JSON
logging lets CloudWatch Logs Insights query fields without custom formatters.

## 3. Parameters: environment + SSM *paths*, never values

```yaml
Parameters:
  Environment:
    Type: String
    AllowedValues: [development, staging, production]
  DbPasswordParam:
    Type: String
    Default: /orders/db/password          # the PATH; the function resolves the value at runtime
  PrivateSubnetIds:
    Type: AWS::SSM::Parameter::Value<List<AWS::EC2::Subnet::Id>>
    Default: /platform/network/private-subnet-ids
  LambdaSecurityGroupIds:
    Type: AWS::SSM::Parameter::Value<List<AWS::EC2::SecurityGroup::Id>>
    Default: /platform/network/lambda-sg-ids
```

- **Secrets**: pass the SSM/Secrets Manager *name* as an env var (`DB_PASSWORD_PARAM`)
  and resolve it in code with a cached client (or the Parameters & Secrets extension).
  Lambda env vars are visible to anyone with `lambda:GetFunctionConfiguration`.
- **Network IDs**: a common mistake is a `Mappings` block full of subnet, security
  group and VPC endpoint IDs per environment. They rot when infrastructure is rebuilt.
  Let the network stack publish them to SSM and consume them with typed SSM parameters.
- **Account IDs**: never literal. Use `${AWS::AccountId}`, `${AWS::Region}`, `${AWS::Partition}`.

## 4. Conditions instead of copies

```yaml
Conditions:
  IsProduction: !Equals [!Ref Environment, production]

# inside a resource
ReservedConcurrentExecutions: !If [IsProduction, 20, !Ref AWS::NoValue]
```

Use `!If [..., ..., !Ref AWS::NoValue]` to omit a property or a whole policy statement.
Keep the number of conditions small; if prod and dev diverge structurally, they are
different stacks.

## 5. IAM: one explicit role per function

```yaml
OrdersIngestRole:
  Type: AWS::IAM::Role
  Properties:
    AssumeRolePolicyDocument:
      Version: "2012-10-17"
      Statement:
        - Effect: Allow
          Principal: { Service: lambda.amazonaws.com }
          Action: sts:AssumeRole
    ManagedPolicyArns:
      - !Sub arn:${AWS::Partition}:iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole
    Policies:
      - PolicyName: runtime
        PolicyDocument:
          Version: "2012-10-17"
          Statement:
            - Effect: Allow
              Action: [ssm:GetParameter, ssm:GetParameters]
              Resource: !Sub arn:${AWS::Partition}:ssm:${AWS::Region}:${AWS::AccountId}:parameter/orders/*
            - Effect: Allow
              Action: sqs:SendMessage
              Resource: !GetAtt OrdersEventsQueue.Arn
```

| Option | Use when |
|---|---|
| SAM policy templates (`SQSPollerPolicy`, `SSMParameterReadPolicy`) on the function | Small projects; quick and already least-privilege per resource |
| Explicit `AWS::IAM::Role` per function | Many functions, auditors, cross-account, or you need conditions |

Do not mix both on the same function. Never share one role across functions — the
union of permissions becomes everyone's permissions. Scope SSM to the function's own
path prefix, and add `kms:Decrypt` on the CMK if SecureStrings use a customer key.

## 6. VPC only where required

Attach `VpcConfig` only to functions that reach private resources (RDS, ElastiCache).
VPC functions need endpoints or NAT for every AWS API they call (SSM, SQS, S3…).
Webhook receivers and pure-AWS-API functions stay out of the VPC.

## 7. Schedules with time zones

```yaml
Events:
  WeeklyClose:
    Type: ScheduleV2
    Properties:
      ScheduleExpression: cron(59 23 ? * SUN *)
      ScheduleExpressionTimezone: America/New_York
      Input: '{"job": "weekly-close", "scope": "all"}'
      RetryPolicy: { MaximumRetryAttempts: 0 }
```

A common mistake is hand-converting local time to UTC in the cron and documenting
the conversion in a comment; it breaks on daylight-saving changes and misleads readers.
`Input` lets one function serve several triggers — route on a single, validated
field (`job`) at the top of the handler and reject unknown values.

## 8. Logs, APIs, outputs

- Declare `AWS::Logs::LogGroup` per function (`/aws/lambda/${FunctionName}`) with
  `RetentionInDays` (e.g. 14 non-prod, 90 prod). Implicit log groups never expire.
- `Cors: "'*'"` on an API is a mistake for anything authenticated. Set explicit origins.
- Output URLs and ARNs other stacks or the frontend need; publish them to SSM too.

## Checklist

- [ ] Each function folder has its own manifest; no dev deps inside
- [ ] Globals set runtime, arch, tracing, JSON logging, tags
- [ ] No secrets or network IDs in parameters' values or Mappings
- [ ] One explicit role per function, SSM scoped to its path prefix
- [ ] `VpcConfig` only where needed; endpoints exist for the APIs it calls
- [ ] Schedules use `ScheduleV2` + `ScheduleExpressionTimezone`
- [ ] Explicit log groups with retention
- [ ] `sam validate --lint` passes; samconfig has one section per environment
