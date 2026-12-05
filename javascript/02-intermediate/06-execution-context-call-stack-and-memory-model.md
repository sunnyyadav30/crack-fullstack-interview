# Chapter 06 — Execution Context, Call Stack and Memory Model

## Learning Objectives

Understand what happens when JavaScript code executes, distinguish execution contexts from lexical environments, trace function calls with the call stack, and recognize recursion and stack limits.

## 1. What Happens When Code Runs?

### 1.1 Execution context

An execution context is the specification model for the state needed to evaluate code. It includes information such as the current lexical environment, variable environment, and other execution-specific state.

Commonly discussed kinds:
- **Global execution context:** evaluates a script or module entry.
- **Function execution context:** created for function invocation.
- **Eval execution context:** associated with eval code.

A context is not synonymous with a function object. A function can be invoked multiple times, creating multiple execution contexts.

### 1.2 Function invocation

```js
function greet(name) {
  const message = `Hello, ${name}`;
  return message;
}

const output = greet("Asha");
```

Conceptual sequence:
1. The caller evaluates the call expression.
2. A function execution context is established.
3. Parameters and local declarations are initialized according to language rules.
4. The function body executes.
5. A return value completes the call.
6. Control resumes in the caller.

### 1.3 Call stack

The call stack is a useful conceptual model for nested synchronous calls. A function call adds an active call; returning removes it.

```mermaid
flowchart TD
    A[Global code] --> B[calculateTotal]
    B --> C[applyDiscount]
    C --> D[roundCurrency]
    D --> C
    C --> B
    B --> A
```

The stack helps explain call order and stack overflow, though real engine implementation details vary.

## 2. Creation and Execution

### 2.1 Declaration instantiation

Before executing statements in a scope, the runtime establishes relevant bindings. Different declarations have different initialization rules:
- var bindings are initialized to undefined.
- Function declarations are initialized according to declaration-instantiation rules.
- let and const bindings remain uninitialized until evaluation reaches their declarations.

This explains hoisting and the temporal dead zone.

### 2.2 Parameters and local variables

```js
function calculate(price, quantity = 1) {
  const subtotal = price * quantity;
  return subtotal;
}
```

A function call provides parameter values and creates a new function environment for local bindings.

### 2.3 Lexical environment versus call stack

Lexical environments describe where identifiers are resolved. The call stack describes the active chain of synchronous execution.

They are related but not the same:
- A function can retain access to an outer lexical environment after its caller has returned.
- A call-stack frame normally represents an active invocation.
- A closure can outlive the stack frame of its creator.

### 2.4 Recursion

```js
function sumTo(number) {
  if (number <= 0) return 0;
  return number + sumTo(number - 1);
}
```

Each recursive call creates another active invocation. The base case is essential to stop recursion.

## 3. Stack Behavior and Errors

### 3.1 Stack overflow

Unbounded recursion can exceed the engine's supported call-stack depth.

```js
function recurseForever() {
  return recurseForever();
}

// Do not run without understanding the effect:
// recurseForever();
```

The resulting error is commonly a RangeError, though exact message and limits vary by engine.

### 3.2 Iterative alternative

```js
function sumToIterative(number) {
  let total = 0;
  for (let current = number; current > 0; current -= 1) {
    total += current;
  }
  return total;
}
```

Iteration generally avoids growth in call-stack depth for this pattern.

### 3.3 Stack traces

A stack trace shows the chain of calls associated with an error. It is useful for locating the origin and path of a failure.

Best practice:
- Preserve original errors when rethrowing.
- Add contextual messages without discarding useful cause information.
- Avoid swallowing errors silently.
- Use source maps when debugging transformed code.

```js
try {
  loadConfiguration();
} catch (error) {
  throw new Error("Application startup failed", { cause: error });
}
```

### 3.4 Tail calls

Tail position occurs when a function returns the result of another call without further work. Proper tail calls are specified under strict conditions, but support is not a portable performance assumption across mainstream JavaScript engines. Do not depend on tail-call elimination to make deep recursion safe.

## 4. Execution Model Boundaries

### 4.1 Specification model versus engine implementation

Execution contexts, environment records, and the execution context stack are specification abstractions. Engines may use native stack frames, heap-allocated structures, optimized frames, or other internal representations.

A conceptual model is excellent for reasoning, but do not assume a one-to-one mapping to physical memory.

### 4.2 Synchronous stack and asynchronous callbacks

