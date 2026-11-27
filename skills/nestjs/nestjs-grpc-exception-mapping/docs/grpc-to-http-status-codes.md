# gRPC→HTTP Status Code Mapping

## Detecting the Two Error Shapes

At runtime, two structurally different objects can reach the filter. Inspect the shape with typeof guards — do not rely on instanceof for the raw gRPC error because it is a plain object, not a class instance.

```typescript
import { Status as GrpcStatus } from '@grpc/grpc-js/build/src/constants';
import { RpcException } from '@nestjs/microservices';

if (typeof (exception as any).code === 'number' && typeof (exception as any).details === 'string') {
  // Raw @grpc/grpc-js error: numeric status code + details string
  const factory = GRPC_TO_HTTP[(exception as any).code];
  httpException = factory
    ? factory((exception as any).details)
    : new InternalServerErrorException((exception as any).details);
} else if (exception instanceof RpcException) {
  // NestJS RpcException: getError() returns { code: string; message: string }
  const err = exception.getError() as { code: string; message: string };
  httpException = mapErrorCodeToException(err.code, err.message);
} else {
  throw exception; // not a gRPC error — delegate to the next filter
}
```

**Import path:** always import `Status` from `@grpc/grpc-js/build/src/constants`, not from `@grpc/grpc-js`. The top-level re-export can be `undefined` at module load time when the filter is instantiated early in the bootstrap sequence, causing the enum keys to evaluate to `undefined` and silently breaking every lookup.

## `GRPC_TO_HTTP` Status Map (13 entries)

```typescript
import {
  BadRequestException,
  ConflictException,
  ForbiddenException,
  HttpException,
  InternalServerErrorException,
  NotFoundException,
  NotImplementedException,
  ServiceUnavailableException,
  UnauthorizedException,
} from '@nestjs/common';
import { Status as GrpcStatus } from '@grpc/grpc-js/build/src/constants';

export const GRPC_TO_HTTP: Record<number, (msg: string) => HttpException> = {
  [GrpcStatus.INVALID_ARGUMENT]:    (m) => new BadRequestException(m),
  [GrpcStatus.FAILED_PRECONDITION]: (m) => new BadRequestException(m),
  [GrpcStatus.OUT_OF_RANGE]:        (m) => new BadRequestException(m),
  [GrpcStatus.UNAUTHENTICATED]:     (m) => new UnauthorizedException(m),
  [GrpcStatus.PERMISSION_DENIED]:   (m) => new ForbiddenException(m),
  [GrpcStatus.NOT_FOUND]:           (m) => new NotFoundException(m),
  [GrpcStatus.ALREADY_EXISTS]:      (m) => new ConflictException(m),
  [GrpcStatus.ABORTED]:             (m) => new ConflictException(m),
  [GrpcStatus.RESOURCE_EXHAUSTED]:  (m) => new HttpException(m, 429),
  [GrpcStatus.UNIMPLEMENTED]:       (m) => new NotImplementedException(m),
  [GrpcStatus.UNAVAILABLE]:         (m) => new ServiceUnavailableException(m),
  [GrpcStatus.DEADLINE_EXCEEDED]:   (m) => new HttpException(m, 504),
  [GrpcStatus.CANCELLED]:           (m) => new HttpException(m, 499),
};
```

Status codes that do not map to a named NestJS exception class (429, 504, 499) use raw `HttpException` with the numeric status. NestJS does not ship a `TooManyRequestsException` that accepts a custom message, a `GatewayTimeoutException`, or a `ClientClosedRequestException` — do not invent wrappers.

Summary of non-obvious mappings:

| gRPC Status | HTTP | Rationale |
|---|---|---|
| `INVALID_ARGUMENT` | 400 | Caller sent bad input |
| `FAILED_PRECONDITION` | 400 | State violated, caller must fix |
| `OUT_OF_RANGE` | 400 | Value outside accepted range |
| `UNAUTHENTICATED` | 401 | Missing or invalid credentials |
| `PERMISSION_DENIED` | 403 | Authenticated but not authorised |
| `NOT_FOUND` | 404 | Resource does not exist |
| `ALREADY_EXISTS` | 409 | Uniqueness conflict |
| `ABORTED` | 409 | Concurrency conflict (optimistic lock, etc.) |
| `RESOURCE_EXHAUSTED` | 429 | Rate limit hit |
| `UNIMPLEMENTED` | 501 | RPC method not implemented |
| `UNAVAILABLE` | 503 | Downstream service not reachable |
| `DEADLINE_EXCEEDED` | 504 | Upstream timed out |
| `CANCELLED` | 499 | Client cancelled the request |

## `mapErrorCodeToException`

`RpcException` payloads carry a custom domain string in `code`, not a gRPC numeric status. Centralise the mapping in a utility exported from a shared file — never inline it in multiple filters.

```typescript
import {
  BadRequestException,
  ConflictException,
  ForbiddenException,
  HttpException,
  InternalServerErrorException,
  NotFoundException,
  UnauthorizedException,
} from '@nestjs/common';

export function mapErrorCodeToException(code: string, message: string): HttpException {
  switch (code) {
    case 'USER_NOT_FOUND':
    case 'RECORD_NOT_FOUND':
      return new NotFoundException(message);
    case 'ALREADY_EXISTS':
    case 'DUPLICATE_ENTRY':
      return new ConflictException(message);
    case 'INVALID_CREDENTIALS':
    case 'TOKEN_EXPIRED':
      return new UnauthorizedException(message);
    case 'FORBIDDEN':
      return new ForbiddenException(message);
    case 'VALIDATION_ERROR':
      return new BadRequestException(message);
    default:
      // Log the unknown code before falling back — keeps the map accurate over time
      return new InternalServerErrorException(message);
  }
}
```

The `default` branch must always return an exception — never swallow it silently. Log the unrecognised `code` value so it can be added to the map during the next iteration.

## `GrpcExceptionFilter` Implementation

```typescript
import { ArgumentsHost, Catch, HttpException, InternalServerErrorException } from '@nestjs/common';
import { HttpAdapterHost } from '@nestjs/core';
import { RpcException } from '@nestjs/microservices';
import { Status as GrpcStatus } from '@grpc/grpc-js/build/src/constants';

@Catch()  // no type argument — intercepts every thrown value
export class GrpcExceptionFilter {
  constructor(private readonly httpAdapterHost: HttpAdapterHost) {}

  catch(exception: unknown, host: ArgumentsHost): void {
    const { httpAdapter } = this.httpAdapterHost;
    const ctx = host.switchToHttp();
    let httpException: HttpException;

    if (
      typeof (exception as any).code === 'number' &&
      typeof (exception as any).details === 'string'
    ) {
      const factory = GRPC_TO_HTTP[(exception as any).code];
      httpException = factory
        ? factory((exception as any).details)
        : new InternalServerErrorException((exception as any).details);
    } else if (exception instanceof RpcException) {
      const err = exception.getError() as { code: string; message: string };
      httpException = mapErrorCodeToException(err.code, err.message);
    } else {
      throw exception; // must re-throw — swallowing here produces a 200 empty response
    }

    const status = httpException.getStatus();
    httpAdapter.reply(ctx.getResponse(), httpException.getResponse(), status);
  }
}
```

Use `HttpAdapterHost` (not `Response`) to write the reply. Calling `response.status().json()` directly couples the filter to Express and silently breaks under Fastify.
