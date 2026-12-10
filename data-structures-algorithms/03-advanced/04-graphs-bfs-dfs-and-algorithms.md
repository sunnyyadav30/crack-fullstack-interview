# Advanced Chapter 04: Graphs — BFS, DFS and Core Algorithms

## 1. Learning Objectives

By the end of this chapter, you should be able to:

- Model directed, undirected, weighted, and unweighted graphs.
- Choose an adjacency list or adjacency matrix.
- Implement BFS and DFS in JavaScript.
- Detect cycles in directed and undirected graphs.
- Perform topological sorting and identify dependency cycles.
- Find shortest paths in unweighted graphs and non-negative weighted graphs.
- Recognize common graph patterns in product-company interviews.

All examples use JavaScript on Node.js. No external package is required.

---

## 2. Graph Fundamentals

A graph consists of:
- **Vertices (nodes):** entities such as users, services, pages, or locations.
- **Edges:** relationships or connections between vertices.

Common graph types:

| Type | Meaning | Example |
|---|---|---|
| Undirected | Edges have no direction | Friend connections |
| Directed | Edges have a direction | Follow relationships |
| Unweighted | Every edge has equal cost | Minimum number of hops |
| Weighted | Edges carry a cost | Network latency or travel cost |
| Cyclic | At least one cycle exists | Dependency loop |
| Acyclic | No cycle exists | Dependency DAG |

A **DAG** is a directed acyclic graph. It is commonly used to represent build steps, task dependencies, and workflows.

---

## 3. Graph Representation

### Adjacency list

Store each vertex and its neighbors. This is the most common interview representation.

```js
const graph = new Map([
  ["A", ["B", "C"]],
  ["B", ["A", "D"]],
  ["C", ["A", "D"]],
  ["D", ["B", "C"]]
]);
```

For a directed graph, add only the outgoing edge. For an undirected graph, add both directions.

```js
function createGraph(edges, directed = false) {
  const graph = new Map();

  function addVertex(vertex) {
    if (!graph.has(vertex)) graph.set(vertex, []);
  }

  for (const [from, to] of edges) {
    addVertex(from);
    addVertex(to);
    graph.get(from).push(to);

    if (!directed) {
      graph.get(to).push(from);
    }
  }

  return graph;
}

const undirected = createGraph([
  ["A", "B"],
  ["A", "C"],
  ["B", "D"]
]);
```

### Adjacency matrix

A matrix uses a two-dimensional array where `matrix[i][j]` indicates whether an edge exists (or stores its weight).

- Space: O(V²)
- Check whether an edge exists: O(1)
- Iterate neighbors: O(V)

Use it when the graph is dense or constant-time edge checks matter. For sparse graphs, an adjacency list is usually more memory-efficient: O(V + E).

---

## 4. Breadth-First Search (BFS)

BFS explores the graph level by level using a queue. It finds the shortest path in an **unweighted** graph, measured by number of edges.

```js
function bfs(graph, start) {
  const visited = new Set([start]);
  const queue = [start];
  const order = [];
  let head = 0;

  while (head < queue.length) {
    const node = queue[head++];
    order.push(node);

    for (const neighbor of graph.get(node) ?? []) {
      if (visited.has(neighbor)) continue;

      visited.add(neighbor);
      queue.push(neighbor);
    }
  }

  return order;
}

const graph = createGraph([
  ["A", "B"], ["A", "C"], ["B", "D"], ["C", "E"]
]);

console.log(bfs(graph, "A")); // [ "A", "B", "C", "D", "E" ]
```

Mark nodes visited when enqueuing them, not when dequeuing. This prevents the same vertex being added to the queue many times.

### Shortest path in an unweighted graph

Track the parent of each discovered node. Reconstruct the path after BFS reaches the target.

```js
function shortestUnweightedPath(graph, start, target) {
  const queue = [start];
  let head = 0;
  const parent = new Map([[start, null]]);

  while (head < queue.length) {
    const node = queue[head++];

    if (node === target) break;

    for (const neighbor of graph.get(node) ?? []) {
      if (parent.has(neighbor)) continue;

      parent.set(neighbor, node);
      queue.push(neighbor);
    }
  }

  if (!parent.has(target)) return null;

  const path = [];
  for (let node = target; node !== null; node = parent.get(node)) {
    path.push(node);
  }

  return path.reverse();
}
```

