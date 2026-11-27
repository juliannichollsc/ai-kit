---
name: angular-http-functional-interceptors
description: >
  Angular 18+ functional HTTP interceptors: HttpInterceptorFn pattern, bearer token
  injection, multi-tenant/delegation header injection, per-route error handling (401/403
  session expiry vs. domain-specific errors), atomic logout race-condition prevention,
  withCredentials configuration, and URL pattern matching to scope interceptor behavior.
  Use when writing or modifying HTTP interceptors, handling authentication headers,
  managing session expiry from the HTTP layer, or implementing multi-tenant request
  context headers. Apply when working on auth.interceptor.ts or any interceptor file.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Angular Functional HTTP Interceptors

## Functional Interceptor Anatomy

Angular 18+ uses `HttpInterceptorFn` — a plain function, not a class. This eliminates boilerplate and enables tree-shaking:

```typescript
// core/interceptors/auth.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject }            from '@angular/core';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);

  // Only modify API requests — pass through everything else unchanged
  if (!isApiRequest(req.url)) {
    return next(req);
  }

  const modifiedReq = req.clone({
    setHeaders: {
      Authorization: `Bearer ${sessionStorage.getItem('accessToken') ?? ''}`,
    },
    withCredentials: true,
  });

  return next(modifiedReq).pipe(
    catchError(error => handleHttpError(error, req, auth)),
  );
};
```

Register in `app.config.ts`:

```typescript
provideHttpClient(withInterceptors([authInterceptor]))
```

---

## Scoping to API Requests

Not every outgoing request should carry auth headers (e.g., CDN assets, third-party analytics). Match by URL pattern:

```typescript
function isApiRequest(url: string): boolean {
  const apiPatterns = [
    environment.URL_API,
    environment.URL_REQUEST_TOKENS,
    'api.example.com',
    'localhost:3000', // local dev
  ];
  return apiPatterns.some(pattern => url.includes(pattern));
}
```

Prefer explicit allow-listing over block-listing — it's safer and clearer.

---

## Multi-Tenant / Delegation Header

When an admin operates on behalf of another user, inject a salesperson identity header so the backend serves the correct data:

```typescript
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);

  if (!isApiRequest(req.url)) return next(req);

  const headers: Record<string, string> = {
    Authorization: `Bearer ${sessionStorage.getItem('accessToken') ?? ''}`,
  };

  // Inject salesperson identity when delegation is active
  const salespersonRaw = sessionStorage.getItem('app_selected_salesperson');
  if (salespersonRaw) {
    try {
      const salesperson = JSON.parse(salespersonRaw);
      if (salesperson?.email) headers['x-salesperson-email'] = salesperson.email;
    } catch { /* malformed JSON — skip header */ }
  }

  return next(req.clone({ setHeaders: headers, withCredentials: true })).pipe(
    catchError(error => handleHttpError(error, req, auth)),
  );
};
```

Reading directly from `sessionStorage` in the interceptor (rather than injecting a service) avoids circular dependency issues if `AuthService` also uses `HttpClient`.

---

## Error Handling Strategy

Different HTTP errors require different responses. Define handling per route category:

```typescript
function handleHttpError(
  error: HttpErrorResponse,
  req: HttpRequest<unknown>,
  auth: AuthService,
): Observable<never> {
  // 404 on profile endpoint: account was disabled on the backend
  if (error.status === 404 && req.url.includes('/profile')) {
    auth.logout(); // account disabled — full logout
    return throwError(() => error);
  }

  // 401/403: session expired — log out unless this is a domain-specific error
  if (error.status === 401 || error.status === 403) {
    // Some routes own their own auth errors — let them handle it
    if (isDomainAuthRoute(req.url)) {
      return throwError(() => error);
    }

    if (!auth.isAtomicLogoutInProgress) {
      auth.showSessionExpiredToast();
      auth.logout();
    }
    return throwError(() => error);
  }

  // All other errors: propagate to the calling service
  return throwError(() => error);
}

// Routes that manage their own permission errors (e.g., role changes)
function isDomainAuthRoute(url: string): boolean {
  const domainRoutes = ['/team/switch', '/team/join', '/team/relocate'];
  return domainRoutes.some(route => url.includes(route));
}
```

