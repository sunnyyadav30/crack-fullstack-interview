# Chapter 07: Advanced Types and Type-Level Programming

## Learning Objectives
- Use type operators to derive types from values and existing contracts.
- Understand conditional, mapped, indexed-access, and template-literal types.
- Apply `infer` and distributive conditional types.
- Recognize the limits of type-level computation.

## 1. Type Operators

### keyof, typeof, indexed access
```ts
const config = { host: "localhost", port: 3000, secure: false };
type Config = typeof config;
type ConfigKey = keyof Config;       // "host" | "port" | "secure"
type Port = Config["port"];         // number
type ConfigValue = Config[keyof Config]; // string | number | boolean
```
- `typeof` in a type position obtains the static type of a value.
- `keyof T` produces a union of property keys.
- `T[K]` obtains the type of a property or set of properties.

## 2. Conditional and Mapped Types

### Conditional types
```ts
type IsString<T> = T extends string ? true : false;
type A = IsString<"hello">; // true
type B = IsString<number>;  // false
```
A conditional type selects a type based on assignability.

### Mapped types and key remapping
```ts
type Nullable<T> = { [K in keyof T]: T[K] | null };
type Getters<T> = {
  [K in keyof T as K extends string ? `get${Capitalize<K>}` : never]:
    () => T[K]
};
```
Mapped types iterate over keys. The `as` clause remaps keys and can filter them by mapping to `never`.

### Template literal types
```ts
type EventName = "user" | "order";
type EventKey = `${EventName}:created`; // "user:created" | "order:created"
```
Template literal types combine literal unions into new string unions.

## 3. infer and Distribution

### infer
```ts
type ElementOf<T> = T extends readonly (infer Item)[] ? Item : never;
type Item = ElementOf<readonly ["a", "b"]>; // "a" | "b"
```
`infer` introduces a type variable inside the checked pattern, allowing extraction of nested types.

### Distributive conditional types
A conditional type distributes over a union when the checked type is a naked type parameter.

```ts
type ToArray<T> = T extends unknown ? T[] : never;
type Distributed = ToArray<string | number>; // string[] | number[]
type NotDistributed<T> = [T] extends [unknown] ? T[] : never;
```
Wrapping the type parameter in a tuple prevents distribution.

### Recursive types
```ts
type DeepReadonly<T> =
  T extends (...args: any[]) => unknown ? T :
  T extends readonly unknown[] ? { readonly [K in keyof T]: DeepReadonly<T[K]> } :
  T extends object ? { readonly [K in keyof T]: DeepReadonly<T[K]> } :
  T;
```
Recursive utility types need careful treatment of functions, arrays, maps, sets, dates, cycles, and compiler recursion limits. The example is educational, not a universal production implementation.

## 4. Type-Level Design
- Keep type computation bounded and understandable.
- Prefer runtime functions plus simple types over elaborate compile-time algorithms when the latter obscure intent.
- Add test cases for inferred types using tools such as `tsd` or compile-time assertion helpers.
- Be aware that conditional types over unions can distribute and produce surprising results.
- Use template literal types for strongly typed event names, routes, and key conventions when the set is manageable.

Example event map:
```ts
type Events = {
  "user:created": { id: string };
  "order:paid": { orderId: string; amount: number };
};

type EventName = keyof Events;
type EventPayload<K extends EventName> = Events[K];

function emit<K extends EventName>(name: K, payload: EventPayload<K>) {
  // publish to an event transport
}
emit("user:created", { id: "u1" });
// emit("user:created", { orderId: "o1" }); // type error
```

## 5. Real-World Applications
- Deriving API and event payload types from central schemas.
- Building typed route names and event keys.
- Creating utility types for immutable domain models.
- Extracting return, argument, and element types from libraries.
- Encoding relationships between keys and values in reusable APIs.

## 6. Trade-offs
- Advanced types improve compile-time precision but may slow type checking.
- Recursive utilities reduce repetition but are difficult to reason about.
- Template literal types improve autocomplete but can create huge unions.
- Type-level logic cannot replace runtime validation.

## 7. Best Practices
- Give complex types descriptive names and small responsibilities.
- Test public utility types with positive and negative examples.
- Prefer built-in utilities where they meet the need.
- Document surprising distribution and inference behavior.
- Avoid `any` in type-level utilities unless a deliberate boundary requires it.

## 8. Common Mistakes
- Forgetting that conditional types distribute over naked type parameters.
- Assuming `typeof` in type position is a runtime operation.
- Creating recursive types that hit compiler instantiation limits.
- Writing clever type puzzles that make APIs unusable.
- Assuming a compile-time type transformation validates a runtime object.

