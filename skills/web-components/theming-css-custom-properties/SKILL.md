---
name: theming-css-custom-properties
description: >
  Diseñar tokens de color personalizables en una librería de web components con
  Shadow DOM. Explica por qué las CSS custom properties son el único mecanismo
  que cruza la frontera del shadow root, la trampa del selector `:host, :root`
  que anula silenciosamente cualquier override del consumidor, y el patrón de
  "default diferido" que la resuelve sin romper compatibilidad. Incluye la
  metodología para medirlo en un navegador real. Úsala al diseñar un sistema de
  tokens, implementar modo claro/oscuro, o diagnosticar por qué una variable CSS
  no llega al interior de un componente.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <token-o-sintoma>
---

# Theming con CSS custom properties en Shadow DOM

Mapa central de la skill. Cada sección enlaza al documento con el detalle.

## Índice

| Documento | Léelo cuando… |
|---|---|
| [docs/the-host-trap.md](docs/the-host-trap.md) | **Empieza aquí.** El fallo que casi todas las librerías tienen sin saberlo |
| [docs/deferred-default-pattern.md](docs/deferred-default-pattern.md) | Quieras que los colores del componente sean *defaults* y no imposiciones |
| [docs/token-architecture.md](docs/token-architecture.md) | Diseñes el sistema: namespaces, `on-*`, capas, qué exponer |
| [docs/dark-light.md](docs/dark-light.md) | Implementes conmutación de temas y quieras saber qué es de la librería y qué de la app |
| [docs/diagnostics.md](docs/diagnostics.md) | Algo no se aplica y necesites medirlo en vez de suponerlo |

## La regla que gobierna todo

En Shadow DOM, **las CSS custom properties son lo único que cruza la frontera**. El
CSS del documento no entra; las variables sí, porque se heredan por el árbol
aplanado.

```
<html style="--ds-color-primary: red">   ← la app define
  └── <ds-button>                         ← hereda
        #shadow-root
          └── <button class="bg-primary"> ← usa var(--ds-color-primary)
```

Por eso un design system con Shadow DOM se tematiza con variables, y **no** con
clases, ni con props de color, ni con un `ThemeProvider`.

Corolario que ahorra mucho trabajo: **un componente no necesita saber qué tema está
activo**. No lee ningún atributo, no se suscribe a nada, no recibe una prop `theme`.
Solo consume tokens. Cambiar de tema es un repintado, no un re-render.

## La trampa: `:host, :root`

Casi todas las librerías declaran su paleta así, y parece inofensivo:

```css
:host, :root {
  --ds-color-background: #2c2c2f;
}
```

En el documento, `:host` no matchea nada y los tokens acaban en `<html>`. Correcto.

**Pero muchos compiladores —Stencil entre ellos— inyectan la hoja global dentro de
cada shadow root.** Ahí `:host` sí matchea: es el propio `<ds-button>`. Y la paleta se
escribe **sobre el elemento**.

En CSS, **una declaración en el elemento gana siempre sobre el valor heredado**. No es
cuestión de especificidad ni de `!important`: la herencia solo se consulta cuando el
elemento no tiene valor propio.

Resultado medido en un caso real:

```
--ds-color-background en <html>  (lo que pone la app)  = #fff
--ds-color-background en el host <ds-card>             = #2c2c2f   ← se corta aquí
background-color computado dentro del shadow root       = rgb(44,44,47)
```

**Los tokens dejan de ser personalizables y nadie se entera**, porque el fallo es
silencioso: los componentes se ven bien, simplemente ignoran al consumidor.

Detalle y evidencia: [docs/the-host-trap.md](docs/the-host-trap.md).

## La solución: default diferido

Una línea por token. Verificada en navegador real.

```css
/* antes: imposición */
:host, :root { --ds-color-background: #2c2c2f; }

/* después: default */
:host, :root {
  --ds-color-background: var(--app-color-background, #2c2c2f);
}
```

La declaración sigue en el host —así el componente se autoabastece aunque el
consumidor no cargue la hoja global— pero **su valor se resuelve en el contexto del
host**, donde `--app-color-background` no está declarada y por tanto se hereda del
documento.

| Situación | Resultado |
|---|---|
| La app define `--app-color-background` | Gana la app ✅ |
| La app no define nada | Cae al default de la librería ✅ |
| La app no carga la hoja global | El componente sigue viéndose ✅ |

Coste: **un solo fichero**, el de la paleta. Los puntos de consumo (`var(--ds-color-*)`
en utilidades, SCSS y estilos inline) **no se tocan**.

Por qué esto importa a nivel de producto: convierte un cambio *breaking* —quitar el
`:host`, que obligaría a todos los consumidores a cargar la hoja global— en uno
**aditivo**, publicable como minor.

Detalle, alternativas descartadas y coste comparado:
[docs/deferred-default-pattern.md](docs/deferred-default-pattern.md).

## Dos namespaces, y por qué

| Namespace | Quién lo escribe | Quién lo lee |
|---|---|---|
| `--app-color-*` (público) | **La app** | La librería, como entrada |
| `--ds-color-*` (interno) | **La librería** | Los componentes, al pintar |

El público es contrato permanente: elige el prefijo con cuidado y documéntalo. El
interno puede cambiar sin avisar.

Error frecuente: exponer un solo namespace. Si la app escribe el mismo nombre que la
librería declara en `:host`, vuelves a la trampa del principio.

## Lo que los tokens NO arreglan

Un color escrito como clase o literal **no es un token**, es una constante compilada:

```ts
primary: 'bg-primary text-white',   // ← "text-white" no se puede personalizar
```

```scss
color: var(--ds-input-color, #fff);  // ← el fallback literal fija blanco para siempre
```

En una auditoría real sobre un design system de 21 componentes encontramos **~200
ocurrencias** de clases de color fijas en 12 ficheros y **18 literales** en 6 hojas de
estilo. Tokenizar la paleta no las toca: son trabajo aparte, componente a componente.

La convención que las resuelve es `on-*` (color de contenido sobre superficie):
[docs/token-architecture.md](docs/token-architecture.md).

## Las seis reglas

1. Ningún literal de color dentro de un componente, ni en estilos ni en mapas de clases.
2. Todo fallback de `var()` apunta a otro token, nunca a un literal.
3. Ningún componente declara tokens de paleta en su propio `:host`.
4. Nada de `text-white` / `text-black` fijos: van a tokens `on-*`.
5. Las opacidades de velos y hovers son token por tema, no una constante.
6. El componente nunca lee el tema en JavaScript.

## Glosario

| Término | Significado |
|---|---|
| **Custom property** | Variable CSS (`--x`). Se hereda, y por eso cruza el Shadow DOM |
| **`:host`** | Dentro de un shadow root, matchea el elemento anfitrión |
| **adoptedStyleSheets** | API con la que se adjunta una hoja a un shadow root |
| **Default diferido** | `var(--publico, valor)`: default solo si nadie lo define |
| **Token `on-*`** | Color de contenido sobre una superficie (`--color-on-primary`) |
| **Guaranteed-invalid** | Estado de una custom property no declarada; dispara el fallback de `var()` |
