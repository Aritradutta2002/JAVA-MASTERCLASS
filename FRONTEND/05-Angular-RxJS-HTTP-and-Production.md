# 05 · Angular RxJS, HTTP, and Production: Interview Deep Dive

> **Level:** Intermediate → Advanced  
> **Interview Frequency:** ★★★★★  
> **Prerequisites:** [Angular core and reactivity](./04-Angular-Core-and-Reactivity.md), [async JavaScript](./02-Async-JavaScript-and-Coding.md)  
> **Last Updated:** 2026

Angular interviews often move from “what is an Observable?” to race conditions in real screens: fast typing, expired tokens, retries, cancellation, stale data, and memory leaks. The goal is to explain operator choice as a flow of events and ownership, not as a dictionary of RxJS names. Angular’s own documentation distinguishes Observable streams, signal-based state, and servers rendered before the browser runs.

## Interview map

- [Q1–Q2: Observable contracts and subscription lifetime](#q1-how-is-an-observable-different-from-a-promise)
- [Q3–Q4: higher-order operators and cancellation](#q3-how-do-map-and-its-higher-order-counterparts-differ)
- [Q5–Q6: errors and HttpInterceptor chains](#q5-what-should-an-angular-service-do-with-errors)
- [Q7–Q8: refresh-token races and state ownership](#q7-how-do-you-refresh-a-token-without-many-login-requests)
- [Q9–Q12: production rendering, SSR, security, and testing](#q9-how-should-an-angular-feature-become-faster-without-breaking-correctness)

---

## Q1. How is an Observable different from a Promise?

**30-second answer.** A Promise represents one eventual value and is eagerly created when its producer starts. An Observable is a subscription that can emit zero or many values, then error or complete; its producer can run per subscriber. RxJS lets you transform, coordinate, retry, cancel, and unsubscribe those streams. It is not a promise with a different spelling.

```text
Observable contract
  next(value)* -> error(reason)? OR complete()
  After error or complete, the stream sends no more emissions.

Promise
  pending -> fulfilled(value)|rejected(reason)  (settles once)

Unicast cold Observable
  subscriber A -> new producer execution A
  subscriber B -> new producer execution B

Hot Observable
  one producer -> shared current/live values -> existing subscribers
```

```typescript
import { Observable, Subscriber } from 'rxjs';

function timerTicks(count: number): Observable<number> {
  return new Observable<number>((subscriber: Subscriber<number>) => {
    let current = 0;
    const id = setInterval(() => {
      current += 1;
      subscriber.next(current);
      if (current >= count) {
        subscriber.complete();
        clearInterval(id);
      }
    }, 50);
    return () => clearInterval(id); // Runs on unsubscribe or completion.
  });
}

const ticks = timerTicks(2);
ticks.subscribe(value => console.log('subscriber A', value));
ticks.subscribe(value => console.log('subscriber B', value));
// Both have independent interval producers and receive 1, 2, then complete.
```

**Deep mechanics.** `subscribe` establishes the active connection and receives observer callbacks. Teardown is part of the subscription contract; completing the Observable ends it, but not all producers finish. A Subject multicast producer has a lifecycle owned by its service or code, not per subscriber. A cold Observable may emit from a new producer each time; a hot stream like an input event emits while it is active and events may be missed before subscription. `share`/`shareReplay` alter the multicast and producer-sharing behavior; `shareReplay` caching has a lifetime and freshness policy you must define.

**Trap and production consequence.** Interop with promises is possible through `from`, `firstValueFrom`, and `lastValueFrom`. Use a single-result combinator only for a stream whose business contract is actually one settlement; otherwise a multi-emission stream can produce a surprise. With Angular's templates, the async pipe supplies subscription management and unsubscription on a destroyed view. With signals, `toSignal` handles teardown when created in a suitable context. In services, do not rely on “Observable is asynchronous” to mean “the request starts later”; `HttpClient` is cold, so it does not execute until subscribed, but arbitrary operators and producers may start on subscription in varied ways.

**Follow-up: what is the order of subscription and emission?** Observable callbacks execute when emissions happen; a slow observer does not pause a hot producer for other subscribers. A cold interval starts per subscriber, and each producer's `next` callback writes its own current value. Teardown covers stopping work but does not magically stop synchronous emissions already executing. Keep callbacks small and define their failure handling.

---

## Q2. What are Subjects, and how do you avoid subscription leaks?

**30-second answer.** A `Subject` is both an Observable and an observer: values can be pushed to all current subscribers, making it multicast. A `BehaviorSubject` also holds a current value and delivers it to new subscribers; a `ReplaySubject` stores history. A subscription must be tied to an owner: the async pipe or `toSignal` for a view, or a subscription/ref-count/root lifecycle strategy in a service. A leak is a retained subscription and its captured objects, not merely a “forgotten unsubscribe” phrase.

```typescript
import { Injectable } from '@angular/core';
import { BehaviorSubject, Observable } from 'rxjs';

interface SessionState { signedIn: boolean; name: string | null }

@Injectable({ providedIn: 'root' })
export class SessionStore {
  private readonly state = new BehaviorSubject<SessionState>({ signedIn: false, name: null });
  readonly state$: Observable<SessionState> = this.state.asObservable();

  signIn(name: string) { this.state.next({ signedIn: true, name }); }
  signOut() { this.state.next({ signedIn: false, name: null }); }
}

// In a component template, subscription ownership belongs to the view:
// <p *ngIf="session$ | async as session">...</p>  // Legacy structural directive syntax.
```

Modern component use can instead inject the store and read a signal, or bridge `toSignal(store.state$)`. Subscribing manually is still reasonable for a command stream, but it needs a clear destroy policy.

```typescript
import { Component, DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { SessionStore, SessionState } from './session-store';

@Component({
  selector: 'app-session-status',
  template: `...`,
})
export class SessionStatus {
  readonly session$ = inject(SessionStore).state$;
  private readonly destroyRef = inject(DestroyRef);

  constructor() {
    this.session$.pipe(
      takeUntilDestroyed(this.destroyRef),
    ).subscribe((session: SessionState) => {
      // This command must be tied to this component's actual lifetime.
      console.log(session.name ?? 'Signed out');
    });
  }
}
```

**Deep mechanics.** No default complete on an active Subject by a subscriber. Application shutdown or owning services should dispose producers/subjects as appropriate, or finalize subscriptions with the application lifecycle. Don't call `complete()` as a “please unsubscribe” workaround, since it ends the shared stream for all subscribers. An Observable derived with `shareReplay({ bufferSize: 1, refCount: true })` uses subscriber count to control its lifetime; this is different from a plain replay buffer. For a root cache, you may want a persistent replay so cached data survives navigation, while the producer and freshness must also be managed. Caching is not equivalent to subscription cleanup.

**Trap and production consequence.** A subscription inside a service can persist for the app lifetime and retain a component object if it closes over it. Move lifetime to the owner of the state; in a component, use automatic template/signal ownership or destroy-based teardown. Manual unsubscribe for every request is not always needed if HTTP emits and completes, but composite streams, live inputs, and reconnect sources should be treated deliberately. A shared service store generally should not expose a public `next` method from a raw Subject; expose read interfaces and command methods so callers cannot inject arbitrary authoritative state.

**Follow-up: is an `async` pipe leak-proof?** It normally unsubscribes when the view is destroyed. It does not save a service-owned source from staying hot or retaining caches. A shared source can continue doing work even after a template view goes away if its producer or replay policy owns that lifetime.

---

## Q3. How do `map` and its higher-order counterparts differ?

**30-second answer.** `map` transforms each value. Higher-order operators flatten an inner Observable returned per source emission. `switchMap` switches to the newest inner stream and unsubscribes from the previous; `mergeMap` runs inners concurrently; `concatMap` queues them sequentially; `exhaustMap` ignores new source values while the current inner stream is active. Choose by cancellation, concurrency, and allowed duplicate effects.

| Operator | Active inner streams | New source emission while busy | Typical use and risk |
|---|---:|---|---|
| `switchMap` | One current result | Cancels old inner, subscribes new | Search/detail loading; unsafe for each-click charges |
| `mergeMap` | Up to concurrency policy/all | Starts another immediately | Independent parallel tasks; result order and rate not guaranteed |
| `concatMap` | One | Queues for after current completes | Strict sequential writes; a slow request builds backlog |
| `exhaustMap` | One | Drops/ignores it | Prevent double submit; do not use for search where new intent matters |

```mermaid
flowchart TD
    A["Outer event arrives while inner is active"] --> B{"Desired concurrency policy?"}
    B -->|"Latest only, cancel prior"| C["switchMap (search, route detail)"]
    B -->|"Run all in parallel"| D["mergeMap (independent fetches)"]
    B -->|"Queue strictly in order"| E["concatMap (ordered writes)"]
    B -->|"Ignore until current finishes"| F["exhaustMap (login, submit button)"]
```

```text
Input:      ----A--------B--------C-------->

switchMap:  ---a1--a2-x--b1--------c1-----x       x = previous inner subscription stops
mergeMap:   ---a1--a2-----b1---c1--b2-------...    interleaving is allowed
concatMap:  ---a1--a2--b1---------c1-------------... next input waits
exhaustMap: ---A until complete--(B ignored)--C starts...
```

The diagram is schematic. A canceled inner can be an in-flight HTTP request or a live user stream; actual timing depends on the producers.

**Search implementation, part one.**

```typescript
import { Component, inject, signal } from '@angular/core';
import { toObservable } from '@angular/core/rxjs-interop';
import { HttpClient, HttpErrorResponse } from '@angular/common/http';
import { catchError, debounceTime, distinctUntilChanged, map, of, switchMap } from 'rxjs';

interface SearchResult { id: string; label: string }
type SearchState =
  | { kind: 'idle' }
  | { kind: 'loading' }
  | { kind: 'success'; items: SearchResult[] }
  | { kind: 'error'; message: string };

@Component({
  selector: 'app-search',
  template: `
    <label for="query">Search</label>
    <input id="query" [value]="query()" (input)="onInput($event)" />
    <p aria-live="polite">{{ state().kind }}</p>
    ...
  `,
})
export class Search {
  readonly query = signal('');
  readonly state = signal<SearchState>({ kind: 'idle' });
  private readonly http = inject(HttpClient);
  onInput(event: Event) {
    this.query.set((event.target as HTMLInputElement).value);
  }

  constructor() {
    toObservable(this.query).pipe(
      debounceTime(300),
      map(query => query.trim()),
      distinctUntilChanged(),
      switchMap(query => {
        if (!query) return of<SearchState>({ kind: 'idle' });
        this.state.set({ kind: 'loading' });
        return this.http.get<SearchResult[]>('/api/search', { params: { q: query } }).pipe(
          map(items => ({ kind: 'success', items }) as const),
          catchError((error: unknown) => {
            // An error inside this inner pipe preserves the outer input stream.
            const message = error instanceof HttpErrorResponse && error.status === 404
              ? 'No match for that query.'
              : 'Search is temporarily unavailable.';
            return of({ kind: 'error', message } as const);
          }),
        );
      }),
    ).subscribe(state => this.state.set(state));
  }
}
```

This implementation belongs in one TypeScript block in an application; it is split across this chapter only for readability. If the component has a cancel action, an outer lifetime subscription that does not complete should be tied to view destruction with a supported teardown strategy.

**Deep mechanics.** The trimmed, deduplicated query reaches `switchMap`, which unsubscribes the previous `HttpClient` inner when a newer query arrives. Catching the error inside the inner pipeline returns an error state without converting the outer query stream into a permanently completed error stream. It also means a canceled old query, if it reaches the catch, does not overwrite the loading state for the new query. Treat only expected cancellation as silent, not all errors. `debounceTime` emits the latest value after quiet; `debounce` supports a duration selector. `distinctUntilChanged` compares references unless given a comparator/key, so normalize the value deliberately. If the API contract treats “no matches” as a successful empty list, render the empty state from `items.length === 0` rather than inventing an error.

**Trap and production consequence.** `switchMap` makes a POST unsafe to retry or cancel after the server accepted it. Use it for superseding reads and “load latest detail”; use a guarded sequential command stream such as `exhaustMap` or a serialized queue for save operations. For saving, a disabled button is a useful affordance, not the idempotency guarantee: timeouts and retries still need a retry-safe server-visible operation key. Put a cold request creation inside the flattening operator so every source emission subscribes to its own request.

**Follow-up: does switching cancel server work?** Unsubscribing an HTTP Observable cancels the client's reception and usually aborts the transport, but the server may already have done the query or accepted a write. Do not treat browser cancellation as a database transaction rollback.

**Follow-up: can the result overwrite a new query after switching?** The client subscription stops receiving the previous inner stream. An adapter that catches an abort error and emits a success/error status into the current UI state can still corrupt it; classify cancellation and only commit up-to-date states. Servers still own authorization and rate limits for search cost.

---

## Q4. What are marble diagrams, multicasting, and scheduling pitfalls?

**30-second answer.** A marble diagram shows events laid out along a virtual timeline; it is a conceptual schedule, not a fixed real-time contract. Hot/cold and multicast properties describe who shares a producer's emissions. Use `share` to share an Observable among current subscribers, and a designed replay/ref-count strategy for caching. Scheduling order matters, but avoid relying on a particular maintenance operator as a general behavioral dependency.

```text
Source values:   --1---2---3---4--|
map(x => x*10):  --10--20--30--40-|
filter(x > 20):  --------30--40---|
take(2):         --------30--|        completes after two passing values
```

The dashed text encodes event order; real intervals are irrelevant in a virtual diagram.

```typescript
import { shareReplay } from 'rxjs';
import { ProfileClient } from './profile-client';

function createSharedProfile(client: ProfileClient) {
  return client.load$().pipe(
    shareReplay({ bufferSize: 1, refCount: true }),
  );
}
// Two views subscribe while the request is active:
// They share that reference-counted source and receive one result.
// After both leave, refCount: true tears down the shared source subscription.
// When the first new subscriber returns later, a new load starts.
```

If the goal is to cache a profile for a whole session even after all subscribers leave, `refCount: true` is not that policy. Own a store with explicit refresh and invalidation instead of adapting a live stream with a generic operator and hoping it becomes a cache. Put the HTTP call in the shared factory; plain emissions before sharing run once per subscriber.

**Deep mechanics.** A cold exchange invoked per subscription may make two requests if a shared stream hasn't been subscribed yet; `share` does not preload. If an `HttpClient` operation is an Observable object created outside a subscriber function, subscribing to it twice normally results in two requests as designed for cold HTTP. Moving creation into a shared factory changes the sharing boundary. Replaying stale data can be correct for a cached profile but incorrect for a rapidly changing price unless freshness and invalidation are defined. `shareReplay({ refCount: false })` can retain cached data longer, but document its lifetime and teardown policy. It may also keep an error cached, depending on RxJS version/config; error recovery should be explicit.

**Combination operators at a glance.** When interviews move from flattening one stream to joining multiple streams, compare emission triggers and completion rules:

| Operator | When it emits | Completes when | Common interview trap |
|---|---|---|---|
| `combineLatest([a$, b$])` | After every source emits at least once, then on any source update | All sources complete | Firing early or twice on startup when two synchronous inputs change |
| `forkJoin([a$, b$])` | Once, with the final value of each source | All sources complete | Hanging forever if any source (like a `Subject`) never completes |
| `withLatestFrom(b$)` | Only when the primary source emits (if `b$` has emitted once) | Primary source completes | Missing events if `b$` has not emitted before the first primary tick |
| `zip([a$, b$])` | Pairwise 1-to-1 by index (`a1+b1`, `a2+b2`) | Any source completes with no remaining pair | Unbounded buffering if one source emits much faster than the other |

**Trap and production consequence.** Don't multicast after a side-effecting emission has already started multiple times. Ensure the source is built once where intended. For a composed stream that writes on click, use `exhaustMap` or a submit-state guard if duplicate operation isn't acceptable, and design retries for execution concurrency. `observeOn`/`subscribeOn` control emissions relative to schedulers, not necessarily engine thread movement. A scheduler is not web-worker magic. Use deterministic tests with controlled Observables or virtual-time scheduling when verifying complex event rules, and validate real async behavior at integration seams.

**Follow-up: why does the async pipe route through `ChangeDetectorRef.markForCheck()`?** The pipe can mark its view when a new result needs checking. In OnPush code, rely on this supported path or signals/toSignal rather than mutating state in a way Angular can't observe. This is also a reminder that OnPush tests checking full behavior are more meaningful than tests looking only for internal method calls.

---

## Q5. What should an Angular service do with errors?

**30-second answer.** A service commonly turns HTTP failures into a meaningful result or typed application error at the boundary where context is available. Presentation chooses localized user-friendly text and whether to retry. `HttpClient` returns an Observable that errors on network failures and non-2xx statuses by default; operators such as `catchError` replace the failed stream, while `retry`/`retryWhen` resubscribe to the source. Retry only safe, transient failures with a bounded policy and cleanup on cancel.

```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient, HttpErrorResponse } from '@angular/common/http';
import { Observable, catchError, map, of, retry, throwError, timer } from 'rxjs';

export interface OrderSummary { id: number; totalCents: number }
export type LoadResult<T> =
  | { ok: true; data: T }
  | { ok: false; kind: 'forbidden' | 'offline' | 'server' | 'invalid'; message: string };

@Injectable({ providedIn: 'root' })
export class OrdersApi {
  private readonly http = inject(HttpClient);

  list(): Observable<LoadResult<OrderSummary[]>> {
    return this.http.get<unknown>('/api/orders').pipe(
      map(body => {
        // In production, validate the body instead of asserting its shape.
        return { ok: true, data: body as OrderSummary[] } as const;
      }),
      catchError((error: unknown) => of(this.toFailure(error))),
    );
  }

  private toFailure(error: unknown): LoadResult<never> {
    if (!(error instanceof HttpErrorResponse)) {
      return { ok: false, kind: 'invalid', message: 'Unexpected response handling error.' };
    }
    if (error.status === 0) return { ok: false, kind: 'offline', message: 'Network unavailable.' };
    if (error.status === 403) return { ok: false, kind: 'forbidden', message: 'Not permitted.' };
    if (error.status >= 500) return { ok: false, kind: 'server', message: 'Service unavailable.' };
    return { ok: false, kind: 'invalid', message: 'Could not read orders.' };
  }
}

const retryableRead = (http: HttpClient, url: string) =>
  http.get<unknown>(url).pipe(
    retry({
      count: 2,
      delay: (error, attempt) => {
        // Same eligible rule must apply to both the initial failure and retries.
        if (!(error instanceof HttpErrorResponse) || error.status !== 503) {
          return throwError(() => error);
        }
        const jitter = Math.random() * 100;
        return timer(250 * 2 ** (attempt - 1) + jitter);
      },
      resetOnSuccess: true,
    }),
  );

// Read-only, idempotent example: at most 2 retries after the initial request.
// Cancellation tears down the retry timer and request, rather than retrying a canceled read.
```

**Deep mechanics.** `catchError` handles an upstream error by returning another Observable. If that Observable completes without emitting a value, the consumer may see no success result—map failures into an explicit outcome when presentation needs one. A global error interceptor may log or normalize a failure but should not swallow all failures and report success. `retry({ count, delay, resetOnSuccess })` retries only according to the predicate and delay rules; the cancelable timer avoids tight loops. These retries happen per subscriber, and policy must respect server backoff hints such as `Retry-After`, rate limits, and expired auth. Retrying a non-idempotent `POST` after an ambiguous timeout can create duplicate charges unless the request has a server-validated idempotency key.

**Trap and production consequence.** HTTP status `0` often indicates transport failure, a CORS failure, an offline condition, or a canceled request, not simply “user is offline.” Classify cancellation by context, so navigation does not produce a failed-toast just because a request was obsolete. Interceptor handling of 401 and application-level refresh logic need a single coordinated policy to avoid loops, and must not retry every URL including login or token endpoints. Errors that need field details, retry eligibility, and localized wording are separate concerns.

**Follow-up: can a generic error handler detect everything?** No. `HttpErrorResponse` describes the request-level failure, not the domain reason for every 403. A team-level API contract, correlation IDs, safe server notices, and explicit mapping for important cases make errors useful without displaying raw stack traces or private server data.

---

## Q6. How do HttpClient and interceptors form a pipeline?

**30-second answer.** `HttpClient` turns a request into an Observable response. Interceptors wrap the request stream in registration order on the way to the backend and receive the response stream in reverse nesting. Functional `intercept(req, next)` implementations use immutable `HttpRequest.clone` (or compatible mutable request APIs offered by the installed Angular version). Register interceptors through `provideHttpClient(withInterceptors([...]))`; preserve the request and order as needed.

```typescript
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { catchError, tap, throwError } from 'rxjs';

export const apiUrlInterceptor: HttpInterceptorFn = (req, next) => {
  if (req.url.startsWith('/api/')) return next(req);
  return next(req.clone({ url: `/api${req.url}` }));
};

export const authHeaderInterceptor: HttpInterceptorFn = (req, next) => {
  const session = inject(SessionService);
  const token = session.accessToken();
  if (!token || !req.url.startsWith('/api/')) return next(req);
  return next(req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }));
};

export const networkLoggingInterceptor: HttpInterceptorFn = (req, next) => {
  const started = performance.now();
  return next(req).pipe(
    tap(() => console.debug('request completed', req.url, performance.now() - started)),
    catchError(error => {
      // Do not show a cancel as a failure; track disconnects before retrying or reporting.
      const status = error instanceof HttpErrorResponse ? error.status : 'unknown';
      console.debug('request error status', status, req.url);
      return throwError(() => error);
    }),
  );
};
```

```typescript
import { bootstrapApplication } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';

bootstrapApplication(App, {
  providers: [
    provideHttpClient(withInterceptors([
      apiUrlInterceptor, authHeaderInterceptor, networkLoggingInterceptor,
    ])),
  ],
});
```

**Deep mechanics.** `HttpRequest` immutability prevents one interceptor from unexpectedly changing another caller's request object. Functional interceptors are straightforward to test in isolation and avoid the service-vs-class interceptor setup mistakes. An interceptor can affect the response with operators on the returned Observable, but must return the modified stream; forgetting the return loses its effects. Header names and values must be valid. `withCredentials` has CORS and server-cookie implications and does not turn a cross-origin API into a secure authentication scheme.

```mermaid
sequenceDiagram
    participant C as Component / Service
    participant I1 as apiUrlInterceptor
    participant I2 as authHeaderInterceptor
    participant I3 as loggingInterceptor
    participant B as Backend HTTP
    C->>I1: HttpRequest (immutable)
    I1->>I2: cloned req (/api/...)
    I2->>I3: cloned req (+ Authorization)
    I3->>B: HTTP over network
    B-->>I3: HttpEvent / Response
    I3-->>I2: tap / catchError
    I2-->>I1: response Observable
    I1-->>C: final emission
```

```text
Outbound: apiUrl -> authHeader -> logging -> backend
Inbound:  logging -> authHeader -> apiUrl -> caller
Headers, URL rewrite, logging, timeout, retry, and response mapping are stream concerns.
```

**Trap and production consequence.** A URL-adding interceptor must exclude external, OAuth, token, and already-suffixed URLs to avoid unintended credential leakage. Do not log Bearer tokens, passwords, or full health data. Response transforms should have a coherent contract rather than letting one GET method casually change its declared type by URL. Interceptor order determines whether a timeout wraps a retry loop, error mapping catches a refresh failure, or logging captures every attempt. Token refresh should have one owner; independent retries in multiple layers can multiply requests.

**Follow-up: can a functional interceptor call `inject`?** Yes, it runs inside an appropriate Angular injection context. This makes a supported session service available. It does not mean callbacks invoked later preserve context automatically; capture real dependencies or use supported APIs.

**Follow-up: what does `next.handle(req)` do in a class interceptor?** Functional interceptors call `next(req)` instead. Both delegate to the next interceptor or backend. Consider whether a feature handles the final response or calls using the full `HttpEvent` stream. Never hard-code credentials or authorization decisions in a client interceptor: the server still checks access.

---

## Q7. How do you refresh a token without many login requests?

**30-second answer.** Use a single-flight refresh promise in the session/auth layer, not an independent refresh request in every interceptor. When a request receives 401, exempt auth endpoints, use the refresh promise already in progress if any, refresh and update tokens once, then retry the failed business request once with the new token. Serialize writes to refreshed credentials and invalidate stale holdover retries. Give up and clear session if refresh fails, avoiding an infinite refresh/retry loop.

```typescript
interface TokenResponse { accessToken: string }

interface RefreshDependencies {
  refreshHttp: { post<T>(url: string, body: null): Observable<T> };
  access: WritableSignal<string | null>;
}

function createSingleFlightRefresh({ refreshHttp, access }: RefreshDependencies) {
  let refreshing: Promise<string> | null = null;

  return function refresh(): Promise<string> {
    if (!refreshing) {
      refreshing = firstValueFrom(refreshHttp.post<TokenResponse>('/auth/refresh', null))
        .then(response => {
          access.set(response.accessToken);
          return response.accessToken;
        })
        .catch((error: unknown) => {
          access.set(null);
          throw error;
        })
        .finally(() => { refreshing = null; });
    }
    return refreshing.then(() => {
      const token = access();
      if (!token) throw new Error('Refresh completed without an access token');
      return token;
    });
  };
}
```

This factory is directly usable to back a service method. In production, give the refresh HTTP client a configuration that excludes the auth interceptor's normal retry path, so a failed refresh cannot re-enter the same interception loop. The shared `refreshing` promise gives parallel callers one request and one outcome.

**The interceptor's control flow.**

```mermaid
sequenceDiagram
    participant R1 as Request 1
    participant R2 as Request 2
    participant S as AuthSession (single-flight)
    participant API as Auth Server
    R1->>API: GET /orders (expired token)
    R2->>API: GET /profile (expired token)
    API-->>R1: 401 Unauthorized
    API-->>R2: 401 Unauthorized
    R1->>S: refresh() -> creates shared promise
    R2->>S: refresh() -> awaits same promise
    S->>API: POST /auth/refresh (bypassing auth retry)
    API-->>S: 200 OK (new accessToken)
    S-->>R1: resolves newToken
    S-->>R2: resolves newToken
    R1->>API: Retry GET /orders once (newToken)
    R2->>API: Retry GET /profile once (newToken)
```

```text
business request -> Authorization: old token
       |
  401 unauthorized
       |
  already retried once? -> fail / sign out; no endless refresh loop
       |
  session.refresh()
    first 401 -> acquire 1 promise -> POST /auth/refresh -> update access
    parallel 401 -> await same promise (no second refresh)
       |
  retry each failed request once with its cloned new authorization header
       |
  accepts new token -> deliver response
  refresh rejects -> no loop; clear session and route to sign-in
```

A separately configured `refreshHttp` can omit the auth interceptor to keep the refresh request out of the 401 path. Instead of carrying the retry marker in an untrusted server header, use a controlled internal mechanism or distinguish this case in client code. Clearing `this.refreshing` in `finally` means a later authentication event can attempt a new refresh after the failure is handled. The session service must create a fresh `refreshing` promise object for the next attempt; otherwise a rejected Promise would stay cached accidentally.

**Deep mechanics.** A browser refresh cookie can be HttpOnly so script cannot read it; that protects it from script theft but does not prevent XSS from making authenticated requests through the user's browser. Follow your chosen CSRF and SameSite design. Tokens held in memory reduce persistence but require recovery through the refresh flow on reload; persistent storage increases exposure and must be a deliberate security trade-off. Token storage is not a replacement for XSS prevention. With rotating refresh tokens, reuse detection on the server may revoke the token family: concurrent refresh calls using one old token can sign out the user. Single-flight client refresh is necessary even when credentials are stored correctly.

```typescript
const newToken = await session.refresh();
return next(req.clone({
  setHeaders: { Authorization: `Bearer ${newToken}` },
}));
```

Only the interceptor's retry-once predicate must prevent recursion. If the refreshed request also returns 401, reject that attempt; refreshing again without a new reason risks a loop. A rejected refresh must reject all waiting workflows rather than deadlock. Identity can change while requests are in flight; do not commit responses from the previous account into the new account's UI. Clear pending state on logout or account switch.

**Trap and production consequence.** Refresh on an authentication failure, not on arbitrary 403 authorization errors. A valid session without permission returns a denial the UI must explain. Cancellation and identity checks decide when a refresh in progress is no longer current. A server has to own access-token issuance, expiry, rotation, and reuse detection. CORS allow-lists, credential cookies, and CSRF policy are part of the same security boundary.

**Follow-up: can the retry be put in a global 401 interceptor?** Yes, through a shared auth service, with an exempt path, one retry, and fail-fast behavior. The coordination belongs there. Test two concurrent failures → one refresh → two succeeded retries; refresh failure → no loop; logout during refresh; and a 403 that must never prompt a refresh. The browser's role is not to enforce those rules alone.

---

## Q8. How do you choose state management for an Angular app?

**30-second answer.** Start with state at the closest owner: local component state, then an injected feature service for shared feature state, and an app-level store or library only for genuinely application-wide concerns. Signals are a good default for synchronous derived and mutable local state; RxJS fits streams, commands, concurrency, and coordination with async boundaries. A state library is useful for shared invariants, auditing, devtools, and team consistency—not as a default tax on every component.

```text
Remote server state          Local feature state          UI-only state
query, cache, invalidate    draft, filters, selection    focus, hover, animation
freshness and retry policy  orchestrate commands         transient notice

                     feature API and command interface
                                  |
                     shared app state only when needed
```

```typescript
import { computed, Injectable, signal } from '@angular/core';

interface CartItem { sku: string; quantity: number; unitCents: number }

@Injectable({ providedIn: 'root' })
export class CartStore {
  private readonly itemsState = signal<CartItem[]>([]);
  readonly items = this.itemsState.asReadonly();
  readonly count = computed(() => this.items().reduce((sum, item) => sum + item.quantity, 0));

  add(item: CartItem) {
    this.itemsState.update(items => {
      const existing = items.find(candidate => candidate.sku === item.sku);
      return existing
        ? items.map(candidate => candidate.sku === item.sku
            ? { ...candidate, quantity: candidate.quantity + item.quantity } : candidate)
        : [...items, item];
    });
  }
  clear() { this.itemsState.set([]); }
}
```

**Deep mechanics.** An as-readonly signal prevents consumers from assigning the store's state directly, while commands update the owning store. Computed count updates lazily when read. Larger applications may use entity collections and indexes, but an enormous global mutable store makes ownership unclear. Domain commands and immutable results can support auditability and logging without imperative updates crawling between unrelated stores. Server data has different concerns from local UI state: caching, staleness, deduplication, invalidation, retries, optimistic rollback, background refresh, and authorization scope. An API/data layer can own these policies; a signal-backed service can expose a convenient view state to components.

**Trap and production consequence.** Indiscriminately mirroring server data in signals, stores, and subjects creates multiple sources of truth. Choose one owner for each state. For an optimistic cart, return a rollback path on server error, reconcile with authoritative server totals and stock, and use an idempotency key for retrying submits. Features should reset or reload state on logout/account switch; a root service can otherwise retain another user's cached edits. An effect should not become a second imperative state machine behind the store.

**Follow-up: when do you promote state to global?** When independently mounted features observe the same state, navigation should preserve it, or cross-feature rules depend on it. Distinguish app-wide session state from feature state and short-lived drafts. A feature-scoped provider manages that feature's lifetime even when a store library is used. Zero shared ownership through “everyone import the same singleton” is not a sound substitute for meaningful boundaries.

**Follow-up: is NgRx needed for a few signals?** Usually not; a small feature store gives direct traceability. Ambiguous ownership or increasingly inconsistent events can shift to the chosen team convention, but migrations need domain boundaries and tests. Signal- and RxJS-backed patterns can use the same state model.

---

## Q9. How should an Angular feature become faster without breaking correctness?

**30-second answer.** First measure the actual cost: JavaScript main-thread work, network/startup, render, layout, or update loops. Then apply route/component code splitting where it makes sense, immutable data with stable tracked rows, OnPush with correct notification paths, computed values for repeated derivations, lazy media, and defer for non-critical interactive blocks. Avoid a checklist of expensive-looking tricks. Correctness includes first content, interactive feedback, security, and cached state.

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-report',
  template: `
    <h2>Usage</h2>
    <app-summary />
    @defer (on viewport) {
      <app-heavy-chart />
    } @placeholder {
      <p>Chart will appear when you scroll to it.</p>
    } @loading (minimum 200ms) {
      <p role="status">Loading chart…</p>
    }
  `,
})
export class Report {}
```

**Deep mechanics.** `@defer` can load deferred dependencies for an embedded view when a trigger occurs. A placeholder reserves an intentional content area, and a loading template provides explicit feedback. There is no need to use all three on every block. A skeleton without a real error/fallback state can be worse than showing the native content. Place meaningful content near the top; defer secondary or offscreen widgets rather than the user's first task. Use route-level lazy loading for destination pages that users may not visit. Tiny lazy modules may add overhead with no benefit; check the actual bundle graph.

```text
Initial request -> critical shell and route code -> render usable content
                                       |
                                       +-> user interactions remain responsive
                                       |
                                       +-> offscreen or secondary feature loads as needed
```

**Update work.** A component displaying a large table should track stable IDs, pass immutable rows, and avoid recomputing all items in template methods on each check. Use a computed collection if signals represent the filter and data, or an equivalent cached service stream, and confirm that inputs actually change only when the displayed row changes. OnPush avoids checking unrelated subtrees for notifications that don't change their input references. Calling `markForCheck` on every data tick can recreate the overhead you were trying to avoid. Large synchronous parsing should be benchmarked and moved to a worker if appropriate, with message-boundary validation and structured transfer decisions.

**Trap and production consequence.** Hydration needs server HTML and client data/state to match or be properly managed; do not eagerly run browser-only libraries during server rendering. Memory leaks from retained subscriptions, timers, overlays, or detached views make a page degrade after navigation. Tests and profiler traces must use a realistic large dataset and a production build. Separate framework overhead from network and third-party scripts before changing architecture. On slow devices, first-route JavaScript parsing and image/layout costs can dominate a single component-update profile.

**Follow-up: what would you measure after a change?** Which interaction got faster, whether it remained correct on low bandwidth/CPU, startup bundle and deferred chunk timing, list update duration, LCP and layout shift where applicable, and a repeatable manual flow. A browser's Long Animation Frames or Long Tasks entries can reveal blocking main-thread work. A low bundle size does not guarantee a low INP when product code or third-party scripts still block a click. See [performance and accessibility](./07-Performance-Security-and-Accessibility.md).

---

## Q10. What changes for SSR, hydration, and browser-only APIs?

**30-second answer.** Angular SSR renders a route to HTML on the server so initial content can arrive before the browser JavaScript is ready. Hydration reuses that rendered DOM and attaches client behavior. Server code has no browser DOM, window, or navigation APIs. Guard browser-only work with supported platform/injection APIs or render hooks; use `isPlatformBrowser` rather than referencing `window` at module scope, and transfer server data deliberately so the client resumes without repeating essential calls or creating mismatches.

```typescript
import { Component, PLATFORM_ID, inject } from '@angular/core';
import { isPlatformBrowser } from '@angular/common';

@Component({
  selector: 'app-saved-theme',
  template: `<p>Theme preferences are applied on this device.</p>`,
})
export class SavedTheme {
  private readonly browser = isPlatformBrowser(inject(PLATFORM_ID));

  apply(): void {
    if (!this.browser) return; // No window/document access during server rendering.
    // Apply an imperative browser-only preference here on a user action.
  }
}
```

**Deep mechanics.** SSR is a server deployment with network, CPU, cache, observability, and security concerns. Server-side route rendering and HTTP requests must not assume authenticated access exists where it would not exist in the browser. Transfer state can avoid duplicate work, but ensure it does not leak per-user data to shared caches and validate its freshness. Angular's hydration mismatch diagnostics identify differences between server-rendered and client state/template. Random numbers, times, locale differences, user data, or flag checks can diverge if generated on different sides. Deferring content or rendering it on a nonmatching branch can change the initial DOM. The old client-only escape hatch is not a free solution to a mismatch; it can lose hydration benefits.

**Trap and production consequence.** If HTML is server rendered, it is an attack surface: sanitize or escape appropriately and avoid trusting request data in template sinks. Don't put API secrets in components or transferred state just because code runs on a server. Caching rendered pages may expose personalized content unless the boundaries are separated. Browser-only code in an effect may run after initial render, but effects do not run on the server in the same way; guard it and inspect actual server-only and browser-only results. Remember CORS still applies in browsers even while server-side fetches follow different origin rules.

**Follow-up: does SSR make loading stop?** It may show content before hydration, but the page can become interactive later after script transfer/execution. A CLS-free-looking page and a good LCP do not prove INP will be acceptable. Measure initial render and subsequent responses separately. Try not to discard the visible server DOM while hydrating.

---

## Q11. How should Angular sanitization and security be used?

**30-second answer.** Angular escapes ordinary template interpolation as text by default. Security concerns appear when you bind DOM properties, raw HTML, URLs, style, or use `DomSanitizer` and template `innerHTML`. Prefer normal text bindings and safe URL construction. Do not use `bypassSecurityTrustHtml`, `bypassSecurityTrustScript`, or similar methods on untrusted content; a sanitizer bypass is a conscious trust decision that requires an audited narrow source. Server-side authorization remains mandatory.

```typescript
import { Component, inject } from '@angular/core';
import { DomSanitizer } from '@angular/platform-browser';

@Component({
  selector: 'app-user-note',
  template: `
    <p>{{ note }}</p>
    <a [href]="safePortalUrl">Open portal</a>
    <div [innerHTML]="safeNoteHtml"></div>
  `,
})
export class UserNote {
  note = 'Use <strong>this</strong> as text.'; // Shows literal angle brackets.
  private readonly sanitizer = inject(DomSanitizer);
  readonly safePortalUrl = this.sanitizer.bypassSecurityTrustUrl(
    'https://portal.example.com/account'); // Only a hard-coded trusted destination.
  readonly safeNoteHtml = this.sanitizer.sanitize(
    'html', 'Review <em>approved</em> request') ?? '';
}
```

**Deep mechanics.** Angular's sanitization depends on context; a URL can be safe in one position and unsafe in another. Binding `[innerHTML]` is not equivalent to interpolation. Browsers and frameworks remove or reject some unsafe content, but they do not make all application-specific markup safe: an apparently valid link or image can become a phishing vector, exfiltration request, or data exposure depending on what the field means. A sanitizer bypass permits dangerous schemes when misused and is never a generic helper for user-supplied links.

**Trap and production consequence.** Never use template bindings to hide server authorization: the client can be altered and requests can be replayed. Evaluate DOM-based XSS routes, including routing redirects and OAuth return URLs. Data from the API can still be harmful even if it comes from an apparently trusted internal service. Content Security Policy is defense in depth, not a substitute for safe construction. Never display raw errors containing tokens or stack traces. [Browser security](./07-Performance-Security-and-Accessibility.md) gives URL validation, CSP, CSRF, and accessibility details.

**Follow-up: can you trust DOM sanitization everywhere?** No. Context matters. A risky DOM sink should have a documented contract, tests with malicious payloads, and legitimate rendering tests. Prefer text. Implementing your own HTML sanitizer with regular expressions is not a sound replacement for a maintained, context-aware tool.

---

## Q12. How do you test Observable and HTTP behavior?

**30-second answer.** Test Observable streams deterministically with a controlled observable, completing/failing, cancellation, and virtual time for debounce/retry. Test HTTP through `HttpTestingController` when asserting request/mapping behavior. Better service or component tests assert rendered state, user actions, failure presentations, and cleanup, not only that internal methods ran. An HTTP test requires setting up `provideHttpClient(withInterceptors([...]))` before `provideHttpClientTesting()`.

```typescript
import { TestBed } from '@angular/core/testing';
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { OrdersApi } from './orders-api';

describe('OrdersApi', () => {
  function setup() {
    TestBed.configureTestingModule({
      providers: [OrdersApi, provideHttpClient(), provideHttpClientTesting()],
    });
    return {
      service: TestBed.inject(OrdersApi),
      http: TestBed.inject(HttpTestingController),
    };
  }

  it('maps an empty order list as success', () => {
    const { service, http } = setup();
    let result: unknown;
    service.list().subscribe(response => { result = response; });

    const request = http.expectOne('/api/orders');
    expect(request.request.method).toBe('GET');
    request.flush([]);

    expect(result).toEqual({ ok: true, data: [] });
    http.verify();
  });

  it('exposes an offline failure as a typed result', () => {
    const { service, http } = setup();
    let result: unknown;
    service.list().subscribe(response => { result = response; });

    // Useful simulation of a browser network failure: status 0.
    http.expectOne('/api/orders').error(new ProgressEvent('error'), { status: 0 });
    expect(result).toEqual(expect.objectContaining({ ok: false, kind: 'offline' }));
    http.verify();
  });
});
```

**Deep mechanics.** A controlled stream lets a test complete, error, replace an inner stream, or cancel it at an exact point. Use a deterministic scheduler for debounce, retries, and timers; the test helper choice belongs to the project's Angular and RxJS version. Verify behavior such as latest-result-wins, correct error badge, retry exhaustion, and canceled work rather than that an internal operator was called. For HTTP integration, include the interceptors under test in `provideHttpClient(withInterceptors(...))` before `provideHttpClientTesting()` so the test exercises the same chain. A test double can omit this when testing a pure mapping function or a component at an abstract service seam. Tests need independent setup and teardown. `http.verify()` belongs after assertions or in `afterEach` so a leftover request does not contaminate a later test. A single-result test may use `firstValueFrom`; collect emissions when the stream intentionally delivers many results. Be cautious about `fakeAsync` in a zoneless application—use the compatible async testing strategy and don't rely on Zone.js behavior accidentally.

**Trap and production consequence.** A test that only mocks a component's private state doesn't exercise the race that matters. Happy-path flushes hide unhandled errors, duplicate retries, canceled updates, and late responses. Add tests for a failed refresh, forbidden request, unexpected payload, and stale request where they change behavior. End-to-end checks should assert the key flows in the browser, not repeat every unit case.

---

## Chapter recap and interview delivery

1. Describe Observable output over time from the source through each operator, and state what errors/completion do.
2. For async screens, name the identity of the operation, its concurrency policy, and its policy after an error.
3. HTTP errors have no universal retry or retry text. Return typed outcomes, keep auth recovery in one coordinated layer, and never retry an ambiguous charge without an idempotency contract.
4. Signals are good for synchronous state and derivations; Observable streams are for eventful async work. Tests should assert failures and races.
5. Reduce code and update work from evidence; SSR helps initial content, not automatically interactivity or every interaction's speed.

Continue with [browser rendering and Web APIs](./06-Browser-HTML-CSS-and-Web-APIs.md), [performance, security, and accessibility](./07-Performance-Security-and-Accessibility.md), and the [quick reference](./QUICK-REFERENCE.md).
