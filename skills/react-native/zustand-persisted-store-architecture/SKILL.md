---
name: zustand-persisted-store-architecture
description: >
  Defines a production Zustand store architecture: middleware stack order,
  namespaced slice pattern, selective persistence with AsyncStorage, and the hydration
  merge strategy that prevents action loss. Apply this skill when creating, modifying,
  or debugging any store slice, persistence config, or state management code under src/store/.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Zustand Persisted Store Architecture

## Skill Description

This skill defines a production Zustand store architecture: how slices are composed, how middleware is stacked, how selective persistence works with AsyncStorage, and how hydration merging prevents action loss. Apply this skill when creating, modifying, or debugging any store slice, persistence config, or state management code under `src/store/`.

---

## Middleware Stack

The store uses four middlewares applied **outside-in**. Order is load-bearing — changing it breaks persistence or devtools:

```
devtools → persist → subscribeWithSelector → immer → slices
```

```typescript
export const useAppStore = create<Store>()(
  devtools(
    persist(
      subscribeWithSelector(
        immer((...args) => ({
          ...createGlobalSlice(...args),
          ...createAuthSlice(...args),
          ...createSupportSlice(...args),
          ...createServiceSlice(...args),
          ...createMembershipSlice(...args),
        })),
      ),
      {
        name: 'app-store',
        storage: createJSONStorage(() => zustandStorage),
        partialize,
        merge,
      },
    ),
    { name: 'GlobalDevtools' },
  ),
);
```

Why this order matters:
- `devtools` outermost — sees every state update including hydration.
- `persist` wraps the selector/immer core — serializes final resolved state, not Immer drafts.
- `subscribeWithSelector` — enables granular subscriptions like `subscribe(s => s.auth.accessToken, cb)`.
- `immer` innermost — slices can use either Immer draft mutation or spread patterns.

## Namespaced Slice Pattern

Every slice nests its state and actions under a **single top-level key** matching its domain. State never lives at the store root.

### Root Store Type

```typescript
export type Store = GlobalSliceType
  & AuthSliceType
  & SupportSliceType
  & ServiceSliceType
  & MembershipSliceType;
```

### Slice Type Contract

Each slice defines three exports in `src/infrastructure/models/store/<name>.interface.ts`:

```typescript
// 1. State interface — data fields only
export interface AuthState {
  auth: {
    accessToken: string | null;
    refreshToken: string | null;
    isAuthenticated: boolean;
    userInfo: userDataForStepper | null;
    userRegisterData: RegisterForm | null;
    expandedServiceId: string[] | number[];
    idServiceDone: string[] | number[];
  };
}

// 2. Actions interface — mutator functions
export interface AuthActions {
  auth: {
    setTokens: (tokens: { accessToken?: string | null; refreshToken?: string | null }) => Promise<void>;
    clearTokens: () => void;
    setIsAuthenticated: (isAuthenticated: boolean) => void;
    setUserInfo: (userInfo: userDataForStepper | null) => void;
    setUserRegisterData: (userRegisterData: RegisterForm | null) => void;
    resetState: () => void;
  };
}

// 3. Union type consumed by the store
export type AuthSliceType = AuthState & AuthActions;
```

Both `State` and `Actions` are nested under the same key (`auth`). The union merges them into one namespace object containing both data and functions.

### Initial State Constants

Each slice has a plain-object initial state in `src/infrastructure/constants/store/<name>.slice.ts`:

```typescript
export const initialAuthState = {
  idServiceDone: [],
  expandedServiceId: [],
  accessToken: null,
  refreshToken: null,
  userInfo: null,
  isAuthenticated: false,
  userRegisterData: null,
};
```

These contain **only data fields, never functions**. They are spread into the slice creator and reused by `resetState`.

### Slice Creator

Slice creators live in `src/store/slices/<name>/<name>.store.ts` and follow this exact pattern:

```typescript
export const createAuthSlice: StateCreator<
  import('../../store').Store,   // lazy import breaks circular dependency
  [],
  [],
  AuthSliceType
> = (set, get) => ({
  auth: {
    ...initialAuthState,         // spread data defaults first
    setTokens: async (tokens) =>
      set(state => ({
        auth: {
          ...state.auth,         // ALWAYS spread current slice state
          ...tokens,
        },
      })),
    clearTokens: () =>
      set(state => ({
        auth: {
          ...state.auth,
          accessToken: null,
          refreshToken: null,
          userInfo: null,
          isAuthenticated: false,
        },
      })),
    resetState: () =>
      set(state => ({
        auth: {
          ...state.auth,         // preserves action references
          ...initialAuthState,   // resets data to defaults
        },
      })),
  },
});
```

