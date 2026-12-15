# 04 · Angular Core and Reactivity: Interview Deep Dive

> **Level:** Intermediate → Advanced  
> **Interview Frequency:** ★★★★★  
> **Prerequisites:** [TypeScript type system](./03-TypeScript-Type-System.md)  
> **Last Updated:** 2026

A 3–4 year Angular candidate should know more than decorators and getters. Interviewers look for accurate mental models of dependency injection, component data flow, routing, forms, and change detection. Modern answers distinguish standalone components and signals from the NgModule and RxJS patterns found in existing large codebases. APIs change between Angular versions: check the version of the project you are discussing.

## Interview map

- [Q1–Q3: architecture, components, and forms](#q1-how-does-an-angular-application-start-without-an-ngmodule)
- [Q4–Q6: lifecycle, template control flow, and pipes](#q4-in-what-order-do-lifecycle-hooks-run)
- [Q7–Q8: dependency injection and routing](#q7-how-does-angular-dependency-injection-resolve-a-provider)
- [Q9–Q12: change detection, signals, zoneless, and testing](#q9-how-does-angular-change-detection-decide-what-to-update)

---

## Q1. How does an Angular application start without an NgModule?

**30-second answer.** A standalone root component can bootstrap directly through `bootstrapApplication(rootComponent, { providers })`. The root component declares its template dependencies in `imports`; application-wide capabilities are supplied through providers. NgModules remain valid and common in existing code. The choice changes organization, not the fundamental dependency injection or rendering model.

```mermaid
flowchart TD
    A["main.ts"] --> B["bootstrapApplication"]
    B --> C["Create root injector and providers"]
    C --> D["Create root component and its view"]
    D --> E["Import template dependencies"]
    E --> F["Build component tree and render"]
    F --> G["Schedule changes from Angular APIs and events"]
```

```typescript
// main.ts
import { bootstrapApplication } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient } from '@angular/common/http';
import { App } from './app/app';
import { routes } from './app/app.routes';

bootstrapApplication(App, {
  providers: [provideRouter(routes), provideHttpClient()],
}).catch(error => console.error(error));
```

```typescript
// app.ts
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  template: `
    <header>Support console</header>
    <main><router-outlet /></main>
  `,
})
export class App {}
```

**Deep mechanics.** Standalone components declare what their templates use instead of relying on a feature module's shared declarations. Lazy routes add feature capabilities when loaded. NgModule code uses `@NgModule({ declarations, imports, providers, exports, bootstrap })`: declarations register components in that module's compilation scope, imports bring in other capabilities, and providers add application-wide DI options (or feature-scoped options depending on where they are listed). You do not need both approaches for the same feature.

**Trap and production consequence.** Make providers global in the root or route configuration deliberately. A provider registered in a lazy route can have a different lifetime or instance than a root provider. Standalone is not “no architecture”: maintain clear feature boundaries, route loading, access control, and ownership.

**Follow-up: what is the smallest complete standalone component?** An exported class with selector and template metadata, plus imports for any external directives used by that template. Components that might previously have been implicitly declared by a module need explicit standalone organization or declaration according to the application's version and approach.

---

## Q2. How should parent and child components communicate?

**30-second answer.** One-way input data flows down; child events or model updates flow up. Current Angular APIs include `input`, `output`, and two-way `model` signals, while the classic `@Input`/`@Output` decorators remain common. A child should not reach into its parent. Shared mutable service state is an explicit application-level choice, not the default component communication mechanism.

```typescript
// counter.ts
import { Component, output, model } from '@angular/core';

@Component({
  selector: 'app-counter',
  template: `
    <button type="button" (click)="decrement()">−</button>
    <output aria-live="polite">{{ value() }}</output>
    <button type="button" (click)="increment()">+</button>
  `,
})
export class Counter {
  readonly value = model(0); // Callable; updating emits updates to the parent binding.
  readonly saved = output<number>();

  increment() { this.value.update(value => value + 1); }
  decrement() { this.value.update(value => Math.max(0, value - 1)); }
  save() { this.saved.emit(this.value()); }
}
```

```typescript
// cart.ts
import { Component, signal } from '@angular/core';
import { Counter } from './counter';

@Component({
  selector: 'app-cart',
  imports: [Counter],
  template: `
    <app-counter [(value)]="quantity" />
    <app-counter (saved)="onSave($event)" />
    <p>Quantity: {{ quantity() }}</p>
  `,
})
export class Cart {
  readonly quantity = signal(1);
  onSave(quantity: number) { console.log('Saved', quantity); }
}
```

**Deep mechanics.** `model` declares a signal-like writable input with a matching update output; `[(prop)]` binds both directions. `input.required<T>()` states a field is essential, while `output<T>()` describes emitted values. A one-way input such as `quantity = input.required<number>()` should normally be treated as read-only by the receiving component. When a child wants to edit it, emit a proposed change so the owning parent decides whether to accept it. Derived values belong in `computed`, not effects synchronizing two mirrored signals.

```mermaid
flowchart LR
    A["Parent owns quantity"] -->|"input or model value"| B["Child control"]
    B -->|"model update or output event"| C["Parent callback"]
    C -->|"authoritative new state"| A
```

**Trap and production consequence.** Deep object input mutation can produce aliasing bugs and bypass ownership. Accept immutable view updates or define explicit commands. Use projections (`ng-content`) for reusable layout shells and appropriate content APIs for larger templates; passing huge arbitrary object bags obscures the component contract.

**Follow-up: signal input versus Observable input?** `input()` exposes synchronous current values to templates and `computed`, while `toObservable` bridges a signal into an RxJS stream when an async operator is needed. For a stream as input, follow the supported pattern for your version and discuss lifecycle/subscription ownership rather than treating every input as an Observable.

---

## Q3. When do template-driven forms or reactive forms fit?

**30-second answer.** Template-driven forms suit small, simple, mostly synchronous forms; directives create the form model and validation is specified largely in the template. Reactive forms define the model and validators in TypeScript, expose observable value/status changes, and support predictable structure for complex, dynamic, cross-field, or test-heavy forms. Newer signal-based form APIs may also be available depending on Angular version; distinguish their API from the stable reactive forms discussed here.

```typescript
import { Component, signal } from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule, Validators } from '@angular/forms';
import { JsonPipe } from '@angular/common';

@Component({
  selector: 'app-profile-form',
  imports: [ReactiveFormsModule, JsonPipe],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <label>Email
        <input
          formControlName="email"
          type="email"
          [attr.aria-invalid]="form.controls.email.invalid"
          [attr.aria-describedby]="form.controls.email.invalid ? 'email-error' : null"
        />
      </label>
      @if (form.controls.email.invalid && form.controls.email.touched) {
        <p id="email-error" role="alert">Enter a valid email.</p>
      }
      <label>Confirm
        <input formControlName="confirm" type="email" />
      </label>
      @if (form.controls.confirm.hasError('mismatch')) {
        <p role="alert">Email addresses must match.</p>
      }
      <button type="submit" [disabled]="form.invalid">Save</button>
    </form>
  `,
})
export class ProfileForm {
  readonly submitted = signal(false);
  readonly form = new FormGroup({
    email: new FormControl('', { nonNullable: true, validators: [Validators.required, Validators.email] }),
    confirm: new FormControl('', { nonNullable: true, validators: [Validators.required, Validators.email] }),
  });

  constructor() {
    this.form.controls.confirm.addValidators(control =>
      control.value === this.form.controls.email.value ? null : { mismatch: true });
    this.form.controls.email.valueChanges.subscribe(() => {
      this.form.controls.confirm.updateValueAndValidity({ emitEvent: false });
    });
  }

  submit() {
    if (this.form.invalid) return; // Keep server validation authoritative too.
    this.submitted.set(true);
    console.log(this.form.getRawValue());
  }
}
```

**Deep mechanics.** A typed reactive form maintains control values and status.

- A group aggregates child validation; validators return an error object or `null`.
- `valueChanges` and `statusChanges` are observables.
- `setValue` replaces fields and requires the correct structure; `patchValue` applies selected keys for partial updates.
- A disabled control is excluded from `form.value`; `getRawValue` includes it.
- `reset` generally clears values and validity state. Keep the initial model separately if the requirement is to restore a particular editing state.

**Template-driven sketch.**

```typescript
import { Component } from '@angular/core';
import { FormsModule, NgForm } from '@angular/forms';

@Component({
  selector: 'app-contact-form',
  imports: [FormsModule],
  template: `
    <form #contactForm="ngForm" (ngSubmit)="save(contactForm)">
      <input name="email" type="email" required [(ngModel)]="email" />
      <button type="submit" [disabled]="contactForm.invalid">Save</button>
    </form>
  `,
})
export class ContactForm {
  email = '';
  save(form: NgForm) { if (form.valid) console.log({ email: this.email }); }
}
```

**Trap and production consequence.** An email-looking string does not prove the address exists; availability and server constraints need asynchronous validation or a server result. Use `updateOn: 'blur'` or `'submit'` deliberately when validation cost or UX favors it. Show field errors after appropriate interaction and tie them to their inputs with accessible descriptions. For arrays of controls, use an explicit form initializer to avoid losing rows through incorrect index handling.

**Follow-up: how do you model editing versus creation?** Own the initial value and mode explicitly; allowed fields differ. A PATCH request should send only permitted changed data, not every disabled/admin field or a trusted client-supplied role. Return structured server errors so the UI can associate problems with the correct controls. Active reactive form inputs should not mix NgModel-driven controls and formControlName for the same field; your template's model strategy should be explicit.

---

## Q4. In what order do lifecycle hooks run?

**30-second answer.** Angular creates a component instance, creates its inputs/properties, binds first inputs, then runs the initial change-detection pass of its view and children. On first display this is `ngOnInit`, `ngDoCheck` once the component's view and children have been checked, so `ngAfterViewInit` runs **after** its children's view initialization. Input updates trigger `ngOnChanges` before `ngOnInit` on first display and before later checks; `ngOnDestroy` runs when the Angular view is destroyed.

```mermaid
sequenceDiagram
    participant A as Parent
    participant C as Child component
    participant T as Child template and view children
    A->>C: Create and set initial bindings
    C->>C: ngOnChanges then ngOnInit
    C->>T: Check children first
    T-->>C: Child ngAfterViewInit runs
    C->>C: Child ngAfterViewInit then ngAfterViewChecked
```

**Deep mechanics.** `ngOnChanges` receives changes for declared inputs, including signal-based inputs when those bindings change. `ngOnInit` has been largely superseded by initialization logic in a constructor/injected dependencies or field initializers. Computed signals cover many “respond to input change by deriving a value” cases. Effects are for specific side effects, not generic synchronization. They run after component display, and repeated changes can be coalesced within an update; do not assume one effect execution per input setter.

`ngDoCheck` is a developer change-check hook, not a universal DOM-change monitor. Query access before display can be unavailable. `ngAfterContentInit` is appropriate for setup depending on projected content, and `ngAfterViewInit` for view children. Immediate DOM measurements belong in supported after-render hooks or a component feature designed for it. Prefer readonly `viewChild` signal queries to direct DOM access; operate on the DOM for app state only when truly needed (focus, measurement, imperative non-Angular widget), not by manually changing elements the template owns.

**Trap and production consequence.** A component destroyed with its route can still have subscriptions that update it later and retain its objects. Teardown requires deliberate ownership: query streams with `takeUntilDestroyed`, an explicit unsubscribe policy, DOM listener cleanup, and canceled HTTP work. `ngOnDestroy` is where manually owned listeners and resources are released. Does it cancel every async request? No. Write actual cleanup. Do not place heavy business work in lifecycle hooks that fire every check; scope work to the event that requires it.

---

## Q5. How do built-in control flow and change tracking work?

**30-second answer.** Modern templates use built-in `@if`, `@for`, `@switch`, `@defer`, and optional `@let`. `@for` requires a stable `track` expression so Angular can match existing views when items are inserted, removed, or reordered. `track` describes identity, not merely a display index; mutable objects must therefore have a stable identity or object reference policy.

```typescript
import { Component, signal } from '@angular/core';

interface Task { id: number; title: string; done: boolean }

@Component({
  selector: 'app-task-list',
  template: `
    @if (tasks().length === 0) {
      <p>No tasks yet.</p>
    } @else {
      <ul>
        @for (task of tasks(); track task.id) {
          <li>{{ task.title }}</li>
        } @empty {
          <p>The list is empty.</p>
        }
      </ul>
    }
    <button type="button" (click)="add()">Add</button>
  `,
})
export class TaskList {
  readonly tasks = signal<Task[]>([]);

  add() {
    const id = this.tasks().length + 1;
    this.tasks.update(tasks => [...tasks, { id, title: `Task ${id}`, done: false }]);
  }
}
```

**Deep mechanics.** Each tracked identity maps to a view and its component state. When an item moves, Angular can move its existing view instead of recreating it. If a track key is duplicated, identity is ambiguous; if the key changes for the same conceptual row, Angular may destroy the old view. Storing search results as objects reconstructed with a new arbitrary id every refresh or indexing a list of mutable rows by index tends to produce this problem. Use a server id, a stable UUID, or an explicit identity generator only when uniqueness and lifecycle are valid.

```text
items: [A(id=1), B(id=2)]      ->  move/reorder tracked views
items: [B(id=2), A(id=1)]      ->  IDs still identify the same rows
items: [{title:'A'}, ...]      ->  new objects with no stable identity may mean more recreation
```

**`@defer` is a load boundary.** It can postpone rendering a block until conditions such as viewport entry or idle time; the resulting deferred dependency graph may load triggered chunks. Include `@placeholder`, `@loading`, and handling for deferred failures where the experience needs it. Deferred content is not a substitute for route-level authorization, and it is not a promise of a fixed timing outcome.

**Trap and production consequence.** Avoid precise performance claims without measuring. Track and immutable data can drastically reduce typical view recreation and unnecessary work, but components, services, and event handlers still need sensible ownership and complexity. `@if` hides or creates a branch view; it is not CSS `display: none`. Contextual preservation or destruction affects component state and queries.

**Follow-up: what should you not use as a track key?** Random IDs generated during every render or a non-unique property. Use a durable business ID where it reflects the row. A separate mutable local form draft can use a temporary unique key while it has no durable ID and replace it carefully when ownership changes.

---

## Q6. How do pipes behave?

**30-second answer.** Pipes transform display values in templates. Pure pipes run only on reference-based input changes, without side effects, and suit deterministic formatting. Impure pipes run more often and can be a performance problem if used casually. An async pipe subscribes to an Observable or Promise, renders updates, and normally unsubscribes on view destruction.

```typescript
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'initials', standalone: true })
export class InitialsPipe implements PipeTransform {
  transform(name: string | null | undefined, limit = 2): string {
    if (!name?.trim()) return '?';
    return name.trim().split(/\s+/).slice(0, limit)
      .map(part => part[0].toUpperCase()).join('');
  }
}
```

```typescript
@Component({
  selector: 'app-badge',
  imports: [InitialsPipe],
  template: `<span aria-hidden="true">{{ name | initials }}</span>`,
})
export class Badge { name = 'Priya Sharma'; }
```

`{{ createdAt | date: 'medium' }}` uses a locale-sensitive presentation formatter; sorting or expensive filtering in a pipe, especially an impure one, can trigger lots of work. Prefer `computed` for derived application data and pure pipes for presentation. If formatting must use a locale, establish application locale configuration and test the output rather than assuming a fixed machine default.

**Deep mechanics.** A pure pipe optimizes by changing the input reference, so in-place array mutation might not refresh the displayed output. Avoid mutating data in place and expecting the pipe to notice. Impure pipes may fit a deliberate UI animation or deliberately mutable integration, but each render can grow significantly. Ensure the computation is cheap or replace the architecture. Use a separate component/signal path for data changes that have well-defined identity.

**Follow-up: must you always use the async pipe instead of subscribing?** No. An async pipe is excellent for simple template-owned streams and automatic teardown. A component can own an explicit subscription when it must produce intermediate state, combine with user events, or manage errors. A `toSignal()` bridge can make a stream simpler for a signal-based template. Use the approach that matches the lifecycle and show cleanup; an unmanaged subscription is the defect.

---

## Q7. How does Angular dependency injection resolve a provider?

**30-second answer.** An injector returns providers for a token, looking in its own container and then its parent injector. A token is an identity used to find an implementation; an implementation class, factory, or `useValue` can be provided. Scope matters: `root` creates an application-wide instance, while a component or route provider can create a local instance with its own lifecycle.

```typescript
import { Injectable, InjectionToken, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

export const API_BASE_URL = new InjectionToken<string>('API_BASE_URL');
interface Order { id: number; total: number }

@Injectable({ providedIn: 'root' })
export class OrdersApi {
  private readonly http = inject(HttpClient);
  private readonly baseUrl = inject(API_BASE_URL);

  list(): Observable<Order[]> {
    return this.http.get<Order[]>(`${this.baseUrl}/orders`);
  }
}
```

```typescript
bootstrapApplication(App, {
  providers: [
    provideHttpClient(),
    { provide: API_BASE_URL, useValue: '/api' },
  ],
});
```

**Deep mechanics.** `Injector` and `EnvironmentInjector` form a two-tier lookup hierarchy. When a component calls `inject(Token)`, Angular walks **ElementInjector** containers up the component/directive DOM tree first, then falls back through the **EnvironmentInjector** chain (route injectors → root injector → platform injector → `NullInjector`, which throws unless `{ optional: true }`). Resolution modifiers control this walk: `{ optional: true }` returns `null` instead of throwing, `{ self: true }` checks only the current injector, `{ skipSelf: true }` starts from the parent injector, and `{ host: true }` stops at the host component boundary.

```mermaid
flowchart TD
    A["Component calls inject(Token)"] --> B["Current ElementInjector"]
    B -->|"Not found"| C["Parent ElementInjectors"]
    C -->|"Reached root element"| D["Route / EnvironmentInjector"]
    D -->|"Not found"| E["Root & Platform Injector"]
    E -->|"Not found"| F{"optional: true?"}
    F -->|"Yes"| G["Return null"]
    F -->|"No"| H["Throw NullInjectorError"]
```

Importing a provider into a component's `providers` creates per-instance state and separate caches, even when another provider with the same token exists above it. Request, element, and application injectors have different lifetimes; “the service is always a singleton” is true only with the appropriate scope.

```typescript
// Feature component: this cache belongs to this component instance.
@Component({
  selector: 'app-import',
  providers: [ImportState],
  template: `...`,
})
export class Import {}
```

**Trap and production consequence.** Multiple instances can cause separate caches, subscriptions, and stale state when code assumes one shared copy. Treeshaken root providers let Angular avoid including an unused injected implementation, subject to the provider's real dependency graph and bundler. `providedIn: 'root'` and module `providers` control different scopes. Prefer field initializers using `inject()` in valid injection contexts and factory functions whose dependencies are explicit. A factory with `deps` is a classic override option, but avoid hidden circular dependencies or repeating provider metadata in many components.

**Follow-up: how do you test a component using an HTTP service?** Test behavior with a provider override for unit tests or `TestBed` plus `HttpTestingController` when the HTTP integration is under test. Choose a seam that models the dependency without repeating every internal HTTP call in unrelated tests. Avoid real HTTP from most unit tests, but also avoid assertions that only mirror private implementation details.

---

## Q8. How do routing, lazy loading, and guards interact?

**30-second answer.** A route maps URLs and parameters to components and feature routes. Lazy loading defers a feature's code and (depending on configuration) its injector/providers until routing needs it. Guards decide whether a navigation can proceed, `canMatch` can decline a route match early, and resolvers can load data before activation. The UI still must enforce authorization on the server; guards are a navigation boundary, not a trust boundary.

```typescript
import { Routes, Router } from '@angular/router';
import { inject } from '@angular/core';
import { SessionService } from './session';

export function canActivateOrders(): boolean | ReturnType<Router['createUrlTree']> {
  const session = inject(SessionService);
  if (session.current()?.canManageOrders ?? false) return true;
  return inject(Router).createUrlTree(['/sign-in'], {
    queryParams: { returnUrl: '/orders' },
  });
}

export const routes: Routes = [
  {
    path: 'orders',
    loadComponent: () => import('./orders/orders').then(m => m.OrdersComponent),
    canActivate: [canActivateOrders],
  },
  {
    path: 'orders/:id',
    loadComponent: () => import('./orders/orders').then(m => m.OrdersComponent),
  },
];
```

**Deep mechanics.** A functional `CanActivateFn` uses `inject` during a valid injection context; factory-based guard creation is also supported for additional dependency setup. `CanMatchFn` can decline a match for an unavailable feature (such as a beta route) before loading, in addition to activation guards. Guards should be small and rely on system state updated by the application; sending side-effectful operations can execute multiple times, so return a `UrlTree` instead of mutating navigation inside a guard.

```text
Navigation to /orders/:id
  URL matching and guards -> data/resolvers -> activate component
             |                            |
             +-> routing to sign-in       +-> error state if loading fails
Lazy code loading happens for the chosen feature boundary.
```

**Trap and production consequence.** A reused route component does not recreate everything each time the param changes. Subscribe to a parameter stream or use the supported route input option so `/orders/1` → `/orders/2` loads the new id; `switchMap` can cancel the previous request. A route strategy that keeps a shared shell mounted may preserve component state intentionally. Ownership of subscriptions and the behavior of nested routes still matter. Do not globally reuse routes without deciding when saved filter state is useful or harmful.

**Follow-up: is a guard enough for a secure admin page?** No. Server checks enforce access on every request; hiding navigation is only a UI affordance. Do not put credentials in a redirect query, and validate redirect targets. Client code can be inspected or modified; access enforcement must live where it cannot be bypassed. See [frontend security](./07-Performance-Security-and-Accessibility.md).

**Follow-up: guard versus resolver?** A guard answers “may this navigation proceed?” A resolver supplies data required for a valid initial state and has an error path. A resolver may make the transition feel slower if the entire screen should show progress, so many apps activate with a loading state instead. Do not use both to hide inconsistent state or duplicate the fetch.

---

## Q9. How does Angular change detection decide what to update?

**30-second answer.** Change detection checks a component's template against current state and updates the DOM where needed. With the default strategy, Zone.js can notify Angular after many browser events and async callbacks. `OnPush` can skip a subtree when input references are unchanged and no notification comes from an internal event or signal. Signals notify consumers directly and can make updates more predictable; still distinguish “changed” from “checked” and “rerendered.”

```text
Angular notification
   did a dependency say "possibly changed"?
         yes -> check affected components and dependent views
         values equal according to signal/input comparison? -> no changed notification
         write only changed DOM bindings
```

A user event can still schedule a check; the DOM is not necessarily rewritten for every binding inspected. `OnPush` can skip a subtree when no update signal or input reference says its inputs are different. That is a key difference between **checked** and **changed**. Marking a view for check arranges work; it does not itself mean the DOM changed, and it isn't the way to bypass a computed's comparison or signal dependency logic.

**OnPush implementation.**

```typescript
import { ChangeDetectionStrategy, Component, input, signal } from '@angular/core';

interface Product { id: number; title: string; price: number }

@Component({
  selector: 'app-product-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<h3>{{ product().title }}</h3><p>{{ priceLabel() }}</p>`,
})
export class ProductCard {
  readonly product = input.required<Product>();
  readonly showDiscount = signal(false);
  readonly priceLabel = () => {
    const price = this.product().price;
    return this.showDiscount() ? price * 0.9 : price;
  };
}
```

**Deep mechanics.** With OnPush, immutably updating an input's identity or updating a signal read by the template is part of the update model. Mutating a product's nested title and then setting the same outer object does not make a default equality signal fire; that view may have no changed notification. A new product reference or calling `signal.update` with a new value notifies dependents. `markForCheck()` marks an OnPush view and ancestors for consideration; it is not required for ordinary signal updates and doesn't synchronously run a check. `detach()` removes a view until reattached: useful in specialized performance work, not a routine fix. `OnPush` limits checks, not soundness: mutations may not notify a template depending on a derived value.

| Projection | Correctness requirement |
|---|---|
| `default` + Zone.js | Works with asynchronous triggers, but may check more than necessary |
| `OnPush` + mutable data | Prone to missed updates; strongly prefer immutable references or signals |
| events | Notify only when the update changes what should be rendered |
| signals | Read dependency graph decides who is notified |
| computed | Deduplicated derived value, memoized by dependencies and equality |
| effect | Side effect, runs outside pure derivation; not a replacement for computed |

**Trap and production consequence.** A template calling a method or creating a new array every render can be re-evaluated often; consider a computed value where the inputs are signals. Pure pipes can help, but measure, since `track` and reference stability already address many costs. Avoid using `ngOnChanges` as a proxy for whether an update was checked. User events do not imply that every OnPush subtree should rerender; state and references still matter.

**Follow-up: is OnPush faster in every application?** It removes unnecessary checks, but can be slower to diagnose if mutable objects or manually triggered updates are inconsistent. Adopt it together with a state discipline and profiling. Signals can notify only consumers without checking unrelated views, but expensive computed reductions and effects that cause cascading writes can still make an update expensive. The component decision is not a blanket performance promise.

---

## Q10. What are signals, `computed`, and `effect` best used for?

**30-second answer.** A `signal` stores readable, writable state with explicit read notifications; `computed` derives a value from signals and caches it until dependencies change or an equality check accepts a new result; `effect` observes signal reads and schedules side effects. Use signals for synchronous state and derivations, computed for calculations, and effects only for deliberate external integration. Do not synchronize ordinary domain state through a web of effects.

```typescript
import { Component, computed, effect, signal } from '@angular/core';

@Component({
  selector: 'app-cart',
  template: `
    <p>Items: {{ count() }}</p>
    <p>Total: {{ total() }}</p>
    <button type="button" (click)="add()">Add item</button>
  `,
})
export class Cart {
  readonly prices = signal<number[]>([10, 20]);
  readonly count = computed(() => this.prices().length);
  readonly total = computed(() => this.prices().reduce((sum, price) => sum + price, 0));

  constructor() {
    effect(() => {
      // A real external notification makes this an appropriate effect.
      console.log(`Cart total is now ${this.total()}`);
    });
  }

  add() {
    this.prices.update(prices => [...prices, 15]);
  }
}
```

```text
prices signal --read--> total computed --read--> template and notification effect
     |
     +--read--> count computed --> template

Derivations read current signal values.
An effect is not the place to write another signal that mirrors total.
```

**Deep mechanics.** Signals notify subscribers when a signal's value updates and the signal's policy considers it changed. Default equality uses `Object.is` semantics as implemented for signals, so mutating an array in place and setting the **same** reference is not a new notification. Calling `update` with `[...items, newItem]` gives a new reference. `computed` is lazy on reads, tracks the reads made by its function, and can cache across repeated reads. Computed functions should be pure: no network, logging, DOM writes, or signal writes just to implement a derivation. Signals are synchronous reads, not automatic subscriptions to asynchronous HTTP or timer behavior.

**Effects and cleanup.** Effects can be created in an injection context and tied to its life. Consider what happens when dependencies change rapidly: some downstream work should be canceled or debounced. An effect's cleanup callback releases owned subscriptions or DOM hookups: it clears the previous registration before re-registering. That is resource synchronization, not a way to make an effect mutate domain state. Non-signal APIs can also notify Angular. Receiving a value from HTTP does not make it a signal automatically, and change-detection mode still matters.

**Trap and production consequence.** Avoid an effect that `set`s another signal derived from its input. That creates order-dependent cascades and an opportunity for loops. `computed` expresses the relation without imperative propagation. Reading an unrelated signal inside a computed or effect makes it an unintended dependency; make read/set relationships explicit instead of routinely suppressing hidden dependencies. Signal writing can notify consumers directly; Angular still schedules checks and updates rather than running them synchronously inside every setter. You can combine signals, OnPush, and immutable inputs to reduce work. Regular browser notifications in an effect may also need cleanup.

**Follow-up: can an effect initialize a value once from another signal?** If a writable state needs to derive its initial value from a source signal and reset whenever that source changes while remaining locally editable (for example, a selected row or default page size), modern Angular provides `linkedSignal` for that exact pattern. Using an `effect()` that manually tracks “have I initialized yet” is fragile across resets and source changes. Also consider whether a separate mutable copy should exist at all.

---

## Q11. How do zoneless apps know when to check?

**30-second answer.** Zone.js can patch browser scheduling so many events and asynchronous callbacks trigger change detection. Zoneless change detection instead depends on Angular APIs notifying the framework that state may have changed. With the feature enabled, updates through a signal read by a template, `markForCheck`, bound host/template events, component input updates through appropriate APIs, and similar Angular operations are notifications; asynchronous arrival by itself is not one. Version-sensitive: Angular v20 offers `provideZonelessChangeDetection()` for an explicitly opted-in application. Current official documentation says zoneless is the default in v21+; in that case, it's not necessary to call the v20 opt-in provider.

```typescript
import { bootstrapApplication, provideZonelessChangeDetection } from '@angular/core';
import { App } from './app';

// For an Angular v20 application opting in; verify the project's actual version.
bootstrapApplication(App, {
  providers: [provideZonelessChangeDetection()],
});
```

```text
(click) on an Angular template
  Angular event binding schedules relevant checks

setTimeout(() => this.items.push(...), 100)
  only a setTimeout callback
  no signal write, no Angular API notification -> rendering may not update

setTimeout(() => this.items.update(items => [...items, newItem]), 100)
  signal write -> notify template view

DOM event via outside non-Angular widget
  state updated imperatively without a bound event or signal -> no guaranteed notification
  expose the update through an Angular-compatible boundary
```

**Deep mechanics.** Outside Angular's template/event APIs, DOM listeners, third-party controls, browser events, and async state owners have to use a signal or another supported notification path captured in the right component/injection context. Writes in an effect to a signal a component reads are asynchronous notifications, but they need a coherent, non-cyclic architecture. A template event handler may schedule checks without making all state updates magically happen. Rendering timing is also affected by ensuring asynchronous tasks return to the correct context; a notification schedules, it does not synchronously complete the write to the DOM.

**Trap and production consequence.** Removing Zone.js reduces the need to intercept many asynchronous operations and can make change detection more deterministic; it does not make every asynchronous domain bug disappear. Don't treat an “external notification missing” bug as proof it can't be solved with a signal; test the actual update path. Common interview follow-up: if someone mutates a component array in a promise handler, default Zone.js may trigger a check, but OnPush still requires proper state/reference discipline. Zoneless exposes the absence of a notification more obviously.

**Follow-up: is a signal always observable across workers?** No. A worker exchanges structured-cloneable or transferable values through messages; receiving a message on the main thread and writing a signal is the boundary. Worker state is not a shared main-thread signal.

---

## Q12. How should a production Angular application be tested?

**30-second answer.** Test behavior at the level that gives confidence: pure functions and business rules normally get fast unit tests, components get TestBed tests for meaningful interaction/rendering paths, HTTP integration gets `HttpTestingController`, and critical journeys get end-to-end coverage. A test should query user-visible behavior, vary important inputs, and assert accessible/observable outcomes, not every private method or implementation detail.

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { By } from '@angular/platform-browser';
import { ProductCard } from './product-card';

describe('ProductCard', () => {
  let fixture: ComponentFixture<ProductCard>;
  let component: ProductCard;

  beforeEach(async () => {
    await TestBed.configureTestingModule({ imports: [ProductCard] }).compileComponents();
    fixture = TestBed.createComponent(ProductCard);
    component = fixture.componentInstance;
    fixture.componentRef.setInput('product', { id: 1, title: 'Notebook', price: 100 });
    fixture.detectChanges();
  });

  it('displays the supplied product', () => {
    const heading = fixture.nativeElement.querySelector('h3') as HTMLElement;
    expect(heading.textContent).toContain('Notebook');
    expect(component.product().id).toBe(1);
  });

  it('formats a supplied product price in cents', () => {
    fixture.componentRef.setInput('product', { id: 2, title: 'Pen', price: 150 });
    fixture.detectChanges();
    expect(fixture.nativeElement.textContent).toContain('150');
  });
});
```

**Deep mechanics.** `TestBed` creates an injector/component context. Providers can be replaced at an explicit seam, and fixture change detection runs independently of browser scheduling. For a component taking a service, an isolated test can instead assert items are rendered from a test double with the fake service's promise-returning method. A service using HttpClient is tested with `provideHttpClient(withInterceptors([...]))` before `provideHttpClientTesting()` and `inject(HttpTestingController)`. The test should match requests and flush or fail each expected one in final assertions so unhandled requests are caught. For async code using Zone.js timers, `fakeAsync` and `tick` can make scheduling deterministic; they are not a replacement for tests of real HTTP behavior. If the app is zoneless, use compatible async test helpers rather than copying a fakeAsync template blindly.

**Trap and production consequence.** `fixture.componentRef.setInput` changes inputs through a supported path; directly assigning an input's backing value is not equivalent. A component with a required input should receive a valid fixture; queries with optional content need an actual conditional branch to test their transitions, including accessible error/focus behavior. Tests can have nondeterministic races if `waitForAsync` returns early or state updates happen inside attributes. Split an end-to-end check into failure diagnostics rather than relying on sleeps. If a test checks the label text of every private constant, it will break on harmless renames while missing broken behavior. Keep both technical and product risk in mind, including keyboard and focus interactions.

**Follow-up: what should a service test fake?** The dependency's contract at a useful seam—for example, an API client or repository returning a controlled observable, or HTTP at the transport seam when the service's HTTP mapping and exception handling are the objects under test. Avoid mocking a whole framework. For a service with caching or race handling, explicitly test repeated calls, error recovery, and stale response behavior because those are the stateful risks a happy-path mock misses.

---

## Chapter recap: the six rules that earn follow-up marks

1. Component ownership is explicit: data down, events up; a shared mutable service is a deliberate design choice.
2. Dependency injection scope determines identity and lifetime. A provider override is a new object, not a magic alias.
3. Routing addresses navigation and UX; server-side checks enforce authorization. Parameter changes affect reused components.
4. A template tracks stable identities. Immutable references and signals make the state relationship visible to Angular.
5. Signals are for state and derived values; effects are for integration. Change detection notifies subscribers and schedules updates instead of promising a universal rerender sequence.
6. Tests belong at the risky seams: business rules, user behavior, async failure paths, and the boundaries around unreliable systems.

For framework-specific HTTP, RxJS, error handling, and testing drills, continue to [Angular RxJS, HTTP, and production](./05-Angular-RxJS-HTTP-and-Production.md). For web-platform security and performance, continue to [frontend production topics](./07-Performance-Security-and-Accessibility.md).
