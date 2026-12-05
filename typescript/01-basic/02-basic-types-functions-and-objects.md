# Chapter 02: Basic Types, Functions and Objects

## Learning Objectives
- Use TypeScript's primitive, collection, object, and special types.
- Type functions and model optional, default, and rest parameters.
- Understand inference, literal types, assertions, and readonly values.
- Choose safe types for missing or untrusted data.

## 1. Beginner: Everyday Types

### Primitive types
```ts
let username: string = "Ada";
let age: number = 36;
let active: boolean = true;
let large: bigint = 9007199254740993n;
let token: symbol = Symbol("token");
```
Use lowercase primitive types (`string`, `number`, `boolean`), not wrapper object types such as `String`.

### Arrays and tuples
```ts
const scores: number[] = [90, 85];
const tags: Array<string> = ["typescript", "web"];
const coordinate: [number, number] = [12.9, 77.6];
const response: [status: number, body: string?] = [200];
```
Arrays represent collections of a common element type. Tuples represent fixed-position structures with known element types.

### Object types
```ts
type User = {
  id: string;
  name: string;
  nickname?: string;
  readonly createdAt: Date;
};

const user: User = { id: "u1", name: "Ada", createdAt: new Date() };
```
Optional properties may be absent. With `exactOptionalPropertyTypes`, assigning explicit `undefined` differs from omitting a property unless `undefined` is included in its type.

## 2. Intermediate: Special Types and Function Signatures

### any, unknown, never, void
- `any`: disables checking for a value; use sparingly.
- `unknown`: accepts any value but requires narrowing before use.
- `never`: represents values that cannot occur, such as a function that always throws or an impossible branch.
- `void`: commonly describes a function whose return value is not intended to be used.

```ts
function parse(input: unknown): string {
  if (typeof input === "string") return input.trim();
  throw new Error("Expected text");
}

function fail(message: string): never {
  throw new Error(message);
}

function log(message: string): void {
  console.log(message);
}
```

### null and undefined
With `strictNullChecks`, a value that may be absent must say so explicitly.

```ts
function findUser(id: string): User | undefined {
  return id === "u1"
    ? { id, name: "Ada", createdAt: new Date() }
    : undefined;
}
```

Avoid non-null assertions (`value!`) unless an invariant is established and documented.

### Function types
```ts
type Formatter = (value: number, currency?: string) => string;

const format: Formatter = (value, currency = "USD") =>
  `${currency} ${value.toFixed(2)}`;

function sum(first: number, ...rest: number[]): number {
  return rest.reduce((total, item) => total + item, first);
}
```
Optional parameters may be omitted by callers. Default parameters receive a value when the argument is `undefined`. Rest parameters collect remaining arguments into an array.

### Callbacks and contextual typing
```ts
const names = ["Ada", "Grace"];
names.map(name => name.toUpperCase()); // name inferred as string
```
The expected callback signature supplies contextual types.

## 3. Advanced: Literal Types, Assertions and Inference

### Literal types
```ts
type Direction = "north" | "south" | "east" | "west";
let direction: Direction = "north";
```
Literal unions model finite sets of allowed values.

### Type assertions
```ts
const element = document.querySelector("#email") as HTMLInputElement | null;
if (element) element.value = "ada@example.com";
```
An assertion tells the checker how to treat a value; it does not convert or validate it. Prefer a runtime check when the assumption is uncertain.

### as const
```ts
const settings = {
  mode: "dark",
  retries: 3
} as const;
// mode: "dark"; retries: 3; properties are readonly
```
`as const` preserves narrow literal types and readonly properties; it does not deeply freeze the runtime object.

### Type narrowing basics
```ts
function printLength(value: string | string[]) {
  if (typeof value === "string") {
    console.log(value.length);
  } else {
    console.log(value.length);
  }
}
```
Control-flow checks refine a union to a more specific type.

## 4. Expert: Modeling Safe Boundaries
- Prefer `unknown` for JSON, message payloads, and untyped library results.
- Represent absence intentionally with `T | undefined` or optional properties.
- Use readonly types to communicate ownership and prevent accidental writes through a reference.
- Use branded/opaque patterns only when distinct domain values must not be mixed; remember brands are compile-time conventions unless runtime checks enforce them.

