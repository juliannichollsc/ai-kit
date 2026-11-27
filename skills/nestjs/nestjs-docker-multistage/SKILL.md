---
name: nestjs-docker-multistage
description: >
  Use when writing or optimizing a Dockerfile for a NestJS service, covering multi-stage builds, static asset copying, node_modules pruning, dumb-init, and non-root user setup.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# NestJS Docker Multi-Stage Build

## Two Stages: Builder vs Runtime

The builder stage runs as root, has devDependencies, and produces compiled artifacts. The runtime stage copies only what's needed to run the app. A single stage carries devDependencies (`typescript`, `@types/*`, test frameworks, build tools) into production — typically 2-4× the size of a properly pruned image.

Base image: `node:20-alpine` for both stages. Alpine adds ~5 MB vs ~150 MB for Debian-based. If you need `glibc`-dependent native modules, switch to `node:20-slim` (Debian slim).

## `npm ci` vs `npm install` in the Builder

`npm ci` deletes `node_modules` and installs exactly what `package-lock.json` specifies. It fails with a non-zero exit code if `package-lock.json` is out of sync with `package.json`. This is the correct behaviour in CI and in controlled Docker builds — you want the build to fail explicitly rather than silently regenerating the lock file.

`npm install` regenerates `package-lock.json` when it's out of sync. Use it only in local dev builder scenarios where you want Docker to auto-correct lock file drift. In a team repo with a CI pipeline, `npm ci` is the right default. The risk: `npm ci` will fail if a developer committed `package.json` changes without updating `package-lock.json`.

## Layer Cache Order

```dockerfile
COPY package.json package-lock.json ./
RUN npm ci && npm cache clean --force
COPY . .
RUN npm run build
```

Never invert this order. `COPY . .` before `npm ci` invalidates the npm layer on every source change, turning a 30-second cache hit into a full install on every build. The manifests-first pattern is the most impactful single optimization in a NestJS Dockerfile.

## Static Assets: What `nest build` Does Not Copy

`nest build` invokes `tsc` (or `webpack` if configured). It does not copy any non-`.ts` files. Anything referenced at runtime via `join(__dirname, ...)` must exist in `dist/` explicitly.

Files to copy after `npm run build`:

| Asset type | Typical source | Runtime location |
|---|---|---|
| Proto definitions | `src/proto/` | `dist/proto/` |
| Handlebars/HTML email templates | `src/*/email/templates/` | `dist/*/email/templates/` |
| i18n JSON | `src/i18n/` | `dist/i18n/` |
| Static assets, certs | `src/assets/` | `dist/assets/` |

Alternative: configure `nest-cli.json` `assets` for `nest build` targets:

```json
{
  "compilerOptions": {
    "assets": [
      { "include": "proto/**/*", "outDir": "dist" },
      { "include": "i18n/**/*", "outDir": "dist" }
    ]
  }
}
```

This works for `nest build` but not for raw `tsc` invocations. In Docker, using `npm run build` (which calls `nest build`) will respect `assets`. Verify your `package.json` build script doesn't bypass `nest build`.

## Source Maps: Delete Before Pruning

`tsc` generates `*.js.map` files alongside every compiled file. Delete immediately after build, before `npm prune`:

```dockerfile
RUN find dist -name "*.map" -delete
```

Source maps in production: inflate image size by 15-30%, expose source file paths and original code to anyone who can read the container filesystem, and serve no purpose unless you're running a source-map-aware error tracker that reads from the container (Sentry can ingest them at build time instead). Strip them.

## `npm prune --production` + Aggressive Cleanup

`npm prune --production` removes packages listed in `devDependencies`. Run after build, before copying to the runtime stage. Typical savings: 40-60% of `node_modules` size.

Additional cleanup that saves another 30-40%:

```dockerfile
RUN find node_modules -type d \( -name "test" -o -name "tests" -o -name "__tests__" \
    -o -name "docs" -o -name "examples" -o -name "coverage" \) -exec rm -rf {} + 2>/dev/null || true && \
    find node_modules -type f \( -name "*.md" -o -name "CHANGELOG*" -o -name "LICENSE*" \
    -o -name "*.d.ts.map" -o -name "*.tsbuildinfo" \) -delete 2>/dev/null || true
```

The `|| true` prevents `find` from returning a non-zero exit code when it tries to recurse into a directory it just deleted. Without it, the `RUN` layer fails.

Do not delete `.d.ts` files — some packages load them at runtime for reflection. Delete `.d.ts.map` (source maps for declaration files) and `*.tsbuildinfo` (incremental build state), which are safe to remove.

## `dumb-init`

Node.js as PID 1 does not register default signal handlers for `SIGTERM` and `SIGINT`. Without signal handling, Kubernetes `SIGTERM` on pod shutdown is ignored; after the grace period (default 30s), the pod receives `SIGKILL`. Graceful shutdown hooks (`onApplicationShutdown`, in-flight request draining) never run.

`dumb-init` is a minimal init daemon that forwards signals to its child process and reaps zombie processes:

```dockerfile
RUN apk add --no-cache dumb-init
ENTRYPOINT ["dumb-init", "--"]
CMD ["node", "dist/main"]
```

Install in the runtime stage, not the builder — `apk` state does not carry over. `--no-cache` avoids writing the Alpine package index to disk.

## Non-Root User

```dockerfile
RUN addgroup -g 1001 -S app && \
    adduser -S app -u 1001 -G app
# ...
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
RUN chown -R app:app /app
USER app
```

`chown` must run before `USER app` (while still root). UID/GID 1001 avoids collision with common system UIDs. In restricted Kubernetes environments with `runAsNonRoot: true` pod security policy, not having `USER` set causes the pod to fail to start.

Static files written to the filesystem at runtime (logs, temp uploads) must be in a directory owned by UID 1001. If logs go to stdout (recommended), there's nothing to chown beyond `/app`.

## `EXPOSE` Declarations

```dockerfile
EXPOSE 3000    # HTTP
EXPOSE 50051   # gRPC (if applicable)
```

`EXPOSE` is documentation, not a firewall rule. It does nothing at runtime unless combined with `-P` (publish all) in `docker run`. Include it anyway — it communicates the service's contract to orchestrators, developers reading the Dockerfile, and tooling that introspects image metadata.

## `.dockerignore`

```
node_modules/
dist/
.env*
test/
**/*.spec.ts
**/*.test.ts
docs/
*.md
.git/
coverage/
.nyc_output/
.github/
*.log
```

The build context is sent to the Docker daemon before any `COPY` instruction runs. A large context (especially `node_modules/`) causes a noticeable delay and high network I/O even if those files are never `COPY`'d. Always exclude `node_modules/`, `dist/`, and `.env*`. Excluding `.env*` prevents secrets from appearing in the build context even if no `COPY` targets them — they'd still be visible to the daemon.
