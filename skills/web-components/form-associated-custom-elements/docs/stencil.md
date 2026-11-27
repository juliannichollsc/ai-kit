# FACE en Stencil

Soporte nativo desde **Stencil v4.5.0**.

## Configuración

```tsx
import { Component, Prop, State, AttachInternals, h } from '@stencil/core';

@Component({
  tag: 'ui-input',
  styleUrl: './Input.scss',
  shadow: true,
  formAssociated: true,          // ← activa el modo form-associated
})
export class UIInput {
  @AttachInternals() internals: ElementInternals;   // ← inyecta los internals
}
```

`@AttachInternals()` llama a `attachInternals()` por ti en el momento correcto del
ciclo de compilación, y funciona tanto en el build lazy (`dist`) como en
`dist-custom-elements`.

## Componente completo

```tsx
@Component({ tag: 'ui-input', shadow: true, formAssociated: true })
export class UIInput {
  @AttachInternals() internals: ElementInternals;

  @Prop() name: string;
  @Prop() required = false;
  @Prop({ mutable: true }) value: string = '';

  @State() touched = false;

  private inputEl?: HTMLInputElement;

  componentWillLoad() {
    this.internals.setFormValue(this.value);   // publicar en el primer ciclo
    this.validar();
  }

  @Watch('value')
  onValueChange(nuevo: string) {
    this.internals.setFormValue(nuevo);        // cubre cambios programáticos
    this.validar();
  }

  private handleInput = (e: Event) => {
    this.value = (e.target as HTMLInputElement).value;   // @Watch hace el resto
  };

  private validar() {
    if (!this.el.matches(':disabled') && this.required && !this.value) {
      this.internals.setValidity({ valueMissing: true }, 'Este campo es obligatorio', this.inputEl);
    } else {
      this.internals.setValidity({});
    }
  }

  formResetCallback() {
    this.value = '';
    this.internals.setValidity({});
    this.touched = false;
  }

  formDisabledCallback(disabled: boolean) {
    if (this.inputEl) this.inputEl.disabled = disabled;
  }

  formStateRestoreCallback(state: string) {
    this.value = state;
  }

  render() {
    return (
      <input
        ref={el => (this.inputEl = el)}
        value={this.value}
        onInput={this.handleInput}
        onBlur={() => (this.touched = true)}
      />
    );
  }
}
```

## El patrón `@Prop({ mutable: true }) value` + `@Watch`

Es la clave para que funcione en todos los caminos:

- El usuario teclea → `handleInput` asigna `this.value` → `@Watch` publica.
- El consumidor asigna `el.value = 'x'` → `@Watch` publica.
- Un framework escribe la propiedad → `@Watch` publica.
- El primer render con valor precargado → `componentWillLoad` publica.

Sin el `@Watch`, un valor asignado programáticamente **no llega al formulario** hasta
que el usuario interactúe. Es el bug número uno de este patrón.

## Los callbacks en Stencil

Se declaran como métodos normales de la clase. Stencil los reconoce:

```tsx
formAssociatedCallback(form: HTMLFormElement) { }
formDisabledCallback(disabled: boolean) { }
formResetCallback() { }
formStateRestoreCallback(state: string, mode: 'restore' | 'autocomplete') { }
```

## Custom states con @AttachInternals

Stencil permite declarar estados personalizados en el propio decorador, con
descripción, y los recoge en la documentación generada:

```tsx
@AttachInternals({
  states: {
    archived: false,   /** Si el elemento tiene más de 6 meses */
    loading: false,
  },
}) internals!: ElementInternals;
```

```scss
:host(:state(loading)) { cursor: progress; }
```

```tsx
this.internals.states.add('loading');
this.internals.states.delete('loading');
```

Estos estados aparecen en el Custom Elements Manifest si usas el output target
`docs-custom-elements-manifest` (Stencil v4.42+).

## Migrar de ControlValueAccessor a FACE

Si vienes de un design system con wrappers de Angular:

1. **No borres el CVA todavía.** FACE y CVA pueden convivir: FACE aporta el
   comportamiento nativo (`FormData`, reset, validación, `fieldset disabled`), el CVA
   sigue siendo el puente con `FormControl`/`ngModel`.
2. Añade `formAssociated: true` y `@AttachInternals()` al componente Stencil.
3. Publica el valor en `componentWillLoad` y en el `@Watch` de `value`.
4. Implementa `formResetCallback` y `formDisabledCallback`.
5. Verifica con un `<form>` plano: `new FormData(form)` debe contener tu campo.
6. Solo entonces valora simplificar el CVA — ver [frameworks.md](frameworks.md).

## Verificación rápida

```html
<form id="f">
  <ui-input name="correo" required></ui-input>
  <button>Enviar</button>
</form>
<script>
  f.addEventListener('submit', e => {
    e.preventDefault();
    console.log([...new FormData(f).entries()]);   // debe incluir ['correo', '…']
  });
</script>
```

Si el array sale vacío, no estás llamando a `setFormValue`, o falta
`formAssociated: true`, o el elemento no tiene atributo `name`.

## Caveats de Stencil

- El decorador `@AttachInternals()` **requiere `shadow: true`** para que el anchor de
  validación pueda ser un descendiente shadow-including.
- En modo `scoped` (sin Shadow DOM real) el comportamiento no es equivalente.
- Si usas `dist-custom-elements` con `externalRuntime`, comprueba que los callbacks se
  registran; el build lazy y el de custom elements toman caminos distintos.
- Los specs con `newSpecPage` no simulan un `<form>` real: la validación
  form-associated se prueba mejor en test de navegador (e2e) que en spec.

## Fuentes

- stenciljs.com/docs/form-associated
- stenciljs.com/docs/docs-custom-elements-manifest
- MDN: `ElementInternals`
