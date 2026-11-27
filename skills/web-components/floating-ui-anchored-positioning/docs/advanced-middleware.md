# Middleware avanzado: datos, colocación dinámica y propios

Continuación de [middleware-reference.md](middleware-reference.md), que cubre el orden
canónico y los middleware de posición (`offset`, `flip`, `shift`, `size`).

## arrow

Solo **aporta datos**, no estila nada.

```js
arrow({ element: arrowEl, padding: 4 })
```

Devuelve `middlewareData.arrow = { x?, y?, centerOffset }`. Solo una de `x`/`y` viene
definida, según el eje. `centerOffset` indica cuánto se ha desviado del centro: si es
distinto de 0, la flecha no apunta exactamente a la referencia (útil para ocultarla).

```js
const { x, y, centerOffset } = middlewareData.arrow;
arrowEl.hidden = Math.abs(centerOffset) > 0;   // ocultar si no apunta bien
```

## hide

Detecta cuándo la referencia queda oculta (fuera de su contenedor de scroll) para que
puedas ocultar el flotante.

```js
hide()                              // strategy: 'referenceHidden' (default)
hide({ strategy: 'escaped' })       // el flotante escapó del clipping de la referencia
```

```js
const { referenceHidden, escaped } = middlewareData.hide;
Object.assign(floating.style, { visibility: referenceHidden ? 'hidden' : 'visible' });
```

Siempre al final del array.

## autoPlacement

Elige dinámicamente el mejor placement. **Es mutuamente excluyente con `flip()`** —
no los uses juntos.

```js
autoPlacement({ allowedPlacements: ['top', 'bottom'] })
autoPlacement({ alignment: 'start', autoAlignment: true })
```

Sustituye al `placement: 'auto'` de Popper.

## inline

Para referencias que abarcan varias líneas (un `<a>` o un rango de texto que hace
wrap). Sin él, el flotante se posiciona sobre el bounding box completo, que puede
estar vacío en el centro.

```js
inline()                    // usa el rect más cercano al cursor
inline({ x, y })            // ancla a un punto concreto (p. ej. el evento de ratón)
```

Caso típico: tooltips sobre texto seleccionado o enlaces que rompen de línea.

## Middleware propio

```js
const shiftByViewport = (options = {}) => ({
  name: 'shiftByViewport',
  options,                                  // necesario para reactividad
  async fn(state) {
    const { x, y, placement, rects, elements, middlewareData, initialPlacement } = state;

    const overflow = await detectOverflow(state, options);
    if (overflow.bottom > 0) {
      return { y: y - overflow.bottom };
    }

    return {};                              // SIEMPRE devuelve un objeto
  },
});
```

`fn` recibe `MiddlewareState`: `x`, `y`, `placement`, `initialPlacement`, `strategy`,
`rects` (`reference` y `floating`), `elements`, `middlewareData`, `platform`.

Puede devolver:

| Campo | Efecto |
|---|---|
| `x`, `y` | Coordenadas modificadas |
| `data` | Se expone en `middlewareData[name]` |
| `reset` | Reinicia el ciclo de middleware, opcionalmente con nuevo `placement` o `rects` |

`reset` es lo que usa `flip()` internamente: detecta que no cabe, cambia el placement
y reinicia la cadena. Úsalo con cuidado — un `reset` incondicional produce un bucle.

## Fuentes

- floating-ui.com/docs/middleware · `/offset` `/flip` `/shift` `/size` `/arrow` `/hide` `/autoPlacement` `/inline`
- shoelace-style/shoelace → `src/components/popup/popup.component.ts`
