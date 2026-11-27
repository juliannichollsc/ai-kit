---
name: nestjs-auth-jwt-guard
description: >
  Use when implementing or modifying JWT access token guards, refresh token rotation (RTR), token denylist checks, or auth strategies in NestJS.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# NestJS Auth: JWT Guard + Refresh Token Rotation

## `CanActivate` vs `PassportStrategy` for Access Tokens

`PassportStrategy` wraps Passport.js, which adds overhead (serialize/deserialize cycle, session hooks) and obscures the token extraction and validation flow. For access token guards where you control the full implementation, `CanActivate` gives direct access to the execution context, explicit error codes, and straightforward denylist integration.

Use `passport-custom` (a strategy that delegates entirely to a `validate` callback) when you need Passport's `AuthGuard` ecosystem — e.g. when mixing with existing Passport strategies or using `@UseGuards(AuthGuard('custom-name'))` decorators. For a standalone guard, `CanActivate` is simpler and has less indirection.

## Token Extractor Pattern

Injecting extractors as an array lets you add or remove extraction sources (Bearer header, cookie, query param) without modifying the guard:

```typescript
export const AUTH_TOKEN_EXTRACTORS = 'AUTH_TOKEN_EXTRACTORS';
// Use a string constant, not Symbol — this token is used across module boundaries

// Provider registration
{
  provide: AUTH_TOKEN_EXTRACTORS,
  useValue: [
    (req: Request) => req.headers.authorization?.startsWith('Bearer ')
      ? req.headers.authorization.slice(7)
      : undefined,
    (req: Request) => req.cookies?.accessToken,
  ],
}

// Guard
constructor(
  @Inject(AUTH_TOKEN_EXTRACTORS)
  private readonly extractors: Array<(req: Request) => string | undefined>,
) {}

private extractToken(req: Request): string | undefined {
  for (const extractor of this.extractors) {
    const token = extractor(req);
    if (token) return token;
  }
  return undefined;
}
```

This pattern also makes testing straightforward: inject a single extractor that returns a fixed token.

## Claims Validation: `iss`, `aud`, `scope`

Validate these claims when all tokens in circulation were issued with them. During a migration from an old auth system, tokens in the wild may lack `iss`/`aud`, making strict validation a breaking change. Typical safe approach:

1. Add claim validation as commented-out code from the start
2. Set a migration deadline: all old tokens expire by `exp`
3. Enable validation after the last old token has expired

`scope` validates the token's intent: `access` tokens should not be usable where `service` tokens are expected and vice versa. Enforce this at the guard or endpoint level, not only in the JWT payload.

## Denylist in Redis: Sorted Set vs String-Per-Token

**String-per-token** (`SET token-denylist:<jwtId> revoked EX <remainingTtl>`): O(1) lookup, auto-expires individually, simple. Preferred for most cases.

**Sorted set** with `score = expiry epoch`: allows batch operations — inspect all revoked tokens, clean up expired members in bulk with `ZREMRANGEBYSCORE`. Adds complexity for no lookup-performance benefit. Use only if you need operational visibility into the denylist or bulk revocation.

For the string-per-token approach, set TTL to `payload.exp - now`. If `remainingTtl <= 0`, the token is already expired — no need to denylist it, the JWT verification step will catch it.

```typescript
const remainingTtl = payload.exp - Math.floor(Date.now() / 1000);
if (remainingTtl > 0) {
  await this.cache.set(`token-denylist:${payload.jwtId}`, '1', 'EX', remainingTtl);
}
```

## Structured Guard Logging

Log at `warn` level for all auth failures, not `error` — auth failures are expected events, not application errors. Include enough context to reconstruct an incident without logging the token itself:

```typescript
this.logger.warn('JWT validation failed', {
  code: 'ACCESS_TOKEN_EXPIRED',
  sub: payload?.sub ?? 'unknown',
  jwtId: payload?.jwtId ?? 'unknown',
  method: request.method,
  path: request.path,
  ip: request.ip,
});
```

Never log the raw token. Log `jwtId` (the UUID from the payload) for correlation with the denylist.

## RTR: Refresh Token Rotation Full Flow

1. **Login**: generate token pair. Hash the refresh token (SHA-256). Store hash in Redis with metadata including `familyId` (new UUID), `usedAt: undefined`, `refreshCount: 0`. Issue raw token to client.
2. **Refresh**: hash the incoming token. Look up `rt:<hash>` in Redis.
   - Not found → `REFRESH_TOKEN_EXPIRED` (token already consumed or never issued)
   - Family invalidated → `SESSION_INVALIDATED`
   - `usedAt` is set → reuse detected → invalidate family → `REFRESH_TOKEN_REUSE`
   - Valid → set `usedAt = now`, generate new token pair, store new hash with incremented `refreshCount` and same `familyId`.
3. **Logout / password change**: denylist the access token, delete the refresh token key, optionally mark family as invalidated.

The `usedAt` marker is set **before** issuing new tokens. If new token issuance fails after marking `usedAt`, the user is locked out of that session. Acceptable tradeoff — the alternative (mark after issuance) allows double-spending. On lockout, the user re-authenticates.

## Token Families: Reuse Detection and Family Invalidation

A family groups all refresh tokens from one login session. On reuse detection (a token whose `usedAt` is already set is presented again), it means either replay attack or token theft. The correct response is invalidating the entire family:

```typescript
await this.cache.set(
  `family:invalidated:${tokenData.familyId}`,
  '1',
  'EX',
  maxRefreshTtlSeconds,
);
throw new UnauthorizedException({ code: 'REFRESH_TOKEN_REUSE' });
```

Check family invalidation **before** checking `usedAt`. A race condition where two requests arrive with the same token simultaneously should result in both being rejected, not one succeeding. Checking family invalidation first means the second concurrent request sees the invalidated family even if it passes the `usedAt` check.

## `hashToken()`: SHA-256, Never Raw Tokens in Redis

Store only the hash. If Redis is compromised, the attacker gets hashes, not live tokens. SHA-256 is sufficient — no salt needed because refresh tokens have enough entropy (256-bit random). Use `crypto.createHash('sha256').update(token).digest('hex')`.

Never log the raw token. Log the hash if you need to correlate log entries with Redis keys (the hash is in both places).

## Error Response Structure

```typescript
{ statusCode: 401, code: 'TOKEN_REVOKED', message: 'Access token has been revoked' }
```

The `code` string is load-bearing for clients: it allows programmatic handling (e.g. `TOKEN_EXPIRED` triggers a refresh attempt, `SESSION_INVALIDATED` triggers re-login, `TOKEN_REUSE` triggers a security alert to the user). A bare HTTP status code forces clients to parse the message string, which is brittle.

Throw as: `throw new UnauthorizedException({ code, message })`. NestJS serialises the object as the response body. The `statusCode` field in the object is optional — the HTTP status code comes from the exception class.

Common codes:
- `TOKEN_MISSING` — no extractor found a token
- `ACCESS_TOKEN_EXPIRED` — `TokenExpiredError` from JWT verify
- `ACCESS_TOKEN_INVALID` — any other JWT verify failure
- `TOKEN_REVOKED` — found in denylist
- `REFRESH_TOKEN_EXPIRED` — key not in Redis (consumed or TTL elapsed)
- `SESSION_INVALIDATED` — family invalidation key exists
- `REFRESH_TOKEN_REUSE` — `usedAt` already set (attack)
