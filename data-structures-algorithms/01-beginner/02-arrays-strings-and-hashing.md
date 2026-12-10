# Arrays, Strings and Hashing

This chapter covers four foundational data structures used constantly in Node.js applications:

1. Arrays
2. Strings
3. Hash Maps (`Map` and plain objects)
4. Hash Sets (`Set`)

The focus is on choosing the right structure, understanding JavaScript and Node.js behavior, analyzing complexity, and applying these structures in backend code.

---

## 1. Arrays

### What is an array?

An array is an ordered collection of values. JavaScript arrays are dynamic, zero-indexed objects with specialized behavior for integer-indexed properties. They can grow or shrink and can contain values of different types.

```js
const jobs = ["email", "report", "cleanup"];
jobs.push("notification");

console.log(jobs[0]); // "email"
console.log(jobs.length); // 4
```

### Common operations and complexity

| Operation | Typical complexity | Notes |
|---|---:|---|
| Access by index | O(1) | Direct indexed access |
| Search by value | O(n) | May inspect every element |
| Append with `push` | Amortized O(1) | Occasional resizing makes an individual append more expensive |
| Remove last with `pop` | O(1) | Removes the final element |
| Insert at beginning with `unshift` | O(n) | Existing indexes must shift |
| Remove beginning with `shift` | O(n) | Remaining indexes must shift |
| Insert/remove in middle | O(n) | Elements after the position may shift |
| Iterate all elements | O(n) | Visits each element |

These are typical operation costs, not a promise about every engine implementation or every array shape.

### Common Node.js use cases

- Collecting a bounded batch of database records before bulk processing.
- Holding request validation errors.
- Processing results returned by an API.
- Maintaining an ordered list of tasks or events.
- Transforming data with `map`, `filter`, and `reduce`.

### Practical example: process a batch safely

```js
async function processBatch(records, processRecord) {
  const results = [];

  for (const record of records) {
    results.push(await processRecord(record));
  }

  return results;
}
```

This processes records sequentially. It is appropriate when order matters or downstream work must be limited. For independent operations, controlled concurrency may be more efficient than either fully sequential or unbounded `Promise.all()` execution.

### Important JavaScript behavior

**Sparse arrays**

```js
const values = [];
values[3] = "ready";

console.log(values.length); // 4
console.log(0 in values); // false
```

A sparse array can contain empty slots. Some array methods skip empty slots, while others observe the length or treat missing indexes differently. Avoid accidentally creating sparse arrays when processing untrusted indexes.

**Mutation versus non-mutating operations**

```js
const original = [3, 1, 2];

const sortedCopy = [...original].sort((a, b) => a - b);

console.log(original); // [3, 1, 2]
console.log(sortedCopy); // [1, 2, 3]
```

Methods such as `push`, `pop`, `splice`, `sort`, and `reverse` mutate the array. Methods such as `map`, `filter`, and `slice` return new arrays. Be explicit about mutation when arrays are shared between functions.

**Shallow copies**

```js
const users = [{ id: 1, active: true }];
const copy = [...users];

copy[0].active = false;

console.log(users[0].active); // false
```

Spread syntax copies the outer array, not nested objects.

### Common interview questions

**Q1. Why is array index access O(1), while searching is O(n)?**

An array index identifies a position directly. Searching by value has no such position in advance, so a general search may need to inspect every element.

**Q2. Why are `shift()` and `unshift()` generally O(n)?**

They change the index of existing elements. The engine must account for the elements moving to new positions.

**Q3. What does amortized O(1) append mean?**

Most appends are constant-time, but an append that requires capacity growth can take longer. Averaged over a sequence of appends, the cost per append remains constant.

**Q4. What is the difference between `slice()` and `splice()`?**

`slice()` returns a shallow copy of a selected range without changing the original array. `splice()` changes the original array by removing, replacing, or inserting elements.

**Q5. When would you avoid storing an unbounded number of items in an array?**

When the process may receive an unbounded stream or workload. An ever-growing array can increase memory usage until the process becomes unstable. Use streaming, pagination, bounded queues, or persistence depending on the requirement.

