---
name: websocket-global-event-orchestration
description: >
  Defines how incoming WebSocket messages are listened to globally, dispatched through
  a handler registry, deduplicated, and converted into app-wide side effects (store
  updates, navigation, notifications, in-app browser). Apply this skill when adding new
  WebSocket event handlers, creating global handler components, or modifying the dispatch
  pipeline under src/services/websocket/ and src/components/shared/. Also use it when
  deciding whether a new event needs a registry handler, a global component, or both.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# WebSocket Global Event Orchestration

## Two Dispatch Paths

The system processes WebSocket messages through two independent paths that run in parallel.

```
Incoming WebSocket message
         │
         ├─── Path 1: Handler Registry (automatic, in provider)
         │    useWebSocketEventDispatcher → webSocketEventHandlerRegistry
         │    Side effects: store updates (imperative, no React hooks)
         │
         └─── Path 2: Global Handler Components (React, in App.tsx)
              OrderCreatedHandler / PaymentLinkHandler / PendingNavigationHandler
              Side effects: navigation, notifications, browser, anything needing hooks
```

### Path 1: Handler Registry

Stateless functions registered in `src/services/websocket/handlers/index.ts`. Dispatched automatically by `useWebSocketEventDispatcher` inside `WebSocketProvider`. These run **outside React component lifecycle** — they access the Zustand store imperatively via `useAppStore.getState()` and cannot use hooks, navigation, or component-scoped refs.

**Good for:** Store mutations, flag resets, data transformations.

### Path 2: Global Handler Components

Renderless React components (`return null`) mounted in `App.tsx` that subscribe to WebSocket events via `useWebSocketSubscription`. These run **inside React** — they have access to hooks, navigation, refs, and can trigger UI side effects.

**Good for:** Navigation, notifications (header banners), opening in-app browser, anything requiring React context or debouncing with refs.

### Why Two Paths Exist

Some events need both. For example, `create_payment_link`:
1. **Registry handler** (`paymentHandlers.ts`) — immediately clears `membership.awaitResponseTracker` in the store.
2. **Global component** (`PaymentLinkHandler.tsx`) — opens the payment URL in an in-app browser and shows error notifications if it fails.

The registry fires first (synchronous dispatch in the provider), then the component subscription fires (React effect cycle).

---

## Path 1: Handler Registry in Detail

### Registry Structure

```typescript
// src/services/websocket/handlers/index.ts
export const webSocketEventHandlerRegistry: WebSocketEventHandlerRegistry = {
  create_quote: handleCreateQuote,
  quote_ready_for_approval: handleQuoteReadyForApproval,
  rejected_quote: handleQuoteRejected,
  tracker: handleTracker,
  create_payment_link: handleCreatePaymentLink,
  referral: handleReferral,
};
```

### Handler Pattern

Handlers are plain functions — no hooks:

```typescript
// handlers/trackerHandlers.ts
export const handleTracker: GenericWebSocketEventHandler = (message: WebSocketMessage<unknown>) => {
  const { service } = useAppStore.getState();
  const data = message.data as TrackerEventPayload | undefined;

  if (data?.step !== undefined) service.updateCurrentStep(data.step);
  if (data?.courierLocation) service.updateCourierLocation(data.courierLocation);
  if (data?.estimatedArrival) service.setEstimatedArrival(data.estimatedArrival);
  if (data?.status) service.updateServiceStatus(data.status);
  service.setLastUpdated(new Date().toISOString());
};
```

---

## Path 2: Global Handler Components in Detail

### Mounting Point

All global handlers are mounted in `App.tsx`, **outside the navigation tree** but inside `WebSocketProvider` and `NavigationProvider`:

```tsx
<WebSocketProvider>
  <NavigationContainer>
    <NavigationProvider>
      <OrderCreatedHandler />
      <PaymentLinkHandler />
      <PendingNavigationHandler />
      <PermissionsProvider>
        <SessionStepperProvider>
          <LoginNavigation />
        </SessionStepperProvider>
      </PermissionsProvider>
    </NavigationProvider>
  </NavigationContainer>
</WebSocketProvider>
```

### useWebSocketSubscription Hook

```typescript
export function useWebSocketSubscription<T>(
  action: string,
  callback: WebSocketEventCallback<WebSocketMessage<T>>,
  deps: React.DependencyList = [],
  options: { enabled?: boolean } = {},
): void {
  const { subscribe, isConnected } = useWebSocket();
  const callbackRef = useRef(callback);
  callbackRef.current = callback;

  useEffect(() => {
    if (!isConnected || !enabled) return;
    const unsubscribe = subscribe<T>(action, message => {
      callbackRef.current(message);
    });
    return unsubscribe;
  }, [action, subscribe, isConnected, enabled, ...deps]);
}
```

