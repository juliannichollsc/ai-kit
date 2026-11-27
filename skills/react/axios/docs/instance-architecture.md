# Instance Architecture

## Goal

Design Axios clients so shared transport concerns stay centralized while each API keeps its own configuration, auth model, and operational behavior.

## Recommended Pattern

1. Create a small factory for shared defaults
2. Build named instances from that factory
3. Attach reusable interceptors through composition
4. Expose typed helpers or instances from the shared client layer
5. Keep feature API files focused on endpoints and mapping

## Example

```ts
import axios, { type AxiosInstance, type CreateAxiosDefaults } from 'axios';

type ApiClientOptions = {
  baseURL: string;
  timeout?: number;
  withCredentials?: boolean;
};

const DEFAULT_TIMEOUT = 10_000;

export const createApiClient = ({
  baseURL,
  timeout = DEFAULT_TIMEOUT,
  withCredentials = false,
}: ApiClientOptions): AxiosInstance =>
  axios.create({
    baseURL,
    timeout,
    withCredentials,
    headers: {
      'Content-Type': 'application/json',
    },
  } satisfies CreateAxiosDefaults);

export const publicApiClient = createApiClient({
  baseURL: process.env.NEXT_PUBLIC_API_URL!,
});

export const privateApiClient = createApiClient({
  baseURL: process.env.NEXT_PUBLIC_API_URL!,
  withCredentials: true,
});

export const exportApiClient = createApiClient({
  baseURL: process.env.NEXT_PUBLIC_REPORTS_API_URL!,
  timeout: 30_000,
  withCredentials: true,
});
```

## Interceptor Composition

Prefer registration helpers instead of inline interceptor setup scattered across files.

```ts
import type { AxiosInstance } from 'axios';

type AccessTokenResolver = () => string | null;

export const attachAuthInterceptor = (
  client: AxiosInstance,
  getAccessToken: AccessTokenResolver,
) => {
  client.interceptors.request.use((config) => {
    const token = getAccessToken();

    if (token) {
      config.headers.set('Authorization', `Bearer ${token}`);
    }

    return config;
  });
};

export const attachLoggingInterceptor = (client: AxiosInstance) => {
  client.interceptors.request.use((config) => {
    if (process.env.NODE_ENV === 'development') {
      console.debug('[http:request]', {
        method: config.method,
        url: config.url,
        baseURL: config.baseURL,
      });
    }

    return config;
  });

  client.interceptors.response.use((response) => {
    if (process.env.NODE_ENV === 'development') {
      console.debug('[http:response]', {
        status: response.status,
        url: response.config.url,
      });
    }

    return response;
  });
};
```

## Feature API Boundary

Feature API modules should depend on the shared client and return mapped data instead of transport objects.

```ts
import { privateApiClient } from '@/core/libs/http-client';
import type { UserDto, User } from '../domain/users.types';

const mapUserDto = (dto: UserDto): User => ({
  id: dto.id,
  fullName: dto.full_name,
  email: dto.email,
});

export const getUsers = async (signal?: AbortSignal): Promise<User[]> => {
  const response = await privateApiClient.get<UserDto[]>('/users', { signal });
  return response.data.map(mapUserDto);
};
```

## Timeouts

- Set a default timeout on every instance
- Use shorter timeouts for user-blocking interactions
- Use dedicated instances for long-running exports instead of frequently overriding per request
- Keep timeout values configuration-driven when environments differ

## Anti-Patterns

- One giant Axios instance for every backend regardless of auth and timeout differences
- Creating instances inside feature API functions
- Repeating auth header injection manually in endpoint calls
- Returning raw DTOs or `AxiosResponse` objects to the UI layer
