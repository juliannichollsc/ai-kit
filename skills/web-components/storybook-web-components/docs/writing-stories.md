# Escribir stories para web components

## CSF3: la forma actual

```ts
import type { Meta, StoryObj } from '@storybook/web-components';
import { html } from 'lit';
import type { UIButton } from '../../components/button/Button';

const meta: Meta<UIButton> = {
  title: 'Containment/Button',
  component: 'ui-button',              // el TAG en string
  tags: ['autodocs'],
  parameters: {
    docs: { description: { component: 'Botón principal del sistema.' } },
  },
};
export default meta;

type Story = StoryObj<UIButton>;

export const Default: Story = {
  args: { variant: 'filled', size: 'md', disabled: false },
  render: (args) => html`
    <ui-button variant=${args.variant} size=${args.size} ?disabled=${args.disabled}>
      Etiqueta
    </ui-button>
  `,
};
```

Puntos clave:

- `component` es el **nombre del tag**, no una clase importada. Es lo que enlaza con la
  entrada del manifiesto.
- El genérico (`Meta<UIButton>`) da autocompletado de `args`.
- `tags: ['autodocs']` genera la página de documentación.

## lit-html: la sintaxis que hay que dominar

Storybook para web components renderiza con `lit-html`. Tres sintaxis de binding y
elegir mal es el error más frecuente:

| Sintaxis | Qué hace | Cuándo |
|---|---|---|
| `attr=${valor}` | Atributo (siempre string) | Strings y números |
| `?attr=${bool}` | Atributo booleano: presente o ausente | **Todos los booleanos** |
| `.prop=${valor}` | Propiedad JS, sin pasar por atributo | Objetos, arrays, funciones |
| `@evento=${fn}` | Listener | Eventos |

### El gotcha de los booleanos

```ts
// MAL: disabled="false" es un atributo presente → el botón está deshabilitado
html`<ui-button disabled=${args.disabled}>`

// BIEN
html`<ui-button ?disabled=${args.disabled}>`
```

En HTML la **presencia** del atributo es lo que cuenta, no su valor. `disabled="false"`
deshabilita.

### El gotcha de los objetos

Un atributo solo transporta strings. Para arrays y objetos hay que usar la propiedad:

```ts
// MAL: llega el string "[object Object]"
html`<ui-select options=${args.options}>`

// BIEN
html`<ui-select .options=${args.options}>`
```

Salvo que tu componente parsee JSON desde el atributo (algunos lo hacen: `@Prop()
options: string | string[]`), en cuyo caso documenta ambas vías.

## Nombres: kebab-case vs camelCase

Un `@Prop() hasCloseButton` genera el atributo `has-close-button`. En los `args`:

- Si el control mapea al **atributo** → `'has-close-button'`.
- Si mapea a la **propiedad** → `hasCloseButton`.

```ts
export const ConCierre: Story = {
  args: { 'has-close-button': true },
  render: (args) => html`<ui-alert ?has-close-button=${args['has-close-button']}>`,
};
```

Herramientas como `@wc-toolkit/storybook-helpers` desambiguan esto por ti y evitan
colisiones cuando el mismo nombre existe como atributo y como propiedad.

## Slots

No hay `args` para slots por defecto; se pasan como contenido de la plantilla:

```ts
export const ConIcono: Story = {
  args: { variant: 'outlined' },
  render: (args) => html`
    <ui-button variant=${args.variant}>
      <ui-icon slot="icon" name="download"></ui-icon>
      Descargar
    </ui-button>
  `,
};
```

Si quieres que el contenido sea configurable, hazlo un arg de texto y documéntalo:

```ts
argTypes: { slotContent: { control: 'text', table: { category: 'slots' } } }
```

Con el helper del wc-toolkit, `template(args, html`<p>contenido</p>`)` acepta el slot
como segundo parámetro.

## Eventos

Para que aparezcan en el panel de Actions:

```ts
const meta: Meta = {
  component: 'ui-button',
  parameters: { actions: { handles: ['buttonClick', 'buttonFocus', 'buttonBlur'] } },
};
```

O explícitamente en el render:

```ts
render: (args) => html`
  <ui-button @buttonClick=${(e: CustomEvent) => console.log('click', e.detail)}>
`,
```

**Importante**: los eventos personalizados deben tener `composed: true` para cruzar el
shadow root. En Stencil, `@Event()` los emite compuestos por defecto.

Los CSS parts, las custom properties, la organización de stories, los decorators y el
tipado de args están en [writing-stories-advanced.md](writing-stories-advanced.md).

## Fuentes

- storybook.js.org/docs — Web Components, CSF3
- lit.dev/docs/templates/expressions — sintaxis de binding
