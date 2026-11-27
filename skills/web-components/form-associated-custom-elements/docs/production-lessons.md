# Lecciones de retrofits reales

Destiladas de casos documentados de conversión de design systems completos a
form-associated custom elements (notablemente el retrofit de AgnosticUI, 2026), y de
los issues abiertos en librerías como UI5 Web Components al plantearse la migración.

## 1. Mixin, no clase base

**El problema.** Lo obvio es `class AgFormControl extends LitElement` y que todos los
controles hereden de ahí. JavaScript solo permite **herencia simple**: en cuanto un
componente necesita extender otra cosa (una clase base de tu propio sistema, un
`ScopedElementsMixin`, un `LocalizeMixin`), se queda fuera.

**La solución.** Un mixin. Se compone sin límite y mantiene el código DRY:

```js
class MiCombobox extends FormControlMixin(LocalizeMixin(LitElement)) {}
```

Aplica igual en Stencil, aunque allí la vía natural es el decorador
`@AttachInternals()` y no la herencia — el problema no se presenta.

## 2. La sincronización en el primer render no es negociable

> "Every component must call `setFormValue()` in `firstUpdated()`. Without this, a
> pre-filled form where the value is set via a property will not register its data
> until a user interacts with it."

Es el bug más caro de este patrón porque **no se ve en desarrollo**: tú pruebas
escribiendo en el campo, y funciona. Falla en producción con formularios de edición
precargados, que envían el campo vacío.

```js
firstUpdated() { this.#internals.setFormValue(this.value); }   // Lit
componentWillLoad() { this.internals.setFormValue(this.value); } // Stencil
```

## 3. Cubre los cambios programáticos, no solo los eventos

Los manejadores de eventos cubren al usuario. El resto —código de test, componentes
padre, modo controlado de React, `patchValue` de Angular— pasa por el ciclo de
actualización.

```js
updated(changed) {                        // Lit
  if (changed.has('value')) this.#internals.setFormValue(this.value);
}
```

```tsx
@Watch('value')                           // Stencil
onValueChange(v: string) { this.internals.setFormValue(v); }
```

Regla mental: **hay dos caminos hacia el valor** (usuario y programa) y ambos deben
publicar.

## 4. Semántica de `null` en checkbox y toggle

```js
this.#internals.setFormValue(this.checked ? this.value ?? 'on' : null);
```

`null` hace que la clave **no aparezca** en el `FormData` — exactamente como un
checkbox nativo desmarcado. Si pasas `''`, la clave aparece vacía y el backend recibe
un contrato distinto al que espera.

Vale la pena escribirlo como test: `expect([...fd.keys()]).not.toContain('acepto')`.

## 5. Decide pronto la estrategia de validación

Mezclar las dos estrategias (delegar en el control nativo interno vs. implementar los
flags a mano) dentro del mismo design system produce comportamiento inconsistente:
mensajes en el idioma del navegador en unos campos y en el tuyo en otros.

Elige una regla y documéntala: *"si existe un control nativo equivalente, delegamos;
si no, validamos nosotros con mensajes i18n"*. Ver [validation.md](validation.md).

## 6. Convivencia durante la migración

No conviertas los 20 componentes de golpe. FACE es **aditivo**: un componente
convertido sigue funcionando con los wrappers de framework existentes.

Orden recomendado:

1. El control más simple (`input` de texto) — valida el patrón completo.
2. Los booleanos (`checkbox`, `toggle`) — obligan a resolver la semántica de `null`.
3. Los compuestos (`select`, `combobox`, `radio-group`) — obligan a resolver
   validación propia y foco.
4. El resto, ya mecánico.

## 7. Radio groups: repensar la unidad

Un grupo de radios **no son N controles**, es **un control con N opciones**. Intentar
que cada `<mi-radio>` sea un FACE independiente lleva a un laberinto: hay que
coordinar la exclusividad, el nombre compartido y la validación entre hermanos que no
se conocen.

El patrón que funciona: el **grupo** es el form-associated (`<mi-radio-group
name="plan">`), y los hijos son presentación. Coincide con la recomendación de tratar
un conjunto de radios como un único componente.

## 8. Qué probar

`newSpecPage` de Stencil y jsdom **no simulan un `<form>` real**. La validación
form-associated se prueba en navegador.

Test mínimo por control:

```js
it('participa en FormData', async () => {
  const form = await fixture(html`<form><mi-input name="a" value="x"></mi-input></form>`);
  expect(new FormData(form).get('a')).to.equal('x');       // sin interacción previa
});

it('se resetea', async () => {
  form.reset();
  expect(control.value).to.equal('');
  expect(control.validity.valid).to.be.true;
});

it('hereda disabled del fieldset', async () => {
  fieldset.disabled = true;
  expect(control.matches(':disabled')).to.be.true;
});

it('bloquea el envío si es inválido', () => {
  expect(form.checkValidity()).to.be.false;
});
```

El primero es el que caza el bug de la lección 2.

## 9. Documenta el contrato en el manifiesto

Al convertir un control a FACE cambian cosas observables por el consumidor: aparece en
`FormData`, responde a `reset`, hereda `disabled`, matchea `:user-invalid`. Eso es
**API pública nueva**. Si generas un Custom Elements Manifest, los custom states y las
propiedades quedan documentados automáticamente; si no, escríbelo a mano.

## 10. No expongas los internals

```js
#internals = this.attachInternals();     // privado
```

Si lo publicas como `this.internals`, cualquier consumidor puede llamar a
`setValidity({})` y falsear la validez de tu control. En Stencil el decorador crea una
propiedad de clase; márcala como interna en la documentación aunque técnicamente sea
accesible.

## Anti-patrones

| Anti-patrón | Por qué falla |
|---|---|
| `setFormValue` solo en el handler de evento | Formularios precargados envían vacío |
| Clase base en lugar de mixin | Bloquea componentes que ya extienden otra cosa |
| `''` en lugar de `null` para booleanos desmarcados | Cambia el payload |
| `customError` para todos los errores | El consumidor no puede distinguir el motivo |
| `setValidity` sin `anchor` | El globo de error no apunta a nada dentro del shadow root |
| Validar un control deshabilitado | Bloquea el envío sin motivo visible |
| Validación duplicada en FACE y en el framework | Mensajes contradictorios |
| Radios individuales como FACE | Coordinación imposible entre hermanos |
| Probar solo con `newSpecPage` | No existe formulario real; los bugs pasan |

## Fuentes

- Rob Levin, "Form-Associated Custom Elements in Practice" (Frontend Masters / Master.dev, 2026)
- web-standards.dev, resumen del anterior (2026-03)
- UI5/webcomponents issue #7853 — modernizar el soporte de formularios con ElementInternals
- open-wc/form-participation
- Filament Group, "Building forms with custom elements"
