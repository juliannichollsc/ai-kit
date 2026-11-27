# Multi-Channel Notification Dispatch

## `ChannelMapping` Type

Define a mapping type that binds each `NotificationChannel` to its own options shape. This is the single source of truth for what each channel accepts.

```typescript
export type ChannelMapping = {
  [NotificationChannel.EMAIL]: EmailOptions;
  [NotificationChannel.SMS]: SmsOptions;
};
```

Adding a new channel (e.g., `PUSH`) requires only a new entry here and a matching entry in `providerMap` — no switch/case to update.

## `NotificationsService`: Type-Safe Generic `send`

```typescript
@Injectable()
export class NotificationsService {
  private readonly providerMap: {
    [K in NotificationChannel]: ChannelProvider<ChannelMapping[K]>;
  };

  constructor(
    private readonly emailProvider: EmailProvider,
    private readonly smsProvider: FallbackSmsProvider,
  ) {
    this.providerMap = {
      [NotificationChannel.EMAIL]: this.emailProvider,
      [NotificationChannel.SMS]: this.smsProvider,
    };
  }

  async send<K extends NotificationChannel>(
    channel: K,
    options: ChannelMapping[K],
  ): Promise<void> {
    return this.providerMap[channel].send(options);
  }
}
```

TypeScript infers `options` from `channel` — passing `SmsOptions` to an `EMAIL` channel is a compile-time error. The `providerMap` object eliminates branching entirely: dispatch is a single index lookup.

## `FallbackSmsProvider`: Chain of Responsibility

```typescript
@Injectable()
export class FallbackSmsProvider implements SmsProvider {
  private readonly logger = new Logger(FallbackSmsProvider.name);

  constructor(private readonly providers: SmsProvider[]) {}

  async send(options: SmsOptions): Promise<void> {
    let lastError: Error;
    for (const provider of this.providers) {
      try {
        await provider.send(options);
        return;
      } catch (err) {
        lastError = err;
        this.logger.warn(
          `SMS provider ${provider.constructor.name} failed: ${err.message}`,
        );
      }
    }
    throw lastError;
  }
}
```

Providers are tried in array order (primary first). `provider.constructor.name` gives a human-readable name without requiring a `name` property on every implementation class. If all providers fail, the last error is rethrown so callers receive a real error, not a generic message.

## Factory Registration

```typescript
{
  provide: FallbackSmsProvider,
  inject: [TwilioSmsProvider, SnsSmsProvider],
  useFactory: (twilio: TwilioSmsProvider, sns: SnsSmsProvider) =>
    new FallbackSmsProvider([twilio, sns]),
}
```

Swap priority order by reordering the array — no code change needed elsewhere.

## `SnsSmsProvider` with AWS SNS

```typescript
@Injectable()
export class SnsSmsProvider implements SmsProvider {
  private readonly client: SNSClient;
  private readonly logger = new Logger(SnsSmsProvider.name);

  constructor(private readonly config: ConfigService) {
    this.client = new SNSClient({
      region: this.config.get<string>('aws.region'),
      credentials: {
        accessKeyId: this.config.get<string>('aws.accessKeyId'),
        secretAccessKey: this.config.get<string>('aws.secretAccessKey'),
      },
    });
  }

  async send(options: SmsOptions): Promise<void> {
    if (!options.to.startsWith('+')) {
      throw new Error(
        `Phone number must be in E.164 format (got: ${options.to})`,
      );
    }

    await this.client.send(
      new PublishCommand({
        PhoneNumber: options.to,
        Message: options.body,
      }),
    );

    this.logger.debug(`SNS SMS sent to ${options.to}`);
  }
}
```

SNS technically accepts numbers without `+` but does not reliably deliver them — validate E.164 format before sending. Throw early with an informative message so the caller can fix the data rather than getting a silent delivery failure.

## Proto Enum Mapping: Explicit `if/else if`

Proto enums are numeric at the wire level. Their numeric values are defined by declaration order in the `.proto` file and can change across versions if fields are added, removed, or reordered. Never use `Object.values(enum).indexOf(value)` — the index-based approach silently maps to the wrong member when the proto changes.

Always map explicitly with numeric literals:

```typescript
private mapProtoChannel(protoChannel: number): NotificationChannel {
  if (protoChannel === 0) return NotificationChannel.EMAIL;
  if (protoChannel === 1) return NotificationChannel.SMS;
  throw new Error(`Unknown proto channel value: ${protoChannel}`);
}

private mapProtoPurpose(protoPurpose: number): NSSendReason {
  if (protoPurpose === 0) return NSSendReason.ACCOUNT_VERIFICATION;
  if (protoPurpose === 1) return NSSendReason.PASSWORD_RECOVERY;
  if (protoPurpose === 2) return NSSendReason.IDENTITY_VERIFICATION;
  if (protoPurpose === 3) return NSSendReason.DELETE_ACCOUNT;
  throw new Error(`Unknown proto purpose value: ${protoPurpose}`);
}
```

Keep these functions private to the service layer — they are an implementation detail of the proto contract, not domain logic. When the `.proto` file is updated, update these functions at the same time and review the numeric assignments in the generated descriptor.
