---
name: react-native-font-scale-lock
description: >
  Explains the native font scale lock implementation that prevents OS accessibility
  font size settings from affecting the app's UI. Covers the Swift method swizzling
  approach for iOS and the Android Configuration override pattern in Kotlin.
  Use this skill when working with font scaling issues, accessibility text size,
  dynamic type on iOS, or when modifying FontScaleLock.swift, MainActivity.kt,
  or MainApplication.kt. Apply it when the UI breaks because users have large text
  enabled in their device accessibility settings.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# react-native-font-scale-lock

## Por que existe este lock

YourApp tiene un diseno visual preciso: layouts de pricing, tarjetas de servicio, formularios multi-paso y timelines que asumen un tamano de fuente base. Cuando el usuario tiene "Texto Grande" activado en Configuracion > Accesibilidad, iOS y Android escalan automaticamente todas las fuentes de la app, rompiendo el layout de forma severa (textos se salen de sus contenedores, botones colapsan, tablas pierden alineacion).

La decision de producto fue bloquear el font scale en `1.0` (tamano estandar) para garantizar consistencia visual. **Trade-off deliberado**: usuarios con discapacidad visual que dependan de fuente grande del sistema no podran agrandar el texto de la app. Si esa politica cambia, revertir los cambios descritos en este documento.

## iOS: Method swizzling con Swift

**Archivo**: `ios/YourApp/FontScaleLock.swift`

### Mecanismo

iOS expone el tamano de fuente del sistema via dos propiedades:
- `UIApplication.shared.preferredContentSizeCategory`
- `UITraitCollection.current.preferredContentSizeCategory`

React Native y UIKit leen ambas para calcular el multiplicador de fuente. La tecnica de method swizzling reemplaza en tiempo de ejecucion la implementacion del getter de ambas propiedades para que siempre retornen `.medium` (tamano estandar), sin importar que haya configurado el usuario.

```swift
extension UIApplication {
  private static let swizzlePreferredContentSizeCategory: Void = {
    guard let originalMethod = class_getInstanceMethod(
            UIApplication.self,
            #selector(getter: preferredContentSizeCategory)),
          let swizzledMethod = class_getInstanceMethod(
            UIApplication.self,
            #selector(swizzled_preferredContentSizeCategory))
    else { return }
    method_exchangeImplementations(originalMethod, swizzledMethod)
  }()

  @objc private func swizzled_preferredContentSizeCategory() -> UIContentSizeCategory {
    return .medium
  }

  static func enableFontScaleLock() {
    _ = swizzlePreferredContentSizeCategory
  }
}

extension UITraitCollection {
  // Mismo patron que UIApplication — swizzle del getter en UITraitCollection
  // para cubrir componentes que leen el trait directamente en vez de UIApplication
  static func enableFontScaleLock() { ... }
}
```

El swizzle usa un `static let` con `Void` como tipo para garantizar que se ejecute exactamente una vez (Swift garantiza inicializacion lazy thread-safe de `static let`). La asignacion `_ = swizzlePreferredContentSizeCategory` en `enableFontScaleLock()` dispara la inicializacion.

### FontScaleLock.lock()

```swift
final class FontScaleLock: NSObject {
  private static var observerToken: NSObjectProtocol?
  private static var isLocked = false

  static func lock() {
    guard !isLocked else { return }
    isLocked = true

    UIApplication.enableFontScaleLock()
    UITraitCollection.enableFontScaleLock()

    // Re-aplicar si el usuario cambia fuente en Configuracion mientras la app esta abierta
    observerToken = NotificationCenter.default.addObserver(
      forName: UIContentSizeCategory.didChangeNotification,
      object: nil,
      queue: .main
    ) { _ in
      apply()
    }

    apply()
  }

  private static func apply() {
    DispatchQueue.main.async {
      if let windowScene = UIApplication.shared.connectedScenes.first as? UIWindowScene {
        windowScene.windows.forEach { window in
          window.rootViewController?.view.setNeedsLayout()
          window.rootViewController?.view.layoutIfNeeded()
        }
      }
    }
  }

  static func unlock() {
    isLocked = false
    if let token = observerToken {
      NotificationCenter.default.removeObserver(token)
      observerToken = nil
    }
  }
}
```

La suscripcion a `UIContentSizeCategory.didChangeNotification` es necesaria porque iOS puede enviar esa notificacion en caliente si el usuario abre Configuracion > Accesibilidad > Tamano del texto y lo cambia sin cerrar la app. Sin el observer, el layout podria recalcularse con el nuevo tamano antes de que el swizzle lo intercepte en el siguiente ciclo de render.

