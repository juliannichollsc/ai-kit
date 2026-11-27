---
name: react-native-network-aware-ux
description: >
  Covers network connectivity monitoring patterns: the useNetworkMonitor hook,
  the NetworkNotification component at App level, and the NetInfo integration in
  the Axios request interceptor. Use this skill when implementing offline UX,
  handling network errors, showing connection status banners, or when API calls
  need to fail fast without internet. Apply it when touching useNetworkMonitor,
  NetworkNotification, or the checkConnectivity option in createRequestInterceptor.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# react-native-network-aware-ux

## Source Files

- `src/hooks/useNetworkMonitor.ts` — reactive connectivity hook
- `src/components/shared/NetworkNotification.tsx` — global status banner
- `src/services/api.ts` — Axios instance setup with `checkConnectivity`
- `src/services/tokenManager.ts` — `createRequestInterceptor` implementation

## Dependency

`@react-native-community/netinfo` is the single source of truth for connectivity state. It provides:
- `isConnected` — whether the device has a network interface active
- `isInternetReachable` — whether actual internet (outside the local network) is reachable
- `type` — connection type string (`'wifi'`, `'cellular'`, `'none'`, etc.)

## Critical: isConnected vs isInternetReachable

This distinction matters especially on Android.

| State | Meaning |
|---|---|
| `isConnected = true, isInternetReachable = true` | Fully online |
| `isConnected = true, isInternetReachable = false` | Connected to WiFi/LAN but no internet (captive portal, router with no WAN) |
| `isConnected = true, isInternetReachable = null` | Unknown — NetInfo hasn't determined reachability yet |
| `isConnected = false` | No network at all |

**The project rule**: treat `isInternetReachable === null` as connected (unknown → optimistic). This avoids blocking requests during app startup or brief detection gaps. The formula used everywhere:

```ts
const hasInternet =
  isConnected && (isInternetReachable === null || isInternetReachable === true);
```

Never check `isConnected` alone — an Android device on a WiFi network with no WAN access will show `isConnected = true`.

## useNetworkMonitor Hook

`src/hooks/useNetworkMonitor.ts`

### Signature

```ts
function useNetworkMonitor(config?: {
  onConnected?: () => void;
  onDisconnected?: () => void;
  debounceMs?: number;          // default: 2000
  notificationThrottleMs?: number; // default: 60000
}): {
  isConnected: boolean;
  isInternetReachable: boolean | null;
  connectionType: string | null;
  shouldShowNotification: boolean;
  checkConnection: () => Promise<boolean>;
}
```

### Behavior

- Subscribes to `NetInfo.addEventListener` — reactive, updates on every connectivity change.
- **Debounces** state updates by `debounceMs` (default 2 s) to filter rapid oscillations (e.g. switching between WiFi and cellular).
- **Throttles notifications** by `notificationThrottleMs` (default 60 s): even if connectivity flaps, `shouldShowNotification` only becomes `true` once per throttle window. Prevents banner spam.
- Only fires `onConnected`/`onDisconnected` callbacks and sets `shouldShowNotification = true` when the connection state **transitions** (was online → goes offline, or vice versa). The very first NetInfo event is ignored (no prior state = no transition).
- `checkConnection()` is an imperative escape hatch that calls `NetInfo.fetch()` for a one-shot read. Returns `true` if `hasInternet`.

### Returned `isConnected`

The hook's `isConnected` already applies the `hasInternet` formula — it is `false` if `isInternetReachable` is definitively `false`, even when the raw `isConnected` flag is `true`.

### Usage

```ts
const { isConnected, shouldShowNotification } = useNetworkMonitor({
  onDisconnected: () => console.log('Lost internet'),
  onConnected:    () => console.log('Internet restored'),
});
```

## NetworkNotification Component

`src/components/shared/NetworkNotification.tsx`

Placed at the App root, outside navigation. Receives the hook's output and renders a floating banner.

### Props

