---
name: react-native-google-oauth
description: >
  Defines the Google OAuth 2.0 Authorization Code flow for React Native:
  singleton service setup, serverAuthCode extraction, hook integration with React Query,
  and logout/revocation. Use this skill whenever implementing, modifying, or debugging
  Google Sign-In — including setup of @react-native-google-signin/google-signin,
  Client ID configuration, handling sign-in cancellations, or wiring the Google login
  button to the backend OAuth endpoint. Apply it when touching
  src/services/auth/googleOAuthService.ts, the useLoginGoogle hook, or
  android/build.gradle Google Services config.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# React Native Google OAuth

## Flow Overview

This pattern uses the **Authorization Code flow** (not Implicit/ID Token flow). The mobile
app gets a `serverAuthCode` from Google, sends it to the backend at `/auth/oauth-login`,
and the backend exchanges it for tokens. This keeps client secrets server-side and lets
the backend issue its own access/refresh tokens.

```
User taps "Login with Google"
  → GoogleSignin.signIn()
  → extract userInfo.data.serverAuthCode
  → POST /auth/oauth-login { token: serverAuthCode, provider: 'google' }
  → backend returns { accessToken, refreshToken }
  → authService.getUserData({ accessToken, refreshToken })
  → store.auth.setTokens() + store.auth.setUserInfo()
```

---

## Singleton Service — `src/services/auth/googleOAuthService.ts`

The service is a class with a lazy-configure pattern:

```typescript
class GoogleOAuthService {
  private isConfigured = false;

  configure() {
    if (this.isConfigured) return;  // idempotent — safe to call multiple times
    GoogleSignin.configure({
      webClientId: WEB_CLIENT_ID,   // used by Android AND the backend
      iosClientId: IOS_CLIENT_ID,   // used only on iOS
      offlineAccess: true,          // required to get serverAuthCode
      forceCodeForRefreshToken: true, // ensures backend gets a refresh token too
      scopes: ['profile', 'email'],
    });
    this.isConfigured = true;
  }

  async getAuthorizationCode(): Promise<GoogleAuthResponse> {
    this.configure();  // called here so no explicit configure() needed at call sites
    await GoogleSignin.hasPlayServices({ showPlayServicesUpdateDialog: true });
    const userInfo = await GoogleSignin.signIn() as GoogleAuthResponse;

    if (!userInfo.data?.serverAuthCode) {
      throw new Error('No se pudo obtener el código de autorización');
    }
    return { ...userInfo, message: 'Token de acceso generado con exito' };
  }
}

export const googleOAuthService = new GoogleOAuthService();
```

`configure()` runs automatically inside `getAuthorizationCode()` — call sites don't need
to call it explicitly. The `isConfigured` guard ensures `GoogleSignin.configure()` only
runs once regardless of how many times the service is used.

---

## Client ID Configuration

```typescript
// src/infrastructure/constants/auth.ts
export const WEB_CLIENT_ID =
  'YOUR_WEB_CLIENT_ID.apps.googleusercontent.com';
export const IOS_CLIENT_ID =
  'YOUR_IOS_CLIENT_ID.apps.googleusercontent.com';
```

- **`webClientId`**: The OAuth client for your web/backend app in Google Cloud Console. Used by Android natively and required by the backend to exchange the auth code. Must match the client ID the backend uses.
- **`iosClientId`**: The OAuth client for the iOS app. Required on iOS so the sign-in sheet presents the correct app identity.
- Do **not** use the Android client ID as `webClientId` — that's a common mistake that breaks backend token exchange.

---

## Error Handling

`statusCodes` from `@react-native-google-signin/google-signin` covers the three expected
user-facing errors. Treat all three as "cancelled" rather than errors — they don't need
an error toast:

```typescript
} catch (error: any) {
  if (error.code === statusCodes.SIGN_IN_CANCELLED) {
    return { type: 'cancelled', message: 'Inicio de sesión cancelado por el usuario' };
  }
  if (error.code === statusCodes.IN_PROGRESS) {
    return { type: 'cancelled', message: 'Proceso de inicio de sesión en progreso' };
  }
  if (error.code === statusCodes.PLAY_SERVICES_NOT_AVAILABLE) {
    return { type: 'cancelled', message: 'Google Play Services no disponible' };
  }
  return { type: 'cancelled', message: error.message || 'Error durante el inicio de sesión' };
}
```

