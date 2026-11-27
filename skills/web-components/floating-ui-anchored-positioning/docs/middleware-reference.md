# Referencia de middleware

## Orden canónico

```
offset()  →  shift() / flip() / autoPlacement() / size() / inline()  →  arrow() / hide()
```

`offset()` **siempre primero** (modifica el punto de partida). `arrow()` y `hide()`
**siempre al final** (leen coordenadas ya definitivas). El bloque central se ordena
según el comportamiento que quieras: colocar uno antes o después de otro **produce
resultados distintos**, y eso es intencional.

Comentario literal del código de Shoelace: *"Floating UI middlewares are order
dependent"*.

## offset

Separación entre referencia y flotante. Siempre el primero.

```js
offset(10)                                     // distancia en el eje principal
offset({ mainAxis: 10, crossAxis: 0, alignmentAxis: null })
offset(({ rects, placement }) => rects.reference.height / 2)   // dinámico
```

| Opción | Qué hace |
|---|---|
| `mainAxis` | Distancia perpendicular a la referencia (lo habitual) |
| `crossAxis` | Desplazamiento lateral (el *skidding* de Popper) |
| `alignmentAxis` | Como `crossAxis` pero solo para placements con `-start`/`-end`; lo sobreescribe |

Acepta valores negativos (solapar la referencia) y una función que recibe el estado,
útil para offsets proporcionales al tamaño.

## flip

Cambia el placement al opuesto cuando no cabe. **No encoge nada.**

| Opción | Default | Qué hace |
|---|---|---|
| `mainAxis` | `true` | Comprueba desbordamiento en el eje principal |
| `crossAxis` | `true` | Eje perpendicular; acepta `'alignment'` |
| `flipAlignment` | `true` | `top-start` → `top-end` si `start` no cabe |
| `fallbackPlacements` | `[opuesto]` | Lista explícita de placements a intentar |
| `fallbackStrategy` | `'bestFit'` | `'bestFit'` o `'initialPlacement'` cuando nada cabe |
| `fallbackAxisSideDirection` | `'none'` | `'start'` / `'end'` para saltar al eje perpendicular |

`fallbackAxisSideDirection` es la opción infravalorada: permite que un dropdown que no
cabe ni arriba ni abajo se coloque a un lado. Muy útil en móvil.

```js
flip({
  fallbackAxisSideDirection: 'start',
  fallbackPlacements: ['top-start', 'right-start'],
})
```

## shift

Desliza el flotante a lo largo de su eje para mantenerlo visible. **No cambia el
placement.** Es el `preventOverflow` de Popper.

```js
shift({ padding: 8 })
shift({ padding: 8, limiter: limitShift() })          // evita que se despegue del ancla
shift({ crossAxis: true })                             // también en el eje cruzado
```

`limitShift()` impide que el flotante se separe tanto de la referencia que pierda la
relación visual (importante si hay flecha). Acepta `offset` y `mainAxis`/`crossAxis`.

### flip + shift juntos

Es la combinación más habitual y la que más se configura mal. Guía práctica:

- Placement **sin** alineación (`'bottom'`): `flip()` primero, luego `shift()`.
- Placement **con** alineación (`'bottom-start'`): considera
  `flip({ crossAxis: 'alignment' })` para que la alineación no pelee con el shift.
- Añade siempre `limiter: limitShift()` si el componente tiene flecha.

## size

Modifica el **tamaño** del flotante. No existía en Popper y resuelve el problema más
común de los dropdowns.

```js
size({
  padding: 8,
  apply({ availableWidth, availableHeight, rects, elements }) {
    Object.assign(elements.floating.style, {
      maxHeight: `${Math.max(0, availableHeight)}px`,
      maxWidth:  `${Math.max(0, availableWidth)}px`,
      minWidth:  `${rects.reference.width}px`,   // igualar al trigger
    });
  },
})
```

`availableWidth` y `availableHeight` **pueden ser negativos** — acota siempre con
`Math.max(0, …)`.

**Orden respecto a `flip()`**: `size()` *después* de `flip()` para estrategia
best-fit (el default, prueba a cambiar de lado y luego encoge). `size()` *antes* si
prefieres mantener el placement inicial aceptando un tamaño mínimo.

Alternativa a mutar estilos directamente (lo que hace Shoelace): exponer el espacio
disponible como custom properties y dejar que el CSS decida.

```js
apply({ availableHeight, elements }) {
  elements.floating.style.setProperty('--auto-size-available-height', `${availableHeight}px`);
}
```

Los middleware que **aportan datos** (`arrow`, `hide`), los de colocación dinámica
(`autoPlacement`, `inline`) y cómo escribir uno propio están en
[advanced-middleware.md](advanced-middleware.md).

## Fuentes

- floating-ui.com/docs/middleware · `/offset` `/flip` `/shift` `/size`
- shoelace-style/shoelace → `src/components/popup/popup.component.ts`
