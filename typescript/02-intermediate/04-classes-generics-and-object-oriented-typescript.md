# Chapter 04: Classes, Generics and Object-Oriented TypeScript

## Learning Objectives
- Implement classes, inheritance, interfaces, and abstract contracts.
- Understand TypeScript access modifiers and their runtime limitations.
- Build reusable generic functions, classes, and interfaces.
- Use constraints and inference to preserve useful type information.

## 1. Classes and Constructors

```ts
class User {
  constructor(
    public readonly id: string,
    public name: string
  ) {}

  rename(nextName: string): void {
    this.name = nextName;
  }
}
const user = new User("u1", "Ada");
```

Parameter properties combine constructor parameters with property declarations. `readonly` prevents reassignment through the type after initialization.

### Access modifiers
- `public`: accessible everywhere; default.
- `private`: TypeScript-enforced access restriction.
- `protected`: accessible in the class and subclasses.
- ECMAScript `#private`: runtime-enforced private field.

```ts
class Wallet {
  #balance = 0;
  deposit(amount: number) {
    if (amount <= 0) throw new Error("Positive amount required");
    this.#balance += amount;
  }
}
```
TypeScript's `private` is primarily a compile-time restriction; JavaScript `#` fields provide runtime privacy.

## 2. Inheritance and Abstraction

```ts
interface Serializable {
  serialize(): string;
}

abstract class Entity implements Serializable {
  constructor(public readonly id: string) {}
  abstract serialize(): string;
}

class Invoice extends Entity {
  constructor(id: string, public total: number) {
    super(id);
  }
  serialize() {
    return JSON.stringify({ id: this.id, total: this.total });
  }
}
```

- `extends` inherits implementation and members from a base class.
- `implements` checks that a class satisfies a contract; it does not add implementation.
- Abstract classes cannot be instantiated directly and may require subclasses to implement abstract members.
- Static members belong to the class constructor, not an instance.
- Getters and setters provide property-like access with controlled behavior.

Use inheritance for genuine substitutability and shared behavior. Prefer composition when behavior needs to be combined flexibly.

## 3. Generics

Generics parameterize types so reusable code preserves the relationship between inputs and outputs.

### Generic functions
```ts
function first<T>(items: readonly T[]): T | undefined {
  return items[0];
}
const name = first(["Ada", "Grace"]); // string | undefined
```

### Constraints
```ts
function getProperty<T, K extends keyof T>(object: T, key: K): T[K] {
  return object[key];
}
const account = { id: "a1", balance: 50 };
const balance = getProperty(account, "balance"); // number
```
`K extends keyof T` restricts the key to keys actually present on `T`; indexed access `T[K]` preserves the property's type.

### Generic interfaces and classes
```ts
interface Repository<T, Id> {
  get(id: Id): Promise<T | undefined>;
  save(value: T): Promise<void>;
}

class MemoryRepository<T extends { id: string }>
  implements Repository<T, string> {
  private values = new Map<string, T>();
  async get(id: string) { return this.values.get(id); }
  async save(value: T) { this.values.set(value.id, value); }
}
```

### Defaults and inference
```ts
type Page<T, Metadata = {}> = {
  items: T[];
  metadata: Metadata;
};
```
Type arguments are often inferred. Add explicit type arguments when inference is ambiguous or a public contract should be made clear.

## 4. Generic API Design
- Constrain only what the implementation truly requires.
- Prefer inference-friendly parameter positions.
- Avoid unnecessary generic parameters that do not connect multiple types.
- Use variance-aware APIs and readonly inputs when mutation is not needed.
- Keep generic abstractions simpler than the repeated code they replace.

A generic function should preserve relationships, not merely decorate a value with a type parameter.

## 5. Real-World Applications
- Repository and service abstractions.
- Typed event buses and data stores.
- Reusable API response wrappers.
- Domain entities and polymorphic behavior.
- Generic table, form, and list components.

## 6. Trade-offs
| Technique | Benefit | Cost |
|---|---|---|
| Inheritance | Shared implementation | Tight coupling and fragile hierarchies |
| Interface contract | Decoupled implementation | Does not provide runtime behavior |
| Generics | Reuse with type relationships | More complex signatures |
| Abstract class | Shared base behavior and enforced members | Single class inheritance |
| `#private` fields | Runtime privacy | Different ergonomics and target/runtime constraints |

## 7. Best Practices
- Favor composition over deep inheritance.
- Use `implements` to document class contracts.
- Prefer `unknown` to `any` in generic boundaries.
- Use `readonly` parameters/collections when mutation is unnecessary.
- Design generic constraints from actual operations.
- Use ECMAScript private fields for runtime encapsulation when needed.

