# Advanced Data Structures: Binary Tree, DFS and BFS

This chapter builds on BST fundamentals and focuses on general binary trees. A binary tree does **not** have the BST ordering property unless explicitly stated.

All implementations use JavaScript on Node.js.

## 1. Binary tree fundamentals

A binary tree is a hierarchical structure in which each node has at most two children: `left` and `right`.

Important terms:
- **Root:** topmost node.
- **Leaf:** node with no children.
- **Depth:** number of edges from the root to a node.
- **Height:** number of edges on the longest downward path from a node to a leaf. In this chapter, an empty tree has height -1 and a leaf has height 0.
- **Subtree:** a node and all of its descendants.
- **Balanced tree:** informally, a tree whose height remains logarithmic; precise balance conditions depend on the tree type.

```js
class TreeNode {
  constructor(value) {
    this.value = value;
    this.left = null;
    this.right = null;
  }
}
```

## 2. DFS traversal patterns

Depth-First Search (DFS) explores a branch before moving to another branch.

### 2.1 Preorder: Node, Left, Right

Useful for serialization, copying a tree, and processing a parent before its descendants.

```js
function preorder(root, result = []) {
  if (!root) return result;
  result.push(root.value);
  preorder(root.left, result);
  preorder(root.right, result);
  return result;
}
```

### 2.2 Inorder: Left, Node, Right

Inorder is sorted only when the input is a valid BST. For a general binary tree it is simply a traversal order.

```js
function inorder(root, result = []) {
  if (!root) return result;
  inorder(root.left, result);
  result.push(root.value);
  inorder(root.right, result);
  return result;
}
```

### 2.3 Postorder: Left, Right, Node

Useful when a node's result depends on results from its children, such as height and subtree calculations.

```js
function postorder(root, result = []) {
  if (!root) return result;
  postorder(root.left, result);
  postorder(root.right, result);
  result.push(root.value);
  return result;
}
```

Each traversal visits every node once: O(n) time and O(h) recursive call-stack space, where h is tree height.

## 3. Iterative DFS

Recursion is concise, but a very deep tree can exceed the JavaScript call-stack limit. An explicit stack avoids using the language call stack for every tree level.

### Iterative preorder

Push the right child before the left child so the left child is processed first.

```js
function preorderIterative(root) {
  if (!root) return [];

  const result = [];
  const stack = [root];

  while (stack.length) {
    const node = stack.pop();
    result.push(node.value);

    if (node.right) stack.push(node.right);
    if (node.left) stack.push(node.left);
  }

  return result;
}
```

### Iterative inorder

```js
function inorderIterative(root) {
  const result = [];
  const stack = [];
  let current = root;

  while (current || stack.length) {
    while (current) {
      stack.push(current);
      current = current.left;
    }

    current = stack.pop();
    result.push(current.value);
    current = current.right;
  }

  return result;
}
```

### Iterative postorder using two stacks

```js
function postorderIterative(root) {
  if (!root) return [];

  const first = [root];
  const second = [];

  while (first.length) {
    const node = first.pop();
    second.push(node);

    if (node.left) first.push(node.left);
    if (node.right) first.push(node.right);
  }

  const result = [];
  while (second.length) {
    result.push(second.pop().value);
  }
  return result;
}
```

All three iterative traversals take O(n) time and O(h) to O(n) auxiliary space, depending on tree shape and traversal.

## 4. Breadth-First Search (BFS) / Level-order traversal

BFS visits nodes level by level using a queue.

```js
function levelOrder(root) {
  if (!root) return [];

  const result = [];
  const queue = [root];
  let head = 0;

  while (head < queue.length) {
    const node = queue[head++];
    result.push(node.value);

    if (node.left) queue.push(node.left);
    if (node.right) queue.push(node.right);
  }

  return result;
}
```

- Time: O(n)
- Space: O(w), where w is the maximum width of the tree; worst case O(n).

