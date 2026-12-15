# 01 · JavaScript Core and Runtime: Interview Deep Dive

> **Level:** Intermediate → Advanced  
> **Interview Frequency:** ★★★★★  
> **Prerequisites:** [Frontend master index](./README.md)  
> **Last Updated:** 2026

This chapter is for candidates who can write JavaScript but lose marks when an interviewer asks **why** a snippet behaves as it does. Learn the mechanism, predict the output before running it, and then connect the behavior to production code.

## How to use this chapter

- [Q1–Q2: execution, scope, and declarations](#q1-what-happens-when-javascript-executes-code)
- [Q3–Q4: closures and `this`](#q3-what-is-a-closure-and-when-can-it-retain-memory)
- [Q5–Q6: prototypes and coercion](#q5-how-do-prototypes-and-classes-really-work)
- [Q7–Q8: copying and modules](#q7-why-do-object-copies-share-state)

For every answer, use this order: **rule → mechanism → example → exception → production consequence**.

---

## Q1. What happens when JavaScript executes code?

**30-second answer.** JavaScript creates an execution context containing a lexical environment, variable environment, and the information needed to evaluate `this`. Declarations are instantiated before the body runs. Function code then executes one context at a time on a call stack. Lexical scope is decided by where code is written, not by where a function is called.

```mermaid
flowchart LR
    A["Source text"] --> B["Parse and compile"]
    B --> C["Create global context"]
    C --> D["Instantiate declarations"]
    D --> E["Execute statements"]
    E --> F["Push function context on call"]
    F --> G["Pop context on return"]
```

**Deep mechanics.** A lexical environment has an environment record (bindings) and an outer reference. Resolving `x` walks that outer chain. A function object retains its originating environment, which is why callbacks can still access outer variables after the outer call returns. The call stack controls execution; it does **not** control lexical name resolution.

```javascript
const label = 'global';

function outer() {
  const label = 'outer';
  function inner() {
    console.log(label);
  }
  return inner;
}

const fn = outer();
fn(); // "outer": inner's lexical parent is outer, not the caller.
```

Creation and execution are conceptual phases, not a promise that source is literally executed twice. Engines also parse lazily, optimize, and sometimes store variables in registers rather than materializing a naïve “scope object.” Those are implementation choices; lexical behavior remains specified.

**Trap and production consequence.** “Hoisted” does not mean every declaration is initialized to `undefined`. Function declarations, `var`, and lexical declarations have different initialization rules. Debugging becomes easier when you inspect the actual scope chain instead of assuming the caller supplies scope.

**Follow-up: does an arrow function create a scope?** It creates a function lexical environment for its parameters and body, but it does not create its own `this`, `arguments`, `super`, or `new.target` bindings. A plain block can also create a lexical scope for `let`, `const`, and class declarations.

---

## Q2. How do `var`, `let`, `const`, and the TDZ really differ?

**30-second answer.** `var` is function-scoped and initialized to `undefined` during context creation. `let` and `const` are block-scoped and their bindings are created uninitialized; accessing them between entering the block and evaluating their declaration throws because of the temporal dead zone (TDZ). `const` prevents rebinding, not mutation of the referenced value.

| Declaration | Scope | Initial state | Rebind | Typical loop capture |
|---|---|---|---|---|
| `var` | Function | `undefined` | Yes | One shared binding |
| `let` | Block | Uninitialized until declaration | Yes | Fresh per-iteration binding |
| `const` | Block | Uninitialized until declaration | No | Fresh per-iteration binding when declaration form permits |

```javascript
function demonstrate() {
  console.log(a); // undefined
  // console.log(b); // ReferenceError: b is in the TDZ
  var a = 1;
  let b = 2;
  const user = { name: 'Asha' };
  user.name = 'Ravi'; // Allowed: object mutation, not rebinding.
  // user = {};      // TypeError: assignment to a constant binding.
  return [a, b, user.name];
}
console.log(demonstrate()); // [1, 2, "Ravi"]
```

The TDZ is temporal, not merely “the lines above the declaration.” A function defined before a `let` declaration may reference that binding safely if it is **called after** initialization:

```javascript
const read = () => count;
const count = 10;
console.log(read()); // 10
```

**Per-iteration closure detail.** `for (let i = 0; ...)` creates a fresh binding for each iteration and copies the previous value forward during loop bookkeeping. Three scheduled callbacks therefore see `0, 1, 2`. A single `var i` binding normally leaves all three seeing `3`.

**Trap and production consequence.** Prefer `const` for bindings that should not change and `let` when reassignment expresses intent. Do not use `const` as an immutability guarantee: use `Object.freeze` only for shallow freezing, immutable update patterns, or a deliberately designed deep-immutability boundary.

**Follow-up: is `typeof value` always safe for an undeclared variable?** `typeof missing` returns `"undefined"` when no binding exists, but `typeof lexicalBinding` still throws if that binding exists and is in its TDZ.

---

## Q3. What is a closure, and when can it retain memory?

**30-second answer.** A closure is a function paired with the lexical environment in which it was created. It can access outer bindings even after the outer function returns. Closures enable private state and factories, but a long-lived closure can also keep referenced objects reachable and prevent garbage collection.

```mermaid
flowchart TD
    A["createCounter returns"] --> B["stack frame is popped"]
    C["increment function object"] --> D["retained lexical environment"]
    D --> E["count binding"]
    B --> F["no active createCounter frame"]
    C -. "closure reference" .-> D
```

```javascript
function createCounter(start = 0) {
  let count = start;
  return {
    increment() { return ++count; },
    reset() { count = start; },
  };
}

const counter = createCounter(10);
console.log(counter.increment()); // 11
console.log(counter.increment()); // 12
counter.reset();
console.log(counter.increment()); // 11
```

**Deep mechanics.** There is no publicly accessible `counter.count` property. Both methods share the same environment, so they observe the same `count` binding rather than snapshots of its value. Returning only one method would still preserve the state needed by that method.

A typical memory-retention bug looks like this:

```javascript
function subscribeToResize(cache) {
  const onResize = () => console.log(cache.lastUpdated);
  window.addEventListener('resize', onResize);
  return () => window.removeEventListener('resize', onResize);
}

const unsubscribe = subscribeToResize({ lastUpdated: Date.now() });
// On component destruction:
unsubscribe();
```

The listener list owns `onResize`; the listener's closure owns the required environment; that environment can retain `cache`. Removing the listener breaks the first strong-reference path. Merely removing a DOM node does not necessarily remove listeners registered on `window`, `document`, timers, sockets, or external stores.

**Trap and production consequence.** Do not say “every outer variable is always retained.” Engines can optimize unused bindings. Reason about reachability and actual references, then verify with heap snapshots and allocation timelines. Event listeners, intervals, promises that never settle, and detached DOM references are more actionable leak sources than the word “closure” alone.

**Follow-up: why can a loop produce different closure results with `let` and `var`?** `var` gives the callbacks one function-scoped binding. Per-iteration `let` bindings give each callback a different binding. An IIFE or passing the value as a timer argument can also capture a value explicitly.

---

## Q4. How is `this` determined?

**30-second answer.** For ordinary functions, `this` is primarily determined by the **call site**, not the function's declaration location. Method calls use the object before the dot; `call`, `apply`, and `bind` specify it; constructors supply a new instance; plain strict-mode calls use `undefined`. Arrow functions instead capture `this` lexically.

```text
Is it an arrow function?
  yes -> use this from the enclosing lexical context
  no  -> Was it called with new?             -> newly constructed object
         Was it called with call/apply/bind? -> supplied receiver
         Is there a base object (obj.fn())?  -> obj
         Otherwise                           -> undefined in strict mode
                                                global object in sloppy mode
```

```javascript
'use strict';

const user = {
  name: 'Asha',
  greet() { return this.name; },
};

const greet = user.greet;
console.log(user.greet());                 // "Asha"
console.log(greet.call({ name: 'Ravi' })); // "Ravi"
const bound = greet.bind({ name: 'Meera' });
console.log(bound());                      // "Meera"
// greet();                                // TypeError reading name of undefined
```

**Deep mechanics.** `user.greet()` and `greet()` are different reference forms even though they reach the same function. Assigning a method to a variable, passing it as a callback, or destructuring it loses the original receiver unless the receiver is supplied separately.

Arrow functions solve a different problem:

```javascript
// In the browser, this block demonstrates the callback behavior.
// In Node, supply a compatible EventTarget rather than unbounded global listeners.
class CounterButton {
  count = 0;

  attach(button) {
    // Replace this DOM target with a small EventTarget test double outside a browser.
    const target = button ?? new EventTarget();
    const onClick = () => { this.count += 1; };
    target.addEventListener('click', onClick);
    onClick(); // Simulates a delivered event; count is now 1.
    target.removeEventListener('click', onClick);
    return this.count;
  }
}
console.log(new CounterButton().attach()); // 1
```

If `button` is omitted, this example runs in Node with a tiny target double; in a real browser, `event` and the button lifecycle follow the event API described above.

The arrow captures the `attach` invocation's `this`. Using an ordinary function would require binding or storing the receiver. An arrow is not a universal replacement: object literal arrow methods cannot use the object as their own `this`, and arrows are not constructable.

**Trap and production consequence.** “Arrow functions have no `this`” is shorthand; more precisely, they have no **own** `this` binding. Also, DOM listener APIs and frameworks may deliberately set a callback receiver. Read the API contract instead of memorizing one output.

**Follow-up: can `bind` be undone by `call`?** No. A bound function has a fixed bound receiver for ordinary calls; `call` cannot replace it. `bind` also creates a new function, so storing that exact reference is necessary to remove an event listener later.

---

## Q5. How do prototypes and classes really work?

**30-second answer.** Ordinary JavaScript objects can inherit from another object through an internal prototype link. A missing property lookup walks that chain. Constructor functions conventionally set the new object's prototype to `Constructor.prototype`; ES classes provide clearer syntax over this same prototype mechanism.

```mermaid
flowchart BT
    A["asha object"] -->|"[[Prototype]]"| B["User.prototype"]
    B -->|"[[Prototype]]"| C["Object.prototype"]
    C --> D["null"]
    E["User function"] -->|"prototype property"| B
    B -->|"constructor"| E
```

```javascript
class User {
  constructor(name) {
    this.name = name; // Own data property.
  }

  greet() {           // Shared User.prototype method.
    return `Hello, ${this.name}`;
  }
}

const asha = new User('Asha');
console.log(asha.greet()); // "Hello, Asha"
console.log(Object.getPrototypeOf(asha) === User.prototype); // true
console.log(asha.hasOwnProperty('greet')); // false
```

**Deep mechanics.** Constructing `new User()` creates an object, links its prototype, runs the constructor with that object as `this`, and normally returns the new object. Property lookup finds `name` on the instance and `greet` on `User.prototype`. Assigning `asha.greet = ...` creates an own property that shadows the prototype method; it does not modify the shared method.

Class instance fields become own properties for every instance. Prototype methods are shared. `extends` establishes both the instance-prototype inheritance chain and a constructor inheritance chain for static members. Private `#fields` are real language-level private slots, unlike a property named `_secret`.

**Trap and production consequence.** Prefer `Object.create`, classes, and normal constructors over writing `__proto__` in hot paths. `Object.create(null)` is useful for dictionary objects without inherited keys, but then methods such as `hasOwnProperty` are absent; use `Object.hasOwn(dictionary, key)`.

**Follow-up: does a method retain the object from which it was found?** No. Prototype lookup finds a function value; the eventual receiver still follows the call-site rules from Q4. `const fn = asha.greet; fn()` loses `asha` just as it does for an own method.

---

## Q6. Why can `==` produce surprising results?

**30-second answer.** Loose equality performs type coercion when operand types differ, sometimes recursively converting objects to primitives. Strict equality does not coerce. Use `===` by default, make conversions explicit, and handle `NaN` deliberately because it is not equal to itself.

```javascript
console.log(0 === false);  // false: different types, no coercion
console.log(0 == false);   // true: false -> 0
console.log('' == false);  // true: both convert numerically to 0
console.log([] == false);  // true: [] -> '' -> 0 and false -> 0
console.log(null == undefined); // true: a special == rule
console.log(null === undefined); // false
console.log(NaN === NaN); // false
console.log(Number.isNaN(NaN)); // true
```

For `[] == false`, the important lesson is not to memorize a magic table. The array becomes a primitive string, the boolean becomes a number, and the remaining string-to-number comparison succeeds. Different object `valueOf` and `toString` methods can therefore affect loose comparisons.

```text
Prefer input boundary:
raw string -> validate shape -> explicit conversion -> validate finite/range -> compare with ===
```

**`Object.is` nuance.** `Object.is(NaN, NaN)` is `true`, while `Object.is(0, -0)` is `false`. Strict equality has the opposite answers in those two cases. `Object.is` is useful when those distinctions matter; it is not a general deep-equality operator.

**Trap and production consequence.** Truthiness is a separate operation. Empty arrays and objects are truthy even though some participate in surprising loose-equality conversions. Numeric input from query strings and forms should be converted with `Number`, then checked using `Number.isFinite`, rather than accepted through implicit coercion.

**Follow-up: is `==` ever acceptable?** Some teams intentionally use `value == null` to match both `null` and `undefined`. That can be a documented convention, but explicit `value === null || value === undefined` is clearer for readers and avoids expanding the habit to arbitrary values.

---

## Q7. Why do object copies share state?

**30-second answer.** Object variables hold references. Assignment copies only the reference; spread and `Object.assign` create a new outer object but reuse nested references. `structuredClone` handles many built-in values and cycles, but it is not a universal clone for functions, DOM nodes, or every application-specific object.

```javascript
const original = { profile: { city: 'Pune' }, tags: ['frontend'] };
const reference = original;
const shallow = { ...original };

reference.profile.city = 'Mumbai';
console.log(original.profile.city); // "Mumbai": same object

shallow.profile.city = 'Delhi';
console.log(original.profile.city); // "Delhi": nested profile is shared
console.log(shallow.tags === original.tags); // true

const deep = structuredClone(original);
deep.profile.city = 'Chennai';
console.log(original.profile.city); // "Delhi": independent nested object
```

**Deep mechanics.** A spread copies own enumerable string and symbol properties at one level. Getters are evaluated and setters/property descriptors are not reproduced. JSON serialization is not a general deep-clone solution: cycles and `BigInt` throw, `Date` becomes a string, `undefined` object properties disappear, and non-finite numbers become `null`.

`structuredClone` supports cycles and many platform data types such as `Date`, `Map`, `Set`, `ArrayBuffer`, and typed arrays. It throws a `DataCloneError` for values such as functions and has platform-specific restrictions. It also does not preserve an arbitrary class instance's methods and prototype semantics as a normal application copy would require.

```text
Choose by contract, not by fashion:
same value              -> assignment
independent outer layer -> spread / Object.assign
supported data graph    -> structuredClone
domain object           -> explicit domain copy or serialization method
immutable update        -> copy only branches that change
```

**Trap and production consequence.** Deep-cloning large state on every interaction wastes CPU and memory. Immutable updates normally copy the changed branch and reuse untouched branches intentionally. Shared references are a performance benefit when ownership and mutation rules are clear.

**Follow-up: does `Object.freeze` solve nested mutation?** No. It is shallow. Nested objects remain mutable unless separately frozen, and freezing is different from copying. It can help enforce ownership during development but does not replace immutable data-flow design.

---

## Q8. How do ES modules behave, and why do they matter for interviews?

**30-second answer.** ES modules have static import/export structure, their own top-level scope, strict mode, and live bindings between exporters and importers. Static structure helps tooling perform tree shaking and dependency analysis. Dynamic `import()` loads a module asynchronously and enables route-level or feature-level code splitting.

```mermaid
flowchart LR
    A["entry.js"] --> B["user-panel.js"]
    A --> C["format.js"]
    B --> C
    D["import() boundary"] --> E["separate lazy chunk"]
    A --> D
```

```javascript
// File 1: counter.js
export let count = 0;
export function increment() { count += 1; }

// File 2: main.js
import {
  count as currentCount,
  increment as incrementCounter,
} from './counter.js';
console.log(currentCount); // 0
incrementCounter();
console.log(currentCount); // 1: named imports are live bindings
```

**Deep mechanics.** `import { count }` does not create a mutable local copy that can be assigned. It references the exporter's binding; only the exporting module can change it. Module evaluation occurs once per resolved module instance in the module map, so two imports of the same URL share module state.

CommonJS uses `require`/`module.exports`, different loading and wrapping semantics, and different interoperability behavior. “CommonJS is always copied and ESM is always live” is too simplistic for complicated transpiler interop, so interviews should distinguish native semantics from bundler output.

Circular dependencies can observe bindings before initialization. The fix is usually to remove the cycle, move shared code into a third module, or defer access until after initialization—not to rely on a particular output from a fragile cycle.

**Trap and production consequence.** Tree shaking removes unused exports only when tooling can prove they are unused and side-effect-free. A top-level side effect still matters. Dynamic import creates a network and failure boundary: show loading and error states, prefetch intentionally, and do not split tiny modules so aggressively that request overhead dominates.

**Follow-up: are browser modules deferred?** Classic scripts without `async` or `defer` block parsing; module scripts are deferred by default. The browser still needs to fetch their static dependency graph before evaluation. See [browser rendering](./06-Browser-HTML-CSS-and-Web-APIs.md) and [async JavaScript](./02-Async-JavaScript-and-Coding.md).

---

## Chapter recap and rapid-fire checks

- Execution contexts manage calls; lexical environments resolve names; closures retain lexical bindings.
- `const` fixes a binding, not the deep contents of its value.
- `this` is call-site dependent for ordinary functions and lexical for arrows.
- Classes organize prototype-based objects; they do not replace prototypes with Java-style classes.
- Strict equality, explicit conversion, and deliberate `NaN` handling prevent coercion surprises.
- Copy depth and ownership are separate decisions. Measure before deep-cloning application state.
- ES modules provide scoped, analyzable dependencies and natural code-splitting boundaries.

**Can you answer without notes?** Predict a nested closure's output; explain a lost callback receiver; draw a prototype chain; trace `[] == false`; identify which nested references survive a spread; explain why a dynamic import needs an error state. If any step feels memorized rather than derived, revisit that question before your interview.
