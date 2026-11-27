# ElementInternals: superficie completa

`attachInternals()` solo puede llamarse **una vez por elemento** y **solo sobre un
custom element autónomo**. Llamarlo dos veces lanza `NotSupportedError`.

```js
class MiControl extends HTMLElement {
  static formAssociated = true;
  #internals = this.attachInternals();   // campo privado: fuera del alcance del consumidor
}
```

Guardar los internals en un campo **privado** (`#internals`) no es cosmético: si lo
expones como propiedad pública, cualquiera puede falsificar la validez de tu control.

## Propiedades de formulario (solo lectura)

| Propiedad | Tipo | Qué devuelve |
|---|---|---|
| `form` | `HTMLFormElement \| null` | El formulario asociado |
| `labels` | `NodeList` | Los `<label>` asociados al host |
| `willValidate` | `boolean` | Si es candidato a validación de restricciones |
| `validity` | `ValidityState` | Objeto de estado de validez |
| `validationMessage` | `string` | El mensaje de error actual |
| `shadowRoot` | `ShadowRoot \| null` | El shadow root del elemento |
| `states` | `CustomStateSet` | Estados personalizados, seleccionables con `:state()` |

`willValidate` es `false` cuando el control está `disabled`, es `readonly`, o está
dentro de un `<fieldset disabled>`. Consúltalo antes de validar a mano.

## Métodos

### setFormValue(value, state?)

```js
internals.setFormValue('texto');            // valor simple
internals.setFormValue(null);               // la clave NO aparece en FormData
internals.setFormValue(file);               // File
internals.setFormValue(formData);           // varias entradas
internals.setFormValue(valor, estado);      // + estado para restauración
```

Tipos aceptados: `string`, `File`, `FormData` o `null`.

**Multivalor** — un control que aporta varias claves al formulario:

```js
const n = this.getAttribute('name');
const entries = new FormData();
entries.append(`${n}-first-name`, this.firstName);
entries.append(`${n}-last-name`,  this.lastName);
internals.setFormValue(entries);
```

**El segundo parámetro `state`** es distinto del valor. El valor se envía; el estado
se guarda para que el navegador pueda restaurar la UI al volver atrás o al
autocompletar. Ejemplo: un date picker envía la fecha, pero guarda además qué vista
(mes/año) tenía abierta.

```js
internals.setFormValue(fecha, `${fecha}#${this.vista}`);
```

Se recupera en `formStateRestoreCallback(state, mode)`.

**`null` vs `''`**: `null` omite la clave del payload (comportamiento de un checkbox
desmarcado). `''` la incluye con valor vacío. Elegir mal cambia el contrato de tu API
con el backend.

### setValidity(flags, message?, anchor?)

```js
internals.setValidity({});                                   // válido
internals.setValidity({ valueMissing: true }, 'Requerido');  // inválido
internals.setValidity({ rangeOverflow: true, stepMismatch: true }, 'Fuera de rango');
internals.setValidity({ badInput: true }, 'Formato inválido', this.inputEl);
```

Flags disponibles (todos `boolean`):

| Flag | Significado |
|---|---|
| `valueMissing` | `required` sin valor |
| `typeMismatch` | No coincide con el tipo (`email`, `url`) |
| `patternMismatch` | No coincide con `pattern` |
| `tooLong` | Excede `maxlength` |
| `tooShort` | No llega a `minlength` |
| `rangeUnderflow` | Menor que `min` |
| `rangeOverflow` | Mayor que `max` |
| `stepMismatch` | No encaja con `step` |
| `badInput` | El navegador no puede convertir la entrada |
| `customError` | Error personalizado |

Reglas duras:

- `{}` (objeto vacío) = **todas las restricciones satisfechas**.
- Si **algún flag es `true`, `message` es obligatorio**. Omitirlo lanza `TypeError`.
- El `anchor` debe ser un **descendiente shadow-including** del elemento; si no,
  `NotFoundError`.
- Si el elemento no tiene `formAssociated = true`, lanza `NotSupportedError`.

El `anchor` es lo que hace que el globo de error nativo del navegador apunte al
`<input>` real dentro de tu shadow root, en vez de al host. Sin él el mensaje aparece
descolocado o no aparece.

### checkValidity() y reportValidity()

- `checkValidity()` → `boolean`, sin efectos visibles. Dispara `invalid` si falla.
- `reportValidity()` → igual, pero además **muestra el mensaje** al usuario y hace
  foco.

Ambos existen ya en `internals`; expónlos en el host para replicar la API nativa.

## ARIA reflection

`ElementInternals` expone más de 50 propiedades ARIA que fijan la semántica **por
defecto** del elemento, sin ensuciar el DOM con atributos:

```js
this.#internals.role = 'checkbox';
this.#internals.ariaChecked = 'false';
this.#internals.ariaRequired = 'true';
```

Propiedades habituales: `role`, `ariaLabel`, `ariaDisabled`, `ariaInvalid`,
`ariaRequired`, `ariaChecked`, `ariaPressed`, `ariaExpanded`, `ariaHidden`,
`ariaValueNow`, `ariaValueMin`, `ariaValueMax`.

Y las de **referencia a elementos**, que son la parte interesante porque **sí cruzan
shadow roots** (los atributos `aria-*` con IDREF no lo hacen):

- `ariaActiveDescendantElement`
- `ariaControlsElements`, `ariaDescribedByElements`, `ariaDetailsElements`
- `ariaErrorMessageElements`, `ariaFlowToElements`
- `ariaLabelledByElements`, `ariaOwnsElements`

```js
// esto NO funcionaría con aria-labelledby entre árboles distintos:
this.#internals.ariaLabelledByElements = [labelEnOtroArbol];
```

**Precaución de soporte**: la reflection ARIA sobre internals tiene soporte desigual
—Firefox va por detrás en `role` y propiedades `aria*`. Trátalo como mejora
progresiva: fija también los atributos ARIA en el DOM interno cuando importe.

Un atributo puesto por el consumidor **siempre gana** sobre el valor de internals; es
el comportamiento correcto (el consumidor puede sobreescribir tu semántica por
defecto).

## Custom states

```js
this.#internals.states.add('cargando');
this.#internals.states.delete('cargando');
this.#internals.states.has('cargando');
```

```css
mi-control:state(cargando) { opacity: .5; }
```

Es la forma estándar de exponer estado interno al CSS del consumidor sin inventar
atributos ni clases. UI5 Web Components lo usa en producción (`:state(overflowed)`).

## Errores frecuentes

1. `attachInternals()` **sin** `static formAssociated = true` → los métodos de
   formulario lanzan `NotSupportedError`.
2. Llamar a `setValidity` con flags `true` y sin mensaje → `TypeError`.
3. Exponer `internals` como propiedad pública → cualquiera puede falsear la validez.
4. Usar `setFormValue('')` donde querías `null` → clave espuria en el payload.
5. Asumir que la ARIA reflection funciona igual en todos los navegadores.

## Fuentes

- MDN: `ElementInternals`, `ElementInternals.setFormValue`, `ElementInternals.setValidity`, `CustomStateSet`
- web.dev: "More capable form controls"
- WebKit blog: "ElementInternals and Form-Associated Custom Elements"