Use a head index instead of repeatedly calling `shift()` on a large JavaScript array.

### Level-by-level output

```js
function levelOrderByLevel(root) {
  if (!root) return [];

  const result = [];
  const queue = [root];
  let head = 0;

  while (head < queue.length) {
    const levelSize = queue.length - head;
    const level = [];

    for (let i = 0; i < levelSize; i++) {
      const node = queue[head++];
      level.push(node.value);

      if (node.left) queue.push(node.left);
      if (node.right) queue.push(node.right);
    }

    result.push(level);
  }

  return result;
}
```

## 5. Maximum depth / height of a binary tree

The height of a node is one plus the maximum height of its children. With the convention in this chapter, null has height -1.

```js
function maxDepth(root) {
  if (!root) return 0;
  return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
}
```

This function returns the number of nodes on the longest root-to-leaf path (often called maximum depth). It returns 0 for an empty tree and 1 for a leaf.

- Time: O(n)
- Space: O(h)

## 6. Diameter of a binary tree

The diameter is the number of edges on the longest path between any two nodes. The path may or may not pass through the root.

At each node, calculate left and right subtree heights. The longest path through that node has length `leftHeight + rightHeight + 2` under the edge-based height convention.

```js
function diameterOfBinaryTree(root) {
  let diameter = 0;

  function height(node) {
    if (!node) return -1;

    const left = height(node.left);
    const right = height(node.right);

    diameter = Math.max(diameter, left + right + 2);
    return 1 + Math.max(left, right);
  }

  height(root);
  return diameter;
}
```

- Time: O(n)
- Space: O(h)
- Key idea: calculate each subtree height once. Recomputing height independently at every node can lead to O(n²) time in a skewed tree.

## 7. Check if a binary tree is balanced

A height-balanced binary tree has left and right subtree heights differing by at most one at every node.

Return a sentinel when a subtree is unbalanced so each node is processed once.

```js
function isBalanced(root) {
  function height(node) {
    if (!node) return 0;

    const left = height(node.left);
    if (left === -1) return -1;

    const right = height(node.right);
    if (right === -1) return -1;

    if (Math.abs(left - right) > 1) return -1;
    return 1 + Math.max(left, right);
  }

  return height(root) !== -1;
}
```

- Time: O(n)
- Space: O(h)

## 8. Check if two trees are identical

Two trees are identical when their structure and corresponding values match.

```js
function isSameTree(a, b) {
  if (!a || !b) return a === b;

  return (
    a.value === b.value &&
    isSameTree(a.left, b.left) &&
    isSameTree(a.right, b.right)
  );
}
```

Time: O(n) for trees of comparable size; recursive space O(h).

## 9. Symmetric tree

A tree is symmetric when its left and right subtrees are mirror images.

```js
function isSymmetric(root) {
  function mirror(a, b) {
    if (!a || !b) return a === b;

    return (
      a.value === b.value &&
      mirror(a.left, b.right) &&
      mirror(a.right, b.left)
    );
  }

  return root === null || mirror(root.left, root.right);
}
```

Time: O(n), space O(h).

## 10. Root-to-leaf path sum

Determine whether any root-to-leaf path adds up to a target. Only a leaf completes a valid path.

```js
function hasPathSum(root, target) {
  if (!root) return false;

  const remaining = target - root.value;
  if (!root.left && !root.right) return remaining === 0;

  return (
    hasPathSum(root.left, remaining) ||
    hasPathSum(root.right, remaining)
  );
}
```

Time: O(n), space O(h).

## 11. Maximum path sum

The maximum path can begin and end at any nodes, but it cannot branch into three directions. At each node, consider a path that joins the best downward contribution from its left and right children.

```js
function maxPathSum(root) {
  if (!root) return 0;

  let best = -Infinity;

  function gain(node) {
    if (!node) return 0;

    const left = Math.max(0, gain(node.left));
    const right = Math.max(0, gain(node.right));

    best = Math.max(best, node.value + left + right);
    return node.value + Math.max(left, right);
  }

  gain(root);
  return best;
}
```

