# La trampa de `:host, :root`

El fallo más común y más silencioso en librerías de web components tematizables.

## Cómo se llega a él

Escribes una paleta. Quieres que sirva tanto si el componente vive suelto como si la
hoja se carga en el documento, así que pones los dos selectores:

```css
:host, :root {
  --ds-color-primary: #f9a01b;
  --ds-color-background: #2c2c2f;
}
```

Parece razonable. En el documento, `:host` no matchea nada —solo es válido dentro de un
shadow root— así que los tokens acaban en `<html>` vía `:root`. El `:host` parece
código muerto e inofensivo.

**No lo es.**

## Qué pasa realmente

Los compiladores de web components que soportan una "hoja global" la inyectan **también
dentro de cada shadow root**. Stencil lo hace con `globalStyle`; otros tienen
equivalentes. Es necesario: sin eso, las clases de utilidad que escribes en el markup
del componente no pintarían nada.

Comprobación en el DOM real:

```js
document.querySelector('ds-card').shadowRoot.adoptedStyleSheets
// [0] → ":host, :root { --ds-color-primary: #f9a01b; … }  .bg-primary{…}"
// [1] → los estilos propios del componente
```

Ahí dentro, `:host` **sí matchea**: es el propio `<ds-card>`. Así que la paleta se
escribe **directamente sobre el elemento anfitrión**.

## Por qué eso rompe la personalización

La regla de CSS que lo explica:

> Una declaración puesta en el elemento gana siempre sobre el valor heredado.

No es una cuestión de especificidad, ni de orden de carga, ni de `!important`. **La
herencia solo se consulta cuando el elemento no tiene valor propio.** Si el host tiene
`--ds-color-background` declarada, el valor que venía heredado de `<html>` ni siquiera
entra en la ecuación.

## La medición

Sobre un componente real, con la app definiendo un override en el documento:

```
--ds-color-background en <html>        = #fff          ← la app sí lo define
--ds-color-background en el host       = #2c2c2f       ← el componente lo re-declara
background-color computado en el shadow = rgb(44,44,47) ← se pinta el del componente
```

El override llega hasta la puerta del componente y muere ahí.

## Por qué nadie lo detecta

Tres razones que lo hacen especialmente traicionero:

**No hay error.** Ni en consola, ni en el build, ni en los tests. El componente se ve
perfectamente: usa su color por defecto.

**El consumidor cree que funciona.** Su CSS es correcto, sus DevTools muestran la
variable bien puesta en `<html>`, y sus propios componentes de Light DOM sí cambian.
Solo los de la librería ignoran el ajuste.

**Los colores suelen parecerse.** Si el naranja de marca del consumidor y el de la
librería son similares, la diferencia pasa desapercibida durante meses.

En un caso real, una aplicación llevaba tiempo con un puente de marca escrito
(`--ds-color-primary: var(--mi-marca)`) que **no estaba surtiendo ningún efecto** dentro
de los componentes, y nadie lo había reportado.

## Qué sí funciona y qué no

| Mecanismo | ¿Personalizable desde la app? | Por qué |
|---|---|---|
| Props tipo `customClasses` | ✅ | Se concatenan a las clases del componente |
| `::part(x)` | ✅ | Mecanismo estándar; atraviesa el shadow root |
| Variables por componente `--ds-<comp>-*` | ✅ | **Nadie las declara en `:host`**, así que heredan |
| Tokens de paleta `--ds-color-*` | ❌ | Anulados por el `:host` |
| CSS plano sobre elementos internos | ❌ | Encapsulación; es el comportamiento correcto |

Fíjate en la asimetría de las dos filas centrales: **la diferencia no es el tipo de
variable, es si alguien la declara en `:host` o no.** Esa observación es la que lleva
directamente a la solución.

## Cómo verificar si tu librería lo tiene

```js
// en la consola del navegador, con un componente en la página
const el = document.querySelector('ds-card');
[...el.shadowRoot.adoptedStyleSheets].forEach((h, i) => {
  const txt = [...h.cssRules].map(r => r.cssText).join('\n');
  const m = txt.match(/:host[^{]*\{[^}]*--[a-z-]+:/);
  console.log(i, m ? '⚠️ declara tokens en :host → ' + m[0].slice(0, 60) : 'ok');
});
```

Y la prueba funcional, más rápida todavía:

```js
document.documentElement.style.setProperty('--ds-color-primary', 'red');
// ¿cambió algún componente? Si no, tienes la trampa.
```

## Las tres salidas

**1. Quitar `:host` del selector de la paleta.** Los tokens viven solo en `:root` y
heredan. Es lo que hacen las librerías maduras del ecosistema.

*Coste*: la hoja global pasa de opcional a **obligatoria**. Un consumidor que solo
importe los custom elements sin cargar el CSS se queda sin colores. Es un cambio
**breaking** de contrato.

**2. Default diferido.** Mantener el `:host` pero hacer que su valor consulte primero un
namespace público. No rompe nada y es lo que recomendamos:
[deferred-default-pattern.md](deferred-default-pattern.md).

**3. `:host-context()`.** Permitiría al `:host` reaccionar a un ancestro. **Descartado**:
no está estandarizado y solo funciona en Chromium.

## Regla para el futuro

> Ningún componente debe declarar tokens de paleta sobre su propio `:host` con valores
> literales. Si necesita defaults, que los difiera a un namespace público.

Y su corolario, que aplica también a los estilos propios de cada componente: si el
`.scss` de un componente declarara `:host { --ds-color-background: … }`, produciría
exactamente el mismo bloqueo, aunque la hoja global estuviera bien.
