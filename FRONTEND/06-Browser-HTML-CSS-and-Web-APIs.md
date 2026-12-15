# 06 · Browser HTML, CSS, and Web APIs: Interview Deep Dive

> **Level:** Intermediate → Advanced  
> **Interview Frequency:** ★★★★★  
> **Prerequisites:** [JavaScript core](./01-JavaScript-Core-and-Runtime.md), [async JavaScript](./02-Async-JavaScript-and-Coding.md)  
> **Last Updated:** 2026

This chapter links browser mechanism to visible product behavior. Interviewers expect candidates to trace the path from HTML response to rendered pixels and explain layout, styling, events, storage, caching, and cross-origin rules without falling back to imprecise slogans. Use examples where the browser constructs and updates the DOM independently from the JavaScript call stack.

## Interview map

- [Q1–Q2: navigation, rendering, and critical path](#q1-what-happens-between-a-navigation-and-the-first-rendered-pixels)
- [Q3–Q4: CSS, layout, and responsive design](#q3-how-do-css-cascade-inheritance-specificity-and-the-box-model-decide-the-final-style)
- [Q5: events and delegation](#q5-how-do-events-propagate-and-when-does-delegation-help)
- [Q6–Q7: browser storage, caching, and CORS](#q6-how-do-localstorage-sessionstorage-cookies-and-indexeddb-differ)

---

## Q1. What happens between a navigation and the first rendered pixels?

**30-second answer.** The browser resolves the URL, reuses or opens a connection with cache and security rules, and receives an HTML response. It parses HTML into a DOM, discovers CSS, JS, images and fonts, and builds a CSSOM, render tree, layout, paint commands, and composited layers before showing pixels. Parser-discovered resources can delay parsing or rendering. Async/deferred scripts and preloads can improve discovery but do not preempt all bottlenecks.

```mermaid
sequenceDiagram
    participant U as Browser
    participant S as Server or cache
    U->>U: Resolve URL, connection, caches, cookies
    U->>S: HTTP request
    S-->>U: HTML stream arrives
    U->>U: Parse HTML into DOM and discover resources
    U->>S: Fetch CSS, blocking scripts, and assets
    U->>U: Build CSSOM and execute eligible scripts
    U->>U: Build render tree, layout, paint, composite
    U-->>U: Present pixels and process input
```

**Deep mechanics.** HTML and CSS parsing can be incremental. Parser-inserted scripts, including render-blocking scripts depending on location, can block HTML parsing until fetched and executed. A stylesheet can delay rendering while the browser builds style information. `<script defer>` preserves execution order after document parsing and defers DOMContentLoaded waits; `<script type="module">` is deferred by default. `<script async>` downloads independently and executes as soon as possible, without absolute module dependency-order guarantees. These behaviors differ by resource type and context.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <link rel="preload" href="/assets/hero.webp" as="image" />
    <link rel="stylesheet" href="/css/site.css" />
    <script type="module" src="/js/app.js"></script>
  </head>
  <body>
    <main id="app"><h1>Ready content</h1></main>
  </body>
</html>
```

The browser can parse the hero image early because it is declared, but preload only tells it to fetch early—it does not make an unusable image compete forever. Too many high-priority preloads can contend with critical resources.

**Trap and production consequence.** The DOM is not the bytes, and the render tree is not simply the DOM plus CSSOM: display-none elements may have DOM nodes but no layout boxes, while pseudo-elements can contribute rendered objects without ordinary DOM nodes. A script attached with `async` may run before an earlier module, but not always in a pattern that matches a hand-wavy “later” assumption. Inspect network waterfall, main-thread tasks, and the first response when diagnosing initial loading. SSR can present useful HTML while client code becomes interactive later.

**Follow-up: when does DOMContentLoaded fire?** After HTML parsing and deferred scripts finish, but not while waiting for every asynchronous image or script. The load event waits for loadable resources. Neither indicates a specific interaction responsiveness result.

---

## Q2. Why are layout, paint, and compositing distinct, and what determines style updates?

**30-second answer.** Style determines computed styles; layout computes boxes and positions; paint rasterizes drawing instructions; compositing combines layers on screen. Layout-affecting changes can force geometry recomputation for other elements; paint changes can need raster work without geometry changes; transform/opacity animations may be composited without layout. Browser rendering may skip work and run off the main thread, so “every change triggers layout” is wrong.

```mermaid
flowchart LR
    S["DOM + CSSOM"] --> T["Style / render tree"]
    T --> L["Layout: boxes and geometry"]
    L --> P["Paint: pixels or display list"]
    P --> C["Composite layers"]
    L -. "element size/font change" .-> T
    P -. "visual change only" .-> P
    C -. "transform/opacity often" .-> C
```

**Deep mechanics.** Reading geometry such as `offsetHeight` after a style mutation can force the browser to flush style/layout synchronously. Repeating reads and writes in a loop can cause layout thrashing; batch reads, then apply writes, or use an animation-driven measure/write boundary.

```javascript
const list = document.querySelector('#results');
const measurements = Array.from(list.children, row => row.getBoundingClientRect());
list.classList.add('is-compact'); // Read all, then write once.
measurements.forEach((box, index) => {
  console.log(index, Math.round(box.width));
});
```

CSS animations using transforms and opacity frequently qualify for compositor work, but the browser decides and a very large composited layer can consume memory. `will-change: transform` can suggest a layer; applying it to every item wastes memory and can degrade performance. `contain` and card/lazy content rendering can limit the scope of work but need measurement and correct layout assumptions.

**Trap and production consequence.** Separating layout/paint doesn't mean “zero cost.” Coordinate on `requestAnimationFrame` for visual updates; don't update styles in a per-frame loop unless required. Consider replacing animated geometry (top/left/width/height) with transform where it provides the same visual behavior. CSS pseudo-elements may participate in styling without existing as DOM objects. Use Performance panel and Layers tools to see actual style/layout reflow and raster work rather than assuming every transition has the same cost.

**Follow-up: how does `visibility: hidden` differ from `display: none`?** `display: none` normally removes the element's layout boxes; `visibility: hidden` reserves layout space but does not paint the element. Neither is a generic way to hide content only from assistive technology. Use HTML `hidden` or appropriate CSS only when you intentionally hide content from all users, and continue managing keyboard focus.

---

## Q3. How do CSS cascade, inheritance, specificity, and the box model decide the final style?

**30-second answer.** Styles originate from user-agent, user, author, origins and cascade layers. For competing normal declarations, origins/layers, specificity, and source order determine precedence. Inheritance applies only to inheritable CSS properties and only when an element has no specified value; most layout and spacing properties do not inherit. The box model starts with `content`, plus `padding`, `border`, and `margin`. `box-sizing: border-box` makes specified width/height include content, padding and border.

```text
origin / cascade layer, importance -> specificity (inline, ID, class/attr/pseudo-class, type)
                                    -> source order for still-equal declarations
```

```css
@layer reset, base, components, utilities;

@layer base {
  .card { padding: 1rem; }
}
@layer components {
  .card.featured { border-color: #2457c5; }
}
@layer utilities {
  .stack-8 { display: grid; gap: 0.5rem; }
}
```

**Deep mechanics.** Cascade layers order entire style groups: a later layer can beat an earlier one regardless of a higher-selector-specificity rule inside the earlier layer. `!important` reverses layer priority within an origin and should be an exception, not a way to fight architecture. Inline styles and their `!important` have separate cascade precedence; selectors like `:is()` and `:where()` have specific specificity behavior: `:where()` has zero specificity, which helps theming or resets. A declaration's value can be `inherit`, `initial`, `unset`, `revert`, or a keyword such as `auto`; these are not interchangeable.

```css
* { box-sizing: border-box; }
.card {
  width: 320px;
  padding: 16px;
  border: 2px solid #bbb;
}
```
With content-box the outer width can include margins beyond 320; border-box includes padding and border in the declared width, still not margin. Intrinsic widths and flex/grid sizing complicate the relationship between specified dimensions and available space. Use a reset/document convention rather than expecting width to behave as one universal model.

**Trap and production consequence.** A sticky element failing can be due to an ancestor's `overflow`, a stacking context, or the scroll container, not simply a missing z-index. A huge `z-index` cannot reliably escape a stacking context. CSS shorthand properties can silently reset longhands. In a real style bug, inspect computed values, matched rules, layers, inherited properties, and layout containers before adding another override. Avoid specificity wars when a simpler, consistent cascade structure will do.

**Follow-up: how do you create an accessible custom focus ring?** Use `:focus-visible` with a clear indicator visible against the surrounding background, and let keyboard users see focus without forcing a persistent ring on mouse clicks. Don't remove outlines without an explicit visible replacement. High-contrast, forced-color, reduced-motion, and zoom states should be tested, not assumed from a default palette.

---

## Q4. When should you use Flexbox, and when Grid?

**30-second answer.** Flexbox distributes items along one axis and is good for toolbars, action rows, and flexible item spacing where content size matters. Grid defines a two-dimensional row and column structure for page regions, card galleries, and named alignment tracks. The choice is about the layout relationship. They are often combined: Grid positions the page, while a Flex toolbar inside it handles its item flow.

```css
.page {
  display: grid;
  grid-template-columns: minmax(0, 2fr) minmax(16rem, 1fr);
  gap: 1.5rem;
}
.toolbar {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
  align-items: center;
}
.toolbar .primary { margin-left: auto; }
```

**Deep mechanics.** A flex main axis is determined by `flex-direction`; `justify-content` distributes along it, `align-items` aligns across it. `flex-grow`, `flex-shrink`, and `flex-basis` determine sharing and basis. A flex item's default `min-width: auto` can prevent it from shrinking below its min-content width; a shrinkable truncating item may need `min-width: 0` plus an explicit overflow policy. A grid track with `minmax(0, 1fr)` similarly avoids refusing to shrink around long strings or embedded charts.

**Trap and production consequence.** Grid can overlap matching-cell items, which may help a hero overlay but must remain accessible. `order`, grid areas, and absolute positioning can make visual order diverge from DOM source order. Keyboard focus follows DOM order, so contradictory visual order can confuse users. Layout should work with long translations, zoom, and narrow widths. `auto-fit`/`auto-fill` with `minmax` is useful for a collection; column count intentionally changes with available width. The product behavior decides between flexible columns and fixed alignment. Container queries let a component respond to its layout container's width rather than the global viewport; media queries still matter for input mode and global conditions. Component breakpoints need sensible ancestor container definitions.

**Follow-up: what is logical CSS?** Prefer `padding-inline`, `margin-block`, `inline-size`, and other logical properties when they describe flow relative to writing direction. In a right-to-left locale, inline starts on the right. This avoids guessing left/right when the design should mirror. It is not a complete i18n strategy: bidirectional text and mixed-direction content need testing too.

---

## Q5. How do events propagate, and when does delegation help?

**30-second answer.** An event moves from `window` through ancestors to its target in the capture phase, reaches the target, then bubbles through ancestors for many but not all event types. `target` is where it originated; `currentTarget` is the element whose listener is running. Delegation uses one listener on a stable ancestor to handle events for current and future children. Some events do not bubble, and stopping propagation can break other features.

```text
window -> document -> section -> ul -> button
  capture                |      |       |
                         |      |       |  target phase
                         |      |       v
bubble   <-------------- ul <--- section <-- window
```

```typescript
import { Component, signal } from '@angular/core';
export interface Row { id: number; name: string }

@Component({
  selector: 'app-user-table',
  template: `<table><tbody (click)="onClick($event)">@for (row of rows(); track row.id) {
    <tr [attr.data-row-id]="row.id"><td><button type="button" [attr.data-action]="'edit'">Edit</button><button type="button" [attr.data-action]="'delete'">Delete</button></td><td>{{ row.name }}</td></tr>
  }</tbody></table>`,
})
export class UserTable {
  readonly rows = signal<Row[]>([]);
  onClick(event: MouseEvent) {
    const target = event.target instanceof Element ? event.target : null;
    const actionButton = target?.closest<HTMLElement>('button[data-action]');
    if (!actionButton || !(event.currentTarget instanceof HTMLElement) || !event.currentTarget.contains(actionButton)) return;
    const row = actionButton.closest<HTMLElement>('tr')?.dataset.rowId;
    if (!row) return;
    this.handle(actionButton.dataset.action, Number(row));
  }
  handle(action: string | undefined, rowId: number) { /* command with loading/error state */ }
}
```

The `contains` guard matters with nested delegators and described shadow-DOM boundaries. The handler acts only for a contract-bearing button element. Use disabled state correctly, and plan for a delete row disappearing before an asynchronous confirm/cancel response arrives.

**Trap and production consequence.** For example, `scroll` does not bubble from elements; use capture or a listener directly on the scroll container. Focus-related delegation needs care. For a custom menu, handle focus, Escape, outside click, and pointer interactions, not just click. Capture can intercept before descendants; don't stop events on every element merely to make a feature work. `preventDefault()` prevents the browser's default action, not all other listeners; `stopPropagation()` stops further propagation, while `stopImmediatePropagation()` also stops siblings on the same element. Let native buttons and links keep keyboard and semantic behavior. Event delegation can improve listener overhead for large lists, but a focused button click may still be clearer than a giant ancestor handler.

**Follow-up: what smokescreen bugs show up with delegation?** A click on a deeply nested icon or overlay gets matched to the wrong row, removed rows hit stale closures, or a component expects a native target but gets a child node. Use `closest` with the intended element and stable data IDs, not numeric positions. Manage the listener's lifecycle on the actual owner. A framework component may also expose typed events; use delegation when its centralization and fewer listeners solve a measured problem, not to bypass all component contracts.

---

## Q6. How do localStorage, sessionStorage, cookies, and IndexedDB differ?

**30-second answer.** `localStorage` and `sessionStorage` are synchronous string key/value storage scoped to an origin; localStorage persists generally until cleared while sessionStorage is tied to a tab/window session. Cookies are sent with matching HTTP requests and have domain/path, expiry, Secure and HttpOnly attributes. IndexedDB is an asynchronous transactional browser database for larger structured data. Pick by persistence, size, HTTP access, security and API suitability.

| API | Lifetime/scope | Access | Fit and caution |
|---|---|---|---|
| `localStorage` | Origin, persists | JS, sync | Small preferences; parse/version strings, no automatic transport |
| `sessionStorage` | Per top-level session/tab | JS, sync | Per-tab UI draft; not durable business storage |
| Cookies | Domain/path/expiry; session/persistent | HTTP, JS unless HttpOnly | Session/CSRF contracts; size limited, sent on matching requests |
| IndexedDB | Origin transaction database | Async indexed stores | Larger structured/offline data; schema upgrades and transactions |

**Deep mechanics.** `localStorage` can throw for quota/security/storage-disabled reasons; events from other tabs can change shared data. Store versioned JSON with a schema and runtime parsing on read, so malformed old data doesn't crash app start. IndexedDB version upgrades and async transactions require design, but object stores and indexes avoid synchronous main-thread storage for larger datasets. Multiple tabs can hold stale cached state; subscribe to `storage` events or use a coordination protocol when edits must stay coherent. Local state is not authoritative financial data.

**Trap and production consequence.** Don't place session tokens in localStorage “because it's easy” without discussing XSS exposure, cookie/CSRF needs, and cross-site risks. localStorage and sessionStorage are accessible to same-origin XSS. Cookies marked `Secure` are sent over HTTPS; same-site or HTTP-controlled attributes constrain sending, but `HttpOnly` does not stop XSS from making authenticated requests through the browser. `SameSite` limits cross-site sending in applicable browsers and flows; check actual top-level/redirect/auth requirements. Cookie attributes don't validate content. A cookie sent with every request adds payload when unused. A cross-site cookie requires deliberate CORS, origin and cookie settings; never generalize a development setup. Do not store secrets in URLs, logs, or localStorage access tokens.

**Follow-up: can storing user/role values client-side enforce authorization?** No. Those values can be modified. Signed/verified server-side credentials plus fresh server checks decide. The client may mirror roles only to adjust presentation.

---

## Q7. How do HTTP caching and CORS differ?

**30-second answer.** HTTP caching decides whether a cached representation can be reused and why. CORS is a browser policy that permits JavaScript access to cross-origin responses that would otherwise be blocked. CORS does **not** protect a resource from direct HTTP requests, is not authentication, and is not a CSRF defense. `fetch` may reject before the caller can read a response if the server does not return needed CORS headers; devtools may still show the network exchange.

```text
Same-origin: page A requests A -> permitted, subject to normal security rules
Cross-origin: page A requests B -> Server B defines browser JS access through CORS response headers
  Cookies/credentials add rules; an allowed-origin wildcard cannot accompany credentials
  Simple request vs preflight depends on method/headers/content type etc.
  Browser can send a request and still block JS from reading its response.
```

**Deep mechanics.** `Origin` identifies the requesting page's origin. The server can return `Access-Control-Allow-Origin` for that origin and, when required, `Access-Control-Allow-Credentials: true`. Server logic still authenticates and checks the origin; do not reflect untrusted origins indiscriminately. A preflight `OPTIONS` tests whether method and headers are allowed. Preflight results can be cached under the relevant policies; repeated preflights can add latency.

CORS is distinct from framing protections and Content Security Policy. CSRF involves the browser automatically making a credentialed cross-site request even if malicious script cannot read the response. A browser-blocked response does not mean no state-changing request reached the server. Cookie-authenticated mutations need an appropriate CSRF strategy, including a suitable token, origin/method/content-type checks, and actual session policy. `SameSite` reduces some attacks but does not replace CSRF validation.

**Trap and production consequence.** HTTP cache headers control freshness and reuse. If responses vary by Authorization, cookies, origin, or another request header, coordinate caching with `Vary` and privacy policy so one user's cached response isn't served to another. CORS preflight success does not prove authorization is correct; check server access rules independently. Report CORS failures as configuration/network errors, not blindly “offline”: check request headers, origin, redirects, credentials, and server logs. CORS applies to browser reads; it does not prevent an authorized or unauthorized direct HTTP client from reaching the endpoint.

**Follow-up: why can a request succeed in Postman but fail in the browser?** Postman is not running your JavaScript on a page that enforces browser CORS access. The server must permit the browser app's origin and satisfy preflight/credentials rules. Curl succeeding shows network/server behavior, not JavaScript read permissions.

---

## Chapter recap and practical drills

- Trace the network → DOM/CSSOM → render → display path and identify where scripts, CSS, and images can delay work.
- Explain rendering updates separately from network or parse costs; interpret host dimensions, computed style, and layout relationships.
- Name the precise CSS mechanism behind specificity, inheritance, box sizing, overflow, and stacking issues.
- Choose one layout dimension or two purposefully; semantic UI can't be created by reordering DOM away from keyboard focus.
- Explain event propagation and use delegation with stable element and row identities.
- Browser storage and cookies have persistence, transport, and security trade-offs. They are not authorization guarantees.
- Caching is freshness and sharing; CORS is browser read permissions; CSRF is about unwanted sent actions. Don't solve one by naming another.

Next: [performance, security, and accessibility](./07-Performance-Security-and-Accessibility.md) and [frontend design scenarios](./08-Frontend-Design-and-Production-Scenarios.md).
