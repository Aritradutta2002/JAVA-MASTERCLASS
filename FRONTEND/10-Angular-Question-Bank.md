# 10 · Angular Interview Question Bank: 20 High-Yield Answers

> **Level:** Intermediate → Senior  
> **Interview Frequency:** ★★★★★  
> **Prerequisites:** [Angular core and reactivity](./04-Angular-Core-and-Reactivity.md), [Angular RxJS, HTTP, and production](./05-Angular-RxJS-HTTP-and-Production.md)  
> **Last Updated:** 2026

This bank adds **20 Angular questions** that go beyond the 24 Angular deep dives in Chapters 04–05. It focuses on component API design, template mechanics, advanced forms, routing, async resources, DI patterns, SSR/hydration, testing, dynamic rendering, accessibility, errors, security, uploads, performance, architecture, and migration.

The answers track current `angular.dev` guidance, including modern standalone APIs, signals, `provideZonelessChangeDetection()`, the fetch-first `HttpClient`, and route-level SSR render modes. Angular moves quickly: **verify exact defaults and stability against the exact Angular version in the job description or project**. Where behavior is version-sensitive, the answer names the boundary instead of presenting an old heuristic as a universal rule.

## How to answer these questions

Use the same structure every time:

1. **Rule** — state the invariant in one or two sentences.
2. **Mechanism** — explain what Angular, the DI injector, the router, or the DOM actually does.
3. **Example** — show a small API or template that makes the distinction concrete.
4. **Boundary** — name SSR, zoneless, version, lifecycle, or accessibility constraints.
5. **Production consequence** — describe the failure mode, leak, or trade-off this prevents.

## Interview map

