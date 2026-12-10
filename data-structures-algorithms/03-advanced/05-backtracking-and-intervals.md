# Advanced Chapter 05: Backtracking and Intervals

## 1. Learning Objectives

- Recognize problems that require exploring a search space.
- Implement backtracking using choose, explore, and undo.
- Generate subsets, permutations, and combinations without duplicates.
- Solve constraint problems such as Combination Sum and N-Queens.
- Merge, insert, and schedule intervals.
- Explain complexity in terms of candidate count and output size.

All examples use JavaScript on Node.js. No external package is required.

## 2. Backtracking Fundamentals

Backtracking builds a candidate incrementally, explores it, and abandons it when it cannot lead to a valid solution.

The standard structure is:

1. Choose an option.
2. Update the current state.
3. Recurse.
4. Undo the state change before trying another option.

~~~js
function backtrack(state, choices) {
  if (isComplete(state)) {
    saveSolution(state);
    return;
  }

  for (const choice of choices) {
    if (!isValid(choice, state)) continue;
    apply(choice, state);
    backtrack(state, nextChoices(state));
    undo(choice, state);
  }
}
~~~

Pruning rejects invalid partial candidates early. It often improves practical performance, but many backtracking problems remain exponential in the worst case.

## 3. Subsets (Power Set)

For each value, decide whether to include or exclude it.

~~~js
function subsets(nums) {
  const result = [];
  const path = [];

  function dfs(index) {
    if (index === nums.length) {
      result.push([...path]);
      return;
    }

    dfs(index + 1); // exclude
    path.push(nums[index]);
    dfs(index + 1); // include
    path.pop();
  }

  dfs(0);
  return result;
}

console.log(subsets([1, 2, 3])); // 8 subsets
~~~

There are 2^n subsets. Runtime including result copies is O(n * 2^n). Auxiliary recursion/path space is O(n), excluding output.

**Important:** copy the path when saving a result. Otherwise, all results can reference the same mutable array.

## 4. Combinations

For combinations of size k, choose increasing indices. Starting the next search at i + 1 prevents reusing an element and avoids permutations of the same combination.

~~~js
function combine(n, k) {
  const result = [];
  const path = [];

  function dfs(start) {
    if (path.length === k) {
      result.push([...path]);
      return;
    }

    const needed = k - path.length;
    for (let value = start; value <= n - needed + 1; value++) {
      path.push(value);
      dfs(value + 1);
      path.pop();
    }
  }

  dfs(1);
  return result;
}

console.log(combine(4, 2));
// [[1,2], [1,3], [1,4], [2,3], [2,4], [3,4]]
~~~

There are C(n, k) outputs; copying each output costs O(k), so total output-sensitive work is O(k * C(n, k)).

## 5. Permutations

A permutation uses every element exactly once, and order matters. Track used indices.

~~~js
function permute(nums) {
  const result = [];
  const path = [];
  const used = Array(nums.length).fill(false);

  function dfs() {
    if (path.length === nums.length) {
      result.push([...path]);
      return;
    }

    for (let i = 0; i < nums.length; i++) {
      if (used[i]) continue;
      used[i] = true;
      path.push(nums[i]);
      dfs();
      path.pop();
      used[i] = false;
    }
  }

  dfs();
  return result;
}

console.log(permute([1, 2, 3]).length); // 6
~~~

There are n! permutations. Runtime including output copies is O(n * n!); auxiliary state is O(n).

### Unique permutations when input contains duplicates

Sort first. At each recursion depth, skip a duplicate if the previous equal value has not been used in the current path.

~~~js
function permuteUnique(nums) {
  nums = [...nums].sort((a, b) => a - b);
  const result = [];
  const path = [];
  const used = Array(nums.length).fill(false);

  function dfs() {
    if (path.length === nums.length) {
      result.push([...path]);
      return;
    }

    for (let i = 0; i < nums.length; i++) {
      if (used[i]) continue;
      if (i > 0 && nums[i] === nums[i - 1] && !used[i - 1]) continue;

      used[i] = true;
      path.push(nums[i]);
      dfs();
      path.pop();
      used[i] = false;
    }
  }

  dfs();
  return result;
}
~~~

## 6. Combination Sum

Given positive candidates, find combinations that sum to a target. A candidate can be reused. Sorting allows the search to stop once a value exceeds the remaining target.

~~~js
function combinationSum(candidates, target) {
  const values = [...candidates].sort((a, b) => a - b);
  const result = [];
  const path = [];

  function dfs(start, remaining) {
    if (remaining === 0) {
      result.push([...path]);
      return;
    }

    for (let i = start; i < values.length; i++) {
      const value = values[i];
      if (value > remaining) break;

      path.push(value);
      dfs(i, remaining - value); // i allows reuse
      path.pop();
    }
  }

  dfs(0, target);
  return result;
}
~~~

