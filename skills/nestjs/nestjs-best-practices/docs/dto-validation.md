# DTO Validation and class-validator Patterns

## Validator decorators must match DB nullability

`@IsOptional()` signals to the `ValidationPipe` that the field may be absent from the request. Use it only when the underlying DB column is actually nullable or the field is genuinely optional in the API contract.

```typescript
// WRONG — agr_number is VARCHAR NOT NULL in the DB; marking optional misleads consumers
@IsString()
@IsOptional()
@ApiProperty({ example: 'AGR-001', nullable: true })
agrNumber: string;

// CORRECT
@IsString()
@ApiProperty({ example: 'AGR-001' })
agrNumber: string;
```

Rule: if the DB column has `NOT NULL`, remove `@IsOptional()` from the corresponding DTO field and remove `nullable: true` from `@ApiProperty`.

---

## `@IsDate()` vs `@IsDateString()`

`@IsDate()` validates a JavaScript `Date` object. `@IsDateString()` validates an ISO 8601 string (what JSON always produces).

Since HTTP requests and responses serialize dates as strings, use `@IsDateString()` on any date field in a request/response DTO.

```typescript
// WRONG — JSON cannot produce a Date object; validation always fails
@IsDate()
@ApiProperty({ example: '2026-04-24' })
dateUpdate: Date;

// CORRECT
@IsDateString()
@IsOptional()
@ApiProperty({ description: 'Fecha de actualización', example: '2026-04-24' })
dateUpdate: string;
```

Use `@IsDate()` only when the DTO field is a `Date` object (e.g. in internal service layer DTOs not exposed via HTTP).

---

## `@IsNumber()` on non-numeric fields

Do not apply `@IsNumber()` to string fields or date fields. `@IsNumber()` checks for `typeof value === 'number'` after transformation — on a string it will always fail under the global `ValidationPipe`.

```typescript
// WRONG — dateUpdate is a string after JSON parse
@IsNumber()
dateUpdate: string;

// Use the correct decorator for the actual runtime type
@IsDateString()
dateUpdate: string;
```

---

## `@MaxLength()` applies only to strings

`@MaxLength()` from `class-validator` validates string length. Applying it to a numeric (`number`) or date field produces a silent no-op at best, or a misleading validation error at worst.

```typescript
// WRONG — tckId is a number; @MaxLength does nothing useful
@IsNumber()
@MaxLength(255)
tckId: number;

// CORRECT — only use @MaxLength on @IsString() fields
@IsString()
@MaxLength(255)
description: string;
```

---

## Response DTOs vs. request DTOs

`class-validator` decorators exist for **request** validation (the `ValidationPipe` strips and validates incoming data). On **response** DTOs they are ignored at runtime — they only serve as documentation for Swagger.

Implication: a response DTO with `@IsOptional()` on a NOT NULL field is not a runtime bug, but it sends the wrong contract to API consumers via Swagger. Keep response DTOs honest.

---

## Enum fields — use `@IsEnum()`, not `@IsString()`

```typescript
// WRONG — accepts any string
@IsString()
status: string;

// CORRECT — validates against the declared values
@IsEnum(EStatus)
@ApiProperty({ enum: EStatus })
status: EStatus;
```