- [Q1–Q5: templates, styles, component APIs, and reactive effects](#q1-what-are-the-differences-between-components-directives-and-pipes-and-when-do-you-write-a-custom-directive)
- [Q6–Q10: forms, routing, resources, DI, and cleanup](#q6-how-do-you-build-a-typed-dynamic-reactive-form-with-async-validation)
- [Q11–Q15: SSR, testing, dynamic views, accessibility, and errors](#q11-how-do-angular-ssr-render-modes-and-hydration-work-together)
- [Q16–Q20: XSRF, uploads, images, architecture, and migration](#q16-how-does-angular-httpclient-protect-against-xsrfcsrf-and-what-are-its-limits)

---

## Q1. What are the differences between components, directives, and pipes, and when do you write a custom directive?

**30-second answer.** A **component** is a directive with its own template/view, usually owning a region of UI. A **directive** attaches reusable behavior to an existing element, attribute, or structural template without creating a new component view. A **pipe** transforms a value for display in a template and is pure by default. Write a custom directive when DOM behavior or accessibility interaction should be reusable across templates; use **host directives** to compose behavior instead of inheriting from a base class.

```typescript
import { Directive, signal } from '@angular/core';

@Directive({
  selector: '[appDisclosure]',
  host: {
    '[attr.aria-expanded]': 'open()',
    '[class.is-open]': 'open()',
    '(click)': 'toggle()',
  },
})
export class DisclosureDirective {
  readonly open = signal(false);

  toggle() {
    this.open.update((value) => !value);
  }
}
```

Host directives let a directive compose other directives and expose only the inputs and outputs it wants callers to use:

```typescript
@Directive({ selector: '[appTooltip]' })
export class TooltipDirective {
  readonly text = input.required<string>();
  readonly shown = output<void>();
}

@Directive({
  selector: 'button[appHelpButton]',
  hostDirectives: [
    {
      directive: TooltipDirective,
      inputs: ['text'],
      outputs: ['shown'],
    },
  ],
})
export class HelpButtonDirective {}
```

**Deep mechanics.** Angular compiles templates into view instructions. Component selectors create a host element and a view with their own template, styles, queries, and change-detection boundary. Attribute directives are matched on existing elements and can use the `host` metadata object for property, attribute, class, style, and event bindings. Structural directives are shorthand for an `<ng-template>`; for example, a directive selector like `[appIf]` usually pairs with `TemplateRef` and `ViewContainerRef` to create or clear an embedded view. Modern Angular prefers `@if`/`@for`, so write structural directives mainly for custom template APIs.

Pipes are template transformation functions with a name; Angular caches pure pipe results until an input reference or argument changes. A pure pipe must be deterministic and side-effect free. A custom directive is appropriate for repeated DOM behavior — focus management, disclosure state, drag handles, keyboard interaction, instrumented hosts — not for business workflows. `host` metadata is preferred over legacy `@HostBinding`/`@HostListener` decorators, and `Renderer2` (or host bindings) is safer than reaching into `ElementRef.nativeElement` directly, especially for SSR and DOM-abstraction reasons. Standalone is the default for modern components, directives, and pipes; older code may still declare `standalone: false` or belong to an `NgModule`.

**Trap and production consequence.** Reaching into `nativeElement` and manipulating arbitrary children creates fragile selectors, bypasses Angular bindings, and can run on the server where no DOM exists. Do not build a `TooltipDirective` as a giant base class that every component inherits; host directives compose behavior without a fragile inheritance chain, and callers only see inputs/outputs you explicitly expose. A directive that mutates `aria-*` state must also implement the keyboard behavior and focus rules of the widget it describes — adding ARIA attributes without behavior is worse than using native elements. On SSR, guard browser-only DOM access and prefer after-render hooks for measurements.

**Follow-up: why choose a host directive instead of a base class?** Angular class inheritance couples constructors and internal members, and a component can inherit from only one base class. Host directives allow multiple behaviors to be attached independently, expose a narrow public API, and compose across components and other directives. The trade-off is that consumers must know which inputs/outputs were exposed.

---

## Q2. How do ng-template, ng-container, ng-content, and NgTemplateOutlet differ?

**30-second answer.** `<ng-template>` defines a template that does **not** render by default. `<ng-container>` groups markup without creating an extra DOM element. `<ng-content>` is a **projection slot** where a parent supplies content to a child component. `NgTemplateOutlet` renders a `TemplateRef` dynamically and can pass a context object to `let-` variables. Projection passes parent-owned DOM into a child; `NgTemplateOutlet` instantiates a template with explicit context.

```html
<!-- card.component.html -->
<section class="card">
  <header>
    <ng-content select="[card-title]">Untitled</ng-content>
  </header>
  <div class="card-body">
    <ng-content select="card-body">No content provided.</ng-content>
  </div>
</section>
```

```html
<app-card>
  <h2 card-title>Deployment complete</h2>
  <card-body>Version 42 is live in all regions.</card-body>
</app-card>
```

Template outlet with a context object:

```typescript
import { Component } from '@angular/core';
import { NgTemplateOutlet } from '@angular/common';

@Component({
  selector: 'app-user-list',
  imports: [NgTemplateOutlet],
  template: `
    <ng-container
      [ngTemplateOutlet]="row"
      [ngTemplateOutletContext]="{ $implicit: user, role: 'admin' }"
    />
    <ng-template #row let-user let-role="role">
      <p>{{ user.name }} — {{ role }}</p>
    </ng-template>
  `,
})
export class UserListComponent {
  readonly user = { name: 'Asha' };
}
```

`$implicit` becomes the default `let-user`; named keys use `let-role="role"`. The outlet needs an import in a standalone component.

**Deep mechanics.** `<ng-template>` is compiled as an embedded view definition; Angular only instantiates it when a structural directive, `NgTemplateOutlet`, or a dynamic view API asks for it. `<ng-container>` is a logical grouping node: it can carry structural directives or outlet bindings without introducing a wrapper element that would break flex, grid, table, or list semantics. `<ng-content select="...">` matches projected nodes by element name, attribute, class, or other CSS-like selector; content that matches no selector is dropped unless there is a catch-all `<ng-content>`. Current Angular docs also support fallback content inside an empty `<ng-content>` placeholder. Content projection is not a runtime callback: projected nodes are created by the parent view and retain the parent's binding and DI context, while the child queries them with `contentChild`/`contentChildren`.

`NgTemplateOutlet` creates an embedded view from a `TemplateRef`, optionally with `ngTemplateOutletContext` and an injector. Context keys become local template variables. That makes it useful for table cell templates, reusable list layouts, and passing a template from a parent into a child (`contentChild(TemplateRef)` or a named template query).

**Trap and production consequence.** Wrapping everything in `<div>` creates extra DOM nodes and can break layout and ARIA relationships; prefer `<ng-container>` for grouping. A common bug is assuming `<ng-template>` content is visible or that projected content can see the child's component properties — it cannot; use context or inputs. Styling projected content from the child is also easy to get wrong with emulated encapsulation, so style the parent's content in the parent/global theme or use CSS custom properties. Avoid querying arbitrary DOM inside a child instead of defining explicit slots and templates; it couples views and breaks when the parent changes its markup. When rendering large lists through templates, track row identity properly and avoid creating a new template context object on every change if it causes unnecessary view checks.

**Follow-up: how do you pass a custom template from a parent to a child?** Put an `<ng-template>` in the parent, obtain it with `contentChild(TemplateRef)` or a template reference query, and render it in the child via `NgTemplateOutlet` with a context. This keeps the template's lexical binding context with the parent while letting the child decide where and when to instantiate it.

---

## Q3. What are Angular's view encapsulation modes, and how do component styles leak?

**30-second answer.** `ViewEncapsulation.Emulated` is Angular's default: it adds unique attributes to a component's template elements and scopes its selectors with those attributes, emulating style isolation without Shadow DOM. `ViewEncapsulation.ShadowDom` attaches a real shadow root, giving native style encapsulation plus real Shadow DOM semantics for events, slots, and DevTools. `ViewEncapsulation.None` makes the component's styles global. `:host` targets the component host element; `::ng-deep` disables encapsulation after that point in the selector and is strongly discouraged for new code.

```typescript
import { Component, ViewEncapsulation } from '@angular/core';

@Component({
  selector: 'app-banner',
  styles: `
    :host {
      display: block;
      --banner-accent: #2563eb;
    }
    :host(.is-warning) .title {
      color: #b45309;
    }
    .title {
      color: var(--banner-accent);
    }
  `,
  template: `<h2 class="title">Release ready</h2>`,
  encapsulation: ViewEncapsulation.Emulated, // default
})
export class BannerComponent {}
```

For a native shadow root:

```typescript
@Component({
  selector: 'app-shadow-banner',
  template: `<slot name="title">Default title</slot>`,
  styles: `:host { display: block; } ::slotted(h2) { margin: 0; }`,
  encapsulation: ViewEncapsulation.ShadowDom,
})
export class ShadowBannerComponent {}
```

**Deep mechanics.** In emulated mode, Angular's compiler rewrites selectors inside component styles to include a generated host attribute, and adds that attribute to elements in the component's own template. Global stylesheets can still style elements inside the component because they are not scoped by Angular; emulation prevents component styles from leaking **out** more than global styles from leaking **in**. Child components' internal templates are not matched by the parent's scoped selectors. `:host`, `:host(.class)`, and `:host-context()` are supported in emulated mode; modern browsers deprecated native `:host-context()`, but Angular's compiler provides support for compatibility.

`ShadowDom` renders the component template into a shadow tree attached to the host. Internal CSS cannot escape and outside selectors cannot enter except inherited properties, CSS custom properties, `::part()`, or slotted content. It changes event propagation (retargeting at the shadow boundary), `<slot>` projection, focus delegation, and how testing tools and DevTools inspect DOM. `None` registers styles globally, so names must be uniquely scoped or they collide with the entire app. The Angular compiler also documents an experimental isolated shadow DOM mode; treat it as version-sensitive rather than assuming it is production-stable in every release.

**Trap and production consequence.** `::ng-deep` is almost always a design-system escape hatch, not a component strategy. Writing `.card ::ng-deep .mat-button` without a `:host` scope can affect the whole application; scoping it as `:host ::ng-deep ...` limits the blast radius but still depends on another component's internal DOM. Prefer CSS custom properties for theming because they inherit through component and shadow boundaries; expose deliberate `::part()` hooks or CSS variables from a design system. `ViewEncapsulation.None` plus global class names leads to cascade conflicts as the app grows. With `ShadowDom`, dialogs/overlays rendered outside the host may not receive component styles; test focus, events, and slots carefully, especially with SSR hydration and third-party widgets.

**Follow-up: how do you theme a component library without piercing styles?** Define semantic design tokens as CSS custom properties on `:root` or a theme container, consume them inside components, and expose a small documented surface (`:host`, custom properties, `::part()` for Shadow DOM). Changing a theme then changes variable values rather than reaching into another component's DOM.

---

## Q4. How do signal inputs, outputs, models, and queries improve component APIs?

**30-second answer.** Modern Angular component APIs are signals: `input()` creates a read-only input signal with defaults, required inputs, transforms, and aliases; `output()` creates a typed output emitter; `model()` creates a writable signal that is both an input and an output for two-way binding; `viewChild()`/`contentChild()` return signals that update when views or projected content change. They reduce lifecycle boilerplate and let computed values, templates, and effects track dependencies directly.

```typescript
import {
  Component,
  ElementRef,
  computed,
  input,
  model,
  output,
  viewChild,
  booleanAttribute,
} from '@angular/core';

export interface User {
  id: string;
  name: string;
  email: string;
}

@Component({
  selector: 'app-user-card',
  template: `
    <input
      #nameInput
      [value]="title()"
      (input)="title.set($any($event.target).value)"
      aria-label="Display name"
    />
    <h2>{{ user().name }} — {{ displayTitle() }}</h2>
    <button type="button" (click)="saved.emit(title())">Save</button>
  `,
})
export class UserCardComponent {
  readonly user = input.required<User>();
  readonly compact = input(false, { transform: booleanAttribute });
  readonly title = model('');
  readonly saved = output<string>();
  readonly nameInput = viewChild.required<ElementRef<HTMLInputElement>>('nameInput');
  readonly displayTitle = computed(() =>
    this.compact() ? this.title().trim() : this.title().trim() || 'Untitled',
  );

  focusName() {
    this.nameInput().nativeElement.focus();
  }
}
```

Parent usage with a signal for the two-way model input:

```html
<app-user-card
  [user]="user"
  [(title)]="title"
  (saved)="persist($event)"
/>
```

**Deep mechanics.** `input()` returns an `InputSignal`; reading it establishes a reactive dependency, and writing it is a compile error. `input.required<T>()` throws at runtime when a caller omits the input. A transform must be a pure, statically analyzable function that runs when the bound value is written; Angular ships helpers such as `booleanAttribute` and `numberAttribute`, and aliases let the template name differ from the class member. Transforms apply to the incoming value and should handle `undefined` when the input is optional.

`output()` returns an `OutputEmitterRef<T>`: call `.emit(value)`; callers bind `(saved)="..."`, and programmatic consumers can `.subscribe()`, with Angular cleaning up output subscriptions when the component/directive is destroyed. `model()` creates an input plus an output named `<name>Change`; updating the model signal in the child propagates the value to `[(...)]` in the parent. Keep `model()` for genuinely two-way editor APIs; one-way inputs plus outputs make data flow clearer for most components.

Signal queries (`viewChild`, `viewChild.required`, `viewChildren`, `contentChild`, `contentChildren`) return signals that update as the view or projected content changes, so `@if` toggling a queried element updates the query without manual lifecycle synchronization. They are populated after the view renders; reading a query in a context before its view is available, or in an unsafe template expression, should be guarded with conditional rendering or an after-render hook. `contentChild` queries projected content supplied by the parent; `viewChild` queries the component's own template.

**Trap and production consequence.** Do not treat an `input()` signal as mutable state: copy it into local state with `linkedSignal()` when local edits must reset on a new input, or use `computed()` for pure derivation. Do not derive data with `effect()` when a `computed()` expresses it; effects are for external side effects and can create extra change-detection cycles. Signal queries can be `undefined`; `.required()` removes the undefined type but throws if the element is absent, which is appropriate only when the element must exist in every render branch. Watch lifecycle timing when migrating decorator queries/inputs: required inputs become validation errors at runtime, transform functions change bound values, and output subscriptions differ from `EventEmitter`. SSR must not read queries or DOM before the view exists.

**Follow-up: when should you use `input()` + `output()` versus `model()`?** Use one-way input plus output for commands and notifications, especially when the child should request a change and the parent remains the owner of state. Use `model()` only for a natural two-way contract such as a toggle, slider, or editable field value where both sides expect synchronized writes.

---

## Q5. How do effect, untracked, cleanup, and afterRenderEffect differ?

**30-second answer.** `effect()` registers a reactive side effect that tracks signals read synchronously during its run, reruns when they change, and is destroyed with its injector. Its `onCleanup` callback runs before the next run and at destruction. `untracked()` reads a signal without creating a dependency. `afterRenderEffect()` runs **after rendering, browser-only**, in ordered DOM phases (`earlyRead`, `write`, `mixedReadWrite`, `read`) so layout reads and writes can be batched without thrashing. Use `computed()` for derived values and after-render effects for DOM measurement or third-party widget integration.

```typescript
import {
  Component,
  ElementRef,
  afterRenderEffect,
  effect,
  signal,
  untracked,
  viewChild,
} from '@angular/core';

@Component({
  selector: 'app-log-panel',
  template: `
    <div #panel class="panel">
      <p>Latest entry: {{ entryId() }}</p>
    </div>
  `,
})
export class LogPanelComponent {
  readonly entryId = signal(1);
  readonly debugCount = signal(0);
  private readonly panel = viewChild.required<ElementRef<HTMLDivElement>>('panel');

  constructor() {
    effect((onCleanup) => {
      const id = this.entryId(); // Tracked dependency.
      const count = untracked(this.debugCount); // Read without tracking.
      const timer = setTimeout(() => {
        console.log(`loaded ${id} with debug counter ${count}`);
      }, 500);

      onCleanup(() => clearTimeout(timer));
    });

    afterRenderEffect({
      earlyRead: () => this.panel().nativeElement.scrollHeight,
      write: (height) => {
        if (height() > 400) {
          this.panel().nativeElement.scrollTop = height();
        }
      },
    });
  }
}
```

**Deep mechanics.** Effects are scheduled as part of change detection, not executed synchronously at the setter call. Dependency tracking happens only for signals read synchronously before the callback suspends or returns; reads inside a `setTimeout`, `await`, or callback are not tracked. The cleanup function is how you cancel timers, subscriptions, abort controllers, or DOM listeners from a previous run. `untracked(fn)` runs `fn` while temporarily disabling dependency capture; it is useful for incidental logging or reading a non-reactive counter, not for hiding real dependencies.

`afterRenderEffect` is a separate primitive from a normal effect. It runs only in the browser, runs at least once, and can declare phase callbacks. `earlyRead` measures the DOM without writing; its return value is passed as a signal to `write`, which writes without reading layout; `mixedReadWrite` is a last resort; `read` measures after writes. Effects in the same phase run in registration order. `afterNextRender()` is the one-shot counterpart for browser-only work after the next render, such as initializing a chart or reading a canvas size once. Neither should run on the server, and they are not guaranteed to run after hydration has completed, so coordinate with SSR hydration when manipulating pre-rendered DOM.

**Trap and production consequence.** The biggest anti-pattern is using `effect()` to synchronize one signal into another (`effect(() => other.set(source()))`), which causes extra change-detection cycles, feedback loops, and hard-to-trace dependencies; use `computed()` or `linkedSignal()`. The second is measuring and writing layout in an effect or resize loop, causing forced reflows and jank; use `afterRenderEffect` read/write phases or `ResizeObserver`. Forgetting `onCleanup` leaks timers, subscriptions, and event listeners, especially when the effect reruns on every keystroke. Effects do not see signal reads after `await`, so an async effect must own its cancellation and may need a guard to ignore stale completions. Do not read `debugCount` inside the tracked path of the timer effect if changing it should not rerun the effect.

**Follow-up: when is `afterNextRender` better than `afterRenderEffect`?** Use `afterNextRender` for one-time setup that depends on the next browser render, such as focusing an initial element or initializing a canvas. Use `afterRenderEffect` when DOM work must rerun reactively as signals change, and use a plain `effect` when the side effect has nothing to do with DOM rendering, such as logging, synchronizing to storage, or triggering analytics.

---

## Q6. How do you build a typed, dynamic reactive form with async validation?

**30-second answer.** Build an explicit `FormGroup`/`FormArray`/`FormRecord` tree with the non-nullable `FormBuilder`, bind it with `ReactiveFormsModule`, and keep the model in TypeScript. Add sync validators for format rules and async validators for server checks; set `updateOn: 'blur'` or `'submit'` where per-keystroke network validation is wasteful. Use `value` for enabled-control values and `getRawValue()` when disabled controls must be submitted. `FormArray` handles repeating rows; `FormRecord` handles dynamic string keys.

```typescript
import { Component, inject } from '@angular/core';
import {
  AbstractControl,
  AsyncValidatorFn,
  FormBuilder,
  ReactiveFormsModule,
  ValidationErrors,
  Validators,
} from '@angular/forms';
import { map, of, catchError } from 'rxjs';
import { EmailApi } from './email-api';

@Component({
  selector: 'app-order-form',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <label for="email">Email</label>
      <input id="email" formControlName="email" />
      @if (form.controls.email.pending) { <span role="status">Checking…</span> }
      @if (form.controls.email.errors?.['emailTaken']) {
        <p role="alert">That email is already registered.</p>
      }

      <div formArrayName="lines">
        @for (line of lines.controls; track line) {
          <fieldset [formGroupName]="$index">
            <legend>Line {{ $index + 1 }}</legend>
            <input formControlName="sku" aria-label="SKU" />
            <input type="number" formControlName="qty" aria-label="Quantity" />
          </fieldset>
        }
      </div>

      <button type="button" (click)="addLine()">Add line</button>
      <button type="submit" [disabled]="form.invalid || form.pending">Save order</button>
    </form>
  `,
})
export class OrderFormComponent {
  private readonly fb = inject(FormBuilder).nonNullable;
  private readonly emailApi = inject(EmailApi);

  readonly lines = this.fb.array([this.newLine()]);

  readonly form = this.fb.group({
    email: this.fb.control('', {
      validators: [Validators.required, Validators.email],
      asyncValidators: [this.uniqueEmailValidator()],
      updateOn: 'blur',
    }),
    lines: this.lines,
  });

  private newLine() {
    return this.fb.group({
      sku: ['', Validators.required],
      qty: [1, [Validators.required, Validators.min(1)]],
    });
  }

  addLine() {
    this.lines.push(this.newLine());
  }

  private uniqueEmailValidator(): AsyncValidatorFn {
    return (control: AbstractControl<string>): ReturnType<AsyncValidatorFn> => {
      const email = control.value.trim();
      if (!email) return of(null);

      return this.emailApi.isTaken(email).pipe(
        map((taken): ValidationErrors | null => (taken ? { emailTaken: true } : null)),
        catchError(() => of({ emailCheckFailed: true })),
      );
    };
  }

  submit() {
    this.form.markAllAsTouched();
    if (this.form.invalid) return;

    const payload = this.form.getRawValue();
    // Send payload to the server; client validation is not authorization.
  }
}
```

The non-nullable builder lets TypeScript infer each control's value type from its initial value; in a larger form, name the row type (for example, a `LineForm` alias) so the component and service share one contract. The important part is that `form.value` and `form.getRawValue()` expose a typed shape.

**Deep mechanics.** Reactive forms are model-driven: controls hold values, validation status, errors, pristine/dirty, touched/untouched, and parent/child links. Validators run when the control's update strategy fires. Default `updateOn: 'change'` validates on every value change; `'blur'` waits until blur, and `'submit'` waits for the form submit event. Async validators return a `Promise` or `Observable` of `ValidationErrors | null`; while pending, the control status is `PENDING`, and a pending async validator should prevent submit or show checking state. Angular subscribes to the validator and manages invalidation as the control changes, but your HTTP call still costs a request, so use `updateOn` and server-side safeguards.

`FormGroup` requires the full shape for `setValue` and accepts partial updates with `patchValue`; `FormArray` supports `push`, `insert`, `removeAt`, `clear`; `FormRecord` is a group with dynamic string keys. `form.getRawValue()` includes disabled controls, which matters when a disabled toggle still contributes a value to a payload. Keep server errors separate: when a submit fails validation, map the error onto the specific control with `setErrors({ server: ... })` and clear it when the user edits or resubmits. Use `markAllAsTouched()` on failed submit so error messages appear without marking untouched fields invalid before interaction.

**Trap and production consequence.** Do not bind a huge nested form with `(ngModel)` and hope two-way binding covers validation and arrays; reactive forms keep the rules inspectable and testable. Avoid validating on every keystroke with a network call unless the UX truly needs it; it multiplies backend traffic, exposes partial input, and creates race conditions. Remember that `form.value` omits disabled controls while `getRawValue()` includes them, and that `setValue` requires every group key while `patchValue` does not. Client-side validation is UX, not security: the server must enforce the same rules and authorization. Never assign raw API error text to `innerHTML` in error messages; render it as text to avoid XSS. If a form is long-lived, clean up derived subscriptions in the component; prefer template bindings and signals over manual subscriptions where possible.

**Follow-up: when would you use `valueChanges` plus `debounceTime`/`switchMap` instead of an async validator?** Use that stream when the server call is a search or suggestion query whose results are not simply a boolean validity state, or when you need shared, cancellable request orchestration. Use an async validator when the result is a field validity error that belongs in the form model and must affect `form.invalid`/`pending`. Either way, cancel stale requests with `switchMap` or an `updateOn` policy and handle server errors explicitly.

---

## Q7. How do params, query params, resolvers, and CanMatch guards differ in Angular routing?

**30-second answer.** Route params (`/orders/:id`) identify a resource; query params (`?tab=shipping&page=2`) carry optional, shareable view state. Enabling `withComponentInputBinding()` lets the router bind params, query params, data, and resolver results directly to component inputs. A **resolver** preloads data before activation; a **guard** blocks or redirects navigation. `CanMatchFn` runs during route matching and can skip a route so another route is tried; `CanActivateFn` runs after a route matches and cancels the navigation if it returns false or a redirect URL.

```typescript
import { Routes, CanMatchFn, ResolveFn, Router, withComponentInputBinding } from '@angular/router';
import { inject } from '@angular/core';
import { AuthService, Order, OrderService } from './services';

export const orderResolver: ResolveFn<Order> = (route) => {
  const orders = inject(OrderService);
  return orders.getById(route.paramMap.get('id')!);
};

export const canViewOrders: CanMatchFn = () => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.can('orders:view') || router.parseUrl('/login');
};

export const routes: Routes = [
  {
    path: 'orders/:id',
    canMatch: [canViewOrders],
    resolve: { order: orderResolver },
    loadComponent: () => import('./order-page').then((m) => m.OrderPageComponent),
  },
];

// bootstrapApplication(App, {
//   providers: [provideRouter(routes, withComponentInputBinding())],
// });
```

```typescript
import { Component, computed, input } from '@angular/core';
import { Order } from './services';

@Component({ /* ... */ })
export class OrderPageComponent {
  readonly order = input.required<Order>(); // From resolver data key `order`.
  readonly tab = input('summary'); // From ?tab=...
  readonly title = computed(() => `${this.order().id} — ${this.tab()}`);
}
```

Inside a component that injects `Router` and `ActivatedRoute`, update a filter while preserving other query params:

```typescript
this.router.navigate([], {
  relativeTo: this.route,
  queryParams: { tab: 'shipping' },
  queryParamsHandling: 'merge',
  replaceUrl: true,
});
```

**Deep mechanics.** Angular reuses the same component instance when only route params or query params change, so reading `snapshot.params` once in a constructor/`ngOnInit` can go stale; input binding or the router's param/query-param observables keep the component updated. With `withComponentInputBinding()`, the router binds from query params, path/matrix parameters, static route data, and resolver data. When keys collide, resolver data wins over static data, path/matrix params, and query params; if a value disappears, the corresponding input is set to `undefined` so old state is not retained. Path and query parameters arrive as strings, so use an `input` transform or a resolver when you need a number/boolean/domain object.

A resolver runs before the target route activates, so the component can assume data is present, but it also delays navigation and needs loading/error UX if the request is slow. A route-level `providers` array creates a feature injector whose services live for that route subtree. `CanMatchFn` receives the route and URL segments and returns a boolean/redirect; returning `false` means the route is skipped during matching and Angular tries the next candidate. That is useful for role-specific route variants and avoiding loading a lazy chunk for unauthorized users. `CanActivateFn` runs on an already matched route and can cancel navigation with `false` or redirect with a `UrlTree`. Functional guards and resolvers run in an injection context, so `inject()` works synchronously.

**Trap and production consequence.** Guards are navigation UX, not security. A user can call APIs directly; the server must authorize every request, and protected data must not be embedded in a lazy chunk that is publicly downloadable. `CanMatchFn` returning `false` silently means "try another route" — if no fallback matches, the navigation fails, which may be less clear than returning a `UrlTree`. Avoid using resolvers for every optional widget; a blocking resolver prevents the shell from rendering, hides progressive loading, and makes error recovery harder. Use a resolver for required route data, and a component `resource()`/service request for data that can reload independently. Keep query-param updates shareable with `replaceUrl` for filter changes so the Back button is not polluted by every toggle, and use `queryParamsHandling: 'merge'` to preserve unrelated filters. Test direct deep links and in-app same-component param changes, not just navigation from the home page.

**Follow-up: resolver versus component-level loading with `resource()`?** Use a resolver when the route should not activate until its primary data exists and you want a route-level loading/error boundary. Use `resource()`/`httpResource()` when the component should render immediately, show skeleton/loading/error states, and react to input/query changes with automatic cancellation and reload. Mixing both for the same data creates duplicate requests and two sources of truth.

---

## Q8. When should you use resource() or httpResource() instead of manual RxJS?

**30-second answer.** `resource()` models a reactive async request as signals: its `params` computation supplies inputs, its `loader` receives `{ params, previous, abortSignal }`, and changing params aborts the outstanding load and starts a new one. It exposes `value`, `status`, `error`, `isLoading`, `reload()`, and related signals with states such as `idle`, `loading`, `reloading`, `error`, `resolved`, and `local`. `httpResource()` wraps that pattern around `HttpClient` for reactive GET requests, including interceptors, testing, response headers/status, and transfer cache. Use RxJS when you have an event stream or complex operator/cancellation orchestration rather than one request state tied to signals.

```typescript
import { Component, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { resource, httpResource } from '@angular/core';
import { firstValueFrom } from 'rxjs';
import { SearchResult, User } from './models';

@Component({ /* ... */ })
export class SearchPageComponent {
  readonly query = signal('angular');
  readonly userId = signal('42');

  private readonly http = inject(HttpClient);

  readonly results = resource({
    params: () => ({ q: this.query().trim() }),
    loader: async ({ params, abortSignal, previous }) => {
      if (!params.q) return [];
      const response = await fetch(
        `/api/search?q=${encodeURIComponent(params.q)}`,
        { signal: abortSignal },
      );
      if (!response.ok) throw new Error(`Search failed: ${response.status}`);
      return (await response.json()) as SearchResult[];
    },
  });

  readonly user = httpResource<User>(() => ({
    url: `/api/users/${this.userId()}`,
  }));

  readonly orders = httpResource<OrderSummary[]>(() => ({
    url: '/api/orders',
    params: { status: this.query() },
  }));

  reloadOrders() {
    this.orders.reload();
  }
}
```

```html
@if (user.isLoading()) {
  <p role="status">Loading profile…</p>
}
@if (user.error(); as error) {
  <p role="alert">Could not load profile: {{ error.message }}</p>
}
@if (user.hasValue()) {
  <h1>{{ user.value()!.name }}</h1>
}
```

**Deep mechanics.** A resource is created in an injection context and tied to its injector/destroy lifecycle. The `params` function is reactive: when a signal it reads changes, the resource recomputes params, aborts the previous request using `abortSignal`, and starts a new load while retaining the previous value for `reloading`. `status` distinguishes initial `loading` from `reloading` with data, `error`, `resolved`, and `local` (a locally updated value); `isLoading()` is true for loading/reloading. `reload()` forces a new load (and returns a boolean indicating whether a reload started). The loader can be synchronous or return a Promise; throwing/rejecting puts the resource into `error` state and exposes the error in `.error()` rather than requiring the template to catch an exception.

`httpResource` is backed by `HttpClient`, so interceptors, auth headers, XSRF, `HttpTestingController`, and SSR transfer cache apply. It defaults to GET/JSON parsing, accepts a reactive URL string/function or a request object with headers/params/method/body, and exposes `statusCode`, `headers`, and `progress` signals; helper factories such as `httpResource.text()`, `.blob()`, and `.arrayBuffer()` change the parsed value type. For nontrivial cancellation/retry composition, RxJS pipes with `switchMap`, `retry`, `shareReplay`, and `toSignal` remain appropriate; resources and RxJS can be mixed, not replaced wholesale.

**Trap and production consequence.** `httpResource` is for queries/reads, not mutations like POST/PUT/DELETE; use `HttpClient` or an explicit command service for writes and invalidate/reload the affected resource afterward. In a custom `resource` loader, you must pass `abortSignal` to `fetch` (or another cancellable API); ignoring it lets stale responses race and waste bandwidth. Do not treat `value()` as always defined; check `isLoading()`/`error()`/`hasValue()` and render placeholder, error, and empty states. Do not fire a new request by setting a signal inside an effect; derive params from signals instead. Remember that lazy requests triggered from `@defer` blocks or templates can duplicate work if not owned by the component, and SSR request caching only transfers responses that are safe to reuse. On error, expose a recoverable retry action (`reload()`) and don't cache transient failures as valid data.

**Follow-up: how does `resource()` cancel stale requests?** When reactive params change, Angular aborts the prior `abortSignal` and ignores its result/error; a `fetch` or `HttpClient` request wired to that signal is cancelled, and the resource moves to the new request state. A loader that does not honor the signal cannot be cancelled externally, so the component must still guard against stale completions or use `httpResource`/`HttpClient` where Angular owns abort behavior.

---

## Q9. How do InjectionToken, multi providers, and provideAppInitializer work?

**30-second answer.** An `InjectionToken<T>` is a runtime key for a dependency that is not a class, commonly used for configuration objects, functions, and extension points. `multi: true` lets multiple providers contribute to one token, and injecting the token returns an array in registration order. `provideAppInitializer()` runs a function during application bootstrap in an injection context and waits for a returned Promise or Observable before initialization completes — useful for small, critical setup such as loading runtime config or registering adapters.

```typescript
import {
  Component,
  InjectionToken,
  Provider,
  Type,
  inject,
  provideAppInitializer,
} from '@angular/core';
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app.component';

export interface FlagAdapter {
  name: string;
  load(): Promise<void>;
}

export const APP_CONFIG = new InjectionToken<{ apiBaseUrl: string }>('APP_CONFIG');

export const FLAG_ADAPTERS = new InjectionToken<FlagAdapter[]>('FLAG_ADAPTERS');

export function provideFlagAdapter(adapter: Type<FlagAdapter>): Provider {
  return {
    provide: FLAG_ADAPTERS,
    useClass: adapter,
    multi: true,
  };
}

export const appConfig = {
  providers: [
    { provide: APP_CONFIG, useValue: { apiBaseUrl: '/api' } },
    provideFlagAdapter(LocalFlagAdapter),
    provideFlagAdapter(RemoteFlagAdapter),
    provideAppInitializer(() => {
      // The callback runs in an injection context.
      const adapters = inject(FLAG_ADAPTERS);
      const config = inject(APP_CONFIG);

      // Resolve before bootstrap completes; handle transient failures here.
      return Promise.all(adapters.map((adapter) => adapter.load())).then(
        () => undefined,
      );
    }),
  ],
};

bootstrapApplication(AppComponent, appConfig);
```

Another token shape uses a factory for a tree-shakable provider:

```typescript
export const API_URL = new InjectionToken<string>('API_URL', {
  providedIn: 'root',
  factory: () => 'https://api.example.com',
});
```

**Deep mechanics.** `InjectionToken` is a unique object at runtime; `new InjectionToken('label')` descriptions are for debugging, not lookup. TypeScript generics make the token type-safe at compile time, but the runtime key is token identity. A class provider (`useClass`), existing instance (`useExisting`), value (`useValue`), or factory (`useFactory` with optional `deps`) supplies the value. `providedIn: 'root'` + `factory` registers a tree-shakable provider in the root environment injector: the bundler can drop it if no one injects the token, and the injector creates it lazily on first use as a singleton within that injector.

`multi: true` stores multiple values under one token. Each provider contributes an element, and `inject(TOKEN)` returns the combined array. Multi providers are an extension-point pattern (adapters, formatters, plugins); if you forget `multi: true` on one registration, it can replace the array with a single value and break consumers. Keep registration order in mind when order affects behavior and avoid relying on undocumented merge order across different injectors.

`provideAppInitializer` runs before the application is considered initialized. Angular waits for the returned Promise/Observable, so blocking initialization delays first render and interactivity. Initializers run in an injection context, so `inject()` works directly; an observable initializer must complete, and it should be converted or designed accordingly (`firstValueFrom` for a single request). Prefer this function over the legacy `APP_INITIALIZER` multi-provider boilerplate in modern applications.

**Trap and production consequence.** An initializer that hangs on the network or rejects on a non-critical failure can prevent the whole app from bootstrapping. Wrap non-essential initialization with timeout/fallback handling, log the failure, and let the app render a degraded state; don't use initializers for every API call just to avoid loading states. Do not use tokens as string keys or rely on class names for config; identity matters and duplicate tokens with the same description are different keys. For values that differ between server and browser (platform config, window/document access), use factories with `inject(PLATFORM_ID)`/`isPlatformBrowser` or provide values in the appropriate app config. In tests, override tokens with small fakes; because initializers run during bootstrap, a test setup may need to provide a safe initializer or disable/mock the real one.

**Follow-up: when should a service use a token factory instead of `providedIn: 'root'` on the class?** Use `@Injectable({ providedIn: 'root' })` for a class with no runtime configuration or environment variant. Use a token/factory when the consumed type is an interface/function, when selection depends on platform/config at runtime, or when multiple implementations must be swapped in tests or feature modules. Keep the public injection contract close to the consumer and document its lifetime.

---

## Q10. How does inject() context work, and how should you manage cleanup with DestroyRef?

**30-second answer.** `inject()` works only inside an **injection context**: construction/field initialization of a DI-instantiated class, factory functions, functional guards/resolvers, `provideAppInitializer`, and code wrapped with `runInInjectionContext()`. It is not available in arbitrary timers or event callbacks. `DestroyRef` gives you `onDestroy()` for imperative cleanup (timers, listeners, subscriptions) tied to that injector; `takeUntilDestroyed()` automatically completes an RxJS subscription when the component/directive injector is destroyed, but outside an injection context you must pass a `DestroyRef`.

```typescript
import { Component, DestroyRef, PLATFORM_ID, inject, signal } from '@angular/core';
import { isPlatformBrowser } from '@angular/common';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { ClockService } from './clock.service';

@Component({
  selector: 'app-clock',
  template: `<p>{{ now() }}</p>`,
})
export class ClockComponent {
  private readonly destroyRef = inject(DestroyRef);
  private readonly platformId = inject(PLATFORM_ID);
  private readonly clock = inject(ClockService);
  readonly now = signal(Date.now());

  constructor() {
    // Guard browser-only work so the component can render on the server.
    if (isPlatformBrowser(this.platformId)) {
      const timer = setInterval(() => this.now.set(Date.now()), 1000);
      this.destroyRef.onDestroy(() => clearInterval(timer));

      const onResize = () => this.now.set(Date.now());
      window.addEventListener('resize', onResize);
      this.destroyRef.onDestroy(() => window.removeEventListener('resize', onResize));
    }

    // Constructor is an injection context, so no argument is required.
    this.clock.ticks$.pipe(takeUntilDestroyed()).subscribe((value) => {
      this.now.set(value);
    });
  }

  startManualStream() {
    // Method callback is outside the injection context; pass DestroyRef explicitly.
    this.clock.events$.pipe(takeUntilDestroyed(this.destroyRef)).subscribe((event) => {
      console.log(event);
    });
  }
}
```

For code that must resolve dependencies dynamically, keep an injector and run it in context:

```typescript
import {
  EnvironmentInjector,
  InjectionToken,
  inject,
  runInInjectionContext,
} from '@angular/core';

export const LOGGER = new InjectionToken<Logger>('LOGGER');

export class PluginHost {
  private readonly injector = inject(EnvironmentInjector);

  createLogger() {
    return runInInjectionContext(this.injector, () => inject(LOGGER));
  }
}
```

**Deep mechanics.** Angular maintains an active injector frame while constructing DI-managed objects, running provider factories, executing functional guards/resolvers, and invoking `provideAppInitializer` callbacks. Calling `inject()` without an active frame throws `NG0203` ("inject() must be called from an injection context"). Component/directive element injectors are created with the view and destroyed when the view is destroyed; `DestroyRef` is tied to that injector. Root services live for the application lifetime and their `DestroyRef.onDestroy` callbacks run at app teardown, so cleaning up a root service does not replace cleaning up per-component resources.

`DestroyRef.onDestroy(callback)` registers cleanup for timers, manual DOM listeners, WebSocket connections, observers, and subscriptions that aren't managed by Angular. `takeUntilDestroyed()` uses `DestroyRef` internally to emit completion on destroy, which unsubscribes from the source and tears down its chain. Effects registered with `effect()` are automatically destroyed with their injector and can register their own `onCleanup` callbacks. `resource()`/`httpResource()` also tie cancellation to their injector. For observables created in methods called later, pass `this.destroyRef` explicitly; for Promises/fetch, create an `AbortController` and abort it from `DestroyRef.onDestroy`, or wrap the operation in a cancellable Angular API.

**Trap and production consequence.** Memory leaks in Angular are rarely mysterious: an interval, `window`/`document` listener, `ResizeObserver`/`IntersectionObserver`, WebSocket, or long-lived service subscription without a teardown path keeps the component and its captured data alive. Calling `inject()` inside a `setTimeout`, `Promise.then`, or template callback throws at runtime; inject dependencies once and capture them in the closure, or explicitly use `runInInjectionContext` when dynamic lookup is genuinely needed (and ensure the injector is still alive). `takeUntilDestroyed()` called in a method without a `DestroyRef` fails in a non-injection context; make it a rule to pass `this.destroyRef` outside constructors. Avoid using a root service's `DestroyRef` as a substitute for component cleanup, and don't perform `window`/DOM work on the server — guard with `isPlatformBrowser` or keep it in browser-only lifecycle hooks.

**Follow-up: how do you cancel a fetch when the component is destroyed?** Create an `AbortController`, pass its signal to `fetch` (or the loader's `abortSignal` when using `resource()`), and register `destroyRef.onDestroy(() => controller.abort())`. Treat the abort error as expected cancellation, not as a UI failure. If the request is managed by `HttpClient`/`httpResource`, let Angular's cancellation or subscription teardown handle it instead of layering a second source of truth.

---

## Q11. How do Angular SSR render modes and hydration work together?

**30-second answer.** Angular SSR can choose a render mode per route in `app.routes.server.ts`: `RenderMode.Client` renders a client-side shell, `RenderMode.Prerender` generates static HTML at build time (SSG), and `RenderMode.Server` renders per request. Register them with `provideServerRendering(withRoutes(serverRoutes))`, and use `getPrerenderParams()` to enumerate dynamic prerender paths. On the client, `provideClientHydration()` reuses the server DOM instead of recreating it; `withEventReplay()` captures user events that occur before hydration completes. Server and client render output must be deterministic and consistent.

```typescript
// app.routes.server.ts
import { RenderMode, ServerRoute } from '@angular/ssr';
import { inject } from '@angular/core';
import { ProductService } from './product.service';

export const serverRoutes: ServerRoute[] = [
  {
    path: '',
    renderMode: RenderMode.Prerender,
  },
  {
    path: 'products/:id',
    renderMode: RenderMode.Prerender,
    async getPrerenderParams() {
      // inject() must run synchronously, before the first await.
      const products = inject(ProductService);
      const ids = await products.getIds();
      return ids.map((id) => ({ id }));
    },
  },
  {
    path: 'account/**',
    renderMode: RenderMode.Client,
  },
  {
    path: '**',
    renderMode: RenderMode.Server,
  },
];
```

```typescript
// app.config.server.ts
import { ApplicationConfig, mergeApplicationConfig } from '@angular/core';
import { provideServerRendering, withRoutes } from '@angular/ssr';
import { appConfig } from './app.config';
import { serverRoutes } from './app.routes.server';

export const serverConfig: ApplicationConfig = {
  providers: [
    provideServerRendering(withRoutes(serverRoutes)),
  ],
};

export const config = mergeApplicationConfig(appConfig, serverConfig);
```

```typescript
// app.config.ts (browser bootstrap)
import { ApplicationConfig } from '@angular/core';
import { provideClientHydration, withEventReplay } from '@angular/platform-browser';

export const appConfig: ApplicationConfig = {
  providers: [
    provideClientHydration(withEventReplay()),
  ],
};
```

The server-rendered app receives the same route configuration from `app.routes`; `app.routes.server.ts` controls how each path is rendered during SSR/prerender. Use `@defer`/incremental hydration and browser-only hooks where appropriate.

**Deep mechanics.** During server rendering, Angular runs the route, resolves data, serializes rendered HTML, and — in current Angular versions — can transfer HttpClient response cache to the client so hydration does not repeat those requests. `provideClientHydration()` reconciles the client's expected DOM with the existing server DOM: it walks matching nodes, attaches event listeners, and restores component state rather than throwing the HTML away. Current Angular v21 documentation lists DOM hydration, HttpClient response caching, and incremental hydration as default hydration features, and offers `withNoHttpTransferCache`, `withNoIncrementalHydration`, and `withEventReplay()` to configure behavior. Since these defaults change across major versions, verify the exact version used by the project. `withEventReplay()` buffers events such as clicks on server-rendered content until hydration attaches the listener.

Hydration breaks when the two renders diverge: `Date.now()`, `Math.random()`, browser timezone/locale differences, `localStorage`/media-query checks during initial render, reading auth state on the client only, direct DOM manipulation before hydration, invalid HTML that the browser repairs (nested interactive elements, malformed tables), or client-only `@if` branches that differ from the server. Angular reports hydration mismatches in development, and a mismatch can force a DOM rebuild, duplicate requests, flicker, or lost user input. TransferState/HttpClient transfer cache helps only when the data is deterministic and safe to serialize; never put secrets or user-specific data into transfer state for a shared/CDN-cached page.

**Trap and production consequence.** Do not disable SSR with a blanket `isPlatformBrowser` check to make a mismatch disappear; that defeats SEO/first paint and hides state bugs. Use deterministic initial state, `isPlatformBrowser` only around truly browser-only behavior, and `afterNextRender`/`afterRenderEffect` for DOM measurement or third-party widgets. `getPrerenderParams()` calls `inject()` before any await because the injection context is synchronous; awaiting first and then injecting fails. A prerendered page must not depend on per-user auth or the CDN may serve one user's HTML to another; choose `RenderMode.Client` for account-only screens or `RenderMode.Server` with correct caching headers for personalized pages. Hydrating highly dynamic pages without event replay can drop early clicks. SSR also adds server CPU/TTFB cost; prerender stable marketing/content routes and measure route-level caching instead of SSR-rendering everything.

**Follow-up: how do you choose a render mode for a new route?** Prerender public content that changes at deploy time (docs, marketing, catalog pages with known IDs) for the best cacheable TTFB. Use `Server` for SEO/public pages that need request-time data or personalization without sharing cached HTML. Use `Client` for authenticated dashboards or browser-only widgets where SEO is irrelevant and CSR avoids server cost. Then verify hydration, data freshness, and cache headers for that route.

---

## Q12. How do you test modern Angular components, routes, and HTTP?

**30-second answer.** Use `TestBed` with standalone `imports`, interact with the component through its inputs and user-visible DOM, and `await fixture.whenStable()` to let zoneless change detection and asynchronous work settle. Use `HttpTestingController` with `provideHttpClientTesting()` for HTTP, and `RouterTestingHarness` for routed components and navigation. In current Angular, `TestBed` uses zoneless change detection by default; add `provideZonelessChangeDetection()` when you want to force production-like behavior. Test behavior and outcomes, not private signals or implementation details.

```typescript
import { TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient } from '@angular/common/http';
import { provideHttpClientTesting, HttpTestingController } from '@angular/common/http/testing';
import { RouterTestingHarness } from '@angular/router/testing';
import { firstValueFrom } from 'rxjs';
import { ProfileComponent } from './profile.component';
import { OrderPageComponent } from './order-page.component';
import { OrderService } from './order.service';

it('saves a profile and shows confirmation', async () => {
  await TestBed.configureTestingModule({
    imports: [ProfileComponent],
    providers: [provideZonelessChangeDetection()],
  }).compileComponents();

  const fixture = TestBed.createComponent(ProfileComponent);
  await fixture.whenStable();

  fixture.componentRef.setInput('userId', '42');
  await fixture.whenStable();

  const button = fixture.nativeElement.querySelector('button') as HTMLButtonElement;
  button.click();
  await fixture.whenStable();

  expect(fixture.nativeElement.textContent).toContain('Saved');
});

it('loads order data through HTTP', async () => {
  TestBed.configureTestingModule({
    providers: [
      provideHttpClient(),
      provideHttpClientTesting(),
    ],
  });

  const http = TestBed.inject(HttpTestingController);
  const orders = TestBed.inject(OrderService);
  const orderPromise = firstValueFrom(orders.get('42'));

  const request = http.expectOne('/api/orders/42');
  expect(request.request.method).toBe('GET');
  request.flush({ id: '42', total: 120 });

  expect((await orderPromise).total).toBe(120);
  http.verify();
});

it('navigates to an order route', async () => {
  TestBed.configureTestingModule({
    providers: [provideRouter([
      { path: 'orders/:id', component: OrderPageComponent },
    ])],
  });

  const harness = await RouterTestingHarness.create();
  const component = await harness.navigateByUrl('/orders/42', OrderPageComponent);
  expect(component).toBeTruthy();
});
```

**Deep mechanics.** `TestBed` creates a testing module/injector for each test and destroys it afterward. Standalone components are imported like modules; child dependencies are resolved through `imports` and DI providers. Signals trigger zoneless change detection through Angular APIs, but DOM updates and async loader work are still scheduled; `whenStable()` returns a promise that resolves when the fixture and its pending tasks settle. In a zone-based app, `fixture.detectChanges()` plus `tick()`/`fakeAsync` may appear in older tests; in a zoneless app prefer awaiting stability and avoid relying on Zone.js patching. `componentRef.setInput()` sets signal inputs the way a parent would and marks the component dirty.

`HttpTestingController` lets you assert that a request was made, inspect method/URL/headers/body, and `flush()` a response or `error()` a failure. Include `provideHttpClient()` before `provideHttpClientTesting()` if you configure interceptors; `provideHttpClientTesting()` replaces the backend and must come after the real client features so interceptors are tested. `http.verify()` proves no unexpected dangling requests remain. `RouterTestingHarness` creates a root with a `RouterOutlet`, performs navigation, waits for completion, and can return the activated component; test guards/resolvers and route-bound inputs this way instead of instantiating routed components in isolation.

**Trap and production consequence.** Tests that assert private fields or call internal methods break during refactoring and miss user-visible regressions; query by role/label/text where practical and assert state in the DOM or output contract. Do not forget to await stabilization after clicking or changing a signal — tests become flaky when they assert before change detection runs. For HTTP, always flush/error every expected request and check `verify()`; unhandled requests indicate missing error-path coverage. Mock at the HTTP boundary or service boundary depending on what you are testing; mocking every child component produces a test that passes while the assembled page is broken. Critical flows — auth, checkout, upload, keyboard dialogs, deep links — need a small number of real-browser E2E tests because JSDOM/TestBed do not validate layout, real focus behavior, CSS, cookies, or browser navigation. Also test loading, empty, error, and retry states, not only the happy path.

**Follow-up: how do you test a `resource()` or `httpResource()`?** Provide the HTTP testing backend (or a fake loader for a plain `resource()`), trigger the signal/params change that starts the load, flush or resolve the loader, then await `whenStable()` and assert `value()`/`error()`/DOM state. Verify that a second params change cancels or ignores the first request, and test error and reload behavior explicitly.

---

## Q13. How do you create components dynamically in Angular, and how do you clean them up?

**30-second answer.** Use declarative `NgComponentOutlet` when a component type and its inputs are driven by configuration in a template. Use `ViewContainerRef.createComponent()` when code needs to create, configure, and destroy a component imperatively. In current Angular, pass typed `inputBinding()`, `twoWayBinding()`, and `outputBinding()` helpers in the `bindings` array instead of manually calling `setInput`/subscribing after creation. Destroy components with `ComponentRef.destroy()` or `ViewContainerRef.clear()`; Angular cleans up their views, injectors, and `output()` subscriptions when the component is destroyed.

```typescript
import {
  Component,
  ComponentRef,
  ViewContainerRef,
  inject,
  input,
  inputBinding,
  output,
  outputBinding,
  signal,
} from '@angular/core';

@Component({
  selector: 'app-editor',
  template: `
    <h2>{{ title() }}</h2>
    <button type="button" (click)="saved.emit('draft')">Save</button>
  `,
})
export class EditorComponent {
  readonly title = input.required<string>();
  readonly saved = output<string>();
}
```

```typescript
import { NgComponentOutlet } from '@angular/common';

@Component({
  selector: 'app-editor-host',
  imports: [NgComponentOutlet],
  template: `
    <ng-container
      [ngComponentOutlet]="editorType"
      [ngComponentOutletInputs]="{ title: title() }"
    />
  `,
})
export class DeclarativeHostComponent {
  readonly editorType = EditorComponent;
  readonly title = signal('Settings');
}
```

```typescript
@Component({
  selector: 'app-dialog-host',
  template: `<ng-container #anchor />`,
})
export class ProgrammaticHostComponent {
  private readonly vcr = inject(ViewContainerRef);
  private ref: ComponentRef<EditorComponent> | null = null;
  readonly title = signal('Edit profile');

  open() {
    this.close(); // Avoid stacking multiple instances.

    this.ref = this.vcr.createComponent(EditorComponent, {
      bindings: [
        inputBinding('title', () => this.title()),
        outputBinding<string>('saved', (value) => this.onSaved(value)),
      ],
      // Optional: elementInjector/environmentInjector/projectableNodes.
    });
  }

  close() {
    this.vcr.clear(); // Destroys all views created in this container.
    this.ref = null;
  }

  private onSaved(value: string) {
    console.log('saved', value);
  }
}
```

For simple cases, `NgComponentOutlet` also accepts `ngComponentOutletInjector`, `ngComponentOutletEnvironmentInjector`, `ngComponentOutletContent`, and exposes the created `componentInstance`. If you need to subscribe to outputs in an outlet-driven component, access the outlet's `componentInstance` property or prefer `createComponent()` with `outputBinding()` for a clearer contract.

**Deep mechanics.** `ViewContainerRef` is an anchor in a view where Angular can attach one or more embedded views or component host views. `createComponent()` instantiates the component in an injector context derived from the container (or custom injectors), creates its host element at the anchor, and returns a `ComponentRef` with `instance`, `setInput()`, `onDestroy()`, `changeDetectorRef`, and `destroy()`. The `bindings` helpers create live bindings: `inputBinding` takes a callback (including a signal getter) for the current input value, `twoWayBinding` links a writable signal to a model input, and `outputBinding` registers a listener for the output event. Angular's `output()` objects expose `.subscribe()`, and subscriptions created for a component's outputs are automatically cleaned up when the component is destroyed.

`NgComponentOutlet` is a directive that inserts the selected component's host view at its location. Passing a falsy component type clears the view and destroys the previous component. Inputs are updated through the inputs object; the outlet does not automatically wire arbitrary outputs into template event bindings, which is why imperative creation with `bindings` is often clearer when outputs and complex lifecycle matter. Both approaches render into Angular's view hierarchy, so change detection and sanitization still apply.

**Trap and production consequence.** Leaks happen when code creates components on every click/route and never destroys old refs. Always make ownership explicit: either a single host component owns the current ref and clears it before replacing, or `ViewContainerRef.clear()` clears the container on close. Do not manually remove the host DOM node with `nativeElement.remove()`; destroy the `ComponentRef`/view so Angular disposes bindings, subscriptions, and injectors. For modals, menus, tooltips, and overlays, prefer Angular CDK Overlay/Dialog rather than hand-rolling positioning, focus trapping, backdrop, scroll blocking, and cleanup — then compose your content component inside that service. Avoid legacy `ComponentFactoryResolver` patterns; use `createComponent` or `NgComponentOutlet`. On SSR, create dynamic UI in response to browser events rather than during the initial server pass unless the server output is deterministic. Validate every dynamic component type from a bounded allowlist rather than instantiating arbitrary classes.

**Follow-up: when should you inject a custom injector into a dynamically created component?** When the component needs a context-specific service instance (for example, a dialog receives a `DIALOG_DATA` token or route-level store) that is not available from the surrounding element injector. Provide a parent `Injector` or `EnvironmentInjector` via the create options/outlet inputs, and keep the lifetime clear: the component's destroy should tear down anything scoped to that context.

---

## Q14. How do you build accessible Angular widgets with the CDK?

**30-second answer.** Start with native HTML semantics and keyboard behavior, then add ARIA only where native elements cannot express the pattern. Angular CDK's `a11y` package supplies behavior primitives: `cdkTrapFocus` traps Tab focus inside an overlay, `cdkTrapFocusAutoCapture` moves initial focus into it, `LiveAnnouncer` updates a polite/assertive live region, `FocusMonitor` tracks whether focus came from keyboard/mouse/programmatic input, and `ListKeyManager` helps implement composite widgets. CDK Dialog/Overlay already coordinates modal focus, backdrop, escape handling, and focus restoration; test keyboard and screen-reader flows rather than relying on attributes alone.

```typescript
import { Component, inject, input } from '@angular/core';
import { A11yModule, LiveAnnouncer } from '@angular/cdk/a11y';

@Component({
  selector: 'app-confirm-dialog',
  imports: [A11yModule],
  template: `
    <div
      role="dialog"
      aria-modal="true"
      aria-labelledby="confirm-title"
      cdkTrapFocus
      [cdkTrapFocusAutoCapture]="true"
    >
      <h2 id="confirm-title">{{ title() }}</h2>
      <ng-content />
    </div>
  `,
})
export class ConfirmDialogComponent {
  readonly title = input.required<string>();
  private readonly announcer = inject(LiveAnnouncer);

  announceSaved(count: number) {
    void this.announcer.announce(`${count} items saved`, 'polite');
  }
}
```

For a custom listbox/combobox, manage keyboard focus deliberately instead of putting `tabindex="0"` on every option: keep one tab stop, track the active option, expose `aria-expanded`, `aria-controls`, `aria-activedescendant` or roving tabindex as appropriate, and handle Arrow keys, Home/End, Enter/Space, Escape, and typeahead. Native `<button>`, `<a href>`, `<input>`, `<select>`, and `<dialog>` solve many problems before CDK or custom ARIA are needed.

**Deep mechanics.** `cdkTrapFocus` listens for Tab/Shift+Tab within its host and redirects focus at the boundaries; with auto-capture it focuses the first tabbable element after initialization. It does not make the rest of the page inert by itself, lock background scroll, close on Escape, or restore focus to the trigger — those are responsibilities of the dialog/overlay composition (commonly handled by CDK Dialog/Overlay or a carefully built wrapper). `LiveAnnouncer` appends messages to an `aria-live` region created in the DOM so screen readers announce status changes without moving focus; `polite` waits for a pause, `assertive` interrupts. Repeated announcements should be concise and throttled/debounced to avoid chatter.

`FocusMonitor` reports focus origin (`keyboard`, `mouse`, `touch`, `program`, `null`) so you can show focus-visible styles for keyboard users while avoiding distracting outlines for mouse clicks (though native `:focus-visible` covers most CSS needs). `ListKeyManager`/`FocusKeyManager` implement active-item navigation for menus, listboxes, and toolbars. For overlays, CDK Overlay's position strategies, scroll strategies, backdrop, and focus trap integrate with the CDK Dialog patterns. Angular Material components build on these primitives; understand the underlying behavior before writing a bespoke dialog.

Accessibility attributes in Angular templates use standard bindings: `[attr.aria-expanded]="open()"`, `[attr.aria-controls]="panelId"`, `aria-describedby`, `aria-invalid`, and so on. Do not use `aria-hidden="true"` on a container that still contains focusable elements, and do not replace a button's click behavior with a click handler on a `<div>` without adding role, tabindex, keyboard activation, and focus styling.

**Trap and production consequence.** A modal that looks accessible but leaves focus in the background, has no Escape close, or returns focus to the wrong element fails keyboard and screen-reader users. Build focus restoration explicitly: remember the trigger, move focus into the dialog, trap it while open, and restore to the trigger on close (or the next logical element if the trigger disappeared). Hide background content from assistive technology/inert only while the dialog is open, lock body scroll if the dialog is modal, and make the backdrop/close behavior consistent. Avoid `role="dialog"` on a non-modal popover; use the right pattern. Automated axe checks catch only some issues (missing names, contrast, labels); they do not prove keyboard order, focus visibility, live-region timing, or screen-reader comprehension. Test with keyboard only, 200% zoom, reduced motion, high contrast, and at least one real screen reader.

**Follow-up: when should you use native `<dialog>` instead of CDK Dialog?** Use native `<dialog>` with `showModal()` when you want the browser's top layer, backdrop, escape handling, and built-in modal semantics with minimal overhead, while still managing focus restoration and verifying browser support/behavior for your app. Use CDK Dialog/Overlay when you need framework-integrated positioning, scroll strategies, custom containers/templates, focus trap utilities, and consistent behavior with Angular Material; either choice must verify focus, inert background, labeling, and escape/close behavior.

---

## Q15. How should an Angular app handle global and HTTP errors?

**30-second answer.** Handle expected errors locally with explicit UI states (loading/empty/error/retry); let Angular's `ErrorHandler` and global listeners capture unexpected UI/unhandled errors for redacted telemetry; handle HTTP errors at the service/interceptor/resource boundary where retry, refresh, or mapping is decided. Register `provideBrowserGlobalErrorListeners()` to forward browser `error` and `unhandledrejection` events to Angular's `ErrorHandler`, and override `ErrorHandler` for reporting. Never use global handlers as recovery; a global handler must not throw or create a reporting loop.

```typescript
import {
  ApplicationConfig,
  ErrorHandler,
  inject,
  provideBrowserGlobalErrorListeners,
} from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { Router } from '@angular/router';
import { TelemetryService } from './telemetry.service';
import { authInterceptor } from './auth.interceptor';

export class AppErrorHandler implements ErrorHandler {
  private readonly telemetry = inject(TelemetryService);
  private readonly router = inject(Router);

  handleError(error: unknown) {
    const normalized =
      error instanceof Error ? error : new Error(String(error));

    // Telemetry must be redacted, sampled, and non-throwing.
    this.telemetry.captureException(normalized, {
      route: this.router.url,
      // Do not attach tokens, passwords, query strings, or raw PII.
    });
    console.error('Unhandled application error', normalized);
  }
}

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    { provide: ErrorHandler, useClass: AppErrorHandler },
    provideHttpClient(withInterceptors([authInterceptor])),
  ],
};
```

For expected HTTP failures, keep them at the boundary:

```typescript
this.orders.get(id).pipe(
  catchError((error: unknown) => {
    if (error instanceof HttpErrorResponse && error.status === 404) {
      return of(null); // Render the "order not found" state.
    }
    return throwError(() => error);
  }),
);
```

Routing-level chunk failures need a recovery path as well:

```typescript
provideRouter(
  routes,
  withNavigationErrorHandler((event) => {
    // Detect lazy chunk load failures after a deployment and offer a reload,
    // with a cooldown so a genuinely missing deployment does not loop forever.
    console.error('Navigation failed', event.error);
  }),
);
```

**Deep mechanics.** Angular's `ErrorHandler` is invoked for uncaught errors in Angular work such as template rendering and event handling. `provideBrowserGlobalErrorListeners()` installs `window` listeners for `error` and `unhandledrejection` and forwards them to `ErrorHandler`; current Angular CLI apps include it by default. If you install your own global listeners, avoid duplicating reports from Angular's listeners, or remove the built-in provider. HTTP errors are different: `HttpClient` emits an `HttpErrorResponse` on the Observable error channel (normalizing network failure, status codes, and error bodies), and `httpResource`/`resource` stores the failure in `.error()` state. If a subscription does not handle that error, RxJS/global handling may surface it, but the right place to map 401/403/404/422/429/5xx to behavior is near the request or in a dedicated interceptor/service.

Telemetry should normalize unknown throwables, include a correlation/request ID when safe, preserve a stack/source map link, and redact secrets/PII. Server-side logging is separate from browser reporting; an end-to-end flow can correlate a client error with server logs. Treat aborted requests (navigation, `resource` params change, component destroy) as expected cancellation and don't report them as production incidents.

**Trap and production consequence.** A custom `ErrorHandler` that throws will break error reporting and potentially the app; wrap telemetry calls in try/catch and make them fire-and-forget. Be careful with global listeners that capture every error including third-party script noise, browser extensions, and expected aborts; filter/dedupe/sample so the signal is useful. Do not display raw exception messages or stack traces to users; show a recovery action and log a correlation ID. HTTP error handling should distinguish retryable transient errors (network timeout, 502/503/429 respecting `Retry-After`) from permanent validation/auth/authorization errors, and only retry idempotent requests with bounded backoff and jitter. After deployments, a lazy route/component chunk may 404 in an open tab; give the user a refresh prompt and guard against reload loops. Avoid reporting tokens, auth headers, or full API payloads in error context; telemetry is exfiltrated data too.

**Follow-up: how do you test error handling?** Flush an HTTP error with `HttpTestingController`, reject a loader in a `resource()`, make a child component throw, and simulate a rejected promise/global error; assert the user-visible error state, telemetry call (with mocked service), cleanup/retry behavior, and that no infinite loop occurs. Test both recoverable and unrecoverable paths, including a failed lazy navigation.

---

## Q16. How does Angular HttpClient protect against XSRF/CSRF, and what are its limits?

**30-second answer.** `HttpClient` has a built-in XSRF interceptor: for mutating requests to relative or same-origin URLs, it reads a token from a cookie named `XSRF-TOKEN` by default and sets it in an `X-XSRF-TOKEN` header. The server must compare that header to a value bound to the user's session. Configure custom names with `withXsrfConfiguration({ cookieName, headerName })`. This defends cookie-authenticated requests where an attacker's site can trigger a request but cannot read the cookie or set the custom header; it is not a substitute for server authorization, SameSite cookies, origin checks, XSS prevention, or handling cross-origin APIs.

```typescript
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withXsrfConfiguration } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      withXsrfConfiguration({
        cookieName: 'XSRF-TOKEN',
        headerName: 'X-XSRF-TOKEN',
      }),
    ),
  ],
};
```

On the server side, set an unpredictable CSRF cookie and require the matching header on state-changing requests:

```http
Set-Cookie: XSRF-TOKEN=<random-token-bound-to-session>; Path=/; Secure; SameSite=Lax
```

The session cookie itself should use `HttpOnly; Secure; SameSite=Lax` (or an appropriate policy) so JavaScript cannot read or exfiltrate it; the CSRF token is deliberately readable by same-origin JavaScript so Angular can copy it into the header. Keep the two tokens distinct.

**Deep mechanics.** By default, Angular's interceptor activates for methods other than `GET`/`HEAD` (for example `POST`, `PUT`, `PATCH`, `DELETE`) and only for relative URLs or same-origin absolute URLs. It reads `document.cookie` for the configured cookie name and clones the request with the configured header. A cross-site form POST can carry the user's cookies automatically, but the attacker's page cannot read the victim site's cookie because of the same-origin policy, and a simple cross-origin form cannot set custom headers. If the request includes the header, the server has evidence it came from JavaScript running on its own origin (or an origin allowed by CORS). `withNoXsrfProtection()` disables this feature deliberately when an API does not use ambient cookie auth or has another token mechanism — do not disable it casually.

For cross-origin requests with credentials (`withCredentials: true`), the browser sends cookies only if CORS allows credentials with an exact origin; Angular's default same-origin XSRF behavior does not automatically protect cross-origin URLs. A same-origin reverse proxy/BFF keeps cookies same-site and simplifies CSRF/CORS. If the frontend and API are truly cross-origin, either use a server-issued CSRF token/header with an explicit CORS policy and server verification, or avoid ambient cookie credentials in favor of explicit `Authorization` headers (while assessing XSS/token-storage risk). CORS preflight and `Access-Control-Allow-Origin` are not CSRF defenses by themselves.

**Trap and production consequence.** Marking the CSRF cookie `HttpOnly` breaks Angular's default reader; the CSRF token must be readable by your origin's JS, while the session cookie must be `HttpOnly`. Rotate the CSRF token with login/session changes and verify it server-side per state-changing request, including logout, profile updates, money movements, and file uploads. `SameSite` cookies reduce CSRF risk but are not a complete strategy: subdomain relationships, legacy behavior, top-level navigations, and browser differences matter. XSS defeats CSRF protection because injected script can read the token and send same-origin requests; CSP, output escaping, and Trusted Types reduce XSS impact. Also protect login/logout CSRF, validate `Origin`/`Referer` where appropriate, and never fix CORS violations by reflecting `Origin` with `Access-Control-Allow-Credentials: true` for arbitrary origins. On SSR, server-side HTTP requests do not share the browser's cookie jar automatically; forward cookies explicitly only for allowed origins/requests and avoid caching personalized responses.

**Follow-up: is CSRF relevant if the SPA uses `Authorization: Bearer` tokens instead of cookies?** Ambient cookie credentials are what make classic CSRF automatic, so an explicit `Authorization` header is not sent cross-site by a form or simple image request. However, if tokens are stored in readable storage they are exposed to XSS, and any cookie-authenticated endpoints still need CSRF defenses. Choose the auth architecture as a system (BFF/session cookie vs token client), not as an isolated header checkbox.

---

## Q17. How do you upload a file in Angular with progress and cancellation?

**30-second answer.** Post a `FormData` body with `HttpClient`, set `observe: 'events'` and `reportProgress: true`, and inspect `HttpEventType.UploadProgress`, `ResponseHeader`, and `Response`. In current Angular, `HttpClient` uses the fetch backend by default and fetch does not report upload progress; configure `withXhr()` when you need upload progress (and do not use `withXhr()` in an SSR environment). Do not set `Content-Type: multipart/form-data` manually — the browser must add the boundary. Unsubscribing from the HTTP Observable cancels the in-flight request; tie cleanup to component destruction and prevent duplicate uploads.

```typescript
import { Component, DestroyRef, inject, signal } from '@angular/core';
import { HttpClient, HttpErrorResponse, HttpEventType } from '@angular/common/http';
import { Subscription } from 'rxjs';

