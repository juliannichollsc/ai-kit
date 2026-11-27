# Patrones de producción (Shoelace / Web Awesome)

Extraídos de `<sl-popup>`, el componente de posicionamiento de Shoelace, que es la
implementación de referencia de Floating UI dentro de un web component. Requisito
previo: [shadow-dom-and-web-components.md](shadow-dom-and-web-components.md).

> `<sl-popup>` es deliberadamente **solo posicionamiento**: no aporta estilos ni
> accesibilidad. La propia documentación avisa de que no es un tooltip y de que casi
> todo uso correcto implica construir otro componente encima. Es la separación de
> responsabilidades correcta para un design system.

## Patrón: exponer el espacio disponible como custom properties

En vez de que el middleware mute estilos del flotante, Shoelace publica el espacio
disponible y deja que el CSS del consumidor decida:

```js
size({
  apply: ({ availableWidth, availableHeight }) => {
    this.style.setProperty('--auto-size-available-width',  `${availableWidth}px`);
    this.style.setProperty('--auto-size-available-height', `${availableHeight}px`);
  },
})
```

```css
::slotted(.panel) {
  max-height: var(--auto-size-available-height);
  overflow-y: auto;
}
```

Encaja perfecto con un design system basado en custom properties: el componente no
impone `maxHeight`, publica un dato y el consumidor lo consume o lo ignora.

Acuérdate de **limpiar esas propiedades al cerrar** (Shoelace lo hace en su `stop()`
dentro de un `requestAnimationFrame`), o quedan valores obsoletos.

## Patrón: sync de dimensiones con el ancla

Para que el panel mida lo mismo que el trigger (típico en `select`):

```js
size({
  apply: ({ rects }) => {
    this.popup.style.width  = sync === 'width'  || sync === 'both' ? `${rects.reference.width}px`  : '';
    this.popup.style.height = sync === 'height' || sync === 'both' ? `${rects.reference.height}px` : '';
  },
})
```

Ojo: si usas `sync` **y** auto-size, necesitas **dos instancias de `size()`** en
posiciones distintas de la cadena — una antes de `flip()` para el sync y otra después
para el auto-size. Es exactamente lo que hace Shoelace.

## Patrón: hover bridge

Cuando hay `offset`, queda un hueco entre ancla y flotante; al mover el ratón hacia el
panel, el `mouseleave` cierra el menú antes de llegar. La solución es un elemento
invisible que puentea el hueco, recalculado tras cada reposición (dentro de
`requestAnimationFrame`, o irá un frame por detrás).

Alternativa sin DOM extra: `safePolygon()` de `@floating-ui/react`, o un temporizador
de gracia en el `mouseleave`.

## Ciclo de vida en un web component

```js
class MiPopup extends HTMLElement {
  #cleanup;

  #start() {
    if (!this.anchorEl || !this.active) return;      // guarda doble
    this.#cleanup = autoUpdate(this.anchorEl, this.popup, () => this.reposition());
  }

  #stop() {
    this.#cleanup?.();
    this.#cleanup = undefined;
    requestAnimationFrame(() => {
      this.removeAttribute('data-current-placement');
      this.style.removeProperty('--auto-size-available-width');
      this.style.removeProperty('--auto-size-available-height');
    });
  }

  disconnectedCallback() { this.#stop(); }
}
```

Publicar el placement final como atributo (`data-current-placement`) permite estilar
desde CSS según el lado real elegido — algo que no puedes saber de antemano:

```css
:host([data-current-placement^='top']) .arrow { bottom: -4px; }
```

## En Stencil concretamente

- Llama a `computePosition` en `componentDidLoad` o después, nunca en
  `componentWillLoad`: aún no hay layout.
- Guarda el `cleanup` en un campo privado y llámalo en `disconnectedCallback`.
- Si el flotante está en el shadow root del propio componente, aplica el polyfill.
- Usa `@Watch` sobre la prop `open` para arrancar y parar `autoUpdate`.

## Fuentes

- floating-ui.com/docs/platform
- npm `composed-offset-position`
- shoelace-style/shoelace → `src/components/popup/popup.component.ts` (issue #1135)
- github.com/floating-ui/floating-ui — issue #2934 (fixed + shadow DOM + overflow hidden)
