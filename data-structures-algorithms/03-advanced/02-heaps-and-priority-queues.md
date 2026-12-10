# Advanced Chapter 02: Heap and Priority Queue

## 1. Learning Objectives

By the end of this chapter, you should be able to:

- Explain min heaps and max heaps and their array representation.
- Implement insertion, peek, extraction, and heap construction in JavaScript.
- Understand the difference between heap insertion and bottom-up heapify.
- Use a priority queue to process work by priority.
- Recognize top-K, kth-largest, and merge-K patterns in interviews.
- Choose between a heap, sorting, and a balanced search tree based on workload.

All examples use JavaScript on Node.js. No external package is required.

---

## 2. Heap Fundamentals

A **binary heap** is a complete binary tree that satisfies the heap-order property.

- **Min heap:** every parent is less than or equal to its children. The smallest value is at the root.
- **Max heap:** every parent is greater than or equal to its children. The largest value is at the root.

A heap is not a binary search tree. It guarantees ordering only between a parent and its children, not across the entire tree.

### Array representation

For a zero-indexed array:

- Parent of index `i`: `Math.floor((i - 1) / 2)`
- Left child: `2 * i + 1`
- Right child: `2 * i + 2`

Example min heap:

```text
        2
      /   \
     5     4
    / \   /
   9   7  8

Array: [2, 5, 4, 9, 7, 8]
```

The complete-tree property makes the array representation compact: no pointers or sparse tree structure are needed.

### Complexity

| Operation | Time |
|---|---:|
| Peek root | O(1) |
| Insert | O(log n) |
| Extract root | O(log n) |
| Build heap from array | O(n) |
| Search for arbitrary value | O(n) |
| Heap storage | O(n) |

---

## 3. Implement a Min Heap

The key operations are:

1. Insert at the end, then sift up while the parent is larger.
2. Remove the root, move the last element to the root, then sift down.
3. Peek without modifying the heap.

```js
class MinHeap {
  constructor() {
    this.items = [];
  }

  get size() {
    return this.items.length;
  }

  peek() {
    return this.items[0] ?? null;
  }

  parent(i) {
    return Math.floor((i - 1) / 2);
  }

  left(i) {
    return 2 * i + 1;
  }

  right(i) {
    return 2 * i + 2;
  }

  swap(i, j) {
    [this.items[i], this.items[j]] = [this.items[j], this.items[i]];
  }

  insert(value) {
    this.items.push(value);
    this.siftUp(this.size - 1);
  }

  siftUp(index) {
    while (index > 0) {
      const parentIndex = this.parent(index);

      if (this.items[parentIndex] <= this.items[index]) break;

      this.swap(parentIndex, index);
      index = parentIndex;
    }
  }

  extractMin() {
    if (this.size === 0) return null;
    if (this.size === 1) return this.items.pop();

    const min = this.items[0];
    this.items[0] = this.items.pop();
    this.siftDown(0);

    return min;
  }

  siftDown(index) {
    while (true) {
      let smallest = index;
      const left = this.left(index);
      const right = this.right(index);

      if (
        left < this.size &&
        this.items[left] < this.items[smallest]
      ) {
        smallest = left;
      }

      if (
        right < this.size &&
        this.items[right] < this.items[smallest]
      ) {
        smallest = right;
      }

      if (smallest === index) break;

      this.swap(index, smallest);
      index = smallest;
    }
  }
}

const heap = new MinHeap();
[7, 2, 9, 1, 5].forEach(value => heap.insert(value));

console.log(heap.peek());      // 1
console.log(heap.extractMin()); // 1
console.log(heap.extractMin()); // 2
```

**Invariant:** after every public operation, each parent is less than or equal to its children.

Common implementation bugs:
- Forgetting to update the current index after a swap.
- Accessing a child without checking its index is within the array.
- Handling the one-element extraction case incorrectly.
- Returning the last element instead of the old root during extraction.

---

## 4. Max Heap

