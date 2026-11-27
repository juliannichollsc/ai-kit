---
name: react-native-websocket-singleton-service
description: >
  Defines a production WebSocket architecture for React Native: singleton service with
  token-based auth, exponential-backoff reconnection, heartbeat keep-alive, network and
  app-state integration, event emitter pattern, and handler registry with message
  deduplication. Apply this skill when creating, modifying, or debugging any code under
  src/services/websocket/, or when working with real-time connections, reconnection logic,
  or WebSocket authentication in a React Native app.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# React Native WebSocket Singleton Service

## System Overview

The WebSocket system has four layers:

```
WebSocketService (singleton)     — connection lifecycle, reconnect, heartbeat, event emitter
    ↕
WebSocketContext (React provider) — bridges singleton state to React, auto-connects on token
    ↕
useWebSocketEventDispatcher      — routes incoming messages to handler registry, deduplicates
    ↕
handlers/ (registry)             — per-event-type business logic functions
```

Files:
- `src/services/websocket/WebSocketService.ts` — singleton class
- `src/services/websocket/WebSocketContext.tsx` — React context provider + `useWebSocket` hook
- `src/services/websocket/hooks/useWebSocketEventDispatcher.ts` — auto-dispatch hook
- `src/services/websocket/handlers/index.ts` — central handler registry
- `src/services/websocket/handlers/*.ts` — individual handler modules
- `src/services/websocket/types.ts` — all types and interfaces

## Singleton Pattern

`WebSocketService` is a strict singleton. The constructor is private; access is only through `getInstance()`:

```typescript
class WebSocketService {
  private static instance: WebSocketService | null = null;

  private constructor(config: WebSocketConfig) {
    this.config = { ...DEFAULT_CONFIG, ...config };
    this.setupNetworkListener();
    this.setupAppStateListener();
  }

  public static getInstance(config?: WebSocketConfig): WebSocketService {
    if (!WebSocketService.instance) {
      if (!config?.baseUrl) {
        throw new Error('WebSocketService: baseUrl es requerida en la primera inicialización');
      }
      WebSocketService.instance = new WebSocketService(config);
    }
    return WebSocketService.instance;
  }

  public static destroyInstance(): void {
    if (WebSocketService.instance) {
      WebSocketService.instance.disconnect();
      WebSocketService.instance.cleanup();
      WebSocketService.instance = null;
    }
  }
}
```

Rules:
- `baseUrl` is required on first call only. Subsequent calls return the existing instance and ignore the config argument.
- `destroyInstance()` exists for testing. It disconnects, cleans up all listeners (NetInfo, AppState, event emitters), and nulls the static reference.
- The constructor immediately sets up network and app-state listeners — they live for the entire singleton lifetime.

## Token-Based Connection

Authentication is JWT-based. The token is passed as a query parameter on the WebSocket URL:

```typescript
public connect(jwt: string): void {
  // Skip if already connected with same token
  if (this.isConnected && this.jwt === jwt) return;

  // If connected with a different token, close and reconnect
  if (this.socket && this.jwt && this.jwt !== jwt) {
    this.socket.close();
  }

  this.jwt = jwt;
  this.isManualDisconnect = false;
  this.shouldReconnect = true;
  this._reconnectAttempts = 0;
  this.establishConnection();
}

private establishConnection(): void {
  if (!this.jwt || !this._isOnline) return;
  this.setConnectionState('connecting');
  const url = `${this.config.baseUrl}?token=${this.jwt}`;
  this.socket = new WebSocket(url);
  this.setupSocketHandlers();
}
```

Key behaviors:
- **Same token** — no-op, avoids redundant connections.
- **Different token** — closes the old socket (logged as `token_change`), then connects with the new token.
- **No network** — skips the attempt entirely; reconnect happens when network returns.

### Automatic Connection via React Context

The `WebSocketProvider` subscribes to `accessToken` from the Zustand auth store. When the token appears (login), it calls `connect()`; when it disappears (logout), it calls `disconnect()`:

```typescript
// In WebSocketContext.tsx
const accessToken = useAppStore(state => state.auth.accessToken);

useEffect(() => {
  if (accessToken) {
    service.connect(accessToken);
  } else {
    service.disconnect();
  }
}, [accessToken]);
```

