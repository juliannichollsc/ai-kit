# Recetas listas para copiar

## 1. Tooltip

```js
import { computePosition, offset, flip, shift, arrow, autoUpdate } from '@floating-ui/dom';

function tooltip(trigger, tip, arrowEl) {
  const update = async () => {
    const { x, y, placement, middlewareData } = await computePosition(trigger, tip, {
      placement: 'top',
      middleware: [offset(8), flip(), shift({ padding: 8 }), arrow({ element: arrowEl })],
    });

    Object.assign(tip.style, { left: `${x}px`, top: `${y}px` });

    const { x: ax, y: ay } = middlewareData.arrow;
    const opuesto = { top: 'bottom', right: 'left', bottom: 'top', left: 'right' }[
      placement.split('-')[0]
    ];
    Object.assign(arrowEl.style, {
      left: ax != null ? `${ax}px` : '', top: ay != null ? `${ay}px` : '',
      right: '', bottom: '', [opuesto]: '-4px',
    });
  };

  let cleanup;
  const show = () => { tip.hidden = false; cleanup = autoUpdate(trigger, tip, update); };
  const hide = () => { cleanup?.(); cleanup = undefined; tip.hidden = true; };

  ['mouseenter', 'focus'].forEach(e => trigger.addEventListener(e, show));
  ['mouseleave', 'blur'].forEach(e => trigger.addEventListener(e, hide));
  return () => { hide(); /* + removeEventListener */ };
}
```

**Accesibilidad mínima**: el tooltip necesita `role="tooltip"` e `id`, y el trigger
`aria-describedby` apuntando a él. Ojo: `aria-describedby` **no cruza shadow roots**.
Si el tooltip vive en el shadow root del componente y el trigger fuera, la relación se
rompe; ambos deben estar en el mismo árbol.

## 2. Dropdown que nunca se corta

El caso del `select`: el panel se sale por abajo y `flip()` solo no basta porque
tampoco cabe arriba. `size()` lo resuelve encogiéndolo.

```js
import { computePosition, offset, flip, shift, size, autoUpdate } from '@floating-ui/dom';

const update = () =>
  computePosition(trigger, panel, {
    placement: 'bottom-start',
    middleware: [
      offset(4),
      flip({ fallbackAxisSideDirection: 'start' }),
      shift({ padding: 8 }),
      size({
        padding: 8,
        apply({ availableHeight, rects, elements }) {
          Object.assign(elements.floating.style, {
            maxHeight: `${Math.max(0, availableHeight)}px`,
            minWidth:  `${rects.reference.width}px`,
            overflowY: 'auto',
          });
        },
      }),
    ],
  }).then(({ x, y }) => Object.assign(panel.style, { left: `${x}px`, top: `${y}px` }));

const cleanup = autoUpdate(trigger, panel, update);
```

`size()` **después** de `flip()`: intenta primero cambiar de lado y solo encoge si
sigue sin caber. Si lo pones **antes**, mantiene el placement inicial y encoge desde
el principio.

## 3. Menú contextual (virtual element)

```js
let virtual = null;

document.addEventListener('contextmenu', (e) => {
  e.preventDefault();
  virtual = {
    getBoundingClientRect: () => ({
      width: 0, height: 0,
      x: e.clientX, y: e.clientY,
      top: e.clientY, left: e.clientX,
      right: e.clientX, bottom: e.clientY,
    }),
    contextElement: e.target,
  };
  menu.hidden = false;
  computePosition(virtual, menu, {
    placement: 'right-start',
    strategy: 'fixed',
    middleware: [offset(4), flip(), shift({ padding: 8 })],
  }).then(({ x, y }) => Object.assign(menu.style, { left: `${x}px`, top: `${y}px` }));
});
```

Con virtual elements normalmente **no** quieres `autoUpdate`: el ancla es un punto
fijo, no un elemento que se mueva. Salvo que sigas el ratón, en cuyo caso recalcula en
`mousemove` con throttling.

## 4. Popover sin peleas de z-index

El problema clásico: `overflow: hidden` o un `transform` en un ancestro recorta el
flotante. `strategy: 'fixed'` **no** lo salva si el ancestro crea un containing block.

La solución robusta es la Popover API, que mete el elemento en el *top layer*:

```html
<button popovertarget="panel">Abrir</button>
<div id="panel" popover>…</div>
```

```js
panel.addEventListener('toggle', (e) => {
  if (e.newState === 'open') {
    cleanup = autoUpdate(trigger, panel, update);
  } else {
    cleanup?.(); cleanup = undefined;
  }
});
```

```css
[popover] { position: absolute; width: max-content; top: 0; left: 0; margin: 0; inset: auto; }
```

`margin: 0; inset: auto` es necesario: el UA aplica estilos por defecto a `[popover]`
que centran el elemento y romperían el cálculo.

Ganas gratis: cierre con `Escape`, light-dismiss, top layer y gestión de foco.

## 5. Estilar según el placement final

No sabes de antemano dónde acabará. Publica el resultado como atributo:

```js
const { x, y, placement } = await computePosition(/* … */);
floating.setAttribute('data-placement', placement);
```

```css
[data-placement^='top']    .arrow { bottom: -4px; }
[data-placement^='bottom'] .arrow { top: -4px; }
[data-placement^='left']   .arrow { right: -4px; }
[data-placement^='right']  .arrow { left: -4px; }
```

## 6. Transiciones sin saltos

Animar `top`/`left` produce saltos al reposicionar. Anima **opacidad y transform** y
deja la posición a Floating UI:

```css
.floating {
  position: absolute; top: 0; left: 0; width: max-content;
  opacity: 0; transition: opacity .15s ease;
}
.floating[data-open] { opacity: 1; }

@media (prefers-reduced-motion: reduce) { .floating { transition: none; } }
```

Si aplicas la posición con `transform: translate()`, usa una custom property para no
pisar la animación:

```js
floating.style.setProperty('--x', `${Math.round(x)}px`);
floating.style.setProperty('--y', `${Math.round(y)}px`);
```

```css
.floating { transform: translate(var(--x), var(--y)) scale(.95); }
.floating[data-open] { transform: translate(var(--x), var(--y)) scale(1); }
```

## 7. Test de posicionamiento

`computePosition` depende del layout real; jsdom no lo tiene. Opciones:

- **Test unitario**: mockea `getBoundingClientRect` de referencia y flotante y afirma
  sobre las coordenadas devueltas.
- **Test real**: navegador de verdad (Web Test Runner, Vitest browser mode,
  Playwright) y afirma sobre `getBoundingClientRect()` del flotante ya posicionado.

Lo segundo es lo que hace Shoelace (`popup.test.ts`), y es lo único que detecta
regresiones de Shadow DOM y de recorte.

## Fuentes

- floating-ui.com/docs — tutorial, `size`, `arrow`, virtual elements
- MDN: Popover API, `::backdrop`, top layer
- shoelace-style/shoelace → `src/components/popup/popup.test.ts`
