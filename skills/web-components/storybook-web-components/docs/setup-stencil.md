# Setup en un proyecto Stencil

Hay dos caminos. Ambos funcionan; difieren en quién arranca el compilador.

## Camino A — `@storybook/web-components-vite` (el habitual)

Storybook consume el **build ya compilado** de Stencil. Es el montaje más común en
design systems que ya tienen su pipeline.

```bash
npm i -D storybook @storybook/web-components @storybook/web-components-vite @storybook/addon-a11y
```

`.storybook/main.ts`

```ts
import type { StorybookConfig } from '@storybook/web-components-vite';

const config: StorybookConfig = {
  stories: ['../src/components/**/*.stories.@(ts|tsx|js|mdx)'],
  addons: ['@storybook/addon-links', '@storybook/addon-a11y'],
  framework: { name: '@storybook/web-components-vite', options: {} },
  staticDirs: ['../dist'],          // sirve los bundles compilados
  typescript: { check: false },
};
export default config;
```

`.storybook/preview.ts`

```ts
import { setCustomElementsManifest } from '@storybook/web-components-vite';
import manifest from '../custom-elements.json' with { type: 'json' };
import '../dist/mi-libreria/mi-libreria.css';        // globalStyle compilado

// registra los elementos: por loader…
import { defineCustomElements } from '../loader/index.js';
defineCustomElements();

setCustomElementsManifest(manifest);

export default {
  parameters: { controls: { expanded: true } },
};
```

**Requisito duro**: hay que compilar antes. `staticDirs: ['../dist']` sirve un
directorio que no existe hasta que corras el build. Encadénalo:

```json
{ "scripts": { "prestorybook": "npm run build", "storybook": "storybook dev -p 6006" } }
```

### Registro por script inyectado

Alternativa al loader, útil si quieres el bundle ESM real:

```ts
const s = document.createElement('script');
s.type = 'module';
s.src = '/mi-libreria/mi-libreria.esm.js';
document.head.appendChild(s);
```

Menos determinista que `defineCustomElements()` (no puedes esperar a que resuelva), pero
reproduce exactamente lo que hará el consumidor.

## Camino B — `@stencil/storybook-plugin` (oficial)

Storybook arranca el compilador de Stencil. Integración más estrecha.

```bash
npm i -D storybook @storybook/addon-links @stencil/storybook-plugin @stencil/core
```

`.storybook/main.ts`

```ts
export default {
  stories: ['../src/**/*.stories.@(js|jsx|ts|tsx)'],
  addons: ['@storybook/addon-links'],
  framework: { name: '@stencil/storybook-plugin' },
};
```

`.storybook/preview.tsx`

```tsx
import { defineCustomElements } from '../loader/index.js';
import { setCustomElementsManifest } from '@stencil/storybook-plugin';
import customElements from '../custom-elements.json';

defineCustomElements();
setCustomElementsManifest(customElements);
```

Con esto Storybook genera automáticamente la documentación de props con sus
descripciones, asigna controles a los tipos básicos y muestra métodos, eventos, slots,
shadow parts y CSS custom properties.

**Caveat documentado**: el plugin registra el componente indicado en `component`, pero
si ese componente **anida otros** tienes que asegurarte tú de que estén disponibles —
de ahí el `defineCustomElements()` global en el preview.

## El manifiesto

Cualquiera de los dos caminos necesita el CEM. En Stencil ≥ 4.42:

```ts
// stencil.config.ts
outputTargets: [
  { type: 'docs-custom-elements-manifest', file: './custom-elements.json' },
  // …tus otros targets
]
```

En versiones anteriores, o si necesitas plugins de enriquecimiento, usa
`@custom-elements-manifest/analyzer` con `stencil: true`. Ver
[custom-elements-manifest.md](custom-elements-manifest.md).

## Estilos globales

Los componentes con `shadow: true` no heredan estilos del documento salvo las
custom properties. Pero tu `globalStyle` (tokens, reset, fuentes) sí hace falta:

```ts
// preview.ts
import '../dist/mi-libreria/mi-libreria.css';
```

O con `preview-head.html` si necesitas fuentes u hojas externas:

```html
<link rel="stylesheet" href="/assets/fonts/fonts.css" />
```

## Modo oscuro y temas

Si tu theming es por custom properties (lo habitual), un decorator global basta:

```ts
// preview.ts
export const globalTypes = {
  theme: { defaultValue: 'light', toolbar: { items: ['light', 'dark'] } },
};

export const decorators = [
  (story, context) => {
    document.documentElement.dataset.theme = context.globals.theme;
    return story();
  },
];
```

Con `@storybook/addon-themes` puedes usar `withThemeByClassName` / `withThemeByDataAttribute`
en lugar de manipular el DOM a mano.

## Dev loop recomendado

Tres procesos en paralelo:

```bash
npm run build:styles:watch     # Tailwind/SCSS → CSS
npx stencil build --watch      # componentes + manifiesto
npm run storybook              # Storybook con HMR
```

Con el reloader del wc-toolkit apuntando al manifiesto, un cambio en una prop se
refleja en los controles sin reiniciar.

## Checklist del setup

- [ ] El build de Stencil corre **antes** que Storybook.
- [ ] `docs-custom-elements-manifest` (o el analyzer) genera `custom-elements.json`.
- [ ] `custom-elements.json` está en `.gitignore`.
- [ ] `preview` registra los elementos (`defineCustomElements`) **y** el manifiesto.
- [ ] El `globalStyle` compilado se importa en `preview`.
- [ ] `controls: { expanded: true }` para ver las descripciones.
- [ ] `addon-a11y` instalado.
- [ ] Los componentes anidados están registrados.

## Fuentes

- stenciljs.com/docs/storybook
- stenciljs.com/docs/docs-custom-elements-manifest
- storybook.js.org/docs — Web Components
- wc-toolkit.com/integrations/storybook
