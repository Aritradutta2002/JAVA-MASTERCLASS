# 11 · Frontend Platform Interview Question Bank: 20 High-Yield Answers

> **Level:** Intermediate → Senior  
> **Interview Frequency:** ★★★★★  
> **Prerequisites:** [TypeScript type system](./03-TypeScript-Type-System.md), [Browser, HTML, CSS, and Web APIs](./06-Browser-HTML-CSS-and-Web-APIs.md), [Performance, security, and accessibility](./07-Performance-Security-and-Accessibility.md)  
> **Last Updated:** 2026

This bank adds **20 frontend-platform questions** that go beyond the browser, performance, security, and design scenarios in Chapters 03, 07, and 08. It covers layout mechanics, CSS architecture, DOM performance, browser APIs, workers, service workers, SPA navigation, real-time transports, browser security policy, authentication architecture, image/font performance, large lists, accessible forms, team architecture, micro-frontends, testing strategy, Web Components, and build pipelines.

Browser behavior and platform APIs vary by browser version and deployment context. The answers focus on durable mechanisms and name version-sensitive features explicitly; verify compatibility against the browsers your product supports (and your analytics) before adopting a newer API as a hard dependency.

## How to answer these questions

Use the same structure every time:

1. **Rule** — state the invariant in one or two sentences.
2. **Mechanism** — explain what the browser, network, DOM, compositor, or build tool actually does.
3. **Example** — show a small code, HTML, or configuration snippet that makes the distinction concrete.
4. **Boundary** — name browser support, SSR, security, accessibility, or scaling constraints.
5. **Production consequence** — describe the failure mode, jank, vulnerability, or trade-off this prevents.

## Interview map

