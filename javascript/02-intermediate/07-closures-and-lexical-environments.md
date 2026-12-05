# Chapter 07 — Closures and Lexical Environments

## Learning Objectives

Explain closures precisely, understand lexical capture and lifetime, build private state and function factories, and recognize common closure-related bugs and memory implications.

## 1. What Is a Closure?

A closure is the combination of a function and the lexical environment in which that function was created. The function can access bindings from that outer environment even after the outer function has finished executing.

```js
function createGreeter(name) {
  return function greet() {
    return `Hello, ${name}`;
  };
}

const greetAsha = createGreeter("Asha");
console.log(greetAsha()); // "Hello, Asha"
```

The returned function still has access to `name`.

### 1.1 Lexical scope creates the relationship

```js
const team = "Frontend";

function outer() {
  const product = "Dashboard";

  return () => `${team}: ${product}`;
}
```

The function's source location determines its outer lexical environment. Calling it from a different function does not change that lexical relationship.

## 2. Closures in Practice

### 2.1 Function factory

```js
function createMultiplier(factor) {
  return number => number * factor;
}

const triple = createMultiplier(3);
const quadruple = createMultiplier(4);

triple(5);    // 15
quadruple(5); // 20
```

Each call to createMultiplier establishes a distinct lexical environment.

### 2.2 Private state

```js
function createCounter() {
  let count = 0;

  return {
    increment() {
      count += 1;
      return count;
    },
    getValue() {
      return count;
    }
  };
}

const counter = createCounter();
counter.increment();
console.log(counter.getValue()); // 1
```

The count binding is not directly accessible from outside the returned methods. This is a language-level encapsulation technique, though class private fields may be a better fit for some APIs.

### 2.3 Callback retains state

```js
function createLogger(prefix) {
  return message => console.log(prefix, message);
}

const logDatabase = createLogger("[database]");
logDatabase("connected");
```

The callback retains access to its prefix binding.

### 2.4 Closures inside loops

With var, a loop creates one function-scoped binding. Callbacks created in the loop can all observe the final value.

```js
const callbacks = [];

for (var index = 0; index < 3; index += 1) {
  callbacks.push(() => index);
}

callbacks.map(callback => callback()); // [3, 3, 3]
```

Using let creates a fresh per-iteration binding for the loop variable:

```js
const callbacks = [];

for (let index = 0; index < 3; index += 1) {
  callbacks.push(() => index);
}

callbacks.map(callback => callback()); // [0, 1, 2]
```

## 3. Capture, Mutation and Lifetime

### 3.1 Closures capture bindings, not frozen snapshots

```js
function createReader() {
  let value = 1;

  return {
    read: () => value,
    update: next => { value = next; }
  };
}

const reader = createReader();
reader.read(); // 1
reader.update(5);
reader.read(); // 5
```

The closure observes the current value of the captured binding.

### 3.2 Multiple closures can share one environment

```js
function createAccount(initialBalance) {
  let balance = initialBalance;

  return {
    deposit(amount) {
      balance += amount;
    },
    withdraw(amount) {
      if (amount > balance) return false;
      balance -= amount;
      return true;
    },
    getBalance() {
      return balance;
    }
  };
}
```

All three methods close over the same balance binding.

### 3.3 Closure lifetime and reachability

A captured environment remains reachable while a reachable closure or another relevant reference keeps it alive. When no reachable value can access the environment, garbage collection may reclaim it.

Avoid assuming the engine retains every variable in the entire original function; engines can optimize storage while preserving observable semantics.

### 3.4 Memory retention

A closure can keep large data reachable:

```js
function attachHandler(element, largeData) {
  element.addEventListener("click", () => {
    console.log(largeData.summary);
  });
}
```

If the element and handler remain reachable, captured data may also remain reachable. Remove listeners and references when a component or resource is disposed.

## 4. Closures as a Design Tool

### 4.1 Module pattern

```js
const session = (() => {
  let token = null;

  return {
    setToken(value) {
      token = value;
    },
    clear() {
      token = null;
    },
    hasToken() {
      return token !== null;
    }
  };
})();
```

This pattern provides encapsulated state. ES modules and classes provide other structured mechanisms for encapsulation and should be selected based on the API and lifecycle.

### 4.2 Memoization

A closure can keep a cache between calls:

```js
function memoizeUnary(fn) {
  const cache = new Map();

  return input => {
    if (cache.has(input)) return cache.get(input);

    const result = fn(input);
    cache.set(input, result);
    return result;
  };
}

const square = memoizeUnary(number => number * number);
```

