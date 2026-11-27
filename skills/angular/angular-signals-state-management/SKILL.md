---
name: angular-signals-state-management
description: >
  Angular Signals-based state management: service-level signal stores, computed values,
  partial state updates, automatic sessionStorage persistence, rehydration on init,
  and the read-only computed exposure pattern. Use when building or modifying
  application state services, adding new state slices, implementing filters/tabs/pagination
  state, connecting state to UI reactively, or persisting state across navigation.
  Apply instead of NgRx when the app uses service-based state with Angular Signals.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Angular Signals State Management

## Core Pattern: Signal Store Service

A state service owns a private `signal` and exposes a `computed` for read-only access.
Components and other services only read through the computed; mutations go through explicit methods:

```typescript
@Injectable({ providedIn: 'root' })
export class AppStateService {
  private readonly STORAGE_KEY = 'app_state';

  private readonly stateSignal = signal<AppState>(this.readFromStorage());
  readonly state$ = computed(() => this.stateSignal());

  // Partial update + persist
  setState(patch: Partial<AppState>): void {
    this.stateSignal.update(current => ({ ...current, ...patch }));
    this.persist();
  }

  // Typed accessor for a single slice
  getActiveTab(): string {
    return this.stateSignal().activeTab;
  }

  clearState(): void {
    this.stateSignal.set(DEFAULT_STATE);
    sessionStorage.removeItem(this.STORAGE_KEY);
  }

  private persist(): void {
    sessionStorage.setItem(this.STORAGE_KEY, JSON.stringify(this.stateSignal()));
  }

  private readFromStorage(): AppState {
    try {
      const raw = sessionStorage.getItem(this.STORAGE_KEY);
      return raw ? { ...DEFAULT_STATE, ...JSON.parse(raw) } : DEFAULT_STATE;
    } catch {
      return DEFAULT_STATE;
    }
  }
}
```

Why this pattern works:
- The private `signal` is the single source of truth — no external mutation.
- `computed()` memoizes the value and only propagates when the signal actually changes.
- Persistence happens synchronously in the same call as the state mutation.
- `readFromStorage()` is called once in the field initializer, not in `ngOnInit`, so it's available before the first render.

---

## State Shape and Default Values

Always define a typed interface and a concrete default:

```typescript
interface FilterState {
  search: string | null;
  status: string | null;
  dateFrom: Date | null;
  dateTo: Date | null;
  page: number;
}

interface AppState {
  activeTab: 'tab-a' | 'tab-b';
  filters: FilterState;
  primeFilters: FilterState;
}

const DEFAULT_FILTER: FilterState = {
  search: null,
  status: null,
  dateFrom: null,
  dateTo: null,
  page: 1,
};

const DEFAULT_STATE: AppState = {
  activeTab: 'tab-a',
  filters: { ...DEFAULT_FILTER },
  primeFilters: { ...DEFAULT_FILTER },
};
```

Use `null` (not `undefined`) for missing optional values — JSON serialization drops `undefined`, which causes silent rehydration mismatches.

---

## Rehydration: Normalizing Stored State

Stored state may contain stale or malformed values. Normalize on read:

```typescript
private readFromStorage(): AppState {
  try {
    const raw = sessionStorage.getItem(this.STORAGE_KEY);
    if (!raw) return { ...DEFAULT_STATE };

    const parsed = JSON.parse(raw) as Partial<AppState>;

    return {
      ...DEFAULT_STATE,
      ...parsed,
      filters: {
        ...DEFAULT_FILTER,
        ...(parsed.filters ?? {}),
        // Dates are serialized as strings — parse them back
        dateFrom: parsed.filters?.dateFrom ? new Date(parsed.filters.dateFrom) : null,
        dateTo:   parsed.filters?.dateTo   ? new Date(parsed.filters.dateTo)   : null,
      },
    };
  } catch {
    return { ...DEFAULT_STATE };
  }
}
```

Always spread `DEFAULT_STATE` first — this ensures any new state keys added after the user's session started still get their default values.

---

## Computed Values for Derived State

Use `computed()` for anything derivable from the signal — it recalculates only when the underlying signal changes:

