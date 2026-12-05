# Chapter 03: Interfaces, Type Aliases and Type Composition

## Learning Objectives
- Describe object contracts with interfaces and type aliases.
- Compose types with unions and intersections.
- Model finite states with literal and discriminated unions.
- Understand structural compatibility and excess-property checking.

## 1. Beginner: Object Contracts

### Interfaces
An interface describes the shape expected of an object.

```ts
interface User {
  id: string;
  name: string;
  email?: string;
  readonly createdAt: Date;
}

const user: User = { id: "u1", name: "Ada", createdAt: new Date() };
```

Properties can be optional (`?`) or readonly. Readonly restricts assignment through the typed reference; it is not runtime freezing.

### Type aliases
A type alias gives a name to any type expression.

```ts
type UserId = string;
type Point = { x: number; y: number };
type Status = "draft" | "published" | "archived";
```

Aliases can name primitives, unions, tuples, functions, and object shapes.

## 2. Intermediate: Composition

### Extending interfaces
```ts
interface Timestamped { createdAt: Date }
interface Article extends Timestamped {
  title: string;
  body: string;
}
```

Interfaces can extend multiple compatible object types. They can also be reopened through declaration merging, which can be useful for library augmentation but surprising in application code.

### Union and intersection
A union means a value can be one of several alternatives; an intersection means it must satisfy all combined requirements.

```ts
type Id = string | number;
type Named = { name: string };
type Audited = { createdAt: Date };
type AuditedUser = Named & Audited;
```

If two intersected properties have incompatible types, the resulting property may become impossible to satisfy.

### Discriminated unions
```ts
type Payment =
  | { kind: "card"; last4: string }
  | { kind: "bank"; accountEnding: string };

function describe(payment: Payment): string {
  switch (payment.kind) {
    case "card": return `Card ending ${payment.last4}`;
    case "bank": return `Bank ending ${payment.accountEnding}`;
  }
}
```
A shared literal property (the discriminant) lets control-flow analysis identify the correct variant.

## 3. Advanced: Structural Typing and Compatibility

### Structural typing
TypeScript mostly checks whether the required members exist and have compatible types.

```ts
interface HasName { name: string }
const candidate = { name: "Grace", department: "Engineering" };
const person: HasName = candidate; // OK
```

### Excess property checks
Fresh object literals receive an additional check to catch likely misspelled or unexpected properties.

```ts
interface Options { timeout: number }
// configure({ timeout: 1000, tiemout: 2000 }); // excess property error
const options = { timeout: 1000, debug: true };
configure(options); // structurally assignable
function configure(value: Options) {}
```
This is not exact-object typing. Assignability and excess-property checking are related but distinct checks.

### Type narrowing and exhaustive switches
```ts
function assertNever(value: never): never {
  throw new Error(`Unhandled variant: ${JSON.stringify(value)}`);
}

function label(status: Status): string {
  switch (status) {
    case "draft": return "Draft";
    case "published": return "Live";
    case "archived": return "Archived";
    default: return assertNever(status);
  }
}
```
Adding a new union member makes the default branch fail type checking until it is handled.

## 4. Expert: Designing Domain Models
- Prefer discriminated unions over loosely related optional properties when states have different valid data.
- Keep variants mutually meaningful and make invalid states difficult to represent.
- Use interfaces for extendable object contracts and declaration merging where appropriate.
- Use aliases for unions, intersections, primitives, tuples, and computed types.
- Avoid using a giant interface with many unrelated optional fields to represent several domain states.

Example of a robust request model:
```ts
type RequestState<T> =
  | { state: "idle" }
  | { state: "loading"; startedAt: number }
  | { state: "success"; data: T }
  | { state: "error"; message: string; retryable: boolean };
```

## 5. Real-World Applications
- Modeling order, payment, and authentication states.
- Defining frontend/backend contracts.
- Sharing base fields such as timestamps and identifiers.
- Making reducers and state machines exhaustive.
- Extending third-party library types.

