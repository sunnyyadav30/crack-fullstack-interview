# Chapter 04 — Functions and Functional Fundamentals

## Learning Objectives

Understand JavaScript functions as first-class objects, compare function forms, reason about arguments and return values, and use callbacks and higher-order functions to write composable code.

## 1. Function Basics

### 1.1 What is a function?

A function packages behavior behind a callable value. Functions can accept inputs, perform work, and return a result.

```js
function add(left, right) {
  return left + right;
}

console.log(add(2, 3)); // 5
```

Parameters are names in the function definition; arguments are values supplied at invocation.

### 1.2 Function declaration

```js
function formatName(firstName, lastName) {
  return `${firstName} ${lastName}`;
}
```

Function declarations are initialized during the relevant environment's declaration instantiation, which is why they can generally be called before their textual position within the same scope. Exact behavior depends on scope and declaration context.

### 1.3 Function expression

```js
const multiply = function (left, right) {
  return left * right;
};
```

A function expression creates a function value as part of an expression. The variable binding follows its own declaration and initialization rules.

### 1.4 Arrow functions

```js
const square = (number) => number * number;
const greet = name => `Hello, ${name}`;
const createUser = () => ({ active: true });
```

Arrow functions have concise syntax and lexical `this`. They do not have their own `this`, `arguments`, or `prototype` property and cannot be used as constructors.

### 1.5 Return behavior

A function without an explicit return produces `undefined`.

```js
function logMessage() {
  console.log("Saved");
}

console.log(logMessage()); // undefined
```

An explicit `return` exits the current function.

## 2. Parameters and Function Values

### 2.1 Default parameters

```js
function createLabel(name = "Guest") {
  return `Hello, ${name}`;
}

createLabel();          // "Hello, Guest"
createLabel(undefined); // "Hello, Guest"
createLabel(null);      // "Hello, null"
```

Defaults apply when an argument is missing or undefined, not when it is null or another falsy value.

### 2.2 Rest parameters

Rest collects remaining arguments into an array:

```js
function sum(...numbers) {
  return numbers.reduce((total, value) => total + value, 0);
}
```

Rest parameters must be last in the parameter list.

### 2.3 Spread arguments

Spread expands an iterable into individual arguments:

```js
const scores = [8, 9, 10];
console.log(Math.max(...scores));
```

Rest gathers; spread expands.

### 2.4 The arguments object

Traditional non-arrow functions can access an `arguments` object. Arrow functions do not create their own.

Prefer named parameters and rest parameters for predictable, readable interfaces.

### 2.5 First-class functions

Functions can be:
- Stored in variables and object properties.
- Passed as arguments.
- Returned from other functions.
- Created dynamically.

```js
const operations = {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b
};

function calculate(operation, a, b) {
  return operation(a, b);
}

calculate(operations.add, 5, 3); // 8
```

### 2.6 Callback functions

A callback is a function passed to another function to be invoked later or at a chosen point.

```js
function processUser(user, callback) {
  const normalized = { ...user, name: user.name.trim() };
  return callback(normalized);
}

processUser({ name: " Asha " }, user => user.name.toUpperCase());
```

Callbacks are common in array methods, event handling, and asynchronous APIs.

## 3. Functional Programming Concepts

### 3.1 Pure functions

A pure function:
1. Produces the same output for the same inputs.
2. Does not cause observable side effects.

```js
function calculateTax(amount, rate) {
  return amount * rate;
}
```

A function that reads mutable global state or writes to the DOM is not pure.

Purity improves testing and composition, but real applications necessarily interact with external systems. Keep side effects at clear boundaries.

### 3.2 Higher-order functions

A higher-order function accepts a function, returns a function, or both.

```js
function withLogging(operation) {
  return (...args) => {
    console.log("Starting operation");
    const result = operation(...args);
    console.log("Finished operation");
    return result;
  };
}

const addWithLogging = withLogging((a, b) => a + b);
```

### 3.3 Function composition

Composition combines small functions into a larger operation.

```js
const trim = value => value.trim();
const uppercase = value => value.toUpperCase();
const addPrefix = value => `USER: ${value}`;

const result = addPrefix(uppercase(trim("  asha  ")));
console.log(result); // "USER: ASHA"
```

The order of nested calls matters. A small compose helper can make pipelines easier to read, but avoid building abstraction for trivial one-off expressions.

### 3.4 Currying and partial application

Currying transforms a function taking multiple arguments into nested single-argument functions.

```js
const multiply = a => b => a * b;
const double = multiply(2);

double(5); // 10
```

Partial application fixes some arguments while leaving others open:

```js
const applyDiscount = (rate, price) => price * (1 - rate);
const applyTenPercentDiscount = price => applyDiscount(0.1, price);
```

Currying changes function shape; partial application specializes an existing operation.

### 3.5 Referential transparency and immutability

A pure expression can be replaced by its result without changing program behavior, assuming the relevant inputs remain the same. Immutable data practices reduce accidental side effects and make reasoning easier.

## 4. Function Design and API Boundaries

### 4.1 Design clear function contracts

