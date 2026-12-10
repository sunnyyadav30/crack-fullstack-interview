# Advanced Chapter 03: Trie (Prefix Tree)

## 1. Learning Objectives

By the end of this chapter, you should be able to:

- Explain how a Trie stores strings by shared prefixes.
- Implement insertion, exact search, and prefix search in JavaScript.
- Implement deletion without removing nodes still used by other words.
- Solve common prefix, dictionary, and autocomplete problems.
- Compare a Trie with a hash map and understand its memory trade-offs.

All examples use JavaScript on Node.js. No external package is required.

---

## 2. Trie Fundamentals

A **Trie** (pronounced “try”) is a tree-like data structure used to store strings. Each edge represents a character, and paths from the root represent prefixes. A node marks whether a complete word ends at that position.

For example, storing `to`, `tea`, and `ten` shares the initial `t` node:

```text
(root)
  |
  t
 / \
o   e
    | \
    a  n

Words: to, tea, ten
```

The terminal marker matters: the path for `te` exists as a prefix, but `te` is not a stored word unless its node is marked as a complete word.

### Complexity

Let L be the length of the input word.

| Operation | Time |
|---|---:|
| Insert a word | O(L) |
| Search exact word | O(L) |
| Check whether a prefix exists | O(L) |
| Delete a word | O(L) |
| Enumerate matches | O(P + output size) |

P is the prefix length. Actual memory depends on the number of nodes and the child representation.

---

## 3. Implement a Trie

Use a Map for children. This supports flexible character keys and avoids allocating a fixed array for every node.

```js
class TrieNode {
  constructor() {
    this.children = new Map();
    this.isEndOfWord = false;
  }
}

class Trie {
  constructor() {
    this.root = new TrieNode();
  }

  insert(word) {
    let node = this.root;

    for (const char of word) {
      if (!node.children.has(char)) {
        node.children.set(char, new TrieNode());
      }
      node = node.children.get(char);
    }

    node.isEndOfWord = true;
  }

  search(word) {
    const node = this.findNode(word);
    return node !== null && node.isEndOfWord;
  }

  startsWith(prefix) {
    return this.findNode(prefix) !== null;
  }

  findNode(text) {
    let node = this.root;

    for (const char of text) {
      node = node.children.get(char);
      if (!node) return null;
    }

    return node;
  }
}

const trie = new Trie();
trie.insert("backend");
trie.insert("batch");
trie.insert("basket");

console.log(trie.search("backend"));   // true
console.log(trie.search("back"));      // false
console.log(trie.startsWith("back"));  // true
```

**Invariant:** a node's `isEndOfWord` is true exactly when the path from the root to that node forms a stored word.

### Edge cases

- Empty string: this implementation can store it by marking the root as terminal.
- Duplicate insertion: it does not create duplicate paths.
- Prefix that is not a full word: `startsWith` returns true while `search` returns false.
- Case sensitivity: `"Cat"` and `"cat"` are different paths unless normalized.

---

## 4. Delete a Word

Deletion must not remove shared prefixes that are still needed by another word.

Use recursion to remove nodes only when:
1. The node is not the end of another word.
2. The node has no children.

```js
class DeletableTrie extends Trie {
  delete(word) {
    const remove = (node, index) => {
      if (index === word.length) {
        if (!node.isEndOfWord) return false;
        node.isEndOfWord = false;
        return node.children.size === 0;
      }

      const char = [...word][index];
      const child = node.children.get(char);
      if (!child) return false;

      const shouldDeleteChild = remove(child, index + 1);

      if (shouldDeleteChild) {
        node.children.delete(char);
      }

      return !node.isEndOfWord && node.children.size === 0;
    };

    remove(this.root, 0);
  }
}
```

A safer implementation iterates over Unicode code points once, rather than repeatedly spreading the string:

```js
class TrieWithDelete extends Trie {
  delete(word) {
    const chars = Array.from(word);

    const prune = (node, index) => {
      if (index === chars.length) {
        if (!node.isEndOfWord) return false;
        node.isEndOfWord = false;
        return node.children.size === 0;
      }

      const char = chars[index];
      const child = node.children.get(char);
      if (!child) return false;

      if (prune(child, index + 1)) {
        node.children.delete(char);
      }

      return !node.isEndOfWord && node.children.size === 0;
    };

    prune(this.root, 0);
  }
}

const dictionary = new TrieWithDelete();
dictionary.insert("car");
dictionary.insert("card");
dictionary.delete("card");

console.log(dictionary.search("car"));  // true
console.log(dictionary.search("card")); // false
console.log(dictionary.startsWith("car")); // true
```

