---
name: nestjs-oauth
description: >
  Use when implementing or extending OAuth provider strategies (Google, Facebook, Zoho, or others) in a NestJS auth service, including token exchange, JWKS validation, and error handling.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# NestJS OAuth Provider Strategies

## `OAuthProviderStrategy` Interface

The single-method interface is the correct abstraction boundary:

```typescript
interface OAuthProviderStrategy {
  exchangeAuthorizationCode(code: string): Promise<OAuthUserInfo>;
}
```

The name `exchangeAuthorizationCode` is intentional even for providers that accept other token types (e.g. Facebook's iOS `AuthenticationToken`). The parameter is the opaque credential from the client — the implementation decides whether it's an auth code, an access token, or a JWT. This keeps the call site uniform and the provider logic encapsulated.

`OAuthUserInfo` uses an index signature to accommodate provider-specific fields without requiring a new interface per provider:

```typescript
interface OAuthUserInfo {
  email: string;
  firstName?: string;
  lastName?: string;
  phone?: string;
  access_token: string;
  refresh_token: string;  // empty string '' when provider doesn't issue one
  expires_in: number;
  [key: string]: unknown;
}
```

The index signature allows `zoho.api_domain` or `facebook.limited_login` to pass through without casting. Keep the typed fields for everything that downstream logic actually uses.

## Google: Authorization Code Flow

Two HTTP calls: `POST /token` → `GET /userinfo`. Error handling must distinguish 4xx (bad code, expired code, wrong `redirect_uri`) from 5xx (Google outage). A bad auth code is a client error (400/401 to caller); a Google outage is a 503.

```typescript
if (!tokenResponse.ok) {
  const err = await tokenResponse.json();
  if (tokenResponse.status >= 400 && tokenResponse.status < 500) {
    throw new UnauthorizedException(err.error_description ?? 'Invalid authorization code');
  }
  throw new ServiceUnavailableException('Google OAuth unavailable');
}
```

Never throw `tokenResponse.statusText` directly — it's often empty for non-standard status codes. Always read the response body.

`redirect_uri` must exactly match the URI registered in Google Cloud Console, including trailing slashes. A mismatch produces `redirect_uri_mismatch` from Google, which appears as a 400 but is a configuration error, not a user error.

## Facebook: Dual Flow — iOS Limited Login vs Graph API

Facebook sends two different credential types depending on how the iOS client authenticated:

- **iOS Limited Login** (`AuthenticationToken`): a signed JWT. Client has no access token, only this JWT. Must validate via JWKS.
- **Standard Graph API** (`access_token`): the traditional OAuth access token. Validate via `debug_token` endpoint.

Detect the path with `isJWT(token)` — a simple header check (`token.split('.').length === 3` and valid base64). Do not attempt Graph API validation on a JWT; `debug_token` will return error code 190.

### iOS Limited Login (JWT path)

```typescript
const decoded = jwt.decode(token, { complete: true });
const publicKey = await getSigningKey(decoded.header.kid);  // JWKS fetch

jwt.verify(token, publicKey, {
  algorithms: ['RS256'],   // always explicit — prevents algorithm confusion attacks
  audience: this.clientId,
  issuer: 'https://www.facebook.com',
});
```

Always specify `algorithms`. Without it, `jsonwebtoken` accepts whatever the JWT header claims, enabling `alg: none` attacks.

**JWKS caching**: `jwks-rsa` with `cache: true` and `cacheMaxAge: 600000` (10 minutes) is appropriate — Facebook rotates keys infrequently, but 10 min avoids re-fetching on every request. Do not create a new `JwksClient` instance per request without caching; the JWKS endpoint has rate limits. Instantiate the client once (in the constructor or as a module-level singleton) so the cache persists across requests.

Catch specific error classes from `jsonwebtoken`:
- `TokenExpiredError` → EXPIRED code (client can prompt re-auth)
- `JsonWebTokenError` → INVALID code (likely tampered or wrong audience)
- `NotBeforeError` → rare, but map explicitly

Re-throw errors that are already mapped exceptions (from JWKS fetch failures, which may already be `UnauthorizedException`).

### Graph API Path

The `debug_token` flow requires your own app access token as the `access_token` parameter, which requires a separate `client_credentials` grant first. Error code 190 from `debug_token` specifically means the user token is an iOS Limited Login `AuthenticationToken` — the client sent the wrong token type. Surface this as a distinct error code so the client knows to switch flow.

## Zoho: Differences from Standard OAuth2

Zoho's token endpoint is `https://accounts.zoho.com/oauth/v2/token` — it is not Google/Facebook compatible. The token response does not include a userinfo endpoint URL; you must separately call the Zoho Mail API (`https://mail.zoho.com/api/accounts`) to get user details.

The Mail API response is nested: `data[0].emailAddress` is an array; find `isPrimary === true` to get the primary email. This nesting is non-obvious and breaks if you assume `data.email`.

Zoho's token response also returns `api_domain` — the base URL for subsequent API calls for that user's region. Store this in `OAuthUserInfo` for downstream use; hardcoding `mail.zoho.com` breaks for users in EU/IN/AU data centers.

`redirect_uri` is mandatory in Zoho's token exchange even though it's not used for a redirect at this step. Its absence causes a 400. Read from config; never hardcode.

## Error Mapping: Never Expose Provider Errors

Provider error objects have inconsistent shapes (`error.error_description`, `error.message`, `error.data.error`, etc.) and may contain information useful to an attacker (which client ID is invalid, which user doesn't exist). Always map to an internal error code before throwing:

```typescript
// Bad
throw new UnauthorizedException(googleError.error_description);

// Good
throw new UnauthorizedException({ code: 'OAUTH_TOKEN_EXCHANGE_FAILED', message: 'Authentication failed' });
```

Use a centralized `mapProviderErrorToException(providerName, error)` function so error handling policy is one place. Log the raw provider error at `warn` level internally (with `clientSecret` redacted).

## Env Config: Per-Provider Namespacing

Each provider's credentials live under its own namespace: `oauth.google.*`, `oauth.facebook.*`, `oauth.zoho.*`. This keeps `ConfigService.get()` paths unambiguous and makes it trivial to see at a glance which provider is misconfigured.

`clientSecret` must never appear in logs, error messages, or traces. Validate its presence at constructor time (throw a plain `Error`, not an `HttpException` — this is a startup configuration failure) so misconfiguration fails fast at boot rather than on the first auth request.

Validate required credentials in the constructor:

```typescript
constructor(private readonly config: ConfigService) {
  this.clientId = config.get<string>('oauth.google.clientId');
  this.clientSecret = config.get<string>('oauth.google.clientSecret');
  if (!this.clientId || !this.clientSecret) {
    throw new Error('Google OAuth credentials are not configured');
  }
}
```
