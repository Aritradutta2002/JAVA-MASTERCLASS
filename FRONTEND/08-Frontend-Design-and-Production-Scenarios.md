# 08 · Frontend Design and Production Scenarios: Interview Deep Dive

> **Level:** Intermediate → Advanced  
> **Interview Frequency:** ★★★★★  
> **Prerequisites:** [Angular RxJS and HTTP](./05-Angular-RxJS-HTTP-and-Production.md), [performance, security, accessibility](./07-Performance-Security-and-Accessibility.md)  
> **Last Updated:** 2026

Frontend design rounds test whether you can turn vague product intent into a correct state machine and an interactive experience. Whiteboard solutions should be reasoned from evidence: define the user, the must-have boundaries, failure modes, accessibility, and what changes are expected as data scales. Avoid jumping to a library or visual layout before asking what the user needs to accomplish.

## Interview map

- [Q1–Q4: design method, typeahead, grid, and form](#q1-how-do-you-structure-a-45-minute-frontend-design-interview)
- [Q5–Q7: dialog recovery, event emitter, and offline synchronization](#q5-a-dialog-traps-keyboard-focus-scrolls-the-page-and-has-duplicate-save-actions-what-is-your-recovery-plan)
- [Q8–Q9: Promise concurrency and safe deployment](#q8-a-javascript-promise-concurrency-and-retry-coding-problem)

---

## Q1. How do you structure a 45-minute frontend design interview?

**30-second answer.** Frame the user and task, agree on core and out-of-scope functionality, sketch the component and data-flow boundaries, and then whiteboard state/API shapes, important interaction paths, failure/accessibility behavior, and production performance. Finish with trade-offs and tests. Start at the simplest coherent experience; introduce more machinery only when a scenario demands it.

```mermaid
flowchart LR
    A["Clarify goal and users"] --> B["Agree must-haves and non-goals"]
    B --> C["Story states, actions, journeys"]
    C --> D["Components, state, APIs, boundaries"]
    D --> E["Failure, accessibility, resilience"]
    E --> F["Scale and test trade-offs"]
```

**Deep mechanics.** A design answer should include a concise **data-flow diagram**: where state is owned, what reads it, what can change it, and which persistence or server actions are authoritative. Decide the URL/back-button expectation and whether state is shareable. Model a union of states rather than scattered loading booleans when mutual exclusivity matters. Separate returned server data from drafts, selection, and transient hover/focus; name stale-state and duplicate-action policies explicitly.

For scale, calculate rough data sizes and query patterns rather than making vague claims. The type-ahead should not send one API request per keystroke without debounce/threshold/canceling or a server's rate contract. The table should avoid mounting thousands of tabs when pagination or virtualization is appropriate. Add a focus management plan, a no-JavaScript or error story where relevant, and reasonable browser/platform constraints. Explain what will be tested: component behavior, request races, keyboard flows, and the slow-network path.

**Trap and production consequence.** “Use Redux” or “use WebSockets” isn't the start of a design. A UI toolkit or accessibility plan without the user's workflow is not complete. For an interview, explicitly distinguish needs from nice-to-have features as time allows, then state your first trade-offs. If the interviewer pushes scale, revise from the concrete bottleneck rather than discarding the whole answer.

**Follow-up: what would you ask if requirements are unclear?** Who uses it, is data public or per-user, what kind of device/network, does back/deep link need to restore state, how often updates arrive, whether an action must happen once, and what error/offline outcome is acceptable. In a real team, resolve these with product and API partners too.

---

## Q2. How do you design a typeahead autocomplete?

**30-second answer.** Clarify whether the user is selecting from the full data source or searching a large backend index. Keep typed value separate from highlighted and selected suggestions. Debounce and deduplicate input, cancel or supersede prior searches, guard results against staleness, and show distinct idle, loading, no-results and error states. The accessible pattern is a combobox with correct expanded state, active descendant or a keyboard-focus alternative, clear keyboard instructions, and no forced selection just because suggestions appear.

```mermaid
flowchart TD
    A["User types in combobox"] --> B["Debounce + trim + distinctUntilChanged"]
    B --> C{"Length >= minimum?"}
    C -->|"No"| D["Idle / prompt state"]
    C -->|"Yes"| E["Cancel previous request (AbortController / switchMap)"]
    E --> F["Fetch latest query with requestId"]
    F -->|"Matches latest"| G["Render results / empty + aria-live count"]
    F -->|"Stale response"| H["Discard silently"]
    F -->|"Non-abort error"| I["Error state with retry"]
```

```text
                 initial input
                      |
                 debounce / min length
                      |
             normalized query (trimmed, deduplicated)
                      |
        valid and permitted? ---------> "type at least 2 characters"
                      |
                 search X (latest)
             +--------+--------+
             v                 v
      success list       error with retry
             |
    no matches or results; set active index safely
             |
   arrow/Enter selects; Escape dismisses; blur remains understandable

Old query response -> ignored if query is stale; newer search replaces old result.
```

**Component contract and data requirements.** The state owner is the autocomplete component or an injected feature store; an optional external list can be memoized for a small dataset. Each request includes only search text and required filters, not credentials. An API response could include `{items, nextCursor}` or a bounded result slice with an indication if more results exist. Return id, label, optional secondary text, and stable identity; display selection may differ from the query e.g. “choose a user” vs “filter a list.” If the list is small, local filtering still needs stable row IDs and case/locale normalization.

For global selection, if the full remote item is not loaded until selection, emit/select an id, fetch or resolve details, and show a pending state. Match result arrival ordering with query identity if the API has eventual updates. For multi-select, treat each selected item separately, avoid duplicate IDs, and support Backspace/remove behavior explicitly. For simple free-text search when selection is optional, do not pretend suggestions are mandatory answers; don't overwrite user input with an unrequested first result. Read [Angular RxJS and HTTP](./05-Angular-RxJS-HTTP-and-Production.md) and [JavaScript async coding](./02-Async-JavaScript-and-Coding.md) for the operator/cancellation discussion.

**Interaction and accessibility.** Use the native combobox/listbox relationship or an existing fully tested accessible primitive appropriate to your toolkit. A user typing with assistive tech needs the current active option exposed, expanded state updated, labels and roles meaningfully assigned, and keyboard focus staying logical. Arrow selection does not have to move DOM focus to each option while an `aria-activedescendant` relationship identifies the active option; if you move real focus per option, commit to that model. Enter on an active suggestion selects it; Escape closes suggestions without clearing typed text by default; mouse/touch interaction must work. Announce a concise result count, not every property of every option. Use ids that are stable and unique so activedescendant and `aria-controls` aren't stale. Test keyboard-only and IME composition: a Chinese/Japanese IME may emit input events with the composition not yet committed; don't fire searches on every unfinished composition unless that is intended.

**Follow-up: how would you support 200,000 local items?** First check whether client download/memory is feasible; backend search is usually a better boundary. If local search is truly required, use indexed structures and deferred filtering or a worker-backed index—not arbitrary debounce alone. A generic full scan of 200,000 strings may run on every keystroke. Measure ranking cost and use cursor or virtualized rendering so DOM work isn't proportional to every result. That is a data-location and algorithm decision before it is a CSS trick.

---

## Q3. How do you design a scalable data grid or dashboard?

**30-second answer.** Clarify the actual data size and tasks: viewing, filtering, sorting, selecting, editing, or bulk actions. Return bounded pages or explicitly bounded datasets rather than assuming the whole backend table belongs in browser memory. Decide server versus client sorting/filtering by dataset size and consistency, preserve URL-state where sharing helps, and show loading, empty, partial failure, and permission states. Virtualization and aggregation help only where measurements show a real cost.

```text
URL/filters -> query state -> request with cursor/page/filter/sort -> bounded view model
                                   |
                                  rows and total/nextCursor
                                   |
                normal table (small) OR virtual rows (large) -> DOM
                                   |
                 selection by stable ID; actions validate row state
```

**Column and row contract.** Columns describe identity, display, width, sortability, and optional permission/product context; a row ID must remain stable through sorting and filtering. Export may need server processing so “export” does not accidentally mean only visible rows. A selection of row IDs and a header checkbox must make their scope explicit: selected rows on the page or all matching records? Bulk mutations need server revalidation and an idempotency policy if a retry can resend them. Sort keys should not accept arbitrary client strings as query grammar without validation. Cursor pagination avoids offset drift when data changes; it also limits “jump to page 963” unless a different contract is offered. Keep filter state in the URL only when it has a sensible privacy and size policy.

**Rendering and data volume.** Normal semantic tables are appropriate until measured DOM and accessibility costs require something different. Virtualization reuses only visible elements; it needs stable row sizing or careful dynamic height handling, scroll position, keyboard focus that does not jump offscreen, and assistance for users who cannot see the visual list. A virtual list should expose the total count and a way to inspect all data rather than only visual rows. Avoid binding thousands of editable inputs in one form unless that is really the task. Debounce and cancel outdated queries, preserve useful displayed results while refreshing if the product allows it, and mark the status. Aggregates and charts benefit from server summaries where data is large; don't ship all rows merely to compute a mean. Selection and inline edits must use stable row identity so sorting does not attach an edit to the wrong record.

**Follow-up: what would make this design fail at 100k rows?** Mounting all DOM cells, holding full objects and images indefinitely, recomputing derived columns for all rows, refetching on every keystroke without controls, and updating selection by array index. Each has an owner and measurable boundary: server pagination, virtualization for large result windows, memoized projections or server aggregation, request cancellation, selection by ID, and scale testing with realistic columns and widths. For an editable workflow, serialize or flag conflicts on the server. Not every dashboard task needs a grid.

---

## Q4. What states should a form or mutation design cover?

**30-second answer.** Model validation/error states, an active request, duplicate submission, retry, cancellation, and stale responses. Keep the draft visible when saving fails, explain errors, and make resubmission safe. Server authorization and uniqueness checks remain authoritative. Never reset input blindly on error. During a request, communicate progress and prevent accidental duplicate state-changing operations.

```text
initial draft -> client validation fails -> inline field error + associated description
             -> valid -> submitting (stable identity, busy button)
                           | success -> show saved result or navigate
                           | validation 422 -> attach server field errors, preserve nonsecret draft
                           | transient failure -> retry with same idempotency key where appropriate
                           | permission expired -> sign in, restore target & retry policy
                           | user leaves -> cancel obsolete request; decide draft persistence
```

**Deep mechanics.** A single `loading` boolean with asynchronous closures can allow a double click to submit twice or let a stale response overwrite a current result. Use an explicit active request identity or a command semaphore, awaiting its completion before accepting another duplicate submit. An idempotency key is useful if the client retries an ambiguous mutation; it must be a server-validated property of that operation and remain the same for retries. A new deliberate form submission gets a new key. Disable the submitting button as an affordance but don't create a forever-disabled button with no status. A retry after an uncertain timeout cannot assume the original operation failed: fetch the authoritative result or let the server deduplicate. Clearing a password or losing typed details unnecessarily on error is painful UX.

For server validation, map field errors when the API contract gives addresses. If no mapping exists, show a general message with a recovery path. Preserve the user's intended edit as a draft where possible. For optimistic UI, make rollback predictable and reconcile success with the authoritative server result in case totals, IDs, or versions differ. Stale requests need an identity check before presenting data from an old account or record. Use typed TypeScript and runtime parsing at the API boundary; a type annotation is not validation. [TypeScript runtime parsing](./03-TypeScript-Type-System.md) walks through the boundary parser.

**Follow-up: how would you make an error form-friendly for a screen reader?** Put a clear visible error near the field, associate it with `aria-describedby` and invalid state, focus the first invalid field after a completed invalid submission or a user-triggered review, and announce form-level failures without stealing focus from an edit in progress. Avoid duplicate announcements from several live handlers. Errors should clear when a corrected value is revalidated according to the contract, not remain permanently stuck.

---

## Q5. A dialog traps keyboard focus, scrolls the page, and has duplicate save actions. What is your recovery plan?

**30-second answer.** Inspect the actual modal behavior, not just the overlay: is the background still focusable because custom CSS does not create modality? Does Tab leave because focus isn't contained? Does opening scroll the page because styling/body overflow and focus handling conflict? Does returning focus land on a removed or background-disabled target? For a new or migrated implementation, prefer a native `<dialog>` in modal mode with an accessible name; for a custom modal, implement the full keyboard, focus, and inert-background model. Make close, save, and asynchronous in-flight behavior explicit so a save cannot execute twice or an old result attach to a new record.

**Deep mechanics.** A centered overlay does not establish modality. If using `<dialog>`, call the appropriate mode API such as `showModal()` rather than just setting `open`; the browser handles some platform behavior and background inertness, but accessibility remains your design responsibility. A custom modal must move initial focus to intended content; contain Tab and Shift+Tab; handle Escape when the dialog can be cancelled; prevent interaction with the background while modal; and return focus to a deliberate trigger when closed. Don't lock focus on a div by a visual-only rule. Background content must also be restricted so assistive technology does not present inactive controls as available. A native modal plus an ineffective close label or no output would still be unfinished.

```text
Open -> remember trigger -> move focus to dialog heading/first meaningful control
     -> background is inert, focus stays in expected order
     -> save: busy state; no duplicate command; error stays visible and actionable
     -> close: settle or cancel the own request; return focus to an existing trigger
```

**Trap and production consequence.** A first click can send a request before an old modal is disposed, and an error can make the submit button available while the previous request is in flight. Treat save as one operation with a visible pending status and a server-valid idempotency key for ambiguous retries. Decide how to handle close while saving: wait with an explanation, cancel safely where supported, or continue in the background with a coherent status. Closing and reopening during an unfinished mutation must not attach that old result to a new record. If the user must wait, explain why. Concurrent editing needs a record revision or server conflict handling. A success response must clear the correct pending operation; a stale error must not clear a newer one. Account switch or component destruction needs an ownership check before committing results.

**Follow-up: how do you test it?** Open with keyboard-only, Tab and Shift+Tab through every control, attempt background interaction, submit while the network is delayed, close/reopen, and navigate away while pending. Confirm focus and errors. With a screen reader, verify name, role, available controls, and state, plus that background is not presented as active. Automated tools can catch a missing name or some focus rules, but the navigation sequence and error recovery require active testing. A nonfocusable heading may need a tabindex for initial focus, not just an HTML heading. A global scroll-lock must release after closing. Verify the page doesn't jump immediately or remain stuck and test mobile viewport behavior. Tests should assert the accessibility and duplicate-action behavior, not only that the dialog closed.

---

## Q6. Write a JavaScript event emitter with `on`, `off`, and `once`—what are the traps?

**30-second answer.** Store listeners by event name, support unsubscribe, and make post-emit mutation safe. Decide error behavior (throw or isolate), reentrant emits, one-time listener persistence, and the difference between a listener returning a cleanup function versus a dedicated off. Don't leak listeners from a subscriber that ignores cleanup. An `AbortSignal` is a useful API for cancelling registrations, but the event emitter's event and the abort event are different mechanisms.

```javascript
class Emitter {
  #listeners = new Map();

  on(event, callback) {
    if (typeof callback !== 'function') throw new TypeError('callback must be a function');
    if (!this.#listeners.has(event)) this.#listeners.set(event, new Set());
    this.#listeners.get(event).add(callback);
    return () => this.off(event, callback);
  }

  once(event, callback) {
    const unsubscribe = this.on(event, (...args) => {
      unsubscribe();
      callback(...args);
    });
    return unsubscribe;
  }

  off(event, callback) {
    const listeners = this.#listeners.get(event);
    if (!listeners) return;
    listeners.delete(callback);
    if (listeners.size === 0) this.#listeners.delete(event);
  }

  emit(event, ...args) {
    const listeners = this.#listeners.get(event);
    if (!listeners) return false;
    // Snapshot so a listener can unsubscribe or re-emit without corrupting traversal.
    for (const listener of [...listeners]) listener(...args);
    return true;
  }
}

const bus = new Emitter();
const onSaved = id => console.log('saved', id);
const stop = bus.on('saved', onSaved);
bus.once('saved', id => console.log('first only', id));
bus.emit('saved', 1); // "saved 1" then "first only 1"
bus.emit('saved', 2); // "saved 2"
stop();
```

**Deep mechanics.** The `once` wrapper unregisters itself before calling the callback, so a one-time listener that emits the same event does not recurse forever. The unsubscribe function must refer to the actual registered wrapper for `once`, not the original callback. If two listeners subscribe the same function, a `Set` deduplicates them by identity; if duplicate subscriptions are part of the API, use an array or tagged registration entries. Snapshotting emits to subscribers may still let a removed listener run if removal occurs during the same emission; say that explicitly. Settle a convention—in-the-moment removal affects only future emissions, or check membership before invoking. A callback exception with a simple loop aborts later delivery; a real `emit` policy could catch each, report it, and continue, but that can hide bugs, and `emit` becomes async if errors are forwarded as rejected microtasks. Async callbacks are not awaited by synchronous `emit`.

**Trap and production consequence.** Long-lived services must not retain references from subscribers that forget cleanup. For DOM registrations, an `AbortSignal` can cancel a group and avoids each caller retaining a wrapper. An `off` method returning whether it removed a listener helps diagnose a mismatch. If the code supports `error` events, define zero-listener behavior and delivery order rather than assuming Node's `EventEmitter` contract. Backpressure, an async emitter, and a synchronous event bus are different contracts.

---

## Q7. Design offline drafts and synchronization—what can go wrong?

**30-second answer.** An offline system must separate locally authored drafts from durable server records. Persist the draft through an async storage path, show whether it is saved locally or synced, and avoid calling it completed until the server confirms it. Synchronization needs an operation identity and ordering rules; concurrent edits may conflict. Let the user resolve unresolved differences instead of silently choosing a destructive “latest wins” policy.

```mermaid
flowchart LR
    A["User edits form"] --> B["Save local draft (IndexedDB)"]
    B --> C["Show 'Saved on device' status"]
    C --> D["Enqueue mutation + idempotencyKey"]
    D -->|"Online"| E["Send to server with version/ETag"]
    E -->|"200 OK"| F["Clear queue, mark synced"]
    E -->|"409 Conflict"| G["Preserve both versions for user resolution"]
    E -->|"Network timeout"| H["Status unknown: retry safely with same key"]
```

```text
Edit -> local draft (optional debounce, explicit saved-to-device state)
       -> queued command with idempotency key
       -> online: submit -> confirmed server version, acknowledged result
          conflict? -> preserve both views / let user choose / merge with visible outcome
          timeout? -> uncertain; status is unknown until checked, not automatically failed
       -> account switch: drafts are user-scoped and cannot post with another user's token
```

**Deep mechanics.** A browser can go offline between the server processing a request and receiving its response; that response ambiguity differs from local validation failure. Retry the same operation key so the server can deduplicate; don't create a new logical transaction each retry. Queue order matters when operations depend on each other. Parallel requests may reorder side effects, so a command queue might serialize a record while unrelated records proceed. Version or `updatedAt` checks on the server can detect stale edits. “Failed to save” is wrong when the outcome is genuinely unknown.

**Trap and production consequence.** IndexedDB shared per origin can be accessed by other scripts of the same origin, so don't persist sensitive secrets without a deliberate design. Storage scope, eviction, corrupt old formats, multi-tab writes, and logout cleanup are part of the contract. An offline queue cannot manufacture fresh authorization or bypass server conflict rules. Multiple tabs need coordination or stale awareness. Autosaving every partial keystroke as a server-valid record may be wrong. Clear a queued command only after acknowledgement, and retain enough status to retry ambiguous operations safely.

---

## Q8. A JavaScript Promise concurrency and retry coding problem

**30-second answer.** A pool by worker-pull allows at most `N` unfinished async workloads, claims each input index once, and writes each result into its original position. Use a shared stop policy for failure or cancellation; never let a JSON result alone define the response of a payment.

**Problem.** Given an array of URLs or an array of async work, cap concurrency at `N`, preserve input-order results, handle failure according to a stated policy, and support cancellation. Don't launch all work immediately and wrap everything in a semaphore without explaining the trade-off.

```javascript
async function runPool(items, limit, worker) {
  if (!Number.isInteger(limit) || limit < 1) throw new RangeError('limit must be positive');
  const results = new Array(items.length);
  let next = 0;

  async function workerLoop() {
    while (next < items.length) {
      const index = next++;
      results[index] = await worker(items[index], index);
    }
  }

  await Promise.all(Array.from({ length: Math.min(limit, items.length) }, workerLoop));
  return results;
}

const result = await runPool([1, 2, 3, 4, 5], 2, async value => value * 10);
console.log(result); // [10, 20, 30, 40, 50], regardless of completion order
```

**The follow-up that often breaks the answer.** If a worker rejects, `Promise.all` rejects but other workers can continue. For fail-fast, add a shared stop flag checked before taking work and pass an `AbortController` signal to cancellable work; cancel in-flight tasks if the business allows. Await all workers' settlement while unwinding if necessary, or design siblings as abort-aware operations, so rejected work is not unhandled. Don't make partly assigned results look like a valid success. State an output contract for partial failure.

With cancellation, use a shared signal per operation, avoid retrying an error caused by the user's own abort, and release all resources. A retry helper layered on each task should use `shouldRetry`, a finite count, backoff, and the same operation id for idempotent mutations. Concurrency limits local resources and polite API traffic; it is not a distributed rate limiter. Server rate limits need feedback-aware handling and, where relevant, shared coordination and `Retry-After` respect.

The [async coding chapter](./02-Async-JavaScript-and-Coding.md) expands `retry` and `AbortController`; in an interview, explain failure and ownership choices, then implement the minimum clear version. If you choose to fail fast, do you really want to abort a charge or write that might still complete? The API contract decides; otherwise abort reception and reconcile the operation later.

---

## Q9. How do you make a large frontend deployment safe to release?

**30-second answer.** Keep old hashed assets reachable while clients may still request them, keep HTML and cache behavior aligned, and avoid long-lived stale service-worker or cached JSON responses after authorization-sensitive changes. Use feature flags when a change is risky, and test both paths. Watch errors and critical journeys, with source maps handled securely. A rollback accounts for already-downloaded JavaScript, persisted data, and API compatibility.

**Deep mechanics.** A prior page may still request a lazy chunk after a new deployment. If its hashed URL is deleted immediately, navigation fails. Retain referenced assets for a sensible period, coordinate HTML no-cache/validation with immutable hashed assets, and provide clear reload/retry behavior for a failed chunk without losing unsaved form data. A service worker can continue intercepting new requests with an old cached response; review activation, versioning, and cleanup. Local storage or IndexedDB migrations can overlap between builds, so schema evolution should tolerate old clients and rollback without corrupting drafts.

The API also has a version boundary. A static deployment that changes its expected API contract can break old clients remaining open. Prefer compatible API evolution and coordinated flags. Release audits should fetch real assets and exercise login, critical save, and logout/account switch—not just load HTML.

**Follow-up: how would you debug a chunk-load failure after deploy?** Check deployed manifests and CDN availability, inspect whether the long-lived tab holds stale HTML, see whether a service worker intercepts, and test the failing navigation rather than only a hard refresh. If recovery requires a reload, inform the user and don't discard their draft. A global “always reload” handler can loop or hide persistent errors.

---

## Chapter recap and final mock-interview drill

Prepare five answers without notes:

1. **JavaScript:** predict a closed-over loop and explain why capturing a binding differs from capturing a value.
2. **Async:** trace a mixed Promise/timer snippet, then explain cancellation and a timeout that does not stop work.
3. **TypeScript/Angular:** narrow a discriminated state union, add an exhaustive branch, then trace a signal/computed update to a template without assuming every view checks.
4. **Browser/performance:** trace a content element from request to LCP; diagnose a delayed INP separately with a reserved image/box example.
5. **System design:** design typeahead with explicit search state, latest request wins, keyboard behavior, accessibility, and error/empty states; give a reasonable response to 100k results.

For every answer, state the mechanism, give a failure, and identify the trade-off. If challenged, correct the premise, explain the boundary, and say what you would test or measure. That reveals more seniority than listing APIs.

- Design answers are state machines and data ownership plus user experience, not a component inventory.
- Clarify requirements, define non-goals, and draw the flow with keyboard, failure, and scale paths.
- Search needs cancellation/staleness behavior and distinct states; a grid needs real data-volume and selection decisions.
- A good modal or form reconciles focus, duplicate commands, errors, and stale async responses.
- Utilities need explicit error/reentrancy/cancellation semantics, not only a happy-path printout.
- Offline and deployment are authority, version, and recovery problems as much as caching ones.

Return to the [master index](./README.md) or practice with the [quick reference](./QUICK-REFERENCE.md).
