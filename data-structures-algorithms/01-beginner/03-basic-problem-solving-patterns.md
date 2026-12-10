# Basic Problem-Solving Patterns: Hash Map, Two Pointers and Sliding Window

These three patterns appear frequently in product-company coding interviews. The goal is to recognize the shape of a problem, choose the right pattern, and explain its complexity and trade-offs.

All examples use JavaScript on Node.js. Unless stated otherwise, assume inputs are valid and examples use zero-based indexing.

---

## 1. Hash Map Pattern

### When to recognize it

Use a hash map when a problem requires one or more of the following:

- Fast lookup by a value or key.
- Counting frequencies or occurrences.
- Detecting duplicates.
- Remembering information from previously visited elements.
- Matching two related values without repeatedly scanning an array.

JavaScript provides `Map` for key-value storage and `Set` for unique membership. Prefer `Map` when you need to associate data with a key; use `Set` when you only need to know whether a value has been seen.

### Core complexity

| Operation | Average time |
|---|---:|
| `map.set(key, value)` | O(1) |
| `map.get(key)` | O(1) |
| `map.has(key)` | O(1) |
| `map.delete(key)` | O(1) |

These are average-case expectations, not a guarantee that every operation always takes constant time. Space is typically O(n) when storing information about n distinct values.

### Problem 1: Two Sum

**Question:** Given an array of numbers and a target, return the indices of two distinct elements whose sum equals the target. Assume exactly one solution exists.

A brute-force solution checks every pair and takes O(n²) time. A hash map lets us look up the complement as we traverse the array.

```js
function twoSum(nums, target) {
  const indexByValue = new Map();

  for (let i = 0; i < nums.length; i++) {
    const complement = target - nums[i];

    if (indexByValue.has(complement)) {
      return [indexByValue.get(complement), i];
    }

    // Store after checking so the same element is not used twice.
    indexByValue.set(nums[i], i);
  }

  return [];
}

console.log(twoSum([2, 7, 11, 15], 9)); // [0, 1]
```

- **Time:** O(n) average — one traversal with average O(1) map operations.
- **Space:** O(n) — in the worst case, the map stores every visited value.
- **Important detail:** Check for the complement before inserting the current value; otherwise a value could match itself when the target is twice that value.

### Problem 2: First Non-Repeating Character

**Question:** Return the index of the first character that appears exactly once. Return -1 if none exists.

```js
function firstUniqChar(s) {
  const frequency = new Map();

  for (const char of s) {
    frequency.set(char, (frequency.get(char) ?? 0) + 1);
  }

  let index = 0;
  for (const char of s) {
    if (frequency.get(char) === 1) {
      return index;
    }
    index++;
  }

  return -1;
}

console.log(firstUniqChar("leetcode")); // 0
console.log(firstUniqChar("aabb"));     // -1
```

- **Time:** O(n) — two passes over the string.
- **Space:** O(k) — k distinct characters.
- **JavaScript detail:** `for...of` iterates Unicode code points, while string indexing and `length` use UTF-16 code units. If the required answer is an index in UTF-16 code units, clarify the expected indexing semantics and adapt the implementation.

### Problem 3: Group Anagrams

**Question:** Group words that contain the same characters with the same frequencies.

For lowercase English letters, a 26-position frequency signature is an efficient key.

```js
function groupAnagrams(words) {
  const groups = new Map();

  for (const word of words) {
    const counts = Array(26).fill(0);

    for (const char of word) {
      const index = char.charCodeAt(0) - 97;
      counts[index]++;
    }

    const key = counts.join("#");

    if (!groups.has(key)) {
      groups.set(key, []);
    }
    groups.get(key).push(word);
  }

  return [...groups.values()];
}

console.log(groupAnagrams(["eat", "tea", "tan", "ate", "nat", "bat"]));
```

- **Time:** O(n × m), where n is the number of words and m is the average word length. Building and serializing the fixed-size signature is O(26) per word.
- **Space:** O(n × m) for the grouped output and stored words, plus signatures.
- **Constraint:** This signature assumes lowercase English letters. For arbitrary Unicode or case-insensitive grouping, define normalization and character semantics first; a sorted-character key is a simpler alternative with O(m log m) per word.

### Practical Node.js scenario: Deduplicate records by ID

```js
function deduplicateById(records) {
  const recordById = new Map();

  for (const record of records) {
    recordById.set(record.id, record);
  }

  return [...recordById.values()];
}
```

