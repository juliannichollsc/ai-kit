---
name: nestjs-aws-dynamodb
description: >
  Use when implementing DynamoDB access in NestJS services using AWS SDK v3, including client setup, query/put/update operations, cache-aside with Redis, and error handling with OpenTelemetry-style logging.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# NestJS DynamoDB with AWS SDK v3

## What This Skill Covers

This skill defines the canonical pattern for accessing AWS DynamoDB from NestJS services. It addresses:

- **Client setup** — injectable `AwsConfigService` that resolves credentials from the AWS provider chain (IAM in ECS, env vars locally) without hardcoding.
- **CRUD operations** — `QueryCommand`, `PutCommand`, and `UpdateCommand` using `@aws-sdk/lib-dynamodb` with correct expression handling for reserved words and condition expressions.
- **Read performance** — cache-aside with Redis to reduce DynamoDB RCU consumption and latency.
- **Observability** — structured error handling and OTel-compatible logging with `AppLogger`.

## When to Use

Apply this skill whenever a task involves:

- Writing or reviewing a NestJS service that reads from or writes to DynamoDB.
- Setting up `AwsConfigService` or `AwsModule` in a new feature module.
- Adding or modifying `QueryCommand`, `PutCommand`, or `UpdateCommand` calls.
- Implementing or auditing a Redis cache layer over DynamoDB reads.
- Reviewing error handling, `ConditionalCheckFailedException` handling, or logging conventions in a DynamoDB service.

## Key Constraints

- **Never hardcode credentials.** The AWS SDK credential provider chain handles both local (env vars) and ECS (IAM role) transparently.
- **Always use `DynamoDBDocumentClient`**, not the raw `DynamoDBClient`, in domain services.
- **Never use `Scan` in a hot read path.** Use `Query` with a partition key, or add a GSI.
- **Alias reserved words** (`status`, `name`, `role`, `data`, etc.) in all expression parameters via `ExpressionAttributeNames`.
- **Invalidate the Redis cache before writing** to DynamoDB, not after.

## Internal Docs

Read the relevant doc before generating or reviewing code. Each doc is self-contained.

| Doc | What it covers |
|-----|---------------|
| [`docs/dynamodb-commands.md`](./docs/dynamodb-commands.md) | `AwsConfigService` factory, module wiring, `QueryCommand` / `PutCommand` / `UpdateCommand` with full expression options, table key design, and IAM permissions. |
| [`docs/cache-aside-pattern.md`](./docs/cache-aside-pattern.md) | Full cache-aside implementation: read path (get → miss → query → set), write path (del before write), TTL guidance, Redis injection, and failure behaviour. |
| [`docs/error-handling-logging.md`](./docs/error-handling-logging.md) | Per-operation try/catch structure, OTel-format logging with `AppLogger`, when to throw `Error` vs `BadRequestException`, `ConditionalCheckFailedException` handling, and `Query` vs `Scan` guidance. |

## Packages

```
@aws-sdk/client-dynamodb   # DynamoDBClient, ConditionalCheckFailedException
@aws-sdk/lib-dynamodb      # DynamoDBDocumentClient, QueryCommand, PutCommand, UpdateCommand
ioredis                    # Redis client (cache-aside pattern)
```