- [Q1–Q5: CSS layout, responsive architecture, motion, DOM updates, and Fetch](#q1-how-do-css-positioning-containing-blocks-and-stacking-contexts-actually-work)
- [Q6–Q10: observers, workers, service workers, SPA history, and real-time transports](#q6-when-do-you-use-intersectionobserver-resizeobserver-mutationobserver-and-performanceobserver)
- [Q11–Q15: CSP, auth architecture, images and fonts, large lists, and accessible forms](#q11-how-do-csp-trusted-types-iframe-sandbox-coopcoepcorp-and-permissions-policy-fit-together)
- [Q16–Q20: team architecture, micro-frontends, testing, Web Components, and build pipelines](#q16-how-do-you-architect-a-scalable-frontend-across-multiple-teams)

---

## Q1. How do CSS positioning, containing blocks, and stacking contexts actually work?

**30-second answer.** `position` decides how an element is placed and which ancestor becomes its **containing block** for offsets: `static` uses the normal flow, `relative` offsets visually while preserving flow space and usually keeps the nearest block container as containing block, `absolute` is removed from flow and positions against the nearest positioned ancestor (or a containing block created by `transform`, `filter`, `contain`, etc.), `fixed` usually positions against the viewport, and `sticky` is relative until its scroll container reaches a threshold. **Stacking contexts** determine `z-index` comparison scope; creating one with `transform`, `opacity < 1`, `isolation: isolate`, `position` + `z-index`, and similar properties traps descendants' `z-index` inside that context, so a high `z-index` cannot escape its parent's layer.

```css
.panel {
  position: relative; /* establishes containing block for children */
}

.badge {
  position: absolute;
  top: 8px;
  right: 8px; /* offset against .panel */
  z-index: 2;
}

.carousel-slide {
  transform: translateZ(0); /* creates a stacking context (and containing block for fixed descendants) */
}
```

A common stacking bug:

```html
<style>
  .card { position: relative; z-index: 1; }
  .card .overlay { position: fixed; inset: 0; z-index: 9999; }
  .header { position: relative; z-index: 10; }
</style>
<div class="card">
  <div class="overlay">Modal that appears behind the header</div>
</div>
<header class="header">Site header</header>
```

The overlay's `z-index: 9999` is compared inside `.card`'s stacking context (`z-index: 1`), which loses to `.header` (`z-index: 10`). Removing the unnecessary `z-index`/`position` or rendering the overlay in a top-level portal fixes it.

**Deep mechanics.** For `absolute` and fixed/sticky positioning, the containing block is not always the nearest positioned ancestor. Important cases: an element with `transform` or `perspective` other than none, `filter`, `backdrop-filter`, `will-change` of those properties, `contain: paint/layout`, or `container-type` can establish a containing block for absolute/fixed descendants. `fixed` normally uses the viewport, but a transformed ancestor makes that ancestor the containing block for fixed descendants, which breaks "fixed to viewport" headers/modals inside transformed containers.

Elements are painted in stacking order: root background/borders, negative `z-index` descendants in stacking contexts, in-flow non-positioned blocks, floats, inline content, positioned elements with `z-index: auto`/`0`, then positive `z-index` descendants. A stacking context is atomic: all its descendants paint together in that layer. New stacking contexts are created by the root element, positioned elements with an integer `z-index` other than `auto`, flex/grid items with `z-index` other than `auto`, `opacity < 1`, `transform`/`perspective`/`filter`, `isolation: isolate`, `mix-blend-mode` other than normal, `contain: layout/paint/strict/content`, and `will-change` naming such properties. `z-index` only applies to positioned elements and flex/grid items (and elements where it is otherwise defined); it does not reorder normal-flow static siblings.

**Trap and production consequence.** Adding `transform` for an animation to a container can unexpectedly trap a `position: fixed` modal/header inside it or change containing-block geometry; animate a compositor-friendly transform on a leaf instead, or render overlays in a document-level layer/portal. "Z-index wars" where developers add bigger and bigger numbers usually mean an unintended stacking context. `z-index: 2147483647` is not a robust solution; establish a documented layer scale (`--z-dropdown`, `--z-sticky`, `--z-modal`, `--z-toast`) and keep overlays at the top layer using native `<dialog>`/popover or a portal. Avoid `z-index` management for non-overlapping layout — use grid/flex alignment instead. `overflow: hidden` clips absolute descendants and sometimes sticky behavior, leading to dropdown clipping; understand which ancestor clips rather than patching with arbitrary overflow values.

**Follow-up: why does a child with `z-index: 9999` still appear below a sibling?** Because its ancestor created a stacking context with a lower stacking order (for example `transform` or `z-index: 1`), and the child's `z-index` is only compared among siblings inside that context. Move the element to the top layer/portal, remove the unintended stacking context, or raise the ancestor's stacking order.

---

## Q2. Which CSS units, container queries, and logical properties should you use for responsive design?

**30-second answer.** Use `rem` for typography/spacing tied to user font scaling, `em` for component-local spacing tied to that component's font size, `px` only for hairline borders or pixel-exact surfaces, viewport units (`dvh`/`svh`/`lvh`, `vw`) carefully with mobile browser chrome, and `%`/`fr` for fluid layout. Prefer **fluid layout** with grid/flex plus `clamp()` over fixed breakpoint snapshots, and use **container queries** (`container-type: inline-size` + `@container`) when a component's layout depends on its available space rather than the viewport. Use **logical properties** (`margin-inline`, `padding-block`, `inset-inline-start`, `border-start-end-radius`) so layouts survive RTL and writing-mode changes without mirrored overrides.

```css
:root {
  --step-0: clamp(1rem, 0.95rem + 0.25vw, 1.125rem);
  --step-1: clamp(1.5rem, 1.2rem + 1.5vw, 2.5rem);
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 18rem), 1fr));
  gap: 1rem;
}

.card {
  container-type: inline-size;
  container-name: card;
  padding-inline: 1rem;
  padding-block: 0.75rem;
}

@container card (min-width: 28rem) {
  .card__layout {
    display: grid;
    grid-template-columns: 8rem 1fr;
    gap: 1rem;
  }
}
```

```css
/* Logical properties adapt to direction/writing mode. */
.notice {
  margin-inline-start: 1rem;   /* left in LTR, right in RTL */
  padding-block: 1rem;         /* top and bottom */
  border-inline-start: 4px solid #2563eb;
}
```

**Deep mechanics.** `rem` is relative to the root font size (default 16px but user-scalable); `em` is relative to the element's computed font size, so nested `em` values compound. Using `rem` for global spacing and `em` for local spacing within a component/button makes zoom and text scaling behave predictably; setting a fixed `px` root font size or `user-scalable=no` harms accessibility. `vw` includes the scrollbar width on some platforms, and mobile URL bars make `100vh` taller than the visible viewport; `100dvh` tracks dynamic viewport height, `100svh` is small (bars visible), and `100lvh` is large (bars hidden) — choose based on whether content should fit without scrolling or fill the screen. `aspect-ratio` and `min()`/`max()`/`clamp()` reduce media-query sprawl.

Container queries require an ancestor with `container-type: inline-size` (or `size`), which establishes containment; then `@container name (min-width: ...)` styles descendants based on the container's content box. Because a component can render in a narrow sidebar and a wide main column, container queries let the same component respond to context instead of viewport width. `container-type: inline-size` also creates a containing block/stacking context and applies layout/style/inline-size containment; watch `position: fixed` descendants and intrinsic sizing. Media queries remain right for page-level layout, print, `prefers-reduced-motion`, `prefers-color-scheme`, and `hover: none`/`pointer: coarse` input capabilities.

Logical properties map to physical sides according to `writing-mode` and `direction`. `padding-inline-start` maps to left in `ltr`, right in `rtl`; `block-size` maps to height in horizontal writing modes. They make bidirectional and vertical-writing layouts work naturally. For older browser support, PostCSS logical-properties plugins can compile to physical fallbacks if required.

**Trap and production consequence.** Test at 320px, 200% browser zoom, and 400% text-only zoom; fixed-height text containers with `overflow: hidden` clip labels and fail WCAG reflow. Do not disable pinch zoom in the viewport meta tag. Avoid using hover-only menus on touch devices: gate hover styling behind `@media (hover: hover)` and provide tap/keyboard alternatives. Breakpoint design driven only by device names ("iPad") ages badly; design by content stress points and use container queries for reusable components. Fluid type can become unreadably tiny on very narrow screens or huge on ultrawide if `clamp()` bounds are poorly chosen; verify actual rendered sizes. Container query containment can change intrinsic sizing, so components that rely on `width: max-content` or `position: fixed` inside them need explicit tests. Use `dvh`/`svh` deliberately: text that must remain visible should fit `svh`; a full-bleed background can use `dvh`/`lvh` with a fallback for browsers that lack dynamic units.

**Follow-up: when should you use a media query instead of a container query?** Use a media query for viewport-wide concerns the component cannot know (page columns, navigation collapse at the top level, print, color scheme, reduced motion, input capabilities). Use a container query when the component's own internal layout depends on available width, because that is reusable across pages and sidesheet/modal contexts.

---

## Q3. How do CSS animations and transforms work, what costs compositor work, and how do you respect reduced motion?

**30-second answer.** Animate `transform` and `opacity` where possible because the compositor can often update them without layout or paint on every frame; animating `width`, `height`, `top`, `left`, `margin`, or `box-shadow` can trigger layout/paint each frame. The rendering pipeline is style → layout → paint → composite; layout and paint are the expensive main-thread stages, while transform/opacity changes can be composited (though large layers, filters, and `will-change` have memory costs). Respect `@media (prefers-reduced-motion: reduce)` by reducing or removing non-essential motion, and use Web Animations API (`element.animate()`) when you need imperative control, cancellation, or dynamic values.

```css
.toast {
  transition: transform 180ms ease-out, opacity 180ms ease-out;
  transform: translateY(0);
  opacity: 1;
}

.toast[data-leaving="true"] {
  transform: translateY(0.5rem);
  opacity: 0;
}

@media (prefers-reduced-motion: reduce) {
  .toast {
    transition-duration: 0.01ms;
  }
}
```

```ts
const animation = toast.animate(
  [
    { transform: 'translateY(0.5rem)', opacity: 0 },
    { transform: 'translateY(0)', opacity: 1 },
  ],
  { duration: 180, easing: 'ease-out' },
);
await animation.finished; // or cancel() on teardown
```

For scroll-driven or view enter effects, check support and provide a static baseline:

```css
@media (prefers-reduced-motion: no-preference) {
  @supports (animation-timeline: view()) {
    .reveal {
      animation: reveal linear both;
      animation-timeline: view();
      animation-range: entry 0% cover 30%;
    }
  }
}
```

**Deep mechanics.** Changing `transform`/`opacity` lets the browser create or reuse a composited layer and update it on the compositor thread; `translate`/`scale`/`rotate` individual properties and `transform` are generally compositor-friendly. Changing layout properties forces reflow of the element and potentially ancestors/siblings; changing paint properties (colors, shadows, backgrounds) forces repaint. `filter` and `backdrop-filter` can be GPU-accelerated but are expensive, especially over large areas or during scroll; many simultaneous blurs can drop frames and drain battery. Animating `height: auto` is historically layout-driven; use `grid-template-rows: 0fr → 1fr`, `transform: scaleY`, or Web Animations/View Transitions when appropriate, measuring trade-offs. `will-change` hints the browser to promote a layer ahead of time but consumes GPU memory; apply it sparingly and remove it when the animation finishes (or use only for elements that animate frequently). Layer explosion (promoting hundreds of list rows) causes memory pressure and slower rasterization.

CSS transitions define a state change between two property values; CSS animations use `@keyframes` and can loop/auto-play; the Web Animations API exposes playback control and previews timing. The View Transitions API (for same-document and cross-document transitions where supported) can animate state changes with snapshots and pseudo-elements, but always provide a reduced-motion path and a no-support fallback. Animation events (`animationend`, `transitionend`) can be missed if the element is removed or the animation is canceled; prefer WAAPI promises or explicit state rather than assuming an event fires.

**Trap and production consequence.** Animating `height`/`top`/`margin` on large lists or modals causes jank on low-end mobile devices; use transforms and measure with Chrome DevTools performance traces. Animating non-composited properties on a fixed header during scroll can make the whole page stutter. Do not gate essential interaction feedback (focus indicators, error visibility) solely on animation; ensure final state is visible immediately for reduced-motion users and if animations fail to run. `prefers-reduced-motion` is an accessibility requirement (WCAG 2.3.3), not just a nice-to-have; reduce vestibular triggers such as parallax, large zoom/scale, and spinning. Do not use `transition: all` — it animates unexpected properties and makes performance/debugging unpredictable. Infinite decorative animations consume battery; pause when offscreen/hidden and avoid on large surfaces. Clean up WAAPI animations (`cancel()`/`finished` handling) when components unmount to avoid work on detached nodes.

**Follow-up: how do you debug an animation that drops frames?** Record a performance trace during the interaction, inspect frames/main thread/compositor, and look for layout/paint bars during animation frames. Check whether properties are compositor-friendly, whether too many layers or large `filter`/`backdrop-filter` areas exist, whether JavaScript is running on every frame, and whether layout thrash or forced synchronous layouts are happening. Reduce layer size/effects, move work off the main thread, and use transform/opacity.

---

## Q4. How do you update the DOM efficiently and avoid layout thrashing?

**30-second answer.** Batch DOM **writes** and **reads** separately: read layout values first (all `offsetWidth`, `getBoundingClientRect()`, `scrollTop`), then perform writes (style/class/text changes) so the browser can batch style/layout/paint. Interleaving read → write → read forces **synchronous layout** (layout thrashing) and can multiply frame cost. Prefer changing classes/styles on a few containers over touching thousands of nodes, use `DocumentFragment`/template cloning for bulk insertion, `textContent` over `innerHTML` for untrusted text, and framework diffing/`key`ed lists or `requestAnimationFrame`-scheduled updates for animations.

```ts
// Bad: forces layout on each iteration.
for (const box of boxes) {
  const width = box.getBoundingClientRect().width; // read
  box.style.width = `${width + 16}px`;              // write -> invalidates layout
}

// Good: batch reads, then batch writes.
const widths = boxes.map((box) => box.getBoundingClientRect().width);
boxes.forEach((box, index) => {
  box.style.width = `${widths[index] + 16}px`;
});

// Or split across animation frames when measuring the effects of your own writes:
requestAnimationFrame(() => {
  // write styles here
  requestAnimationFrame(() => {
    // read the resulting layout here
  });
});
```

```ts
// Build HTML off-DOM, then insert once.
const fragment = document.createDocumentFragment();
for (const row of rows) {
  const li = document.createElement('li');
  li.textContent = row.label; // text, not innerHTML
  fragment.appendChild(li);
}
list.replaceChildren(fragment); // one DOM mutation
```

**Deep mechanics.** The browser stores style/layout state; when JavaScript reads a layout-dependent property after a write invalidated style/layout, it must recalc synchronously to return an accurate value ("forced synchronous layout"). Each flush can cost milliseconds on large/complex DOMs, and repeated read-write interleaving in a loop becomes quadratic-like. Reads that can force layout include `getBoundingClientRect`, `offsetTop/Left/Width/Height`, `clientWidth/Height`, `scrollWidth/Height`, `getComputedStyle` (for some properties), `focus()` in some cases, and `innerText` (layout-aware). Style-only reads like `classList.contains` or `dataset` do not force layout, but a pending write can still make `getComputedStyle` force style recalc.

Writes include changing `style`, `classList`, text/content, adding/removing nodes, and setting `value`? (form values are usually cheap but can affect layout for inputs with size/auto). Batching reads then writes lets the browser compute layout once per frame. For complex updates, frameworks batch changes into a render phase and apply to the DOM; still beware of component measuring layout in a loop or in effects. CSS containment (`contain: layout paint`, `content-visibility: auto`) can limit layout/paint scope for large sections and offscreen content, but has accessibility/intrinsic-size implications (see large lists question).

**Trap and production consequence.** "Layout thrashing" shows as long tasks and jank on interactions; a common source is tooltip/popover code that reads rects while updating positions for many elements, or a scroll/resize handler that measures and writes synchronously. Throttle with `ResizeObserver`/`requestAnimationFrame` rather than raw `scroll`/`resize` handlers doing synchronous geometry. Avoid `innerHTML` with user/server data (XSS) and avoid rebuilding a huge table on each keystroke; update only changed rows or use virtualization. Beware reading layout in a `for` loop after appending each row to the live DOM — build off-DOM or batch insertion. Browser style recalculation/layout might be lazy; use DevTools Performance panel to find "Recalculate Style"/"Layout" bars and forced reflow warnings. Also watch `offsetHeight` in scroll handlers for sticky headers; cache dimensions and update on `ResizeObserver`/resize.

**Follow-up: when is `requestAnimationFrame` the right scheduling tool?** Use it for visual updates synchronized with the browser's paint cycle (animations, positions, canvas draws). Do not put network requests or heavy synchronous computation inside rAF; if work takes too long, break it into chunks or move it to a worker. For discrete UI updates after state change, frameworks already schedule rendering; use rAF only when you need explicit frame alignment or measurements after a frame.

---

## Q5. What production semantics matter when using the Fetch API?

**30-second answer.** `fetch()` rejects only on **network failure or abort** — HTTP 404/500 responses **resolve** with `response.ok === false`, so you must check `ok`/`status` and parse error bodies deliberately. Pass an `AbortSignal` for cancellation/timeouts, parse the body only once (`json()`/`text()`/`blob()` consume the stream), and handle `TypeError` for network/CORS failures separately from HTTP errors. For large or streaming responses, use `response.body` (ReadableStream) carefully; for JSON APIs, validate the parsed shape rather than trusting TypeScript types. Credentials/cookies require explicit `credentials: 'include'` for cross-origin requests, and CORS must permit it.

```ts
interface User {
  id: string;
  name: string;
}

class HttpError extends Error {
  constructor(
    readonly status: number,
    readonly body: unknown,
    message: string,
  ) {
    super(message);
    this.name = 'HttpError';
  }
}

async function fetchJson<T>(
  url: string,
  options: RequestInit & { timeoutMs?: number } = {},
): Promise<T> {
  const { timeoutMs = 8000, signal, ...init } = options;
  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), timeoutMs);
  const combined = signal
    ? AbortSignal.any([signal, controller.signal])
    : controller.signal;

  try {
    const response = await fetch(url, {
      ...init,
      signal: combined,
      headers: { Accept: 'application/json', ...init.headers },
    });

    if (!response.ok) {
      let body: unknown = null;
      try {
        body = await response.json();
      } catch {
        // Non-JSON error body; leave body null.
      }
      throw new HttpError(response.status, body, `HTTP ${response.status}`);
    }

    if (response.status === 204) return undefined as T;
    return (await response.json()) as T;
  } catch (error) {
    if (controller.signal.aborted) {
      throw new DOMException('Request timed out', 'TimeoutError');
    }
    throw error; // TypeError for network/CORS failure or AbortError for caller abort.
  } finally {
    clearTimeout(timeout);
  }
}
```

Streaming NDJSON (newline-delimited JSON) with progressive handling:

```ts
async function* readLines(response: Response): AsyncGenerator<string> {
  if (!response.body) throw new Error('No response body');
  const reader = response.body.pipeThrough(new TextDecoderStream()).getReader();
  let buffer = '';
  try {
    while (true) {
      const { value, done } = await reader.read();
      if (done) break;
      buffer += value;
      const lines = buffer.split('\n');
      buffer = lines.pop() ?? '';
      for (const line of lines) {
        if (line.trim()) yield line;
      }
    }
    if (buffer.trim()) yield buffer;
  } finally {
    reader.releaseLock();
  }
}
```

**Deep mechanics.** `fetch` returns a Promise for a `Response` once headers are available; the body is a stream that is consumed by `.json()`, `.text()`, `.arrayBuffer()`, `.blob()`, or `.body.getReader()`. Reading the body twice throws; clone with `response.clone()` before consuming both (cloning buffers/tees the stream, with memory costs). HTTP status errors are application-level failures: the network layer successfully delivered a response, so `fetch` resolves. `AbortController` cancels the request and body reading; `AbortSignal.timeout(ms)` creates a timeout signal, and `AbortSignal.any()` combines signals in modern browsers (provide a fallback for older targets). Cancelling must also propagate to reading the stream or the connection may remain open.

`mode: 'cors'` is the default for cross-origin; CORS failures appear as opaque `TypeError` with little detail in JS for security reasons. Opaque responses (`mode: 'no-cors'`) are not readable. Cookies use `credentials: 'same-origin'` by default; cross-origin cookies need `'include'` plus server `Access-Control-Allow-Credentials: true` and an explicit allowed origin (not `*`). `cache` options (`no-store`, `reload`, `no-cache`, etc.) interact with HTTP caching; normal cache headers on the server are usually the right control. Keep-alive/HTTP2/3 connection reuse is handled by the browser; do not build your own connection pooling in browser JS.

**Trap and production consequence.** Forgetting `if (!response.ok)` causes 500 HTML pages to be parsed as JSON and shows broken UI; map HTTP errors to user-friendly states and log correlation IDs. Not passing a timeout or signal means slow requests can hang indefinitely and leak resources after navigation/unmount; cancel on component destroy or newer request (`AbortController`). Do not retry non-idempotent POSTs automatically without an idempotency key; do retry idempotent GETs with bounded exponential backoff and jitter, and respect `Retry-After`. Validate untrusted response bodies at runtime (schema/zod/manual guards) before rendering or trusting fields; `as T` is not runtime validation. Do not send secrets or tokens in URL query strings (leak via logs/Referer/history); do not rely on client-side checks for authorization. Large JSON responses can block the main thread during parse; paginate, stream, or move heavy processing to a worker. If you call `fetch` on the server (SSR), relative URLs and credentials do not behave like browser fetch; use absolute API URLs and explicit cookie forwarding.

**Follow-up: how does fetch differ from XHR?** Fetch is Promise-based with streams, simpler headers/request objects, and abort via `AbortSignal`; XHR supports upload progress events (`xhr.upload.onprogress`) and historically had more granular event phases, while fetch upload progress is not currently exposed in browsers. For download progress, fetch's stream gives byte chunks if `Content-Length` is present (count bytes as you read), and `response.body` can be cancelled. Use XHR or a wrapper when upload progress is required.

---

## Q6. When do you use IntersectionObserver, ResizeObserver, MutationObserver, and PerformanceObserver?

**30-second answer.** Use `IntersectionObserver` to know when elements enter/leave the viewport or a root container (lazy media, infinite scroll, analytics visibility, sticky/header state) without scroll handlers. Use `ResizeObserver` to react to element size changes (charts, responsive widgets, virtualized rows) without forced layout polling. `MutationObserver` observes DOM node/attribute changes for integration/legacy widgets or tests, but it is asynchronous and easy to create loops. `PerformanceObserver` collects browser performance entries (paint, LCP, long tasks, resource timing, CLS layout shifts) for RUM telemetry. Always disconnect observers on teardown, observe minimal targets, and throttle/batch callbacks.

```ts
// Lazy-load images and track visibility without scroll listeners.
const imageObserver = new IntersectionObserver(
  (entries) => {
    for (const entry of entries) {
      if (!entry.isIntersecting) continue;
      const img = entry.target as HTMLImageElement;
      if (img.dataset.src) {
        img.src = img.dataset.src;
        img.removeAttribute('data-src');
      }
      imageObserver.unobserve(entry.target);
    }
  },
  { rootMargin: '200px 0px', threshold: 0.01 },
);

document.querySelectorAll<HTMLImageElement>('img[data-src]').forEach((img) => {
  imageObserver.observe(img);
});
// On page/component teardown: imageObserver.disconnect();
```

```ts
const resizeObserver = new ResizeObserver((entries) => {
  // Avoid mutating observed elements here in ways that loop size changes.
  for (const entry of entries) {
    const box = entry.contentRect;
    chart.setSize(box.width, box.height);
  }
});
resizeObserver.observe(chartContainer);
```

```ts
// RUM: capture Core Web Vitals-style entries.
const perfObserver = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (entry.entryType === 'largest-contentful-paint') {
      reportMetric('lcp', entry.startTime);
    } else if (entry.entryType === 'layout-shift' && !(entry as any).hadRecentInput) {
      reportMetric('cls', (entry as any).value);
    } else if (entry.entryType === 'longtask') {
      reportMetric('long-task', entry.duration);
    }
  }
});
perfObserver.observe({ type: 'largest-contentful-paint', buffered: true });
perfObserver.observe({ type: 'layout-shift', buffered: true });
perfObserver.observe({ type: 'longtask', buffered: true });
```

**Deep mechanics.** `IntersectionObserver` asynchronously reports intersection rectangles against the viewport or a specified root; `rootMargin` expands/contracts trigger area, and `threshold` defines ratio steps. Callbacks run on a task, not synchronously on scroll, which avoids scroll-handler jank. Observing many nodes shares one observer; `unobserve` elements once handled and `disconnect()` when no longer needed. Intersection ratios can be noisy with sticky elements or scrolling containers; choose root/rootMargin appropriately and test with dynamic content.

`ResizeObserver` observes the content box (and optionally border box) of elements, not a global window resize. It catches CSS/layout-driven size changes that `window.resize` misses. Observing multiple elements batches callbacks; writing layout inside the callback that changes the observed element's size can trigger a ResizeObserver loop error — defer or guard the update. Avoid using it for everything; CSS container queries handle styling, and observers are for JS behavior (canvas/chart drawing, virtualization calculations).

`MutationObserver` batches records in a microtask; each record has type, target, added/removed nodes, or attribute old value. It is useful for third-party script integration, sanitizing unexpected DOM, or testing, but observing `subtree/childList/attributes` broadly can be expensive and can fight framework rendering. If your own callback mutates observed DOM, you can create a loop; disconnect/guard appropriately.

`PerformanceObserver` receives buffered and live entries; observe with `{ type, buffered: true }` for supported entry types. Core Web Vitals definitions matter: LCP is the largest contentful paint (finalizes on user interaction or page hidden), CLS sums layout shift scores for unexpected shifts (ignoring recent input), INP-ish signals come from event timing rather than a single simple observer (event timing entries + interaction IDs); long tasks (`longtask`) help diagnose blocking. Reporting must be sampled/batched/sendBeacon-safe and privacy-conscious.

**Trap and production consequence.** Scroll handlers doing `getBoundingClientRect` for every element cause jank; IntersectionObserver replaces most of them. Forgetting to disconnect observers on component/page teardown or in SPAs leaks callbacks and retains detached DOM/charts. Do not use `MutationObserver` to detect layout changes (it observes DOM mutations, not geometry) — use ResizeObserver. Do not observe every node of a huge list with ResizeObserver; virtualization plus one or few observers scales better. PerformanceObserver callbacks must never throw or block; batch metrics and send them after load/idle with `sendBeacon`/keepalive. `buffered: true` can give entries that happened before the observer was created; support for entry types varies, so feature-detect via `PerformanceObserver.supportedEntryTypes`.

**Follow-up: how would you implement infinite scroll with IntersectionObserver?** Place a sentinel element at the end of the list and observe it relative to the scroll container/viewport with a rootMargin. When it intersects and no request is in flight, fetch the next page, append with stable keys, and keep the sentinel in view; stop when there are no more pages. Provide a manual "Load more" button and keyboard/screen-reader status so infinite scroll is accessible and errors can be retried without losing position.

---

## Q7. How do Web Workers work, including structured clone, transferables, and SharedArrayBuffer constraints?

**30-second answer.** A Web Worker runs JavaScript on a separate thread with a separate global scope, communicating via `postMessage()` and `onmessage`. Messages are copied with the **structured clone algorithm** (not JSON) by default, so functions/class instances/Proxies that are not cloneable throw `DataCloneError`; large ArrayBuffers can instead be **transferred** (zero-copy move, detached on sender) or shared via `SharedArrayBuffer` with atomics. Use workers for CPU-heavy parsing, diffing, crypto, image processing, and large data transforms to keep the main thread responsive. `SharedArrayBuffer` requires cross-origin isolation (`COOP: same-origin` + `COEP: require-corp` or `credentialless`) and careful synchronization; ordinary workers do not.

```ts
// worker.ts
self.onmessage = (event: MessageEvent<{ buffer: ArrayBuffer }>) => {
  const bytes = new Uint8Array(event.data.buffer);
  let sum = 0;
  for (let i = 0; i < bytes.length; i++) sum = (sum + bytes[i]) & 0xffff;
  self.postMessage({ sum }, { transfer: [] });
};

// main.ts
const worker = new Worker(new URL('./worker.ts', import.meta.url), {
  type: 'module',
});
worker.onmessage = (event: MessageEvent<{ sum: number }>) => {
  console.log('checksum', event.data.sum);
};

const buffer = new Uint8Array(50_000_000).buffer;
worker.postMessage({ buffer }, [buffer]); // transfer ownership; buffer is detached here
worker.terminate(); // stop when unmounted
```

Transferable example and cleanup:

```ts
function sendBitmap(worker: Worker, imageData: ImageData) {
  const canvas = document.createElement('canvas');
  canvas.width = imageData.width;
  canvas.height = imageData.height;
  const ctx = canvas.getContext('2d')!;
  ctx.putImageData(imageData, 0, 0);
  const offscreen = canvas.transferControlToOffscreen();
  worker.postMessage({ canvas: offscreen }, [offscreen]);
}
```

`SharedArrayBuffer` sketch (requires cross-origin isolation):

```ts
// worker.ts
onmessage = ({ data }: { data: { shared: Int32Array } }) => {
  Atomics.add(data.shared, 0, 1);
  Atomics.notify(data.shared, 0);
};

// main
const shared = new Int32Array(new SharedArrayBuffer(4));
worker.postMessage({ shared });
Atomics.waitAsync(shared, 0, 0).value.then(() => console.log(shared[0]));
```

**Deep mechanics.** Each worker has its own event loop, stack, and heap; DOM APIs are not available (though `OffscreenCanvas`, `WebGL`, `fetch`, IndexedDB, WebSockets, `postMessage`, and many platform APIs are). `type: 'module'` workers allow ES module imports; classic workers support `importScripts`. `new Worker(new URL('./worker.ts', import.meta.url))` is the bundler-friendly pattern because the URL is statically visible to Vite/webpack/esbuild.

Structured clone supports primitives, plain objects/arrays, Date, RegExp, Map/Set, ArrayBuffer/typed arrays, Blob/File, ImageBitmap, structured errors, and some host objects; it rejects functions, symbols, DOM nodes, class prototypes (plain objects lose class identity), and properties with getters? (own enumerable values are serialized). Structured clone is far faster and richer than JSON but still copies; huge objects can stall both threads and spike memory. Transferables (`ArrayBuffer`, `MessagePort`, `ImageBitmap`, `OffscreenCanvas` via `transferControlToOffscreen`, `ReadableStream`/`WritableStream` in modern browsers) move ownership without copying; after transfer the sender's buffer is detached (`byteLength === 0`). `SharedArrayBuffer` shares memory across threads; concurrent access requires `Atomics` for safe coordination; without synchronization you get data races/tearing. Cross-origin isolation is needed because shared memory + high-resolution timers historically enabled Spectre-class attacks.

**Trap and production consequence.** Sending a large object from a worker every scroll/frame copies data and can be as slow as the computation you moved off-thread; transfer buffers, use OffscreenCanvas for rendering, or batch/throttle updates. Detaching a buffer then reading it on the main thread yields errors/empty data — transfer ownership intentionally. Worker startup/import cost is real; create a small pool for parallel CPU work rather than spawning a worker per task, and terminate idle workers. OffscreenCanvas support varies; feature-detect and keep a main-thread fallback. Workers do not automatically inherit cookies for cross-origin `fetch`? (credentials behavior depends on request options/CORS) and do not have `window`/`localStorage`; use IndexedDB or explicit messages for shared state. In SSR/bundlers, ensure worker URL construction works in production builds and does not break with `file://`/CDN base paths. `SharedArrayBuffer` may be unavailable if the app cannot be cross-origin isolated (especially if it embeds cross-origin resources without CORP/CORS); do not assume it exists.

**Follow-up: when should you use `SharedArrayBuffer` instead of `postMessage`?** Use it for high-frequency, large shared data where copying would dominate (for example, audio buffers, simulation state, WASM memory) and you can manage synchronization with `Atomics` and cross-origin isolation. For most app tasks, `postMessage` with transferables and well-defined messages is simpler and safer.

---

## Q8. How do Service Workers and PWAs cache content, and how do you update them safely?

**30-second answer.** A Service Worker is a programmable network proxy installed per origin/scope that intercepts `fetch` events and can serve responses from Cache Storage, the network, or a combination. It has a lifecycle: install → activate (after old workers release clients) → fetch handling, with a waiting worker until `skipWaiting()`/clients claim. Use a carefully chosen caching strategy per resource type (cache-first for versioned static assets, network-first/stale-while-revalidate for HTML/API where freshness matters), precache only intentional assets, version caches and delete old ones on activate, and **never cache authenticated/personalized API responses in a shared cache** without careful design. Always provide an update flow: detect a new worker, notify the user, and reload when safe.

```ts
// sw.ts
const CACHE = 'app-shell-v3';
const PRECACHE_URLS = ['/', '/offline.html', '/assets/logo.svg'];

self.addEventListener('install', (event: Event) => {
  const e = event as ExtendableEvent;
  e.waitUntil(
    (async () => {
      const cache = await caches.open(CACHE);
      await cache.addAll(PRECACHE_URLS);
      // Do NOT call skipWaiting() unconditionally if users may have unsaved work.
    })(),
  );
});

self.addEventListener('activate', (event: Event) => {
  const e = event as ExtendableEvent;
  e.waitUntil(
    (async () => {
      const keys = await caches.keys();
      await Promise.all(keys.filter((key) => key !== CACHE).map((key) => caches.delete(key)));
      await (self as unknown as ServiceWorkerGlobalScope).clients.claim();
    })(),
  );
});

self.addEventListener('fetch', (event: FetchEvent) => {
  const request = event.request;
  if (request.method !== 'GET') return;
  const url = new URL(request.url);

  if (url.pathname.startsWith('/api/')) {
    // Network-first, no caching of authenticated responses in this example.
    event.respondWith(fetch(request));
    return;
  }

  if (request.mode === 'navigate') {
    // Navigations: network-first, fall back to cached shell/offline page.
    event.respondWith(
      fetch(request).catch(async () => {
        const cache = await caches.open(CACHE);
        return (await cache.match('/')) ?? (await cache.match('/offline.html'))!;
      }),
    );
    return;
  }

  if (url.pathname.startsWith('/assets/')) {
    // Cache-first for fingerprinted static assets.
    event.respondWith(
      (async () => {
        const cache = await caches.open(CACHE);
        const cached = await cache.match(request);
        if (cached) return cached;
        const response = await fetch(request);
        if (response.ok) await cache.put(request, response.clone());
        return response;
      })(),
    );
  }
});
```

Registration and update UX:

```ts
if ('serviceWorker' in navigator) {
  window.addEventListener('load', async () => {
    const registration = await navigator.serviceWorker.register('/sw.js');
    registration.addEventListener('updatefound', () => {
      const worker = registration.installing;
      worker?.addEventListener('statechange', () => {
        if (worker.state === 'installed' && navigator.serviceWorker.controller) {
          showUpdateBanner(); // On click: postMessage SKIP_WAITING, then reload on controllerchange.
        }
      });
    });
  });
}
```

**Deep mechanics.** The SW runs on its own thread, separate from the page, and is event-driven (may be terminated to save memory); all state must live in Cache Storage/IndexedDB/global caches. Scope determines which pages it controls; `importScripts`/module workers allow code organization, and build tools (Workbox or Vite PWA plugins) generate precache manifests with revision hashes. During install, `waitUntil` delays activation until precache completes; a failed install leaves the old SW active. A new worker enters `waiting` while old tabs still have clients, unless `skipWaiting()` is called; on `activate`, cleanup old caches and optionally `clients.claim()` (which can cause mixed-version behavior if pages load assets from different cache generations). `controllerchange` fires when a new worker takes control; guard reload loops by checking whether a controller existed before.

Caching strategies: **cache-first** is fast but can serve stale code/data indefinitely unless cache-busted; **network-first** is fresh but slow/offline-fragile; **stale-while-revalidate** serves cache then updates in background (good for non-critical API/CDN content); **network-only** for mutations/authenticated streams; **cache-only** for offline fallback. Versioned/fingerprinted assets can be immutable and cache-first with long HTTP `max-age`; HTML/API routes need revalidation/network logic. Keep `navigation preload` in mind for faster network-first navigations.

**Trap and production consequence.** SW bugs are "sticky": a broken or overly aggressive cache can persist across deployments and serve stale/broken HTML indefinitely, often requiring version bumps/unregister/clear-site-data recovery. Do not precache huge bundles or every route blindly; precaching competes with initial load bandwidth and storage quotas. Do not cache API responses per-user in a cache shared by all users on a device if logout/account switch leaves data behind; scope or purge caches on auth changes, or bypass SW caching for private APIs and use network-only/IndexedDB with encryption/clearing. Never cache opaque/error responses (`response.status === 200`/`ok`) without checking; a cached 404 is a production outage. Updates must respect unsaved forms/uploads: force reloading can lose work; show an update banner and apply on next navigation/idle. Test offline, slow 3G, and upgrade from the previous deployed SW version; verify in a fresh profile because localhost/SW caching can mask issues. Remember Swift/Chrome DevTools "Update on reload"/"Bypass for network" during debugging only — not production behavior. HTTPS (localhost exempt) is required.

**Follow-up: how do you handle logout/user switch with a Service Worker?** Treat auth-sensitive responses as network-only or manage them in IndexedDB with user scoping and explicit purge. On logout, clear Cache Storage entries for user-specific resources, IndexedDB namespaces for that user, and notify the SW to drop in-memory state; block cached navigation shells that could leak previous user data until the next user authenticates. Test account switching with back/forward and offline transitions.

---

## Q9. How does History API routing work in an SPA, and how do you handle focus, scroll, and deep-link fallback?

**30-second answer.** A client-side router intercepts link clicks/`popstate`, calls `history.pushState()`/`replaceState()` to update the URL without a full document load, and renders the matching view. Server hosting must rewrite unknown app routes to `index.html` so direct navigation/deep links reach the SPA, while API/asset paths still return their own responses. On navigation, manage accessibility and scroll deliberately: move focus to the main heading/content (or route-change announcer), set an informative `document.title`, and restore/scroll to top per router scroll behavior; don't leave keyboard/screen-reader focus on a removed link. Use `replaceState` for transient filter updates so Back isn't polluted, and preserve/read history `state` and query params for shareable UI state.

```ts
// Blocking full reload for a link (or let your framework/router do it).
document.addEventListener('click', (event) => {
  const target = event.target as Element | null;
  const link = target?.closest('a');
  if (!link || event.defaultPrevented || event.button !== 0) return;
  if (event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return;
  if (link.target && link.target !== '_self') return;
  const url = new URL(link.href, location.href);
  if (url.origin !== location.origin) return;

  event.preventDefault();
  history.pushState({ from: location.pathname }, '', url.pathname + url.search);
  renderRoute(url.pathname);
  focusMainHeading();
});

window.addEventListener('popstate', (event) => {
  // event.state is the state passed to pushState/replaceState.
  renderRoute(location.pathname);
  // Browser restores scroll for same-document history; custom virtual lists may need restoration.
});
```

```nginx
# nginx fallback: serve index.html for app routes, not for files/API.
location /api/ { try_files $uri @api; }
location /assets/ { try_files $uri =404; }
location / {
  try_files $uri $uri/ /index.html;
}
```

**Deep mechanics.** `pushState(state, unused, url)` adds a history entry and changes the displayed URL; `replaceState` changes the current entry without adding one; `state` is structured-cloneable data associated with that entry. The browser's back/forward fires `popstate` and restores the URL; the router must render the matching view and update state. `hashchange`/hash routing (`#/path`) works without server rewrites but has SEO/scroll/link semantics limitations and is usually legacy; path-based routing is preferred with proper server config. `history.scrollRestoration = 'manual'` lets a router implement its own scroll positions, needed for virtualized lists, nested scroll containers, and route-specific restoration.

Server fallback must not swallow missing assets/API calls (returning `index.html` for `/api/users` with 200 breaks clients); rewrite only HTML navigation routes and return 404 for unknown static assets. Base href/`<base>` and deploy subpath need matching router base and asset URLs. For multi-tenant/cache setups, serve `index.html` with appropriate cache headers (short/no-cache so new deployments are picked up) while hashed assets are immutable.

Accessibility on SPA navigation: a full-page navigation signals change to assistive tech automatically, but pushState does not. After rendering, update `document.title` and move focus to an `h1`/main container with `tabindex="-1"` (avoid changing visible focus outline unexpectedly), or use a live region to announce the new page. Preserve focus for same-page dialogs/filters where appropriate; don't reset focus on every keystroke/filter update if the user is typing, only on actual route/content change. In-page anchor links need focus/scroll handling too.

**Trap and production consequence.** Without server rewrite, refreshing `/orders/42` returns server 404 — a classic production bug hidden in SPA dev servers. With an overbroad rewrite, missing JS/CSS returns HTML with 200 and causes MIME/parse errors; scope rewrites carefully. Letting Back trigger full reloads or losing filter state makes the app feel broken; push query/filter state into the URL and respect `replaceUrl` for noisy updates. Not handling lazy-chunk failures after deploy leaves users on a white screen when navigating to an old route; detect navigation/chunk errors and prompt a reload (with loop protection). Avoid storing secrets or huge objects in `history.state` (it persists and is copied on reload); keep it small and serializable. Scroll restoration bugs (jumping to top when opening a modal or changing filters, or not returning to list position when opening a detail then going back) come from blanket scroll-on-navigation logic; scope it to actual route changes and save/restore list scroll for virtualized lists manually. Ensure the app works with middle-click/new-tab, copy link, and browser Back/Forward.

**Follow-up: how do you implement scroll restoration for a virtualized list?** Save the scroll container's `scrollTop` (and rendered item index/anchor) in history state or a per-entry cache keyed by URL before navigating away. On return, restore the virtualizer's scroll offset and data page/state before/while rendering so it can jump to the right position, then fine-tune to the anchor item. Do not rely on the browser's native restoration when content is virtualized because the total height changes as data loads.

---

## Q10. How do you choose between WebSocket, Server-Sent Events, and polling for real-time updates?

**30-second answer.** Use **WebSocket** for full-duplex, low-latency bidirectional communication (chat, collaborative editing, live trading, typing indicators, client commands to server). Use **Server-Sent Events (SSE)** for server-to-client one-way streams over HTTP (notifications, job progress, live scores, token streaming), with built-in reconnection/event IDs and simpler infrastructure. Use **polling** (short or long) for simple, infrequent, or legacy-compatible refresh needs where near-real-time isn't critical. In production, all three need reconnection with backoff/jitter, auth/session handling (tokens/cookies), heartbeats/stale detection, visibility lifecycle, message ordering/deduplication, backpressure, and fallbacks.

```ts
type Update = { type: 'price'; symbol: string; price: number };

class LivePrices {
  private socket: WebSocket | null = null;
  private retries = 0;
  private closedByUser = false;
  private readonly seen = new Set<string>();

  constructor(
    private readonly url: string,
    private readonly onUpdate: (update: Update) => void,
  ) {}

  connect() {
    this.closedByUser = false;
    this.socket = new WebSocket(this.url);

    this.socket.onopen = () => {
      this.retries = 0; // Reset backoff after a real connection.
      this.socket?.send(JSON.stringify({ type: 'subscribe', symbols: ['AAPL'] }));
    };

    this.socket.onmessage = (event) => {
      const update = JSON.parse(event.data) as Update & { id?: string };
      if (update.id && this.seen.has(update.id)) return; // Deduplicate replays.
      if (update.id) this.seen.add(update.id);
      this.onUpdate(update);
    };

    this.socket.onclose = () => {
      if (this.closedByUser) return;
      const delay = Math.min(30_000, 500 * 2 ** this.retries) + Math.random() * 500;
      this.retries++;
      setTimeout(() => this.connect(), delay);
    };

    this.socket.onerror = () => this.socket?.close();
  }

  disconnect() {
    this.closedByUser = true;
    this.socket?.close();
    this.socket = null;
  }
}
```

SSE with reconnection relying on `Last-Event-ID`:

```ts
const source = new EventSource('/api/jobs/42/events', { withCredentials: true });

source.addEventListener('progress', (event) => {
  const data = JSON.parse((event as MessageEvent).data) as { percent: number };
  updateProgress(data.percent);
});

source.addEventListener('done', () => source.close());
source.onerror = () => {
  // EventSource reconnects automatically (unless closed/HTTP error);
  // surface a reconnecting state and fall back to polling after repeated failures if needed.
};
```

**Deep mechanics.** WebSocket starts as an HTTP upgrade (`101 Switching Protocols`) and then becomes a framed message connection. It is full-duplex and supports text/binary frames, but you must implement ping/pong (or app-level heartbeat) because intermediaries may silently drop idle connections; proxies/load balancers need WebSocket upgrade support and sticky sessions if state is server-local. Messages arrive in order per connection, but reconnection requires resuming missed messages via cursors/sequence IDs or refetching snapshots. SSE is standard HTTP streaming (`text/event-stream`) with `data:`, `event:`, `id:`, and `retry:` fields; browsers auto-reconnect and send `Last-Event-ID` on retry (HTTP/1.1 connection limits apply per origin — HTTP/2+ multiplexing helps). SSE supports cookies naturally and works well with HTTP auth/reverse proxies, but is server-to-client only; client actions use separate POSTs. Polling is simplest, cache-friendly when ETags/conditional requests are used, and works everywhere, but latency/load trade-offs: short polling wastes requests, long polling holds connections, and visibility changes should pause/resume.

Auth: cookies + same-origin are simplest for WebSocket/SSE handshakes (subject to CSRF/origin checks for WebSocket upgrades — servers must validate `Origin` to prevent cross-site WebSocket hijacking). Tokens in query strings leak into logs/history; prefer a short-lived ticket/subprotocol or cookie. Backend fan-out across instances needs pub/sub (Redis, NATS, Kafka, etc.) and presence/last-seen logic. For delta updates, deliver snapshots + sequence numbers so clients can recover after gaps; apply idempotent updates and dedupe message IDs. Flow control: a slow client receiving a firehose needs server-side buffering limits/drop-to-snapshot strategy, and clients should process batches/backpressure rather than queue unboundedly. Pause/background tabs: browsers throttle timers/connections; use `visibilitychange` to slow polling or reconnect/re-sync on return, and use Web Locks/leader election if multiple tabs should share one connection.

**Trap and production consequence.** Naive reconnect loops without jitter/backoff DDoS your server during an outage; cap attempts, honor `Retry-After`/server hints, and show connection state. Reconnecting after a gap without a sequence cursor silently misses updates; on reconnect request a snapshot/since cursor. Mixing optimistic local edits with server broadcasts without versioning causes lost updates; use server versions/CRDT/OT or last-write-wins with explicit conflict UX. Leaving sockets open in hidden tabs/battery saver drains battery; close on logout and on page hide if appropriate. Don't put secrets/tokens in WebSocket URLs or log raw message payloads (PII). SSE behind a proxy buffering responses can appear "stuck" until the buffer flushes; configure `X-Accel-Buffering: no`/compression/proxy buffering appropriately and heartbeat comments (`: ping`) to keep connections alive. Long polling can exhaust server workers/connections; measure connection counts and set timeouts. Client-side message handlers must validate schemas and never trust server payloads as HTML; render text safely.

**Follow-up: how do you handle tokens/refresh with realtime connections?** Prefer HttpOnly session cookies validated on upgrade (plus strict Origin checks) so the connection inherits the browser session. If using short-lived tokens, authenticate the handshake then keep the connection authorized server-side, and close/reconnect on logout or credential refresh; for a token that expires mid-connection, either short-lived connections with reconnect or an in-band re-auth message. Never rely on client-supplied user IDs in message payloads for authorization.

---

## Q11. How do CSP, Trusted Types, iframe sandbox, COOP/COEP/CORP, and Permissions-Policy fit together?

**30-second answer.** They are layered browser security controls with different jobs: **CSP** restricts where scripts/styles/frames/connections can load from and blocks inline script unless allowed; **Trusted Types** (via CSP `require-trusted-types-for 'script'`) makes DOM XSS sinks like `innerHTML` reject raw strings so dangerous HTML must pass a policy; **iframe `sandbox`** restricts capabilities of embedded content (scripts, same-origin, forms, popups, downloads); **COOP/COEP/CORP** control cross-origin window isolation and resource embedding — enabling `SharedArrayBuffer`/stronger isolation with `COOP: same-origin` + `COEP: require-corp`; **Permissions-Policy** disables sensitive browser features (camera, geolocation, microphone) by default/flags rather than requesting them. Start with output encoding/sanitization, then use CSP/Trusted Types as defense in depth.

```http
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-r4nd0m' 'strict-dynamic';
  style-src 'self' 'nonce-r4nd0m';
  img-src 'self' data: https://cdn.example.com;
  connect-src 'self' https://api.example.com wss://rt.example.com;
  frame-src https://trusted.example.com;
  object-src 'none';
  base-uri 'self';
  frame-ancestors 'none';
  form-action 'self';
  require-trusted-types-for 'script';
  trusted-types default angular;
  report-uri /csp-report;
```

`frame-ancestors 'none'` is CSP's clickjacking control (also set `X-Frame-Options: DENY` for older clients). Use nonces (per response, ideally generated server-side) + `strict-dynamic` for modern CSP; avoid `unsafe-inline`/`unsafe-eval`. For SPA/SSR apps, inject the nonce into the HTML and configure hydration/scripts accordingly.

Trusted Types policy (only for content that is genuinely sanitized):

```ts
import DOMPurify from 'dompurify';

const policy = trustedTypes.createPolicy('default', {
  createHTML: (input: string) =>
    DOMPurify.sanitize(input, {
      USE_PROFILES: { html: true },
      FORBID_TAGS: ['style', 'form'],
    }),
});

container.innerHTML = policy.createHTML(userProvidedMarkdownHtml);
```

```html
<!-- Restrict an embedded third-party widget. -->
<iframe
  src="https://widget.example.com/embed?id=42"
  sandbox="allow-scripts allow-same-origin"
  referrerpolicy="strict-origin-when-cross-origin"
  loading="lazy"
  title="Booking widget"
></iframe>
```

Coordination headers:

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
Cross-Origin-Resource-Policy: same-origin  ; on your own resources, or cross-origin on public CDN assets
Permissions-Policy: camera=(), microphone=(), geolocation=(self), payment=(self)
```

**Deep mechanics.** CSP is allowlist/default-deny per directive. `script-src` governs JS execution; inline event handlers/`javascript:` URLs and `eval`/`new Function` need explicit unsafe allowances (avoid them). `strict-dynamic` with nonces/hashes lets trusted scripts load further scripts, simplifying dynamic loaders/analytics while blocking injected script tags. CSP also has `report-to`/`Reporting-Endpoints` for violation reports; collect them for rollout but rate-limit/sanitize reports. `sandbox` (HTML attribute or CSP `sandbox`) applies restrictions unless tokens allow them: without `allow-scripts` no JS runs; without `allow-same-origin` the iframe gets an opaque origin (even if its URL is same-origin); combining `allow-scripts` + `allow-same-origin` lets same-origin frames remove the sandbox attribute in some cases, so avoid it for untrusted content. `allow-popups`, `allow-forms`, `allow-downloads`, `allow-modals` should only be granted deliberately; `allow-top-navigation` is especially risky.

COOP severs the opener relationship between browsing contexts (preventing cross-origin pages from manipulating `window.opener`/sharing process state); COEP requires cross-origin subresources to opt in via CORS or CORP, making cross-origin isolation possible when paired with COOP `same-origin`; CORP prevents other origins from embedding your responses (`same-origin`, `same-site`, `cross-origin`). Cross-origin isolation enables `SharedArrayBuffer`, high-resolution timers, and stronger Spectre mitigations, but can break third-party images/scripts/iframes that lack CORP/CORS — roll it out with audit and use `credentialless` where suitable (support varies). Permissions-Policy (HTTP header; historically Feature-Policy) controls features for the page and iframes via `allow` attributes; disabling unused camera/mic/geolocation reduces attack surface and prompts.

**Trap and production consequence.** CSP that only exists in report-only mode or contains `'unsafe-inline' 'unsafe-eval' *` provides little protection; avoid break-glass relaxations that become permanent. Inline scripts from analytics/chat widgets are a common reason teams weaken CSP — use nonces or isolate third-party scripts. Trusted Types requires sanitizing HTML properly (a permissive policy that just returns input defeats its purpose); use a maintained sanitizer with a strict allowlist and test against mutation XSS. Don't forget `postMessage` security: verify `event.origin` and `event.source`, use explicit target origins, and validate message shapes — sandboxed iframes can still send messages if scripts are allowed. `X-Frame-Options`/`frame-ancestors` prevent clickjacking; do not rely on JavaScript frame-busting. Overly broad CORS (`Access-Control-Allow-Origin: *` with credentials) and wildcard CSP `connect-src` undermine the architecture. Rollout plan: add CSP in report-only, collect violations, tighten, then enforce; stage COOP/COEP/CORP together and test third-party embeds; verify with browser security scanners and automated tests (e.g., checking headers in CI).

**Follow-up: how do you roll out CSP without breaking the app on day one?** Start with `Content-Security-Policy-Report-Only`, a strict draft policy, and a report collector; fix inline scripts/styles, move to nonces/hashes or external files, and add needed third-party origins narrowly. Test in staging with production-like widgets, then switch to enforcing while keeping reports. Avoid copying another site's policy; derive it from actual requests and review each exception.

---

## Q12. How should you design frontend authentication: session cookies/BFF vs tokens, OIDC PKCE, and CSRF/XSS/refresh rotation?

**30-second answer.** For most browser apps, **HttpOnly, Secure, SameSite session cookies** with a same-origin server/BFF are the safest default: JavaScript never touches the session credential, XSS cannot exfiltrate it as easily, and the server can revoke sessions and enforce authorization. For OAuth/OIDC login, use **Authorization Code flow with PKCE** in a system browser/redirect (never implicit flow or client secret in a public SPA); the backend exchanges the code and establishes its own session cookie. Bearer tokens in browser memory/`localStorage` are vulnerable to XSS and hard to revoke; if a pure SPA token architecture is mandatory, keep access tokens short-lived in memory, use rotating refresh tokens bound to the client with secure storage (prefer BFF), and understand that CSRF protection is still needed for cookie endpoints. In all designs: server enforces authorization per request, state-changing cookie requests have CSRF defenses, tokens/logout/sessions are rotated and revocable, and auth state changes clear caches/state.

```ts
// Frontend: redirect to login (OIDC Authorization Code + PKCE handled by server/BFF).
export function startLogin() {
  const state = crypto.randomUUID();
  sessionStorage.setItem('oauth_state', state);
  location.assign(`/auth/login?state=${encodeURIComponent(state)}`);
}

// After redirect back, the BFF has exchanged the code and set an HttpOnly session cookie.
// The SPA calls same-origin APIs with credentials included automatically.
async function loadProfile() {
  const response = await fetch('/api/me', { credentials: 'same-origin' });
  if (response.status === 401) {
    redirectToLogin();
    return null;
  }
  return response.json();
}
```

Cookie configuration (server/BFF):

```http
Set-Cookie: __Host-session=<opaque-random-id>; Path=/; Secure; HttpOnly; SameSite=Lax
```

For state-changing cookie requests, combine SameSite with CSRF tokens (synchronizer token or double-submit) and validate `Origin`/`Referer` where applicable; for Angular `HttpClient`, the built-in `XSRF-TOKEN` → `X-XSRF-TOKEN` header handles same-origin requests when the server sets the readable CSRF cookie.

Token-based alternative sketch (only when BFF isn't feasible):

```ts
// Keep access token in memory only; refresh via an HttpOnly, SameSite cookie endpoint (BFF-lite).
let accessToken: string | null = null;

async function refreshAccessToken() {
  const res = await fetch('/auth/refresh', {
    method: 'POST',
    credentials: 'same-origin',
  });
  if (!res.ok) throw new Error('Session expired');
  const data = (await res.json()) as { accessToken: string };
  accessToken = data.accessToken;
}
```

**Deep mechanics.** OAuth 2.0/OIDC **Authorization Code + PKCE** protects public clients: the client creates a random code verifier, sends its hash (code challenge) with the authorization request, and proves possession of the verifier when exchanging the code; the code is exchanged over a back channel (ideally by the BFF) with exact redirect URI matching. The browser redirect uses the system browser (for native apps) to avoid credential phishing and shared cookie issues. OIDC `state` prevents login CSRF; `nonce` binds ID tokens; libraries/backends validate issuer, audience, signature, expiry, and redirect URI. A BFF (backend-for-frontend) pattern keeps tokens server-side, forwards user identity to APIs, and gives the SPA a first-party session cookie; it simplifies CORS/CSRF/XSRF and enables server-side logout/session revocation.

Cookies: `HttpOnly` blocks JS access (protects against token theft via XSS), `Secure` requires HTTPS, `SameSite=Lax` sends cookies on top-level GET navigations but not cross-site POST/XHR (mitigates CSRF), `SameSite=Strict` is stricter but affects external-link navigation UX. `__Host-` prefix enforces Secure, Path=/, no Domain. Session cookies should be opaque random IDs stored hashed server-side, with rotation on privilege change/login, idle/absolute timeouts, and server-side revocation. Logout must invalidate the server session, clear cookies, and clear client caches/service worker user data.

CSRF: cookie-authenticated state-changing endpoints need synchronizer/double-submit tokens and/or strict Origin checks; GET requests must not mutate state. SameSite is helpful but not a complete defense against subdomain/older-browser/edge cases. XSS defeats cookie protections for actions the user can perform while logged in (attacker script runs with user's origin), so CSP/Trusted Types/sanitization/output encoding remain essential; HttpOnly mainly prevents token exfiltration and persistence.

**Trap and production consequence.** Storing long-lived tokens in `localStorage`/IndexedDB/sessionStorage makes any XSS a full account takeover with persistent token theft; tokens in URLs leak through logs/Referer/history. Putting a client secret in a SPA is not secret. Using implicit flow or skipping PKCE/state validation exposes tokens/intercepts logins. Refresh token rotation with reuse detection matters: if a refresh token is stolen/replayed, revoke the session family. Avoid infinite 401 refresh loops: single-flight refresh, queue pending requests, and log out/redirect when refresh fails; never refresh in an interceptor for the refresh endpoint itself. Multiple tabs can race refresh; coordinate via BroadcastChannel or a server session cookie with a single refresh. Changing accounts in one tab must clear other tabs'/caches' user data (BroadcastChannel/storage events, SW caches, in-memory stores, React/Angular query caches). Do not hide admin UI only on the client — server APIs must enforce roles; never trust client-calculated permission flags. Handle logout CSRF and redirect/open-redirect validation (allowlist redirect targets). For SSR, cookies are not automatically available on server API calls; forward them only to trusted origins and never render personalized HTML into shared CDN caches.

**Follow-up: when is a bearer-token SPA justified?** When there is no same-origin backend/BFF possibility (third-party APIs, cross-domain microservices, mobile/desktop clients sharing the flow), or when short-lived tokens are needed for distributed service calls. Even then, prefer BFF/BFF-lite with HttpOnly refresh cookies and in-memory access tokens, and design for XSS containment, revocation, and CSRF on any cookie endpoints.

---

## Q13. How do you optimize responsive images and web fonts for LCP and CLS, and which metrics matter?

**30-second answer.** For images: use modern formats (AVIF/WebP) with responsive `srcset`/`sizes` (or `<picture>` for art direction/fallbacks), reserve intrinsic dimensions/`aspect-ratio` to prevent CLS, lazy-load below-the-fold images, and **eagerly fetch/high-priority the LCP image** (preload or `fetchpriority="high"`, no lazy loading) without over-prioritizing other images. For fonts: subset, use `woff2`, `font-display: swap` (or `optional` when layout stability matters more), self-host when appropriate, preload only the critical font files actually used above the fold, and match fallback metrics (`size-adjust`, `ascent-override`, `descent-override`, `line-gap-override`) to minimize swap-induced layout shift. Measure LCP and CLS with field data (RUM), not only lab scores.

```html
<!-- LCP hero: known dimensions, high priority, responsive candidates. -->
<link
  rel="preload"
  as="image"
  href="/hero-1600.avif"
  imagesrcset="/hero-800.avif 800w, /hero-1600.avif 1600w"
  imagesizes="100vw"
  fetchpriority="high"
/>

<img
  src="/hero-1600.avif"
  srcset="/hero-800.avif 800w, /hero-1600.avif 1600w"
  sizes="100vw"
  width="1600"
  height="900"
  alt="Spring collection"
  fetchpriority="high"
  decoding="async"
/>

<!-- Below-the-fold image: lazy, dimensions reserved. -->
<img
  src="/product-600.webp"
  srcset="/product-300.webp 300w, /product-600.webp 600w, /product-900.webp 900w"
  sizes="(max-width: 600px) 100vw, 320px"
  width="600"
  height="450"
  loading="lazy"
  decoding="async"
  alt="Linen jacket"
/>
```

```css
@font-face {
  font-family: 'InterVariable';
  src: url('/fonts/inter-variable-subset.woff2') format('woff2-variations');
  font-weight: 100 900;
  font-display: swap;
  unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+2000-206F, U+20AC;
}

@font-face {
  font-family: 'Inter Fallback';
  src: local('Arial');
  size-adjust: 107%;
  ascent-override: 90%;
  descent-override: 22.43%;
  line-gap-override: 0%;
}

:root {
  font-family: 'InterVariable', 'Inter Fallback', system-ui, sans-serif;
}
```

**Deep mechanics.** `srcset` with width descriptors (`400w`) + `sizes` tells the browser the layout width so it can choose an appropriate candidate based on device pixel ratio and network; `sizes` must reflect actual CSS layout (including container sizes) or the browser downloads the wrong file. `loading="lazy"` defers images outside a browser-defined viewport distance; the LCP image must never be lazy or hidden until JS runs. `fetchpriority="high"` influences request priority; `preload` fetches earlier, but preloading an unused/responsive-mismatched asset wastes bandwidth and can compete with CSS/fonts/JS. `decoding="async"` moves image decode off the main thread, helping interaction responsiveness, but should be tested. For `<picture>`, `<source type="image/avif">` then WebP then JPEG fallback lets the browser pick the first supported format; art direction uses media conditions.

LCP measures when the largest above-the-fold content element (image, text block, video poster) is painted relative to navigation; optimize discovery (preload/early HTML), load priority, server TTFB, render-blocking CSS, and image size. CLS measures unexpected layout shifts during the page lifetime (impact × distance); causes include images/iframes/videos without dimensions, dynamically injected banners, fonts swapping with different metrics, late-loading ads/embeds, and UI that shifts after interaction (ignored near recent input). Reserve space for embeds/ads, use aspect-ratio, and avoid inserting content above existing content. INP (Interaction to Next Paint) reflects interaction latency and is affected by long tasks, heavy JS, and large DOM; image/font optimization helps indirectly by freeing network/main-thread resources.

Fonts: `font-display: auto/block/swap/fallback/optional` controls swap period; `optional` avoids layout shift by using fallback if the font doesn't arrive quickly (may not show custom font on slow connections). Preload fonts only if they are used on the initial viewport and same-origin/CORS configured (`crossorigin` on font preload must match font fetch mode). Variable fonts reduce file count/weight range requests; subsetting removes unused glyphs but ensure all required languages/symbols are included (watch error states/fallback). `size-adjust`/metric overrides align fallback font metrics to reduce reflow and CLS. Avoid loading multiple weights/styles that aren't visible; use `font-synthesis: none` carefully if missing bold/italic shouldn't be synthesized.

**Trap and production consequence.** Preloading many images/fonts delays the real critical resource due to bandwidth contention and browser cache/key priority. Putting `loading="lazy"` on the hero hurts LCP; putting `fetchpriority="high"` on everything makes nothing high priority. Using one huge 3000px image scaled down to a 300px card wastes mobile bandwidth; use CDN-resized candidates and verify `sizes`. Missing width/height or CSS `height: auto` without aspect ratio causes CLS. A web font that downloads late with `font-display: block` can hide text (FOIT) for seconds; `swap` shows fallback with potential shift. `document.fonts.ready` or JS-measured loading shouldn't be required for text visibility. Font `unicode-range` enables on-demand subset downloads; verify copy/paste and non-Latin pages. Cache-bust font URLs and set immutable caching for hashed assets; avoid third-party font hosts with slow/blocked connections unless privacy/availability are handled (self-host where feasible). Measure real-user LCP/CLS by element/route; lab throttling helps diagnosis but field data catches device/network variety. Don't chase a perfect Lighthouse score while shipping a slow LCP image or blocked main thread.

**Follow-up: how would you diagnose a poor LCP?** Use field RUM/Chrome UX Report/DevTools Performance and WebPageTest filmstrip to identify the LCP element and its subparts (TTFB, resource load delay, load duration, render delay). Check if the LCP image is discoverable in HTML/preloaded, correctly sized/compressed, high priority, not lazy/hidden by JS, and not blocked behind client rendering/auth. Improve server/CDN TTFB, inline critical CSS, reduce render-blocking resources, and prioritize the LCP request.

---

## Q14. How do you render very large lists and dashboards efficiently and accessibly?

**30-second answer.** Do not render thousands of DOM rows at once. Use **windowing/virtualization** for long uniform lists/tables (render only visible + overscan rows, use fixed or measured item heights, stable keys) and avoid unbounded DOM size. For mostly static/off-screen sections, CSS `content-visibility: auto` with `contain-intrinsic-size` can skip rendering work but must be used carefully with accessibility/search and dynamic heights. Keep filtering/sorting/aggregation off the main thread or incremental (Web Worker, indexed data, memoized selectors), paginate where appropriate, and preserve accessibility: virtualized lists still need semantic roles/row counts, keyboard navigation, focus retention when rows unmount, and a real table/list alternative for screen readers where feasible.

```ts
// Minimal fixed-row virtual list sketch (framework-agnostic, main-thread math only).
const ROW_HEIGHT = 40;
const OVERSCAN = 5;

function visibleRange(scrollTop: number, viewportHeight: number, total: number) {
  const start = Math.max(0, Math.floor(scrollTop / ROW_HEIGHT) - OVERSCAN);
  const visible = Math.ceil(viewportHeight / ROW_HEIGHT) + OVERSCAN * 2;
  const end = Math.min(total, start + visible);
  return { start, end };
}

function renderRows(container: HTMLElement, total: number, scrollTop: number) {
  const { start, end } = visibleRange(scrollTop, container.clientHeight, total);
  const spacer = container.querySelector<HTMLElement>('.spacer')!;
  const list = container.querySelector<HTMLElement>('.rows')!;
  spacer.style.height = `${total * ROW_HEIGHT}px`;
  list.style.transform = `translateY(${start * ROW_HEIGHT}px)`;

  list.replaceChildren(
    ...Array.from({ length: end - start }, (_, i) => {
      const row = document.createElement('div');
      row.setAttribute('role', 'listitem');
      row.dataset.index = String(start + i);
      row.style.height = `${ROW_HEIGHT}px`;
      row.textContent = `Row ${start + i + 1}`;
      return row;
    }),
  );
}
```

For a table, keep semantic structure or attach appropriate ARIA grid/table roles and `aria-rowcount`/`aria-rowindex` so assistive tech knows the total set; provide a search/filter and pagination or "download CSV" when needed. For dashboards, lazy-load chart libraries and data per widget (`@defer`, dynamic import), cap chart points (aggregate), pause live updates when offscreen/hidden, and render charts with accessible summaries/tables.

```css
.deferred-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 600px; /* estimated height to reduce scrollbar jumps */
}

.scroll-list {
  overflow: auto;
  height: 480px;
  contain: strict; /* if styling allows: limits layout/paint scope */
}
```

**Deep mechanics.** Virtualization replaces the full list with a sized spacer and a small window of rows positioned at the right offset. Fixed-height rows are cheap: index math determines visible range. Variable-height content requires measuring rows (ResizeObserver/cached heights/prefix sums) or estimated heights with scroll anchoring corrections; it is much more complex and can jump if measurements change. Keeping the same DOM row elements and updating content vs recreating has trade-offs: recreating is simpler but can hurt focus/IME; updating in place avoids focus loss and churn. Overscan prevents blank flashes during fast scroll; too much overscan cancels the DOM savings. Use `overflow-anchor`/scroll compensation when data loads above the current position. Search/filtering should reset scroll deliberately and keep context.

`content-visibility: auto` skips layout/paint for off-screen content while keeping elements in the DOM (search/find-in-page can still work; accessibility tree behavior depends on browser/version). It needs `contain-intrinsic-size` (or `auto`) to estimate size so scrollbar/scroll position don't jump; as sections render, actual height replaces the estimate. `contain: layout paint` scopes layout/paint effects and can improve performance but clips overflow and creates a containing block/stacking context — ensure dropdowns/sticky elements aren't broken. CSS `content-visibility` is not a replacement for virtualization when the DOM itself is huge (hundreds of thousands of nodes still consume memory/accessibility tree cost).

Large dashboards: data processing (sorting, aggregating, time series downsampling) can run in a worker; rendering many SVG/canvas elements is expensive. Canvas/WebGL charts can handle more points but need accessible alternatives (data table/summary, keyboard tooltips, text descriptions). Avoid re-rendering the whole dashboard on one timer tick; update individual widgets and batch/schedule with visibility checks.

**Trap and production consequence.** Virtualizing a list breaks Ctrl+F/search, screen-reader browsing, and keyboard focus if the focused row is scrolled out and unmounted; preserve scroll position, implement keyboard navigation with `aria-activedescendant`/roving focus, and ensure focus isn't lost. If the user tabs through rows, keep the active row mounted. `role="grid"`/`table` ARIA must match the DOM/behavior or it misleads assistive tech — test with a screen reader. Unbounded DOM rows on low-end devices cause long style recalculation and memory crashes; measure node count and INP. Infinite scroll without a "load more"/visible end state or without URL state is disorienting and inaccessible; support pagination and restore position. Do not fake list semantics with divs without roles; tables have real semantics. Be careful with `content-visibility: auto` on sections containing focus/anchors/fields — off-screen elements may not be findable until rendered depending on browser; test find-in-page, anchor links, and printing. Charts that animate/re-layout on every resize can jank; debounce/ResizeObserver and avoid layout reads in loops. Live dashboards that poll every second multiply backend/network cost; use realtime push, visibility pause, and backoff.

**Follow-up: when would you choose pagination over virtualized infinite scrolling?** Use pagination when items are task-focused, shareable, printable, or need clear completion/navigation (search results, audit logs, admin tables). Use virtualized scroll when continuous browsing is natural (feeds, large message lists), with accessible keyboard interaction and optional "load more". Pagination is simpler, more accessible, and cache/URL friendly; virtualization shines when users need to scan large local datasets quickly.

---

## Q15. How do you build accessible forms with validation, error summaries, and live regions?

**30-second answer.** Every control needs a persistent **label**, programmatic association (`for`/`id` or wrapping label), and `autocomplete`/`inputmode`/`type` where appropriate. Errors must be announced and associated: set `aria-invalid="true"` on invalid controls, connect messages with `aria-describedby`, keep error text specific and adjacent, and move focus to an **error summary** on submit failure so keyboard/screen-reader users can find all issues. Use `aria-live`/`role="status"` for non-urgent status updates and `role="alert"` sparingly for immediate errors; do not provide validation only on blur while clearing errors on input, and never rely on color alone. Validate on submit / after first error, keep values on failure, and ensure forms are fully keyboard operable with visible focus.

```html
<form novalidate id="order-form">
  <div role="alert" aria-live="assertive" id="form-summary" tabindex="-1" hidden>
    <h2>There are 2 problems with your order</h2>
    <ul>
      <li><a href="#email">Email is required</a></li>
      <li><a href="#qty">Quantity must be at least 1</a></li>
    </ul>
  </div>

  <label for="email">Email address</label>
  <input
    id="email"
    name="email"
    type="email"
    autocomplete="email"
    aria-describedby="email-hint email-error"
    aria-invalid="true"
    required
  />
  <p id="email-hint">We only use this for order updates.</p>
  <p id="email-error" class="error">Enter your email address.</p>

  <label for="qty">Quantity</label>
  <input
    id="qty"
    name="qty"
    type="number"
    min="1"
    inputmode="numeric"
    aria-describedby="qty-error"
    aria-invalid="true"
    value="0"
  />
  <p id="qty-error" class="error">Quantity must be at least 1.</p>

  <button type="submit">Place order</button>
  <p role="status" id="save-status"></p>
</form>
```

```ts
function showErrorSummary(form: HTMLFormElement, errors: string[]) {
  const summary = form.querySelector<HTMLDivElement>('#form-summary')!;
  summary.hidden = errors.length === 0;
  summary.querySelector('ul')!.innerHTML = '';
  for (const error of errors) {
    const li = document.createElement('li');
    const link = document.createElement('a');
    link.href = '#';
    link.textContent = error;
    link.addEventListener('click', (event) => {
      event.preventDefault();
      // Replace with mapping error -> field id.
      form.querySelector<HTMLElement>('.is-invalid')?.focus();
    });
    li.appendChild(link);
    summary.querySelector('ul')!.appendChild(li);
  }
  if (errors.length) summary.focus();
}
```

**Deep mechanics.** Accessible name: native `<label for>` creates the control's accessible name; `aria-label`/`aria-labelledby` are alternatives when no visible label fits (prefer visible labels). Placeholder is not a label (disappears on typing and low contrast); use it only as format hint. Help text and error text referenced by `aria-describedby` are read after the control's name/role/value, so a screen reader user hears the issue when focusing the field. `aria-invalid` tells assistive tech the field is invalid; it doesn't announce errors itself, so pair with a live region/summary and `aria-describedby`. Do not toggle `aria-invalid`/error message on every keystroke before the user has finished (causes noisy announcements and premature errors); validate on blur after first interaction or on submit, then update live carefully. If you use `role="alert"` on an element that already exists and becomes visible, note that many screen readers announce it; avoid flooding with repeated alerts on every keystroke. Status messages ("Saved", "Sending…") use `role="status"`/`aria-live="polite"` and should not steal focus.

Native validation: use `required`, `type`, `pattern`, `min`/`max`, `step`, and `:invalid`/`:user-invalid` for styling, but don't rely solely on browser bubbles (inconsistent, not always accessible/localizable). `novalidate` disables native submit blocking if you implement custom messages, but keep semantic attributes and server validation. Error summary pattern (common in GOV.UK/design systems): on submit failure, set focus to summary so user hears count and can jump to fields; ensure links move focus to the field and scroll it into view. Also mark error count in `aria-live`/alert carefully to avoid double announcements. Group radios/checkboxes in `<fieldset>` with `<legend>`; group related inputs with `role="group"`/`aria-labelledby` if not using fieldset. Multi-step forms need clear progress/step labels and preserve data across steps.

**Trap and production consequence.** Missing labels, label-for mismatches, and icon-only buttons without accessible names make forms unusable for screen readers and voice control. Errors announced only visually (red border) or only via color fail WCAG; include text/icon and sufficient contrast. Do not disable the submit button silently on invalid input without explaining why; users get stuck. Avoid clearing/re-rendering whole fields on each keystroke (loses input/focus/IME composition). `role="alert"` on the error text of every field causes an alert storm as the user tabs; prefer summary + described-by. Keep validation messages persistent until fixed and ensure they're associated with the correct field (unique IDs). Test keyboard only (Tab/Shift+Tab, Enter, Space, arrow keys for radios/selects), screen readers (NVDA/VoiceOver), zoom, and mobile virtual keyboards/autofill. File inputs and date pickers need native accessible alternatives or thoroughly tested custom widgets. Revalidate server-side; client validation is UX only. For async validation ("username taken"), announce status politely and prevent submission while pending; don't steal focus during typing. Ensure errors aren't only in a toast that disappears.

**Follow-up: how do you handle server-side field errors after submit?** Map the API error response to specific field IDs, display each message next to the field and in the error summary, set `aria-invalid`/`aria-describedby`, preserve user input, and move focus to the summary or first invalid field. Provide a general form-level alert for non-field errors (network/server) with retry guidance. Clear field errors when that field is corrected and resubmitted or explicitly dismissed, according to a predictable rule.

---

## Q16. How do you architect a scalable frontend across multiple teams?

**30-second answer.** Draw **clear ownership boundaries** aligned with product domains and team topologies, and make them enforceable: separate apps/packages/features with explicit public APIs, dependency direction (features don't import each other's internals; shared UI has no domain logic), versioned contracts, and automated boundary linting in CI. Standardize the platform (framework version, build/test/CI, design system, observability, auth/security patterns, accessibility) through a small platform team or enablement group, while letting product teams own their vertical slices end-to-end. Prefer monorepo with affected builds or well-governed polyrepo/packages depending on org constraints; document ADRs and ownership, and measure lead time/change failure/DORA-style flows rather than optimizing only code structure.

```text
apps/
  customer-portal/        # owned by Growth team
  admin-console/          # owned by Ops team
  partner-portal/         # owned by Partnerships
packages/
  ui-kit/                 # design system primitives; depends on nothing domain-specific
  auth-client/            # session/OIDC contract, owned by Platform
  analytics/              # telemetry wrapper, typed events
  api-clients/            # generated from OpenAPI/GraphQL contracts, versioned
  feature-orders/         # exports routes/components/API only via public entrypoint
  feature-billing/
  config/                 # eslint/tsconfig/build presets
  test-utils/             # testing harness/MSW handlers shared
```

Boundary enforcement example (conceptual lint rule):

```json
{
  "rules": {
    "boundaries/entry-point": [
      "error",
      {
        "allow": "always",
        "defaultTypes": ["feature"]
      }
    ],
    "no-restricted-imports": [
      "error",
      {
        "patterns": [
          {
            "group": ["@app/feature-orders/*"],
            "message": "Import feature-orders only from its public entry point."
          }
        ]
      }
    ]
  }
}
```

A feature package exposes an explicit public contract:

```ts
// packages/feature-orders/src/public-api.ts
export { ORDERS_ROUTES } from './routes';
export { OrdersApi } from './api/orders.api';
export type { OrderSummary, OrderStatus } from './api/orders.models';
// Do NOT export internal components/stores unless intended for reuse.
```

**Deep mechanics.** Architectural scalability is socio-technical. If two teams must coordinate on every PR in one folder, ownership is wrong; if a shared library changes break three apps with no contract, release coupling is too tight. Feature slices with independent deploy/rollout paths or at least independent CI ownership reduce cross-team blocking. A shared design system should provide stable, accessible components and tokens with semantic versioning, visual regression tests, and contribution guidelines; app-specific business logic stays out. Shared utilities should be small and generic; a giant "common" package becomes an unowned dumping ground and circular dependency hub.

Monorepos make atomic refactors and dependency version alignment easier, especially with affected graphs and remote caching, but require CI discipline and ownership tooling (`CODEOWNERS`, scattered/affected tests). Polyrepos isolate teams/releases but create version skew, duplicate platform work, and cross-repo coordination; choose based on release cadence, tooling maturity, org boundaries, and security requirements. Contract-first APIs (OpenAPI, GraphQL schema, protobuf/TypeScript generation) keep frontend/backend aligned; version breaking changes and use mock servers/generated clients in CI. Runtime contracts (feature flags, event schemas, error shapes) need owners and deprecation policy too.

Cross-cutting decisions (framework upgrades, auth architecture, observability standards, accessibility baseline, browser support, performance budgets) belong in lightweight RFCs/ADRs with clear owners, not in tribal knowledge. Architecture tests/CI checks: dependency-cruiser/boundaries lint, bundle-size budgets per app/route, Lighthouse/axe smoke tests, type-check across packages, and contract tests. Telemetry per route/team makes ownership measurable. Design for independent resilience: one team's broken deploy should not break all apps; shared runtime services need SLOs.

**Trap and production consequence.** Premature micro-frontends or a shared-component free-for-all add complexity without ownership; shared libraries with no owner rot and block releases. Leaky abstractions where feature A imports feature B's internal store create hidden coupling and 3am cross-team bugs. Duplicated design implementations fragment accessibility/UX. A platform team that becomes a ticket bottleneck is the opposite of enablement; provide paved-road templates, self-service, docs, and embed platform engineers where needed. Monorepo without affected builds/metrics leads to slow CI and teams disabling checks; polyrepo without version policies leads to incompatible packages. Avoid optimizing org chart solely by hiring convenience; use cells/stream-aligned teams with clear domain language and contracts. Watch for "architecture by diagram" that doesn't match actual imports — enforce rules in CI and review architecture with dependency graphs.

**Follow-up: how do you roll out a breaking framework upgrade across many teams/apps?** Treat it as a platform program: version compatibility matrix, migration guides/codemods, upgrade a pilot app, publish a reference PR, provide codemod/CI checks, and schedule remaining teams with support. Keep shared packages compatible via peer ranges or coordinate major versions; avoid long-lived forks. Use automated dependency/update tooling and canaries, track progress on a dashboard, and reserve team capacity for upgrades so security patches don't lag.

---

## Q17. What are the trade-offs of micro-frontends, and how do Module Federation, iframes, and server-side composition compare?

**30-second answer.** Micro-frontends let independent teams own and deploy vertical slices of a UI, but they add integration complexity, duplicated framework/runtime cost, version skew, inconsistent UX, harder testing/debugging, and cross-team failure modes. Adopt them when organizational scale/team autonomy and independent release cadence genuinely require it — not by default. **Module Federation** shares JavaScript modules/runtime components across separately built apps (often with shared framework singletons and contracts); **iframes** give strong isolation and security but complicate sizing/routing/accessibility/focus and shared auth/theme; **server-side/edge composition** (ESI/SSI/fragments/SSR include) composes HTML per request for SEO/first paint but adds server infrastructure/coordinated deploys; **Web Components** can provide framework-agnostic UI contracts, still needing integration conventions. Start with modular monolith/feature packages before distributed frontends.

```ts
// Host (federated) — conceptual rspack/webpack Module Federation config.
new ModuleFederationPlugin({
  name: 'shell',
  remotes: {
    orders: 'orders@https://orders.example.com/remoteEntry.js',
  },
  shared: {
    react: { singleton: true, requiredVersion: '^18.0.0' },
    'react-dom': { singleton: true, requiredVersion: '^18.0.0' },
  },
});
```

```tsx
// Host consumes a remote exposed component, with explicit contract and fallback.
const OrdersApp = React.lazy(() => import('orders/OrdersApp'));

function Route() {
  return (
    <React.Suspense fallback={<p>Loading orders…</p>}>
      <OrdersApp customerId={currentCustomerId} onOpenOrder={navigateToOrder} />
    </React.Suspense>
  );
}
```

```ts
// Versioned contract shared/published by the remote team.
export interface OrdersAppProps {
  customerId: string;
  onOpenOrder: (orderId: string) => void;
  apiBaseUrl?: string;
}
```

**Deep mechanics.** Module Federation lets separately deployed bundles expose modules and consume remotes at runtime; shared dependencies negotiate versions to share a singleton (e.g., React/Angular runtime) or load fallbacks. Modern federation (Module Federation 2.0/rspack/Vite plugins) supports runtime manifests, type generation, and dynamic remotes, but shared singletons must be carefully versioned because two copies of a framework/router/state library break context/hooks/signals/DI. Remote entry loading at runtime adds a network dependency and potential latency/blank states; prefetch, retries, timeouts, and error boundaries/fallback UI are required. CSS isolation is hard in the same DOM: use design tokens/prefixed classes/Shadow DOM/CSS layers carefully; global styles can collide. Build tooling and runtime must agree on module format, public paths, CORS, CSP allowances for remote script origins, SRI/integrity concerns (federation scripts are executable code from another deploy), and SSR compatibility (federated SSR is complex; many use client-side rendering for remotes).

Iframes isolate DOM/CSS/JS and can enforce `sandbox`/CSP per frame, which is valuable for untrusted third-party content or legacy apps. They complicate automatic height (need measurement/postMessage), routing/deep links, focus order across frames, modals/overlays, shared authentication (third-party cookie policies), theming, accessibility (frame title, logical tab order), and bundle duplication. Same-origin iframes can share cookies/localStorage but still have separate JS realms/windows; cross-origin communication uses `postMessage` with strict origin checks. Native Web Components offer style/behavior encapsulation and custom element contracts, but need polyfills/SSR concerns, form participation/accessibility work, and a design-system strategy; they don't solve deployment independence unless combined with separate bundles/import maps/federation.

Server-side composition (per-route SSR with fragments or ESI at CDN/edge) gives fast first paint/SEO and keeps teams' HTML separate, but fragments need coordinated cache keys/headers, shared layout/navigation consistency, hydration boundaries, and debugging across services. Client-side composition (single shell shelling out to independently deployed remotes) gives flexible runtime updates but risks shell coupling/global state conflicts.

**Trap and production consequence.** Distributed UI without strong contracts creates breaking runtime errors that pass each team's own tests; contract tests, TypeScript types/schemas, canary/versioned remote URLs, and backwards-compatible props/events matter. A remote outage should not take down the shell: use error boundaries/timeouts/fallback UI and isolate critical path from remote modules. Duplicate framework copies bloat bundles and break shared context (hooks/di); audit runtime shared modules and bundle budgets. Inconsistent design/a11y/product behavior across teams confuses users; shared design system + UX governance are essential. CSP `script-src` must allow remote origins; remote code is a supply-chain risk (integrity/auth/CORS/allowlist), and remote script compromise affects all host apps. Navigation/URL ownership across remotes causes double routers/broken deep links; define which layer owns routing and use a shared history strategy/event protocol. Iframe accessibility and focus traps are real; don't iframe core app chrome. Complexity/team coordination cost should be measured; if two teams can share a feature package with clear ownership and release together, prefer that.

**Follow-up: how do you choose between micro-frontends and a modular monolith?** Default to a modular monolith/module federation within one app or one deployable with feature packages owned by teams; ship boundaries in code and CI first. Move to independently deployed micro-frontends only when there's a concrete driver: genuinely independent release cadence/risk domains, different frameworks/legacy integration needs that can't be migrated, or org autonomy blocked by shared releases. Even then, isolate non-critical areas and keep a consistent shell/design/auth/telemetry architecture.

---

## Q18. What should a frontend testing strategy include, and how do you keep tests fast and non-flaky?

**30-second answer.** Use a **test pyramid/trophy**: fast unit tests for pure logic/validators/parsers, component/integration tests for real UI behavior with mocked HTTP/network boundaries (e.g., MSW/fetch mocks), a small set of **real-browser E2E** tests for critical user journeys (auth, checkout, upload, keyboard dialogs, deep links), plus targeted visual regression and automated accessibility checks. Test user-visible behavior/contracts rather than implementation details. Keep tests deterministic: control time/timezones/randomness, use stable data/seed fixtures, mock at the network boundary with schema-validated handlers, isolate state per test, avoid arbitrary sleeps, and enforce flake quarantine/retries-with-reporting. Measure coverage meaningfully (critical paths/change risk), not a single global percentage.

```ts
// MSW handler shared by integration/E2E-ish component tests and local dev.
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';
import { z } from 'zod';

const orderSchema = z.object({ id: z.string(), total: z.number() });

const server = setupServer(
  http.get('/api/orders/:id', ({ params }) => {
    const order = orderSchema.parse({ id: params.id, total: 120 });
    return HttpResponse.json(order);
  }),
  http.post('/api/orders', async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json({ id: 'new-1', ...body }, { status: 201 });
  }),
);

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

test('shows an order not found state', async () => {
  server.use(
    http.get('/api/orders/:id', () =>
      HttpResponse.json({ code: 'NOT_FOUND' }, { status: 404 }),
    ),
  );
  render(<OrderPage id="missing" />);
  expect(await screen.findByRole('alert')).toHaveTextContent(/not found/i);
});
```

```ts
// Playwright real-browser journey: user-visible, role/label based, web-first assertions.
import { test, expect } from '@playwright/test';

test('customer can place an order', async ({ page }) => {
  await page.goto('/products/linen-jacket');
  await page.getByRole('button', { name: 'Add to cart' }).click();
  await page.getByRole('link', { name: 'Cart' }).click();
  await page.getByRole('button', { name: 'Checkout' }).click();
  await page.getByLabel('Email address').fill('buyer@example.com');
  await page.getByRole('button', { name: 'Place order' }).click();
  await expect(page.getByRole('heading', { name: 'Order confirmed' })).toBeVisible();
});
```

**Deep mechanics.** Unit tests (pure functions, reducers, validators, adapters, formatting) are fast and pinpoint failures; integration/component tests mount several components with a fake network/DI layer to verify user interactions, forms, routing, and error/loading states. MSW intercepts at the network layer (fetch/XHR) so application code, interceptors, serialization, and error paths are exercised without a real backend; validate fixture shapes with schemas to keep mocks honest. Contract tests/schema-generated clients reduce drift between frontend mocks and real APIs. E2E tests run in real browsers (Chromium/Firefox/WebKit) against a deployed/preview or seeded ephemeral environment: verify cross-page flows, auth, cookies/CORS, routing fallback, file upload, focus keyboard behavior, layout/responsive, and real browser APIs that jsdom/TestBed cannot. A smoke subset runs on every PR; full E2E suite runs on main/nightly or pre-release.

Visual regression captures screenshots/components/pages across viewports/themes and compares baselines; it catches CSS/layout regressions but can be noisy with fonts/antialiasing/dynamic data — disable animations, mock data/time, mask dynamic regions, and review diffs. Accessibility tests combine automated axe scans (catch missing labels/roles/contrast partially) with manual keyboard/screen-reader/zoom checks on critical flows; automate what's reliable, don't treat passing axe as proof. Performance tests (Lighthouse CI/bundle size budgets) catch regressions in load size/vitals. Test data management: seeded deterministic fixtures, unique emails/IDs per worker/test in shared environments, clean up via API or transaction; avoid tests depending on other tests' state or execution order.

Flake control: root causes include arbitrary `sleep`/timeouts, animations/transitions, unawaited network, missing accessible query waits, shared mutable test data, port/parallelism conflicts, real external services, timezone/locale-dependent dates, and race/retry bugs. Use web-first/auto-waiting assertions and explicit spy signaling at network boundaries instead of fixed sleeps; mock third-party services or use sandbox accounts; control clock/timezone/locale; isolate browsers/contexts per test; make tests parallel-safe. Retries can mask flakiness — track retry counts and treat flaky tests as defects to fix or quarantine quickly. CI should fail on unhandled errors/console errors/hydration mismatches when relevant.

**Trap and production consequence.** Over-mocking (shallow component tests with mocked children/HTTP) gives high coverage but misses integration failures; E2E for everything makes CI slow and brittle. Snapshot-heavy tests break on intentional changes and nobody reviews diffs. Assertions on implementation details (private state, CSS classes, internal DOM) make refactors painful; prefer roles/labels/visible text and public behavior. Tests that pass locally but fail in CI due to timezone/parallelism/data are a tax on trust; fix at root rather than adding waits. Missing error/loading/empty/auth/permission/accessibility paths means production bugs escape; include negative tests and boundary conditions. Don't test third-party library internals; test your integration/contract. Security/privacy in tests: never use real production credentials/PII in fixtures or recordings; use synthetic data and secret managers in CI. Keep test runtime budgeted; shard E2E, run affected tests on monorepos, and keep local feedback under a few minutes.

**Follow-up: how would you test an upload with progress and cancellation in Playwright?** Intercept the route and stream a controlled body/delay (or use a mock server endpoint that sends chunks), assert progress UI updates, click Cancel, verify the request is aborted (server sees disconnect/abort) and error UI is not shown, then test a 413/422 response and retry. For unit/integration tests, use HttpTestingController/fetch mock events and fake timers only where appropriate, avoiding real multi-second delays.

---

## Q19. How do Web Components work, including custom elements, Shadow DOM, slots, and form/accessibility/SSR concerns?

**30-second answer.** Web Components are platform primitives: **Custom Elements** define a tag with lifecycle callbacks (`connectedCallback`, `disconnectedCallback`, `attributeChangedCallback`, `adoptedCallback`) via `customElements.define()`; **Shadow DOM** gives scoped CSS and a separate DOM tree attached with `attachShadow({ mode: 'open' | 'closed' })`; **`<slot>`** projects light DOM children into shadow layout; **`<template>`** holds inert reusable markup. They enable framework-agnostic reusable widgets, but you must implement forms (`ElementInternals`/`formAssociated`), accessibility semantics (`role`, labels, keyboard, ARIA), property/attribute reflection, styling hooks (`::part`, CSS custom properties), and SSR/declarative shadow DOM/hydration carefully. Design them as a contract with properties/events/slots, not just custom tags.

```ts
class CopyButton extends HTMLElement {
  static observedAttributes = ['value', 'disabled'];
  private readonly shadow = this.attachShadow({ mode: 'open' });
  private readonly button = document.createElement('button');

  constructor() {
    super();
    this.button.type = 'button';
    this.button.textContent = 'Copy';
    this.button.addEventListener('click', async () => {
      await navigator.clipboard.writeText(this.value);
      this.dispatchEvent(
        new CustomEvent('copied', { detail: { value: this.value }, bubbles: true, composed: true }),
      );
    });
    this.shadow.append(this.button);
  }

  get value() {
    return this.getAttribute('value') ?? '';
  }
  set value(next: string) {
    this.setAttribute('value', next);
  }
  get disabled() {
    return this.hasAttribute('disabled');
  }
  set disabled(next: boolean) {
    this.toggleAttribute('disabled', next);
  }

  attributeChangedCallback() {
    this.button.disabled = this.disabled;
  }
}

customElements.define('copy-button', CopyButton);
```

```html
<!-- Consumers use the tag; style explicitly via parts/custom properties. -->
<copy-button id="copy" value="deploy-42"></copy-button>
<script>
  document.querySelector('#copy').addEventListener('copied', (event) => {
    console.log('copied', event.detail.value);
  });
</script>
```

A form-associated custom element sketch:

```ts
class RatingField extends HTMLElement {
  static formAssociated = true;
  static observedAttributes = ['value'];
  private readonly internals = this.attachInternals();
  private rating = 0;

  get value() {
    return String(this.rating);
  }
  set value(next: string) {
    this.rating = Number(next) || 0;
    this.internals.setFormValue(String(this.rating));
  }
  formResetCallback() {
    this.value = '0';
  }
  formDisabledCallback(disabled: boolean) {
    this.toggleAttribute('disabled', disabled);
  }
}
```

**Deep mechanics.** Custom element tag names must contain a hyphen (`my-widget`) to avoid clashing with future HTML elements; names are global per document/window — use a namespace prefix. Define elements once and guard against duplicate definitions (`customElements.get`); upgrades happen when elements are defined after parsing, so constructors should avoid reading child light DOM (not yet available/in constructor constraints) and do DOM setup in `connectedCallback` or constructor-created shadow DOM. The constructor must not inspect attributes/children or add light DOM children (spec restrictions); use `attributeChangedCallback` for attributes and `connectedCallback` for DOM wiring. Properties vs attributes: attributes are strings and observed via `observedAttributes`; rich values (objects/functions) belong in JS properties. Reflecting properties to attributes keeps CSS/HTML declarative usable; events should use `CustomEvent` with `bubbles: true` and `composed: true` when they must cross shadow boundaries.

Shadow DOM: styles inside are scoped by default; outer document styles don't apply except inherited properties and CSS custom properties; slotted content is styled by its original tree (light DOM), and `::slotted()` only matches top-level slotted elements. `:host`, `:host(.active)`, `:host-context()` style the host. Styling API: CSS custom properties and `::part()` exposed via `part` attributes; avoid relying on internal DOM structure. Events retarget at shadow boundaries; `composed` controls crossing. `mode: 'closed'` hides `shadowRoot` from JS (not a security boundary). Focus order follows DOM/flat tree; `delegatesFocus: true` helps focus host to first focusable element but test carefully. Accessibility: custom elements have no implicit role — add appropriate role/semantics, labels, keyboard handling, focus styles, and make sure labels/descriptions/ARIA states work in shadow DOM (use `ElementInternals.ariaLabel`/`role` or internal native controls with proper labels). Prefer composing native button/input inside shadow DOM over inventing div-buttons.

Forms: `static formAssociated = true` + `attachInternals()` participates in `<form>` with `setFormValue`, `setValidity`, `willValidate`, `checkValidity`, `reportValidity`, `formResetCallback`, `formDisabledCallback`, and form data submission (support varies with browser version; test). Without this, custom elements are invisible to form submission/validation. Slots: named/default slots, slotchange event, assignedNodes/assignedElements; fallback content inside slot shows when nothing assigned. SSR: declarative shadow DOM (`<template shadowrootmode="open">`) can be emitted by server frameworks and hydrated; check version support and full SSR/hydration story for custom elements (some frameworks need client-only or hydration config). Constructors run on server? No, web components must progress to connected/DOM to upgrade; SSR output relies on HTML/shadow template.

**Trap and production consequence.** Defining custom elements during SSR or module evaluation can throw `customElements is not defined` in Node; guard registration to client or use SSR-safe wrappers. Duplicate `customElements.define` throws; guard/version names. Shadow DOM can break global design systems/theme selectors and form/autofill styling; use tokens/parts deliberately. Labels with `for` don't cross shadow boundaries; use internal label/`ElementInternals` or `aria-label` correctly. Closed shadow DOM is not real security. Capturing/retargeted events confuse code expecting target to be the internal button; document your API. Lifecycle cleanup in `disconnectedCallback` (observers, listeners, timers) is essential; reconnecting elements should reinitialize safely. Avoid heavy work in constructor/upgrade for many elements; lazy initialize on connect/intersection. Custom elements don't solve app architecture or state by themselves; don't rewrite mature framework features (forms/DI/router) into ad-hoc elements unless you need cross-framework/cross-product reuse. Test accessibility with real assistive tech and keyboard; custom form controls often miss labels/errors/focus in shadow DOM.

**Follow-up: when would you choose a Web Component over a framework component?** Choose Web Components for framework-agnostic shared widgets/design-system elements consumed across multiple frameworks or plain HTML, or when native encapsulation and long-lived public embeds matter. Choose framework components for app internals where DI, routing, SSR integration, forms, and ecosystem tooling matter. It's reasonable to wrap a framework component as a custom element for external distribution while using native components internally.

---

## Q20. How do modern frontend bundlers/build pipelines handle tree shaking, code splitting, caching, source maps, and budgets?

**30-second answer.** Bundlers (Vite/Rolldown/Rollup, webpack/rspack, esbuild, Parcel, Turbopack) build a module graph, transform/compile code, and produce optimized assets. **Tree shaking** removes unused ES module exports when code is statically analyzable, side-effect free (`sideEffects: false`/accurate), and not hidden behind CommonJS/dynamic property access; avoid barrel files that pull in everything. **Code splitting** breaks chunks at dynamic `import()` boundaries/route-level lazy loading and splits vendor/shared code, balancing parallel requests/caching vs request overhead. **Caching** uses content hashes in filenames + long-lived immutable headers for assets and short/no-cache for HTML; ensure deterministic module IDs and stable chunking. **Source maps** map minified code back to sources for debugging/error monitoring, hidden or restricted depending on exposure. **Budgets** enforce bundle-size/performance limits in CI so regressions fail early.

```ts
// Route-level dynamic import (code splitting boundary).
const loadCheckout = () => import('./features/checkout/checkout.page');

// Lazy feature with named export.
const { HeavyChart } = await import('./features/charts/heavy-chart');

// Preload/prefetch a chunk when user intent suggests it (hover/focus), not on every page load.
button.addEventListener('pointerenter', () => {
  void import('./features/checkout/checkout.page');
}, { once: true });
```

```json
// package.json: truthfully mark side-effect-free packages/modules for tree shaking.
{
  "name": "@app/ui",
  "sideEffects": ["*.css"]
}
```

```js
// vite.config.ts
import { defineConfig } from 'vite';

export default defineConfig({
  build: {
    sourcemap: 'hidden', // Upload to error monitoring; do not serve publicly.
    cssCodeSplit: true,
    rollupOptions: {
      output: {
        manualChunks(id) {
          if (id.includes('node_modules')) {
            if (id.includes('chart')) return 'vendor-chart';
            return 'vendor';
          }
          return undefined;
        },
      },
    },
  },
});
```

```js
// size-limit or bundlesize-style CI budget (example config shape).
export default [
  {
    name: 'entry',
    path: 'dist/assets/index-*.js',
    limit: '120 kB',
  },
  {
    name: 'checkout route',
    path: 'dist/assets/checkout-*.js',
    limit: '60 kB',
  },
];
```

**Deep mechanics.** ES modules are statically analyzable, unlike CommonJS `require` with dynamic expressions; tools can drop unused exports when imports are static and modules don't have side effects. "Barrel" files (`index.ts` re-exporting everything) can defeat tree shaking if they import modules with side effects or are treated as a single side-effectful file; import from specific paths or ensure packages declare `sideEffects`. Native ESM output + minification/mangling (Terser/esbuild/SWC) reduces size; modern targets avoid unnecessary transpilation/polyfills; legacy browser support should be a deliberate build (differential serving) rather than bloating the main bundle. CSS is also a bundle: extract/minify/split critical vs lazy CSS, purge unused utilities carefully (safelist dynamic classes), avoid global CSS bloat.

Code splitting: dynamic `import()` returns a Promise and creates a separate chunk. Route lazy loading (Angular `loadComponent`/`loadChildren`, React `lazy` + Suspense, Vue async components) is the common high-impact split. Shared dependencies can be split into vendor chunks or left shared across lazy chunks based on caching trade-offs: fewer larger chunks = fewer requests/cache entries; too many tiny chunks = request overhead. Use content-hash/chunk-hash filenames; long cache for `/assets/*` immutable, `Cache-Control: no-cache` (or short max-age) for HTML/entry manifest so new deployments are discovered. Avoid leaking module graph/chunk names if sensitive; hashed names are fine. Preload critical chunks and prefetch/preload on intent (hover/interaction) to reduce latency; don't preload everything. Service workers/precaching interact with chunk versions: update manifests and clean old caches. Module Federation/runtime composition adds remote chunks with their own caching/versions.

Source maps: production minified stacks are unusable without maps; upload them to error monitoring (Sentry/etc.) with release tags, keep them private (`sourceMappingURL` omitted or access-controlled) to avoid source disclosure. Verify maps aren't accidentally served publicly if code contains secrets/internal comments. `eval`-based devtool modes behave differently; ensure stack traces/source maps work for the deployed output. Build determinism/reproducibility aids comparison and caching; avoid embedding build timestamps/random values into bundles. Environment config (API URLs, feature flags) should be injected deliberately, not leaking secrets (frontend env is public). Compression (Brotli/gzip) and CDN pre-compressed assets; HTTP/2/3 multiplexing affects chunk strategy. React/Vue/Angular compiler flags/vendor minification; verify framework production builds (dev mode builds are much larger/slower).

**Trap and production consequence.** Importing a huge utility library (`import _ from 'lodash'`, icon packs, date libs with locales) pulls in all of it if not tree-shakable or not imported per symbol; use modular imports/alternative libs. A single barrel import in a component can sabotage route splitting by pulling feature code into the main/initial chunk. Mixing CommonJS and ESM or dynamic `require` prevents tree shaking and breaks ESM-only optimization. `manualChunks` misconfiguration can create circular chunk dependencies or merge unrelated large libs; inspect the bundle analyzer, not guesses. Content hashes are only useful if HTML points to the new hashed assets and caches are configured right; stale service worker/CDN/browser cache against new HTML causes chunk 404s after deploys — handle lazy chunk load failures with a reload prompt. Source maps either missing (un-debuggable production errors) or public (source leakage); choose deliberately. Budgets that are never enforced or exclude lazy chunks/large media/images don't protect users; track per-route/initial JS, CSS, fonts, images and Core Web Vitals field data. Polyfills/legacy bundles can dominate size; measure browser support needs and drop unused polyfills. Don't optimize bundle size at the cost of functionality/a11y; inspect with `rollup-plugin-visualizer`/webpack-bundle-analyzer/source-map-explorer and verify real load performance (compression, caching, network).

**Follow-up: how would you reduce a 1.5 MB initial JavaScript bundle?** Analyze the bundle to see biggest contributors (moment/lodash/icon packs/duplicate framework copies/dev builds/polyfills). Lazy-load routes/features below the fold and heavy widgets/charts/editors via dynamic import; replace heavy libs with lighter/modular imports; remove unused dependencies and duplicate versions; enable tree shaking/proper ESM builds and split vendor chunks sensibly; set modern build target/avoid unnecessary polyfills; defer non-critical third-party scripts; then enforce budgets and measure LCP/INP field improvements. Don't blindly code-split everything — measure network waterfall and caching behavior.

---

## Continue the track

- Previous: [10 · Angular Interview Question Bank](./10-Angular-Question-Bank.md)
- Back to the [Frontend Interview Masterclass index](./README.md)
- Appendix: [Quick Reference](./QUICK-REFERENCE.md)

