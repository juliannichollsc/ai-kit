---
name: react-native-orientation-lock
description: >
  Covers portrait-only orientation enforcement via native Swift (iOS) and Kotlin
  (Android), plus the custom OrientationModule native module for JS-side control.
  Use this skill when working with screen rotation, orientation changes, landscape
  support requests, or when modifying AppDelegate.swift, MainActivity.kt, or
  OrientationModule.kt/OrientationPackage.kt.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# react-native-orientation-lock

## Estrategia general

La app esta bloqueada en portrait en ambas plataformas. El lock se aplica en la capa nativa (no desde JS) para garantizar que nunca haya un frame en landscape, ni siquiera durante el splash screen o la inicializacion de React Native. Adicionalmente existe un modulo nativo custom `OrientationModule` que expone metodos a JS por si en el futuro se necesita control dinamico por pantalla.

## iOS: supportedInterfaceOrientationsFor en AppDelegate

```swift
// ios/YourApp/AppDelegate.swift
func application(
  _ application: UIApplication,
  supportedInterfaceOrientationsFor window: UIWindow?
) -> UIInterfaceOrientationMask {
  .portrait
}
```

Este metodo de `UIApplicationDelegate` es consultado por el sistema antes de permitir cualquier rotacion. Retornar `.portrait` significa que el sistema nunca intentara rotar la ventana, independientemente de como el usuario tenga configurado el dispositivo o si activa la rotacion automatica. Es la forma idiomatica de iOS para bloquear orientacion a nivel de app.

No se requiere ningun cambio en el Info.plist de orientaciones soportadas mas alla de tener solo `UIInterfaceOrientationPortrait` en `UISupportedInterfaceOrientations`.

## Android: requestedOrientation en MainActivity

### onCreate — lock inicial

```kotlin
// android/app/src/main/java/com/yourcompany/yourapp/MainActivity.kt
override fun onCreate(savedInstanceState: Bundle?) {
  super.onCreate(null)  // null: patron de React Native para evitar problemas de estado
  requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_PORTRAIT
}
```

`SCREEN_ORIENTATION_PORTRAIT` bloquea la Activity en portrait desde el inicio. Se establece en `onCreate` para que aplique incluso durante la carga del bundle de React Native.

### onConfigurationChanged — re-aplicacion del lock

```kotlin
override fun onConfigurationChanged(newConfig: Configuration) {
  val config = Configuration(newConfig)
  if (config.fontScale != FONT_SCALE_LOCK) {
    config.fontScale = FONT_SCALE_LOCK
  }
  super.onConfigurationChanged(config)
  resources.enforceFontScale()
  requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_PORTRAIT  // <-- re-aplicar
}
```

Android puede resetear `requestedOrientation` cuando procesa ciertos cambios de configuracion del sistema (apertura del teclado virtual, cambio de idioma, cambio de fuente de accesibilidad). Re-aplicar en `onConfigurationChanged` cierra ese hueco. Este callback tambien re-aplica el font scale lock — los dos locks estan co-ubicados aqui deliberadamente.

Para que `onConfigurationChanged` sea llamado por Android, la Activity debe declarar los `configChanges` que maneja en `AndroidManifest.xml`:

```xml
<activity
  android:name=".MainActivity"
  android:configChanges="keyboard|keyboardHidden|orientation|screenSize|screenLayout|uiMode"
  .../>
```

Sin esta declaracion, Android destruiria y recrearia la Activity en cada cambio de configuracion en vez de llamar a `onConfigurationChanged`.

## Modulo nativo custom: OrientationModule / OrientationPackage

### Por que existe

El lock nativo es suficiente para el comportamiento actual (siempre portrait). El modulo nativo existe para habilitar control dinamico desde JavaScript en el futuro sin necesidad de cambios nativos. Por ejemplo, si una pantalla de visualizacion de documentos o video necesitara permitir landscape temporalmente.

### OrientationModule.kt