interface UploadResult {
  id: string;
}

@Component({ /* ... */ })
export class UploadComponent {
  private readonly http = inject(HttpClient);
  private readonly destroyRef = inject(DestroyRef);
  private subscription: Subscription | null = null;
  private cancelled = false;

  readonly progress = signal(0);
  readonly result = signal<UploadResult | null>(null);
  readonly error = signal<string | null>(null);

  constructor() {
    this.destroyRef.onDestroy(() => this.subscription?.unsubscribe());
  }

  upload(file: File) {
    this.subscription?.unsubscribe();
    this.cancelled = false;
    this.error.set(null);
    this.result.set(null);
    this.progress.set(0);

    const form = new FormData();
    form.append('file', file, file.name);

    this.subscription = this.http
      .post<UploadResult>('/api/uploads', form, {
        observe: 'events',
        reportProgress: true,
      })
      .subscribe({
        next: (event) => {
          if (event.type === HttpEventType.UploadProgress && event.total) {
            this.progress.set(Math.round((event.loaded / event.total) * 100));
          } else if (event.type === HttpEventType.Response && event.body) {
            this.result.set(event.body);
          }
        },
        error: (error: HttpErrorResponse) => {
          if (this.cancelled) return; // Cancellation is not a user-facing failure.
          if (error.status === 413) {
            this.error.set('That file is too large.');
          } else if (error.status === 0) {
            this.error.set('Network error. Check your connection and retry.');
          } else {
            this.error.set('Upload failed. Please try again.');
          }
        },
      });
  }

