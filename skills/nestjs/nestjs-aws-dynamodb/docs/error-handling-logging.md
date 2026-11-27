# Error Handling and Observability

## Core Rule: One try/catch per Operation

Wrap each DynamoDB call (or each logical unit of work that includes a cache operation + a DynamoDB call) in its own `try/catch`. Do not share a single `try` block across unrelated operations — this makes it impossible to attribute errors to the right call and produces misleading log messages.

```typescript
// Correct: one try/catch per logical operation
async getPermissions(roleId: string): Promise<Permission[]> {
  try {
    // cache check + QueryCommand
  } catch (error) {
    // handle
  }
}

async upsertPermission(roleId: string, permissionId: string): Promise<void> {
  try {
    // cache invalidation + PutCommand
  } catch (error) {
    // handle
  }
}
```

---

## Logging with AppLogger in OTel Format

Use the OpenTelemetry semantic convention attribute names so structured log backends (Datadog, CloudWatch Logs Insights, Grafana) can correlate logs with traces automatically.

```typescript
this.logger.error('Failed to get permissions from DynamoDB', {
  'error.message': error?.message,
  'error.stack': error?.stack,
  'code.namespace': AuthzService.name,
  'code.function': 'getPermissions',
  roleId,
});
```

Required attributes:

| Attribute | Value |
|-----------|-------|
| `error.message` | `error?.message` |
| `error.stack` | `error?.stack` |
| `code.namespace` | `ClassName.name` (e.g. `AuthzService.name`) |
| `code.function` | Method name as a string literal |

Add domain context attributes (`roleId`, `permissionId`, etc.) so the log is self-contained without needing to cross-reference traces.

---

## When to Rethrow as `Error` vs `BadRequestException`

| Path | Exception | Reason |
|------|-----------|--------|
| Read paths (`getPermissions`, `getRole`) | `throw new Error(message)` | Caller is another service or middleware — a raw `Error` is appropriate; `HttpErrorFilter` maps it to 500 internally, and the caller decides how to surface it. |
| Write paths triggered by client input (`upsertPermission`, `updatePermissionStatus`) | `throw new BadRequestException(message)` | The HTTP layer sees a 400, which `HttpErrorFilter` surfaces to the client with a meaningful body. |

```typescript
// Read path
async getPermissions(roleId: string): Promise<Permission[]> {
  try {
    // ...
  } catch (error) {
    this.logger.error('Failed to get permissions from DynamoDB', {
      'error.message': error?.message,
      'error.stack': error?.stack,
      'code.namespace': AuthzService.name,
      'code.function': 'getPermissions',
      roleId,
    });
    throw new Error(`Could not retrieve permissions for role ${roleId}`);
  }
}

// Write path
async upsertPermission(roleId: string, permissionId: string): Promise<void> {
  try {
    // ...
  } catch (error) {
    this.logger.error('Failed to upsert permission', {
      'error.message': error?.message,
      'error.stack': error?.stack,
      'code.namespace': AuthzService.name,
      'code.function': 'upsertPermission',
      roleId,
      permissionId,
    });
    throw new BadRequestException('Could not save permission');
  }
}
```

---

## Handling `ConditionalCheckFailedException`

`ConditionalCheckFailedException` is thrown by DynamoDB when a `ConditionExpression` fails:

- `PutCommand` with `attribute_not_exists(pk)` — item already exists.
- `UpdateCommand` with `attribute_exists(pk)` — item does not exist.

Catch it specifically before the general catch to provide a precise error message:

```typescript
import { ConditionalCheckFailedException } from '@aws-sdk/client-dynamodb';

async upsertPermission(roleId: string, permissionId: string): Promise<void> {
  try {
    await this.redis.del(`permissions:${roleId}`);
    await this.docClient.send(
      new PutCommand({
        TableName: this.tableName,
        Item: { roleId, permissionId, createdAt: new Date().toISOString() },
        ConditionExpression: 'attribute_not_exists(roleId)',
      }),
    );
  } catch (error) {
    if (error instanceof ConditionalCheckFailedException) {
      this.logger.warn('Permission already exists — skipping upsert', {
        'code.namespace': AuthzService.name,
        'code.function': 'upsertPermission',
        roleId,
        permissionId,
      });
      throw new BadRequestException(
        `Permission ${permissionId} already exists for role ${roleId}`,
      );
    }
    this.logger.error('Failed to upsert permission', {
      'error.message': error?.message,
      'error.stack': error?.stack,
      'code.namespace': AuthzService.name,
      'code.function': 'upsertPermission',
      roleId,
      permissionId,
    });
    throw new BadRequestException('Could not save permission');
  }
}
```

Import `ConditionalCheckFailedException` from `@aws-sdk/client-dynamodb` (the low-level package), not from `@aws-sdk/lib-dynamodb`.

---

## `Query` vs `Scan` in Hot Paths

| Operation | Reads | RCU Impact | When to Use |
|-----------|-------|-----------|-------------|
| `Query` | Only items in the target partition | Proportional to items in partition | Always — when you have a partition key value |
| `Scan` | Entire table, every partition | Proportional to total table size | Never in a hot read path |

A `Scan` on a table with millions of items will consume the full table's read capacity every time it runs. This throttles other reads, drives up costs, and produces high tail latency.

If you find yourself reaching for `Scan` to answer a read, the access pattern is not supported by the current key design. Add a Global Secondary Index (GSI) instead.

```typescript
// Wrong — Scan in a hot path
const result = await this.docClient.send(
  new ScanCommand({ TableName: this.tableName }),
);

// Correct — Query on partition key
const result = await this.docClient.send(
  new QueryCommand({
    TableName: this.tableName,
    KeyConditionExpression: 'roleId = :roleId',
    ExpressionAttributeValues: { ':roleId': roleId },
  }),
);
```

---

## Initialising the Logger

Declare `AppLogger` as a class-level property so log messages carry the correct `context` label. If injected, call `setContext(ClassName.name)` in the constructor body:

```typescript
constructor(
  private readonly awsConfig: AwsConfigService,
  private readonly logger: AppLogger,
) {
  this.logger.setContext(AuthzService.name);
  this.docClient = this.awsConfig.getDynamoDBDocumentClient();
}
```
