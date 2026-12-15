# 02 · Async JavaScript and Coding: Interview Deep Dive

> **Level:** Intermediate → Advanced  
> **Interview Frequency:** ★★★★★  
> **Prerequisites:** [JavaScript core and runtime](./01-JavaScript-Core-and-Runtime.md)  
> **Last Updated:** 2026

Async interviews test whether you can build an ordering model, not whether you memorized that “promises are asynchronous.” This chapter traces the browser scheduler, promise reactions, cancellation, and practical utilities. Browser ordering is emphasized; Node.js has additional queues and phases that must not be imported blindly into browser answers.

## Interview map

- [Q1–Q2: event loop and promise mechanics](#q1-how-does-the-browser-event-loop-order-work)
- [Q3–Q4: async functions and promise combinators](#q3-what-does-asyncawait-actually-change)
- [Q5–Q6: timers and cancellation](#q5-how-do-timers-fit-into-the-event-loop)
- [Q7–Q8: retry, concurrency, and coding utilities](#q7-how-do-you-design-retry-and-concurrency-limits)

---

## Q1. How does the browser event loop order work?

**30-second answer.** JavaScript runs a task to completion on the main thread. After the task, the browser drains the microtask queue until empty, then may render before selecting the next task. Promise reactions and `queueMicrotask` use microtasks; timer callbacks, user input, and many I/O callbacks arrive as tasks. Exact scheduling depends on the browser and API, so do not reduce every async operation to two universal queues.

```mermaid
flowchart TD
    A["Run one task to completion"] --> B["Drain all microtasks"]
    B --> C{"Rendering opportunity?"}
    C -->|"Yes"| D["Style, layout, paint, composite"]
    C -->|"No"| E["Select next task"]
    D --> E
    B -->|"Microtask adds microtask"| B
    E --> A
```

```javascript
console.log('A: synchronous');

setTimeout(() => console.log('E: timer task'), 0);
queueMicrotask(() => console.log('C: queued microtask'));
Promise.resolve().then(() => console.log('D: promise reaction'));
console.log('B: synchronous');

// Browser ordering:
// A: synchronous
// B: synchronous
// C: queued microtask
// D: promise reaction
// E: timer task
```

**Deep mechanics.** `Promise.resolve().then(...)` schedules the reaction; it does not execute the callback inline. A zero-millisecond timer means “eligible after at least the delay,” not “run now” and not “run immediately after this call stack.” Microtasks queued while draining microtasks run in the same drain. A recursively queued microtask can therefore starve rendering and input just as an infinite synchronous loop can.

The event loop also coordinates worker threads. A worker has its own event loop and JavaScript runtime; it does not make two pieces of JavaScript execute simultaneously on the same main thread. Web APIs can perform work outside your JavaScript call stack, but callbacks still need scheduling.

**Trap and production consequence.** Long tasks hurt responsiveness because input, promise reactions, and rendering all wait for the main thread. Breaking work into smaller tasks can yield to the browser; moving pure CPU work to a worker can remove it from the main thread. `await Promise.resolve()` only yields to microtasks and is not a general “let the browser paint” tool.

**Follow-up: where do `requestAnimationFrame` and `requestIdleCallback` fit?** `requestAnimationFrame` runs before the next rendering opportunity and is appropriate for visual updates. Idle callbacks run when the browser has idle time, may be delayed, and are not a guarantee for critical work. Neither is simply a microtask.

---

## Q2. How do Promise states, chaining, and `then` really work?

**30-second answer.** A promise settles once, either fulfilled or rejected, and stores a result plus reactions. `then` returns a **new** promise. Its callback can return a value, return a thenable that is assimilated, or throw; these respectively fulfill, adopt, or reject the next promise. Registering `then` does not start the underlying operation again.

```text
pending --fulfill(value)--> fulfilled (final)
   |
   +-----reject(reason)---> rejected  (final)

then callback returns x         -> next promise fulfills with x
then callback returns promise p -> next promise adopts p
then callback throws error      -> next promise rejects
no rejection handler            -> rejection propagates to next promise
```

```javascript
const base = Promise.resolve(2);
const next = base
  .then(value => value * 3)
  .then(value => Promise.resolve(value + 1));

console.log(base === next); // false
console.log(await next);    // 7

const recovered = Promise.reject(new Error('offline'))
  .catch(error => `fallback: ${error.message}`);
console.log(await recovered); // "fallback: offline"
```

**Deep mechanics.** A promise represents a future result; it is not the asynchronous operation itself. `fetch` starts an operation and returns a promise. Attaching two handlers observes the same settlement. Promise executors run synchronously during construction, while reactions run asynchronously as microtasks.

```javascript
const p = new Promise(resolve => {
  console.log('executor'); // First: executor runs synchronously.
  resolve('done');
});
p.then(value => console.log(value)); // Later: "done"
console.log('after construction');    // Second
```

**Trap and production consequence.** `catch` handles upstream rejection and errors thrown by earlier success handlers. A `catch` that returns normally recovers the chain, which may hide a failure from later code. Log or transform errors deliberately and rethrow when the operation remains unsuccessful. Also, `fetch` rejects for network failures, not ordinary HTTP 404/500 responses; check `response.ok`.

**Follow-up: does `finally` transform the result?** Normally no. It runs for either settlement and preserves the original result or rejection unless the callback throws or returns a promise that rejects. Its returned promise is awaited before the chain continues, which is useful for async cleanup.

---

## Q3. What does `async/await` actually change?

**30-second answer.** An `async` function always returns a promise. It runs synchronously until its first `await`; `await` unwraps a value or thenable and suspends the function, resuming it asynchronously. It improves sequential error handling with `try/catch/finally`, but it does not automatically create parallelism or cancellation.

```javascript
console.log('1: before');

async function loadNumber() {
  console.log('2: function starts');
  const value = await Promise.resolve(10);
  console.log('3: resumed', value);
  return value + 5;
}

loadNumber().then(result => console.log('5: result', result));
console.log('4: after call');

// 1: before
// 2: function starts
// 4: after call
// 3: resumed 10
// 5: result 15
```

**Deep mechanics.** Returning a value fulfills the async function's promise; throwing rejects it. `await` uses promise resolution semantics even for non-promise values, so it also provides an asynchronous boundary. Code before the first `await` still contributes to the current long task.

```javascript
async function getUser(id, signal) {
  const response = await fetch(`/api/users/${id}`, { signal });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json(); // Promise adoption: caller receives parsed data.
}

async function showUser(id, signal) {
  try {
    const user = await getUser(id, signal);
    return user.name;
  } catch (error) {
    if (error.name === 'AbortError') throw error; // Preserve cancellation.
    throw new Error('Could not load user', { cause: error });
  }
}
```

**Sequential versus concurrent.** `await getA(); await getB();` waits unnecessarily if the operations are independent. Start both and use `await Promise.all([getA(), getB()])`. Keep sequential awaits when B needs A's result or ordering is a business requirement.

**Trap and production consequence.** Inside `try/catch`, use `return await somePromise()` if the local `catch` must handle its rejection. Plain `return somePromise()` returns from the function before that promise settles, so the surrounding `catch` no longer owns the failure. Cancellation must be passed into the underlying API; leaving an `await` does not itself abort the operation.

**Follow-up: does `async` move work off the main thread?** No. Parsing, mapping a huge response, and other JavaScript still run on the calling thread. Use workers for appropriate CPU-heavy work and chunking for cooperative processing.

---

## Q4. How do you choose among `all`, `allSettled`, `any`, and `race`?

**30-second answer.** `Promise.all` succeeds with ordered results when every promise fulfills and rejects on the first rejection. `allSettled` waits for every outcome. `any` fulfills on the first success and rejects only if all reject. `race` adopts the first settlement of either kind. None of these combinators cancels the underlying operations.

| Need | Combinator | Important edge case |
|---|---|---|
| All required results | `Promise.all` | One rejection short-circuits the result, not the work |
| Every outcome, partial success | `Promise.allSettled` | Caller must inspect `status` |
| First successful source | `Promise.any` | All failures produce `AggregateError` |
| First settlement or timeout signal | `Promise.race` | A lost operation continues unless separately aborted |

```javascript
const outcomes = await Promise.allSettled([
  Promise.resolve('profile'),
  Promise.reject(new Error('notifications failed')),
]);

console.log(outcomes);
// [
//   { status: "fulfilled", value: "profile" },
//   { status: "rejected", reason: Error("notifications failed") }
// ]
```

```mermaid
flowchart TD
    A["Several operations already started"] --> B{"Required result?"}
    B -->|"Every success required"| C["Promise.all"]
    B -->|"Report every outcome"| D["Promise.allSettled"]
    B -->|"One success is enough"| E["Promise.any"]
    B -->|"First settlement wins"| F["Promise.race"]
    C --> G["Independently abort losers if required"]
    E --> G
    F --> G
```

**Trap and production consequence.** `all` preserves input order in its result array; completion order does not rearrange it. For large lists, `all` also starts unlimited work if you first map every item to an operation. Use a concurrency limiter for rate-limited APIs and decide whether one failure should abort siblings. `race([operation, timeout])` only changes which promise settles first—it does not stop the operation.

**Follow-up: why use `any` rather than `race` for mirrored requests?** A fast server can reject while a slower server succeeds. `any` ignores rejections until a success arrives; `race` would reject immediately on that first failure. Abort losing requests when the API supports it and handle expected abort errors separately from real failures.

---

## Q5. How do timers fit into the event loop?

**30-second answer.** `setTimeout` schedules a task after a minimum delay; it is not an execution-time guarantee. The callback waits until its delay has elapsed, the current task and microtasks finish, and earlier eligible work is handled. `setInterval` schedules by cadence, whereas recursive `setTimeout` can schedule the next run only after the previous operation finishes.

```javascript
console.log('start');
const startedAt = performance.now();

setTimeout(() => {
  console.log('timer after at least 50 ms');
}, 50);

const end = startedAt + 80;
while (performance.now() < end) {
  // Deliberate blocking demonstration: never do this in application code.
}
console.log('end of long task');
// start -> end of long task -> timer callback (80 ms or later, not 50 ms)
```

**Deep mechanics.** Timer APIs can clamp delays, especially for nested timers and background tabs, and browsers may throttle timers to save power. Never use timers as an exact clock. Measure elapsed time with a monotonic clock such as `performance.now()` for durations, and use timestamps for scheduling decisions where appropriate.

```javascript
function abortableDelay(ms, signal) {
  return new Promise((resolve, reject) => {
    if (signal.aborted) { reject(signal.reason); return; }
    const id = setTimeout(() => {
      signal.removeEventListener('abort', onAbort);
      resolve();
    }, ms);
    function onAbort() { clearTimeout(id); reject(signal.reason); }
    signal.addEventListener('abort', onAbort, { once: true });
  });
}

async function pollEveryFiveSeconds(signal) {
  while (!signal.aborted) {
    await refreshStatus(signal); // Includes its own error policy.
    await abortableDelay(5000, signal);
  }
}
```

This recursive pattern avoids starting the next wait until the previous refresh completes. A fixed interval can keep producing callbacks while slow network operations accumulate. JavaScript callbacks do not overlap on one thread, but the asynchronous requests they start can remain in flight together.

**Concurrency versus parallelism.** Concurrency is making progress on multiple operations over time; parallelism is executing work simultaneously. A single event loop can manage many concurrent network requests. CPU-heavy JavaScript needs another thread, such as a worker, for parallel execution.

**Follow-up: why does Node code sometimes print differently?** Node has event-loop phases plus `process.nextTick` and its own microtask checkpoints. Browser answers should not rely on Node's `nextTick` rules. Always establish the runtime before predicting complex mixed timer/promise output.

---

## Q6. How does cancellation work with `AbortController`?

**30-second answer.** An `AbortController` owns a signal; aborting notifies operations observing that signal. `fetch` can reject and stop further response work, but cancellation is cooperative. It does not roll back a server-side write, and ignoring a stale response is different from aborting the underlying operation.

```javascript
async function fetchJsonWithTimeout(url, timeoutMs) {
  const controller = new AbortController();
  const timer = setTimeout(() => {
    controller.abort(new DOMException('Request timed out', 'TimeoutError'));
  }, timeoutMs);

  try {
    const response = await fetch(url, { signal: controller.signal });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return await response.json();
  } finally {
    clearTimeout(timer); // Success and failure both release the timer.
  }
}
```

```text
User types "ang"  -> request A + controller A
User types "angu" -> abort A, start request B + controller B
A rejects AbortError -> expected cancellation; do not show an error banner
B resolves          -> render B because it is the latest request
```

**Deep mechanics.** Pass one signal through the entire call chain so component destruction, route changes, timeouts, and superseding requests can share a cancellation policy. Modern platforms also provide helpers such as `AbortSignal.timeout` and signal-composition APIs; verify browser support or use small relay listeners with cleanup.

For APIs without cancellation, assign a monotonically increasing request ID and commit a result only when its ID is still current. This prevents stale rendering but does not save network or server work. Prefer cancellation **plus** a latest-request guard when correctness and resource usage both matter.

**Trap and production consequence.** Aborting a `POST` after the server received it does not prove the write failed. Use idempotency keys and query the authoritative state before retrying uncertain mutations. Also distinguish abort errors from actual network failures so cancelled requests do not pollute monitoring or user-facing error states.

**Follow-up: can you abort a normal promise?** Not unless its producer implements cancellation. You can stop awaiting or ignore its result, but the work continues. Wrap only with a deliberate adapter; `Promise.race` alone does not add cancellation.

---

## Q7. How do you design retry and concurrency limits?

**30-second answer.** Retry only transient failures, use exponential backoff with jitter, cap attempts, respect cancellation and `Retry-After`, and require idempotency or an idempotency key for mutations. A concurrency limiter bounds how many operations are in flight while preserving input-order results; it does not implicitly cancel siblings after a failure.

```javascript
async function retry(operation, options = {}) {
  const { retries = 3, baseDelayMs = 200, signal, shouldRetry } = options;

  for (let attempt = 0; ; attempt += 1) {
    try {
      return await operation(attempt);
    } catch (error) {
      const canRetry = attempt < retries && !signal?.aborted &&
        (!shouldRetry || shouldRetry(error));
      if (!canRetry) throw error;

      const exponential = baseDelayMs * 2 ** attempt;
      const jitter = Math.random() * exponential * 0.25;
      await abortableDelay(exponential + jitter, signal);
    }
  }
}
```

With `retries = 3`, there can be four total attempts. Retry HTTP 408, 429, and suitable 5xx/network failures only when the API contract permits; do not retry validation errors or most authentication failures. Honor a server's `Retry-After` instead of overriding it with local backoff. Full jitter or equal jitter reduces synchronized retry storms better than every client choosing the same delay.

A compact ordered limiter:

```javascript
async function mapWithConcurrency(items, limit, worker) {
  if (!Number.isInteger(limit) || limit < 1) throw new RangeError('limit must be positive');
  const results = new Array(items.length);
  let nextIndex = 0;

  async function consume() {
    while (true) {
      const index = nextIndex++; // Synchronous claim: no await between read and increment.
      if (index >= items.length) return;
      results[index] = await worker(items[index], index);
    }
  }

  const count = Math.min(limit, items.length);
  await Promise.all(Array.from({ length: count }, () => consume()));
  return results;
}

const values = await mapWithConcurrency([1, 2, 3, 4], 2, async value => value * 2);
console.log(values); // [2, 4, 6, 8]
```

**Failure semantics.** If one `consume` rejects, `Promise.all` rejects, but other workers continue their current loop and may claim more items. A production implementation should decide whether to stop claims, abort in-flight work, collect every result with `allSettled`, or use a queue with explicit failure policy. State this in the interview rather than hiding it.

**Follow-up: why not simply use a semaphore around `items.map`?** A semaphore can bound active operations, but `items.map` still allocates every promise and task wrapper up front. Worker-pull iteration avoids that extra setup and makes stop-on-failure behavior easier to define.

---

## Q8. Can you implement a Promise combinator and explain debounce versus throttle?

**30-second answer.** A `Promise.all` polyfill must accept any iterable, assimilate values and thenables, preserve input order, resolve an empty iterable immediately, reject on the first rejection, and handle iterator errors. Debounce postpones work until input stops; throttle limits execution to at most once per time window.

```javascript
function promiseAll(iterable) {
  return new Promise((resolve, reject) => {
    const results = [];
    let index = 0;
    let pending = 0;

    try {
      for (const item of iterable) {
        const current = index++;
        pending += 1;
        Promise.resolve(item).then(value => {
          results[current] = value;
          pending -= 1;
          if (pending === 0) resolve(results);
        }, reject);
      }
      if (index === 0) resolve([]); // Empty iterable resolves asynchronously through Promise semantics.
    } catch (error) {
      reject(error); // Includes a throwing iterator.
    }
  });
}

console.log(await promiseAll([1, Promise.resolve(2), 3])); // [1, 2, 3]
console.log(await promiseAll([])); // []
```

**Debounce and throttle implementations.**

```javascript
function debounce(callback, wait) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => callback.apply(this, args), wait);
  };
}

function throttle(callback, wait) {
  let lastRun = 0;
  let trailingTimer = null;
  let lastArgs = null;
  let lastThis = null;

  return function (...args) {
    const now = Date.now();
    const remaining = wait - (now - lastRun);
    if (remaining <= 0) {
      clearTimeout(trailingTimer);
      trailingTimer = null;
      lastRun = now;
      callback.apply(this, args);
    } else if (!trailingTimer) {
      lastArgs = args;
      lastThis = this;
      trailingTimer = setTimeout(() => {
        const argsToRun = lastArgs;
        const contextToRun = lastThis;
        lastRun = Date.now();
        trailingTimer = null;
        lastArgs = null;
        lastThis = null;
        callback.apply(contextToRun, argsToRun);
      }, remaining);
    } else {
      lastArgs = args;
      lastThis = this;
    }
  };
}

const onSearch = debounce(query => console.log('search', query), 300);
onSearch('a'); onSearch('an'); onSearch('ang');
// One call after 300 ms of silence: "search ang"

const onScroll = throttle(y => console.log('scroll', y), 100);
onScroll(10); onScroll(40); onScroll(90);
// Fires immediately for 10, then trails with 90 after the 100 ms window.
```

```text
Input:    a  an  ang                         a  an  ang
Time:     |--|--|---- quiet ---------------->|--|--|---->
Debounce:                 one trailing call ^
Throttle:  first call (leading policy)       next allowed window
```

**Production edge cases.** Decide leading/trailing behavior, cancellation, `flush`, and whether the last arguments must be preserved. A search field often uses debounce plus request cancellation; scroll analytics often use throttle. Neither replaces accessibility, cleanup, or server-side rate limiting. The sample debounce intentionally omits `cancel` and `flush` so you can explain what a production utility would add.

**Follow-up: why is `Promise.resolve(item)` necessary?** It accepts plain values and assimilates thenables using the same resolution semantics as native `Promise.all`. Calling `item.then` directly would reject valid non-promise inputs and trust a nonstandard `then` implementation.

---

## Chapter recap and coding checklist

- Finish the current task, drain microtasks, then consider rendering and later tasks.
- `then` creates a new promise; `await` suspends an async function; neither creates a worker thread.
- Pick combinators by success semantics, not by which name sounds fastest.
- Timeouts and `Promise.race` do not cancel work. Propagate abort signals and guard against stale results.
- Retry with limits, jitter, eligibility rules, and idempotency. Define limiter behavior after failure.
- For live coding, clarify empty input, rejection, synchronous throws, ordering, cleanup, and complexity before writing code.

Continue with [TypeScript's compile-time model](./03-TypeScript-Type-System.md) or see how Angular schedules observable work in [Angular RxJS and HTTP](./05-Angular-RxJS-HTTP-and-Production.md).