  cancel() {
    this.cancelled = true;
    this.subscription?.unsubscribe();
    this.subscription = null;
    this.progress.set(0);
  }
}
```

```typescript
// main.ts — only if this app needs upload progress
import { bootstrapApplication } from '@angular/platform-browser';
import { provideHttpClient, withXhr } from '@angular/common/http';

bootstrapApplication(AppComponent, {
  providers: [provideHttpClient(withXhr())],
});
```

**Deep mechanics.** `HttpClient` serializes request options into an `HttpRequest`, passes it through the functional interceptor chain, and sends it through the backend. With the fetch backend, uploading is one request with no granular upload-progress events; setting `reportUploadProgress`/`reportProgress` for uploads throws an error. `withXhr()` switches the app's `HttpClient` to the XHR backend, which emits `HttpEventType.Sent`, `UploadProgress`, `ResponseHeader`, `DownloadProgress`, and `Response` events. Progress events are expensive because each emission runs change detection, so update a lightweight signal/UI and consider throttling visual updates; a progress event can jump quickly and `progress === 100` means the bytes were sent, not that the server finished processing — wait for `Response`.

Unsubscribing from the Observable tears down the request and aborts the underlying XHR/fetch operation. `DestroyRef.onDestroy` cleanup prevents an upload from continuing after navigating away, though for large uploads you may decide to move the transfer to a service whose lifetime intentionally outlives the component and surface status in app state. `switchMap`/`takeUntilDestroyed` are alternative cancellation patterns for streams; guard against double-click by disabling the button or canceling the previous subscription. `FormData` accepts `File`/`Blob` and strings; do not set the multipart header manually, and let the browser calculate the boundary.

**Trap and production consequence.** `withXhr()` is documented as incompatible with SSR because the server does not have XMLHttpRequest; if the app is server-rendered, do not apply it to the shared server injector — isolate progress uploads to browser-only execution or use a different upload flow. Handle the difference between transport failure (`status === 0`, possibly CORS/offline/abort) and HTTP validation errors; on abort, suppress the error banner. Server-side file validation is mandatory (size, MIME/type sniffing, malware scanning, authorization, filename sanitization, storage location); the client `accept` attribute is only a UX hint. Think about large files: a single `FormData` POST is not resumable; for multi-hundred-MB uploads use a resumable protocol (for example, S3 multipart or a tus-style flow) with signed URLs/direct-to-storage and idempotency. Also apply CSRF protection for cookie-authenticated uploads, do not log file contents, and clean up object URLs if you preview files locally.

**Follow-up: how would you make uploads more reliable?** For small files, add bounded retries only if the operation is idempotent or the server supports an upload ID/idempotency key, and do not silently retry after a validation error. For large files, upload in chunks with checksums, persist progress server-side, allow resume after reconnect, verify completion, and show clear pending/processing/failed/succeeded states. Test cancellation, network loss mid-upload, duplicate clicks, 413/422 errors, and navigation away.

---

## Q18. How do you optimize images and defer heavy Angular views?

**30-second answer.** Use `NgOptimizedImage` (`ngSrc`, `width`/`height` or `fill`, `alt`) so Angular enforces dimensions and supports responsive `ngSrcset`/`sizes` and image loaders; lazy loading is the default, and the LCP image should use `priority` instead of plain `loading="eager"`. Use `@defer` to lazy-load a component's code and defer its rendering until a trigger such as `viewport`, `idle`, `interaction`, `hover`, `timer`, `immediate`, or `when`; pair it with meaningful `@placeholder`/`@loading`/`@error` blocks and optional `prefetch` so UX and layout stay stable.

```typescript
import { Component } from '@angular/core';
import { NgOptimizedImage } from '@angular/common';
import { HeavyChartComponent } from './heavy-chart.component';