**Q6. Is `sort()` numeric by default?**

No. Without a comparator, JavaScript sorts elements by their string representations. For numbers, use a comparator such as `(a, b) => a - b`.

---

## 2. Strings

### What is a string?

A JavaScript string is an immutable sequence of UTF-16 code units. String operations produce new strings rather than modifying an existing string in place.

```js
const status = "pending";
const updated = status.toUpperCase();

console.log(status); // "pending"
console.log(updated); // "PENDING"
```

### Common operations

| Operation | Typical complexity |
|---|---:|
| Read `str[index]` | O(1) by code-unit index |
| `includes()` / `indexOf()` | O(n) typical search |
| `slice()` | O(k) for the resulting substring in practical cost models |
| `split()` | O(n) plus allocation for parts |
| `toLowerCase()` | O(n) plus allocation |
| Concatenation | Depends on engine and total output size; repeated concatenation can be costly |

Treat complexity as an interview-level model; actual string representations and optimizations vary by engine.

### Important Unicode distinction

JavaScript string indexes refer to UTF-16 code units, not necessarily user-perceived characters.

```js
const text = "A😀B";

console.log(text.length); // 4 code units
console.log([...text].length); // 3 Unicode code points
```

Even iterating by code point does not fully count user-perceived grapheme clusters. Some visible characters are made from multiple code points. Use `Intl.Segmenter` when grapheme-aware segmentation is required.

```js
const segmenter = new Intl.Segmenter("en", {
  granularity: "grapheme",
});

const graphemes = [...segmenter.segment("👨‍👩‍👧‍👦")];
console.log(graphemes.length); // 1
```

### Practical Node.js example: normalize input for comparison

```js
function normalizeEmailForLookup(email) {
  return email.trim().toLowerCase();
}

const emailIndex = new Map();

function addUser(user) {
  const key = normalizeEmailForLookup(user.email);

  if (emailIndex.has(key)) {
    throw new Error("Email already registered");
  }

  emailIndex.set(key, user.id);
}
```

Normalization rules are domain-specific. Do not assume every identifier or every part of an email address can safely be lowercased for all business purposes without defining the product's policy.

### Common interview questions

**Q1. Are JavaScript strings mutable?**

No. String methods return new strings. They do not modify the original string.

**Q2. Why can `"😀".length` return 2?**

Because the character is represented by a UTF-16 surrogate pair, which consists of two code units.

**Q3. What is the difference between `slice()` and `substring()`?**

Both extract a portion of a string, but they handle negative indexes differently. `slice()` interprets negative indexes relative to the end; `substring()` treats negative values as zero and swaps its arguments if the start is greater than the end.

**Q4. How would you check whether two strings are anagrams?**

Normalize according to the problem's rules, then compare character frequencies using a Map or a fixed-size frequency array when the allowed alphabet is known. The frequency approach is O(n) time and O(k) extra space for k distinct characters.

**Q5. Why can repeated string concatenation be inefficient?**

Repeatedly creating larger strings can cause substantial copying and allocation. For large generated text, collecting chunks in an array and joining once can be clearer and more predictable.

```js
const chunks = [];

for (const row of rows) {
  chunks.push(formatRow(row));
}

const output = chunks.join("\n");
```

---

## 3. Hash Maps

### What is a Hash Map?

A Hash Map stores key-value pairs and supports efficient lookup, insertion, and deletion by key. A hash function maps a key to an internal location. Collisions occur when different keys map to the same location; an implementation must handle them.

In JavaScript, use:

- `Map` for general-purpose key-value collections.
- Plain objects for records with string or symbol property keys, especially when the data naturally represents a fixed-shape object.

### Map example

```js
const userById = new Map();

userById.set(101, { name: "Asha" });
userById.set(102, { name: "Ravi" });

console.log(userById.get(101)); // { name: "Asha" }
console.log(userById.has(102)); // true

userById.delete(101);
```

### Map versus plain object

