# Floating UI dentro de Shadow DOM

## El bug que te va a morder

La especificación **oculta el `offsetParent` real** cuando el elemento vive dentro de
un shadow root. Durante años los navegadores no lo implementaban del todo; desde
**Chrome 109+**, y también en Safari y Firefox, se comporta según spec.

Consecuencia: cuando un ancestro posicionado contiene un flotante que está dentro de
un shadow root, `offsetParent` devuelve algo distinto de lo que Floating UI necesita y
**la posición sale desplazada**.

Síntoma típico: el tooltip funciona en el playground de la documentación (Light DOM) y
aparece descolocado dentro de tu componente con `shadow: true`.

## El polyfill

```bash
npm i composed-offset-position
```

```js
import { computePosition, platform } from '@floating-ui/dom';
import { offsetParent } from 'composed-offset-position';

computePosition(referenceEl, floatingEl, {
  platform: {
    ...platform,
    getOffsetParent: (element) => platform.getOffsetParent(element, offsetParent),
  },
});
```

El segundo parámetro de `platform.getOffsetParent` (el `polyfill`) existe
**solo en `@floating-ui/dom`** y su única razón de ser es este problema.

### Matiz de producción: solo con strategy 'absolute'

Shoelace no aplica el polyfill siempre. Lo aplica **únicamente** cuando la estrategia
es `absolute`, porque con `fixed` el `offsetParent` no interviene en el cálculo:

```js
const getOffsetParent =
  this.strategy === 'absolute'
    ? (element) => platform.getOffsetParent(element, offsetParent)
    : platform.getOffsetParent;

computePosition(anchor, popup, {
  strategy: this.strategy,
  middleware,
  platform: { ...platform, getOffsetParent },
});
```

Aplicarlo con `fixed` no rompe, pero es trabajo inútil en cada recálculo.

### Limitación: shadow roots cerrados

**No hay solución para `mode: 'closed'`.** El polyfill recorre el árbol compuesto y un
shadow root cerrado no es accesible desde fuera. Si tu componente usa `closed`, tienes
que devolver el elemento a mano dentro de tu propio `getOffsetParent`.

Es una razón más para usar `mode: 'open'` en un design system: `closed` no aporta
seguridad real (el propio componente puede filtrar la referencia) y sí rompe
herramientas.

## Patrón: el ancla llega por slot

Si expones un `<slot name="anchor">`, el elemento que recibes es un `HTMLSlotElement`,
y los slots tienen `display: contents` — **no se pueden posicionar** y su
`getBoundingClientRect()` no sirve.

Solución de Shoelace: extraer el primer elemento asignado.

```js
#resolveAnchor(el) {
  if (el instanceof HTMLSlotElement) {
    return el.assignedElements({ flatten: true })[0] ?? null;
  }
  return el;
}
```

Ten en cuenta el reasignado: escucha `slotchange` y vuelve a resolver el ancla.

## Patrón: virtual elements

Un ancla que no es un nodo del DOM. Sirve para menús contextuales que siguen al ratón,
o para anclar a un rango de texto.

```js
function isVirtualElement(e) {
  return typeof e === 'object' && e !== null && 'getBoundingClientRect' in e;
}

const virtual = {
  getBoundingClientRect() {
    return {
      width: 0, height: 0,
      x: clientX, y: clientY,
      top: clientY, left: clientX,
      right: clientX, bottom: clientY,
    };
  },
  contextElement: this,     // para que resuelva bien el contexto de recorte
};
```

`contextElement` importa especialmente dentro de Shadow DOM: es lo que permite a
Floating UI encontrar los ancestros de recorte correctos.

Los patrones de tamaño (auto-size, sync con el ancla), el hover bridge y el ciclo de
vida completo en un web component están en
[production-patterns.md](production-patterns.md).

## Fuentes

- floating-ui.com/docs/platform
- npm `composed-offset-position`
- shoelace-style/shoelace → `src/components/popup/popup.component.ts` (issue #1135)
- github.com/floating-ui/floating-ui — issue #2934 (fixed + shadow DOM + overflow hidden)
