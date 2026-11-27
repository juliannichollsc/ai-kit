# Coverage Guide — What to Test per Layer

Target: ≥80% statement coverage per layer (services and repositories), ≥70% for controllers.

## Service layer scenarios

For every public service method, cover:

| Scenario | How to write it |
|---|---|
| Happy path — entity found | Mock repo returns `makeEntity()`; assert return value |
| Not found → `NotFoundException` | Mock repo returns `null`; `rejects.toThrow(NotFoundException)` |
| Create failure → `BadRequestException` | Mock repo rejects; `rejects.toThrow(BadRequestException)` or generic error |
| Error propagation | Mock repo rejects with `new Error('DB error')`; assert `rejects.toThrow('DB error')` |

Minimal example:
```typescript
it('throws NotFoundException when balance does not exist', async () => {
  repo.findOneByRfdId.mockResolvedValue(null);
  await expect(service.findOneById(99)).rejects.toThrow(NotFoundException);
});
```

## Repository layer scenarios

For every public repository method, cover:

| Scenario | How to write it |
|---|---|
| Successful query | Mock TypeORM method; assert result equals expected |
| Empty result | Mock returns `[]` or `null`; assert correctly handled |
| Error propagation | Mock rejects; assert `rejects.toThrow(...)` |
| Correct arguments passed | `expect(mockRepo.findOneBy).toHaveBeenCalledWith(...)` |

## Controller layer scenarios

For every controller route, cover:

| Scenario | What to assert |
|---|---|
| Happy path | Service method called with correct args; response returned |
| Service throws `NotFoundException` | Controller propagates it (or returns 404) |
| DTO validation | Optional — ValidationPipe handles it; trust the framework |

## What NOT to cover

- NestJS internal wiring (module imports, provider resolution).
- TypeORM query syntax — tested at integration level.
- Logger calls — only assert when the logged value carries business signal.
- Private methods — test through their public callers.

## Running coverage

```bash
npm run test:cov
# or targeted:
npx jest src/modules/balance --coverage
```

Coverage report lands in `coverage/` — check `lcov-report/index.html` for line-level detail.
