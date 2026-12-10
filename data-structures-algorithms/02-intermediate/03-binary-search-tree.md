# Intermediate Data Structures: Binary Search Tree (BST)

This chapter covers Binary Search Trees (BSTs), their operations, traversal patterns, and common interview problems. All implementations use JavaScript on Node.js.

## 1. What is a Binary Search Tree?

A Binary Search Tree is a binary tree with an ordering rule:

- Every value in the left subtree is smaller than the node's value.
- Every value in the right subtree is greater than the node's value.
- Both subtrees must themselves satisfy the BST rule.

This chapter uses **unique keys** and the strict ordering rule above. If duplicates are required, define a consistent policy (for example, store a count per node or always place duplicates on one chosen side).

### Node implementation

```js
class TreeNode {
  constructor(value) {
    this.value = value;
    this.left = null;
    this.right = null;
  }
}
```

## 2. Search

At each node, compare the target with the current value and choose only one subtree.

```js
function search(root, target) {
  let current = root;

  while (current) {
    if (target === current.value) return current;
    current = target < current.value
      ? current.left
      : current.right;
  }

  return null;
}
```

- Average time: O(log n) for a reasonably balanced BST.
- Worst-case time: O(n) for a skewed BST.
- Extra space: O(1) iterative implementation.

## 3. Insert

Follow the ordering rule until an empty child position is found.

```js
function insert(root, value) {
  if (!root) return new TreeNode(value);

  let current = root;

  while (true) {
    if (value === current.value) return root; // Ignore duplicates.

    if (value < current.value) {
      if (!current.left) {
        current.left = new TreeNode(value);
        break;
      }
      current = current.left;
    } else {
      if (!current.right) {
        current.right = new TreeNode(value);
        break;
      }
      current = current.right;
    }
  }

  return root;
}
```

The iterative version avoids recursion-depth problems for a highly skewed tree.

## 4. Delete a node

Deletion has three cases:

1. **Leaf node:** remove it directly.
2. **One child:** replace the node with its only child.
3. **Two children:** replace its value with its inorder successor (the minimum value in its right subtree), then delete that successor.

```js
function findMinNode(node) {
  while (node && node.left) {
    node = node.left;
  }
  return node;
}

function deleteNode(root, key) {
  if (!root) return null;

  if (key < root.value) {
    root.left = deleteNode(root.left, key);
  } else if (key > root.value) {
    root.right = deleteNode(root.right, key);
  } else {
    // Case 1 and 2: zero or one child.
    if (!root.left) return root.right;
    if (!root.right) return root.left;

    // Case 3: two children.
    const successor = findMinNode(root.right);
    root.value = successor.value;
    root.right = deleteNode(root.right, successor.value);
  }

  return root;
}
```

- Average time: O(log n) in a balanced tree.
- Worst-case time: O(n).
- Recursive extra space: O(h), where h is tree height.

## 5. Tree traversal

Traversal is the foundation for many tree interview problems.

### Inorder (Left, Node, Right)

For a BST, inorder traversal produces values in ascending order.

```js
function inorder(root, result = []) {
  if (!root) return result;
  inorder(root.left, result);
  result.push(root.value);
  inorder(root.right, result);
  return result;
}
```

### Preorder (Node, Left, Right)

Useful when serializing or copying a tree because the node is processed before its children.

```js
function preorder(root, result = []) {
  if (!root) return result;
  result.push(root.value);
  preorder(root.left, result);
  preorder(root.right, result);
  return result;
}
```

### Postorder (Left, Right, Node)

Useful when children must be processed before the parent, such as calculating subtree results or freeing a tree.

```js
function postorder(root, result = []) {
  if (!root) return result;
  postorder(root.left, result);
  postorder(root.right, result);
  result.push(root.value);
  return result;
}
```

Each traversal takes O(n) time and O(h) call-stack space.

### Iterative inorder traversal

An explicit stack avoids recursive call-stack limits.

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

Time: O(n). Extra space: O(h).

## 6. Validate a BST

Checking only that each node is greater than its immediate left child and smaller than its immediate right child is insufficient. A descendant can violate an ancestor's constraint.

