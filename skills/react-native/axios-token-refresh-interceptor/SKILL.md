---
name: axios-token-refresh-interceptor
description: >
  Defines the project's Axios interceptor architecture for automatic token refresh,
  request queuing on concurrent 401s, and session termination logic.
  Use this skill whenever working with API calls, Axios configuration, auth error handling,
  token management, interceptors, 401 responses, or session expiry.
  Also apply it when adding new Axios instances, modifying src/services/api.ts or
  src/services/tokenManager.ts, or debugging authentication failures.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Axios Token Refresh Interceptor

## Overview

Token management is centralized in `src/services/tokenManager.ts`. It owns all logic for:
- Injecting auth headers on every request
- Detecting 401 responses and deciding whether to refresh, logout, or pass through
- Queuing concurrent requests that arrive while a refresh is in flight
- Performing the refresh itself using a clean Axios instance (no interceptors)

`src/services/api.ts` creates the Axios instances and calls `setupInterceptors()` on each.

---

## Error Code Classification

The backend returns a `code` or `error` field in 401 response bodies. The interceptor maps these to three buckets:

```typescript
// → trigger silent token refresh + retry
const ACCESS_TOKEN_REFRESH_CODES = ['ACCESS_TOKEN_EXPIRED', 'ACCESS_TOKEN_INVALID'];

// → immediate logout, no refresh attempt
const ACCESS_TOKEN_LOGOUT_CODES = ['TOKEN_REVOKED'];

// → immediate logout, refresh token is dead
const REFRESH_TOKEN_LOGOUT_CODES = [
  'REFRESH_TOKEN_EXPIRED',
  'SESSION_INVALIDATED',
  'REFRESH_TOKEN_REUSE',
  'REFRESH_TOKEN_INVALID', // backward-compat alias
];
```

A 401 that doesn't match any known code is **passed through** unchanged — it might be a resource-level permission error, not a session error.

`TOKEN_MISSING` is treated as refresh-eligible only if a refresh token exists in cache; otherwise it's passed through.

---

## Concurrent Request Queue

When multiple requests hit a 401 simultaneously, only one refresh should happen. The pattern:

```typescript
let failedQueue: QueuedRequest[] = [];  // pending requests waiting for refresh
let refreshPromise: Promise<...> | null = null;  // the single in-flight refresh

// In the response interceptor error handler:
if (!refreshPromise) {
  // First 401 — own the refresh
  refreshPromise = refreshAccessToken().finally(() => {
    refreshPromise = null;
  });
} else {
  // Subsequent 401s — just wait for the existing refresh
}

const { accessToken: newToken } = await refreshPromise;
processQueue(null, newToken);  // unblock all waiting requests
originalRequest.headers.Authorization = `Bearer ${newToken}`;
return axiosInstance(originalRequest);  // retry with new token
```

`processQueue` resolves or rejects every queued request, then clears the queue.

---

## The `_retry` Guard

Every request config gets a `_retry` boolean flag. If a request was already retried once after a refresh and hits a 401 again, it is **rejected immediately** — no second refresh:

```typescript
interface RetryableAxiosRequestConfig extends InternalAxiosRequestConfig {
  _retry?: boolean;
}

if (originalRequest._retry) {
  return Promise.reject(error);
}
originalRequest._retry = true;
```

This prevents infinite refresh loops if the server keeps returning 401 even with a fresh token.

---

## The Clean Axios Instance for Refresh

The refresh call itself must **never** go through the main interceptors — that would create a recursive loop. Use a plain `axios.create()` with no interceptors:

```typescript
const cleanAxios = axios.create({
  baseURL: ENV.API_BASE_URL,
  timeout: ENV.API_TIMEOUT,
  headers: { 'Content-Type': 'application/json' },
});

const response = await cleanAxios.post('/auth/refresh-token', {
  refreshToken: currentRefreshToken,
});
```

