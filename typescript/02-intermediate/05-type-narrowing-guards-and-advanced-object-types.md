# Chapter 05: Type Narrowing, Guards and Advanced Object Types

## Learning Objectives
- Explain how control-flow analysis narrows union types.
- Write built-in and user-defined type guards.
- Use assertions carefully and model exhaustive branches.
- Apply enums, index signatures, readonly collections, and mapped types.

## 1. Narrowing Fundamentals

A union value exposes only operations valid for every member until code narrows it.

```ts
function normalize(value: string | number) {
  if (typeof value === "string") return value.trim();
  return value.toFixed(2);
}
```

Common narrowing tools:
- `typeof`: primitive categories.
- `instanceof`: class/prototype-based runtime checks.
- `in`: property existence.
- Equality checks: compare literal values.
- Truthiness checks: remove falsy possibilities, with care around empty strings and zero.

```ts
function format(input: Date | string) {
  if (input instanceof Date) return input.toISOString();
  return input.toUpperCase();
}
```

## 2. Type Guards and Assertions

### User-defined type predicates
```ts
type Cat = { kind: "cat"; meows: boolean };
type Dog = { kind: "dog"; barks: boolean };
type Pet = Cat | Dog;

function isCat(pet: Pet): pet is Cat {
  return pet.kind === "cat";
}
```
The return annotation `pet is Cat` tells the checker how a true result narrows the argument. The implementation must make that promise truthful.

### Assertion functions
```ts
function assertString(value: unknown): asserts value is string {
  if (typeof value !== "string") throw new TypeError("Expected string");
}
```
An assertion function either completes normally with the asserted condition or throws/does not return.

### Non-null assertion
```ts
const node = document.querySelector("#app")!;
```
The postfix `!` removes null/undefined from the static type but adds no runtime check. Prefer an explicit check when absence is possible.

## 3. Object Type Tools

### Index signatures
```ts
type Scores = { [username: string]: number };
const scores: Scores = { ada: 10, grace: 9 };
```
Index signatures describe the value type for arbitrary keys. A string index signature also affects the compatibility of named properties.

### Readonly arrays and properties
```ts
function total(values: readonly number[]) {
  return values.reduce((sum, value) => sum + value, 0);
}
```
Readonly inputs communicate that the function will not mutate the collection through that reference.

### Enums and alternatives
```ts
enum Direction { Up, Down, Left, Right }
enum Role { Admin = "admin", Member = "member" }
type OrderStatus = "pending" | "paid" | "cancelled";
```
Numeric enums emit runtime objects and have reverse mappings in common emitted forms. String enums have string values. Literal unions are often simpler for serialized domain states. `const enum` has build-tool and library-publishing trade-offs; understand `preserveConstEnums` and isolated transpilation before using it.

### Mapped types
```ts
type Optional<T> = { [K in keyof T]?: T[K] };
type Mutable<T> = { -readonly [K in keyof T]: T[K] };
```
Mapped types iterate over keys and transform property modifiers or value types.

## 4. Control-Flow Modeling
The checker tracks reachability and assignments across branches. Narrowing is invalidated in some cases when mutable values can change or when aliases make assumptions unsafe.

```ts
type Result<T> =
  | { ok: true; value: T }
  | { ok: false; error: Error };

function unwrap<T>(result: Result<T>): T {
  if (result.ok) return result.value;
  throw result.error;
}
```

At trust boundaries, validate actual values before asserting domain types. A type predicate that checks only one property must not claim the entire object has been validated.

## 5. Real-World Applications
- Validating request payloads and environment variables.
- Handling DOM elements and browser events.
- Modeling state transitions and API results.
- Defining dictionary-like configuration objects.
- Building immutable data-processing functions.

## 6. Trade-offs
- Type guards are lightweight but must be correctly implemented.
- Runtime schema libraries provide richer validation but add dependencies and parsing cost.
- Enums provide named runtime values but can complicate emitted output and interop.
- Readonly APIs reduce accidental mutation but do not guarantee deep immutability.

## 7. Best Practices
- Narrow `unknown` values before use.
- Keep predicates small and truthful.
- Prefer discriminated unions for domain states.
- Avoid non-null assertions as a substitute for handling absence.
- Use readonly inputs when mutation is unnecessary.
- Choose enum or literal-union representation based on runtime and serialization needs.

## 8. Common Mistakes
- Treating `in` as proof that a property has the correct type.
- Writing a type predicate that overstates what was checked.
- Assuming `! ` performs a null check.
- Using numeric enums for values that cross JSON/API boundaries without explicit mapping.
- Assuming readonly is deep or runtime-enforced.

