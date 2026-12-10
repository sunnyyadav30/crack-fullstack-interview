# Advanced Chapter 06: Dynamic Programming

## 1. Learning Objectives

- Recognize overlapping subproblems and optimal substructure.
- Define a DP state and recurrence before coding.
- Implement top-down memoization and bottom-up tabulation.
- Optimize space when only previous states are required.
- Solve common one-dimensional, grid, knapsack, and sequence problems.
- Explain why greedy or brute force is insufficient for some problems.

All examples use JavaScript on Node.js. No external package is required.

## 2. What Is Dynamic Programming?

Dynamic Programming (DP) solves a problem by breaking it into smaller subproblems and reusing their results.

Two important properties:
- **Overlapping subproblems:** the same smaller problem is reached multiple times.
- **Optimal substructure:** an optimal solution can be built from optimal solutions to smaller states.

Define every DP solution using four parts:

1. **State:** what does dp[i] or dp[i][j] represent?
2. **Transition:** how is a state calculated from smaller states?
3. **Base cases:** what are the smallest known answers?
4. **Evaluation order:** in what order can dependencies be computed?

Define the state in plain English before coding. Many DP bugs come from an unclear state or incorrect transition.

## 3. Memoization vs Tabulation

### Top-down: memoization

Start with recursion and cache results so each state is computed once.

~~~js
function fib(n, memo = new Map()) {
  if (n <= 1) return n;
  if (memo.has(n)) return memo.get(n);

  const answer = fib(n - 1, memo) + fib(n - 2, memo);
  memo.set(n, answer);
  return answer;
}
~~~

Without memoization, this recursion takes O(2^n) time. With memoization, there are n states and O(1) work per state: O(n) time and O(n) cache/stack space.

### Bottom-up: tabulation

Compute smaller states first, then build larger states.

~~~js
function fibTabulated(n) {
  if (n <= 1) return n;

  const dp = Array(n + 1).fill(0);
  dp[1] = 1;

  for (let i = 2; i <= n; i++) {
    dp[i] = dp[i - 1] + dp[i - 2];
  }

  return dp[n];
}
~~~

### Space-optimized Fibonacci

~~~js
function fibOptimized(n) {
  if (n <= 1) return n;

  let prev2 = 0;
  let prev1 = 1;

  for (let i = 2; i <= n; i++) {
    const current = prev1 + prev2;
    prev2 = prev1;
    prev1 = current;
  }

  return prev1;
}
~~~

Time: O(n). Auxiliary space: O(1).

## 4. Climbing Stairs

You can climb 1 or 2 steps at a time. How many distinct ways reach step n?

**State:** dp[i] = number of ways to reach step i.  
**Transition:** dp[i] = dp[i - 1] + dp[i - 2].  
**Base cases:** dp[0] = 1 and dp[1] = 1.

~~~js
function climbStairs(n) {
  if (n < 0) return 0;

  let oneStepBefore = 1;
  let twoStepsBefore = 1;

  for (let step = 2; step <= n; step++) {
    const current = oneStepBefore + twoStepsBefore;
    twoStepsBefore = oneStepBefore;
    oneStepBefore = current;
  }

  return oneStepBefore;
}

console.log(climbStairs(4)); // 5
~~~

Time: O(n). Space: O(1).

## 5. House Robber

Each house has some money. Adjacent houses cannot both be robbed.

**State:** dp[i] = maximum amount from the first i houses.  
For each house, either skip it (keep dp[i - 1]) or rob it (add its value to dp[i - 2]).

~~~js
function rob(nums) {
  let twoBack = 0;
  let oneBack = 0;

  for (const money of nums) {
    const current = Math.max(oneBack, twoBack + money);
    twoBack = oneBack;
    oneBack = current;
  }

  return oneBack;
}

console.log(rob([2, 7, 9, 3, 1])); // 12
~~~

Time: O(n). Space: O(1). This assumes choosing no house is allowed and values are non-negative.

## 6. Maximum Subarray (Kadane's Algorithm)

Find the contiguous subarray with the largest sum.

**State:** bestEndingHere = maximum sum of a subarray that must end at the current index.

At each value, start a new subarray or extend the previous one.

~~~js
function maxSubArray(nums) {
  if (nums.length === 0) {
    throw new Error("Input must contain at least one number");
  }

  let bestEndingHere = nums[0];
  let bestOverall = nums[0];

  for (let i = 1; i < nums.length; i++) {
    bestEndingHere = Math.max(nums[i], bestEndingHere + nums[i]);
    bestOverall = Math.max(bestOverall, bestEndingHere);
  }

  return bestOverall;
}

console.log(maxSubArray([-2, 1, -3, 4, -1, 2, 1, -5, 4])); // 6
~~~

Time: O(n). Space: O(1). Initialize from the first value, not zero, because the required subarray may contain only negative values.

## 7. Coin Change

