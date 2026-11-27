# ¿CSS Anchor Positioning nativo o Floating UI?

## Estado del nativo (2026)

CSS Anchor Positioning es **Baseline 2026**: Chrome/Edge 125+, Firefox 131+, Safari
18.2+ — alrededor del 88–91% del tráfico global. La pieza que llega más tarde es
`@position-try` completo, que requiere **Safari 18.4+**. La colocación básica
(`anchor()`, `position-anchor`) funciona en los tres motores.

La Popover API (`popover`, `showPopover()`, `togglePopover()`) es complementaria y
está disponible desde antes: resuelve el *cuándo* (mostrar/ocultar, Escape,
light-dismiss, top layer) mientras Anchor Positioning resuelve el *dónde*. Juntas
cubren el grueso de lo que hacía una librería de tooltips.

## Tabla de decisión

| Necesitas | Nativo | Floating UI |
|---|---|---|
| Tooltip/popover simple, navegadores modernos | ✅ preferible | innecesario |
| Cero JavaScript de posicionamiento | ✅ | ❌ |
| Top layer, Escape y light-dismiss gratis | ✅ (Popover API) | ❌ lo implementas tú |
| Limitar la altura al espacio disponible (`size()`) | ⚠️ parcial | ✅ |
| Igualar el ancho del panel al del trigger | ⚠️ `anchor-size()` | ✅ |
| Virtual elements (menú contextual siguiendo el ratón) | ❌ | ✅ |
| Soporte de navegadores antiguos / corporativos | ❌ | ✅ |
| Control fino del orden de colisión | ⚠️ `position-try-fallbacks` | ✅ middleware |
| React Native, canvas, WebGL | ❌ | ✅ multiplataforma |
| Ya tienes Popper y quieres migración mecánica | ❌ | ✅ |

## Nativo: forma mínima

```css
.trigger  { anchor-name: --mi-ancla; }

.panel {
  position: absolute;
  position-anchor: --mi-ancla;
  top: anchor(bottom);
  left: anchor(left);
  margin-top: 6px;
  position-try-fallbacks: flip-block, flip-inline;   /* el equivalente a flip() */
}
```

Con Popover API para el ciclo de vida:

```html
<button popovertarget="menu" class="trigger">Abrir</button>
<div id="menu" popover class="panel">…</div>
```

`popover` te da: capa superior (sin peleas de `z-index` ni `overflow: hidden`),
cierre con `Escape`, cierre al hacer clic fuera y gestión de foco básica. Eso es
precisamente lo que una librería de posicionamiento **no** hace.

## Estrategia de convivencia

Lo razonable en un design system con soporte amplio es progresivo:

```css
.panel { /* fallback: posición JS de Floating UI */ }

@supports (anchor-name: --x) {
  .panel { /* ruta nativa */ }
}
```

O al revés, y más práctico: usar Popover API **siempre** (soporte muy amplio, y su
degradación es benigna) y dejar el posicionamiento en Floating UI hasta que tu
matriz de navegadores permita retirar la librería.

## Por qué esto importa si vienes de Popper

Popper está en modo mantenimiento y su autor construyó Floating UI como sucesor. No
hay razón para empezar algo nuevo sobre Popper. Pero tampoco hay razón para migrar a
Floating UI si tu caso es un tooltip simple y tu matriz de navegadores ya es
Baseline 2026: ahí el destino correcto es el nativo, y migrar a Floating UI sería
pagar dos veces.

Regla práctica:

- **Componente nuevo + navegadores modernos** → nativo (Popover API + anchor).
- **Componente existente sobre Popper** → Floating UI (migración mecánica, ver
  [migrating-from-popper.md](migrating-from-popper.md)).
- **Necesitas `size()`, virtual elements o soporte antiguo** → Floating UI, sin duda.

## Limitaciones del nativo que suelen sorprender

1. **`anchor-name` no cruza el Shadow DOM.** El ancla y el posicionado deben estar en
   el mismo árbol, o el posicionado en el top layer con el ancla accesible. En un web
   component con `shadow: true` esto condiciona dónde puedes declarar el ancla.
2. **No hay callback.** No puedes reaccionar en JS al placement final elegido, cosa
   que sí da `computePosition` (devuelve `placement`). Si tu flecha o tus estilos
   dependen del lado final, necesitas selectores CSS por fallback, no lógica JS.
3. **`position-try-fallbacks` es declarativo**: eliges entre un conjunto de intentos,
   no compones una cadena arbitraria como con middleware.
4. **`anchor-size()`** cubre igualar dimensiones, pero acotar al espacio disponible
   del viewport (lo que hace `size()` con `availableHeight`) sigue siendo más
   expresivo en la librería.

## Fuentes

- MDN: `anchor-name`, `position-anchor`, `position-try-fallbacks`, `anchor()`, `anchor-size()`
- MDN: Popover API
- floating-ui.com/docs/motivation