| Feature | `Map` | Plain object |
|---|---|---|
| Key types | Any value | String or symbol |
| Size | `map.size` | No direct size property |
| Iteration | Insertion order | Property enumeration rules |
| Prototype keys | No inherited object properties as entries | Inherits from its prototype unless created with null prototype |
| Typical use | Dynamic lookup/index | Structured records and JSON-like data |

Use `Object.hasOwn(obj, key)` when checking own properties on an object. For dictionary-like untrusted keys, consider `Map` or `Object.create(null)` rather than a normal object.

### Time complexity

Hash maps typically provide average O(1) lookup, insertion, and deletion. Worst-case behavior can degrade depending on collisions and implementation details. JavaScript's specification does not require a particular hash-table implementation or promise strict O(1) operations.

### Practical example: count request status codes

```js
function countStatuses(requests) {
  const counts = new Map();

  for (const request of requests) {
    const status = request.statusCode;
    counts.set(status, (counts.get(status) ?? 0) + 1);
  }

  return counts;
}

const requests = [
  { statusCode: 200 },
  { statusCode: 500 },
  { statusCode: 200 },
  { statusCode: 404 },
];

console.log([...countStatuses(requests)]);
// [[200, 2], [500, 1], [404, 1]]
```

### Practical example: avoid repeated linear searches

Less efficient nested lookup:

```js
function attachProfiles(orders, users) {
  return orders.map((order) => ({
    ...order,
    user: users.find((user) => user.id === order.userId),
  }));
}
```

If there are n orders and m users, this can take O(n × m) time.

Build an index once:

```js
function attachProfiles(orders, users) {
  const userById = new Map(users.map((user) => [user.id, user]));

  return orders.map((order) => ({
    ...order,
    user: userById.get(order.userId),
  }));
}
```

This takes O(m + n) expected time and O(m) additional space.

### Key equality in Map

Map uses SameValueZero equality for keys. Primitive values with the same value match, but two separately created objects are different keys because they have different identities.

```js
const cache = new Map();

cache.set({ id: 1 }, "result");

console.log(cache.get({ id: 1 })); // undefined
```

For object-shaped identifiers, use a stable primitive key or retain and reuse the same object reference.

### Common interview questions

**Q1. How does a Hash Map work internally?**

Conceptually, it hashes a key to locate a bucket or slot, then handles collisions when multiple keys map to the same location. The exact internal strategy depends on the implementation.

**Q2. What is a hash collision?**

A collision occurs when two different keys map to the same hash location. A hash map must resolve collisions while preserving correct key lookup.

**Q3. What is the average time complexity of Map operations?**

Lookup, insertion, and deletion are commonly modeled as average O(1), with implementation-dependent worst-case behavior.

**Q4. When should you use Map instead of an object?**

Use Map for dynamic collections with arbitrary key types, frequent additions/removals, direct size access, and predictable insertion-order iteration. Use objects for structured records and data intended to map naturally to JSON.

**Q5. Why does using an object as a Map key sometimes surprise developers?**

Object keys are compared by identity, not by their contents. Two objects with identical properties are still distinct keys.

**Q6. How does a Map help optimize nested loops?**

Build a lookup index once, then perform repeated expected-constant-time lookups instead of scanning a collection for each item. This can reduce O(n × m) work to O(n + m) expected work.

**Q7. Is a JavaScript Map a distributed cache?**

No. A Map exists in the memory of one JavaScript runtime context. It is not shared across Node.js processes or machines, and its contents are lost when that runtime exits.

---

## 4. Hash Sets

### What is a Hash Set?

A Set stores unique values. It is useful when the main requirement is membership testing or deduplication rather than associating values with separate data.

JavaScript provides the built-in `Set`.

```js
const processedIds = new Set();

processedIds.add("job-101");
processedIds.add("job-102");
processedIds.add("job-101");

console.log(processedIds.size); // 2
console.log(processedIds.has("job-102")); // true
```

### Time complexity

Set insertion, deletion, and membership checks are commonly modeled as average O(1). Iterating through all values is O(n). These are typical complexity models, not strict guarantees from the JavaScript specification.

### Practical example: remove duplicate identifiers

