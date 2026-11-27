# Factory Patterns — Test Fixtures

Project-standard factories. Each provides all required entity fields and accepts `Partial<T>` overrides.

## Entities

### RefundType (`refund-types.repository.spec.ts` — gold standard)
```typescript
const makeRefundType = (overrides: Partial<RefundType> = {}): RefundType => ({
  rtyId: 1,
  rtyCode: 'REFUND',
  rtyName: 'Refund',
  rtyDescription: 'Desc',
  rtyScope: 'individual',
  rtyBalanceType: 'DEBIT',
  rtyActive: true,
  rtyCreatedAt: new Date('2026-01-01'),
  rtyUpdatedAt: new Date('2026-01-01'),
  ...overrides,
});
```

### Endpoint
```typescript
const makeEndpoint = (): Endpoint => ({
  id: 1,
  funcion: 'getAll',
  activo: true,
  tiempoSeg: 0,
  fechaCreacion: new Date('2026-01-01'),
  emails: null,
});
```

### Parametrica
```typescript
const makeParametrica = (): Parametrica => ({
  id: 1,
  nombre: 'RATE_PCT',
  clave: '0.05',
  activo: true,
  fechaCreacion: new Date('2026-01-01'),
});
```

### Balance (entity with relations)
```typescript
const makeBalance = (overrides: Partial<Balance> = {}): Balance => ({
  rfdId: 1,
  rfdCustomerId: 101,
  rfdSourceOrderId: 5042,
  rfdOriginalAmount: 1000,
  rfdRemainingAmount: 1000,
  rfdDescription: 'Damaged item',
  rfdTypeId: 1,
  rfdContractNumber: 'CT-0001-TEST',
  rfdStatus: 'active',
  rfdCreatedAt: new Date('2026-01-01'),
  rfdUpdatedAt: new Date('2026-01-01'),
  refundType: null as unknown as RefundType,
  user: null as unknown as User,
  sourceOrder: null as unknown as Order,
  invoiceAdjustments: [],
  ...overrides,
}) as Balance;
```

## Interface row mocks

Raw-query interfaces (`IAccountManagerRow`, `IAuditListRow`, etc.) are plain objects — no cast needed:

```typescript
const makeGroupedRow = (overrides: Partial<IBalanceGroupedRow> = {}): IBalanceGroupedRow => ({
  idCustomer: 101,
  nameCustomer: 'Ana Ruiz',
  statusCustomer: 'active',
  balance: '500.00',
  idAccountManager: 5,
  accountManager: 'Maria López',
  ...overrides,
});
```

## Naming convention

- `make<EntityName>` for entity factories.
- `make<InterfaceName>` for interface/row factories.
- Always define at the top of the spec file, before `describe`.
