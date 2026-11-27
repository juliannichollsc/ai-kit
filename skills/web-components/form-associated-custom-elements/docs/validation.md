# Estrategias de validación

Hay dos formas de validar un FACE, y elegir mal cuesta mucho retrabajo.

## Estrategia A — delegar en un control nativo interno

El componente envuelve un `<input>` real dentro del shadow root y **copia** su
`validity` a los internals.

```js
#sincronizarValidez() {
  const input = this.#input;                    // <input> interno
  this.#internals.setValidity(
    input.validity,                             // ValidityState nativo, reutilizable tal cual
    input.validationMessage,
    input,                                      // anchor: el globo apunta al input real
  );
}
```

**Ventajas**

- El navegador hace el trabajo: `required`, `type="email"`, `pattern`, `min`, `max`,
  `step`, `minlength`, `maxlength` funcionan solos.
- Mensajes de error **localizados por el navegador**, gratis y en el idioma del
  usuario.
- Semántica y comportamiento de teclado nativos.

**Inconvenientes**

- Debes reflejar en el input interno todos los atributos de validación que reciba el
  host (`required`, `pattern`, `min`…). Es mecánico pero hay que hacerlo.
- Estás atado a lo que el control nativo sabe validar.

**Cuándo**: inputs de texto, número, email, url, textarea. Es decir, cuando existe un
control nativo equivalente. **Es la opción por defecto.**

Reflejo de atributos:

```js
static observedAttributes = ['required', 'pattern', 'minlength', 'maxlength', 'min', 'max', 'step', 'type'];

attributeChangedCallback(name, _old, value) {
  if (value === null) this.#input.removeAttribute(name);
  else this.#input.setAttribute(name, value);
  this.#sincronizarValidez();
}
```

## Estrategia B — validar tú mismo

No hay control nativo equivalente (combobox, grupo de radios personalizado, rating,
selector de rango doble). Construyes los flags a mano.

```js
#validar() {
  const flags = {};
  let mensaje = '';

  if (this.required && !this.value) {
    flags.valueMissing = true;
    mensaje = this.i18n.requerido;
  } else if (this.min != null && this.value < this.min) {
    flags.rangeUnderflow = true;
    mensaje = this.i18n.minimo(this.min);
  }

  this.#internals.setValidity(flags, mensaje, this.#anchorEl);
}
```

**Recuerda**: si algún flag es `true`, el mensaje es **obligatorio** o lanza
`TypeError`. Y ahora los mensajes son tuyos: necesitas i18n.

Usa el flag semántico correcto, no `customError` para todo. `valueMissing`,
`rangeOverflow`, etc. permiten al consumidor distinguir el motivo desde
`element.validity`.

## El anchor: el detalle que casi nadie pone

```js
this.#internals.setValidity(flags, mensaje, this.#input);
```

Sin `anchor`, el globo de error nativo del navegador no sabe a qué apuntar dentro de
tu shadow root. Con `anchor`, apunta al control interno correcto.

Requisitos: debe ser un **descendiente shadow-including** del host. Si no,
`NotFoundError`.

Si tu componente tiene varios sub-controles (un rango con dos inputs), pasa como
anchor el que realmente está en error.

## Validación diferida: no grites al usuario mientras escribe

Validar en cada pulsación y mostrar el error inmediatamente es hostil. El patrón
correcto usa el estado de interacción:

```js
#touched = false;

#onBlur()  { this.#touched = true; this.#reflejarEstado(); }
#onInput() { this.#validar(); if (this.#touched) this.#reflejarEstado(); }

#reflejarEstado() {
  const invalido = !this.#internals.validity.valid;
  this.#internals.states.toggle?.('invalido', invalido && this.#touched);
  this.#internals.ariaInvalid = invalido && this.#touched ? 'true' : 'false';
}
```

La plataforma ya tiene la respuesta para esto: **`:user-invalid`**, que solo coincide
tras la interacción del usuario, a diferencia de `:invalid` que coincide desde el
primer render.

```css
/* mal: marca en rojo un campo requerido nada más cargar la página */
mi-input:invalid { border-color: red; }

/* bien */
mi-input:user-invalid { border-color: red; }
```

`:invalid` y `:user-invalid` **funcionan sobre el host** de un FACE automáticamente,
gracias a `setValidity`. Ese es uno de los beneficios que no obtienes con un wrapper
de framework.

Para estilar el **interior** del shadow root según la validez del host, usa
`:host(:user-invalid)`:

```css
:host(:user-invalid) [part='control'] { border-color: var(--color-error); }
```

## Integración con el envío del formulario

```js
form.addEventListener('submit', (e) => {
  if (!form.checkValidity()) {
    e.preventDefault();
    form.querySelector(':invalid')?.focus();
  }
});
```

Un FACE inválido **bloquea el envío nativo** igual que un `<input>` inválido, y
dispara el evento `invalid` sobre el host. Puedes escucharlo:

```js
this.addEventListener('invalid', (e) => {
  e.preventDefault();          // suprime el globo nativo
  this.#mostrarErrorPropio();
});
```

Suprimir el globo nativo y renderizar el error dentro del componente es lo habitual en
un design system, porque el globo del navegador no se puede estilar.

## Novalidate y validación en servidor

`<form novalidate>` desactiva la validación nativa pero **no** desactiva `setValidity`:
`willValidate` pasa a `false` y `checkValidity()` sigue reportando. Útil si validas en
cliente con tu propia UI pero quieres conservar la semántica.

## Checklist

- [ ] ¿Existe un control nativo equivalente? → estrategia A.
- [ ] Si es B, ¿usas flags semánticos y no `customError` para todo?
- [ ] ¿Pasas `anchor` en `setValidity`?
- [ ] ¿Hay mensaje siempre que algún flag es `true`?
- [ ] ¿Reseteas la validez en `formResetCallback`?
- [ ] ¿Usas `:user-invalid` en lugar de `:invalid` para el estilado?
- [ ] ¿Reflejas los atributos de validación del host al control interno?
- [ ] ¿Los mensajes propios están internacionalizados?

## Fuentes

- MDN: `ElementInternals.setValidity`, `:user-invalid`, `ValidityState`
- Rob Levin, "Form-Associated Custom Elements in Practice"
- Filament Group, "Building forms with custom elements"