Pass the valid lower and upper bounds down the tree.

```js
function isValidBST(root) {
  function validate(node, min, max) {
    if (!node) return true;
    if (node.value <= min || node.value >= max) return false;

    return (
      validate(node.left, min, node.value) &&
      validate(node.right, node.value, max)
    );
  }

  return validate(root, -Infinity, Infinity);
}
```

- Time: O(n)
- Extra space: O(h) from recursion.

## 7. Find minimum and maximum

The minimum is the leftmost node; the maximum is the rightmost node.

```js
function minValue(root) {
  if (!root) return undefined;
  while (root.left) root = root.left;
  return root.value;
}

function maxValue(root) {
  if (!root) return undefined;
  while (root.right) root = root.right;
  return root.value;
}
```

Time: O(h), where h is the tree height.

## 8. Kth smallest element

Inorder traversal visits BST values in sorted order. Stop as soon as the kth value is reached.

```js
function kthSmallest(root, k) {
  if (!Number.isInteger(k) || k <= 0) return undefined;

  const stack = [];
  let current = root;
  let count = 0;

  while (current || stack.length) {
    while (current) {
      stack.push(current);
      current = current.left;
    }

    current = stack.pop();
    count++;
    if (count === k) return current.value;
    current = current.right;
  }

  return undefined; // k is larger than the number of nodes.
}
```

- Time: O(h + k) in the usual analysis; worst case O(n).
- Extra space: O(h).

## 9. Lowest Common Ancestor (LCA) in a BST

For a BST, the values guide the search:

- If both targets are smaller than the current node, move left.
- If both are greater, move right.
- Otherwise, the current node is the split point and therefore the LCA.

```js
function lowestCommonAncestor(root, p, q) {
  let current = root;

  while (current) {
    if (p < current.value && q < current.value) {
      current = current.left;
    } else if (p > current.value && q > current.value) {
      current = current.right;
    } else {
      return current;
    }
  }

  return null;
}
```

This assumes both target values exist in the tree. If the problem does not guarantee that, verify both nodes exist before returning an ancestor.

- Time: O(h)
- Extra space: O(1)

## 10. Inorder successor and predecessor

For a node with a right subtree, its inorder successor is the minimum node in that right subtree. If there is no right subtree, move upward until reaching an ancestor for which the node lies in that ancestor's left subtree.

For a node with a left subtree, its inorder predecessor is the maximum node in that left subtree. Otherwise, move upward until reaching an ancestor for which the node lies in that ancestor's right subtree.

When parent pointers are not available, successor/predecessor lookup by value can be performed from the root while tracking the best candidate.

```js
function inorderSuccessor(root, value) {
  let current = root;
  let successor = null;

  while (current) {
    if (value < current.value) {
      successor = current;
      current = current.left;
    } else {
      current = current.right;
    }
  }

  return successor;
}
```

This version finds the smallest value strictly greater than the supplied value, whether or not that value exists in the tree. Time: O(h).

## 11. Balanced vs unbalanced BST

A BST's performance depends on its height.

| Shape | Height | Search / insert / delete |
|---|---:|---:|
| Balanced | O(log n) | O(log n) |
| Skewed | O(n) | O(n) |

Inserting already sorted values into a plain BST can create a chain, making it behave like a linked list.

A self-balancing BST (such as AVL or Red-Black Tree) performs rotations to keep height logarithmic. A normal BST implementation does not rebalance itself.

**Interview distinction:** a BST is an ordering property; a balanced BST is a BST with additional height constraints and rebalancing behavior.

## 12. Build and test a BST

```js
let root = null;
for (const value of [8, 3, 10, 1, 6, 14, 4, 7, 13]) {
  root = insert(root, value);
}

console.log(inorder(root));
// [1, 3, 4, 6, 7, 8, 10, 13, 14]

console.log(search(root, 6)?.value); // 6
console.log(minValue(root)); // 1
console.log(maxValue(root)); // 14
console.log(isValidBST(root)); // true
console.log(kthSmallest(root, 3)); // 4

root = deleteNode(root, 3);
console.log(inorder(root));
// [1, 4, 6, 7, 8, 10, 13, 14]
```