This assumes all candidates are positive. Zero or negative candidates can cause non-terminating recursion when reuse is allowed. If each candidate can be used only once, recurse with i + 1 and handle duplicates.

## 7. N-Queens

Place n queens on an n x n board so no two queens share a row, column, or diagonal. Place one queen per row and track occupied columns and diagonals.

- Main diagonal key: row - col.
- Anti-diagonal key: row + col.

~~~js
function solveNQueens(n) {
  const result = [];
  const board = Array.from({ length: n }, () => Array(n).fill("."));
  const columns = new Set();
  const diagonals = new Set();
  const antiDiagonals = new Set();

  function dfs(row) {
    if (row === n) {
      result.push(board.map(line => line.join("")));
      return;
    }

    for (let col = 0; col < n; col++) {
      const d1 = row - col;
      const d2 = row + col;
      if (columns.has(col) || diagonals.has(d1) || antiDiagonals.has(d2)) {
        continue;
      }

      board[row][col] = "Q";
      columns.add(col);
      diagonals.add(d1);
      antiDiagonals.add(d2);

      dfs(row + 1);

      board[row][col] = ".";
      columns.delete(col);
      diagonals.delete(d1);
      antiDiagonals.delete(d2);
    }
  }

  dfs(0);
  return result;
}
~~~

The search is exponential; a simple upper bound is O(n!) candidate placements, plus O(n²) work to materialize each board. Conflict checks are average O(1).

## 8. Backtracking Recognition

| Problem clue | Typical approach |
|---|---|
| Return all subsets | Include/exclude |
| Return all orderings | Permutation with used[] |
| Choose k items | Combination with increasing start |
| Reuse values to reach target | Recurse from current index |
| Constraints invalidate partial choices | Prune immediately |
| Place items with row/column/diagonal restrictions | Constraint sets |

Before coding, define:
- What one recursive call represents.
- The state and its invariant.
- Whether a choice can be reused.
- Whether order matters.
- How duplicates are handled.
- Which mutation must be undone.

## 9. Interval Fundamentals

An interval is commonly represented as [start, end]. Clarify whether endpoints are inclusive and whether touching intervals overlap.

For closed intervals, [1, 3] and [3, 5] overlap at 3. For half-open intervals, [1, 3) and [3, 5) do not overlap.

### Merge overlapping intervals

Sort by start. If the next interval begins at or before the current end, extend the end; otherwise start a new merged interval.

~~~js
function mergeIntervals(intervals) {
  if (intervals.length === 0) return [];

  const sorted = intervals
    .map(([start, end]) => [start, end])
    .sort((a, b) => a[0] - b[0]);

  const merged = [sorted[0]];

  for (let i = 1; i < sorted.length; i++) {
    const [start, end] = sorted[i];
    const last = merged[merged.length - 1];

    if (start <= last[1]) {
      last[1] = Math.max(last[1], end);
    } else {
      merged.push([start, end]);
    }
  }

  return merged;
}

console.log(mergeIntervals([[1, 3], [2, 6], [8, 10], [15, 18]]));
// [[1, 6], [8, 10], [15, 18]]
~~~

Time: O(n log n) for sorting plus O(n) scanning. Space: O(n) for copied input and output.

## 10. Insert an Interval

Assume existing intervals are sorted and non-overlapping. Insert the new interval and merge overlaps in one scan.

~~~js
function insertInterval(intervals, newInterval) {
  const result = [];
  let i = 0;
  let [start, end] = newInterval;

  while (i < intervals.length && intervals[i][1] < start) {
    result.push([...intervals[i]]);
    i++;
  }

  while (i < intervals.length && intervals[i][0] <= end) {
    start = Math.min(start, intervals[i][0]);
    end = Math.max(end, intervals[i][1]);
    i++;
  }

  result.push([start, end]);

  while (i < intervals.length) {
    result.push([...intervals[i]]);
    i++;
  }

  return result;
}

console.log(insertInterval([[1, 2], [5, 7], [8, 10]], [3, 6]));
// [[1, 2], [3, 7], [8, 10]]
~~~

Time: O(n). Space: O(n) for the result. The comparisons treat touching endpoints as overlapping; adjust for half-open intervals.

## 11. Meeting Rooms and Scheduling

### Can a person attend all meetings?

This uses half-open intervals [start, end), so a meeting can start exactly when another ends.

~~~js
function canAttendMeetings(intervals) {
  const sorted = intervals
    .map(([start, end]) => [start, end])
    .sort((a, b) => a[0] - b[0]);

  for (let i = 1; i < sorted.length; i++) {
    if (sorted[i][0] < sorted[i - 1][1]) return false;
  }

  return true;
}
~~~

