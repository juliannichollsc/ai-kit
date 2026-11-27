---
name: angular-standalone-lazy-loading
description: >
  Angular 18+ standalone application architecture: bootstrapApplication, ApplicationConfig,
  lazy-loaded standalone components via loadComponent, nested child routes with layout
  containers, route guards, route data passing, and path alias configuration.
  Use whenever setting up routing, adding feature routes, configuring app bootstrap,
  wiring guards to routes, passing context via route data, or structuring a standalone
  Angular app without NgModule. Apply when working on app.routes.ts, app.config.ts,
  main.ts, or any feature route file.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Angular Standalone App Architecture & Lazy Loading

## Bootstrap Strategy

Angular 18+ applications bootstrap with `bootstrapApplication()` — no root `AppModule`:

```typescript
// main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';
import { appConfig } from './app/app.config';

bootstrapApplication(AppComponent, appConfig).catch(console.error);
```

Register locale data before bootstrapping if the app targets a non-default locale:

```typescript
import { registerLocaleData } from '@angular/common';
import localeEs from '@angular/common/locales/es';
registerLocaleData(localeEs);
```

---

## ApplicationConfig

All application-level providers live in `app.config.ts`, not in a root module:

```typescript
// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideAnimationsAsync(),
    provideHttpClient(withInterceptors([authInterceptor])),
    provideNativeDateAdapter(),
    { provide: LOCALE_ID, useValue: 'es-ES' },

    // Custom injection tokens for swappable implementations
    { provide: MAP_ENGINE, useClass: DefaultMapEngine },
    { provide: SOME_API_KEY, useValue: environment.SOME_API_KEY ?? '' },
  ],
};
```

Key provider functions to know:
- `provideRouter(routes)` — replaces `RouterModule.forRoot()`
- `provideHttpClient(withInterceptors([...]))` — registers functional interceptors
- `provideAnimationsAsync()` — defers animation module to a chunk

---

## Route File Structure

Use a flat array of `Routes`. Feature grouping is achieved via child routes on a layout component, not via lazy-loaded modules:

```typescript
// app.routes.ts
export const routes: Routes = [
  // Auth routes — guarded to prevent re-login
  {
    path: 'auth',
    component: AuthComponent,
    canActivate: [SessionGuard],
  },
  {
    path: 'auth/register',
    loadComponent: () => import('./features/auth/register.component').then(m => m.RegisterComponent),
    canActivate: [SessionGuard],
  },

  // Utility route (no guard)
  {
    path: 'redirect',
    loadComponent: () => import('./features/redirect/redirect.component').then(m => m.RedirectComponent),
  },

  // Main layout: all protected features share a shell
  {
    path: '',
    component: MainLayoutComponent,
    children: [
      {
        path: 'dashboard',
        loadComponent: () => import('./features/dashboard/dashboard.component').then(m => m.DashboardComponent),
        canActivate: [AuthGuard],
        data: { title: 'Dashboard' },
      },
      {
        path: 'sales/orders',
        loadComponent: () => import('./features/sales/orders/orders.component').then(m => m.OrdersComponent),
        canActivate: [AuthGuard],
        data: {
          title: 'Orders',
          listContext: 'orders',
          defaultStages: ['pending', 'processing'],
          filterTitle: 'Order Filters',
        },
      },
      // Reuse same component with different context data
      {
        path: 'sales/delivered',
        loadComponent: () => import('./features/sales/orders/orders.component').then(m => m.OrdersComponent),
        canActivate: [AuthGuard],
        data: {
          title: 'Delivered',
          listContext: 'delivered',
          defaultStages: ['completed'],
          filterTitle: 'Delivered Filters',
        },
      },
    ],
  },
];
```

---

## Layout Container Pattern

The layout component acts as a shell that wraps all authenticated views. It renders a `<router-outlet>` for child routes:

```typescript
// main-layout.component.ts
@Component({
  standalone: true,
  imports: [RouterOutlet, NavbarComponent, SidebarComponent],
  template: `
    <app-navbar />
    <app-sidebar />
    <main>
      <router-outlet />
    </main>
  `,
})
export class MainLayoutComponent {}
```