Key behaviors:
- **Only subscribes when connected** — no subscriptions while disconnected/reconnecting.
- **Ref-stable callback** — avoids churn when the callback closure changes. Always points to the latest version.
- **`enabled` option** — allows conditional subscriptions.

### OrderCreatedHandler

Listens to `'create_order'`. Uses `useRef<boolean>` guard (`hasNavigatedToIntroRef`) to prevent duplicate navigation:

```
create_order (status: success) → show success header banner → navigate to 'Intro' after 2s
create_order (status: error)   → show error header banner for 4s
```

### PaymentLinkHandler

Subscribes to the generic `'message'` event and filters for `eventType === 'create_payment_link'`:

```
create_payment_link (success, url)  → InAppBrowser.open(url)
create_payment_link (success, no url) → show error header banner
create_payment_link (error)         → show error header banner
```

### PendingNavigationHandler

Does **not** subscribe to WebSocket directly. Watches `global.pendingNavigationToServices` store flag — the **store-as-signal** pattern used when the WebSocket context sits above `NavigationContainer` and cannot navigate directly:

```
WebSocketContext onopen (reconnection)
  → checkReferrerCustomerId()
  → store.global.setPendingNavigationToServices(true)
      → PendingNavigationHandler sees flag
      → navigates to 'Services' (only if on 'Referred' screen)
      → clears flag
```

---

## Adding a New WebSocket Event — Decision Tree

### 1. Only store updates needed?

Registry handler only:

```typescript
// handlers/myHandlers.ts
export const handleMyEvent: GenericWebSocketEventHandler = (message) => {
  const { mySlice } = useAppStore.getState();
  mySlice.doSomething(message.data);
};
```

Register in `handlers/index.ts`: `my_event: handleMyEvent`. Done.

### 2. Navigation, notifications, or browser needed?

Create a global handler component:

```typescript
const MyEventHandler: React.FC = () => {
  const setHeaderNotify = useAppStore(state => state.global.setHeaderNotify);
  const { navigateTo } = useAppNavigation();

  useWebSocketSubscription<MyPayload>(
    'my_event',
    async (message) => {
      setHeaderNotify({ visible: true, status: 'success', title: '...', message: '...' });
      navigateTo('TargetScreen');
    },
    [setHeaderNotify, navigateTo],
  );

  return null;
};
```

Mount in `App.tsx` alongside the other handlers.

### 3. Both store updates AND React side effects?

Use both paths. Registry fires first (store update), component fires next (UI side effect).

### 4. Side effect needed from context without navigation access?

Use the **store-as-signal** pattern:
1. Set a flag in the store from wherever you are.
2. Create a global component that watches the flag and acts on it.
3. Clear the flag after acting.

---

## Side Effect Categories

| Side Effect | Where | How |
|---|---|---|
| Store mutation | Registry handlers | `useAppStore.getState().slice.action()` |
| Header notification | Global components | `setHeaderNotify({ visible, status, title, message })` |
| Navigation | Global components | `useAppNavigation().navigateTo('ScreenName')` |
| In-app browser | PaymentLinkHandler | `InAppBrowser.open(url, config)` |
| Pending navigation flag | Context → component | Store flag bridge |

---

## Deduplication Layers

| Layer | Scope | Mechanism | Window |
|---|---|---|---|
| Dispatcher | All registry handlers | Hash of `eventType + JSON(data)` | 2s (configurable) |
| Component refs | Per-component | `useRef<boolean>` guards | Component lifetime |

For high-frequency or reconnection-sensitive events, add a ref guard in the component handler.

---

## Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Using React hooks inside a registry handler | Runtime crash | Use `getState()` for store; create a global component for hook-dependent side effects |
| Mounting a global handler inside the navigation tree | Subscriptions lost on navigation | Mount in `App.tsx`, outside the navigation stack |
| Forgetting `enabled` option on conditional subscriptions | Subscription active when feature is off | Pass `{ enabled: shouldListen }` as the fourth argument |
| No ref guard on delayed navigation | Multiple timeouts queue on repeated events | Add `useRef<boolean>` guard, check before scheduling |
| Not clearing the store-as-signal flag | Handler fires on every re-render | Clear the flag as the first action in the effect that consumes it |