Components never need to call `connect()` manually for normal auth flows.

## Reconnection Strategy

Reconnection uses **exponential backoff with jitter**:

```
delay = min(baseDelay * 2^attempts, maxDelay) ± 20% jitter
```

Default config:
| Parameter | Value | Purpose |
|---|---|---|
| `reconnectBaseDelay` | 1,000 ms | Starting delay |
| `reconnectMaxDelay` | 30,000 ms | Cap to prevent excessive waits |
| `maxReconnectAttempts` | `Infinity` | Never give up (mobile apps should always try) |
| Jitter | ±20% | Prevents thundering herd when server restarts |

Delay progression: 1s → 2s → 4s → 8s → 16s → 30s → 30s → ...

### Reconnection Guards

The service tracks two boolean flags that gate reconnection:

- **`shouldReconnect`** — set `true` on `connect()`, `false` on `disconnect()`. Prevents reconnection after intentional disconnect.
- **`isManualDisconnect`** — set `true` on `disconnect()` or token change. Prevents the `onclose` handler from triggering reconnect for expected closures.

On `onclose`, reconnection only fires if `!isManualDisconnect && shouldReconnect`.

### Network-Aware Reconnection

When offline, reconnection attempts are **paused** (not queued). When network returns:

```typescript
// In NetInfo listener
if (!wasOnline && this._isOnline && this.shouldReconnect && this.jwt) {
  this._reconnectAttempts = 0;  // reset counter for immediate attempt
  this.establishConnection();
}

if (wasOnline && !this._isOnline) {
  this.clearReconnectTimeout();  // cancel any pending reconnect
}
```

This saves battery by not retrying when there is no connectivity.

### App State Integration

When the app returns to foreground from background:

```typescript
if (nextAppState === 'active') {
  if (this.shouldReconnect && this.jwt && !this.isConnected && this._isOnline) {
    this._reconnectAttempts = 0;  // immediate attempt
    this.establishConnection();
  }
}
```

Mobile OS may kill the socket while backgrounded. This ensures reconnection when the user returns.

## Heartbeat (Ping)

Mobile carrier NATs close idle TCP connections after ~60 seconds. The service sends a `ping` action every 40 seconds to keep the connection alive:

```typescript
private startPingInterval(): void {
  this.clearPingInterval();
  this.pingIntervalId = setInterval(() => {
    if (this.isConnected) {
      this.send({ action: 'ping' });
    }
  }, this.config.pingInterval);  // 40,000ms
}
```

- Started in `onopen`, cleared in `onclose` and `disconnect()`.
- Always cleared before starting (`clearPingInterval()` first) to prevent duplicate intervals.
- Uses the outgoing message format `{ action: 'ping' }`.

## Connection State Machine

Four states, emitted via `connection_state_change` event:

```
disconnected → connecting → connected
                    ↓              ↓
              reconnecting ←───────┘ (on close/error)
                    ↓
              connecting → connected (success)
                    ↓
              disconnected (max attempts or manual)
```

```typescript
type WebSocketConnectionState = 'disconnected' | 'connecting' | 'connected' | 'reconnecting';
```

## Event Emitter Design

The service uses a `Map<string, Set<callback>>` pattern. Listeners subscribe via `on()` which returns an unsubscribe function:

```typescript
public on<T>(eventOrAction: string, callback: WebSocketEventCallback<T>): () => void {
  if (!this.eventListeners.has(eventOrAction)) {
    this.eventListeners.set(eventOrAction, new Set());
  }
  const listeners = this.eventListeners.get(eventOrAction)!;
  listeners.add(callback);
  return () => {
    listeners.delete(callback);
    if (listeners.size === 0) this.eventListeners.delete(eventOrAction);
  };
}
```

### Built-in Events

| Event | Payload | When |
|---|---|---|
| `open` | `null` | Socket connected |
| `close` | `{ code, reason }` | Socket closed |
| `error` | `{ message, type }` | Socket error |
| `message` | `WebSocketMessage` | Any incoming message (raw) |
| `reconnecting` | `{ attempt, delay }` | Before each reconnect attempt |
| `reconnected` | `{ attempts }` | Successful reconnect |
| `connection_state_change` | `{ current, previous }` | State transition |
| `disconnection_logged` | `DisconnectionLog` | After logging a disconnection |