Time: O(V + E). Space: O(V).

---

## 5. Depth-First Search (DFS)

DFS explores as far as possible along one path before backtracking. It is useful for connectivity, cycle detection, components, and path exploration.

### Recursive DFS

```js
function dfsRecursive(graph, start) {
  const visited = new Set();
  const order = [];

  function visit(node) {
    if (visited.has(node)) return;

    visited.add(node);
    order.push(node);

    for (const neighbor of graph.get(node) ?? []) {
      visit(neighbor);
    }
  }

  visit(start);
  return order;
}
```

### Iterative DFS

An iterative version avoids JavaScript call-stack overflow on deep graphs.

```js
function dfsIterative(graph, start) {
  const visited = new Set();
  const stack = [start];
  const order = [];

  while (stack.length > 0) {
    const node = stack.pop();
    if (visited.has(node)) continue;

    visited.add(node);
    order.push(node);

    const neighbors = graph.get(node) ?? [];
    for (let i = neighbors.length - 1; i >= 0; i--) {
      if (!visited.has(neighbors[i])) {
        stack.push(neighbors[i]);
      }
    }
  }

  return order;
}
```

Both traversals take O(V + E) time and O(V) auxiliary space for a graph represented by adjacency lists.

### BFS vs DFS

| BFS | DFS |
|---|---|
| Queue | Stack or recursion |
| Explores by distance/level | Explores one path deeply |
| Shortest path in unweighted graph | Useful for cycle detection and components |
| Can use more memory on wide graphs | Recursive version can overflow on deep graphs |

---

## 6. Connected Components in an Undirected Graph

A connected component is a maximal set of vertices where every vertex is reachable from every other vertex.

Run DFS or BFS from each unvisited vertex. Each new traversal discovers one component.

```js
function connectedComponents(graph) {
  const visited = new Set();
  const components = [];

  for (const start of graph.keys()) {
    if (visited.has(start)) continue;

    const component = [];
    const stack = [start];
    visited.add(start);

    while (stack.length) {
      const node = stack.pop();
      component.push(node);

      for (const neighbor of graph.get(node) ?? []) {
        if (visited.has(neighbor)) continue;
        visited.add(neighbor);
        stack.push(neighbor);
      }
    }

    components.push(component);
  }

  return components;
}
```

Time: O(V + E).

For a directed graph, reachability is not symmetric. Do not use this undirected connected-component logic to answer directed connectivity questions; strongly connected components are a separate concept.

---

## 7. Cycle Detection

### Undirected graph: DFS with parent

In an undirected graph, seeing a visited neighbor indicates a cycle unless that neighbor is the current node's parent.

```js
function hasUndirectedCycle(graph) {
  const visited = new Set();

  function dfs(node, parent) {
    visited.add(node);

    for (const neighbor of graph.get(node) ?? []) {
      if (!visited.has(neighbor)) {
        if (dfs(neighbor, node)) return true;
      } else if (neighbor !== parent) {
        return true;
      }
    }

    return false;
  }

  for (const node of graph.keys()) {
    if (!visited.has(node) && dfs(node, null)) return true;
  }

  return false;
}
```

This assumes a simple undirected graph without parallel edges. If parallel edges are allowed, track edge IDs rather than only the parent vertex.

### Directed graph: recursion states

Use three states:
- 0: unvisited
- 1: currently in the DFS path (visiting)
- 2: fully processed

An edge to a visiting node is a back edge and proves a directed cycle.

```js
function hasDirectedCycle(graph) {
  const state = new Map();

  function dfs(node) {
    state.set(node, 1);

    for (const neighbor of graph.get(node) ?? []) {
      const neighborState = state.get(neighbor) ?? 0;

      if (neighborState === 1) return true;
      if (neighborState === 0 && dfs(neighbor)) return true;
    }

    state.set(node, 2);
    return false;
  }

  for (const node of graph.keys()) {
    if ((state.get(node) ?? 0) === 0 && dfs(node)) return true;
  }

  return false;
}
```

Time: O(V + E).

---

## 8. Topological Sorting

A topological ordering is a linear ordering of vertices in a DAG such that every directed edge `u -> v` places `u` before `v`.

It is useful for:
- Build and deployment pipelines.
- Task scheduling with prerequisites.
- Module or package dependencies.
- Workflow orchestration.