- Time: O(n)
- Space: O(h)
- The zero clamp discards a negative contribution when it would reduce the path sum.
- This implementation assumes the tree is non-empty; for an empty tree it returns 0 by convention.

## 12. Lowest Common Ancestor in a general binary tree

Unlike a BST, a general binary tree has no value-ordering rule. Search both subtrees.

```js
function lowestCommonAncestor(root, p, q) {
  if (!root || root === p || root === q) return root;

  const left = lowestCommonAncestor(root.left, p, q);
  const right = lowestCommonAncestor(root.right, p, q);

  if (left && right) return root;
  return left || right;
}
```

This assumes both target node references exist in the tree. If that is not guaranteed, track whether both were found before accepting the candidate.

- Time: O(n)
- Space: O(h)

## 13. Right side view

The right side view contains the last node visible at each level when viewed from the right. BFS can capture the final node at every level.

```js
function rightSideView(root) {
  if (!root) return [];

  const result = [];
  const queue = [root];
  let head = 0;

  while (head < queue.length) {
    const levelSize = queue.length - head;

    for (let i = 0; i < levelSize; i++) {
      const node = queue[head++];

      if (i === levelSize - 1) result.push(node.value);
      if (node.left) queue.push(node.left);
      if (node.right) queue.push(node.right);
    }
  }

  return result;
}
```

Time: O(n), space O(w).

## 14. Build a sample tree and run traversals

```js
const root = new TreeNode(1);
root.left = new TreeNode(2);
root.right = new TreeNode(3);
root.left.left = new TreeNode(4);
root.left.right = new TreeNode(5);

console.log(preorder(root));       // [1, 2, 4, 5, 3]
console.log(inorder(root));        // [4, 2, 5, 1, 3]
console.log(postorder(root));      // [4, 5, 2, 3, 1]
console.log(levelOrder(root));     // [1, 2, 3, 4, 5]
console.log(levelOrderByLevel(root)); // [[1], [2, 3], [4, 5]]
console.log(maxDepth(root));       // 3
console.log(diameterOfBinaryTree(root)); // 3 edges
console.log(isBalanced(root));     // true
console.log(rightSideView(root));  // [1, 3, 5]
```

## 15. DFS vs BFS: when to use which?

| Requirement | Common choice | Reason |
|---|---|---|
| Explore paths / subtree properties | DFS | Natural recursive structure |
| Compute height or diameter | Postorder DFS | Parent needs child results |
| Visit nodes by distance / level | BFS | Queue preserves level order |
| Shortest path in an unweighted graph | BFS | First discovery has minimum edge distance |
| Deep tree where recursion may overflow | Iterative DFS or BFS | Avoids deep recursive calls |
| Right/left side view by level | BFS or level-aware DFS | Capture one node per depth |

DFS space is typically O(h) for recursion or an explicit stack. BFS space is O(w), where w is maximum width. Either can be O(n) in the worst case.

## 16. Common interview mistakes

- Assuming every binary tree is a BST.
- Claiming inorder traversal is sorted for an arbitrary binary tree.
- Confusing height measured in edges with depth measured in nodes.
- Recomputing subtree height repeatedly and accidentally creating O(n²) algorithms.
- Forgetting that diameter may not pass through the root.
- Allowing a maximum path to branch into both children when returning a downward gain to the parent.
- Using a visited set for a proper tree without considering that tree nodes have a single parent; visited tracking is essential for graphs, not normally needed for trees.
- Using `shift()` in a large BFS queue.
- Forgetting to define whether LCA inputs are guaranteed to exist.
- Ignoring recursion-depth limits on adversarially deep trees.

## 17. Frequently asked interview questions

### Q1. What is the difference between a binary tree and a BST?
A binary tree limits each node to at most two children. A BST also enforces an ordering rule across each node's left and right subtrees.

