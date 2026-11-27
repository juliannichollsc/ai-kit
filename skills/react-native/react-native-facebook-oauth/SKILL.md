---
name: react-native-facebook-oauth
description: >
  Defines the Facebook OAuth login pattern for React Native with react-native-fbsdk-next:
  limited login mode for iOS Privacy Manifest compliance, dual token handling
  (AccessToken vs AuthenticationToken), and multi-platform logout cleanup.
  Use this skill when implementing or modifying Facebook login/logout, handling
  Facebook SDK tokens, configuring Info.plist or AndroidManifest for Facebook,
  or when the Facebook login button needs to be wired to the backend OAuth endpoint.
  Apply it when touching any file that imports from react-native-fbsdk-next.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# react-native-facebook-oauth

## Estado actual en el proyecto

El login con Facebook esta **instalado pero comentado como TODO**. La dependencia `react-native-fbsdk-next` v13.4.1 esta en `package.json`. El boton de Facebook existe en `src/screens/auth/LoginScreen.tsx` (testID `"facebook-button"`) y llama a `onFacebookButtonPress`, pero la funcion esta completamente comentada. El login de provider tampoco esta activo porque `useLoginGoogle` (que tambien maneja Facebook) esta comentado en LoginScreen.

Cuando se active el feature, quitar los comentarios en:
- `src/screens/auth/LoginScreen.tsx` — la funcion `onFacebookButtonPress` y la importacion de `useLoginGoogle` / `loginProvider`
- Asegurarse de que `useLoginGoogle` exporte un hook que acepte `provider: 'facebook'`

## Patron de login (iOS — limited mode)

```typescript
import { LoginManager, AccessToken, AuthenticationToken } from 'react-native-fbsdk-next';

async function onFacebookButtonPress() {
  const result = await LoginManager.logInWithPermissions(
    ['public_profile', 'email'],
    'limited',   // <-- modo requerido para iOS Privacy Manifest
    'my_nonce',  // nonce opcional pero recomendado para limited login
  );

  if (result.isCancelled) {
    // manejar cancelacion
    return;
  }

  let token: string | null = null;

  // En limited login iOS, AccessToken puede ser null
  const accessToken = await AccessToken.getCurrentAccessToken();
  if (accessToken?.accessToken) {
    token = accessToken.accessToken;
  } else {
    // limited login en iOS retorna AuthenticationToken, no AccessToken
    const authToken = await AuthenticationToken.getAuthenticationTokenIOS();
    if (authToken?.authenticationToken) {
      token = authToken.authenticationToken;
    }
  }

  if (!token) {
    throw new Error('No se pudo obtener el token de Facebook');
  }

  const response = await loginProvider({ token, provider: 'facebook' });
  // ... manejar respuesta
}
```

### Por que modo 'limited' en iOS

Apple exige que cualquier app que rastree usuarios entre apps o sitios de terceros declare ese tracking en su Privacy Manifest (`PrivacyInfo.xcprivacy`) y solicite permiso explicito via App Tracking Transparency (ATT). El modo `'limited'` de Facebook SDK evita que el SDK envie eventos de tracking al servidor de Facebook sin consentimiento ATT, manteniendo la app en compliance con App Store Review. Sin `'limited'`, la app puede ser rechazada en revision si no declara los datos de tracking.

En Android no existe esta restriccion; se puede usar el modo estandar (`'web_only'` es el configurado en LoginScreen por compatibilidad con ambas plataformas antes de que el feature este activo).

## Dualidad de tokens en iOS

| Situacion | Token disponible |
|---|---|
| Login estandar (no-limited) | `AccessToken.getCurrentAccessToken()` retorna token |
| Limited login iOS | `AccessToken.getCurrentAccessToken()` retorna `null`; `AuthenticationToken.getAuthenticationTokenIOS()` retorna el JWT de limited login |
| Android (cualquier modo) | Solo `AccessToken.getCurrentAccessToken()` aplica; `getAuthenticationTokenIOS()` siempre es null |

El flujo correcto es siempre intentar `AccessToken` primero y hacer fallback a `AuthenticationToken`. Esto cubre el caso de que el usuario ya tuviese una sesion clasica de Facebook abierta.

### El nonce en limited login

El nonce es un string arbitrario que el cliente envia al SDK. Facebook lo incluye firmado dentro del JWT de `AuthenticationToken`. El backend puede verificar que el JWT recibido fue generado en respuesta a ese nonce especifico, previniendo ataques de replay. En el proyecto el nonce es el literal `'my_nonce'`; al activar el feature se debe reemplazar por un valor aleatorio generado en cada llamada (ej. `uuid.v4()`).