This avoids duplicating the nav/sidebar in every feature component. All protected routes are children of this shell.

---

## Route Data Pattern

Pass static context to components through `data`:

```typescript
// Reading route data in a component
@Component({ standalone: true })
export class OrdersComponent implements OnInit {
  private route = inject(ActivatedRoute);

  ngOnInit() {
    const context = this.route.snapshot.data['listContext'];     // 'orders' | 'delivered'
    const stages = this.route.snapshot.data['defaultStages'];   // string[]
    const title  = this.route.snapshot.data['filterTitle'];     // string
  }
}
```

Use route data when:
- The same component needs different default state based on the route
- Page titles or breadcrumbs come from the route definition
- Feature flags or context labels belong to the route, not the component

---

## Navigation State (Beyond Query Params)

For rich in-memory data between pages (not URL-visible), use navigation `extras.state`:

```typescript
// Navigating with state
this.router.navigate(['/sales/orders/details', order.id], {
  state: { orderData: order },
});

// Reading state in the destination component
const navigation = this.router.getCurrentNavigation();
const state = navigation?.extras?.state;
if (state?.orderData) {
  this.order = state.orderData;
}
```

State is only available during the navigation event — read it in `ngOnInit` or a resolver, not later.

---

## Guards

Two guard roles cover almost all cases:

**AuthGuard** — validates active session and permissions before allowing access to a protected route:

```typescript
// auth.guard.ts
export const AuthGuard: CanActivateFn = async (route) => {
  const auth    = inject(AuthService);
  const profile = inject(ProfileService);
  const router  = inject(Router);

  const permissions = await firstValueFrom(auth.getUserPermissions());
  auth.setPermissions(permissions);

  await firstValueFrom(profile.getProfile());

  const targetPath = route.routeConfig?.path ?? '';
  if (!auth.canAccessRoute(targetPath)) {
    router.navigate(['/dashboard']);
    return false;
  }
  return true;
};
```

**SessionGuard** — redirects already-authenticated users away from auth pages:

```typescript
// session.guard.ts
export const SessionGuard: CanActivateFn = (_, state) => {
  const auth   = inject(AuthService);
  const router = inject(Router);

  if (auth.hasValidSession()) {
    router.navigate(['/dashboard']);
    return false;
  }
  return true;
};
```

Register guards directly in the route definition — no class instantiation needed:

```typescript
{ path: 'auth', component: AuthComponent, canActivate: [SessionGuard] }
```

---

## Standalone Component Declaration

Every standalone component declares its dependencies in `imports`:

```typescript
@Component({
  standalone: true,
  selector: 'app-feature',
  templateUrl: './feature.component.html',
  imports: [
    CommonModule,
    RouterLink,
    ReactiveFormsModule,
    MatButtonModule,
    SharedButtonComponent,
    FormatDatePipe,
  ],
})
export class FeatureComponent {}
```

Tree-shaking works per-component — only the imports used in the template are included in the chunk.

---

## Path Aliases

Configure path aliases in `tsconfig.json` to avoid deep relative imports:

```json
{
  "compilerOptions": {
    "paths": {
      "@core/*":    ["src/app/core/*"],
      "@shared/*":  ["src/app/shared/*"],
      "@features/*":["src/app/features/*"],
      "@env/*":     ["src/environments/*"]
    }
  }
}
```

Also add them in `angular.json` under `projects > architect > build > options > tsConfig` so the build resolves them correctly.

---

## Checklist: Adding a New Feature Route

1. Create feature folder: `src/app/features/<feature>/`
2. Create standalone component with `@Component({ standalone: true })`
3. Add route entry in `app.routes.ts` using `loadComponent()`
4. Attach `AuthGuard` if the route requires authentication
5. Add `data` properties for title, context, or defaults the component needs
6. Add the path to the permission model so `canAccessRoute()` covers it