### Message Routing

Incoming messages are parsed as JSON and emitted on **multiple channels** to allow flexible subscription:

```typescript
this.socket.onmessage = event => {
  const message: WebSocketMessage = JSON.parse(event.data);
  this.emit('message', message);                                    // generic
  if (message.action) this.emit(message.action, message);           // by action
  if (message.eventType) this.emit(message.eventType, message);     // by eventType
  if (message.type) this.emit(message.type, message);               // by type (fallback)
};
```

A single incoming message can trigger up to four emits. Listeners can subscribe to the specific action name (e.g., `'create_payment_link'`) rather than filtering on `'message'`.

## Handler Registry

Business logic for specific event types is registered in `src/services/websocket/handlers/index.ts`:

```typescript
export const webSocketEventHandlerRegistry: WebSocketEventHandlerRegistry = {
  create_quote: handleCreateQuote,
  quote_ready_for_approval: handleQuoteReadyForApproval,
  rejected_quote: handleQuoteRejected,
  tracker: handleTracker,
  create_payment_link: handleCreatePaymentLink,
  referral: handleReferral,
};
```

### Adding a New Handler

1. Create a handler function in the appropriate file under `handlers/`:

```typescript
// handlers/myDomainHandlers.ts
import { WebSocketEventHandler } from './types';

export const handleMyEvent: WebSocketEventHandler<MyPayload> = async (message) => {
  // Business logic — update store, trigger navigation, etc.
};
```

2. Register it in `handlers/index.ts`:

```typescript
import { handleMyEvent } from './myDomainHandlers';

export const webSocketEventHandlerRegistry: WebSocketEventHandlerRegistry = {
  // ... existing handlers
  my_event_type: handleMyEvent,
};
```

3. If the payload has a distinct shape, define a typed interface in `handlers/types.ts`.

The `useWebSocketEventDispatcher` hook automatically subscribes to all registered event types and routes incoming messages to the matching handler.

### Message Deduplication

The dispatcher deduplicates messages within a configurable time window (default: 2 seconds). It hashes `eventType + JSON.stringify(data)` and drops messages with identical hashes within the window. Configure via `WebSocketDispatcherConfig`:
- `enableDeduplication` — boolean (default `true`)
- `deduplicationWindowMs` — milliseconds (default `2000`)

## Disconnection Logging

The service maintains an in-memory ring buffer (max 50 entries) of structured disconnection logs:

```typescript
interface DisconnectionLog {
  id: string;
  timestamp: string;
  reason: DisconnectionReason;        // 'manual' | 'network_lost' | 'server_error' | ...
  severity: DisconnectionSeverity;    // 'info' | 'warning' | 'error' | 'critical'
  context: DisconnectionContext;      // closeCode, connectionDuration, wasOnline, etc.
  message: string;
  willReconnect: boolean;
}
```

Close codes mapped to semantic reasons:
| Close Code | Reason | Severity |
|---|---|---|
| 1000 | `server_close` | info |
| 1001 | `server_error` | warning |
| 1006 | `connection_timeout` or `network_lost` | warning/error |
| 1008 | `authentication_failed` | error |
| 1011 | `server_error` | error |

## Provider Hierarchy

`WebSocketProvider` must wrap the app inside `QueryClientProvider`. In `App.tsx`:

```
KeyboardProvider
  └─ QueryClientProvider
       └─ WebSocketProvider          ← here
            └─ NavigationContainer
                 └─ ...rest of app
```

## Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Calling `WebSocketService.getInstance()` without `baseUrl` before the provider mounts | Throws at runtime | Always let `WebSocketProvider` do the first initialization |
| Forgetting to return the unsubscribe function from `service.on()` in a `useEffect` | Memory leak, stale handlers fire | Always `return unsubscribe` in cleanup |
| Adding a handler function but not registering it in `webSocketEventHandlerRegistry` | Handler never executes | Add the entry to `handlers/index.ts` |
| Sending messages before checking `isConnected` | `send()` returns `false` silently | Check `isConnected` or handle the `false` return |
| Modifying `pingInterval` to > 55s | Carrier NAT drops the connection | Keep it under 55s (default 40s is optimal) |