Given positive coin denominations and an amount, return the minimum number of coins. Return -1 if impossible. Each denomination can be reused.

**State:** dp[a] = minimum coins needed to make amount a.  
**Transition:** for each coin c <= a, consider dp[a - c] + 1.  
**Base:** dp[0] = 0; other states start at Infinity.

~~~js
function coinChange(coins, amount) {
  const dp = Array(amount + 1).fill(Infinity);
  dp[0] = 0;

  for (let current = 1; current <= amount; current++) {
    for (const coin of coins) {
      if (coin <= current && dp[current - coin] !== Infinity) {
        dp[current] = Math.min(dp[current], dp[current - coin] + 1);
      }
    }
  }

  return dp[amount] === Infinity ? -1 : dp[amount];
}

console.log(coinChange([1, 2, 5], 11)); // 3
~~~

Time: O(amount * numberOfCoins). Space: O(amount). Validate that denominations are positive integers.

## 8. 0/1 Knapsack

Each item has a weight and value. Maximize value without exceeding capacity. Each item can be selected at most once.

**State:** dp[c] = best value achievable with capacity c after processing the items seen so far.

Iterate capacities downward so the current item cannot be reused during the same iteration.

~~~js
function knapsack(weights, values, capacity) {
  const dp = Array(capacity + 1).fill(0);

  for (let i = 0; i < weights.length; i++) {
    const weight = weights[i];
    const value = values[i];

    for (let c = capacity; c >= weight; c--) {
      dp[c] = Math.max(dp[c], dp[c - weight] + value);
    }
  }

  return dp[capacity];
}

console.log(knapsack([2, 3, 4], [4, 5, 6], 5)); // 9
~~~

Time: O(numberOfItems * capacity). Space: O(capacity).

Key distinction:
- 0/1 knapsack: iterate capacity downward (item used at most once).
- Unbounded knapsack: iterate capacity upward (item may be reused).

This implementation assumes non-negative capacity and positive item weights.

## 9. Grid DP: Unique Paths

A robot starts at the top-left of an m x n grid and moves only right or down.

**State:** dp[r][c] = number of ways to reach cell (r, c).  
**Transition:** paths come from above or from the left.

~~~js
function uniquePaths(m, n) {
  if (m <= 0 || n <= 0) return 0;

  const dp = Array(n).fill(1);

  for (let row = 1; row < m; row++) {
    for (let col = 1; col < n; col++) {
      dp[col] += dp[col - 1];
    }
  }

  return dp[n - 1];
}

console.log(uniquePaths(3, 7)); // 28
~~~

Time: O(m * n). Space: O(n).

### Grid with obstacles

~~~js
function uniquePathsWithObstacles(grid) {
  const rows = grid.length;
  const cols = grid[0]?.length ?? 0;
  if (rows === 0 || cols === 0) return 0;

  const dp = Array(cols).fill(0);
  dp[0] = grid[0][0] === 1 ? 0 : 1;

  for (let row = 0; row < rows; row++) {
    for (let col = 0; col < cols; col++) {
      if (grid[row][col] === 1) {
        dp[col] = 0;
      } else if (col > 0) {
        dp[col] += dp[col - 1];
      }
    }
  }

  return dp[cols - 1];
}
~~~

Time: O(m * n). Space: O(n). Assumes a non-empty rectangular grid and 1 means obstacle.

## 10. Longest Increasing Subsequence (LIS)

Find the length of the longest strictly increasing subsequence. Elements need not be contiguous.

### O(n²) DP

**State:** dp[i] = length of the longest increasing subsequence ending at index i.

~~~js
function lengthOfLISQuadratic(nums) {
  if (nums.length === 0) return 0;

  const dp = Array(nums.length).fill(1);
  let answer = 1;

  for (let i = 0; i < nums.length; i++) {
    for (let j = 0; j < i; j++) {
      if (nums[j] < nums[i]) {
        dp[i] = Math.max(dp[i], dp[j] + 1);
      }
    }
    answer = Math.max(answer, dp[i]);
  }

  return answer;
}
~~~

Time: O(n²). Space: O(n).

### O(n log n) optimization

Maintain tails[i] as the smallest possible ending value of an increasing subsequence of length i + 1. Binary-search the first tail >= current value.

~~~js
function lengthOfLIS(nums) {
  const tails = [];

  for (const value of nums) {
    let left = 0;
    let right = tails.length;

    while (left < right) {
      const mid = left + Math.floor((right - left) / 2);
      if (tails[mid] < value) left = mid + 1;
      else right = mid;
    }

    tails[left] = value;
  }

  return tails.length;
}

console.log(lengthOfLIS([10, 9, 2, 5, 3, 7, 101, 18])); // 4
~~~

Time: O(n log n). Space: O(n). The tails array is not necessarily an actual subsequence; its length gives the LIS length.

## 11. Recognizing DP in Interviews

