---
name: swagger-error-decorators
description: >
  Reusable Swagger response decorators: @ApiBadRequestError,
  @ApiNotFoundError, @ApiConflictError, and injectGlobalResponses() for injecting
  401/500 on every path in the OpenAPI document.
  Use when adding Swagger documentation to controller methods, adding new error
  response decorators, or extending the global response schema.
  Apply whenever touching controllers that need @ApiResponse for error codes,
  or when building the Swagger document in create-swagger.ts.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Swagger Error Response Decorators

All decorators live in `src/common/swagger-documentation/api-error-responses.decorator.ts`.

---

## Available decorators

### @ApiBadRequestError

Documents a 400 response. Pass a description and an optional message example
(single string or array of validation strings):

```typescript
@ApiBadRequestError('Error de validación o al ejecutar la suspensión', [
  'userId must be a positive number',
  'productId must be a positive number',
])
```

Default message example (when omitted): `['field must be a string', 'field should not be empty']`

### @ApiNotFoundError

Documents a 404 response:

```typescript
@ApiNotFoundError('Usuario no encontrado', 'Usuario con id 123 no encontrado')
```

When `messageExample` is omitted, it falls back to the description string.

### @ApiConflictError

Documents a 409 response:

```typescript
@ApiConflictError('Ya existe un balance para este usuario')
```

---

## Controller usage pattern

Always pair one of these decorators with the `@ApiResponse` for the success case:

```typescript
@Post('suspender')
@HttpCode(HttpStatus.OK)
@ApiOperation({ summary: 'Suspend a user'\''s orders for a given product' })
@ApiResponse({
  status: 200,
  description: 'Orders suspended successfully',
  type: SuspendOrderResponseDto,
})
@ApiBadRequestError('Error de validación o al ejecutar la suspensión', [
  'userId must be a positive number',
  'productId must be a positive number',
])
suspendOrder(@Body() body: SuspendOrderDto) { ... }
```

---

## Global 401 and 500 injection

`injectGlobalResponses()` mutates the OpenAPI document to append 401 and 500
response schemas to every HTTP operation. Call it after `SwaggerModule.createDocument`:

```typescript
// create-swagger.ts
const document = SwaggerModule.createDocument(app, config, { include: [...] });
injectGlobalResponses(document);
SwaggerModule.setup('doc', app, document);
```

The 401 schema shape:
```json
{
  "statusCode": 401,
  "code": "INVALID_CREDENTIALS",
  "message": "Credenciales inválidas. Verifica tu usuario y contraseña."
}
```

The 500 schema shape:
```json
{
  "statusCode": 500,
  "message": "Internal server error",
  "error": "Internal Server Error"
}
```

These are injected on ALL paths — you don't need to add `@ApiResponse({ status: 401 })`
manually on every method.

---

## Underlying schema builder

All three decorators delegate to `buildErrorSchema`:

```typescript
buildErrorSchema(statusCode, message, error)
// → { type: 'object', properties: { statusCode, message, error } }
```

When `message` is an array, the schema becomes `{ type: 'array', items: { type: 'string' } }`.

---

## Checklist: documenting a new controller method

- [ ] `@ApiOperation({ summary: '...' })` on every public method
- [ ] `@ApiResponse({ status: 200/201, type: ResponseDto })` for the success case
- [ ] `@ApiBadRequestError(...)` when the method validates input or throws `BadRequestException`
- [ ] `@ApiNotFoundError(...)` when the method throws `NotFoundException`
- [ ] `@ApiConflictError(...)` when the method throws `ConflictException`
- [ ] Do NOT manually add `@ApiResponse({ status: 401 })` or `@ApiResponse({ status: 500 })` — `injectGlobalResponses` covers those globally
