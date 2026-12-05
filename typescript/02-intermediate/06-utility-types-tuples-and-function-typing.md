# Chapter 06: Utility Types, Tuples and Function Typing

## Learning Objectives
- Apply built-in utility types to transform existing contracts.
- Model tuples and function signatures precisely.
- Understand overloads, callable types, and function compatibility.
- Design APIs that are easy to call and hard to misuse.

## 1. Utility Types

Utility types transform existing types rather than duplicating their structure.

```ts
interface User {
  id: string;
  name: string;
  email: string;
  active: boolean;
}

type UserDraft = Partial<User>;
type UserSummary = Pick<User, "id" | "name">;
type UserWithoutEmail = Omit<User, "email">;
type UserDirectory = Record<string, User>;
```

Common utilities:
- `Partial<T>`: makes properties optional.
- `Required<T>`: makes properties required.
- `Readonly<T>`: makes properties readonly.
- `Pick<T, K>`: selects keys.
- `Omit<T, K>`: removes keys.
- `Record<K, V>`: maps keys to a value type.

## 2. More Utility Types

```ts
type OnlyStrings = Extract<string | number | boolean, string>;
type WithoutNull = NonNullable<string | null | undefined>;
type HandlerArgs = Parameters<(id: string, force?: boolean) => void>;
type HandlerResult = ReturnType<() => Promise<User>>;
type UserConstructorArgs = ConstructorParameters<typeof UserService>;
type ServiceInstance = InstanceType<typeof UserService>;
type Settled = Awaited<Promise<Promise<User>>>;
```

- `Exclude<T, U>` removes union members assignable to `U`.
- `Extract<T, U>` retains members assignable to `U`.
- `NonNullable<T>` removes null and undefined.
- `Parameters<F>` and `ReturnType<F>` inspect function signatures.
- `ConstructorParameters<C>` and `InstanceType<C>` inspect constructors.
- `Awaited<T>` recursively models promise unwrapping.

## 3. Tuples and Function Types

### Tuple features
```ts
type Command = [name: string, ...args: string[]];
type MaybePair = [string, number?];
type ReadonlyPoint = readonly [x: number, y: number];
```
Tuples can have labels, optional elements, rest elements, and readonly modifiers. Variadic tuple types allow tuple composition.

### Function signatures and overloads
```ts
function parse(value: string): string[];
function parse(value: string, separator: string): string[];
function parse(value: string, separator = ","): string[] {
  return value.split(separator);
}
```
Callers see overload signatures; the implementation signature is not directly callable from outside. Keep overloads consistent with implementation behavior.

### Callable and construct signatures
```ts
type Formatter = {
  (value: number): string;
  currency: string;
};

interface Constructor<T> {
  new (...args: unknown[]): T;
}
```
Callable object types combine a call signature with properties. Construct signatures describe values used with `new`.

### Function compatibility and variance
Under strict function checking, parameter positions are checked more safely (with method-related compatibility exceptions retained for practical reasons). A function accepting a broader input can generally stand in where a narrower input is expected; a function accepting only a narrow input cannot safely replace one expected to handle broader inputs. Return values are covariant in common assignability scenarios: a more specific return can satisfy a broader expected return.

## 4. Designing Function APIs
- Prefer a single options object when a function has several optional or evolving parameters.
- Use overloads only when they provide materially different call-site inference or return types.
- Avoid overload sets that are ambiguous or impossible to maintain.
- Use utility types to derive contracts from a canonical source of truth.
- Be cautious when exposing internal implementation types as public library API.

## 5. Real-World Applications
- Deriving create/update DTOs from entity types.
- Building typed route handlers and event callback signatures.
- Defining configuration maps with `Record`.
- Preserving tuple relationships in middleware pipelines.
- Extracting types from existing SDK functions.

## 6. Trade-offs
- Utility types reduce duplication but can make derived types harder to inspect.
- Overloads improve call-site precision but add maintenance burden.
- Tuples are precise for positional protocols but less self-documenting than objects.
- Broad function compatibility can surprise when callbacks consume mutable data.

## 7. Best Practices
- Derive DTOs from canonical domain types when semantics truly match.
- Do not expose sensitive fields merely because `Omit` was forgotten.
- Prefer named options objects for complex functions.
- Test overloads at call sites and keep implementation behavior aligned.
- Enable `strictFunctionTypes` through strict mode.

## 8. Common Mistakes
- Assuming `Partial<T>` recursively makes nested properties partial.
- Using `Omit` as a security filter for runtime serialization.
- Writing overloads without a compatible implementation.
- Confusing `ReturnType` of an async function (a Promise) with its awaited value.
- Overusing tuples for complex domain records.