```ts
interface NetworkNotificationProps {
  isConnected: boolean;
  shouldShow: boolean;
  onHide?: () => void;
}
```

### Behavior

- Uses `Animated.spring` to slide the banner in from `translateY: -100` to `translateY: 50` (iOS) or `10` (Android).
- **Auto-hides** after 3 s when `isConnected = true` (reconnected), or after 5 s when `isConnected = false` (disconnected). Uses `Animated.timing` to slide back out, then calls `onHide`.
- `position: 'absolute', zIndex: 9999, elevation: 10` — renders above all navigation and modal layers.
- Visual: green (#10B981) for reconnection; red (#EF4444) for disconnection. Icon + text label.

### Integration Pattern in App.tsx

```tsx
const { isConnected, shouldShowNotification } = useNetworkMonitor();
const [showNetworkBanner, setShowNetworkBanner] = useState(false);

useEffect(() => {
  if (shouldShowNotification) setShowNetworkBanner(true);
}, [shouldShowNotification]);

return (
  <>
    {/* ... rest of app ... */}
    <NetworkNotification
      isConnected={isConnected}
      shouldShow={showNetworkBanner}
      onHide={() => setShowNetworkBanner(false)}
    />
  </>
);
```

## Axios Integration: checkConnectivity

`src/services/api.ts` creates two Axios instances:

```ts
setupInterceptors(api,        { checkConnectivity: true }); // BFF endpoint
setupInterceptors(apiProfile);                              // Profile endpoint (no check)
```

### How createRequestInterceptor Handles This

When `checkConnectivity: true` is set, every outgoing request through that Axios instance runs a `NetInfo.fetch()` check **before** the request leaves the device:

```ts
if (options?.checkConnectivity) {
  const netState = await NetInfo.fetch();
  const hasInternet =
    netState.isConnected &&
    (netState.isInternetReachable === null || netState.isInternetReachable === true);

  if (!hasInternet) {
    const error = new Error('No hay conexión a Internet') as Error & {
      code: string;
      isNetworkError: boolean;
    };
    error.code = 'NETWORK_ERROR';
    error.isNetworkError = true;
    return Promise.reject(error);
  }
}
```

The request is rejected immediately — no TCP connection attempt, no timeout wait. This provides instant feedback.

### Detecting Network Errors in Components

```ts
try {
  await api.get('/some/endpoint');
} catch (error) {
  if ((error as any).isNetworkError) {
    // Show offline message immediately
  } else if ((error as any).code === 'NETWORK_ERROR') {
    // Same check, alternate form
  } else {
    // Server or other error
  }
}
```

With React Query, check `error.isNetworkError` inside `onError` or `useEffect` on the query's error state.

## When to Use checkConnectivity: true vs Not

Use `checkConnectivity: true` on an Axios instance when:
- The endpoint has user-visible offline UX (e.g. a form submission where "no internet" needs a different message than "server error")
- The request initiates a critical action (payment, booking, contract signing) where a silent timeout is a bad experience
- The endpoint's error handling distinguishes network errors from server errors

Do **not** use it (or use the default `apiProfile` pattern) when:
- Background polling or non-critical data refresh
- The error handler treats all failures the same way
- You want to let the server error surface naturally (e.g. for debugging server responses)

## WebSocket Interaction

The WebSocket service (`src/services/websocket/`) uses NetInfo to pause reconnection attempts when offline, avoiding battery drain from repeated failed socket connections. This is handled internally in the WebSocket provider — no additional integration needed when using `useNetworkMonitor`.

## Summary of Integration Points

| File | Role |
|---|---|
| `src/hooks/useNetworkMonitor.ts` | Reactive hook with debounce + throttle |
| `src/components/shared/NetworkNotification.tsx` | Visual banner driven by the hook |
| `src/services/api.ts` | Wires `checkConnectivity: true` to the BFF instance |
| `src/services/tokenManager.ts` → `createRequestInterceptor` | Executes the pre-request NetInfo check |
