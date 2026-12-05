# Chapter 02 — Values, Types and Type Coercion

## Learning Objectives

Understand JavaScript's value categories, distinguish primitives from objects, reason about equality and conversion, and predict coercion without relying on memorized surprises.

## 1. Values and Types

### 1.1 The two broad categories

JavaScript values are either **primitive values** or **objects**.

Primitive types:
- `undefined`
- `null`
- `boolean`
- `number`
- `bigint`
- `string`
- `symbol`

All other values are objects, including arrays, functions, dates, maps, sets, and regular expressions.

```js
const count = 42;                   // number
const label = "items";              // string
const enabled = true;               // boolean
const missing = undefined;          // undefined
const empty = null;                 // null
const large = 9007199254740993n;    // bigint
const key = Symbol("id");           // symbol
const user = { name: "Asha" };      // object
```

### 1.2 Primitive immutability

Primitive values are immutable. An operation creates a new value rather than modifying an existing primitive.

```js
let message = "hello";
message.toUpperCase();
console.log(message); // "hello"

message = message.toUpperCase();
console.log(message); // "HELLO"
```

Object references can point to mutable objects:

```js
const user = { name: "Asha" };
user.name = "Ravi";
console.log(user.name); // "Ravi"
```

### 1.3 undefined versus null

- `undefined` commonly means a value has not been assigned or is absent.
- `null` is an intentional absence value.

```js
let result;
const selectedUser = null;

console.log(result);       // undefined
console.log(selectedUser); // null
```

JavaScript's historical `typeof null === "object"` behavior is a legacy quirk, not evidence that null is an object.

### 1.4 typeof and its limitations

```js
typeof "hello";       // "string"
typeof 10;            // "number"
typeof true;          // "boolean"
typeof undefined;     // "undefined"
typeof 10n;           // "bigint"
typeof Symbol();      // "symbol"
typeof {};            // "object"
typeof [];            // "object"
typeof function () {}; // "function"
typeof null;          // "object" (legacy quirk)
```

Use `Array.isArray(value)` to identify arrays. Use explicit null checks for null.

## 2. Equality and Conversion

### 2.1 Strict equality

`===` compares without performing the abstract type conversion associated with loose equality.

```js
5 === 5;       // true
5 === "5";     // false
null === undefined; // false
```

For objects, equality compares identity, not structural content:

```js
const first = { id: 1 };
const second = { id: 1 };

console.log(first === second); // false
console.log(first === first);  // true
```

### 2.2 Object.is

`Object.is` is similar to strict equality with two notable differences: it treats NaN as equal to itself and distinguishes positive and negative zero.

```js
Object.is(NaN, NaN); // true
NaN === NaN;         // false

Object.is(+0, -0);   // false
+0 === -0;           // true
```

### 2.3 Truthiness

Falsy values include:
- `false`
- `0`, `-0`, `0n`
- `""`
- `null`
- `undefined`
- `NaN`

Objects and arrays are truthy, even when empty.

```js
Boolean([]);  // true
Boolean({});  // true
Boolean("");  // false
Boolean("0"); // true
```

### 2.4 Explicit conversion

Prefer explicit conversion when intent should be obvious.

```js
Number("42");       // 42
String(42);         // "42"
Boolean(0);         // false
parseInt("42px", 10); // 42
parseFloat("3.14kg"); // 3.14
```

Be aware that `Number("")` returns 0, while `Number("hello")` returns NaN.

### 2.5 Coercion and operators

Some operators perform implicit conversion.

```js
"5" + 2;  // "52" — string concatenation
"5" - 2;  // 3 — numeric conversion
true + 1; // 2
```

The `+` operator can concatenate strings or add numeric values after primitive conversion. Other arithmetic operators generally perform numeric conversion.

### 2.6 Equality edge cases

Loose equality follows defined abstract equality rules; it is not a simple string conversion.

```js
0 == false;        // true
"" == 0;           // true
null == undefined; // true
[] == 0;           // true
[] == "";          // true
```

Prefer `===` and `!==` in application code. The common `value == null` idiom intentionally matches both null and undefined, but use it only when that behavior is explicit and understood.

