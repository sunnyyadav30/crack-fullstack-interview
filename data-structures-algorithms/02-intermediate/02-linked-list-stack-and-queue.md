# Intermediate Data Structures: Linked List, Stack and Queue

This chapter covers three foundational data structures frequently used in coding interviews and backend engineering. All examples use JavaScript on Node.js.

## 1. Linked List

### 1.1 What is a linked list?

A linked list stores values in nodes. Each node holds a value and a reference to the next node. Unlike an array, nodes do not need to occupy contiguous memory.

- **Singly linked list:** each node points to the next node.
- **Doubly linked list:** each node points to both the next and previous nodes.
- **Circular linked list:** the tail points back to an earlier node, commonly the head.

### 1.2 Singly linked list implementation

```js
class ListNode {
  constructor(value) {
    this.value = value;
    this.next = null;
  }
}

class LinkedList {
  constructor() {
    this.head = null;
    this.tail = null;
    this.size = 0;
  }

  prepend(value) {
    const node = new ListNode(value);
    node.next = this.head;
    this.head = node;
    if (!this.tail) this.tail = node;
    this.size++;
  }

  append(value) {
    const node = new ListNode(value);
    if (!this.head) {
      this.head = this.tail = node;
    } else {
      this.tail.next = node;
      this.tail = node;
    }
    this.size++;
  }

  find(value) {
    let current = this.head;
    while (current) {
      if (current.value === value) return current;
      current = current.next;
    }
    return null;
  }

  delete(value) {
    if (!this.head) return false;

    if (this.head.value === value) {
      this.head = this.head.next;
      this.size--;
      if (!this.head) this.tail = null;
      return true;
    }

    let current = this.head;
    while (current.next && current.next.value !== value) {
      current = current.next;
    }

    if (!current.next) return false;
    if (current.next === this.tail) this.tail = current;
    current.next = current.next.next;
    this.size--;
    return true;
  }

  toArray() {
    const result = [];
    let current = this.head;
    while (current) {
      result.push(current.value);
      current = current.next;
    }
    return result;
  }
}

const list = new LinkedList();
list.append(10);
list.append(20);
list.prepend(5);
list.delete(10);
console.log(list.toArray()); // [5, 20]
```

**Complexity**

| Operation | Complexity |
|---|---:|
| Access by index | O(n) |
| Search | O(n) |
| Prepend | O(1) |
| Append with tail pointer | O(1) |
| Delete head | O(1) |
| Delete by value | O(n) |
| Insert after a known node | O(1) |

A linked list is not automatically faster than an array. It is useful when operations at known node positions are frequent and stable references to nodes are available. Arrays generally offer better cache locality and simpler indexing.

### 1.3 Reverse a linked list

This is one of the most common linked-list interview problems. Maintain three pointers so that each link is reversed exactly once.

```js
function reverseList(head) {
  let previous = null;
  let current = head;

  while (current) {
    const next = current.next;
    current.next = previous;
    previous = current;
    current = next;
  }

  return previous;
}
```

- Time: O(n)
- Extra space: O(1)
- Invariant: `previous` is the head of the already-reversed portion; `current` begins the unprocessed portion.

### 1.4 Find the middle node

Use slow and fast pointers. The fast pointer moves two nodes for every one node moved by slow.

```js
function middleNode(head) {
  let slow = head;
  let fast = head;

  while (fast && fast.next) {
    slow = slow.next;
    fast = fast.next.next;
  }

  return slow;
}
```

For an even-length list this returns the second of the two middle nodes.

- Time: O(n)
- Extra space: O(1)

### 1.5 Detect a cycle (Floyd's algorithm)

If a cycle exists, the fast pointer eventually catches the slow pointer. If the fast pointer reaches null, there is no cycle.

```js
function hasCycle(head) {
  let slow = head;
  let fast = head;

  while (fast && fast.next) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow === fast) return true;
  }

  return false;
}
```

- Time: O(n)
- Extra space: O(1)

To find the cycle's entry, reset one pointer to the head after the collision, then move both pointers one step at a time. Their next meeting point is the cycle entry.

### 1.6 Merge two sorted linked lists

