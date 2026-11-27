# Stories avanzadas: parts, organización y tipado

Continuación de [writing-stories.md](writing-stories.md), que cubre CSF3, lit-html,
slots y eventos.

## CSS parts y custom properties como controles

Una story puede demostrar el estilado externo, que es API pública de tu componente:

```ts
export const EstiladoPorPart: Story = {
  render: () => html`
    <style>
      ui-button::part(root)    { border-radius: 999px; }
      ui-button::part(content) { letter-spacing: .05em; }
    </style>
    <ui-button>Píldora</ui-button>
  `,
};

export const TemaPorVariables: Story = {
  render: () => html`
    <ui-input style="--ui-input-border-color: #0af; --ui-input-radius: 12px;"></ui-input>
  `,
};
```

Con el helper del wc-toolkit, los parts se convierten en controles de texto donde
escribes CSS directamente.

## Organización

Una convención que escala:

```
Default        → todo por defecto, es el playground
Variants       → una story por variante, en una fila
Sizes          → todos los tamaños juntos
States         → disabled, loading, error, focus
WithIcon       → composición con otros componentes
Playground     → todos los controles abiertos
```

Las stories de "todas las variantes juntas" son las que sirven para regresión visual;
las de un solo control son las que sirven de documentación.

## Decorators

Para envolver todas las stories de un componente:

```ts
const meta: Meta = {
  decorators: [
    (story) => html`<div style="padding: 2rem; max-width: 480px;">${story()}</div>`,
  ],
};
```

Útil para componentes que necesitan contexto (un `ui-side-menu` dentro de un
contenedor con altura, un dropdown con espacio alrededor).

## Tipar los args

```ts
type ButtonArgs = {
  variant: ButtonVariant;
  size: ButtonSize;
  disabled: boolean;
  label: string;
};

const meta: Meta<ButtonArgs> = { /* … */ };
type Story = StoryObj<ButtonArgs>;
```

Reutiliza los tipos union de tu propio código: si añades una variante, el compilador te
avisa en las stories.

## Fuentes

- storybook.js.org/docs — Web Components, CSF3, args, decorators
- lit.dev/docs/templates/expressions — sintaxis de binding
- wc-toolkit.com/integrations/storybook
