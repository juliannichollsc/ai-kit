---
name: nestjs-otp-policy-engine
description: >
  Use when implementing OTP/one-time-code generation, policy-driven TTL and length configuration, Redis-based rate limiting, multi-channel dispatch (email/SMS), or proto enum mapping for OTP purposes in NestJS.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# NestJS OTP Policy Engine

A policy-driven engine for issuing, notifying, verifying, and invalidating one-time codes in NestJS. Each OTP purpose (account verification, password recovery, etc.) carries its own TTL, length, max resend rate, max verification attempts, and allowed channels — configured per environment, never hardcoded.

## Why a Separate Policy Engine

Hardcoding OTP parameters (e.g., `ttlMinutes = 5`) couples business rules to code. A policy engine keeps every parameter in config, making it possible to tighten security or relax UX constraints per environment or purpose without a code deploy. It also enforces the same lookup contract everywhere: callers always receive a fully-typed `OTPPolicy` or a `NotFoundException` — no silent `undefined`.

## Full OTP Lifecycle

```
issue(purpose, identifier)
  → getPolicy(purpose)           # fail fast if unknown purpose
  → checkRateLimit(purpose, id)  # atomic INCR+EXPIRE in Redis
  → generateToken(policy)        # crypto.randomInt or byte-precise
  → hash(token)                  # SHA-256, never store plaintext
  → storeHash(purpose, id, hash, ttl)
  → notify(purpose, id, token)   # multi-channel dispatch

verify(purpose, identifier, candidate)
  → getPolicy(purpose)
  → fetchHash(purpose, id)       # 404 if missing/expired
  → incrementAttempts(purpose, id)
  → compare(hash(candidate), storedHash)
  → if mismatch → throw 400 (or 429 if maxAttempts exceeded)
  → invalidate(purpose, id)      # DEL hash + attempts keys

invalidate(purpose, identifier)
  → DEL otp:{purpose}:{id}
  → DEL otp:attempts:{purpose}:{id}
```

## Key Design Decisions

| Decision | Rationale |
|---|---|
| Policy initialized in constructor | Config is synchronous; no `onModuleInit` needed |
| `getPolicy` throws `NotFoundException` | Fail fast — missing policy is a config gap, not user error |
| `crypto` only, never `Math.random()` | `Math.random()` is not cryptographically secure |
| SHA-256 hash before Redis storage | Protects codes at rest; Redis breach does not expose codes |
| Atomic `INCR` + conditional `EXPIRE` | Prevents immortal rate-limit counters on process crash |
| `Scope.REQUEST` on `OneTimeCodeService` | Captures i18n context correctly per HTTP request |
| `ChannelMapping` type + `providerMap` object | Type-safe dispatch without switch/case; extensible by adding entries |
| Explicit `if/else if` for proto enums | Proto numeric order can change between versions |

## Module Wiring Checklist

- `OTPPolicyModule` exports `OTPPolicyService` and `RateLimitService`; import wherever OTP is issued or verified.
- `OneTimeCodeService` is `Scope.REQUEST` — its module must not be `@Global()` or scope promotion will silently affect unrelated services.
- Redis key namespaces: `ratelimit:otp:{purpose}:{identifier}` (rate limit), `otp:{purpose}:{identifier}` (hashed code), `otp:attempts:{purpose}:{identifier}` (attempt counter).
- All OTP config keys validated in Joi schema at boot — a missing `otp.*.length` must prevent startup, not cause a runtime `NaN`.

## Internal Docs

Detailed rules and code patterns are split into three focused documents:

| Doc | Covers |
|---|---|
| [`docs/policy-and-token-generation.md`](./docs/policy-and-token-generation.md) | `OTPPolicyService` shape, `OTPPolicy` interface, constructor init, `getPolicy` fail-fast, crypto token generation, SHA-256 hashing, `Scope.REQUEST` wiring |
| [`docs/redis-rate-limiting.md`](./docs/redis-rate-limiting.md) | Key schema, atomic INCR + conditional EXPIRE pattern, attempt tracking, why not `SET NX EX`, debug logging rules |
| [`docs/multi-channel-dispatch.md`](./docs/multi-channel-dispatch.md) | `ChannelMapping` type, `send<K>` generic, `providerMap` object, `FallbackSmsProvider` chain of responsibility, `SnsSmsProvider`, proto enum mapping |
