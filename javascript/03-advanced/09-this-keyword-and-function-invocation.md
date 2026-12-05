# Chapter 09 — The this Keyword and Function Invocation

## Learning Objectives

Understand how JavaScript determines `this`, distinguish call-site binding from lexical binding, and use call, apply, and bind without confusing receiver behavior.

## 1. What Is this?

In a regular function, `this` is generally determined by how the function is called, not where it was defined.

```js
const user = {
  name: "Asha",
  greet() {
    return `Hello, ${this.name}`;
  }
};

user.greet(); // "Hello, Asha"
```

Here the call expression uses user as the receiver, so this refers to user.

## 2. The Main Binding Rules

A useful mental model for ordinary functions:

### 2.1 Default binding

```js
function showThis() {
  console.log(this);
}

showThis();
```

In strict mode, a plain function call has `this === undefined`. In non-strict functions, default binding substitutes the global object. ES modules are strict mode.

### 2.2 Implicit binding

```js
const account = {
  owner: "Asha",
  describe() {
    return this.owner;
  }
};

account.describe(); // "Asha"
```

The object immediately to the left of the call expression supplies the receiver. Extracting the method loses that call-site receiver:

```js
const describe = account.describe;
describe(); // undefined in strict mode (access result depends on body)
```

### 2.3 Explicit binding: call and apply

```js
function introduce(city, role) {
  return `${this.name} from ${city}, ${role}`;
}

const person = { name: "Asha" };

introduce.call(person, "Pune", "Engineer");
introduce.apply(person, ["Pune", "Engineer"]);
```

- `call` accepts arguments individually.
- `apply` accepts an array-like argument list.

### 2.4 bind

```js
const introduceAsha = introduce.bind(person, "Pune");
introduceAsha("Engineer");
```

Bind returns a new function with a fixed this value and optionally pre-filled leading arguments. Repeated bind does not replace the already bound receiver.

### 2.5 new binding

When a function is called with `new`, a new object is created and used as this for the constructor invocation, subject to constructor return rules.

```js
function User(name) {
  this.name = name;
}

const user = new User("Asha");
```

## 3. Arrow Functions and Lexical this

Arrow functions do not establish their own this. They capture this from the surrounding lexical context.

```js
const timer = {
  seconds: 0,
  start() {
    setInterval(() => {
      this.seconds += 1;
    }, 1000);
  }
};
```

The arrow callback uses the this from start's invocation.

An arrow function is not a drop-in replacement for every method:

```js
const object = {
  value: 10,
  regularMethod() {
    return this.value;
  },
  arrowMethod: () => this.value
};
```

The arrow's this comes from the outer context, not object.

### 3.1 Event handlers

Traditional DOM event listeners often receive the event target/current target as this for non-arrow callbacks, depending on the handler API. Arrow callbacks keep lexical this. Prefer using `event.currentTarget` when the target is the intended element; this topic concerns browser APIs and is host-specific.

### 3.2 Bound functions

A bound function stores its receiver and optionally initial arguments. Bound functions are useful for callbacks passed to APIs that invoke a function without the original object receiver.

```js
const service = {
  prefix: "[service]",
  log(message) {
    console.log(this.prefix, message);
  }
};

const onLog = service.log.bind(service);
onLog("ready");
```

## 4. Reliable Receiver Design

### 4.1 Do not rely on accidental call-site behavior

Prefer APIs that make dependencies explicit. If a function needs a specific receiver, bind it intentionally or redesign it to accept the dependency as an argument.

### 4.2 Class methods and callback extraction

```js
class Controller {
  constructor() {
    this.state = "ready";
    this.handle = this.handle.bind(this);
  }

  handle() {
    return this.state;
  }
}
```

Alternatives include binding at the call site or using an arrow class field where supported by the target toolchain/runtime. Each has allocation and testability trade-offs.

### 4.3 Constructor edge cases

- Arrow functions cannot be constructors.
- Calling a class constructor without new throws.
- A constructor that explicitly returns an object can replace the newly created result.
- A bound constructor can still be used with new in supported semantics; the bound this is ignored for construction, while bound arguments are applied.

