---
name: stenciljs-vite-production
description: >
  Diagnose and fix Stencil.js component failures in Vite production builds,
  especially the "$instanceValues$ undefined" error caused by duplicate runtime
  instances. Use when Stencil web components work in dev but fail in `npm run
  build && npm run preview` or in deployed environments.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Stencil.js + Vite Production Skill

## How Stencil Lazy Loading Works

Stencil generates two artifacts:

1. **Loader** (`defineCustomElements`) — registers proxy custom element classes via `bootstrapLazy`. Runs once at app init.
2. **Entry files** (`ui-button.entry.js`, `ui-input.entry.js`, etc.) — contain actual component render logic. Stencil's runtime fetches them dynamically when the element first connects to the DOM:

```js
// Inside Stencil runtime (intentionally obfuscated to prevent static bundling):
import(`./${bundleId}.entry.js${""}`);
```

The `${""}` suffix prevents Rollup/Vite from statically resolving these imports — they are resolved at browser runtime relative to the URL of the calling script.

## The Dual-Runtime Bug

### Symptom

```
TypeError: can't access property "$instanceValues$", someMinifiedFn(...) is undefined
```

Only appears in production builds (`npm run build`). Components work in `npm run dev`.

### Cause

Stencil tracks component instances in a WeakMap using `$instanceValues$`. This WeakMap lives inside the Stencil core runtime file (`index-<hash>.js`).

In a standard Vite production build:

1. Vite **inlines** the Stencil core runtime into the main bundle (`assets/index-<hash>.js`). This is **Runtime A**.
2. At runtime, the browser fetches `ui-button.entry.js`. That entry file imports `./index-<hash>.js` — the browser loads it as a **separate module**. This is **Runtime B**.
3. `bootstrapLazy` registered components in Runtime A's WeakMap. When the entry file calls `registerInstance(elm, hostRef)` using Runtime B, the lookup fails → `$instanceValues$` undefined.

### Why dev mode doesn't show it

Vite's dev server uses native ESM. The browser caches modules by URL, so both the main code and entry files share one runtime instance.

## Fix: Externalize the Stencil Runtime

Tell Rollup to NOT inline the core runtime. The main bundle then imports it as a separate file, which entry files also import — same URL → browser cache → one instance.

### `vite.config.ts`

```ts
build: {
  rollupOptions: {
    external: (id: string) =>
      id.includes("shared-ui/dist/esm/index-BH6MWWHl"),
    output: {
      paths: (id: string) => {
        if (id.includes("shared-ui/dist/esm/index-BH6MWWHl")) {
          // Both main bundle and entry files live in /assets/ →
          // same relative path → same URL → browser caches one instance
          return "./index-BH6MWWHl.js";
        }
        return id;
      },
    },
  },
},
```

The hash in `index-BH6MWWHl.js` is Stencil's content hash. It changes when the package is updated — update the string in `external` and `paths` when bumping `@your-org/shared-ui`.

### Serving the externalized file

Since Rollup won't bundle the runtime, it must be served as a static file. Use a Vite plugin that copies the Stencil ESM output to `dist/assets/` after build:

```ts
const copySharedUiAssets = () => ({
  name: "copy-shared-ui-assets",
  closeBundle() {
    const sourceDir = path.resolve(
      __dirname,
      "node_modules/@your-org/shared-ui/dist/esm",
    );
    const outputDir = path.resolve(__dirname, "dist/assets");
    fs.mkdirSync(outputDir, { recursive: true });
    fs.cpSync(sourceDir, outputDir, { recursive: true });
  },
});
```

This copies:

- `index-BH6MWWHl.js` — the externalized Stencil core runtime
- `iconUtil-miKire0r.js` — icon utility (imported by entry files, not in Vite's graph)
- `ui-button.entry.js`, `ui-input.entry.js`, etc. — lazy-loaded component implementations

## Initializing Before React Renders

Ensure `defineCustomElements` resolves **before** React renders any components. Without this, components can connect to the DOM before Stencil proxies are registered.

In `main.tsx`:

```ts
ensureSharedUiIconsRegistered().then(() => {
  root.render(
    <React.StrictMode>
      <App />
    </React.StrictMode>
  );
});
```

## Verifying the Fix

```bash
npm run build && npm run preview
```

Open browser DevTools → Console. If `$instanceValues$` error is gone and components render correctly, the fix works.

## Package Update Checklist

When bumping `@your-org/shared-ui`:

1. Check the new hash filename: `ls node_modules/@your-org/shared-ui/dist/esm/index-*.js`
2. Update `vite.config.ts` — both the `external` string and the `paths` string
3. Run `npm run build && npm run preview` to verify

## Anti-Patterns

- **Do NOT** use `optimizeDeps.include` for `@your-org/shared-ui` — Vite's pre-bundling doesn't help with Stencil's lazy entry files.
- **Do NOT** just copy entry files to `dist/assets/` without externalizing the runtime — entry files will still create a second runtime instance.
- **Do NOT** wrap `defineCustomElements` in a regular `import()` without waiting for it before `root.render()`.