@Component({
  selector: 'app-dashboard',
  imports: [NgOptimizedImage, HeavyChartComponent],
  template: `
    <img
      ngSrc="/hero-dashboard.avif"
      width="1200"
      height="600"
      priority
      alt="Live operations dashboard preview"
    />

    <section>
      <h2>Usage trends</h2>
      @defer (on viewport; prefetch on idle) {
        <app-heavy-chart />
      } @placeholder {
        <div class="chart-placeholder" style="min-height: 320px">Loading chart…</div>
      } @loading (minimum 300ms) {
        <div role="status">Preparing chart…</div>
      } @error {
        <p role="alert">The chart could not load. Try refreshing.</p>
      }
    </section>
  `,
})
export class DashboardComponent {}
```

For responsive CDN delivery, pair `ngSrcset` with `sizes` (or configure a custom `IMAGE_LOADER` that emits your CDN URLs):

```html
<img
  ngSrc="product.jpg"
  ngSrcset="400w, 800w, 1200w"
  sizes="(max-width: 600px) 100vw, 400px"
  width="800"
  height="600"
  alt="Product"
/>
```

**Deep mechanics.** `NgOptimizedImage` requires intrinsic `width` and `height` (or `fill` mode with a sized parent) to reserve aspect ratio and prevent layout shift. It sets `loading="lazy"` by default and warns/throws for common mistakes such as missing dimensions or a non-priority LCP image. `priority` adds `fetchpriority="high"`, `loading="eager"`, and generates a preload link when server rendering; the docs warn that `loading="eager"`/`"auto"` alone marks the image as non-priority. `ngSrcset` works with the configured image loader and `sizes` tells the browser which candidate to choose. `decoding="async"` can let image decoding happen off the main thread; test it rather than assuming it fixes all INP issues. `NgOptimizedImage` does not resize or compress files by itself — a real image CDN/loader must serve properly sized/modern-format assets.

`@defer` is compiled as a deferred dependency: Angular creates a separate chunk for the deferred component/dependencies, renders the `@placeholder` first, and loads/activates the block when the trigger fires. `prefetch` loads the code earlier without rendering it (for example, prefetch on `hover`/`idle` and render on `interaction`); combine triggers with semicolons. `@loading` shows while the chunk is loading, and `@error` gives a failure state if loading fails. Deferred blocks still participate in SSR/hydration in version-specific ways (incremental hydration); check the framework version and test server rendering. Deferring a component does not automatically defer its data requests unless the component's data loading is also inside the deferred block or otherwise gated.

**Trap and production consequence.** Do not apply `priority` to every image; priority hints compete with the actual LCP resource, fonts, and critical scripts. Do not lazy-load the LCP hero image or above-the-fold content with `@defer (on viewport)`: it delays the visible content and hurts LCP/UX. Reserve layout space in placeholders with the same dimensions/min-height as the loaded component, otherwise `@defer` trades JavaScript startup for a large CLS. Avoid deferring critical navigation/dialog dependencies that must open instantly on first interaction, and avoid prefetching heavy features on `immediate` for every user. On slow networks, verify that responsive `sizes` match real layout widths; a wrong `sizes` value downloads oversized images. For third-party widgets or charts, handle load failure and provide a fallback; `@error` only covers Angular's lazy loading failure, not a runtime error inside the component (use an error boundary/component state). Add bundle budgets and measure LCP/INP with throttling.

**Follow-up: how do you choose `@defer` triggers?** Defer below-the-fold, interaction-driven, or low-frequency UI; render immediately anything needed for the initial task or LCP. Use `viewport` for below-the-fold sections, `interaction`/`hover` for dialogs/editors/pickers with a `prefetch` trigger on hover/idle to hide latency, `timer` only for non-critical background UI, and `when` for an application condition. Always define placeholder/loading/error states and verify behavior with slow 3G CPU/network throttling.

---

## Q19. How do you structure a scalable Angular application?

**30-second answer.** Organize by **feature/domain**, not by technical type. Keep lazy-loaded standalone routes as feature boundaries, make state ownership explicit (server data, URL state, local UI state, form state, derived state), separate smart/container components from presentational components, and put reusable UI/design-system pieces and data access behind clear contracts. Enforce dependency direction with lint rules or a monorepo boundary tool, scope providers to the route/feature that owns them, and avoid a catch-all `SharedModule` or premature global store.

```text
src/app/
  app.config.ts
  app.routes.ts
  core/                 # app-wide config, auth session, telemetry (no feature imports)
  shared/               # framework-agnostic utilities, design tokens, UI primitives
  features/
    orders/
      orders.routes.ts
      orders.store.ts          # route-scoped state + commands
      orders.api.ts            # HTTP boundary + DTO mapping
      order-list.page.ts       # container: routing/data orchestration
      order-row.component.ts   # presentational: inputs/outputs only
    catalog/
      catalog.routes.ts
      ...