This keeps the last record for each ID while preserving the insertion order of each key's first insertion in the resulting Map. If the required rule is “keep the first record,” only set the key when it is not already present. Make the conflict-resolution rule explicit.

### Hash Map interview checks

- What is the difference between `Map`, a plain object, and `Set`?
- Why is hash-map lookup described as average O(1), not guaranteed O(1)?
- How would you solve Two Sum if the input array were already sorted?
- How do you handle duplicate values in a frequency/counting problem?
- What changes if keys are objects rather than primitive values?
- How would you keep a cache or index consistent when records are updated or deleted?

---

## 2. Two Pointers Pattern

### When to recognize it

Use two pointers when you can process a sequence by moving two indices instead of using nested loops. Common signals:

- The input is sorted.
- You need to compare elements from opposite ends.
- You need an in-place transformation.
- You need to find a pair or triplet satisfying a condition.
- A slow/fast pointer can detect a structural property, such as a cycle.

Two common forms:

1. **Opposite-direction pointers:** Start at both ends and move inward.
2. **Same-direction pointers:** Maintain read/write positions or a moving fast/slow position.

### Problem 1: Valid Palindrome

**Question:** Determine whether a string is a palindrome after ignoring non-alphanumeric characters and case.

```js
function isAlphaNumeric(char) {
  return /^[a-z0-9]$/i.test(char);
}

function isPalindrome(s) {
  let left = 0;
  let right = s.length - 1;

  while (left < right) {
    while (left < right && !isAlphaNumeric(s[left])) {
      left++;
    }

    while (left < right && !isAlphaNumeric(s[right])) {
      right--;
    }

    if (s[left].toLowerCase() !== s[right].toLowerCase()) {
      return false;
    }

    left++;
    right--;
  }

  return true;
}

console.log(isPalindrome("A man, a plan, a canal: Panama")); // true
```

- **Time:** O(n).
- **Space:** O(1) auxiliary space.
- **Caveat:** This version follows ASCII alphanumeric rules. For international text, define Unicode letter/number handling and normalization explicitly.

### Problem 2: Pair Sum in a Sorted Array

**Question:** Given a sorted array, determine whether two distinct values sum to a target.

```js
function hasPairWithSum(sorted, target) {
  let left = 0;
  let right = sorted.length - 1;

  while (left < right) {
    const sum = sorted[left] + sorted[right];

    if (sum === target) return true;
    if (sum < target) {
      left++;
    } else {
      right--;
    }
  }

  return false;
}

console.log(hasPairWithSum([1, 2, 4, 6, 10], 8)); // true
```

- **Time:** O(n) — each pointer moves inward at most n times.
- **Space:** O(1).
- **Why sorted matters:** If the sum is too small, moving the right pointer left can only make it smaller or equal. Move the left pointer right to increase the sum. The reverse logic applies when the sum is too large.

### Problem 3: Remove Duplicates from a Sorted Array

**Question:** Modify a sorted array in place so each unique value appears once. Return the length of the unique prefix.

```js
function removeDuplicates(nums) {
  if (nums.length === 0) return 0;

  let write = 1;

  for (let read = 1; read < nums.length; read++) {
    if (nums[read] !== nums[write - 1]) {
      nums[write] = nums[read];
      write++;
    }
  }

  return write;
}

const values = [1, 1, 2, 2, 3];
const length = removeDuplicates(values);
console.log(length);              // 3
console.log(values.slice(0, length)); // [1, 2, 3]
```

- **Time:** O(n).
- **Space:** O(1) auxiliary space.
- **Invariant:** The prefix `nums[0...write-1]` always contains the unique values processed so far.

### Problem 4: Container With Most Water

**Question:** Given non-negative heights, choose two lines that contain the maximum amount of water.

```js
function maxArea(height) {
  let left = 0;
  let right = height.length - 1;
  let best = 0;

  while (left < right) {
    const width = right - left;
    const area = width * Math.min(height[left], height[right]);
    best = Math.max(best, area);

    if (height[left] < height[right]) {
      left++;
    } else {
      right--;
    }
  }

  return best;
}

console.log(maxArea([1, 8, 6, 2, 5, 4, 8, 3, 7])); // 49
```

- **Time:** O(n).
- **Space:** O(1).
- **Key reasoning:** The area is limited by the shorter line. Moving the taller line cannot improve the limiting height and also reduces width, so move the shorter side.

### Two Pointers interview checks