---

## Atomic Logout: Preventing Duplicate Logouts

Under burst conditions (multiple concurrent requests all fail with 401), the interceptor fires multiple times. Without a guard, this causes multiple `sessionStorage.clear()` calls and navigation events:

```typescript
// In AuthService
isAtomicLogoutInProgress = false;

logout(): void {
  if (this.isAtomicLogoutInProgress) return;  // idempotent guard
  this.isAtomicLogoutInProgress = true;

  this.clearLocalState();
  sessionStorage.clear();
  localStorage.clear();

  this.router.navigate(['/auth']).finally(() => {
    this.isAtomicLogoutInProgress = false;
  });
}
```

The flag must be reset after navigation completes — use `finally` so it resets even if navigation is cancelled.

---

## Token Refresh Pattern

When you need silent token refresh before retrying failed requests:

```typescript
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);

  return next(req).pipe(
    catchError(error => {
      if (error.status !== 401) return throwError(() => error);

      // Attempt token refresh — retry once with new token
      return from(auth.refreshToken()).pipe(
        switchMap(newToken => {
          const retried = req.clone({
            setHeaders: { Authorization: `Bearer ${newToken}` },
          });
          return next(retried);
        }),
        catchError(() => {
          // Refresh also failed — session is gone
          auth.logout();
          return throwError(() => error);
        }),
      );
    }),
  );
};
```

Guard the refresh with a shared promise so concurrent 401s only trigger one refresh:

```typescript
// In AuthService
private refreshPromise: Promise<string> | null = null;

async refreshToken(): Promise<string> {
  if (this.refreshPromise) return this.refreshPromise; // reuse in-flight refresh

  this.refreshPromise = this.http
    .post<{ accessToken: string }>('/auth/refresh', {
      refreshToken: sessionStorage.getItem('refreshToken'),
    })
    .toPromise()
    .then(res => {
      sessionStorage.setItem('accessToken', res!.accessToken);
      return res!.accessToken;
    })
    .finally(() => {
      this.refreshPromise = null; // clear after settling
    });

  return this.refreshPromise;
}
```

---

## Multiple Interceptors

Chain interceptors by registering them in order. Each interceptor in the array runs in sequence, request-side forward and response-side backward:

```typescript
provideHttpClient(
  withInterceptors([
    loggingInterceptor, // logs every request/response
    authInterceptor,    // adds auth headers, handles 401/403
  ])
)
```

Keep each interceptor focused on a single concern. A logging interceptor should not know about auth tokens.

---

## Logging Interceptor

```typescript
export const loggingInterceptor: HttpInterceptorFn = (req, next) => {
  const started = Date.now();
  return next(req).pipe(
    tap({
      next:  ()    => console.debug(`${req.method} ${req.url} — ${Date.now() - started}ms`),
      error: (err) => console.error(`${req.method} ${req.url} failed`, err),
    }),
  );
};
```

---

## Checklist: Writing a New Interceptor

1. Export a `const myInterceptor: HttpInterceptorFn = (req, next) => { ... }`
2. Use `inject()` to get services — it works inside functional interceptors
3. Scope to relevant requests via URL matching — pass unrelated requests straight through with `return next(req)`
4. Use `req.clone()` to create modified requests — `HttpRequest` is immutable
5. Handle errors with `catchError` — return `throwError(() => error)` to propagate
6. Register in `app.config.ts` via `withInterceptors([...])` in the desired order
7. If the interceptor triggers logout, check `auth.isAtomicLogoutInProgress` before calling `logout()`
