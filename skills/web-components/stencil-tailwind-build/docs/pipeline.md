# El pipeline de build

## Por qué hacen falta dos compiladores

Stencil compila componentes; Tailwind compila CSS. No se conocen entre sí. El puente es
`globalStyle`: Stencil acepta **un fichero CSS ya compilado** y lo distribuye. Así que
Tailwind tiene que correr **antes**.

De ahí sale una cadena que hay que encadenar explícitamente, y cuyo eslabón débil es el
primero.

---

## Etapa 1 — Los estilos

```json
{
  "scripts": {
    "prebuild":     "npm run build:styles",
    "build:styles": "sass ./src/styles/tailwind.scss ./src/styles/temp.css && tailwindcss -i ./src/styles/temp.css -o ./src/styles/tailwind.css --minify && rimraf ./src/styles/temp.css",
    "build:styles:watch": "sass --watch ./src/styles/tailwind.scss:./src/styles/temp.css & tailwindcss -i ./src/styles/temp.css -o ./src/styles/tailwind.css --watch",
    "build":        "stencil build --docs"
  }
}
```

Tres pasos:

1. **Sass** compila el `.scss` —que contiene las directivas `@tailwind` y las custom
   properties de la paleta— a un CSS intermedio.
2. **Tailwind** procesa ese intermedio: expande las directivas, escanea el `content`,
   purga y minifica.
3. **Limpieza** del intermedio.

> **La trampa número uno.** `stencil build` a secas **no** ejecuta esto. El hook
> `prebuild` solo se dispara con `npm run build`. Si alguien corre el binario de
> Stencil directamente, compila con el CSS anterior y no ve sus cambios. Si el proyecto
> usa un orquestador (Nx, Turbo…), asegúrate de que el target invoca el script de npm y
> no el binario.

**Todo lo generado va al `.gitignore`:**

```gitignore
src/styles/tailwind.css
src/styles/*.map
src/components.d.ts
dist/
```

---

## Etapa 2 — Stencil

```ts
// stencil.config.ts
export const config: Config = {
  namespace: 'ds',
  globalStyle: 'src/styles/tailwind.css',   // ← la salida de la etapa 1
  globalScript: 'src/global/app.ts',
  outputTargets: [ /* … */ ],
};
```

Salidas típicas:

| Salida | Para qué |
|---|---|
| `dist/<ns>/<ns>.css` | Hoja global para el documento del consumidor |
| `dist/<ns>/<ns>.esm.js` + chunks | Runtime lazy y componentes |
| `dist/components/` | Custom elements tree-shakeables |
| `dist/types/` | Declaraciones, incluido `components.d.ts` |
| `loader/` | Registro de custom elements |
| `readme.md` por componente | Con el output target `docs-readme` |
| Bindings de framework | Con `angularOutputTarget`, `reactOutputTarget`, `vueOutputTarget` |

**Lo importante**: el `globalStyle` no acaba solo en el documento. Stencil lo adjunta
**también dentro de cada shadow root**, y por eso las utilidades funcionan en el
interior de los componentes. Detalle en
[utilities-and-purge.md](utilities-and-purge.md).

---

## Etapa 3 — Post-proceso (si lo hay)

Es habitual encadenar scripts propios después de Stencil: parchear el loader, copiar
assets, generar manifiestos. Dos avisos:

**Idempotencia.** Un script que parchea un artefacto debe detectar si ya lo hizo. Si no,
un segundo build produce un resultado distinto del primero.

**Artefactos versionados.** Si el post-proceso escribe en ficheros que están en git,
cada build ensuciará el `git status`. Decide una de dos: ignóralos, o asume que hay que
descartarlos cuando el cambio no va sobre ellos.

```bash
git checkout -- ruta/generada    # limpiar ruido antes de commitear
```

---

## Orden de dependencias

```
build:styles → stencil build → post-proceso
                    │
                    ├─ wrapper Angular  (ng-packagr)
                    ├─ wrapper React    (tsc contra dist/types)
                    └─ wrapper Vue      (tsc contra dist/types)
```

Los wrappers tipan contra el `.d.ts` **compilado** del núcleo, así que sin build previo
no hay tipos que resolver. Declara la dependencia en tu orquestador (`dependsOn`) en
lugar de confiar en que la gente recuerde el orden.

Un efecto en cascada que no es obvio: si algún generador posterior consume el **CSS ya
compilado** —por ejemplo para derivar estilos a otra plataforma—, un estilo obsoleto por
saltarse la etapa 1 se propaga en silencio a esa salida también.

---

## Storybook depende del build

Si Storybook sirve `dist` estáticamente e importa la hoja compilada, **arrancarlo sin
compilar produce una página sin estilos y sin errores**. Encadénalo siempre:

```json
{ "scripts": { "prestorybook": "npm run build", "storybook": "storybook dev -p 6006" } }
```

---

## Bucle de desarrollo

Tres procesos en paralelo:

```bash
npm run build:styles:watch     # SCSS + Tailwind
npx stencil build --watch      # componentes
npm run storybook              # con HMR
```

Es lo que evita el ciclo de "edito, no veo el cambio, rebuild completo".

---

## Verificación tras cada cambio de estilos

```bash
# ¿se regeneró?
ls -la src/styles/tailwind.css

# ¿mi clase sobrevivió?
grep -c '\.mi-clase{' src/styles/tailwind.css

# ¿llegó a dist, que es lo que consume el usuario?
grep -c 'mi-clase' dist/<ns>/<ns>.css
```

La segunda es la que caza los problemas de purge, y la tercera los de un build que se
quedó a medias.

---

## Avisos benignos frecuentes

- Warnings de configuración de npm por opciones específicas de pnpm en `.npmrc`. Ruido.
- Avisos del orquestador sobre servicios en la nube no conectados. No bloquean.
- Aviso de versión nueva de Storybook al arrancar. Informativo.

Conviene saber cuáles son benignos para no perseguirlos cuando algo falla de verdad.
