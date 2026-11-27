# API Contract: Controllers, Swagger, and Breaking Changes

## Controller methods must have explicit return types

The global `ValidationPipe` with `transform: true` depends on the declared types. TypeScript inference also becomes unreliable without explicit return types when the service return type changes.

```typescript
// WRONG — return type inferred; contract invisible in Swagger type-check
@Get(':id')
findOneById(@Param('id', ParseIntPipe) id: number) {
  return this.balancesService.findOneById(id);
}

// CORRECT — explicit, no ambiguity
@Get(':id')
findOneById(@Param('id', ParseIntPipe) id: number): Promise<Balance> {
  return this.balancesService.findOneById(id);
}
```

---

## Swagger: nullable fields must use `nullable: true` and `example: null`

Any field that can be `null` in the response must declare `nullable: true` in `@ApiProperty`. The `example` should reflect the actual nullable state, not a placeholder string.

```typescript
// WRONG — example is a lie; nullable: true missing
@ApiProperty({ example: 'falta confirmar' })
amountBase: string;

// CORRECT
@ApiProperty({ example: null, nullable: true })
amountBase: string | null;
```

This matters because `npm run swagger:generate` runs `ts-node` in strict mode — type mismatches between the DTO field type and `@ApiProperty` metadata will cause compilation errors at generate time.

---

## Pending fields — use `null`, never placeholder strings

When a field's data source is not yet defined (pending business logic alignment), return `null` and leave a code comment explaining the pending work.

```typescript
// WRONG — placeholder reaches the real API response
systemData: {
  expansions: 'falta aclarar',
}

// CORRECT
systemData: {
  // TODO: alinear con regla de negocios para los valores devueltos en null
  expansions: null,
}
```

The DTO field type must be `string | null` and `@ApiProperty` must declare `nullable: true`. This lets the frontend handle the field cleanly (`if (value == null)`) rather than having to filter out placeholder strings.

---

## Field naming: camelCase in the JSON body

Request body field names must be camelCase, matching TypeScript conventions and the `ValidationPipe`'s `transform: true` behavior.

```typescript
// WRONG — snake_case in JSON body is inconsistent with the rest of the API
@IsInt()
invoice_id: number;

// CORRECT
@IsInt()
invoiceId: number;
```

Document body field renames in `docs/breaking-changes/` since they break existing frontend consumers.

---

## Breaking change documentation

Any change that modifies the observable API contract must be recorded in `docs/breaking-changes/frontend-api-changes.md`:

- Request body field renames (`invoice_id` → `invoiceId`)
- Response field type changes (`"falta confirmar"` → `null`)
- Status code changes (200 → 404 for empty filtered lists)
- Endpoint path or method changes

Format for each entry:

```markdown
## N. `METHOD /path` — short description

**Field/behavior affected:**

| | Antes | Ahora |
|---|---|---|
| Campo | old value | new value |

**Frontend action required:** ...
```

Keep this file up to date with every PR that modifies an endpoint already consumed by the frontend.

---

## Swagger generation gate

Run `npm run swagger:generate` before every PR merge that touches DTOs, controllers, or `@ApiProperty` decorators. This command runs `ts-node` (stricter than Jest's transpile-only mode) and will surface type mismatches that Jest ignores:

- DTO field typed `string` mapped from a `Date` entity property
- `@ApiProperty` example type mismatch with the field type
- Missing imports after file renames

If `swagger:generate` fails, fix the type error before merging — it means the schema export would be broken in production.
