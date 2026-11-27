# Redis Rate Limiting — Atomic Patterns

## Key Schema

```
ratelimit:otp:{purpose}:{identifier}   # resend counter (1-hour window)
otp:attempts:{purpose}:{identifier}    # failed verify counter (OTP TTL window)
otp:{purpose}:{identifier}             # stored SHA-256 hash of the code
```

`identifier` is the email address or E.164 phone number of the recipient. Using the canonical form (lowercase email, `+` prefix for phone) is required — two representations of the same identity must map to the same key.

## The Race Condition: `INCR` + `EXPIRE` as Two Commands

Issuing `INCR` and then `EXPIRE` as separate commands leaves a window where a process crash or network partition between the two commands results in a key with no TTL. The rate-limit counter becomes immortal: the window never resets and the user is permanently rate-limited.

```typescript
// UNSAFE — do not use
const count = await this.redis.incr(key);
await this.redis.expire(key, 3600); // crash here → immortal key
if (count > maxResendsPerHour) throw new HttpException('Too many OTP requests', 429);
```

## The Fix: Atomic `INCR` + Conditional `EXPIRE`

Use `multi()` to pipeline the `INCR`, then conditionally set `EXPIRE` only on the first increment of the window.

```typescript
async checkRateLimit(
  purpose: string,
  identifier: string,
  maxResendsPerHour: number,
): Promise<void> {
  const key = `ratelimit:otp:${purpose}:${identifier}`;
  const [[, count]] = await this.redis.multi().incr(key).exec() as [[null, number]];

  if (count === 1) {
    // First resend in this window — set the TTL exactly once
    await this.redis.expire(key, 3600);
  }

  this.logger.debug(`OTP rate limit: purpose=${purpose} id=${identifier} count=${count}`);

  if (count > maxResendsPerHour) {
    throw new HttpException('Too many OTP requests', 429);
  }
}
```

Setting `EXPIRE` only when `count === 1` preserves the original window start time. If `EXPIRE` were called on every increment it would reset the 1-hour window on every resend, allowing an unbounded number of resends as long as they are spread slightly apart.

The `multi().incr(key).exec()` pipeline executes atomically on the Redis server. Even if the Node process crashes after receiving the result, the key was already incremented and will not get a TTL — but since `count > 1` on retry, the conditional `expire` branch is skipped. The window will self-expire within at most one hour from the first increment, which is the correct behavior.

## Why Not `SET key 0 NX EX 3600` + `INCR`

`SET ... NX EX` creates the key with a TTL only if it does not exist, then `INCR` bumps it. This looks atomic but resets the TTL every time the key is recreated — meaning if the key expired mid-window (e.g., the user waited an hour and one second), the window resets correctly, but it does not solve the race between key creation and first increment. The INCR+conditional EXPIRE pattern is simpler and has no race for the TTL-on-first-write case.

## Attempt Tracking on Verification

Track failed verification attempts separately from resend rate limiting.

```typescript
async recordFailedAttempt(
  purpose: string,
  identifier: string,
  maxAttempts: number,
  ttlSeconds: number,
): Promise<void> {
  const key = `otp:attempts:${purpose}:${identifier}`;
  const [[, count]] = await this.redis.multi().incr(key).exec() as [[null, number]];

  if (count === 1) {
    // Expire the attempt counter with the OTP itself
    await this.redis.expire(key, ttlSeconds);
  }

  if (count >= maxAttempts) {
    // Invalidate the OTP to prevent further guessing
    await this.redis.del(`otp:${purpose}:${identifier}`);
    throw new HttpException('Maximum verification attempts exceeded', 429);
  }
}

async clearAttempts(purpose: string, identifier: string): Promise<void> {
  await this.redis.del(`otp:attempts:${purpose}:${identifier}`);
}
```

Call `recordFailedAttempt` on every mismatch. Call `clearAttempts` on successful verification alongside deleting the OTP hash key. The attempt counter TTL matches the OTP TTL so stale counters do not accumulate.

## Logging Rules

- Log the resend `count` and `purpose`/`identifier` at `debug` level — visible in development, suppressed in production.
- Never log the OTP code or its hash at any level.
- Log at `warn` level when the rate limit threshold is reached, before throwing.

```typescript
this.logger.debug(`OTP rate limit: purpose=${purpose} id=${identifier} count=${count}`);
this.logger.warn(`OTP rate limit exceeded: purpose=${purpose} id=${identifier}`);
```
