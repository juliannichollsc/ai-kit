---
name: storybook-web-components
description: >
  Montar y explotar Storybook para web components (Stencil, Lit, vanilla):
  Custom Elements Manifest como fuente de verdad de la documentación, argTypes
  automáticos en vez de escritos a mano, CSF3 con lit-html, controles para
  atributos/propiedades/slots/CSS parts, y testing de accesibilidad,
  interacción y regresión visual.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <componente-o-setup>
---

# Storybook para Web Components

Mapa central de la skill. Cada sección enlaza al documento con el detalle.

## Índice

| Documento | Léelo cuando… |
|---|---|
| [docs/custom-elements-manifest.md](docs/custom-elements-manifest.md) | Quieras dejar de escribir `argTypes` a mano — el CEM es la pieza clave de todo |
| [docs/setup-stencil.md](docs/setup-stencil.md) | Trabajes en Stencil: `@stencil/storybook-plugin`, `docs-custom-elements-manifest`, o el setup con `web-components-vite` |
| [docs/writing-stories.md](docs/writing-stories.md) | Escribas stories: CSF3, `lit-html`, slots, eventos, y los gotchas de atributos booleanos |
| [docs/writing-stories-advanced.md](docs/writing-stories-advanced.md) | Necesites CSS parts como controles, organización de stories, decorators y tipado de args |
| [docs/automatic-argtypes.md](docs/automatic-argtypes.md) | Quieras generar controles desde JSDoc, con `@wc-toolkit/storybook-helpers` o un enhancer propio |
| [docs/testing.md](docs/testing.md) | Añadas `addon-a11y`, play functions, Vitest browser mode o regresión visual |
| [docs/gotchas.md](docs/gotchas.md) | Algo no funcione: controles muertos, Shadow DOM, componentes anidados, estilos globales |

## La idea central

En React, Storybook infiere los controles del tipado de props. En web components
**no hay props tipadas en runtime**: hay atributos (strings) y propiedades. La pieza
que suple eso es el **Custom Elements Manifest (CEM)**: un JSON estándar que describe
tu componente —propiedades, atributos, eventos, slots, CSS parts, CSS custom
properties, custom states— y que Storybook consume para generar la tabla de API y los
controles.

```
JSDoc en el componente  →  Custom Elements Manifest  →  argTypes  →  controles de Storybook
```

Sin CEM, escribes `argTypes` a mano en cada story y se desincronizan del componente al
primer cambio. **Con CEM, la documentación se genera del código.** Ese es el salto de
calidad que justifica todo el montaje.

## Los tres montajes posibles

| Montaje | Cuándo | Framework |
|---|---|---|
| `@storybook/web-components-vite` + CEM | Lit, vanilla, o Stencil ya compilado | Genérico |
| `@stencil/storybook-plugin` | Proyecto Stencil, quieres integración oficial | Stencil |
| `web-components-vite` + `@wc-toolkit/storybook-helpers` | Quieres `args`, `argTypes` y `template` generados | Genérico |

Detalles en [docs/setup-stencil.md](docs/setup-stencil.md).

## Setup mínimo (genérico)

`.storybook/main.ts`

```ts
export default {
  stories: ['../src/**/*.stories.@(ts|tsx|js|mdx)'],
  framework: { name: '@storybook/web-components-vite', options: {} },
  addons: ['@storybook/addon-links', '@storybook/addon-a11y'],
  staticDirs: ['../dist'],
};
```

`.storybook/preview.ts`

```ts
import { setCustomElementsManifest } from '@storybook/web-components-vite';
import manifest from '../custom-elements.json' with { type: 'json' };
import { defineCustomElements } from '../loader/index.js';

defineCustomElements();                 // registra los elementos
setCustomElementsManifest(manifest);    // alimenta la tabla de API y los controles

export default {
  parameters: { controls: { expanded: true } },
};
```

**El orden importa**: registra los elementos antes de que se rendericen las stories.

## Story en CSF3

```ts
import type { Meta, StoryObj } from '@storybook/web-components';
import { html } from 'lit';

const meta: Meta = {
  title: 'Containment/Button',
  component: 'ui-button',        // el TAG, no una clase
  tags: ['autodocs'],
};
export default meta;

export const Default: StoryObj = {
  args: { variant: 'filled', size: 'md', disabled: false },
  render: ({ variant, size, disabled }) => html`
    <ui-button variant=${variant} size=${size} ?disabled=${disabled}>
      Etiqueta
    </ui-button>
  `,
};
```

`component` es el **nombre del tag** en string. Es lo que enlaza la story con la
entrada del manifiesto.

## Los cinco errores que matan el setup

1. **No registrar los custom elements** en `preview` → las stories renderizan tags
   inertes sin error visible.
2. **Atributos booleanos con `=${}` en lugar de `?=${}`** → `disabled="false"` es
   `true` en HTML. Siempre `?disabled=${x}`.
3. **Mezclar camelCase y kebab-case** → los `args` que mapean a atributos van en
   kebab-case (`has-close-button`), las propiedades en camelCase.
4. **No regenerar el manifiesto** al cambiar el componente → la tabla de API miente.
   Usa un `prebuild` o el reloader del wc-toolkit.
5. **Olvidar los componentes anidados** → si `ui-select` usa `ui-input` por dentro,
   registrar solo `ui-select` deja el interior en blanco.

Los seis siguientes, en [docs/gotchas.md](docs/gotchas.md).

## Para Stencil, en una línea

Desde **Stencil v4.42** existe el output target
`docs-custom-elements-manifest`, que emite un CEM estándar sin herramientas externas:

```ts
outputTargets: [{ type: 'docs-custom-elements-manifest', file: './custom-elements.json' }]
```

Es la ruta recomendada. La alternativa (`@custom-elements-manifest/analyzer` con
`stencil: true`) sigue siendo válida y a veces necesaria — ver
[docs/setup-stencil.md](docs/setup-stencil.md).

## Storybook como parte del ciclo de calidad

Storybook en un design system no es solo un catálogo: es **la documentación de API** y
la plataforma de tres tipos de test.

| Capa | Herramienta |
|---|---|
| Accesibilidad automatizada | `@storybook/addon-a11y` (axe-core, ~57% de los WCAG detectables) |
| Interacción | `play` functions + Vitest browser mode |
| Regresión visual | Chromatic o capturas con Playwright |

Detalle en [docs/testing.md](docs/testing.md).

## Glosario

| Término | Significado |
|---|---|
| **CEM** | Custom Elements Manifest — JSON estándar que describe un web component |
| **CSF3** | Component Story Format 3: `meta` por defecto + stories como objetos |
| **`autodocs`** | Tag que genera una página de documentación desde el manifiesto y las stories |
| **`argTypes`** | Configuración de cada control: tipo, opciones, categoría, descripción |
| **`args`** | Valores actuales de los controles, pasados al `render` |
| **`play`** | Función que simula interacción del usuario tras renderizar la story |
| **`setCustomElementsManifest`** | Registra el CEM para que Storybook lo use |
| **`decorators`** | Envoltorios de render, para temas o contenedores |

## Fuentes

- storybook.js.org/docs — Web Components, `writing-tests`, `accessibility-testing`
- stenciljs.com/docs/storybook · `/docs-custom-elements-manifest` · `/doc-generation`
- custom-elements-manifest.open-wc.org
- wc-toolkit.com/integrations/storybook
