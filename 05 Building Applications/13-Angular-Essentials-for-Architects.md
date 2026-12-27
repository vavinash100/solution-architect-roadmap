# 13 Angular essentials for full-stack developers and architects

**Step 76 of 218** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 3 h


> Information reflects December 2026 (Angular 22).

## 1. Title and learning goals
- Read a modern Angular component with signals.
- Explain dependency injection, routing, guards and interceptors.
- Know what to plan when upgrading an older Angular application.

## 2. Level path
Beginner: sections 5, 6 and 9. Architect: sections 8, 10 and 14.

## 3. Prerequisites
[Front-end foundations](11-Front-End-Foundations-for-Architects.md).

## 4. Why
Angular is common in enterprise applications, often alongside .NET and Java back ends.

## 5. What it is
A full **framework** in TypeScript: components, routing, forms, HTTP and build tooling come together.

**Analogy.** A furnished office. React gives you a good desk and lets you furnish the rest.

| Idea | Meaning |
|---|---|
| **Component** | A class plus a template. Standalone by default; older code groups them in `NgModule`s |
| **Signal** | A value that notifies whoever reads it when it changes |
| **computed** | A value derived from other signals |
| **Service** | Shared logic, provided by **dependency injection** (DI) |
| **Template control flow** | `@if`, `@for`, `@switch` |
| **Router, guard** | Maps URLs to components; a guard decides whether to enter |
| **Interceptor** | Code that sees every HTTP request, for example to add a token |

Newer versions are **zoneless** by default and use `OnPush` change detection for new components: the screen updates because a signal changed, not because every browser event triggered a check.

## 6. How it works
![Animated: a signal changes and only what reads it updates](../images/05-13-1.svg)

1. The application starts and injects configuration and services.
2. The router picks a component for the URL.
3. The template reads signals.
4. When a signal changes, the parts that read it are refreshed.

### Walk through it: what happens when Asha changes the filter
The orders page shows open orders. Asha chooses *Paid*.

1. The list calls `setStatus('paid')`, and the signal `status` gets a new value.
2. `orders` reads `status()`, so Angular knows that it must load again. If the old request is still running, its answer is ignored.
3. While it loads, `isLoading()` is true, and the page shows "Loading orders…".
4. The answer arrives. `total` reads the orders, so it is worked out again.
5. Only the parts of the page that read these signals are updated. The menu and the footer are not touched.

**Compare it with a spreadsheet.** You change one cell, and every formula that uses it updates. You never say *which* ones. Signals bring the same idea to a web page.

**What should an architect look for in an Angular project?**

| Question | Good sign | Warning sign |
|---|---|---|
| Which version? | One of the supported major versions | Three or more behind |
| How large is the first download? | Features load when visited | One bundle with everything |
| Where is data loaded? | In services or resources | In every component, copied |
| How is state shared? | Signals in a service | Long chains of inputs |
| Is there a test for the main journeys? | Yes, and it runs in the pipeline | "We test by hand" |

## 7. Need and when to use it
Choose Angular when several teams should build the same way, forms are heavy, and you want one vendor's release plan. For a small widget it is more than you need.

## 8. Alternatives comparison

| Point | Angular | React |
|---|---|---|
| Kind | Framework | Library |
| State | Signals built in; NgRx if needed | Hooks; Zustand or Redux if needed |
| Forms | Signal, reactive and template-driven forms | Choose a library |
| Async streams | RxJS still widely used | Choose a library |
| Upgrades | Scheduled major releases with `ng update` | Manage each library |

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Host an Angular build | Static Web Apps | Amplify, S3 with CloudFront | Firebase Hosting | Netlify, Vercel |
| Sign-in library | MSAL Angular | Amplify Auth | Firebase Auth | OIDC client libraries |

## 9. How to use it (hands-on)
```bash
npm install -g @angular/cli
ng new orders-web
cd orders-web && ng serve
```

`orders-page.ts`
```typescript
import { Component, computed, signal } from '@angular/core';
import { httpResource } from '@angular/common/http';

interface Order { id: string; total: number; status: 'open' | 'paid'; }

@Component({
  selector: 'app-orders-page',
  template: `
    <label>Status
      <select #s (change)="setStatus(s.value)">
        <option value="open">Open</option>
        <option value="paid">Paid</option>
      </select>
    </label>

    @if (orders.isLoading()) {
      <p role="status">Loading orders…</p>
    } @else if (orders.error()) {
      <p role="alert">Could not load orders.</p>
    } @else {
      <ul>
        @for (order of orders.value(); track order.id) {
          <li>{{ order.id }} {{ order.total.toFixed(2) }}</li>
        } @empty {
          <li>No orders.</li>
        }
      </ul>
      <p>Total: {{ total().toFixed(2) }}</p>
    }
  `,
})
export class OrdersPage {
  readonly status = signal<Order['status']>('open');

  // reloads by itself when status() changes, and drops the older request
  readonly orders = httpResource<Order[]>(() => `/api/orders?status=${this.status()}`, { defaultValue: [] });

  readonly total = computed(() =>
    this.orders.error() ? 0 : this.orders.value().reduce((sum, o) => sum + o.total, 0));

  setStatus(value: string) {
    this.status.set(value as Order['status']);
  }
}
```

