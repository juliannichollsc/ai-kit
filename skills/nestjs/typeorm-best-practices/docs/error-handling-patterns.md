# Error Handling Patterns

## NotFoundException must be outside the try block

Throwing `NotFoundException` (or any intentional `HttpException`) inside a `try` block causes it to be caught, logged as an unexpected error, and potentially re-wrapped.

```typescript
// WRONG — NotFoundException gets caught and logged as an error
async findAll(): Promise<Item[]> {
  try {
    const rows = await this.repository.findAll();
    if (rows.length === 0) throw new NotFoundException('No results'); // caught below!
  } catch (error) {
    this.logger.error('findAll failed', error); // logs expected business logic as error
    throw error;
  }
}

// CORRECT — DB errors stay inside try; business logic runs outside
async findAll(): Promise<Item[]> {
  let rows: Item[];
  try {
    rows = await this.repository.findAll();
  } catch (error) {
    this.logger.error('findAll failed', error);
    throw error;
  }
  if (rows.length === 0) throw new NotFoundException('No results');
  return rows;
}
```

---

## Empty list endpoints — return `[]`, not 404

A filtered list with zero results is a valid, successful response. Return an empty array with HTTP 200.

```typescript
// WRONG
if (rows.length === 0) throw new NotFoundException('No se encontraron registros');

// CORRECT
return { total: 0, items: rows };
```

Reserve `NotFoundException` for **single-resource lookups** (GET /resource/:id) where the ID is expected to exist.

---

## Write-path catch block ordering

In service methods that write to the DB, check specific expected exceptions **before** logging. Otherwise business-logic exceptions pollute the error log.

```typescript
// WRONG — logger runs for ConflictException, which is expected
} catch (error) {
  this.logger.error('create failed', error);
  if (error instanceof ConflictException) throw error;
  throw new BadRequestException(`Error: ${error.message}`);
}

// CORRECT — expected exceptions first, then log unexpected ones
} catch (error) {
  if (error instanceof ConflictException || error instanceof NotFoundException) throw error;
  this.logger.error('create failed', error);
  throw new BadRequestException(`Error: ${error.message}`);
}
```

Summary of catch patterns by method type:

| Method type | Catch pattern |
|---|---|
| Read (findOne, findAll) | catch → log → `throw error` (rethrow as-is) |
| Write (create, update, delete) | catch → check known exceptions → log → wrap in `BadRequestException` |

---

## Optional numeric parameter guards

Use `!= null` (not falsy `if (value)`) for optional numeric parameters. A value of `0` is falsy but valid.

```typescript
// WRONG — silently skips 0
if (idCustomer) qb.andWhere(...);

// CORRECT
if (idCustomer != null) qb.andWhere('u.usrId = :id', { id: idCustomer });
```

Applies to: repository filter params, raw SQL `params` arrays, and service-layer conditional logic.
