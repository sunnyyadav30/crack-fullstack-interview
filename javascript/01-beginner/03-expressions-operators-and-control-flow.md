# Chapter 03 — Expressions, Operators and Control Flow

## Learning Objectives

Learn how JavaScript expressions produce values, how operators evaluate operands, how control-flow statements choose execution paths, and how to write predictable loops and conditional logic.

## 1. Expressions and Statements

### 1.1 Expressions versus statements

An **expression** evaluates to a value. A **statement** performs an action or controls execution.

```js
2 + 3; // expression: evaluates to 5

const total = 2 + 3; // declaration statement containing an expression
if (total > 3) {     // conditional statement
  console.log(total);
}
```

Expressions can appear inside larger expressions. Statements organize program execution.

### 1.2 Arithmetic operators

```js
10 + 3;  // 13
10 - 3;  // 7
10 * 3;  // 30
10 / 3;  // 3.333...
10 % 3;  // 1
2 ** 3;  // 8
```

The remainder operator `%` returns the remainder; it is often used for parity checks and cyclic indexing.

```js
const isEven = (number) => number % 2 === 0;
```

### 1.3 Assignment and comparison

```js
let score = 10;
score += 5;
score *= 2;

score > 20;  // true
score === 30; // true
score !== 0;  // true
```

Prefer strict equality (`===`, `!==`) for application logic.

### 1.4 Logical operators

Logical operators short-circuit and return operand values, not necessarily booleans.

```js
const name = inputName || "Guest";
const count = inputCount ?? 0;
const allowed = isAuthenticated && hasPermission;
```

- `&&` returns the first falsy operand or the last operand.
- `||` returns the first truthy operand or the last operand.
- `??` returns the right operand only when the left is null or undefined.
- `!` converts its operand to boolean and negates it.

Use `??` when zero, false, and empty string are valid values.

```js
0 || 10;  // 10
0 ?? 10;  // 0
```

### 1.5 Conditional branching

```js
const status = 401;

if (status >= 500) {
  console.log("Server error");
} else if (status >= 400) {
  console.log("Client error");
} else {
  console.log("Success or redirect");
}
```

Use `switch` when comparing one expression against several discrete cases:

```js
switch (role) {
  case "admin":
    grantAdminAccess();
    break;
  case "editor":
    grantEditorAccess();
    break;
  default:
    grantReaderAccess();
}
```

A missing `break` can cause fall-through. Intentional fall-through should be documented.

## 2. Loops and Iteration

### 2.1 Loop forms

```js
for (let index = 0; index < 3; index += 1) {
  console.log(index);
}

let remaining = 3;
while (remaining > 0) {
  remaining -= 1;
}

do {
  console.log("runs at least once");
} while (false);
```

Use:
- `for` when initialization, condition, and update belong together.
- `while` when continuation depends on a condition.
- `do...while` when the body must run at least once.

### 2.2 for...of versus for...in

`for...of` consumes values from an iterable:

```js
for (const item of ["a", "b", "c"]) {
  console.log(item);
}
```

`for...in` iterates enumerable string property keys, including inherited enumerable keys:

```js
const settings = { theme: "dark", compact: true };
for (const key in settings) {
  if (Object.hasOwn(settings, key)) {
    console.log(key, settings[key]);
  }
}
```

For arrays, prefer array iteration methods or `for...of` when you need values. `for...in` is generally not appropriate for array element iteration.

### 2.3 break and continue

- `break` exits the nearest loop or switch.
- `continue` skips to the next loop iteration.

Labeled statements can control nested loops, but overusing labels can make control flow difficult to follow.

### 2.4 Array iteration methods

```js
const prices = [10, 20, 30];

const discounted = prices.map((price) => price * 0.9);
const expensive = prices.filter((price) => price >= 20);
const total = prices.reduce((sum, price) => sum + price, 0);
```

These methods communicate transformations more clearly than manual accumulation in many cases. Do not force them when a simple loop is more readable.

## 3. Modern Operators and Evaluation Details

### 3.1 Optional chaining

Optional chaining stops property access when the left side is null or undefined.

```js
const city = customer?.address?.city;
const firstItem = order?.items?.[0];
const result = service?.run?.();
```

It avoids errors from missing intermediate values, but it should not hide invalid required data. Validate required fields rather than silently treating every missing property as acceptable.

### 3.2 Nullish coalescing

```js
const pageSize = config.pageSize ?? 20;
```

Unlike `||`, `??` preserves false, zero, and empty strings.

Do not mix `??` directly with `&&` or `||` without parentheses. The grammar requires grouping to make precedence explicit.

```js
const result = (primary ?? fallback) || finalDefault;
```

### 3.3 Ternary expressions

```js
const label = isActive ? "Active" : "Inactive";
```

Use ternaries for concise value selection. Nested ternaries are harder to read and should usually be replaced with a function or conditional statement.

### 3.4 Operator precedence

Precedence determines grouping; associativity determines grouping when operators share precedence.

```js
const value = 2 + 3 * 4;   // 14
const grouped = (2 + 3) * 4; // 20
```

Use parentheses when they improve clarity, especially in complex boolean conditions. Do not rely on readers memorizing every precedence level.

### 3.5 Spread syntax

Spread expands iterable elements in array contexts and own enumerable properties in object contexts.

