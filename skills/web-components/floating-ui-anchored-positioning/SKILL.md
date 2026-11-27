---
name: floating-ui-anchored-positioning
description: >
  Posicionar elementos flotantes (tooltip, dropdown, popover, select, menú
  contextual) con @floating-ui/dom, migrar desde @popperjs/core —que está en
  mantenimiento—, y decidir cuándo usar CSS Anchor Positioning nativo. Cubre el
  polyfill de getOffsetParent obligatorio en Shadow DOM y los patrones reales de
  Shoelace / Web Awesome en producción.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <componente-flotante>
---

# Floating UI — posicionamiento anclado

Mapa central de la skill. Cada sección enlaza al documento con el detalle; lee solo
el que necesites.

## Índice

| Documento | Léelo cuando… |
|---|---|
| [docs/native-vs-library-decision.md](docs/native-vs-library-decision.md) | Antes de escribir nada: ¿CSS Anchor Positioning nativo o Floating UI? |
| [docs/migrating-from-popper.md](docs/migrating-from-popper.md) | Tengas `@popperjs/core` y necesites migrar sin romper comportamiento |
| [docs/api-core.md](docs/api-core.md) | Necesites `computePosition`, placements, strategy, el CSS obligatorio y `autoUpdate` |
| [docs/middleware-reference.md](docs/middleware-reference.md) | Configures `offset`, `flip`, `shift` o `size` — y el orden entre ellos |
| [docs/advanced-middleware.md](docs/advanced-middleware.md) | Uses `arrow`, `hide`, `autoPlacement`, `inline`, o escribas middleware propio |
| [docs/shadow-dom-and-web-components.md](docs/shadow-dom-and-web-components.md) | Tu flotante viva dentro de un web component con `shadow: true` |
| [docs/production-patterns.md](docs/production-patterns.md) | Quieras los patrones reales de `<sl-popup>` de Shoelace: auto-size por custom properties, sync con el ancla, hover bridge, ciclo de vida |
| [docs/recipes.md](docs/recipes.md) | Necesites código listo: tooltip, dropdown que no se corta, flecha, menú contextual |

## Lo mínimo que hay que saber

**1. Floating UI no aplica estilos.** `computePosition` devuelve `{x, y, placement,
strategy, middlewareData}`. Tú escribes el `style`. Popper sí los aplicaba.

**2. El CSS base es obligatorio.** Sin esto el cálculo parte de una posición errónea:

```css
.floating { position: absolute; width: max-content; top: 0; left: 0; }
```

**3. No hay colisión por defecto.** Floating UI respeta el `placement` que le pases y
**no lo modifica**. Para replicar el comportamiento de Popper necesitas declarar
`middleware: [flip(), shift({ limiter: limitShift() })]` explícitamente.

**4. El orden del array de middleware importa** y no se ajusta solo:

```
offset()  →  shift() / flip() / autoPlacement() / size() / inline()  →  arrow() / hide()
```

`offset()` siempre primero; `arrow()` y `hide()` siempre al final.

**5. `computePosition` calcula una vez.** Sin `autoUpdate` el flotante se despega al
hacer scroll o resize. Y `autoUpdate` **devuelve un `cleanup` que hay que llamar**.

**6. En Shadow DOM la posición sale mal sin el polyfill.** La spec oculta el
`offsetParent` real dentro de un shadow root; Chrome 109+, Safari y Firefox lo
implementan correctamente y eso rompe el cálculo. Ver
[docs/shadow-dom-and-web-components.md](docs/shadow-dom-and-web-components.md).

## Ejemplo canónico completo

```js
import {
  computePosition, offset, flip, shift, autoUpdate,
} from '@floating-ui/dom';

function attach(reference, floating) {
  const update = () =>
    computePosition(reference, floating, {
      placement: 'bottom-start',
      strategy: 'absolute',
      middleware: [offset(6), flip(), shift({ padding: 5 })],
    }).then(({ x, y }) => {
      Object.assign(floating.style, { left: `${x}px`, top: `${y}px` });
    });

  const cleanup = autoUpdate(reference, floating, update);
  return cleanup;            // llámalo al cerrar el flotante
}
```

## Instalación

```bash
npm uninstall @popperjs/core
npm install @floating-ui/dom
npm install composed-offset-position   # solo si usas Shadow DOM
```

Paquete actual: `@floating-ui/dom` v1.x. Hay envoltorios oficiales
`@floating-ui/react`, `@floating-ui/vue` y `@floating-ui/react-native`; para web
components se usa el core `@floating-ui/dom` directamente.

## Los 8 errores que se repiten

1. **Olvidar el CSS base** — el flotante aparece desplazado por su posición estática.
2. **No llamar a `cleanup()`** de `autoUpdate` — fuga de listeners, `ResizeObserver` e
   `IntersectionObserver`. Con muchos flotantes degrada el rendimiento gravemente.
3. **Llamar a `autoUpdate` aunque el flotante esté cerrado** — mismo problema.
   Arráncalo al abrir, párralo al cerrar.
4. **Esperar el comportamiento de Popper** — sin `flip()` no hay colisión; sin
   `shift()` no se ajusta al viewport; `placement: 'auto'` ya no existe (es
   `autoPlacement()`).
5. **`arrow()` o `hide()` en mitad del array** — calculan sobre coordenadas que luego
   cambian.
6. **Shadow DOM sin el polyfill de `getOffsetParent`** — correcto en Light DOM, roto
   dentro del componente. Y solo aplícalo con `strategy: 'absolute'`.
7. **`animationFrame: true` "por si acaso"** — coste real por frame y por flotante.
   Solo si la referencia se anima con transforms.
8. **`size()` sin acotar a cero** — `availableWidth` y `availableHeight` pueden ser
   negativos; usa `Math.max(0, …)`.

## Señales de que necesitas `size()` y no solo `flip()`

`flip()` cambia de lado; no encoge. Si el síntoma es *"el dropdown se corta por
abajo"*, *"el panel se sale de la pantalla en móvil"* o *"necesito que el panel mida
lo mismo que el trigger"*, el middleware es `size()`. Receta completa en
[docs/recipes.md](docs/recipes.md).

## Glosario

| Término | Significado |
|---|---|
| **reference** | Elemento ancla al que se posiciona el flotante (el botón, el input) |
| **floating** | El elemento posicionado (el panel, el tooltip) |
| **placement** | `top\|right\|bottom\|left` × `''\|-start\|-end` — 12 valores |
| **strategy** | `'absolute'` (default) o `'fixed'` — el `position` CSS a usar |
| **middleware** | Función que modifica coordenadas o aporta datos, en cadena ordenada |
| **middlewareData** | Datos que cada middleware deja para que tú los apliques (flecha, hide…) |
| **virtual element** | Objeto con `getBoundingClientRect()` usado como ancla sin ser un DOM node |
| **detectOverflow** | Utilidad base que usan `flip`/`shift`/`size` para medir desbordamiento |
| **boundary / rootBoundary** | Contenedor de recorte y viewport contra los que se mide |

## Fuentes

Documentación oficial: `floating-ui.com/docs` — `computeposition`, `migration`,
`middleware`, `autoUpdate`, `platform`, `flip`, `size`, `arrow`.
Código de producción: `shoelace-style/shoelace` → `src/components/popup/popup.component.ts`.
Nativo: MDN `anchor-name`, `position-anchor`, `position-try-fallbacks`, Popover API.
