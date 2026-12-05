# Chapter 08 — Objects, Prototypes and Inheritance

## Learning Objectives

Understand JavaScript objects as property collections with identity, inspect property descriptors, explain prototype delegation, and compare constructor functions, Object.create, and class syntax.

## 1. Objects and Properties

### 1.1 Creating objects

```js
const user = {
  name: "Asha",
  active: true,
  greet() {
    return `Hello, ${this.name}`;
  }
};

console.log(user.greet());
```

Objects associate property keys with values. Property keys are strings or symbols. Numbers used as property names are converted to strings in ordinary object property definitions.

### 1.2 Property access

```js
user.name;
user["active"];

const field = "name";
user[field];
```

Dot notation is suitable for known identifier-like names. Bracket notation supports computed keys and names that are not valid identifier syntax.

### 1.3 Add, update and delete

```js
user.role = "editor";
user.active = false;
delete user.role;
```

Use deletion deliberately. In performance-sensitive structures, repeatedly changing object shapes may affect engine optimizations, but application design should be driven by evidence rather than folklore.

### 1.4 Object identity

```js
const first = { id: 1 };
const second = first;

second.id = 2;
console.log(first.id); // 2
```

Assignment copies the reference value, not the object itself.

## 2. Property Descriptors and Prototypes

### 2.1 Property descriptors

Ordinary data properties have attributes:
- `value`
- `writable`
- `enumerable`
- `configurable`

```js
const account = {};
Object.defineProperty(account, "id", {
  value: 101,
  writable: false,
  enumerable: true,
  configurable: false
});
```

Accessor properties use `get` and/or `set` instead of a data value.

```js
const person = {
  firstName: "Asha",
  lastName: "Rao",
  get fullName() {
    return `${this.firstName} ${this.lastName}`;
  }
};
```

### 2.2 Enumerability and key inspection

- `Object.keys`: own enumerable string keys.
- `Object.getOwnPropertyNames`: own string keys, including non-enumerable ones.
- `Object.getOwnPropertySymbols`: own symbol keys.
- `Reflect.ownKeys`: all own string and symbol keys.

### 2.3 Prototype delegation

An object can delegate property lookup to another object, its prototype.

```js
const sharedBehavior = {
  describe() {
    return `User: ${this.name}`;
  }
};

const user = Object.create(sharedBehavior);
user.name = "Asha";

console.log(user.describe());
```

The prototype chain is searched when a property is not found as an own property.

```mermaid
flowchart TD
    A[user instance] -->|prototype| B[sharedBehavior]
    B -->|prototype| C[Object.prototype]
    C -->|prototype| D[null]
```

The final prototype is null. Some objects, such as those created with Object.create(null), have no prototype.

### 2.4 Shadowing

An own property can shadow a property inherited from the prototype:

```js
const base = { role: "reader" };
const editor = Object.create(base);
editor.role = "editor";

console.log(editor.role); // "editor"
console.log(base.role);   // "reader"
```

### 2.5 hasOwn

Prefer `Object.hasOwn(object, key)` to determine whether a property belongs directly to an object.

```js
const data = Object.create({ inherited: true });
data.own = true;

Object.hasOwn(data, "own");       // true
Object.hasOwn(data, "inherited"); // false
```

## 3. Constructors and Classes

### 3.1 Constructor functions

Before class syntax, constructor functions were commonly used with `new`.

```js
function User(name) {
  this.name = name;
}

User.prototype.greet = function () {
  return `Hello, ${this.name}`;
};

const user = new User("Asha");
```

The constructor's prototype object becomes the prototype of instances created with new.

### 3.2 What new does

At a conceptual level, `new Constructor(...args)`:
1. Creates a new object whose prototype is Constructor.prototype.
2. Calls the constructor with this bound to the new object.
3. Uses the returned object if the constructor explicitly returns an object; otherwise uses the created object.

Class constructors require new and cannot be called as ordinary functions.

### 3.3 Class syntax

```js
class User {
  constructor(name) {
    this.name = name;
  }

  greet() {
    return `Hello, ${this.name}`;
  }
}

const user = new User("Asha");
```

Class syntax is built on JavaScript's prototype-based object model. Methods are generally defined on the prototype rather than copied onto every instance.

### 3.4 Inheritance

```js
class Admin extends User {
  deleteAccount() {
    return `Deleting account for ${this.name}`;
  }
}
```

Derived constructors must call `super()` before accessing `this`.

### 3.5 Static members and private fields

```js
class TokenStore {
  #token = null;

  set(value) {
    this.#token = value;
  }

  hasToken() {
    return this.#token !== null;
  }

  static create() {
    return new TokenStore();
  }
}
```

Private fields are language-enforced private elements, not ordinary string-named properties.

## 4. Object Model and Design Trade-offs

### 4.1 Composition versus inheritance

Inheritance can express a stable "is-a" relationship, but deep hierarchies couple classes and make changes difficult.

Composition combines smaller objects or functions:

```js
const canLog = logger => ({
  log(message) {
    logger.write(message);
  }
});

const canRetry = retryPolicy => ({
  retry(operation) {
    return retryPolicy.run(operation);
  }
});
```

Prefer composition when capabilities can be combined independently. Use inheritance when the subtype relationship and substitution behavior are genuinely coherent.

### 4.2 Freezing and sealing

