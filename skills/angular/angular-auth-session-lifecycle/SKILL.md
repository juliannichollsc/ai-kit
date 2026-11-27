---
name: angular-auth-session-lifecycle
description: >
  Full authentication and session lifecycle for Angular apps: OAuth code exchange,
  credential login, token storage in sessionStorage, permission-based route guards,
  session validation, atomic logout (including third-party provider teardown via hidden
  iframe), and race-condition-safe concurrent request handling. Use when implementing
  login flows, logout sequences, auth guards, token management, permission checks,
  session expiry handling, or any multi-provider OAuth teardown. Apply when working
  on AuthService, guards, interceptors, or any component that triggers login/logout.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Angular Auth & Session Lifecycle

## Session Storage Strategy

Tokens and user state are stored in `sessionStorage` — automatically cleared when the tab closes, which is the right default for security-sensitive data in a business app:

| Key | Content | Set by |
|---|---|---|
| `accessToken` | Bearer token for API calls | `login()` / `requestAccessToken()` |
| `refreshToken` | Token refresh value | same |
| `permissions` | JSON array of `Permission` objects | `getUserPermissions()` |
| `app_user_profile` | Full `UserProfile` JSON | `ProfileStateService` |
| `app_selected_salesperson` | Delegated salesperson JSON | `ProfileStateService` |

Never store tokens in `localStorage` — it persists across sessions and is accessible to any same-origin script.

---

## Login Flows

### OAuth Flow (Authorization Code)

```typescript
async requestAccessTokenFromCode(code: string): Promise<void> {
  const response = await firstValueFrom(
    this.http.post<TokenResponse>(environment.URL_REQUEST_TOKENS, { code })
  );

  sessionStorage.setItem('accessToken', response.accessToken);
  sessionStorage.setItem('refreshToken', response.refreshToken);

  await this.loadPermissions();
}
```

The OAuth redirect delivers a `code` query param. The app exchanges it for tokens in the background, then fetches permissions to complete the session.

### Email Resolution (Corporate → Login Email)

When corporate emails differ from login emails, resolve before redirecting to the OAuth provider:

```typescript
async resolveLoginEmail(corporateEmail: string): Promise<string> {
  const { loginEmail } = await firstValueFrom(
    this.http.post<{ loginEmail: string }>(environment.URL_RESOLVE_EMAIL, { email: corporateEmail })
  );
  return loginEmail;
}
```

### Credentials Fallback

```typescript
async loginWithCredentials(username: string, password: string): Promise<void> {
  const response = await firstValueFrom(
    this.http.post<TokenResponse>(`${environment.URL_AUTH}/login`, { username, password })
  );

  sessionStorage.setItem('accessToken', response.accessToken);
  await this.loadPermissions();
}
```

---

## Session State via Signals

Track the authenticated user in an Angular Signal so components react automatically:

```typescript
@Injectable({ providedIn: 'root' })
export class AuthService {
  private readonly currentUserSignal = signal<User | null>(null);
  readonly currentUser$ = computed(() => this.currentUserSignal());

  setUser(user: User | null): void {
    this.currentUserSignal.set(user);
  }

  hasValidSession(): boolean {
    // Accept signal state, or a stored token as a fallback (e.g. after page refresh)
    return (
      this.currentUserSignal() !== null ||
      !!sessionStorage.getItem('permissions') ||
      !!sessionStorage.getItem('accessToken')
    );
  }
}
```

---

## Permission Model

Permissions are an array of `{ action, resource }` pairs fetched from the backend after login:

```typescript
interface Permission {
  action:   'view' | 'edit';
  resource: string; // matches the Angular route path, e.g. '/sales/orders'
}
```

Route access check:

```typescript
canAccessRoute(route: string): boolean {
  const permissions = this.getStoredPermissions();

  // Direct permission match
  if (permissions.some(p => p.resource === route)) return true;

  // Parent module grants access to sub-routes
  const parent = '/' + route.split('/')[1];
  if (permissions.some(p => p.resource === parent)) return true;

  // Role-based fallback for special routes
  if (route === '/tools/inventory' && this.isSuperAdmin()) return true;

  return false;
}
```

Special-case fallbacks (super admin, role ID checks) should be explicit and documented — they are exceptions to the general rule.

---

## Guards

### AuthGuard — requires valid session and permissions

```typescript
export const AuthGuard: CanActivateFn = async (route) => {
  const auth    = inject(AuthService);
  const profile = inject(ProfileStateService);
  const router  = inject(Router);

  try {
    // Fetch fresh permissions — don't rely on stale stored state
    const permissions = await firstValueFrom(auth.getUserPermissions());
    auth.setPermissions(permissions);

    // Load profile after permissions (order matters for downstream consumers)
    await firstValueFrom(profile.getProfile());
  } catch {
    router.navigate(['/auth']);
    return false;
  }

  const targetPath = route.routeConfig?.path ?? '';
  if (!auth.canAccessRoute(targetPath)) {
    router.navigate(['/dashboard']);
    return false;
  }

  return true;
};
```

