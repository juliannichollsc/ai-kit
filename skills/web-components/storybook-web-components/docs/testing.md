# Testing desde Storybook

Storybook 9 dejó de ser solo un catálogo: con el addon de Vitest, las stories **son**
los casos de prueba. Tres capas complementarias.

## 1. Accesibilidad — `@storybook/addon-a11y`

```bash
npm i -D @storybook/addon-a11y
```

```ts
// .storybook/main.ts
addons: ['@storybook/addon-a11y'],
```

Construido sobre **axe-core** de Deque. Detecta automáticamente en torno al **57% de
los problemas WCAG** — el resto requiere revisión humana, así que no lo trates como
certificado de conformidad.

Storybook 9 rediseñó el panel A11y: resalta las violaciones sobre el componente y
permite enlazar directamente a cada una.

Configuración por story o global:

```ts
const meta: Meta = {
  parameters: {
    a11y: {
      config: {
        rules: [
          { id: 'color-contrast', enabled: true },
          { id: 'region', enabled: false },     // irrelevante en un componente aislado
        ],
      },
    },
  },
};
```

Desactivar reglas por story cuando el aislamiento genera falsos positivos (un
componente fuera de un landmark, un `id` duplicado por render múltiple) es legítimo;
desactivarlas globalmente para que el panel esté verde, no.

**Shadow DOM**: axe-core atraviesa shadow roots abiertos. Con `mode: 'closed'` no ve
nada — una razón más para usar `open` en un design system.

## 2. Interacción — play functions

```ts
import { expect, userEvent, within } from 'storybook/test';

export const AbreElDropdown: Story = {
  args: { label: 'Elegir' },
  play: async ({ canvasElement, step }) => {
    const canvas = within(canvasElement);

    await step('abrir el panel', async () => {
      await userEvent.click(canvas.getByRole('button', { name: /elegir/i }));
    });

    await step('el panel es visible', async () => {
      await expect(canvas.getByRole('listbox')).toBeVisible();
    });
  },
};
```

`step()` no es cosmético: divide la ejecución en el panel de Interactions, que permite
avanzar y retroceder inspeccionando el estado en cada punto. Al fallar, el clic en la
prueba te lleva justo al paso.

### El problema del Shadow DOM

`within(canvasElement)` consulta el **Light DOM**. Si tu contenido vive en un shadow
root, las queries de Testing Library no lo encuentran.

```ts
play: async ({ canvasElement }) => {
  const host = canvasElement.querySelector('ui-select')!;
  const root = host.shadowRoot!;
  const trigger = root.querySelector('[part="control"]') as HTMLElement;
  await userEvent.click(trigger);

  await expect(root.querySelector('[part="dropdown"]')).toBeVisible();
},
```

De ahí el valor de la convención `::part()` + `data-testid`: te da selectores estables
para atravesar el shadow root sin depender de la estructura interna.

Una utilidad que ahorra ruido:

```ts
const inShadow = (host: Element) => within(host.shadowRoot as unknown as HTMLElement);
```

Funciona porque Testing Library solo necesita un `ParentNode` con `querySelector`.

### Los eventos deben ser composed

Si tu componente emite `new CustomEvent('x')` sin `composed: true`, el evento no cruza
el shadow root y la story no puede escucharlo. En Stencil, `@Event()` los emite
compuestos por defecto.

## 3. Ejecutar los tests

El addon de Vitest sustituye al antiguo test-runner: usa el **browser mode** nativo de
Vitest, con HMR, el ecosistema de Testing Library y el panel completo de addons
—incluida la comprobación de accesibilidad.

```bash
npx storybook add @storybook/addon-vitest
npx vitest --project=storybook
```

Resultado: todas las stories con `play` se ejecutan como tests, y las que no lo tienen
se validan como *smoke test* (renderizan sin lanzar). El estado aparece en la barra
lateral de Storybook.

En CI:

```yaml
- run: npm run build-storybook
- run: npx vitest --project=storybook --run
```

## 4. Regresión visual

Es la capa que de verdad protege un design system basado en clases utilitarias: un
cambio en un mapa de Tailwind no rompe ningún test unitario, pero sí el diseño.

| Opción | Cómo |
|---|---|
| **Chromatic** | Servicio de los autores de Storybook; sube el build y compara |
| **Playwright** | Captura cada story y compara con `toHaveScreenshot()` |
| **`@web/test-runner-visual-regression`** | Lo que usa Spectrum Web Components |

Con Playwright, iterando el índice de stories:

```ts
import { test, expect } from '@playwright/test';
import stories from '../storybook-static/index.json';

for (const [id, s] of Object.entries(stories.entries)) {
  if (s.type !== 'story') continue;
  test(`visual: ${id}`, async ({ page }) => {
    await page.goto(`/iframe.html?id=${id}&viewMode=story`);
    await expect(page).toHaveScreenshot(`${id}.png`, { maxDiffPixelRatio: 0.01 });
  });
}
```

Consejos que evitan falsos positivos: desactiva animaciones
(`prefers-reduced-motion` o `animations: 'disabled'` de Playwright), fija fuentes
locales, y usa las stories "todas las variantes juntas" en lugar de una captura por
variante.

## Qué probar en cada capa

| Capa | Responde a |
|---|---|
| Spec unitario (`newSpecPage`) | ¿La lógica de props y clases es correcta? |
| `addon-a11y` | ¿Hay violaciones WCAG detectables automáticamente? |
| `play` function | ¿La interacción funciona de extremo a extremo? |
| Regresión visual | ¿Cambió el aspecto sin querer? |
| E2E (Playwright) | ¿Funciona integrado en una app real? |

No dupliques: si el spec unitario ya comprueba que `variant="outlined"` aplica cierta
clase, la story no tiene que repetirlo. La story prueba lo que el spec **no puede**:
render real, layout, foco, contraste.

## Fuentes

- storybook.js.org/docs/writing-tests — interaction tests, accessibility testing
- storybook.js.org/blog — "Component Test with Storybook and Vitest"
- npmjs.com/package/@storybook/addon-a11y
- adobe/spectrum-web-components — `@web/test-runner-visual-regression`