`IN_PROGRESS` happens when the user double-taps the login button. Guard against it by
disabling the button while `isLoggingInGoogle` is true in the UI.

---

## React Query Integration — `useLoginGoogle`

```typescript
export const useLoginGoogle = () => {
  const loginProviderMutation = useMutation({
    mutationFn: authService.loginGoogle,  // POST /auth/oauth-login
    onSuccess: async (data) => {
      if (data?.success) {
        queryClient.invalidateQueries({ queryKey: ['auth'] });
      }
    },
  });

  const loginProvider = async ({ token, provider }) => {
    const loginResponse = await loginProviderMutation.mutateAsync({ token, provider });

    if (loginResponse?.success && loginResponse.data?.accessToken) {
      // Always follow up with getUserData — the login response has tokens,
      // not the full userInfo the app needs for rendering
      const userDataResponse = await authService.getUserData({
        accessToken: loginResponse.data.accessToken,
        refreshToken: loginResponse.data.refreshToken,
      });
      if (userDataResponse.success) {
        return { success: true, data: userDataResponse.data, ... };
      }
    }
    return { success: false, message: loginResponse.message, ... };
  };

  return { loginProvider, isLoggingInGoogle: loginProviderMutation.isPending, ... };
};
```

The two-step pattern (login → getUserData) is intentional: the OAuth login endpoint
returns tokens, but `getUserData` populates the full user profile needed by the app.

---

## Logout and Revocation

The service exposes both `signOut()` (ends the local session) and `revokeAccess()`
(removes the app from the user's Google account — use only on account deletion):

```typescript
async signOut(): Promise<void> {
  try {
    await GoogleSignin.signOut();
  } catch (error) {
    console.error('Error cerrando sesión de Google:', error);
  }
}

async revokeAccess(): Promise<void> {
  try {
    await GoogleSignin.revokeAccess();
  } catch (error) {
    console.error('Error revocando acceso de Google:', error);
  }
}
```

On app logout, `GoogleSignin.signOut()` is called inside `runLogoutActions()` via
`Promise.allSettled` alongside Facebook and AsyncStorage cleanup. Never call it in
isolation — always as part of the coordinated logout in `src/hooks/useAuth.ts`.

---

## Native Configuration Checklist

**Android** (`android/build.gradle` and `android/app/build.gradle`):
- Add `google-services` plugin and `google-services.json` from Firebase Console
- `classpath 'com.google.gms:google-services:...'` in root build.gradle
- `apply plugin: 'com.google.gms.google-services'` in app build.gradle

**iOS** (`ios/`):
- Add `GoogleService-Info.plist` to the Xcode project (not just the filesystem)
- Ensure `iosClientId` in `GoogleOAuthService` matches the `CLIENT_ID` in the plist
- In `Info.plist`, add a URL scheme for the reversed client ID:
  ```xml
  <key>CFBundleURLTypes</key>
  <array>
    <dict>
      <key>CFBundleURLSchemes</key>
      <array><string>com.googleusercontent.apps.YOUR_IOS_CLIENT_ID</string></array>
    </dict>
  </array>
  ```
- In `AppDelegate.swift`, handle Google's URL callback in `application(_:open:options:)`

---

## Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Using Android client ID as `webClientId` | Backend token exchange fails | Use the **web** client ID from Google Cloud Console |
| Forgetting `offlineAccess: true` | `serverAuthCode` is null | Always include `offlineAccess: true` in `configure()` |
| Calling `signIn()` without `hasPlayServices()` | Crash on devices without Play Services | Always call `hasPlayServices()` first on Android |
| Not handling `IN_PROGRESS` | Double-tap causes duplicate requests | Check `isLoggingInGoogle` in UI and handle the status code |
| Calling `revokeAccess()` on normal logout | User loses Google app permission permanently | Use `signOut()` for logout, `revokeAccess()` only for account deletion |