A function contract should make clear:
- Required and optional inputs.
- Accepted types and valid ranges.
- Return shape.
- Whether it mutates inputs.
- Whether it performs I/O or other side effects.
- How errors are reported.

```js
function calculateSubtotal(items) {
  if (!Array.isArray(items)) {
    throw new TypeError("items must be an array");
  }

  return items.reduce((total, item) => {
    if (!Number.isFinite(item.price) || item.price < 0) {
      throw new RangeError("Each item must have a valid non-negative price");
    }
    return total + item.price;
  }, 0);
}
```

### 4.2 Avoid overly broad functions

A function should have a cohesive responsibility. Functions that validate, transform, persist, log, and notify in one block are difficult to test and reuse.

Separate pure transformation from side effects:

```js
function normalizeOrder(input) {
  return {
    customerId: String(input.customerId).trim(),
    items: input.items.map(item => ({
      sku: String(item.sku).trim(),
      quantity: Number(item.quantity)
    }))
  };
}

async function saveOrder(repository, input) {
  const order = normalizeOrder(input);
  return repository.insert(order);
}
```

### 4.3 Recursion versus iteration

Recursion expresses a problem in terms of smaller instances of itself.

```js
function factorial(number) {
  if (number < 0) throw new RangeError("Expected non-negative input");
  if (number <= 1) return 1;
  return number * factorial(number - 1);
}
```

JavaScript engines have implementation limits for call-stack depth; proper tail calls are not a portable optimization assumption. For large inputs, iteration may avoid stack growth.

## 5. Best Practices

- Choose function syntax based on semantics, not style preference alone.
- Use arrow functions for concise callbacks and lexical receiver behavior.
- Use declarations for named top-level functions when hoisting is useful and clear.
- Prefer rest parameters over arguments for variadic functions.
- Keep functions focused and make side effects visible.
- Validate untrusted inputs at boundaries.
- Document mutation and error behavior.
- Prefer simple composition over deep, clever abstractions.

## 6. Common Mistakes

- Assuming arrow functions have their own this or arguments.
- Forgetting that a function without return returns undefined.
- Assuming default parameters replace null.
- Confusing rest parameters with spread syntax.
- Mutating input objects unexpectedly.
- Creating deeply nested callbacks for work that can be composed more clearly.
- Using recursion for unbounded input without considering call-stack limits.

## 7. Interview Questions and Answers

### Foundational questions
**1. What is a function?**  
A callable value that encapsulates behavior and can accept inputs and return a result.

**2. What is the difference between parameters and arguments?**  
Parameters are names in the definition; arguments are supplied values at invocation.

**3. What is the difference between a declaration and an expression?**  
A declaration defines a function in a declaration position; an expression evaluates to a function value.

**4. What does a function return when there is no return statement?**  
Undefined.

**5. What is an arrow function?**  
A function expression with concise syntax and lexical this behavior.

### Applied understanding questions
**6. What are default parameters?**  
Fallback values used when an argument is omitted or explicitly undefined.

**7. What are rest parameters?**  
Syntax that collects remaining arguments into an array.

**8. What is a callback?**  
A function passed to another function to be invoked at a defined point.

**9. What does first-class function mean?**  
Functions can be treated like values: assigned, passed, returned, and stored.

**10. Do arrow functions have an arguments object?**  
No. They resolve arguments lexically from an enclosing non-arrow function if one exists.

### Internals and debugging questions
**11. What is a pure function?**  
A function with deterministic output for the same inputs and no observable side effects.

**12. What is a higher-order function?**  
A function that accepts another function or returns one.

**13. What is function composition?**  
Combining functions so the output of one becomes the input of another.

**14. What is currying?**  
Transforming a multi-argument function into nested single-argument functions.

**15. What is partial application?**  
Fixing some arguments of a function to create a more specialized function.

### Engineering scenario questions
**16. How do pure functions help testing?**  
They have fewer dependencies and can be tested by asserting output for given inputs.

**17. How do you make side effects manageable?**  
Keep transformations pure and isolate I/O, persistence, logging, and notifications at clear boundaries.

**18. When is recursion risky in JavaScript?**  
When input depth can exceed runtime call-stack limits or when recursion makes resource use unpredictable.

**19. How would you design a robust function contract?**  
Specify input validation, output shape, mutation, errors, and side effects.

**20. When should you avoid a higher-order abstraction?**  
When it obscures simple logic, creates indirection without reuse, or makes debugging harder.

## 8. Practical Exercises

1. Convert a function declaration into a function expression and arrow function.
2. Write a variadic sum function using rest parameters.
3. Create a callback-based formatter.
4. Implement map, filter, and reduce examples for a product list.
5. Write a pure function and a side-effecting version of the same calculation.
6. Compose three string transformation functions.
7. Implement a curried multiplier and a partially applied discount function.
8. Refactor a function that validates, transforms, logs, and persists into separate responsibilities.

## Key Takeaways

- Functions are first-class values in JavaScript.
- Function declarations, expressions, and arrows have different semantics.
- Rest collects arguments; spread expands iterables.
- Pure functions and composition improve testability and reuse.
- Good function contracts make inputs, outputs, mutation, and side effects explicit.
