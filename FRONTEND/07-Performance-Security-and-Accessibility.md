# 07 · Performance, Security, and Accessibility: Interview Deep Dive

> **Level:** Intermediate → Advanced  
> **Interview Frequency:** ★★★★★  
> **Prerequisites:** [browser internals](./06-Browser-HTML-CSS-and-Web-APIs.md), [Angular production topics](./05-Angular-RxJS-HTTP-and-Production.md)  
> **Last Updated:** 2026

This chapter treats performance, security, and accessibility as engineering constraints on real user flows. Performance measurements, accessibility behavior, and security isolation must be verified in the context of the user's device, network, and permissions.

A production interview asks for evidence-led trade-offs. Use a symptom from real usage, a measurement to distinguish causes, and a change whose effect can be verified. Performance, security, and accessibility each depend on the same underlying foundations: clear page structure, safe HTML and URL handling, correct event and focus management, and avoiding assumptions about a user's device or script privilege.

## Interview map

- [Q1–Q3: Core Web Vitals, loading, and layout stability](#q1-what-are-core-web-vitals-and-what-do-they-measure)
- [Q4–Q5: memory and caching](#q4-how-do-you-find-and-fix-a-memory-leak-in-a-web-app)
- [Q6–Q7: XSS and request-security boundaries](#q6-how-does-xss-work-and-how-do-you-remove-a-dom-sink)
- [Q8–Q10: accessibility, semantics, and ship review](#q8-how-do-you-design-an-accessible-component-and-test-accessibility)

---

## Q1. What are Core Web Vitals, and what do they measure?

**30-second answer.** The three Core Web Vitals focus on loading, interactivity, and visual stability. **LCP** measures when the largest contentful paint in the current viewport is rendered. **INP** measures interaction latency across clicks/taps/key presses using the interaction start and its next render paint. **CLS** measures unexpected shifts with the impact fraction × distance fraction over a session window. Current Google Web Vitals guidance lists p75 field metrics of LCP ≤ 2.5 seconds, INP ≤ 200 milliseconds, and CLS ≤ 0.1; field performance is measured on real visits, not just a fast desktop.

| Metric | Question | Example cause | Diagnostic direction |
|---|---|---|---|
| LCP | When does key content appear? | Slow TTFB, late image, client-rendered hero | Critical response, asset discovery and priority |
| INP | What happens from an interaction to the next paint? | Long JS task, slow event handler or render | Break main-thread work, reduce or optimize event/render work |
| CLS | Does the page jump unexpectedly? | Unreserved image, late banner, font swap | Reserve intentional space, avoid injected layout shifts |

```mermaid
flowchart LR
    A["User click or keydown"] --> B["Input delay (main thread busy?)"]
    B --> C["Event handlers run"]
    C --> D["Style, layout, paint"]
    D --> E["Next frame presented (INP ends)"]
```

```text
User click at t0 -> input delay -> event handler -> work -> next paint
                                     |             |
                                   main thread     main thread
INP uses a high-percentile observed interaction latency over real visits.

Layout shift: an element moves from (x0, y0) to (x1, y1)
impact fraction × distance fraction contributes to CLS for an unexpected shift.
```

**Deep mechanics.** Lab tools and field data serve different purposes. Lighthouse or browser traces show a controlled trace and opportunities; CrUX/Real User Data can show the visitor population's distribution. Core Web Vitals are high-level user signals, not a complete quality definition. Opening a report or transformed data might have an LCP threshold while a critical action is slow; use other measures for that. INP uses the longest interaction duration associated with one interaction under the metric's processing rules, so optimizing an average report is incomplete. Webpack/compression size is not equivalent to transfer or decode cost on a real network.

**Trap and production consequence.** LCP can be an image or text block. An exceptionally efficient hero image can still be delayed by an earlier blocking script or a sleepy origin. CLS allows expected user-initiated changes under its rules; forced CSS animations with layout changes and an injected advertisement that jumps content are different. Never use layout-animation properties to “animate layout” where a transform animation fits. You should identify the actual LCP element, slow interactions, or shift sources with browser tooling and test over throttled networks and representative devices.

**Follow-up: what is optional beyond LCP/INP/CLS?** Use TTFB and FCP for loading and long tasks or frame pacing to understand smoothness. Core Web Vitals definitions can evolve; confirm current thresholds when citing them. A good page score does not replace checking login, checkout, and data-heavy actions.

---

## Q2. How do you optimize loading without making the page fragile?

**30-second answer.** Start from the critical path: render useful content early, avoid unnecessary blocking requests, optimize the LCP resource, and split non-critical code. Compress and cache effectively, preload a small number of truly critical resources, lazy-load secondary media, and reserve space. Third-party scripts and server response time need their own controls.

**Assets.** Serve appropriately sized formats and dimensions rather than a desktop hero at mobile widths. Use width and height or an aspect ratio to reserve display space; lazy-load offscreen images unless they are likely LCP candidates. Text is a strong LCP candidate when it is rendered early. Web fonts need fallback and layout planning, with actual font metrics and local fonts considered. Compression such as Brotli and immutable hashed asset cache headers reduce recurring transfer cost when deployment supports it.

```html
<img
  src="/images/hero-480.webp"
  srcset="/images/hero-480.webp 480w, /images/hero-960.webp 960w"
  sizes="(max-width: 640px) 100vw, 50vw"
  width="960" height="540"
  alt="Product workspace preview"
  fetchpriority="high"
  decoding="async"
/>
<img
  src="/images/how-it-works.webp"
  width="800" height="500"
  alt="Steps for creating an order"
  loading="lazy"
/>
```

The `sizes` value and URLs must match actual assets; a `480w` candidate far smaller than a 480-pixel display misleads selection. `loading="lazy"` is for genuinely deferred content, not a substitute for image selection, compression, caching, and layout.

**JavaScript.** Route-based code splitting often reduces initial loading; an eager all-in-one bundle may be justified for a small app. Tree shaking removes unused exports only when imports are analyzable and code has minimal top-level side effects. Avoid importing a whole icon set or locale bundle just to use a subset. Profile start-up and measure actual chunks; too much splitting creates a waterfall and bad interactions.

```text
Network and parse cost       Execution / decode        Render and layout
HTML + critical CSS          avoid long main tasks     reserve media space
critical image + JS chunks   break expensive work      do not inject by shifts
cache useful immutable files defer secondary content   stable fonts
```

Measure under representative conditions. Server response can delay LCP; a content-delivery cache, efficient queries, or SSR can reduce time to useful content. For repeat visits, verify that caches are allowed to be reused without authorization mistakes. Never blindly set long caches on personalized responses.

**Trap and production consequence.** A banner that reserves no space, injects after hydration, and shifts the primary button is a real defect and can count toward CLS. A large client animation library can add parse/evaluation cost even when lazy. Third-party widgets need a product owner and network/data minimization. SSR can present useful HTML while client code becomes interactive later.

**Follow-up: what would you try first for a slow LCP image?** Inspect the actual LCP element and its request, priority, format/dimensions, server timing, and discovery in HTML. An early preload may solve late discovery; an acceptable compression and dimensions solve a size problem; responsive selection solves choosing an excessive asset. These are different diagnoses, not one magical attribute.

---

## Q3. How do you diagnose a long interaction or layout shift?

**30-second answer.** Reproduce the event under representative conditions, identify the interaction's input delay, event processing, render and next paint, and optimize the dominant costs. For CLS, observe layout-shift entries or use the relevant browser panel to identify the shifted elements and causes, and reserve space. Do not infer responsiveness only from a Lighthouse page score.

```javascript
// Development-only observation; avoid a large default observability payload.
try {
  new PerformanceObserver(list => {
    for (const entry of list.getEntries()) {
      if ('value' in entry && 'hadRecentInput' in entry && !entry.hadRecentInput) {
        console.debug('shift', entry.value, entry.sources);
      }
    }
  }).observe({ type: 'layout-shift', buffered: true });
} catch {
  // This diagnostic entry type is unsupported in some environments.
}
```

**Deep mechanics.** Long JavaScript tasks, synchronous layout in a handler, JSON processing, and oversized DOM updates can delay the next paint. Break noncritical work into smaller chunks, show immediate visual feedback, and offload CPU work only when serialization and messaging costs don't exceed the benefit. Look at input delay and event work before assuming the final paint is slow. Synthetic traces should be complemented by real interaction profiles.

For CLS, unexpected shifts may come from an unreserved image, late font swap, injected cookie banner, or a user action changing layout while reading. **Expected** user-initiated changes are handled differently by the metric's rules; no one gets a generic pass for a button that jumps under a user's cursor. An image's width/height or `aspect-ratio` helps reserve image space; fonts with matching fallback metrics reduce shifts from glyph geometry. An unexpected placeholder swapping for different dimensions still needs the dimensions reserved.

**Trap and production consequence.** A tiny bundle doesn't save a million-cell DOM or a slow CPU-bound widget. Aggressive lazy loading can add wait to the first interaction. For a large update, keep scroll and focus anchored while locating the new content; do not create giant invisible spacers without considering screen-reader and keyboard semantics. Not all smoothness is measured by CLS: a costly always-on animation can hurt frame pacing and battery without adding a score. Measure real tasks and render work with animation and interaction active.

**Follow-up: could the largest performance win be avoiding client work?** Yes. Pre-render or server-render mostly content pages and use native browser controls where they satisfy the contract. Choose the least reactive machinery that solves the actual task, then verify under stress.

---

## Q4. How do you find and fix a memory leak in a web app?

**30-second answer.** Capture reproducible evidence in the browser's Memory tools: a baseline heap snapshot, repeated mount/unmount actions, forced collections between snapshots, and a comparison or allocation timeline. Identify growth that remains after user actions are done. Common causes are event listeners not removed, timers, live subscriptions, observers, WebSockets, detached DOM retained by closures, and caches never evicted. Fix the owner and cleanup path; don't simply hope GC will eventually collect it.

```typescript
class PreviewController {
  #controller = new AbortController();
  #pendingFrame = 0;
  private readonly frame = () => this.measure();

  start(target: HTMLElement) {
    target.addEventListener('resize', this.frame, {
      signal: this.#controller.signal,
    });
  }

  requestMeasure() {
    const raf = globalThis.requestAnimationFrame;
    const caf = globalThis.cancelAnimationFrame;
    if (!raf || !caf) return; // Browser-only scheduling, skipped in Node.
    caf(this.#pendingFrame);
    this.#pendingFrame = raf(this.frame);
  }

  measure() { /* Update bounded measurements for the current target. */ }

  destroy() {
    this.#controller.abort(); // Stops this group of listeners and releases them.
    cancelAnimationFrame(this.#pendingFrame);
  }
}
```

For an element-specific owner that doesn't need the broad controller, an ordinary `{ once: true }` listener or storing the same function reference for `removeEventListener` works. An Element's own listener typically goes with the element when both are unreachable, but cross-document or window listeners are shared and have different ownership. `AbortController` is especially useful when related listeners subscribe together.

**Deep mechanics.** Global caches of rows, images, DOM references, or search results can dominate heap retention. Bound the cache size/expiry and clear user-specific entries on sign-out or route exit. A running `setInterval`, animation loop, or an endless retry that schedules another timer can keep producing work after leaving a component. Cancel subscriptions and operations at their lifetime. A browser can cache and reconstruct DOM; a detached node in a snapshot is suspicious when it is also retained by a closure, event handler, or global collection, not every detached node by itself.

Use a production build and a repeatable, deterministic flow. Memory growth may be legitimate if images or saved pages are kept in a cache. The question is whether objects remain reachable for longer than their business scope and whether each navigation adds unmatched growth.

**Follow-up: does setting a variable to `null` force cleanup?** It removes one reference and may make the object unreachable, but it does not prove ownership or cancel active work. Dispose timers, listeners, subscriptions and clear references held by long-lived registries. Short-lived object allocation in a hot path may be handled well by modern collectors; moving it to an object pool can add complexity and stale-reference bugs.

---

## Q5. How do bundle strategy and caching differ from lazy loading?

**30-second answer.** A bundle strategy shapes what code a user downloads and evaluates; caching lets repeat visits avoid downloading bytes again. Splitting a chunk reduces initial transfer and parse work but can add a later network round trip. Content-hashed assets can be cached for a long time; HTML and authorization-scoped JSON must have suitable, shorter or revalidation policies. Set server headers with an understanding of browser and intermediary caches.

```text
GET /js/orders.4f9c.js
  fresh cached immutable asset? -> use memory/disk cache
  otherwise -> CDN/server -> Cache-Control: public, max-age=31536000, immutable
  changed code -> new hash -> new URL -> fetch new content

GET /api/orders
  private or authorization-dependent -> avoid public shared caching
  use a product-specific policy, optional ETag validation, and no unauthorized reuse
```

**Deep mechanics.** `Cache-Control` includes `max-age`, `no-cache` (revalidate before reuse in the usual cache sense), `no-store`, `private`, `public`, `must-revalidate`, and `immutable`. Evaluate them in context; `no-cache` does not mean “never store.” Last-Modified/If-Modified-Since and ETag/If-None-Match conditional validation can turn an unchanged response into a 304 without transferring the whole body. Compression is orthogonal to caching: parse cost still exists on the client even if a cached asset requires no download. Service workers create an explicit cache policy and need versioning and cleanup; an unplanned worker can keep serving stale content long after deploy.

**Trap and production consequence.** A module-splitting change can make first load better but the first navigation after click worse; measure the actual flow and give slow connections visible feedback. Avoid long caching URLs you can't invalidate on deploy; CDN invalidation should not be the basis for personalized secrets. Use appropriate resource priority and avoid preloading every chunk. Compressed bundle sizes don't represent parse/evaluation cost. Browser HTTP cache and service-worker cache are distinct layers that can each hold an old response. Correct versioning, headers, and cleanup after tests are part of a release design.

**Follow-up: when would you not cache an API response in the browser?** When its result is sensitive and shared caches could expose it, when freshness is user-critical and validation cannot keep it honest, or when one user's state could leak after an account switch. Use server cache headers plus application caches for domain state, not one mechanism for both. Define invalidation and authorization scope.

---

## Q6. How does XSS work, and how do you remove a DOM sink?

**30-second answer.** Cross-site scripting arises when attacker-controlled data is interpreted as executable content in a page's origin, letting markup or code act with that origin's privileges. Use text nodes and safe framework interpolation. Validate and normalize URLs, use a maintained context-aware HTML sanitizer only for permitted rich content, and add CSP as defense in depth. Do not patch a dangerous sink with a blacklist.

```mermaid
flowchart TD
    A["Untrusted input string"] --> B{"Output sink type?"}
    B -->|"Plain text"| C["textContent / framework interpolation -> safe literal text"]
    B -->|"Link URL"| D["Parse URL + allow-list https/origin -> safe href"]
    B -->|"Rich HTML needed"| E["Context-aware sanitizer (e.g. DOMPurify) + strict CSP"]
    B -->|"Direct innerHTML"| F["XSS vulnerability: HTML/event handlers execute"]
```

```text
Attacker supplies text that looks like HTML with an event handler.
  |
  v
Unsafe sink: target.innerHTML = attackerValue
  Browser parses new markup -> event handler can run.
  |
  v
Safer sink: target.textContent = attackerValue
  Shown as text, not as a DOM element.

Link sink: element attribute receives untrusted URL -> can allow unwanted schemes.
Validate an allow-listed scheme and trusted origin, or do not make it a link.
```

```javascript
function renderMessage(target, message) {
  target.textContent = message; // Untrusted data treated as plain text.
}

function safeWebUrl(value) {
  try {
    const url = new URL(value, 'https://app.example.com');
    if (url.protocol !== 'https:' || url.origin !== 'https://app.example.com') return null;
    return url;
  } catch {
    return null;
  }
}

const link = document.querySelector('#external-link');
const destination = safeWebUrl(getRawInput());
link.href = destination ? destination.href : '/';
```

**Deep mechanics.** Payloads depend on context: HTML text, attribute values, URLs, inline JavaScript, CSS and markup all have different grammar. A sanitizer for rich content must allow the intended safe features while removing dangerous ones. A library or framework sanitizer should understand output contexts and be maintained; regex blacklists can be bypassed. Angular's `bypassSecurityTrust*` methods are assertions, not sanitization. Server-side HTML needs output escaping for untrusted data; APIs also enforce authorization and CSRF policies.

**Trap and production consequence.** `innerHTML` is not universally forbidden for static trusted template strings, but interpolating untrusted data into it is the defect. `eval` on untrusted input, inline handlers, and inline style can introduce other execution risks. Rich content from a CMS or message field may be parsed elsewhere, so validate and sanitize at appropriate boundaries, not just in a preview. Normal text interpolation also preserves literal text, so a user message appears as characters instead of becoming a clickable link or script. If the product really needs links, render a controlled link element, not unrestricted markup.

**Follow-up: what is CSP's role?** A Content Security Policy can restrict script/resource sources and block dangerous constructs such as inline scripts. It helps against some injection and supply-chain attacks, but an ineffective policy or one that disables protections for convenience does not fix an injection. CSP blockers may appear in console during testing; don't waive security just to remove warnings.

---

## Q7. How do CSRF, CORS, and authentication differ?

**30-second answer.** Authentication verifies who the caller is. Authorization chooses what that identity may do. CORS defines which origins can make script-readable cross-origin browser requests. CSRF is an attack in which a browser is induced to send an unwanted request, commonly with automatically attached cookies. CORS does **not** prevent CSRF and a valid cross-origin read policy does not grant authorization. Protect cookie-authenticated mutations using an appropriate anti-CSRF design and server checks.

```mermaid
sequenceDiagram
    participant E as Evil Origin (evil.example)
    participant B as User Browser (holds bank cookie)
    participant S as Bank API (bank.example)
    E->>B: Submits hidden cross-site form / fetch POST
    B->>S: POST /transfer (cookie attached automatically)
    S->>S: Check CSRF token + Origin/SameSite
    S-->>B: HTTP Response
    Note over B,E: CORS blocks evil JS from reading the response,<br/>but CANNOT prevent the mutation without server CSRF checks!
```

```text
Page https://evil.example                  User's browser                      https://bank.example
malicious form submits to bank ------------------ POST /transfer ------------------------> server
evil script tries to READ response <-------------- response --------------- CORS may block script read
Cookie flows with the authenticated browser; a malicious site can potentially trigger mutation.
CSRF token/origin checks at the server decide whether the request is authentic.
```

**Deep mechanics.** Sites use browsers with different cookie policies. A session cookie can be included according to `SameSite`, the specific top-level navigation or subrequest, and the browser. An HttpOnly cookie can't be read by JavaScript, but it can still be sent automatically. If a browser cookie is sent with a cross-site POST, a server that authorizes solely by “has cookie” may execute the action. CSRF defenses bind requests to something an attacker can't normally obtain—unpredictable tokens are a common approach—and may add origin/referrer and content-type checks. Token handling, request method, cookie flags, and fetch behavior must be designed together. An SPA's Authorization header from localStorage avoids cookie auto-attachment on mutations but introduces XSS token exposure; it is not “CSRF solved, security solved.”

**Trap and production consequence.** Do not cite CORS or a permissive allow-list as a CSRF defense. `Access-Control-Allow-Origin: *` does not enforce authorization, and it cannot be combined with credentialed reads. CSRF eligibility isn't a universal “GET safe, POST protected” shortcut: server semantics, framework defaults, credentials, and fetch headers vary. A public GET should not change significant state. Apply CSRF policy to login, token refresh, password reset, and all state-changing handlers as appropriate. Server-side roles, ownership checks, and reauthentication for sensitive actions remain necessary. Don't put authentication secrets in URL query parameters.

**Follow-up: what do you check if a session token is found in localStorage?** Confirm its scope, lifetime, and exposure path. Same-origin XSS may permit account actions with it. Minimize or revoke as appropriate, rotate risky sessions, address injection controls, and evaluate a cookie/CSRF strategy with its own trade-offs. Don't silently move tokens to a cookie and declare the risk gone.

---

## Q8. How do you design an accessible component and test accessibility?

**30-second answer.** Use native semantic elements first, ensure an understandable accessible name and state, keyboard operation consistent with the control's expected model, focus visibility and logical order, sufficient contrast, clear errors and instructions, and content that works with zoom and assistive technology. Avoid turning generic elements into buttons with click handlers alone. Do not rely on color alone. Test with keyboard navigation, zoom, automated checks, and representative screen-reader use.

```html
<section aria-labelledby="profile-heading">
  <h2 id="profile-heading">Account settings</h2>
  <label for="email">Email address</label>
  <input id="email" type="email" autocomplete="email"
         aria-describedby="email-hint email-error" aria-invalid="true" />
  <p id="email-hint">Use an address you can access.</p>
  <p id="email-error" role="alert">Enter a valid email address.</p>
  <button type="button">Save changes</button>
</section>
```

**Deep mechanics.** A native button is focusable and has built-in keyboard behavior; a bare `div` with a click listener doesn't. A link navigates; a button performs an action. A real link can be opened in a new tab and is described as navigation. Accessible names normally come from text or a labelled form control; an icon-only command needs a meaningful accessible name, not a tooltip alone. A mismatched visible label and `aria-label` can break voice-control users. Decorative icons should be hidden from assistive tech; meaningful images need useful alternatives.

Dynamic status messages use appropriate live-region semantics. A count or selected-tab state should be readable as text, not just visual styling. Do not spam alerts for every progress tick. Form errors need the visible message, programmatic relationship, and a keyboard-usable correction path. A dialog needs focus management, an accessible role/name when not native, escape/keyboard operation, and focus return to a sensible control; background content must be inert or otherwise unavailable while modal. An accessible tree built later should expose the right state, not only look the same.

**Trap and production consequence.** Contrast ratios are measurable but not the whole experience. Targets should be large enough, motion should respect user preferences, and horizontal scrolling should not be needed to read a typical page at zoom. Don't block pinch zoom as a style choice. Placeholder text is not a label. A click-anywhere card creates focus ambiguity when nested interactive controls compete. Screen-reader announcements vary across products: ARIA roles do not grant native behavior automatically. Axe/Lighthouse catch objective issues; they cannot validate whether flow order, errors, and interaction language make sense. Test keyboard-only navigation, VoiceOver/NVDA or TalkBack where available, browser zoom, and high contrast.

**Follow-up: how do you make live-updating search results accessible?** Announce a concise status like “12 results” or “No results” in a polite live region, preserve input focus, expose active-option semantics for keyboard navigation, and explain how to select/dismiss. Do not rely on visual highlight alone. Avoid flooding speech for rapid updates. “Loading,” “no results,” and “search unavailable” are different states with different messages.

---

## Q9. How do you choose appropriate semantics and ARIA?

**30-second answer.** Prefer native HTML semantics and standard interactive elements: headings establish outline hierarchy, landmarks label regions, labels associate with inputs, and buttons, links, lists, tables, and dialogs expose expected behavior. Use ARIA to complete semantics where a native element does not fit, or to supply state or a relationship—not to upgrade a broken custom control automatically. Don't use ARIA if a native element works.

| UI need | Native first | ARIA when needed |
|---|---|---|
| Command | `<button type="button">` | State/relationships only after behavior exists |
| Navigate | `<a href>` with the right destination | Not a substitute for missing href |
| Inputs | `<label for>` with native control | Name/description/validation relationships |
| Modal | `<dialog>` / accessible implementation | Name, labelled relationship, modal state |
| Data table | `<table><th scope>` for tabular data | Caption, sort state as behavior requires |
| Complex composite | Tested pattern/library | Grid/menu/tab semantics only with full keyboard model |

**Deep mechanics.** An element's role determines expectations. `role="button"` without keyboard activation, focusability, disabled semantics, or state changes isn't a usable button. A menu has a specific interaction model and is not correct for ordinary site navigation, even if it looks like a list of links. A tab pattern must implement selection, focus and panel relationships together. Excess or redundant roles can make a document confusing. `aria-hidden="true"` does not remove an interactive element from keyboard focus; hiding a focusable target can trap keyboard users. A native `<dialog>` gives browser behavior, but you still choose labeling, initial focus, focus return, and close/error workflows. WAI-ARIA Authoring Practices gives specific keyboard models; don't invent roles for styling reasons.

**Trap and production consequence.** A click-anywhere card often hides or conflicts with the actual link it contains. A correct static card may be an article with a title link and explicit actions, not an uncontrolled interactive container with nested controls. Use lists where items matter, table headers and scope where cells relate to headers, and `<time datetime="...">` for machine-readable dates. Don't remove semantics from active controls for a hover effect. A connected combobox selects from suggestions using a listbox and does not need a `menu` role. The best complex control is a tested accessible primitive whose behavior you actually adopt.

**Follow-up: how do you handle a data table on a narrow viewport?** Preserve semantics while avoiding page overflow: use a labelled, scrollable table wrapper with keyboard/touch scrolling. Don't replace a table with divs just to style its narrow layout. If you truly redesign it as cards, model each card's actionable title and content semantically rather than pretending the cells still form a table.

---

## Q10. What would you review before shipping a frontend change?

**30-second answer.** Verify critical user journeys with realistic data and failed requests, test keyboard and mobile conditions, and check security-critical paths. Measure representative production builds, ensure clear loading/empty/error states, and confirm release assets and caches are coherent. This is a final review of behavior, data, and operations, not a checklist of green tools.

| Risk | Quick review |
|---|---|
| Data | Untrusted input parsed, safe output, authorization checked server-side |
| User flows | Empty/loading/error/retry/cancel/back navigation; duplicate submissions safe |
| Accessibility | Form labels/errors, keyboard, focus, contrast, screen-reader semantics, zoom |
| Performance | Useful content early, realistic device budget, no costly update regression |
| Memory | Listeners, timers, subscriptions, sockets, caches cleaned up after navigation |
| Operations | Redacted error telemetry, release versioning, cache strategy, source maps handled |

**Follow-up: what is the first thing you inspect for a production-only bug?** Repro evidence from the user, release context, source-map relevant traces, feature flags, browser/version/network details, a server correlation ID, and an error sample. Reproduce in staging or controlled production with matching throttling and build; don't change architecture on an unverified guess. Never log secrets to inspect a bug.

---

## Chapter recap: performance, safety, and access as product behavior

- LCP/INP/CLS are field-user metrics; interpret them with network, interaction, and element evidence.
- Faster means less blocking work, useful early content, and stable user-visible updates, not just a smaller bundle.
- Leak investigations establish ownership and collect snapshots under realistic flows.
- XSS is unsafe output context; avoid unsafe sinks, don't validate by regex alone, use CSP as defense in depth.
- CORS controls browser reads; CSRF protects cookie-authenticated actions; authorization and identity are server controls.
- Accessible UI is native semantics, keyboard behavior, clear focus/name/state, readable content, and tested assistive flows. ARIA can help, but cannot replace those.

Continue to [frontend design and production scenarios](./08-Frontend-Design-and-Production-Scenarios.md) and [JS iterative drills](./02-Async-JavaScript-and-Coding.md).

---