## 9. Interview Questions and Answers

**Q1. What is type narrowing?**  
It is the process by which control-flow checks refine a broad type, such as `string | number`, to a more specific type in a branch.

**Q2. Difference between `typeof` and `instanceof`?**  
`typeof` checks primitive/runtime categories. `instanceof` checks whether an object's prototype chain includes a constructor's prototype; it can be affected by realms and custom behavior.

**Q3. Does the `in` operator fully validate an object?**  
No. It checks property presence (including inherited properties), not the property's value type or the rest of the object's schema.

**Q4. What is a user-defined type guard?**  
A function returning a predicate such as `value is User`, allowing TypeScript to narrow the value when the function returns true.

**Q5. What is an assertion function?**  
A function with an `asserts condition` or `asserts value is Type` return annotation. If it returns normally, the checker assumes the asserted condition holds.

**Q6. What does the non-null assertion operator do?**  
It removes `null` and `undefined` from a static type at that expression. It does not check the value at runtime.

**Q7. What is an index signature?**  
It describes the type of values accessible through arbitrary keys, for example `{ [key: string]: number }`.

**Q8. Enum vs literal union?**  
Enums create a runtime representation and named members. Literal unions are type-only and often work naturally with JSON strings. Choose based on runtime needs and interoperability.

**Q9. What is a mapped type?**  
A type transformation that iterates over keys of an existing type, commonly using `keyof`, to create optional, readonly, or otherwise transformed properties.

**Q10. What does `readonly` mean for an array parameter?**  
The function cannot mutate the array through that reference using typed operations. It does not freeze the underlying array or prevent mutation through another alias.

**Q11. How do you ensure a switch handles every variant?**  
Use a discriminated union and an `assertNever` default branch. Adding a variant then produces a compile-time error until handled.

**Q12. How would you validate an unknown HTTP request body?**  
Treat it as `unknown` and validate its shape at runtime with guards or a schema validator; only pass the validated result into domain logic.

## 10. Practical Exercises
1. Write guards for a `string | Date` value and a `Cat | Dog` union.
2. Implement an assertion function for a positive integer.
3. Create a mapped type that makes all fields readonly.
4. Model an order lifecycle with a discriminated union and exhaustive switch.
5. Compare an enum and literal union for an API status field.

## 10. Implementation Walkthrough: Validate Unknown Input

External JSON, local storage, environment values, and form submissions should enter the program as `unknown`, not as a trusted application type.

```ts
type PaymentEvent = {
  type: 'payment.succeeded';
  paymentId: string;
  amountCents: number;
};

function isRecord(value: unknown): value is Record<string, unknown> {
  return typeof value === 'object' && value !== null;
}

function parsePaymentEvent(value: unknown): PaymentEvent {
  if (
    !isRecord(value) ||
    value.type !== 'payment.succeeded' ||
    typeof value.paymentId !== 'string' ||
    typeof value.amountCents !== 'number' ||
    !Number.isInteger(value.amountCents) ||
    value.amountCents < 0
  ) {
    throw new Error('Invalid payment event');
  }

  return {
    type: 'payment.succeeded',
    paymentId: value.paymentId,
    amountCents: value.amountCents,
  };
}
```

The function narrows the input step by step and returns a value whose runtime shape has been checked. For larger contracts, a runtime schema library can reduce repetitive checks and produce useful validation errors.

### Exhaustive handling

```ts
type Result<T> =
  | { status: 'success'; data: T }
  | { status: 'failure'; error: Error }
  | { status: 'pending' };

function assertNever(value: never): never {
  throw new Error(`Unexpected variant: ${String(value)}`);
}

function describeResult<T>(result: Result<T>): string {
  switch (result.status) {
    case 'success':
      return 'Completed';
    case 'failure':
      return result.error.message;
    case 'pending':
      return 'Still processing';
    default:
      return assertNever(result);
  }
}
```

If a new union member is added and not handled, the compiler reports that the value reaching `assertNever` is not `never`. This is especially useful for state machines and API response models.

## 11. Key Takeaways
- Narrowing is driven by runtime checks and control-flow analysis.
- Type predicates and assertion functions are promises that must match real checks.
- Mapped types transform object properties systematically.
- Type-level readonly and assertions do not replace runtime validation.

## Further Reading
- [Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [Enums](https://www.typescriptlang.org/docs/handbook/enums.html)
- [Mapped Types](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html)
