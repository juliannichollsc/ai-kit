---
name: angular-session-persistence-hydration
description: >
  Angular session storage patterns: sessionStorage vs localStorage trade-offs, service
  constructor rehydration, normalized deserialization (date parsing, null coalescing,
  schema version guards), TTL-aware cache services, salesperson/tenant delegation stored in
  session, and atomic multi-store cleanup on logout. Use when designing how the app
  persists data across navigation, rehydrates state on page refresh, caches API lookups,
  or clears state on logout. Apply when working on any service that reads/writes
  sessionStorage or localStorage.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Angular Session Persistence & Hydration

## Storage Strategy

| Storage | Lifetime | Use case |
|---|---|---|
| `sessionStorage` | Tab lifetime | Auth tokens, user state, filter state, API caches |
| `localStorage` | Browser lifetime | User preferences that survive logout (theme, language) |
| In-memory signal | Component lifetime | Ephemeral UI state (loading flags, modal open state) |

**Default to `sessionStorage`** for any sensitive or user-specific data. It is cleared automatically when the tab closes — no manual TTL needed for security. Use `localStorage` only for non-sensitive preferences you explicitly want to survive across sessions.

---

## Rehydration in Service Constructors

Read from storage during field initialization, not in `ngOnInit`. This ensures state is available before the first render, including during route guard execution:

```typescript
@Injectable({ providedIn: 'root' })
export class AppStateService {
  private readonly STORAGE_KEY = 'app_state';

  // Reads storage synchronously during DI initialization
  private readonly stateSignal = signal<AppState>(this.readFromStorage());

  private readFromStorage(): AppState {
    try {
      const raw = sessionStorage.getItem(this.STORAGE_KEY);
      if (!raw) return { ...DEFAULT_STATE };
      return this.normalize(JSON.parse(raw));
    } catch {
      // Corrupted storage — start fresh
      return { ...DEFAULT_STATE };
    }
  }
}
```

Why field initialization (not `ngOnInit`): services are singletons instantiated at DI resolution time. Route guards run before any component lifecycle, so if the guard injects this service, `ngOnInit` on a component would be too late.

---

## Normalization: Surviving Schema Evolution

Stored JSON is frozen in time. When the app evolves, stored state from an older schema must merge cleanly with current defaults:

```typescript
private normalize(raw: Record<string, unknown>): AppState {
  return {
    // Spread defaults first — new fields get their default values
    ...DEFAULT_STATE,
    // Then overlay stored values
    ...(raw as Partial<AppState>),
    // Normalize nested objects separately
    filters: {
      ...DEFAULT_FILTER,
      ...(raw.filters as Partial<FilterState> ?? {}),
      // Dates: JSON serializes as ISO strings, must parse back
      dateFrom: raw.filters?.['dateFrom'] ? new Date(raw.filters['dateFrom'] as string) : null,
      dateTo:   raw.filters?.['dateTo']   ? new Date(raw.filters['dateTo'] as string) : null,
    },
    // Enum validation: reject unknown values
    activeTab: VALID_TABS.includes(raw.activeTab as string)
      ? (raw.activeTab as AppState['activeTab'])
      : DEFAULT_STATE.activeTab,
  };
}
```

Rules for normalization:
- Always spread `DEFAULT_STATE` before stored values so new keys get defaults.
- Re-construct `Date` objects from ISO strings.
- Validate enum fields against known values before trusting them.
- Never trust that a nested object has all its required fields — spread its defaults first.

---

## Persistence: Writing on Every Mutation

Write to storage synchronously in the same call that mutates the signal:

```typescript
setState(patch: Partial<AppState>): void {
  this.stateSignal.update(current => ({ ...current, ...patch }));
  this.persist(); // synchronous — no async gap where state is lost
}

private persist(): void {
  try {
    sessionStorage.setItem(this.STORAGE_KEY, JSON.stringify(this.stateSignal()));
  } catch (e) {
    // QuotaExceededError — storage full; continue in-memory
    console.warn('sessionStorage write failed:', e);
  }
}
```

Catch `QuotaExceededError` — mobile browsers and private-mode tabs have limited storage. Failing silently is acceptable here because the in-memory signal still works.

---

## Salesperson/Tenant Delegation Pattern

When an admin can act on behalf of another user, store the delegated identity separately from the base profile:

```typescript
interface SelectedSalesperson {
  id: number;
  name: string;
  email: string;
  avatarUrl?: string;
}

@Injectable({ providedIn: 'root' })
export class ProfileStateService {
  private readonly PROFILE_KEY  = 'app_user_profile';
  private readonly SALESPERSON_KEY   = 'app_selected_salesperson';

  private readonly baseProfile    = signal<UserProfile | null>(this.readProfile());
  private readonly selectedSalesperson = signal<SelectedSalesperson | null>(this.readSalesperson());

  // What the rest of the app consumes
  readonly effectiveProfile$ = computed<EffectiveProfile | null>(() => {
    const base   = this.baseProfile();
    const salesperson = this.selectedSalesperson();
    if (!base) return null;
    return salesperson ? { ...base, ...toProfileShape(salesperson) } : base;
  });

  setSelectedSalesperson(salesperson: SelectedSalesperson): void {
    this.selectedSalesperson.set(salesperson);
    sessionStorage.setItem(this.SALESPERSON_KEY, JSON.stringify(salesperson));
  }

  clearSelectedSalesperson(): void {
    this.selectedSalesperson.set(null);
    sessionStorage.removeItem(this.SALESPERSON_KEY);
  }

  private readSalesperson(): SelectedSalesperson | null {
    try {
      const raw = sessionStorage.getItem(this.SALESPERSON_KEY);
      return raw ? JSON.parse(raw) : null;
    } catch { return null; }
  }
}
```

The HTTP interceptor reads `selectedSalesperson` from session to inject a `x-salesperson-email` header, so the backend knows which salesperson's data to serve.

---

## TTL Cache Service

For API data that changes infrequently (lookup lists, config values), cache per session with an expiry:

```typescript
interface CacheEntry<T> {
  data: T;
  expiresAt: number; // Date.now() + TTL
}

@Injectable({ providedIn: 'root' })
export class LookupCacheService {
  private readonly PREFIX  = 'lookup_';
  private readonly TTL_MS  = environment.CACHE_DURATION; // e.g. 300_000 (5 min)

  get<T>(key: string, fallback: () => Observable<T>): Observable<T> {
    const cached = this.read<T>(key);
    if (cached !== null) return of(cached);

    return fallback().pipe(
      tap(data => this.write(key, data)),
    );
  }

  invalidate(key: string): void {
    sessionStorage.removeItem(this.PREFIX + key);
  }

  clearAll(): void {
    Object.keys(sessionStorage)
      .filter(k => k.startsWith(this.PREFIX))
      .forEach(k => sessionStorage.removeItem(k));
  }

  private read<T>(key: string): T | null {
    try {
      const raw = sessionStorage.getItem(this.PREFIX + key);
      if (!raw) return null;
      const entry: CacheEntry<T> = JSON.parse(raw);
      return Date.now() < entry.expiresAt ? entry.data : null;
    } catch { return null; }
  }

  private write<T>(key: string, data: T): void {
    const entry: CacheEntry<T> = { data, expiresAt: Date.now() + this.TTL_MS };
    try {
      sessionStorage.setItem(this.PREFIX + key, JSON.stringify(entry));
    } catch { /* quota exceeded — serve from memory this session */ }
  }
}
```

Usage:

```typescript
getRoles(): Observable<Role[]> {
  return this.cache.get('roles', () =>
    this.http.get<Role[]>('/api/roles')
  );
}
```

---

## Atomic Logout: Clearing All Stores

On logout, clear every storage layer in the right order:

```typescript
async logout(): Promise<void> {
  // 1. Reset signals synchronously — UI updates immediately
  this.authSignal.set(null);
  this.appState.clearState();
  this.profileState.clearProfile();

  // 2. Clear caches
  this.lookupCache.clearAll();
  this.eventCache.clearAll();

  // 3. Wipe storage — sessionStorage first (tokens), then localStorage (preferences)
  sessionStorage.clear();
  localStorage.clear();

  // 4. Provider-side logout (parallel, non-blocking)
  await Promise.allSettled([
    this.externalProviderLogout(),
    this.http.post('/auth/logout', {}).toPromise().catch(() => {}),
  ]);

  this.router.navigate(['/auth']);
}
```

Order matters:
- Reset signals before storage so the UI doesn't read stale signal state after `sessionStorage.clear()`.
- Use `Promise.allSettled` for provider cleanup — one failure must not block the user from reaching the login screen.

---

## Environment-Based Cache Duration

Expose cache TTL in the environment config so dev and prod can differ:

```typescript
// environment.development.ts
export const environment = {
  CACHE_DURATION: 2 * 60 * 1000, // 2 minutes — fast feedback in dev
};

// environment.ts (production)
export const environment = {
  CACHE_DURATION: 5 * 60 * 1000, // 5 minutes — less chatter in prod
};
```

---

## Checklist: Adding a New Persisted State Key

1. Choose the storage: `sessionStorage` (session-scoped) or `localStorage` (cross-session preference)
2. Define the storage key as a `private readonly` constant in the service
3. Add reading logic with try/catch and a `DEFAULT_VALUE` fallback
4. Add normalization for any non-primitive types (dates, enums, nested objects)
5. Write to storage on every mutation
6. Add the key to the logout cleanup sequence (`clearState()` + explicit `removeItem` if using `localStorage`)
7. If the key is used by the HTTP interceptor (auth, salesperson headers), ensure it is readable by key string — signals are not accessible outside Angular DI
