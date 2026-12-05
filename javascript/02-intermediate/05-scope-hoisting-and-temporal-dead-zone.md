# Chapter 05 — Scope, Hoisting and the Temporal Dead Zone

## Learning Objectives

Explain lexical scope, identify where identifiers are available, distinguish var, let, and const, and reason accurately about declaration instantiation, hoisting, and the temporal dead zone.

## 1. Scope

### 1.1 What is scope?

Scope determines where an identifier can be accessed.

```js
const application = "shop";

function start() {
  const port = 3000;
  console.log(application); // accessible from outer scope
  console.log(port);        // accessible locally
}

start();
// console.log(port); // ReferenceError
```

JavaScript uses lexical (static) scoping: an identifier's accessible environment is determined by where code is written, not by the path through which a function is called.

### 1.2 Global, function and block scope

- **Global scope:** declarations available in the relevant global environment.
- **Function scope:** `var` and function parameters are scoped to their function.
- **Block scope:** `let` and `const` are scoped to the nearest enclosing block.

```js
function example() {
  if (true) {
    var functionScoped = "visible in function";
    let blockScoped = "visible in block";
  }

  console.log(functionScoped);
  // console.log(blockScoped); // ReferenceError
}
```

### 1.3 Lexical scope chain

An inner function can access bindings from its outer lexical environments.

```js
const company = "Acme";

function buildMessage() {
  const team = "Platform";

  return function message() {
    return `${company} / ${team}`;
  };
}
```

The returned function's lexical location determines where it searches for names.

## 2. var, let and const

### 2.1 var

- Function-scoped, or global-script scoped when declared at the top level of a classic script.
- Can be redeclared in the same scope.
- Is initialized to undefined when its binding is instantiated.
- Does not create a new binding for ordinary blocks.

### 2.2 let and const

- Block-scoped.
- Cannot be redeclared in the same lexical scope.
- Are not initialized until evaluation reaches their declaration.
- Cannot be accessed before initialization.
- const requires an initializer and prevents reassignment.

```js
function declarations() {
  var count = 1;
  let next = 2;
  const limit = 3;

  if (true) {
    let next = 4; // separate block binding
    console.log(next); // 4
  }

  console.log(next); // 2
}
```

### 2.3 Hoisting: a careful model

"Hoisting" is a teaching term for declaration-instantiation behavior. JavaScript does not literally move source lines.

```js
console.log(value); // undefined
var value = 10;
```

Conceptually, the var binding exists before the assignment is evaluated.

```js
// Conceptual model only:
var value;
console.log(value);
value = 10;
```

For let and const, the binding exists in the lexical environment but is uninitialized until the declaration is evaluated.

### 2.4 Temporal dead zone

The temporal dead zone (TDZ) is the time between entering the relevant scope and evaluating a lexical declaration. Accessing the binding during this period throws a ReferenceError.

```js
{
  // console.log(theme); // ReferenceError
  let theme = "dark";
  console.log(theme);
}
```

A same-named outer variable does not bypass the TDZ of the inner binding:

```js
const status = "outer";

{
  // console.log(status); // ReferenceError: inner binding shadows outer
  let status = "inner";
}
```

## 3. Environments and Name Resolution

### 3.1 Lexical environments

The specification models identifier access using environment records and lexical environments. These are semantic models, not necessarily literal runtime objects.

When evaluating an identifier, the runtime resolves it through the relevant environment chain.

```mermaid
flowchart TD
    A[Current block environment] --> B[Function environment]
    B --> C[Outer lexical environment]
    C --> D[Global environment]
```

### 3.2 Shadowing

A nested scope can declare an identifier with the same name as an outer binding.

```js
const role = "reader";

function render() {
  const role = "admin";
  return role;
}

console.log(render()); // "admin"
console.log(role);     // "reader"
```

Shadowing is legal but can make code harder to understand when names represent different concepts.

### 3.3 Function declarations and block scope

Function declaration behavior differs between scripts, modules, and strict-mode blocks in details defined by the specification. Avoid relying on legacy Annex B block-function behavior. Declare functions at the intended scope or assign a function expression to a block-scoped binding.

### 3.4 Global environment differences

Top-level declarations in classic browser scripts, modules, and Node.js modules do not have identical global behavior. ES modules have module scope. Do not assume a top-level `let` or `const` becomes a property on `globalThis`.

## 4. Predicting Declaration Behavior

### 4.1 Output tracing