A max heap is the same structure with reversed comparisons. The root contains the maximum value.

You can implement it separately or generalize the heap with a comparator. A comparator-based implementation is useful when priorities are objects rather than numbers.

```js
class Heap {
  constructor(compare) {
    this.items = [];
    this.compare = compare;
  }

  get size() {
    return this.items.length;
  }

  peek() {
    return this.items[0] ?? null;
  }

  swap(i, j) {
    [this.items[i], this.items[j]] = [this.items[j], this.items[i]];
  }

  push(value) {
    this.items.push(value);
    let i = this.size - 1;

    while (i > 0) {
      const p = Math.floor((i - 1) / 2);
      if (this.compare(this.items[i], this.items[p]) >= 0) break;
      this.swap(i, p);
      i = p;
    }
  }

  pop() {
    if (this.size === 0) return null;
    if (this.size === 1) return this.items.pop();

    const root = this.items[0];
    this.items[0] = this.items.pop();

    let i = 0;
    while (true) {
      const left = 2 * i + 1;
      const right = 2 * i + 2;
      let best = i;

      if (
        left < this.size &&
        this.compare(this.items[left], this.items[best]) < 0
      ) best = left;

      if (
        right < this.size &&
        this.compare(this.items[right], this.items[best]) < 0
      ) best = right;

      if (best === i) break;
      this.swap(i, best);
      i = best;
    }

    return root;
  }
}

// Min heap: smallest item has highest priority.
const minHeap = new Heap((a, b) => a - b);

// Max heap: largest item has highest priority.
const maxHeap = new Heap((a, b) => b - a);

[4, 1, 8, 3].forEach(x => maxHeap.push(x));
console.log(maxHeap.pop()); // 8
```

The comparator contract here is: a negative result means the first item should be closer to the root.

---

## 5. Heapify: Build a Heap Efficiently

Repeated insertion builds a heap in O(n log n). If all values are already available, bottom-up heap construction takes **O(n)**.

Start at the last non-leaf node and sift down each node moving backwards to the root. Leaves already satisfy the heap property.

```js
function heapifyMin(values) {
  const items = [...values];

  function siftDown(i) {
    while (true) {
      let smallest = i;
      const left = 2 * i + 1;
      const right = 2 * i + 2;

      if (left < items.length && items[left] < items[smallest]) {
        smallest = left;
      }
      if (right < items.length && items[right] < items[smallest]) {
        smallest = right;
      }
      if (smallest === i) return;

      [items[i], items[smallest]] = [items[smallest], items[i]];
      i = smallest;
    }
  }

  for (let i = Math.floor(items.length / 2) - 1; i >= 0; i--) {
    siftDown(i);
  }

  return items;
}

// Heapify an existing numeric array in linear time.
```

The example above should use a numeric input array; here is the runnable call:

```js
console.log(heapifyMin([9, 4, 7, 1, 5, 3]));
// A valid min-heap array, e.g. [1, 4, 3, 9, 5, 7]
```

Why O(n), not O(n log n)? Most nodes are near the leaves and move only a small distance. Only a few nodes near the root can move many levels.

---

## 6. Priority Queue

A priority queue removes items according to priority, not arrival order. A heap is a common implementation.

Example: a backend worker processes higher-priority jobs first.

```js
const jobs = new Heap((a, b) => b.priority - a.priority);

jobs.push({ id: "email-1", priority: 2 });
jobs.push({ id: "payment-1", priority: 10 });
jobs.push({ id: "report-1", priority: 4 });

console.log(jobs.pop());
// { id: 'payment-1', priority: 10 }
```

For equal priorities, this implementation does not guarantee FIFO order. If stable ordering is required, add an increasing sequence number as a tie-breaker:

```js
let sequence = 0;

function addJob(queue, job) {
  queue.push({ ...job, sequence: sequence++ });
}

const stableQueue = new Heap((a, b) =>
  b.priority - a.priority || a.sequence - b.sequence
);
```