Critical rules for setters:
1. **Always spread `state.<sliceName>`** before changes — this preserves sibling fields and action functions on the namespace object.
2. **Never replace the namespace object wholesale** — `set({ auth: { onlyOneField: true } })` destroys all other fields and actions.
3. **Use `get()` for cross-slice reads** — e.g., `get().auth.userInfo` from inside the membership slice.
4. **Use the lazy `import('../../store').Store` type** in the `StateCreator` generic to avoid circular imports.

## Selective Persistence

The `partialize` function picks **only specific data fields** to write to AsyncStorage. Most slices (global, service, support) are entirely transient and reset on app launch:

```typescript
partialize: state => ({
  auth: {
    accessToken: state.auth.accessToken,
    refreshToken: state.auth.refreshToken,
    userInfo: state.auth.userInfo,
    isAuthenticated: state.auth.isAuthenticated,
    userRegisterData: state.auth.userRegisterData,
  },
  membership: {
    awaitResponseTracker: state.membership.awaitResponseTracker,
  },
}),
```

Rules:
- Never persist action functions — they are not serializable.
- Never persist an entire slice object — explicitly list each field.
- Transient UI state (notifications, menus, orientation, tracking flags) must not be persisted.

## Hydration Merge Strategy

This is the most critical piece. Zustand's default merge is shallow: `{ ...currentState, ...persistedState }`. With namespaced slices, that **replaces the entire `auth` object** — including action functions that `partialize` excluded — with a partial object that has only data. Actions disappear.

The custom `merge` function does a **per-slice deep merge**:

```typescript
merge: (persistedState, currentState) => ({
  ...currentState,                                     // full runtime state (all actions intact)
  ...(persistedState as Store),                        // overlay persisted top-level keys
  auth: {
    ...currentState.auth,                              // runtime defaults + action functions
    ...(persistedState as Partial<Store>)?.auth,        // persisted data fields overlay
  },
  membership: {
    ...currentState.membership,
    ...(persistedState as Partial<Store>)?.membership,
  },
}),
```

The pattern is: for every slice that has entries in `partialize`, there **must** be a corresponding deep-merge block here. Missing it means actions vanish after the first app restart.

## Store Reset / Logout

`invalidateStore()` calls `resetState()` on every slice. Each `resetState` spreads `initialState` over the current state, resetting data while keeping action references alive:

```typescript
export const invalidateStore = () => {
  const state = useAppStore.getState();
  state.auth.resetState();
  state.membership.resetMembershipState();
  state.global.resetState();
  state.service.resetState();
  state.support.resetState();
};
```

Every slice must have a `resetState` action, and it must be called from `invalidateStore`.

## Accessing State Outside React

The store is used imperatively (outside hooks) via `useAppStore.getState()`:

```typescript
// In Axios interceptors (src/services/api.ts)
const token = useAppStore.getState().auth.accessToken;

// On 401 response
useAppStore.getState().auth.clearTokens();
```

This works because Zustand stores are vanilla JS — not tied to React's lifecycle.

## Checklist: Adding a New Slice

1. **Define interfaces** in `src/infrastructure/models/store/<name>.interface.ts` — separate `State` and `Actions`, both nested under the slice key, export the union type.
2. **Define initial state** in `src/infrastructure/constants/store/<name>.slice.ts` — plain data object, no functions.
3. **Create the slice** in `src/store/slices/<name>/<name>.store.ts` — use `StateCreator<import('../../store').Store, [], [], SliceType>`.
4. **Register in `src/store/store.ts`:**
   - Add the slice type to the `Store` intersection type.
   - Spread the creator inside the `immer((...args) => ({ ... }))` callback.
5. **If persisting fields:**
   - Add them to `partialize` (data only, never functions).
   - Add a deep-merge block in `merge`.
6. **Add `resetState` action** and call it from `invalidateStore()`.

## Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Flat state at store root (`set({ myField })`) | Breaks namespace convention, invisible to slice selectors | Nest under slice key: `set({ sliceName: { ...state.sliceName, myField } })` |
| Setter without spreading current slice | Destroys sibling fields and action functions | Always `...state.sliceName` first |
| Persisting without merge entry | Actions disappear after app restart | Add deep-merge block for the slice in `merge` |
| Persisting action functions | Serialization errors, bloated AsyncStorage | Only list data fields in `partialize` |
| Direct import of `Store` type in slice | Circular dependency | Use `import('../../store').Store` lazy type import |
| Forgetting `resetState` in `invalidateStore` | Stale state survives logout | Add the call to `invalidateStore()` |