DP is likely when:
- The problem asks for a maximum, minimum, count, or feasibility result.
- Decisions at one position affect later choices.
- A recursive solution repeats the same parameter combinations.
- The problem can be described using a manageable set of state variables.

Ask:
1. What information from the past is needed to solve the remaining problem?
2. Can different paths reach the same state?
3. What are the smallest states?
4. What choices are available from a state?
5. Does the transition move toward already-computed states?

Not every optimization problem is DP. Check whether a greedy rule can be proven correct or a simpler data structure solves the task.

## 12. Common DP Families

| Family | Typical state | Examples |
|---|---|---|
| Linear / 1D | Index or prefix length | Climbing Stairs, House Robber |
| Subarray | Best result ending at i | Maximum Subarray |
| Knapsack | Item index and remaining capacity | 0/1 Knapsack, Coin Change |
| Grid | Row and column | Unique Paths |
| Subsequences | Index and prior choice | LIS |
| Interval DP | Left and right boundaries | Matrix Chain Multiplication |
| String DP | Prefixes of two strings | Edit Distance, LCS |

Optimize space only after the recurrence is correct. If a state depends only on the previous row, a single row may be sufficient.

## 13. Common Interview Questions

1. **What is dynamic programming?** Solve overlapping subproblems once and reuse their results.
2. **What are overlapping subproblems?** The same state is reached repeatedly in naive recursion.
3. **What is optimal substructure?** An optimal solution can be formed from optimal solutions to smaller subproblems.
4. **Memoization vs tabulation?** Top-down recursion with caching vs bottom-up evaluation.
5. **How do you define a state?** State precisely what the stored value represents, including the input prefix and constraints.
6. **Why does 0/1 knapsack iterate capacity downward?** To prevent reusing the current item in the same iteration.
7. **Why can space be optimized?** A state may depend on only a limited set of previous states.
8. **Is every recursive problem DP?** No. DP requires reusable overlapping subproblems.
9. **Why can greedy fail where DP works?** A locally best choice may block a better global combination.
10. **Subsequence vs subarray?** A subarray is contiguous; a subsequence preserves order but may skip elements.

## 14. Senior-Level Scenario Questions

1. An API calculates the cheapest sequence of operations to transform a record. How would you identify a DP state and bound the state space?
2. A pricing engine has a capacity constraint and one-time offers. Why is 0/1 knapsack relevant, and how would you handle large capacities?
3. A workflow chooses between two actions at each step, but adjacent steps cannot both choose the expensive action. How would you model the state?
4. A service computes a large DP table and causes memory pressure. Which dimensions can be removed, and how would you prove it safe?
5. A recursive memoized solution overflows the Node.js call stack. How would you convert it to iterative tabulation?
6. A problem asks for the number of ways rather than the best score. What changes in the recurrence, and what numeric overflow risks exist?
7. Your DP state includes user ID, time window, and remaining budget. How would you estimate state count and avoid an unbounded cache?
8. A greedy implementation passes examples. How would you construct counterexamples and decide whether DP is required?

## 15. Common Mistakes

- Coding before defining what each state means.
- Missing base cases or using inconsistent indexing.
- Using a transition that refers to a state not yet computed.
- Confusing subsequence with contiguous subarray.
- Iterating knapsack capacity in the wrong direction.
- Returning zero when a non-empty selection is required.
- Assuming memoization is efficient even when the number of states is huge.
- Forgetting recursion stack space in top-down complexity.
- Using JavaScript Number for exact counts above Number.MAX_SAFE_INTEGER; use BigInt when appropriate.
- Applying a greedy choice without proving it is safe.

## 16. Coding Practice

### Core DP
1. Fibonacci using memoization, tabulation, and O(1) space.
2. Climbing Stairs.
3. Min Cost Climbing Stairs.
4. House Robber.
5. House Robber II (circular houses).
6. Maximum Subarray.

### Knapsack and decision DP
7. Coin Change (minimum number of coins).
8. Coin Change II (number of combinations).
9. 0/1 Knapsack.
10. Partition Equal Subset Sum.
11. Target Sum.

### Grid and sequence DP
12. Unique Paths.
13. Unique Paths with Obstacles.
14. Minimum Path Sum.
15. Longest Increasing Subsequence.
16. Longest Common Subsequence.
17. Edit Distance.

### Advanced follow-ups
18. Word Break.
19. Decode Ways.
20. Maximum Product Subarray.
21. Weighted Interval Scheduling.
22. Longest Palindromic Subsequence.

## 17. Key Takeaways

- Define the state in plain English before coding.
- Every DP solution needs a state, transition, base cases, and evaluation order.
- Memoization is top-down; tabulation is bottom-up.
- Optimize space only after validating the recurrence.
- Learn the common 1D, knapsack, grid, and subsequence patterns.
- DP is useful when choices interact across overlapping subproblems; it is not the default for every optimization problem.
