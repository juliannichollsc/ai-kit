# QueryBuilder Mock Patterns

Use when testing repositories that build queries with `createQueryBuilder`.

## Standard chainable mock

```typescript
const mockQb = {
  select: jest.fn().mockReturnThis(),
  addSelect: jest.fn().mockReturnThis(),
  from: jest.fn().mockReturnThis(),
  leftJoin: jest.fn().mockReturnThis(),
  leftJoinAndSelect: jest.fn().mockReturnThis(),
  where: jest.fn().mockReturnThis(),
  andWhere: jest.fn().mockReturnThis(),
  orderBy: jest.fn().mockReturnThis(),
  skip: jest.fn().mockReturnThis(),
  take: jest.fn().mockReturnThis(),
  getRawMany: jest.fn(),
  getRawOne: jest.fn(),
  getManyAndCount: jest.fn(),
  getOne: jest.fn(),
};

mockTypeOrmRepo.createQueryBuilder.mockReturnValue(mockQb);
```

Wire it in the provider:
```typescript
{
  provide: getRepositoryToken(OrderLine, EDataBases.primary),
  useValue: {
    createQueryBuilder: jest.fn().mockReturnValue(mockQb),
  },
}
```

## Asserting query arguments

```typescript
it('filters by invoiceId', async () => {
  mockQb.getRawMany.mockResolvedValue([]);
  await repository.findByInvoiceId(42);
  expect(mockQb.where).toHaveBeenCalledWith(
    expect.stringContaining('invoiceId'),
    expect.objectContaining({ invoiceId: 42 }),
  );
});
```

## Raw query mock (`query`)

```typescript
mockTypeOrmRepo.query = jest.fn().mockResolvedValue([{ count: '5' }]);
```

## Tips

- Always call `.mockReturnThis()` on every builder method that returns `this`.
- Failing to mock a chained method causes `TypeError: ... is not a function`.
- Use `expect.stringContaining` for partial WHERE clause assertions — full string matching is brittle.