```

```typescript
// app.routes.ts
import { Routes } from '@angular/router';
import { authCanMatch } from './core/auth.guard';

export const routes: Routes = [
  {
    path: 'orders',
    canMatch: [authCanMatch],
    loadChildren: () =>
      import('./features/orders/orders.routes').then((m) => m.ORDERS_ROUTES),
    providers: [OrdersStore], // Feature-scoped lifetime.
  },
  {
    path: 'catalog',
    loadChildren: () =>
      import('./features/catalog/catalog.routes').then((m) => m.CATALOG_ROUTES),
  },
  { path: '', pathMatch: 'full', redirectTo: 'orders' },
];
```

```typescript
// features/orders/orders.routes.ts
import { Routes } from '@angular/router';

export const ORDERS_ROUTES: Routes = [
  {
    path: '',
    loadComponent: () =>
      import('./order-list.page').then((m) => m.OrderListPageComponent),
  },
  {
    path: ':id',
    loadComponent: () =>
      import('./order-detail.page').then((m) => m.OrderDetailPageComponent),
  },
];

// features/orders/orders.store.ts
import { Injectable, inject, signal } from '@angular/core';
import { OrdersApi, Order } from './orders.api';

@Injectable()
export class OrdersStore {
  private readonly api = inject(OrdersApi);
  readonly orders = signal<Order[]>([]);
  readonly status = signal<'idle' | 'loading' | 'ready' | 'error'>('idle');