## 13. Complexity summary

Let n be the number of nodes and h the tree height.

| Operation | Time | Extra space |
|---|---:|---:|
| Search | O(h) | O(1) iterative |
| Insert | O(h) | O(1) iterative |
| Delete | O(h) | O(h) recursive |
| Find min / max | O(h) | O(1) |
| Traversal | O(n) | O(h) recursive |
| Validate BST | O(n) | O(h) |
| Kth smallest | O(h + k), worst O(n) | O(h) |
| LCA in BST | O(h) | O(1) iterative |

For a balanced tree, h = O(log n). For a skewed tree, h = O(n).

## 14. Frequently asked interview questions

### Q1. Why does inorder traversal of a BST return sorted values?
The BST ordering guarantees every left-subtree value is smaller and every right-subtree value is larger. Inorder visits left, node, then right.

### Q2. Is every binary tree a BST?
No. A binary tree only limits each node to at most two children. A BST additionally enforces an ordering rule across entire subtrees.

### Q3. What is the worst-case complexity of BST search?
O(n), when the tree is skewed and its height approaches n.

### Q4. Why is checking only immediate children not enough to validate a BST?
A node must satisfy all ancestor bounds, not merely the values of its direct parent and children.

### Q5. How do you delete a node with two children?
Replace it with its inorder successor (or predecessor), then delete that replacement node from its original position.

### Q6. What is the difference between a BST and a heap?
A BST maintains an ordering between left and right subtrees and supports ordered search. A heap maintains a parent-child priority property and efficiently exposes the min or max; it does not support general O(log n) search.

### Q7. How can you find the kth smallest value?
Use inorder traversal and stop after visiting k nodes.

### Q8. How do you prevent a BST from becoming skewed?
Use a self-balancing implementation such as AVL or Red-Black Tree, or use a different structure when ordered operations are not required.

## 15. Senior-level scenario questions

1. A service builds a BST by inserting user IDs in sorted order. Latency gradually degrades. Explain the root cause and propose a better structure.
2. You receive a deeply nested tree from an external source and recursive traversal crashes. How would you make traversal iterative?
3. A BST validation function passes simple tests but fails hidden cases. Which ancestor-bound edge cases would you test?
4. You need frequent rank queries such as kth smallest and number of values smaller than a target. Is a basic BST sufficient? What augmentation or alternative would you use?
5. A product requires ordered range queries and frequent inserts/deletes. Compare a balanced BST with sorting an array on each update.
6. Your LCA function returns a node even when one target is absent. How would you make the contract correct?
7. Duplicate keys are valid in the business domain. How would you represent them without breaking the tree invariant?
8. You need predictable worst-case performance under adversarial input. Would you use a plain BST? Explain.

## 16. Coding practice

Implement these in JavaScript and test empty trees, one-node trees, skewed trees, and missing values.

1. Implement BST search.
2. Implement iterative insertion.
3. Implement deletion for all three cases.
4. Implement inorder, preorder, and postorder traversals.
5. Implement iterative inorder traversal.
6. Validate whether a binary tree is a BST.
7. Find minimum and maximum values.
8. Find the kth smallest element.
9. Find the lowest common ancestor in a BST.
10. Find the inorder successor.
11. Find the inorder predecessor.
12. Convert a sorted array into a height-balanced BST.
13. Find the range of values between low and high.
14. Find the closest value to a target.
15. Compare the height of a balanced and a skewed BST.

## 17. Key takeaways

- A BST is ordered; a binary tree is not necessarily ordered.
- Search, insertion, and deletion are O(h), not automatically O(log n).
- Inorder traversal of a valid BST produces sorted values.
- Deletion with two children is handled using the inorder successor or predecessor.
- Validate with ancestor bounds, not only parent-child comparisons.
- A plain BST can degrade to O(n); use a self-balancing tree when predictable ordered operations matter.
- Explain assumptions around duplicates, missing nodes, and recursion depth in senior interviews.