`apply()` fuerza un re-layout de todas las ventanas para que el cambio sea visible inmediatamente despues de aplicar el lock.

`unlock()` existe para testing (se puede llamar en tests de snapshot para comparar con y sin lock).

### Punto de entrada desde AppDelegate

```swift
// ios/YourApp/AppDelegate.swift
func application(
  _ application: UIApplication,
  didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]? = nil
) -> Bool {
  FontScaleLock.lock()   // <-- primera linea del metodo, antes de React Native
  // ...
}
```

`FontScaleLock.lock()` debe llamarse como primera instruccion de `didFinishLaunchingWithOptions`, antes de que React Native inicialice su bridge, para que el swizzle este activo cuando los primeros componentes se monten.

## Android: Configuration override en Kotlin

**Archivos**: `android/app/src/main/java/com/yourcompany/yourapp/MainActivity.kt` y `MainApplication.kt`

### Constante del modulo

```kotlin
private const val FONT_SCALE_LOCK = 1f
```

Definida a nivel de modulo (fuera de la clase) en ambos archivos. `1f` = escala normal. Si en el futuro se necesita permitir scaling parcial, cambiar el valor aqui.

### Extension function enforceFontScale()

```kotlin
private fun Resources.enforceFontScale() {
  val config = configuration
  if (config.fontScale != FONT_SCALE_LOCK) {
    val metrics = displayMetrics
    metrics.scaledDensity = FONT_SCALE_LOCK * metrics.density
    try {
      val newConfig = Configuration(config)
      newConfig.fontScale = FONT_SCALE_LOCK
      @Suppress("DEPRECATION")
      updateConfiguration(newConfig, metrics)
    } catch (e: Exception) {
      // silenciar — mejor esfuerzo
    }
  }
}
```

La API `updateConfiguration` esta deprecated en API 33+ pero sigue siendo la unica forma de modificar el `Resources` existente en lugar de crear un contexto nuevo. Se usa con `@Suppress("DEPRECATION")`.

### MainActivity: tres puntos de intercepcion

**1. attachBaseContext** — primer punto de entrada, crea el contexto con el font scale bloqueado antes de que la Activity se inicialice:

```kotlin
override fun attachBaseContext(newBase: Context) {
  val configuration = newBase.resources.configuration
  val overriddenConfig = Configuration(configuration)
  overriddenConfig.fontScale = FONT_SCALE_LOCK
  val context = newBase.createConfigurationContext(overriddenConfig)
  super.attachBaseContext(context)
}
```

**2. getResources** — cubre llamadas que obtienen Resources directamente del objeto en vez de pasar por el contexto sobreescrito:

```kotlin
override fun getResources(): Resources {
  val res = super.getResources()
  res.enforceFontScale()
  // ... re-aplicar si la config cambio
  return res
}
```

**3. onConfigurationChanged** — re-aplica el lock cuando Android notifica un cambio de configuracion (incluyendo cambio de fuente en vivo y apertura del teclado):

```kotlin
override fun onConfigurationChanged(newConfig: Configuration) {
  val config = Configuration(newConfig)
  if (config.fontScale != FONT_SCALE_LOCK) {
    config.fontScale = FONT_SCALE_LOCK
  }
  super.onConfigurationChanged(config)
  resources.enforceFontScale()
  requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_PORTRAIT
}
```

`onConfigurationChanged` tambien re-aplica `requestedOrientation` porque Android puede resetear la orientacion al procesar cambios de configuracion. Ver skill `react-native-orientation-lock` para mas detalles.

### onCreate

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
  super.onCreate(null)  // null en vez de savedInstanceState — patron de React Native
  requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_PORTRAIT
}
```

El font scale ya esta bloqueado desde `attachBaseContext`; `onCreate` solo establece la orientacion.

### MainApplication: mismo patron para cubrir el Application context

`MainApplication` implementa los mismos overrides de `attachBaseContext`, `getResources`, y `onConfigurationChanged` para garantizar que el lock aplique tambien al contexto de Application, que es el padre de todos los contextos de Activity. Sin esto, vistas que inflan recursos desde `Application.getResources()` podrian recibir la escala del sistema.

## Archivos clave

- `ios/YourApp/FontScaleLock.swift` — implementacion completa del lock para iOS
- `ios/YourApp/AppDelegate.swift` — llama a `FontScaleLock.lock()` en `didFinishLaunchingWithOptions`
- `android/app/src/main/java/com/yourcompany/yourapp/MainActivity.kt` — tres overrides de Android + constante `FONT_SCALE_LOCK`
- `android/app/src/main/java/com/yourcompany/yourapp/MainApplication.kt` — mismo patron a nivel Application
