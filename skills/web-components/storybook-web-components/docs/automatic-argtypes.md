# argTypes automáticos: dejar de escribirlos a mano

El objetivo: que esto…

```ts
argTypes: {
  variant: {
    control: 'select',
    options: ['filled', 'outlined', 'text'],
    description: 'Variante visual del botón',
    table: { type: { summary: 'ButtonVariant' }, defaultValue: { summary: 'filled' } },
  },
  // …y otras 30 props
}
```

…se genere solo desde el JSDoc del componente. Hay tres niveles.

## Nivel 1 — el manifiesto, sin más

Con `setCustomElementsManifest(manifest)` en el preview, Storybook ya genera la **tabla
de API** (props, eventos, slots, parts, CSS vars) y asigna controles a los tipos
básicos (`boolean` → toggle, `number` → numérico, `string` → texto).

Lo que **no** hace bien por sí solo: los tipos union. `'filled' | 'outlined' | 'text'`
suele acabar como campo de texto libre en vez de un `select`.

## Nivel 2 — `@wc-toolkit/storybook-helpers`

Resuelve el nivel 1 y además desambigua atributos, propiedades, eventos, slots, CSS
parts y custom properties.

```bash
npm i -D @wc-toolkit/storybook-helpers
```

`.storybook/preview.ts`

```ts
import { setCustomElementsManifest } from '@storybook/web-components-vite';
import { setStorybookHelpersConfig } from '@wc-toolkit/storybook-helpers';
import manifest from '../custom-elements.json' with { type: 'json' };

setCustomElementsManifest(manifest);
setStorybookHelpersConfig({ useScopedStyles: true });
```

En la story:

```ts
import { getStorybookHelpers } from '@wc-toolkit/storybook-helpers';
import type { UIButton } from '../../components/button/Button';

const { args, argTypes, template } = getStorybookHelpers<UIButton>('ui-button');

const meta: Meta<UIButton> = {
  title: 'Containment/Button',
  component: 'ui-button',
  args,
  argTypes,
  render: (args) => template(args),
};
export default meta;
```

Devuelve `args` (valores por defecto de props, atributos, slots, CSS props y parts),
`argTypes` (controles por categoría), `template` (render con binding bidireccional) y
`logEvent` (registrar eventos en Actions a mano).

Opciones por story:

```ts
getStorybookHelpers<UIButton>('ui-button', {
  excludeCategories: ['methods', 'cssStates'],
  setComponentVariable: true,     // expone `component` global para depurar
});
```

Categorías excluibles: `attributes`, `properties`, `slots`, `cssProps`, `cssParts`,
`cssStates`, `methods`, `events`.

**Controles de CSS custom properties**: si el manifiesto trae hints de tipo, elige el
control adecuado.

```scss
/**
 * @cssprop {<color>} [--ui-card-border-color=#ccc] - Color del borde
 * @cssprop {<number>} [--ui-card-elevation=1] - Nivel de elevación
 */
```

`{<color>}` o un nombre que contenga *color* → selector de color. `{<number>}` o
`{<integer>}` → numérico. El resto → texto.

**CSS parts como controles**:

```ts
export const EstiloDePart: Story = {
  args: { 'root-part': 'border-radius: 999px; background: rebeccapurple;' },
};
```

**Estilos con ámbito por story** (`useScopedStyles: true`): envuelve el CSS en bloques
`@scope` con un `data-story` para que una story no contamine a otra. Útil cuando
demuestras temas distintos en el mismo componente.

## Nivel 3 — enhancer propio

Cuando quieres control total, o el manifiesto de tu generador tiene particularidades.
Storybook permite un `argTypesEnhancers`:

```js
// .storybook/enhance-arg-types.js
import manifest from '../custom-elements.json';

export const enhanceArgTypes = (context) => {
  const tag = context.component;
  const decl = manifest.modules
    .flatMap(m => m.declarations ?? [])
    .find(d => d.tagName === tag);

  if (!decl) return context.argTypes;

  const argTypes = { ...context.argTypes };

  for (const member of decl.members ?? []) {
    if (member.kind !== 'field' || member.privacy === 'private') continue;

    const name = member.name;
    const text = member.type?.text ?? '';
    argTypes[name] ??= {};
    argTypes[name].description = member.description;
    argTypes[name].table = {
      type: { summary: text },
      defaultValue: { summary: member.default },
      category: 'properties',
    };

    if (text.includes('|')) {
      const options = text.split('|').map(v => v.trim().replace(/['"]/g, ''));
      argTypes[name].options = options;
      argTypes[name].control = { type: options.length <= 3 ? 'inline-radio' : 'select' };
    } else if (text === 'boolean') {
      argTypes[name].control = { type: 'boolean' };
    } else if (text === 'number') {
      argTypes[name].control = { type: 'number' };
    } else {
      argTypes[name].control = { type: 'text' };
    }
  }

  return argTypes;
};
```

```js
// .storybook/preview.js
import { enhanceArgTypes } from './enhance-arg-types.js';
export default { argTypesEnhancers: [enhanceArgTypes] };
```

La heurística **≤3 opciones → `inline-radio`, >3 → `select`** es convención práctica.

## El JSDoc necesario

En Stencil, la anotación `@type` explícita es lo que hace que el tipo union llegue al
manifiesto de forma fiable:

```tsx
/**
 * Variante visual del botón.
 * @type {'filled' | 'outlined' | 'text'}
 * @default 'filled'
 */
@Prop() variant: ButtonVariant = 'filled';
```

Sin `@type`, el analizador puede resolver `ButtonVariant` al alias en lugar de a la
unión expandida, y pierdes las opciones del control.

## Comparativa

| | Manual | Manifiesto | wc-toolkit | Enhancer propio |
|---|---|---|---|---|
| Esfuerzo inicial | bajo | medio | medio | alto |
| Mantenimiento | **alto** | bajo | **nulo** | bajo |
| Se desincroniza | sí | no | no | no |
| Tipos union como select | sí (a mano) | no | sí | sí |
| Slots, parts, CSS vars | no | tabla | **controles** | según implementes |
| Dependencia externa | no | no | sí | no |

Para un design system con más de 10 componentes el manual deja de ser viable: cada prop
nueva exige tocar dos sitios y nadie se acuerda del segundo.

## Fuentes

- wc-toolkit.com/integrations/storybook
- storybook.js.org/docs — `argTypes`, `argTypesEnhancers`
- Michael Kühnel, "Stencil and Storybook — argTypes from JSDoc comments" (2025)