### 4.4 Debugging this

Trace:
1. Is the function an arrow or an ordinary function?
2. Is it invoked with new?
3. Is it called through an object property?
4. Is it called through call/apply/bind?
5. Is it a plain call in strict or non-strict code?

## 5. Best Practices

- Use method syntax for object behavior that depends on the receiver.
- Use arrows for callbacks that should inherit surrounding this.
- Bind methods when passing them as detached callbacks.
- Prefer event.currentTarget or explicit arguments when clearer than this.
- Avoid mixing arrow functions and methods without understanding their receiver semantics.
- Test callback behavior at the actual API boundary.

## 6. Common Mistakes

- Assuming this is determined by where a function is defined.
- Extracting a method and expecting its original receiver to remain.
- Using an arrow function as a constructor.
- Expecting call/apply to change this for an arrow function.
- Assuming bind mutates the original function.
- Using arrow syntax for an object method that needs dynamic this.

## 7. Interview Questions and Answers

### Foundational questions
**1. What determines this in a regular function?**  
Primarily the call-site invocation form, with special rules for new, explicit binding, and strictness.

**2. What does this refer to in an object method call?**  
The receiver object used by that call expression.

**3. What happens to this in a plain strict-mode function call?**  
It is undefined.

**4. What is an arrow function's this?**  
It is captured lexically from the surrounding context.

**5. Can an arrow function be used with new?**  
No. Arrow functions are not constructors.

### Applied understanding questions
**6. What is the difference between call and apply?**  
Call accepts arguments individually; apply accepts an array-like argument list.

**7. What does bind return?**  
A new bound function with a fixed receiver and optionally pre-applied arguments.

**8. What happens when a method is extracted from an object?**  
Its implicit receiver is lost unless the function is bound or called with an explicit receiver.

**9. What is constructor binding?**  
When invoked with new, the function uses a newly created object as this, subject to constructor return rules.

**10. Can call or apply override lexical this in an arrow?**  
No. Arrow functions do not have their own this binding.

### Internals and debugging questions
**11. Why are arrow callbacks useful inside methods?**  
They preserve the surrounding method's this when invoked later.

**12. Why can a class method fail when passed as a callback?**  
The callback API may invoke it as a plain function, so the intended instance receiver is not preserved.

**13. How can you fix a detached method?**  
Bind it, wrap it in an arrow callback, or redesign it to take the needed object explicitly.

**14. Does bind permanently change the original function?**  
No. It returns a new function.

**15. What happens if a bound function is called with new?**  
Construction semantics apply; the bound receiver is ignored and the new instance is used, while bound arguments remain relevant.

### Engineering scenario questions
**16. What is the most reliable way to reason about this?**  
Inspect the actual invocation expression and classify it as arrow, plain, method, explicit, or constructor call.

**17. Why might explicit dependency parameters be better than this?**  
They make dependencies visible and reduce coupling to call-site behavior.

**18. When would you use an arrow class field for a handler?**  
When the instance callback must retain the instance receiver without binding at each usage site, while considering per-instance function allocation.

**19. Why is this host-sensitive in event callbacks?**  
Different host APIs define callback invocation conventions; consult that API's contract rather than assuming one universal behavior.

**20. How do you debug a receiver bug?**  
Inspect the call site, check strictness, identify arrow lexical capture, and test detached invocation separately.

## 8. Practical Exercises

1. Create an object method using this.
2. Extract the method and observe the changed behavior.
3. Fix the method using bind, call, and an arrow wrapper.
4. Compare arrow and regular functions inside a method.
5. Build a constructor function and instantiate it with new.
6. Demonstrate that an arrow function is not constructible.
7. Bind a method as a callback and explain the allocation/lifecycle implications.
8. Write a short reference guide for the five invocation categories.

## Key Takeaways

- A regular function's this depends on invocation.
- Arrow functions capture this lexically.
- call, apply, and bind provide explicit receiver control for ordinary functions.
- Extracting a method can lose its receiver.
- Prefer explicit, predictable callback contracts.