### Kahn's algorithm (BFS using indegrees)

Indegree is the number of incoming edges. Start with all nodes whose indegree is zero. Remove them from the dependency graph conceptually, reducing the indegree of their outgoing neighbors.

```js
function topologicalSort(graph) {
  const indegree = new Map();

  for (const node of graph.keys()) {
    indegree.set(node, 0);
  }

  for (const neighbors of graph.values()) {
    for (const neighbor of neighbors) {
      indegree.set(neighbor, (indegree.get(neighbor) ?? 0) + 1);
    }
  }

  const queue = [];
  for (const [node, degree] of indegree) {
    if (degree === 0) queue.push(node);
  }

  let head = 0;
  const order = [];

  while (head < queue.length) {
    const node = queue[head++];
    order.push(node);

    for (const neighbor of graph.get(node) ?? []) {
      indegree.set(neighbor, indegree.get(neighbor) - 1);
      if (indegree.get(neighbor) === 0) queue.push(neighbor);
    }
  }

  // If not every vertex was processed, the graph contains a cycle.
  return order.length === graph.size ? order : null;
}

const dependencies = new Map([
  ["compile", ["test"]],
  ["lint", ["test"]],
  ["test", ["deploy"]],
  ["deploy", []]
]);

console.log(topologicalSort(dependencies));
// One valid order: [ "compile", "lint", "test", "deploy" ]
```

There can be multiple valid topological orders. If the result is null, at least one cycle prevents all vertices from being processed.

Time: O(V + E).

---

## 9. Shortest Paths

### Unweighted graph: BFS

Use BFS when every edge has equal cost. The first time a vertex is discovered, its path has the minimum number of edges.

### Weighted graph with non-negative weights: Dijkstra

Dijkstra's algorithm repeatedly selects the unprocessed vertex with the smallest known distance. A min priority queue makes this efficient.

The following implementation uses the comparator-based `Heap` from the previous chapter. Include that heap implementation in the same module or file before running this example.

```js
function dijkstra(graph, start) {
  const distances = new Map();
  for (const node of graph.keys()) distances.set(node, Infinity);
  distances.set(start, 0);

  const minHeap = new Heap((a, b) => a.distance - b.distance);
  minHeap.push({ node: start, distance: 0 });

  while (minHeap.size > 0) {
    const { node, distance } = minHeap.pop();

    // Ignore stale entries created by a better route found later.
    if (distance !== distances.get(node)) continue;

    for (const edge of graph.get(node) ?? []) {
      const candidate = distance + edge.weight;

      if (candidate < (distances.get(edge.to) ?? Infinity)) {
        distances.set(edge.to, candidate);
        minHeap.push({ node: edge.to, distance: candidate });
      }
    }
  }

  return distances;
}

const weightedGraph = new Map([
  ["A", [{ to: "B", weight: 4 }, { to: "C", weight: 1 }]],
  ["B", [{ to: "D", weight: 1 }]],
  ["C", [{ to: "B", weight: 2 }, { to: "D", weight: 5 }]],
  ["D", []]
]);

console.log(dijkstra(weightedGraph, "A"));
// A: 0, B: 3, C: 1, D: 4
```

Dijkstra requires **non-negative edge weights**. It does not correctly handle negative-weight edges. With an adjacency list and binary heap, the typical complexity is O((V + E) log V), with implementation-dependent details around duplicate queue entries.

### Negative weights

If negative edges are allowed, consider Bellman-Ford. It takes O(VE) time and can detect reachable negative-weight cycles. Do not use Dijkstra when negative weights are present.

---

## 10. Common Graph Patterns

| Problem clue | Likely technique |
|---|---|
| Minimum number of edges / moves | BFS |
| Explore all reachable nodes | DFS or BFS |
| Number of disconnected groups | Connected components |
| Prerequisites / dependency order | Topological sort |
| Detect a loop in dependencies | Directed cycle detection |
| Shortest weighted path, non-negative costs | Dijkstra |
| Negative edge weights | Bellman-Ford |
| Explore all possible paths under constraints | Backtracking / DFS |

Before coding, clarify whether the graph is directed, whether it can be disconnected, whether weights exist, and whether negative weights or parallel edges are possible.

---

## 11. Common Interview Questions

