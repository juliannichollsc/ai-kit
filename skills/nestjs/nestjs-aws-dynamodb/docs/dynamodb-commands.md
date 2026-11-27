# DynamoDB Commands — AWS SDK v3

## `AwsConfigService`: Injectable Client Factory

Centralise DynamoDB client construction in a dedicated injectable service. This keeps credentials and client configuration out of domain services and makes it straightforward to swap client options per environment.

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { DynamoDBClient } from '@aws-sdk/client-dynamodb';
import { DynamoDBDocumentClient } from '@aws-sdk/lib-dynamodb';

@Injectable()
export class AwsConfigService {
  private readonly dynamoDBClient: DynamoDBClient;

  constructor(private readonly configService: ConfigService) {
    this.dynamoDBClient = new DynamoDBClient({
      region: this.configService.get<string>('aws.region'),
      // Credentials are omitted intentionally.
      // In ECS/Lambda the SDK resolves credentials from the IAM role via the
      // credential provider chain. In local dev, set AWS_ACCESS_KEY_ID and
      // AWS_SECRET_ACCESS_KEY in the environment — the SDK picks them up
      // automatically without any code change.
    });
  }

  getDynamoDBDocumentClient(): DynamoDBDocumentClient {
    return DynamoDBDocumentClient.from(this.dynamoDBClient);
  }
}
```

**Never hardcode credentials.** Never conditionally inject `credentials: { accessKeyId, secretAccessKey }` only in dev — the credential provider chain already handles local env vars. Mixing both paths leads to diverging behaviour between environments.

`DynamoDBDocumentClient.from(client)` wraps the low-level `DynamoDBClient` and marshals JavaScript objects to/from DynamoDB's typed attribute format automatically. Domain services should always work with `DynamoDBDocumentClient`, never with the raw client directly.

## Wiring `AwsConfigService` in a Module

Export `AwsConfigService` from a shared `AwsModule` and import that module wherever DynamoDB access is needed. This avoids re-instantiating the underlying `DynamoDBClient` per feature module.

```typescript
@Module({
  providers: [AwsConfigService],
  exports: [AwsConfigService],
})
export class AwsModule {}
```

## Injecting the Client in a Service

Inject `AwsConfigService` via the constructor and call `getDynamoDBDocumentClient()` in the constructor body. Do not defer client creation to `onModuleInit` — the client is stateless and safe to create synchronously at construction time.

```typescript
@Injectable()
export class AuthzService {
  private readonly docClient: DynamoDBDocumentClient;

  constructor(
    private readonly awsConfig: AwsConfigService,
    private readonly logger: AppLogger,
  ) {
    this.docClient = this.awsConfig.getDynamoDBDocumentClient();
  }
}
```

Reserve `onModuleInit` for genuinely async startup work (e.g. warming a connection pool or prefetching data), not for synchronous client construction.

---

## `QueryCommand`: Fetching Items by Key

```typescript
import { QueryCommand } from '@aws-sdk/lib-dynamodb';

const result = await this.docClient.send(
  new QueryCommand({
    TableName: this.configService.get<string>('dynamodb.permissionsTable'),
    KeyConditionExpression: 'roleId = :roleId',
    ExpressionAttributeValues: {
      ':roleId': roleId,
    },
    ProjectionExpression: 'roleId, permissionId, #st',
    ExpressionAttributeNames: {
      '#st': 'status', // 'status' is a DynamoDB reserved word
    },
  }),
);
return result.Items ?? [];
```

**Key rules:**

- `KeyConditionExpression` operates only on the partition key and (optionally) the sort key. Use `FilterExpression` for non-key attributes, but note that filter expressions are applied _after_ items are read, so they do not reduce RCU consumption.
- `ProjectionExpression` limits the attributes returned over the wire. Use it when items have large attributes not needed by the caller.
- Attribute names that clash with DynamoDB reserved words (`status`, `name`, `data`, `role`, `timestamp`, etc.) **must** be aliased via `ExpressionAttributeNames`. Omitting the alias causes a `ValidationException` at runtime that is not caught at compile time.
- `result.Items` may be `undefined` when zero items match — always default to `[]`.

---

## `PutCommand`: Writing an Item

```typescript
import { PutCommand } from '@aws-sdk/lib-dynamodb';

await this.docClient.send(
  new PutCommand({
    TableName: this.configService.get<string>('dynamodb.permissionsTable'),
    Item: {
      roleId,
      permissionId,
      createdAt: new Date().toISOString(),
    },
  }),
);
```

`PutCommand` performs an **unconditional overwrite** by default. To prevent overwriting an existing item, add a `ConditionExpression`:

```typescript
await this.docClient.send(
  new PutCommand({
    TableName: this.tableName,
    Item: { roleId, permissionId, createdAt: new Date().toISOString() },
    ConditionExpression: 'attribute_not_exists(roleId)',
  }),
);
```

Without `attribute_not_exists`, a duplicate write silently replaces the existing item — no error is raised.

---

## `UpdateCommand`: Partial Updates and Reserved Words

```typescript
import { UpdateCommand } from '@aws-sdk/lib-dynamodb';

await this.docClient.send(
  new UpdateCommand({
    TableName: this.configService.get<string>('dynamodb.permissionsTable'),
    Key: { roleId, permissionId },
    UpdateExpression: 'SET #st = :status, updatedAt = :updatedAt',
    ExpressionAttributeNames: {
      '#st': 'status', // reserved word alias
    },
    ExpressionAttributeValues: {
      ':status': newStatus,
      ':updatedAt': new Date().toISOString(),
    },
    ConditionExpression: 'attribute_exists(roleId)',
  }),
);
```

**Key rules:**

- `UpdateExpression` uses `SET`, `REMOVE`, `ADD`, or `DELETE` clauses. Prefer `SET` for attribute writes and `REMOVE` for attribute deletion over `PutCommand` when you need partial updates.
- `ConditionExpression: 'attribute_exists(roleId)'` causes the command to throw `ConditionalCheckFailedException` if the item does not exist. Catch this specifically when you need to distinguish "item not found" from other DynamoDB errors.
- `ExpressionAttributeNames` is required for any attribute name that is a DynamoDB reserved word. Aliases must start with `#`.

---

## Table Key Design and IAM

Design the primary key for the dominant access pattern. For a permissions table:

- **Partition key:** `roleId` — distributes data by role; enables a single `Query` to return all permissions for a role.
- **Sort key:** `permissionId` — allows filtering within a partition without a `Scan`.

A `Query` reads only the target partition. A `Scan` reads the entire table — **never use `Scan` in a hot read path.**

The ECS task role must grant `dynamodb:Query`, `dynamodb:PutItem`, `dynamodb:UpdateItem`, and `dynamodb:GetItem` on the specific table ARN. `dynamodb:Query` (partition key, multiple items) is distinct from `dynamodb:GetItem` (full primary key, one item) — grant both only if both are used.