## 3. Conversion Algorithms and Numeric Edge Cases

### 3.1 ToPrimitive

When an operation needs a primitive from an object, JavaScript applies primitive-conversion rules. Objects can customize conversion through `Symbol.toPrimitive`, and legacy conversion can involve `valueOf` and `toString`.

```js
const amount = {
  value: 12,
  [Symbol.toPrimitive](hint) {
    if (hint === "string") return `$${this.value}`;
    return this.value;
  }
};

console.log(amount + 3);      // 15
console.log(String(amount));  // "$12"
```

The hint depends on the operation. Do not assume every operator invokes conversion in the same way.

### 3.2 NaN

NaN means Not-a-Number and is a numeric value representing an invalid numeric result.

```js
const value = Number("not-a-number");

Number.isNaN(value); // true
isNaN("hello");      // true, but global isNaN coerces first
Number.isNaN("hello"); // false
```

Use `Number.isNaN` when you want to test whether the value itself is NaN without coercion.

### 3.3 Floating-point precision

JavaScript Number uses IEEE 754 binary64 floating-point representation.

```js
console.log(0.1 + 0.2); // 0.30000000000000004
```

For currency:
- Avoid treating binary floating-point as exact decimal arithmetic.
- Store integer minor units (for example, cents) when appropriate.
- Or use a well-reviewed decimal arithmetic library for domain requirements.

### 3.4 Safe integers and BigInt

```js
Number.MAX_SAFE_INTEGER;
Number.isSafeInteger(42);

const big = 9007199254740993n;
console.log(big + 2n);
```

BigInt supports arbitrary-size integer values within resource constraints, but cannot be mixed directly with Number arithmetic.

```js
1n + 1n; // 2n
// 1n + 1; // TypeError
```

### 3.5 Symbols

Symbols create unique primitive values and are often used as property keys for avoiding accidental name collisions.

```js
const internalId = Symbol("id");
const record = { [internalId]: 123, name: "Asha" };

console.log(record[internalId]); // 123
console.log(Object.keys(record)); // ["name"]
```

Symbol-keyed properties are not returned by `Object.keys`, but can be inspected with `Object.getOwnPropertySymbols` or `Reflect.ownKeys`.

## 4. Predicting Coercion Safely

### 4.1 A reliable reasoning process

When an expression looks surprising:

1. Identify each operand's current type.
2. Identify the operator's conversion rules.
3. Determine whether object-to-primitive conversion occurs.
4. Apply conversion in the correct order.
5. Evaluate the operator.
6. Verify with a minimal runnable example.

### 4.2 Avoid clever coercion in production

These expressions are valid but hard to maintain:

```js
[] + [];
[] + {};
!!"false";
```

Prefer explicit and intention-revealing code:

```js
const isEnabled = Boolean(configuration.enabled);
const quantity = Number(input.quantity);
```

### 4.3 Validation at system boundaries

Do not rely on coercion to validate external data.

```js
function parsePositiveInteger(input) {
  if (typeof input !== "string" || input.trim() === "") {
    throw new TypeError("Expected a non-empty numeric string");
  }

  const value = Number(input);
  if (!Number.isSafeInteger(value) || value <= 0) {
    throw new RangeError("Expected a positive safe integer");
  }

  return value;
}
```

Validation should express the domain's actual rules: allowed format, range, precision, and meaning.

## 5. Best Practices

- Prefer strict equality.
- Use explicit conversion at API and form boundaries.
- Distinguish missing, null, and invalid values.
- Use `Array.isArray` for array detection.
- Use `Number.isNaN` and `Number.isFinite` for numeric checks.
- Use BigInt only when integer magnitude exceeds Number's safe range and integration supports it.
- Avoid implicit coercion in business-critical calculations.
- Validate values before arithmetic or persistence.

## 6. Common Mistakes

- Assuming empty arrays and objects are falsy.
- Assuming `typeof null` returns "null".
- Treating `===` as deep object equality.
- Using global `isNaN` without realizing it coerces.
- Comparing floating-point results for exact decimal equality.
- Mixing Number and BigInt.
- Believing `const` makes referenced objects immutable.