```js
function mergeTwoLists(a, b) {
  const dummy = new ListNode(0);
  let tail = dummy;

  while (a && b) {
    if (a.value <= b.value) {
      tail.next = a;
      a = a.next;
    } else {
      tail.next = b;
      b = b.next;
    }
    tail = tail.next;
  }

  tail.next = a || b;
  return dummy.next;
}
```

- Time: O(n + m)
- Extra space: O(1) when reusing the existing nodes.

### 1.7 Doubly linked list

A doubly linked node stores both `next` and `prev` references.

```js
class DoublyNode {
  constructor(value) {
    this.value = value;
    this.prev = null;
    this.next = null;
  }
}
```

A doubly linked list supports traversal in both directions and can remove a known node in O(1), provided the node reference is already available. It uses additional memory for the previous pointer and requires more careful pointer updates.

**Practical use case:** an LRU cache combines a hash map (key to node) with a doubly linked list (recency order). The map provides O(1) lookup; the list supports O(1) removal and movement of a known node to the front.

## 2. Stack

### 2.1 What is a stack?

A stack follows **LIFO** (Last In, First Out).

Core operations:
- `push(value)`: add to the top.
- `pop()`: remove and return the top.
- `peek()`: inspect the top without removing it.
- `isEmpty()`: check whether the stack has elements.

These operations are O(1) amortized when implemented with a JavaScript array.

```js
class Stack {
  constructor() {
    this.items = [];
  }

  push(value) {
    this.items.push(value);
  }

  pop() {
    return this.items.pop();
  }

  peek() {
    return this.items[this.items.length - 1];
  }

  isEmpty() {
    return this.items.length === 0;
  }

  get size() {
    return this.items.length;
  }
}
```

For normal application code, an array is usually sufficient. Avoid using `shift()` for stack operations; it removes from the front and can require reindexing.

### 2.2 Valid parentheses

Use a stack to remember opening brackets. Every closing bracket must match the most recent unmatched opening bracket.

```js
function isValidParentheses(input) {
  const matchingOpen = {
    ')': '(',
    ']': '[',
    '}': '{',
  };
  const stack = [];

  for (const char of input) {
    if (char === '(' || char === '[' || char === '{') {
      stack.push(char);
    } else if (char in matchingOpen) {
      if (stack.pop() !== matchingOpen[char]) return false;
    } else {
      return false;
    }
  }

  return stack.length === 0;
}
```

- Time: O(n)
- Space: O(n)

### 2.3 Monotonic stack

A monotonic stack keeps its elements in increasing or decreasing order. It helps solve next-greater/next-smaller element problems in linear time.

**Next greater element to the right:**

```js
function nextGreaterElements(nums) {
  const result = Array(nums.length).fill(-1);
  const stack = []; // indices; values are decreasing

  for (let i = 0; i < nums.length; i++) {
    while (
      stack.length &&
      nums[i] > nums[stack[stack.length - 1]]
    ) {
      const index = stack.pop();
      result[index] = nums[i];
    }
    stack.push(i);
  }

  return result;
}

console.log(nextGreaterElements([2, 1, 2, 4, 3]));
// [4, 2, 4, -1, -1]
```

Each index is pushed and popped at most once, so time is O(n), not O(n²).

**Common applications**
- Next greater/smaller element
- Daily temperatures
- Stock span
- Largest rectangle in histogram
- Maintaining candidates while scanning a sequence

### 2.4 Call stack and iterative traversal

JavaScript uses a call stack to manage function calls. Deep recursion can cause a `RangeError: Maximum call stack size exceeded`. For potentially deep or untrusted input, an explicit stack can avoid call-stack exhaustion.

## 3. Queue

### 3.1 What is a queue?

A queue follows **FIFO** (First In, First Out).

Core operations:
- `enqueue(value)`: add to the rear.
- `dequeue()`: remove from the front.
- `peek()`: inspect the front.

Do not repeatedly call `Array.prototype.shift()` for a large queue. Use a head index or a circular buffer instead.

### 3.2 Queue using a head index