**1. What is the difference between an adjacency list and matrix?**  
A list uses O(V + E) space and is efficient for sparse graphs. A matrix uses O(V²) space and supports O(1) edge checks.

**2. When do you use BFS instead of DFS?**  
Use BFS for shortest paths in unweighted graphs and level-based exploration. DFS is useful for path exploration, components, and cycle detection.

**3. Why mark nodes visited when enqueuing in BFS?**  
It prevents duplicate queue entries and repeated processing.

**4. Does BFS find shortest paths in weighted graphs?**  
Only when all edges have equal cost. For non-negative weighted edges, use Dijkstra.

**5. How do you detect a cycle in a directed graph?**  
Use DFS states and detect an edge to a node currently in the recursion path, or use Kahn's algorithm and check whether all vertices were processed.

**6. What is topological sorting?**  
A valid linear ordering of a DAG where every source of a directed edge appears before its destination.

**7. Can a graph have multiple topological orders?**  
Yes. If multiple zero-indegree vertices are available, different valid choices can produce different orders.

**8. Why does Dijkstra fail with negative edges?**  
A vertex treated as finalized may later receive a shorter path through a negative edge, invalidating the greedy choice.

**9. How do you count connected components?**  
Start a BFS or DFS from each unvisited vertex and count how many traversals begin.

**10. How do you avoid recursion stack overflow in Node.js?**  
Use iterative DFS with an explicit stack for potentially deep graphs.

---

## 12. Senior-Level Scenario Questions

1. A deployment pipeline has services that depend on other services. How would you detect dependency cycles and produce a valid deployment order?
2. A social graph contains millions of users but relatively few connections per user. Which graph representation would you choose and why?
3. An API needs the minimum number of relationship hops between two users. Which algorithm would you use, and how would you handle disconnected users?
4. A route-planning service has non-negative travel costs. How would you find the cheapest route, and what changes if some edges can have negative weights?
5. A Node.js service processes a graph with a very deep path. What risks does recursive DFS introduce, and how would you redesign it?
6. A workflow has multiple tasks that can run concurrently. How would you use indegrees and topological layers to identify parallel work?
7. A dependency graph changes while jobs are executing. How would you handle updates, cycle validation, and consistency?
8. Your graph traversal is slow in production. What would you inspect: graph density, repeated visits, representation overhead, queue growth, or algorithm choice?

---

## 13. Common Mistakes

- Forgetting to add both directions for an undirected edge.
- Assuming every vertex is reachable from the start node.
- Marking BFS nodes visited too late.
- Using BFS for weighted shortest paths with different edge costs.
- Detecting directed cycles using only a visited set instead of recursion states.
- Assuming topological order is unique.
- Using Dijkstra when negative weights are present.
- Using recursive DFS on extremely deep graphs without considering the Node.js call stack.
- Forgetting isolated vertices if the input format supplies a separate vertex list.
- Confusing connected components in undirected graphs with strongly connected components in directed graphs.

---

## 14. Coding Practice

Implement these without looking at solutions first.

### Core graph traversal
1. Build an adjacency list from an edge list.
2. Implement BFS and iterative DFS.
3. Determine whether a path exists between two vertices.
4. Count connected components in an undirected graph.
5. Find the shortest path in an unweighted graph and return the path itself.

### Common interview problems
6. Detect a cycle in an undirected graph.
7. Detect a cycle in a directed graph.
8. Return a valid course schedule using topological sorting.
9. Determine whether all courses can be completed.
10. Find the number of islands in a 2D grid.
11. Clone an undirected graph.
12. Find the shortest weighted path using Dijkstra.

### Senior-level extensions
13. Return all nodes reachable within K edges.
14. Find the minimum number of transformations between two words (Word Ladder).
15. Find the cheapest route with at most K stops.
16. Identify critical connections / bridges in an undirected network.
17. Compare BFS, Dijkstra, and Bellman-Ford on the same route-planning problem.

---

## 15. Key Takeaways

- Graphs model relationships and dependencies.
- Adjacency lists are the default for most sparse graph problems.
- BFS finds shortest paths in unweighted graphs.
- DFS is useful for reachability, components, and cycle detection.
- Topological sorting orders dependencies in a DAG.
- Dijkstra handles non-negative weighted shortest paths.
- Always clarify graph direction, connectivity, weights, and edge cases before selecting an algorithm.
