---
name: nestjs-redis-cache
description: >
  Use when reading or writing cache, implementing Redis-backed features (denylist, RTR families, OTP rate limits, sessions), or wiring a CacheModule/RedisModule in NestJS services.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# NestJS Redis Cache Abstraction

## Why `ICacheService` + Symbol Token

Injecting `ioredis` directly into services couples business logic to Redis specifics (connection options, error types, command signatures) and makes tests depend on a real or mocked Redis client. An `ICacheService` interface with a `Symbol` injection token lets you swap implementations at the provider level without touching call sites.

Use a `Symbol` (not a string) for the token when the interface is module-internal. Use a string constant when the token must be shared across module boundaries — string tokens are compared by value and work without importing the same `Symbol` reference.

```typescript
export const CACHE_PROVIDER = Symbol('CACHE_PROVIDER');
// Inject: @Inject(CACHE_PROVIDER) private readonly cache: ICacheService
```

## `@Global()` Cache Module

Marking the cache module `@Global()` is correct when cache is an infrastructure concern used by nearly every domain module. The tradeoff: global providers are invisible in module dependency graphs, making it harder to trace where `CACHE_PROVIDER` is consumed. Document it explicitly. Import the global module exactly once (in `AppModule`). Importing it a second time in a feature module causes a duplicate provider error.

## Factory Provider: Redis vs InMemory

The factory pattern lets the same codebase run without Redis in CI/dev environments:

```typescript
{
  provide: CACHE_PROVIDER,
  inject: [ConfigService, RedisCacheService, InMemoryCacheService],
  useFactory: (
    config: ConfigService,
    redis: RedisCacheService,
    memory: InMemoryCacheService,
  ): ICacheService => (config.get<boolean>('redis.enabled') ? redis : memory),
}
```

Both implementations must be declared as providers so NestJS can instantiate them. The factory selects one at boot time — the unused implementation is instantiated but never called. If `InMemoryCacheService` has side effects on construction (e.g. it tries to connect), extract the connection to `onModuleInit`.

## `ioredis` Setup

```typescript
const client = new Redis({
  host: config.get('redis.host'),
  port: config.get('redis.port'),
  password: config.get('redis.password'),
  tls: config.get('redis.tls') ? { rejectUnauthorized: false } : undefined,
  lazyConnect: false,         // connect eagerly so startup failures are obvious
  enableReadyCheck: true,
  maxRetriesPerRequest: 3,
  retryStrategy: (times) => Math.min(times * 100, 3000),
});

client.on('connect', () => logger.log('Redis connected'));
client.on('error', (err) => logger.error('Redis error', err));
```

`retryStrategy` returning a number schedules a reconnect after that many ms. Returning `null` disables reconnection (appropriate for the in-memory fallback path). Always handle the `error` event — an unhandled `error` event on an EventEmitter crashes the process in Node.js.

TLS with `rejectUnauthorized: false` accepts self-signed certificates, which is common for managed Redis (Upstash, Redis Cloud). For strict environments, pass the CA cert instead.

Implement `OnModuleDestroy` to call `client.quit()` — graceful disconnect, flushes pending commands. `client.disconnect()` is a hard disconnect that may lose in-flight commands.

## Interface Methods

Expose the minimum surface your use cases require. Expanding the interface later is cheap; shrinking it breaks all implementations.

**Strings** — `get`, `set` (with optional `EX`/`KEEPTTL` mode), `del`, `ttl`, `expire`. Cover 80% of use cases.

**Sorted sets** — `zadd`, `zrangebyscore`, `zrem`, `zcard`. Use when you need time-ordered data or score-based range queries. The canonical use case is a rate-limit window: score = timestamp, query by score range to count events in a window, and `zremrangebyscore` to prune expired entries atomically.

**Regular sets** — `sadd`, `smembers`, `srem`, `sismember`. Use for membership checks where order doesn't matter and you need whole-set invalidation (e.g. token families: `sadd family:<id> <tokenHash>`, then `del family:<id>` to revoke all tokens in the family at once).

## Sorted Sets for TTL-Aware Denylist

Using a sorted set with `score = expiry epoch` solves the self-cleaning problem:

```typescript
// Add to denylist
await cache.zadd('token-denylist', payload.exp, payload.jwtId);

// Check membership (O(log N) vs O(1) for strings, acceptable at scale)
const results = await cache.zrangebyscore('token-denylist', payload.exp, '+inf');
const isDenied = results.includes(payload.jwtId);

// Prune expired entries (run periodically or on each check)
await cache.zremrangebyscore('token-denylist', '-inf', Math.floor(Date.now() / 1000));
```

Alternatively, use a string key per token (`token-denylist:<jwtId>`) with Redis TTL set to the remaining token lifetime. Simpler and O(1) for lookup, but entries accumulate until TTL expires individually. Both patterns are valid; string-per-token is easier to reason about.

## Regular Sets for Token Families

```typescript
// On login: create family
await cache.sadd(`family:<familyId>`, initialTokenHash);

// On rotation: add new token to family
await cache.sadd(`family:<familyId>`, newTokenHash);

// On reuse detection: invalidate entire family
await cache.del(`family:<familyId>`);
await cache.set(`family:invalidated:<familyId>`, '1', 'EX', refreshTtlSeconds);
```

The invalidated key is separate from the family set so it persists after deletion and prevents a race where a concurrent request checks the family set before the `del` propagates.

## Key Naming Conventions

Prefix every key with a domain identifier and use `:` as separator: `token-denylist:<jwtId>`, `rt:<hash>`, `family:<id>`, `otp:<userId>:<action>`, `session:<sessionId>`.

Never use JSON as a key. Redis keys are compared as byte strings; a JSON key with unordered properties will miss on lookup if the serialisation order differs. Composite keys should use a stable, ordered format: `domain:field1:field2`.

Avoid spaces and special characters in keys except `:` as separator. They're valid in Redis but cause friction in CLI inspection and logging.

## `set(key, value, 'EX', ttl)` vs `expire()` Separately

`SET key value EX ttl` is atomic — the value and expiry are set in a single command. Using `SET` followed by `EXPIRE` creates a window where the key exists without a TTL: if the process crashes between the two commands, the key lives forever. Always use the inline `EX` option for security-sensitive keys (tokens, denylist entries).

`KEEPTTL` updates the value without modifying the existing TTL. Use it when refreshing data in place (e.g. updating `usedAt` on a refresh token metadata object) without wanting to reset the expiry. If the key doesn't exist, `KEEPTTL` stores the value without any TTL — the key becomes persistent. Guard with a `ttl()` check if this is a concern.

## InMemory Fallback: What to Implement

The InMemory implementation must faithfully implement TTL expiry (use `setTimeout` or check timestamps on read), `del`, `get`, and `set` with `EX`. It does not need to implement sorted set operations with score-based range queries or set membership union/intersection — these are O(N) in memory and the InMemory path is only for environments without Redis where these advanced operations shouldn't be used anyway.

If a call site uses sorted set methods, document that they require Redis and either throw with a clear message in the InMemory implementation or implement a best-effort approximation (array sorted by score). Silently returning empty results is the worst option — it causes the application to behave differently between environments.
