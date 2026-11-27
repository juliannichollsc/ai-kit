# Cache-Aside Pattern with Redis

## Overview

Wrap DynamoDB reads with a Redis cache layer to reduce latency and RCU consumption. The pattern:

1. Check Redis for the cached value.
2. On a cache hit, return immediately.
3. On a cache miss, query DynamoDB.
4. Populate the cache with the result.
5. Return the result.

The application manages the cache explicitly — there is no automatic synchronisation between Redis and DynamoDB. This places responsibility on the write paths to keep the cache consistent.

---

## Key Schema

Use a deterministic, namespaced key format so keys are legible in monitoring and do not collide across entities:

```
permissions:{roleId}
```

Examples: `permissions:admin`, `permissions:viewer-readonly`.

For multi-tenant systems, prefix with a tenant identifier: `{tenantId}:permissions:{roleId}`.

---

## Read Path: get → miss → query → set

```typescript
async getPermissions(roleId: string): Promise<Permission[]> {
  const cacheKey = `permissions:${roleId}`;

  const cached = await this.redis.get(cacheKey);
  if (cached) {
    return JSON.parse(cached) as Permission[];
  }

  const result = await this.docClient.send(
    new QueryCommand({
      TableName: this.tableName,
      KeyConditionExpression: 'roleId = :roleId',
      ExpressionAttributeValues: { ':roleId': roleId },
      ProjectionExpression: 'roleId, permissionId, #st',
      ExpressionAttributeNames: { '#st': 'status' },
    }),
  );

  const items = (result.Items ?? []) as Permission[];
  await this.redis.set(cacheKey, JSON.stringify(items), 'EX', 3600);
  return items;
}
```

**TTL:** 3600 seconds (1 hour) is a safe starting point. Tune based on:

- How frequently permissions change in practice.
- The acceptable staleness window for your use case.
- Whether you have explicit invalidation on writes (see below) — if you do, a longer TTL is safe because invalidation keeps the cache fresh on mutation.

---

## Write Path: invalidate before writing

Delete the cache key **before** executing the DynamoDB write. This prevents a window where the old cached value is served to readers that arrive after a successful write but before the cache is cleared.

```typescript
async upsertPermission(roleId: string, permissionId: string): Promise<void> {
  const cacheKey = `permissions:${roleId}`;

  // Invalidate first, then write to DynamoDB.
  await this.redis.del(cacheKey);

  await this.docClient.send(
    new PutCommand({
      TableName: this.tableName,
      Item: {
        roleId,
        permissionId,
        createdAt: new Date().toISOString(),
      },
    }),
  );
}
```

Apply the same invalidation before `UpdateCommand`:

```typescript
async updatePermissionStatus(
  roleId: string,
  permissionId: string,
  newStatus: string,
): Promise<void> {
  const cacheKey = `permissions:${roleId}`;

  await this.redis.del(cacheKey);

  await this.docClient.send(
    new UpdateCommand({
      TableName: this.tableName,
      Key: { roleId, permissionId },
      UpdateExpression: 'SET #st = :status, updatedAt = :updatedAt',
      ExpressionAttributeNames: { '#st': 'status' },
      ExpressionAttributeValues: {
        ':status': newStatus,
        ':updatedAt': new Date().toISOString(),
      },
      ConditionExpression: 'attribute_exists(roleId)',
    }),
  );
}
```

---

## Why Delete Before, Not After

| Timing | Risk |
|--------|------|
| Delete **after** write | A reader between the write and the delete sees stale data. After the delete, the next read repopulates correctly — but the window exists. |
| Delete **before** write | If the write fails, the cache is already gone. The next read repopulates from DynamoDB with the unchanged data — no stale value is ever served. |

Deleting before introduces one extra DynamoDB read in the failure case. That is a cheap, correct trade-off.

---

## What Happens if the Write Fails After Cache Deletion

1. `redis.del(key)` succeeds — cache is empty.
2. `PutCommand` / `UpdateCommand` throws.
3. The error is caught, logged, and rethrown (see `error-handling-logging.md`).
4. The next reader finds no cache entry and queries DynamoDB.
5. DynamoDB returns the _unchanged_ item (the write never landed).
6. Redis is repopulated with the correct, pre-mutation data.

The system self-heals on the next read with zero manual intervention.

---

## Injecting Redis

Inject the Redis client through NestJS DI. A common pattern using `ioredis`:

```typescript
// redis.module.ts
import { Module } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import Redis from 'ioredis';

export const REDIS_CLIENT = 'REDIS_CLIENT';

@Module({
  providers: [
    {
      provide: REDIS_CLIENT,
      useFactory: (config: ConfigService) =>
        new Redis({
          host: config.get<string>('redis.host'),
          port: config.get<number>('redis.port'),
        }),
      inject: [ConfigService],
    },
  ],
  exports: [REDIS_CLIENT],
})
export class RedisModule {}
```

```typescript
// In the feature service
constructor(
  @Inject(REDIS_CLIENT) private readonly redis: Redis,
  private readonly awsConfig: AwsConfigService,
) {
  this.docClient = this.awsConfig.getDynamoDBDocumentClient();
}
```

---

## Caching Empty Results

When DynamoDB returns zero items, caching an empty array is intentional — it prevents stampedes where many concurrent requests all miss the cache and hit DynamoDB simultaneously for a role with no permissions.

```typescript
// Cache empty arrays too — prevents cache stampede on missing roles.
await this.redis.set(cacheKey, JSON.stringify(items), 'EX', 3600);
```

Use a shorter TTL for empty results if new permissions are frequently added for previously-empty roles.
