# Frontend Interview Masterclass

> **Level:** 3–4 years experience → Senior Frontend  
> **Interview Frequency:** ★★★★★  
> **Last Updated:** 2026

A visual, question-driven preparation track for **JavaScript, TypeScript, Angular, and frontend engineering interviews**. It moves from runtime and language mechanics to framework production problems, browser rendering, performance, security, accessibility, and design rounds.

## Start in the right place

- **Build depth:** read chapters 01 → 11 in order, then use the [quick reference](./QUICK-REFERENCE.md) as an appendix for five-minute recall.
- **One-week prep:** use the [quick reference](./QUICK-REFERENCE.md), then open the answers you cannot explain closed-book.
- **Question bank sprint:** drill [JavaScript](./09-JavaScript-Question-Bank.md), [Angular](./10-Angular-Question-Bank.md), and [frontend platform](./11-Frontend-Platform-Question-Bank.md) — **60 additional high-frequency questions**.
- **Angular loop:** [Angular core](./04-Angular-Core-and-Reactivity.md) → [RxJS and HTTP](./05-Angular-RxJS-HTTP-and-Production.md) → [Angular question bank](./10-Angular-Question-Bank.md) → [TypeScript](./03-TypeScript-Type-System.md).
- **Platform loop:** [browser internals](./06-Browser-HTML-CSS-and-Web-APIs.md) → [performance/security/accessibility](./07-Performance-Security-and-Accessibility.md) → [design scenarios](./08-Frontend-Design-and-Production-Scenarios.md) → [frontend platform question bank](./11-Frontend-Platform-Question-Bank.md).
- **Coding tonight:** [async JavaScript and coding](./02-Async-JavaScript-and-Coding.md), [JavaScript question bank](./09-JavaScript-Question-Bank.md), and [the concurrency problem](./08-Frontend-Design-and-Production-Scenarios.md#q8-a-javascript-promise-concurrency-and-retry-coding-problem).

## The chapter path

| Chapter | Focus | Questions |
|---|---|---:|
| [01 · JavaScript core and runtime](./01-JavaScript-Core-and-Runtime.md) | Execution, scope, closures, `this`, prototypes, copying, modules | 8 |
| [02 · Async JavaScript and coding](./02-Async-JavaScript-and-Coding.md) | Event loop, promises, cancellation, retry, concurrency, polyfills | 8 |
| [03 · TypeScript type system](./03-TypeScript-Type-System.md) | Narrowing, generics, utilities, conditional types, variance, validation | 12 |
| [04 · Angular core and reactivity](./04-Angular-Core-and-Reactivity.md) | Standalone, components, forms, DI, routing, signals, zoneless, testing | 12 |
| [05 · Angular RxJS, HTTP, production](./05-Angular-RxJS-HTTP-and-Production.md) | Observables, operators, HTTP, auth refresh, state, SSR, testing | 12 |
| [06 · Browser, HTML, CSS, Web APIs](./06-Browser-HTML-CSS-and-Web-APIs.md) | Render path, CSS, layout, events, storage, caching, CORS | 7 |
| [07 · Performance, security, accessibility](./07-Performance-Security-and-Accessibility.md) | Web Vitals, leaks, XSS, CSRF/CORS, semantics and focus | 10 |
| [08 · Design and production scenarios](./08-Frontend-Design-and-Production-Scenarios.md) | Typeahead, grid, forms, modal recovery, emitters, offline, release, coding | 9 |
| [09 · JavaScript question bank](./09-JavaScript-Question-Bank.md) | Hoisting, bind/curry, descriptors, iterators, Map/WeakMap, clone, JSON traps, ESM/CJS | 20 |
| [10 · Angular question bank](./10-Angular-Question-Bank.md) | Host directives, projection, encapsulation, signals, forms, routing, resources, DI, SSR, testing, CDK, XSRF, uploads, defer, migration | 20 |
| [11 · Frontend platform question bank](./11-Frontend-Platform-Question-Bank.md) | CSS layout/motion, DOM/Fetch, observers, workers, SW, SPA history, realtime, CSP, auth, LCP/CLS, virtualization, a11y forms, architecture, testing, Web Components, bundlers | 20 |
| [Appendix · Quick reference](./QUICK-REFERENCE.md) | Five-minute recall tables before an interview | — |

**Total: 138 interview questions** (78 in chapters 01–08 + 60 in the new question banks), plus the quick-reference appendix. Every priority question includes a **30-second answer**, mechanism, code or diagnosis, traps, and follow-up prompts. Diagrams are visual models: the code and exact output make the interview answer concrete.

## Top 40 must-master answers

For each, say the answer aloud without reading. If it becomes vague, return to the linked chapter and redraw the mechanism.

1. [Event loop ordering and tasks/microtasks](./02-Async-JavaScript-and-Coding.md#q1-how-does-the-browser-event-loop-order-work)
2. [Execution context and lexical scope](./01-JavaScript-Core-and-Runtime.md#q1-what-happens-when-javascript-executes-code)
3. [`var`, `let`, `const`, and the TDZ](./01-JavaScript-Core-and-Runtime.md#q2-how-do-var-let-const-and-the-tdz-really-differ)
4. [Closures and memory retention](./01-JavaScript-Core-and-Runtime.md#q3-what-is-a-closure-and-when-can-it-retain-memory)
5. [`this` call-site rules vs arrow functions](./01-JavaScript-Core-and-Runtime.md#q4-how-is-this-determined)
6. [Prototypes, classes, and inheritance chains](./01-JavaScript-Core-and-Runtime.md#q5-how-do-prototypes-and-classes-really-work)
7. [Shallow vs deep copying and `structuredClone`](./01-JavaScript-Core-and-Runtime.md#q7-why-do-object-copies-share-state)
8. [ES modules, live bindings, and tree shaking](./01-JavaScript-Core-and-Runtime.md#q8-how-do-es-modules-behave-and-why-do-they-matter-for-interviews)
9. [Promise states, chaining, and `then` assimilation](./02-Async-JavaScript-and-Coding.md#q2-how-do-promise-states-chaining-and-then-really-work)
10. [`async`/`await` scheduling and concurrency](./02-Async-JavaScript-and-Coding.md#q3-what-does-asyncawait-actually-change)
11. [Promise combinators (`all`, `allSettled`, `any`, `race`)](./02-Async-JavaScript-and-Coding.md#q4-how-do-you-choose-among-all-allsettled-any-and-race)
12. [Cancellation with `AbortController`](./02-Async-JavaScript-and-Coding.md#q6-how-does-cancellation-work-with-abortcontroller)
13. [Retry backoff, jitter, and concurrency limits](./02-Async-JavaScript-and-Coding.md#q7-how-do-you-design-retry-and-concurrency-limits)
14. [`Promise.all` polyfill, debounce, and throttle](./02-Async-JavaScript-and-Coding.md#q8-can-you-implement-a-promise-combinator-and-explain-debounce-versus-throttle)
15. [TypeScript structural typing and type erasure](./03-TypeScript-Type-System.md#q1-what-does-typescript-erase-and-why-is-it-structural)
16. [`unknown`, `any`, and `never` boundaries](./03-TypeScript-Type-System.md#q2-when-should-you-use-unknown-any-and-never)
17. [Discriminated unions, type guards, and `never`](./03-TypeScript-Type-System.md#q3-how-do-discriminated-unions-and-exhaustive-narrowing-prevent-bugs)
18. [TypeScript generics and `keyof` relationships](./03-TypeScript-Type-System.md#q4-how-do-generics-preserve-relationships)
19. [Mapped types, conditionals, and `infer`](./03-TypeScript-Type-System.md#q8-how-do-conditional-types-distribution-and-infer-work)
20. [Runtime API validation at trust boundaries](./03-TypeScript-Type-System.md#q11-how-do-you-validate-external-api-data-at-runtime)
21. [Standalone bootstrap vs NgModules](./04-Angular-Core-and-Reactivity.md#q1-how-does-an-angular-application-start-without-an-ngmodule)
22. [Reactive forms vs template-driven forms](./04-Angular-Core-and-Reactivity.md#q3-when-do-template-driven-forms-or-reactive-forms-fit)
23. [Angular `@if`, `@for`, `track`, and `@defer`](./04-Angular-Core-and-Reactivity.md#q5-how-do-built-in-control-flow-and-change-tracking-work)
24. [Angular DI hierarchy and resolution modifiers](./04-Angular-Core-and-Reactivity.md#q7-how-does-angular-dependency-injection-resolve-a-provider)
25. [Angular routing, lazy loading, and guards](./04-Angular-Core-and-Reactivity.md#q8-how-do-routing-lazy-loading-and-guards-interact)
26. [Angular change detection and `OnPush`](./04-Angular-Core-and-Reactivity.md#q9-how-does-angular-change-detection-decide-what-to-update)
27. [Signals, `computed`, `linkedSignal`, and `effect`](./04-Angular-Core-and-Reactivity.md#q10-what-are-signals-computed-and-effect-best-used-for)
28. [Zoneless Angular change notification](./04-Angular-Core-and-Reactivity.md#q11-how-do-zoneless-apps-know-when-to-check)
29. [RxJS higher-order operators (`switchMap` vs others)](./05-Angular-RxJS-HTTP-and-Production.md#q3-how-do-map-and-its-higher-order-counterparts-differ)
30. [Subjects, `shareReplay`, and subscription leaks](./05-Angular-RxJS-HTTP-and-Production.md#q2-what-are-subjects-and-how-do-you-avoid-subscription-leaks)
31. [`HttpClient` and functional interceptor chains](./05-Angular-RxJS-HTTP-and-Production.md#q6-how-do-httpclient-and-interceptors-form-a-pipeline)
32. [Angular single-flight 401 token refresh](./05-Angular-RxJS-HTTP-and-Production.md#q7-how-do-you-refresh-a-token-without-many-login-requests)
33. [Angular state ownership and SSR hydration](./05-Angular-RxJS-HTTP-and-Production.md#q8-how-do-you-choose-state-management-for-an-angular-app)
34. [Browser navigation to rendered pixels](./06-Browser-HTML-CSS-and-Web-APIs.md#q1-what-happens-between-a-navigation-and-the-first-rendered-pixels)
35. [CSS cascade, specificity, Flexbox, and Grid](./06-Browser-HTML-CSS-and-Web-APIs.md#q3-how-do-css-cascade-inheritance-specificity-and-the-box-model-decide-the-final-style)
36. [Core Web Vitals (LCP, INP, CLS) diagnosis](./07-Performance-Security-and-Accessibility.md#q1-what-are-core-web-vitals-and-what-do-they-measure)
37. [Memory leaks and cleanup ownership](./07-Performance-Security-and-Accessibility.md#q4-how-do-you-find-and-fix-a-memory-leak-in-a-web-app)
38. [XSS sinks, CORS, CSRF, and auth boundaries](./07-Performance-Security-and-Accessibility.md#q7-how-do-csrf-cors-and-authentication-differ)
39. [Typeahead design and accessibility](./08-Frontend-Design-and-Production-Scenarios.md#q2-how-do-you-design-a-typeahead-autocomplete)
40. [Promise concurrency pool and retry coding](./08-Frontend-Design-and-Production-Scenarios.md#q8-a-javascript-promise-concurrency-and-retry-coding-problem)

## Answer like a 3–4 year engineer

Use a predictable structure. It lets the interviewer follow your reasoning and gives you a way to recover when a follow-up changes assumptions.

```text
1. Direct answer     One or two sentences with the invariant or rule.
2. Mechanism         What happens under the hood, with a diagram if useful.
3. Example           Exact output, compile error, or a step-by-step dry run.
4. Boundary          Exceptions; what version or runtime matters.
5. Production cost   Failure mode, cleanup, security, or a measured trade-off.
6. Next probe        What you would test or measure if the interview pushes.
```

Avoid “it depends” without naming the decision, “just use X” without a trade-off, “the browser renders” without a stage, “CORS prevents CSRF,” “TypeScript validates the API” because a type exists, or “signals replace RxJS.”

## A focused four-week plan

| Week | Read | Practice |
|---|---|---|
| **1 — Runtime and language** | JS 01–02, TypeScript 03 | Predict outputs closed-book; write `Promise.all`, debounce and retry without notes; explain narrowing and generics |
| **2 — Angular core** | Angular 04 | Draw component/data flow; explain DI scope; build an exhaustive state union and an accessible error form |
| **3 — Angular production** | Angular 05 | Write typeahead; compare operators; trace a single-flight refresh; test errors and stale requests |
| **4 — Platform and design** | Browser 06, performance/security/accessibility 07, scenarios 08, platform bank 11 | Trace navigation→LCP; diagnose INP/CLS; build a safe DOM example; design autocomplete and grid; run a mock |

Use the **question banks (09–11)** as spaced-recall drills alongside the four weeks: after each chapter, answer a 5-question bank slice closed-book, then check the detailed traps and follow-ups. In the final week, cover the JS/Angular/platform banks and finish with the [quick reference](./QUICK-REFERENCE.md) appendix.

Each training day: 15 minutes recall without notes, 20 minutes draw or trace a mechanism, then 20 minutes explain follow-ups aloud before rereading. Revisit missed questions after 48 hours.

## Readiness checklist

- [ ] I can draw the event loop and trace a new task/microtask ordering example.
- [ ] I can write a closure, a Promise combinator, retry and a concurrency pool and discuss cancellation.
- [ ] I can explain TypeScript erasure, structural compatibility, variance and runtime parsing.
- [ ] I can trace Angular change detection to a signal/input/event rather than repeating “checks everything.”
- [ ] I can defend DI scope, explain a route guard's limit, and diagnose a subscription leak.
- [ ] I can choose an RxJS flatten operator and separate transient HTTP failures from auth refresh.
- [ ] I can trace network→first pixels and distinguish layout, paint, composite and script costs.
- [ ] I can explain LCP, INP and CLS with a representative diagnostic.
- [ ] I can separate XSS, CORS, CSRF, token storage and server authorization.
- [ ] I can build a keyboard-accessible dialog and form with error recovery.
- [ ] I can design a typeahead and a large-data grid with a coherent server/client strategy.
- [ ] I can answer the 60 question-bank prompts in chapters 09–11 with current framework/browser caveats.
- [ ] I have completed at least three recorded 45-minute mocks.

## Full question contents

### 01 · JavaScript core and runtime

[Q1 execution and lexical environments](./01-JavaScript-Core-and-Runtime.md#q1-what-happens-when-javascript-executes-code) · [Q2 declarations and TDZ](./01-JavaScript-Core-and-Runtime.md#q2-how-do-var-let-const-and-the-tdz-really-differ) · [Q3 closures and leaks](./01-JavaScript-Core-and-Runtime.md#q3-what-is-a-closure-and-when-can-it-retain-memory) · [Q4 `this` rules](./01-JavaScript-Core-and-Runtime.md#q4-how-is-this-determined) · [Q5 prototypes and classes](./01-JavaScript-Core-and-Runtime.md#q5-how-do-prototypes-and-classes-really-work) · [Q6 coercion and equality](./01-JavaScript-Core-and-Runtime.md#q6-why-can--produce-surprising-results) · [Q7 copying and shared references](./01-JavaScript-Core-and-Runtime.md#q7-why-do-object-copies-share-state) · [Q8 ES modules](./01-JavaScript-Core-and-Runtime.md#q8-how-do-es-modules-behave-and-why-do-they-matter-for-interviews)

### 02 · Async JavaScript and coding

[Q1 event loop ordering](./02-Async-JavaScript-and-Coding.md#q1-how-does-the-browser-event-loop-order-work) · [Q2 Promise chaining](./02-Async-JavaScript-and-Coding.md#q2-how-do-promise-states-chaining-and-then-really-work) · [Q3 async/await mechanics](./02-Async-JavaScript-and-Coding.md#q3-what-does-asyncawait-actually-change) · [Q4 Promise combinators](./02-Async-JavaScript-and-Coding.md#q4-how-do-you-choose-among-all-allsettled-any-and-race) · [Q5 timers](./02-Async-JavaScript-and-Coding.md#q5-how-do-timers-fit-into-the-event-loop) · [Q6 AbortController](./02-Async-JavaScript-and-Coding.md#q6-how-does-cancellation-work-with-abortcontroller) · [Q7 retry and concurrency](./02-Async-JavaScript-and-Coding.md#q7-how-do-you-design-retry-and-concurrency-limits) · [Q8 Promise.all and debounce/throttle](./02-Async-JavaScript-and-Coding.md#q8-can-you-implement-a-promise-combinator-and-explain-debounce-versus-throttle)

### 03 · TypeScript type system

[Q1 erasure and structural typing](./03-TypeScript-Type-System.md#q1-what-does-typescript-erase-and-why-is-it-structural) · [Q2 unknown, any, never](./03-TypeScript-Type-System.md#q2-when-should-you-use-unknown-any-and-never) · [Q3 discriminated unions](./03-TypeScript-Type-System.md#q3-how-do-discriminated-unions-and-exhaustive-narrowing-prevent-bugs) · [Q4 generics and keyof](./03-TypeScript-Type-System.md#q4-how-do-generics-preserve-relationships) · [Q5 interface vs type](./03-TypeScript-Type-System.md#q5-when-should-you-choose-interface-versus-type) · [Q6 utility types](./03-TypeScript-Type-System.md#q6-how-are-utility-types-built-from-first-principles) · [Q7 mapped types](./03-TypeScript-Type-System.md#q7-how-do-mapped-types-transform-models) · [Q8 conditionals and infer](./03-TypeScript-Type-System.md#q8-how-do-conditional-types-distribution-and-infer-work) · [Q9 variance](./03-TypeScript-Type-System.md#q9-what-is-variance-and-why-can-function-types-be-unsound) · [Q10 const and literal unions](./03-TypeScript-Type-System.md#q10-why-do-as-const-and-literal-unions-replace-many-enums) · [Q11 runtime API parsing](./03-TypeScript-Type-System.md#q11-how-do-you-validate-external-api-data-at-runtime) · [Q12 strict settings](./03-TypeScript-Type-System.md#q12-what-strict-settings-and-escape-hatches-matter-most)

### 04 · Angular core and reactivity

[Q1 standalone bootstrap](./04-Angular-Core-and-Reactivity.md#q1-how-does-an-angular-application-start-without-an-ngmodule) · [Q2 component communication](./04-Angular-Core-and-Reactivity.md#q2-how-should-parent-and-child-components-communicate) · [Q3 forms](./04-Angular-Core-and-Reactivity.md#q3-when-do-template-driven-forms-or-reactive-forms-fit) · [Q4 lifecycle hooks](./04-Angular-Core-and-Reactivity.md#q4-in-what-order-do-lifecycle-hooks-run) · [Q5 built-in control flow](./04-Angular-Core-and-Reactivity.md#q5-how-do-built-in-control-flow-and-change-tracking-work) · [Q6 pipes](./04-Angular-Core-and-Reactivity.md#q6-how-do-pipes-behave) · [Q7 dependency injection](./04-Angular-Core-and-Reactivity.md#q7-how-does-angular-dependency-injection-resolve-a-provider) · [Q8 routing and guards](./04-Angular-Core-and-Reactivity.md#q8-how-do-routing-lazy-loading-and-guards-interact) · [Q9 change detection](./04-Angular-Core-and-Reactivity.md#q9-how-does-angular-change-detection-decide-what-to-update) · [Q10 signals, computed, effect](./04-Angular-Core-and-Reactivity.md#q10-what-are-signals-computed-and-effect-best-used-for) · [Q11 zoneless](./04-Angular-Core-and-Reactivity.md#q11-how-do-zoneless-apps-know-when-to-check) · [Q12 testing](./04-Angular-Core-and-Reactivity.md#q12-how-should-a-production-angular-application-be-tested)

### 05 · Angular RxJS, HTTP and production

[Q1 Observables vs Promises](./05-Angular-RxJS-HTTP-and-Production.md#q1-how-is-an-observable-different-from-a-promise) · [Q2 Subjects and leaks](./05-Angular-RxJS-HTTP-and-Production.md#q2-what-are-subjects-and-how-do-you-avoid-subscription-leaks) · [Q3 mapping operators](./05-Angular-RxJS-HTTP-and-Production.md#q3-how-do-map-and-its-higher-order-counterparts-differ) · [Q4 marble diagrams and multicasting](./05-Angular-RxJS-HTTP-and-Production.md#q4-what-are-marble-diagrams-multicasting-and-scheduling-pitfalls) · [Q5 HTTP errors and retry](./05-Angular-RxJS-HTTP-and-Production.md#q5-what-should-an-angular-service-do-with-errors) · [Q6 HttpClient and interceptors](./05-Angular-RxJS-HTTP-and-Production.md#q6-how-do-httpclient-and-interceptors-form-a-pipeline) · [Q7 token refresh](./05-Angular-RxJS-HTTP-and-Production.md#q7-how-do-you-refresh-a-token-without-many-login-requests) · [Q8 state ownership](./05-Angular-RxJS-HTTP-and-Production.md#q8-how-do-you-choose-state-management-for-an-angular-app) · [Q9 Angular performance](./05-Angular-RxJS-HTTP-and-Production.md#q9-how-should-an-angular-feature-become-faster-without-breaking-correctness) · [Q10 SSR and hydration](./05-Angular-RxJS-HTTP-and-Production.md#q10-what-changes-for-ssr-hydration-and-browser-only-apis) · [Q11 sanitization and security](./05-Angular-RxJS-HTTP-and-Production.md#q11-how-should-angular-sanitization-and-security-be-used) · [Q12 Observable/HTTP tests](./05-Angular-RxJS-HTTP-and-Production.md#q12-how-do-you-test-observable-and-http-behavior)

### 06 · Browser, HTML, CSS and Web APIs

[Q1 navigation to first pixels](./06-Browser-HTML-CSS-and-Web-APIs.md#q1-what-happens-between-a-navigation-and-the-first-rendered-pixels) · [Q2 style, layout, paint, composite](./06-Browser-HTML-CSS-and-Web-APIs.md#q2-why-are-layout-paint-and-compositing-distinct-and-what-determines-style-updates) · [Q3 cascade and box model](./06-Browser-HTML-CSS-and-Web-APIs.md#q3-how-do-css-cascade-inheritance-specificity-and-the-box-model-decide-the-final-style) · [Q4 Flexbox vs Grid and responsive](./06-Browser-HTML-CSS-and-Web-APIs.md#q4-when-should-you-use-flexbox-and-when-grid) · [Q5 events and delegation](./06-Browser-HTML-CSS-and-Web-APIs.md#q5-how-do-events-propagate-and-when-does-delegation-help) · [Q6 storage APIs](./06-Browser-HTML-CSS-and-Web-APIs.md#q6-how-do-localstorage-sessionstorage-cookies-and-indexeddb-differ) · [Q7 HTTP caching and CORS](./06-Browser-HTML-CSS-and-Web-APIs.md#q7-how-do-http-caching-and-cors-differ)

### 07 · Performance, security and accessibility

[Q1 Core Web Vitals](./07-Performance-Security-and-Accessibility.md#q1-what-are-core-web-vitals-and-what-do-they-measure) · [Q2 loading optimization](./07-Performance-Security-and-Accessibility.md#q2-how-do-you-optimize-loading-without-making-the-page-fragile) · [Q3 interactions and CLS](./07-Performance-Security-and-Accessibility.md#q3-how-do-you-diagnose-a-long-interaction-or-layout-shift) · [Q4 memory leaks](./07-Performance-Security-and-Accessibility.md#q4-how-do-you-find-and-fix-a-memory-leak-in-a-web-app) · [Q5 caching and lazy loading](./07-Performance-Security-and-Accessibility.md#q5-how-do-bundle-strategy-and-caching-differ-from-lazy-loading) · [Q6 XSS and DOM sinks](./07-Performance-Security-and-Accessibility.md#q6-how-does-xss-work-and-how-do-you-remove-a-dom-sink) · [Q7 CSRF, CORS and auth](./07-Performance-Security-and-Accessibility.md#q7-how-do-csrf-cors-and-authentication-differ) · [Q8 accessible components](./07-Performance-Security-and-Accessibility.md#q8-how-do-you-design-an-accessible-component-and-test-accessibility) · [Q9 semantics and ARIA](./07-Performance-Security-and-Accessibility.md#q9-how-do-you-choose-appropriate-semantics-and-aria) · [Q10 ship review](./07-Performance-Security-and-Accessibility.md#q10-what-would-you-review-before-shipping-a-frontend-change)

### 08 · Design and production scenarios

[Q1 45-minute design framework](./08-Frontend-Design-and-Production-Scenarios.md#q1-how-do-you-structure-a-45-minute-frontend-design-interview) · [Q2 typeahead](./08-Frontend-Design-and-Production-Scenarios.md#q2-how-do-you-design-a-typeahead-autocomplete) · [Q3 scalable grid/dashboard](./08-Frontend-Design-and-Production-Scenarios.md#q3-how-do-you-design-a-scalable-data-grid-or-dashboard) · [Q4 form/mutation states](./08-Frontend-Design-and-Production-Scenarios.md#q4-what-states-should-a-form-or-mutation-design-cover) · [Q5 modal recovery](./08-Frontend-Design-and-Production-Scenarios.md#q5-a-dialog-traps-keyboard-focus-scrolls-the-page-and-has-duplicate-save-actions-what-is-your-recovery-plan) · [Q6 event emitter](./08-Frontend-Design-and-Production-Scenarios.md#q6-write-a-javascript-event-emitter-with-on-off-and-oncewhat-are-the-traps) · [Q7 offline drafts/sync](./08-Frontend-Design-and-Production-Scenarios.md#q7-design-offline-drafts-and-synchronizationwhat-can-go-wrong) · [Q8 concurrency/retry coding](./08-Frontend-Design-and-Production-Scenarios.md#q8-a-javascript-promise-concurrency-and-retry-coding-problem) · [Q9 safe deployment](./08-Frontend-Design-and-Production-Scenarios.md#q9-how-do-you-make-a-large-frontend-deployment-safe-to-release)

### 09 · JavaScript question bank

[Q1 hoisting and function forms](./09-JavaScript-Question-Bank.md#q1-what-is-hoisting-and-how-do-function-forms-differ) · [Q2 pass by value/reference](./09-JavaScript-Question-Bank.md#q2-are-objects-passed-by-reference-or-by-value) · [Q3 call/apply/bind and bind polyfill](./09-JavaScript-Question-Bank.md#q3-what-is-the-difference-between-call-apply-and-bind-can-you-implement-bind) · [Q4 arrow vs normal functions](./09-JavaScript-Question-Bank.md#q4-how-do-arrow-functions-differ-from-normal-functions) · [Q5 new/prototypes/instanceof](./09-JavaScript-Question-Bank.md#q5-how-do-new-prototypes-and-instanceof-work-can-you-implement-them) · [Q6 descriptors, getters, freezing](./09-JavaScript-Question-Bank.md#q6-how-do-property-descriptors-getters-and-object-freezing-work) · [Q7 iterables, generators, async generators](./09-JavaScript-Question-Bank.md#q7-what-are-iterables-iterators-generators-and-async-generators) · [Q8 Map/Set vs objects, WeakMap/WeakSet](./09-JavaScript-Question-Bank.md#q8-when-should-you-use-mapset-versus-objectsarrays-and-what-are-weakmapweakset-for) · [Q9 array mutation, sparse arrays, sort](./09-JavaScript-Question-Bank.md#q9-which-array-methods-mutate-how-do-sparse-arrays-behave-and-how-do-you-sort-safely) · [Q10 implement reduce](./09-JavaScript-Question-Bank.md#q10-implement-arrayprototypereduce-from-scratch-what-edge-cases-matter) · [Q11 currying and partial application](./09-JavaScript-Question-Bank.md#q11-how-do-you-implement-currying-and-partial-application) · [Q12 memoization and cache keys](./09-JavaScript-Question-Bank.md#q12-how-do-you-implement-memoization-and-what-can-go-wrong-with-cache-keys) · [Q13 deep clone and structuredClone](./09-JavaScript-Question-Bank.md#q13-how-do-you-write-a-deep-clone-and-why-is-structuredclone-usually-better) · [Q14 flatten and edge cases](./09-JavaScript-Question-Bank.md#q14-implement-flatten-for-nested-arrays-what-edge-cases-should-you-discuss) · [Q15 JSON.stringify/parse traps](./09-JavaScript-Question-Bank.md#q15-what-are-the-traps-in-jsonstringify-and-jsonparse) · [Q16 errors and async failures](./09-JavaScript-Question-Bank.md#q16-how-do-you-handle-errors-and-async-failures-properly) · [Q17 CommonJS vs ES modules](./09-JavaScript-Question-Bank.md#q17-how-do-commonjs-and-es-modules-differ-and-what-matters-in-bundlers) · [Q18 for...in/of, Object.keys, spread](./09-JavaScript-Question-Bank.md#q18-what-is-the-difference-between-forin-forof-objectkeys-and-spread) · [Q19 optional chaining/nullish/logical assignment](./09-JavaScript-Question-Bank.md#q19-what-are-the-rules-and-traps-of-optional-chaining-nullish-coalescing-and-logical-assignment) · [Q20 Symbols and coercion](./09-JavaScript-Question-Bank.md#q20-what-are-symbols-and-well-known-symbols-and-how-does-object-coercion-work)

### 10 · Angular question bank

[Q1 components/directives/pipes and host directives](./10-Angular-Question-Bank.md#q1-what-are-the-differences-between-components-directives-and-pipes-and-when-do-you-write-a-custom-directive) · [Q2 ng-template, ng-container, ng-content, NgTemplateOutlet](./10-Angular-Question-Bank.md#q2-how-do-ng-template-ng-container-ng-content-and-ngtemplateoutlet-differ) · [Q3 view encapsulation and style leakage](./10-Angular-Question-Bank.md#q3-what-are-angulars-view-encapsulation-modes-and-how-do-component-styles-leak) · [Q4 signal inputs, outputs, models, queries](./10-Angular-Question-Bank.md#q4-how-do-signal-inputs-outputs-models-and-queries-improve-component-apis) · [Q5 effect, untracked, cleanup, afterRenderEffect](./10-Angular-Question-Bank.md#q5-how-do-effect-untracked-cleanup-and-afterrendereffect-differ) · [Q6 typed dynamic reactive forms and async validation](./10-Angular-Question-Bank.md#q6-how-do-you-build-a-typed-dynamic-reactive-form-with-async-validation) · [Q7 params, query params, resolvers, CanMatch guards](./10-Angular-Question-Bank.md#q7-how-do-params-query-params-resolvers-and-canmatch-guards-differ-in-angular-routing) · [Q8 resource/httpResource vs RxJS](./10-Angular-Question-Bank.md#q8-when-should-you-use-resource-or-httpresource-instead-of-manual-rxjs) · [Q9 InjectionToken, multi providers, provideAppInitializer](./10-Angular-Question-Bank.md#q9-how-do-injectiontoken-multi-providers-and-provideappinitializer-work) · [Q10 inject() context and DestroyRef cleanup](./10-Angular-Question-Bank.md#q10-how-does-inject-context-work-and-how-should-you-manage-cleanup-with-destroyref) · [Q11 SSR render modes and hydration](./10-Angular-Question-Bank.md#q11-how-do-angular-ssr-render-modes-and-hydration-work-together) · [Q12 testing components, routes, HTTP](./10-Angular-Question-Bank.md#q12-how-do-you-test-modern-angular-components-routes-and-http) · [Q13 dynamic components and cleanup](./10-Angular-Question-Bank.md#q13-how-do-you-create-components-dynamically-in-angular-and-how-do-you-clean-them-up) · [Q14 accessible Angular widgets with CDK](./10-Angular-Question-Bank.md#q14-how-do-you-build-accessible-angular-widgets-with-the-cdk) · [Q15 global and HTTP error handling](./10-Angular-Question-Bank.md#q15-how-should-an-angular-app-handle-global-and-http-errors) · [Q16 HttpClient XSRF/CSRF protection and limits](./10-Angular-Question-Bank.md#q16-how-does-angular-httpclient-protect-against-xsrfcsrf-and-what-are-its-limits) · [Q17 file upload with progress and cancellation](./10-Angular-Question-Bank.md#q17-how-do-you-upload-a-file-in-angular-with-progress-and-cancellation) · [Q18 optimized images and deferred views](./10-Angular-Question-Bank.md#q18-how-do-you-optimize-images-and-defer-heavy-angular-views) · [Q19 scalable Angular architecture](./10-Angular-Question-Bank.md#q19-how-do-you-structure-a-scalable-angular-application) · [Q20 safe legacy Angular modernization](./10-Angular-Question-Bank.md#q20-how-do-you-modernize-a-legacy-angular-codebase-safely)

### 11 · Frontend platform question bank

[Q1 CSS positioning, containing blocks, stacking contexts](./11-Frontend-Platform-Question-Bank.md#q1-how-do-css-positioning-containing-blocks-and-stacking-contexts-actually-work) · [Q2 CSS units, container queries, logical properties](./11-Frontend-Platform-Question-Bank.md#q2-which-css-units-container-queries-and-logical-properties-should-you-use-for-responsive-design) · [Q3 CSS animation, compositor cost, reduced motion](./11-Frontend-Platform-Question-Bank.md#q3-how-do-css-animations-and-transforms-work-what-costs-compositor-work-and-how-do-you-respect-reduced-motion) · [Q4 efficient DOM updates and layout thrashing](./11-Frontend-Platform-Question-Bank.md#q4-how-do-you-update-the-dom-efficiently-and-avoid-layout-thrashing) · [Q5 Fetch API production semantics](./11-Frontend-Platform-Question-Bank.md#q5-what-production-semantics-matter-when-using-the-fetch-api) · [Q6 Intersection/Resize/Mutation/PerformanceObserver](./11-Frontend-Platform-Question-Bank.md#q6-when-do-you-use-intersectionobserver-resizeobserver-mutationobserver-and-performanceobserver) · [Q7 Web Workers, structured clone, transferables, SharedArrayBuffer](./11-Frontend-Platform-Question-Bank.md#q7-how-do-web-workers-work-including-structured-clone-transferables-and-sharedarraybuffer-constraints) · [Q8 Service Workers/PWA caching and updates](./11-Frontend-Platform-Question-Bank.md#q8-how-do-service-workers-and-pwas-cache-content-and-how-do-you-update-them-safely) · [Q9 History API routing, focus, scroll, deep-link fallback](./11-Frontend-Platform-Question-Bank.md#q9-how-does-history-api-routing-work-in-an-spa-and-how-do-you-handle-focus-scroll-and-deep-link-fallback) · [Q10 WebSocket vs SSE vs polling](./11-Frontend-Platform-Question-Bank.md#q10-how-do-you-choose-between-websocket-server-sent-events-and-polling-for-real-time-updates) · [Q11 CSP, Trusted Types, iframe sandbox, COOP/COEP/CORP, Permissions-Policy](./11-Frontend-Platform-Question-Bank.md#q11-how-do-csp-trusted-types-iframe-sandbox-coopcoepcorp-and-permissions-policy-fit-together) · [Q12 auth architecture, cookies/BFF vs tokens, OIDC PKCE, CSRF/XSS/refresh rotation](./11-Frontend-Platform-Question-Bank.md#q12-how-should-you-design-frontend-authentication-session-cookiesbff-vs-tokens-oidc-pkce-and-csrfxssrefresh-rotation) · [Q13 responsive images and fonts for LCP/CLS](./11-Frontend-Platform-Question-Bank.md#q13-how-do-you-optimize-responsive-images-and-web-fonts-for-lcp-and-cls-and-which-metrics-matter) · [Q14 large lists and dashboards](./11-Frontend-Platform-Question-Bank.md#q14-how-do-you-render-very-large-lists-and-dashboards-efficiently-and-accessibly) · [Q15 accessible forms, validation, error summaries, live regions](./11-Frontend-Platform-Question-Bank.md#q15-how-do-you-build-accessible-forms-with-validation-error-summaries-and-live-regions) · [Q16 scalable frontend across teams](./11-Frontend-Platform-Question-Bank.md#q16-how-do-you-architect-a-scalable-frontend-across-multiple-teams) · [Q17 micro-frontends and Module Federation/iframes/server composition](./11-Frontend-Platform-Question-Bank.md#q17-what-are-the-trade-offs-of-micro-frontends-and-how-do-module-federation-iframes-and-server-side-composition-compare) · [Q18 testing strategy and flake control](./11-Frontend-Platform-Question-Bank.md#q18-what-should-a-frontend-testing-strategy-include-and-how-do-you-keep-tests-fast-and-non-flaky) · [Q19 Web Components, Shadow DOM, slots, forms/a11y/SSR](./11-Frontend-Platform-Question-Bank.md#q19-how-do-web-components-work-including-custom-elements-shadow-dom-slots-and-formaccessibilityssr-concerns) · [Q20 bundlers, tree shaking, code splitting, caching, source maps, budgets](./11-Frontend-Platform-Question-Bank.md#q20-how-do-modern-frontend-bundlersbuild-pipelines-handle-tree-shaking-code-splitting-caching-source-maps-and-budgets)

### Appendix · Quick reference

[Five-minute recall: JavaScript, async, TypeScript, Angular, browser, security, accessibility, design prompts](./QUICK-REFERENCE.md)