The refresh endpoint returns new tokens as `set-cookie` headers. Parse them with `parseCookies()` from `src/helpers/parseData.ts`.

---

## Token Synchronization with Zustand Store

The interceptor caches the latest tokens in module-level variables (`latestAccessToken`, `latestRefreshToken`) to avoid reading from the store on every request. These are kept in sync via a Zustand subscription:

```typescript
let unsubscribeAuthStore: (() => void) | null = null;

const ensureAuthTokenSubscription = (): void => {
  if (unsubscribeAuthStore) return;  // only subscribe once
  syncLatestTokensFromStore();
  unsubscribeAuthStore = useAppStore.subscribe(() => {
    syncLatestTokensFromStore();
  });
};
```

`setupInterceptors()` calls `ensureAuthTokenSubscription()` at startup. The subscription runs for the lifetime of the app.

After a successful refresh, update the **cache first**, then the store — so retried requests use the new token immediately without waiting for AsyncStorage:

```typescript
setLatestAuthTokens({ accessToken: newAccessToken, refreshToken: newRefreshToken });
// then:
await useAppStore.getState().auth.setTokens({ ... });
```

---

## Network Connectivity Check

The request interceptor optionally checks for internet connectivity before sending:

```typescript
export const createRequestInterceptor = (
  instance: AxiosInstance,
  options?: { checkConnectivity?: boolean },
): number => {
  return instance.interceptors.request.use(async (config) => {
    if (options?.checkConnectivity) {
      const netState = await NetInfo.fetch();
      const hasInternet = netState.isConnected &&
        (netState.isInternetReachable === null || netState.isInternetReachable === true);

      if (!hasInternet) {
        const error = Object.assign(new Error('No hay conexión a Internet'), {
          code: 'NETWORK_ERROR',
          isNetworkError: true,
        });
        return Promise.reject(error);
      }
    }
    // inject appId and Bearer token
    config.headers['appId'] = ENV.APP_ID;
    if (!config.headers.Authorization && isValidToken(latestAccessToken)) {
      config.headers.Authorization = `Bearer ${latestAccessToken}`;
    }
    return config;
  });
};
```

`isInternetReachable === null` means "unknown" — treat as connected to avoid false-positive failures on Android startup.

---

## Logout on Refresh Failure

If the refresh endpoint itself returns a 401, logout immediately without queuing — the session is truly dead:

```typescript
if (originalRequest.url?.includes('/auth/refresh-token')) {
  await performLogout();
  return Promise.reject(error);
}
```

Likewise, if `refreshAccessToken()` throws for any reason (network error, invalid response, store update failure), it calls `performLogout()` before rejecting.

---

## Adding a New Axios Instance

When a new Axios instance is needed (e.g., a second BFF endpoint):

1. Create it with `axios.create(...)` in `src/services/api.ts`
2. Call `setupInterceptors(newInstance, { checkConnectivity: true })` on it
3. Never add custom interceptors that duplicate token logic — all of that lives in `tokenManager.ts`
4. Never call the refresh endpoint from a new instance; always go through the shared `refreshAccessToken()` function

---

## Token Validation

Use `isValidToken()` to guard before injecting or saving tokens. It rejects falsy values, strings shorter than 5 chars, and the literal strings `'null'` / `'undefined'` that can appear when a JS value is coerced to string before storage:

```typescript
const isValidToken = (token?: string | null): token is string =>
  Boolean(token && token.length >= 5 && token !== 'null' && token !== 'undefined');
```

---

## Special Cases

| Situation | Behavior |
|---|---|
| 401 on `/auth/logout` | Ignored — don't recurse into logout logic |
| 401 with unrecognized code | Passed through as-is |
| 401 with `TOKEN_MISSING` + no refresh token | Passed through |
| 401 with `TOKEN_MISSING` + refresh token exists | Treated as refresh-eligible |
| `isSessionExpired` flag is set | All 401s rejected immediately, no refresh |
| Refresh response has no tokens in cookies | `performLogout()` called |
