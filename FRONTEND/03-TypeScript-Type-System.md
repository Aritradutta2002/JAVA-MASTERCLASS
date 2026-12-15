# 03 · TypeScript Type System: Interview Deep Dive

> **Level:** Intermediate → Advanced  
> **Interview Frequency:** ★★★★★  
> **Prerequisites:** [JavaScript core and runtime](./01-JavaScript-Core-and-Runtime.md)  
> **Last Updated:** 2026

TypeScript interviews reward precision about the boundary between compile-time evidence and runtime reality. The goal is not to silence the compiler; it is to model valid states, make invalid states unrepresentable where practical, and validate untrusted data at system boundaries.

## Interview map

- [Q1–Q3: structural typing, special types, and narrowing](#q1-what-does-typescript-erase-and-why-is-it-structural)
- [Q4–Q6: generics, interfaces, and utility types](#q4-how-do-generics-preserve-relationships)
- [Q7–Q9: mapped types, `infer`, and variance](#q7-how-do-mapped-types-transform-models)
- [Q10–Q12: runtime boundaries and strictness](#q10-why-do-as-const-and-literal-unions-replace-many-enums)

---

## Q1. What does TypeScript erase, and why is it structural?

**30-second answer.** TypeScript checks types at compile time and emits JavaScript without ordinary type annotations, interfaces, or type arguments. Its object compatibility is based primarily on shape, not declared class or interface names. Runtime JavaScript cannot rely on an interface existing, so external data still needs validation.

```mermaid
flowchart LR
    A["TypeScript source and types"] --> B["Type checker"]
    B -->|"Diagnostics"| C["Developer feedback"]
    A --> D["Emit JavaScript"]
    D --> E["Types erased"]
    E --> F["Browser or Node runtime"]
    G["Unknown API JSON"] --> H["Runtime validation"]
    H --> F
```

```typescript
interface Point { x: number; y: number }
interface NamedPoint { x: number; y: number; name: string }

function distance(point: Point): number {
  return Math.hypot(point.x, point.y);
}

const origin = { x: 0, y: 0, label: 'origin' };
console.log(distance(origin)); // 0: extra properties are fine through a variable

const named: NamedPoint = { x: 3, y: 4, name: 'P' };
const point: Point = named; // Structural compatibility, not nominal inheritance.
console.log(distance(point)); // 5
```

**Deep mechanics.** A source type is assignable when it provides the required target members with compatible types. `Point` does not forbid additional properties in an existing object. A fresh object literal receives an **excess property check**, which catches likely misspellings:

```typescript
const p1: Point = { x: 1, y: 2 };
// const p2: Point = { x: 1, y: 2, z: 3 }; // Error: z is not known on Point.
```

Generic arguments and return-type annotations disappear. Some TypeScript features, such as enums, parameter properties, namespaces with runtime values, and legacy decorators, can emit code; “everything TypeScript disappears” is therefore too broad. Configuration also affects transformation behavior.

**Trap and production consequence.** `response.json()` does not prove JSON matches an interface. The interface is a claim by your code, not validation performed by fetch. A type assertion can silence checking, but it cannot repair malformed network data.

**Follow-up: are classes always structural too?** Public shape participates structurally, but classes with private or protected members have nominal-like compatibility restrictions: corresponding non-public members must originate from the same declaration. ECMAScript `#private` fields also create runtime brand constraints.

---

## Q2. When should you use `unknown`, `any`, and `never`?

**30-second answer.** `unknown` is a safe top type: anything can be assigned to it, but you must narrow before use. `any` opts a value out of normal checking and can spread unsoundness. `never` is the empty bottom type used for unreachable code, exhaustive checks, and functions that cannot return normally.

| Type | Assign values to it? | Use it directly? | Primary meaning |
|---|---|---|---|
| `unknown` | Yes | No, narrow first | Some value, currently unverified |
| `any` | Yes | Yes, largely unchecked | Escape from type checking |
| `never` | Only another `never` | No value exists | Impossible or non-returning |

```typescript
function stringify(value: unknown): string {
  if (typeof value === 'string') return value;
  if (typeof value === 'number' && Number.isFinite(value)) return String(value);
  if (value === null) return 'null';
  throw new TypeError('Unsupported input');
}

function fail(message: string): never {
  throw new Error(message);
}

function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${String(value)}`);
}
```

**Deep mechanics.** Narrowing `unknown` is evidence-driven. `any` bypasses assignability checks and property checking; `unknown` forces a guard. `never` is assignable to every type, which allows an exhausted switch branch to remain type-correct. `void` is different: a function may complete normally without returning a useful value.

A `never` return annotation means the function cannot reach the end or return a value. Throwing always or looping forever qualifies. An async function that always throws has type `Promise<never>`, not bare `never`, because calling it returns a promise.

**Trap and production consequence.** Prefer `unknown` in `catch` clauses, JSON parsing, and library boundaries. TypeScript can use `useUnknownInCatchVariables` under `strict`. Lint rules can restrict explicit `any`; avoid replacing it with a broad assertion, which is only a less visible escape hatch.

**Follow-up: is `object` better than `unknown` for API input?** `object` excludes primitives but still permits unsafe assumptions about properties. `unknown` describes input before validation more honestly. After validation, return a precise domain type.

---

## Q3. How do discriminated unions and exhaustive narrowing prevent bugs?

**30-second answer.** A discriminated union gives every variant a common literal-tag property. Checking that tag narrows the variant and exposes only valid fields. An exhaustive `never` check turns an unhandled future variant into a compile-time error instead of silently ignoring it.

```typescript
type RequestState =
  | { status: 'idle' }
  | { status: 'loading'; startedAt: number }
  | { status: 'success'; data: string[] }
  | { status: 'error'; message: string };

function viewModel(state: RequestState): string {
  switch (state.status) {
    case 'idle': return 'Start a search';
    case 'loading': return `Started at ${state.startedAt}`;
    case 'success': return `${state.data.length} results`;
    case 'error': return state.message;
    default: return assertNever(state);
  }
}
```

```text
RequestState
  | status = "idle"    -> no data field exists
  | status = "loading" -> startedAt is available
  | status = "success" -> data is available
  | status = "error"   -> message is available

Adding "cancelled" without a switch branch -> state reaches assertNever -> compile error
```

**Custom type guards.** A predicate validates runtime evidence and communicates the result to the checker:

```typescript
interface User { id: number; name: string }

function isUser(value: unknown): value is User {
  if (typeof value !== 'object' || value === null) return false;
  const candidate = value as Record<string, unknown>;
  return typeof candidate.id === 'number' && Number.isInteger(candidate.id) &&
    typeof candidate.name === 'string';
}
```

The assertion to `Record<string, unknown>` appears only after establishing a non-null object, allowing property inspection. The predicate does not generate validation logic; an incorrect implementation can lie to TypeScript. Keep guards small, tested, and close to the boundary.

**Trap and production consequence.** A `data?: string[]` bag with independent `loading`, `error`, and `data` flags permits contradictory states such as loading plus success plus error. A union models exactly one state. Optional-field bags are sometimes pragmatic for external compatibility, but normalize them internally.

**Follow-up: does optional chaining narrow a union tag?** Checks such as `state.status === 'success'` are clearer. Optional chaining helps nullable properties but cannot prove a missing tag means a particular variant unless the types and guard establish that relationship.

---

## Q4. How do generics preserve relationships?

**30-second answer.** A generic introduces a type parameter so input, output, and related parameters can share a type relationship. Constraints limit what operations are legal without collapsing the result to a broad constraint. `keyof` connects property names to the object type and prevents invalid keys at compile time.

```typescript
function pluck<T, K extends keyof T>(items: readonly T[], key: K): Array<T[K]> {
  return items.map(item => item[key]);
}

const users = [
  { id: 1, name: 'Asha', active: true },
  { id: 2, name: 'Ravi', active: false },
] as const;

const names = pluck(users, 'name'); // Array<"Asha" | "Ravi">
const flags = pluck(users, 'active'); // boolean[]
// pluck(users, 'email');           // Compile-time error
```

**Deep mechanics.** If `pluck` returned `Array<T[keyof T]>`, it would allow every property's value type and lose the connection with the chosen `K`. The second type parameter preserves that relationship. A constraint does not erase the actual inferred argument:

```typescript
function getEntity<T extends { id: number }>(entity: T): T {
  return entity;
}
const entity = getEntity({ id: 1, name: 'Asha' }); // name remains in inferred T
```

Use `readonly` inputs when a function does not mutate; it accepts more callers and communicates ownership. Generic defaults, multiple constraints through intersections, and conditional return types are useful when they express real API relationships. A generic used only once may add ceremony without preserving anything.

**Trap and production consequence.** Avoid “generic theater” such as `function log<T>(value: T): void` when `unknown` expresses the API just as well and no relationship depends on `T`. Generics improve inference only when type parameters connect positions or need reusable constraints.

**Follow-up: what is the difference between `keyof T` and `Object.keys`?** `keyof T` is a compile-time union of known keys. `Object.keys` returns runtime string keys, which can differ because JavaScript objects may have extra keys, symbols, non-enumerable keys, or optional properties. Its standard return type is intentionally not an automatic `Array<keyof T>` proof.

---

## Q5. When should you choose `interface` versus `type`?

**30-second answer.** Both describe object shapes and can be implemented or extended. Interfaces support declaration merging and are a natural choice for extensible object contracts and library augmentation. Type aliases can name unions, intersections, tuples, primitives, conditional types, and other computed types. Consistency and required capabilities matter more than claiming one is universally faster.

| Capability | `interface` | `type` |
|---|---:|---:|
| Object shape | Yes | Yes |
| Extend/intersect shapes | `extends` | `&` |
| Declaration merging | Yes | No |
| Union, tuple, primitive alias | No | Yes |
| Conditional or mapped alias | No | Yes |
| `class implements` | Yes | Yes, when shape is valid |

```typescript
interface Entity { id: number }
interface Timestamped { createdAt: Date }
interface AuditedEntity extends Entity, Timestamped { name: string }

type ID = string | number;
type Pair<T> = readonly [T, T];
type ReadonlyEntity = Readonly<Entity>;
```

**Declaration merging example.**

```typescript
interface Logger { info(message: string): void }
interface Logger { error(message: string): void }
// Equivalent to one Logger requiring both info and error.
```

This is valuable when augmenting an existing library or global contract through the correct module augmentation pattern. It is risky when accidental duplicate declarations silently expand a required interface in a large codebase.

**Deep mechanics.** `implements` checks that a class provides the required shape; it does not inject members or validate runtime input. An interface can extend an object-like type alias, and a type intersection can combine interfaces. Recursion support and exact diagnostics vary by shape, so read compiler errors rather than relying on simplistic folklore.

**Trap and production consequence.** Intersecting incompatible properties can produce `never` at a property and make values impossible to construct. For public API unions, a type alias is usually clearer than repeatedly intersecting broad objects. For a component's props, either consistent choice is reasonable.

**Follow-up: does exporting an interface expose anything at runtime?** No ordinary interface value is emitted. Code generation tools may read types during a build, but the browser receives no interface definition to inspect.

---

## Q6. How are utility types built from first principles?

**30-second answer.** Most object utility types are mapped types plus generics, `keyof`, and unions. Reading their definitions explains their behavior better than memorizing names. They transform static types only and do not clone, freeze, remove, or validate runtime objects.

```typescript
type MyPartial<T> = {
  [K in keyof T]?: T[K];
};

type MyPick<T, K extends keyof T> = {
  [P in K]: T[P];
};

type MyOmit<T, K extends PropertyKey> =
  MyPick<T, Exclude<keyof T, K>>;

type MyRecord<K extends PropertyKey, V> = {
  [P in K]: V;
};

interface User { id: number; name: string; passwordHash: string }
type UserPatch = MyPartial<User>;
type PublicUser = MyOmit<User, 'passwordHash'>;
type DisplayName = MyPick<User, 'name'>;
type Labels = MyRecord<'save' | 'cancel', string>;
```

**Deep mechanics.** `K in keyof T` iterates the property-key union. `T[K]` is indexed access: for a key union it can itself become a union. `Exclude<keyof T, K>` removes selected keys using a conditional union. Native `Omit` allows keys not present in `T`; constraining it to `keyof T` would be a stricter, different API.

`Readonly<T>` and `Required<T>` are shallow. `Readonly<User>` prevents property reassignment through that type but does not deeply freeze nested objects. Under normal optional-property settings, removing `?` is separate from removing `undefined`; `exactOptionalPropertyTypes` changes assignment semantics and deserves explicit discussion in strict projects.

**Trap and production consequence.** `PublicUser` prevents accidental compile-time access to `passwordHash`, but sending the original object still serializes the hash. Create and serialize a real allow-listed DTO instead of treating `Omit` as a security control.

**Follow-up: why is `Partial<T>` not always right for PATCH?** PATCH semantics may forbid some keys, require at least one key, distinguish absent from explicit `null`, or enforce immutable fields. Model those business rules and validate the request instead of accepting every optional field blindly.

---

## Q7. How do mapped types transform models?

**30-second answer.** A mapped type generates properties by iterating keys. It can add or remove `readonly` and optional modifiers, transform value types through indexed access, and rename keys with `as`. Homomorphic mappings over `keyof T` preserve source modifiers unless you explicitly remove them.

```typescript
type MutableRequired<T> = {
  -readonly [K in keyof T]-?: T[K];
};

type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface User {
  readonly id: number;
  name?: string;
}

type EditableUser = MutableRequired<User>;
// { id: number; name: string } (modifiers transformed at the type level)

type UserGetters = Getters<User>;
// { getId: () => number; getName: () => string | undefined }
```

```text
Source User keys
  id: readonly, required, number
  name: optional, string | undefined
             |
             +-- MutableRequired -> remove readonly and ?
             |
             +-- Getters -> rename keys + wrap values in function return types
```

**Deep mechanics.** `string & K` selects string-like keys so `Capitalize` receives a valid string type. Without key remapping, a mapped type keeps the same keys. `as` can filter keys by mapping them to `never`, build template-literal keys, or derive discriminated unions.

Mapped types are compile-time descriptions, not functions that generate getters at runtime. You still need to write the actual object methods or a carefully typed factory if runtime objects must implement `UserGetters`.

**Trap and production consequence.** Complex derived types can become difficult to read and slow to check. Prefer small named transformations and inspect hover output. Avoid rebuilding a framework's types when an existing generic already expresses the relationship.

**Follow-up: what does `-?` remove?** It removes the optional modifier. Whether `undefined` remains depends on the property's declared type and compiler options such as `exactOptionalPropertyTypes`; do not describe `-?` as a universal runtime nullability filter.

---

## Q8. How do conditional types, distribution, and `infer` work?

**30-second answer.** `A extends B ? X : Y` chooses a type from an assignability test. When the checked side is a naked type parameter, TypeScript distributes over its union. `infer` introduces a type variable inside a conditional type's `extends` pattern, enabling extraction of element, promise, function, or parameter types.

```typescript
type Result<T> =
  T extends Promise<infer Value>
    ? { ok: true; value: Awaited<Value> }
    : { ok: true; value: T };

type ElementOf<T> = T extends readonly (infer Item)[] ? Item : never;
type ParametersOf<F> = F extends (...args: infer P) => unknown ? P : never;

type A = ElementOf<Array<string | number>>; // string | number
type B = ElementOf<readonly boolean[]>; // boolean
type C = ParametersOf<(id: string, limit?: number) => void>; // [id: string, limit?: number]
```

Built-in utility types use the same mechanisms:

```typescript
type MyReturnType<T> = T extends (...args: never[]) => infer R ? R : never;
type MyAwaited<T> = T extends PromiseLike<infer U> ? MyAwaited<U> : T;

type Nested = Promise<Promise<number>>;
type Plain = MyAwaited<Nested>; // number
```

`never[]` in the function check accepts functions with various parameters while extracting the return. `MyAwaited` recurses through nested promise-like values. An empty parameter tuple would not be as general.

**Distributive behavior.** `type IsString<T> = T extends string ? true : false` applied as `IsString<string | number>` gives `boolean`, because the union distributes: `true | false`. Wrapping both sides to make the check non-distributive changes the question:

```typescript
type IsStringUnion<T> = [T] extends [string] ? true : false;
type AllStrings = IsStringUnion<string | number>; // false
```

`never` distributes to `never` through a naked conditional type, which can surprise you. Disable distribution with tuple wrappers when you need to test the whole union.

```mermaid
flowchart LR
    A["Promise<string>"] --> B["Match against pattern"]
    B -->|"Yes"| C["Bind string to infer Value"]
    B -->|"No"| D["Run false branch"]
    C --> E["Return the extracted type"]
    D --> F["Preserve a well-defined fallback"]
```

**Production consequence.** Conditional types solve library API problems well; app-level code should not become a type-level puzzle. Give complex types readable names and tests using compile-time checks such as `expectTypeOf` if tooling is installed.

**Follow-up: does `infer` execute at runtime?** No. It is a static pattern variable. No Promise, function, or array needs to be inspected by any generated JavaScript.

---

## Q9. What is variance, and why can function types be unsound?

**30-second answer.** Variance describes how subtype relationships behave inside a container. Arrays in TypeScript are intentionally unsound and covariant for practicality: a mutable `Dog[]` can be assigned to `Animal[]`, then a `Cat` can be written through the alias. Function parameters are checked contravariantly under `strictFunctionTypes` for ordinary function types, while return types are covariant.

```typescript
class Animal { name = 'animal' }
class Dog extends Animal { bark() { return 'woof'; } }
class Cat extends Animal { meow() { return 'meow'; } }

const dogs: Dog[] = [];
const animals: Animal[] = dogs;  // Allowed by TypeScript's array design.
animals.push(new Cat());         // No compile-time error here.
const first = dogs[0];           // Inferred as Dog (or Dog | undefined with noUncheckedIndexedAccess).
// if (first) first.bark();      // Runtime failure: first is actually a Cat!
```

```typescript
type AnimalHandler = (animal: Animal) => void;
type DogHandler = (dog: Dog) => void;

declare const useAnimal: AnimalHandler;
declare const useDog: DogHandler;

const safeHandler: DogHandler = useAnimal; // Accepts any Animal, so it accepts a Dog.
// const unsafeHandler: AnimalHandler = useDog; // Error under strictFunctionTypes:
// a caller may pass a Cat that useDog cannot accept.
```

**Deep mechanics.** A handler that promises to operate on any animal can be used where only dogs arrive because a dog is an animal. The reverse is not safe. Return types work in the opposite direction: returning a Dog where an Animal is expected is safe.

Method declarations in object and class interfaces are bivariant for historical, ergonomic reasons even under `strictFunctionTypes`; ordinary function properties receive stricter checking. Raw `any` also disables meaningful checks. `unknown` varies much less helpfully: `unknown` is a set containing all possible values.

**Trap and production consequence.** Inference assigns narrow literal types to compatible object properties in TypeScript, which makes otherwise confusing mutable-property assignments worth knowing. Candidate questions should be about variance, not obscure inference trivia. For a shared mutable array API, accept `readonly` input and return your own controlled copy or enforce ownership in the domain contract.

**Follow-up: is `Array<Dog>` semantically immutable covariance?** No. Readonly constructs communicate that the consumer must not mutate. TypeScript still does not make every standard library value deeply immutable; discipline and ownership rules matter. The same theme appears in [Angular inputs and state](./04-Angular-Core-and-Reactivity.md).

---

## Q10. Why do `as const` and literal unions replace many enums?

**30-second answer.** `as const` preserves literal values, `readonly` properties, and tuple positions until you explicitly widen them. Literal unions plus runtime value arrays often derive both a value and a type from one source of truth, interoperate naturally with JSON, and avoid enum-specific runtime behavior. An enum remains a valid choice for established code that requires its API.

```typescript
export const ROLES = ['admin', 'editor', 'viewer'] as const;
export type Role = (typeof ROLES)[number]; // "admin" | "editor" | "viewer"

const statusLabels = {
  admin: 'Administrator',
  editor: 'Editor',
  viewer: 'Viewer',
} as const satisfies Record<Role, string>;

const adminLabel: 'Administrator' = statusLabels.admin; // Validates contract without widening keys/values.

function isRole(value: unknown): value is Role {
  return typeof value === 'string' && ROLES.some(role => role === value);
}

const role = 'admin' as const;
const label = adminLabel; // "Administrator"

const routes = [
  { path: '/home', exact: true },
] as const; // Upgrading preserves tuple positions and readonly tuple values.
```

**Deep mechanics.** String enums also produce named runtime members; numeric enums additionally support reverse numeric mappings. Numeric members are not type-safe when arbitrary numbers are accepted, and `const enum` introduces compilation/configuration considerations. Defaults in modern strict projects favor literal unions and const objects because the emitted and serialized value is simply the string or number.

`as const` is contextual: it is not a general runtime freeze. It does not stop a library from receiving a mutable alias unless the consumer contract respects `readonly`, and does not guarantee that external data conforms.

**Trap and production consequence.** Use a union when the API contains a fixed set of string codes. Use an enum if a team has an explicit enum policy, numeric enum behavior is genuinely required, or a third-party API exposes it. Avoid numeric casts that let any integer satisfy an enum type. Runtime validation for `ROLES` still matters for query parameters and API responses.

**Follow-up: is an enum tree-shakeable?** Usage of emitted runtime objects depends on the enum kind, runtime imports, build configuration, and how members are referenced. Do not advertise a universal bundle result. Measure and prefer plain literals when bundle and serialization simplicity are requirements.

---

## Q11. How do you validate external API data at runtime?

**30-second answer.** Treat `unknown` as the input, verify the entire needed shape and relationships, then return a typed model or report field-level errors. A type assertion documents a belief; it does not validate. A small hand-written parser is often enough for one endpoint, while schema libraries suit complex reusable contracts. Then TypeScript and runtime checks agree on the type of parsed data.

```typescript
type Result<T> = { ok: true; data: T } | { ok: false; problems: string[] };

interface Product { id: number; name: string; price: number }

function isRecord(value: unknown): value is Record<string, unknown> {
  return typeof value === 'object' && value !== null && !Array.isArray(value);
}

function parseProduct(value: unknown): Result<Product> {
  if (!isRecord(value)) return { ok: false, problems: ['Product must be an object'] };

  const problems: string[] = [];
  if (typeof value.id !== 'number' || !Number.isInteger(value.id)) {
    problems.push('id must be an integer');
  }
  if (typeof value.name !== 'string' || value.name.length === 0) {
    problems.push('name must be non-empty');
  }
  if (typeof value.price !== 'number' || !Number.isFinite(value.price) || value.price < 0) {
    problems.push('price must be a non-negative finite number');
  }

  return problems.length > 0
    ? { ok: false, problems }
    : { ok: true, data: { id: value.id as number, name: value.name as string, price: value.price as number } };
}

async function loadProduct(url: string): Promise<Product> {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  const body: unknown = await response.json();
  const parsed = parseProduct(body);
  if (!parsed.ok) throw new Error(parsed.problems.join('; '));
  return parsed.data;
}
```

**The runtime boundary.**

```text
Network JSON -> unknown -> parsing and validation -> Product
                       |                          |
                       +-> typed error detail     +-> safe application use
```

The casts in the final return occur after checks establish the runtime facts; they do not introduce unvalidated inputs. In a larger parser, parse nested objects and arrays recursively, cap sizes, and reject unexpected required relationships. Avoid silently stripping invalid extra data unless a documented allow-list policy says to.

**Trap and production consequence.** Validation does not replace domain authorization or server-side validation. Check the actual HTTP status and content type, avoid displaying untrusted errors as HTML, and keep the schema at the boundary. UI form validation also comes after server rules; it is not a replacement for them.

**Follow-up: where does schema generation fit?** Generated contracts reduce drift but still need lifecycle, compatibility, and runtime adoption. An existing schema system can parse safely; a generator output or OpenAPI file alone is not proof that production responses match.

---

## Q12. What strict settings and escape hatches matter most?

**30-second answer.** For browser code, strict mode should be the project baseline. `strict` turns on a family, including `strictNullChecks` and `strictFunctionTypes`. Browser app settings commonly include `noUncheckedIndexedAccess`, `noImplicitOverride`, `noFallthroughCasesInSwitch`, `useUnknownInCatchVariables`, and `noUnusedLocals` plus `noUnusedParameters`. Review exact effects and project additions rather than pasting a config blindly.

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "exactOptionalPropertyTypes": true,
    "verbatimModuleSyntax": true,
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "lib": ["ES2022", "DOM"]
  }
}
```

**`strictNullChecks` in practice.**

```typescript
interface Wallet { balance: number | null }
const wallet: Wallet = { balance: 50 };

function debit(wallet: Wallet, amount: number): number {
  const current = wallet.balance ?? 0;
  return Math.max(0, current - amount);
}
```

A missing balance is not necessarily an account with zero money; model data-incomplete states separately if that distinction matters. `noUncheckedIndexedAccess` requires handling possible `undefined` from index access. `exactOptionalPropertyTypes` distinguishes an omitted property from one explicitly set to `undefined`. `verbatimModuleSyntax` supports more faithful module emit and requires type-only imports where appropriate. `@ts-expect-error` is preferable to `@ts-ignore` for a deliberate workaround: it fails once the underlying error goes away. A type assertion is acceptable when verified facts prove it, not as a blanket silence.

**Follow-up: why do explicit annotations matter on callback parameters?** Callbacks participate in contextual typing. When a function declaration supplies the expected signature, parameters are inferred. In an untyped array or framework template, handlers may need explicit parameter types. Let inference work locally, but use framework event types and `unknown` parsing boundaries rather than loosely turning external events into `any`.

---

## Chapter recap and drills

- Types guide the compiler; runtime guards validate actual data.
- Narrow `unknown`, reserve `any`, and use `never` to prove exhaustiveness.
- Preserve generic relationships; build utilities from `keyof`, indexed access, and mapped properties.
- Understand distributive conditionals and `infer`; prefer readable named types over type puzzles.
- Remember TypeScript's array covariance is a pragmatic unsoundness, not a runtime guarantee.
- Prefer literal unions for ordinary string-code sets, define PATCH states precisely, and validate at trust boundaries.

**Can you pass a follow-up with a whiteboard?** Sketch `Pick`, explain why `keyof` is not runtime key enumeration, add a union variant and show where compilation breaks, identify a variance mismatch in a handler assignment, and rewrite an `any` API response into an `unknown` parser. Continue to [Angular core and reactivity](./04-Angular-Core-and-Reactivity.md).