The deletion operation is O(L) time and uses O(L) recursion stack space. For extremely long keys, an iterative implementation avoids call-stack limits.

---

## 5. List Words With a Prefix

Autocomplete often requires returning all words that start with a prefix. First navigate to the prefix node, then perform DFS from that node.

```js
function wordsWithPrefix(trie, prefix, limit = Infinity) {
  const start = trie.findNode(prefix);
  if (!start || limit <= 0) return [];

  const results = [];
  const path = Array.from(prefix);

  function dfs(node) {
    if (results.length >= limit) return;

    if (node.isEndOfWord) {
      results.push(path.join(""));
    }

    for (const [char, child] of node.children) {
      if (results.length >= limit) break;
      path.push(char);
      dfs(child);
      path.pop();
    }
  }

  dfs(start);
  return results;
}

const words = new Trie();
["car", "card", "care", "careful", "cat", "dog"]
  .forEach(word => words.insert(word));

console.log(wordsWithPrefix(words, "car", 3));
// ["car", "card", "care"] (traversal order follows Map insertion order)
```

This is a basic autocomplete primitive. Production autocomplete often also needs ranking, pagination, normalization, typo tolerance, and a limit on traversal work.

---

## 6. Common Interview Problems

### Longest common prefix

A Trie can find the longest common prefix by walking down while the current node has exactly one child and is not terminal.

```js
function longestCommonPrefix(words) {
  if (words.length === 0) return "";

  const trie = new Trie();
  for (const word of words) trie.insert(word);

  let node = trie.root;
  let prefix = "";

  while (!node.isEndOfWord && node.children.size === 1) {
    const [char, child] = node.children.entries().next().value;
    prefix += char;
    node = child;
  }

  return prefix;
}

console.log(longestCommonPrefix(["flower", "flow", "flight"]));
// "fl"
```

For a single batch of strings, sorting or scanning the strings directly may be simpler. A Trie is more useful when many prefix queries or incremental additions are expected.

### Replace words using dictionary roots

Given dictionary roots such as `cat` and `bat`, replace each sentence word with the shortest matching root.

```js
function replaceWords(roots, sentence) {
  const trie = new Trie();
  roots.forEach(root => trie.insert(root));

  function shortestRoot(word) {
    let node = trie.root;
    let prefix = "";

    for (const char of word) {
      node = node.children.get(char);
      if (!node) return word;

      prefix += char;
      if (node.isEndOfWord) return prefix;
    }

    return word;
  }

  return sentence
    .split(" ")
    .map(shortestRoot)
    .join(" ");
}

console.log(replaceWords(
  ["cat", "bat", "rat"],
  "the cattle was rattled by the battery"
));
// "the cat was rat by the bat"
```

### Word search with a dictionary

For a board word-search problem, a Trie can reduce repeated dictionary lookups. Insert all candidate words, then DFS from each board cell while following only matching Trie edges. Stop exploring a path as soon as the next character is absent.

This avoids checking every dictionary word independently for every path.

---

## 7. Trie vs Hash Map vs Set

| Requirement | Suitable structure | Reason |
|---|---|---|
| Exact key lookup | Map / Set | Average O(1) lookup by key |
| Prefix lookup | Trie | Traverses only the prefix characters |
| Autocomplete | Trie | Prefix navigation plus subtree enumeration |
| Count word frequencies | Map | Simple key-to-count mapping |
| Static dictionary with compact storage | Consider compressed Trie | Reduces chains of single-child nodes |
| Small one-time prefix task | Direct scan or sorting | Less implementation and memory overhead |

A standard Trie may use more memory than a Map because every character path creates nodes and child maps. A compressed Trie (radix tree) combines chains of single-child nodes into edges containing multiple characters.

---

## 8. Practical Engineering Considerations

### Character normalization

Decide whether matching is case-sensitive and how to handle Unicode. For case-insensitive English search, normalizing with `toLowerCase()` may be sufficient. For broader international text, Unicode normalization (for example, NFC) may be required.

Apply the same normalization to inserted words and search queries.

### Child representation

- `Map`: flexible character set; often a good general-purpose choice.
- Fixed-size array: fast indexing for a known alphabet, but can waste memory.
- Plain object: possible, but account for key semantics and inherited properties.

