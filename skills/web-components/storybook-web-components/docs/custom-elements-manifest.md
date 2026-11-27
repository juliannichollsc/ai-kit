# Custom Elements Manifest: la fuente de verdad

## Qué es

Un JSON estándar (`custom-elements.json`) que describe tus web components:
propiedades, atributos, eventos, slots, CSS parts, CSS custom properties, custom
states, herencia y ubicación de cada módulo. Nació en open-wc y hoy lo consumen
Storybook, VS Code, JetBrains, generadores de documentación y herramientas de tipado.

Sin él, la información sobre tu componente vive en tres sitios que se desincronizan:
el código, los `argTypes` de la story y el README. Con él, hay una sola fuente y las
demás se generan.

## Formas de generarlo

### Stencil ≥ 4.42 — output target nativo

```ts
// stencil.config.ts
export const config: Config = {
  outputTargets: [
    { type: 'docs-custom-elements-manifest', file: './custom-elements.json' },
  ],
};
```

Es la vía recomendada en Stencil: cero herramientas externas, y captura lo que Stencil
ya sabe de tus decoradores.

Qué recoge automáticamente:

- Propiedades, atributos, métodos y eventos, desde los decoradores `@Prop`, `@Method`,
  `@Event`.
- CSS custom properties desde `@prop` en los ficheros de estilo.
- Slots y CSS parts desde `@slot` y `@part` en el comentario de la clase.
- Custom states desde `@AttachInternals({ states: … })`.
- Demos desde ficheros markdown en un subdirectorio `usage/`.

### El analizador genérico

```bash
npm i -D @custom-elements-manifest/analyzer
```

```js
// custom-elements-manifest.config.js
export default {
  globs: ['src/components/**/*.tsx'],
  outdir: '.',
  exclude: ['**/*.spec.tsx', '**/*.e2e.tsx', '**/*.stories.tsx'],
  stencil: true,          // plugin de Stencil; hay también litelement, fast, catalyst
  plugins: [],
};
```

Flags de CLI equivalentes: `--stencil`, `--litelement`, `--fast`, `--catalyst`.

**Cuándo usar el analizador en lugar del output target nativo:** si necesitas plugins
propios que enriquezcan el manifiesto, o si tu build no pasa por Stencil.

## Documentar con JSDoc

El manifiesto es tan bueno como tus comentarios. Lo que no anotes, no aparece.

```tsx
/**
 * Botón principal del sistema de diseño.
 *
 * @slot - Contenido por defecto del botón
 * @slot icon - Icono a la izquierda del texto
 * @part root - El elemento `<button>`
 * @part content - Contenedor del contenido
 * @csspart label - Alias documentado de `content`
 */
@Component({ tag: 'ui-button', shadow: true })
export class UIButton {
  /**
   * Variante visual del botón.
   * @type {'filled' | 'outlined' | 'text'}
   * @default 'filled'
   */
  @Prop() variant: ButtonVariant = 'filled';

  /** Se emite al hacer clic. */
  @Event() buttonClick: EventEmitter<void>;
}
```

Y las CSS custom properties, en el `.scss`:

```scss
:host {
  /**
   * @prop --ui-button-radius: Radio de las esquinas
   * @prop {<color>} --ui-button-border-color: Color del borde
   */
  border-radius: var(--ui-button-radius, 0.375rem);
}
```

El hint de tipo entre llaves (`{<color>}`, `{<number>}`) permite que las herramientas
elijan el control adecuado: selector de color, numérico, etc.

## El problema de los tipos que se pierden

En Stencil, **el analizador a veces omite el tipo de las props booleanas** al
trasladarlas a la sección de atributos del manifiesto. El resultado: un control de
texto donde debería haber un toggle.

La solución es un plugin de enriquecimiento que copia el tipo desde el miembro
(`@Prop()`) hacia el atributo correspondiente:

```js
export const stencilEnrichAttributeTypes = {
  name: 'stencil-enrich-attribute-types',
  moduleLinkPhase({ moduleDoc }) {
    for (const decl of moduleDoc.declarations ?? []) {
      const porNombre = new Map((decl.members ?? []).map(m => [m.name, m]));
      for (const attr of decl.attributes ?? []) {
        const miembro = porNombre.get(attr.fieldName ?? attr.name);
        if (miembro?.type && !attr.type) attr.type = miembro.type;
      }
      // deja fuera @State() y todo lo que no sea API pública
      decl.members = (decl.members ?? []).filter(m => m.privacy !== 'private');
    }
  },
};
```

Se registra en `plugins: [stencilEnrichAttributeTypes]`.

## Ciclo de vida del fichero

**No lo versiones.** Es un artefacto generado:

```gitignore
custom-elements.json
```

Regenéralo antes de compilar y antes de arrancar Storybook:

```json
{
  "scripts": {
    "prebuild": "cem analyze",
    "prestorybook": "cem analyze",
    "storybook": "storybook dev -p 6006"
  }
}
```

Si usas el output target de Stencil, se genera con `stencil build` y basta con que el
build preceda a Storybook.

## Recarga en caliente

Al cambiar el componente, el manifiesto se regenera pero Storybook no se entera. El
preset del wc-toolkit lo resuelve:

```ts
// .storybook/main.ts
import { storybookHelpersReloader } from '@wc-toolkit/storybook-helpers';

export default {
  presets: [storybookHelpersReloader({ path: '../custom-elements.json' })],
};
```

En Vite registra un plugin que vigila el fichero y fuerza un full-reload por
WebSocket; en Webpack 5 lo añade a `fileDependencies`.

## Qué ganas más allá de Storybook

Un CEM publicado con tu paquete habilita, sin trabajo adicional:

- **Autocompletado en editores**: VS Code (`vscode.html-custom-data`) y JetBrains
  (`web-types`) leen el manifiesto y ofrecen tags, atributos y valores.
- **Generación de tipos** para wrappers de framework.
- **Documentación** en cualquier generador que hable CEM.
- **Validación** en CI de que no has roto la API pública entre versiones.

Publícalo declarándolo en el `package.json`:

```json
{ "customElements": "custom-elements.json", "files": ["dist/", "custom-elements.json"] }
```

## Fuentes

- custom-elements-manifest.open-wc.org — schema y analyzer
- stenciljs.com/docs/docs-custom-elements-manifest (v4.42+)
- stenciljs.com/docs/doc-generation
- wc-toolkit.com/integrations/storybook
- Michael Kühnel, "Stencil and Storybook — argTypes from JSDoc comments" (2025)
