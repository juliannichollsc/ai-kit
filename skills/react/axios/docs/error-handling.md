# Error Handling

## Goal

Keep transport failures predictable by converting Axios-specific errors into a stable typed contract that the rest of the application can consume safely.

## Error Ownership by Layer

- HTTP client layer: detect timeout, network, cancellation, and malformed server responses
- Feature API layer: add endpoint context and map server payloads when needed
- Query or action layer: decide retry, fallback, and cache behavior
- UI layer: render messages, empty states, and recovery actions

## Normalized Error Shape

```ts
export type AppErrorCode =
  | 'NETWORK_ERROR'
  | 'TIMEOUT_ERROR'
  | 'UNAUTHORIZED'
  | 'FORBIDDEN'
  | 'NOT_FOUND'
  | 'VALIDATION_ERROR'
  | 'SERVER_ERROR'
  | 'UNKNOWN_ERROR';

export type AppError = {
  code: AppErrorCode;
  message: string;
  status?: number;
  retriable: boolean;
  details?: Record<string, unknown>;
  cause?: unknown;
};
```

## Axios Error Normalization

```ts
import axios, { type AxiosError } from 'axios';

type ServerErrorPayload = {
  message?: string;
  errors?: Record<string, unknown>;
};

export const normalizeHttpError = (error: unknown): AppError => {
  if (axios.isCancel(error)) {
    return {
      code: 'UNKNOWN_ERROR',
      message: 'Request was cancelled',
      retriable: false,
      cause: error,
    };
  }

  if (!axios.isAxiosError<ServerErrorPayload>(error)) {
    return {
      code: 'UNKNOWN_ERROR',
      message: 'Unexpected error',
      retriable: false,
      cause: error,
    };
  }

  if (error.code === AxiosError.ETIMEDOUT || error.code === 'ECONNABORTED') {
    return {
      code: 'TIMEOUT_ERROR',
      message: 'Request timeout',
      retriable: true,
      cause: error,
    };
  }

  if (!error.response) {
    return {
      code: 'NETWORK_ERROR',
      message: 'Network error',
      retriable: true,
      cause: error,
    };
  }

  const status = error.response.status;
  const payload = error.response.data;

  if (status === 401) {
    return {
      code: 'UNAUTHORIZED',
      message: payload?.message ?? 'Unauthorized',
      status,
      retriable: false,
      details: payload?.errors,
      cause: error,
    };
  }

  if (status === 403) {
    return {
      code: 'FORBIDDEN',
      message: payload?.message ?? 'Forbidden',
      status,
      retriable: false,
      details: payload?.errors,
      cause: error,
    };
  }

  if (status === 404) {
    return {
      code: 'NOT_FOUND',
      message: payload?.message ?? 'Resource not found',
      status,
      retriable: false,
      details: payload?.errors,
      cause: error,
    };
  }

  if (status === 422) {
    return {
      code: 'VALIDATION_ERROR',
      message: payload?.message ?? 'Validation failed',
      status,
      retriable: false,
      details: payload?.errors,
      cause: error,
    };
  }

  return {
    code: 'SERVER_ERROR',
    message: payload?.message ?? 'Server error',
    status,
    retriable: status >= 500,
    details: payload?.errors,
    cause: error,
  };
};
```

## Response Interceptor

Use a response interceptor to centralize normalization without swallowing failures.

```ts
import type { AxiosInstance } from 'axios';

export const attachErrorInterceptor = (client: AxiosInstance) => {
  client.interceptors.response.use(
    (response) => response,
    (error: unknown) => Promise.reject(normalizeHttpError(error)),
  );
};
```

## Auth Flows

If `401` requires refresh logic, keep the flow explicit and concurrency-safe.

- Guard against infinite refresh loops
- Queue or replay pending requests carefully
- Skip refresh for public endpoints or the refresh endpoint itself
- Reject with a normalized auth error if refresh fails

## Logging

Log enough metadata for diagnosis without leaking secrets.

- Log method, URL, status, duration, and request id
- Redact tokens, cookies, personal data, and raw payloads when not necessary
- Keep verbose logging development-only unless production observability requires it

## Anti-Patterns

- Showing toasts inside generic interceptors
- Returning different error shapes from different APIs
- Catching and replacing all errors with generic strings too early
- Parsing validation errors separately in every component
