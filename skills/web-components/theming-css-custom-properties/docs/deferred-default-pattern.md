# El patrón de default diferido

La forma de que los colores de un componente sean **valores por defecto** y no
imposiciones. Resuelve [la trampa de `:host`](the-host-trap.md) sin romper
compatibilidad.

## El cambio

```css
/* ANTES — imposición: el componente fija el valor sobre sí mismo */
:host, :root {
  --ds-color-background: #2c2c2f;
}

/* DESPUÉS — default: el componente pregunta antes de decidir */
:host, :root {
  --ds-color-background: var(--app-color-background, #2c2c2f);
}
```

Una línea por token. El fichero de la paleta es el único que se toca.

## Por qué funciona

La clave está en **dónde se resuelve el valor**.

La declaración sigue estando sobre el host, así que el componente se autoabastece. Pero
el valor `var(--app-color-background, #2c2c2f)` **se resuelve en el contexto del
elemento host**. Y ahí:

- `--app-color-background` **no está declarada en el host** (la librería nunca la
  escribe), así que se busca por herencia hacia arriba.
- Si la app la definió en `<html>` o en cualquier ancestro, se hereda y gana.
- Si nadie la definió, la propiedad está *guaranteed-invalid* y `var()` usa el fallback.

Es decir: recuperamos la herencia sin renunciar al autoabastecimiento.

## Verificación

Medido en un navegador real, sobre el build compilado de una librería, y en el
escenario más desfavorable: una página que **no carga la hoja global** de la librería,
solo su bundle JS.

```html
<style> html { --app-color-background: rgb(1,2,3); } </style>
<script type="module" src="./dist/ds/ds.esm.js"></script>
<ds-card>contenido</ds-card>
```

Resultado:

```
--app-color-background que pone el consumidor   = rgb(1,2,3)
--ds-color-background resuelto en el host       = rgb(1,2,3)   ← pasa
background pintado DENTRO del shadow root       = rgb(1, 2, 3) ← llega al interior
--ds-color-primary (sin override del consumidor) = #f9a01b     ← cae al default
```

Los cuatro comportamientos esperados, confirmados a la vez.

## Comparado con quitar `:host`

| | Quitar `:host` | Default diferido |
|---|---|---|
| Ficheros a tocar | 1 (un selector) | 1 (N declaraciones) |
| ¿Breaking? | **Sí** | **No** |
| Componente sin la hoja global | Se queda sin colores | Conserva sus defaults |
| Override del consumidor | Funciona | Funciona |
| Versión a publicar | Major | **Minor** |
| Migración obligatoria de consumidores | Sí | No |

La diferencia de fondo: quitar `:host` convierte la hoja global en un requisito;
el default diferido no cambia ningún requisito.

## Coste real

Escala con el número de **declaraciones**, no de usos. En una auditoría sobre un
design system real:

| | Cantidad | ¿Hay que tocarlo? |
|---|---|---|
| Declaraciones de la paleta | 122 | **Sí** (un fichero) |
| Usos en la config de utilidades | 106 | No |
| Usos en estilos de componentes | 105 | No |
| Usos en estilos inline (TSX/TS) | 73 | No |

284 puntos de consumo intactos. Es una transformación mecánica y automatizable sobre un
único bloque.

## Elección de nombres

Necesitas **dos namespaces** y no puedes usar el mismo para ambos, o vuelves a la
trampa.

| Namespace | Ejemplo | Quién escribe | Estabilidad |
|---|---|---|---|
| Público (entrada) | `--app-color-primary` | La aplicación | **Contrato permanente** |
| Interno (salida) | `--ds-color-primary` | La librería | Puede cambiar |

Criterios para el público:

- **Prefijo corto y distintivo.** Se escribirá muchas veces en cada app.
- **Que no choque** con la convención de variables por componente (`--ds-<comp>-*`), o
  producirás confusión al leer código ajeno.
- **Decídelo antes de publicar.** Renombrarlo después es breaking de verdad.

## Migración desde el estado roto

Un detalle que suaviza la adopción: los consumidores que ya escribían el token interno
(`--ds-color-primary: …`) **no estaban obteniendo ningún efecto**. Su migración es
renombrar el prefijo en un fichero, y pasan de "no funciona" a "funciona".

No hay que deshacer nada ni mantener compatibilidad hacia atrás con un comportamiento
que nunca existió.

## Variantes que NO funcionan

**Auto-referencia.** Tentador y roto:

```css
:host { --ds-color-primary: var(--ds-color-primary, #f9a01b); }  /* ❌ */
```

Una custom property que se referencia a sí misma es un ciclo: la propiedad queda
*guaranteed-invalid* y ni siquiera aplica el fallback. Por eso hacen falta dos nombres.

**Poner el fallback solo en la capa de utilidades.** Por ejemplo, en la config del
motor de CSS:

```js
primary: { DEFAULT: "var(--app-color-primary, var(--ds-color-primary))" }
```

Funciona para las utilidades, pero **no** para los `var(--ds-color-*)` escritos
directamente en los estilos de los componentes ni en estilos inline. Resultado:
comportamiento inconsistente, unos sitios personalizables y otros no. Peor que no
hacerlo.

**`@layer` alrededor de la paleta.** Las capas resuelven conflictos de especificidad
entre reglas, pero aquí el problema no es la especificidad: es que la declaración está
*en el elemento*. Las capas no cambian la relación entre valor propio y heredado.

## Cómo aplicarlo

La transformación es regular, así que conviene automatizarla y revisar el resultado:

```python
import re
# sobre el bloque de la paleta unicamente
def diferir(m):
    nombre, valor = m.group(1), m.group(2).strip()
    return f'--ds-{nombre}: var(--app-{nombre}, {valor})'

nuevo = re.sub(r'--ds-([a-z0-9-]+):\s*([^;}]+)', diferir, bloque_paleta)
```

Después: compilar, y verificar con el experimento de arriba antes de publicar. La
comprobación mínima es que un token sin override siga dando su valor por defecto — es
donde falla un reemplazo mal hecho.