Routing, a guard and an interceptor:
```typescript
import { inject } from '@angular/core';
import { bootstrapApplication } from '@angular/platform-browser';
import { provideHttpClient, withInterceptors, HttpInterceptorFn } from '@angular/common/http';
import { provideRouter, CanActivateFn, Router, Routes } from '@angular/router';
import { from, switchMap } from 'rxjs';
import { App } from './app';
import { AuthService } from './auth.service';   // your wrapper around MSAL or another OIDC library

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  if (!req.url.startsWith('/api/')) return next(req);          // never send the token elsewhere
  const auth = inject(AuthService);
  return from(auth.getToken()).pipe(
    switchMap(token => next(req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }))));
};

export const signedIn: CanActivateFn = () =>
  inject(AuthService).isSignedIn() ? true : inject(Router).parseUrl('/login');

const routes: Routes = [
  { path: 'orders', canActivate: [signedIn],
    loadComponent: () => import('./orders-page').then(m => m.OrdersPage) },   // loaded only when visited
];

bootstrapApplication(App, {
  providers: [provideRouter(routes), provideHttpClient(withInterceptors([authInterceptor]))],
});
```
A guard improves the user experience only. The API must still authorise every call ([Token issuance, scopes, audience and API access control](../04%20APIs%20Identity%20and%20Security/13-Token-Issuance-Scopes-Audience-and-API-Access-Control.md)).

## 10. Architecture patterns and a reference scenario
Organise by feature, load each feature lazily, keep data access in services, keep components small. A workspace with shared libraries (Angular CLI or Nx) suits several applications.

### Worked failure walkthrough: the screen does not update after an upgrade
1. **Symptom:** data arrives but the view stays old.
2. **Cause:** a plain class field is changed in a callback. With `OnPush` or zoneless, Angular is not told.
3. **Find:** the value is correct in the debugger but not on screen.
4. **Fix:** make it a signal and use `set` or `update`.
5. **Prevent:** a lint rule and a component test; upgrade one major version at a time.

## 11. Well-Architected view

| Pillar | Point |
|---|---|
| Performance Efficiency | Lazy routes, deferred blocks (`@defer`), signals |
| Reliability | Handle resource error states; global error handler |
| Security | Built-in sanitising; avoid `bypassSecurityTrust*` |
| Operational Excellence | `ng update`, tests, one shared workspace |
| Cost Optimization | Static hosting unless SSR is needed |

## 12. Security, governance and cost
Templates escape values by default. Files in the build, including environment files, are public. Track the support end date of your major version and budget upgrades every year.

## 13. Common pitfalls and anti-patterns
- Staying several major versions behind.
- Subscriptions that are never closed.
- Large shared modules that load everything.
- Treating guards as security.

## 14. Solution Architect decision lens
**Ask:** How many teams? Which version are we on, and who upgrades it? Modules to standalone migration needed? **Checklist:** [ ] supported version [ ] feature boundaries [ ] auth interceptor [ ] testing [ ] upgrade budget.

## 15. Glossary
- **Signal:** a value that tells Angular exactly what to update.
- **Computed:** a value that is worked out from signals.
- **DI:** parts receive what they need from outside instead of creating it.
- **Standalone component:** an Angular component that needs no module.
- **NgModule:** the older way to group Angular parts.
- **Zoneless:** Angular without the Zone.js library, which saves work and size.
- **OnPush:** checking a component only when its inputs change.
- **Guard:** decides whether a page may be opened.
- **Interceptor:** code that runs for every HTTP call.
- **RxJS:** a library for working with streams of values.

## 16. Self-check questions and an exercise
1. What does `computed` do?
2. Why check the URL in the interceptor?
3. Does a route guard protect the data?

**Exercise.** Plan the upgrade of an application that is four major versions behind.

**Answers.** 1) Derives a value that updates when its signals change. 2) So the token is not sent to other hosts. 3) No. **Exercise:** add tests for key journeys, update one major at a time, fix deprecations, migrate to standalone components, then adopt signals feature by feature.

## 17. Further reading
- [angular.dev](https://angular.dev)
- [angular.dev](https://angular.dev) update guide (verify the path for your versions)

## 18. Gaps identified and filled
**Also covered:** this whole document. The Angular code has not been compiled or run here.

---
**Previous:** [React essentials](12-React-Essentials-for-Architects.md) · **Next:** [Front-end architecture decisions](14-Front-End-Architecture-Decisions.md) · [Learning path](../LEARNING-PATH.md)
