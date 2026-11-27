# Arquitectura de un sistema de tokens

Cómo estructurar los tokens de una librería de componentes para que sean
personalizables, coherentes y sostenibles.

## Las tres capas

**Capa 1 — Variables CSS.** La paleta, declarada una sola vez con
[default diferido](deferred-default-pattern.md).

```css
:host, :root {
  --ds-color-primary:    var(--app-color-primary, #f9a01b);
  --ds-color-background: var(--app-color-background, #2c2c2f);
}
```

**Capa 2 — Indirección del motor de utilidades.** Si usas Tailwind o similar, ninguna
entrada de color debe contener un hex; todas apuntan a la variable.

```js
colors: {
  primary: {
    DEFAULT: "var(--ds-color-primary)",
    light:   "var(--ds-color-primary-light)",
  },
}
```

Esto es lo que permite que `bg-primary` en el markup de un componente siga el tema.

**Capa 3 — Resolución en runtime.** Para props de color con valores abiertos, una
función que traduce el valor a clase o a estilo inline. Patrón habitual:

```ts
resolveColor(valor, propiedad) → { className, style? }
```

Con orden de resolución: alias legacy → semántico → token de escala (`primary-500`) →
literal CSS (`#hex`, devuelve `style` en vez de clase) → fallback.

La regla que se deriva: **nunca compares un color como string dentro de un
componente**. Toda decisión de color pasa por el resolver.

## Categorías de token

| Categoría | Ejemplos | Cambia entre temas |
|---|---|---|
| **Marca** | `primary`, `secondary` y sus escalas | Casi nunca |
| **Superficie** | `background`, `surface-elevated`, `surface-input` | **Siempre** |
| **Contenido (`on-*`)** | `on-background`, `on-surface`, `on-primary` | Los de superficie sí; los de marca no |
| **Estado** | `success`, `error`, `warning`, `info` (+ `-hover`) | El color no; la opacidad del hover sí |
| **Velo** | `overlay-on-dark`, `overlay-on-light` | **Siempre** (la opacidad) |
| **Deshabilitado** | `disabled-text`, `disabled-bg` | Normalmente |
| **Layout** | `z-index`, `gap`, `offset` | Nunca |

Saber cuáles cambian ahorra trabajo: un bloque de tema alternativo solo redefine las
filas que cambian, no las 122 variables.

## La convención `on-*`

Es la solución al problema más extendido en librerías de componentes: los colores de
texto escritos como clase fija.

**El problema:**

```ts
primary: 'bg-primary text-white',
warning: 'bg-warning text-black',
```

`text-white` no es un token: es una constante compilada. Si el consumidor cambia el
fondo, o si se activa un tema claro, el texto no le acompaña. Y suele haber muchas: en
un design system real de 21 componentes medimos **~200 ocurrencias** en 12 ficheros.

**La solución** (convención *on-color*, de Material):

```ts
primary: 'bg-primary text-on-primary',
warning: 'bg-warning text-on-warning',
```

Con los tokens correspondientes:

```css
--ds-color-on-primary: var(--app-color-on-primary, #ffffff);
--ds-color-on-warning: var(--app-color-on-warning, #000000);
```

Y el grupo registrado en el motor de utilidades para que `text-on-primary` exista.

**Beneficio adicional**: elimina las heurísticas de contraste congeladas en JavaScript.
Es habitual encontrar código como:

```ts
function textoSobre(color) {
  if (color === 'white' || color === 'warning') return 'text-black';
  return 'text-white';
}
```

Una lista hardcodeada de dos colores que decide el contraste. Con tokens `on-*` esa
función desaparece: el dato lo aporta la paleta.

## Variables por componente

Además de la paleta global, expón ajustes finos por componente:

```scss
[part='control'] {
  border-color:  var(--ds-input-border-color, var(--ds-color-secondary-600));
  border-radius: var(--ds-input-radius, 0.375rem);
  color:         var(--ds-input-color, var(--ds-color-on-surface));
}
```

Tres reglas que hay que respetar:

1. **El fallback apunta a un token**, nunca a un literal. `var(--ds-input-color, #fff)`
   fija blanco para siempre y rompe cualquier tema.
2. **Nombre `--ds-<componente>-<propiedad>`**, para que no colisione con la paleta.
3. **Nadie las declara en `:host`**, y por eso son personalizables sin más trabajo. Si
   alguna vez las declaras ahí, replicas la trampa.

## Prioridad efectiva

De mayor a menor, lo que gana cuando varios mecanismos compiten:

```
1. --ds-<componente>-* que pone el consumidor
2. --app-color-* que pone el consumidor          (vía default diferido)
3. Default de la librería
4. Clases custom* pasadas como prop              (solo clases ya compiladas)
```

Y transversalmente, `::part()` desde la app gana sobre los estilos internos del
componente por origen de la cascada.

## Qué exponer y qué no

Todo token público es **contrato permanente**: añadirlo es aditivo, quitarlo es
breaking. Conviene curar el set mínimo antes de publicar.

| Exponer | No exponer |
|---|---|
| Superficies y contenido (`on-*`) | Variables de cálculo intermedio |
| Marca y estados | Detalles de implementación de un componente |
| Velos y opacidades | Valores derivados que puedas calcular |
| Radios y bordes por componente | Todo "por si acaso" |

## Anti-patrones

| Anti-patrón | Por qué falla |
|---|---|
| Literal de color en un componente | No es personalizable por ningún medio |
| Fallback de `var()` a un literal | Fija ese valor cuando nadie define el token |
| Un solo namespace para librería y app | Reproduce la trampa de `:host` |
| `text-white`/`text-black` fijos | El contenido no sigue a la superficie |
| Heurística de contraste en JS | Duplica lógica que corresponde a la paleta |
| Opacidad de velo constante | Un velo calibrado en oscuro es agresivo en claro |
| Tokens de paleta en el `:host` de un componente | Bloquea la herencia, igual que la hoja global |

## Cómo evitar que la deuda crezca

La comprobación es barata y se puede automatizar en el lint: fallar si aparece un
literal de color fuera de un `var()`.

```bash
grep -rnE '#[0-9a-fA-F]{3,8}|rgba?\(' src/components --include=*.scss | grep -v 'var(--'
```

Estrategia práctica: mete las ocurrencias existentes en una allowlist, bloquea las
nuevas, y ve vaciando la lista componente a componente. Convierte "hay que acordarse"
en "no compila".
