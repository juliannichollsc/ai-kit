# Los cuatro callbacks de ciclo de vida

Solo se invocan si `static formAssociated = true`. Se definen como métodos de
instancia, igual que `connectedCallback`.

## formAssociatedCallback(form)

Se dispara cuando el navegador **asocia o desasocia** el elemento de un formulario.
`form` es el `<HTMLFormElement>` o `null` al desasociarse.

```js
formAssociatedCallback(form) {
  if (form) {
    this.#form = form;
    form.addEventListener('submit', this.#onSubmit);
  } else {
    this.#form?.removeEventListener('submit', this.#onSubmit);
    this.#form = null;
  }
}
```

Úsalo para engancharte a eventos del formulario. **Limpia siempre en la rama `null`**:
el elemento puede moverse entre formularios y el listener antiguo quedaría colgando.

Nótese que se llama también cuando el elemento se **desconecta** del DOM, no solo al
cambiar de formulario.

## formDisabledCallback(disabled)

Se dispara cuando cambia el estado deshabilitado del elemento — ya sea por su propio
atributo `disabled` o **por heredarlo de un `<fieldset disabled>` ancestro**.

```js
formDisabledCallback(disabled) {
  this.#inputEl.disabled = disabled;          // propaga al control interno
  this.#internals.ariaDisabled = String(disabled);
  this.toggleAttribute('data-disabled', disabled);
}
```

Esto es lo que un wrapper de framework hace mal casi siempre: `<fieldset disabled>`
deshabilita los controles nativos descendientes automáticamente, pero un componente
que solo mira su propia prop `disabled` **no se entera**. Este callback lo resuelve
gratis.

## formResetCallback()

Se dispara al resetear el formulario (`form.reset()` o `<button type="reset">`).

```js
formResetCallback() {
  this.value = this.getAttribute('value') ?? '';   // vuelve al valor por defecto
  this.#internals.setFormValue(this.value);
  this.#internals.setValidity({});                 // limpia la validez
  this.#touched = false;                           // limpia el estado de interacción
}
```

Tres cosas que hay que resetear y se olvidan:

1. El **valor** — al *default* del atributo, no a `''` sin más.
2. La **validez** — `setValidity({})`, o el control aparece en error tras el reset.
3. El **estado de interacción** (`touched`/`dirty`) — si estilas con `:user-invalid` o
   con una clase propia, el reset debe volver al estado prístino.

## formStateRestoreCallback(state, mode)

Se dispara cuando el navegador restaura el estado: al volver con el botón atrás, al
recargar restaurando la sesión, o al autocompletar.

```js
formStateRestoreCallback(state, mode) {
  if (mode === 'restore') {
    const [valor, vista] = state.split('#');
    this.vista = vista;
    this.value = valor;
  } else if (mode === 'autocomplete') {
    this.value = state;
  }
}
```

| `mode` | Cuándo |
|---|---|
| `'restore'` | Navegación atrás/adelante, recarga con restauración de sesión |
| `'autocomplete'` | El navegador rellena el campo |

El `state` es el **segundo argumento** que pasaste a `setFormValue(value, state)`. Si
nunca pasas estado, recibes el valor.

Aprovecha esto para restaurar la **UI interna**, no solo el dato: qué pestaña estaba
abierta, qué mes mostraba el calendario, si el combobox tenía el panel desplegado.

```js
// al cambiar el valor
this.#internals.setFormValue(this.value, JSON.stringify({
  value: this.value,
  vista: this.vista,
}));
```

Si serializas a JSON, **envuelve el parseo en try/catch**: el estado puede venir de una
versión anterior de tu componente.

## Orden de ejecución

No hay garantía fuerte de orden respecto a `connectedCallback`. En la práctica:

```
constructor → attachInternals → connectedCallback → formAssociatedCallback
```

Pero `formStateRestoreCallback` puede llegar **antes** de que tu componente haya
renderizado su DOM interno. No asumas que `this.shadowRoot.querySelector(...)` existe:
guarda el valor en un campo y aplícalo en el render.

```js
formStateRestoreCallback(state) {
  this.#pendiente = state;          // no toques el DOM aquí
  this.#aplicarSiEsPosible();
}
```

## Plantilla completa

```js
class MiInput extends HTMLElement {
  static formAssociated = true;
  static observedAttributes = ['value', 'disabled', 'required'];

  #internals = this.attachInternals();
  #valor = '';
  #touched = false;

  get value() { return this.#valor; }
  set value(v) {
    this.#valor = v ?? '';
    this.#internals.setFormValue(this.#valor);
    this.#validar();
  }

  connectedCallback() {
    this.#render();
    this.#internals.setFormValue(this.#valor);   // publicar en el primer render
    this.#validar();
  }

  formAssociatedCallback(form) { /* … */ }

  formDisabledCallback(disabled) {
    this.#input.disabled = disabled;
    this.#internals.ariaDisabled = String(disabled);
  }

  formResetCallback() {
    this.value = this.getAttribute('value') ?? '';
    this.#internals.setValidity({});
    this.#touched = false;
  }

  formStateRestoreCallback(state, mode) {
    this.value = state;
  }

  #validar() {
    if (this.hasAttribute('required') && !this.#valor) {
      this.#internals.setValidity({ valueMissing: true }, 'Este campo es obligatorio', this.#input);
    } else {
      this.#internals.setValidity({});
    }
  }
}
```

## Fuentes

- web.dev: "More capable form controls"
- MDN: `ElementInternals`
- stenciljs.com/docs/form-associated