Practical uses:
- Scheduling jobs by urgency.
- Retry queues and delayed task dispatch (with additional time logic).
- Selecting the next event in a simulation.
- Routing and graph algorithms such as Dijkstra's algorithm.

---

## 7. Top-K and Kth Element Patterns

### Kth largest element

Keep a min heap of size K. The root is the smallest among the current K largest values. If a new value is larger than the root, replace the root.

Time: O(n log k). Space: O(k).

```js
function kthLargest(nums, k) {
  if (k < 1 || k > nums.length) {
    throw new RangeError("k must be between 1 and nums.length");
  }

  const heap = new MinHeap();

  for (const num of nums) {
    if (heap.size < k) {
      heap.insert(num);
    } else if (num > heap.peek()) {
      heap.extractMin();
      heap.insert(num);
    }
  }

  return heap.peek();
}

console.log(kthLargest([3, 2, 1, 5, 6, 4], 2)); // 5
```

This returns the kth largest **including duplicates**. If the problem asks for kth distinct largest, deduplicate first or maintain a set with clearly defined semantics.

### Top K frequent values

Count frequencies with a Map, then maintain a min heap of size K based on frequency.

```js
function topKFrequent(nums, k) {
  const counts = new Map();

  for (const num of nums) {
    counts.set(num, (counts.get(num) ?? 0) + 1);
  }

  const heap = new Heap((a, b) =>
    a.frequency - b.frequency
  );

  for (const [value, frequency] of counts) {
    heap.push({ value, frequency });
    if (heap.size > k) heap.pop();
  }

  return heap.items
    .sort((a, b) => b.frequency - a.frequency)
    .map(item => item.value);
}

console.log(topKFrequent([1, 1, 1, 2, 2, 3], 2));
// [1, 2]
```

Complexity: O(n + m log k + k log k), where m is the number of distinct values. Space: O(m + k). The final sort orders the selected K values.

### Merge K sorted arrays

Keep one current element from each array in a min heap. After removing the smallest, add the next element from that same array.

Time: O(N log k), where N is the total number of elements and k is the number of arrays. Space: O(k) for the heap, excluding output.