```js
const original = [1, 2];
const copy = [...original, 3];

const defaults = { theme: "light", density: "comfortable" };
const preferences = { ...defaults, theme: "dark" };
```

Spread makes shallow copies. Nested objects remain shared references.

## 4. Reliable Control Flow Design

### 4.1 Guard clauses

Guard clauses handle invalid or exceptional cases early, reducing nested branches.

```js
function calculateShipping(order) {
  if (!order) throw new TypeError("Order is required");
  if (order.items.length === 0) return 0;
  if (order.total >= 100) return 0;

  return 8;
}
```

### 4.2 Avoiding accidental mutation

```js
const user = { profile: { name: "Asha" } };
const updated = {
  ...user,
  profile: { ...user.profile, name: "Ravi" }
};
```

The nested object is copied explicitly. A shallow spread of only the top-level object would preserve the nested reference.

### 4.3 Choosing an iteration strategy

| Need | Suitable approach |
|---|---|
| Transform every element | `map` |
| Select matching elements | `filter` |
| Find first match | `find` |
| Test every element | `every` |
| Test at least one | `some` |
| Aggregate to one value | `reduce` |
| Consume any iterable | `for...of` |
| Inspect object keys | `Object.keys` or `for...in` with own-property check |

## 5. Best Practices

- Use strict equality.
- Prefer `const` and use `let` only when reassignment is needed.
- Use `??` for nullish defaults and `||` for truthiness-based fallback.
- Prefer `for...of` for iterable values and avoid `for...in` on arrays.
- Use guard clauses to reduce nesting.
- Choose array methods that express intent.
- Keep conditions small and name complex predicates.
- Remember that spread copies only one level.

## 6. Common Mistakes

- Confusing `||` with `??`.
- Forgetting `break` in a switch statement.
- Using `for...in` to iterate array values.
- Assuming spread creates a deep copy.
- Relying on implicit precedence in complicated expressions.
- Writing deeply nested ternary expressions.
- Using optional chaining to suppress errors for data that is actually required.

## 7. Interview Questions and Answers

### Foundational questions
**1. What is the difference between an expression and a statement?**  
An expression evaluates to a value; a statement performs an action or controls execution.

**2. What does the remainder operator do?**  
It returns the remainder after division and is useful for parity and cyclic calculations.

**3. What is short-circuit evaluation?**  
Logical operators evaluate operands only as far as needed to determine the result.

**4. What is the difference between `&&` and `||`?**  
AND returns the first falsy operand or last operand; OR returns the first truthy operand or last operand.

**5. What is the purpose of switch?**  
It selects a branch based on matching a value against cases.

### Applied understanding questions
**6. How does `for...of` differ from `for...in`?**  
`for...of` iterates iterable values; `for...in` enumerates property keys.

**7. When should you use reduce?**  
When an array needs to be aggregated into a single result, such as a sum or lookup structure.

**8. What does continue do?**  
It skips the rest of the current loop iteration and proceeds to the next iteration.

**9. What is the difference between map and forEach?**  
Map creates and returns a new array of transformed values; forEach runs a callback for side effects and returns undefined.

**10. Does spread make a deep copy?**  
No. It creates a shallow copy.

### Internals and debugging questions
**11. How does optional chaining work?**  
It short-circuits a property or call chain when the value to its left is null or undefined.

**12. How is nullish coalescing different from OR?**  
Nullish coalescing falls back only for null or undefined, while OR falls back for any falsy value.

**13. Why can mixing ?? with || require parentheses?**  
The grammar disallows unparenthesized mixing to avoid ambiguous intent.

**14. What is operator associativity?**  
It determines grouping when operators of the same precedence appear together.

**15. What is a guard clause?**  
An early return or throw that handles a condition before the main logic, reducing nested branches.

### Engineering scenario questions
**16. How would you select the right array method?**  
Choose based on intent: transform, filter, find, test, or aggregate. Use loops when they are clearer or need early control flow.

**17. What risks come with optional chaining?**  
It can hide missing required data and defer failures. Use it for genuinely optional paths, not as a substitute for validation.

**18. How would you update a nested object immutably?**  
Copy each modified level and preserve unchanged levels by reference, or use a well-understood immutable update helper.

**19. Why are parentheses useful even when precedence is known?**  
They communicate grouping and reduce maintenance errors as expressions evolve.

**20. When is a simple loop preferable to map/filter/reduce?**  
When early exit, multiple coordinated operations, complex state, or clarity makes an explicit loop easier to understand.

## 8. Practical Exercises

1. Write a function that classifies a number as positive, negative, zero, or invalid.
2. Compare outputs from `||` and `??` for zero, false, empty string, null, and undefined.
3. Iterate an array with `for...of` and an object with `Object.entries`.
4. Transform and filter a list of products using map and filter.
5. Calculate a cart total using reduce.
6. Write a nested optional-chain access and a validation-based alternative.
7. Refactor a deeply nested conditional into guard clauses.
8. Demonstrate shallow-copy behavior with a nested object.

## Key Takeaways

- Expressions produce values; statements control program execution.
- Logical operators short-circuit and return operands.
- Use for...of for iterable values and for...in for enumerable keys.
- Modern operators such as optional chaining and nullish coalescing make intent clearer when used appropriately.
- Shallow copies do not isolate nested objects.
