# Diagnóstico: medir en vez de suponer

Los problemas de CSS en Shadow DOM son especialmente engañosos porque **fallan en
silencio**: no hay error, el componente se ve bien, y solo ignora al consumidor. La
única forma fiable de resolverlos es medir el DOM real.

## El orden correcto

Cuatro comprobaciones, de la más barata a la más cara. No saltes pasos.

---

## 1. ¿Se recompiló el CSS?

La causa más frecuente y la más tonta. En librerías con un preprocesado de estilos
separado del build de componentes, es habitual que el comando de compilación de
componentes **no** recompile los estilos.

```bash
ls -la src/styles/salida.css
ls -la dist/**/salida.css
```

Si son anteriores a tu edición, ahí está el problema. Usa el comando que encadena
ambos.

---

## 2. ¿La clase sobrevivió al purge?

Si usas un motor con eliminación de CSS no utilizado:

```bash
grep -c '\.text-on-primary{' dist/estilos.css      # 1 = existe · 0 = purgada
```

Un `0` significa que la clase no aparece escrita literal en ningún fichero escaneado.
Escríbela literal o añádela a la lista de excepciones.

---

## 3. ¿Dónde y con qué selector se declara el token?

Esto es lo que destapa la [trampa de `:host`](the-host-trap.md):

```python
import re
s = open('dist/estilos.css').read()
for m in re.finditer(r'([^{}]{0,60})\{[^{}]*--ds-color-background:', s):
    print(f"pos {m.start():6d}  selector: ...{m.group(1)[-58:]}")
```

Si el selector incluye `:host`, ya tienes el diagnóstico.

Y para confirmar que el bloque no está encerrado en un `@media` o `@layer`:

```python
pre = s[:s.index('--ds-color-background:')]
print("llaves abiertas netas:", pre.count('{') - pre.count('}'))
```

`0` significa que está al nivel superior.

---

## 4. Medir en el navegador (la definitiva)

Cuando el CSS parece correcto y aun así no se aplica. Con la librería servida y un
componente en la página:

```js
const puppeteer = require('puppeteer');

(async () => {
  const b = await puppeteer.launch({ args: ['--no-sandbox'] });
  const p = await b.newPage();
  await p.goto('http://localhost:PUERTO/pagina.html', { waitUntil: 'networkidle2' });
  await new Promise(r => setTimeout(r, 2000));   // dejar hidratar

  console.log(JSON.stringify(await p.evaluate(() => {
    const el = document.querySelector('ds-card');
    const sr = el.shadowRoot;
    const dentro = sr.querySelector('[part="root"], div');

    return {
      // ¿qué valor tiene el token en el documento?
      enHtml: getComputedStyle(document.documentElement)
                .getPropertyValue('--ds-color-background').trim(),
      // ¿y en el host del componente?
      enHost: getComputedStyle(el)
                .getPropertyValue('--ds-color-background').trim(),
      // ¿qué se pinta de verdad dentro?
      computado: dentro && getComputedStyle(dentro).backgroundColor,
      clases: dentro && dentro.className,
      // ¿qué hojas hay adjuntas al shadow root, y declaran tokens en :host?
      hojas: [...(sr.adoptedStyleSheets || [])].map(h => {
        const txt = [...h.cssRules].map(r => r.cssText).join('\n');
        return {
          declaraTokens: /--[a-z-]+:/.test(txt),
          selectorHost: (txt.match(/:host[^{]*\{[^}]*--[a-z-]+:[^;]*/) || [''])[0].slice(0, 80),
        };
      }),
    };
  }), null, 2));

  await b.close();
})();
```

### Tabla de lectura

| Si ves… | Significa |
|---|---|
| `enHtml` ≠ `enHost` | Algo re-declara el token sobre el host → busca `:host` en `hojas` |
| `enHtml` = `enHost` pero `computado` no cuadra | El problema está en las clases o en los estilos del componente, no en el token |
| `clases` no contiene lo esperado | El problema está en la lógica del componente, no en CSS |
| `hojas` vacío | El componente no recibió la hoja global |
| `computado` correcto pero no se ve | Revisa `visibility`, `opacity` o solapamiento, no el color |

---

## El experimento de aislamiento

Para saber si un comportamiento depende de la hoja global, monta una página mínima que
cargue **solo el bundle JS**, sin `<link>` al CSS:

```html
<!doctype html>
<html><head>
  <!-- deliberadamente sin la hoja global -->
  <style> html { --app-color-background: rgb(1,2,3); } </style>
  <script type="module" src="./dist/ds/ds.esm.js"></script>
</head>
<body><ds-card>contenido</ds-card></body></html>
```

Sírvela con `python3 -m http.server` y mídela con el script anterior. Responde a la vez
a dos preguntas:

- ¿El componente se ve bien sin la hoja global? → ¿el `:host` está autoabasteciendo?
- ¿El override del consumidor llega al interior? → ¿los tokens son personalizables?

Es el experimento que valida o refuta el
[patrón de default diferido](deferred-default-pattern.md) antes de aplicarlo a toda la
paleta.

---

## Comprobación rápida sin herramientas

Tres líneas en la consola del navegador, que resuelven el 80% de los casos:

```js
document.documentElement.style.setProperty('--ds-color-primary', 'red');
// ¿cambió algún componente?  No → los tokens no son personalizables.

const el = document.querySelector('ds-card');
getComputedStyle(el).getPropertyValue('--ds-color-primary');
// ¿devuelve 'red' o el default?  El default → el host lo re-declara.
```

---

## Errores de diagnóstico que conviene no repetir

**Buscar los tokens en los ficheros de cada componente.** Un `grep` sobre los bundles
por componente puede no encontrar nada y llevarte a concluir que la paleta no entra en
los shadow roots. Suele entrar por una **hoja compartida adjuntada en runtime**, no por
el bundle del componente. La única forma fiable de saberlo es inspeccionar
`adoptedStyleSheets` en el DOM.

**Confundir tu propia hoja con la de la librería.** Al comprobar si "la paleta está en
el documento", asegúrate de mirar qué hoja concreta la contiene. Es fácil detectar tu
propio `<style>` de prueba y creer que es una inyección de la librería.

**Encadenar rutas inexistentes en un `grep -rqs`.** Si el glob no expande, el código de
salida puede ser engañoso y darte falsos negativos en varios proyectos a la vez.
Comprueba cada fichero por separado.

**Fiarse de la captura de pantalla.** Dos temas pueden verse iguales porque el
mecanismo falla, no porque los colores coincidan. Mide el valor computado.
