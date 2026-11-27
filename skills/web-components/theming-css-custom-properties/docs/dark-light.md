# Modo claro / oscuro

Cómo repartir la responsabilidad entre la librería y la aplicación, y qué costes
esconde.

## El reparto

| Responsabilidad | Quién |
|---|---|
| Cuándo cambia el tema | **App** |
| El botón y dónde va | **App** |
| Persistencia (`localStorage`, backend, sesión) | **App** |
| Evitar el parpadeo inicial | **App** (script inline, inevitable) |
| Que los componentes obedezcan | **Librería** — y sale gratis |
| Que los tokens sean sobreescribibles | **Librería** |

La librería **no necesita JavaScript** para esto. Basta con que sus tokens sean
personalizables; el resto es un atributo en el DOM.

Corolario: no envíes un componente `<ds-theme-toggle>`. Un botón de tema es cromo de
aplicación —su posición, tamaño e icono los decide cada producto— y un design system
que empieza a enviar cromo opinado acaba con veinte props para configurarlo.

## El mecanismo

La app escribe un atributo y define dos paletas:

```css
:root, :root[data-theme='dark'] {
  --app-color-background: #2c2c2f;
  --app-color-text:       #ffffff;
}

:root[data-theme='light'] {
  --app-color-background: #ffffff;
  --app-color-text:       #1e1d1f;
}
```

Los componentes obedecen porque sus tokens leen ese namespace con
[default diferido](deferred-default-pattern.md). **Ningún componente cambia de código.**

### Usa el atributo sin `:root`

```css
[data-theme='light'] { … }     /* en vez de :root[data-theme='light'] */
```

Dos ventajas gratis:

**Misma especificidad que `:root`** (0,1,0), así que el CSS de la app —que se carga
después— siempre puede ganar sobre el de la librería si esta también envía paletas.

**Tematización por subárbol**: cualquier elemento puede portar un tema, no solo
`<html>`.

```html
<body data-theme="dark">
  <aside data-theme="light">
    <ds-card><!-- esta sale en claro --></ds-card>
  </aside>
</body>
```

Útil para paneles de previsualización, modales claros dentro de apps oscuras o vistas
de impresión.

## El parpadeo inicial

**No se puede resolver desde un módulo empaquetado.** Cualquier JS de la app o de la
librería se ejecuta después del primer pintado. La única solución es un script inline
en el HTML, antes de las hojas de estilo:

```html
<script>
  (function () {
    try {
      var t = localStorage.getItem('theme');
      document.documentElement.setAttribute(
        'data-theme', t === 'light' || t === 'dark' ? t : 'dark');
    } catch (e) {
      document.documentElement.setAttribute('data-theme', 'dark');
    }
  })();
</script>
```

Es responsabilidad de cada app. Lo máximo que puede hacer la librería es publicar el
snippet en su documentación.

## Estado en la aplicación

Reglas que evitan desincronización:

**Leer primero el DOM, después el almacenamiento.** El script inline ya decidió; si el
store arranca leyendo `localStorage` puede contradecirlo.

```ts
const leer = () => {
  const attr = document.documentElement.getAttribute('data-theme');
  if (attr === 'light' || attr === 'dark') return attr;      // el DOM manda
  try { const s = localStorage.getItem('theme'); if (s === 'light' || s === 'dark') return s; } catch {}
  return 'dark';
};
```

**Sincronizar entre pestañas** con el evento `storage`.

**Guardar todos los accesos a `localStorage`** en `try/catch`: en modo privado lanzan.

## Qué NO es un riesgo

**Hidratación.** Conmutar el tema solo cambia valores de custom properties: es un
repintado, no un re-render. Ni React ni Angular se enteran, y el árbol de componentes
no se toca. Por construcción no puede romper nada.

Con SSR sí hay un matiz: el HTML servido debe llevar ya el atributo, y `localStorage`
no existe en servidor. Se resuelve con una cookie leída en el render.

**Rendimiento.** Un cambio de custom property en `<html>` provoca un repintado, no un
recálculo de layout, salvo que algún token afecte a dimensiones.

## El riesgo que sí importa: el rollout parcial

Este es el que gobierna el calendario, y no tiene que ver con el mecanismo.

Si publicas el conmutador de tema con solo una parte de los componentes convertidos,
al pasar a claro obtienes una página blanca con los componentes no convertidos
**pintando texto blanco sobre blanco**. Eso es peor que no tener modo claro.

En un design system real de 21 componentes, la conversión pendiente eran ~200
ocurrencias de color fijo en 12 ficheros, muy desigualmente repartidas: los dos
componentes más caros concentraban casi la mitad.

**Estrategia que lo evita**, por secuencia y no por código:

| Fase | Qué | Visible |
|---|---|---|
| 1 | Hacer los tokens personalizables (default diferido) | Nada cambia |
| 2 | Convertir componentes por lotes, del más barato al más caro | Nada cambia |
| 3 | Habilitar el conmutador en las apps | Ahora sí |

Lo importante: **la librería nunca queda en un estado donde el tema alternativo se
pueda activar y se vea roto**.

Orden recomendado para la fase 2: los de superficie simple primero (icon, card,
divider), los de formulario después, y al final los de navegación complejos, cuyas
variables locales suelen asumir un fondo concreto.

## Límites conocidos

**Elementos montados en `document.body`.** Toasts, modales en top layer y portales
siguen el tema de la raíz, no el de un subárbol tematizado. Es coherente —son
globales— pero conviene documentarlo antes de que alguien lo reporte como bug.

**Preferencia del sistema.** No la apliques automáticamente desde el CSS de la
librería con `prefers-color-scheme`: introduce un comportamiento que el consumidor no
pidió. Expónla como una opción `'system'` que la app resuelve a un valor concreto y
escribe en el atributo. El CSS se queda determinista.

## Checklist

- [ ] Los tokens son personalizables (si no, nada de lo demás funciona).
- [ ] Script inline antes de las hojas de estilo.
- [ ] El estado lee el DOM antes que el almacenamiento.
- [ ] Sincronización entre pestañas.
- [ ] Accesos a `localStorage` en `try/catch`.
- [ ] Cada superficie asignada tiene su color de contenido (`on-*`).
- [ ] Contraste verificado en ambos temas.
- [ ] El conmutador no se expone hasta que el catálogo esté convertido.
