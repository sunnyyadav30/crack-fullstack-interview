# Chapter 14 — Advanced JavaScript: Iterators, Generators, Proxies and Metaprogramming

## Learning Objectives

Understand iterable and iterator protocols, build generators and asynchronous iterators, use Proxy and Reflect safely, and recognize where metaprogramming helps or harms maintainability.

## 1. Iteration Protocols

### 1.1 Iterable versus iterator

An **iterable** provides a `Symbol.iterator` method that returns an iterator.

An **iterator** provides a `next()` method that returns an iterator result:
- `value`
- `done`

```js
const values = [10, 20, 30];
const iterator = values[Symbol.iterator]();

iterator.next(); // { value: 10, done: false }
iterator.next(); // { value: 20, done: false }
iterator.next(); // { value: 30, done: false }
iterator.next(); // { value: undefined, done: true }
```

Arrays, strings, maps, and sets are iterable.

### 1.2 for...of

```js
for (const value of ["red", "green", "blue"]) {
  console.log(value);
}
```

The for...of statement consumes an iterable through its iterator protocol.

### 1.3 Custom iterable

```js
const range = {
  start: 1,
  end: 3,
  [Symbol.iterator]() {
    let current = this.start;
    const end = this.end;

    return {
      next() {
        if (current > end) return { value: undefined, done: true };
        return { value: current++, done: false };
      }
    };
  }
};

console.log([...range]); // [1, 2, 3]
```

This example shows that an iterable can generate values on demand rather than storing them all.

## 2. Generators

### 2.1 Generator functions

A generator function is declared with `function*` and returns a generator object, which is both an iterator and an iterable.

```js
function* createIds() {
  yield "id-1";
  yield "id-2";
  yield "id-3";
}

const ids = createIds();
ids.next(); // { value: "id-1", done: false }
```

### 2.2 yield and suspension

A generator pauses at yield and resumes when next is called. Its local execution state is preserved between resumptions.

```js
function* sequence() {
  const first = yield 1;
  const second = yield first + 1;
  return second + 1;
}

const iterator = sequence();
iterator.next();       // { value: 1, done: false }
iterator.next(10);     // { value: 11, done: false }
iterator.next(20);     // { value: 21, done: true }
```

The value passed to next becomes the result of the suspended yield expression, except on the initial next call.

### 2.3 Generator delegation

```js
function* first() {
  yield 1;
  yield 2;
}

function* combined() {
  yield 0;
  yield* first();
  yield 3;
}

[...combined()]; // [0, 1, 2, 3]
```

### 2.4 return and throw

Generator objects expose next, return, and throw operations. These can complete or inject an exception into the suspended generator.

Use try/finally inside generators for cleanup when iteration is closed early.

## 3. Async Iteration

### 3.1 Async iterables

An async iterable provides a `Symbol.asyncIterator` method. Its iterator's next method returns a Promise for an iterator result.

```js
async function consume(stream) {
  for await (const chunk of stream) {
    processChunk(chunk);
  }
}
```

The host or library defines the stream source; the language defines the async iteration protocol.

### 3.2 Async generators

```js
async function* generatePages(fetchPage) {
  let page = 1;

  while (true) {
    const result = await fetchPage(page);
    if (result.items.length === 0) return;

    yield result.items;
    page += 1;
  }
}
```

Async generators combine generator suspension with Promise-based asynchronous operations.

### 3.3 Backpressure

Pull-based iteration allows the consumer to request the next item when ready. This can help control resource use, but backpressure behavior depends on the source abstraction and its contract.

Do not assume every async iterable bounds internal buffering.

## 4. Proxy and Reflect

### 4.1 Proxy

A Proxy wraps a target object and intercepts operations through traps.

```js
const user = { name: "Asha" };

const observed = new Proxy(user, {
  get(target, property, receiver) {
    console.log("Reading", String(property));
    return Reflect.get(target, property, receiver);
  }
});

observed.name;
```

### 4.2 Common traps

Proxy traps can intercept:
- get and set
- has
- deleteProperty
- ownKeys
- getOwnPropertyDescriptor
- defineProperty
- apply and construct

A trap must respect Proxy invariants. Violating invariants causes a TypeError.

### 4.3 Reflect

Reflect provides methods corresponding to many internal object operations.

```js
const object = { count: 1 };

Reflect.get(object, "count");
Reflect.set(object, "count", 2);
Reflect.has(object, "count");
```

Using Reflect inside Proxy traps helps preserve standard semantics, including receiver behavior.

### 4.4 Validation proxy

```js
const settings = new Proxy({ volume: 50 }, {
  set(target, property, value, receiver) {
    if (property === "volume" && (!Number.isFinite(value) || value < 0 || value > 100)) {
      throw new RangeError("volume must be between 0 and 100");
    }

    return Reflect.set(target, property, value, receiver);
  }
});
```

Use proxies only where interception adds a clear value. Explicit setter methods or schema validation may be easier to debug.

### 4.5 Revocable proxies

```js
const revocable = Proxy.revocable({ data: 1 }, {});
console.log(revocable.proxy.data);
revocable.revoke();
// revocable.proxy.data; // TypeError
```

Revocable proxies can end access through a proxy reference, but they do not erase other references to the original target.

## 5. Metaprogramming and Symbols

### 5.1 Symbols and well-known protocols