For each identifier:
1. Identify the lexical scope where it is declared.
2. Determine which declaration instantiates its binding.
3. Determine whether it is initialized at the current point.
4. Resolve shadowing from the innermost environment outward.
5. Evaluate the expression after successful resolution.

### 4.2 Safer patterns

- Declare variables close to where they are used.
- Prefer const unless reassignment is part of the design.
- Use let for loop counters and state that changes.
- Avoid var in new code.
- Avoid reusing names across nested scopes when the concepts differ.
- Do not use declarations before their textual initialization merely because a binding is technically hoisted.

## 5. Best Practices

- Prefer block-scoped declarations.
- Keep lexical scopes small and obvious.
- Use const for stable bindings.
- Avoid shadowing important identifiers.
- Understand TDZ rather than memorizing "let is not hoisted".
- Keep module-level state deliberate.
- Enable lint rules such as no-use-before-define where they fit the codebase.

## 6. Common Mistakes

- Claiming let and const are not hoisted; their bindings are created but remain uninitialized.
- Claiming JavaScript physically moves declarations to the top.
- Assuming var is block-scoped.
- Assuming const makes the referenced object immutable.
- Assuming top-level module declarations become global properties.
- Confusing lexical scope with dynamic call-stack scope.

## 7. Interview Questions and Answers

### Foundational questions
**1. What is scope?**  
Scope determines where an identifier can be resolved and accessed.

**2. What is lexical scope?**  
Name visibility is determined by the code's lexical nesting.

**3. What are the common scope types in JavaScript?**  
Global, function, and block scope are useful practical categories.

**4. Is var block-scoped?**  
No. It is function-scoped or global-script scoped.

**5. Are let and const block-scoped?**  
Yes. They are scoped to the nearest enclosing block.

### Applied understanding questions
**6. What is hoisting?**  
A teaching term for declaration instantiation before ordinary statement evaluation; it does not mean source text is physically moved.

**7. What is the temporal dead zone?**  
The interval after entering a scope and before a lexical binding is initialized, during which access throws ReferenceError.

**8. What happens when var is read before assignment?**  
The binding exists and has the value undefined until the assignment executes.

**9. Can const objects be mutated?**  
Yes. Const prevents rebinding, not mutation of the referenced object.

**10. What is shadowing?**  
A nested declaration uses the same identifier name as an outer binding and takes precedence within the inner scope.

### Internals and debugging questions
**11. Are let and const hoisted?**  
Their bindings are created during declaration instantiation, but remain uninitialized until evaluation reaches the declaration.

**12. Why does an inner let cause an error even when an outer variable has the same name?**  
The inner lexical binding shadows the outer binding throughout its scope, including its TDZ.

**13. What is a lexical environment?**  
A specification model describing the relationship between environment records and outer environments used for name resolution.

**14. Does a top-level const in an ES module become a globalThis property?**  
No. Module declarations are module-scoped.

**15. Is function declaration behavior always identical inside blocks?**  
No. Details vary by strictness and environment; avoid depending on legacy block-function behavior.

### Engineering scenario questions
**16. How would you debug an unexpected ReferenceError?**  
Inspect lexical nesting, shadowing, and whether a let/const binding is being accessed before initialization.

**17. Why is "let is not hoisted" inaccurate?**  
The binding is instantiated, but access before initialization is prohibited by the TDZ.

**18. Why avoid var in modern code?**  
Its function scope and redeclaration behavior can produce confusing bugs in block-oriented control flow.

**19. What is the difference between lexical scope and dynamic scope?**  
Lexical scope follows source nesting; dynamic scope would depend on the runtime call chain. JavaScript uses lexical scoping for ordinary identifier resolution.

**20. How do modules affect global scope?**  
They create module scope for top-level declarations and do not automatically publish those declarations as global object properties.

## 8. Practical Exercises

1. Predict the output of nested var, let, and const declarations.
2. Create an example that demonstrates the temporal dead zone.
3. Demonstrate shadowing and then refactor to avoid confusing names.
4. Compare a top-level declaration in a browser classic script and an ES module.
5. Explain why a var declared in a loop body is accessible after the loop.
6. Write a function that uses block-scoped declarations to isolate temporary values.
7. Enable a lint rule for use-before-definition and resolve the warnings.
8. Document a scope chain for a nested function.

## Key Takeaways

- JavaScript uses lexical scope.
- var is function-scoped; let and const are block-scoped.
- Hoisting describes declaration instantiation, not source movement.
- Lexical bindings have a temporal dead zone before initialization.
- Modules have their own top-level scope.