Time: O(n log n).

### Minimum meeting rooms

Sort start and end times independently. If the next meeting starts before the earliest active meeting ends, another room is needed; otherwise reuse a room.

~~~js
function minMeetingRooms(intervals) {
  if (intervals.length === 0) return 0;

  const starts = intervals.map(([start]) => start).sort((a, b) => a - b);
  const ends = intervals.map(([, end]) => end).sort((a, b) => a - b);

  let startIndex = 0;
  let endIndex = 0;
  let activeRooms = 0;
  let maxRooms = 0;

  while (startIndex < starts.length) {
    if (starts[startIndex] < ends[endIndex]) {
      activeRooms++;
      maxRooms = Math.max(maxRooms, activeRooms);
      startIndex++;
    } else {
      activeRooms--;
      endIndex++;
    }
  }

  return maxRooms;
}

console.log(minMeetingRooms([[0, 30], [5, 10], [15, 20]])); // 2
~~~

Time: O(n log n). Space: O(n).

### Weighted interval scheduling

If every job has a profit and the goal is maximum total profit without overlap, earliest-finish-time greedy is not generally optimal. Sort by end time, binary-search the last compatible job, and use dynamic programming. This connects interval problems to the next chapter.

## 12. Common Interview Questions

1. **What is backtracking?** A search technique that builds candidates incrementally, explores valid choices, and undoes each choice.
2. **What is pruning?** Stopping exploration when a partial candidate cannot lead to a valid solution.
3. **Why copy the path when saving a result?** The path is mutable and changes during later recursion.
4. **Subsets vs permutations?** Subsets care about membership; permutations care about order.
5. **How do you avoid duplicate combinations?** Sort input, skip equal values at the same recursion depth, and use increasing indices.
6. **How do you control reuse?** Recurse with i to allow reuse, or i + 1 to prohibit it.
7. **Why sort intervals before merging?** It ensures overlaps are encountered in start-time order.
8. **Merge vs insert interval?** Merge sorts arbitrary input; insert assumes sorted, non-overlapping intervals.
9. **How do you find minimum meeting rooms?** Track simultaneous active meetings using sorted start/end times or a min heap.
10. **Is greedy always correct for scheduling?** No. Weighted profit scheduling commonly requires DP.

## 13. Senior-Level Scenario Questions

1. An API generates valid feature-flag combinations under compatibility constraints. How would you structure state, pruning, and output limits?
2. A configuration generator has a huge search space. Which constraints can be checked incrementally?
3. Input contains duplicate values but output combinations must be unique. How would you avoid duplicate results?
4. A scheduling service allocates the minimum number of workers to overlapping jobs. Which interval model and algorithm would you use?
5. Meeting intervals arrive continuously. How does the design differ from sorting a static batch?
6. A scheduler maximizes revenue from non-overlapping jobs. Why is earliest-finish-time greedy insufficient?
7. A Node.js endpoint can generate millions of combinations. How would you add limits, cancellation, or streaming without retaining all results?
8. How would you test equal endpoints, zero-duration intervals, empty input, and nested intervals?

## 14. Common Mistakes

- Forgetting to undo mutations after recursion.
- Saving the same mutable path reference multiple times.
- Confusing combinations with permutations.
- Reusing an item when it may be used only once.
- Skipping duplicates at the wrong recursion depth.
- Pruning without proving a branch cannot produce a valid result.
- Assuming backtracking is polynomial because pruning exists.
- Mutating caller-owned intervals unexpectedly.
- Ignoring endpoint semantics.
- Using greedy scheduling for weighted objectives without proving optimality.

## 15. Coding Practice

### Backtracking
1. Generate all subsets.
2. Generate combinations of k numbers from 1 to n.
3. Generate permutations of distinct numbers.
4. Generate unique permutations with duplicates.
5. Combination Sum with reusable candidates.
6. Combination Sum II with each candidate used once.
7. Generate valid parentheses.
8. Solve N-Queens.
9. Find all paths through a grid with blocked cells.

### Intervals
10. Merge overlapping intervals.
11. Insert an interval into a sorted non-overlapping list.
12. Determine whether all meetings can be attended.
13. Find minimum meeting rooms.
14. Remove the minimum intervals to eliminate overlap.
15. Find the maximum number of non-overlapping intervals.
16. Solve weighted interval scheduling using DP.

## 16. Key Takeaways

- Backtracking is choose, explore, and undo.
- State invariants and correct undo logic are critical.
- Subsets, combinations, and permutations traverse choices differently.
- Sorting helps pruning and duplicate elimination.
- Interval problems commonly begin by sorting on start or end.
- Endpoint semantics must be explicit.
- Weighted scheduling often requires DP rather than a simple greedy rule.
