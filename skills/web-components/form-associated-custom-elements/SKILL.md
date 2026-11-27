---
name: form-associated-custom-elements
description: >
  Hacer que un web component participe en formularios nativos con
  ElementInternals y `formAssociated`, eliminando wrappers como
  ControlValueAccessor de Angular. Cubre setFormValue, setValidity, los cuatro
  callbacks de ciclo de vida, validación, accesibilidad, el decorador
  @AttachInternals de Stencil y las lecciones de retrofits reales en design
  systems.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <componente-de-formulario>
---

# Form-Associated Custom Elements (FACE)

Mapa central de la skill. Cada sección enlaza al documento con el detalle.

## Índice

| Documento | Léelo cuando… |
|---|---|
| [docs/element-internals-api.md](docs/element-internals-api.md) | Necesites la superficie completa de `ElementInternals`: propiedades, métodos, `setFormValue`, `setValidity` |
| [docs/lifecycle.md](docs/lifecycle.md) | Implementes `formAssociatedCallback`, `formResetCallback`, `formDisabledCallback`, `formStateRestoreCallback` |
| [docs/validation.md](docs/validation.md) | Decidas entre delegar en un control nativo interno o implementar la validación tú |
| [docs/accessibility-and-focus.md](docs/accessibility-and-focus.md) | Trates `<label>`, `delegatesFocus`, `tabindex`, ARIA reflection y `:user-invalid` |
| [docs/stencil.md](docs/stencil.md) | Trabajes en Stencil: `formAssociated: true`, `@AttachInternals()`, custom states |
| [docs/frameworks.md](docs/frameworks.md) | Necesites saber qué pasa con Angular (`ControlValueAccessor`), React, Vue |
| [docs/production-lessons.md](docs/production-lessons.md) | Vayas a retrofitear un design system entero: mixin vs herencia, sincronización, valores nulos |

## Qué resuelve

Un `<input>` dentro de un shadow root **es invisible para el `<form>` que lo
contiene**. No aparece en `FormData`, no se resetea, no valida, no se envía. Durante
años la respuesta fue: renderizar inputs ocultos en el Light DOM, o construir un
puente por framework (`ControlValueAccessor` en Angular, `v-model` en Vue…).

FACE elimina eso: el custom element **es** el control de formulario.

## Los tres ingredientes

```js
class MiInput extends HTMLElement {
  static formAssociated = true;              // 1. declararlo

  #internals;
  constructor() {
    super();
    this.#internals = this.attachInternals(); // 2. obtener internals
  }

  set value(v) {
    this.#valor = v;
    this.#internals.setFormValue(v);          // 3. publicar el valor
  }
  get value() { return this.#valor; }
}
customElements.define('mi-input', MiInput);
```

Con eso el elemento ya se envía con el formulario usando su atributo `name`,
responde al reset, y participa en la validación de restricciones.

## Soporte de navegadores

**Baseline widely available desde marzo de 2023.** Chromium, Firefox y Safari 16.4+.
Ya no necesitas polyfill.

Matiz: **el ARIA reflection de `ElementInternals` no tiene el mismo soporte** que la
parte de formularios. Firefox soporta `attachInternals` y `formAssociated` pero su
soporte de `role` y propiedades `aria*` sobre internals va por detrás. No asumas
paridad — ver [docs/accessibility-and-focus.md](docs/accessibility-and-focus.md).

```js
const soportado =
  'ElementInternals' in window &&
  'setFormValue' in window.ElementInternals.prototype;
```

## Las cuatro reglas que evitan el 90% de los bugs

**1. Publica el valor en el primer render, no solo al interactuar.**
Si el valor llega por propiedad (formulario precargado) y solo llamas a
`setFormValue()` en el manejador de eventos, ese dato **no se envía** hasta que el
usuario toque el campo. Llama a `setFormValue()` también en el primer ciclo de vida
tras el render.

**2. Cubre también los cambios programáticos.**
Los manejadores de eventos cubren al usuario. El resto —código de test, componentes
padre, modo controlado— pasa por el ciclo de actualización. Sincroniza ahí también.

**3. `null` borra la clave del payload.**
Para checkbox y toggle, `setFormValue(null)` hace que la clave **no aparezca** en el
`FormData`, que es exactamente el comportamiento de un checkbox nativo desmarcado.
Pasar `''` no es lo mismo: la clave aparece vacía.

**4. Prefiere un mixin a una clase base.**
JavaScript solo tiene herencia simple. Si conviertes tu control en `extends
FormControlBase`, cualquier componente que ya extienda otra cosa se queda fuera. Un
mixin (`FormControlMixin(LitElement)`) se compone. Ver
[docs/production-lessons.md](docs/production-lessons.md).

## Superficie pública que debe exponer un control

Para que se comporte como un control nativo, replica su API:

```js
get form()              { return this.#internals.form; }
get name()              { return this.getAttribute('name'); }
get type()              { return this.localName; }
get validity()          { return this.#internals.validity; }
get validationMessage() { return this.#internals.validationMessage; }
get willValidate()      { return this.#internals.willValidate; }
checkValidity()         { return this.#internals.checkValidity(); }
reportValidity()        { return this.#internals.reportValidity(); }
```

## Decisión: ¿FACE o wrapper de framework?

| Situación | Recomendación |
|---|---|
| Design system agnóstico consumido por varios frameworks | **FACE** — un solo mecanismo para todos |
| Solo Angular, y ya tienes CVAs funcionando | FACE reduce código, pero no es urgente |
| Necesitas `FormData`, reset y validación nativos | **FACE**, no hay alternativa limpia |
| Control compuesto que gestiona varios sub-controles | Revisa: quizá no debe ser un solo control |
| Soporte de navegadores anteriores a 2023 | Wrapper por framework |

Angular sigue necesitando un `ControlValueAccessor` para integrarse con
`FormControl`/`ngModel`, porque son APIs propias del framework, no del DOM. Lo que
FACE elimina es el pegamento **nativo** (inputs ocultos, sincronización manual con el
`<form>`). Detalle en [docs/frameworks.md](docs/frameworks.md).

## Glosario

| Término | Significado |
|---|---|
| **FACE** | Form-Associated Custom Element |
| **`ElementInternals`** | Objeto que devuelve `attachInternals()`; da acceso a formulario, validez y ARIA |
| **`setFormValue(value, state?)`** | Publica el valor de envío; `state` guarda estado para restauración |
| **`setValidity(flags, message?, anchor?)`** | Fija la validez; `{}` significa válido |
| **`ValidityStateFlags`** | `valueMissing`, `typeMismatch`, `patternMismatch`, `tooLong`, `tooShort`, `rangeUnderflow`, `rangeOverflow`, `stepMismatch`, `badInput`, `customError` |
| **anchor** | Elemento (descendiente shadow-including) donde el navegador muestra el error |
| **`delegatesFocus`** | Opción de `attachShadow` que reenvía el foco al primer focusable interno |
| **Custom states** | `internals.states` — estados propios seleccionables con `:state(nombre)` |

## Fuentes

- MDN: `ElementInternals`, `setFormValue`, `setValidity`, `ShadowRoot.delegatesFocus`
- web.dev: "More capable form controls"
- WebKit blog: "ElementInternals and Form-Associated Custom Elements"
- stenciljs.com/docs/form-associated
- open-wc/form-participation (`@open-wc/form-control`)
- Rob Levin, "Form-Associated Custom Elements in Practice" (2026)
