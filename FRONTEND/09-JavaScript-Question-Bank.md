# 09 · JavaScript Interview Question Bank: 20 High-Yield Answers

> **Level:** Intermediate → Senior  
> **Interview Frequency:** ★★★★★  
> **Prerequisites:** [JavaScript core and runtime](./01-JavaScript-Core-and-Runtime.md), [Async JavaScript and coding](./02-Async-JavaScript-and-Coding.md)  
> **Last Updated:** 2026

This bank contains **20 additional JavaScript questions** that interviewers use to separate people who memorized definitions from people who can predict behavior and write reliable code. It deliberately avoids repeating the 16 JavaScript deep dives in Chapters 01–02: those chapters cover execution context, closures, `this`, prototypes, coercion, copying, ES modules, the event loop, Promises, `async/await`, cancellation, and retry. Use this chapter for rapid-fire recall, coding rounds, and follow-up depth.

## How to answer these questions

Use the same structure every time:

1. **Rule** — one or two sentences with the exact invariant.
2. **Mechanism** — what the engine or runtime actually does.
3. **Example** — predict the output before reading the explanation.
4. **Boundary** — edge case, version, or performance limit.
5. **Production consequence** — the bug this prevents or the trade-off you accept.

## Interview map

- [Q1–Q5: declaration mechanics, values, and function behavior](#q1-what-is-hoisting-and-how-do-function-forms-differ)
- [Q6–Q10: objects, iteration, arrays, and functional utilities](#q6-how-do-property-descriptors-getters-and-object-freezing-work)
- [Q11–Q15: coding utilities and serialization](#q11-how-do-you-implement-currying-and-partial-application)
- [Q16–Q20: errors, modules, iteration, operators, and symbols](#q16-how-do-you-handle-errors-and-async-failures-properly)

---

## Q1. What is hoisting, and how do function forms differ?

**30-second answer.** Before executing a scope, JavaScript instantiates its declarations. Function declarations are initialized and callable; `var` bindings exist with value `undefined`; `let`, `const`, and `class` bindings exist but stay uninitialized in the temporal dead zone (TDZ) until their declaration executes. Function expressions and arrow functions are values assigned to variables, so they follow that variable's binding rules.

```javascript
console.log(fn()); // "declared"

function fn() {
  return 'declared';
}

console.log(expr); // undefined
var expr = function () {
  return 'expression';
};

try {
  console.log(count);
} catch (error) {
  console.log(error.name); // ReferenceError (TDZ)
}
let count = 1;

class User {}
// new User(); before the class declaration -> ReferenceError (TDZ)
```

**Deep mechanics.** The engine does not physically move source lines upward. During scope instantiation it creates bindings and gives each declaration its initial state. Function declarations are initialized immediately. `let`, `const`, and `class` bindings are created uninitialized; any read or write before evaluation throws `ReferenceError`, even `typeof`. The TDZ is temporal: a function defined before a `let` is safe if called after initialization.

```javascript
const read = () => value;
const value = 42;
console.log(read()); // 42
```

Block-level function declarations are block-scoped in strict mode and modern engines; do not rely on sloppy-mode compatibility behavior. Named function expressions create an inner name that is read-only inside the function and not visible outside.

```javascript
const factorial = function fact(n) {
  return n <= 1 ? 1 : n * fact(n - 1);
};
console.log(factorial(5)); // 120
// fact(5); // ReferenceError: fact is not defined
```

**Trap and production consequence.** Avoid using a value before its declaration just because it happens to work for `var`: the value is `undefined`, not initialized. `typeof someLet` still throws when `someLet` is in its TDZ, so `typeof` is not a universal safe guard. Write declarations near first use, prefer `const`, and let lint rules catch use-before-define.

**Follow-up: is a function declaration hoisted above a `let` in the same scope?** No. A function declaration creates its own binding; a conflicting `let` in the same scope is a syntax error, and in nested scopes the nearest lexical binding wins.

---

## Q2. Are objects passed by reference or by value?

**30-second answer.** JavaScript is always **pass-by-value**. For objects, the value copied into the parameter is a reference to the same object. A function can mutate that shared object, but reassigning the parameter only changes the local copy of the reference. `const` prevents rebinding a variable; it does not make an object immutable.

```javascript
function reassign(user) {
  user = { name: 'Ravi' };
}

function mutate(user) {
  user.name = 'Ravi';
}

const user = { name: 'Asha', roles: ['viewer'] };

reassign(user);
console.log(user.name); // "Asha"

mutate(user);
console.log(user.name); // "Ravi"

user.roles.push('editor'); // Allowed: mutating the referenced array.
console.log(user.roles); // ["viewer", "editor"]
// user = {}; // TypeError: Assignment to constant variable.
```

**Deep mechanics.** Primitives (`string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, `null`) copy their value directly. Objects, arrays, functions, `Map`, `Set`, and so on are reference values: the variable stores a reference, and the reference is copied on assignment or argument passing. Equality `===` for objects checks reference identity, not deep structural equality.

```javascript
console.log({} === {}); // false — distinct objects
console.log({ a: 1 } === { a: 1 }); // false
console.log(NaN === NaN); // false
console.log(Object.is(NaN, NaN)); // true
console.log(0 === -0, Object.is(0, -0)); // true false
```

**Trap and production consequence.** A function receiving a large object can unexpectedly mutate the caller's state, causing action-at-a-distance bugs. Copy at boundaries when ownership changes (`structuredClone` for cloneable data, spread only for one shallow layer), or treat inputs as immutable. Conversely, avoid expensive defensive clones on every render for huge structures; define ownership and mutation rules instead.

**Follow-up: can you swap two objects through a function?** Not by reassigning parameters, because the function only has local copies of the references. Return the new values and assign them at the call site, or mutate a shared container deliberately.

---

## Q3. What is the difference between `call`, `apply`, and `bind`? Can you implement `bind`?

**30-second answer.** `call` and `apply` invoke a function immediately with an explicit `this` value; `call` takes arguments individually and `apply` takes an array-like list. `bind` does not invoke the function — it returns a new function with a fixed `this` and optional preset arguments. A bound function used with `new` ignores the bound `this` and constructs an instance of the target.

```javascript
function introduce(greeting, punctuation) {
  return `${greeting}, ${this.name}${punctuation}`;
}

const asha = { name: 'Asha' };

console.log(introduce.call(asha, 'Hello', '!')); // "Hello, Asha!"
console.log(introduce.apply(asha, ['Hi', '.'])); // "Hi, Asha."

const bound = introduce.bind(asha, 'Hey');
console.log(bound('?')); // "Hey, Asha?"
console.log(bound.length); // 1 — remaining declared parameters
```

`bound.length` is the number of remaining declared parameters (the example function has length 2 and one argument pre-bound, so native `bind` returns length 1). Do not rely on function `.length` for application logic; it excludes default and rest parameters.

**Simplified `bind` implementation.**

```javascript
Function.prototype.myBind = function (context, ...presetArgs) {
  const target = this;
  if (typeof target !== 'function') {
    throw new TypeError('Bind must be called on a function');
  }

  function Bound(...laterArgs) {
    const receiver = new.target ? this : context;
    return target.apply(receiver, [...presetArgs, ...laterArgs]);
  }

  if (target.prototype) {
    Bound.prototype = Object.create(target.prototype);
  }
  return Bound;
};

function Person(name) {
  this.name = name;
}
Person.prototype.greet = function () {
  return `Hi ${this.name}`;
};

const BoundPerson = Person.myBind({ name: 'ignored' }, 'Asha');
const person = new BoundPerson();
console.log(person.name); // "Asha"
console.log(person instanceof Person); // true
console.log(person.greet()); // "Hi Asha"
```

**Deep mechanics.** `call` and `apply` are borrowed-method tools: `Array.prototype.slice.call(arguments)` worked before rest parameters; `Math.max.apply(null, numbers)` spreads an array. Arrow functions ignore `call`/`apply`/`bind` for `this` because they do not have their own `this`. Bound functions cannot be re-bound for `this` by another `bind`, though constructor calls still work. The simplified polyfill above approximates prototype linking; native `bind` also handles constructibility checks and built-in edge cases exactly.

**Trap and production consequence.** Passing `obj.method` as a callback loses `obj`; bind it once, wrap it in an arrow at the call site, or pass a stable bound reference. For `removeEventListener`, the listener passed to `removeEventListener` must be the same function reference that was added. Do not bind inside render or event registration repeatedly if cleanup needs the original reference.

**Follow-up: why does `obj.method.call(null)` sometimes see the global object?** Sloppy-mode functions get the global object when `this` is `null` or `undefined`; strict-mode functions keep `undefined`. Modules and class bodies are strict, so modern code usually gets `undefined`.

---

## Q4. How do arrow functions differ from normal functions?

**30-second answer.** Arrow functions are lexical for `this`, `arguments`, `super`, and `new.target`; they cannot be used as constructors, do not have a `prototype` property, and cannot be generators. Normal functions get their own `this` from the call site and have their own `arguments` and `prototype`. Arrow functions are best for callbacks that should inherit the surrounding `this`, not for object methods or constructors.

```javascript
const team = {
  name: 'Core',
  members: ['Asha', 'Ravi'],
  print() {
    this.members.forEach(member => {
      console.log(`${this.name}: ${member}`); // Arrow captures print's this.
    });
  },
};

team.print();
// "Core: Asha"
// "Core: Ravi"
```

The same callback written as `function (member) { ... }` has its own `this` (undefined in strict mode, global object in sloppy mode), so `this.name` is usually wrong.

```javascript
const laptop = {
  brand: 'Atlas',
  // Arrow does not receive laptop as this.
  broken() {
    const arrow = () => this.brand;
    return arrow();
  },
};

console.log(laptop.broken()); // "Atlas" because arrow is inside a method.
// const broken = laptop.broken; broken(); // TypeError/undefined depending on strictness.

const topLevelArrow = () => typeof this;
console.log(topLevelArrow()); // "undefined" in an ES module / strict script top level

function showArgs() {
  const arrow = () => arguments.length;
  return arrow();
}
console.log(showArgs(1, 2, 3)); // 3 (lexical arguments)

// new (() => {}) // TypeError: arrow is not a constructor
```

**Deep mechanics.** Arrow functions still create a lexical environment for their own parameters and body; they simply do not bind their own `this`, `arguments`, `super`, or `new.target`. They have no `prototype` property, so `new` fails. They are not hoisted as declarations; assign them with `const` and respect TDZ. `call`/`apply`/`bind` cannot override arrow `this`.

**Trap and production consequence.** Do not define a method as `greet: () => this.name` and expect the object to be `this`; the arrow captures the enclosing scope instead. Arrow functions are convenient in callbacks, but avoid nesting many levels where `this` becomes hard to reason about. For functions that need dynamic `this`, use method syntax or a normal function.

**Follow-up: can an arrow function be a generator?** No. Generator syntax requires `function*`, and arrow functions cannot be generators. Use a method or function declaration for lazy iteration.

---

## Q5. How do `new`, prototypes, and `instanceof` work? Can you implement them?

**30-second answer.** Every function has a `prototype` object; instances created with `new` get that object as their internal `[[Prototype]]` (`Object.getPrototypeOf(instance) === Ctor.prototype`). Property lookup walks this prototype chain until it finds a property or reaches `null`. `instanceof` checks whether `Ctor.prototype` appears in the object's prototype chain.

```javascript
function Person(name) {
  this.name = name;
}
Person.prototype.greet = function () {
  return `Hi ${this.name}`;
};

const person = new Person('Asha');
console.log(person.name); // "Asha" (own property)
console.log(person.greet()); // "Hi Asha" (inherited method)
console.log(Object.getPrototypeOf(person) === Person.prototype); // true
console.log(Person.prototype.constructor === Person); // true
console.log(Object.getPrototypeOf(Person.prototype) === Object.prototype); // true
console.log(Object.getPrototypeOf(Object.prototype)); // null
```

`new Ctor(...args)` conceptually:

1. Create a new object whose `[[Prototype]]` is `Ctor.prototype`.
2. Call `Ctor` with that object as `this`.
3. If the constructor returns an object or function, use that return value; otherwise return the created object.

**Manual `new` and `instanceof`.**

```javascript
function myNew(Ctor, ...args) {
  if (typeof Ctor !== 'function') {
    throw new TypeError('Ctor is not a constructor');
  }
  const instance = Object.create(Ctor.prototype);
  const result = Ctor.apply(instance, args);
  return result !== null &&
    (typeof result === 'object' || typeof result === 'function')
    ? result
    : instance;
}

function myInstanceof(value, Ctor) {
  if (value === null || value === undefined) return false;
  if (typeof value !== 'object' && typeof value !== 'function') return false;
  const target = Ctor.prototype;
  let proto = Object.getPrototypeOf(value);
  while (proto !== null) {
    if (proto === target) return true;
    proto = Object.getPrototypeOf(proto);
  }
  return false;
}

const asha = myNew(Person, 'Asha');
console.log(asha.greet()); // "Hi Asha"
console.log(myInstanceof(asha, Person)); // true
console.log(myInstanceof(asha, Object)); // true
```

**Deep mechanics.** Classes are mostly sugar over this model: methods are placed on `Class.prototype`, class fields are own properties per instance, and class constructors must be called with `new` (calling without `new` throws `TypeError`). `Object.create(null)` creates an object with no prototype, so it lacks `hasOwnProperty` and `toString`. `instanceof` is customizable through `Symbol.hasInstance`, and fails across realms (for example, arrays from an iframe have a different `Array.prototype`; use `Array.isArray`).

**Trap and production consequence.** Prefer `Object.getPrototypeOf`/`Object.setPrototypeOf` over mutating `__proto__`, and avoid changing prototypes in hot paths because it deoptimizes objects. Do not confuse a function's `prototype` property with an instance's prototype link. In modern code, classes and composition usually beat manual prototype wiring; understand the model for debugging and interviews.

**Follow-up: what happens if a constructor returns a primitive?** `new` ignores the primitive and returns the created instance. If it returns an object or function, that object replaces the instance.

---

## Q6. How do property descriptors, getters, and object freezing work?

**30-second answer.** Every object property has a descriptor: data properties have `value` and `writable`; accessor properties have `get` and `set`; both have `enumerable` and `configurable`. Object literal properties default to all flags `true`, while `Object.defineProperty` defaults missing flags to `false`. `Object.freeze` is shallow: it prevents adding properties and makes existing own properties non-writable/non-configurable, but nested objects are still mutable.

```javascript
const counter = {
  _value: 0,
  get value() {
    return this._value;
  },
  set value(next) {
    if (!Number.isInteger(next) || next < 0) {
      throw new RangeError('value must be a non-negative integer');
    }
    this._value = next;
  },
};
counter.value = 5;
console.log(counter.value); // 5

const hidden = {};
Object.defineProperty(hidden, 'id', { value: 7 });
console.log(hidden.id); // 7
hidden.id = 99; // No effect in sloppy mode; throws in strict mode.
console.log(Object.keys(hidden)); // []
console.log(Object.getOwnPropertyDescriptor(hidden, 'id'));
// { value: 7, writable: false, enumerable: false, configurable: false }

const config = Object.freeze({ flags: { beta: false } });
config.flags.beta = true; // Allowed: freeze is shallow.
console.log(config.flags.beta); // true
// config.flags = {}; // TypeError (in strict mode) because property is read-only.
```

| Operation | Add properties | Delete / reconfigure | Change existing values |
|---|---|---|---|
| `preventExtensions(obj)` | No | Yes (existing) | Yes |
| `seal(obj)` | No | No | Yes for writable data properties |
| `freeze(obj)` | No | No | No for existing data properties |

Accessor properties can still have effects even when frozen; a frozen object with a getter returning mutable state is not deeply immutable. `Object.defineProperty` also lets you create non-enumerable methods, read-only constants, or getters on prototypes. `Object.create(proto, descriptors)` combines prototype creation with descriptors.

**Trap and production consequence.** Getters should be cheap and side-effect free; hidden I/O or mutation inside a getter makes debugging and change tracking unpredictable. `JSON.stringify` invokes enumerable getters and omits non-enumerable properties. `Object.freeze` does not guarantee immutability unless you freeze recursively or use an immutable state library; it also does not stop mutation through a different reference to a nested object.

**Follow-up: what happens if an accessor descriptor also includes `writable` or `value`?** `Object.defineProperty` throws `TypeError`: a property is either a data descriptor or an accessor descriptor, not both.

---

## Q7. What are iterables, iterators, generators, and async generators?

**30-second answer.** An **iterable** implements `[Symbol.iterator]()` and returns an **iterator** with `next()` returning `{ value, done }`. `for...of`, spread, array destructuring, and `Map`/`Set` constructors consume iterables. A **generator** is a function that produces a lazy iterator; execution pauses at each `yield` and resumes on `next()`. An **async generator** combines `yield` with `await` and is consumed with `for await...of`.

```javascript
const range = {
  from: 1,
  to: 3,
  [Symbol.iterator]() {
    let current = this.from;
    const last = this.to;
    return {
      next() {
        if (current <= last) {
          return { value: current++, done: false };
        }
        return { value: undefined, done: true };
      },
      return() {
        console.log('iterator closed');
        return { value: undefined, done: true };
      },
    };
  },
};

console.log([...range]); // [1, 2, 3]
for (const value of range) {
  if (value === 2) break; // Calls iterator.return() -> "iterator closed"
  console.log(value); // 1
}
```

**Generators.**

```javascript
function* ids() {
  let id = 0;
  try {
    while (true) {
      yield ++id;
    }
  } finally {
    console.log('cleanup');
  }
}

const sequence = ids();
console.log(sequence.next().value); // 1
console.log(sequence.next().value); // 2
console.log(sequence.return().value); // undefined; logs "cleanup"
// sequence.next(); // { value: undefined, done: true }

function* inner() {
  yield 'a';
  yield 'b';
}
function* outer() {
  yield 1;
  yield* inner(); // Delegates iteration.
  yield 2;
}
console.log([...outer()]); // [1, "a", "b", 2]

function* conversation() {
  const answer = yield 'ready';
  console.log('received', answer);
}
const chat = conversation();
chat.next(); // { value: "ready", done: false }
chat.next('yes'); // logs "received yes"; { value: undefined, done: true }
```

**Async generators.**

```javascript
async function* pages(baseUrl) {
  let url = baseUrl;
  while (url) {
    const response = await fetch(url);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const payload = await response.json();
    for (const item of payload.items) yield item;
    url = payload.nextUrl;
  }
}

async function loadAll() {
  for await (const item of pages('/api/items')) {
    console.log(item);
  }
}
```

**Deep mechanics.** A generator object is both an iterator and an iterable: its `[Symbol.iterator]()` returns itself. Calling `.next(value)` sends a value back into the paused `yield` expression; `throw(error)` injects an exception at the pause point; `return()` triggers `finally` cleanup. Because generators are lazy, you can model infinite sequences without allocating the whole result. Strings are iterable by Unicode code points, so `[..."😀"]` has length 1 even though `"😀".length` is 2.

**Trap and production consequence.** `for...of` over a plain object throws unless it defines `[Symbol.iterator]`; use `Object.entries(obj)` or `for...in` with own-property checks depending on the need. Always clean up external resources in `finally` because a consumer can abandon a generator early. Generator functions should not hold unbounded state; a generator that never finishes still needs cancellation from the consumer.

**Follow-up: why can you iterate a generator only once?** The generator object represents one suspended execution. After it returns or throws, its state is completed. Call the generator function again to create a fresh iterator.

---

## Q8. When should you use `Map`/`Set` versus objects/arrays, and what are `WeakMap`/`WeakSet` for?

**30-second answer.** Use a `Map` when keys are dynamic, non-string, or frequently inserted/deleted, or when you need insertion order and `.size`; use a plain object for record-shaped data with fixed property names, JSON serialization, and property access syntax. `Set` stores unique values; arrays preserve order and duplicates. `WeakMap`/`WeakSet` hold **weak** references to object keys, making them useful for metadata or caches that should not keep objects alive — but they are not iterable and garbage collection is not deterministic.

```javascript
const byId = new Map();
const asha = { id: 1, name: 'Asha' };
const ravi = { id: 2, name: 'Ravi' };

byId.set(asha, { active: true });
byId.set(ravi, { active: false });
console.log(byId.get(asha)); // { active: true }
console.log(byId.has({ id: 1, name: 'Asha' })); // false (different object identity)
console.log(byId.size); // 2

const roles = new Set(['viewer', 'editor']);
roles.add('viewer');
console.log(roles.size); // 2
console.log([...roles]); // ["viewer", "editor"]
```

**WeakMap metadata and cache.**

```javascript
const metadata = new WeakMap();

function attach(el, data) {
  metadata.set(el, data);
}
function read(el) {
  return metadata.get(el);
}

const node = document.createElement('div');
attach(node, { clicks: 0 });
console.log(read(node)); // { clicks: 0 }
// When node is no longer reachable elsewhere, its WeakMap entry can be collected.

// WeakSet for membership without retention.
const visited = new WeakSet();
function visit(object) {
  if (visited.has(object)) return;
  visited.add(object);
}
```

**Deep mechanics.**

- `Map` keys can be any value, including functions, `NaN`, and objects; key equality uses SameValueZero (so `NaN` matches `NaN`, and `+0` equals `-0`). Insertion order is preserved. `Map` is useful for LRU caches and frequent `delete`.
- `Object` keys are strings or symbols; integer-like keys are enumerated first in ascending order, then string keys in insertion order, then symbols. Objects inherit from `Object.prototype` unless created with `Object.create(null)`, so `__proto__`/`constructor` keys need care.
- `Set` prevents duplicates by SameValueZero; `WeakSet` only accepts non-primitive keys and never prevents key collection.
- `WeakMap` is not enumerable and has no `size`; it is for private data, DOM-node metadata, and weakly held caches. `WeakRef`/`FinalizationRegistry` exist for advanced memory-sensitive use, but callbacks are nondeterministic and must not drive business logic.

**Trap and production consequence.** `JSON.stringify(new Map())` produces `{}` and `JSON.stringify(new Set())` produces `{}`; you need a custom serializer or `Object.fromEntries(map)` for string-key maps. A `WeakMap` only collects a value if nothing else strongly references it; if the value closes over the key, the entry can stay alive. For bounded caches, combine a `Map` or `WeakMap` with an eviction policy (TTL/LRU) because weak references are not a size limit.

**Follow-up: how do you make a `Map` look like an object for form state?** Use `Object.fromEntries(map)` when keys are strings and JSON compatibility matters, and keep the `Map` only if you need non-string key identity or ordered iteration.

---

## Q9. Which array methods mutate, how do sparse arrays behave, and how do you sort safely?

**30-second answer.** Methods like `push`, `pop`, `splice`, `sort`, `reverse`, `fill`, and `copyWithin` mutate the array and return the array or an element. Methods like `slice`, `concat`, `map`, `filter`, `reduce`, `flat`, and `find` return new arrays or values. ES2023 added non-mutating copies such as `toSorted`, `toReversed`, `toSpliced`, and `with`. Remember: default `sort()` converts values to strings, sparse holes are skipped by many callbacks, and `reduce()` on an empty array without an initial value throws.

```javascript
const numbers = [10, 2, 1];
console.log(numbers.sort()); // [1, 10, 2] (lexicographic string order)
console.log(numbers); // [1, 10, 2] (mutated)

const scores = [10, 2, 1];
const ascending = scores.toSorted((a, b) => a - b); // ES2023; check environment support.
console.log(ascending); // [1, 2, 10]
console.log(scores); // [10, 2, 1]

const sparse = [1, , 3];
console.log(sparse.length); // 3
console.log(sparse.map(x => x * 2)); // [2, <1 empty item>, 6] — callback skipped for the hole
console.log([...sparse]); // [1, undefined, 3] — spread reads the missing index as undefined
sparse.forEach((value, index) => console.log(index, value)); // 0 1; 2 3 (hole skipped)

const total = [1, 2, 3].reduce((sum, value) => sum + value, 0);
console.log(total); // 6
// [].reduce((a, b) => a + b); // TypeError: Reduce of empty array with no initial value
```

**Grouping without mutation.**

```javascript
const users = [
  { id: 1, role: 'admin' },
  { id: 2, role: 'editor' },
  { id: 3, role: 'admin' },
];

const byRole = users.reduce((groups, user) => {
  (groups[user.role] ??= []).push(user);
  return groups;
}, Object.create(null));

console.log(byRole.admin.map(user => user.id)); // [1, 3]
```

**Deep mechanics.**

| Category | Methods |
|---|---|
| Mutating | `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`, `fill`, `copyWithin` |
| Non-mutating | `slice`, `concat`, `map`, `filter`, `flat`, `flatMap`, `reduce`, `find`, `some`, `every` |
| Copy-on-write (ES2023) | `toSorted`, `toReversed`, `toSpliced`, `with` |

`sort` is stable in modern JavaScript (ES2019+), meaning equal elements keep their relative order. The comparator must return a negative number, zero, or a positive number; returning a boolean is wrong. `map`/`forEach`/`filter` skip holes, while `for...of`, spread, and `Array.from` treat holes as `undefined`. `forEach` cannot be stopped with `break`; use `for...of`, `some`, `every`, or `find` when early exit matters.

**Trap and production consequence.** `sort()` on numbers without a comparator is a classic production bug. Mutating an array inside a framework that compares references (`OnPush`, `React.memo`, signal equality) may not trigger an update; create a new array with `toSorted`, `map`, or spread. Do not use `for...in` on arrays: it enumerates inherited and non-index properties, not just elements.

**Follow-up: how do you copy an array without sharing nested objects?** `slice()` and spread copy the outer array only. Use `structuredClone` for cloneable nested data, or map and clone the nested values you own.

---

## Q10. Implement `Array.prototype.reduce` from scratch. What edge cases matter?

**30-second answer.** `reduce` visits each present element left-to-right, threading an accumulator through the callback `(accumulator, currentValue, index, array)`. If an initial value is not supplied, the first present element becomes the accumulator and iteration starts after it; an empty array without an initial value throws `TypeError`. Sparse holes are skipped.

```javascript
'use strict';

Array.prototype.myReduce = function (callback, initialValue) {
  if (this == null) {
    throw new TypeError('myReduce called on null or undefined');
  }
  if (typeof callback !== 'function') {
    throw new TypeError(`${String(callback)} is not a function`);
  }

  const arrayLike = Object(this);
  const length = Math.min(
    Math.max(Math.floor(Number(arrayLike.length)) || 0, 0),
    Number.MAX_SAFE_INTEGER,
  );

  let index = 0;
  let accumulator;
  const hasInitial = arguments.length >= 2;

  if (hasInitial) {
    accumulator = initialValue;
  } else {
    while (index < length && !(index in arrayLike)) index += 1;
    if (index >= length) {
      throw new TypeError('Reduce of empty array with no initial value');
    }
    accumulator = arrayLike[index];
    index += 1;
  }

  for (; index < length; index += 1) {
    if (index in arrayLike) {
      accumulator = callback(accumulator, arrayLike[index], index, arrayLike);
    }
  }

  return accumulator;
};

console.log([1, 2, 3].myReduce((sum, n) => sum + n, 0)); // 6
console.log([1, 2, 3].myReduce((sum, n) => sum + n)); // 6
console.log([1, , 3].myReduce((sum, n) => sum + n)); // 4 (hole skipped)
console.log([].myReduce((sum, n) => sum + n, 10)); // 10
// [].myReduce((sum, n) => sum + n); // TypeError
```

**Deep mechanics.**

- `arguments.length >= 2` distinguishes “no initial value” from `undefined` passed explicitly. `[1, 2].reduce((a, b) => a + b, undefined)` returns `NaN`; it does not throw, because an initial value was supplied.
- `index in arrayLike` uses the prototype chain too, matching native reduce's `HasProperty` behavior for sparse arrays and array-like objects.
- Callbacks can mutate the array while reducing; native methods read current values per index, so behavior can be surprising. Avoid mutating the input during reduction.
- The callback receives the original array as its fourth argument; that is why `this` is not needed for standard iteration.
- Production code should use the native `reduce`; this implementation demonstrates the algorithm and edge cases for interviews.

**Trap and production consequence.** A common bug is checking `if (!initialValue)` instead of `arguments.length`: it breaks valid falsy initial values like `0`, `''`, or `false`. Avoid mutating `Array.prototype` in production unless you control the whole runtime; use a plain helper function instead. If you add a property with `Array.prototype.myReduce = ...`, it becomes enumerable and shows up in `for...in` over arrays unless defined non-enumerably or scoped to a utility function.

**Follow-up: how would you implement `map` or `filter` similarly?** Loop `index` from `0` to `length - 1`, skip holes with `if (!(index in arrayLike)) continue`, call the callback with `(value, index, arrayLike)`, and either push the transformed value or push the original value when the predicate is truthy. Handle `thisArg` with `callback.call(thisArg, ...)`.

---

## Q11. How do you implement currying and partial application?

**30-second answer.** Currying transforms a function of several arguments into a chain of functions that each take one argument (or collect arguments until an arity is satisfied). Partial application fixes some arguments now and supplies the rest later. A generic curry uses the function's `arity`, returns a wrapper that accumulates arguments, and calls the target once enough arguments arrive.

```javascript
function curry(fn, arity = fn.length) {
  return function curried(...args) {
    if (args.length >= arity) {
      return fn.apply(this, args);
    }
    return (...moreArgs) => curried.apply(this, [...args, ...moreArgs]);
  };
}

const add3 = curry((a, b, c) => a + b + c);
console.log(add3(1)(2)(3)); // 6
console.log(add3(1, 2)(3)); // 6
console.log(add3(1)(2, 3)); // 6
console.log(add3(1, 2, 3)); // 6

const greet = curry((greeting, name, punctuation) =>
  `${greeting}, ${name}${punctuation}`);

const hi = greet('Hi');
console.log(hi('Asha')('!')); // "Hi, Asha!"
```

**Partial application.**

```javascript
function partial(fn, ...preset) {
  return function (...later) {
    return fn.apply(this, [...preset, ...later]);
  };
}

const multiply = (a, b) => a * b;
const double = partial(multiply, 2);
console.log(double(8)); // 16
```

**Deep mechanics.** `fn.length` counts parameters before the first default parameter or rest parameter:

```javascript
console.log(((a, b) => a + b).length); // 2
console.log(((a, b = 1) => a + b).length); // 1
console.log(((a, ...rest) => rest).length); // 1
```

For functions with defaults or rest parameters, pass an explicit arity to `curry`, or let the caller provide all required arguments. A more advanced curry supports placeholders (for example, `_`) and slots arguments into positions; that adds complexity and should be driven by a real API need. Currying is useful for configuring reusable functions and composing pipelines; partial application is often all you need.

**Trap and production consequence.** Do not curry hot-path functions or every helper just because it looks functional; extra closures allocate and stack traces become less direct. Capturing `this` in the returned arrow is intentional in the implementation above; if you need call-site `this` and later invocation with a different receiver, use a normal function wrapper and document the behavior. Also beware of functions that accept arrays or objects with default values — `fn.length` may not reflect business-required arguments.

**Follow-up: what is the difference between currying and composition?** Currying adapts a multi-argument function into unary steps; composition passes the output of one function into the next. They pair well:

```javascript
const pipe = (...fns) => value => fns.reduce((acc, fn) => fn(acc), value);
const clean = (s) => s.trim();
const lower = (s) => s.toLowerCase();
console.log(pipe(clean, lower)('  Asha  ')); // "asha"
```

---

## Q12. How do you implement memoization, and what can go wrong with cache keys?

**30-second answer.** Memoization caches a function's result by its inputs so repeated calls return immediately. Use a `Map` keyed by the actual arguments when they are primitive and stable; use nested maps or a `WeakMap` for object identity. The hard part is not the cache — it is defining a correct key, bounding memory, handling mutation, and invalidating stale or rejected async results.

```javascript
function memoize(fn, keyFn = (...args) => args[0]) {
  const cache = new Map();

  return function memoized(...args) {
    const key = keyFn(...args);
    if (cache.has(key)) return cache.get(key);

    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

let computeCalls = 0;
const slowSquare = memoize((n) => {
  computeCalls += 1;
  return n * n;
});

console.log(slowSquare(4)); // 16
console.log(slowSquare(4)); // 16 (cache hit)
console.log(computeCalls); // 1

const add = memoize((a, b) => a + b, (a, b) => `${a}:${b}`);
console.log(add(2, 3)); // 5
console.log(add(2, 3)); // 5
```

**Object-keyed caching with `WeakMap`.**

```javascript
const metadataCache = new WeakMap();

function metadataFor(object) {
  if (!metadataCache.has(object)) {
    metadataCache.set(object, { computedAt: Date.now() });
  }
  return metadataCache.get(object);
}

const key = {};
console.log(metadataFor(key) === metadataFor(key)); // true
```

**Multi-argument keys.** `JSON.stringify(args)` is convenient but subtly lossy:

```javascript
console.log(JSON.stringify([1, undefined, NaN])); // '[1,null,null]'
console.log(JSON.stringify({ a: 1, b: 2 }) === JSON.stringify({ b: 2, a: 1 })); // false
// JSON.stringify([1n]) // TypeError: BigInt is not serializable
// const circular = {}; circular.self = circular; JSON.stringify([circular]); // TypeError
```

If arguments are arbitrary objects, use nested `Map`s keyed by object identity, or accept an explicit key function from the caller. For example, a `Map` keyed by the first object can hold an inner `Map` of primitive rest arguments.

**Async caching.**

```javascript
function memoizeAsync(fn, keyFn) {
  const cache = new Map();
  return function (...args) {
    const key = keyFn(...args);
    if (cache.has(key)) return cache.get(key);

    const promise = Promise.resolve(fn.apply(this, args)).catch((error) => {
      cache.delete(key); // Do not cache transient failures.
      throw error;
    });
    cache.set(key, promise); // Coalesces concurrent duplicate calls.
    return promise;
  };
}
```

**Deep mechanics.** Memoization trades memory for speed. An unbounded cache is a memory leak; add a maximum size with LRU eviction, a TTL, or manual invalidation when underlying data changes. Cached values that are objects can be mutated by callers; freeze them, clone on return, or document that cached results are immutable. Include `this` in the cache strategy if the function depends on receiver state.

**Trap and production consequence.** Memoizing a function with side effects changes behavior — the side effect no longer happens on repeated calls. Memoizing mutable arguments by object identity returns stale results if the object is mutated in place. For async calls, cache the promise to deduplicate concurrent requests, but delete rejected entries and make sure errors are still handled by every consumer. Measure before adding memoization; most functions are fast enough without it.

**Follow-up: how do you bound a memoization cache?** Use a `Map` as an LRU: on hit, delete and re-insert the key to mark it most recently used; on insert, if size exceeds the limit, delete the oldest key returned by `map.keys().next().value`. Combine with TTL if freshness matters more than recency.

---

## Q13. How do you write a deep clone, and why is `structuredClone` usually better?

**30-second answer.** `structuredClone(value)` is the built-in choice for cloneable data: it handles cycles, `Date`, `Map`, `Set`, `RegExp`, `ArrayBuffer`, and typed arrays, and throws `DataCloneError` for things like functions, DOM nodes, and symbols. A hand-written clone is useful in interviews to prove you understand recursion, cycles, and built-in types, but it must explicitly handle prototypes and special objects or it silently corrupts data.

```javascript
const original = {
  name: 'Asha',
  createdAt: new Date('2026-01-01T00:00:00Z'),
  tags: new Set(['viewer', 'editor']),
  scores: new Map([['math', 95]]),
};
original.self = original; // Cycle

const copy = structuredClone(original);
console.log(copy !== original); // true
console.log(copy.self === copy); // true
console.log(copy.createdAt instanceof Date); // true
console.log(copy.tags instanceof Set); // true
console.log(copy.scores.get('math')); // 95

// structuredClone(() => {}) // DataCloneError
// structuredClone(document.body) // DataCloneError
```

**Hand-written clone with cycles and common built-ins.**

```javascript
function deepClone(value, seen = new WeakMap()) {
  if (value === null || typeof value !== 'object') return value;
  if (seen.has(value)) return seen.get(value);

  if (value instanceof Date) return new Date(value.getTime());
  if (value instanceof RegExp) return new RegExp(value.source, value.flags);

  if (value instanceof Map) {
    const copy = new Map();
    seen.set(value, copy);
    for (const [key, item] of value) {
      copy.set(deepClone(key, seen), deepClone(item, seen));
    }
    return copy;
  }

  if (value instanceof Set) {
    const copy = new Set();
    seen.set(value, copy);
    for (const item of value) copy.add(deepClone(item, seen));
    return copy;
  }

  if (Array.isArray(value)) {
    const copy = [];
    seen.set(value, copy);
    for (const item of value) copy.push(deepClone(item, seen));
    return copy;
  }

  const copy = Object.create(Object.getPrototypeOf(value));
  seen.set(value, copy);
  for (const key of Reflect.ownKeys(value)) {
    const descriptor = Object.getOwnPropertyDescriptor(value, key);
    if (descriptor && 'value' in descriptor) {
      descriptor.value = deepClone(descriptor.value, seen);
    }
    Object.defineProperty(copy, key, descriptor);
  }
  return copy;
}

const graph = { name: 'root' };
graph.self = graph;
const clone = deepClone(graph);
console.log(clone !== graph, clone.self === clone); // true true
console.log(deepClone(new Map([['a', { n: 1 }]])).get('a')); // { n: 1 }
```

**What the hand-written version still misses.** It does not clone `ArrayBuffer`/typed arrays, `Error`, `Promise`, `WeakMap`, `WeakSet`, DOM nodes, functions, or private class internals. Date/RegExp/Map/Set are special-cased above; a production helper should either add those cases or delegate to `structuredClone` when the input is cloneable. Accessor descriptors are copied without invoking getters; the property flags (`writable`, `enumerable`, `configurable`) are preserved in the hand-written version.

**Deep mechanics.** Cycles require a `WeakMap` from original object to clone before recursing into children. Setting the map entry **before** cloning children ensures a child that references the parent gets the clone-in-progress rather than recursing forever. `structuredClone` does not preserve custom prototypes or class methods: a class instance becomes a plain object with data properties. It also does not clone property descriptors/getters/setters — only structured-cloneable data.

**Trap and production consequence.** `JSON.parse(JSON.stringify(value))` is not a deep clone: it drops `undefined`, functions, and symbols; converts `Date` to strings; turns `Map`/`Set` into `{}`; throws on cycles and `BigInt`; and runs `toJSON`. Avoid it for cloning. Deep cloning every state update is also expensive; prefer immutable update paths, normalize large data, or clone only at ownership boundaries. For signals and change detection, a new outer reference is enough to notify; deep equality is not required.

**Follow-up: how do you copy a class instance including its prototype but not private fields?** A recursive clone using `Object.create(Object.getPrototypeOf(value))` and property descriptors preserves prototype methods for plain data fields, but `#private` fields and internal slots require the class to provide its own `clone()` method or a copy constructor.

---

## Q14. Implement `flatten` for nested arrays. What edge cases should you discuss?

**30-second answer.** Flattening collects nested array elements into a new array in left-to-right order up to an optional depth. An iterative stack avoids recursion depth limits; handle depth `0`, sparse holes, repeated references, and cycles explicitly. Native `Array.prototype.flat(depth)` is the production default (depth defaults to `1`), with `flatMap` when mapping and flattening in one step.

```javascript
function flatten(input, depth = Infinity) {
  const stack = input.map((value) => [value, depth]).reverse();
  const result = [];

  while (stack.length > 0) {
    const [value, remaining] = stack.pop();
    if (Array.isArray(value) && remaining > 0) {
      for (let i = value.length - 1; i >= 0; i -= 1) {
        stack.push([value[i], remaining - 1]);
      }
    } else {
      result.push(value);
    }
  }
  return result;
}

console.log(flatten([1, [2, [3, [4]]], 5])); // [1, 2, 3, 4, 5]
console.log(flatten([1, [2, [3, [4]]], 5], 1)); // [1, 2, [3, [4]], 5]
console.log(flatten([1, [2, [3, [4]]], 5], 2)); // [1, 2, 3, [4], 5]
console.log(flatten([1, [2, [3]], 4], 0)); // [1, [2, [3]], 4]

const shared = [1, 2];
console.log(flatten([shared, shared])); // [1, 2, 1, 2]
```

**Edge cases.**

- **Sparse arrays.** `new Array(3)` has holes, not three `undefined` values. The stack implementation reads `value[i]`, so holes become `undefined` in the output; native `flat` removes holes entirely. If matching native behavior matters, check `if (i in value)` before pushing.
- **Repeated references.** The `shared` example must include both copies. Do not use a global `WeakSet` of seen arrays; that would incorrectly drop the second expansion. A cycle such as `const a = []; a.push(a);` would loop forever without cycle detection.
- **Cycle handling.** Track only the current ancestor path, adding an array before descending and removing it after. Decide whether a cycle is an error or should be skipped; silently dropping data can hide bugs.
- **Depth.** `Infinity` is allowed in the loop condition (`remaining > 0` is true for `Infinity - 1 === Infinity`). Negative or `NaN` depth behaves like zero in the condition; normalize if you want a strict API.
- **Very deep or large arrays.** Recursion is concise but can overflow the call stack on deeply nested input; the explicit stack is safer. The iterative version is still `O(n)` in visited elements and uses stack space proportional to depth/breadth.

**Trap and production consequence.** `flat()` defaults to depth `1`, not infinite; `flat(Infinity)` is common for cleaning nested arrays but can expand huge data unexpectedly. `flatMap` is not a filter-and-flatten in one call unless the callback returns an empty array to omit an item. If flattening objects (for example, dotted keys for forms), remember collisions between keys like `"a.b"` and nested `{ a: { b: ... } }`, array index keys, and prototype-pollution keys such as `__proto__`; use `Object.create(null)` or a `Map` for the result.

**Follow-up: how would you flatten an object to dotted keys?** Recurse over `Object.entries`, skipping dangerous keys or using a `Map`, and join keys with `.` or another unambiguous separator. Avoid `__proto__`, `constructor`, and `prototype` as assignment targets; a plain object keyed by untrusted strings is a prototype-pollution risk.

---

## Q15. What are the traps in `JSON.stringify` and `JSON.parse`?

**30-second answer.** JSON supports only null, booleans, numbers (finite), strings, arrays, and plain objects. `JSON.stringify` omits object properties whose values are `undefined`, functions, or symbols; converts those same values in arrays to `null`; turns `NaN`/`Infinity` into `null`; serializes `Date` through `toJSON`; and throws on `BigInt` and cycles. `JSON.parse` has no schema validation — invalid or unexpected shapes are still valid JSON unless you validate them.

```javascript
const payload = {
  id: 1,
  name: undefined,
  run() {},
  tags: [undefined, () => {}, Symbol('x')],
  count: NaN,
  createdAt: new Date('2026-01-01T00:00:00Z'),
  nested: new Map([['a', 1]]),
};

console.log(JSON.stringify(payload));
// {"id":1,"tags":[null,null,null],"count":null,"createdAt":"2026-01-01T00:00:00.000Z","nested":{}}

// JSON.stringify({ amount: 10n }); // TypeError: Do not know how to serialize a BigInt
// const cyclic = {}; cyclic.self = cyclic; JSON.stringify(cyclic); // TypeError
```

**`toJSON`, replacer, and reviver.**

```javascript
const order = {
  id: 7,
  secret: 'do-not-send',
  createdAt: new Date('2026-02-03T04:05:06Z'),
  toJSON() {
    return { id: this.id, createdAt: this.createdAt };
  },
};
console.log(JSON.stringify(order));
// {"id":7,"createdAt":"2026-02-03T04:05:06.000Z"}

const safe = JSON.stringify(
  { id: 7, password: 'hunter2', token: 'abc' },
  (key, value) => (key === 'password' || key === 'token' ? undefined : value),
);
console.log(safe); // {"id":7}

const user = JSON.parse('{"name":"Asha","joined":"2026-01-01"}', (key, value) =>
  key === 'joined' ? new Date(value) : value);
console.log(user.joined instanceof Date); // true
```

**Deep mechanics.**

- `toJSON` is called before the replacer for objects that define it. A replacer function is called for every key (including array indices); returning `undefined` omits object properties but substitutes `null` in arrays.
- A replacer array acts as an allowlist for object keys at every level, not only the top level. It cannot select different keys for different nested objects.
- `JSON.parse` reviver runs bottom-up (children first) and can transform values. It is not a type parser: `"2026-01-01"` remains a string unless you revive it.
- `JSON.stringify` does not preserve circular references, prototypes, Maps, Sets, RegExps, or undefined holes. Object key order follows JavaScript enumeration order; do not rely on JSON text ordering for signatures.
- Strings containing lone surrogates may be escaped differently in modern engines (`well-formed JSON.stringify`, ES2019) for valid UTF-8 interoperability.

**Trap and production consequence.** Do not use `JSON.parse(JSON.stringify(value))` as a clone. Do not put secrets in objects and rely on `JSON.stringify` to remove them — use explicit DTOs and allowlists, and remember `toJSON` can leak fields if it returns them. `JSON.parse` accepts deeply nested or huge payloads that can block the main thread or exhaust memory; validate size and structure, use streaming parsers for large data, and validate the parsed result with a schema (Zod, Valibot, JSON Schema) at trust boundaries. `BigInt` needs a deliberate string representation and revival strategy.

**Follow-up: how do you detect circular references before serializing?** Use a `WeakSet` of ancestors during a custom traversal (or catch `TypeError`), then replace cycles with an ID/reference or omit them. For logging and analytics, a depth-limited redacting serializer is safer than a raw `JSON.stringify` of arbitrary objects.

---

## Q16. How do you handle errors and async failures properly?

**30-second answer.** Throw `Error` objects (preferably typed/custom errors with a stable `name`, `code`, and optional `cause`), catch errors at boundaries where you can add context or recover, and never swallow them silently. `try/catch` only catches awaited/rejected promises in `async` functions, not errors in callbacks scheduled later. `finally` runs on both success and failure and should not contain a `return` that overrides the result.

```javascript
class HttpError extends Error {
  constructor(message, { status, cause } = {}) {
    super(message, cause !== undefined ? { cause } : undefined);
    this.name = 'HttpError';
    this.status = status;
  }
}

async function loadOrder(id) {
  const response = await fetch(`/api/orders/${encodeURIComponent(id)}`);
  if (!response.ok) {
    throw new HttpError(`Order request failed with ${response.status}`, {
      status: response.status,
      cause: new Error('Non-2xx response'),
    });
  }
  return response.json();
}

async function showOrder(id) {
  try {
    return await loadOrder(id);
  } catch (error) {
    if (error instanceof HttpError && error.status === 404) {
      console.log('Order not found'); // Recover with a product state.
      return null;
    }
    console.error('Unexpected order load failure', error);
    throw error; // Let the caller decide how to present/handle it.
  }
}
```

**Built-in error types.** `TypeError` for invalid operations/types, `ReferenceError` for unresolved bindings, `RangeError` for numeric/recursion bounds, `SyntaxError` for parsing/JSON, `AggregateError` for multiple failures (for example, `Promise.any` when every promise rejects). Some runtimes add more; do not depend on message text for control flow — inspect `name`, `code`, or `instanceof`/brand fields.

**Async pitfalls.**

```javascript
// 1. Not awaiting inside try/catch: the rejection escapes.
try {
  setTimeout(() => {
    throw new Error('not caught by this try/catch');
  }, 0);
} catch {
  // Never runs.
}

// 2. Awaiting each item sequentially catches properly but may be slow.
async function loadAllSequential(ids) {
  const results = [];
  for (const id of ids) {
    try {
      results.push(await loadOrder(id));
    } catch (error) {
      results.push({ error });
    }
  }
  return results;
}

// 3. Promise.all fails fast; Promise.allSettled reports every outcome.
const outcomes = await Promise.allSettled(ids.map(loadOrder));
const successes = outcomes
  .filter(result => result.status === 'fulfilled')
  .map(result => result.value);
```

Use `try { return await promise; } catch { ... } finally { ... }` when you need `finally` to run after settlement. Without `await` on the returned promise, `finally` runs immediately while the promise is still pending.

**Global safety nets.** In browsers, `window.addEventListener('error', ...)` catches many uncaught script errors; `window.addEventListener('unhandledrejection', ...)` catches unhandled Promise rejections. In Node, `process.on('unhandledRejection', ...)` and `uncaughtException` exist, but these are last-resort telemetry paths, not a recovery strategy — the process may be in an inconsistent state. Send redacted diagnostics (name/code/stack/correlation ID), never secrets or full tokens.

**Trap and production consequence.** `throw 'oops'` loses stack and type information; throw `Error` instances. `finally` control-flow pitfalls:

```javascript
function bad() {
  try {
    return 'try';
  } finally {
    return 'finally'; // Overrides the try return.
  }
}
console.log(bad()); // "finally"
```

Preserve `cause` when wrapping errors so debugging keeps the original chain. Distinguish expected operational errors (404, validation, offline) from programmer errors (invariant violations); only the former should become normal UI states. Do not catch and rethrow without adding context unless you are changing the error type.

**Follow-up: how do you test error paths?** Reject a controlled promise or flush an HTTP error response, assert the user-visible error state and that cleanup still ran, and confirm retry/analytics behavior. Test both expected recoverable errors and unexpected failures rather than only the happy path.

---

## Q17. How do CommonJS and ES modules differ, and what matters in bundlers?

**30-second answer.** CommonJS uses `require()` and `module.exports` with synchronous runtime loading. ES modules use static `import`/`export`, are always strict, bindings are live, and loading is asynchronous with a static dependency graph that bundlers can analyze for tree shaking. Mixing the two creates interop hazards, especially in SSR and dual-published packages.

```javascript
// counter.mjs
export let count = 0;
export function increment() {
  count += 1;
}

// main.mjs
import { count, increment } from './counter.mjs';
console.log(count); // 0
increment();
console.log(count); // 1 — live binding, not a copied value
```

```javascript
// legacy.cjs
const fs = require('node:fs'); // Synchronous load
let counter = 0;
function increment() {
  counter += 1;
}
module.exports = { increment, getCount: () => counter };
// Top-level `this` is module.exports in CommonJS; __dirname exists.

// esm.mjs
import { readFile } from 'node:fs/promises';
import { fileURLToPath } from 'node:url';
const here = fileURLToPath(new URL('.', import.meta.url));
// Top-level `this` is undefined; __dirname is not defined.
// import.meta gives metadata; top-level await is allowed in ESM.
```

| Concern | CommonJS | ES modules |
|---|---|---|
| Loading | Runtime synchronous `require()` | Static graph, evaluated once, modules are singletons |
| Bindings | Exports are values/properties when accessed | Named imports are live read-only bindings |
| Strict mode | Opt-in via `'use strict'` | Always strict |
| Static analysis | Harder with dynamic `require` | Strong; bundlers can tree-shake unused exports |
| Top-level await | Not allowed | Allowed in modules (subject to runtime/bundler support) |
| Browser support | Needs bundler/transpiler | Native in modern browsers |
| Top-level `this` | `module.exports` (in Node) | `undefined` |

**Dynamic imports and code splitting.**

```javascript
button.addEventListener('click', async () => {
  const { exportCsv } = await import('./csv-export.js');
  await exportCsv(rows);
});
```

`import()` is an expression that returns a Promise; bundlers see the static string and create a separate chunk for the module. If you compute a variable path such as `import(`./locales/${locale}.js`)`, many bundlers must include every matching file or cannot split reliably; use an explicit manifest/map when possible.

**Interop and bundlers.** In Node, an ESM file can default-import a CommonJS module (the default is `module.exports`); named imports from CommonJS rely on static analysis and can fail for dynamic exports, so often destructure from the default import. Newer Node versions add limited `require(esm)` support, but code that must run on older Node or has top-level await still needs a deliberate build. Publishing a package as both CJS and ESM can create the **dual-package hazard**: both copies load and hold separate state (singletons, caches, class identities). Prefer `exports` maps and one format if possible.

**Tree shaking.** Bundlers remove unused ESM exports when the module graph is static and side-effect annotations are honest. `package.json`'s `"sideEffects": false` tells the bundler it may drop modules that appear unused, but if your module performs global CSS injection or polyfill registration at top level, marking it side-effect-free can break the app. CommonJS patterns like `module.exports = require('./all-icons')` and barrel files that re-export everything can defeat tree shaking or inflate build graphs.

**Trap and production consequence.** Top-level code in ESM runs once per module instance and can block dependent modules; circular imports may see a binding before initialization (TDZ error) even though the binding is live. Avoid using `await` at top level in shared libraries if consumers include CommonJS or older tooling. In SSR, ensure server and client resolve the same module format and avoid environment-specific top-level side effects (accessing `window` during module evaluation).

**Follow-up: why does `import { x }` from a CommonJS module sometimes work and sometimes fail?** The interop layer statically detects named exports from common patterns (`exports.x = ...`, `module.exports = { x }`). If the CJS module builds exports dynamically or reassigns `module.exports` after requiring, named bindings may be missing; import the default and access the property at runtime instead.

---

## Q18. What is the difference between `for...in`, `for...of`, `Object.keys`, and spread?

**30-second answer.** `for...in` enumerates enumerable string keys on the object **and its prototype chain** — intended for object properties, not arrays. `for...of` consumes values from an **iterable** (`Array`, `String`, `Map`, `Set`, generators) and ignores plain objects without `Symbol.iterator`. `Object.keys` returns own enumerable string keys as a snapshot array; spread copies own enumerable string and symbol properties into a new object or iterates an iterable into a new array.

```javascript
const proto = { inherited: true };
const record = Object.create(proto);
record.own = 1;
Object.defineProperty(record, 'hidden', { value: 2, enumerable: false });
record[Symbol('tag')] = 3;

for (const key in record) {
  console.log(key); // "own", then "inherited"
}
console.log(Object.keys(record)); // ["own"]
console.log(Object.getOwnPropertyNames(record)); // ["own", "hidden"]
console.log(Reflect.ownKeys(record).length); // 3: own, hidden, Symbol(tag)
console.log({ ...record }); // { own: 1, [Symbol(tag)]: 3 } — own, enumerable only
```

**Iteration by iterable.**

```javascript
for (const value of ['a', 'b']) console.log(value); // values
for (const key of Object.keys(record)) console.log(key); // "own"

const map = new Map([['a', 1], ['b', 2]]);
for (const [key, value] of map) console.log(key, value);
for (const key of map.keys()) console.log(key);
for (const value of map.values()) console.log(value);

// for (const x of record) {} // TypeError: record is not iterable
// for (const x of [1, 2]) ...
```

**Deep mechanics.**

- `for...in` includes inherited enumerable string keys; use `Object.hasOwn(record, key)` (or `Object.prototype.hasOwnProperty.call` for older runtimes / shadowed methods) when you only want own properties. It skips symbol keys and non-enumerable properties. It is a poor choice for arrays because inherited/enumerable custom properties and prototype additions appear, and holes/extra properties surprise you.
- `Object.keys`, `Object.values`, and `Object.entries` use own enumerable string keys only. They do not include symbols. `Object.getOwnPropertyNames` includes non-enumerable string keys; `Reflect.ownKeys` includes symbols too.
- Property enumeration order for own keys is standardized: integer-index keys ascending, then other string keys in creation order, then symbols in creation order. `for...in` traverses prototype keys too, so do not rely on it for deterministic serialization of inherited data.
- `Array` iteration with `for...of`/spread reads every index and turns holes into `undefined`; `Object.keys([1, , 3])` returns `["0", "2"]`; `map` skips holes. `map.values()` iterates values; `Object.fromEntries(entries)` rebuilds objects from pairs.
- Mutating a collection during iteration is risky: `Object.keys` returns a snapshot, while `for...in` and array iterators observe some live changes. Collect keys first if you plan to delete/add.

**Trap and production consequence.** `JSON.stringify(record)` includes only own enumerable string keys (symbols omitted); if you need to send a `Map` or `Set`, convert explicitly (`[...set]`, `Object.fromEntries(map)` for string keys). Spreading a string yields code points; spreading an array yields a shallow copy of elements. Do not use spread to clone a `Map` or `Set` as a plain object — use `new Map(map)` / `new Set(set)` or explicit conversion.

**Follow-up: how do you iterate a `Map` in insertion order and stop early?** Use `for (const [key, value] of map)` with `break`; the iterator's `return()` runs when the loop exits early. To get a stable list of entries without consuming a generator, convert with `Array.from(map.entries())` when materialization is appropriate.

---

## Q19. What are the rules and traps of optional chaining, nullish coalescing, and logical assignment?

**30-second answer.** `?.` short-circuits property access, calls, and bracket access when the base is `null` or `undefined`. `??` supplies a fallback only for `null`/`undefined`, unlike `||` which also replaces `0`, `''`, `false`, and `NaN`. Logical assignment (`??=`, `||=`, `&&=`) assigns only when the corresponding condition requires it, and short-circuits the right-hand side. Do not mix `??` with `||` or `&&` without parentheses; that is a syntax error.

```javascript
const config = { retries: 0, label: '', timeout: undefined };

console.log(config.retries || 3); // 3 — wrong if 0 is a valid retry count.
console.log(config.retries ?? 3); // 0
console.log(config.timeout ?? 3000); // 3000

const result = { profile: null };
console.log(result.profile?.name); // undefined
console.log(result.profile?.name ?? 'Guest'); // "Guest"
console.log(result?.profile?.name ?? 'Guest'); // "Guest"

const key = 'retries';
console.log(config?.[key]); // 0
const fn = result.load?.(); // undefined; does not call a missing function.

// SyntaxError: ?? cannot be mixed with || or && without parentheses.
// const invalid = config.retries ?? 3 || 5;
const valid = (config.retries ?? 3) || 5; // 5 (explicit grouping)
```

**Logical assignment.**

```javascript
const settings = {
  theme: undefined,
  density: null,
  cache: false,
  label: 'dark',
};

settings.theme ??= 'system'; // undefined -> "system"
settings.density ??= 'comfortable'; // null -> "comfortable"
settings.cache ||= true; // false -> true
settings.label ||= 'light'; // "dark" is truthy; no assignment
console.log(settings); // { theme: "system", density: "comfortable", cache: true, label: "dark" }

const user = { profile: { name: 'Asha' }, token: null };
user.token &&= encrypt(user.token); // Does not call encrypt (token is null).
user.profile &&= enrich(user.profile); // Calls enrich only if truthy.
```

**Deep mechanics.**

- Optional chaining short-circuits the entire chain once a nullish value is encountered. `obj?.a.b` is safe if `obj` is nullish, but if `obj` exists and `obj.a` is `undefined`, `.b` throws — use `obj?.a?.b` when `a` may be missing. Optional calls preserve `this`: `obj.method?.()` invokes the method with `obj` as receiver.
- Optional chaining is not valid on the left side of an assignment (`obj?.x = 1` is a syntax error) because there may be no object to assign to. `delete obj?.x` is allowed in modern JavaScript, but deleting through optional paths should be deliberate.
- `??` has lower precedence than most operators and cannot be mixed with `||`/`&&` unparenthesized. Use parentheses to make intent clear.
- `??=` performs a short-circuit assignment; the right-hand side is evaluated only if the current value is nullish. `||=` assigns for any falsy value, and `&&=` assigns only for truthy values.
- `document.querySelector('.x')?.addEventListener(...)` is safe for element selection, but optional chaining can hide a missing element that should be a testable invariant. Use it for genuinely optional data, not to silence bugs.

**Trap and production consequence.** Default values for numeric settings and booleans should use `??`, not `||`. Conversely, when you deliberately want to treat empty strings as absent for display purposes, `||` is the right semantic choice — name the intent in a helper. Be careful with TypeScript: optional chaining on a non-nullable value may produce lint warnings, while overusing `?.` can turn a required-data bug into a silent `undefined` that only fails much later. Validate external payloads at the boundary and keep required objects required.

**Follow-up: how do you read a nested optional value and provide a fallback without hiding an error?** Check required boundaries explicitly (`if (!payload.user) throw new Error(...)`), then use `??` for legitimately missing optional fields. Log or track the missing required field rather than returning a fallback.

---

## Q20. What are Symbols and well-known symbols, and how does object coercion work?

**30-second answer.** A `Symbol` is a unique, immutable primitive often used as a non-colliding property key. Symbols are omitted from `Object.keys` and JSON, but spread/Object.assign copy enumerable own symbol properties. Well-known symbols (`Symbol.iterator`, `Symbol.asyncIterator`, `Symbol.toPrimitive`, `Symbol.hasInstance`, `Symbol.toStringTag`) let objects customize language operations. Object coercion uses `Symbol.toPrimitive` if present; otherwise it falls back to `valueOf`/`toString` in an order determined by the operation.

```javascript
const id = Symbol('id');
const user = { name: 'Asha', [id]: 42 };

console.log(user[id]); // 42
console.log(Object.keys(user)); // ["name"]
console.log(Object.getOwnPropertySymbols(user)); // [Symbol(id)]
console.log({ ...user }); // { name: "Asha", [Symbol(id)]: 42 }
console.log(JSON.stringify(user)); // {"name":"Asha"}

// Symbols are unique; the global registry can share them by key.
console.log(Symbol('x') === Symbol('x')); // false
console.log(Symbol.for('app.token') === Symbol.for('app.token')); // true
console.log(Symbol.keyFor(Symbol.for('app.token'))); // "app.token"
```

**`Symbol.toPrimitive` and coercion.**

```javascript
const price = {
  amount: 10,
  [Symbol.toPrimitive](hint) {
    if (hint === 'string') return `$${this.amount}`;
    return this.amount;
  },
};

console.log(+price); // 10 ("number" hint)
console.log(`${price}`); // "$10" ("string" hint)
console.log(price + 5); // 15 ("default" hint; Number addition chooses number)
console.log(String(price)); // "$10"
console.log(price == 10); // true — loose equality coerces.
```

Without `Symbol.toPrimitive`, `ToPrimitive` tries `valueOf` then `toString` for the `number`/`default` hint (with a special case for `Date`, which prefers string), and the reverse for `string`. If neither returns a primitive, coercion throws `TypeError`.

```javascript
const custom = {
  valueOf() { return 7; },
  toString() { return 'seven'; },
};
console.log(custom + 1); // 8
console.log(`${custom}`); // "seven" (hint "string" tries toString first)
```

**Well-known symbols.**

- `Symbol.iterator` — makes an object iterable for `for...of`, spread, and destructuring.
- `Symbol.asyncIterator` — makes an object usable with `for await...of`.
- `Symbol.hasInstance` — customizes `instanceof` (`static [Symbol.hasInstance](value) { ... }`).
- `Symbol.toPrimitive` — customizes numeric/string/default coercion.
- `Symbol.toStringTag` — customizes `Object.prototype.toString.call(value)` output, e.g. `[object Custom]`.
- `Symbol.species` — controls constructors used by built-in methods in subclasses; rarely needed in app code.

**Deep mechanics.** Symbols are not hidden/private: `Object.getOwnPropertySymbols` and `Reflect.ownKeys` reveal them, and `Object.assign`/spread copy enumerable symbol properties. They prevent accidental string-key collisions, not malicious access. `Symbol()` cannot be implicitly converted to a string: `` `${Symbol('x')}` `` throws `TypeError`; use `String(sym)` or `sym.description`. Concatenating a string with a symbol throws; `Symbol.for` uses the global symbol registry (shared across realms in the same agent), while `Symbol()` creates a new unique symbol each time. Symbols are valid Map keys, and `typeof sym === 'symbol'`. Well-known symbols are non-enumerable and not included in JSON.

**Trap and production consequence.** Do not use Symbol keys for security or secrets; use private class fields (`#field`), closures, or a `WeakMap` when data must be inaccessible to other code. Custom coercion can make arithmetic behave unexpectedly; keep `Symbol.toPrimitive` simple and avoid coercing objects implicitly in business logic — extract fields explicitly. `BigInt` does not mix with `Number` in arithmetic (`1n + 1` throws `TypeError`), and implicit coercion is a common source of bugs in calculations with money or IDs. Use branded wrappers or explicit conversion functions at boundaries.

**Follow-up: what does `Object.prototype.toString.call([])` return?** `"[object Array]"`, while `typeof []` is `"object"`. `Array.isArray` is the reliable array check; for general built-in detection, `Object.prototype.toString.call(value)` can be affected by `Symbol.toStringTag`, so do not treat it as a security boundary.

---

## Chapter recap: the JavaScript mental model in one minute

- Declarations are instantiated before execution; `let`/`const`/`class` stay in the TDZ until initialized. Function expressions follow their variable binding.
- JavaScript passes values; object values are references to shared objects. `const` stops rebinding, not mutation.
- Arrow functions capture surrounding `this`, `arguments`, and `new.target`; normal methods/constructors need dynamic `this`. `call`/`apply`/`bind` control invocation.
- Prototype lookup walks `[[Prototype]]`; `new` links an instance to `Ctor.prototype`; `instanceof` checks that chain.
- Descriptors control writability/enumerability/configurability; `Object.freeze` is shallow. Iterables/generators make iteration lazy and composable.
- `Map`/`Set` for dynamic collections; `WeakMap`/`WeakSet` for non-retaining object metadata. Arrays mutate in place unless you use copy methods; `sort()` needs a numeric comparator.
- `reduce` distinguishes an omitted initial value from `undefined`; memoize only with a correct key, bounded cache, and invalidation strategy.
- `structuredClone` handles cycles and built-ins; `JSON` drops unsupported values and throws on cycles/BigInt; hand-written clone must handle cycles and special types.
- Catch `Error` objects, preserve `cause`, avoid `finally` returns, and treat global handlers as telemetry rather than recovery.
- CommonJS is runtime/value-based; ESM is static/live-bound and bundler-friendly. `for...in` includes inherited keys; `for...of` consumes iterables; `Reflect.ownKeys` sees symbols and non-enumerables.
- Use `??` for nullish defaults, logical assignment for short-circuit writes, and Symbols for collision-free keys or protocol hooks — never as a security feature.

Continue to [Angular interview question bank](./10-Angular-Question-Bank.md) and [frontend platform question bank](./11-Frontend-Platform-Question-Bank.md).