### Memory and scale

A Trie can be expensive when storing many long, mostly unrelated strings. Consider:
- Radix/compressed Trie.
- Ternary search tree.
- Sorted array with binary search over prefix ranges.
- Database indexes or dedicated search infrastructure for large production datasets.

### Autocomplete ranking

A plain Trie returns words based on traversal order, not relevance. To support ranked suggestions, store top suggestions or ranking metadata at nodes, and define how updates keep that metadata correct.

---

## 9. Common Interview Questions

**1. What problem does a Trie solve?**  
Efficient prefix-based operations such as autocomplete, dictionary prefix search, and word lookup.

**2. What is the difference between search and startsWith?**  
Search requires a terminal word marker. startsWith only requires the prefix path to exist.

**3. What is the time complexity of insertion and search?**  
O(L), where L is the number of characters traversed.

**4. Does a Trie store complete words at every node?**  
No. Nodes represent prefixes. A terminal flag identifies complete stored words.

**5. How does deletion work when words share prefixes?**  
Unmark the terminal node, then prune only nodes that are non-terminal and have no children.

**6. Trie or hash map for exact lookup?**  
A hash map is usually simpler and offers average O(1) exact lookup. A Trie is useful when prefix operations are required.

**7. What are the main disadvantages of a Trie?**  
Memory overhead, implementation complexity, and the need to define normalization and character handling.

**8. How can you reduce Trie memory usage?**  
Use a compressed/radix Trie, compact child representations, or store only relevant prefixes.

**9. How would you implement autocomplete?**  
Navigate to the prefix node, enumerate words below it, and apply result limits and ranking.

**10. How do you make autocomplete return the most popular suggestions?**  
Maintain ranking metadata or top-K suggestions at relevant prefix nodes, updating it when popularity changes.

---

## 10. Senior-Level Scenario Questions

1. Design an autocomplete service for API endpoints or product names. How would you handle ranking, pagination, and stale suggestions?
2. A dictionary contains millions of strings, but most prefixes are unique. What memory problems could a standard Trie create, and what alternatives would you evaluate?
3. Your service receives mixed-case and Unicode input. How will you ensure insertion and lookup use consistent normalization?
4. A user deletes a word that shares most of its prefix with other words. How do you ensure the other words remain searchable?
5. Autocomplete latency increases as the prefix becomes shorter. What causes the larger candidate set, and how would you bound the work?
6. Product popularity changes frequently. Would you update top suggestions at every Trie node synchronously, asynchronously, or compute them separately?
7. How would you support prefix search across multiple Node.js processes? Discuss immutable snapshots, rebuilds, and synchronization.
8. When would a database index or search engine be a better choice than an in-memory Trie?

---

## 11. Common Mistakes

- Forgetting the terminal marker and treating every prefix as a complete word.
- Deleting shared nodes that are still needed by other words.
- Using different normalization rules for insertion and lookup.
- Assuming a Trie is always faster or more memory-efficient than a Map.
- Returning every matching word without limiting output.
- Assuming traversal order equals relevance ranking.
- Ignoring Unicode code-point handling when the input domain requires it.

---

## 12. Coding Practice

Implement these without looking at solutions first.

### Core implementation
1. Implement Trie insert, search, and startsWith.
2. Add deletion while preserving shared prefixes.
3. Return all words with a given prefix.
4. Count how many stored words share a given prefix.
5. Implement a Trie using a fixed-size child array for lowercase English letters.

### Common interview problems
6. Find the longest common prefix.
7. Replace words using the shortest dictionary root.
8. Implement autocomplete with a maximum result count.
9. Implement Word Search II using a Trie and DFS.
10. Check whether a word exists after allowing one character substitution.

### Senior-level extensions
11. Add frequency-based ranking to autocomplete.
12. Implement a compressed Trie (radix tree).
13. Support deletion and frequency updates for ranked suggestions.
14. Design a snapshot-based Trie update strategy for multiple Node.js workers.

---

## 13. Key Takeaways

- A Trie stores strings by shared prefixes.
- Insert, exact search, prefix search, and deletion take O(L) time.
- Terminal markers distinguish complete words from prefixes.
- Deletion must preserve nodes shared by other words.
- Tries are especially useful for autocomplete and repeated prefix queries.
- Memory overhead and normalization rules matter in real applications.
- For exact lookup alone, a Map or Set is often the simpler choice.