  async load() {
    this.status.set('loading');
    try {
      this.orders.set(await this.api.list());
      this.status.set('ready');
    } catch {
      this.status.set('error');
    }
  }
}
```

**Deep mechanics.** Standalone components declare their own imports, so a feature route can lazy-load a page without importing a module that accidentally pulls in the whole application. Lazy routes create a separate chunk and, with route-level `providers`, a child environment injector whose services are shared by that route subtree and destroyed when the route is deactivated. That makes `OrdersStore` a feature cache rather than a global singleton that leaks stale user data across sessions.

Feature-oriented boundaries keep the dependency graph acyclic: UI primitives don't import features; feature pages import shared UI, generated API contracts, and their own store; core services don't know feature pages. In a monorepo (Nx, Turborepo, pnpm workspaces, or Angular workspaces), enforce this with module-boundary linting, path aliases, and `affected` builds/tests. Use code generation from OpenAPI/GraphQL schemas to keep types aligned with the backend, and keep mapping from DTOs to view models in the data-access layer so components don't depend on transport details. Smart/container components own route params, store calls, and error/loading orchestration; presentational components accept inputs and emit outputs, making them easy to test and reuse in Storybook or visual tests.

State should live where it is owned: server cache in a request/store layer (signals + resource, RxJS service, or NgRx for complex event-driven domains), shareable filters in the URL query string, transient UI state (open/closed, hover) in the component signal, form draft in the form model, and derived values in `computed`/RxJS selectors. Not every feature needs a global store. For complex workflows with many actors, undo/redo, audit requirements, or time-travel debugging, NgRx/Redux-style event modeling may justify its ceremony; a signal-based feature store is usually enough for CRUD pages.

**Trap and production consequence.** A giant `SharedModule` or barrel that re-exports everything creates circular imports, destroys tree shaking, and makes every feature depend on every other feature. Too many layers (`component -> facade -> service -> repository -> api -> mapper` for a simple page) slow teams down; choose seams that match change and ownership. Global singleton state for user-specific or route-specific data causes stale data after account switch and keeps memory alive after leaving a feature. Avoid duplicating the same server data in URL, store, and local signal without a rule for which is authoritative; that produces synchronization bugs. Design for failure states, permissions, loading, empty results, and accessibility at the page composition level, not as afterthoughts.

**Follow-up: when should you use NgRx instead of a signals service?** Use NgRx when the domain benefits from explicit actions/reducers/effects, event sourcing/audit history, strict state machines, DevTools time travel, or a large team already standardized on it. Do not pay that boilerplate for a straightforward fetch-and-display feature; a signal store with methods and `computed` values, or RxJS services for streams, is simpler. The architecture boundary matters more than the state library choice.

---

## Q20. How do you modernize a legacy Angular codebase safely?

**30-second answer.** Modernize incrementally along feature boundaries, not in a big-bang rewrite. First make the baseline safe and measurable (supported Angular version, strict TypeScript/template checks, tests around critical flows, build/bundle budgets, error telemetry). Then migrate in reversible batches with Angular's official schematics — standalone, control-flow, inject, signal inputs/outputs/queries — plus leaf-to-root component upgrades, lazy route boundaries, and automated tests/codemods per batch. Keep the app releasable after every batch, use feature flags or parallel routes for risky UI changes, and defer optional churn such as state-library rewrites until the core is stable and the team agrees on the target architecture.

```bash
# Example: run official migrations one at a time, reviewing each diff.
ng update @angular/core@21 @angular/cli@21