## Endpoint unificado de OAuth

```typescript
// src/services/authService.ts
const response = await api.post<LoginResponse>('/auth/oauth-login', {
  token,           // AccessToken o AuthenticationToken segun el caso
  provider: 'facebook',
});
```

El mismo endpoint `/auth/oauth-login` maneja Google y Facebook. El backend discrimina por el campo `provider`.

## Cleanup en logout (useAuth.ts)

El logout debe limpiar tokens de Facebook antes de llamar a `LoginManager.logOut()`. Si no hay ningun token activo, NO se llama `logOut()` para evitar errores del SDK.

```typescript
// src/hooks/useAuth.ts
const [accessToken, authenticationToken] = await Promise.allSettled([
  AccessToken.getCurrentAccessToken(),
  AuthenticationToken.getAuthenticationTokenIOS(),
]);

const hasAccessToken = accessToken.status === 'fulfilled' && accessToken.value;
const hasAuthenticationToken =
  authenticationToken.status === 'fulfilled' && authenticationToken.value;

if (hasAccessToken || hasAuthenticationToken) {
  LoginManager.logOut();
}
```

El guard `if (hasAccessToken || hasAuthenticationToken)` es critico: llamar `LoginManager.logOut()` cuando no hay sesion de Facebook puede lanzar excepciones nativas en algunas versiones del SDK. El `Promise.allSettled` en vez de `Promise.all` asegura que un fallo en una llamada no cancela la otra.

Este bloqueo es parte del `runLogoutActions` que corre en paralelo con `AsyncStorage.clear()` y `GoogleSignin.signOut()`.

## Inicializacion del SDK

```typescript
// src/screens/auth/LoginScreen.tsx  (useEffect inicial)
Settings.initializeSDK();
if (Platform.OS === 'ios') {
  LoginManager.setLoginBehavior('native_with_fallback');
} else {
  LoginManager.setLoginBehavior('web_only');
}
```

`Settings.initializeSDK()` debe llamarse antes de cualquier operacion del SDK. El behavior `'native_with_fallback'` en iOS abre la app nativa de Facebook si esta instalada; si no, cae a web. En Android se usa `'web_only'` para mayor compatibilidad.

`ApplicationDelegate.shared.application(_:didFinishLaunchingWithOptions:)` y el handler de URL en AppDelegate.swift ya estan configurados para que el SDK de Facebook procese deep links de vuelta desde la app nativa de Facebook en iOS.

## Configuracion nativa requerida

### iOS (Info.plist)

```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>fb{APP_ID}</string>
    </array>
  </dict>
</array>
<key>FacebookAppID</key>
<string>{APP_ID}</string>
<key>FacebookClientToken</key>
<string>{CLIENT_TOKEN}</string>
<key>FacebookDisplayName</key>
<string>YourApp</string>
<key>LSApplicationQueriesSchemes</key>
<array>
  <string>fbapi</string>
  <string>fb-messenger-share-api</string>
</array>
```

AppDelegate.swift ya tiene el `ApplicationDelegate.shared` wired:
- `didFinishLaunchingWithOptions`: llama a `ApplicationDelegate.shared.application(_:didFinishLaunchingWithOptions:)`
- `open url`: llama a `ApplicationDelegate.shared.application(_:open:options:)`

### Android (AndroidManifest.xml)

```xml
<meta-data android:name="com.facebook.sdk.ApplicationId" android:value="@string/facebook_app_id"/>
<meta-data android:name="com.facebook.sdk.ClientToken" android:value="@string/facebook_client_token"/>

<activity android:name="com.facebook.FacebookActivity" android:configChanges="keyboard|keyboardHidden|screenLayout|screenSize|orientation" android:label="@string/app_name" />
<activity android:name="com.facebook.CustomTabActivity" android:exported="true">
  <intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="fb{APP_ID}" />
  </intent-filter>
</activity>
```

Los valores `facebook_app_id` y `facebook_client_token` van en `android/app/src/main/res/values/strings.xml`.

## Archivos clave

- `src/screens/auth/LoginScreen.tsx` — funcion `onFacebookButtonPress` (comentada)
- `src/hooks/useAuth.ts` — `runLogoutActions` con cleanup de Facebook
- `src/services/authService.ts` — endpoint `/auth/oauth-login` con `provider: 'facebook'`
- `ios/YourApp/AppDelegate.swift` — inicializacion y URL handling del SDK
- `android/app/src/main/AndroidManifest.xml` — configuracion de FacebookActivity