```kotlin
// android/app/src/main/java/com/yourcompany/yourapp/OrientationModule.kt
class OrientationModule(reactContext: ReactApplicationContext) :
    ReactContextBaseJavaModule(reactContext) {

  override fun getName(): String = "OrientationModule"

  @ReactMethod
  fun unlock() {
    val activity: Activity? = currentActivity
    activity?.requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_PORTRAIT
  }

  @ReactMethod
  fun lockPortrait() {
    val activity: Activity? = currentActivity
    activity?.requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_PORTRAIT
  }
}
```

`getName()` retorna `"OrientationModule"` — este es el nombre con el que el modulo aparece en `NativeModules` desde JavaScript:

```typescript
import { NativeModules } from 'react-native';
const { OrientationModule } = NativeModules;
OrientationModule.lockPortrait();
```

Nota: actualmente `unlock()` y `lockPortrait()` hacen lo mismo (ambos fijan portrait). `unlock()` deberia cambiar a `SCREEN_ORIENTATION_UNSPECIFIED` si se necesita soporte real de landscape en el futuro.

### OrientationPackage.kt

```kotlin
// android/app/src/main/java/com/yourcompany/yourapp/OrientationPackage.kt
class OrientationPackage : ReactPackage {
  override fun createNativeModules(
    reactContext: ReactApplicationContext
  ): List<NativeModule> = listOf(OrientationModule(reactContext))

  override fun createViewManagers(
    reactContext: ReactApplicationContext
  ): List<ViewManager<*, *>> = emptyList()
}
```

Implementa `ReactPackage` para que React Native pueda descubrir el modulo.

### Registro manual en MainApplication (sin autolinking)

`OrientationPackage` NO usa autolinking porque es un modulo del propio proyecto (no una libreria npm). Se registra manualmente en `MainApplication.kt`:

```kotlin
// android/app/src/main/java/com/yourcompany/yourapp/MainApplication.kt
import com.yourcompany.yourapp.OrientationPackage

override val reactNativeHost: ReactNativeHost =
    object : DefaultReactNativeHost(this) {
      override fun getPackages(): List<ReactPackage> =
          PackageList(this).packages.apply {
            add(OrientationPackage())  // <-- registro manual
          }
      // ...
    }
```

`PackageList(this).packages` ya contiene los paquetes de librerias externas via autolinking. `apply { add(...) }` agrega el paquete custom a esa lista. Este patron es el correcto para modulos internos del proyecto.

### No hay equivalente en iOS

iOS no necesita un modulo nativo custom de orientacion. El lock de iOS es exclusivamente via `AppDelegate.supportedInterfaceOrientationsFor`. Si se necesitara control dinamico en iOS, habria que crear un `RCTBridgeModule` equivalente en Swift/Obj-C.

## Cuándo usar el modulo nativo vs el lock nativo

| Escenario | Solucion |
|---|---|
| Bloquear portrait para toda la app permanentemente | Lock nativo (MainActivity + AppDelegate) — ya implementado |
| Permitir landscape en una pantalla especifica | Llamar `OrientationModule.unlock()` al entrar y `lockPortrait()` al salir desde JS |
| Cambiar el comportamiento para toda la app | Modificar el lock nativo en ambas plataformas |
| Depurar rotacion en Android sin cambios nativos | Usar `OrientationModule` desde una pantalla de dev |

## Archivos clave

- `ios/YourApp/AppDelegate.swift` — `supportedInterfaceOrientationsFor` retorna `.portrait`
- `android/app/src/main/java/com/yourcompany/yourapp/MainActivity.kt` — `onCreate` y `onConfigurationChanged` con `requestedOrientation`
- `android/app/src/main/java/com/yourcompany/yourapp/OrientationModule.kt` — modulo nativo con `lockPortrait()` y `unlock()`
- `android/app/src/main/java/com/yourcompany/yourapp/OrientationPackage.kt` — `ReactPackage` que registra el modulo
- `android/app/src/main/java/com/yourcompany/yourapp/MainApplication.kt` — registro manual de `OrientationPackage` en `getPackages()`