- Why does the pair-sum algorithm require sorted input?
- How do you prove that moving the shorter side in Container With Most Water is safe?
- What is the difference between opposite-direction and same-direction pointers?
- How can slow/fast pointers detect a cycle in a linked list?
- When would sorting first be a bad choice because it changes index requirements or costs O(n log n)?
- How do you handle duplicates when returning pairs or triplets?

---

## 3. Sliding Window Pattern

### When to recognize it

Use sliding window for problems involving a **contiguous** subarray or substring. Typical signals:

- Longest or shortest substring/subarray satisfying a condition.
- Maximum or minimum sum over a fixed-size range.
- Counting windows that meet a constraint.
- You can update the window state incrementally as its boundaries move.

Two common forms:

1. **Fixed-size window:** The window length is exactly k.
2. **Variable-size window:** Expand the right boundary and shrink the left boundary while maintaining a condition.

Sliding window is not automatically valid for every subarray problem. The condition must support a safe incremental update strategy. For example, a standard sum-based variable window generally relies on non-negative values; negative values can invalidate the usual shrink/expand reasoning.

### Problem 1: Maximum Sum Subarray of Size K

**Question:** Find the maximum sum of any contiguous subarray of exactly k elements.

```js
function maxSumSubarray(nums, k) {
  if (k <= 0 || k > nums.length) {
    throw new RangeError("k must be between 1 and nums.length");
  }

  let windowSum = 0;

  for (let i = 0; i < k; i++) {
    windowSum += nums[i];
  }

  let best = windowSum;

  for (let right = k; right < nums.length; right++) {
    windowSum += nums[right];
    windowSum -= nums[right - k];
    best = Math.max(best, windowSum);
  }

  return best;
}

console.log(maxSumSubarray([2, 1, 5, 1, 3, 2], 3)); // 9
```

- **Time:** O(n).
- **Space:** O(1).
- **Why it works:** Each step adds the new rightmost element and removes the element that leaves the window. Recomputing each window from scratch would take O(n × k).

### Problem 2: Longest Substring Without Repeating Characters

**Question:** Return the length of the longest substring with no repeated characters.

```js
function lengthOfLongestSubstring(s) {
  const lastSeenAt = new Map();
  let left = 0;
  let best = 0;

  for (let right = 0; right < s.length; right++) {
    const char = s[right];

    if (lastSeenAt.has(char)) {
      left = Math.max(left, lastSeenAt.get(char) + 1);
    }

    lastSeenAt.set(char, right);
    best = Math.max(best, right - left + 1);
  }

  return best;
}

console.log(lengthOfLongestSubstring("abcabcbb")); // 3
console.log(lengthOfLongestSubstring("bbbbb"));    // 1
```

- **Time:** O(n) average.
- **Space:** O(k), where k is the number of distinct characters encountered.
- **Important detail:** Use `Math.max` when updating `left`. A repeated character may have its previous index outside the current window; the left boundary must never move backward.
- **Character semantics:** This implementation uses UTF-16 code units because it indexes the string with `s[right]`. If the problem defines characters as Unicode code points or grapheme clusters, convert the input to the appropriate sequence and track those positions instead.

### Problem 3: Minimum Size Subarray Sum

**Question:** Given an array of positive integers and a target, return the minimum length of a contiguous subarray whose sum is at least the target. Return 0 if no such subarray exists.

```js
function minSubArrayLen(target, nums) {
  let left = 0;
  let sum = 0;
  let best = Infinity;

  for (let right = 0; right < nums.length; right++) {
    sum += nums[right];

    while (sum >= target) {
      best = Math.min(best, right - left + 1);
      sum -= nums[left];
      left++;
    }
  }

  return best === Infinity ? 0 : best;
}

console.log(minSubArrayLen(7, [2, 3, 1, 2, 4, 3])); // 2
```

- **Time:** O(n) — each index enters and leaves the window at most once.
- **Space:** O(1).
- **Critical constraint:** The input values must be positive (or at least non-negative for this shrinking logic). With negative values, removing the leftmost element does not guarantee that the sum decreases; use a different technique, such as prefix sums with an appropriate data structure.

### Problem 4: Longest Subarray With At Most K Distinct Values

**Question:** Find the length of the longest contiguous subarray containing at most k distinct values.