### SessionGuard — prevents authenticated users from reaching auth screens

```typescript
export const SessionGuard: CanActivateFn = () => {
  const auth   = inject(AuthService);
  const router = inject(Router);

  if (auth.hasValidSession()) {
    router.navigate(['/dashboard']);
    return false;
  }
  return true;
};
```

---

## Logout: Standard Path

Standard logout clears all local state then calls the backend:

```typescript
async logout(): Promise<void> {
  if (this.isAtomicLogoutInProgress) return; // prevent double-logout
  this.isAtomicLogoutInProgress = true;

  try {
    // Reset UI state synchronously first
    this.currentUserSignal.set(null);
    this.appState.clearState();
    this.profileState.clearProfile();
    this.lookupCache.clearCache();

    // Clear storage
    sessionStorage.clear();
    localStorage.clear();

    // Notify backend (best-effort — don't block on failure)
    await firstValueFrom(this.http.post('/auth/logout', {})).catch(() => {});

    this.router.navigate(['/auth']);
  } finally {
    this.isAtomicLogoutInProgress = false;
  }
}
```

The `isAtomicLogoutInProgress` flag prevents duplicate logout calls from concurrent 401 errors — without it, a burst of failed API calls can each trigger a logout.

---

## Logout: Third-Party Provider (Hidden Iframe)

When the session was created via an external OAuth provider that doesn't have a JavaScript SDK, use a hidden iframe to call the provider's logout endpoint:

```typescript
async externalProviderLogout(logoutUrl: string): Promise<void> {
  return new Promise((resolve) => {
    const iframe = document.createElement('iframe');
    iframe.style.display = 'none';
    iframe.src = logoutUrl;

    iframe.onload = () => {
      document.body.removeChild(iframe);
      resolve();
    };

    // Timeout fallback — don't let a slow provider block local cleanup
    setTimeout(() => {
      if (document.body.contains(iframe)) document.body.removeChild(iframe);
      resolve();
    }, 3000);

    document.body.appendChild(iframe);
  });
}

async logout(): Promise<void> {
  if (this.isAtomicLogoutInProgress) return;
  this.isAtomicLogoutInProgress = true;

  try {
    this.clearLocalState();

    // Fire provider logout in parallel with local cleanup
    await Promise.allSettled([
      this.externalProviderLogout(environment.PROVIDER_LOGOUT_URL),
      // other cleanup...
    ]);

    this.router.navigate(['/auth']);
  } finally {
    this.isAtomicLogoutInProgress = false;
  }
}
```

Use `Promise.allSettled` (not `Promise.all`) — one provider failing must never block local state cleanup.

---

## Session Expiry via Interceptor

When the HTTP interceptor catches a 401/403, it triggers logout without going through a React hook or component:

```typescript
// Inside the functional interceptor
if (error.status === 401 || error.status === 403) {
  const auth = inject(AuthService);

  // Guard: don't trigger logout for routes that have their own 401 handling
  if (isTreeManagementRoute(req.url)) return throwError(() => error);

  if (!auth.isAtomicLogoutInProgress) {
    auth.logout(); // async but we don't await — UI updates via signal
  }
}
```

---

## Profile Lazy Loading

Don't load the full user profile at login — fetch it lazily when first needed:

```typescript
async loadUserProfileWhenAuthenticated(): Promise<UserProfile | null> {
  if (!this.hasValidSession()) return null;

  const cached = this.profileState.getProfile();
  if (cached) return cached;

  const profile = await firstValueFrom(this.http.get<UserProfile>('/profile'));
  this.profileState.setProfile(profile);
  return profile;
}
```

This avoids blocking the login redirect on a potentially slow profile endpoint.

---

## Mock Mode for Development

Add a `USE_MOCK` flag in the environment config to short-circuit real API calls during development:

```typescript
async getUserPermissions(): Promise<Permission[]> {
  if (environment.USE_MOCK) {
    return MOCK_PERMISSIONS;
  }
  return firstValueFrom(this.http.get<Permission[]>('/auth/permissions'));
}
```

Mock data lives in a `mocks/` folder alongside the service, never inline.

---

## Checklist: Adding a New OAuth Provider

1. Add token exchange endpoint to environment config
2. Create a login method following the same token → permissions → profile sequence
3. Add a provider-specific logout step to the `Promise.allSettled` in `logout()`
4. Guard the logout call — check if the user has an active session with that provider first
5. Update `hasValidSession()` if the provider stores state under a different key