```typescript
@Injectable({ providedIn: 'root' })
export class ProfileStateService {
  private readonly baseProfile   = signal<UserProfile | null>(null);
  private readonly selectedSalesperson = signal<SelectedSalesperson | null>(null);

  // Merges base profile + salesperson delegation
  readonly effectiveProfile$ = computed<EffectiveProfile | null>(() => {
    const profile = this.baseProfile();
    const salesperson  = this.selectedSalesperson();
    if (!profile) return null;

    return salesperson
      ? { ...profile, userId: salesperson.id, name: salesperson.name, avatarUrl: salesperson.avatarUrl }
      : profile;
  });

  // Convenience boolean
  readonly isDelegating$ = computed(() => this.selectedSalesperson() !== null);
}
```

---

## Consuming Signals in Templates

Angular 18+ templates can consume signals directly — no `async` pipe needed:

```html
<!-- Reads the signal synchronously, updates on change -->
<div *ngIf="stateService.state$().activeTab === 'tab-a'">...</div>

<!-- Or with control flow syntax -->
@if (profileService.effectiveProfile$(); as profile) {
  <app-avatar [src]="profile.avatarUrl" />
}
```

In component classes, call `computed()` values as functions — they are getters, not Observables:

```typescript
export class MyComponent {
  protected stateService = inject(AppStateService);

  // Synchronous read — always current
  get currentTab() { return this.stateService.state$().activeTab; }
}
```

---

## Combining Signals with RxJS

When you need to integrate with existing Observable-based APIs, use `toObservable` or `toSignal`:

```typescript
import { toObservable, toSignal } from '@angular/core/rxjs-interop';

// Signal → Observable (for debounce, switchMap, etc.)
readonly searchChanges$ = toObservable(this.searchSignal).pipe(
  debounceTime(300),
  distinctUntilChanged(),
);

// Observable → Signal (for template consumption)
readonly users = toSignal(this.userService.getAll(), { initialValue: [] });
```

---

## Cache Services: TTL-Aware Lookup Pattern

For server-side lookup data (roles, statuses, categories), wrap the fetch in a service that checks sessionStorage first:

```typescript
@Injectable({ providedIn: 'root' })
export class LookupCacheService {
  private readonly PREFIX = 'lookup_';
  private readonly TTL_MS = environment.CACHE_DURATION; // e.g. 300_000

  getLookup<T>(key: string, fetch: () => Observable<T>): Observable<T> {
    const stored = this.readCached<T>(key);
    if (stored) return of(stored);

    return fetch().pipe(
      tap(data => this.writeCached(key, data)),
    );
  }

  clearCache(): void {
    Object.keys(sessionStorage)
      .filter(k => k.startsWith(this.PREFIX))
      .forEach(k => sessionStorage.removeItem(k));
  }

  private readCached<T>(key: string): T | null {
    try {
      const raw = sessionStorage.getItem(this.PREFIX + key);
      if (!raw) return null;
      const { data, expiresAt } = JSON.parse(raw);
      return Date.now() < expiresAt ? data : null;
    } catch { return null; }
  }

  private writeCached<T>(key: string, data: T): void {
    const entry = { data, expiresAt: Date.now() + this.TTL_MS };
    sessionStorage.setItem(this.PREFIX + key, JSON.stringify(entry));
  }
}
```

---

## Logout: Clearing All State

On logout, clear every signal back to its default and remove all storage:

```typescript
logout(): void {
  // Reset signals first so UI reflects logged-out state immediately
  this.appState.clearState();
  this.profileState.clearProfile();
  this.lookupCache.clearCache();

  // Then clear storage
  sessionStorage.clear();
  localStorage.clear();
}
```

Reset signals synchronously before async operations — the UI should update instantly.

---

## Checklist: Adding a New State Slice

1. Define a typed interface for the new slice and add it to the state interface
2. Add a default value in `DEFAULT_STATE`
3. Update `readFromStorage()` to normalize the new fields after deserialization
4. Add `setState` or dedicated setter methods for mutation
5. Clear the slice in `clearState()` and the logout sequence
