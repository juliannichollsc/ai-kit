# Distribución a Angular, React y Vue

Un solo núcleo Stencil puede publicarse como paquetes específicos por framework. Este
documento cubre cómo funciona, qué es automático y qué no.

## El modelo

```ts
// stencil.config.ts
outputTargets: [
  { type: 'dist', esmLoaderPath: '../loader' },
  { type: 'dist-custom-elements', customElementsExportBehavior: 'auto-define-custom-elements' },
  { type: 'docs-readme' },

  angularOutputTarget({
    componentCorePackage: '@acme/ds',
    outputType: 'component',
    directivesProxyFile: '../ds-angular/src/lib/stencil-generated/components.ts',
    directivesArrayFile: '../ds-angular/src/lib/stencil-generated/index.ts',
    valueAccessorConfigs: [ /* ver abajo */ ],
    excludeComponents: ['icon-*'],
  }),
  reactOutputTarget({ outDir: '../ds-react/src/lib/stencil-generated/' }),
  vueOutputTarget({
    componentCorePackage: '@acme/ds',
    proxiesFile: '../ds-vue/src/lib/stencil-generated/index.ts',
  }),
]
```

**El núcleo genera el código de los wrappers; cada wrapper se empaqueta por separado.**
Son dos pasos, no uno:

```
build del núcleo   → genera los bindings DENTRO de cada paquete wrapper
build de cada wrapper → los empaqueta (ng-packagr para Angular, tsc para React y Vue)
```

Los wrappers tipan contra el `.d.ts` **compilado** del núcleo, así que declara la
dependencia en tu orquestador (`dependsOn`) y no confíes en el orden manual.

## La regla que evita el 90% de los errores

> **Nunca edites nada bajo un directorio `stencil-generated/`.**

Se sobrescribe en cada build. Conviene ponerlos en el `.gitignore` para que nadie caiga
en la tentación y para que los builds no ensucien el `git status`.

Para cambiar la API de un wrapper: cambia el componente Stencil, o la configuración del
output target. Nunca el generado.

## Web, Angular, React y Vue comparten runtime

Los cuatro consumen **el mismo custom element**. El wrapper es una capa fina de binding
sobre el elemento del DOM:

| Target | Qué emite |
|---|---|
| `dist` | Los custom elements con carga diferida + un `loader/` |
| `dist-custom-elements` | Custom elements tree-shakeables, autodefinidos al importarlos |
| Angular | Directivas proxy con `inputs` desde los `@Prop` y `outputs` desde los `@Event` |
| React | Componentes envoltorio sobre el custom element |
| Vue | Proxies con `defineComponent` |

Consecuencia práctica: **añadir una `@Prop` o un `@Event` al componente Stencil se
propaga solo a los tres wrappers**. No hay trabajo manual por framework.

## Qué NO es automático

### Angular: módulos y value accessors

Es el wrapper con más trabajo manual.

**Con `outputType: 'component'`** se emiten directivas proxy, no componentes standalone.
Eso obliga a mantener a mano un `NgModule` por componente:

```ts
@NgModule({ declarations: [DsButton], exports: [DsButton], imports: [CommonModule] })
export class DsButtonModule {}
```

Más el barrel de `public-api.ts`.

**Los controles de formulario necesitan dos capas** y olvidar una es el error más
frecuente:

1. **Config en el output target**, que genera accessors automáticos:

```ts
valueAccessorConfigs: [
  { elementSelectors: ['ds-input[type=text]'], event: 'inputChange', targetAttr: 'value', type: 'text' },
  { elementSelectors: ['ds-checkbox'], event: 'checkboxChange', targetAttr: 'checked', type: 'boolean' },
]
```

2. **Directiva a mano** que extienda la clase `ValueAccessor` generada, cuando el evento
   del componente no encaja con los tipos estándar:

```ts
@Directive({
  selector: 'ds-select',
  host: { '(selectValueChange)': 'handleChangeEvent($event)' },
  providers: [{ provide: NG_VALUE_ACCESSOR, useExisting: DsSelectValueAccessor, multi: true }],
  standalone: false,
})
export class DsSelectValueAccessor extends ValueAccessor {
  constructor(el: ElementRef) { super(el); }
}
```

> Un control de formulario sin ambas capas **renderiza perfectamente y no bindea**. El
> síntoma aparece tarde y confunde.

Del lado de Stencil, el binding funciona porque `value` es `@Prop({ mutable: true })`:
Angular escribe la propiedad y Stencil re-renderiza.

Alternativa moderna que elimina buena parte de este pegamento: hacer los controles
*form-associated* con `ElementInternals`. No sustituye al `ControlValueAccessor` —que es
API del framework— pero sí el resto del andamiaje nativo.

### React: versión mínima

React ≥19 pasa correctamente props no-string a custom elements y escucha eventos
personalizados. Para versiones anteriores el wrapper generado es imprescindible, y solo
por eso.

El paquete suele ser un re-export puro:

```ts
export * from './lib/stencil-generated/components.js';
```

**Antes del build del núcleo no existe nada que importar.**

### Vue: marcar los custom elements

Hay que decirle al compilador que no intente resolverlos como componentes Vue:

```js
vue({ template: { compilerOptions: { isCustomElement: tag => tag.startsWith('ds-') } } })
```

Sin esto, avisos en consola y comportamiento raro.

El `index.ts` de Vue suele añadir helpers de arranque a mano (`defineCustomElements`,
registro de iconos), así que **no es un re-export puro** como el de React.

## Registro de componentes

Con el build `dist` (carga diferida), el consumidor registra los elementos al arrancar:

```ts
// Angular
providers: [{
  provide: APP_INITIALIZER, multi: true,
  useFactory: () => async () => defineCustomElements(window),
}]
```

Un patrón útil es permitir registro selectivo, para no cargar los 21 componentes en una
app que usa tres:

```ts
defineCustomElements(window, { include: ['ds-button', 'ds-input'] });
```

Si el loader de Stencil no lo soporta de serie, se puede parchear en post-proceso
extrayendo la lista de tags del manifiesto y traduciendo `include` a `exclude`. Hazlo
**idempotente**: debe detectar si ya parcheó.

## El CSS no viaja en los wrappers

Detalle importante para las notas de release: **los tokens y la hoja global viven en el
paquete núcleo**, no en los bindings. Los wrappers solo transportan las clases proxy.

Así que un cambio de paleta llega actualizando el núcleo. Un consumidor que suba solo
su binding no verá nada nuevo. Documéntalo en cada release que toque estilos.

## Versionado

Publicar los cuatro paquetes con **versión fija compartida** simplifica el soporte: no
hay matriz de compatibilidad. El coste es que Angular, React y Vue suben de versión
aunque no tengan cambios propios.

La alternativa —versiones independientes— exige declarar rangos de `peerDependencies`
cuidadosos y responder preguntas del tipo "¿qué versión del binding va con esta del
núcleo?". Para un design system con pocos consumidores, la versión fija compartida suele
ganar.

## Checklist al añadir un componente

1. Crearlo en el núcleo (tipos, constantes, componente, story, spec).
2. Si es control de formulario: entrada en `valueAccessorConfigs`.
3. Build del núcleo.
4. **Angular**: NgModule, barrel, y directiva de value accessor si aplica.
5. **React y Vue**: nada.
6. Build de cada wrapper para verificar que el tipo generado aparece.
7. Verificar en un consumidor real que un control de formulario **bindea**, no solo que
   se ve.
