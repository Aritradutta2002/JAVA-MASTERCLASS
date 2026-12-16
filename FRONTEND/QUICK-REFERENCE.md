# Frontend Interview Quick Reference

> **Use:** Five-minute recall before a 3–4 year frontend interview
> **Deep dives:** [Frontend master index](./README.md) · **Answer method:** [interview framework](./README.md#answer-like-a-34-year-engineer)

## JavaScript: six decisions

| Topic | Rule | Trap |
|---|---|---|
| Lexical scope | Names resolve from where functions were written | Caller doesn't supply scope |
| `var` / `let` / `const` | Function-scoped, block-scoped TDZ, const binding only | const doesn't freeze nested values |
| Closure | Function retains its lexical environment | Long-lived callbacks can retain objects |
| `this` | Ordinary functions use call site; arrows capture lexical `this` | Destructured callback loses receiver |
| Equality | Prefer strict equality; convert external numbers explicitly | `NaN !== NaN`; object coercion is contextual |
| Copy | Spread clones one object layer | JSON clone fails cycles and loses types |

**Execution:** declarations are instantiated; calls push contexts; lexical bindings resolve through enclosing code. [JavaScript deep dive](./01-JavaScript-Core-and-Runtime.md).

## Async: engine and Promise rules

```text
task finishes -> drain microtasks until empty -> possible render -> next task
promise reactions and queueMicrotask are microtasks; timers and input are tasks
then returns a new promise; value, returned promise, or throw settles the next
await suspends the async function after running synchronously until that await
setTimeout 0 is a minimum delay; it does not run before current work or become exact
```

| Need | Promise tool |
|---|---|
| All required results | `Promise.all` |
| Report each outcome | `Promise.allSettled` |
| One successful source | `Promise.any` |
| First settlement or timeout signal | `Promise.race` (does not cancel the operation) |
| Cancellation | `AbortController` with a cooperative API |
| Retry | Bounded attempts, backoff and jitter, eligibility check, idempotency key |

See [event loop](./02-Async-JavaScript-and-Coding.md) and [cancellation/retry](./02-Async-JavaScript-and-Coding.md#q7-how-do-you-design-retry-and-concurrency-limits).

## TypeScript: compile-time, not runtime

| Concept | Mental model |
|---|---|
| `unknown` / `any` / `never` | Safe top / opt-out of checking / impossible value |
| Discriminated union | Literal tag narrows fields; `never` checks exhaustiveness |
| Generic constraint | `<T extends HasId>` checks usage while preserving `T` |
| Pick / Partial / Omit | Static mapped types; shallow and not object clones |
| Conditional type | Type-level if/else; distributes over naked generic unions |
| `infer` | Type pattern extraction, no runtime loop |
| Strict mode | Catch null risks and unsound function assignments |
| API boundary | `unknown` → runtime validation → typed model; assertion is not validation |

Deep: [TypeScript type system](./03-TypeScript-Type-System.md).

## Angular and RxJS: distinctions that win follow-ups

| Topic | Short answer | Boundary |
|---|---|---|
| Standalone vs NgModule | Explicit component imports vs module scope; same DI/rendering model | Provider lifetime differs by injector |
| Components | Inputs down, outputs up, model for two-way | Treat one-way input as read-only |
| Forms | Reactive model in TS vs directives in template | Server validation is authoritative |
| `@for` track | Stable row identity can reuse a view | Don't default to array index |
| DI | Lookup walks the injector hierarchy | Component providers create separate instances |
| Guard | Navigation control and redirects | Server authorization remains mandatory |
| OnPush + signals | Immutable input change or signal dependency notification | Mutating same ref may not notify |
| Computed / effect | Pure derived value / external side effect | Don't effect-sync signal to signal |
| Zoneless | Angular APIs provide a change notification path | Async arrival alone may not notify; version-specific |
| `switchMap` | Latest inner stream cancels prior inner | Unsafe default for charges or writes |
| `mergeMap` / `concatMap` / `exhaustMap` | Concurrent / serial queued / ignore while busy | Duplicate or lost work and throughput differ |
| Cold/shareReplay | Subscription runs producer / sharing policy can cache | Define cache lifetime and teardown |
| HTTP | Errors, retry eligibility, idempotency, auth refresh | Don't loop on 401 or retry non-idempotent mutations |
| SSR | Server HTML then client hydration | No browser APIs or divergent state during server pass |
| Security | Text interpolation escapes | Sanitizer bypass asserts trust, not safety |

```text
Input query -> search X -> flatten to HTTP request -> latest/stale policy
switchMap: one active inner   mergeMap: concurrent inners
concatMap: queue inners       exhaustMap: ignore input while inner is active
```

See [Angular core](./04-Angular-Core-and-Reactivity.md), [RxJS/HTTP production](./05-Angular-RxJS-HTTP-and-Production.md), and the [Angular question bank](./10-Angular-Question-Bank.md).

### Question-bank recall shortcuts

| Question bank | Must-recall rules |
|---|---|
| [JavaScript bank](./09-JavaScript-Question-Bank.md) | Function declarations hoist with initialization, `let`/`const` TDZ; objects pass reference-of-value; `bind` fixes `this` and partial args; arrows capture lexical `this`/`arguments`; prototypes are delegation chains; `Map`/`WeakMap` keys use identity/SameValueZero; `structuredClone` handles cycles but not functions/classes; ESM is static/live bindings vs CJS runtime |
| [Angular bank](./10-Angular-Question-Bank.md) | Components own views, directives attach behavior, pipes transform display; `ng-template` inert vs `ng-container` no DOM vs `ng-content` projection; `input()` read-only, `output()` event, `model()` two-way; `effect` side effects with `onCleanup` vs `computed` derivation vs `afterRenderEffect` DOM phases; `resource` params abort stale loads; `httpResource` reads not mutations; `CanMatch` skips routes vs `CanActivate` blocks matched route; `DestroyRef`/`takeUntilDestroyed` own teardown; hydration requires deterministic SSR; `@defer` needs stable placeholder layout; `withXhr()` only for upload progress |
| [Frontend platform bank](./11-Frontend-Platform-Question-Bank.md) | Positioned/containing-block + stacking context rules; composer-friendly transforms/opacity + `prefers-reduced-motion`; batch DOM reads then writes; `fetch` rejects only network/abort, check `response.ok`; observers replace scroll/layout polling; workers use structured clone/transferables; SW cache versioning + update UX + never cache private APIs casually; SPA deep links need server rewrite + focus/scroll management; WebSocket bidirectional/SSE one-way; session cookies/BFF + HttpOnly/SameSite + CSRF; LCP hero eager/high priority, reserve dimensions for CLS; virtualize huge lists with a11y; CSP/Trusted Types/sandbox/COOP-COEP/CORP/Permissions-Policy are layered; test pyramid + real-browser critical journeys; Web Components need forms/a11y/SSR planning; tree shaking needs static ESM/no side effects; hash assets + short-cache HTML + source-map/budget discipline |

## Browser and platform

```text
Response parse DOM + CSSOM -> style -> layout -> paint -> composite -> display
stylesheets/scripts/images can delay stages; DOMContentLoaded != load != interactive
event capture: window to target; bubble: target to window for many events
display:none removes layout box; visibility:hidden reserves space but doesn't paint
```

| Topic | Interview-ready model |
|---|---|
| CSS | Origin/layer then specificity then source order for normal declarations; only inheritable properties inherit |
| Box model | content + padding + border + margin; border-box includes padding/border, not margin |
| Flex vs Grid | One-axis space distribution vs explicit 2-D rows/columns and alignment |
| Storage | localStorage/sessionStorage sync origin JS strings; never sensitive secrets; Cookies have HTTP domain/path/flags; IndexedDB is async structured data |
| Cache headers | Freshness (`max-age`), revalidation (`no-cache`, validators), partitioning (`Vary`, privacy); hashed immutable assets can use long expiry |
| CORS | Server permits browser JS reads cross-origin; preflight and credential rules; not auth |
| CSRF | Unwanted automatically credentialed browser request; server token/origin/method policy; not prevented by CORS |
| HTTP failures | status 0 can be network/CORS/cancel; check `fetch` response.ok; distinguish retryable, auth, validation and authorization |

Deep: [browser and Web APIs](./06-Browser-HTML-CSS-and-Web-APIs.md).

## Performance, security, accessibility checklist

| Metric | User-facing meaning | First inspect |
|---|---|---|
| LCP | Largest contentful paint | Server response, critical path, LCP element discovery/priority |
| INP | Interaction -> next paint latency across real visits | Input delay, handler/render work, long main tasks |
| CLS | Unexpected shifting, normally impact x distance in session window | Reserved image/font space, injected banners, content reflow |

Established Web Vitals p75 targets: **LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1**. Check current official definitions and use field data.

- **Long interaction:** trace input delay, handler, render and next paint; chunk noncritical JS and avoid synchronous layout in handlers.
- **Memory:** reproduce, heap snapshots/compare, find retaining listeners, timers, subscriptions, sockets or unbounded caches; clear owners on destroy.
- **XSS:** treat untrusted strings as text; avoid unsafe HTML/URL sinks; validate URL scheme and origin; use a maintained context-aware sanitizer only for needed rich content; CSP is defense in depth.
- **Security boundaries:** front-end hiding of UI is not server authorization; never place credentials in URLs; HttpOnly prevents JS reads, not automatic cookie sending.
- **Accessibility:** native elements, meaningful names/states, visible focus, keyboard behavior, error association, zoom/contrast, screen-reader tests. ARIA doesn't make a broken widget work.

Deep: [performance, security, accessibility](./07-Performance-Security-and-Accessibility.md).

## Design and coding-round prompts

- **Scope:** “I’ll model the core task first; out of scope are… I’m assuming… Back-button restores…”
- **Data:** “The component owns draft/search state, server owns authoritative data, URL holds shareable filters, row IDs stay stable.”
- **Failures:** “Cancellation is expected; validation is field-level; ambiguous writes reconcile with an idempotency key.”
- **Access:** “Input keeps focus; active option is exposed; polite status announces result count; close returns focus to the trigger.”
- **Scale:** “Move filtering/aggregation server-side, use cursor paging, virtualize only if rendering is still costly.”

Open the [typeahead](./08-Frontend-Design-and-Production-Scenarios.md#q2-how-do-you-design-a-typeahead-autocomplete), [grid](./08-Frontend-Design-and-Production-Scenarios.md#q3-how-do-you-design-a-scalable-data-grid-or-dashboard), [form states](./08-Frontend-Design-and-Production-Scenarios.md#q4-what-states-should-a-form-or-mutation-design-cover), and [concurrency problem](./08-Frontend-Design-and-Production-Scenarios.md#q8-a-javascript-promise-concurrency-and-retry-coding-problem).

## Final 60-second self-check

Say one sentence for each: **closure**, **microtask before the next task**, **TDZ**, **structural typing**, **discriminated union**, **signals vs RxJS**, **switchMap vs exhaustMap**, **DI scope**, **OnPush notification**, **resource/httpResource vs RxJS**, **LCP**, **INP vs CLS**, **CORS vs CSRF**, **CSP + Trusted Types**, **cookie session/BFF vs bearer tokens**, **safe XSS output**, **keyboard focus in a dialog**, **stacking context**, **layout thrashing**, **service worker update safety**, **virtualized-list accessibility**, **Web Worker transferables**, and **tree shaking/code splitting**. If a sentence is vague, reopen the deep answer and redraw its mechanism.

Go deeper by topic: [JavaScript bank](./09-JavaScript-Question-Bank.md) · [Angular bank](./10-Angular-Question-Bank.md) · [Platform bank](./11-Frontend-Platform-Question-Bank.md) · [Master index](./README.md).