## 7. Interview Questions and Answers

### Foundational questions
**1. What are JavaScript's primitive types?**  
Undefined, null, boolean, number, bigint, string, and symbol.

**2. What is the difference between primitive and reference values?**  
Primitives are immutable values. Objects have identity and can be mutable; variables hold references to them.

**3. Why does `typeof null` return "object"?**  
It is a long-standing language quirk retained for compatibility.

**4. How do you check whether a value is an array?**  
Use `Array.isArray(value)`.

**5. Is an empty array truthy?**  
Yes. All objects, including arrays, are truthy.

### Applied understanding questions
**6. What is the difference between `==` and `===`?**  
Loose equality applies abstract equality conversion rules; strict equality does not coerce operand types.

**7. What is the difference between NaN and undefined?**  
NaN is a numeric value representing an invalid numeric result. Undefined is a distinct primitive indicating an absent or unassigned value in many contexts.

**8. What does `Object.is` add compared with `===`?**  
It treats NaN as equal to itself and distinguishes positive from negative zero.

**9. Why is `[] == 0` true?**  
Loose equality converts the array to a primitive; an empty array stringifies to an empty string, which is then converted numerically to zero.

**10. What values are falsy?**  
False, positive/negative zero, 0n, empty string, null, undefined, and NaN.

### Internals and debugging questions
**11. Why does `"5" + 2` differ from `"5" - 2`?**  
Addition can concatenate strings after primitive conversion; subtraction performs numeric conversion.

**12. What is ToPrimitive?**  
It is an abstract conversion operation that obtains a primitive from an object, possibly using Symbol.toPrimitive or ordinary conversion methods.

**13. Why can 0.1 + 0.2 be imprecise?**  
Those decimal fractions cannot be represented exactly in binary floating-point.

**14. When should BigInt be used?**  
For integer values outside Number's safe integer range, provided APIs and serialization boundaries support it.

**15. Why is Number.isNaN safer than isNaN?**  
It does not coerce its argument before checking.

### Engineering scenario questions
**16. How would you design safe numeric parsing for user input?**  
Validate the input type and format, convert explicitly, then validate finiteness, range, integer-ness, and domain constraints.

**17. Does strict equality compare object contents?**  
No. It compares object identity. Structural comparison requires explicit domain logic.

**18. Why should implicit coercion be minimized in critical code?**  
It makes behavior harder to reason about, increases edge cases, and can allow invalid external input to flow into calculations.

**19. How are symbols useful in library design?**  
They can define collision-resistant property keys and integrate with language protocols such as iteration and primitive conversion.

**20. How should monetary values be represented?**  
Often as integer minor units or with decimal arithmetic, depending on the domain's precision and rounding requirements.

## 8. Practical Exercises

1. Build a table of `typeof` results for all primitive types and common objects.
2. Implement a function that distinguishes null, undefined, NaN, and ordinary values.
3. Predict then run at least ten loose-equality expressions.
4. Write safe parsing for a positive integer received as a string.
5. Demonstrate the difference between Number and BigInt.
6. Create an object with a custom `Symbol.toPrimitive` method.
7. Implement a decimal-safe addition helper for integer minor units.
8. Explain why two separately created objects with identical properties are not strictly equal.

## Key Takeaways

- JavaScript has seven primitive types; other values are objects.
- Strict equality avoids implicit type conversion.
- Truthiness, coercion, and object-to-primitive conversion follow defined rules.
- Number uses binary floating-point; BigInt handles large integers.
- Validate external values explicitly instead of relying on coercion.

## Further Reading

- [ECMAScript: Types](https://tc39.es/ecma262/#sec-ecmascript-data-types-and-values)
- [MDN: JavaScript data types and data structures](https://developer.mozilla.org/docs/Web/JavaScript/Guide/Data_structures)
- [MDN: Equality comparisons](https://developer.mozilla.org/docs/Web/JavaScript/Equality_comparisons_and_sameness)
