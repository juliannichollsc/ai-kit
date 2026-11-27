# Migración de @popperjs/core a @floating-ui/dom

Floating UI es la evolución de Popper v2, escrita por el mismo autor. El rebranding
responde a que ya no es solo posicionamiento (hay paquetes de interacciones) y a que
es **multiplataforma** (DOM, React Native, canvas, WebGL) mientras Popper solo
funcionaba sobre el DOM. Además es más pequeña y completamente tree-shakeable.

```bash
npm uninstall @popperjs/core
npm install @floating-ui/dom
```

## Cambio de filosofía

Popper era **declarativo y con pilas incluidas**: `createPopper()` aplicaba estilos,
registraba listeners y traía prevención de colisiones activada.

Floating UI es **de bajo nivel y opt-in**, deliberadamente parecido a CSS: partes de
cero y vas añadiendo propiedades hasta lograr el comportamiento. Nada viene
preconfigurado.

Consecuencia directa: **una migración literal sin añadir middleware produce un
flotante que ya no evita colisiones.** Es el error número uno de esta migración.

## Tabla de equivalencias

| Popper v2 | Floating UI | Nota |
|---|---|---|
| `createPopper(ref, pop, opts)` | `computePosition(ref, float, opts)` | Devuelve datos; **no** aplica estilos |
| `instance.destroy()` | `cleanup()` de `autoUpdate` | |
| `instance.update()` | volver a llamar a `computePosition` | |
| `modifiers: [{ name, options }]` | `middleware: [fn(options)]` | El orden **importa** y no se reordena |
| `preventOverflow` | `shift()` | |
| `flip` | `flip()` | Ya no incluye el modo `auto` |
| `placement: 'auto'` | `middleware: [autoPlacement()]` | Middleware propio y separado |
| `offset: [skidding, distance]` | `offset(distance)` o `offset({ mainAxis, crossAxis, alignmentAxis })` | |
| `arrow` + `data-popper-arrow` | `arrow({ element })` | Popper estilaba solo; aquí aplicas tú `middlewareData.arrow` |
| `hide` | `hide()` | |
| `eventListeners` (automático) | `autoUpdate()` explícito | Añade además `ResizeObserver` e `IntersectionObserver` |
| `detectOverflow()` | `detectOverflow()` | Prácticamente igual, pero **con `await`** |
| `strategy: 'fixed'` | `strategy: 'fixed'` | Igual |
| `boundary`, `rootBoundary`, `padding` | Igual, dentro de cada middleware | Vienen de `detectOverflow` |

## Antes y después

**Popper v2**

```js
import { createPopper } from '@popperjs/core';

const instance = createPopper(button, tooltip, {
  placement: 'bottom-start',
  modifiers: [
    { name: 'offset', options: { offset: [0, 10] } },
    { name: 'preventOverflow', options: { padding: 8 } },
  ],
});

// listeners de scroll/resize: automáticos
instance.destroy();
```

**Floating UI**

```js
import {
  computePosition, offset, flip, shift, limitShift, autoUpdate,
} from '@floating-ui/dom';

const update = () =>
  computePosition(button, tooltip, {
    placement: 'bottom-start',
    middleware: [
      offset(10),
      flip(),                              // ← NO viene por defecto
      shift({ padding: 8, limiter: limitShift() }),
    ],
  }).then(({ x, y }) => {
    Object.assign(tooltip.style, { left: `${x}px`, top: `${y}px` });
  });

const cleanup = autoUpdate(button, tooltip, update);   // ← explícito
cleanup();
```

Y el CSS que Popper ponía por ti:

```css
#tooltip { position: absolute; width: max-content; top: 0; left: 0; }
```

## Checklist de migración

1. [ ] Sustituir el paquete y los imports.
2. [ ] Añadir el **CSS base** al elemento flotante (`position`, `width: max-content`,
       `top: 0`, `left: 0`). Sin esto todo lo demás parece roto.
3. [ ] Convertir cada `modifier` a su middleware, **en el orden correcto**:
       `offset` primero, `arrow`/`hide` al final.
4. [ ] Añadir explícitamente `flip()` y `shift()` si antes dependías del
       comportamiento por defecto de Popper.
5. [ ] Reemplazar `placement: 'auto'` por `autoPlacement()`.
6. [ ] Envolver la llamada en `autoUpdate()` y **guardar el `cleanup`**.
7. [ ] Aplicar a mano los estilos del resultado (`x`, `y`) y de la flecha
       (`middlewareData.arrow`).
8. [ ] Cambiar `destroy()` por `cleanup()` en el desmontaje.
9. [ ] Añadir `await` donde usabas `detectOverflow()`.
10. [ ] Si hay Shadow DOM: instalar `composed-offset-position` y aplicar el polyfill
        de `getOffsetParent`.

## Migración de la flecha

Popper estilaba automáticamente el elemento con `data-popper-arrow`. Ahora tú aplicas
las coordenadas que deja el middleware:

```js
const { placement, middlewareData } = await computePosition(ref, float, {
  middleware: [offset(8), flip(), shift(), arrow({ element: arrowEl })],
});

const { x: ax, y: ay } = middlewareData.arrow;
const opuesto = { top: 'bottom', right: 'left', bottom: 'top', left: 'right' }[
  placement.split('-')[0]
];

Object.assign(arrowEl.style, {
  left: ax != null ? `${ax}px` : '',
  top:  ay != null ? `${ay}px` : '',
  right: '', bottom: '',
  [opuesto]: '-4px',        // mitad del tamaño de la flecha
});
```

## Virtual elements

Funcionan casi igual: un objeto con `getBoundingClientRect()`. Diferencias menores en
el contrato (`contextElement` opcional para que Floating UI resuelva el contexto de
recorte correctamente).

```js
const virtual = {
  getBoundingClientRect() {
    return { width: 0, height: 0, x, y, top: y, left: x, right: x, bottom: y };
  },
  contextElement: document.body,
};
computePosition(virtual, floating, { /* … */ });
```

## Qué mejora respecto a Popper

- **Tamaño y tree-shaking**: solo entra el middleware que importas.
- **`ResizeObserver` de serie** en `autoUpdate`: cubre un caso que Popper no detectaba
  (el flotante o la referencia cambian de tamaño sin scroll ni resize de ventana).
- **`layoutShift`** vía `IntersectionObserver`: la referencia se mueve por cambios de
  layout y la posición se recalcula.
- **`size()`**: no existía en Popper. Resuelve "limita la altura al espacio
  disponible" y "haz que el panel mida lo que el trigger".
- **Orden explícito**: puedes razonar sobre la cadena en lugar de pelear con las fases
  internas de Popper.

## Fuentes

- floating-ui.com/docs/migration
- floating-ui.com/docs/motivation
- github.com/floating-ui/floating-ui — issue "Mark popper.js deprecated"
