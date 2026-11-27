---
name: stencil-tailwind-build
description: >
  Compilar Tailwind CSS dentro de una librería de web components con Stencil:
  el pipeline Sass → Tailwind → globalStyle, por qué los estilos son un prebuild
  separado que `stencil build` no ejecuta, cómo las utilidades llegan al interior
  de los shadow roots, el purge y el safelist en una librería de componentes, y
  cómo un único núcleo se distribuye a Angular, React y Vue mediante output
  targets. Úsala al montar o mantener el build de un design system Stencil, al
  añadir clases que desaparecen en producción, o al organizar componentes con
  mapas de clases.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <fichero-o-sintoma>
---

# Build de Tailwind + Stencil

Mapa central de la skill.

## Índice

| Documento | Léelo cuando… |
|---|---|
| [docs/pipeline.md](docs/pipeline.md) | Montes o mantengas el build: las etapas, qué genera cada una y en qué orden |
| [docs/utilities-and-purge.md](docs/utilities-and-purge.md) | Una clase desaparezca en producción, o toques el `content` / `safelist` |
| [docs/component-structure.md](docs/component-structure.md) | Organices el código: mapas de clases, tipos, dónde vive cada cosa |
| [docs/multi-framework-distribution.md](docs/multi-framework-distribution.md) | Publiques a Angular, React o Vue desde un solo núcleo |

Para todo lo relativo a **tokens de color y personalización**, la skill hermana es
[`theming-css-custom-properties`](../theming-css-custom-properties/SKILL.md).

## El pipeline

```
src/styles/tailwind.scss
   │  1. sass                    → temp.css
   │  2. tailwindcss --minify    → src/styles/tailwind.css   (GENERADO, gitignored)
   ▼
stencil build
   │  globalStyle: src/styles/tailwind.css
   │  → dist/<ns>/<ns>.css        (hoja para el documento)
   │  → adoptedStyleSheets        (la MISMA hoja dentro de cada shadow root)
   │  → bindings de Angular / React / Vue (output targets)
   ▼
3. scripts propios de post-proceso (opcional)
```

## Las cinco cosas que hay que saber

**1. Los estilos son un prebuild aparte.** `stencil build` **no** recompila Tailwind ni
el SCSS. Se encadena con un hook `prebuild` de npm. Si editas los estilos o la config
de Tailwind y corres solo `stencil build`, compila con el CSS anterior y no ves tus
cambios. Es la trampa que más tiempo cuesta en estos proyectos.

**2. El CSS compilado es un artefacto.** Va al `.gitignore` junto a `components.d.ts` y
`dist/`. Nunca se edita a mano.

**3. Stencil inyecta la hoja global dentro de cada shadow root**, no solo en el
documento. Eso es lo que hace que un `class="bg-primary"` escrito en el TSX de un
componente pinte algo. Sin esa inyección, las utilidades no existirían ahí dentro.

**4. Esa inyección tiene un efecto lateral fuerte.** Si la hoja global declara algo con
`:host`, se aplica **sobre cada componente**. Es inofensivo para utilidades y
determinante para tokens de color — ver la skill hermana.

**5. El purge solo ve lo escrito literal.** Las clases que aparecen tal cual en el
código sobreviven; las compuestas concatenando strings desaparecen en producción sin
aviso. Para esas está el `safelist`.

## Comandos y verificaciones

```bash
# el comando correcto (encadena el prebuild)
nx build <paquete>          # o: npm run build

# estilos en watch, durante desarrollo
npm run build:styles:watch

# ¿una clase sobrevivió al purge?
grep -c '\.mi-clase{' src/styles/tailwind.css

# ¿el globalStyle llegó a dist? (es lo que carga el consumidor)
grep -c 'mi-token' dist/<ns>/<ns>.css

# literales de color que se saltan los tokens
grep -rnE '#[0-9a-fA-F]{3,8}|rgba?\(' src/components --include=*.scss | grep -v 'var(--'
```

## Síntomas y causas

| Síntoma | Causa probable |
|---|---|
| Edito el SCSS y no cambia nada | No corrió el prebuild de estilos |
| Una clase funciona en dev y no en producción | El purge se la llevó: falta en `content` o en `safelist` |
| Un `class="…"` del TSX no pinta | La hoja global no llegó al shadow root, o la clase se purgó |
| Storybook arranca sin estilos | Falta compilar antes; suele servir `dist` estáticamente |
| Cambio un token desde la app y no pasa nada | Ver la skill hermana: la trampa de `:host` |
| Cada build ensucia el `git status` | Hay artefactos generados versionados; descártalos o ignóralos |

## Reglas de oro

1. **Un solo comando** que encadene estilos → componentes → post-proceso. Que nadie
   tenga que recordar el orden.
2. **Ningún literal de color en un componente.** Ni en estilos ni en mapas de clases.
3. **Clases dinámicas → safelist**, y verifica el CSS compilado después.
4. **Los estilos compilados no se versionan.**
5. **El build debe preceder a Storybook** y a la compilación de cualquier wrapper.

## Glosario

| Término | Significado |
|---|---|
| **globalStyle** | Opción de `stencil.config.ts` con la hoja que se emite al documento y a cada shadow root |
| **adoptedStyleSheets** | API con la que se adjunta una hoja a un shadow root |
| **content / purge** | Ficheros que Tailwind escanea; lo que no vea, lo elimina |
| **safelist** | Patrón que preserva clases compuestas en runtime |
| **output target** | Generador de Stencil que emite artefactos: bindings, docs, custom elements |
| **prebuild** | Hook de npm que corre antes de `build`; aquí compila los estilos |
