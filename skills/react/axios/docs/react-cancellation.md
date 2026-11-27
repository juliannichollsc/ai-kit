# React Cancellation

## Goal

Prevent race conditions, stale UI updates, and wasted network work by passing cancellation signals from React and TanStack Query into Axios requests.

## Use `signal`, Not Legacy Cancel Tokens

Axios supports the standard `AbortSignal` API. Prefer it for all new code.

```ts
import axios from 'axios';

export const getProfile = async (signal?: AbortSignal) => {
  const response = await axios.get('/profile', { signal });
  return response.data;
};
```

## React `useEffect`

Create an `AbortController` for manual effects and abort on cleanup.

```tsx
import { useEffect, useState } from 'react';

type Profile = {
  id: string;
  name: string;
};

export const ProfileView = ({ userId }: { userId: string }) => {
  const [profile, setProfile] = useState<Profile | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    void getProfile(controller.signal).then(setProfile).catch((error) => {
      if (controller.signal.aborted) {
        return;
      }

      throw error;
    });

    return () => {
      controller.abort();
    };
  }, [userId]);

  return profile ? <div>{profile.name}</div> : null;
};
```

## TanStack Query

TanStack Query already provides a signal to the query function. Forward it to Axios.

```ts
import type { QueryFunctionContext } from '@tanstack/react-query';

type UsersQueryKey = ['users', { search: string }];

export const getUsers = async (
  search: string,
  signal?: AbortSignal,
): Promise<User[]> => {
  const response = await privateApiClient.get<UserDto[]>('/users', {
    params: { search },
    signal,
  });

  return response.data.map(mapUserDto);
};

export const usersQuery = async ({
  queryKey,
  signal,
}: QueryFunctionContext<UsersQueryKey>) => {
  const [, { search }] = queryKey;
  return getUsers(search, signal);
};
```

## Mutation and Interaction Patterns

Cancellation also matters for rapidly changing user inputs.

- Cancel obsolete searches when the query changes
- Abort requests tied to closing modals or route changes
- Avoid updating local state after a request became irrelevant

## Shared API Contract

Make cancellation a first-class part of feature API signatures.

```ts
type RequestOptions = {
  signal?: AbortSignal;
};

export const updateUser = async (
  payload: UpdateUserInput,
  options: RequestOptions = {},
): Promise<User> => {
  const response = await privateApiClient.patch<UserDto>('/users/me', payload, {
    signal: options.signal,
  });

  return mapUserDto(response.data);
};
```

## Anti-Patterns

- Ignoring the query `signal` from TanStack Query
- Using boolean flags instead of actual cancellation when Axios supports `signal`
- Updating UI state after unmount or after a newer request superseded the old one
- Re-implementing cancellation logic separately in every component instead of passing `signal` through shared APIs
