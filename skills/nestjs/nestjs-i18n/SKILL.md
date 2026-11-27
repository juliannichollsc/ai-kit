---
name: nestjs-i18n
description: >
  Use when adding translations, new i18n keys, custom locale resolvers, or validation error formatting with nestjs-i18n in NestJS.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# NestJS i18n

## Module Registration

Register `I18nModule.forRootAsync` once at the root `AppModule`, not in feature modules. Pass `resolvers` in priority order — the first resolver that returns a non-null value wins. Minimum viable setup:

```typescript
I18nModule.forRootAsync({
  useFactory: (config: ConfigService) => ({
    fallbackLanguage: config.get('i18n.fallbackLanguage'),
    loaderOptions: {
      path: join(__dirname, '/i18n/'),
      watch: config.get('env') === 'development',
    },
  }),
  resolvers: [
    { use: HeaderResolver, useValue: ['accept-language'] },
    AcceptLanguageResolver,
  ],
  inject: [ConfigService],
  imports: [ConfigModule],
})
```

`watch: true` in development reloads JSON files on change without restart. Never enable in production — it polls the filesystem.

## Default vs Custom Resolvers

`AcceptLanguageResolver` parses the `Accept-Language` header per RFC 7231 (handles `en-US,en;q=0.9`). Sufficient for most APIs.

`HeaderResolver` with a custom header (e.g. `X-Lang`) gives explicit client control without negotiation semantics — prefer for mobile apps where the device locale is known.

Custom resolvers implement `I18nResolver`:

```typescript
@Injectable()
export class UserLocaleResolver implements I18nResolver {
  resolve(context: ExecutionContext): string | undefined {
    return context.switchToHttp().getRequest()?.user?.locale;
  }
}
```

Combine resolvers when you need a fallback chain: authenticated user preference → explicit header → Accept-Language. List them in that priority order in the `resolvers` array.

A resolver that decodes locale from a cookie JWT (without verification, just `jwt.decode`) is valid for pre-auth requests. The guard will verify the JWT separately; the resolver only needs the claim.

## File Structure: Domain vs Feature

Domain-based structure (`common.json`, `errors.json`, `validation.json`) scales better than feature-based when error codes are shared across modules. Feature-based (`auth.json`, `user.json`) avoids cross-referencing but fragments messages that naturally belong together.

Recommended split:
- `common` — success messages, notifications, UI labels
- `errors` — business logic errors thrown from services and guards
- `validation` — class-validator constraint messages (often shared)

Feature files are justified only when a module is isolated (e.g. a bounded context with no shared error vocabulary).

## Key Naming: `UPPERCASE_SNAKE_CASE`

Lowercase or camelCase keys collide with i18next internal properties (`nsSeparator`, `keySeparator`, `pluralSeparator`). `UPPERCASE_SNAKE_CASE` avoids this class of bugs entirely.

The dot in `'errors.INVALID_TOKEN'` is the namespace separator — it's the filename (`errors`) + the key. Never omit the namespace; bare keys (`'INVALID_TOKEN'`) silently return the key string on miss rather than throwing.

## `i18n.t()` vs `I18nContext.current().t()`

`I18nService.t()` injected via constructor is always safe — it resolves the language from the current async context. Use it in services, guards, and interceptors that have a constructor.

`I18nContext.current()` is the static accessor for contexts where constructor injection isn't available (e.g. exception filters, decorators). It can return `undefined` outside an HTTP context (background jobs, queue workers). Always null-check:

```typescript
const msg = I18nContext.current()?.t('errors.UNEXPECTED_ERROR') ?? 'Unexpected error';
```

Thread safety is not a concern in either case — `nestjs-i18n` uses AsyncLocalStorage internally.

## `ValidationPipe` with `exceptionFactory` for i18n

Replacing `ValidationPipe` with `I18nValidationPipe` is the simplest path. It handles `class-validator` messages with i18n substitution automatically.

For custom `exceptionFactory` on the standard `ValidationPipe`, map `ValidationError[]` to translated messages manually:

```typescript
new ValidationPipe({
  exceptionFactory: (errors) => {
    const messages = errors.flatMap((error) =>
      Object.values(error.constraints ?? {}).map((msg) =>
        msg.replace(/\$property/g, error.property),
      ),
    );
    return new BadRequestException(messages);
  },
})
```

The `I18nValidationPipe` approach is preferred — it avoids reimplementing what `nestjs-i18n` already provides.

## Interpolation: `{{variable}}` and `$property`

In JSON: `"WELCOME": "Hello, {{name}}!"`. In code: `i18n.t('common.WELCOME', { args: { name: 'Alice' } })`.

`$property` and `$constraint1` are class-validator-specific placeholders resolved by `nestjs-i18n`'s validation integration. They only work inside `validation.json` keys used through `I18nValidationPipe`. Using them in `errors.json` produces literal `$property` strings.

## Pluralization

```json
"ITEM_COUNT": {
  "zero": "No items.",
  "one": "One item.",
  "other": "{{count}} items."
}
```

Pass `count` in `args`. `nestjs-i18n` selects the correct plural form based on the language's plural rules, not just numeric equality. For languages with more than two plural forms (Russian, Arabic), add the additional keys per ICU convention.

## Copying Translations to `dist/`

`nest build` does not copy `.json` files. `nestjs-i18n` looks up files at `join(__dirname, '/i18n/')` resolved against the compiled `dist/` directory.

For `nest build` / Dockerfile:
```dockerfile
RUN cp -r src/i18n dist/i18n
```

For `nest start --watch`, configure `nest-cli.json` assets:
```json
{ "compilerOptions": { "assets": [{ "include": "i18n/**/*", "outDir": "dist" }], "watchAssets": true } }
```

Silent fallback on missing keys (returns the key string) makes this failure mode hard to detect. The build will succeed; only runtime testing reveals the problem.

## Key Linting: Why a Validation Script Is Critical

Without automated key validation, it's trivial to add a key to `en/errors.json` and forget `es/errors.json`. The app still boots; the fallback language silently covers the gap in staging but not in production when a user's locale is `es`.

A lint script should:
1. Parse all locale JSON files
2. Assert key sets are identical across locales
3. Assert every key referenced in source code (`i18n.t('...')`) exists in all locales

Run as a CI step blocking merge. A simple approach: `jq '[paths(scalars)]'` on each locale file, then diff. For source reference checking, `grep -rn "i18n\.t(" src/` piped through a key extractor is sufficient.
