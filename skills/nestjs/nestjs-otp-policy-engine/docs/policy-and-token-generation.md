# OTP Policy Configuration + Secure Token Generation

## `OTPPolicy` Interface

```typescript
export interface OTPPolicy {
  ttlMinutes: number;
  length: number;
  maxResendsPerHour: number;
  maxAttempts: number;
  channel: NotificationChannel[];
}
```

Every field is required. `channel` is an array to support multi-channel delivery (e.g., SMS + push) for the same purpose.

## `OTPPolicyService`: Constructor Initialization

Initialize `policies` in the constructor — config is synchronous, so `onModuleInit` adds no value and makes the class harder to test.

```typescript
@Injectable()
export class OTPPolicyService {
  private readonly policies: Record<NSSendReason, OTPPolicy>;

  constructor(private readonly config: ConfigService) {
    this.policies = this.initializePolicies();
  }

  private initializePolicies(): Record<NSSendReason, OTPPolicy> {
    return {
      [NSSendReason.ACCOUNT_VERIFICATION]: {
        ttlMinutes: this.config.get<number>('otp.accountVerification.ttlMinutes'),
        length: this.config.get<number>('otp.accountVerification.length'),
        maxResendsPerHour: this.config.get<number>('otp.accountVerification.maxResendsPerHour'),
        maxAttempts: this.config.get<number>('otp.accountVerification.maxAttempts'),
        channel: [NotificationChannel.EMAIL],
      },
      [NSSendReason.PASSWORD_RECOVERY]: {
        ttlMinutes: this.config.get<number>('otp.passwordRecovery.ttlMinutes'),
        length: this.config.get<number>('otp.passwordRecovery.length'),
        maxResendsPerHour: this.config.get<number>('otp.passwordRecovery.maxResendsPerHour'),
        maxAttempts: this.config.get<number>('otp.passwordRecovery.maxAttempts'),
        channel: [NotificationChannel.EMAIL],
      },
      [NSSendReason.IDENTITY_VERIFICATION]: {
        ttlMinutes: this.config.get<number>('otp.identityVerification.ttlMinutes'),
        length: this.config.get<number>('otp.identityVerification.length'),
        maxResendsPerHour: this.config.get<number>('otp.identityVerification.maxResendsPerHour'),
        maxAttempts: this.config.get<number>('otp.identityVerification.maxAttempts'),
        channel: [NotificationChannel.SMS],
      },
      [NSSendReason.DELETE_ACCOUNT]: {
        ttlMinutes: this.config.get<number>('otp.deleteAccount.ttlMinutes'),
        length: this.config.get<number>('otp.deleteAccount.length'),
        maxResendsPerHour: this.config.get<number>('otp.deleteAccount.maxResendsPerHour'),
        maxAttempts: this.config.get<number>('otp.deleteAccount.maxAttempts'),
        channel: [NotificationChannel.EMAIL, NotificationChannel.SMS],
      },
    };
  }
}
```

All config keys must be present in the Joi validation schema. A missing key resolves to `undefined` at runtime and causes silent `NaN` bugs.

## `getPolicy`: Fail Fast on Unknown Purpose

```typescript
getPolicy(purpose: NSSendReason): OTPPolicy {
  const policy = this.policies[purpose];
  if (!policy) {
    this.logger.warn(`No OTP policy found for purpose: ${purpose}`);
    throw new NotFoundException(`No OTP policy found for purpose: ${purpose}`);
  }
  return policy;
}
```

A missing policy means a configuration gap — it is not a user error. Log the unrecognized purpose value at `warn` level before throwing so operators can trace it.

## Cryptographic Token Generation

Never use `Math.random()` — it is not cryptographically secure and must not be used for OTP generation.

**Simple form (lengths 1–9):**

```typescript
import * as crypto from 'crypto';

function generateCode(length: number): string {
  return crypto.randomInt(0, 10 ** length).toString().padStart(length, '0');
}
```

`crypto.randomInt` uses the OS CSPRNG. `10 ** length` stays within safe integer range up to length 9 (`10^9 = 1_000_000_000 < Number.MAX_SAFE_INTEGER`).

**Byte-precise form (lengths >= 10 or when uniformity is critical):**

```typescript
function generateCode(length: number): string {
  const n = Math.ceil(length * Math.log2(10) / 8);
  const raw = parseInt(crypto.randomBytes(n).toString('hex'), 16);
  return (raw % (10 ** length)).toString().padStart(length, '0');
}
```

`Math.ceil(length * Math.log2(10) / 8)` computes the minimum byte count to represent `10^length` values. Modulo bias is negligible when the byte count is chosen this way.

**Selection rule:** use `crypto.randomInt` for `length <= 9`; use the byte-precise form for longer codes.

## SHA-256 Hash Before Storage

Never write the raw OTP to Redis or any persistent store. Always hash with SHA-256 first.

```typescript
function hashCode(code: string): string {
  return crypto.createHash('sha256').update(code).digest('hex');
}

// On issue:
const code = generateCode(policy.length);
const hashed = hashCode(code);
await this.cache.set(`otp:${purpose}:${identifier}`, hashed, policy.ttlMinutes * 60);

// On verify:
const stored = await this.cache.get(`otp:${purpose}:${identifier}`);
if (!stored) throw new NotFoundException('OTP expired or not found');
const candidate = hashCode(submittedCode);
if (candidate !== stored) {
  // increment attempts, check maxAttempts
  throw new BadRequestException('Invalid OTP');
}
await this.cache.del(`otp:${purpose}:${identifier}`);
```

SHA-256 output is deterministic: comparing hex strings with `===` is sufficient. A Redis breach exposes only hashes, not usable codes.

## `OneTimeCodeService`: `Scope.REQUEST`

```typescript
@Injectable({ scope: Scope.REQUEST })
export class OneTimeCodeService {
  private otcService: OTCServiceClient;

  constructor(
    @Inject('OTC_PACKAGE') private readonly otcClient: ClientGrpc,
    private readonly i18n: I18nService,
  ) {
    // Safe in REQUEST scope constructor: DI is fully resolved per request
    this.otcService = this.otcClient.getService('OTCService') as unknown as OTCServiceClient;
  }
}
```

`Scope.REQUEST` creates a fresh instance per HTTP request, so `I18nService` captures the request locale correctly. Calling `getService()` in the constructor is safe here because the DI container has already resolved all dependencies before invoking the constructor.

For `Scope.DEFAULT` (singleton), `getService()` must be called in `onModuleInit` — the gRPC client may not be ready at construction time in singleton scope.

Any provider that depends on a `Scope.REQUEST` provider is automatically promoted to `REQUEST` scope. Audit the dependency graph when adding `Scope.REQUEST` providers to ensure shared/stateful services are not unintentionally promoted.