```js
function mergeKSortedArrays(arrays) {
  const heap = new Heap((a, b) => a.value - b.value);

  arrays.forEach((array, arrayIndex) => {
    if (array.length > 0) {
      heap.push({ value: array[0], arrayIndex, elementIndex: 0 });
    }
  });

  const result = [];

  while (heap.size > 0) {
    const current = heap.pop();
    result.push(current.value);

    const nextIndex = current.elementIndex + 1;
    const source = arrays[current.arrayIndex];

    if (nextIndex < source.length) {
      heap.push({
        value: source[nextIndex],
        arrayIndex: current.arrayIndex,
        elementIndex: nextIndex
      });
    }
  }

  return result;
}

console.log(mergeKSortedArrays([
  [1, 4, 7],
  [2, 5, 8],
  [3, 6, 9]
]));
// [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

---

## 8. Heap vs Sorting vs Other Structures

| Requirement | Suitable choice | Reason |
|---|---|---|
| Repeatedly get min/max while values change | Heap | O(log n) insertion and extraction |
| Need all values fully sorted once | Sorting | O(n log n), simpler result |
| Need kth largest, with small K | Min heap of size K | O(n log k), O(k) extra space |
| Need fast membership lookup | Set / Map | Average O(1) lookup |
| Need ordered range queries and predecessor/successor | Balanced search tree | Maintains global ordering |
| Need FIFO processing | Queue | Preserves arrival order |

A heap does not efficiently support arbitrary search, deletion by value, or sorted iteration. Do not choose it simply because the problem contains the word “priority.”

---

## 9. Common Interview Questions

**1. What is a heap?**  
A complete binary tree that satisfies a parent-child ordering rule. It is commonly stored in an array.

**2. Is a heap fully sorted?**  
No. Only the parent-child relationship is guaranteed. A heap array is not a sorted array.

**3. Why is peek O(1)?**  
The min or max is stored at index zero.

**4. Why are insert and extract O(log n)?**  
The element may move along the height of a complete binary tree, which is O(log n).

**5. Why is heap construction O(n)?**  
Bottom-up heapify spends most of its work on many low-level nodes that can move only a short distance.

**6. When should you use a heap of size K?**  
When you need the largest or smallest K values and K is much smaller than N. It reduces extra space to O(k) and processing to O(n log k).

**7. Can a heap contain duplicates?**  
Yes. The heap property allows equal parent and child values.

**8. What happens if priorities are equal?**  
No stable order is guaranteed unless a sequence number or another tie-breaker is included.

**9. How is a heap different from a BST?**  
A heap efficiently exposes the min/max root but does not support efficient arbitrary search. A BST maintains a global ordering useful for searching and range operations.

**10. Is JavaScript Array.sort a priority queue?**  
No. Sorting the full array repeatedly is generally more work than maintaining a heap when items are continuously inserted and extracted.

---

## 10. Senior-Level Scenario Questions

1. Your Node.js worker receives jobs with different urgency levels. How would you design priority ordering, and how would you prevent starvation of low-priority jobs?
2. An API must return the top 20 products by sales from millions of records. When would you use a bounded heap, a database query with ORDER BY/LIMIT, or a streaming aggregation?
3. A telemetry pipeline continuously receives events and must process the event with the earliest deadline. What data structure would you use, and how would you handle updates or cancellation?
4. Your priority queue has many jobs with identical priorities. How would you preserve FIFO behavior?
5. A service needs the median of a continuously arriving stream. How can two heaps solve this?
6. You need to merge hundreds of sorted log streams. Why is a heap more efficient than concatenating and sorting all records?
7. A heap-based implementation is unexpectedly slow in production. What would you measure: heap size, comparator cost, allocation, GC, or input distribution?
8. How would you handle a job whose priority changes after it has already been enqueued? Discuss lazy invalidation versus an indexed heap.

---

## 11. Common Mistakes

- Assuming the entire heap array is sorted.
- Using a max heap when the bounded top-K approach requires a min heap (or vice versa).
- Forgetting to define behavior for invalid K values or empty input.
- Ignoring duplicate semantics in kth-largest questions.
- Assuming equal-priority elements are FIFO.
- Using a heap for arbitrary lookup, where a Map or Set is more suitable.
- Re-sorting all values after every insertion instead of maintaining the heap.
- Writing a comparator that is inconsistent or expensive.

---

## 12. Coding Practice

Implement these without looking at solutions first.

### Core implementation
1. Implement a max heap with `insert`, `peek`, and `extractMax`.
2. Implement a generic comparator-based heap.
3. Implement bottom-up heapify for a min heap.
4. Convert a min heap into a sorted ascending array by repeatedly extracting the root.

### Common interview problems
5. Find the kth largest element in an unsorted array.
6. Find the kth smallest element in an unsorted array.
7. Return the top K frequent elements.
8. Find the K closest points to the origin.
9. Merge K sorted arrays.
10. Find the kth largest element in a stream.
11. Find the median from a data stream using two heaps.
12. Reorganize a string so that no adjacent characters are equal.

### Senior-level extensions
13. Implement a stable priority queue.
14. Design a task scheduler that always selects the highest-priority available job.
15. Support priority updates and cancellation; compare lazy invalidation with an indexed heap.

---

## 13. Key Takeaways

- A binary heap is a complete tree stored efficiently in an array.
- Min heaps expose the minimum; max heaps expose the maximum.
- Peek is O(1); insert and extract are O(log n).
- Bottom-up heapify is O(n).
- A bounded heap is a strong pattern for top-K and kth-element problems.
- Priority queues need explicit tie-breaking if stable order matters.
- Choose a heap when repeated priority-based selection is central to the workload.