```js
function uniqueUserIds(events) {
  const ids = new Set();

  for (const event of events) {
    ids.add(event.userId);
  }

  return [...ids];
}
```

### Practical example: detect duplicate records

```js
function hasDuplicateIds(records) {
  const seen = new Set();

  for (const record of records) {
    if (seen.has(record.id)) {
      return true;
    }

    seen.add(record.id);
  }

  return false;
}
```

This takes O(n) expected time and O(n) extra space.

### Set equality behavior

Like Map keys, Set values use SameValueZero equality. Primitive duplicates collapse, but distinct objects are considered different even if their properties are identical.

```js
const values = new Set();

values.add({ id: 1 });
values.add({ id: 1 });

console.log(values.size); // 2
```

If uniqueness is based on a field such as `id`, store that field rather than the whole object.

### Common interview questions

**Q1. What is the difference between Map and Set?**

Map stores key-value pairs. Set stores unique values and is primarily used for membership checks and deduplication.

**Q2. How would you remove duplicates from an array?**

```js
const unique = [...new Set(values)];
```

This preserves the first-seen iteration order of values.

**Q3. How would you find the intersection of two arrays?**

```js
function intersection(first, second) {
  const secondSet = new Set(second);
  return [...new Set(first)].filter((value) => secondSet.has(value));
}
```

This is expected O(n + m) time and O(m + u) extra space, where u is the number of unique values in the first array.

**Q4. Can a Set contain objects?**

Yes. Object values are unique by reference identity, not by structural equality.

**Q5. When is Set better than repeatedly calling `array.includes()`?**

When many membership checks are performed against the same collection. Building a Set costs O(n) expected time, after which each membership check is commonly O(1) on average. For a single small lookup, an array may be simpler.

---

## Choosing the Right Structure

| Requirement | Suitable structure |
|---|---|
| Ordered collection with index access | Array |
| Text processing | String |
| Lookup by key | Map |
| Structured record with named fields | Object |
| Unique values and membership checks | Set |
| Preserve input order while removing duplicates | Set, then convert to array |

## Senior-Level Scenario Questions

**Q1. An API endpoint enriches 20,000 orders with user details. The current code uses `users.find()` for every order. How would you improve it?**

Build a Map indexed by user ID once, then enrich each order with a Map lookup. Explain the expected reduction from O(n × m) to O(n + m), the memory trade-off, and how to handle missing users.

**Q2. A Node.js worker stores every processed event ID in a Set. After several days, memory usage keeps growing. What would you investigate?**

Check whether the Set is unbounded, whether IDs need to be retained indefinitely, and whether the requirement can be met with a time-bounded cache, durable deduplication store, partitioned retention, or a bounded data structure. A Set provides membership checks but does not provide eviction or persistence automatically.

**Q3. A service receives a large JSON payload and performs repeated array transformations. What would you examine?**

Inspect payload size, intermediate array allocations, repeated scans, mutation and copying, and whether the workload should be streamed or paginated. Measure with representative data before optimizing.

**Q4. A cache uses objects as Map keys, but lookups frequently miss even when the object properties appear identical. Why?**

Map compares object keys by reference identity. Use a stable primitive identifier or reuse the original object reference.

**Q5. You need to process a very large file line by line in Node.js. Should you read all lines into an array first?**

Usually not if the file can be large or unbounded. Use Node.js streams and process chunks incrementally to control memory usage and apply backpressure.

## Key Takeaways

- Arrays are ordered and provide direct index access, but insertion or deletion near the beginning or middle is typically O(n).
- JavaScript strings are immutable UTF-16 sequences; code-unit length is not always the number of visible characters.
- Map is a strong default for dynamic key-value indexes in Node.js.
- Set is useful for uniqueness and repeated membership checks.
- Map and Set compare object keys/values by identity, not by deep structural equality.
- In-memory collections are local to a runtime context; they are not distributed storage.
- Choose data structures based on access patterns, memory constraints, ordering needs, and lifecycle.

## Scope Note

This chapter is the primary Node.js reference. Frontend examples involving array rendering, UI state, selection, and client-side indexing are documented separately in the supplementary UI chapter.