# After the version upgrade is green, run targeted schematics only on chosen projects/paths.
ng generate @angular/core:standalone
ng generate @angular/core:control-flow
ng generate @angular/core:inject
ng generate @angular/core:signal-input-migration
ng generate @angular/core:output-migration
ng generate @angular/core:signal-queries-migration
```

Run each schematic on a branch with focused scope, review generated code, and commit it separately from manual refactors. Some migrations are project-wide while others accept a path; check the schematic options for the Angular version in use, and consider `--dry-run` before applying. For a multi-project workspace, migrate shared libraries and leaf features first, run `ng test`/build/lint/type-checks, and keep the default branch releasable.

A pragmatic rollout order:

| Phase | Change | Why it goes here |
| --- | --- | --- |
| 0. Baseline | Upgrade patch/minor within a supported line, add tests, metrics, error tracking | Gives a trustworthy safety net and proves the build is healthy |
| 1. Guardrails | `strict` TypeScript, `strictTemplates`, lint boundaries, bundle budgets | Makes later automated edits and refactors safer |
| 2. Build/runtime basics | Standalone migration, lazy routes, remove unused modules/polyfills | Reduces coupling and lets features migrate independently |
| 3. Template/DI idioms | Control-flow blocks, `inject()`, host bindings, signal queries | Low-risk idiomatic updates with good schematic coverage |
| 4. Component APIs | Signal inputs/outputs/models; local state to signals where beneficial | Improves change detection and API clarity; requires testing subscriber/change-detection behavior |
| 5. Platform features | Zoneless change detection (if ready), SSR/hydration, `httpResource` for simple reads | Higher-risk cross-cutting behavior; do after tests and basic migration |
| 6. Architectural upgrades | State library changes, micro-frontends, design-system migration | Only when justified by concrete pain and team capacity |

**Deep mechanics.** Angular's schematics codemod AST-level patterns (decorators, templates, modules, NgModules, inputs/outputs, queries) that are repetitive and error-prone to edit by hand. They are a starting point, not a guarantee: generated standalone components may need correct `imports`, `ModuleWithProviders` patterns need careful handling, dynamic component creation may still reference legacy APIs, and tests that relied on Zone.js or `detectChanges` may need updating for zoneless. Signal inputs/outputs change runtime binding behavior (for example, required inputs, transform functions, output subscriptions), and `effect()` migrations can accidentally alter timing; review and test each batch.

Feature-level strangler patterns work well for UI rewrites: route a new page to a newly built standalone feature behind the same URL contract while leaving old pages untouched; extract shared services only when at least two features need the same contract; delete legacy routes/components when traffic is negligible rather than keeping two implementations forever. Measure bundle size and Core Web Vitals before/after each stage, and use production telemetry plus tests to catch regressions. In multi-repo/monorepo setups, align dependency versions across apps to avoid multiple Angular copies and duplicated framework code.

**Trap and production consequence.** A big-bang rewrite stalls delivery, breaks institutional knowledge, and often reproduces old bugs plus new ones. Auto-applying every schematic and merging without reading the diff creates subtle failures: a missed import breaks compilation, a changed output subscription or effect timing alters behavior, and tests can still pass while a real keyboard or SSR flow breaks. Do not enable zoneless change detection in the same batch as a large template refactor; isolate risk so a regression can be bisected. Do not delete legacy code only because the new version compiles — remove it after usage/telemetry and rollback paths are verified. Keep security patch cadence separate from feature migration: critical Angular/framework security updates should not wait for a multi-month rewrite. Finally, document conventions and add lint rules/examples so the codebase does not drift back to legacy patterns.

**Follow-up: how do you decide whether to migrate to signals/RxJS at all?** Migrate when a concrete benefit exists — simpler component APIs, better zoneless compatibility, fewer lifecycle bugs, clearer async state, easier testing — or when the framework strongly encourages the modern API. Keep RxJS for streams and complex operator pipelines; move local UI state and derivations to signals where it reduces boilerplate. Do not rewrite working domain code solely for novelty; agree on a target architecture, migrate the highest-leverage seams, and leave stable code alone.

---

## Continue the track

- Previous: [09 · JavaScript Interview Question Bank](./09-JavaScript-Question-Bank.md)
- Next: [11 · Frontend Platform Interview Question Bank](./11-Frontend-Platform-Question-Bank.md)
- Back to the [Frontend Interview Masterclass index](./README.md)