A timer or promise callback does not remain as an active synchronous frame while waiting. The host and runtime coordinate when a callback becomes eligible to execute. When it eventually runs, it executes in a later job or task context.

This is a key prerequisite for understanding the event loop, covered in Chapter 11.

### 4.3 Debugging a call sequence

1. Start at the entry point.
2. Follow each synchronous call in order.
3. Track local and outer bindings separately.
4. Mark return points.
5. For asynchronous callbacks, draw a separate later execution phase.
6. Use breakpoints and call-stack panels to verify the trace.

## 5. Best Practices

- Keep recursive algorithms bounded and provide a base case.
- Use iteration when depth can grow with untrusted input.
- Preserve error causes and useful stack traces.
- Distinguish call-stack state from closure-retained lexical state.
- Avoid assuming engine stack limits are fixed or portable.
- Use debugger call-stack tools rather than relying only on console logs.

## 6. Common Mistakes

- Treating execution context and lexical environment as synonyms.
- Assuming a closure requires its creator to remain on the call stack.
- Assuming all runtime work executes on one physical thread.
- Believing stack traces reveal every asynchronous causal relationship.
- Depending on proper tail calls to prevent stack overflow.
- Assuming the specification's abstract models correspond to literal engine data structures.

## 7. Interview Questions and Answers

### Foundational questions
**1. What is an execution context?**  
A specification model describing the state used to evaluate a piece of JavaScript code.

**2. What is the call stack?**  
A conceptual structure tracking active synchronous function calls.

**3. What happens when a function is invoked?**  
A function execution context is established, parameters and local bindings are prepared, the body runs, and control returns to the caller.

**4. What is recursion?**  
A function calling itself directly or indirectly to solve a smaller version of a problem.

**5. Why does recursion need a base case?**  
It provides a terminating condition that prevents unbounded calls.

### Applied understanding questions
**6. What is declaration instantiation?**  
The process that establishes bindings before ordinary statement evaluation in a scope.

**7. How are lexical environments different from the call stack?**  
Lexical environments support identifier resolution; the call stack tracks active synchronous invocations.

**8. Can a closure outlive its creator's call?**  
Yes. It can retain access to the necessary lexical bindings after the creator returns.

**9. What causes stack overflow?**  
Excessive nested calls or recursion that exceed the engine's available call-stack capacity.

**10. What is a stack trace?**  
A record of the call path associated with an error or execution point.

### Internals and debugging questions
**11. Is an execution context a physical stack frame?**  
Not necessarily. It is a specification abstraction; engines choose their own implementation.

**12. Why is iteration often safer than recursion for large input?**  
It usually avoids adding one active call frame per item.

**13. Are proper tail calls a reliable optimization to depend on?**  
No. Do not assume portable engine support for deep recursive code.

**14. Does a timer callback remain on the call stack while waiting?**  
No. It becomes eligible later through host scheduling and executes in a later job or task.

**15. How should an error be wrapped without losing context?**  
Use an Error cause where supported, for example new Error(message, { cause: originalError }).

### Engineering scenario questions
**16. Why does the specification use abstract execution contexts?**  
To define observable semantics independently of any one engine's architecture.

**17. How can closure state persist after a function returns?**  
A reachable function retains access to its lexical environment, keeping needed bindings alive.

**18. How do you debug an unexpected recursive call chain?**  
Set breakpoints, inspect call stack and arguments, identify the missing termination condition, and add bounded input validation.

**19. Why can asynchronous stack traces be incomplete?**  
The callback executes in a later scheduling phase, so the synchronous call stack at that time may not include the original scheduling call.

**20. How do execution contexts relate to the event loop?**  
The event loop coordinates when jobs become runnable; each job evaluates JavaScript using execution contexts and the runtime's execution machinery.

## 8. Practical Exercises

1. Draw the call stack for three nested function calls.
2. Add a base case to a recursive factorial function.
3. Rewrite a recursive sum as an iterative implementation.
4. Trigger a controlled stack overflow in an isolated environment and inspect the error.
5. Compare local variables with values retained by a closure.
6. Inspect a stack trace in browser DevTools or Node.js.
7. Wrap an error while preserving its original cause.
8. Draw separate timelines for synchronous calls and a timer callback.

## Key Takeaways

- Execution contexts model evaluation state; lexical environments support name resolution.
- The call stack models active synchronous calls.
- Recursion consumes call depth and needs a base case.
- Closures can preserve lexical state after the creating call returns.
- Specification abstractions should not be confused with engine implementation details.
