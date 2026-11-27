# Gotchas: cuando algo no funciona

Ordenados por frecuencia real.

## La story renderiza pero el componente está vacío

**Causa**: los custom elements no están registrados. El navegador trata `<ui-button>`
como un elemento desconocido inline y no lanza ningún error.

**Diagnóstico**:

```js
customElements.get('ui-button');   // undefined → no está registrado
```

**Solución**: en `preview.ts`, antes de nada:

```ts
import { defineCustomElements } from '../loader/index.js';
defineCustomElements();
```

## El componente aparece pero sus hijos no

**Causa**: componentes anidados sin registrar. Si `ui-select` renderiza `ui-input` y
`ui-checkbox` por dentro, registrar solo `ui-select` deja huecos.

El plugin de Stencil registra el componente de `component`, pero **avisa
explícitamente** de que las dependencias las tienes que garantizar tú.

**Solución**: `defineCustomElements()` global, que registra todo el paquete.

## `disabled` siempre activo

```ts
html`<ui-button disabled=${args.disabled}>`   // MAL
```

`disabled="false"` es un atributo presente → deshabilitado. En HTML cuenta la
presencia, no el valor.

```ts
html`<ui-button ?disabled=${args.disabled}>`  // BIEN
```

## Un objeto llega como "[object Object]"

Los atributos solo transportan strings.

```ts
html`<ui-select options=${args.options}>`     // MAL
html`<ui-select .options=${args.options}>`    // BIEN — binding de propiedad
```

## Los controles salen como texto libre en vez de select

**Causa**: el tipo union no llegó al manifiesto, o llegó como alias sin expandir.

**Solución**: anota `@type` explícito en el JSDoc.

```tsx
/**
 * @type {'filled' | 'outlined' | 'text'}
 */
@Prop() variant: ButtonVariant = 'filled';
```

En Stencil, además, los tipos de props booleanas se pierden a veces al pasar a la
sección de atributos: necesitas un plugin de enriquecimiento. Ver
[custom-elements-manifest.md](custom-elements-manifest.md).

## La tabla de API está desactualizada

**Causa**: el manifiesto no se ha regenerado.

**Solución**: `prestorybook` que regenere, y el reloader del wc-toolkit para el
desarrollo:

```ts
presets: [storybookHelpersReloader({ path: '../custom-elements.json' })],
```

## Los estilos no se aplican

Tres causas distintas:

1. **Falta el `globalStyle`**. Impórtalo en `preview.ts`
   (`import '../dist/lib/lib.css'`).
2. **`staticDirs` apunta a un directorio inexistente** porque no has compilado.
   Encadena el build.
3. **Estás intentando estilar dentro del shadow root desde fuera**. No se puede con
   CSS plano; usa `::part()` o custom properties. Es el comportamiento correcto, no un
   fallo de Storybook.

## Las fuentes no cargan

Los `@font-face` deben estar en el documento, no dentro del shadow root. Usa
`preview-head.html`:

```html
<link rel="stylesheet" href="/assets/fonts/fonts.css" />
```

Y asegúrate de que `staticDirs` sirve el directorio de las fuentes.

## `within(canvasElement)` no encuentra nada

**Causa**: el contenido está en el shadow root; Testing Library consulta el Light DOM.

```ts
const root = canvasElement.querySelector('ui-select')!.shadowRoot!;
const btn = root.querySelector('[part="control"]');
```

Ver [testing.md](testing.md).

## Los eventos no llegan al panel de Actions

Dos causas:

1. El evento no es `composed` y no cruza el shadow root.
2. No está declarado: `parameters: { actions: { handles: ['buttonClick'] } }`.

## `autodocs` no genera nada

Falta `tags: ['autodocs']` en el `meta`, o falta el manifiesto. La página de
documentación se compone de la descripción del componente (del JSDoc de la clase, vía
manifiesto) más las stories.

## La play function no corre en la página de Docs

Es comportamiento conocido: las `play` functions se ejecutan en la vista de story, no
siempre en la de Docs. No es un fallo de tu código.

## Colisión de nombres entre atributo y propiedad

`hasCloseButton` (propiedad) y `has-close-button` (atributo) son la misma cosa vista de
dos formas, y Storybook puede mostrar dos controles.

**Solución**: `@wc-toolkit/storybook-helpers` desambigua automáticamente. A mano,
excluye una de las dos categorías en `argTypes`.

## Kebab-case vs camelCase en args

Si el control mapea al atributo, la clave del `arg` va en kebab-case:

```ts
args: { 'has-close-button': true }
render: (args) => html`<ui-alert ?has-close-button=${args['has-close-button']}>`
```

## Los estilos de una story contaminan a otra

Un `<style>` dentro del `render` es global. Con
`setStorybookHelpersConfig({ useScopedStyles: true })` el helper envuelve el CSS en
bloques `@scope` con un `data-story`, e inyecta y retira los estilos por story.

A mano: usa estilos inline en el elemento en lugar de un `<style>` suelto.

## Funciona en Storybook pero falla en producción

Suele ser lógica en el ciclo de vida equivocado. Storybook renderiza siempre en
cliente; una app con SSR no. Si tocas `window` o el DOM en un hook que corre antes del
render, Storybook lo perdona y el SSR no.

Comprueba: en Stencil, nada de DOM en `componentWillLoad`; en Lit, nada en el
constructor.

## Storybook arranca pero `dist` está vacío

`nx build`/`stencil build` no se ha ejecutado. `staticDirs: ['../dist']` sirve un
directorio vacío sin quejarse. Encadénalo con `prestorybook`.

## Checklist de diagnóstico

1. ¿`customElements.get('mi-tag')` devuelve algo?
2. ¿Existe `custom-elements.json` y es reciente?
3. ¿`setCustomElementsManifest` está llamado en `preview`?
4. ¿Compilaste antes de arrancar Storybook?
5. ¿Los booleanos usan `?attr=`?
6. ¿Los objetos usan `.prop=`?
7. ¿El `globalStyle` está importado?
8. ¿El componente anidado está registrado?

## Fuentes

- storybook.js.org/docs — Web Components, troubleshooting
- lit.dev/docs/templates/expressions
- stenciljs.com/docs/storybook
- wc-toolkit.com/integrations/storybook