### Q2. When is inorder traversal sorted?
Only when the tree satisfies the BST ordering property.

### Q3. DFS vs BFS: what is the difference?
DFS explores down a branch before backtracking. BFS visits nodes level by level. DFS uses a stack (often recursion); BFS uses a queue.

### Q4. Why is postorder useful for height and diameter?
A parent needs the computed heights of its children before it can calculate its own height and paths through itself.

### Q5. Why can a naive diameter implementation be O(n²)?
If it recomputes the height of each subtree at every node, the same nodes are visited repeatedly. A postorder calculation computes height and updates diameter together in O(n).

### Q6. Can the diameter path exclude the root?
Yes. The longest path may be entirely inside one subtree.

### Q7. What is the difference between maximum depth and height?
Terminology varies. Here, maximum depth is the number of nodes on the longest root-to-leaf path, while height is measured in edges from a node to its deepest leaf. State the convention in an interview.

### Q8. How do you find the LCA in a general binary tree?
Recursively search both subtrees. If one target is found in each side, the current node is the LCA; otherwise propagate the non-null result upward.

### Q9. How do you avoid recursion stack overflow?
Use iterative traversal with an explicit stack or queue. Consider input limits and worst-case tree shape.

### Q10. What is the complexity of BFS?
O(n) time for a tree with n nodes, because every node is enqueued and dequeued once. Auxiliary queue space is O(w), where w is maximum width.

## 18. Senior-level scenario questions

1. A nested JSON-like structure can be tens of thousands of levels deep. How would you traverse it safely in Node.js without exhausting the call stack?
2. A tree analytics endpoint calculates diameter and is timing out on large inputs. How would you identify repeated work and reduce the solution to O(n)?
3. A feature needs the shortest number of edges from a root to a target node. Would you use DFS or BFS, and why?
4. An API accepts arbitrary tree-shaped input. What validation and resource limits would you apply to prevent stack or memory exhaustion?
5. A maximum path sum implementation returns incorrect results when all values are negative. Which initialization and contribution rules need attention?
6. Your LCA helper returns a candidate even when one requested node is absent. How would you change the result contract?
7. A BFS implementation has increasing memory use in production. What would you inspect about queue growth, input size, and breadth of the tree?
8. You need to return the right-side view for a very wide tree. Compare BFS with DFS that tracks depth, including their memory behavior.
9. A tree is actually a graph with shared child references or cycles. What breaks in ordinary tree traversal, and how would you adapt it?
10. You need to compute several subtree metrics in one pass. How would you design a postorder helper that returns multiple values without traversing the same subtree repeatedly?

## 19. Coding practice

Implement in JavaScript. Test empty trees, single-node trees, skewed trees, complete trees, negative values, and missing targets.

1. Implement recursive preorder, inorder, and postorder traversals.
2. Implement iterative preorder, inorder, and postorder traversals.
3. Implement level-order traversal.
4. Return level-order values grouped by level.
5. Find maximum depth.
6. Find the diameter in edges.
7. Check whether a tree is height-balanced.
8. Check whether two trees are identical.
9. Check whether a tree is symmetric.
10. Find whether a root-to-leaf path sums to a target.
11. Find the maximum path sum.
12. Find the LCA in a general binary tree.
13. Return the right-side view.
14. Return the left-side view.
15. Find the level with the maximum sum.
16. Zigzag level-order traversal.
17. Serialize and deserialize a binary tree.
18. Count nodes in a complete binary tree.

## 20. Key takeaways

- Choose DFS for subtree/path computations and BFS for level-based work or shortest paths in unweighted graphs.
- Postorder is especially useful when a parent depends on results from its children.
- Diameter and maximum path sum require global answers plus values returned upward from recursion.
- Be explicit about edge-vs-node height conventions and assumptions about target existence.
- Iterative traversal is important for deep or untrusted inputs.
- Distinguish tree problems from graph problems; shared references and cycles require visited tracking.
