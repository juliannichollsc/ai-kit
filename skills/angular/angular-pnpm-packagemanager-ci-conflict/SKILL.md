---
name: angular-pnpm-packagemanager-ci-conflict
description: >
  Angular + pnpm environment troubleshooting: Corepack auto-pin, packageManager field
  re-injection, CI/CD conflicts, and .npmrc configuration. Aplica cuando el CI falla con
  "Multiple versions of pnpm specified", el campo packageManager se re-inyecta en
  package.json tras correr pnpm install/start en Windows, o se migra la versión de pnpm
  en un proyecto Angular con workflows reutilizables.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "2.0.0"
  argument-hint: <package.json|.npmrc|workflow-file>
environments:
  - development
  - ci
---

# pnpm + GitHub Actions: Conflicto de packageManager

## El problema

Cuando `package.json` tiene el campo `packageManager` y el workflow de CI también declara
la versión de pnpm (vía workflow reutilizable `deploy-frontend-pnpm.yml` en
`your-org/config-ci`), GitHub Actions lanza:

```
Error: Multiple versions of pnpm specified
```

**Causa raíz en Windows:** Corepack (v0.29+) intercepts `pnpm` via un shim
(`C:\Program Files\nodejs\pnpm.ps1` → `node_modules/corepack/dist/pnpm.js`) y
**escribe automáticamente** el campo `packageManager` en `package.json` en cada
`pnpm install`. Esto ocurre incluso si se eliminó el campo manualmente.

---

## Solución definitiva

### 1. Eliminar el campo de `package.json`

```diff
-  },
-  "packageManager": "pnpm@11.4.0+sha512.abc123..."
+  }
```

### 2. Agregar al `.npmrc` del proyecto

```ini
manage-package-manager-versions=false
```

Previene que pnpm (no Corepack) reescriba el campo.

### 3. Desactivar Corepack auto-pin en Windows (por desarrollador)

```powershell
[Environment]::SetEnvironmentVariable("COREPACK_ENABLE_AUTO_PIN", "0", "User")
```

> **Importante:** Requiere abrir una nueva terminal después de aplicarlo.
> El `.npmrc` con `manage-package-manager-versions=false` NO previene esto —
> es una configuración de pnpm, no de Corepack.

### Verificación en Windows

```powershell
# Confirmar que la variable está activa
echo $env:COREPACK_ENABLE_AUTO_PIN
# Debe mostrar: 0

# Probar que no se re-inyecta
pnpm install
Select-String -Path "package.json" -Pattern "packageManager"
# Sin output = campo no re-inyectado
```

---

## Diagnóstico: por qué se re-inyecta el campo

| Causa | Diagnóstico | Solución |
|---|---|---|
| Corepack auto-pin (v0.29+) en Windows | `Get-Command pnpm \| Format-List Source` → shim de Node | `COREPACK_ENABLE_AUTO_PIN=0` a nivel User |
| Corepack habilitado globalmente | `corepack status` | `corepack disable` (solo si no afecta otros proyectos) |
| Config global de pnpm | `pnpm config list --global` | Eliminar `manage-package-manager-versions=true` |
| `.pnpmfile.cjs` en la raíz | `Test-Path ".pnpmfile.cjs"` | Revisar y eliminar la escritura |
| `.npmrc` sin la flag | Verificar contenido | Agregar `manage-package-manager-versions=false` |

### Pasos de diagnóstico completos (Windows)

```powershell
# 1. Verificar si pnpm es un shim de Corepack
Get-Command pnpm | Format-List Source
# Si muestra C:\Program Files\nodejs\pnpm.ps1 → es Corepack

# 2. Versión de Corepack
corepack --version

# 3. Verificar que no existe .pnpmfile.cjs
Test-Path ".pnpmfile.cjs"

# 4. Revisar config de pnpm
pnpm config list
```

---

## Qué NO hacer

- **NO** usar hooks `postinstall`/`prestart` para remover el campo — es un workaround, no un fix
- **NO** usar scripts `.bat` wrapper — no cubren todas las invocaciones de pnpm (ej. IDE integrations)
- **NO** correr `corepack disable` — elimina el shim completamente y puede romper otros workflows

---

## Configuración `.npmrc` del proyecto

| Setting | Propósito |
|---|---|
| `node-linker=node-modules` | Layout tradicional de node_modules (no symlinks de pnpm) |
| `shamefully-hoist=true` | Requerido por Angular y algunas dependencias |
| `manage-package-manager-versions=false` | Previene que pnpm (no Corepack) gestione packageManager |
| `strict-peer-dependencies=false` | Evita fallos por mismatches no críticos en el ecosistema Angular |
| `auto-install-peers=true` | Instala peer deps faltantes automáticamente |
| `@your-org:registry` | GitHub Packages registry para paquetes privados |

---

## CI/CD: workflow reutilizable (org compartida)

```yaml
# deploy.yml
jobs:
  deploy:
    uses: your-org/config-ci/.github/workflows/deploy-frontend-pnpm.yml@main
    with:
      build-command: "pnpm run build:prod"
```

El workflow `deploy-frontend-pnpm.yml` ya declara la versión de pnpm internamente.
**No duplicar esa declaración en `package.json`.**

---

## Checklist al migrar versión de pnpm

1. Actualizar la versión en el workflow reutilizable (`config-ci` repo)
2. **No** agregar ni actualizar `packageManager` en `package.json`
3. Verificar que `.npmrc` tiene `manage-package-manager-versions=false`
4. Cada desarrollador Windows debe tener `COREPACK_ENABLE_AUTO_PIN=0` en variables de entorno de usuario
5. Correr `pnpm install` localmente y confirmar que `package.json` no cambia
6. Confirmar que CI pasa sin el error `Multiple versions of pnpm specified`

---

## Angular + pnpm: errores comunes

### `Cannot find module '@angular/compiler-cli'`

Falta `shamefully-hoist=true` en `.npmrc`. Angular espera estructura plana de `node_modules`.

### Fallos de instalación por peer dependencies

Agregar `strict-peer-dependencies=false` y `auto-install-peers=true` al `.npmrc`.
