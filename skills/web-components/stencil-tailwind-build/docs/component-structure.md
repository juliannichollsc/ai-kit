# Estructura de un componente

Cómo organizar el código para que Tailwind y Stencil convivan sin fricción. El patrón
descrito aquí es el que hace compatible un motor de utilidades con una librería de
componentes tipada.

## Los tres árboles espejo

```
src/components/<categoria>/<nombre>/
  Nombre.tsx            # el componente
  Nombre.scss           # estilos propios + cableado de custom properties
  Nombre.stories.tsx    # documentación de API
  Nombre.spec.tsx       # tests
  readme.md             # autogenerado por docs-readme

src/types/<categoria>/<Nombre>.ts        # uniones de props
src/constants/<categoria>/<Nombre>.ts    # mapas de clases
```

La misma ruta de categoría se repite en los tres árboles. Categorías típicas:
`containment`, `form-controls`, `feedback`, `data`, `layout`, `navigation`, `general`.

## Por qué la separación importa

No es organización por gusto: cada árbol tiene una razón técnica.

**`types/` — uniones cerradas.** Definen el contrato y dan autocompletado.

```ts
export type ButtonVariant = 'filled' | 'outlined' | 'text';
export type ButtonSize    = 'xs' | 'sm' | 'md' | 'lg' | 'xl';
```

**`constants/` — mapas de clases literales.** Aquí está la clave: las clases se escriben
**literales**, y por eso Tailwind las ve al escanear y no las purga.

```ts
const VARIANT_MAP: Record<ButtonVariant, Record<string, string>> = {
  filled: {
    primary: 'bg-primary text-on-primary hover:bg-primary-dark',
    error:   'bg-error text-on-error hover:bg-error-dark',
  },
  outlined: {
    primary: 'border border-primary text-primary hover:bg-primary-hover',
  },
};

const SIZE_MAP: Record<ButtonSize, string> = {
  xs: 'px-2 py-1 text-xs',
  md: 'px-4 py-2.5 text-sm',
  lg: 'px-6 py-3 text-base',
};
```

**`components/` — el TSX solo compone.** Nunca contiene literales de clase de
variante, tamaño o color.

```tsx
@Component({ tag: 'ds-button', styleUrl: './Button.scss', shadow: true })
export class DsButton {
  @Prop() variant: ButtonVariant = 'filled';
  @Prop() size: ButtonSize = 'md';

  render() {
    return (
      <button class={`${VARIANT_MAP[this.variant].primary} ${SIZE_MAP[this.size]}`}>
        <slot />
      </button>
    );
  }
}
```

## La regla que sostiene todo

> Las clases se escriben literales en `constants/`. El TSX solo las selecciona por
> clave.

Si en cambio compones (`` `bg-${color}` ``), el purge se las lleva y el componente
aparece sin estilos en producción. Ver [utilities-and-purge.md](utilities-and-purge.md).

Esto tiene un efecto secundario positivo: el mapa es la **documentación** de qué
combinaciones existen, y TypeScript verifica que estén todas cubiertas
(`Record<ButtonVariant, …>` falla si añades una variante y olvidas su entrada).

## Alias legacy en los mapas

Es habitual que los mapas tengan claves que no están en la unión de tipos:

```ts
const VARIANT_MAP = {
  filled:    { /* … */ },
  contained: { /* … */ },   // alias histórico de filled
  outline:   { /* … */ },   // alias histórico de outlined
};
```

No los elimines sin comprobar consumidores: son compatibilidad con versiones ya
publicadas. Documéntalos como deprecados en lugar de borrarlos.

## Convenciones de nombres

| Elemento | Convención | Ejemplo |
|---|---|---|
| Clase | `<Prefijo><Nombre>` en PascalCase | `DsButton` |
| Tag | `<prefijo>-<nombre>` en kebab-case | `ds-button` |
| Encapsulación | `shadow: true` siempre | |
| Evento | `<componente><Acción>` en camelCase | `buttonClick`, `inputChange` |
| Custom property | `--<prefijo>-<componente>-<propiedad>` | `--ds-input-radius` |
| Part | kebab-case semántico | `root`, `control`, `label`, `helper` |

Los eventos **no** llevan prefijo `on`: eso es convención de framework, no de web
components.

## Props que chocan con atributos nativos

Los nombres reservados hay que renombrar y remapear explícitamente:

```tsx
@Prop({ attribute: 'id' })       elementId?: string;
@Prop({ attribute: 'name' })     elementName?: string;
@Prop({ attribute: 'tabindex' }) elementTabindex?: number;
@Prop({ attribute: 'aria-label' }) ariaLabelText?: string;
@Prop({ attribute: 'title' })    elementTitle?: string;
```

Sin el `attribute`, el atributo HTML no se refleja como esperas.

## Exponer el interior: `part` y `testId`

Con `shadow: true`, el consumidor no puede estilar ni seleccionar el interior. Los dos
mecanismos que lo resuelven son distintos y complementarios:

```tsx
// helper reutilizable
const part = (nombre: string, testId?: string) =>
  testId ? { part: nombre, 'data-testid': `${testId}__${nombre}` } : { part: nombre };

render() {
  return (
    <button {...part('root', this.testId)}>
      <span {...part('content', this.testId)}><slot /></span>
    </button>
  );
}
```

| Mecanismo | Para qué | Límite |
|---|---|---|
| `part` | Estilar internos con CSS plano desde la app | Lo expuesto pasa a ser API pública |
| `data-testid` | Localizar internos en tests E2E | No estila, solo selecciona |

**Ambos son contrato.** Añadir un `part` es aditivo; quitarlo es breaking. Cura el set
mínimo (`root`, `control`, `label`, `helper`, `error`) antes de publicar.

Cuando un componente anida otro, propaga con `exportparts` para que las partes internas
suban.

## Custom properties por componente

En el `.scss`, con fallback **a otro token, nunca a un literal**:

```scss
[part='control'] {
  border-color:  var(--ds-input-border-color, var(--ds-color-secondary-600));
  border-radius: var(--ds-input-radius, 0.375rem);
  color:         var(--ds-input-color, var(--ds-color-on-surface));
}
```

Un `var(--ds-input-color, #fff)` fija blanco para siempre y rompe cualquier tema.

## Barrels

Exporta desde `src/index.ts` los tipos y utilidades públicas, además de lo que genere
Stencil. Un error frecuente: añadir un tipo nuevo y olvidar el barrel, con lo que el
consumidor no puede importarlo aunque exista.

## Checklist para un componente nuevo

1. Tipos en `types/<categoria>/`.
2. Mapas de clases **literales** en `constants/<categoria>/`.
3. Componente con tag, `shadow: true`, y sin literales de clase.
4. Clases dinámicas → `safelist`.
5. `part` en cada elemento interno relevante.
6. Custom properties con fallback a token.
7. Story y spec.
8. Tipos exportados en el barrel.
9. Verificar el CSS compilado tras el build.