## 9. Interview Questions and Answers

**Q1. What does `keyof` do?**  
It creates a union of the keys of a type, such as `"id" | "name"` for an object type with those properties.

**Q2. What is indexed access typing?**  
It looks up a property type using `T[K]`. It can also form a union of value types using `T[keyof T]`.

**Q3. What is a conditional type?**  
A type expression that selects one branch based on whether a type is assignable to another: `T extends U ? X : Y`.

**Q4. What does `infer` do?**  
It declares a type variable inside a conditional type pattern so a nested type can be extracted.

**Q5. What is a distributive conditional type?**  
A conditional type with a naked type parameter on the left of `extends` distributes over each member of a union.

**Q6. How do you stop conditional type distribution?**  
Wrap the checked type in a tuple, such as `[T] extends [U] ? X : Y`.

**Q7. What are mapped types?**  
Types that iterate over keys, transforming values or modifiers, for example making every property readonly.

**Q8. What are template literal types useful for?**  
Creating constrained string patterns such as event names, route keys, and generated property names.

**Q9. What is key remapping?**  
Using `as` inside a mapped type to rename or filter generated keys.

**Q10. Can TypeScript implement arbitrary compile-time algorithms?**  
No. Type-level computation is bounded by compiler design and complexity limits. Very deep or expansive types can become slow or fail to instantiate.

**Q11. How would you type an event emitter so each event requires its own payload?**  
Define an event-to-payload map and make the event name a generic key; use the same key to derive the payload type, as in the example above.

**Q12. Should complex validation be implemented with conditional types?**  
No. Types disappear at runtime. Use runtime validation for incoming values and reserve type-level programming for expressing relationships in already typed code.

## 10. Practical Exercises
1. Derive a union of property values using `keyof` and indexed access.
2. Implement a `Nullable<T>` mapped type.
3. Create a conditional type that extracts array element types.
4. Demonstrate distributive and non-distributive conditional types.
5. Build an event map with strongly typed event names and payloads.

## 11. Key Takeaways
- Type operators derive types from existing values and structures.
- Conditional, mapped, and template literal types enable expressive transformations.
- `infer` extracts nested types; distribution explains union behavior.
- Type-level programming should improve APIs, not become an end in itself.

## 12. Designing and Testing Type-Level APIs

Advanced types are most valuable when they preserve a relationship that would otherwise be lost. A common example is a configuration object whose literal values should remain narrow while TypeScript checks that it satisfies a broader contract.

```ts
type RouteConfig = {
  path: `/${string}`;
  requiresAuth: boolean;
};

const routes = {
  home: { path: '/', requiresAuth: false },
  account: { path: '/account', requiresAuth: true },
  orders: { path: '/orders', requiresAuth: true },
} as const satisfies Record<string, RouteConfig>;

type RouteName = keyof typeof routes;
type RoutePath = (typeof routes)[RouteName]['path'];
// "/" | "/account" | "/orders"
```

The `satisfies` operator checks compatibility without widening the expression to the target type. `as const` preserves literal values and readonly properties. These operators solve different problems and are often useful together.

### Type-level tests

Types are erased at runtime, so ordinary unit tests cannot directly assert a type. A compile-time test can use assignment and `@ts-expect-error`:

```ts
type EventMap = {
  'user:created': { userId: string };
  'invoice:paid': { invoiceId: string; cents: number };
};

type EventName = keyof EventMap;

function publish<K extends EventName>(
  name: K,
  payload: EventMap[K],
) {
  // Send to an event transport.
}

publish('user:created', { userId: 'u-1' });
publish('invoice:paid', { invoiceId: 'i-1', cents: 500 });

// @ts-expect-error: user:created requires userId
publish('user:created', { invoiceId: 'i-1', cents: 500 });
```

If the line marked with `@ts-expect-error` stops producing an error, TypeScript reports the directive as unused. This makes it useful for protecting public type contracts in CI.

For published libraries, tools such as `tsd` can provide a dedicated type-test suite. Test both valid inference and invalid usage; only testing that code compiles can miss overly permissive APIs.

### Avoid over-generalized recursive utilities

A recursive type such as `DeepReadonly<T>` is not automatically correct for every JavaScript object. A production implementation must decide how to handle:
- Functions and constructors.
- Tuples and readonly arrays.
- `Date`, `Map`, `Set`, and typed arrays.
- Branded types and class instances.
- Recursive and mutually recursive object shapes.

Document the supported input domain. Prefer a smaller utility with explicit guarantees over a universal-looking type that behaves unexpectedly.

## Further Reading
- [Creating Types from Types](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)
- [Conditional Types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html)
- [Template Literal Types](https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html)