```ts
type UserId = string & { readonly __brand: "UserId" };
function toUserId(value: string): UserId {
  if (!/^u_[a-z0-9]+$/.test(value)) throw new Error("Invalid user id");
  return value as UserId;
}
```

## 5. Real-World Applications
- API and database records with optional fields.
- UI event handlers and callback contracts.
- Currency, pagination, and coordinate tuples.
- Configuration objects with literal unions.
- Parsing unknown JSON safely.

## 6. Trade-offs
- Tuples provide positional precision but can become hard to read for large records.
- Assertions help integrate with DOM and legacy APIs but can hide incorrect assumptions.
- `any` accelerates migration but spreads unsafety through dependent expressions.
- Literal unions are often easier to validate and serialize than numeric enums.

## 7. Best Practices
- Keep `strictNullChecks` enabled.
- Prefer `unknown` over `any` at untrusted boundaries.
- Use named object properties instead of long positional tuples.
- Annotate public function parameters and return types when it improves the contract.
- Avoid wrapper types (`Number`, `String`, `Boolean`).

## 8. Common Mistakes
- Assuming `as HTMLInputElement` checks the DOM node at runtime.
- Using `void` and `never` interchangeably.
- Treating an optional property as always present.
- Using `any[]` where `unknown[]` is safer.
- Forgetting that `readonly` is a type-level restriction, not deep runtime immutability.

## 9. Interview Questions and Answers

**Q1. What is the difference between `any` and `unknown`?**  
Both can hold any value, but `unknown` requires narrowing before operations. `any` disables checking and allows unsafe operations to flow onward.

**Q2. When do you use `never`?**  
For impossible states, exhaustive checking, or functions that never complete normally (for example, always throw).

**Q3. What is the difference between `void` and `undefined`?**  
`undefined` is a JavaScript value and a TypeScript type. `void` commonly indicates that a caller should ignore a function's return value; a function typed `void` can still return a value in some assignment contexts, but callers treat it as unusable.

**Q4. What does `strictNullChecks` prevent?**  
It prevents nullable values from being used as if they were definitely present without checks or explicit handling.

**Q5. What is a tuple and when would you use one?**  
A tuple is an array type with known positions and element types. It suits small fixed structures such as a coordinate or a typed pair, but named object properties are clearer for larger data.

**Q6. Does `as const` freeze an object?**  
No. It narrows inferred types and marks properties readonly at compile time. It does not call `Object.freeze` or prevent mutation through every alias at runtime.

**Q7. Does a type assertion perform conversion?**  
No. It changes the checker's view only. Use actual conversion functions such as `Number(value)` when conversion is intended.

**Q8. What is the difference between an optional parameter and a default parameter?**  
An optional parameter may be omitted and is treated as possibly undefined. A default parameter supplies a runtime value when the argument is omitted or undefined.

**Q9. How do you type a function that accepts a string or an array of strings?**  
Use a union such as `string | string[]`, then narrow using `typeof` or `Array.isArray`.

**Q10. What is contextual typing?**  
The compiler infers a function parameter or expression type from the location's expected type, such as the callback signature passed to `map`.

**Q11. How would you safely process an API response whose schema is unknown?**  
Treat it as `unknown`, validate its shape with explicit guards or a runtime schema library, and only then use the validated result.

**Q12. What does readonly guarantee?**  
It prevents assignment through that typed reference. It does not guarantee deep immutability or stop mutation through another mutable alias.

## 10. Practical Exercises
1. Define a `Product` type with required, optional, and readonly properties.
2. Write a function accepting `number | string` and return a normalized number safely.
3. Model a coordinate as a tuple and compare it with an object representation.
4. Parse `unknown` input into a validated `User`.
5. Create a literal union for order status and reject unsupported values at compile time.

## 11. Key Takeaways
- Type annotations describe values; they do not validate or transform runtime data.
- `unknown` preserves safety while `any` opts out.
- Nullability should be modeled explicitly.
- Inference, literal types, and narrowing make everyday code expressive without excessive annotations.

## Further Reading
- [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [More on Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)
- [TypeScript Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
