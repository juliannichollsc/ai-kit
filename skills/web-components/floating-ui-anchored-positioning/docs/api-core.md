# API core: computePosition, placements y autoUpdate

## computePosition

```ts
computePosition(
  referenceEl: Element | VirtualElement,
  floatingEl: HTMLElement,
  options?: {
    placement?: Placement;      // default 'bottom'
    strategy?: 'absolute' | 'fixed';   // default 'absolute'
    middleware?: Array<Middleware | false | null | undefined>;
    platform?: Platform;        // para polyfills y plataformas no-DOM
  }
): Promise<ComputePositionReturn>
```

Es **asíncrona**. Devuelve:

```ts
interface ComputePositionReturn {
  x: number;                 // coordenada final
  y: number;
  placement: Placement;      // el placement REAL, puede diferir del pedido
  strategy: Strategy;
  middlewareData: object;    // datos por middleware: arrow, hide, flip, size…
}
```

El array de `middleware` acepta valores falsy (`false`, `null`, `undefined`) y los
filtra. Eso permite condicionales limpios:

```js
middleware: [
  offset(6),
  this.flip && flip(),
  this.shift && shift({ padding: 8 }),
  this.arrowEl && arrow({ element: this.arrowEl }),
]
```

## Placements

12 valores: los cuatro lados por las tres alineaciones.

```
'top'    'top-start'    'top-end'
'right'  'right-start'  'right-end'
'bottom' 'bottom-start' 'bottom-end'
'left'   'left-start'   'left-end'
```

`-start` / `-end` son **lógicos**, no físicos: respetan la dirección del documento.
En RTL, `bottom-start` se alinea a la derecha. Si construyes tu propio componente con
soporte RTL, ten en cuenta que la flecha y los offsets en el eje cruzado sí necesitan
espejo manual (es lo que hace Shoelace comprobando `dir() === 'rtl'`).

## strategy: absolute vs fixed

| | `absolute` (default) | `fixed` |
|---|---|---|
| CSS aplicado | `position: absolute` | `position: fixed` |
| Relativo a | Ancestro posicionado más cercano | Viewport |
| Se rompe con | Ancestros con `overflow: hidden` o `transform` | Menos casos |
| Útil cuando | El flotante vive junto a su referencia | La referencia es `fixed`, o hay contenedores que recortan |

`fixed` **no** te saca del recorte de un `overflow: hidden` si el ancestro tiene
`transform`, `filter` o `will-change` (crea un containing block). Para eso: portal al
`<body>`, o mejor, la Popover API (top layer).

## CSS obligatorio del elemento flotante

```css
.floating {
  position: absolute;   /* o fixed, según strategy */
  width: max-content;   /* evita que el ancho dependa del padre */
  top: 0;
  left: 0;              /* el punto de partida del cálculo */
}
```

`top: 0; left: 0` no es decorativo: `computePosition` devuelve coordenadas absolutas
asumiendo ese origen. Si el flotante tiene una posición estática distinta, todo sale
desplazado.

Aplicar el resultado con `transform: translate()` en lugar de `top`/`left` es una
optimización válida (evita layout), pero entonces necesitas
`{ x: Math.round(x), y: Math.round(y) }` para evitar texto borroso en pantallas no
retina:

```js
Object.assign(floating.style, {
  transform: `translate(${Math.round(x)}px, ${Math.round(y)}px)`,
});
```

## autoUpdate

```ts
autoUpdate(
  reference: Element | VirtualElement,
  floating: HTMLElement,
  update: () => void,
  options?: AutoUpdateOptions
): () => void        // devuelve cleanup
```

| Opción | Default | Qué observa | Coste |
|---|---|---|---|
| `ancestorScroll` | `true` | scroll de todos los ancestros con overflow | bajo |
| `ancestorResize` | `true` | evento `resize` de ancestros | bajo |
| `elementResize` | `true` | `ResizeObserver` sobre referencia y flotante | bajo |
| `layoutShift` | `true` | `IntersectionObserver`: la referencia se movió | bajo |
| `animationFrame` | `false` | recalcula cada frame | **alto** |

Cada actualización cuesta del orden de 1 ms.

### La regla de oro

> Arranca `autoUpdate` **solo cuando el flotante está visible** y llama a `cleanup()`
> al ocultarlo. Mantenerlo activo con el flotante cerrado, o no limpiarlo, degrada
> gravemente el rendimiento cuando hay muchos flotantes en la página.

Patrón correcto en un web component:

```js
class MiPopup extends HTMLElement {
  #cleanup;

  #open() {
    this.panel.hidden = false;
    this.#cleanup = autoUpdate(this.trigger, this.panel, () => this.#reposition());
  }

  #close() {
    this.#cleanup?.();
    this.#cleanup = undefined;
    this.panel.hidden = true;
  }

  disconnectedCallback() {
    this.#cleanup?.();      // imprescindible: el nodo puede irse sin cerrar
  }
}
```

`disconnectedCallback` es el que se olvida y el que produce fugas en listas
virtualizadas o navegación SPA.

### Cuándo sí necesitas animationFrame

- La referencia se mueve con animaciones CSS (`transform`, `translate`).
- Flotantes anidados donde el padre se reposiciona fuera de un contexto de scroll.
- Drag & drop del elemento ancla.

En todos los demás casos, déjalo en `false`.

## detectOverflow

Es la utilidad que usan internamente `flip`, `shift`, `size` y `hide`. Se puede usar
directamente en middleware propio:

```js
import { detectOverflow } from '@floating-ui/dom';

const miMiddleware = {
  name: 'mio',
  async fn(state) {
    const overflow = await detectOverflow(state, {
      boundary: 'clippingAncestors',   // default
      rootBoundary: 'viewport',        // | 'document'
      elementContext: 'floating',      // | 'reference'
      altBoundary: false,
      padding: 0,
    });
    // overflow = { top, right, bottom, left } en px; positivo = desborda
    return {};
  },
};
```

Devuelve píxeles de desbordamiento por lado. Positivo significa que se sale.

## Feature detection y SSR

`computePosition` toca el DOM. En SSR o en `componentWillLoad` de Stencil no hay
layout todavía: llama siempre después del primer render (`componentDidLoad`,
`firstUpdated`, `connectedCallback` con un `requestAnimationFrame`).

```js
if (typeof window === 'undefined') return;   // guarda SSR
```

## Fuentes

- floating-ui.com/docs/computeposition
- floating-ui.com/docs/autoUpdate
- floating-ui.com/docs/detectOverflow
