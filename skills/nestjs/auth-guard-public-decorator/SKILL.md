---
name: auth-guard-public-decorator
description: >
  Covers the global AuthGuard registered in CommonModule as APP_GUARD, the @Public()
  decorator that bypasses it, the AUTH_VERIFY_ENABLED env toggle, and how the guard
  populates request.user from an external auth service.
  Use when adding new endpoints (deciding whether to add @Public()), modifying auth
  behavior, adding the guard to a new module, or debugging 401 responses.
  Apply when touching auth.guard.ts, common.module.ts, or any controller that needs
  to be public or needs access to request.user.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# AuthGuard + @Public() Decorator Pattern

## Registration — APP_GUARD in CommonModule

`AuthGuard` is registered globally as `APP_GUARD` in `CommonModule`. Every endpoint
in the app is protected by default — no `@UseGuards` needed on controllers.

```typescript
// common/common.module.ts
@Module({
  imports: [ConfigModule, HttpModule],
  providers: [
    FetchAdapter,
    {
      provide: APP_GUARD,
      useClass: AuthGuard,
    },
  ],
  exports: [FetchAdapter],
})
export class CommonModule {}
```

`HttpModule` and `ConfigModule` must be imported here because `AuthGuard` depends
on `HttpService` and `ConfigService`.

---

## Auth activation logic

```
endpoint decorated with @Public()?
  YES → allow (return true)
  NO  → is AUTH_VERIFY_ENABLED === 'true'?
          NO  → allow (dev/test bypass — auth is inactive)
          YES → forward request headers to external auth service
                  success → populate request.user, return true
                  failure → throw UnauthorizedException
```

**Critical:** `AUTH_VERIFY_ENABLED === 'true'` **activates** real auth verification.
When the variable is absent or `'false'`, auth is bypassed. This is intentional
for local development (auth service may not be reachable).

---

## @Public() decorator

Marks an endpoint (or an entire controller) as publicly accessible — no token required:

```typescript
// common/decorators/public.decorator.ts
export const IS_PUBLIC_KEY = 'isPublic';

export const Public = (): MethodDecorator & ClassDecorator =>
  SetMetadata(IS_PUBLIC_KEY, true);
```

Usage on a single method:
```typescript
@Get('health')
@Public()
healthCheck() { return { status: 'ok' }; }
```

Usage on an entire controller (all methods public):
```typescript
@Controller('month-end-closing')
@Public()
export class MonthEndClosingController { ... }
```

**When to use:** health checks, webhooks, internal service-to-service endpoints
that are already authenticated at the network layer, or any endpoint called
before a user session exists.

---

## External auth verification

When mock mode is active, the guard forwards credentials to the auth service:

```typescript
// Forwarded headers — both supported for flexibility
const forwardHeaders: Record<string, string> = {};
if (request.headers['authorization']) {
  forwardHeaders['authorization'] = request.headers['authorization'];
}
if (request.headers['cookie']) {
  forwardHeaders['cookie'] = request.headers['cookie'];
}

// Fails fast if caller sent neither
if (Object.keys(forwardHeaders).length === 0) {
  throw new UnauthorizedException('No se encontraron credenciales de autenticacion');
}

const { data } = await firstValueFrom(
  this.httpService.get(`${authUrl}/auth/verify-token`, {
    headers: forwardHeaders,
    timeout: 5000,
  }),
);
request.user = data?.data ?? data;
```

`request.user` is set from `data?.data ?? data` to handle both wrapped
(`{ data: { ... } }`) and flat response shapes from the auth service.

Auth URL is read from `AUTH_SERVICE_URL` env var.

---

## Accessing request.user in controllers

After the guard populates `request.user`, controllers can read it:

```typescript
@Get('me')
getMe(@Req() req: Request): AuthMeResponseDto {
  return req.user as AuthMeResponseDto;
}
```

Alternatively, decode the token directly from cookies (see `auth.service.ts`
`decodeAccessToken` for the cookie-parsing pattern).

---

## Env vars required

| Var | Purpose |
|---|---|
| `AUTH_VERIFY_ENABLED` | `'true'` activates auth verification; absent/`'false'` bypasses it |
| `AUTH_SERVICE_URL` | Base URL of the external auth service (e.g. `https://auth.internal`) |

Both must be in `src/config/joi.validation.ts` and every `env/*.env` file.

---

## Checklist: adding a new public endpoint

- [ ] Add `@Public()` to the method (or class if all methods are public)
- [ ] Verify `IS_PUBLIC_KEY = 'isPublic'` is used — don't import a different key
- [ ] No `@UseGuards(AuthGuard)` needed — guard is already global
- [ ] If the endpoint needs `request.user`, confirm it is NOT decorated with `@Public()`

## Checklist: new module that needs auth disabled

- [ ] Apply `@Public()` at the controller class level
- [ ] Document in the controller why it's public (service-to-service, webhook, etc.)
- [ ] Do NOT remove the guard registration from CommonModule