## 8. Common Mistakes
- Believing `implements` creates missing methods.
- Assuming TypeScript `private` is runtime security.
- Adding generic parameters that do not affect the result.
- Using `any` inside a generic and losing type relationships.
- Overusing inheritance for unrelated shared behavior.

## 9. Interview Questions and Answers

**Q1. What is the difference between `extends` and `implements`?**  
For classes, `extends` inherits a base class's members and implementation. `implements` checks that the class conforms to a type contract without generating implementation.

**Q2. What are TypeScript access modifiers?**  
`public`, `private`, and `protected` control access at the type-checking level. JavaScript `#private` fields enforce privacy at runtime.

**Q3. What is an abstract class?**  
A class that cannot be instantiated directly and can declare abstract members that concrete subclasses must implement.

**Q4. Interface vs abstract class?**  
An interface defines a structural contract without runtime implementation. An abstract class can provide shared implementation, state, and constructors, but consumes the class inheritance slot.

**Q5. What are generics?**  
Generics parameterize a function, interface, or class over types so code can be reused while preserving input/output relationships.

**Q6. Why use `<T>` instead of `any`?**  
A generic preserves the relationship between values. With `any`, the checker loses that relationship and permits unsafe operations.

**Q7. Explain `K extends keyof T`.**  
It constrains `K` to valid property keys of `T`. Combined with `T[K]`, it returns the exact type associated with the selected key.

**Q8. What is a generic constraint?**  
A requirement on a type parameter, such as `T extends { id: string }`, allowing implementation code to safely access the required member.

**Q9. What are default generic parameters?**  
Fallback types used when a caller does not supply a type argument, for example `Page<User>` using the default metadata type.

**Q10. When should you avoid generics?**  
When a type parameter does not preserve a meaningful relationship or the abstraction is used only once and makes the API harder to understand.

**Q11. How would you type a reusable repository?**  
Use `Repository<Entity, Id>` with operations such as `get(id: Id): Promise<Entity | undefined>` and `save(entity: Entity)`, adding constraints only if the implementation needs specific entity properties.

**Q12. Is TypeScript `private` secure for secrets?**  
No. It is not a security boundary and does not protect secrets from runtime inspection. Use appropriate runtime encapsulation and never ship secrets to an untrusted client.

## 10. Practical Exercises
1. Build a `Shape` abstract class with `Circle` and `Rectangle` implementations.
2. Define a generic `Repository<T, Id>` interface.
3. Implement a generic `getProperty` function using `keyof` and indexed access.
4. Compare a TypeScript `private` property with an ECMAScript `#private` field.
5. Create a generic in-memory cache that preserves key and value types.

## 10. Implementation Walkthrough: A Typed Repository

Generics let a reusable abstraction preserve the relationship between an entity and its identifier without losing the concrete entity type.

```ts
interface Entity {
  id: string;
}

interface Repository<T extends Entity> {
  findById(id: T['id']): Promise<T | null>;
  save(entity: T): Promise<void>;
}

type Customer = Entity & {
  email: string;
  displayName: string;
};

class InMemoryRepository<T extends Entity> implements Repository<T> {
  private readonly records = new Map<string, T>();

  async findById(id: string): Promise<T | null> {
    return this.records.get(id) ?? null;
  }

  async save(entity: T): Promise<void> {
    this.records.set(entity.id, entity);
  }
}

const customers = new InMemoryRepository<Customer>();
await customers.save({
  id: 'c-1',
  email: 'ada@example.com',
  displayName: 'Ada',
});

const customer = await customers.findById('c-1');
// customer: Customer | null
```

The constraint `T extends Entity` guarantees that every stored value has an identifier. The repository still preserves the more specific `Customer` type at call sites.

This is a useful pattern, but do not create a generic repository for every database table automatically. A domain-specific query may be clearer and safer than a generic abstraction that hides important business rules.

### TypeScript types versus runtime classes

Classes exist at runtime and can create objects. Interfaces, aliases, and generic parameters are erased during compilation. Use a class when runtime identity or behavior is required; use interfaces and type aliases to describe contracts without creating runtime values.

## 11. Key Takeaways
- Classes provide runtime behavior; interfaces and `implements` provide compile-time contracts.
- TypeScript access modifiers are not all runtime privacy mechanisms.
- Generics preserve relationships across reusable APIs.
- Constraints should reflect the minimum operations an implementation needs.

## Further Reading
- [Classes](https://www.typescriptlang.org/docs/handbook/2/classes.html)
- [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