Well-known symbols allow objects to customize language operations:
- `Symbol.iterator`
- `Symbol.asyncIterator`
- `Symbol.toPrimitive`
- `Symbol.hasInstance`
- `Symbol.toStringTag`

These protocols let custom objects participate in language constructs.

### 5.2 Reflection

Reflection means inspecting or manipulating program structures. JavaScript provides tools such as:
- Object property descriptor methods.
- Reflect operations.
- Proxy interception.
- Function and class metadata through ordinary object properties.

Use reflection carefully because dynamic behavior can obscure contracts.

### 5.3 When metaprogramming is appropriate

Good use cases:
- Framework-level observation or dependency tracking.
- Validation and instrumentation layers.
- Dynamic adapters around unknown objects.
- Custom iteration or resource abstractions.

Potential downsides:
- Hidden control flow.
- Debugging complexity.
- Runtime overhead.
- Proxy invariants and edge cases.
- Harder static analysis and type modeling.

## 6. Best Practices

- Implement iteration protocols only when they clarify a domain abstraction.
- Prefer generators for lazy sequential value production.
- Use async iteration for naturally asynchronous streams or paginated sources.
- Document whether sources buffer and how they handle backpressure.
- Use Reflect in Proxy traps to preserve default behavior.
- Keep Proxy traps small and predictable.
- Avoid using metaprogramming where a normal function or class is clearer.
- Test Proxy invariants and edge cases.

## 7. Common Mistakes

- Confusing an iterable with its iterator.
- Forgetting that a generator is lazy and must be advanced.
- Misunderstanding the value passed to generator.next.
- Assuming async iterables automatically provide backpressure.
- Violating Proxy invariants.
- Forgetting receiver semantics in get/set traps.
- Using Proxy for simple validation that a setter could handle.
- Assuming revoking a proxy destroys its target.

## 8. Interview Questions and Answers

### Foundational questions
**1. What is an iterable?**  
An object that provides a method at Symbol.iterator returning an iterator.

**2. What is an iterator?**  
An object with a next method returning an iterator result containing value and done.

**3. What does for...of consume?**  
An iterable.

**4. What is a generator?**  
A function that can suspend and resume execution using yield and returns an iterator-like generator object.

**5. Are generators eager?**  
No. They produce values on demand when advanced.

### Applied understanding questions
**6. What is the difference between yield and return?**  
Yield suspends a generator and can later resume it; return completes the generator.

**7. What does yield* do?**  
It delegates iteration to another iterable or iterator.

**8. What does the argument to generator.next provide?**  
It becomes the result of the currently suspended yield expression, except on the initial call.

**9. What is an async iterable?**  
An object whose Symbol.asyncIterator method returns an iterator whose next results are Promises.

**10. What is an async generator?**  
A generator that can await asynchronous work and yields values through the async iteration protocol.

### Internals and debugging questions
**11. What is a Proxy?**  
An object that wraps a target and intercepts selected fundamental operations through traps.

**12. What is Reflect used for?**  
It exposes methods corresponding to internal object operations and helps delegate standard behavior from Proxy traps.

**13. What are Proxy invariants?**  
Constraints that traps must obey to preserve fundamental object integrity semantics.

**14. Why is receiver important in Reflect.get and Reflect.set?**  
It preserves correct this behavior for accessors and inherited property operations.

**15. What is a revocable Proxy?**  
A proxy that can be explicitly disabled through a revoke function.

### Engineering scenario questions
**16. When would you design a custom iterable?**  
When a domain object naturally represents a sequence that should be consumed by for...of, spread, or other iterable consumers.

**17. How can async iteration help with large datasets?**  
It allows consumers to request items incrementally rather than materializing the entire dataset at once, depending on source buffering.

**18. Does async iteration guarantee backpressure?**  
No. It defines a pull protocol, but buffering and flow-control guarantees depend on the source implementation.

**19. Why should Proxy use be limited?**  
It introduces hidden interception, edge cases, potential performance costs, and stricter invariants that can complicate debugging.

**20. Give a practical metaprogramming use case.**  
A framework can use proxies to observe property access and writes for reactive dependency tracking, while carefully managing invariants and runtime overhead.

## 9. Practical Exercises

1. Implement a custom iterable representing a numeric range.
2. Build a generator that yields paginated identifiers.
3. Demonstrate next(value), return, and throw on a generator.
4. Write a generator that delegates to another generator with yield*.
5. Create an async generator that yields pages from a mock API.
6. Add a Proxy that logs property reads and writes.
7. Implement a validation Proxy and test boundary values.
8. Use Reflect.get and Reflect.set with a receiver.
9. Create and revoke a revocable Proxy.
10. Document a case where a regular class would be clearer than a Proxy.

## Key Takeaways

- Iterable and iterator are distinct protocols.
- Generators provide lazy, resumable iteration.
- Async iterators represent asynchronous value production.
- Proxy intercepts object operations; Reflect delegates standard semantics.
- Metaprogramming is powerful but adds hidden behavior and maintenance cost.

## Further Reading

- [ECMAScript: Control Abstraction Objects](https://tc39.es/ecma262/#sec-control-abstraction-objects)
- [MDN: Iteration protocols](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Iteration_protocols)
- [MDN: Proxy](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Proxy)
- [MDN: Reflect](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Reflect)