- `Object.preventExtensions`: prevents adding own properties.
- `Object.seal`: prevents adding/removing properties and makes own properties non-configurable.
- `Object.freeze`: additionally makes own data properties non-writable.

These operations are shallow. Nested objects can still mutate unless separately protected.

### 4.3 Prototype pollution awareness

Prototype pollution occurs when unsafe input causes unexpected properties to be written into a prototype or inherited object structure. Avoid merging untrusted keys blindly into ordinary objects. Validate keys, use safe data structures, and consider `Map` for arbitrary key-value collections.

### 4.4 Map versus object

| Use case | Object | Map |
|---|---|---|
| Structured record with known fields | Strong fit | Usually unnecessary |
| Arbitrary dynamic keys | Requires care | Strong fit |
| Non-string keys | Symbols or conversion | Any value |
| Direct size property | No built-in size | size |
| JSON serialization | Native JSON support for enumerable string properties | Requires conversion |

### 4.5 Object model debugging

Use:
- `Object.getPrototypeOf` to inspect the prototype.
- `Object.getOwnPropertyDescriptor` for property attributes.
- `Object.hasOwn` to distinguish own from inherited properties.
- `Reflect.ownKeys` to list all own keys.

## 5. Best Practices

- Use object literals for simple structured records.
- Use Map for dynamic key-value collections when its semantics fit.
- Prefer Object.hasOwn for own-property checks.
- Avoid mutating prototypes globally.
- Favor composition over deep inheritance.
- Keep class invariants explicit.
- Use private fields for internal class state when appropriate.
- Validate untrusted object keys and payloads.

## 6. Common Mistakes

- Assuming assignment clones an object.
- Confusing an instance's prototype with a constructor's prototype property.
- Assuming class syntax replaces the prototype model.
- Forgetting super() in derived constructors.
- Using for...in without checking ownership.
- Treating Object.freeze as deep immutability.
- Merging arbitrary untrusted keys into sensitive objects.

## 7. Interview Questions and Answers

### Foundational questions
**1. What is a JavaScript object?**  
A value with identity and a collection of string- or symbol-keyed properties.

**2. How are objects assigned?**  
The reference value is copied; both variables can refer to the same underlying object.

**3. What is a prototype?**  
An object used as a delegate during property lookup.

**4. What is property shadowing?**  
An own property takes precedence over a property of the same key inherited from the prototype chain.

**5. How do you check whether a property is own?**  
Use Object.hasOwn(object, key).

### Applied understanding questions
**6. What are property descriptors?**  
Metadata controlling a property's value or accessor and attributes such as writable, enumerable, and configurable.

**7. What does Object.create do?**  
It creates an object with a specified prototype.

**8. What is the prototype chain?**  
The sequence of prototypes searched during property lookup until a property is found or null is reached.

**9. What is the difference between Object.keys and Reflect.ownKeys?**  
Object.keys returns own enumerable string keys; Reflect.ownKeys returns all own string and symbol keys.

**10. Where are class methods stored?**  
Ordinary instance methods are defined on the class prototype, not copied as own properties to each instance.

### Internals and debugging questions
**11. What does new do?**  
It creates an object with the constructor's prototype, invokes the constructor with that object as this, and returns the object unless the constructor returns another object.

**12. Are JavaScript classes purely syntactic sugar?**  
They build on the prototype model but include semantics such as strict-mode class bodies, constructor requirements, private fields, and method definitions.

**13. What is the difference between freeze and seal?**  
Seal prevents adding/removing properties and makes them non-configurable; freeze also makes data properties non-writable. Both are shallow.

**14. What is prototype pollution?**  
An attack or bug where unsafe property assignment modifies prototypes and influences unrelated objects' property lookup.

**15. When would you choose Map over object?**  
For dynamic key-value collections with arbitrary key types, convenient size, and predictable collection APIs.

### Engineering scenario questions
**16. Why can deep inheritance be difficult to maintain?**  
It couples subclasses to base-class behavior and can create fragile hierarchies where changes have broad effects.

**17. When is composition preferable?**  
When independent capabilities can be combined without creating a rigid subtype hierarchy.

**18. How do you inspect a property's descriptor?**  
Use Object.getOwnPropertyDescriptor(object, key).

**19. Why is Object.freeze not deep immutability?**  
It only affects the object's own properties; nested referenced objects remain independently mutable.

**20. How can code defend against prototype pollution?**  
Validate untrusted keys, avoid unsafe generic merges, use safe dictionary patterns or Map, and keep prototypes out of untrusted data paths.

## 8. Practical Exercises

1. Create an object with data and accessor properties.
2. Inspect its own property descriptors.
3. Create two objects sharing behavior through Object.create.
4. Demonstrate property shadowing.
5. Implement a constructor function and then rewrite it as a class.
6. Add a private class field and enforce a simple invariant.
7. Compare Object, Map, and Object.create(null) for a dictionary use case.
8. Demonstrate why Object.freeze is shallow.
9. Inspect a prototype chain using Object.getPrototypeOf.
10. Write a safe merge helper that rejects dangerous keys.

## Key Takeaways

- Objects have identity and own properties.
- Property lookup follows the prototype chain.
- Class syntax uses the prototype-based object model.
- Property descriptors control access and enumeration behavior.
- Composition, Map, and defensive key handling are important design tools.