```js
function longestAtMostKDistinct(nums, k) {
  if (k <= 0) return 0;

  const frequency = new Map();
  let left = 0;
  let best = 0;

  for (let right = 0; right < nums.length; right++) {
    const value = nums[right];
    frequency.set(value, (frequency.get(value) ?? 0) + 1);

    while (frequency.size > k) {
      const leftValue = nums[left];
      const nextCount = frequency.get(leftValue) - 1;

      if (nextCount === 0) {
        frequency.delete(leftValue);
      } else {
        frequency.set(leftValue, nextCount);
      }

      left++;
    }

    best = Math.max(best, right - left + 1);
  }

  return best;
}

console.log(longestAtMostKDistinct([1, 2, 1, 2, 3], 2)); // 4
```

- **Time:** O(n) average.
- **Space:** O(k) — the frequency map holds at most k distinct values after the window is restored.
- **Invariant:** After the shrinking loop, the current window contains no more than k distinct values.

### Sliding Window interview checks

- How do you distinguish a sliding-window problem from a general subarray problem?
- What is the difference between fixed and variable window sizes?
- Why does each pointer moving at most n times give O(n), not O(n²)?
- Why does Minimum Size Subarray Sum rely on positive values?
- How do you maintain a frequency map when shrinking a window?
- What is the difference between “at most k distinct” and “exactly k distinct”? (A common transformation is exactly k = at most k − at most k−1.)
- How would you adapt string-window code for Unicode code points?

---

## 4. Choosing the Right Pattern

| Problem signal | Likely pattern | Example |
|---|---|---|
| Find a complement, count occurrences, detect seen values | Hash Map | Two Sum |
| Sorted input and pair condition | Two Pointers | Pair Sum |
| Compare from both ends | Two Pointers | Valid Palindrome |
| In-place read/write transformation | Two Pointers | Remove Duplicates |
| Contiguous range of fixed length | Fixed Sliding Window | Maximum Sum of Size K |
| Longest/shortest contiguous range under a maintainable constraint | Variable Sliding Window | Longest Unique Substring |
| Repeated membership/frequency checks inside a range | Sliding Window + Map | At Most K Distinct |

### Common mistakes across these patterns

1. Using a nested loop when a map can remember previously seen values.
2. Applying two pointers without proving why each pointer movement is safe.
3. Using sliding window on a condition that cannot be maintained incrementally.
4. Forgetting duplicate values and edge cases such as empty arrays or k = 0.
5. Claiming O(1) space while allocating a map, set, or copied array.
6. Ignoring input constraints, such as sorted order, positivity, uniqueness, or character encoding.
7. Returning the correct value but not explaining the invariant that makes the algorithm correct.

## 5. Senior-Level Scenario Questions

1. An API receives millions of events and must identify duplicate event IDs within a batch. Which structure would you use? How would you bound memory if the batch is too large?
2. A service needs to find pairs of transactions that sum to a reconciliation amount. What changes if transactions are sorted, duplicates are allowed, or original indices must be preserved?
3. You need to process a large log stream and report the maximum number of requests in any rolling 60-second interval. Is this a sliding-window problem? What data structure would you maintain, and how would you handle out-of-order events?
4. A product search endpoint needs the longest contiguous sequence of events with no more than k distinct event types. Explain the window invariant and how you would test it.
5. A string-processing task must support emoji and user-perceived characters. Why can JavaScript string indexing produce incorrect character counts? What representation would you choose?
6. A sliding-window endpoint has a memory limit. Which state must be retained, and how could you avoid storing the entire input?
7. A hash-map-based solution is fast in average-case complexity but memory grows with unique keys. How would you make the design safe for unbounded input?
8. A proposed two-pointer solution sorts the input first. What requirements could make that transformation incorrect or too expensive?

## 6. Coding Practice Checklist

Solve these without looking at the implementations, then explain the invariant and complexity:

- [ ] Two Sum
- [ ] Contains Duplicate
- [ ] First Unique Character in a String
- [ ] Group Anagrams
- [ ] Valid Palindrome
- [ ] Two Sum II — Input Array Is Sorted
- [ ] Remove Duplicates from Sorted Array
- [ ] Container With Most Water
- [ ] Maximum Sum Subarray of Size K
- [ ] Longest Substring Without Repeating Characters
- [ ] Minimum Size Subarray Sum
- [ ] Longest Subarray With At Most K Distinct Values

## Key Takeaways

- **Hash Map:** Remember information to make lookups and frequency checks efficient.
- **Two Pointers:** Move indices with a correctness argument; sorted order often makes pointer movement possible.
- **Sliding Window:** Maintain a contiguous range and update its state as the boundaries move.
- Always state the input constraints, the invariant, and time/space complexity.
- For senior interviews, explain not only how the algorithm works but also when its assumptions fail and how it behaves with large or streaming data.