This simplified helper assumes a stable key and a deterministic function. Real memoization must consider argument identity, cache growth, invalidation, and side effects.

### 4.3 Debounce with closure state

```js
function debounce(callback, delay) {
  let timerId;

  return (...args) => {
    clearTimeout(timerId);
    timerId = setTimeout(() => callback(...args), delay);
  };
}
```

The returned function retains timerId between calls. This is a useful example of closure state combined with a host timer API.

### 4.4 Closures are not a security boundary

A closure hides a binding from ordinary external lexical access, but it is not a substitute for protecting secrets from compromised code, debugging tools, or an attacker controlling the runtime. Treat sensitive data security as a broader system problem.

## 5. Best Practices

- Use closures to represent state with a clear owner and lifetime.
- Keep captured state small.
- Dispose event listeners and callbacks when their lifecycle ends.
- Be deliberate about memoization cache growth.
- Prefer clear factory APIs over obscure mutable globals.
- Use classes or modules when they provide a clearer model.
- Do not treat closure privacy as security isolation.

## 6. Common Mistakes

- Defining a closure as merely a function returned from another function; a closure can be any function that uses its lexical environment.
- Assuming closures capture frozen values rather than bindings.
- Accidentally capturing a shared var loop variable.
- Keeping large object graphs alive through long-lived callbacks.
- Building unbounded memoization caches.
- Confusing lexical scope with the caller's scope.

## 7. Interview Questions and Answers

### Foundational questions
**1. What is a closure?**  
A closure is a function together with the lexical environment it retains access to.

**2. Why can an inner function access an outer variable?**  
Because lexical scope allows identifier lookup through outer lexical environments.

**3. Can a closure be created without returning a function?**  
Yes. An event callback or function assigned elsewhere can close over its creation environment.

**4. What is a function factory?**  
A function that returns another function, often configured with values captured from its invocation.

**5. What does lexical scope mean?**  
Identifier visibility follows source-code nesting rather than the dynamic caller chain.

### Applied understanding questions
**6. How can closures implement private state?**  
Keep a variable in an outer function and expose controlled methods that close over it.

**7. Do closures capture values or bindings?**  
They retain access to bindings, so later changes to a captured binding are observable.

**8. Why do var loop callbacks often return the same value?**  
They all close over one function-scoped loop variable, whose final value is observed when callbacks run.

**9. How does let change loop closure behavior?**  
It creates a distinct per-iteration binding for the loop variable.

**10. Can multiple functions share one closure environment?**  
Yes. Several functions created in the same scope can access the same bindings.

### Internals and debugging questions
**11. When can captured memory be reclaimed?**  
When it becomes unreachable from program roots; a live closure can keep captured state reachable.

**12. How can event listeners cause memory retention?**  
A retained listener can close over objects and keep them reachable as long as the listener and its owner remain reachable.

**13. How does memoization use closures?**  
A wrapper closes over a cache so values persist between invocations.

**14. What are the risks of memoization?**  
Stale results, incorrect keys, side effects, and unbounded cache growth.

**15. Is closure privacy a security boundary?**  
No. It is encapsulation within language semantics, not isolation from compromised code or runtime inspection.

### Engineering scenario questions
**16. What is the difference between a closure and an execution context?**  
A closure is a function plus access to its lexical environment; an execution context is the specification model for one evaluation.

**17. Why can a function work after its creator returns?**  
The function retains access to its outer lexical environment while reachable.

**18. How would you debug a suspected closure memory leak?**  
Inspect retaining paths and heap snapshots, identify long-lived callbacks, then remove unnecessary references or listeners.

**19. When might a class be clearer than a closure factory?**  
When the abstraction has an explicit lifecycle, many instances, inheritance or shared method design, and a conventional object API.

**20. How would you design a bounded memoization cache?**  
Define a maximum size or eviction policy, key semantics, invalidation behavior, and whether results may be stale.

## 8. Practical Exercises

1. Create a greeting function factory.
2. Implement a counter with increment, decrement, and read methods.
3. Demonstrate closure behavior with var and let loops.
4. Create two closures sharing one mutable binding.
5. Implement a simple memoization wrapper and add a cache-clear method.
6. Implement debounce and explain the captured timer identifier.
7. Use DevTools heap snapshots to inspect a retained callback.
8. Refactor a module-level mutable variable into a closure-owned state object.

## Key Takeaways

- Closures combine functions with lexical access to their creation environment.
- Closures retain bindings, not immutable snapshots.
- They enable private state, function factories, memoization, and callbacks.
- Long-lived closures can retain memory.
- Correct lifecycle management matters as much as closure syntax.