## 6. Trade-offs
| Approach | Strength | Caution |
|---|---|---|
| Interface | Extendable object contract; declaration merging | Primarily describes object-like shapes |
| Type alias | Can name any type expression | Cannot be reopened through interface merging |
| Union | Represents alternatives | Consumers must narrow before using variant-specific members |
| Intersection | Combines requirements | Conflicting members can create unusable types |
| Optional-property model | Convenient for sparse data | Can permit invalid combinations |

## 7. Best Practices
- Use literal discriminants for state variants.
- Add exhaustive checks to important switches.
- Name domain concepts instead of repeating complex inline shapes.
- Keep optional properties optional only when absence is a valid state.
- Avoid treating excess-property checks as a security or runtime validation feature.

## 8. Common Mistakes
- Assuming interfaces and aliases are interchangeable in every feature.
- Using intersections when alternatives are intended (or unions when all properties are required).
- Assuming TypeScript uses nominal typing by default.
- Assuming an interface guarantees an exact object shape.
- Modeling mutually exclusive states with many optional properties.

## 9. Interview Questions and Answers

**Q1. What is the difference between an interface and a type alias?**  
Both can describe object shapes. Interfaces are designed for extension and declaration merging; aliases can represent unions, intersections, primitives, tuples, and arbitrary type expressions.

**Q2. Can an interface extend a type alias?**  
It can extend an alias when that alias resolves to a statically known object type with compatible members. It cannot extend a union type.

**Q3. What is declaration merging?**  
Multiple declarations with the same interface name can merge into one interface. This is useful for augmenting library types but should be used intentionally.

**Q4. What is the difference between union and intersection?**  
A union (`A | B`) accepts either alternative. An intersection (`A & B`) requires a value to satisfy both sets of requirements.

**Q5. What is structural typing?**  
Compatibility is based on members and their types rather than declared names. A value with the required shape can satisfy an interface without explicitly implementing it.

**Q6. Is TypeScript nominally typed?**  
Most everyday object compatibility is structural. Nominal-like distinctions can be modeled with private/protected class members or branded types.

**Q7. What is a discriminated union?**  
A union whose members share a literal property, such as `kind`, allowing the compiler to narrow to a specific variant.

**Q8. How do you ensure every union case is handled?**  
Use a switch and pass the default value to a function accepting `never`. If a new case is added, the unhandled value is no longer `never` and the checker reports it.

**Q9. What is excess property checking?**  
An additional check applied to fresh object literals assigned to a target type, intended to catch likely mistakes. It does not make object types exact.

**Q10. Why might an object variable with an extra property be assignable when a literal is rejected?**  
Structural compatibility only requires the target's members. Fresh literals get an extra excess-property check, while an existing variable is generally checked by assignability.

**Q11. When would you choose a union instead of many optional properties?**  
When each state has different valid fields or mutually exclusive data. A discriminated union makes invalid combinations harder to express and supports exhaustive handling.

**Q12. Can two interfaces with the same name cause a problem?**  
They merge, which may be intentional for module augmentation but can accidentally change a global or shared contract. Prefer scoped names and controlled augmentation.

## 10. Practical Exercises
1. Model a user profile with an interface and an equivalent type alias.
2. Create a `Notification` union for email, SMS, and push payloads.
3. Write an exhaustive formatter for an order-status union.
4. Demonstrate structural compatibility with an object that has additional properties.
5. Model a loading/success/error request state without invalid optional-field combinations.

## 11. Key Takeaways
- Interfaces and aliases both name contracts, but aliases can represent more kinds of types.
- Unions model alternatives; intersections combine requirements.
- Structural typing checks shape, not declared identity.
- Discriminated unions and `never` support robust exhaustive domain logic.

## Further Reading
- [Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)
- [Everyday Types: Unions](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types)
- [Type Compatibility](https://www.typescriptlang.org/docs/handbook/type-compatibility.html)