```js
class Queue {
  constructor() {
    this.items = [];
    this.head = 0;
  }

  enqueue(value) {
    this.items.push(value);
  }

  dequeue() {
    if (this.isEmpty()) return undefined;

    const value = this.items[this.head];
    this.items[this.head] = undefined;
    this.head++;

    // Compact occasionally to avoid retaining an ever-growing prefix.
    if (this.head > 1000 && this.head * 2 >= this.items.length) {
      this.items = this.items.slice(this.head);
      this.head = 0;
    }

    return value;
  }

  peek() {
    return this.items[this.head];
  }

  isEmpty() {
    return this.head >= this.items.length;
  }

  get size() {
    return this.items.length - this.head;
  }
}
```

Enqueue is O(1) amortized. Dequeue is O(1) amortized; occasional compaction costs O(n), spread across operations.

### 3.3 Circular queue

A circular queue uses a fixed-size array and wraps indices using modulo arithmetic. It avoids shifting elements and is useful when capacity is bounded.

```js
class CircularQueue {
  constructor(capacity) {
    if (!Number.isInteger(capacity) || capacity <= 0) {
      throw new Error('Capacity must be a positive integer');
    }
    this.buffer = new Array(capacity);
    this.capacity = capacity;
    this.head = 0;
    this.size = 0;
  }

  enqueue(value) {
    if (this.size === this.capacity) return false;
    const tail = (this.head + this.size) % this.capacity;
    this.buffer[tail] = value;
    this.size++;
    return true;
  }

  dequeue() {
    if (this.size === 0) return undefined;
    const value = this.buffer[this.head];
    this.buffer[this.head] = undefined;
    this.head = (this.head + 1) % this.capacity;
    this.size--;
    return value;
  }

  peek() {
    return this.size === 0 ? undefined : this.buffer[this.head];
  }
}
```

Enqueue and dequeue are O(1). Capacity is fixed; callers must decide how to handle a full queue.

### 3.4 Deque

A deque (double-ended queue) supports insertion and removal at both ends. It is useful for sliding-window maximum and other problems where candidates must be added/removed from either side.

### 3.5 Breadth-first search (BFS)

BFS uses a queue to visit nodes level by level. This example traverses a graph represented by an adjacency list.

```js
function bfs(graph, start) {
  const visited = new Set([start]);
  const queue = [start];
  let head = 0;
  const order = [];

  while (head < queue.length) {
    const node = queue[head++];
    order.push(node);

    for (const neighbor of graph.get(node) ?? []) {
      if (!visited.has(neighbor)) {
        visited.add(neighbor);
        queue.push(neighbor);
      }
    }
  }

  return order;
}

const graph = new Map([
  ['A', ['B', 'C']],
  ['B', ['D']],
  ['C', ['E']],
  ['D', []],
  ['E', []],
]);

console.log(bfs(graph, 'A')); // ['A', 'B', 'C', 'D', 'E']
```

Mark nodes visited when enqueuing them, not when dequeuing them. This prevents the same node from being added to the queue multiple times.

- Time: O(V + E)
- Space: O(V)

## 4. Choosing the right data structure

| Requirement | Suitable structure | Why |
|---|---|---|
| Fast indexed access | Array | O(1) access by index |
| Fast key lookup | Map | Average sublinear lookup; typically O(1) |
| Frequent insertion/removal at head with node references | Linked list | O(1) pointer updates |
| Undo / backtracking | Stack | LIFO behavior |
| Process work in arrival order | Queue | FIFO behavior |
| Level-order graph/tree traversal | Queue | BFS |
| Next greater element | Monotonic stack | Each item processed a bounded number of times |
| LRU ordering | Map + doubly linked list | O(1) lookup and recency updates |

In JavaScript, benchmark realistic workloads before choosing a linked list over an array. Pointer-heavy structures can have higher memory and allocation overhead.

## 5. Common interview mistakes

- Claiming deletion by value in a singly linked list is O(1). Finding the node or its predecessor is O(n).
- Forgetting to update the tail when deleting the last node.
- Losing the rest of a list by overwriting `next` before saving it during reversal.
- Using values instead of node identity to detect a cycle.
- Returning the wrong middle node for even-length lists without clarifying the expected convention.
- Using `shift()` for a large queue and ignoring its cost.
- Marking BFS nodes visited only after dequeueing.
- Assuming every stack/queue problem requires a custom class; choose the simplest correct implementation.