## 9. Interview Questions and Answers

**Q1. What are TypeScript utility types?**  
Built-in generic types that transform or inspect existing types, such as `Partial`, `Pick`, `Omit`, and `ReturnType`.

**Q2. What is the difference between `Pick` and `Omit`?**  
`Pick<T, K>` keeps selected keys; `Omit<T, K>` removes selected keys.

**Q3. Is `Partial<T>` deep?**  
No. It makes only the top-level properties optional. A recursive custom type is needed for deep transformations, with care around arrays, functions, and special objects.

**Q4. What does `Record<K, V>` do?**  
It creates an object type whose keys are from `K` and whose values are `V`, useful for dictionaries and exhaustive maps.

**Q5. Difference between `Exclude` and `Omit`?**  
`Exclude` filters union members by assignability. `Omit` removes object property keys.

**Q6. What does `Awaited<T>` represent?**  
The type obtained by recursively unwrapping promise-like values, similar to the value received after awaiting.

**Q7. What are function overloads?**  
Multiple public call signatures for one implementation, allowing different accepted argument shapes and return types.

**Q8. Why is the overload implementation signature not visible to callers?**  
The overload declarations define the public API. The implementation signature exists to type-check the implementation body and is not an additional call signature.

**Q9. When would you use a tuple instead of an array?**  
When positions have distinct known meanings or types, such as a key/value pair. Use arrays for homogeneous variable-length collections.

**Q10. What is function parameter variance?**  
It describes how parameter types may vary when assigning one function to another. A callback must be able to handle every input the caller may provide; strict function checking catches unsafe substitutions.

**Q11. What is the difference between `Parameters<F>` and `ReturnType<F>`?**  
The former extracts a function's parameter tuple; the latter extracts its declared return type. For async functions, the return type is usually a Promise type; use `Awaited<ReturnType<F>>` for the resolved value type.

**Q12. How would you model an update endpoint?**  
Create an update DTO with only editable fields, for example `type UpdateUser = Partial<Pick<User, "name" | "email">>`, and validate the actual request at runtime.

## 10. Practical Exercises
1. Create create/update/list DTOs from a single `Product` type.
2. Implement an overloaded `format` function for dates and numbers.
3. Use `Parameters` and `ReturnType` to derive a wrapper's signature.
4. Model a command tuple with a rest element.
5. Write a generic helper that accepts a constructor and returns an instance.

## 10. Implementation Walkthrough: Derive Safe Update Contracts

A common API needs to accept only a subset of an entity's fields for updates. Utility types help derive that contract from one source of truth:

```ts
type User = {
  id: string;
  email: string;
  displayName: string;
  role: 'member' | 'admin';
  createdAt: Date;
};

type UserCreateInput = Pick<User, 'email' | 'displayName'>;
type UserUpdateInput = Partial<Pick<User, 'email' | 'displayName'>>;
type PublicUser = Omit<User, 'createdAt'>;
type UserById = Record<string, PublicUser>;
```

The API should still validate the incoming payload at runtime. Utility types prevent accidental compile-time misuse inside typed code; they do not sanitize JSON received over HTTP.

### Tuple types preserve parameter relationships

```ts
type Coordinates = readonly [latitude: number, longitude: number];

function distanceFromOrigin([latitude, longitude]: Coordinates) {
  return Math.hypot(latitude, longitude);
}

const point: Coordinates = [12.97, 77.59];
distanceFromOrigin(point);
```

A tuple expresses a fixed sequence with position-specific types. A normal `number[]` would allow any length and would not communicate which coordinate appears first.

### Overloads versus union parameters

Use overloads when the return type depends on the specific input form:

```ts
function parseValue(value: string): string[];
function parseValue(value: number): number;
function parseValue(value: string | number): string[] | number {
  if (typeof value === 'string') return value.split(',');
  return value * 2;
}

const parts = parseValue('a,b'); // string[]
const doubled = parseValue(4);   // number
```

Do not add overloads when a single union signature communicates the contract clearly. Overloads are useful when they preserve a meaningful input/output relationship that a broad union return type would lose.

## 11. Key Takeaways
- Utility types let contracts be composed instead of copied.
- Tuple types model fixed positional relationships.
- Overloads expose multiple precise call signatures.
- Function variance matters when passing callbacks across API boundaries.

## Further Reading
- [Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
- [More on Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)
- [Type Compatibility](https://www.typescriptlang.org/docs/handbook/type-compatibility.html)
