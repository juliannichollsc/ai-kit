---
name: react-native-session-lifecycle
description: >
  Covers the full session lifecycle in a React Native app: login flow, persisted session
  rehydration, token-aware logout that cleans up all OAuth providers, programmatic
  navigation after auth state changes, and store invalidation.
  Use this skill whenever working with login, logout, session expiry, auth state,
  navigation after auth, store reset, AsyncStorage cleanup, or multi-provider OAuth
  teardown. Apply it when modifying src/hooks/useAuth.ts, src/services/authService.ts,
  src/navigation/navigationService.ts, or any screen that triggers login/logout.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# React Native Session Lifecycle

## Session State Source of Truth

Session state lives in the Zustand store (`src/store/store.ts`) under the `auth` slice.
The persisted fields (written to AsyncStorage on every change) are:

```
auth.accessToken
auth.refreshToken
auth.userInfo
auth.isAuthenticated
auth.userRegisterData
```

On app restart, Zustand's `persist` middleware rehydrates these fields from AsyncStorage
before rendering the first screen. The `merge` function in `store.ts` ensures action
functions are not overwritten by the persisted partial state — see
`zustand-persisted-store-architecture` skill for details.

---

## Login Flow

Login goes through `useAuth` → `authService.login` → store update → `getUserData`:

```typescript
const login = async (credentials: LoginRequest) => {
  const loginResponse = await loginMutation.mutateAsync(credentials);

  if (loginResponse?.success && loginResponse.data?.accessToken) {
    // Always fetch full userInfo after login, not just tokens
    const userDataResponse = await authService.getUserData({
      accessToken: loginResponse.data.accessToken,
      refreshToken: loginResponse.data.refreshToken,
    });

    if (userDataResponse.success) {
      return { success: true, data: userDataResponse.data, ... };
    }
  }
  return { success: false, ... };
};
```

`getUserData` calls `auth.setTokens()` and `auth.setUserInfo()` on the store, which
triggers Zustand's persist middleware to write to AsyncStorage.

For OAuth providers (Google, Facebook), the same pattern applies: get a token from the
provider → send to `/auth/oauth-login` → call `getUserData` with the returned tokens.

---

## Logout — Multi-Provider Cleanup

`runLogoutActions()` in `src/hooks/useAuth.ts` is the canonical logout sequence. It runs
**all cleanup in parallel** using `Promise.allSettled` — failures in one provider must
never block the others:

```typescript
const runLogoutActions = async () => {
  invalidateStore();  // reset all Zustand slices synchronously

  await Promise.allSettled([
    AsyncStorage.clear(),

    // Facebook: check both access token types before calling logOut()
    (async () => {
      const [accessToken, authenticationToken] = await Promise.allSettled([
        AccessToken.getCurrentAccessToken(),         // standard (Android + iOS non-limited)
        AuthenticationToken.getAuthenticationTokenIOS(), // iOS limited login
      ]);

      const hasAny =
        (accessToken.status === 'fulfilled' && accessToken.value) ||
        (authenticationToken.status === 'fulfilled' && authenticationToken.value);

      if (hasAny) LoginManager.logOut();
    })(),

    GoogleSignin.signOut(),
  ]);
};
```

Key constraints:
- Call `invalidateStore()` **before** async cleanup so the UI immediately reflects the
  logged-out state while providers are being cleared.
- `AsyncStorage.clear()` wipes the entire store, not just auth — all persisted slices
  are cleared. This is intentional on logout.
- Facebook token check prevents a no-op `logOut()` call when the user never logged in
  with Facebook.

`useLogout` hook wraps this in a React Query `useMutation`:

```typescript
const logoutMutation = useMutation<ApiResponse<null>>({
  mutationFn: authService.logout,  // calls backend logout endpoint
  onSettled: runLogoutActions,     // runs cleanup regardless of backend success/failure
});
```

`onSettled` (not `onSuccess`) ensures local cleanup always runs, even if the backend
logout request fails.

---

## Programmatic Navigation After Auth Changes

The app uses a `navigationRef` from `@react-navigation/native` to navigate outside
React components (e.g., from Axios interceptors):

```typescript
// src/navigation/navigationService.ts
export const navigationRef = createNavigationContainerRef<AuthStackParamList>();

export const resetToLogin = () => {
  if (!navigationRef.isReady()) return;
  navigationRef.resetRoot({
    index: 0,
    routes: [{ name: 'Login' }],
  });
};
```

`resetRoot` clears the navigation stack entirely — no back button, no stale screens.
Always check `navigationRef.isReady()` before calling; the ref is null during app
startup before `NavigationContainer` mounts.

`resetToLogin()` is called by `tokenManager.ts` → `performLogout()` after clearing
state, so the user lands on the login screen with a clean stack.

---

## Store Invalidation

`invalidateStore()` in `src/store/store.ts` resets every slice to its initial state:

```typescript
export const invalidateStore = () => {
  const state = useAppStore.getState();
  state.auth.resetState();
  state.membership.resetMembershipState();
  state.global.resetState();
  state.service.resetState();
  state.support.resetState();
  state.ui.clearAllActions();
};
```

This is a **synchronous** operation — it mutates the store directly via `getState()`.
Call it before any async cleanup so the UI updates immediately.

Each slice's `resetState` action spreads `initialState` over the current slice while
preserving action function references (see zustand-persisted-store-architecture skill).

---

## Session Expiry via Interceptor

When the `tokenManager` detects an unrecoverable 401, it calls `performLogout()` directly
without going through a React hook:

```typescript
export const performLogout = async (): Promise<void> => {
  isSessionExpired = true;        // stop queuing new refresh attempts
  latestAccessToken = null;
  latestRefreshToken = null;
  refreshPromise = null;
  failedQueue = [];

  try {
    useAppStore.getState().auth.clearTokens();
    await AsyncStorage.clear();
    invalidateStore();
    resetToLogin();
  } catch (error) {
    // log and continue — don't let cleanup failure trap the user
  }
};
```

This is the only place that sets `isSessionExpired = true`. Once set, all future 401s
are immediately rejected without attempting another refresh.

---

## Auth State in Navigation

`InitialNavigation.tsx` renders the correct stack based on store auth state:

```typescript
const isAuthenticated = useAppStore(state => state.auth.isAuthenticated);

return (
  <Stack.Navigator>
    {isAuthenticated ? (
      <Stack.Screen name="App" component={AppNavigator} />
    ) : (
      <>
        <Stack.Screen name="Login" component={LoginScreen} />
        {/* ...other auth screens */}
      </>
    )}
  </Stack.Navigator>
);
```

Zustand's `subscribeWithSelector` ensures the component re-renders only when
`isAuthenticated` changes, not on every store update.

---

## Token Validation

Before treating a stored token as valid, always use `isValidToken()`:

```typescript
const isValidToken = (token?: string | null): token is string =>
  Boolean(token && token.length >= 5 && token !== 'null' && token !== 'undefined');
```

The string guards (`'null'`, `'undefined'`) catch cases where a JavaScript `null` was
coerced to a string before being stored — a common AsyncStorage pitfall.

---

## Checklist: Adding a New OAuth Provider

1. Add the provider's SDK logout call to `runLogoutActions()` inside `Promise.allSettled`
2. Use `Promise.allSettled` (not `Promise.all`) so one provider failing doesn't block others
3. Guard the logout call — check if the user has an active session with that provider first
4. The backend logout endpoint (`authService.logout`) should handle multi-provider revocation server-side; client cleanup is defense-in-depth