## 6. Frequently asked interview questions

### Q1. Array vs linked list: when would you choose each?
Choose arrays for indexed access, iteration, and cache-friendly storage. Choose linked lists when you already have node references and need frequent O(1) insertion/removal around those nodes. A linked list does not provide O(1) search or indexed access.

### Q2. Why maintain a tail pointer?
It makes append O(1). Without a tail pointer, appending to a singly linked list requires traversing from the head, O(n).

### Q3. How does Floyd's cycle detection work?
Two pointers move at different speeds. If a cycle exists, the faster pointer eventually meets the slower pointer. It uses O(1) extra space.

### Q4. Why is reversing a linked list O(1) space?
The algorithm changes existing `next` references using a fixed number of pointers; it does not allocate another collection proportional to input size.

### Q5. What is a monotonic stack?
A stack whose values or keys remain in a consistent increasing or decreasing order. It efficiently tracks unresolved candidates in sequence problems.

### Q6. Why avoid Array.shift() in a large queue?
Removing the first element can require moving/reindexing the remaining elements. A head index or circular buffer avoids that repeated work.

### Q7. What is the difference between a queue and a deque?
A queue normally inserts at the rear and removes from the front. A deque supports insertion and removal at both ends.

### Q8. How can a queue be implemented using two stacks?
Use an input stack for enqueue and an output stack for dequeue. When the output stack is empty, move all input elements to output. Each element moves at most once in each direction, giving amortized O(1) operations.

### Q9. How would you implement an LRU cache?
Use a Map from key to doubly linked-list node. Keep most-recently-used nodes at the head and least-recently-used at the tail. On access, move the node to the head; on capacity overflow, remove the tail. Operations are O(1) when pointer updates are correct.

### Q10. When is recursion risky for linked structures?
Very deep lists or trees can exceed the JavaScript call-stack limit. Use iterative traversal when depth can be large or input is uncontrolled.

## 7. Senior-level scenario questions

1. You need to implement an LRU cache for an API response layer. How would you combine a Map and doubly linked list? How would you handle capacity changes and cache misses?
2. A queue in a Node.js worker grows faster than it is consumed. What operational risks arise, and how would you introduce backpressure or a bounded queue?
3. A graph traversal visits the same node repeatedly and memory usage spikes. Where should the visited check occur, and why?
4. A linked-list operation is theoretically O(1) but performs poorly in production. What allocation, locality, and garbage-collection factors would you investigate?
5. A recursive traversal fails on a very deep input. How would you convert it to an iterative algorithm while preserving traversal order?
6. You need to process events in FIFO order but prioritize urgent events. Is a normal queue still appropriate? What alternative would you consider?
7. A circular buffer is full when a producer attempts to enqueue. What should the system do: reject, block, drop, or overwrite? Explain the product and reliability trade-offs.
8. Your queue uses a head index and memory grows despite dequeuing. What references or compaction strategy would you inspect?

## 8. Coding practice

Implement each problem in JavaScript without relying on a library data-structure implementation.

### Linked list
1. Reverse a singly linked list.
2. Find the middle node.
3. Detect a cycle and return its entry node.
4. Merge two sorted linked lists.
5. Remove the nth node from the end.
6. Check whether a linked list is a palindrome.
7. Find the intersection node of two linked lists.

### Stack
8. Valid parentheses.
9. Implement a queue using two stacks.
10. Next greater element.
11. Daily temperatures.
12. Largest rectangle in a histogram.

### Queue / deque
13. Implement a queue using a linked list.
14. Implement a circular queue.
15. Sliding window maximum using a deque.
16. Binary tree level-order traversal (preview for the next data-structure chapter).

## 9. Key takeaways

- Linked lists trade indexed access and locality for flexible pointer-based updates.
- Stack is LIFO; queue is FIFO; deque supports both ends.
- Slow/fast pointers are a core linked-list technique.
- Monotonic stacks often reduce nested-loop problems from O(n²) to O(n).
- Use a head index or circular buffer for efficient JavaScript queues instead of repeated `shift()`.
- In senior interviews, explain invariants, edge cases, complexity, and why the chosen structure fits the workload.
