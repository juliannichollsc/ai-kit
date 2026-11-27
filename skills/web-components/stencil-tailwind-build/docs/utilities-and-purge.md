# Utilidades dentro del Shadow DOM, y el purge

## Cómo llega una utilidad al interior de un componente

Un shadow root está aislado del CSS del documento. Sin embargo esto funciona:

```tsx
@Component({ tag: 'ds-card', shadow: true })
export class DsCard {
  render() {
    return <div class="bg-primary text-white rounded-lg p-4">…</div>;
  }
}
```

Funciona porque Stencil, al haber un `globalStyle`, **lo adjunta dentro de cada shadow
root** con `adoptedStyleSheets`. Comprobable en el DOM:

```js
document.querySelector('ds-card').shadowRoot.adoptedStyleSheets
// [0] → la hoja global completa: utilidades + lo que haya en ella
// [1] → los estilos propios del componente
```

Sin esa inyección, `bg-primary` no existiría dentro del componente y no pintaría nada.

### Coste a tener en cuenta

La hoja global se comparte entre shadow roots (es el mismo objeto `CSSStyleSheet`, no
una copia por instancia), así que el coste en memoria es asumible. Pero **es la hoja
entera**: si tu CSS global pesa, todos los componentes cargan con ese peso.

Consecuencia práctica: mantén el `globalStyle` acotado a utilidades y tokens. Los
estilos de un componente concreto van en su propio `styleUrl`, no en el global.

---

## El purge

```js
// tailwind.config.js
content: ["./src/**/*.{html,ts,tsx}"],
```

Tailwind escanea esos ficheros buscando **cadenas literales** y elimina lo que no
encuentre. En una librería de componentes esto tiene dos implicaciones fuertes.

### Lo que sobrevive

Clases escritas literales, típicamente en mapas de constantes:

```ts
const VARIANTES = {
  primary: 'bg-primary text-white hover:bg-primary-dark',   // ✅ Tailwind las ve
  danger:  'bg-error text-white hover:bg-error-dark',
};
```

Este patrón —mapas de strings literales— **no es casualidad**: es lo que hace compatible
Tailwind con una librería de componentes. Ver
[component-structure.md](component-structure.md).

### Lo que desaparece

Cualquier clase compuesta en runtime:

```ts
const cls = `border-${lado}-${grosor}`;        // ❌ purgada
const cls = `bg-${color}`;                      // ❌ purgada
const cls = cond ? 'bg-primary' : 'bg-error';   // ✅ ambas literales, sobreviven
```

El fallo es **silencioso y solo en producción**: en desarrollo, con el purge relajado o
con el CSS completo cargado, todo se ve bien.

### El safelist

Para las que no puedes evitar componer:

```js
safelist: [
  { pattern: /^(border-(t|r|b|l)-\[(1|2|3|4)px\])$/ },
  { pattern: /^(m|p)(x|y|t|r|b|l)?-(0|1|2|4|6|8)$/ },
  'bg-primary', 'bg-secondary',
],
```

Acepta strings sueltos y patrones. Los patrones son preferibles cuando hay
combinatoria, pero **ojo con el tamaño**: un patrón laxo puede inflar el CSS con cientos
de clases que nadie usa.

### Verificación obligatoria

Cada vez que añadas clases, comprueba el CSS compilado. No confíes en que "debería
estar":

```bash
for c in text-on-primary bg-surface border-accent; do
  echo "$c: $(grep -c "\.$c{" src/styles/tailwind.css)"
done
```

Un `0` significa que se purgó.

---

## El `content` en un monorepo

Si los mapas de clases viven en un paquete y los componentes en otro, el `content` tiene
que cubrir ambos:

```js
content: [
  "./src/**/*.{html,ts,tsx}",
  "../tokens/src/**/*.ts",        // otro paquete del workspace
],
```

Es una fuente de purgas inesperadas cuando alguien mueve código entre paquetes.

---

## Clases que llegan desde fuera

Si expones props tipo `customClasses` para que el consumidor pase clases:

```tsx
<div class={`${base} ${this.customClasses ?? ''}`}>
```

**Solo funcionarán las clases que ya estén compiladas en tu globalStyle.** El consumidor
no puede inventar `bg-[#ff0000]` y esperar que exista: Tailwind escaneó tu código, no el
suyo.

Documéntalo explícitamente, porque es una expectativa que casi todo consumidor tiene al
principio. Las alternativas reales para él son `::part()` y las custom properties.

---

## La indirección de color

Ninguna entrada de color debe contener un literal:

```js
colors: {
  primary: {
    DEFAULT: "var(--ds-color-primary)",
    light:   "var(--ds-color-primary-light)",
    100:     "var(--ds-color-primary-100)",
  },
}
```

Así `bg-primary` genera `background-color: var(--ds-color-primary)`, y el color real lo
decide la variable. Es lo que permite tematizar sin recompilar la librería.

Cómo diseñar esas variables para que sean personalizables desde la app —y la trampa que
lo impide— está en la skill
[`theming-css-custom-properties`](../../theming-css-custom-properties/SKILL.md).

---

## Checklist al tocar estilos

- [ ] ¿Corrió el prebuild de estilos, o solo el build de componentes?
- [ ] ¿Las clases nuevas están escritas literales, o compuestas?
- [ ] Si son compuestas, ¿están en el `safelist`?
- [ ] ¿Lo verificaste en el CSS compilado, no solo en el navegador en dev?
- [ ] ¿El `content` cubre todos los ficheros donde hay clases?
- [ ] ¿El color va por variable y no por literal?
- [ ] ¿Los estilos específicos del componente están en su `styleUrl`, no en el global?
