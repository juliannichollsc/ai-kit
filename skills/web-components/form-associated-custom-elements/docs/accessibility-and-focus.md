# Accesibilidad y foco en controles form-associated

## Labels: lo que FACE sí arregla y lo que no

**Sí arregla**: `<label for="mi-id">` asociado al host **funciona**. `internals.labels`
te devuelve esos labels, y hacer clic en el label enfoca el control (si has
configurado bien el foco, ver abajo).

```html
<label for="nombre">Nombre</label>
<mi-input id="nombre" name="nombre"></mi-input>
```

**No arregla**: `aria-labelledby` / `aria-describedby` con IDREF **no cruzan shadow
roots**. Si el `<input>` real vive en tu shadow root y el texto de ayuda está fuera, la
relación se rompe silenciosamente — el validador no se queja y el lector de pantalla no
anuncia nada.

Tres salidas:

1. **Meter el label dentro del componente** vía prop (`label="Nombre"`). Es lo que hace
   la mayoría de design systems, incluido el enfoque de Filament Group.
2. **Usar las propiedades de referencia de `ElementInternals`**, que **sí** cruzan
   árboles:
   ```js
   this.#internals.ariaLabelledByElements = [labelExterno];
   this.#internals.ariaDescribedByElements = [ayudaExterna];
   ```
   Ojo con el soporte desigual entre navegadores; trátalo como mejora progresiva.
3. **Copiar el texto**: leer `internals.labels`, extraer su `textContent` y aplicarlo
   como `aria-label` en el control interno. Feo pero robusto.

```js
#sincronizarLabel() {
  const texto = [...this.#internals.labels].map(l => l.textContent.trim()).join(' ');
  if (texto) this.#input.setAttribute('aria-label', texto);
}
```

## delegatesFocus

```js
this.attachShadow({ mode: 'open', delegatesFocus: true });
```

**Qué te da**

- `elemento.focus()` desde fuera enfoca el primer focusable **interno**.
- Un clic en cualquier parte del host reenvía el foco al primer focusable interno.
- El host recibe `:focus` y `:focus-within` para estilado.
- Hacer clic en un `<label>` asociado funciona como se espera.

**El gotcha**: enfoca *el primer elemento focusable*, sin más criterio. Si tu shadow
root empieza con un botón decorativo, o con un elemento `tabindex="-1"`, el foco irá
ahí en vez de al input principal.

Solución: controla el orden del DOM interno, o gestiona el foco a mano:

```js
focus(options) {
  this.#input.focus(options);          // explícito, sin depender del orden
}
```

Exponer `focus()` en el host es buena práctica aunque uses `delegatesFocus`: da
control y hace tu componente sustituible por un `<input>` en cualquier código que
llame a `.focus()`.

## tabindex: la trampa

`tabindex="-1"` en un custom element **elimina la tabulabilidad de todo su
contenido**, no solo del host. Es un comportamiento del Shadow DOM v1 que sorprende:

```html
<!-- esto hace inalcanzable por teclado TODO lo que hay dentro -->
<mi-input tabindex="-1"></mi-input>
```

Implicaciones:

- No pongas `tabindex="-1"` en el host para "sacarlo del tab order" si dentro hay
  controles interactivos.
- Para hacer el host focusable programáticamente sin meterlo en el tab order, usa
  `delegatesFocus` y gestiona el foco interno.
- Si el consumidor pone `tabindex` en tu componente, documenta el efecto.

## ARIA por defecto vs ARIA del consumidor

`ElementInternals` fija la semántica **por defecto**; los atributos del DOM la
sobreescriben. Ese es el comportamiento correcto:

```js
this.#internals.role = 'combobox';       // por defecto
this.#internals.ariaExpanded = 'false';
```

```html
<!-- el consumidor puede cambiarlo y su valor gana -->
<mi-combo role="listbox"></mi-combo>
```

**Soporte**: Firefox implementa `attachInternals` y `formAssociated` pero su soporte de
la reflection ARIA (`role`, `aria*`) va por detrás de Chromium y WebKit. Estrategia
segura: fijar la semántica en internals **y también** en el elemento interno real, que
es donde el lector de pantalla la va a leer de todas formas si el control interno es
un elemento nativo.

## disabled heredado de fieldset

`<fieldset disabled>` deshabilita los controles nativos descendientes. Un componente
que solo mira su propia prop `disabled` **no se entera**. `formDisabledCallback` es el
mecanismo:

```js
formDisabledCallback(disabled) {
  this.#input.disabled = disabled;
  this.#internals.ariaDisabled = String(disabled);
}
```

Además, `this.matches(':disabled')` funciona en un FACE, incluyendo la herencia del
fieldset. Úsalo en la validación:

```js
if (!this.matches(':disabled') && this.hasAttribute('required') && !this.value) {
  this.#internals.setValidity({ valueMissing: true }, 'Requerido');
}
```

Un control deshabilitado **no debe validar**: no bloquea el envío.

## Eventos que no salen del shadow root

`change` **no es composed**: no cruza el límite del shadow root. Si tu `<input>`
interno emite `change`, el consumidor no lo ve. Reemítelo desde el host:

```js
this.#input.addEventListener('change', () => {
  this.dispatchEvent(new Event('change', { bubbles: true, composed: true }));
});
```

Lo mismo con `input` si lo necesitas fuera. `focus`/`blur` tampoco burbujean; usa
`focusin`/`focusout` si necesitas delegación.

## Estilado por estado

```css
mi-input:user-invalid           { --borde: var(--color-error); }
mi-input:disabled               { opacity: .5; }
mi-input:state(cargando)        { cursor: progress; }
:host(:focus-within) [part='control'] { outline: 2px solid var(--color-focus); }
```

`:user-invalid` en lugar de `:invalid` — ver [validation.md](validation.md).
`:state()` requiere `internals.states`.

## Checklist de accesibilidad

- [ ] `<label for>` funciona sobre el host (y lo has probado con clic).
- [ ] El nombre accesible llega al control interno (label propio, referencia por
      internals, o copia a `aria-label`).
- [ ] `delegatesFocus: true` **o** un `focus()` explícito en el host.
- [ ] El primer focusable del shadow root es el control real, no un decorativo.
- [ ] `formDisabledCallback` propaga el estado deshabilitado.
- [ ] Los controles deshabilitados no validan.
- [ ] `change` se reemite con `composed: true`.
- [ ] El error se anuncia: `aria-invalid` + `aria-describedby` (o
      `ariaDescribedByElements`) apuntando al mensaje.
- [ ] Navegación completa por teclado, probada sin ratón.
- [ ] `:user-invalid`, no `:invalid`, para el estilado de error.

## Fuentes

- MDN: `ShadowRoot.delegatesFocus`, `ElementInternals`, `:user-invalid`
- WICG/webcomponents issue #774 (tabindex="-1" y shadow tree)
- WICG/webcomponents issue #891 (clic en label asociado a custom element)
- Filament Group, "Building forms with custom elements"
