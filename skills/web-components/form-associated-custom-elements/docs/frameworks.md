# FACE y los frameworks

## La confusión que hay que deshacer

FACE resuelve la integración con **el DOM y el elemento `<form>` nativo**. No resuelve
la integración con el **sistema de formularios de un framework**, que es una capa
propia por encima.

| Capa | Quién la cubre |
|---|---|
| `FormData`, `submit`, `reset`, `:invalid`, `fieldset disabled`, autofill | **FACE** |
| `FormControl`, `ngModel`, `formControlName`, validadores de Angular | **ControlValueAccessor** |
| `v-model` de Vue | Convención de prop + evento |
| `value` / `onChange` controlado de React | Props y eventos |

Conclusión: en Angular **seguirás necesitando un CVA**. Lo que FACE elimina es el
pegamento *nativo* — inputs ocultos en Light DOM, sincronización manual con el
formulario, propagación de `disabled` desde un fieldset, participación en `FormData`.

## Angular

### Qué cambia al adoptar FACE

**Antes** (solo CVA): el componente no existe para el `<form>` nativo. `new
FormData(form)` no lo incluye. `form.reset()` no lo toca. `<fieldset disabled>` no lo
deshabilita.

**Después** (FACE + CVA): las dos cosas funcionan. Angular ve el control por el CVA; el
DOM lo ve por los internals.

### El CVA se simplifica

Con FACE puedes apoyarte en la validez nativa en lugar de duplicarla:

```ts
@Directive({
  selector: 'ui-input',
  host: { '(inputChange)': 'handleChangeEvent($event)' },
  providers: [{ provide: NG_VALUE_ACCESSOR, useExisting: UiInputValueAccessor, multi: true }],
  standalone: false,
})
export class UiInputValueAccessor extends ValueAccessor {
  constructor(el: ElementRef) { super(el); }

  // setDisabledState ya no necesita hacks: el elemento reacciona por sí mismo
  override setDisabledState(isDisabled: boolean) {
    this.el.nativeElement.disabled = isDisabled;
  }
}
```

Y puedes exponer la validez nativa a Angular con un validador puente:

```ts
export const nativeValidityValidator: ValidatorFn = (control) => {
  const el = control.value?.__el as HTMLElement & { validity?: ValidityState };
  if (!el?.validity || el.validity.valid) return null;
  return { native: el.validationMessage };
};
```

En la práctica, lo habitual es dejar la validación en Angular y usar FACE solo para el
comportamiento nativo. Duplicarla en ambos lados genera mensajes contradictorios.

### Recomendación

Mantén el CVA. Añade FACE. **No los pongas a competir**: decide una única fuente de
verdad para la validación (normalmente Angular en apps con reactive forms) y usa
`setValidity` solo para reflejar ese estado hacia el DOM.

## React

React ≥19 pasa correctamente props no-string a custom elements y escucha eventos
personalizados. Con FACE, un control se comporta como un `<input>`:

```jsx
<form onSubmit={e => { e.preventDefault(); console.log(new FormData(e.currentTarget)); }}>
  <mi-input name="correo" required />
  <button>Enviar</button>
</form>
```

Para React <19, un wrapper generado (por ejemplo `@stencil/react-output-target`) sigue
siendo necesario, pero solo por el paso de props/eventos, no por el formulario.

Modo controlado: escucha el evento del componente y escribe la propiedad. Ojo con el
bucle — el `@Watch` del componente publica al formulario, y el `setState` de React
reescribe la propiedad. Compara antes de asignar.

## Vue

`v-model` sobre un custom element funciona si el componente emite el evento esperado.
Con FACE además participa en el formulario nativo.

```vue
<mi-input v-model="correo" name="correo" required />
```

Requiere marcar el tag como custom element en la configuración del compilador:

```js
// vite.config.js
vue({ template: { compilerOptions: { isCustomElement: tag => tag.startsWith('mi-') } } })
```

Sin esto, Vue intenta resolverlo como componente Vue y avisa en consola.

## Lit y vanilla

Aquí FACE brilla porque no hay capa intermedia. El patrón habitual es un **mixin**:

```js
export const FormControlMixin = (Base) => class extends Base {
  static formAssociated = true;

  #internals = this.attachInternals();

  get form()     { return this.#internals.form; }
  get validity() { return this.#internals.validity; }

  firstUpdated() {
    super.firstUpdated?.();
    this.#internals.setFormValue(this.value);
  }

  updated(changed) {
    super.updated?.(changed);
    if (changed.has('value')) this.#internals.setFormValue(this.value);
  }

  formResetCallback() { this.value = this.getAttribute('value') ?? ''; }
  formDisabledCallback(d) { this.disabled = d; }
};
```

```js
class MiInput extends FormControlMixin(LitElement) { }
```

Existe ya resuelto en **`@open-wc/form-control`** (repo `open-wc/form-participation`),
que aporta el `FormControlMixin`, un sistema de validadores declarativos y utilidades
de formulario (`@open-wc/form-helpers`). Si trabajas con Lit, evalúalo antes de
escribir el tuyo.

## Comparativa rápida

| | Sin FACE | Con FACE |
|---|---|---|
| `new FormData(form)` incluye el control | ❌ | ✅ |
| `form.reset()` lo resetea | ❌ | ✅ |
| `<fieldset disabled>` lo deshabilita | ❌ | ✅ |
| `:invalid` / `:user-invalid` sobre el host | ❌ | ✅ |
| Autofill y restauración con botón atrás | ❌ | ✅ |
| Bloquea el envío si es inválido | ❌ | ✅ |
| Funciona con `ngModel` | Requiere CVA | Requiere CVA |
| Funciona con `v-model` | Convención | Convención |

Las seis primeras filas son la razón para adoptarlo. Las dos últimas explican por qué
no elimina los wrappers.

## Fuentes

- MDN: `ElementInternals`
- open-wc/form-participation, `@open-wc/form-control`
- Angular: `ControlValueAccessor`, `NG_VALUE_ACCESSOR`
- custom-elements-everywhere.com
