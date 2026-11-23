# Dynamic Programming

> 🎯 **Dynamic Programming (DP)** — An optimization technique over plain recursion that stores and reuses solutions to overlapping subproblems, transforming exponential-time algorithms into polynomial-time ones.

> ### 🎯 Interview Relevance Guide — Theory Sections
>
> #### 🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**LCS and Variations**](#4-longest-common-subsequence) | Foundation for many string DP problems; directly asked in interviews |  
> | [**Edit Distance**](#9-edit-distance) | Classic FAANG interview problem; teaches 3-choice DP |  
> | [**LIS (both O(n²) and O(n log n))**](#5-longest-increasing-subsequence-lis) | Very frequently asked; binary search variant is a must |  
> | [**0-1 Knapsack**](#6a-0-1-knapsack) | The canonical DP problem; many problems reduce to it |  
> | [**Coin Change (Count + Min)**](#knap-coin-change-count) | Covers both counting and optimization DP patterns |  
> | [**Subset Sum**](#knap-count-subsets-sum) | Direct interview question; foundation for partition problems |  
> | [**Tree DP (Diameter · Max Path Sum)**](#8-dp-on-trees) | LC 124 & 543 are FAANG favorites; the through-node vs upward-contribution template is highly reusable |
>
> #### ⭐ Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**Memoization and Tabulation**](#1-introduction-to-dynamic-programming) | Understand the two DP paradigms; implementation is straightforward |  
> | [**Maximum Sum No Two Consecutive**](#11-maximum-sum-with-no-two-consecutive-elements) | Classic House Robber pattern; simple but common |  
> | [**MCM & Partition DP**](#7-mcm) | The interval/partition DP template; unlocks Burst Balloons, Palindrome Partitioning, Egg Drop |  
> | [**Egg Dropping Puzzle**](#mcm-egg-dropping) | Minimax DP pattern; occasionally asked in top-tier interviews |  
> | [**Optimal Game Strategy**](#25-optimal-strategy-for-a-game) | Interval DP with game theory; interesting but less common |  
> | [**Allocate Minimum Pages**](#27-allocate-minimum-pages) | Good for understanding partition optimization |
>
> #### 🔵 Safe to Skip (Low Interview Value)
>
> | Section | Why |  
> |:---|:---|  
> | **Count BSTs / Catalan Numbers** | Niche mathematical pattern; rarely asked directly |  
> | **Rod Cutting / Maximum Cuts** | Conceptually simple; unbounded knapsack variant |  
> | **Palindrome Partitioning** | MCM variant; understanding MCM is sufficient |
>
> 💡 **~70% of the theory is interview-relevant.** Focus on LCS, LIS, Knapsack, MCM, Coin Change, Edit Distance, and Tree DP — these patterns cover the majority of DP interview questions. Your time is better spent on the **problem sections** that follow.

---

📑 **Table of Contents**

#### 📚 Theory
- [1. Introduction to Dynamic Programming ⚡](#1-introduction-to-dynamic-programming)
- [2. Memoization (Top-Down DP) ⚡](#2-memoization-top-down-dp)
- [3. Tabulation (Bottom-Up DP) ⚡](#3-tabulation-bottom-up-dp)

#### 🟢 Subsequence DP
- [4. Longest Common Subsequence 🔥🔥](#4-longest-common-subsequence)
  - [Recursive Solution 🔥](#recursive-solution-)
  - [Memoization 🔥](#memoization-)
  - [Tabulation 🔥🔥](#tabulation-)
  - [Variations of LCS 🔥🔥](#variations-of-lcs-)
    - [1. Longest Common Substring 🔥🔥](#longest-common-substring)
    - [2. Longest Palindromic Subsequence 🔥🔥](#longest-palindromic-subsequence)
    - [3. Min Insertions & Deletions (S1 → S2) 🔥🔥](#min-insertions-and-deletions)
    - [4. Min Insertions to Make Palindrome 🔥🔥](#minimum-insertions-to-make-palindrome)
    - [5. Min Deletions to Make Palindrome 🔥](#minimum-deletions-to-make-palindrome)
    - [6. Shortest Common Supersequence 🔥](#shortest-common-supersequence)
    - [7. Longest Repeating Subsequence 🔥](#longest-repeating-subsequence)
    - [8. Uncrossed Lines — LC 1035 🔥](#uncrossed-lines)
    - [9. Space-Optimized LCS 🔥](#space-optimized-lcs)
    - [10. Sequence Pattern Matching ⚡](#sequence-pattern-matching)
    - [11. Printing the LCS ⚡](#printing-the-lcs)
    - [12. Diff Utility ⚡](#diff-utility)
- [5. Longest Increasing Subsequence (LIS) 🔥🔥](#5-longest-increasing-subsequence-lis)
  - [O(n log n) Binary Search Solution 🔥🔥](#on-log-n-binary-search-solution-)
  - [Variations of LIS 🔥](#variations-of-lis-)
    - [1. Minimum Deletions to Make Array Sorted 🔥](#lis-min-deletions-sorted)
    - [2. Maximum Sum Increasing Subsequence (MSIS) 🔥](#lis-msis)
    - [3. Longest Bitonic Subsequence 🔥🔥](#lis-bitonic)
    - [4. Building Bridges Problem 🔥](#lis-building-bridges)
    - [5. Minimum Operations to Make a Subsequence 🔥](#lis-min-ops-subsequence)

#### 🔵 Knapsack & Subset Problems
- [6. 0-1 Knapsack & Subset Family 🔥🔥](#6-knapsack)
  - [📖 Intro — Types & Identification](#knapsack-intro)
  - [🧠 Knapsack Master Template — Two Knobs](#knapsack-master-template)
  - [6.a 0-1 Knapsack (Core) 🔥🔥](#6a-0-1-knapsack)
  - [6.b Knapsack Family — Variations 🔥🔥](#6b-knapsack-variations)
    - [1. Subset Sum — Boolean 🔥🔥](#knap-subset-sum)
    - [2. Equal Sum Partition 🔥](#knap-equal-partition)
    - [3. Count Subsets with a Given Sum 🔥🔥](#knap-count-subsets-sum)
    - [4. Minimum Subset Sum Difference 🔥](#knap-min-subset-diff)
    - [5. Count Subsets with a Given Difference 🔥](#knap-count-subsets-diff)
    - [6. Target Sum 🔥](#knap-target-sum)
    - [7. Unbounded Knapsack 🔥🔥](#knap-unbounded)
    - [8. Coin Change — Count Ways 🔥🔥](#knap-coin-change-count)
    - [9. Coin Change — Min Coins 🔥🔥](#knap-coin-change-min)
    - [10. Rod Cutting — Price-Based 🔥🔥](#knap-rod-cutting)
    - [11. Maximum Cuts in a Rod 💤](#knap-max-cuts-rod)
    - [12. Perfect Squares 🔥](#knap-perfect-squares)

#### 🟣 MCM & Partition DP
- [7. Matrix Chain Multiplication (MCM) & Partition DP 🔥🔥](#7-mcm)
  - [📖 Intro — The MCM Interval Template](#mcm-intro)
  - [7.a Matrix Chain Multiplication (Core) 🔥🔥](#7a-mcm-core)
  - [7.b MCM Family — Variations 🔥🔥](#7b-mcm-variations)
    - [1. Palindrome Partitioning — Min Cuts 🔥🔥](#mcm-palindrome-partition)
    - [2. Boolean Parenthesization 🔥🔥](#mcm-boolean-parenthesization)
    - [3. Scrambled String 🔥](#mcm-scrambled-string)
    - [4. Burst Balloons — LC 312 🔥](#mcm-burst-balloons)
    - [5. Egg Dropping Puzzle 🔥🔥](#mcm-egg-dropping)

#### 🌳 Tree DP
- [8. DP on Trees 🔥🔥](#8-dp-on-trees)
  - [📖 Intro — Identification & General Syntax](#tree-dp-intro)
  - [8.a Diameter of a Binary Tree 🔥🔥](#8a-tree-diameter)
  - [8.b Maximum Path Sum — Any Node to Any Node 🔥🔥](#8b-tree-max-path-any)
  - [8.c Maximum Path Sum — Leaf to Leaf 🔥](#8c-tree-max-path-leaf)

#### 🟠 String-Matching DP
- [9. Edit Distance 🔥🔥](#9-edit-distance)
  - [Recursive Solution 🔥](#recursive-solution--1)
  - [DP Tabulation Solution 🔥🔥](#dp-tabulation-solution-)
- [10. Regular Expression Matching — LC 10 🔥](#regular-expression-matching--lc-10-)

#### 🟡 1D Linear & Sequence DP
- [11. Maximum Sum with No Two Consecutive Elements ⚡](#11-maximum-sum-with-no-two-consecutive-elements)
- [12. Minimum Jumps to Reach End ⚡](#12-minimum-jumps-to-reach-end)
- [13. 1D Linear DP Patterns 🔥🔥](#13-1d-linear-dp-patterns)
  - [14. Climbing Stairs 🔥🔥](#14-climbing-stairs)
  - [15. Min Cost Climbing Stairs 🔥](#15-min-cost-climbing-stairs)
  - [16. House Robber II 🔥🔥](#16-house-robber-ii)
  - [17. Unique Paths 🔥🔥](#17-unique-paths)
  - [18. Decode Ways 🔥](#18-decode-ways)
  - [19. Word Break 🔥](#19-word-break)
  - [20. Maximum Product Subarray 🔥🔥](#20-max-product-subarray)
  - [21. Combination Sum IV 🔥](#21-combination-sum-iv)
  - [22. Best Time to Buy/Sell with Cooldown 🔥](#22-best-time-cooldown)
  - [23. Palindromic Substrings 🔥](#23-palindromic-substrings)
  - [24. Maximal Square — LC 221 🔥](#24-maximal-square)

#### 🔴 Interval & Game DP
- [25. Optimal Strategy for a Game ⚡](#25-optimal-strategy-for-a-game)
- [26. Count BSTs with N Keys (Catalan Numbers) 💤](#26-count-bsts-with-n-keys-catalan-numbers)
- [27. Allocate Minimum Pages ⚡](#27-allocate-minimum-pages)

> ⚠️ **FAANG / Product-Based Interview Note:** Count BSTs, Rod Cutting, Scrambled String, and Palindrome Partitioning are **low relevance** for FAANG interviews. **Skip or skim** these — focus on LCS, LIS, Knapsack, MCM, Coin Change, and Tree DP instead.

#### 📚 Reference

---

## 📚 Foundations — Theory ⚡

> 🧩 **Pattern:** every DP problem rests on **overlapping subproblems** + **optimal substructure**. Two ways to cache results: **memoization** (top-down recursion + memo) and **tabulation** (bottom-up table).

---

<a id="1-introduction-to-dynamic-programming"></a>
## 1. Introduction to Dynamic Programming ⚡

Dynamic Programming is an **optimization over plain recursion**. In plain recursion, a problem of input size `n` is broken into subproblems (of size `n-1`, `n-2`, `n/2`, etc.), which are solved recursively. The solutions of subproblems are combined to compute the main problem's answer.

The key observation is: **if the same subproblems are solved repeatedly**, their solutions can be stored and reused instead of recomputed. This is the central idea of DP — **reuse solutions of overlapping subproblems**.

> 🔑 **Key Insight:** DP applies when a problem has **overlapping subproblems** (same subproblem appears multiple times in the recursion tree). Without overlapping subproblems, DP provides no benefit over plain recursion.

There are two ways to implement DP:

| Approach | Also Called | Direction | Description |
|:---|:---|:---|:---|
| **Memoization** | Top-Down | Main problem -> subproblems | Modify recursion to cache results |
| **Tabulation** | Bottom-Up | Base cases -> main problem | Build a table iteratively |

<details>
<summary><b>🤔 Doubt: How to remember Memoization vs Tabulation — and is "memoization is always recursive, tabulation is always iterative" true?</b></summary>

**How to remember the words** — anchor each to its literal English root:

| Term | Root word | Mental image | Direction |
|:---|:---|:---|:---|
| **Memo**ization | "memo" = a **note** you jot to yourself | Solve the problem the natural way (big → small), and scribble a *memo* of each answer so you never redo it | **Top-down** |
| **Tabul**ation | "table" = a grid you **fill in** | Build a *table* from the smallest cases upward, row by row, until you reach the answer | **Bottom-up** |

- **Memo** → "I already wrote that down, don't recompute" → lazy, fills cache **on demand**.
- **Table** → "fill every cell in order" → eager, fills **everything** whether needed or not.

**Is the statement true?** *"Memoization will always be recursive (main problem → subproblem), whereas tabulation will always be iterative."*

The real defining axis is **NOT** recursion vs iteration — it's **direction (top-down vs bottom-up)**. Recursion/iteration is a *consequence* of the direction, not the definition.

- **Tabulation = always iterative ✅** — solidly true. Filling a table bottom-up means loops, by definition. There's no recursive tabulation.
- **Memoization = always recursive ⚠️** — true in ~99% of cases and **safe to say in an interview**, but technically it's "top-down," which *usually* implies recursion. Edge case: you can simulate top-down with an **explicit stack** (manual recursion) to dodge stack-overflow on deep inputs — that's iterative code but still memoization conceptually. So "memoization is top-down with caching" is the precise statement; "always recursive" is the practical one.

**Cleaner interview phrasing:** Memoization is **top-down** — start at the main problem, recurse into subproblems, cache results. Tabulation is **bottom-up** — start from base cases, iteratively fill a table. Memoization only computes subproblems it actually needs (**lazy**); tabulation computes all of them (**eager**).

> 💡 That **lazy vs eager** point is the genuinely useful takeaway the original framing misses — memoization can be **faster when the state space is sparse** (many subproblems never get touched), while tabulation often wins on **constant factors and space optimization** (you can drop old rows).

---

</details>
<br/>

### Applications of Dynamic Programming

DP powers solutions to many real-world and computer science problems:

- 🔗 **Bellman-Ford Algorithm** — Finds shortest path from a source to all destinations; used in network routing
- 🌐 **Floyd-Warshall Algorithm** — Finds shortest path between every pair of vertices in a graph
- 📂 **Diff Utility** — Compares two files to find differences (used in Git and version control systems); based on the Longest Common Subsequence (LCS) problem
- 🔍 **Search Closest Words** — Given a dictionary, finds the word closest to a mistyped query; based on the Edit Distance problem
- 💰 **Resource Allocation** — Optimal decision-making under budget constraints (0/1 Knapsack problem)

<img src="img/dp_taxonomy.png" alt="DP Problem Classification Taxonomy" width="550">

> 📝 **Note:** The name "Dynamic Programming" has no special significance — it is not related to dynamic memory allocation or any other use of the word "dynamic." It is simply a name coined by Richard Bellman.

---

<a id="2-memoization-top-down-dp"></a>
## 2. Memoization (Top-Down DP) ⚡

Memoization works by modifying an existing recursive solution. The idea is to store the result of each subproblem the first time it is computed, and simply look it up on subsequent calls.

### Fibonacci — Recursive Solution

The **nth Fibonacci number** problem illustrates memoization perfectly. The Fibonacci sequence is: `0, 1, 1, 2, 3, 5, 8, 13, ...` where each number is the sum of the previous two.

**Recurrence:**
- `fib(0) = 0` (base case)
- `fib(1) = 1` (base case)
- `fib(n) = fib(n-1) + fib(n-2)` for `n >= 2`

The naive recursive solution:

```java
public class Test {
    static int fib(int n) {
        if (n == 0 || n == 1)
            return n;
        return fib(n - 1) + fib(n - 2);
    }

    public static void main(String[] args) {
        System.out.println(fib(5)); // Output: 5
    }
}
```

**⚡ Time Complexity:** O(2^n) — exponential (exact: golden ratio^n)  
**💾 Auxiliary Space:** O(n) — recursion stack depth

### Recursion Tree for fib(5)

```
                    fib(5)
                  /        \
             fib(4)        fib(3)
            /      \       /     \
        fib(3)   fib(2)  fib(2) fib(1)
        /   \    /   \    /   \
   fib(2) fib(1) fib(1) fib(0) fib(1) fib(0)
   /   \
fib(1) fib(0)
```

> ⚠️ **Warning:** Notice `fib(3)` is computed **2 times**, `fib(2)` is computed **3 times**. For `n=100`, the subtree for `fib(98)` (a massive computation) would be repeated twice. This redundancy causes exponential time.

<img src="img/dp_fib_memo_vs_naive.png" alt="Fibonacci Memoization vs Naive Recursion Tree" width="600">

### Fibonacci — Memoization Solution

The fix: create a **memo array** initialized with a sentinel value (`-1`), and before computing any subproblem, check if the result already exists.

```java
public class Test {
    static int[] memo;

    static int fib(int n) {
        if (memo[n] != -1)
            return memo[n];

        int result;
        if (n == 0 || n == 1)
            result = n;
        else
            result = fib(n - 1) + fib(n - 2);

        memo[n] = result;
        return memo[n];
    }

    public static void main(String[] args) {
        int n = 5;
        memo = new int[n + 1];
        java.util.Arrays.fill(memo, -1);
        System.out.println(fib(n)); // Output: 5
    }
}
```

**⚡ Time Complexity:** O(n) — each subproblem solved exactly once  
**💾 Auxiliary Space:** O(n) — memo array + recursion stack

### Dry-Run: Memoization for fib(5)

| Call | memo[] | Action |
|:---|:---|:---|
| Initial | [-1, -1, -1, -1, -1, -1] | All initialized to -1 |
| fib(5) | [-1, -1, -1, -1, -1, -1] | Not computed, recurse left |
| fib(4) | [-1, -1, -1, -1, -1, -1] | Not computed, recurse left |
| fib(3) | [-1, -1, -1, -1, -1, -1] | Not computed, recurse left |
| fib(2) | [-1, -1, -1, -1, -1, -1] | Not computed, recurse left |
| fib(1) | [-1, `🟢1`, -1, -1, -1, -1] | Base case: memo[1] = 1 |
| fib(0) | [`🟢0`, 1, -1, -1, -1, -1] | Base case: memo[0] = 0 |
| fib(2) returns | [0, 1, `🟢1`, -1, -1, -1] | memo[2] = 0 + 1 = 1 |
| fib(1) lookup | [0, 1, 1, -1, -1, -1] | Already computed! Return 1 |
| fib(3) returns | [0, 1, 1, `🟢2`, -1, -1] | memo[3] = 1 + 1 = 2 |
| fib(2) lookup | [0, 1, 1, 2, -1, -1] | Already computed! Return 1 |
| fib(4) returns | [0, 1, 1, 2, `🟢3`, -1] | memo[4] = 2 + 1 = 3 |
| fib(3) lookup | [0, 1, 1, 2, 3, -1] | Already computed! Return 2 |
| fib(5) returns | [0, 1, 1, 2, 3, `🟢5`] | memo[5] = 3 + 2 = 5 |

Total function calls: `2n - 1 = 9` (compared to 15 in naive recursion for n=5).

### Rules for Building a Memo Array

1. 📐 **Number of dimensions** = number of parameters that change in recursive calls
   - One changing parameter (like `n` in Fibonacci) -> 1D array
   - Two changing parameters (like `m, n` in LCS) -> 2D array
2. 📏 **Size of each dimension** = range of that parameter (max - min + 1)
   - Parameter goes from `0` to `n` -> size is `n + 1`
3. 🏷️ **Initialization value** = a value that **cannot** be a valid answer
   - For lengths/counts (always non-negative): use `-1`

> ⚠️ **The `-1` sentinel has a precondition — state it before you use it.** Encoding "not
> computed" as a *value* only works when that value can never be a legal answer. It is safe for
> LCS-family problems because their answers are lengths and counts, so `-1` is out of range. It
> **breaks** for any DP whose subproblem answer can be an arbitrary integer — max-subarray sums,
> profit/loss values, anything that may legitimately be `-1` or `0`. Reaching for
> `Integer.MIN_VALUE` does not fix it either: if every `int` is a legal answer, `MIN_VALUE` is one
> too. When the answer's range is unbounded, switch from a value sentinel to a **presence check**:
>
> | Approach | "Not computed" is… |
> |:---|:---|
> | `Integer[] memo` | `null` |
> | `int[] memo` + `boolean[] computed` | `computed[i] == false` |
> | `HashMap<Key, Integer>` | `!map.containsKey(k)` |
>
> Naming this precondition unprompted is a strong signal in an interview — it shows you picked the
> sentinel deliberately rather than copying `Arrays.fill(memo, -1)` out of habit.

> 🔑 **Key Insight:** The hardest part of DP is **writing the recursive solution with overlapping subproblems**. Once you have that, converting to memoization is mechanical: create a memo array, check before computing, store after computing.

---

<a id="3-tabulation-bottom-up-dp"></a>
## 3. Tabulation (Bottom-Up DP) ⚡

Tabulation avoids recursion entirely. Instead of starting from the main problem and recursing down, it builds a table starting from the **base cases** and fills entries bottom-up until the desired answer is reached.

### Fibonacci — Tabulation Solution

```java
public class Test {
    static int fib(int n) {
        int[] dp = new int[n + 1];
        dp[0] = 0;
        dp[1] = 1;

        for (int i = 2; i <= n; i++)
            dp[i] = dp[i - 1] + dp[i - 2];

        return dp[n];
    }

    public static void main(String[] args) {
        System.out.println(fib(5)); // Output: 5
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(n)

### Dry-Run: Tabulation for fib(5)

| i | dp[0] | dp[1] | dp[2] | dp[3] | dp[4] | dp[5] | Computation |
|:---|:---|:---|:---|:---|:---|:---|:---|
| init | 0 | 1 | - | - | - | - | Base cases filled |
| 2 | 0 | 1 | **1** | - | - | - | dp[1] + dp[0] = 1 + 0 |
| 3 | 0 | 1 | 1 | **2** | - | - | dp[2] + dp[1] = 1 + 1 |
| 4 | 0 | 1 | 1 | 2 | **3** | - | dp[3] + dp[2] = 2 + 1 |
| 5 | 0 | 1 | 1 | 2 | 3 | **5** | dp[4] + dp[3] = 3 + 2 |

Result: `dp[5] = 5`

> ⚠️ **Warning:** When filling a tabulation table, ensure that **all dependencies are already computed** before filling a cell. For Fibonacci, `dp[i]` depends on `dp[i-1]` and `dp[i-2]`, which are always available when filling left to right. For some problems (like Optimal Strategy for a Game), the table must be filled in a **diagonal** manner because dependencies are not simply left-to-right or top-to-bottom.

> 📝 **Note:** Finding the nth Fibonacci number can actually be done in O(log n) time using matrix exponentiation (a divide-and-conquer approach). DP is not the optimal solution for Fibonacci — it is used here only as a teaching example.

### Memoization vs Tabulation

| Aspect | Memoization (Top-Down) | Tabulation (Bottom-Up) |
|:---|:---|:---|
| **Implementation** | Easy — modify existing recursion | Can be tricky for complex dependency patterns |
| **Approach** | Starts from main problem, recurses to subproblems | Starts from base cases, builds up to main problem |
| **Recursion** | Uses recursion (function call overhead) | No recursion (iterative loops) |
| **Speed** | Slower due to recursive call overhead | Typically faster (pure iteration) |
| **Subproblems solved** | Only those reachable from main problem | All subproblems in the table |
| **When to prefer** | When not all subproblems need to be solved | When all subproblems are needed, and speed matters |

<img src="img/dp_memo_vs_tab_comparison.png" alt="Memoization vs Tabulation Comparison" width="650">

> 💡 **Tip:** In practice, most DP problems are first solved recursively, then overlapping subproblems are identified. Memoization is usually written first (since it is a direct modification of the recursion), and tabulation is written afterward for performance.

---

## 🟢 Subsequence DP 🔥🔥

> 🧩 **Pattern:** find an optimal subsequence within or between sequences. **LCS** (two strings) and **LIS** (one array) are the two parent templates; most string-subsequence DP reduces to one of them.

---

<a id="4-longest-common-subsequence"></a>
## 4. Longest Common Subsequence 🔥🔥

> 🎥 **Watch Video:** [LCS — Introduction](https://www.youtube.com/watch?v=4dMlCZTONj8)  
> 🎥 **Watch Video:** [LCS — Recursive](https://www.youtube.com/watch?v=4Urd0a0BNng)  
> 🎥 **Watch Video:** [LCS — Memoization](https://www.youtube.com/watch?v=g_hIx4yn9zg)  
> 🎥 **Watch Video:** [LCS — Top-Down DP](https://www.youtube.com/watch?v=hR3s9rGlMTU)

> 🔗 **Practice:** [LeetCode 1143 — Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) 🔥🔥 | [GFG — LCS](https://www.geeksforgeeks.org/problems/longest-common-subsequence-1587115620/1)

### What is a Subsequence?

A **subsequence** of a string is obtained by picking **0 or more characters** from it, maintaining their **original order** (but they need not be contiguous).

> 🔑 **Key Insight:** A **substring** requires contiguous characters. A **subsequence** allows gaps. For a string of length `n`, there are `2^n` possible subsequences.

**Example:** Subsequences of `"CDA"`:

| Length | Subsequences |
|:---|:---|
| 0 | `""` (empty string) |
| 1 | `"C"`, `"D"`, `"A"` |
| 2 | `"CD"`, `"CA"`, `"DA"` |
| 3 | `"CDA"` |

Total: 2^3 = **8 subsequences**

> ⚠️ **Warning:** `"DC"` is **not** a subsequence of `"CDA"` because `D` appears after `C` in the original string — the order must be preserved.

### The LCS Problem

Given two strings `S1` and `S2`, find the **length of the longest subsequence** that is common to both.

**Examples:**

| S1 | S2 | LCS | Length |
|:---|:---|:---|:---|
| `"CDA"` | `"DBA"` | `"DA"` | 2 |
| `"ABCDGH"` | `"AEDFHR"` | `"ADH"` | 3 |
| `"AGGTAB"` | `"GXTXAYB"` | `"GTAB"` | 4 |
| `"ABC"` | `"ABC"` | `"ABC"` | 3 |
| `"ABC"` | `"XY"` | `""` | 0 |

> 📝 **Note:** When both strings are identical, the LCS equals the string itself. When there are no common characters, the LCS length is 0. There may be **multiple** longest common subsequences of the same length (e.g., `"AGGTAB"` and `"GXTXAYB"` have two valid LCS paths of length 4).

<a id="recursive-solution-"></a>
### Recursive Solution 🔥

#### Building the Recursion

The function signature is: `LCS(S1, S2, m, n)` where `m` = length of `S1`, `n` = length of `S2`.

Start matching from the **last characters** of both strings:

```mermaid
flowchart TD
    A["Compare S1[m-1] and S2[n-1]"]:::purple
    A -->|Match| B["1 + LCS(S1, S2, m-1, n-1)"]:::green
    A -->|No Match| C["max(<br/>  LCS(S1, S2, m-1, n),<br/>  LCS(S1, S2, m, n-1)<br/>)"]:::cyan
    D["Base Case: m == 0 or n == 0"]:::red --> E["Return 0"]:::red

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
```

**Two cases:**

1. **Last characters match** (`S1[m-1] == S2[n-1]`): The matched character is part of the LCS. Add 1 and recurse on both strings with lengths reduced by 1.
2. **Last characters do not match**: Try both options — ignore last character of S1 or ignore last character of S2. Take the **maximum** of the two.

**Base case:** If either string is empty (`m == 0` or `n == 0`), no common subsequence is possible. Return 0.

```java
public class Test {
    static int lcs(String s1, String s2, int m, int n) {
        if (m == 0 || n == 0)
            return 0;
        if (s1.charAt(m - 1) == s2.charAt(n - 1))
            return 1 + lcs(s1, s2, m - 1, n - 1);
        else
            return Math.max(lcs(s1, s2, m - 1, n),
                            lcs(s1, s2, m, n - 1));
    }

    public static void main(String[] args) {
        String s1 = "AXYZ", s2 = "BAZ";
        System.out.println(lcs(s1, s2, s1.length(), s2.length())); // Output: 2
    }
}
```

**⚡ Time Complexity:** O(2^n) — exponential in the worst case (no characters match)  
**💾 Auxiliary Space:** O(n) — recursion stack depth

#### Dry-Run: LCS("AXYZ", "BAZ")

| Call | S1 prefix | S2 prefix | Last chars | Action | Returns |
|:---|:---|:---|:---|:---|:---|
| LCS(4,3) | AXYZ | BAZ | Z == Z | Match: 1 + LCS(3,2) | 1 + 1 = **2** |
| LCS(3,2) | AXY | BA | Y != A | max(LCS(2,2), LCS(3,1)) | max(1, 0) = **1** |
| LCS(2,2) | AX | BA | X != A | max(LCS(1,2), LCS(2,1)) | max(1, 0) = **1** |
| LCS(1,2) | A | BA | A == A | Match: 1 + LCS(0,1) | 1 + 0 = **1** |
| LCS(0,1) | "" | B | — | Base case: m=0 | **0** |
| LCS(2,1) | AX | B | X != B | max(LCS(1,1), LCS(2,0)) | max(0, 0) = **0** |
| LCS(1,1) | A | B | A != B | max(LCS(0,1), LCS(1,0)) | max(0, 0) = **0** |
| LCS(0,1) | "" | B | — | Base case: m=0 | **0** |
| LCS(1,0) | A | "" | — | Base case: n=0 | **0** |
| LCS(2,0) | AX | "" | — | Base case: n=0 | **0** |
| LCS(3,1) | AXY | B | Y != B | max(LCS(2,1), LCS(3,0)) | max(0, 0) = **0** |
| LCS(3,0) | AXY | "" | — | Base case: n=0 | **0** |

Result: **2** (the LCS is `"AZ"`)

> 🔑 **Key Insight:** Overlapping subproblems exist — `LCS(2,1)` is computed in both branches of `LCS(2,2)` and `LCS(3,1)`. For larger inputs, the overlap grows dramatically, making DP essential.

<a id="memoization-"></a>
### Memoization 🔥

Since there are **two changing parameters** (`m` and `n`), the memo table is a **2D array** of size `(m+1) x (n+1)`, initialized to `-1`.

```java
public class Test {
    static int[][] memo;

    static int lcs(String s1, String s2, int m, int n) {
        if (memo[m][n] != -1)
            return memo[m][n];

        if (m == 0 || n == 0)
            memo[m][n] = 0;
        else if (s1.charAt(m - 1) == s2.charAt(n - 1))
            memo[m][n] = 1 + lcs(s1, s2, m - 1, n - 1);
        else
            memo[m][n] = Math.max(lcs(s1, s2, m - 1, n),
                                   lcs(s1, s2, m, n - 1));

        return memo[m][n];
    }

    public static void main(String[] args) {
        String s1 = "AXYZ", s2 = "BAZ";
        int m = s1.length(), n = s2.length();
        memo = new int[m + 1][n + 1];
        for (int[] row : memo)
            java.util.Arrays.fill(row, -1);
        System.out.println(lcs(s1, s2, m, n)); // Output: 2
    }
}
```

**⚡ Time Complexity:** O(m * n) — each cell computed at most once  
**💾 Auxiliary Space:** O(m * n) — memo table + recursion stack

> 💡 **Tip:** Every entry in the memo table is filled **exactly once**, and filling each entry takes O(1) work (a comparison and an addition or a max operation). This gives the total time as O(m * n), a dramatic improvement from the exponential naive recursion.

<a id="tabulation-"></a>
### Tabulation 🔥🔥

In tabulation, a 2D array `dp` of size `(m+1) x (n+1)` is built bottom-up. The value `dp[i][j]` stores the LCS length for `S1[0..i-1]` and `S2[0..j-1]`.

#### Filling Rules

1. **First row** (`i = 0`): All zeros (empty S1 has no common subsequence with anything)
2. **First column** (`j = 0`): All zeros (empty S2 has no common subsequence with anything)
3. **If `S1[i-1] == S2[j-1]`**: `dp[i][j] = 1 + dp[i-1][j-1]` (take diagonal + 1)
4. **If `S1[i-1] != S2[j-1]`**: `dp[i][j] = max(dp[i-1][j], dp[i][j-1])` (max of top and left)

```java
public class Test {
    static int lcs(String s1, String s2) {
        int m = s1.length(), n = s2.length();
        int[][] dp = new int[m + 1][n + 1];

        // First row and first column are already 0 (default in Java)

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (s1.charAt(i - 1) == s2.charAt(j - 1))
                    dp[i][j] = 1 + dp[i - 1][j - 1];
                else
                    dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
            }
        }

        return dp[m][n];
    }

    public static void main(String[] args) {
        System.out.println(lcs("AXYZ", "BAZ")); // Output: 2
    }
}
```

**⚡ Time Complexity:** O(m * n)  
**💾 Auxiliary Space:** O(m * n)

#### Dry-Run: LCS Tabulation for S1 = "AXYZ", S2 = "BAZ"

|  | **""** | **B** | **A** | **Z** |
|:---|:---|:---|:---|:---|
| **""** | 0 | 0 | 0 | 0 |
| **A** | 0 | 0 | **1** ↖ | 1 |
| **X** | 0 | 0 | 1 | 1 |
| **Y** | 0 | 0 | 1 | 1 |
| **Z** | 0 | 0 | 1 | **2** ↖ |

Step-by-step for key cells:

| Cell | S1 char | S2 char | Match? | Computation | Value |
|:---|:---|:---|:---|:---|:---|
| dp[1][1] | A | B | No | max(dp[0][1], dp[1][0]) = max(0,0) | 0 |
| dp[1][2] | A | A | Yes | 1 + dp[0][1] = 1 + 0 | **1** |
| dp[1][3] | A | Z | No | max(dp[0][3], dp[1][2]) = max(0,1) | 1 |
| dp[2][2] | X | A | No | max(dp[1][2], dp[2][1]) = max(1,0) | 1 |
| dp[4][3] | Z | Z | Yes | 1 + dp[3][2] = 1 + 1 | **2** |

Result: `dp[4][3] = 2`

The diagonal arrows (↖) show where characters matched — following them gives the actual LCS: `A` matched at dp[1][2] and `Z` matched at dp[4][3], so LCS = `"AZ"`.

<img src="img/dp_lcs_table_traceback.png" alt="LCS DP Table with Traceback" width="700"/>

<a id="variations-of-lcs-"></a>
### Variations of LCS 🔥🔥

The LCS algorithm is a building block for many important problems. Below are the most commonly asked variations.

**Approach:**
- Use the standard LCS tabulation from the theory section
- `dp[i][j]` = LCS length for `text1[0..i-1]` and `text2[0..j-1]`
- If characters match: `1 + dp[i-1][j-1]`; otherwise: `max(dp[i-1][j], dp[i][j-1])`

**Time:** O(m × n) | **Space:** O(m × n), optimizable to O(min(m, n))

---

<a id="lcs-family-summary"></a>

**LCS Family — Summary & Concept Map**

Every variation below reduces to one core routine — `LCS(a, b)` — plus a one-line formula. Let `L = LCS(S1, S2)`, `M = len(S1)`, `N = len(S2)`:

| # | Problem | Formula / Reduction | Notes |
|:---:|:---|:---|:---|
| 1 | Longest Common Substring | LCS recurrence, but **reset to 0** on mismatch; track a global max | Contiguous run — any cell can hold the answer |
| 2 | Longest Palindromic Subsequence (LPS) | `LCS(s, reverse(s))` | Reverse is the hidden 2nd string |
| 3 | Min Insertions & Deletions (S1 → S2) | del = `M − L`, ins = `N − L` | Route S1 → LCS → S2 |
| 4 | Min Insertions to Palindrome | `len(s) − LPS(s)` | Same count as min deletions |
| 5 | Min Deletions to Palindrome | `len(s) − LPS(s)` | Keep the LPS, delete the rest |
| 6 | Shortest Common Supersequence | length = `M + N − L` | Don't count the common chars twice |
| 7 | Longest Repeating Subsequence | `LCS(s, s)` with `i ≠ j` | Same string; forbid same-index matches |
| 10 | Sequence Pattern Matching | `LCS(a, b) == len(a)` | True ⟺ `a` is a subsequence of `b` |
| 11 | Printing the LCS / SCS | Backtrack the DP table from `dp[m][n]` | Needs the full O(m·n) table; keep non-LCS chars for SCS |

**① Everything that reduces directly to one `LCS(a, b)` call:**

```mermaid
graph TD
    LCS["LCS(a, b)<br/>Core Algorithm"]
    SCS["SCS Length<br/>= M + N − L"]
    InsDel["Min Insert & Delete<br/>del = M − L · ins = N − L"]
    LPS["LPS(s)<br/>= LCS(s, rev(s))"]
    LRS["Longest Repeating Subseq<br/>LCS(s, s), i ≠ j"]
    SeqMatch["Sequence Pattern Match<br/>LCS(a, b) == len(a)"]
    Substr["Longest Common Substring<br/>reset on mismatch, global max"]
    PrintLCS["Print LCS / SCS<br/>Backtrack the table"]

    LCS --> SCS
    LCS --> InsDel
    LCS --> LPS
    LCS --> LRS
    LCS --> SeqMatch
    LCS --> Substr
    LCS --> PrintLCS

    classDef core fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef derived fill:#0891B2,stroke:#0891B2,color:#fff

    class LCS core
    class SCS,InsDel,LPS,LRS,SeqMatch,Substr,PrintLCS derived
```

**② The second hop — problems that reduce to `LPS`, which itself reduced to LCS:**

```mermaid
graph TD
    LPS["LPS(s)<br/>= LCS(s, rev(s))"]
    MinDel["Min Del to Palindrome<br/>= len(s) − LPS"]
    MinIns["Min Ins to Palindrome<br/>= len(s) − LPS"]

    LPS --> MinDel
    LPS --> MinIns

    classDef derived fill:#0891B2,stroke:#0891B2,color:#fff
    classDef leaf fill:#059669,stroke:#059669,color:#fff

    class LPS derived
    class MinDel,MinIns leaf
```

> `LPS` is the bridge: it is a **leaf** of diagram ① and the **root** of diagram ②. That two-hop reduction (`Min Del to Palindrome` → `LPS` → `LCS`) is the whole trick — everything on this page is one LCS table underneath.

---

<a id="longest-common-substring"></a>

#### 1. Longest Common Substring 🔥🔥

> 🎥 **Watch Video:** [Longest Common Substring](https://www.youtube.com/watch?v=HrybPYpOvz0)

**Practice:** [LeetCode 718 — Maximum Length of Repeated Subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/) 🔥🔥 | [GFG — Longest Common Substring](https://www.geeksforgeeks.org/problems/longest-common-substring1452/1)

**I/P:** `A = "ABCDE"`, `B = "ABFCE"`  
**O/P:** `2` (Longest common substring = "AB")

**Intuition & Approach**

Substring requires **contiguous characters** — no skipping allowed. This is unlike LCS where characters can be non-contiguous.

**The single difference from LCS:** When characters **don't match**, instead of `max(top, left)`, you reset to `0` (continuity is broken). Since any cell can hold the maximum contiguous run, you track a **global maximum** 🌟 across all cells.

| Aspect | LCS | Longest Common Substring |
| :--- | :--- | :--- |
| Match case | `t[i][j] = 1 + t[i-1][j-1]` | `t[i][j] = 1 + t[i-1][j-1]` (same) |
| Mismatch case | `t[i][j] = max(t[i-1][j], t[i][j-1])` | `t[i][j] = 0` (reset!) |
| Answer location | `t[m][n]` (last cell) | `max` over all cells (global max) |

> 🔑 **Key Insight:** The LCS mismatch branch carries forward the best previously achievable subsequence length. The substring mismatch branch resets to 0 because continuity is broken — you start a new potential substring from scratch.

**Algorithm**

1. Create `t[m+1][n+1]`, initialized to 0.
2. Initialize row 0 and column 0 to 0 (same as LCS).
3. Track `int maxLen = 0`.
4. For each `i`, `j`:
   - If `A[i-1] == B[j-1]`: `t[i][j] = 1 + t[i-1][j-1]`, then `maxLen = max(maxLen, t[i][j])`
   - Else: `t[i][j] = 0`
5. Return `maxLen`.

**Tabulation (Bottom-Up):**

```java
public class Test {
    static int longestCommonSubstring(String a, String b) {
        int m = a.length(), n = b.length();
        int[][] t = new int[m + 1][n + 1];
        int maxLen = 0;

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (a.charAt(i - 1) == b.charAt(j - 1)) {
                    t[i][j] = 1 + t[i - 1][j - 1];
                    maxLen = Math.max(maxLen, t[i][j]);
                } else {
                    t[i][j] = 0; // RESET — the key difference from LCS
                }
            }
        }
        return maxLen;
    }

    public static void main(String[] args) {
        System.out.println(longestCommonSubstring("ABCDE", "ABFCE")); // 2 (AB)
        System.out.println(longestCommonSubstring("ABCDE", "CDEAB")); // 3 (CDE)
    }
}
```

**⚡ Time Complexity:** O(m × n)  
**💾 Auxiliary Space:** O(m × n)

**Dry Run** for `A = "ABCDE"`, `B = "ABFCE"`:

```
       ""  A  B  F  C  E
  ""    0  0  0  0  0  0
   A    0  1  0  0  0  0
   B    0  0  2  0  0  0
   C    0  0  0  0  1  0
   D    0  0  0  0  0  0   ← mismatch resets to 0
   E    0  0  0  0  0  1
```

`maxLen = 2` (from cell `t[2][2]`, string "AB"). Note: C and E also match but `t[3][4]=1` and `t[5][5]=1` — shorter runs than "AB".

> 📝 **Note:** For `B = "ABFCE"`, position 3 is 'F', not 'C', so the "ABC" run breaks at row 3.

---

<a id="longest-palindromic-subsequence"></a>

#### 2. Longest Palindromic Subsequence 🔥🔥

> 🎥 **Watch Video:** [Longest Palindromic Subsequence](https://www.youtube.com/watch?v=wuOOOATz_IA)

> 🎯 **Practice:** [LC 516 — Longest Palindromic Subsequence](https://leetcode.com/problems/longest-palindromic-subsequence/) | [GFG — Longest Palindromic Subsequence](https://www.geeksforgeeks.org/problems/longest-palindromic-subsequence-1612327878/1) 🔥🔥

Find the length of the longest subsequence of a string that is a **palindrome**.

**Approach:**
1. Let `S1` = the original string
2. Let `S2` = **reverse** of S1
3. The answer = `LCS(S1, S2)`

**Example:** `"GEEKSFORGEEKS"`
- Reverse: `"SKEEGROFSKEEG"`
- LCS length = **5** (e.g., `"ESFSE"` or similar palindromic subsequences of length 5 like `"EEKEE"`)

> 💡 **Tip:** This works because a palindrome reads the same forwards and backwards. Any subsequence common to a string and its reverse must be a palindrome.

**Time:** O(n²) | **Space:** O(n²)

---

<a id="min-insertions-and-deletions"></a>

#### 3. Minimum Insertions and Deletions to Convert S1 to S2 🔥🔥

> 🎥 **Watch Video:** [Minimum Insertions & Deletions to Convert String A to B](https://www.youtube.com/watch?v=-fx6aDxcWyg)

> 🎯 **Practice:** [LC 583 — Delete Operation for Two Strings](https://leetcode.com/problems/delete-operation-for-two-strings/) 🔥 | [GFG — Min Deletions and Insertions](https://www.geeksforgeeks.org/problems/minimum-number-of-deletions-and-insertions0209/1) 🔥🔥

Given two strings `S1` (length `M`) and `S2` (length `N`) with LCS length `L`:

**Example:** Convert `"GEEK"` to `"GFEK"`
- LCS = `"GEK"` (length 3)
- Deletions: 4 - 3 = **1** (delete `E` at index 1)
- Insertions: 4 - 3 = **1** (insert `F` at index 1)
- Total: **2 operations**

> 🔗 **Similar:** [LC 712 — Minimum ASCII Delete Sum for Two Strings](https://leetcode.com/problems/minimum-ascii-delete-sum-for-two-strings/) — weighted-LCS variant (delete cost = the character's ASCII value, not a flat 1).

---

<a id="minimum-insertions-to-make-palindrome"></a>

#### 4. Minimum Insertions to Make a String Palindrome 🔥🔥

> 🎥 **Watch Video:** [Minimum Insertions to Make a String Palindrome](https://www.youtube.com/watch?v=AEcRW4ylm_c)

> 🎯 **Practice:** [LC 1312 — Minimum Insertion Steps to Make a String Palindrome](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome/) 🔥🔥 | [GFG — Minimum insertions to form a palindrome](https://www.geeksforgeeks.org/problems/form-a-palindrome2544/1)

Given a string `s`, find the **minimum number of characters to insert** (at any positions) to make it a palindrome.

> 🔑 **Key Insight:** Insertions equal deletions — both fix the characters *outside* the LPS. `min_insertions = len(s) − LPS(s)` (identical formula to #11).

**Why insert-count = delete-count:** every character not in the LPS can be fixed two ways — **delete** it, or **insert** its mirror on the opposite side. Either way it costs one operation per out-of-LPS character, so the two counts are always equal.

**Examples:**

| `s` | LPS | Min Insertions |
|:---|:---|:---:|
| `"ABEBD"` | `"BEB"` (3) | 5 − 3 = **2** |
| `"AB"` | `"A"` (1) | 2 − 1 = **1** (→ `"ABA"`) |
| `"ABCBA"` | full (5) | **0** (already a palindrome) |

**Algorithm:** identical to #11 — return `len(s) − LCS(s, reverse(s))`.

```java
static int minInsertionsToPalindrome(String s) {
    String rev = new StringBuilder(s).reverse().toString();
    return s.length() - lcs(s, rev);
}
```

**⚡ Time:** O(n²) | **💾 Space:** O(n²)

> ⚠️ **Don't confuse** with **Longest Palindromic *Substring*** (contiguous, expand-around-center — [`09_String.md` §11](09_String.md#11-longest-palindromic-substring)). This is a *subsequence* problem. LeetCode 1312's editorial confirms `answer = n − LPS(s)`.

---

<a id="minimum-deletions-to-make-palindrome"></a>

#### 5. Minimum Deletions to Make a String Palindrome 🔥

> 🎥 **Watch Video:** [Minimum Deletions to Make a String Palindrome](https://www.youtube.com/watch?v=CFwCCNbRuLY)

> 🎯 **Practice:** [GFG — Minimum number of deletions to make a string palindrome](https://www.geeksforgeeks.org/problems/minimum-deletitions1648/1) 🔥

Given a string `s`, find the **minimum number of characters to delete** to make it a palindrome.

> 🔑 **Key Insight:** Keep the **Longest Palindromic Subsequence** (§4 Variations · #2) intact and delete everything else. `min_deletions = len(s) − LPS(s)`, where `LPS(s) = LCS(s, reverse(s))`.

**Examples:**

| `s` | LPS | Min Deletions |
|:---|:---|:---:|
| `"AGBCBA"` | `"ABCBA"` (5) | 6 − 5 = **1** (delete 'G') |
| `"ABCDE"` | any single char (1) | 5 − 1 = **4** |

**Algorithm:** `lps = LCS(s, reverse(s))`, then return `len(s) − lps`.

```java
static int minDeletionsToPalindrome(String s) {
    String rev = new StringBuilder(s).reverse().toString();
    return s.length() - lcs(s, rev);   // lcs() = standard LCS tabulation
}
```

**⚡ Time:** O(n²) | **💾 Space:** O(n²)

> 🧩 **Edge Case:** An already-palindromic string returns 0 (LPS = full length).

---

<a id="shortest-common-supersequence"></a>

#### 6. Shortest Common Supersequence 🔥

> 🎥 **Watch Video:** [Shortest Common Supersequence](https://www.youtube.com/watch?v=823Grn4_dCQ)  
> 🎥 **Watch Video:** [Print Shortest Common Supersequence](https://www.youtube.com/watch?v=VDhRg-ZJTuc)

> 🎯 **Practice:** [LC 1092 — Shortest Common Supersequence](https://leetcode.com/problems/shortest-common-supersequence/) 🔥 | [GFG — Shortest Common Supersequence](https://www.geeksforgeeks.org/problems/shortest-common-supersequence0322/1) 🔥

Find the **shortest string** that has both `S1` and `S2` as subsequences.

**Approach:** Find the LCS, then insert the missing characters from both strings into the LCS (preserving order).

For strings of length `M` and `N` with LCS length `L`:

> 🔑 **Key Insight:** Length of Shortest Common Supersequence = `M + N - L`

**Example:** S1 = `"GEEK"`, S2 = `"GFEK"`, LCS = `"GEK"` (length 3)
- Length = 4 + 4 - 3 = **5**
- The supersequence is built by merging both strings using the LCS as a skeleton

<details>
<summary><b>💡 Insight: Reconstruct the actual SCS string (LC 1092), not just its length</b></summary>

The `M + N − L` formula gives only the **length**. LeetCode 1092 asks for the supersequence itself. Build the LCS table, then **walk it backwards from `dp[m][n]`**: when `str1[i-1] == str2[j-1]` the char is shared → take it once and move diagonally; otherwise step toward the larger neighbour (`dp[i-1][j]` vs `dp[i][j-1]`), appending the **skipped** character so it isn't lost. Drain whatever remains of either string, then reverse.

```java
class Solution {
    public String shortestCommonSupersequence(String str1, String str2) {
        int m = str1.length(), n = str2.length();
        int[][] dp = new int[m + 1][n + 1];
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (str1.charAt(i - 1) == str2.charAt(j - 1)) {
                    dp[i][j] = 1 + dp[i - 1][j - 1];
                } else {
                    dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
                }
            }
        }
        StringBuilder sb = new StringBuilder();
        int i = m, j = n;
        while (i > 0 || j > 0) {
            if (i == 0) {
                j--;
                sb.append(str2.charAt(j));
            } else if (j == 0) {
                i--;
                sb.append(str1.charAt(i));
            } else {
                if (dp[i][j] == dp[i - 1][j]) {
                    i--;
                    sb.append(str1.charAt(i));
                } else if (dp[i][j] == dp[i][j - 1]) {
                    j--;
                    sb.append(str2.charAt(j));
                } else {
                    i--;
                    j--;
                    sb.append(str1.charAt(i));
                }
            }
        }
        return sb.reverse().toString();
    }
}
```

**Dry-Run: `str1 = "GEEK"`, `str2 = "GFEK"`**

First, the LCS table (`dp[i][j]` = LCS length of `str1[0..i-1]` and `str2[0..j-1]`):

|  | **""** | **G** | **F** | **E** | **K** |
|:---|:---:|:---:|:---:|:---:|:---:|
| **""** | 0 | 0 | 0 | 0 | 0 |
| **G** | 0 | **1** | 1 | 1 | 1 |
| **E** | 0 | 1 | 1 | **2** | 2 |
| **E** | 0 | 1 | 1 | 2 | 2 |
| **K** | 0 | 1 | 1 | 2 | **3** |

`dp[4][4] = 3` → LCS = `"GEK"`. Now backtrack from `i=4, j=4`, appending to `sb`:

| Step | i, j | Compare | Branch taken | Append | sb (so far) |
|:---:|:---:|:---|:---|:---:|:---|
| 1 | 4, 4 | `K == K` | diagonal (match) → `i--, j--` | `K` | `K` |
| 2 | 3, 3 | `E == E` | diagonal (match) → `i--, j--` | `E` | `KE` |
| 3 | 2, 2 | `E != F`; `dp[2][2]=1 == dp[1][2]=1` | up (`dp[i-1][j]`) → `i--`, take `str1[i]` | `E` | `KEE` |
| 4 | 1, 2 | `G != F`; `dp[1][2]=1 != dp[0][2]=0` so go left | left (`dp[i][j-1]=1`) → `j--`, take `str2[j]` | `F` | `KEEF` |
| 5 | 1, 1 | `G == G` | diagonal (match) → `i--, j--` | `G` | `KEEFG` |
| — | 0, 0 | loop ends | — | — | `KEEFG` |

Reverse `KEEFG` → **`GFEEK`** (length 5 = `M + N − L` = 4 + 4 − 3). ✅

> 🔑 **Why two E's:** `str1 = "GEEK"` has two E's but the LCS `"GEK"` consumes only one. At step 3 the characters don't match, so the algorithm steps *up* and appends the **skipped** `E` — that's how the extra character survives into the supersequence.

> 💡 SCS isn't unique: `"GEFEK"` is also a valid length-5 answer. The backtrack just produces one canonical result (here `"GFEEK"`); LeetCode accepts any shortest one.

**⚡ Time:** O(m·n) to build the table + O(m+n) to reconstruct &nbsp;|&nbsp; **💾 Space:** O(m·n) for the DP table

---

</details>

---

<a id="longest-repeating-subsequence"></a>

#### 7. Longest Repeating Subsequence 🔥

> 🎥 **Watch Video:** [Longest Repeating Subsequence](https://www.youtube.com/watch?v=hbTaCmQGqLg)

> 🎯 **Practice:** [GFG — Longest Repeating Subsequence](https://www.geeksforgeeks.org/problems/longest-repeating-subsequence2004/1) 🔥

Find the length of the longest subsequence that **appears at least twice** in the given string. The two occurrences must use characters at **different indices**.

**Approach:** Run LCS on the string with itself (`S1 = S2`), but add one extra condition: when characters match, their **indices must be different**.

Modified recurrence:
- If `S1[i-1] == S2[j-1]` **and** `i != j`: `dp[i][j] = 1 + dp[i-1][j-1]`
- Otherwise: `dp[i][j] = max(dp[i-1][j], dp[i][j-1])`

**Example:** `"AABB"` -> Longest repeating subsequence is `"AB"` (length **2**)
- First occurrence: indices 0, 2 (A at 0, B at 2)
- Second occurrence: indices 1, 3 (A at 1, B at 3)

---

<a id="uncrossed-lines"></a>

#### 8. Uncrossed Lines — LC 1035 🔥

> 🎯 **Practice:** [LC 1035 — Uncrossed Lines](https://leetcode.com/problems/uncrossed-lines/) 🔥

Given two arrays `nums1` and `nums2`, draw connecting lines between equal values such that **no two lines cross**. Maximize the number of lines drawn.

> 🔑 **Key Insight:** A non-crossing matching that preserves order **is exactly LCS**. The answer is `LCS(nums1, nums2)` — same `dp[i][j]` match/no-match recurrence, just on integer arrays instead of strings.

**Approach:** identical to the standard LCS tabulation — if `nums1[i-1] == nums2[j-1]` then `1 + dp[i-1][j-1]`, else `max(dp[i-1][j], dp[i][j-1])`.

> ⚠️ **Don't confuse with Building Bridges (§5 LIS Var.4).** Both say "non-crossing," but Uncrossed Lines matches **two sequences** → **LCS**, while Building Bridges sorts pairs and runs **LIS** on one coordinate. Different algorithm, different section.

**⏱️ Time:** O(m × n) | **💾 Space:** O(m × n), optimizable to O(min(m, n))

---

<a id="space-optimized-lcs"></a>

#### 9. Space-Optimized LCS 🔥

The standard tabulation uses O(m * n) space. Since computing the current row only requires the **previous row**, the space can be reduced:

| Solution | Space |
|:---|:---|
| Standard tabulation | O(m * n) |
| Space-optimized (2 rows) | O(min(m, n)) |

> 📝 **Note:** The optimization uses a 2D array of size `2 x (n+1)` (or `2 x (m+1)`), alternating between two rows. This gives **linear** auxiliary space instead of quadratic.

**Version A — two rows `prev` / `curr` (O(n)):**

The problem with standard tabulation: the classic LCS fills a full 2D table `dp[m+1][n+1]`, costing **O(m·n)** space.

**The key observation** (this is the whole trick) — look at the recurrence:

```java
if (s1[i-1] == s2[j-1])  dp[i][j] = 1 + dp[i-1][j-1];   // diagonal
else                     dp[i][j] = max(dp[i-1][j],       // up
                                        dp[i][j-1]);      // left
```

To compute **row `i`**, you only ever read from **row `i-1`** (up, diagonal) and the **current row to the left** (`dp[i][j-1]`). You never touch rows `i-2` or earlier. So keeping the entire table is wasteful — **2 rows is enough** (O(2·n) → O(n)).

Keep `prev` (row `i-1`) and `curr` (row `i`). After finishing each row, `curr` becomes the next `prev` (swap references so the swap is O(1)).

```java
int lcs(String s1, String s2) {
    int m = s1.length(), n = s2.length();
    int[] prev = new int[n + 1];
    int[] curr = new int[n + 1];
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (s1.charAt(i - 1) == s2.charAt(j - 1))
                curr[j] = 1 + prev[j - 1];                // diagonal
            else
                curr[j] = Math.max(prev[j], curr[j - 1]); // up vs left
        }
        prev = curr.clone();   // current row becomes previous for next iteration
        // (or swap references: int[] tmp = prev; prev = curr; curr = tmp;)
    }
    return prev[n];
}
```

> 📝 Swap references (`O(1)`) rather than `prev = curr.clone()` (`O(n)` copy each row). After the loop the final row sits in `prev`, so return `prev[n]`.

**Dry run (Version A)** — `s1 = "abcde"`, `s2 = "ace"`. Two arrays of size 4 (columns indexed by `s2`); `prev` holds row `i-1`, `curr` is built for row `i`, then they swap:

| i · s1 char | prev (row i-1) | curr (row i, built) | Key step |
|:---|:---:|:---:|:---|
| 1 · 'a' | [0,0,0,0] | [0,**1**,1,1] | 'a'='a' → curr[1] = 1 + prev[0] |
| 2 · 'b' | [0,1,1,1] | [0,1,1,1] | no match → curr[j] = max(prev[j], curr[j-1]) |
| 3 · 'c' | [0,1,1,1] | [0,1,**2**,2] | 'c'='c' → curr[2] = 1 + prev[1] |
| 4 · 'd' | [0,1,2,2] | [0,1,2,2] | no match → values carry over |
| 5 · 'e' | [0,1,2,2] | [0,1,2,**3**] | 'e'='e' → curr[3] = 1 + prev[2] |

**Answer:** after the final swap the last row sits in `prev`, so `prev[n] = prev[3] = 3` ✓.

> 💡 In Version A the diagonal is just `prev[j-1]` — a plain array read, no extra variable. Version B drops the second array but must rescue that diagonal into `prevDiag` before the in-place overwrite clobbers it. Same numbers, same O(n) space; B halves the constant factor.

**Version B — even tighter: one row + a `prevDiag` variable (O(n)):**

The only value lost when overwriting `dp[j]` in place is the diagonal `dp[i-1][j-1]`, so stash it in `prevDiag` *before* the overwrite.

```java
int lcs(String s1, String s2) {
    int m = s1.length(), n = s2.length();
    int[] dp = new int[n + 1];
    for (int i = 1; i <= m; i++) {
        int prevDiag = 0;                 // dp[i-1][0]
        for (int j = 1; j <= n; j++) {
            int temp = dp[j];             // save dp[i-1][j] (the "up") before overwrite
            if (s1.charAt(i - 1) == s2.charAt(j - 1))
                dp[j] = 1 + prevDiag;     // diagonal = old dp[i-1][j-1]
            else
                dp[j] = Math.max(dp[j], dp[j - 1]); // up (old dp[j]) vs left (new dp[j-1])
            prevDiag = temp;              // becomes dp[i-1][j-1] for next column
        }
    }
    return dp[n];
}
```

**Dry run (Version B)** — `s1 = "abcde"`, `s2 = "ace"` (expected LCS `"ace"`, length 3). One `dp` array of size 4, columns indexed by `s2`. Start `dp = [0, 0, 0, 0]`:

| After row `i` (s1 char) | dp[0] | dp[1]·'a' | dp[2]·'c' | dp[3]·'e' | Key step |
|:---|:---:|:---:|:---:|:---:|:---|
| init | 0 | 0 | 0 | 0 | — |
| i=1 · 'a' | 0 | **1** | 1 | 1 | 'a'='a' → dp[1] = 1 + prevDiag(0) |
| i=2 · 'b' | 0 | 1 | 1 | 1 | no match → values carry over |
| i=3 · 'c' | 0 | 1 | **2** | 2 | 'c'='c' → dp[2] = 1 + prevDiag(1) |
| i=4 · 'd' | 0 | 1 | 2 | 2 | no match → unchanged |
| i=5 · 'e' | 0 | 1 | 2 | **3** | 'e'='e' → dp[3] = 1 + prevDiag(2) |

**Answer:** `dp[n] = dp[3] = 3` ✓ — matches `LCS("abcde", "ace") = "ace"`.

> 💡 The whole trick is `prevDiag`: at each match it holds the *old* `dp[i-1][j-1]` from the previous row, which the in-place overwrite of `dp[j]` would otherwise destroy.

<details>
<summary><b>💡 Insight: O(n) space cannot reconstruct the string</b></summary>

The 2-row / 1-row versions return the **length only**. Backtracking to print the actual LCS (§4 Variations · #11 Printing the LCS) needs the **full O(m·n) table** to walk back from `dp[m][n]`. If an interviewer wants the subsequence itself *in* O(n) space, the answer is **Hirschberg's algorithm** (divide-and-conquer, O(n) space, O(m·n) time) — rarely expected unless they push.

---

</details>

---

<a id="sequence-pattern-matching"></a>

#### 10. Sequence Pattern Matching ⚡

> 🎥 **Watch Video:** [Sequence Pattern Matching](https://www.youtube.com/watch?v=QVntmksK2es)

> 🎯 **Practice:** [LC 392 — Is Subsequence](https://leetcode.com/problems/is-subsequence/) ⚡ | [GFG — Sequence Pattern Matching](https://www.geeksforgeeks.org/problems/given-two-strings-find-if-first-string-is-a-subsequence-of-second/1)

Given two strings `a` and `b`, determine whether `a` is a **subsequence** of `b` — all characters of `a` appear in `b` in the same relative order, though not necessarily contiguously.

> 🔑 **Key Insight:** `a` is a subsequence of `b`  ⟺  `LCS(a, b) == len(a)`. The LCS can never exceed `len(a)`; if it *equals* `len(a)`, all of `a` is embedded in order inside `b`.

**Examples:**

| `a` | `b` | Output | Why |
|:---|:---|:---:|:---|
| `"AXY"` | `"ADXCPY"` | `true` | A(0) → X(2) → Y(5), order kept |
| `"AXZ"` | `"ADXCPY"` | `false` | 'Z' absent in `b` |
| `"AYX"` | `"ADXCPY"` | `false` | order broken — X must follow Y, but X only appears *before* it |

**Algorithm:** compute `lcs = LCS(a, b)`, then return `lcs == len(a)`.

```java
static boolean isSubsequence(String a, String b) {
    return lcs(a, b) == a.length();   // lcs() = standard LCS tabulation
}
```

**⚡ Time:** O(m × n) | **💾 Space:** O(m × n)

> ✅ **Two-pointer beats the DP here.** For the plain yes/no check, LCS DP is overkill — a single linear scan answers it in **O(m + n) time, O(1) space**. Advance `i` through `a` only when the current characters match; always advance `j` through `b`. If you consume all of `a`, it is a subsequence. Reach for the LCS framing only to *explain* the reduction, or when a follow-up generalizes it (e.g. *count distinct subsequences*).

**Two-pointer (optimal — O(m + n) time, O(1) space):**

```java
static boolean isSubsequence(String a, String b) {
    int i = 0;                                       // pointer into a (the candidate subsequence)
    for (int j = 0; j < b.length() && i < a.length(); j++) {
        if (a.charAt(i) == b.charAt(j)) i++;         // matched → advance a; always advance b
    }
    return i == a.length();                          // consumed all of a → a ⊆ b
}
```

> 💡 **Follow-up (LC 392):** if you must test **many** strings `a₁…aₖ` against the same `b`, preprocess `b` into `Map<Char, List<Integer>>` (char → sorted positions) and binary-search the next valid index per character — O(|b| + Σ|aᵢ|·log|b|). The two-pointer rescans `b` per query, fine for one string but not for `k`.

---

<a id="printing-the-lcs"></a>

#### 11. Printing the LCS ⚡

> 🎥 **Watch Video:** [Printing the Longest Common Subsequence](https://www.youtube.com/watch?v=x5hQvnUcjiM)

> 🎯 **Practice:** [GFG — Print All LCS Sequences](https://www.geeksforgeeks.org/problems/print-all-lcs-sequences3413/1) 202 ⚡

To recover the actual LCS string (not just its length), traverse the filled DP table from the **bottom-right corner** `dp[m][n]`:

1. If `S1[i-1] == S2[j-1]`: include this character in the LCS, move diagonally to `dp[i-1][j-1]`
2. If not matching: move to the cell with the **larger** value between `dp[i-1][j]` (up) and `dp[i][j-1]` (left)
3. Stop when `i == 0` or `j == 0`
4. The characters are collected in **reverse order**, so reverse the result at the end

> ⚠️ Reconstruction needs the **full O(m·n) table** — you cannot backtrack on the space-optimized (§5) version, which keeps only one or two rows.

```java
String printLCS(String s1, String s2) {
    int m = s1.length(), n = s2.length();
    int[][] dp = new int[m + 1][n + 1];

    // 1) Build the full table (required for backtracking)
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++)
            if (s1.charAt(i - 1) == s2.charAt(j - 1))
                dp[i][j] = 1 + dp[i - 1][j - 1];
            else
                dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);

    // 2) Backtrack from the bottom-right corner dp[m][n]
    StringBuilder sb = new StringBuilder();
    int i = m, j = n;
    while (i > 0 && j > 0) {
        if (s1.charAt(i - 1) == s2.charAt(j - 1)) {
            sb.append(s1.charAt(i - 1));        // char is part of the LCS
            i--; j--;                            // move diagonally
        } else if (dp[i - 1][j] >= dp[i][j - 1]) {
            i--;                                 // larger value is up → move up
        } else {
            j--;                                 // larger value is left → move left
        }
    }
    return sb.reverse().toString();              // collected backwards → reverse
}
```

**⚡ Time:** O(m·n) to build + O(m+n) to backtrack &nbsp;|&nbsp; **💾 Space:** O(m·n) for the table

**Dry run** — `s1 = "abcde"`, `s2 = "ace"`. First the filled DP table (rows = `s1`, cols = `s2`); **bold** cells mark the backtrack path:

|   | ε | a | c | e |
|:---:|:---:|:---:|:---:|:---:|
| **ε** | 0 | 0 | 0 | 0 |
| **a** | 0 | **1** | 1 | 1 |
| **b** | 0 | **1** | 1 | 1 |
| **c** | 0 | 1 | **2** | 2 |
| **d** | 0 | 1 | **2** | 2 |
| **e** | 0 | 1 | 2 | **3** |

Now backtrack from `dp[5][3]`:

| (i, j) | s1[i-1] vs s2[j-1] | Action | LCS so far |
|:---:|:---:|:---|:---:|
| (5, 3) | 'e' = 'e' | match → take 'e', go diagonal | `e` |
| (4, 2) | 'd' ≠ 'c' | dp[3][2]=2 ≥ dp[4][1]=1 → up | `e` |
| (3, 2) | 'c' = 'c' | match → take 'c', go diagonal | `ec` |
| (2, 1) | 'b' ≠ 'a' | dp[1][1]=1 ≥ dp[2][0]=0 → up | `ec` |
| (1, 1) | 'a' = 'a' | match → take 'a', go diagonal | `eca` |
| (0, 1) | — | `i == 0` → stop | `eca` |

Reverse `"eca"` → **`"ace"`** ✓

<details>
<summary><b>💡 Insight: printing ALL distinct LCS (the linked GFG problem)</b></summary>

`printLCS` above returns **one** LCS (ties broken by the `>=`). To print **every distinct** LCS — which is what [GFG — Print All LCS Sequences](https://www.geeksforgeeks.org/problems/print-all-lcs-sequences3413/1) asks — you recurse from `dp[m][n]` and, **on a tie** (`dp[i-1][j] == dp[i][j-1]`), branch into **both** directions instead of picking one. Collect results in a `Set` to dedupe, and return them sorted.

```java
public List<String> allLCS(String s1, String s2) {
    int m = s1.length(), n = s2.length();
    int[][] dp = new int[m + 1][n + 1];
    for (int i = 1; i <= m; i++)                    // 1) build the LCS length table
        for (int j = 1; j <= n; j++)
            if (s1.charAt(i - 1) == s2.charAt(j - 1))
                dp[i][j] = 1 + dp[i - 1][j - 1];
            else
                dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);

    // Map avoids the "unchecked" warning of a generic array (new HashSet[][])
    Map<Integer, Set<String>> memo = new HashMap<>();   // key i*(n+1)+j → all LCS of the two prefixes
    return new ArrayList<>(build(s1, s2, dp, m, n, memo)); // 2) reconstruct from (m, n)
}

private Set<String> build(String s1, String s2, int[][] dp, int i, int j, Map<Integer, Set<String>> memo) {
    if (i == 0 || j == 0) {
        Set<String> base = new TreeSet<>();
        base.add("");                           // base: empty suffix
        return base;
    }
    int key = i * (s2.length() + 1) + j;        // unique encoding of (i, j)
    if (memo.containsKey(key)) return memo.get(key);  // ← reuse cached cell: this is what kills the TLE

    Set<String> res = new TreeSet<>();          // TreeSet → deduped + sorted
    if (s1.charAt(i - 1) == s2.charAt(j - 1)) {
        char c = s1.charAt(i - 1);              // matched char belongs to every LCS here
        for (String sub : build(s1, s2, dp, i - 1, j - 1, memo))
            res.add(sub + c);                   // append after the prefix's LCS
    } else {
        if (dp[i - 1][j] >= dp[i][j - 1])       // tie or up is larger → explore up
            res.addAll(build(s1, s2, dp, i - 1, j, memo));
        if (dp[i][j - 1] >= dp[i - 1][j])       // tie or left is larger → explore left
            res.addAll(build(s1, s2, dp, i, j - 1, memo));
        // when equal, BOTH branches fire → that's how distinct LCS are discovered
    }
    memo.put(key, res);                         // cache before returning
    return res;
}
```

> 💡 The `>=` on **both** `if`s is the whole trick: on a tie both fire (branch), otherwise only the strictly-larger side fires (single path). The `memo[i][j]` check is **essential** — without it, shared subproblems are recomputed exponentially (see the TLE Fix below). Even *with* memo, the *output* can be exponential, so this stays an ⚡ edge variation, not a core ask.

---

</details>
<br/>

<details>
<summary><b>⚠️ TLE Fix: memoize the all-LCS recursion</b></summary>

The un-memoized `allLCS` (recurse, branch on ties) **TLEs on GFG** for several cases. The cause is **overlapping subproblems**, not a large output:

- From a no-match cell `(i, j)` you may recurse into **both** `(i-1, j)` and `(i, j-1)`.
- Both of those can independently reach `(i-1, j-1)` — and that whole subtree gets **recomputed from scratch** every time it's reached.
- Across the grid this compounds into an **exponential number of calls**, even when the answer set is tiny.

**Fix:** cache each cell's result keyed by `(i, j)`. Each of the O(m·n) cells is then built **once**; later visits return the cached set in O(1). Use a `Map<Integer, Set<String>>` (key `i*(n+1)+j`) rather than `new HashSet[][]` — the generic array triggers an *unchecked* warning.

```java
int key = i * (s2.length() + 1) + j;
if (memo.containsKey(key)) return memo.get(key);   // add at the top
...
memo.put(key, res);                                // add before returning
```

**Safe to cache** because a stored set is never mutated afterwards — the match branch only *reads* the child set and builds new immutable strings (`sub + c`), and `addAll` copies references. So `memo[i][j]` is always the complete, final answer for that cell.

> ⚠️ Memoization removes the *recomputation* blowup (the actual TLE). It cannot remove genuine exponential **output** — if the input forces exponentially many distinct LCS, no algorithm is polynomial. GFG's constraints are small enough that memo passes.

---

</details>
<br/>

---

<a id="diff-utility"></a>

#### 12. Diff Utility ⚡

The **diff utility** (used in Git and version control systems) is based on LCS. Given two files:

1. 📄 Find the LCS of the file contents — this is the **common part**
2. Whatever is in the first file but not in the LCS was **removed**
3. Whatever is in the second file but not in the LCS was **added**

---

<a id="5-longest-increasing-subsequence-lis"></a>
## 5. Longest Increasing Subsequence (LIS) 🔥🔥

> 🔗 **Practice:** [LeetCode 300 — Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) 🔥🔥

### What is LIS?

Given a sequence, find the length of the **longest subsequence** such that all elements are in **strictly increasing order**.

> 🔑 **Key Insight:** A subsequence is obtained by picking 0 or more elements while maintaining their original order. There are `2^n` possible subsequences. We want the longest one that is strictly increasing.
>
> For `[10, 20, 30]` → `2^3 = 8` subsequences:  
> `[]`, `[10]`, `[20]`, `[30]`, `[10,20]`, `[10,30]`, `[20,30]`, `[10,20,30]`  
> All non-empty ones are increasing here → LIS = `[10,20,30]`, length **3**.

**Examples:**

| Array | LIS | Length |
|:---|:---|:---|
| `[3, 4, 2, 8, 10]` | `[3, 4, 8, 10]` | **4** |
| `[4, 10, 6, 5, 8, 11, 2, 20]` | `[4, 5, 8, 11, 20]` or `[4, 6, 8, 11, 20]` | **5** |
| `[10, 20, 30]` (sorted ascending) | `[10, 20, 30]` | **3** |
| `[30, 20, 10]` (sorted descending) | `[30]` or `[20]` or `[10]` | **1** |

> 📝 **Note:** There can be **multiple** LIS of the same length. When the array is sorted in increasing order, the entire array is the LIS. When sorted in decreasing order, any single element forms an LIS of length 1.

### Dry-Run: LIS for [3, 4, 2, 8, 10, 5, 1]
**Input Array:** `arr[] = {3, 4, 2, 8, 10, 5, 1}`

| i | arr[i] | LIS[i] | Reasoning |
|---|--------|--------|-----------|
| 0 | 3 | 1 | Base — `[3]` |
| 1 | 4 | 2 | 3 < 4 → `LIS[0]+1 = 2` → `[3,4]` |
| 2 | 2 | 1 | No previous element < 2 → `[2]` |
| 3 | 8 | 3 | 3<8, 4<8, 2<8 → `max(LIS[0],LIS[1],LIS[2])+1 = 3` → `[3,4,8]` |
| 4 | 10 | 4 | 10 > all previous → `LIS[3]+1 = 4` → `[3,4,8,10]` |
| 5 | 5 | 3 | 3<5, 4<5, 2<5 (but 8≮5, 10≮5) → `LIS[1]+1 = 3` → `[3,4,5]` |
| 6 | 1 | 1 | No previous element < 1 → `[1]` |

> **Answer:** `max(1, 2, 1, 3, 4, 3, 1) = 4`

**Result:** max(1, 2, 1, 3, 4, 3, 1) = **4** (the LIS is `[3, 4, 8, 10]`)

### DP Solution Idea

The idea is to compute `LIS[i]` — the length of the **longest increasing subsequence ending with** `arr[i]` — for every element. The final answer is the **maximum** value across all `LIS[i]`.

To compute `LIS[i]`:
1. Initialize `LIS[i] = 1` (the element itself is always an LIS of length 1)
2. For every `j < i`, if `arr[j] < arr[i]`, then `arr[i]` can be appended after the LIS ending with `arr[j]`
3. Update: `LIS[i] = max(LIS[i], LIS[j] + 1)`

```java
public class Test {
    static int lis(int[] arr, int n) {
        int[] lis = new int[n];
        lis[0] = 1;

        // form lis
        for (int i = 1; i < n; i++) {
            lis[i] = 1;
            for (int j = 0; j < i; j++) {
                if (arr[j] < arr[i])
                    lis[i] = Math.max(lis[i], lis[j] + 1);
            }
        }

        // return max value
        int result = Integer.MIN_VALUE;
        for (int val : lis)
            result = Math.max(result, val);

        return result;
    }

    public static void main(String[] args) {
        int[] arr = {3, 4, 2, 8, 10, 5, 1};
        System.out.println(lis(arr, arr.length)); // Output: 4
    }
}
```

**⚡ Time Complexity:** Θ(n²)  
**💾 Auxiliary Space:** Θ(n)

> 🔑 **Key Insight:** Unlike many DP problems where the answer is in the last cell of the DP array, here the answer is the **maximum value** across the entire LIS array. The LIS does not necessarily end with the last element.

### Dry-Run: LIS for [10, 5, 18, 7, 2, 9]

| Index | Element | Processing | LIS[i] |
|:---|:---|:---|:---|
| 0 | 10 | No element on left | **1** |
| 1 | 5 | 10 > 5: skip | **1** |
| 2 | 18 | 10 < 18: LIS = max(1, 1+1) = 2; 5 < 18: LIS = max(2, 1+1) = 2 | **2** |
| 3 | 7 | 10 > 7: skip; 5 < 7: LIS = max(1, 1+1) = 2; 18 > 7: skip | **2** |
| 4 | 2 | No smaller element on left | **1** |
| 5 | 9 | 10 > 9: skip; 5 < 9: LIS = 2; 18 > 9: skip; 7 < 9: LIS = max(2, 2+1) = 3; 2 < 9: LIS = max(3, 1+1) = 3 | **3** |

**Result:** max(1, 1, 2, 2, 1, 3) = **3**

> ⚠️ **Warning:** This O(n²) solution is not the best for LIS. There exists an O(n log n) solution using binary search (discussed next). However, the DP approach is important to understand as it forms the basis for many LIS variations.

<a id="on-log-n-binary-search-solution-"></a>
### O(n log n) Binary Search Solution 🔥🔥

#### Core Idea

Maintain a **tail array** that stores the **minimum possible tail element** for every LIS length found so far. `tail[i]` holds the smallest possible last element of an increasing subsequence of length `i + 1`.

#### Algorithm

For each element in the array:
1. **If element > last element of tail array**: Append it (extends the longest LIS found so far)
2. **Otherwise**: Find the **ceiling** (smallest element ≥ current element) in the tail array using binary search, and replace it

The tail array is always **sorted** (because we only append larger elements or replace with smaller ones), so binary search works.

#### Walkthrough: [8, 100, 150, 10, 12, 14, 110]

| Step | Element | Action | Tail Array | LIS Length |
|:---|:---|:---|:---|:---|
| 1 | 8 | Initialize | `[8]` | 1 |
| 2 | 100 | 100 > 8, append | `[8, 100]` | 2 |
| 3 | 150 | 150 > 100, append | `[8, 100, 150]` | 3 |
| 4 | 10 | 10 < 150, ceiling of 10 is 100, replace | `[8, 10, 150]` | 3 |
| 5 | 12 | 12 < 150, ceiling of 12 is 150, replace | `[8, 10, 12]` | 3 |
| 6 | 14 | 14 > 12, append | `[8, 10, 12, 14]` | 4 |
| 7 | 110 | 110 > 14, append | `[8, 10, 12, 14, 110]` | 5 |

**Result:** LIS length = **5**

#### Walkthrough: [8, 2, 3, 1, 4]

| Step | Element | Action | Tail Array | LIS Length |
|:---|:---|:---|:---|:---|
| 1 | 8 | Initialize | `[8]` | 1 |
| 2 | 2 | 2 < 8, ceiling = 8, replace | `[2]` | 1 |
| 3 | 3 | 3 > 2, append | `[2, 3]` | 2 |
| 4 | 1 | 1 < 2, ceiling = 2, replace | `[1, 3]` | 2 |
| 5 | 4 | 4 > 3, append | `[1, 3, 4]` | 3 |

**Result:** LIS length = **3**

<img src="img/dp_lis_tail_array.png" alt="LIS O(n log n) Tail Array Visualization" width="550">

#### Corner Cases

| Array | Tail Array Progression | LIS |
|:---|:---|:---|
| `[10, 20, 30]` (sorted asc) | `[10]` → `[10, 20]` → `[10, 20, 30]` | **3** |
| `[10, 5, 3]` (sorted desc) | `[10]` → `[5]` → `[3]` | **1** |

#### Implementation

```java
public class Test {
    static int ceilIndex(int[] tail, int l, int r, int x) {
        while (r > l) {
            int m = l + (r - l) / 2;
            if (tail[m] >= x)
                r = m;
            else
                l = m + 1;
        }
        return r;
    }

    static int lis(int[] arr, int n) {
        int[] tail = new int[n];
        int length = 0;

        for (int i = 0; i < n; i++) {
            if (length == 0 || arr[i] > tail[length - 1]) {
                tail[length++] = arr[i];          // greater than all → append (also seeds the first)
            } else {
                int idx = ceilIndex(tail, 0, length - 1, arr[i]);
                tail[idx] = arr[i];               // replace the ceiling
            }
        }

        return length;                            // length == 0 → empty input handled
    }

    public static void main(String[] args) {
        int[] arr = {3, 10, 20, 4, 6, 7};
        System.out.println(lis(arr, arr.length)); // Output: 4
    }
}
```

**⚡ Time Complexity:** O(n log n) — one pass through array, binary search for each element  
**💾 Auxiliary Space:** O(n) — tail array (at most n elements)

> 🔑 **Key Insight:** The tail array does **not** contain the actual LIS — it stores the minimum possible tail values. The **length** of the tail array equals the LIS length. The ceiling search always succeeds because we only search when the element is ≤ the last element of the tail array.

#### Comparison of LIS Solutions

| Approach | Time | Space | Notes |
|:---|:---|:---|:---|
| DP (O(n²)) | Θ(n²) | Θ(n) | Easy to understand; basis for variations |
| Binary Search | O(n log n) | O(n) | Optimal; harder to implement |

#### Practice Problem — LeetCode 300: Longest Increasing Subsequence

**Approach:**
- O(n²): For each element, find the best LIS ending at a smaller element before it
- O(n log n): Maintain tail array with binary search for ceiling replacement
- LeetCode expects O(n log n) for optimal solution

**Time:** O(n log n) | **Space:** O(n)

<a id="variations-of-lis-"></a>
### Variations of LIS 🔥

<a id="lis-min-deletions-sorted"></a>
#### 1. Minimum Deletions to Make Array Sorted 🔥

> 🎯 **Practice:** [GFG — Minimum number of deletions to make a sorted sequence](https://www.geeksforgeeks.org/problems/minimum-number-of-deletions-to-make-a-sorted-sequence3248/1) 🔥

Given an unsorted array, find the **minimum number of elements to delete** so the remaining array is sorted in increasing order.

**Solution:** `Result = n - LIS length`

The LIS is the longest sorted subsequence. Everything not in the LIS must be deleted.

| Array | n | LIS Length | Deletions |
|:---|:---|:---|:---|
| `[5, 10, 3, 6, 7, 8]` | 6 | 4 (`[5, 6, 7, 8]`) | **2** |
| `[10, 20, 30]` | 3 | 3 | **0** |
| `[30, 20, 10]` | 3 | 1 | **2** |

<a id="lis-msis"></a>
#### 2. Maximum Sum Increasing Subsequence (MSIS) 🔥

> 🎯 **Practice:** [GFG — Maximum Sum Increasing Subsequence](https://www.geeksforgeeks.org/problems/maximum-sum-increasing-subsequence4749/1) 🔥

Given an array, find an increasing subsequence whose **sum is maximum** (not necessarily the longest).

**Example:** `[3, 20, 4, 6, 7, 30]` — Two increasing subsequences to compare:

| Subsequence | Length | Sum | |
|:---|:---|:---|:---|
| `[3, 4, 6, 7, 30]` | 5 (longest) | 50 | ← LIS picks this |
| `[3, 20, 30]` | 3 | **53** | ← MSIS picks this |

> 🔑 LIS maximizes **length**, MSIS maximizes **sum** — they are not always the same subsequence.

**Approach:** Same as LIS DP solution with two changes:
1. Initialize `MSIS[i] = arr[i]` (instead of 1)
2. Update: `MSIS[i] = max(MSIS[i], MSIS[j] + arr[i])` (add element value instead of 1)

```java
static int msis(int[] arr, int n) {
    int[] msis = new int[n];
    
    for (int i = 0; i < n; i++) {
        msis[i] = arr[i];  // Initialize with element value
        for (int j = 0; j < i; j++) {
            if (arr[j] < arr[i])
                msis[i] = Math.max(msis[i], msis[j] + arr[i]);
        }
    }

    int result = Integer.MIN_VALUE;
    for (int val : msis)
        result = Math.max(result, val);
    return result;
}
```

**⚡ Time Complexity:** Θ(n²) | **💾 Auxiliary Space:** Θ(n)

<details>
<summary><b>💡 Dry Run: MSIS on [3, 20, 4, 6, 7, 30]</b></summary>

**Input:** `arr = [3, 20, 4, 6, 7, 30]`

**Init:** `msis[i] = arr[i]` → `msis = [3, 20, 4, 6, 7, 30]`

| i | arr[i] | Eligible j (arr[j] < arr[i]) | msis[i] after update |
|:---:|:---:|:---|:---:|
| 0 | 3 | — (no j) | **3** |
| 1 | 20 | j=0 (3<20): max(20, 3+20)=23 | **23** |
| 2 | 4 | j=0 (3<4): max(4, 3+4)=7 | **7** |
| 3 | 6 | j=0 (3<6): max(6, 3+6)=9 → j=2 (4<6): max(9, 7+6)=13 | **13** |
| 4 | 7 | j=0: max(7,10)=10 → j=2 (4<7): max(10,14)=14 → j=3 (6<7): max(14,13+7)=20 | **20** |
| 5 | 30 | j=0: max(30,33)=33 → j=1 (20<30): max(33,23+30)=**53** → j=2,3,4: no better | **53** |

**Final:** `msis = [3, 23, 7, 13, 20, 53]` → max = **53**

**MSIS = `[3, 20, 30]`** ← not the longest, but maximum sum

> 🔑 LIS = `[3, 4, 6, 7, 30]` (length 5, sum 50) vs MSIS = `[3, 20, 30]` (length 3, sum **53**)

---

</details>
<br/>

<a id="lis-bitonic"></a>
#### 3. Longest Bitonic Subsequence 🔥🔥

> 🎯 **Practice:** [GFG — Longest Bitonic Subsequence](https://www.geeksforgeeks.org/problems/longest-bitonic-subsequence0824/1) 🔥🔥 | [LC 1671 — Minimum Number of Removals to Make Mountain Array](https://leetcode.com/problems/minimum-number-of-removals-to-make-mountain-array/) 🔥🔥

A **bitonic subsequence** first increases and then decreases. Find the length of the longest such subsequence.

> 📝 **Note:** A valid bitonic subsequence must have **both** a strictly increasing part **and** a strictly decreasing part. A purely increasing or purely decreasing sequence is **not** considered bitonic (per GFG).

**Approach:**
1. Compute `LIS[i]` — LIS ending at each element (left to right)
2. Compute `LDS[i]` — Longest Decreasing Subsequence starting at each element (right to left — same as LIS from right)
3. For each element `i` as the **pivot** (peak of bitonic): `Bitonic[i] = LIS[i] + LDS[i] - 1`
4. Answer = max of all `Bitonic[i]`

**Example:** `[1, 11, 2, 10, 4, 5, 2, 1]`

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| Element | 1 | 11 | 2 | 10 | 4 | 5 | 2 | 1 |
| **LIS[i]** | 1 | 2 | 2 | 3 | 3 | 4 | 2 | 1 |
| **LDS[i]** | 1 | 5 | 1 | 4 | 3 | 3 | 2 | 1 |
| **Bitonic** | 1 | 6 | 2 | 6 | 5 | 6 | 3 | 1 |

**Result:** max = **6** (e.g., `[1, 2, 10, 5, 2, 1]`)

```java
public static int longestBitonicSequence(int n, int[] arr) {
    int[] lis = new int[n];
    int[] lds = new int[n];

    // LIS ending at each index (left to right)
    for (int i = 0; i < n; i++) {
        lis[i] = 1;
        for (int j = 0; j < i; j++) {
            if (arr[j] < arr[i])
                lis[i] = Math.max(lis[i], lis[j] + 1);
        }
    }

    // LDS starting at each index (right to left = LIS from right)
    for (int i = n - 1; i >= 0; i--) {
        lds[i] = 1;
        for (int j = n - 1; j > i; j--) {
            if (arr[j] < arr[i])
                lds[i] = Math.max(lds[i], lds[j] + 1);
        }
    }

    int res = 0;
    for (int i = 0; i < n; i++) {
        if (lis[i] > 1 && lds[i] > 1)          // valid peak: both sides must exist
            res = Math.max(res, lis[i] + lds[i] - 1);
    }
    return res;
}
```

**⚡ Time Complexity:** O(n²) | **💾 Auxiliary Space:** Θ(n)

> 💡 **Tip:** The LDS array is built identically to LIS, but traversing the array from **right to left**.

---

##### O(n log n) Binary Search Solution 🔥🔥

**Core Idea**

Run the standard patience-sorting LIS pass **twice**:
1. **Forward** (left → right) → `lis[i]`: LIS length ending at each index
2. **Backward** (right → left, same algorithm) → `lds[i]`: LDS length starting at each index

> 🔑 **Key Insight:** The position where `arr[i]` is placed in the `tails` array during patience sorting equals `lis[i] - 1`. A single O(n log n) pass gives all per-index values — not just the final length.

**Algorithm**

For each element (forward pass):
1. Binary search for the first `tails` entry ≥ `arr[i]` (ceiling / lower bound)
2. Replace `tails[pos] = arr[i]`; if `pos == len`, extend `len++`
3. Record `lis[i] = pos + 1`

Repeat right-to-left for `lds[i]`. Combine with the peak guard.

**Walkthrough: [3, 5, 4, 2]**

*Forward pass — LIS length ending at each index:*

| Step | arr[i] | Action | Tails | lis[i] |
|:---:|:---:|:---|:---:|:---:|
| 0 | 3 | Initialize | `[3]` | 1 |
| 1 | 5 | 5 > 3, append | `[3, 5]` | 2 |
| 2 | 4 | ceil(4) = pos 1 (5≥4), replace | `[3, 4]` | 2 |
| 3 | 2 | ceil(2) = pos 0 (3≥2), replace | `[2, 4]` | 1 |

`lis = [1, 2, 2, 1]`

*Backward pass — LDS length starting at each index (LIS from right):*

| Step | arr[i] | Action | Tails | lds[i] |
|:---:|:---:|:---|:---:|:---:|
| 3 | 2 | Initialize | `[2]` | 1 |
| 2 | 4 | 4 > 2, append | `[2, 4]` | 2 |
| 1 | 5 | 5 > 4, append | `[2, 4, 5]` | 3 |
| 0 | 3 | ceil(3) = pos 1 (4≥3), replace | `[2, 3, 5]` | 2 |

`lds = [2, 3, 2, 1]`

*Combine — peak guard `lis[i] > 1 && lds[i] > 1`:*

| i | lis[i] | lds[i] | Valid peak? | Score |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 1 | 2 | ✗ (lis = 1) | — |
| 1 | 2 | 3 | ✓ | 2+3−1 = **4** |
| 2 | 2 | 2 | ✓ | 2+2−1 = 3 |
| 3 | 1 | 1 | ✗ | — |

**Result:** max = **4** → `[3, 5, 4, 2]` (entire array is bitonic: 3 < 5 > 4 > 2)

**Implementation**

```java
public static int longestBitonicSequenceNLogN(int n, int[] arr) {
    int[] lis = new int[n];
    int[] lds = new int[n];
    int[] tails = new int[n];
    int len;

    // Forward pass: lis[i] = LIS length ending at i
    len = 0;
    for (int i = 0; i < n; i++) {
        int pos = lowerBound(tails, 0, len, arr[i]);
        tails[pos] = arr[i];
        if (pos == len) len++;
        lis[i] = pos + 1;                        // position in tails + 1 = lis[i]
    }

    // Backward pass: lds[i] = LIS length starting at i (right to left)
    len = 0;
    for (int i = n - 1; i >= 0; i--) {
        int pos = lowerBound(tails, 0, len, arr[i]);
        tails[pos] = arr[i];
        if (pos == len) len++;
        lds[i] = pos + 1;
    }

    int res = 0;
    for (int i = 0; i < n; i++) {
        if (lis[i] > 1 && lds[i] > 1)            // valid peak: both sides must exist
            res = Math.max(res, lis[i] + lds[i] - 1);
    }
    return res;
}

private static int lowerBound(int[] tails, int l, int r, int x) {
    while (l < r) {
        int m = l + (r - l) / 2;
        if (tails[m] < x) l = m + 1;
        else r = m;
    }
    return l;
}
```

**⚡ Time Complexity:** O(n log n) — two passes, binary search per element  
**💾 Auxiliary Space:** O(n)

**Comparison of Bitonic Solutions**

| Approach | Time | Space | Notes |
|:---|:---|:---|:---|
| DP (O(n²)) | O(n²) | O(n) | Clean, easy to implement — correct interview default |
| Binary Search | O(n log n) | O(n) | Optimal — mention as follow-up, code only if asked |

> ⚠️ **Interview note:** Code the O(n²) DP first. Offer the O(n log n) solution as a follow-up — implement it only if the interviewer explicitly asks.

<a id="lis-building-bridges"></a>
#### 4. Building Bridges Problem 🔥

> 🎯 **Practice:** [LC 354 — Russian Doll Envelopes](https://leetcode.com/problems/russian-doll-envelopes/) 🔥 *(strict-LIS twin — submittable)* · [GFG — Building Bridges](https://www.geeksforgeeks.org/dsa/dynamic-programming-building-bridges/) *(theory article)*
>
> 📝 The GFG **judge** problem was removed; the link above is the GFG *article*. **LC 354** is the well-known LeetCode version of this exact pattern — the only difference is it needs **strict** increase on both dimensions (sort width ↑, height ↓ on ties, then LIS on height), whereas Building Bridges allows ties.

Given pairs of cities `(a, b)` on two sides of a river, maximize the number of bridges such that **no two bridges cross** each other.

**Approach:**
1. **Sort** all pairs by the first value. If first values are equal, sort by second value (ascending)
2. Find the **LIS** of the sorted array considering only the **second values**

**Example:**

| Pair | (6,2) | (4,3) | (2,6) | (1,5) |
|:---|:---|:---|:---|:---|

After sorting by first value: `(1,5), (2,6), (4,3), (6,2)`

Second values: `[5, 6, 3, 2]` → LIS = `[5, 6]` → Length = **2**

> 🔑 **Key Insight:** When first values are equal, sorting by second value in ascending order ensures we get the maximum bridges. Without this, we might miss valid non-crossing bridges.

**⚡ Time Complexity:** O(n log n) — sorting + binary search LIS

<details>
<summary><b>⚠️ TLE Fix: Russian Doll (LC 354) — O(n²) DP → O(n log n) binary-search LIS</b></summary>

The natural O(n²) DP (sort, then for each `i` scan all `j < i` checking **both** width and height) is **correct but TLEs** on LC 354 — `n` can be **10⁵**, so the nested loops are ~10¹⁰ ops.

```java
// ❌️ O(n²) — correct answer, but TLE on large cases
for (int i = 1; i < n; i++) {
    dp[i] = 1;
    for (int j = i - 1; j >= 0; j--)
        if (env[j][0] < env[i][0] && env[j][1] < env[i][1])   // both dims checked here
            dp[i] = Math.max(dp[i], dp[j] + 1);
    max = Math.max(max, dp[i]);
}
```

**Fix — collapse to a 1D strict LIS on heights, solved with binary search** (same `ceilIndex` + append/replace shape as §5):

```java
// ✅ O(n log n)
// ceiling: smallest index with tail[idx] >= x  (strict LIS)
int ceilIndex(int[] tail, int l, int r, int x) {
    while (r > l) {
        int m = l + (r - l) / 2;          // floor mid — never l = m
        if (tail[m] >= x) r = m;
        else l = m + 1;
    }
    return r;
}

public int maxEnvelopes(int[][] envelopes) {
    Arrays.sort(envelopes, (a, b) ->
        a[0] == b[0] ? Integer.compare(b[1], a[1])    // height DESCENDING on equal width
                     : Integer.compare(a[0], b[0]));   // width ascending

    int n = envelopes.length;
    int[] tail = new int[n];
    int length = 0;

    for (int i = 0; i < n; i++) {
        int h = envelopes[i][1];
        if (length == 0 || h > tail[length - 1]) {
            tail[length++] = h;           // greater than all → append (also seeds the first)
        } else {
            int idx = ceilIndex(tail, 0, length - 1, h);
            tail[idx] = h;                // replace the ceiling
        }
    }
    return length;
}
```

**Dry-Run:** `envelopes = [[5,4],[6,4],[6,7],[2,3]]`

*Step 1 — Sort* (width ↑, height ↓ on tie): `[2,3], [5,4], [6,7], [6,4]` → the width-6 pair becomes `[6,7]` then `[6,4]`. Run LIS on the **heights only**: `[3, 4, 7, 4]`.

*Step 2 — Strict LIS on `[3, 4, 7, 4]`* (`ceilIndex` = first `tail[idx] ≥ h`):

| Step | Height | Action | Tail Array | LIS Length |
|:---|:---|:---|:---|:---|
| 1 | 3 | Initialize | `[3]` | 1 |
| 2 | 4 | 4 > 3, append | `[3, 4]` | 2 |
| 3 | 7 | 7 > 4, append | `[3, 4, 7]` | 3 |
| 4 | 4 | 4 < 7, ceiling of 4 is 4 (idx 1), **replace** | `[3, 4, 7]` | 3 |

**Result:** LIS length = **3** ✓

> 🔑 **The key step is the last `4`** — the stranded `[6,4]`. Ceiling lands on the existing `4` and **replaces** (not appends), so length stays 3. That's strict LIS (`>=`) refusing to chain the same-width envelope. An upper-bound (`>`) would append here and wrongly return 4. Note `tail = [3,4,7]` is **not** the real chain (that's `[2,3] → [5,4] → [6,7]`); it only tracks the length.

> 🔑 **The tie-break flips from ASC to DESC when you go fast.** In the O(n²) version the inner loop re-checks width, so the height tie-break is irrelevant. The O(n log n) version **drops the width check** (it's a 1D LIS on heights), so equal-width envelopes must never both be counted — sorting their heights **descending** makes them strictly *decreasing*, so a strictly-increasing LIS picks at most one. Keep height **ascending** and equal-width envelopes chain illegally: `[[1,2],[1,3]]` (same width, true answer **1**) sorts to heights `[2,3]` → strict LIS = **2**, wrong. Descending → heights `[3,2]` → LIS = **1**, correct.

> 🔑 **Strict LIS = lower_bound (`>=`).** Replacing the first `tails[idx] >= h` makes the subsequence strictly increasing (equal heights replace, don't extend) — required for Russian Doll. Using upper_bound (`>`) gives a *non-strict* LIS, which is the **Building Bridges** answer but **wrong** for LC 354.

---

</details>
<br/>

> 📝 **Moved → Greedy §25.** *Longest Chain of Pairs* (LC 646) lived here as an LIS-variation, but it's **Activity Selection in disguise** — optimally solved **greedily in O(n log n)**, not DP. It now has a single home in [`17_Greedy.md` §25](17_Greedy.md), where the DP O(n²) is shown as the first/intuitive approach and greedy as the optimal one. *(Contrast it with Building Bridges above — same pair-sort setup, but Bridges genuinely needs LIS while Pair Chain collapses to greedy.)*

<a id="lis-min-ops-subsequence"></a>
#### 5. Minimum Operations to Make a Subsequence 🔥

> 🎯 **Practice:** [LC 1713 — Minimum Operations to Make a Subsequence](https://leetcode.com/problems/minimum-operations-to-make-a-subsequence/) 🔥

Given a `target` array (with **distinct** elements) and an `arr` array, find the **minimum number of insertions** into `arr` so that `target` becomes a subsequence of `arr`.

**Solution:** `Result = target.length - LCS(target, arr)`

**The LIS trick:** Since `target` has distinct elements, LCS can be computed in O(n log n) instead of O(n²):
1. Map each element of `arr` to its **index in `target`** (skip elements not in `target`)
2. Find **LIS of those mapped indices** → length equals `LCS(target, arr)`
3. Answer = `target.length - LIS_length`

**Example:** `target = [6, 4, 8, 1, 3]`, `arr = [4, 7, 6, 2, 3, 8, 6, 1]`

| arr element | Index in target |
|:---|:---|
| 4 | 1 |
| 7 | — (not in target, skip) |
| 6 | 0 |
| 2 | — (skip) |
| 3 | 4 |
| 8 | 2 |
| 6 | 0 |
| 1 | 3 |

Mapped indices: `[1, 0, 4, 2, 0, 3]` → LIS = `[0, 2, 3]` (len 3) → answer = `5 - 3 = **2**`

**Code:**

```java
// ceiling: first index in [l, r] with tail[idx] >= x  (strict LIS) — same helper as §5
int ceilIndex(int[] tail, int l, int r, int x) {
    while (r > l) {
        int m = l + (r - l) / 2;          // floor mid — never l = m
        if (tail[m] >= x) r = m;
        else l = m + 1;
    }
    return r;
}

public int minOperations(int[] target, int[] arr) {
    // 1) target has DISTINCT values → map each value to its index
    Map<Integer, Integer> pos = new HashMap<>();
    for (int i = 0; i < target.length; i++)
        pos.put(target[i], i);

    // 2) project arr onto target indices (drop values not in target),
    //    then LCS(target, arr) == LIS of that projected index sequence
    int[] tail = new int[arr.length];
    int len = 0;
    for (int x : arr) {
        Integer p = pos.get(x);
        if (p == null) continue;                  // not in target → can't extend the subsequence
        if (len == 0 || p > tail[len - 1]) {      // greater than all → append (also seeds the first)
            tail[len++] = p;
        } else {
            int idx = ceilIndex(tail, 0, len - 1, p);   // STRICT LIS — replace the ceiling
            tail[idx] = p;
        }
    }
    return target.length - len;                   // len = LCS length
}
```

> 🔑 **Why strict LIS (`>=` / lower_bound)?** A subsequence of `target` uses **distinct, strictly increasing** positions, so the matching index sequence must be strictly increasing. `arr` may repeat a value (e.g. `6` maps to index `0` twice) — strict LIS correctly refuses to use the same target index twice.

**⚡ Time Complexity:** O(n log n) — index mapping + binary search LIS &nbsp;|&nbsp; **💾 Space:** O(n) for the map + tail array

---

## 🔵 Knapsack & Subset Problems 🔥🔥

> 🧩 **Pattern:** maximise / minimise by choosing items under a capacity or target constraint. **0-1** — each item used once (iterate capacity *in reverse*); **Unbounded** — unlimited use (iterate *forward*). Subset-sum and coin-change are direct descendants.

<a id="6-knapsack"></a>
## 6. 0-1 Knapsack & Subset Family 🔥🔥

<a id="knapsack-intro"></a>
### 📖 Intro — Knapsack Types & Identification

> 🎥 **Watch Video:** [Types of Knapsack](https://www.youtube.com/watch?v=l02UxPYRmCQ)  
> 🎥 **Watch Video:** [Identification of Knapsack Problems](https://www.youtube.com/watch?v=iBnWHZmlIyY)

**Knapsack** = a bag with a weight limit.

The problem: you have a bag that can carry at most **W kg**. You have a bunch of items, each with a **weight** and a **value**. You want to fill the bag to get **maximum value** without exceeding the weight limit. That's it — the name comes from a literal knapsack (backpack).

The "knapsack problem" is a **family** of problems that split on **one rule change**:

| Variant | Rule | Algorithm |
|:---|:---|:---:|
| **0-1 Knapsack** | Each item: take it or leave it (once) | DP |
| **Unbounded Knapsack** | Each item: can take as many times as you want | DP |
| **Fractional Knapsack** | Can take a fraction of an item | Greedy (not DP) |

> 🧠 **In Simple Words:** Fractional = you can take half a laptop. 0-1 = you take the laptop or leave it. Unbounded = you can take as many laptops as you want. The core question is always the same — **how do you pack the bag optimally?**

#### Standard 0/1 Knapsack Setup

**Inputs:** `n` items, weight array `wt[]`, value array `val[]`, knapsack capacity `W`.
**Output:** Maximum total value achievable with total weight ≤ W, taking each item **at most once**.

The DP table has dimensions **(n+1) × (W+1)**:
- Row `i` = considering the **first `i` items**.
- Column `j` = knapsack **capacity = `j`**.
- Cell `T[i][j]` = best answer for the subproblem *"first `i` items, capacity `j`"*.

#### Identification Heuristic — Recognising the Knapsack Pattern

```mermaid
flowchart TD
    A["Problem given"] --> B{"Is an array<br/>of items given?"}
    B -- Yes --> C{"For each element:<br/>include OR exclude?"}
    C -- Yes --> D{"Is something optimal<br/>asked? (max/min/count)"}
    D -- Yes --> E["🎯 Knapsack-family<br/>problem"]
    D -- No --> F["Pure recursion<br/>/ search"]
    C -- No --> G["Different pattern"]
    B -- No --> G

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class A warning
    class B,C,D secondary
    class E success
    class F,G primary
```

**Three signals that scream "knapsack":**
1. 📦 An array of items is given (sometimes one array, sometimes two).
2. ✂️ For each element, there is a choice: **include it or exclude it**.
3. 🏆 An **optimal** result is asked: maximum profit, minimum difference, count of ways, etc.

> 🔑 **Key Insight:** When only **one array** is given (no value array), treat it as the **weight array**. The value array effectively equals the weight array — the "value" of including an element is the element itself. This is the mapping used by all 6 knapsack variations below.

#### The 6 Problems That Reduce to 0/1 Knapsack

```mermaid
graph TD
    K["0/1 Knapsack<br/>(parent)"]
    K --> S1["Subset Sum"]
    K --> S2["Equal Sum Partition"]
    K --> S3["Count of Subset Sum"]
    K --> S4["Min Subset Sum Difference"]
    K --> S5["Count Subsets<br/>Given Difference"]
    K --> S6["Target Sum<br/>(LeetCode 494)"]

    classDef parent fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef child fill:#0891B2,stroke:#0891B2,color:#fff

    class K parent
    class S1,S2,S3,S4,S5,S6 child
```

What changes between the parent and each variation:

| Problem | Return Type | Aggregation | Initialisation change |
| :--- | :---: | :---: | :--- |
| 0/1 Knapsack | `int` (max profit) | `Math.max` | Row 0 = 0, Col 0 = 0 |
| Subset Sum | `boolean` | `\|\|` | Col 0 = true, Row 0 (j>0) = false |
| Equal Sum Partition | `boolean` | `\|\|` | Calls Subset Sum with sum/2 |
| Count of Subset Sum | `int` (count) | `+` | only `dp[0][0]=1`, loop j from 0 (zero-safe) |
| Min Subset Sum Diff | `int` (min diff) | reads last row | Same as Subset Sum |
| Count Subsets w/ Diff | `int` (count) | `+` | Calls Count Subset Sum |
| Target Sum | `int` (count) | `+` | Calls Count Subsets w/ Diff |

> 💡 **Mnemonic — memorise the chain:** Knapsack → Subset Sum → Equal Sum Partition / Count Subsets → Min Subset Sum Diff / Count Subsets w/ Diff → Target Sum. Each problem in the chain **calls** or is a **minor variant** of the previous one.

---

<a id="knapsack-master-template"></a>
### 🧠 Knapsack Master Template — One Skeleton, Two Knobs

> **Every knapsack problem is the same 2D table.** Memorise the skeleton once; only **two knobs** change per problem. Decide both straight from the problem statement.

```java
int[][] dp = new int[n + 1][cap + 1];          // items × capacity/target
// base row dp[0][*] depends on the objective — see Knob 2
for (int i = 1; i <= n; i++) {
    for (int j = 0; j <= cap; j++) {
        int exclude = dp[i - 1][j];
        int include = (w[i-1] <= j)
                    ? combine(value, dp[/* Knob 1 */][j - w[i-1]])   // i-1 (0/1) or i (unbounded)
                    : IDENTITY;
        dp[i][j] = COMBINE(exclude, include);                        // Knob 2
    }
}
return dp[n][cap];
```

**Knob 1 — 0/1 vs Unbounded** (the one that silently gives wrong answers if mixed up):

| Type | `include` reads | Why |
| :--- | :---: | :--- |
| **0/1** — each item used ≤ once | `dp[i-1][j - w]` | move **past** the item |
| **Unbounded** — item reusable | `dp[i][j - w]` ← **same `i`** | **stay** on the item |

**Knob 2 — the objective** (sets the combine op + the base cell):

| Goal | `COMBINE` | Seed `dp[0][0]` = identity | Rest of row 0 |
| :--- | :---: | :---: | :--- |
| Max value (0/1 Knapsack, Rod Cutting) | `Math.max` | `0` | `0` — Java default ✓ nothing to write |
| Reachable? (Subset Sum, Equal Partition, Min Diff) | `\|\|` | `true` | `false` — Java default ✓ nothing to write |
| **Count ways** (Count Subsets, Given Diff, Target Sum, Coin Change II) | `+` | `1` | `0` — Java default ✓ nothing to write |
| Min count (Coin Change — min coins) | `Math.min` | `0` | **`INF` — must `Arrays.fill` explicitly ✗** |

> ✅ **The one rule for all four: seed `dp[0][0]` with the identity of your `COMBINE` operator, seed *nothing else*, and loop `j` from `0`.**
>
> Column 0 is then **computed, not assumed** — and that is what makes it correct. A positive weight fails the `w[i-1] <= j` guard at `j = 0`, so the column propagates unchanged; a **zero**-weight/zero-value element passes it and updates the column exactly as it should.
>
> ⚠️ **Never hardcode the whole `dp[i][0]` column.** Anything you *assume* about column 0 cannot be corrected if `j` starts at 1 — that is the single root cause behind both the count-DP zero trap and the "seed the whole column" workaround in the boolean variants.
>
> 🧷 **Mnemonic:** *"Seed one cell with the identity; let the loop do the rest."*
>
> 🧪 **Two litmus tests before submitting:** ① count DP — `arr=[0], target=0` must return **`2`** (`{}` and `{0}`); ② max-value DP — one item of **weight 0**, `W=0`, must return that item's value, not `0`.
>
> ⚠️ **The `Math.min` row is the one exception**, and it is worth knowing *why*: Java's array default happens to **be** the identity for `+` (`0`), `||` (`false`) and `max` over non-negative values (`0`) — which is why three of the four need only one cell written. It is **not** the identity for `min`. Leaving `dp[0][j] = 0` there asserts *"zero coins make sum j"*, so you must `Arrays.fill(row0, INF)` first, then set `dp[0][0] = 0`.
>
> 💯 *Modulo (`% 1_000_000_007`) is only needed when counts can overflow `int` — add it if constraints are large; skip it otherwise.*

---

<a id="6a-0-1-knapsack"></a>
### 6.a 0-1 Knapsack (Core) 🔥🔥

> 🎥 **Watch Video:** [0/1 Knapsack — Recursive](https://www.youtube.com/watch?v=kvyShbFVaY8)  
> 🎥 **Watch Video:** [0/1 Knapsack — Memoization](https://www.youtube.com/watch?v=fJbIuhs24zQ)  
> 🎥 **Watch Video:** [0/1 Knapsack — Top-Down DP](https://www.youtube.com/watch?v=ntCGbPMeqgg)

> 🔗 **Practice:** [GFG — 0-1 Knapsack Problem](https://www.geeksforgeeks.org/problems/0-1-knapsack-problem0945/1) 🔥🔥

**I/P:** items (value, weight) = (10,5), (40,4), (30,6), (50,3), capacity `W = 10`  
**O/P:** `90` — pick (40,4) + (50,3), total weight 7 ≤ 10

#### Problem

Given a knapsack of capacity `W`, and `n` items each with a **weight** and **value**, find the **maximum value** achievable without exceeding the capacity. Each item can be used **at most once** (0-1 choice).

**Examples:**

| Items (value, weight) | W | Max Value | Items Picked |
|:---|:---|:---|:---|
| (10,5), (40,4), (30,6), (50,3) | 10 | **90** | (40,4) + (50,3) |
| (60,10), (100,20), (120,30) | 50 | **220** | (100,20) + (120,30) |

#### Practical Applications

- 💰 **Budget allocation** — maximize value of projects under a fixed budget
- 📝 **Exam strategy** — maximize marks under limited time
- 📦 **Packing** — maximize value of items in a container with weight limit

#### Recursive Solution

For the last item, consider two cases:
1. **Exclude** the item: recurse with `n-1` items, same capacity
2. **Include** the item (if weight ≤ capacity): add its value + recurse with `n-1` items and reduced capacity

```java
static int knapsack(int W, int[] wt, int[] val, int n) {
    if (n == 0 || W == 0)
        return 0;

    if (wt[n - 1] > W)
        return knapsack(W, wt, val, n - 1);

    return Math.max(
        knapsack(W, wt, val, n - 1),                          // Exclude
        val[n - 1] + knapsack(W - wt[n - 1], wt, val, n - 1)  // Include
    );
}
```

**⚡ Time Complexity:** O(2^n) — two choices per item &nbsp;|&nbsp; **💾 Auxiliary Space:** O(n) — recursion stack

#### Memoization (Top-Down)

The two **changing** variables in every recursive call are `n` and `W`. All other parameters (`wt[]`, `val[]`) remain constant — they are **not** axes of the cache table. So the memo table is a **2D array** of size `(n+1) x (W+1)`, initialized to `-1`.

```java
public class Test {
    static int[][] t;

    static int knapsack(int[] wt, int[] val, int W, int n) {
        if (n == 0 || W == 0) return 0;
        if (t[n][W] != -1) return t[n][W];

        if (wt[n - 1] <= W) {
            t[n][W] = Math.max(
                val[n - 1] + knapsack(wt, val, W - wt[n - 1], n - 1), // Include
                knapsack(wt, val, W, n - 1)                           // Exclude
            );
        } else {
            t[n][W] = knapsack(wt, val, W, n - 1);                    // Too heavy, skip
        }
        return t[n][W];
    }

    public static void main(String[] args) {
        int[] val = {10, 40, 30, 50};
        int[] wt  = {5, 4, 6, 3};
        int n = 4, W = 10;
        t = new int[n + 1][W + 1];
        for (int[] row : t) java.util.Arrays.fill(row, -1);
        System.out.println(knapsack(wt, val, W, n)); // Output: 90
    }
}
```

**⚡ Time Complexity:** O(n × W) — each cell computed at most once &nbsp;|&nbsp; **💾 Auxiliary Space:** O(n × W) table + O(n) stack

> 📝 **Note:** Initialise the entire table to `-1` before the first call. The sentinel `-1` signals "not yet computed". Using `0` as sentinel would incorrectly short-circuit cells where the true answer is `0`.

#### DP Tabulation Solution

Two parameters change: `n` and `W`. Create a 2D array `dp[n+1][W+1]`.

`dp[i][j]` = maximum value achievable with first `i` items and capacity `j`.

**Filling Rules:** (per the Master Template's Knob 2 — identity for `Math.max` is `0`)
- **Seed:** nothing to write. `dp[0][0] = 0` is the identity, and `new int[][]` already zero-fills the whole array — row 0 (no items → no value) and column 0 (no capacity → no value) come free.
- **Loop `j` from `0`**, so column 0 is computed rather than assumed
- If `wt[i-1] > j`: `dp[i][j] = dp[i-1][j]` (item too heavy, skip)
- Otherwise: `dp[i][j] = max(dp[i-1][j], val[i-1] + dp[i-1][j - wt[i-1]])`

```java
static int knapsack(int W, int[] wt, int[] val, int n) {
    // Seed = identity for Math.max = 0, which `new int[][]` already gives us.
    // Row 0 and column 0 need NO code — do not write the zero-fill loops.
    int[][] dp = new int[n + 1][W + 1];

    for (int i = 1; i <= n; i++) { // i represents number of items
        for (int j = 0; j <= W; j++) { // j from 0 — column 0 is computed, not assumed
            if (wt[i - 1] > j)
                dp[i][j] = dp[i - 1][j];
            else
                dp[i][j] = Math.max(
                    dp[i - 1][j],
                    val[i - 1] + dp[i - 1][j - wt[i - 1]]
                );
        }
    }

    return dp[n][W];
}
```

**⚡ Time Complexity:** Θ(n × W) &nbsp;|&nbsp; **💾 Auxiliary Space:** Θ(n × W)

#### Dry-Run: Items (10,5), (40,4), (30,6), (50,3), W = 10

|  | **0** | **1** | **2** | **3** | **4** | **5** | **6** | **7** | **8** | **9** | **10** |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| **0 items** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **item 1** (10,5) | 0 | 0 | 0 | 0 | 0 | 10 | 10 | 10 | 10 | 10 | 10 |
| **item 2** (40,4) | 0 | 0 | 0 | 0 | 40 | 40 | 40 | 40 | 40 | 50 | 50 |
| **item 3** (30,6) | 0 | 0 | 0 | 0 | 40 | 40 | 40 | 40 | 40 | 50 | 70 |
| **item 4** (50,3) | 0 | 0 | 0 | 50 | 50 | 50 | 50 | **90** | 90 | 90 | 90 |

**Key cell dp[4][7]** (4 items, capacity 7):
- Exclude item 4: `dp[3][7] = 40`
- Include item 4: `val[3] + dp[3][7-3] = 50 + dp[3][4] = 50 + 40 = 90`
- Result: max(40, 90) = **90**

<img src="img/dp_knapsack_table.png" alt="0-1 Knapsack DP Table with Include/Exclude" width="600">

> 📝 **Note:** The knapsack problem is **NP-hard**. The DP solution has time complexity Θ(n × W), which is **pseudo-polynomial** — it depends on the value of W, not just the input size. When W is very large, this may perform worse than the O(2^n) recursive solution.

<details>
<summary><b>💡 Insight: 0-1 Knapsack vs Unbounded Knapsack — the one line difference</b></summary>

The only difference between 0-1 and Unbounded Knapsack is which row you reference when including an item:

| Variant | Include transition | Meaning |
|:---|:---|:---|
| **0-1 Knapsack** | `val[i-1] + dp[i-1][j - wt[i-1]]` | Use previous row — item `i` can't be reused |
| **Unbounded Knapsack** | `val[i-1] + dp[i][j - wt[i-1]]` | Use same row — item `i` can be reused infinitely |

This distinction applies directly to Coin Change (unbounded) vs Subset Sum (0-1). Whenever you see an "infinite supply" constraint → use same row (`dp[i]`). "Each item once" → use previous row (`dp[i-1]`).

---

</details>
<br/>

---

<a id="6b-knapsack-variations"></a>
### 6.b Knapsack Family — Variations 🔥🔥

Every problem below is the **same 2D `items × capacity` table** as 0-1 Knapsack — only the **two knobs** from the [Master Template](#knapsack-master-template) change: **Knob 1** (0/1 uses `dp[i-1][…]`, Unbounded reuses `dp[i][…]`) and **Knob 2** (the objective → `COMBINE` op + base cell). Learn the reduction, not 12 separate algorithms.

**Reduction map.** Let `T = total sum`, `d = target difference`:

| # | Problem | Knob 1 | Reduction / Formula | Knob 2 (COMBINE) |
|:---:|:---|:---:|:---|:---:|
| 1 | Subset Sum — Boolean | 0/1 | "Does any subset hit `sum`?" | `\|\|` |
| 2 | Equal Sum Partition | 0/1 | `T` even **and** Subset-Sum(`T/2`) | `\|\|` |
| 3 | Count Subsets with Given Sum | 0/1 | count subsets summing to `sum` | `+` |
| 4 | Minimum Subset Sum Difference | 0/1 | reachable `s ≤ T/2` → `min(T − 2s)` | `\|\|` then scan |
| 5 | Count Subsets with Given Difference | 0/1 | `S1 = (T + d)/2` → Count-Subsets(`S1`) | `+` |
| 6 | Target Sum (+/−) | 0/1 | `S1 = (T + target)/2` → Count-Subsets(`S1`) | `+` |
| 7 | Unbounded Knapsack | **Unbounded** | items reusable → same-row `dp[i]` | `max` |
| 8 | Coin Change — Count Ways | Unbounded | count ways to make `amount` | `+` |
| 9 | Coin Change — Min Coins | Unbounded | fewest coins to make `amount` | `min` |
| 10 | Rod Cutting (Price-Based) | Unbounded | max revenue, lengths reusable | `max` |
| 11 | Maximum Cuts in a Rod | Unbounded | max pieces of length `a/b/c` | `max` |
| 12 | Perfect Squares | Unbounded | coins = `{1,4,9,…}`, min count for `n` | `min` |

```mermaid
graph TD
    ZO["0-1 Knapsack<br/>dp[i-1][j-w] · each item once"]
    UB["Unbounded Knapsack<br/>dp[i][j-w] · items reusable"]

    Sub["Subset Sum / Equal Partition<br/>reachable? (||)"]
    Cnt["Count Subsets · Given Diff · Target Sum<br/>count (+)"]
    Diff["Min Subset Sum Diff<br/>reachable ≤ T/2, min(T−2s)"]

    Coin["Coin Change — Count / Min<br/>(+) / (min)"]
    Rod["Rod Cutting · Max Cuts<br/>max revenue / pieces"]
    PSq["Perfect Squares<br/>coins = squares, min"]

    ZO --> Sub
    ZO --> Cnt
    ZO --> Diff
    UB --> Coin
    UB --> Rod
    UB --> PSq

    classDef core fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef derived fill:#0891B2,stroke:#0891B2,color:#fff
    classDef leaf fill:#059669,stroke:#059669,color:#fff

    class ZO,UB core
    class Sub,Cnt,Coin,Rod derived
    class Diff,PSq leaf
```

---

<a id="knap-subset-sum"></a>

#### 1. Subset Sum — Boolean 🔥🔥

> 🎥 **Watch Video:** [Subset Sum Problem](https://www.youtube.com/watch?v=_gPcYovP7wc)

> 🔗 **Practice:** [GFG — Subset Sum Problem](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1) 🔥🔥

> 🔗 **See also:** [LeetCode 416 — Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) — **not the same problem.** It takes only `(arr)` and derives the target itself (`T/2` after a parity check), so it is a *wrapper* around this one. Worked separately at [§2 Equal Sum Partition](#knap-equal-partition).

**I/P:** `arr = [2, 3, 7, 8, 10]`, `sum = 11`  
**O/P:** `true` (`{3, 8}` sums to 11)

Given an array of **non-negative** integers and a target `sum`, return `true` if **any** subset of the array sums exactly to `sum`, `false` otherwise. For `sum = 14` the same array returns `false`.

**Intuition & Approach**

This is 0/1 Knapsack with two simplifications: 🗂️

1. Only **one** array (no separate value array) — treat each element as both its own "weight" and "value".
2. The question is **boolean** (possible or not), not "how much profit".

Mapping:
- `arr[]` → plays the role of `wt[]`
- `sum` → plays the role of capacity `W`
- Instead of `Math.max(include, exclude)` → use `include || exclude`
- Including an element reduces the remaining sum (no profit accumulation needed)

**Initialisation** (`dp[i][j]` = can some subset of the first `i` elements make sum `j`?):
- **Seed only `T[0][0] = true`** — the identity for `||`, per the Master Template's Knob 2. Loop `j` from `0` and the rest of column 0 fills itself: a positive `arr[i-1]` fails the `<= j` guard at `j = 0`, so `T[i][0] = T[i-1][0]` propagates `true` down the column.
- `n == 0` and `sum > 0` → `false` (no elements to pick from). Entire **row 0** (except `[0][0]`) = `false` (Java default, nothing to write).

| i\j | 0 | 1 | 2 | … | 11 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | T | F | F | … | F |
| **1** | T | ? | ? | … | ? |
| **…** | T | ? | ? | … | ? |
| **5** | T | ? | ? | … | **answer** |

> 🔑 **Key Insight:** The only structural changes from 0/1 Knapsack tabulation are: (1) `boolean[][]` instead of `int[][]`, (2) `||` instead of `Math.max`, (3) no `val[]` array — the inclusion branch looks up `T[i-1][j-arr[i-1]]` directly without adding any value. Everything else is identical.

**DP Tabulation Solution**

```java
public class SubsetSum {
    static boolean subsetSum(int[] arr, int n, int sum) {
        boolean[][] T = new boolean[n + 1][sum + 1];
        T[0][0] = true;   // ONLY seed: identity for '||'. Column 0 fills itself.
        for (int i = 1; i <= n; i++) {
            for (int j = 0; j <= sum; j++) {   // j from 0 — column 0 computed, not assumed
                if (arr[i - 1] <= j) {
                    T[i][j] = T[i - 1][j - arr[i - 1]] || T[i - 1][j]; // include OR exclude
                } else {
                    T[i][j] = T[i - 1][j];                             // too large, exclude only
                }
            }
        }
        return T[n][sum];
    }

    public static void main(String[] args) {
        int[] arr = {2, 3, 7, 8, 10};
        System.out.println(subsetSum(arr, arr.length, 11)); // true
        System.out.println(subsetSum(arr, arr.length, 14)); // false
    }
}
```

**⚡ Time Complexity:** O(n × sum) &nbsp;|&nbsp; **💾 Space:** O(n × sum)

> 🧩 **Edge Case:** The problem assumes non-negative elements. If the array contains zeros, the count-based variants need care (see problem 3) — but for the boolean version zeros are harmless.

<details>
<summary><b>🐛 Bug: seeding only <code>dp[0][0]</code> <i>while looping <code>j</code> from 1</b></i></summary>

⚠️ **It is the *combination* that breaks, not the one-cell seed.** Seeding only `dp[0][0] = true` is correct — but **only if `j` starts at `0`**, so the recurrence can propagate it down column 0. Pair that seed with `for (int j = 1; ...)` and column 0 is never written for `i >= 1`, so it stays `false` (Java default) and any subset whose last included item lands exactly on column 0 is silently dropped:

```java
dp[i][j] = dp[i-1][j] || dp[i-1][j - arr[i-1]];
//                                  ^ when j == arr[i-1], this is dp[i-1][0]
```

**Failing input:** `arr = [6,3,7,4,1,6,4,3,7]`, `sum = 4` → expected `true` (`{4}` or `{1,3}`), the broken pairing returns `false`. When item `4` is processed at row `i > 1`, `dp[i][4] = dp[i-1][4] || dp[i-1][0]` — and `dp[i-1][0]` is wrongly `false`, so `{4}` is lost. It passes *some* cases only by luck (when a qualifying element happens to sit in row 1).

**Two ways to fix it — only one generalises:**

| Fix | Works? | Notes |
|:---|:---:|:---|
| Hardcode the whole column: `for (i) dp[i][0] = true` **and** keep `j` from 1 | ✅ | The old workaround. Fine for booleans, but it is exactly the shape that **breaks count DPs** (see problem 3's zero trap) — so it teaches a habit you must then unlearn. |
| **Seed only `dp[0][0] = true`, loop `j` from `0`** | ✅ | The Master Template rule. Column 0 is *computed*: a positive `arr[i-1]` fails the `<= j` guard at `j = 0`, so `dp[i][0] = dp[i-1][0]` carries `true` down. Identical result, and the same shape works for count/max/min. |

This mirrors the recursion's base case `if (sum == 0) return true;` — which holds for **any** `n`, not just `n == 0`. The difference is whether you *assert* that or *derive* it. `dp[0][j]` for `j >= 1` correctly stays `false` (no items, nonzero sum), which the `boolean[][]` default already gives.

---

</details>
<br/>

> 🔗 **Similar Interview Problems**  
> - [LeetCode 698 — Partition to K Equal Sum Subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/) — generalises 2 → k subsets (backtracking, not plain DP) ⚡

---

<a id="knap-equal-partition"></a>

#### 2. Equal Sum Partition 🔥

> 🎥 **Watch Video:** [Equal Sum Partition Problem](https://www.youtube.com/watch?v=UmMh7xp07kY)

> 🔗 **Practice:** [LeetCode 416 — Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) 🔥

**I/P:** `arr = [1, 5, 11, 5]`  
**O/P:** `true` (partitions `{1,5,5}=11` and `{11}=11`)

Given an array, determine if it can be partitioned into **two subsets with equal sum**. For `arr = [1,2,3,5]` the answer is `false`.

**Intuition & Approach**

This problem **directly reduces to Subset Sum** with one algebraic insight: 🧮

Let the two partition sums be S1 and S2. Then:
- `S1 + S2 = totalSum` (every element lands in exactly one partition)
- `S1 = S2` (equal partition requirement)

Substituting: `2 * S1 = totalSum` → `S1 = totalSum / 2`.

So the question becomes: **does any subset sum to `totalSum / 2`?**

If `totalSum` is **odd**, `totalSum / 2` is not an integer — integer-only elements can never produce equal partitions → return `false` immediately. ✂️

> 🔑 **Key Insight:** No new DP code is required. The entire problem is a thin wrapper around Subset Sum (problem 1): check parity, then ask whether half the total is reachable.

**DP Tabulation Solution** (space-optimized 1-D boolean `dp[]`)

The 2-D table only ever reads the previous row, so it collapses to a single `boolean[target+1]`. Iterate `j` from `target` **down** to the item value so each item is used at most once (0/1 semantics).

```java
public class Test {
    public static boolean canPartition(int[] nums) {
        int sum = 0;
        for (int n : nums) sum += n;
        if ((sum & 1) == 1) return false;   // odd total → impossible
        int target = sum / 2;

        boolean[] dp = new boolean[target + 1];
        dp[0] = true;
        for (int n : nums) {
            for (int j = target; j >= n; j--) {   // reverse sweep = 0/1 knapsack
                dp[j] = dp[j] || dp[j - n];
            }
        }
        return dp[target];
    }

    public static void main(String[] args) {
        System.out.println(canPartition(new int[]{1, 5, 11, 5})); // true
        System.out.println(canPartition(new int[]{1, 2, 3, 5}));  // false
    }
}
```

**⚡ Time Complexity:** O(n × target) &nbsp;|&nbsp; **💾 Space:** O(target)

> 🧩 **Edge Case:** An odd `totalSum` is the only hard early-exit. `arr=[1,2,3,4]` has totalSum=10 (even) and a valid split `{1,4}` / `{2,3}`.

> 🔗 **Similar Interview Problems**  
> - [LeetCode 698 — Partition to K Equal Sum Subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/) — generalises 2 → k subsets (backtracking, not plain DP) ⚡  
> - [LeetCode 2035 — Minimize Sum Difference of Two Subsets](https://leetcode.com/problems/partition-array-into-two-arrays-to-minimize-sum-difference/) — Hard; adds an equal-size constraint, needs meet-in-the-middle ⚡

---

<a id="knap-count-subsets-sum"></a>

#### 3. Count Subsets with a Given Sum 🔥🔥

> 🎥 **Watch Video:** [Count of Subsets with a Given Sum](https://www.youtube.com/watch?v=F7wqWbqYn9g)

> 🔗 **Practice:** [GFG — Perfect Sum Problem](https://www.geeksforgeeks.org/problems/perfect-sum-problem5633/1) 🔥🔥

**I/P:** `arr = [10, 5, 2, 3, 6]`, `sum = 8`  
**O/P:** `2` (subsets: `{5,3}`, `{2,6}`)

Given a set (array) and a target sum, count the number of **subsets** whose elements sum to the target.

**Examples:**

**Intuition & Approach**

Same structure as Subset Sum — the only change is **what we store** and **how we combine** the two branches: 🔢

| Aspect | Subset Sum | Count of Subsets |
| :--- | :---: | :---: |
| Return type | `boolean` | `int` |
| Combine include + exclude | `\|\|` | `+` |
| Initialisation column 0 | `true` | `1` |
| Initialisation row 0 (j>0) | `false` | `0` |

We traverse elements last-to-first; at each element there are **exactly 2 choices** — exclude (remaining sum unchanged) or include (subtract it). A leaf is **valid** when `n == 0` AND `remaining sum == 0`.

**Recursive Solution**

```java
public class Test {
    public static void main(String[] args) {
        int[] array = { 10, 20, 15, 5 };
        int sum = 25;
        System.out.println(countOfSubsetSum(array, array.length, sum));
    }

    private static int countOfSubsetSum(int[] array, int n, int sum) {
        if (n == 0)
            return (sum == 0) ? 1 : 0;

        return countOfSubsetSum(array, n - 1, sum)                   // Exclude
             + countOfSubsetSum(array, n - 1, sum - array[n - 1]);   // Include
    }
}
```

**⚡ Time Complexity:** Θ(2^n) — full binary recursion tree, 2^n leaf nodes explored.

<details>
<summary><b>🤔 Doubt: Can we prune the recursion tree? Does it improve time complexity?</b></summary>

Yes — two early exits can prune dead branches *(assumes all elements are positive)*:

```java
static int countSubsets(int[] arr, int n, int sum) {
    if (sum == 0) return 1;           // found valid subset, no need to go deeper
    if (n == 0 || sum < 0) return 0; // exhausted elements OR overshot target
    return countSubsets(arr, n - 1, sum) +
            countSubsets(arr, n - 1, sum - arr[n - 1]);
}
```

- `sum == 0` → remaining elements are all positive so they can only overshoot; return `1` immediately.
- `sum < 0` → already overshot; no positive element can recover it; prune the branch.
- **Time complexity: still O(2^n) worst case.** In the worst case (no valid subset, or all elements > target), every branch still runs to depth n before being pruned at the leaf. Pruning only reduces the average-case constant factor.
- **Real optimization → Dynamic Programming:** memoize `(n, sum)` pairs → **O(n × sum)** time, **O(n × sum)** space. Converts exponential to polynomial.

**🎤 How to say it in an interview:**

> *"The base case handles `n == 0`, but we can add two pruning conditions assuming all elements are positive — if `sum` hits 0 we return immediately since no more elements are needed, and if `sum` goes negative we prune the branch since positive elements can't recover it. This doesn't change the worst-case O(2^n) — in cases where no valid subset exists, every branch still runs to depth n. But in practice it cuts a significant portion of the tree early. The real asymptotic improvement would be memoization, which brings it to O(n × sum)."*

---

</details>
<br/>

**DP Tabulation Solution**

Two parameters change: `n` and `sum`. `dp[i][j]` = count of subsets from the first `i` elements with sum `j`.

**Filling Rules:**
- **Base cell — only `dp[0][0] = 1`** (the empty subset sums to 0). Do **not** hardcode the whole `j = 0` column; let the recurrence fill it.
- **First row** (`i = 0`, no elements): `dp[0][j] = 0` for `j > 0` — Java default, no code needed
- **Inner loop runs `j` from `0`**, so column 0 is *computed*, not assumed — this is what makes zeros correct
- If `arr[i-1] > j`: `dp[i][j] = dp[i-1][j]` (can't include, too large)
- Otherwise: `dp[i][j] = dp[i-1][j] + dp[i-1][j - arr[i-1]]` (exclude + include)

```java
static int countSubsets(int[] arr, int n, int sum) {
    final int MOD = 1_000_000_007;
    int[][] dp = new int[n + 1][sum + 1];

    dp[0][0] = 1;   // ONLY base case: empty subset → sum 0. Column 0 fills itself.

    // First row (no elements) is 0 for sum > 0 — Java default, no code needed

    for (int i = 1; i <= n; i++) {
        for (int j = 0; j <= sum; j++) {   // j from 0 — a 0-element then doubles dp[i][0]
            if (arr[i - 1] > j) {  // element > current target sum, can't include it
                dp[i][j] = dp[i - 1][j];                          // exclude only
            } else {
                dp[i][j] = (dp[i - 1][j]                          // exclude
                          + dp[i - 1][j - arr[i - 1]]) % MOD;     // include
            }
        }
    }

    return dp[n][sum];
}
```

**⚡ Time Complexity:** Θ(n × sum) &nbsp;|&nbsp; **💾 Space:** Θ(n × sum)

**Dry-Run: arr = [2, 5, 3], sum = 5**

|  | **0** | **1** | **2** | **3** | **4** | **5** |
|:---|:---|:---|:---|:---|:---|:---|
| **0 items** | 1 | 0 | 0 | 0 | 0 | 0 |
| **{2}** | 1 | 0 | 1 | 0 | 0 | 0 |
| **{2,5}** | 1 | 0 | 1 | 0 | 0 | 1 |
| **{2,5,3}** | 1 | 0 | 1 | 1 | 0 | **2** |

**Result:** dp[3][5] = **2** (subsets: {2,3} and {5})

<img src="img/dp_subset_sum_tree.png" alt="Count subsets recursion tree for [2,5,3], sum 5, with the dp table — answer 2" width="550">

<details>
<summary><b>🐛 Bug: the zero trap — what almost everyone writes instead, and why it fails</b></summary>

The version below is the one that comes out naturally when you convert the recursion to a table. It is **wrong**, and it is wrong in the most dangerous way: it passes every test case whose input contains no `0`.

```java
// ❌️ BROKEN — do not use
static int countSubsets(int[] arr, int n, int sum) {
    int[][] dp = new int[n + 1][sum + 1];

    for (int i = 0; i <= n; i++)       // ❌️ hardcodes the WHOLE j = 0 column
        dp[i][0] = 1;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= sum; j++) {   // ❌️ so j never visits column 0
            if (arr[i - 1] > j) {
                dp[i][j] = dp[i - 1][j];
            } else {
                dp[i][j] = dp[i - 1][j] + dp[i - 1][j - arr[i - 1]];
            }
        }
    }
    return dp[n][sum];
}
```

**Why zeros break it.** Hardcoding `dp[i][0] = 1` claims "exactly one subset sums to 0" — the empty set. But every `0` element can be in or out without changing the sum, so the true count for sum 0 is `2^(#zeros)`. Pinning the column discards them, and because `j` starts at 1 the recurrence never gets a chance to correct it.

**Concrete failure:** `arr = [28,4,3,27,0,24,26]`, `sum = 24`. Correct answer is **2** (`{24}` and `{0,24}`). This version returns **1** — when the `24` element is processed it reads `dp[prev][0]`, nailed to `1` instead of the real `2`, so `{0,24}` is never counted.

**Litmus test — run it before you submit any count DP:** `arr = [0]`, `sum = 0` must return **2** (`{}` and `{0}`). If it returns `1`, you hardcoded the `j = 0` column.

**What the correct version above does instead.** For a `0` element at row `i`, the guard `arr[i-1] > j` is `0 > 0` → false, so it takes the include branch: `dp[i][0] = dp[i-1][0] + dp[i-1][0]` — exactly the `2^(#zeros)` doubling, for free. That only works because the inner loop starts at `j = 0`. ✅

> 💡 **The `% 1_000_000_007` is conditional, the zero handling is not.** Drop the modulo when counts can't overflow `int` (see the Knapsack Master Template's note on modulo); never drop the `dp[0][0] = 1` + `j` from `0` pairing — it is the recurrence, not an optimisation.

---

</details>
<br/>

---

<a id="knap-min-subset-diff"></a>

#### 4. Minimum Subset Sum Difference 🔥

> 🎥 **Watch Video:** [Minimum Subset Sum Difference](https://www.youtube.com/watch?v=-GtpxG6l_Mc)

> 🔗 **Practice:** [GFG — Minimum Sum Partition](https://www.geeksforgeeks.org/problems/minimum-sum-partition3317/1) 🔥

**I/P:** `arr = [1, 6, 11, 5]`  
**O/P:** `1` (partition `{1,5,6}=12` and `{11}=11`, diff = 1)

Given an array, partition it into two subsets S1 and S2 so that `|S1 - S2|` is **minimised**. Return the minimum absolute difference. For `arr = [1,2,7]` the answer is `4`.

**Intuition & Approach**

Let `range = totalSum`. Every element is in exactly one of S1 or S2, so `S1 + S2 = range`. We want to minimise `|S1 - S2|`. Substituting `S2 = range - S1`: 📐

```
|S1 - S2| = |S1 - (range - S1)| = |2*S1 - range| = range - 2*S1
```

(The last step holds because we always define S1 as the **smaller** partition, so S1 ≤ range/2.)

**So the goal is to maximise S1 subject to S1 ≤ range/2**, then compute `range - 2*S1`. Run boolean Subset Sum with capacity = `range`; the **last row** tells us which sums 0..range are achievable as S1. Scan `j = 0 … range/2` for reachable sums and take the smallest `range - 2*j`. 🔍

> 🔑 **Key Insight:** We only iterate `j` up to `range/2`. If S1 were greater than range/2 it would just be S2 with the labels swapped — same absolute difference. Fixing S1 ≤ S2 avoids double-counting.

> 📏 **The sum axis runs `0 … sum_of_array`, not `0 … some given target`.** This is the structural difference from problems 1 and 3, and the thing to notice the moment you identify this pattern:
>
> | | Subset Sum (#1) / Count Subsets (#3) | **Min Subset Sum Diff (#4)** |
> |:---|:---|:---|
> | Target | **given** in the input | **not given** — must be discovered |
> | Table width | `target + 1` | **`range + 1`** where `range = Σ arr[i]` |
> | What you read out | one cell, `T[n][target]` | the **whole last row**, `T[n][0 … range/2]` |
>
> Because no target is supplied, *every* subset sum is a candidate for S1 — so the table must record reachability for **every** value from `0` to `totalSum`, and the answer comes from scanning that last row rather than from a single lookup.
>
> ⚠️ **Complexity consequence:** Θ(n × range) is pseudo-polynomial in the **sum of the elements**, not just `n`. Ten elements of size 10⁹ blow the table up while `n` stays tiny — always check the constraint on `Σ arr[i]`, not only on `n`. (Same caveat as the 0/1 Knapsack NP-hardness note in §6.a.)
>
> 💡 Allocating `range/2 + 1` columns instead of `range + 1` halves the memory and is sufficient, since you never read past `range/2` — the 1-D Last Stone Weight II variant below does exactly that.

**DP Tabulation Solution**

```java
public class Test {
    static int minSubsetSumDiff(int[] arr, int n) {
        int range = 0;
        for (int x : arr) range += x;

        boolean[][] T = new boolean[n + 1][range + 1];
        T[0][0] = true;                       // ONLY seed — identity for '||'
        for (int i = 1; i <= n; i++) {
            for (int j = 0; j <= range; j++) {   // j from 0 — column 0 fills itself
                if (arr[i - 1] <= j) T[i][j] = T[i - 1][j - arr[i - 1]] || T[i - 1][j];
                else                 T[i][j] = T[i - 1][j];
            }
        }

        int min = Integer.MAX_VALUE;
        for (int j = 0; j <= range / 2; j++) {
            if (T[n][j]) min = Math.min(min, range - 2 * j);
        }
        return min;
    }

    public static void main(String[] args) {
        System.out.println(minSubsetSumDiff(new int[]{1, 6, 11, 5}, 4)); // 1
        System.out.println(minSubsetSumDiff(new int[]{1, 2, 7},    3)); // 4
    }
}
```

**⚡ Time Complexity:** O(n × range) &nbsp;|&nbsp; **💾 Space:** O(n × range)

> 📏 **Reminder:** the `j` axis spans `0 … sum_of_array`. Here `range = 1+2+7 = 10`, so the row has 11 cells — no target was given, so every sum has to be tracked.
>
> 💾 **`range/2 + 1` columns would also do** (here just `j = 0…5`). The recurrence only reads **left and up** — `T[i-1][j]` and `T[i-1][j - arr[i-1]]`, never a column above `j` — so the right half is unreachable, not merely unused. The full row is shown below only to make the `j ≤ range/2` filter visible.

**Dry-Run — last row for `arr = [1,2,7]`, `range = 10`:**

| j | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| T[3][j] | T | T | T | T | F | F | F | T | T | T | T |

Candidates with j ≤ 5 (range/2): `j=0 → 10`, `j=1 → 8`, `j=2 → 6`, `j=3 → 4`. Minimum = **4**. ✅

<details>
<summary><b>💡 Insight: half-width table — the complete solution with <code>range = sum/2</code></b></summary>

Applying the 💾 note above: allocate only `sum/2 + 1` columns instead of `sum + 1`. Half the memory, same answer.

```java
class Solution {
    public int minDifference(int arr[]) {
        int n = arr.length, sum = 0;
        for (int k : arr) sum += k;

        int range = sum / 2;                       // table bound = HALF the total
        boolean[][] dp = new boolean[n + 1][range + 1];
        dp[0][0] = true;                           // only seed — identity for '||'

        for (int i = 1; i <= n; i++) {
            for (int j = 0; j <= range; j++) {     // j from 0 — column 0 computed
                if (arr[i - 1] <= j) {
                    dp[i][j] = dp[i - 1][j] || dp[i - 1][j - arr[i - 1]];
                } else {
                    dp[i][j] = dp[i - 1][j];
                }
            }
        }

        int min = Integer.MAX_VALUE;
        for (int j = 0; j <= range; j++) {                    // scan the whole half-table
            if (dp[n][j]) min = Math.min(min, sum - 2 * j);   // readout uses the FULL sum
        }
        return min;
    }
}
```

**⚡ Time:** Θ(n × sum/2) &nbsp;|&nbsp; **💾 Space:** Θ(n × sum/2) — half the full-width version

**Two details that carry the whole method:**

| | Uses | Why |
| :--- | :---: | :--- |
| Table width & loop bound | `range` (= `sum/2`) | S1 is defined as the smaller partition, so it never exceeds `sum/2`. Higher columns are unreachable — the recurrence only reads **left and up**. |
| Readout formula | **`sum`** | The derivation is `\|S1 - S2\| = sum - 2*S1`, stated in terms of the **total**. |

No `j <= range/2` filter is needed at the end — the table *is* the filter, since it only spans `0 … sum/2`.

---

</details>
<br/>

**Same problem in disguise — Last Stone Weight II** ([LeetCode 1049](https://leetcode.com/problems/last-stone-weight-ii/) ⚡). Smashing two stones leaves their weight difference; doing this optimally is equivalent to splitting the stones into two groups and minimising `|S1 - S2|` — i.e. finding the achievable subset sum closest to `sum/2`. The 1-D boolean form:

```java
public static int lastStoneWeightII(int[] stones) {
    int sum = 0;
    for (int s : stones) sum += s;
    int half = sum / 2;
    boolean[] dp = new boolean[half + 1];
    dp[0] = true;
    for (int s : stones)
        for (int j = half; j >= s; j--)
            dp[j] = dp[j] || dp[j - s];
    for (int s1 = half; s1 >= 0; s1--)
        if (dp[s1]) return sum - 2 * s1;
    return 0;
}
```

> 🔗 **Similar Interview Problems**  
> - [LeetCode 2035 — Minimize Sum Difference of Two Subsets](https://leetcode.com/problems/partition-array-into-two-arrays-to-minimize-sum-difference/) — Hard; adds an equal-size constraint, needs meet-in-the-middle ⚡

---

<a id="knap-count-subsets-diff"></a>

#### 5. Count Subsets with a Given Difference 🔥

> 🎥 **Watch Video:** [Count Subsets with a Given Difference](https://www.youtube.com/watch?v=ot_XBHyqpFc)

> 🔗 **Practice:** [GFG — Partitions with Given Difference](https://www.geeksforgeeks.org/problems/partitions-with-given-difference/1) 🔥

**I/P:** `arr = [1, 1, 2, 3], diff = 1`  
**O/P:** `3`

Given an array and a value `diff`, count the number of ways to partition the array into two subsets S1 and S2 (S1 ≥ S2) such that `S1 - S2 = diff`.

**Intuition & Approach**

Two equations with two unknowns: 🧮

```
S1 - S2 = diff       ...(1)
S1 + S2 = totalSum   ...(2)
```

Adding (1) and (2): `2*S1 = diff + totalSum` → `S1 = (diff + totalSum) / 2`.

The problem reduces to: **count subsets of the array that sum to `(diff + totalSum) / 2`** — exactly the Count of Subsets with a Given Sum problem (problem 3). 🎯

**Edge case:** If `(totalSum + diff)` is odd, integer division can't yield an integer S1 → return 0.

> 🔑 **Key Insight:** The algebraic reduction from "given difference" to "given sum" is the entire insight. Once the target S1 is derived, the rest is a verbatim call to the count DP from problem 3 — no code changes.

**DP Tabulation Solution**

```java
public class Test {
    static int countSubsets(int[] arr, int n, int sum) {
        int[][] T = new int[n + 1][sum + 1];
        T[0][0] = 1;                          // ONLY base case — let the loop fill column 0
        for (int i = 1; i <= n; i++) {
            for (int j = 0; j <= sum; j++) {  // start at j=0: a 0-element then doubles T[i][0]
                if (arr[i - 1] <= j) T[i][j] = T[i - 1][j - arr[i - 1]] + T[i - 1][j];
                else                 T[i][j] = T[i - 1][j];
            }
        }
        return T[n][sum];
    }

    static int countWithDiff(int[] arr, int diff) {
        int n = arr.length, totalSum = 0;
        for (int x : arr) totalSum += x;
        if ((totalSum + diff) % 2 != 0) return 0;
        int target = (totalSum + diff) / 2;
        return countSubsets(arr, n, target);
    }

    public static void main(String[] args) {
        System.out.println(countWithDiff(new int[]{1, 1, 2, 3}, 1)); // 3
    }
}
```

**⚡ Time Complexity:** O(n × target), target = (totalSum + diff)/2 &nbsp;|&nbsp; **💾 Space:** O(n × target)

---

<a id="knap-target-sum"></a>

#### 6. Target Sum 🔥

> 🎥 **Watch Video:** [Target Sum](https://www.youtube.com/watch?v=Hw6Ygp3JBYw)

> 🔗 **Practice:** [LeetCode 494 — Target Sum](https://leetcode.com/problems/target-sum/) 🔥

**I/P:** `nums = [1, 1, 2, 3], target = 1`  
**O/P:** `3`

Given `nums` and an integer `target`, count the number of ways to assign a `+` or `-` sign to each element so the resulting expression equals `target`. E.g. `+1 -1 -2 +3`, `-1 +1 -2 +3`, `+1 +1 +2 -3` all equal 1.

**Intuition & Approach**

Split elements by sign: the `+` group forms subset S1, the `−` group forms S2. Then `S1 + S2 = totalSum` and the expression value is `S1 - S2 = target`. This is **exactly** Count Subsets with a Given Difference (problem 5) with `diff = target`, which itself reduces to the count DP of problem 3: ➕➖

```
S1 = (totalSum + target) / 2   →   answer = # subsets summing to S1
```

**Guards:** if `totalSum + target` is **negative** (i.e. `|target| > totalSum`) **or odd**, S1 isn't a valid non-negative integer → return 0.

> 🔑 **Key Insight:** Target Sum looks different (signs, not capacities), but the full chain is: Target Sum → Count Subsets w/ Diff → Count Subsets w/ Sum → 0/1 Knapsack. Each step is at most a 3-line wrapper — no new DP is ever written.

**DP Tabulation Solution** (space-optimized 1-D int `dp[]`)

```java
public class Test {
    public static int findTargetSumWays(int[] nums, int target) {
        int sum = 0;
        for (int n : nums) sum += n;
        if (Math.abs(target) > sum || ((sum + target) & 1) == 1) return 0;

        int s = (sum + target) / 2;         // s = S1
        int[] dp = new int[s + 1];
        dp[0] = 1;
        for (int n : nums)
            for (int j = s; j >= n; j--)    // reverse sweep = 0/1 knapsack
                dp[j] += dp[j - n];
        return dp[s];
    }

    public static void main(String[] args) {
        System.out.println(findTargetSumWays(new int[]{1, 1, 2, 3}, 1)); // 3
        System.out.println(findTargetSumWays(new int[]{1},        1)); // 1
        System.out.println(findTargetSumWays(new int[]{100, 100}, -400)); // 0 (|target| > sum)
    }
}
```

**⚡ Time Complexity:** O(n × s), s = (totalSum + target)/2 &nbsp;|&nbsp; **💾 Space:** O(s)

> 🧩 **Edge Case:** A large-magnitude negative `target` makes `sum + target < 0`, so S1 would be negative — impossible → return 0. `nums=[100,100], target=-400` → `200 − 400 = −200 < 0`. *Taking the absolute value* (a common bug) turns `−200` into a valid-looking `S1 = 100` and overcounts to `2`.

> 📝 **Note:** Last of the 6 knapsack-family variations. The full reduction chain — Target Sum → Count w/ Diff → Count w/ Sum → Subset Sum → 0/1 Knapsack — is the single most reusable pattern in this section.

---

<a id="knap-unbounded"></a>

#### 7. Unbounded Knapsack 🔥🔥

> 🎥 **Watch Video:** [Unbounded Knapsack](https://www.youtube.com/watch?v=aycn9KO8_Ls)

> 🔗 **Practice:** [GFG — Unbounded Knapsack](https://www.geeksforgeeks.org/problems/knapsack-with-duplicate-items4201/1) 🔥🔥

**I/P:** `wt[] = {1, 3, 4, 5}`, `val[] = {1, 4, 5, 7}`, capacity `W = 8`
**O/P:** `11`

Every item has **infinite supply** — you may pick the same item any number of times, as long as it fits within capacity `W`. Maximize total value.

**Intuition & Approach**

In 0-1 Knapsack every item can be included at most once — once you decide to include item `i`, you move on to item `i-1`, because the item is consumed. In **Unbounded Knapsack** an item can be picked repeatedly, so when you choose to include item `i` you **stay at index `i`** (not `i-1`) — the same item remains a candidate on the next call.

| Aspect | 0-1 Knapsack | Unbounded Knapsack |
| :--- | :--- | :--- |
| Item reuse | No — each item used once | Yes — infinite supply |
| On "take" branch | Recurse to `i-1` | Recurse to `i` (same index) |
| Include-branch code | `val[i-1] + t(i-1, w-wt[i-1])` | `val[i-1] + t(i, w-wt[i-1])` |
| Typical problems | Subset sum, 0-1 knapsack | Rod cutting, coin change |

> 🔑 **Key Insight:** The **only** code difference between 0-1 and Unbounded Knapsack is `i-1` → `i` in the "include" branch — the tabulation reuses the **SAME row** `t[i][j - wt[i-1]]` instead of the previous row `t[i-1][...]`. Everything else — base case, initialization, table size — is identical.

**Recursive Solution**

```java
static int unboundedKnapsackRec(int[] wt, int[] val, int n, int W) {
    // Base case: no items or no capacity
    if (n == 0 || W == 0) return 0;

    if (wt[n - 1] <= W) {
        // Include: stay at index n (can reuse same item)
        int include = val[n - 1] + unboundedKnapsackRec(wt, val, n, W - wt[n - 1]);
        // Exclude: move to n-1 (done with this item)
        int exclude = unboundedKnapsackRec(wt, val, n - 1, W);
        return Math.max(include, exclude);
    } else {
        return unboundedKnapsackRec(wt, val, n - 1, W);
    }
}
```

**⚡ Time Complexity:** O(2ⁿ) — exponential overlapping subproblems &nbsp;|&nbsp; **💾 Space:** O(n) — recursion stack

**DP Tabulation Solution**

```java
static int unboundedKnapsack(int[] wt, int[] val, int n, int W) {
    // Seed = identity for Math.max = 0, already given by `new int[][]` — nothing to write
    int[][] t = new int[n + 1][W + 1];

    for (int i = 1; i <= n; i++) {
        for (int j = 0; j <= W; j++) {   // j from 0 — column 0 computed, not assumed
            if (wt[i - 1] <= j) {
                // KEY DIFFERENCE: t[i][j - wt[i-1]] — SAME row, not t[i-1][...]
                t[i][j] = Math.max(val[i - 1] + t[i][j - wt[i - 1]], t[i - 1][j]);
            } else {
                t[i][j] = t[i - 1][j];
            }
        }
    }
    return t[n][W];
}
```

**⚡ Time Complexity:** O(n × W) &nbsp;|&nbsp; **💾 Space:** O(n × W)

**Dry-Run (W = 8, items = [{wt:1,val:1}, {wt:3,val:4}, {wt:4,val:5}, {wt:5,val:7}])**

```
     W:  0  1  2  3  4  5  6  7  8
i=0:     0  0  0  0  0  0  0  0  0
i=1:     0  1  2  3  4  5  6  7  8   (item wt=1,val=1 — pick as many as fit)
i=2:     0  1  2  4  5  6  8  9 10   (item wt=3,val=4)
i=3:     0  1  2  4  5  6  8  9 10
i=4:     0  1  2  4  5  7  8  9 11   ← answer: 11
```

> 📝 **Note:** At `i=4, j=8`: `wt[3]=5 ≤ 8`, compare `val[3] + t[4][3]` = `7 + 4 = 11` vs `t[3][8]` = `10` → `11`.

<details>
<summary><b>🤔 Doubt: Why no <code>dp[0][0] = 1</code> here, like in Target Sum?</b></summary>

Because Unbounded Knapsack **maximises profit**, while Target Sum **counts ways** — the base case always follows *what the cell stores*.

| | Counting DP (Target Sum, Coin Change II) | Max-value DP (this) |
| :--- | :--- | :--- |
| `t[i][j]` holds | number of **ways** to reach `j` | **max profit** at capacity `j` |
| `t[0][0]` | `1` — one way to make 0: pick nothing | `0` — no items ⟹ no profit |
| Recurrence | `t[…] + t[…]` (sum ways) | `max(include, exclude)` |

Seeding `t[0][0] = 1` here would claim *"profit 1 from zero items"* — nonsense. The entire **row 0 and column 0 are `0`**, which a fresh `new int[n+1][W+1]` already gives you, so there is nothing to initialise.

> **Tell:** the seed is always the **identity of your `COMBINE` operator** — `0` for `max`, `1` for `+`, `true` for `||`, `INF` for `min`. `dp[0][0] = 1` appears *only* when the recurrence accumulates ways with `+`. See the [Master Template's Knob 2](#knapsack-master-template) for the full table.

---

</details>
<br/>

> 🔗 **Order-sensitive counterpart:** [§21 Combination Sum IV](#21-combination-sum-iv) — same coin-change shape, but permutations count separately. 🔥

---

<a id="knap-coin-change-count"></a>

#### 8. Coin Change — Count Ways 🔥🔥

> 🎥 **Watch Video:** [Coin Change — Maximum Number of Ways](https://www.youtube.com/watch?v=I4UR2T6Ro3w)

> 🔗 **Practice:** [LeetCode 518 — Coin Change II](https://leetcode.com/problems/coin-change-ii/) 🔥🔥 · [GFG — Coin Change (Count Ways)](https://www.geeksforgeeks.org/problems/coin-change2448/1)

**Problem**

Given an array of coin types (with infinite supply of each) and a target sum, find the **total number of ways** to make the sum.

**Examples:**

| Coins | Sum | Ways | Combinations |
|:---|:---|:---|:---|
| `[1, 2, 3]` | 4 | **4** | {1,1,1,1}, {2,2}, {1,3}, {1,1,2} |
| `[2, 3, 5, 6]` | 10 | **5** | {2,2,2,2,2}, {2,2,3,3}, {2,2,6}, {2,3,5}, {5,5} |

**Recursive Solution**

Similar to 0-1 Knapsack, begin from the last coin and consider two cases:
1. **Exclude** the last coin type: reduce `n` (number of coin types) by 1
2. **Include** the last coin: subtract its value from the sum, keep `n` the same (unbounded supply)

```java
static int count(int[] coins, int n, int sum) {
    if (sum == 0) return 1;     // One way: pick no coin
    if (n == 0) return 0;       // No coins left, sum > 0

    int result = count(coins, n - 1, sum);  // Exclude last coin type

    if (coins[n - 1] <= sum)
        result += count(coins, n, sum - coins[n - 1]);  // Include last coin

    return result;
}
```

> 🔑 **Key Insight:** When including a coin, we pass `n` (not `n-1`) because we have **infinite supply** — the same coin can be used again. When excluding, we pass `n-1` to move to the next coin type.

**Recursive Dry-Run: coins = [1, 2, 3], sum = 4**

**Total recursive calls: 23** (13 internal nodes + 10 base-case leaves)

> 📝 Calls marked with 🟢 are base cases (`sum == 0 → 1`), 🔴 are base cases (`n == 0 → 0`). Duplicate sub-problems (e.g. `count(1,1)` appears **3 times**) show why memoisation helps.

```
count(3, 4) = 4                                                      #1
├── [Exclude coin 3] count(2, 4) = 3                                 #2
│   ├── [Exclude coin 2] count(1, 4) = 1                             #3
│   │   ├── [Exclude coin 1] count(0, 4) = 0  🔴                    #4
│   │   └── [Include coin 1] count(1, 3) = 1                        #5
│   │       ├── [Exclude coin 1] count(0, 3) = 0  🔴                #6
│   │       └── [Include coin 1] count(1, 2) = 1                    #7
│   │           ├── [Exclude coin 1] count(0, 2) = 0  🔴            #8
│   │           └── [Include coin 1] count(1, 1) = 1                #9
│   │               ├── [Exclude coin 1] count(0, 1) = 0  🔴        #10
│   │               └── [Include coin 1] count(1, 0) = 1  🟢        #11  ← {1,1,1,1}
│   └── [Include coin 2] count(2, 2) = 2                            #12
│       ├── [Exclude coin 2] count(1, 2) = 1                        #13  ← duplicate of #7
│       │   ├── [Exclude coin 1] count(0, 2) = 0  🔴                #14
│       │   └── [Include coin 1] count(1, 1) = 1                    #15  ← duplicate of #9
│       │       ├── [Exclude coin 1] count(0, 1) = 0  🔴            #16
│       │       └── [Include coin 1] count(1, 0) = 1  🟢            #17  ← {1,1,2}
│       └── [Include coin 2] count(2, 0) = 1  🟢                    #18  ← {2,2}
└── [Include coin 3] count(3, 1) = 1                                 #19
    └── [Exclude coin 3] count(2, 1) = 1                             #20  (coin 3 > sum 1, no include branch)
        └── [Exclude coin 2] count(1, 1) = 1                        #21  ← duplicate of #9 (coin 2 > sum 1, no include branch)
            ├── [Exclude coin 1] count(0, 1) = 0  🔴                #22
            └── [Include coin 1] count(1, 0) = 1  🟢                #23  ← {1,3}
```

**Reading the 4 combinations from the tree** — each 🟢 leaf (`sum == 0`) represents one valid combination:

| # | Leaf | Coins picked (path from root) | Combination |
|:---|:---|:---|:---|
| 1 | #11 | include 1 → include 1 → include 1 → include 1 | {1, 1, 1, 1} |
| 2 | #17 | include 2 → include 1 → include 1 | {1, 1, 2} |
| 3 | #18 | include 2 → include 2 | {2, 2} |
| 4 | #23 | include 3 → include 1 | {1, 3} |

> 🔑 **Why 23 calls matters:** With memoisation (top-down DP), the 9 duplicate calls are eliminated — each unique `(n, sum)` pair is computed only once, reducing total work to **14 unique sub-problems**. The tabulation below computes exactly the `n × sum = 3 × 4 = 12` internal cells plus the base row/column.

**DP Tabulation Solution**

Two parameters change: `n` (coin types) and `sum`. Create a 2D array `dp[n+1][sum+1]` — the **same `items × capacity` shape as every other table in §6**, straight off the [Master Template](#knapsack-master-template).

`dp[i][j]` = number of combinations to make sum `j` using the first `i` coin types.

**Filling Rules:** (Knob 2 — identity for `+` is `1`)
- **Seed only `dp[0][0] = 1`** (one way to make sum 0: take no coin). The rest of row 0 is `0` — Java default, nothing to write.
- **Column 0 computes itself once `j` starts at `0`** — a positive coin fails the `<= j` guard at `j = 0`, so `dp[i][0] = dp[i-1][0]` carries the `1` down the column.
- **General case:** `dp[i][j] = dp[i-1][j]` (exclude the ith coin) `+ dp[i][j - coins[i-1]]` (if coin value ≤ j, include it — **same `i`**, because Knob 1 is unbounded)

```java
static int count(int[] coins, int n, int sum) {
    int[][] dp = new int[n + 1][sum + 1];
    dp[0][0] = 1;   // ONLY seed: identity for '+'

    for (int i = 1; i <= n; i++) {
        for (int j = 0; j <= sum; j++) {   // j (the SUM axis) from 0 — column 0 computed
            dp[i][j] = dp[i - 1][j];  // Exclude ith coin
            if (coins[i - 1] <= j)
                dp[i][j] += dp[i][j - coins[i - 1]];  // Include ith coin (unbounded → same i)
        }
    }

    return dp[n][sum];
}
```

**⚡ Time Complexity:** Θ(n × sum) &nbsp;|&nbsp; **💾 Space:** Θ(n × sum)

**Dry-Run: coins = [1, 2, 3], sum = 4**

|  | **sum=0** | **sum=1** | **sum=2** | **sum=3** | **sum=4** |
|:---|:---:|:---:|:---:|:---:|:---:|
| **0 coins** | 1 | 0 | 0 | 0 | 0 |
| **{1}** | 1 | 1 | 1 | 1 | 1 |
| **{1,2}** | 1 | 1 | 2 | 2 | 3 |
| **{1,2,3}** | 1 | 1 | 2 | 3 | **4** |

**Example cell dp[2][2]** (coins {1,2}, sum=2):
- Exclude coin 2: `dp[1][2] = 1`
- Include coin 2: coin value 2 ≤ sum 2, so add `dp[2][2 - 2] = dp[2][0] = 1`
- Result: 1 + 1 = **2**

> ⚠️ **The combinations-vs-permutations trap is not in this table.** Here the coin axis is explicit, so a coin type can never be revisited — the count is combinations by construction, whatever order you loop in. Once you collapse to the space-optimized 1-D version below, that axis is gone and coins **must** be the outer loop.

<details>
<summary><b>💡 Insight: Space-optimized 1-D version (Θ(amount) space)</b></summary>

Each cell depends only on the row above (exclude) and the current row (include), so a single 1-D array suffices. Process **coins in the outer loop, amount in the inner** — this is what guarantees *combinations* (order-insensitive) rather than permutations:

```java
static int change(int amount, int[] coins) {
    int[] dp = new int[amount + 1];
    dp[0] = 1;                              // one way to make 0
    for (int coin : coins) {                // coin outer
        for (int a = coin; a <= amount; a++) {  // amount inner (forward)
            dp[a] += dp[a - coin];
        }
    }
    return dp[amount];
}
```

`change(5, [1,2,5])` → `4`. Coin-outer / amount-inner finalizes all combinations using coin 1 before introducing coin 2, so `[1,2]` and `[2,1]` are never double-counted.

> **Rule:** Coins in outer loop → **combinations**. Target in outer loop → **permutations** (Combination Sum IV).

**⚡ Time:** O(n × amount) &nbsp;|&nbsp; **💾 Space:** O(amount)

---

</details>
<br/>

> 🔗 **Order-sensitive counterpart:** [§21 Combination Sum IV](#21-combination-sum-iv) — identical setup, but counts permutations instead of combinations (swap the loop nesting). 🔥

---

<a id="knap-coin-change-min"></a>

#### 9. Coin Change — Min Coins 🔥🔥

> 🎥 **Watch Video:** [Coin Change — Minimum Number of Coins](https://www.youtube.com/watch?v=I-l6PBeERuc)  
> 🎥 **Watch Video:** [Coin Change — Minimum Number of Coins (Contd.)](https://www.youtube.com/watch?v=rMfOgY07TFs)

> 🔗 **Practice:** [LeetCode 322 — Coin Change](https://leetcode.com/problems/coin-change/) 🔥🔥

**Problem**

Given coin denominations (infinite supply) and a value, find the **minimum number of coins** needed to make the value. Return `-1` (or infinite) if not possible.

**Examples:**

| Coins | Value | Min Coins | Explanation |
|:---|:---|:---|:---|
| `[25, 10, 5]` | 30 | **2** | 25 + 5 |
| `[9, 6, 5, 1]` | 11 | **2** | 6 + 5 (greedy gives 9+1+1 = 3 coins!) |
| `[2]` | 3 | **-1** | Not possible |

> ⚠️ **Warning:** The **greedy approach** (always subtract the largest coin) does NOT work for all denominations. For coins `[9, 6, 5, 1]` and value 11, greedy gives 9+1+1 = 3 coins, but the optimal is 6+5 = 2 coins.

**DP Tabulation Solution**

Two parameters change: `n` (coin types) and the target value. Create a 2D array `dp[n+1][value+1]` — the same `items × capacity` table as everything else in §6, straight off the [Master Template](#knapsack-master-template).

`dp[i][j]` = minimum coins to make value `j` using the first `i` coin types.

**Filling Rules:** (Knob 2 — identity for `Math.min` is `INF`)
- **This is the one problem where row 0 is not free.** Java's `0` default asserts *"zero coins make value j"*, which is false — `Arrays.fill(dp[0], INF)` first, **then** `dp[0][0] = 0`.
- **Use `Integer.MAX_VALUE - 1`, never `Integer.MAX_VALUE`.** The recurrence computes `1 + dp[…]`, and `1 + MAX_VALUE` wraps to `Integer.MIN_VALUE` — which then wins every `Math.min` and silently poisons the table. With `MAX_VALUE - 1` the sum saturates at `MAX_VALUE`, loses the `min`, and **no reachability guard is needed**.
- **Column 0 computes itself once `j` starts at `0`** — a positive coin fails the `<= j` guard at `j = 0`, so `dp[i][0] = dp[i-1][0] = 0` carries down.
- **General case:** `dp[i][j] = min(dp[i-1][j], 1 + dp[i][j - coins[i-1]])` — **same `i`** on the include branch (Knob 1 = unbounded).

```java
static int minCoins(int[] coins, int n, int value) {
    final int INF = Integer.MAX_VALUE - 1;   // MAX_VALUE itself overflows on 1 + dp[..]
    int[][] dp = new int[n + 1][value + 1];
    Arrays.fill(dp[0], INF);
    dp[0][0] = 0;   // ONLY seed: identity for 'min'

    for (int i = 1; i <= n; i++) {
        for (int j = 0; j <= value; j++) {   // j (the VALUE axis) from 0 — column 0 computed
            dp[i][j] = dp[i - 1][j];  // Exclude ith coin
            if (coins[i - 1] <= j)
                dp[i][j] = Math.min(dp[i][j], 1 + dp[i][j - coins[i - 1]]);  // Include (unbounded → same i)
        }
    }

    return dp[n][value] == INF ? -1 : dp[n][value];
}
```

**⚡ Time Complexity:** Θ(n × value) &nbsp;|&nbsp; **💾 Space:** Θ(n × value)

> ⚠️ **Don't hand-initialise row 1 as well.** A common variant seeds row 0 *and* row 1 (`dp[1][j] = j % coins[0] == 0 ? j / coins[0] : INF`) and starts `i` at `2`. It produces the right answer, but it is **redundant** — with row 0 seeded and `i` starting at `1`, row 1 computes exactly that formula on its own (`dp[1][j] = min(INF, 1 + dp[1][j - coins[0]])` unrolls to `j / coins[0]` when divisible, `INF` otherwise). The extra row is a second thing to get right for no gain, and it breaks the one-seed rule the whole of §6 runs on.

**Dry-Run: coins = [1, 3, 4], value = 5**

|  | **j=0** | **j=1** | **j=2** | **j=3** | **j=4** | **j=5** |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **0 coins** | 0 | ∞ | ∞ | ∞ | ∞ | ∞ |
| **{1}** | 0 | 1 | 2 | 3 | 4 | 5 |
| **{1,3}** | 0 | 1 | 2 | 1 | 2 | 3 |
| **{1,3,4}** | 0 | 1 | 2 | 1 | 1 | **2** |

**Example cell dp[3][5]** (coins {1,3,4}, value 5):
- Exclude coin 4: `dp[2][5] = 3` (1+1+3)
- Include coin 4: 4 ≤ 5, so `1 + dp[3][5-4] = 1 + dp[3][1] = 1 + 1 = 2`
- Result: `min(3, 2) = ` **2** (coins 1 + 4)

<details>
<summary><b>💡 Insight: The 1-D formulation — recursion → Θ(value) space</b></summary>

**Recursion — one changing parameter**

Drop the coin axis and only the remaining value changes: for every coin ≤ the remaining value, subtract it and recurse. Take the `min` across all choices. This is the recursion the 1-D table below memoises — note it never tracks *which* coins are still available, because with unbounded supply every coin is always available.

```java
static int minCoins(int[] coins, int n, int value) {
    if (value == 0) return 0;

    int result = Integer.MAX_VALUE;
    for (int i = 0; i < n; i++) {
        if (coins[i] <= value) {
            int subResult = minCoins(coins, n, value - coins[i]);
            if (subResult != Integer.MAX_VALUE)
                result = Math.min(result, subResult + 1);
        }
    }
    return result;
}
```

**⚡ Time Complexity:** Exponential (many overlapping subproblems)

**DP — one array**

Every cell reads only the row above (exclude) and the current row (include), so one array suffices. Unlike Coin Change II, **loop order is free here** — `min` doesn't care about combinations vs permutations, only about the count:

```java
static int minCoins(int[] coins, int n, int value) {
    int[] dp = new int[value + 1];
    Arrays.fill(dp, value + 1);   // sentinel > any real answer
    dp[0] = 0;

    for (int j = 1; j <= value; j++)
        for (int coin : coins)
            if (coin <= j)
                dp[j] = Math.min(dp[j], 1 + dp[j - coin]);

    return dp[value] > value ? -1 : dp[value];
}
```

> 💡 **`value+1` sentinel beats `Integer.MAX_VALUE - 1`.** You can never need more than `value` coins (every coin is ≥ 1), so `value + 1` is unreachable-but-small: `1 + dp[…]` cannot overflow *at all*, rather than merely surviving it, and the final check becomes a plain `> value` comparison.

**⚡ Time:** Θ(n × value) &nbsp;|&nbsp; **💾 Space:** Θ(value)

---

</details>
<br/>

<details>
<summary><b>🤔 Doubt: Why does Coin Change II (count combos) use a different DP table orientation than Combination Sum IV (count perms)?</b></summary>

This is the most confusing distinction in DP counting problems:

**Coin Change II — Count Combinations (problem 8):**
```java
for (int coin : coins)          // outer: coin types
    for (int i = coin; i <= amount; i++)  // inner: amounts
        dp[i] += dp[i - coin];
```
By iterating coins in the outer loop, each coin is considered "as a type" before moving to the next. This prevents counting `[1,2]` and `[2,1]` as different — you can only add coin 2 after you've finalized all combinations using coin 1.

**Combination Sum IV — Count Permutations:**
```java
for (int i = 1; i <= target; i++)   // outer: amounts
    for (int num : nums)             // inner: all nums
        dp[i] += dp[i - num];
```
By iterating amounts in the outer loop, at each amount we try every num — so for amount=3, we count both `[1,2]` (using dp[2] which already includes the path via coin 2 first) and `[2,1]` (using dp[1] which used coin 1 first). Order is preserved.

**Rule to remember:**
- Coins in outer loop → combinations (order doesn't matter)
- Target in outer loop → permutations (order matters)

---

</details>
<br/>

> 🔗 **Similar Interview Problems**
> - [LeetCode 983 — Minimum Cost For Tickets](https://leetcode.com/problems/minimum-cost-for-tickets/) — min-cost coverage DP ⚡

---

<a id="knap-rod-cutting"></a>

#### 10. Rod Cutting — Price-Based 🔥🔥

> 🎥 **Watch Video:** [Rod Cutting Problem](https://www.youtube.com/watch?v=SZqAQLjDsag)

> 🔗 **Practice:** [GFG — Rod Cutting](https://www.geeksforgeeks.org/problems/rod-cutting0840/1) 🔥🔥

**I/P:** `price = [1, 5, 8, 9, 10, 17, 17, 20]`, `n = 8` (`price[i]` = value of a piece of length `i+1`)
**O/P:** `22` (cut into lengths 2 + 6 → 5 + 17)

Given a rod of length `n` and a `price[]` array where `price[i]` is the value of a piece of length `i + 1`, cut the rod to **maximize total revenue**. Pieces of the same length may repeat, so this is a textbook **unbounded knapsack**.

**Intuition & Approach**

Map it to Unbounded Knapsack: piece **lengths are the weights**, **prices are the values**, and the total rod length `n` is the **capacity**. Because a rod of length 4 can be cut as `1+1+1+1` or `2+2`, each length may be reused unlimited times.

| Knapsack Variable | Rod Cutting Equivalent |
| :--- | :--- |
| `weights[]` | Piece lengths `[1, 2, …, n]` |
| `values[]` | Piece prices `price[]` |
| Capacity `W` | Rod length `n` |

> 🔑 **Key Insight:** Since allowed lengths are `1..n`, no explicit weight array is needed — length `len` maps to `price[len-1]`. The single unbounded twist is `dp[i - len]` (**same rod**, reuse allowed), not a "previous item" reference.

**DP Tabulation Solution — 1-D (max revenue)**

```java
static int cutRod(int[] price, int n) {
    int[] dp = new int[n + 1];          // dp[i] = max revenue for a rod of length i
    for (int len = 1; len <= n; len++) {      // each cut length (unbounded item)
        for (int c = len; c <= n; c++) {      // capacity, forward → reuse allowed
            dp[c] = Math.max(dp[c], price[len - 1] + dp[c - len]);
        }
    }
    return dp[n];
}
```

**⚡ Time Complexity:** O(n²) &nbsp;|&nbsp; **💾 Space:** O(n)

**Dry-Run: price = [1, 5, 8, 9, 10, 17, 17, 20], n = 8**

```
     c:   0  1  2  3  4  5  6  7  8
len=1:    0  1  2  3  4  5  6  7  8   (all length-1 pieces)
len=2:    0  1  5  6 10 11 15 16 20   (price[1]=5 dominates 1+1)
len=3:    0  1  5  8 10 13 16 18 21
len=6:    0  1  5  8 10 13 17 18 22   ← length 6 (price 17) + length 2 (price 5) = 22
```

> 📝 **Note:** Best cut for `n=8` is length 2 + length 6 = `5 + 17 = 22`, beating eight length-1 pieces (revenue 8) or a single length-8 piece (revenue 20).

> 💡 **Don't confuse the two:** Rod Cutting (this problem) maximizes **revenue** given a price per length; **Maximum Cuts in a Rod** (problem 11) maximizes the **count of pieces** for fixed cut sizes `{a, b, c}`. Same "rod cutting" name, opposite objective.

> 🔗 **Similar Interview Problems**
> - [LeetCode 343 — Integer Break](https://leetcode.com/problems/integer-break/) — cut `n` to maximise product ⚡

---

<a id="knap-max-cuts-rod"></a>

#### 11. Maximum Cuts in a Rod 💤

> 🔗 **Practice:** [GFG — Maximize The Cut Segments](https://www.geeksforgeeks.org/problems/cutted-segments1642/1) 💤

Rod of length `n` and three allowed cut sizes `a`, `b`, `c` — cut it into the **maximum number of pieces**, every piece of length `a`, `b` or `c`. Unbounded (each size reusable without limit), objective = **max count**, so the recurrence is `dp[i] = max(dp[i - size] + 1)` over the three sizes.

| n | a, b, c | Output | Why |
|:---|:---|:---|:---|
| 5 | 1, 2, 3 | **5** | five 1s |
| 23 | 12, 11, 13 | **2** | 12 + 11 |
| 3 | 2, 4, 2 | **-1** | impossible |

**Recursion**

Base cases: `n == 0` → `0` (rod fully consumed), `n < 0` → `-1` (the last cut overshot). Otherwise recurse on all three cut sizes, take the max, and add `1` for the cut just made — propagating `-1` if every branch failed.

```java
static int maxCuts(int n, int a, int b, int c) {
    if (n == 0) return 0;   // rod fully cut
    if (n < 0)  return -1;  // invalid — last cut overshot

    int res = Math.max(maxCuts(n - a, a, b, c),
              Math.max(maxCuts(n - b, a, b, c),
                       maxCuts(n - c, a, b, c)));

    return res == -1 ? -1 : res + 1;
}
```

**⚡ Time:** O(3ⁿ) — three branches per call &nbsp;|&nbsp; **💾 Space:** O(n) recursion depth

**DP Tabulation (1-D)** — only the remaining length changes, so `dp[n + 1]` suffices.

```java
static int maxCuts(int n, int a, int b, int c) {
    int[] dp = new int[n + 1];
    dp[0] = 0;

    for (int i = 1; i <= n; i++) {
        dp[i] = -1;   // unreachable until some valid cut proves otherwise

        if (i >= a && dp[i - a] != -1)
            dp[i] = Math.max(dp[i], dp[i - a] + 1);
        if (i >= b && dp[i - b] != -1)
            dp[i] = Math.max(dp[i], dp[i - b] + 1);
        if (i >= c && dp[i - c] != -1)
            dp[i] = Math.max(dp[i], dp[i - c] + 1);
    }

    return dp[n];
}
```

**⚡ Time:** Θ(n) &nbsp;|&nbsp; **💾 Space:** Θ(n)

> ⚠️ **The `-1` sentinel is the whole problem — guard every read.** Drop the `dp[i - a] != -1` checks and `-1 + 1 = 0` silently fabricates a valid cutting: with `n = 5` and every cut size `2`, `dp[5]` comes out positive instead of `-1`. This is the **third** unreachability convention in §6.b — `Integer.MAX_VALUE - 1` *saturates* (#9, 2-D), `value + 1` *cannot overflow* (#9, 1-D), `-1` *must be guarded on read*. Pick one per problem and stay inside it.

> 🔢 **The GFG judge expects `0`, not `-1`**, for the impossible case — clamp with `Math.max(answer, 0)` before submitting.

---

<a id="knap-perfect-squares"></a>

#### 12. Perfect Squares 🔥

> 🔗 **Practice:** [LeetCode 279 — Perfect Squares](https://leetcode.com/problems/perfect-squares/) 🔥

**I/P:** `n = 12` → **O/P:** `3` (4 + 4 + 4) &nbsp;·&nbsp; **I/P:** `n = 13` → **O/P:** `2` (4 + 9)

Given an integer `n`, return the least number of perfect-square numbers (1, 4, 9, 16, …) that sum to `n`.

**Intuition & Approach**

> 🔑 **Key Insight:** This is a **coin-change-min variant** where the "coins" are the perfect squares `≤ n` (1, 4, 9, 16, …) and the target is `n`. Each square can be reused unlimited times → unbounded knapsack minimizing count.

**Algorithm:**
1. `dp[i]` = min squares summing to `i`; init to infinity, `dp[0] = 0`.
2. For each `i` from 1 to `n`, try every square `j*j ≤ i`: `dp[i] = min(dp[i], dp[i - j*j] + 1)`.
3. Return `dp[n]`.

**DP Tabulation Solution**

```java
public static int numSquares(int n) {
    int[] dp = new int[n + 1];
    java.util.Arrays.fill(dp, Integer.MAX_VALUE);
    dp[0] = 0;
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j * j <= i; j++) {
            dp[i] = Math.min(dp[i], dp[i - j * j] + 1);
        }
    }
    return dp[n];
}
```

**⚡ Time Complexity:** O(n√n) &nbsp;|&nbsp; **💾 Space:** O(n)

> 📝 **Note:** The inner loop generates the "coins" (squares) on the fly rather than from a fixed array — `j*j` enumerates `1, 4, 9, …` up to `i`. For `n=13`: `dp[13] = dp[13-9] + 1 = dp[4] + 1 = 1 + 1 = 2`.

---

## 🟣 MCM & Partition DP 🔥🔥

> 🧩 **Pattern:** interval / partition DP — over a range `[i, j]`, try **every split point `k`**, solve the two sub-ranges, and combine with a problem-specific cost. `dp[i][j]` over ranges; usually **memoized top-down** or filled **diagonally** (by increasing gap). MCM is the parent; palindrome partitioning, burst balloons, and egg drop are reskins.

<a id="7-mcm"></a>
## 7. Matrix Chain Multiplication (MCM) & Partition DP 🔥🔥

<a id="mcm-intro"></a>

### 📖 Intro — The MCM Interval Template

**Matrix Chain Multiplication (MCM)** is not one problem — it is the seed of an entire **interval-DP family**. Every member shares the same shape: you are handed a **string or array**, you try **every internal partition point `k`** in a range `[i, j]`, and you **combine the answers from the left half and the right half plus a merge cost**. Learn the skeleton once; only three knobs change per problem.

> 🔑 **Key Insight:** Whenever you see a string/array that can be partitioned at **any internal index `k`**, where each partition produces two **independent** subproblems that you then combine — **you are in MCM territory**.

#### Identification Checklist — 5 Signals

1. 📥 Input is a **string or array**.
2. ✂️ You try **all ways to split** it.
3. 🔀 Splitting at `k` gives two subproblems: `[i..k]` and `[k+1..j]`.
4. ➕ You **combine** both halves with a merge cost `cost(i, k, j)`.
5. 🏆 You take `min` (or `max`, or `count`, or a boolean) over **all** `k`.

If all five fire, reach for the interval template below.

#### The MCM General Format — Interview Signature Pattern

```java
int solve(int[] arr, int i, int j) {
    // Step 2: Base condition — problem-specific
    if (i >= j) return 0;           // single element / empty interval

    int ans = Integer.MAX_VALUE;    // or MIN_VALUE / 0 depending on question

    // Step 3: Try every partition point k, from i to j-1
    for (int k = i; k < j; k++) {

        // Step 4: Temp answer for this split
        int tempAns = solve(arr, i, k)        // left subproblem
                    + solve(arr, k + 1, j)    // right subproblem
                    + cost(arr, i, k, j);     // merge cost (problem-specific)

        ans = Math.min(ans, tempAns);         // aggregate (problem-specific)
    }
    return ans;
}
```

> 📝 **Note:** Only **three things** change across the whole family: the **base case**, the **aggregate** (`min` / `max` / `sum` / boolean), and the **`cost(i, k, j)`** term. The `i..k` / `k+1..j` split and the `for k` loop are **identical** in every MCM problem — memorise them once.

#### The 4 Steps Applied to Every MCM Problem

| Step | What to Do | MCM Specific |
|:---:|:---|:---|
| 1 | Find `i` and `j` (left/right boundaries) | `i=1`, `j=n-1` (matrix dim indices) |
| 2 | Write the base condition | `i >= j → return 0` |
| 3 | Run `k` from `i` to `j-1` | `for (k=i; k<j; k++)` |
| 4 | Compute `tempAns`, aggregate | `arr[i-1]*arr[k]*arr[j]`, take `min` |

#### Family Map — Only `cost` & `combine` Change

| Family Member | Merge `cost(i,k,j)` | Combine / Aggregate |
|:---|:---|:---|
| **Matrix Chain Multiplication** | `arr[i-1] * arr[k] * arr[j]` | `min` |
| **Palindrome Partitioning** (min cuts) | `1 + cut` (only if a split is needed) | `min` |
| **Boolean Parenthesization** | evaluate the operator at `k` | `count` of True / False ways |
| **Burst Balloons** | `nums[i] * nums[k] * nums[j]` | `max` |
| **Egg Drop** | `1 + max(break, survive)` | `min` |

> 🧠 **In Simple Words:** Pick the "last operation" — the last multiplication, the last cut, the last balloon to burst — try it at every position `k`, recursively solve the two sides, add the merge cost, and keep the best. The template never changes; only *what you pay to merge* and *what "best" means* do.

---

<a id="7a-mcm-core"></a>

### 7.a Matrix Chain Multiplication (Core) 🔥🔥

> 🎥 **Watch Video:** [MCM — Introduction, Identification & General Format](https://www.youtube.com/watch?v=D7AFvtnDeMU)  
> 🎥 **Watch Video:** [MCM — Recursive](https://www.youtube.com/watch?v=kMK148J9qEE)  
> 🎥 **Watch Video:** [MCM — Memoization](https://www.youtube.com/watch?v=9uUVFNOT3_Y)

> 🔗 **Practice:** [GFG — Matrix Chain Multiplication](https://www.geeksforgeeks.org/problems/matrix-chain-multiplication0303/1) 🔥🔥

**I/P:** `arr = [2, 1, 3, 4]` → matrices M₁(2×1), M₂(1×3), M₃(3×4)  
**O/P:** `20` — bracket as M₁×(M₂×M₃)

#### Problem

Given an array of size `n` representing the dimensions of `n-1` matrices, find the **minimum number of scalar multiplications** needed to multiply the entire chain.

**Matrix representation:** Array `[a₀, a₁, a₂, ..., aₙ₋₁]` represents matrices M₁(a₀×a₁), M₂(a₁×a₂), ..., Mₙ₋₁(aₙ₋₂×aₙ₋₁).

**Examples:**

| Array | Matrices | Min Multiplications |
|:---|:---|:---|
| `[2, 1, 3, 4]` | M₁(2×1), M₂(1×3), M₃(3×4) | **20** |
| `[2, 1, 3]` | M₁(2×1), M₂(1×3) | **6** |
| `[3, 4]` | M₁(3×4) | **0** (single matrix) |

> 🔑 **Key Insight:** The order of multiplication matters! For `[2, 1, 3, 4]`:  
> - (M₁×M₂)×M₃ = 2×1×3 + 2×3×4 = 6 + 24 = **30**  
> - M₁×(M₂×M₃) = 1×3×4 + 2×1×4 = 12 + 8 = **20** (optimal)

The result matrix is identical either way — but the scalar-multiplication *cost* differs by 50%. MCM finds the parenthesisation that minimises that cost.

#### Recursive Solution

Try all possible positions for the **first partition** of the chain. For a partition at position `k`:
- Left subchain: indices `i` to `k`
- Right subchain: indices `k` to `j`
- Cost of combining the two resulting matrices: `arr[i] × arr[k] × arr[j]`

```java
static int mcm(int[] arr, int i, int j) {
    if (i + 1 == j) return 0;  // Single matrix

    int result = Integer.MAX_VALUE;
    for (int k = i + 1; k < j; k++) {
        int cost = mcm(arr, i, k) + mcm(arr, k, j) + arr[i] * arr[k] * arr[j];
        result = Math.min(result, cost);
    }
    return result;
}
// Call: mcm(arr, 0, n - 1)
```

**⚡ Time Complexity:** O(2ⁿ) — exponential, overlapping subproblems &nbsp;|&nbsp; **💾 Auxiliary Space:** O(n) — recursion stack

#### Memoization

Two variables change across every recursive call: `i` and `j`. The array `arr` stays constant, so it is **not** an axis of the cache. The memo is therefore a 2D table `t[i][j]` of size `n × n`, initialised to `-1` (the "not yet computed" sentinel).

```java
public class Test {
    static int[][] t;

    static int mcm(int[] arr, int i, int j) {
        if (i + 1 == j) return 0;              // single matrix
        if (t[i][j] != -1) return t[i][j];

        int result = Integer.MAX_VALUE;
        for (int k = i + 1; k < j; k++) {
            int cost = mcm(arr, i, k)
                     + mcm(arr, k, j)
                     + arr[i] * arr[k] * arr[j];
            result = Math.min(result, cost);
        }
        return t[i][j] = result;
    }

    public static void main(String[] args) {
        int[] arr = {2, 1, 3, 4};
        int n = arr.length;
        t = new int[n][n];
        for (int[] row : t) java.util.Arrays.fill(row, -1);
        System.out.println(mcm(arr, 0, n - 1)); // Output: 20
    }
}
```

**⚡ Time Complexity:** O(n³) — n² states × O(n) work per state &nbsp;|&nbsp; **💾 Auxiliary Space:** O(n²) table + O(n) stack

<details>
<summary><b>💡 Insight: Can we skip the <code>-1</code> fill and use <code>0</code> as the "uncomputed" sentinel?</b></summary>

**Yes — for MCM specifically.** And the reasoning generalizes into a clean rule.

**Why 0 is safe here:**

- The base case `if (i + 1 == j) return 0` returns **before** the memo write, so a base state's `0` is **never stored** in `t`.
- Every state we actually memoize has more than one matrix, and its value is `arr[i]*arr[k]*arr[j] + left + right`. With all matrix dimensions ≥ 1, the combining term is **always ≥ 1** → every cached value is **strictly positive**.

So `0` can never be a legitimately-cached value, and `if (t[i][j] != 0) return t[i][j];` yields **zero false cache hits**.

**The general rule (sharper than "0 can't be the result"):**

> Use `0` as the sentinel only if **0 can never be the value of any memoized *subproblem* state** — not just the final answer. You cache subproblems, and one false hit on *any* sub-state silently corrupts everything above it.

Cases where `0` is a real sub-state value and you **must** use `-1` (or another scheme):
- **Counting DP** — "0 ways" is valid for some sub-state.
- **Boolean DP** stored as 0/1 — `0 = false` is valid.
- **Min-cost where a piece can legitimately cost 0.**

**⚠️ Don't do it for "performance":**

- `Arrays.fill` is **O(n²)**; MCM is **O(n³)** → the fill is ~1% of the work (10⁴ vs 10⁶ at n=100). It is *not* significant overhead.
- `new int[n][n]` **already zero-initializes** the array (JVM-mandated). Choosing the `0`-sentinel saves you **only one extra `Arrays.fill` pass** — JIT-vectorized and already dwarfed by the cubic algorithm.

**What should drive the choice — correctness and not-having-to-think, not speed:**

| | `-1` sentinel | `0` sentinel |
|---|---|---|
| Works regardless of value domain | ✅ always | ❌️ only if you *prove* no state is 0 |
| Reasoning cost per problem | none | must verify base-case-not-memoized + all states > 0 |
| Failure mode if you're wrong | — | **silent wrong answer** (false cache hit), hardest bug to spot |
| Perf difference | one O(n²) fill | saves that fill — negligible vs O(n³) |

The asymmetry is the point: being wrong with `0` costs a **silent correctness bug**; being "wrong" with `-1` costs a **1% pass**. Optimizing the cheap side of that trade is a bad deal.

---

</details>
<br/>

#### DP Tabulation (Diagonal Filling)

Like the game strategy problem, fill the table **diagonally** — smaller gaps first. Cell `dp[i][j]` needs `dp[i][k]` and `dp[k][j]`, both of which sit on **shorter** intervals, so intervals of length `g` must be computed before length `g+1`.

```java
static int mcm(int[] arr, int n) {
    int[][] dp = new int[n][n];

    // Gap 1: single matrices, cost = 0
    for (int i = 0; i < n - 1; i++)
        dp[i][i + 1] = 0;

    // Fill for increasing gaps
    for (int gap = 2; gap < n; gap++) {
        for (int i = 0; i + gap < n; i++) {
            int j = i + gap;
            dp[i][j] = Integer.MAX_VALUE;
            for (int k = i + 1; k < j; k++) {
                int cost = dp[i][k] + dp[k][j] + arr[i] * arr[k] * arr[j];
                dp[i][j] = Math.min(dp[i][j], cost);
            }
        }
    }

    return dp[0][n - 1];
}
```

**⚡ Time Complexity:** O(n³) &nbsp;|&nbsp; **💾 Auxiliary Space:** Θ(n²)

#### Dry-Run: arr = [2, 1, 3, 4]

**Table (4×4):**

|  | 0 | 1 | 2 | 3 |
|:---|:---|:---|:---|:---|
| **0** | — | 0 | 6 | **20** |
| **1** | — | — | 0 | 12 |
| **2** | — | — | — | 0 |

**Gap 2 computations:**
- dp[0][2]: k=1 → dp[0][1] + dp[1][2] + 2×1×3 = 0+0+6 = **6**
- dp[1][3]: k=2 → dp[1][2] + dp[2][3] + 1×3×4 = 0+0+12 = **12**

**Gap 3 computation:**
- dp[0][3]:
  - k=1 → dp[0][1] + dp[1][3] + 2×1×4 = 0+12+8 = **20**
  - k=2 → dp[0][2] + dp[2][3] + 2×3×4 = 6+0+24 = **30**
  - min(20, 30) = **20**

<img src="img/dp_mcm_diagonal_fill.png" alt="MCM — Diagonal Fill Order" width="700"/>

---

<a id="7b-mcm-variations"></a>
### 7.b MCM Family — Variations 🔥🔥

Every problem below is the **same interval recursion** from the [MCM template](#mcm-intro) — pick a split point `k` in a range, solve both sides, combine — with only the base case, the aggregate, and `cost(i,k,j)` changing (see the [Family Map](#mcm-intro) above). The concept map:

```mermaid
graph TD
    MCM["MCM Interval Template<br/>try every split k in [i,j]"]
    PP["Palindrome Partitioning<br/>min cuts"]
    BP["Boolean Parenthesization<br/>count ways → True"]
    SS["Scrambled String<br/>split ± swap (bool)"]
    BB["Burst Balloons<br/>k burst last, max coins"]
    ED["Egg Dropping<br/>minimax over floors"]

    MCM --> PP
    MCM --> BP
    MCM --> SS
    MCM --> BB
    MCM --> ED

    classDef core fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef derived fill:#0891B2,stroke:#0891B2,color:#fff
    classDef leaf fill:#059669,stroke:#059669,color:#fff

    class MCM core
    class PP,BP,BB derived
    class SS,ED leaf
```

> 🔑 **Interview tell:** *"a string/array + try every partition point in a range + combine the two halves"* → reach for this template. Most are cleanest **memoized top-down**; the exception is Palindrome Partitioning, whose 1-D **front-partition** form is the accepted O(n²).

---

<a id="mcm-palindrome-partition"></a>

#### 1. Palindrome Partitioning — Min Cuts 🔥🔥

> 🎥 **Watch Video:** [Palindrome Partitioning — Recursive](https://www.youtube.com/watch?v=szKVpQtBHh8)  
> 🎥 **Watch Video:** [Palindrome Partitioning — Memoization](https://www.youtube.com/watch?v=fOUlNlawdAU)  
> 🎥 **Watch Video:** [Palindrome Partitioning — Memoized Optimisation](https://www.youtube.com/watch?v=9h10fqkI7Nk)  
> 🎥 **Watch Video:** [Striver — DP 53. Palindrome Partitioning II | Front Partition](https://www.youtube.com/watch?v=_H8V5hJUGd0)

> 🔗 **Practice:** [GFG — Palindrome Partitioning](https://www.geeksforgeeks.org/problems/palindromic-patitioning4845/1) 🔥🔥 · [LeetCode 132 — Palindrome Partitioning II](https://leetcode.com/problems/palindrome-partitioning-ii/)

**I/P:** `s = "nitik"`  
**O/P:** `2` — cut as `n | iti | k`, each piece a palindrome  

Given a string, find the **minimum number of cuts** so that every partition is a palindrome. `"nitin"` needs `0` cuts (already a palindrome); `"ABCD"` needs `3`.

**Intuition & Approach**

Direct application of the MCM general format on a string: instead of minimizing multiplication cost, minimize partition **cuts**. Set `i = 0`, `j = n-1`, and let the `k` loop try every partition point in `[i..j]`. Each cut costs `+1`, so the structure is `1 + solve(i, k) + solve(k+1, j)`. The **extra base case** is the whole game: if `s[i..j]` is already a palindrome, return `0` — no cut needed.

| MCM piece | Palindrome-partition mapping |
|---|---|
| Range `(i, j)` | Character indices, not matrix indices |
| `k` loop | Every partition point in `[i..j-1]` |
| Combine cost | `1 + solve(i,k) + solve(k+1,j)` |
| Base short-circuit | `isPalindrome(i,j)` → `0` |

> 🔑 **Key Insight:** Split on every `k`, pay `+1` per cut, recurse both halves — but short-circuit to `0` the moment the full range is already a palindrome. That short-circuit is what makes the answer small.

**Recursive Solution**

```java
public class Test {
    static boolean isPalindrome(String s, int i, int j) {
        while (i < j) {
            if (s.charAt(i) != s.charAt(j)) return false;
            i++; j--;
        }
        return true;
    }

    static int solve(String s, int i, int j) {
        if (i >= j) return 0;
        if (isPalindrome(s, i, j)) return 0;

        int ans = Integer.MAX_VALUE;
        for (int k = i; k < j; k++) {
            int tempAns = 1 + solve(s, i, k) + solve(s, k + 1, j);
            ans = Math.min(ans, tempAns);
        }
        return ans;
    }

    public static void main(String[] args) {
        System.out.println(solve("nitik", 0, 4)); // Output: 2
        System.out.println(solve("nitin", 0, 4)); // Output: 0
    }
}
```

**⚡ Time Complexity:** O(2ⁿ) — exponential overlapping subproblems &nbsp;|&nbsp; **💾 Space:** O(n) recursion stack

**Memoization (2-D interval)**

```java
public class Test {
    static int[][] dp;

    // isPalindrome(s, i, j) — same two-pointer helper as above

    static int solve(String s, int i, int j) {
        if (i >= j) return 0;
        if (dp[i][j] != -1) return dp[i][j];         // memo check FIRST
        if (isPalindrome(s, i, j)) return dp[i][j] = 0; // cache the 0!

        int ans = Integer.MAX_VALUE;
        for (int k = i; k < j; k++) {
            int tempAns = 1 + solve(s, i, k) + solve(s, k + 1, j);
            ans = Math.min(ans, tempAns);
        }
        return dp[i][j] = ans;
    }
}
```

**⚡ Time Complexity:** O(n³) — n² states × O(n) per state &nbsp;|&nbsp; **💾 Space:** O(n²) dp + O(n) stack

<details>
<summary><b>⚠️ TLE Fix: the O(n³) MCM recurrence TLEs on GFG / LC 132 — use Front Partition</b></summary>

Two details in the 2-D memoization above are not interchangeable: the **memo check must go _before_ the palindrome check** (a cached `(i,j)` must return in O(1), else every revisit pays an O(n) scan), and you must **write the cache on the short-circuit** — `return dp[i][j] = 0;`, not `return 0;`. A bare `return 0` leaves `dp[i][j] = -1`, so palindrome ranges are never memoized and get re-scanned, silently degrading toward O(n⁴). Caching `0` is safe because a non-palindrome range always needs ≥ 1 cut.

But even done perfectly, the O(n³) 2-D interval approach **TLEs on GFG / LC 132** (their `n` is sized to reject it). The accepted solution is the **Front Partition DP** below — it collapses the 2-D state `(i,j)` to a 1-D suffix state, valid here only because each cut costs a uniform `+1`.

---

</details>
<br/>

**Optimized — Front Partition (Accepted) 🔥**

Instead of a 2-D interval `(i,j)`, use a **1-D suffix state**: `f(i)` = min cuts for `s[i..n-1]`. For each start `i`, try every `j` where `s[i..j]` is a palindrome and take `1 + f(j+1)`. The recurrence adds `+1` for the final piece too, so it over-counts by exactly one cut — hence the answer is `f(0) - 1`.

**Front Partition (Recursive):**

```java
class Solution {
    // isPalindrome(s, i, j) — same two-pointer helper as above

    // min cuts for suffix s[i..n-1] (over-counts a trailing cut; fixed by -1 in caller)
    static int solve(int i, String s) {
        int n = s.length();
        if (i == n) return 0;                    // empty suffix — no cut
        int minCost = Integer.MAX_VALUE;
        for (int j = i; j < n; j++) {            // last piece = s[i..j]
            if (isPalindrome(s, i, j)) {
                int cost = 1 + solve(j + 1, s);  // +1 cut after this palindrome piece
                minCost = Math.min(minCost, cost);
            }
        }
        return minCost;
    }

    static int palPartition(String s) {
        return solve(0, s) - 1;                  // -1: the final piece adds an extra cut
    }
}
```

**Front Partition (Tabulation):**

```java
class Solution {
    // isPalindrome(s, i, j) — same two-pointer helper as above

    static int palPartition(String s) {
        int n = s.length();
        int[] dp = new int[n + 1];            // dp[i] = min cuts for s[i..n-1]
        dp[n] = 0;                            // base: empty suffix needs 0 cuts
        for (int i = n - 1; i >= 0; i--) {
            int minCost = Integer.MAX_VALUE;
            for (int j = i; j < n; j++) {     // last piece = s[i..j]
                if (isPalindrome(s, i, j)) {
                    int cost = 1 + dp[j + 1];
                    minCost = Math.min(minCost, cost);
                }
            }
            dp[i] = minCost;
        }
        return dp[0] - 1;                     // -1: recurrence over-counts the final cut
    }
}
```

**⚡ Time Complexity:** O(n³) as written (O(n²) loop × O(n) inline `isPalindrome`), but the constant is far smaller than the MCM recursion, so it **passes where the 2-D version TLEs**. Precompute a boolean `isPal[i][j]` table once to make it a clean **O(n²)**. &nbsp;|&nbsp; **💾 Space:** O(n) dp array

**🔍 Dry Run — `s = "nitik"`** (indices `n=0, i=1, t=2, i=3, k=4`, expected `2`):

`solve(i)` = min palindrome **pieces** for suffix `s[i..4]` (each piece adds `+1`); answer = `solve(0) - 1`. Evaluate deepest suffix first:

| Call | Palindrome prefixes `s[i..j]` tried | Recurrence | Value |
|---|---|---|---|
| `solve(5)` | — (empty suffix, `i == n`) | base | `0` |
| `solve(4)` → `"k"` | `"k"` (j=4) | `1 + solve(5)` | `1` |
| `solve(3)` → `"ik"` | `"i"` (j=3) only | `1 + solve(4)` | `2` |
| `solve(2)` → `"tik"` | `"t"` (j=2) only | `1 + solve(3)` | `3` |
| `solve(1)` → `"itik"` | `"i"` (j=1) → `1 + solve(2) = 4`; &nbsp; `"iti"` (j=3) → `1 + solve(4) = 2` | `min(4, 2)` | `2` |
| `solve(0)` → `"nitik"` | `"n"` (j=0) only | `1 + solve(1)` | `3` |

**Answer:** `solve(0) - 1 = 3 - 1 = `**`2`**. ✅ The winning branch picks `"n"`, then `"iti"` (the `min` chose `j=3`), then `"k"` → partition **`n | iti | k`** = 3 pieces → **2 cuts**. The `-1` converts "number of pieces" into "number of cuts."

> 🔗 **Similar Interview Problems**  
> - [LeetCode 1278 — Palindrome Partitioning III](https://leetcode.com/problems/palindrome-partitioning-iii/) — k-partition cost DP ⚡

---

<a id="mcm-boolean-parenthesization"></a>

#### 2. Boolean Parenthesization 🔥🔥

> 🎥 **Watch Video:** [Boolean Parenthesization — Recursive](https://www.youtube.com/watch?v=pGVguAcWX4g)  
> 🎥 **Watch Video:** [Boolean Parenthesization — Memoized](https://www.youtube.com/watch?v=bzXM1Zond9U)

> 🔗 **Practice:** [GFG — Boolean Parenthesization](https://www.geeksforgeeks.org/problems/boolean-parenthesization5610/1)

**I/P:** `s = "T|T&F^T"` *(T=true, F=false, operators: & | ^)*  
**O/P:** `4` — 4 ways to parenthesize so the whole expression evaluates to `true`  

MCM variant: instead of minimizing cost, **count the ways** to parenthesize a boolean expression so it evaluates to a target boolean.

**Intuition & Approach**

- Indices `0, 2, 4, …` → operands (T or F); indices `1, 3, 5, …` → operators (`&`, `|`, `^`).
- Split at operator position `k`: left expression `[i..k-1]`, right `[k+1..j]`. `k` advances by **2** (operators only).
- The same `(i, j)` range returns a different count for `isTrue=true` vs `isTrue=false` — so the state is **(i, j, isTrue)**, three variables. This is the crux: the recursion returns two coupled counts (ways-True and ways-False), and the operator combines them.

**Combining results by operator** (`LT/LF` = ways left is true/false, `RT/RF` = ways right is true/false):

| Operator | Ways TRUE | Ways FALSE |
|---|---|---|
| `&` | `LT * RT` | `LT*RF + LF*RT + LF*RF` |
| `\|` | `LT*RT + LT*RF + LF*RT` | `LF * RF` |
| `^` | `LT*RF + LF*RT` | `LT*RT + LF*RF` |

> 🔑 **Key Insight:** For each operator at `k`, make 4 recursive calls — `solve(i, k-1, true/false)` and `solve(k+1, j, true/false)` — multiply combinations by the operator's truth logic, and sum over all valid `k`.

**Recursive Solution**

```java
public class Test {
    static long solve(String s, int i, int j, boolean isTrue) {
        if (i > j) return 0;
        if (i == j) {
            if (isTrue) return s.charAt(i) == 'T' ? 1 : 0;
            else        return s.charAt(i) == 'F' ? 1 : 0;
        }

        long ways = 0;
        for (int k = i + 1; k < j; k += 2) {
            long LT = solve(s, i, k - 1, true);
            long LF = solve(s, i, k - 1, false);
            long RT = solve(s, k + 1, j, true);
            long RF = solve(s, k + 1, j, false);

            char op = s.charAt(k);
            if (op == '&') {
                ways += isTrue ? LT * RT : (LT * RF + LF * RT + LF * RF);
            } else if (op == '|') {
                ways += isTrue ? (LT * RT + LT * RF + LF * RT) : LF * RF;
            } else { // '^'
                ways += isTrue ? (LT * RF + LF * RT) : (LT * RT + LF * RF);
            }
        }
        return ways;
    }

    public static void main(String[] args) {
        System.out.println(solve("T|T&F^T", 0, 6, true)); // Output: 4
    }
}
```

**⚡ Time Complexity:** O(2ⁿ) — exponential without memoization &nbsp;|&nbsp; **💾 Space:** O(n) recursion stack

**Memoization**

State = `(i, j, isTrue)`. Use `HashMap<String, Long>` with key `i + "_" + j + "_" + isTrue`.

```java
import java.util.HashMap;

public class Test {
    static HashMap<String, Long> dp = new HashMap<>();

    static long solve(String s, int i, int j, boolean isTrue) {
        if (i > j) return 0;
        if (i == j) {
            if (isTrue) return s.charAt(i) == 'T' ? 1 : 0;
            else        return s.charAt(i) == 'F' ? 1 : 0;
        }

        String key = i + "_" + j + "_" + isTrue;
        if (dp.containsKey(key)) return dp.get(key);

        long ways = 0;
        for (int k = i + 1; k < j; k += 2) {
            long LT = solve(s, i, k - 1, true);
            long LF = solve(s, i, k - 1, false);
            long RT = solve(s, k + 1, j, true);
            long RF = solve(s, k + 1, j, false);

            char op = s.charAt(k);
            if (op == '&') {
                ways += isTrue ? LT * RT : (LT * RF + LF * RT + LF * RF);
            } else if (op == '|') {
                ways += isTrue ? (LT * RT + LT * RF + LF * RT) : LF * RF;
            } else { // '^'
                ways += isTrue ? (LT * RF + LF * RT) : (LT * RT + LF * RF);
            }
        }
        dp.put(key, ways);
        return ways;
    }

    public static void main(String[] args) {
        System.out.println(solve("T|T&F^T", 0, 6, true)); // Output: 4
    }
}
```

**⚡ Time Complexity:** O(n³) — O(n²) states × 2 boolean values × O(n) per state &nbsp;|&nbsp; **💾 Space:** O(n²) HashMap + O(n) stack

> 📝 **Note:** A 3D array `dp[n][n][2]` works too, but the HashMap is more readable. Use `long` — for larger expressions, `LT * RT` easily overflows `int`.

<details>
<summary><b>🧩 Edge Case: even-length substring has no valid split</b></summary>

`k` starts at `i+1` and steps by 2 to always land on operator positions. A well-formed boolean expression has **odd** length (operand-operator-operand-…). If a substring has even length, the `k` loop body never executes and it returns `0` — which is correct, since an even-length slice can never be a complete evaluable expression.

---

</details>
<br/>

**🔍 Operator dry run — `s = "T&F"` (i=0, j=2, k=1):**

| LT | LF | RT | RF | op | ways_true | ways_false |
|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 1 | & | 1×0 = 0 | 1×1+0×0+0×1 = 1 |

`solve("T&F", 0, 2, true) = 0` and `solve("T&F", 0, 2, false) = 1`.

> 🔗 **Similar Interview Problems**  
> - [LeetCode 241 — Different Ways to Add Parentheses](https://leetcode.com/problems/different-ways-to-add-parentheses/) — partition-and-combine on operators ⚡  
> - Worked separately: [§26 Count BSTs with N Keys](#26-count-bsts-with-n-keys-catalan-numbers) (LC 96) — count by splitting on root (interval-DP counting) ⚡

---

<a id="mcm-scrambled-string"></a>

#### 3. Scrambled String 🔥

> 🎥 **Watch Video:** [Scrambled String — Recursive](https://www.youtube.com/watch?v=SqA0o-DGmEw)  
> 🎥 **Watch Video:** [Scrambled String — Memoized](https://www.youtube.com/watch?v=VyHEglhbm-A)

> 🔗 **Practice:** [LeetCode 87 — Scramble String](https://leetcode.com/problems/scramble-string/) · [GFG — Scrambled String](https://www.geeksforgeeks.org/problems/scrambled-string/1)

**I/P:** `A = "great"`, `B = "rgeat"`  
**O/P:** `true` — `B` is a scrambled version of `A`  

`A = "great", B = "abcde"` → `false`.

**Intuition & Approach**

`A` is a scrambled version of `B` if you can represent `A` as a binary tree — recursively split into two non-empty parts at every position — and, at any internal node, **optionally swap** the two child subtrees, such that reading the leaves left-to-right yields `B`.

For each split length `i` (from `1` to `n-1`), two cases:

- **Case 1 — No swap:** `A[0..i-1]` scrambles to `B[0..i-1]` **AND** `A[i..n-1]` scrambles to `B[i..n-1]`.
- **Case 2 — Swap:** `A[0..i-1]` scrambles to `B[n-i..n-1]` **AND** `A[i..n-1]` scrambles to `B[0..n-i-1]`.

If either case holds for any `i`, return `true`.

> 🔑 **Key Insight:** Unlike other MCM problems, the partition variable `i` is a **split length**, not an array index — and **both** strings `A` and `B` change with every recursive call. That is why memoization keys on `A + " " + B` (a `HashMap<String, Boolean>`), not a 2-D integer table.

**Base Cases**

1. `A.equals(B)` → `true` (also handles the length-1 case)
2. `A.length() != B.length()` → `false`
3. `A.length() <= 1` → `false`

**Recursive Solution**

```java
public class Test {
    static boolean solve(String a, String b) {
        if (a.equals(b)) return true;
        if (a.length() != b.length()) return false;
        if (a.length() <= 1) return false;

        int n = a.length();
        boolean flag = false;

        for (int i = 1; i < n; i++) {
            // Case 1: no swap
            boolean case1 = solve(a.substring(0, i), b.substring(0, i))
                         && solve(a.substring(i),    b.substring(i));

            // Case 2: swap
            boolean case2 = solve(a.substring(0, i), b.substring(n - i))
                         && solve(a.substring(i),    b.substring(0, n - i));

            if (case1 || case2) {
                flag = true;
                break;
            }
        }
        return flag;
    }

    public static void main(String[] args) {
        System.out.println(solve("great", "rgeat")); // true
        System.out.println(solve("great", "abcde")); // false
    }
}
```

**⚡ Time Complexity:** O(n! · n) approximately — exponential without memoization &nbsp;|&nbsp; **💾 Space:** O(n²) stack + substrings

**Memoization**

Both `A` and `B` change per call → cannot use a 2-D integer array. Use `HashMap<String, Boolean>` with key `a + " " + b`.

```java
import java.util.HashMap;

public class Test {
    static HashMap<String, Boolean> dp = new HashMap<>();

    static boolean solve(String a, String b) {
        if (a.equals(b)) return true;
        if (a.length() != b.length()) return false;
        if (a.length() <= 1) return false;

        String key = a + " " + b;
        if (dp.containsKey(key)) return dp.get(key);

        int n = a.length();
        boolean flag = false;

        for (int i = 1; i < n && !flag; i++) {
            boolean case1 = solve(a.substring(0, i), b.substring(0, i))
                         && solve(a.substring(i),    b.substring(i));

            boolean case2 = solve(a.substring(0, i), b.substring(n - i))
                         && solve(a.substring(i),    b.substring(0, n - i));

            flag = case1 || case2;
        }

        dp.put(key, flag);
        return flag;
    }

    public static void main(String[] args) {
        System.out.println(solve("great", "rgeat")); // true
        System.out.println(solve("great", "abcde")); // false
    }
}
```

**⚡ Time Complexity:** O(n⁴) — O(n²) unique (a,b) pairs × O(n) loop × O(n) substring creation &nbsp;|&nbsp; **💾 Space:** O(n²) HashMap + O(n) stack

<details>
<summary><b>⚠️ Warning: length check and && short-circuit</b></summary>

- **`A.length() != B.length()` is a critical early exit.** Without it, the loop can produce incorrect results for edge inputs where lengths diverge mid-recursion.
- **The `&&` in Case 1 and Case 2 short-circuits** — if the first `solve` returns `false`, the second is skipped, saving significant work on mismatched branches.
- **Key separator:** the `" "` in `a + " " + b` must not appear in either string. For arbitrary inputs, use a guaranteed-absent delimiter like `"$"`.

---

</details>
<br/>

**🔍 Dry run — `A = "great"` scrambled to `B = "rgeat"` (n=5):**

```
i=1 no-swap: solve("g","r")    && solve("reat","geat")
i=1 swap:    solve("g","t")    && solve("reat","rgea")
i=2 no-swap: solve("gr","rg")  && solve("eat","eat")   <- eat==eat -> true!
i=2 swap:    solve("gr","at")  && solve("eat","rge")
```

At `i=2` no-swap, `solve("gr","rg")` succeeds (swap the two leaves) and `solve("eat","eat")` is trivially true → overall `true`.

---

<a id="mcm-burst-balloons"></a>

#### 4. Burst Balloons — LC 312 🔥

> 🔗 **Practice:** [LeetCode 312 — Burst Balloons](https://leetcode.com/problems/burst-balloons/) · **Related:** [Matrix Chain Multiplication (GFG)](https://www.geeksforgeeks.org/problems/matrix-chain-multiplication0303/1)

**I/P:** `nums = [3,1,5,8]`  
**O/P:** `167`  

Bursting balloon `i` yields `nums[left] * nums[i] * nums[right]` coins (out-of-range neighbours count as `1`). Return the maximum coins obtainable by bursting all balloons. `nums = [1,5]` → `10`.

**Intuition & Approach**

The naive "which balloon to burst **first**" framing breaks the subproblem structure — once you burst a middle balloon, the two halves are no longer independent (their new neighbours cross the gap). The fix is the classic interval-DP trick: think of `k` as the **last** balloon burst in range `(i, j)`. When `k` is burst last, every other balloon in `(i, j)` is already gone, so its neighbours are exactly the fixed boundaries `i` and `j` — which keeps the two sub-intervals independent.

**Algorithm:**
1. **Pad** `nums` with `1` on both ends → `arr` (the imaginary boundary balloons).
2. For increasing interval lengths, for each `(i, j)`, try every `k` strictly inside as the **last** to burst.
3. `dp[i][j] = max over k of ( dp[i][k-1] + arr[i-1]*arr[k]*arr[j+1] + dp[k+1][j] )`.
4. Return `dp[1][n]`.

> 🔑 **Key Insight:** Classic MCM-style interval DP, but `k` is the **last** balloon burst — so its multiplier neighbours are the fixed boundaries, and the range splits cleanly into `[i..k-1]` and `[k+1..j]`.

**DP Tabulation Solution**

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(maxCoins(new int[]{3, 1, 5, 8})); // 167
        System.out.println(maxCoins(new int[]{1, 5}));       // 10
    }

    public static int maxCoins(int[] nums) {
        int n = nums.length;
        int[] arr = new int[n + 2];
        arr[0] = 1; arr[n + 1] = 1;              // pad both ends with 1
        for (int i = 0; i < n; i++) arr[i + 1] = nums[i];
        int[][] dp = new int[n + 2][n + 2];
        for (int len = 1; len <= n; len++) {
            for (int i = 1; i + len - 1 <= n; i++) {
                int j = i + len - 1;
                for (int k = i; k <= j; k++) {   // k = last balloon burst in (i..j)
                    int coins = arr[i - 1] * arr[k] * arr[j + 1]
                              + dp[i][k - 1] + dp[k + 1][j];
                    dp[i][j] = Math.max(dp[i][j], coins);
                }
            }
        }
        return dp[1][n];
    }
}
```

**⚡ Time Complexity:** O(n³) &nbsp;|&nbsp; **💾 Space:** O(n²)

---

<a id="mcm-egg-dropping"></a>

#### 5. Egg Dropping Puzzle 🔥🔥

> 🎥 **Watch Video:** [Egg Dropping — Recursive](https://www.youtube.com/watch?v=S49zeUjeUL0)  
> 🎥 **Watch Video:** [Egg Dropping — Memoization](https://www.youtube.com/watch?v=gr2NtY-2QUY)  
> 🎥 **Watch Video:** [Egg Dropping — Memoization Optimization](https://www.youtube.com/watch?v=jkygQmOiCCI)

> 🔗 **Practice:** [GFG — Egg Dropping Puzzle](https://www.geeksforgeeks.org/problems/egg-dropping-puzzle-1587115620/1) · [LeetCode 887 — Super Egg Drop](https://leetcode.com/problems/super-egg-drop/)

**I/P:** `eggs = 2, floors = 5`  
**O/P:** `3` — minimum trials in the worst case to find the threshold floor  

Given `e` eggs and `f` floors, find the **minimum number of trials in the worst case** to determine the threshold floor (the highest floor from which an egg does not break). Rules: an egg may break from any floor; if it breaks from floor `x`, it breaks from all floors above `x`; a surviving egg is reusable, a broken one is not. `eggs=1, floors=7` → `7` (must check every floor linearly).

**Intuition & Approach**

Frame this as an MCM-template application: you have a **range** (floors `1..f`), you try every possible **"cut"** (floor `k` to drop from), and you **combine** the sub-results. When you drop from floor `k`, two outcomes are possible:

- **Egg breaks** → threshold is in the `k-1` floors below; you now have `e-1` eggs and `k-1` floors.
- **Egg survives** → threshold is in the `f-k` floors above; you still have `e` eggs and `f-k` floors.

Because you minimize the **worst case**, you take the `max` of the two outcomes for a given `k`, then the outer `min` picks the best `k`:

```
solve(e, f) = min over k in [1..f] of
                  1 + max( solve(e-1, k-1),   // egg broke
                           solve(e,   f-k) )  // egg survived
```

**Base conditions:** `f == 0` → `0`; `f == 1` → `1`; `e == 1` → `f` (one egg forces a linear scan).

> 🔑 **Key Insight:** This is the MCM pattern with a **minimax** twist — a range of floors, "try every drop point `k`," and combine. The `max` handles the worst outcome (we don't know if the egg breaks); the `min` finds the optimal floor to drop from.

**Recursive Solution**

```java
static int eggDrop(int e, int f) {
    if (f == 0 || f == 1) return f;
    if (e == 1) return f;

    int result = Integer.MAX_VALUE;
    for (int x = 1; x <= f; x++) {
        int trials = 1 + Math.max(
            eggDrop(e - 1, x - 1),   // Egg breaks
            eggDrop(e, f - x)         // Egg survives
        );
        result = Math.min(result, trials);
    }
    return result;
}
```

**⚡ Time Complexity:** O(eggs · floors^floors) — exponential overlap &nbsp;|&nbsp; **💾 Space:** O(eggs + floors) recursion stack

**Memoization**

Three lines convert the recursion to top-down DP: declare `dp[eggs+1][floors+1]` init to `-1`, check `dp[e][f] != -1` before computing, and store before returning.

```java
public class Test {
    static int[][] dp;

    static int solve(int e, int f) {
        if (f == 0) return 0;
        if (f == 1) return 1;
        if (e == 1) return f;

        if (dp[e][f] != -1) return dp[e][f];

        int minTrials = Integer.MAX_VALUE;
        for (int k = 1; k <= f; k++) {
            int low  = (dp[e - 1][k - 1] != -1) ? dp[e - 1][k - 1] : solve(e - 1, k - 1);
            int high = (dp[e][f - k]     != -1) ? dp[e][f - k]     : solve(e, f - k);
            int worstCase = 1 + Math.max(low, high);
            minTrials = Math.min(minTrials, worstCase);
        }

        dp[e][f] = minTrials;
        return dp[e][f];
    }

    public static void main(String[] args) {
        int eggs = 3, floors = 5;
        dp = new int[eggs + 1][floors + 1];
        for (int[] row : dp) java.util.Arrays.fill(row, -1);
        System.out.println(solve(eggs, floors)); // 3
    }
}
```

**⚡ Time Complexity:** O(eggs · floors²) &nbsp;|&nbsp; **💾 Space:** O(eggs · floors) memo table

> 💡 **Tip:** Checking `dp[e-1][k-1]` and `dp[e][f-k]` *before* recursing inside the loop avoids descending into subtrees already solved under a different `k` — the answer is still correct without it, but this trims redundant recursive descent.

**DP Tabulation Solution**

```java
static int eggDrop(int e, int f) {
    int[][] dp = new int[f + 1][e + 1];

    for (int j = 1; j <= e; j++) {
        dp[0][j] = 0;  // 0 floors → 0 trials
        dp[1][j] = 1;  // 1 floor → 1 trial
    }
    for (int i = 1; i <= f; i++)
        dp[i][1] = i;   // 1 egg → i trials

    for (int i = 2; i <= f; i++) {
        for (int j = 2; j <= e; j++) {
            dp[i][j] = Integer.MAX_VALUE;
            for (int x = 1; x <= i; x++) {
                int trials = 1 + Math.max(dp[x - 1][j - 1], dp[i - x][j]);
                dp[i][j] = Math.min(dp[i][j], trials);
            }
        }
    }
    return dp[f][e];
}
```

**⚡ Time Complexity:** O(floors² · eggs) &nbsp;|&nbsp; **💾 Space:** Θ(floors · eggs)

**🔍 Dry-Run: e = 2, f = 5**

|  | **1 egg** | **2 eggs** |
|:---|:---|:---|
| **0 floors** | 0 | 0 |
| **1 floor** | 1 | 1 |
| **2 floors** | 2 | **2** |
| **3 floors** | 3 | **2** |
| **4 floors** | 4 | **3** |
| **5 floors** | 5 | **3** |

**Key cell dp[2][2]** (2 floors, 2 eggs):
- x=1: 1 + max(dp[0][1], dp[1][2]) = 1 + max(0, 1) = **2**
- x=2: 1 + max(dp[1][1], dp[0][2]) = 1 + max(1, 0) = **2**
- Result: min(2, 2) = **2**

> 🔗 **Similar Interview Problems**  
> - [LeetCode 887 — Super Egg Drop](https://leetcode.com/problems/super-egg-drop/) — the hard variant; O(k log n) via binary search on the drop floor (break/no-break functions are monotonic), or reframe as "given e eggs and t trials, max floors coverable." ⚡  
> - [LeetCode 1884 — Egg Drop With 2 Eggs and N Floors](https://leetcode.com/problems/egg-drop-with-2-eggs-and-n-floors/) — the `k = 2` special case ⚡

---

## 🌳 Tree DP 🔥🔥

> 🧩 **Pattern:** the state space *is* the tree. DFS post-order; at each node combine the children's returns. The trick is separating **the answer *through* this node** (updates a global result) from **the contribution this node passes *upward*** (the return value). Powers Diameter and Max Path Sum.

<a id="8-dp-on-trees"></a>
## 8. DP on Trees 🔥🔥

<a id="tree-dp-intro"></a>
### 📖 Intro — DP on Trees: Identification & General Syntax

> 🎥 **Watch Video:** [DP on Trees — Introduction & Identification](https://www.youtube.com/watch?v=qZ5zayHSH2g)  
> 🎥 **Watch Video:** [DP on Trees — General Syntax](https://www.youtube.com/watch?v=d1u2t018Kjg)

**What is DP on Trees?**

In standard DP problems, you have a linear or 2-D state space and you fill it iteratively. In **DP on Trees**, the state space is the tree itself. You recurse (DFS) over the tree and, at each node, combine the results returned from the left and right subtrees. There is no `dp[][]` table here — the recursion stack *is* the table, and each node's return value is a memoised sub-answer that its parent reuses instead of recomputing.

**Identification Heuristic**

> 🔑 **Key Insight:** A problem requires Tree DP when **(a)** the answer can pass through **any** node as the "top" node of the path (not necessarily the root), **AND (b)** the function must return a value upward to the parent that is *different* from the final global answer.

The classic symptom: if you tried a naïve solution that, for every node, **re-traverses the entire tree** to compute something (e.g., height of left + height of right), the complexity is **O(n²)**. Recognising that you can **pass the contribution up** while maintaining a **global answer variable** collapses this to **O(n)**.

| Naïve O(n²) symptom | Tree DP fix |
|---|---|
| Traverse whole tree, and for each node traverse its subtrees again | Single DFS: compute contribution upward; update global answer at each node |
| Height recomputed O(n) times per node | Height returned from the recursive call — computed once |

**The Two Values at Each Node** ⭐

This is the heart of every Tree DP problem. At every node you track **two conceptually different things**:

1. **The answer *through* this node** — e.g., `left height + right height + 1` for diameter. This bends the path at the current node using **both** arms → update a global `result` variable.
2. **The contribution this node provides *to its parent*** — e.g., `1 + max(leftHeight, rightHeight)`. Only **one** arm can extend upward (a path can't branch at the parent) → this is the **`return` value** of the recursive call.

These two are **not** the same number. Confusing them is the single most common mistake in tree DP — you compute `left + right + …` and accidentally `return` that, corrupting every ancestor's calculation.

> 🧠 **In Simple Words (the manager analogy):** Think of each node as a **manager**. It asks its left child and right child *"what can you offer me?"* (**hypothesis** — the recursive returns), then decides *"what is the best path that **bends through me**?"* (**updates `result`**), and finally reports to its own parent *"what can **I** offer you?"* (**return value** — one arm only). The best-path-through-me is an internal decision; what I report upward is a strictly smaller promise.

**Tree DP — General Syntax (Reusable Template)**

Every problem in this section is this exact skeleton with two problem-specific formulas plugged into Step 3:

```java
public class Test {

    static class Node {
        int data;
        Node left, right;
        Node(int d) { data = d; }
    }

    // 'result' is the global answer — updated at every node
    static int result;

    static int solve(Node root) {
        // ── Step 1: Base condition ────────────────────────────────────────────
        if (root == null) return 0;

        // ── Step 2: Hypothesis ────────────────────────────────────────────────
        // Trust the recursive calls to return the correct "contribution upward"
        // from the left and right subtrees.
        int left  = solve(root.left);
        int right = solve(root.right);

        // ── Step 3: Induction (problem-specific logic) ────────────────────────
        // (a) Compute the "answer through this node" and update the global result
        int throughNode = /* problem-specific formula using left, right, root.data */;
        result = Math.max(result, throughNode);

        // (b) Compute and return the "contribution this node sends upward"
        int contributionUpward = /* problem-specific formula */;
        return contributionUpward;
    }

    public static void main(String[] args) {
        Node root = new Node(1);           // build your tree here
        result = Integer.MIN_VALUE;        // initialize based on problem
        solve(root);
        System.out.println(result);
    }
}
```

> 📝 **Note:** Initialise `result` **per problem**: `Integer.MIN_VALUE` for maximum-path-sum problems (so an all-negative tree still works), and `0` (or `Integer.MIN_VALUE`) for diameter depending on whether the problem counts **nodes** or **edges**. The `solve` function returns the **contribution upward** (height, or max path down to a leaf) — **never** the final answer. The final answer always lives in `result`.

**How the Three Steps Map**

```
          root
         /    \
       left   right
```

| Step | What happens |
|---|---|
| **Base** | If `root == null`, return `0` (or an appropriate sentinel). |
| **Hypothesis** | Call `solve(root.left)` and `solve(root.right)`. Accept their return values as correct **without questioning how they were computed** (induction hypothesis). |
| **Induction** | Given `left` and `right`, compute two things: the **through-node** answer (update `result`) and the **upward contribution** (the return value). |

> ⚠️ **Warning:** The value returned by `solve` is **NEVER** the final answer — it is only the contribution this subtree can offer to nodes above it. Always read the final answer from `result`, not from the return value of the top-level call.

---

<a id="8a-tree-diameter"></a>

### 8.a Diameter of a Binary Tree 🔥🔥

> 🎥 **Watch Video:** [Diameter of a Binary Tree](https://www.youtube.com/watch?v=zmPj_Ee3B8c)

> 🔗 **Practice:** [LeetCode 543 — Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) 🔥🔥  
> 🔗 **Practice:** [GFG — Diameter of Binary Tree](https://practice.geeksforgeeks.org/problems/diameter-of-binary-tree/1) 🔥🔥

**I/P:**
```
        1
       / \
      2   3
     / \
    4   5
```
**O/P:** `3` — longest path in **edges** = `4 → 2 → 1 → 3` (or `4 → 2 → 5`). Counting **nodes**, the same path is `4`.

The **diameter** is the length of the longest path between any two nodes in the tree. That path need not pass through the root — it bends at whichever node sits at the top of the longest end-to-end path.

> 📝 **Note — nodes vs edges (read before coding):** GFG and Aditya Verma count **nodes** on the longest path → diameter through a node = `left + right + 1`. **LeetCode 543 counts edges** → `left + right`, i.e. the node-count answer **minus 1**. Same DFS, one `+1` difference. Pick the convention from the problem statement.

**Why the diameter can skip the root:**

```
           1
          / \
         2   3
        / \
       4   5
      / \
     6   7
```

Here the longest path is `6 → 4 → 2 → 5` (4 nodes). Through node `4`, left height = 1 and right height = 1; through node `2`, left height = 2 and right height = 1, giving `2 + 1 + 1 = 4` nodes. The root `1` is **not** on this path — proof that the answer's "top" node can be any node.

**Intuition & Approach (via the Tree DP Template)**

The naïve approach computes the height of the left and right subtrees for **every** node independently → O(n²). Tree DP **fuses** height computation with diameter tracking into a single DFS → O(n).

At each node `root`:
- `left  = solve(root.left)` returns the **height** of the left subtree (nodes on the longest root-to-leaf path).
- `right = solve(root.right)` returns the **height** of the right subtree.
- **Answer through this node** = `left + right + 1` — total nodes on the path that **bends** at this node → update `result`.
- **Contribution upward** = `1 + max(left, right)` — the height of this subtree, the single arm returned to the parent.

> 🔑 **Key Insight:** The diameter path bends at exactly **one** node (its topmost node). At that node the path is `deepest-left` + current node + `deepest-right`. Every *other* node on the path merely passes upward. That is precisely why the **return** value is `1 + max(left, right)` (one arm) while the **through-node** answer is `left + right + 1` (both arms).

**Algorithm**

1. Initialise global `result = 0`.
2. Call `solve(root)`.
3. In `solve(node)`:
   a. Base case: if `node == null`, return `0`.
   b. `left  = solve(node.left)`.
   c. `right = solve(node.right)`.
   d. `throughNode = left + right + 1` (counts nodes on the path through this node).
   e. `result = max(result, throughNode)`.
   f. Return `1 + max(left, right)` (height contribution to the parent).
4. Return `result` (subtract 1 for the LeetCode edge convention).

**Java Solution (Tree DP Template)**

```java
public class Test {

    static class Node {
        int data;
        Node left, right;
        Node(int d) { data = d; }
    }

    static int result;

    // Returns height of subtree rooted at 'root'.
    // Updates global 'result' with the diameter through each node.
    static int solve(Node root) {
        if (root == null) return 0;

        // Hypothesis: trust the recursive calls
        int left  = solve(root.left);
        int right = solve(root.right);

        // Induction:
        // (a) Answer through this node (counts nodes on the path)
        int throughNode = left + right + 1;
        result = Math.max(result, throughNode);

        // (b) Contribution upward: height of this subtree
        return 1 + Math.max(left, right);
    }

    static int diameter(Node root) {
        result = 0;
        solve(root);
        return result;              // node count
        // For LeetCode 543 (edge count): return result - 1;
    }

    public static void main(String[] args) {
        Node root       = new Node(1);
        root.left       = new Node(2);
        root.right      = new Node(3);
        root.left.left  = new Node(4);
        root.left.right = new Node(5);

        System.out.println("Diameter (node count): " + diameter(root));       // 4
        System.out.println("Diameter (edge count): " + (diameter(root) - 1)); // 3
    }
}
```

**⚡ Time Complexity:** O(n) — each node visited exactly once &nbsp;|&nbsp; **💾 Space:** O(h) — recursion stack (O(log n) balanced, O(n) skewed)

**Dry-Run on the example tree:**

```
        1
       / \
      2   3
     / \
    4   5
```

| Node | left | right | throughNode | result updated? | return |
|---|---|---|---|---|---|
| 4 | 0 | 0 | 1 | result=1 | 1 |
| 5 | 0 | 0 | 1 | result=1 | 1 |
| 2 | 1 | 1 | 3 | result=3 | 2 |
| 3 | 0 | 0 | 1 | result=3 | 1 |
| 1 | 2 | 1 | 4 | result=4 | 3 |

Final `result = 4` (nodes). For LeetCode 543 (edges): `result - 1 = 3`.

> 🧩 **Edge Case:** Single-node tree → `left=0, right=0, throughNode=1`, `result=1` (1 node = 0 edges). Empty tree → `result=0`.

> 🔗 **Similar Interview Problem:** [LeetCode 687 — Longest Univalue Path](https://leetcode.com/problems/longest-univalue-path/) — the same diameter DFS with a value constraint (only extend an arm when the child's value equals the node's).

---

<a id="8b-tree-max-path-any"></a>

### 8.b Maximum Path Sum — Any Node to Any Node 🔥🔥

> 🎥 **Watch Video:** [Maximum Path Sum — Any Node to Any Node](https://www.youtube.com/watch?v=Osz-Vwer6rw)

> 🔗 **Practice:** [LeetCode 124 — Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) 🔥🔥

**I/P:**
```
        1
       / \
      2   3
```
**O/P:** `6` — path `2 → 1 → 3`, sum = 6.

**I/P (with negatives):**
```
           2
          / \
        20    10
       /  \
    -25     10
```
**O/P:** `42` — path `20 → 2 → 10 → 10`; **skip** `-25` because including it would only reduce the sum.

The path may start and end at **any** node (leaf or internal) and must sum the node **values** — which can be negative.

**Intuition & Approach (via the Tree DP Template)**

Structurally this is **Diameter** (problem 8.a), but you sum node *values* instead of counting nodes. The one new challenge: a subtree whose best contribution is **negative** should be discarded — extending the path into it only shrinks the sum.

**The `max(0, …)` clamping rule** — when reading each child's contribution, clamp negatives to `0`:

```
left  = max(0, solve(root.left));
right = max(0, solve(root.right));
```

Meaning: *"if the best path coming up from my left child is negative, I refuse to extend into it — I start fresh at this node."*

At each node `root`:
- **Answer through this node** = `left + right + root.data` — path bends here, uses both (clamped) arms → update `result`.
- **Contribution upward** = `root.data + max(left, right)` — only one arm can go up (a path can't branch).

> 🔑 **Key Insight:** A path in a binary tree can change direction (bend) at exactly **one** node. A node can offer its parent its own value plus **at most one** child's contribution. That is why `contributionUpward = root.data + max(left, right)`, not `root.data + left + right`.

> ⚠️ **Warning — don't clamp the through-node:** Only clamp the contributions received **FROM** the children (before adding them). Do **not** clamp `throughNode` itself. `throughNode = left + right + root.data` already uses the clamped `left`/`right`, so harmful subtrees are naturally excluded — but `root.data` must be added raw (even if negative) so an all-negative tree still reports its least-bad single node.

**Algorithm**

1. Initialise `result = Integer.MIN_VALUE` (handles all-negative trees).
2. Call `solve(root)`.
3. In `solve(node)`:
   a. Base case: if `node == null`, return `0`.
   b. `left  = max(0, solve(node.left))` — clamp negative contributions.
   c. `right = max(0, solve(node.right))` — clamp negative contributions.
   d. `throughNode = left + right + node.data`.
   e. `result = max(result, throughNode)`.
   f. Return `node.data + max(left, right)` (upward — one arm only).
4. Return `result`.

**Java Solution**

```java
public class Test {

    static class Node {
        int data;
        Node left, right;
        Node(int d) { data = d; }
    }

    static int result;

    // Returns the max-sum contribution this subtree can offer its parent
    // (via one arm only — the path cannot branch at the parent).
    static int solve(Node root) {
        if (root == null) return 0;

        // Clamp negative contributions to 0 — don't include harmful subtrees
        int left  = Math.max(0, solve(root.left));
        int right = Math.max(0, solve(root.right));

        // Answer through this node: path bends here using both arms
        int throughNode = left + right + root.data;
        result = Math.max(result, throughNode);

        // Contribution upward: only one arm can extend to the parent
        return root.data + Math.max(left, right);
    }

    static int maxPathSum(Node root) {
        result = Integer.MIN_VALUE;
        solve(root);
        return result;
    }

    public static void main(String[] args) {
        Node root       = new Node(2);
        root.left       = new Node(20);
        root.right      = new Node(10);
        root.left.left  = new Node(-25);
        root.left.right = new Node(10);

        System.out.println("Max Path Sum (any to any): " + maxPathSum(root)); // 42
    }
}
```

**⚡ Time Complexity:** O(n) &nbsp;|&nbsp; **💾 Space:** O(h) — recursion stack

**Dry-Run on the negative example:**

```
           2
          / \
        20    10
       /  \
    -25     10
```

| Node | left | right | throughNode | result | return |
|---|---|---|---|---|---|
| -25 | 0 | 0 | -25 | -25 | -25 |
| 10 (leaf under 20) | 0 | 0 | 10 | 10 | 10 |
| 20 | max(0,-25)=0 | max(0,10)=10 | 30 | 30 | 20+10=30 |
| 10 (right of 2) | 0 | 0 | 10 | 30 | 10 |
| 2 | max(0,30)=30 | max(0,10)=10 | 42 | 42 | 2+30=32 |

Final `result = 42`.

> 🧩 **Edge Case:** All-negative tree, e.g. `root = -3`. Clamping gives `left=0, right=0`, so `throughNode = -3`, `result = -3`. Correct — the best path is the single root node.

> ⚖️ **Tradeoff vs Diameter (8.a):** Diameter uses `result = max(result, left+right+1)` — always `+1` for the current node, which is why it **never** needs clamping (node counts are always ≥ 0). Max Path Sum uses `result = max(result, left+right+root.data)` — and `root.data` can be negative, so the `max(0, …)` clamp on the arms is mandatory.

> 🔗 **Similar Interview Problem:** [LeetCode 687 — Longest Univalue Path](https://leetcode.com/problems/longest-univalue-path/) — a value-constrained path variant.

---

<a id="8c-tree-max-path-leaf"></a>

### 8.c Maximum Path Sum — Leaf to Leaf 🔥

> 🎥 **Watch Video:** [Maximum Path Sum — Leaf to Leaf](https://www.youtube.com/watch?v=ArNyupe-XH0)

> 🔗 **Practice:** [GFG — Maximum Path Sum between 2 Leaf Nodes](https://practice.geeksforgeeks.org/problems/maximum-path-sum/1) 🔥

**I/P:**
```
           2
          / \
        20    10
       /  \
    -25     10
```
**O/P:** `42` — path `10 → 20 → 2 → 10`, where **both endpoints are leaf nodes**.

**Second Example (highlights the difference):**
```
        -10
        /   \
       2      3
```
**Any-to-Any O/P:** `3` (just node `3`) &nbsp;·&nbsp; **Leaf-to-Leaf O/P:** `-5` (must run leaf-to-leaf: `2 + (-10) + 3 = -5`).

**Intuition & Approach — How Leaf-to-Leaf Differs from Any-to-Any (8.b)**

In Any-to-Any you could start/end at **any** node, so you clamped negative subtree contributions to `0` — effectively skipping bad subtrees. In Leaf-to-Leaf **both endpoints must be leaves**, which flips two rules:

1. **No `max(0, …)` clamp.** You must always descend all the way to a leaf. If both subtrees exist, the through-node path must include **BOTH** arms — you cannot discard a negative arm.
2. You may "discard" a subtree only when the current node is itself a **leaf** (no children).
3. The **through-node answer** `= left + right + root.data` is valid **only when BOTH `root.left != null` AND `root.right != null`**.
4. The **contribution upward** `= root.data + max(left, right)` when both children exist; if only one child exists, the upward path must go through that one existing child (it cannot stop mid-tree).

> 🔑 **Key Insight:** The whole problem hinges on one guard — `if (root.left != null && root.right != null)`. Only when **both** children exist is the current node a valid **bend** for a leaf-to-leaf path (one arm reaches a leaf on the left, the other a leaf on the right). If only one child exists, this node is **not** a valid top of a leaf-to-leaf path — it just passes upward through the single child.

> ⚠️ **Warning — the both-children guard:** Do **NOT** apply the `max(0, …)` clamp here, and do **NOT** update `result` at single-child or leaf nodes. A negative path down to a leaf still has to be taken — you cannot skip it and still claim both endpoints are leaves. Updating `result` at a single-child node would count a path that ends **mid-tree**, not at a leaf.

**Algorithm**

1. Initialise `result = Integer.MIN_VALUE`.
2. Call `solve(root)`.
3. In `solve(node)`:
   a. Base case: if `node == null`, return `0`.
   b. `left  = solve(node.left)`  (**NO** clamping).
   c. `right = solve(node.right)` (**NO** clamping).
   d. **If both children exist** (`node.left != null && node.right != null`): `throughNode = left + right + node.data`; `result = max(result, throughNode)`; return `node.data + max(left, right)`.
   e. **If only the left child exists:** do **not** update `result`; return `node.data + left`.
   f. **If only the right child exists:** do **not** update `result`; return `node.data + right`.
   g. **If leaf** (no children): do **not** update `result`; return `node.data`.
4. Return `result`.

**Valid vs invalid through-node:**

```
Valid through-node (both children exist):

         2          ← bends here; left arm AND right arm both reach leaves
        / \
      20   10

Invalid through-node (only one child):

         2          ← cannot bend here; only the right arm exists
          \
           10       ← leaf
```

**Java Solution**

```java
public class Test {

    static class Node {
        int data;
        Node left, right;
        Node(int d) { data = d; }
    }

    static int result;

    // Returns the max-sum path from this node DOWN TO A LEAF (one arm only).
    // Updates 'result' with the max leaf-to-leaf path through this node.
    static int solve(Node root) {
        if (root == null) return 0;

        int left  = solve(root.left);
        int right = solve(root.right);

        // Both children exist — a valid leaf-to-leaf path bends here
        if (root.left != null && root.right != null) {
            int throughNode = left + right + root.data;
            result = Math.max(result, throughNode);
            // Upward contribution: pick the better arm
            return root.data + Math.max(left, right);
        }

        // Only one child: must go through the existing child
        // (a leaf-to-leaf path cannot stop mid-tree — no result update)
        if (root.left != null)  return root.data + left;
        if (root.right != null) return root.data + right;

        // Leaf node: return just the node value (no result update)
        return root.data;
    }

    static int maxLeafToLeafPathSum(Node root) {
        result = Integer.MIN_VALUE;
        solve(root);
        return result;
    }

    public static void main(String[] args) {
        // Example 1
        Node root       = new Node(2);
        root.left       = new Node(20);
        root.right      = new Node(10);
        root.left.left  = new Node(-25);
        root.left.right = new Node(10);
        System.out.println("Max Leaf-to-Leaf sum: " + maxLeafToLeafPathSum(root)); // 42

        // Example 2: forces a negative path
        Node root2   = new Node(-10);
        root2.left   = new Node(2);
        root2.right  = new Node(3);
        System.out.println("Max Leaf-to-Leaf sum: " + maxLeafToLeafPathSum(root2)); // -5
    }
}
```

**⚡ Time Complexity:** O(n) &nbsp;|&nbsp; **💾 Space:** O(h) — recursion stack

**Dry-Run** (note the **Condition** column — result updates only on both-children nodes):

```
           2
          / \
        20    10
       /  \
    -25     10
```

| Node | left | right | Condition | throughNode | result | return |
|---|---|---|---|---|---|---|
| -25 (leaf) | 0 | 0 | leaf | — | MIN | -25 |
| 10 (leaf under 20) | 0 | 0 | leaf | — | MIN | 10 |
| 20 | -25 | 10 | both children | -25+10+20=5 | 5 | 20+max(-25,10)=30 |
| 10 (leaf, right of 2) | 0 | 0 | leaf | — | 5 | 10 |
| 2 | 30 | 10 | both children | 30+10+2=42 | 42 | 2+max(30,10)=32 |

Final `result = 42`.

**Comparison: Any-to-Any (8.b) vs Leaf-to-Leaf (8.c)**

| Property | Any-to-Any (LC 124) | Leaf-to-Leaf (GFG) |
|---|---|---|
| Start/end node | Any node | Must be a leaf |
| Clamp negatives with `max(0, …)` | **Yes** | **No** |
| Through-node guard | None (always compute) | `root.left != null && root.right != null` |
| Single-node tree answer | That node's value | Undefined (no leaf-to-leaf path) |
| Leaf node updates `result`? | Yes (a lone node is a valid "any" path) | No (a single leaf isn't a path between two leaves) |

> 🧩 **Edge Case:** A tree where **no** node has two children (a straight chain, or a single root) has no valid leaf-to-leaf path — `result` stays `Integer.MIN_VALUE`. The GFG problem guarantees at least one internal node with two children for valid inputs.

> 📝 **Note:** In Any-to-Any a leaf node *does* update `result` (a one-node path is valid). In Leaf-to-Leaf a leaf can only contribute its value **upward** — it can never be the "top" of a leaf-to-leaf path — so the `result` update is skipped for leaves **and** single-child nodes.

---

## 🟠 String-Matching DP 🔥🔥

> 🧩 **Pattern:** grid DP over two strings/pattern — fill an `(m+1)×(n+1)` table by comparing characters and taking the best transition. **Edit Distance**, **Longest Palindromic Substring** ([`09_String.md` §11](09_String.md#11-longest-palindromic-substring)), and **Regex Matching** all share this shape.

---

<a id="9-edit-distance"></a>
## 9. Edit Distance 🔥🔥

> 🔗 **Practice:** [LeetCode 72 — Edit Distance](https://leetcode.com/problems/edit-distance/) 🔥🔥

The **Edit Distance** (also called **Levenshtein Distance**) between two strings is the **minimum number of operations** required to convert `S1` into `S2`. Three operations are allowed, each counting as **one** operation:

| Operation | Description | Example |
|:---|:---|:---|
| **Insert** | Add a character at any position | `"CAT"` -> `"CAST"` (insert S) |
| **Delete** | Remove a character from any position | `"CAT"` -> `"CA"` (delete T) |
| **Replace** | Change one character to another | `"CAT"` -> `"CUT"` (replace A with U) |

### Examples

| S1 | S2 | Operations | Edit Distance |
|:---|:---|:---|:---|
| `"CAT"` | `"CUT"` | Replace A with U | **1** |
| `"GEEK"` | `"GEEKS"` | Insert S at end | **1** |
| `"SATURDAY"` | `"SUNDAY"` | Delete A, delete T, replace R with N | **3** |

**Detailed walkthrough for SATURDAY -> SUNDAY:**

```
S A T U R D A Y
S _ _ U N D A Y       (delete A, delete T, replace R -> N)
S     U N D A Y  =  SUNDAY
```

Three operations: 2 deletions + 1 replacement = **3**

### Applications

- 🔍 **Spell checking** — find the closest dictionary word to a mistyped word
- 🧬 **Bioinformatics** — measure similarity between DNA/protein sequences
- 💬 **"Did you mean?"** features — pre-compute words within edit distance 1 or 2 of each dictionary word

<a id="recursive-solution--1"></a>
### Recursive Solution 🔥

The function signature: `editDist(S1, S2, m, n)` returns the minimum operations to convert `S1[0..m-1]` to `S2[0..n-1]`.

#### Building the Recursion

Start from the **last characters** of both strings:

```mermaid
flowchart TD
    A["Compare S1[m-1] and S2[n-1]"]:::purple
    A -->|Match| B["editDist(S1, S2, m-1, n-1)<br/>No operation needed"]:::green
    A -->|No Match| C["1 + min(<br/>  editDist(m, n-1),   // Insert<br/>  editDist(m-1, n),   // Delete<br/>  editDist(m-1, n-1)  // Replace<br/>)"]:::cyan
    D["Base Cases"]:::red
    D --> E["m == 0: return n<br/>(insert all of S2)"]:::orange
    D --> F["n == 0: return m<br/>(delete all of S1)"]:::orange

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff
```

**Three cases when last characters do NOT match** (each costs 1 operation):

| Operation | Recursive Call | What Happens |
|:---|:---|:---|
| **Insert** | `editDist(m, n-1)` | Insert S2's last char at end of S1; S2's last char is now processed, so `n` reduces by 1 |
| **Delete** | `editDist(m-1, n)` | Delete S1's last char; `m` reduces by 1 |
| **Replace** | `editDist(m-1, n-1)` | Replace S1's last char with S2's last char; both last chars are processed |

**Base cases:**
- `m == 0`: S1 is empty; must insert all `n` characters of S2. Return `n`.
- `n == 0`: S2 is empty; must delete all `m` characters of S1. Return `m`.

> 🔑 **Key Insight:** Unlike LCS where matching characters add 1 to the result, in Edit Distance matching characters add **0** (no operation needed). The `+1` is added only in the non-matching case because each operation costs 1.

```java
public class Test {
    static int editDist(String s1, String s2, int m, int n) {
        if (m == 0) return n;
        if (n == 0) return m;

        if (s1.charAt(m - 1) == s2.charAt(n - 1))
            return editDist(s1, s2, m - 1, n - 1);

        return 1 + Math.min(
            editDist(s1, s2, m, n - 1),      // Insert
            Math.min(
                editDist(s1, s2, m - 1, n),  // Delete
                editDist(s1, s2, m - 1, n - 1) // Replace
            )
        );
    }

    public static void main(String[] args) {
        String s1 = "CAT", s2 = "CUT";
        System.out.println(editDist(s1, s2, s1.length(), s2.length())); // Output: 1
    }
}
```

**⚡ Time Complexity:** O(3^n) — exponential (three recursive calls at each non-matching step)  
**💾 Auxiliary Space:** O(n) — recursion stack depth

#### Dry-Run: editDist("CAT", "CUT")

| Call | S1 prefix | S2 prefix | Last chars | Action | Returns |
|:---|:---|:---|:---|:---|:---|
| ed(3,3) | CAT | CUT | T == T | Match: ed(2,2) | **1** |
| ed(2,2) | CA | CU | A != U | 1 + min(ed(2,1), ed(1,2), ed(1,1)) | 1 + 0 = **1** |
| ed(2,1) | CA | C | A != C | 1 + min(ed(2,0), ed(1,1), ed(1,0)) | 1 + 0 = **1** |
| ed(2,0) | CA | "" | — | Base: n=0, return m | **2** |
| ed(1,1) | C | C | C == C | Match: ed(0,0) | **0** |
| ed(0,0) | "" | "" | — | Base: m=0, return n=0 | **0** |
| ed(1,0) | C | "" | — | Base: n=0, return m | **1** |
| ed(2,1) | | | | min(2, 0, 1) = 0, return 1+0 | **1** |
| ed(1,2) | C | CU | C != U | 1 + min(ed(1,1), ed(0,2), ed(0,1)) | 1 + 0 = **1** |
| ed(1,1) | C | C | C == C | Already seen: returns | **0** |
| ed(0,2) | "" | CU | — | Base: m=0, return n | **2** |
| ed(0,1) | "" | C | — | Base: m=0, return n | **1** |
| ed(1,2) | | | | min(0, 2, 1) = 0, return 1+0 | **1** |
| ed(1,1) | C | C | C == C | Already seen: returns | **0** |
| ed(2,2) | | | | min(1, 1, 0) = 0, return 1+0 | **1** |

Result: **1** (replace A with U)

> ⚠️ **Warning:** Even for these tiny strings of length 3, the subproblem `ed(1,1)` is computed **3 times**. For larger strings, the redundancy is enormous, making DP essential.

<a id="dp-tabulation-solution-"></a>
### DP Tabulation Solution 🔥🔥

#### Table Construction

Create a 2D array `dp` of size `(m+1) x (n+1)`. The value `dp[i][j]` represents the edit distance between `S1[0..i-1]` and `S2[0..j-1]`.

#### Filling Rules

1. **First column** (`j = 0`): `dp[i][0] = i` (delete all `i` characters from S1)
2. **First row** (`i = 0`): `dp[0][j] = j` (insert all `j` characters of S2)
3. **If `S1[i-1] == S2[j-1]`**: `dp[i][j] = dp[i-1][j-1]` (no operation, take diagonal)
4. **If `S1[i-1] != S2[j-1]`**: `dp[i][j] = 1 + min(dp[i][j-1], dp[i-1][j], dp[i-1][j-1])`

| Cell Referenced | Operation |
|:---|:---|
| `dp[i][j-1]` | Insert (left cell) |
| `dp[i-1][j]` | Delete (top cell) |
| `dp[i-1][j-1]` | Replace (diagonal cell) |

<img src="img/dp_edit_distance_cell.png" alt="Edit Distance 3-Choice DP Cell" width="400">

```java
public class Test {
    static int editDist(String s1, String s2) {
        int m = s1.length(), n = s2.length();
        int[][] dp = new int[m + 1][n + 1];

        // Fill first column
        for (int i = 0; i <= m; i++)
            dp[i][0] = i;

        // Fill first row
        for (int j = 0; j <= n; j++)
            dp[0][j] = j;

        // Fill remaining entries
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (s1.charAt(i - 1) == s2.charAt(j - 1))
                    dp[i][j] = dp[i - 1][j - 1];
                else
                    dp[i][j] = 1 + Math.min(
                        dp[i][j - 1],       // Insert
                        Math.min(
                            dp[i - 1][j],    // Delete
                            dp[i - 1][j - 1] // Replace
                        )
                    );
            }
        }

        return dp[m][n];
    }

    public static void main(String[] args) {
        System.out.println(editDist("CAT", "CUT"));       // Output: 1
        System.out.println(editDist("SATURDAY", "SUNDAY")); // Output: 3
    }
}
```

**⚡ Time Complexity:** O(m * n)  
**💾 Auxiliary Space:** O(m * n)

<details>
<summary><b>🤔 Doubt: Why fill the first row <code>dp[0][j] = j</code> and first column <code>dp[i][0] = i</code> before the main loop?</b></summary>

These two loops fill the **base cases** — the edges of the table where one string is empty. Every interior cell is computed *from* them, so they must be seeded first.

**What `dp[i][j]` means:** the minimum number of operations (insert / delete / replace) to convert the **first `i` characters of `word1`** into the **first `j` characters of `word2`**. So:
- `dp[i][0]` → convert `word1[0..i-1]` into the **empty string** (`j = 0` means "0 chars of word2")
- `dp[0][j]` → convert the **empty string** into `word2[0..j-1]` (`i = 0` means "0 chars of word1")

**Why `dp[i][0] = i` (first column):** you have `i` characters in `word1` and need to reach the empty string. The only way is **`i` deletions** — one per character. No shortcut.
> `"abc"` → `""` costs 3 (delete `a`, delete `b`, delete `c`).

**Why `dp[0][j] = j` (first row):** you start from the empty string and need to build `word2[0..j-1]`, which has `j` characters. The only way is **`j` insertions** — one per character.
> `""` → `"xy"` costs 2 (insert `x`, insert `y`).

**The corner `dp[0][0] = 0`:** both loops write it (empty → empty = 0 operations). Harmless that it's set twice; the values agree.

**Visual — base cases for `word1="CAT"`, `word2="CUT"`:**
```
        ""  C   U   T
    "" [ 0   1   2   3 ]   ← dp[0][j] = j  (insert j chars)
    C  [ 1   .   .   . ]
    A  [ 2   .   .   . ]
    T  [ 3   .   .   . ]
       ↑
   dp[i][0] = i  (delete i chars)
```
The `0,1,2,3` along both edges are *literally* "how many ops to/from empty."

**Why it must come before the main loop:** every interior cell reads from the **row above** (`dp[i-1][*]`) and the **cell to the left** (`dp[i][j-1]`). The very first interior cell `dp[1][1]` needs `dp[0][1]`, `dp[1][0]`, and `dp[0][0]` — all base-case cells. If row 0 / column 0 aren't pre-filled, the first computation reads Java's zero-init garbage and **silently produces wrong answers** (no crash).

> 🔑 **One-line interview answer:** "Converting any string to/from the empty string costs exactly its length — `i` deletions or `j` insertions — so the first row and column are seeded with `0,1,2,…`; every other cell is derived from them."

---

</details>
<br/>

#### Dry-Run: Edit Distance Tabulation for S1 = "CAT", S2 = "CUT"

|  | **""** | **C** | **U** | **T** |
|:---|:---|:---|:---|:---|
| **""** | 0 | 1 | 2 | 3 |
| **C** | 1 | **0** ↖ | 1 | 2 |
| **A** | 2 | 1 | **1** | 2 |
| **T** | 3 | 2 | 2 | **1** ↖ |

Step-by-step computation:

| Cell | S1 char | S2 char | Match? | Computation | Value |
|:---|:---|:---|:---|:---|:---|
| dp[1][1] | C | C | Yes | dp[0][0] = 0 | **0** |
| dp[1][2] | C | U | No | 1 + min(dp[1][1], dp[0][2], dp[0][1]) = 1 + min(0, 2, 1) | **1** |
| dp[1][3] | C | T | No | 1 + min(dp[1][2], dp[0][3], dp[0][2]) = 1 + min(1, 3, 2) | **2** |
| dp[2][1] | A | C | No | 1 + min(dp[2][0], dp[1][1], dp[1][0]) = 1 + min(2, 0, 1) | **1** |
| dp[2][2] | A | U | No | 1 + min(dp[2][1], dp[1][2], dp[1][1]) = 1 + min(1, 1, 0) | **1** |
| dp[2][3] | A | T | No | 1 + min(dp[2][2], dp[1][3], dp[1][2]) = 1 + min(1, 2, 1) | **2** |
| dp[3][1] | T | C | No | 1 + min(dp[3][0], dp[2][1], dp[2][0]) = 1 + min(3, 1, 2) | **2** |
| dp[3][2] | T | U | No | 1 + min(dp[3][1], dp[2][2], dp[2][1]) = 1 + min(2, 1, 1) | **2** |
| dp[3][3] | T | T | Yes | dp[2][2] = 1 | **1** |

Result: `dp[3][3] = 1` (one replacement: A -> U)

#### Edit Distance vs LCS — Comparison

| Aspect | LCS | Edit Distance |
|:---|:---|:---|
| **Goal** | Maximize common subsequence length | Minimize operations to convert S1 to S2 |
| **When last chars match** | `1 + dp[i-1][j-1]` (add 1) | `dp[i-1][j-1]` (no cost) |
| **When last chars don't match** | `max(dp[i-1][j], dp[i][j-1])` | `1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])` |
| **Number of choices (no match)** | 2 (ignore from S1 or S2) | 3 (insert, delete, replace) |
| **Base case** | `dp[i][0] = 0`, `dp[0][j] = 0` | `dp[i][0] = i`, `dp[0][j] = j` |
| **Optimization direction** | Maximization | Minimization |

<img src="img/dp_ed_vs_lcs.png" alt="Edit Distance vs LCS — DP Table Comparison" width="700"/>

#### Practice Problem — LeetCode 72: Edit Distance

**Approach:**
- Use the Edit Distance tabulation from the theory section
- Base cases: `dp[i][0] = i`, `dp[0][j] = j`
- Match: `dp[i-1][j-1]`; No match: `1 + min(dp[i][j-1], dp[i-1][j], dp[i-1][j-1])`

**Time:** O(m × n) | **Space:** O(m × n)

---

<a id="regular-expression-matching--lc-10-"></a>
## 10. Regular Expression Matching — LC 10 🔥

> 🔗 **Practice:** [LeetCode 10 — Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching/) 🔥

Given a string `s` and a pattern `p`, implement matching with support for two special characters:

- `.` — matches **any single** character
- `*` — matches **zero or more** of the **preceding** element

The match must cover the **entire** string (not a substring). This is the 2D string-matching sibling of Edit Distance — same `dp[i][j]` grid, different transition.

**Examples:**

| s | p | Match | Why |
|:---|:---|:---:|:---|
| `"aa"` | `"a"` | ❌️ | `"a"` matches only one char |
| `"aa"` | `"a*"` | ✅ | `a*` = "a repeated zero+ times" → "aa" |
| `"ab"` | `".*"` | ✅ | `.*` = "any char, zero+ times" |
| `"mississippi"` | `"mis*is*p*."` | ❌️ | trailing `.` has nothing left to match |

> 🔑 **Key Insight:** `*` never stands alone — it always binds to the character **before** it (`p[j-2]`). So when you see `p[j-1] == '*'`, you decide on the *pair* `p[j-2]p[j-1]`: either **drop it** (zero occurrences) or **consume one char** of `s` if `p[j-2]` matches `s[i-1]`.

**DP definition:** `dp[i][j]` = `true` if `s[0..i-1]` matches `p[0..j-1]`.

**Transitions:**

| Case | Rule |
|:---|:---|
| `p[j-1] == '*'` | `dp[i][j] = dp[i][j-2]` (zero of preceding) **OR** `(matches(s[i-1], p[j-2]) && dp[i-1][j])` (one+ of preceding) |
| `p[j-1] == '.'` or `p[j-1] == s[i-1]` | `dp[i][j] = dp[i-1][j-1]` (consume one matching char) |
| otherwise | `dp[i][j] = false` |

where `matches(c, pc) = (pc == '.' || pc == c)`.

**Base cases:** `dp[0][0] = true`. For an empty `s`, `dp[0][j]` is true only when `p[j-1] == '*'` and `dp[0][j-2]` holds (the `x*` pair vanishes).

```java
public class Solution {
    public boolean isMatch(String s, String p) {
        int m = s.length(), n = p.length();
        boolean[][] dp = new boolean[m + 1][n + 1];
        dp[0][0] = true;

        // Empty string vs patterns like a*, a*b*, .* — only '*' can erase a pair
        for (int j = 1; j <= n; j++) {
            if (p.charAt(j - 1) == '*') {
                dp[0][j] = dp[0][j - 2];
            }
        }

        for (int i = 1; i <= m; i++) {
            char sc = s.charAt(i - 1);   // hoist: depends only on i, invariant across the inner j-loop
            for (int j = 1; j <= n; j++) {
                char pc = p.charAt(j - 1);
                if (pc == '*') {
                    // Zero occurrences of the preceding element p[j-2]
                    dp[i][j] = dp[i][j - 2];
                    // One+ occurrences: preceding must match current char of s
                    if (matches(sc, p.charAt(j - 2))) {
                        dp[i][j] = dp[i][j] || dp[i - 1][j];
                    }
                } else if (matches(sc, pc)) {
                    dp[i][j] = dp[i - 1][j - 1];
                }
            }
        }
        return dp[m][n];
    }

    private boolean matches(char c, char pc) {
        return pc == '.' || pc == c;
    }
}
```

**⚡ Time Complexity:** O(m × n) — fill every cell of the grid once
**💾 Auxiliary Space:** O(m × n) — DP table (compressible to two rows for O(n))

### Dry-Run (traced against the code): s = "aab", p = "c*.*b"

This single example exercises **all four** behaviours: `c*` → *zero* occurrences, `.` → *any* char, `.*` → *one+* occurrences, and a literal `b`. Here `m = 3` (`s = a a b`), `n = 5` (`p = c * . * b`), and `dp[i][j]` answers *"does `s[0..i-1]` match `p[0..j-1]`?"* — ✅ true, ❌️ false.

**Final `dp` grid.** Rows are indexed by `i` (chars of `s` consumed), columns by `j` (chars of `p` consumed). The *prefix* row/column below the indices shows what `s[0..i-1]` / `p[0..j-1]` actually is:

| `i \ j` | **0** | **1** | **2** | **3** | **4** | **5** |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **`p[0..j-1]` →** | ε | `c` | `c*` | `c*.` | `c*.*` | `c*.*b` |
| **0**  (`s`=ε) | ✅ | ❌️ | ✅ | ❌️ | ✅ | ❌️ |
| **1**  (`a`)   | ❌️ | ❌️ | ❌️ | ✅ | ✅ | ❌️ |
| **2**  (`aa`)  | ❌️ | ❌️ | ❌️ | ❌️ | ✅ | ❌️ |
| **3**  (`aab`) | ❌️ | ❌️ | ❌️ | ❌️ | ✅ | ✅ |

**Step ① — seed:** `dp[0][0] = true` (empty `s` matches empty `p`).

**Step ② — base row, the `for (j = 1..n)` loop** (empty `s`; only a `x*` pair can erase itself):

| j | `p[j-1]` | Code branch | `dp[0][j]` |
|:---:|:---:|:---|:---:|
| 1 | `c` | not `*` → left untouched | ❌️ |
| 2 | `*` | `dp[0][2] = dp[0][0]` (erase `c*`) | ✅ |
| 3 | `.` | not `*` → left untouched | ❌️ |
| 4 | `*` | `dp[0][4] = dp[0][2]` (erase `.*`) | ✅ |
| 5 | `b` | not `*` → left untouched | ❌️ |

**Step ③ — main fill, the nested `for i / for j` loops.** Each row is one inner-loop iteration showing the exact branch the code takes (`if (pc == '*')` vs `else if (matches(...))`) and the `matches(c, pc)` result. One table per outer-loop pass (`i`):

**`i = 1` → `s[0] = 'a'`:**

| j | `pc = p[j-1]` | Branch executed | `dp[1][j]` |
|:---:|:---:|:---|:---:|
| 1 | `c` | else-if: `matches('a','c')`=false → not set | ❌️ |
| 2 | `*` | zero `dp[1][0]`=❌️; one+ `matches('a','c')`=false | ❌️ |
| 3 | `.` | else-if: `matches('a','.')`=true → `dp[0][2]`=✅ | ✅ |
| 4 | `*` | zero `dp[1][2]`=❌️; one+ `matches('a','.')`=true → `dp[0][4]`=✅ | ✅ |
| 5 | `b` | else-if: `matches('a','b')`=false → not set | ❌️ |

**`i = 2` → `s[1] = 'a'`:**

| j | `pc = p[j-1]` | Branch executed | `dp[2][j]` |
|:---:|:---:|:---|:---:|
| 1 | `c` | else-if: `matches('a','c')`=false | ❌️ |
| 2 | `*` | zero `dp[2][0]`=❌️; one+ `matches('a','c')`=false | ❌️ |
| 3 | `.` | else-if: `matches('a','.')`=true → `dp[1][2]`=❌️ | ❌️ |
| 4 | `*` | zero `dp[2][2]`=❌️; one+ `matches('a','.')`=true → `dp[1][4]`=✅ | ✅ |
| 5 | `b` | else-if: `matches('a','b')`=false | ❌️ |

**`i = 3` → `s[2] = 'b'`:**

| j | `pc = p[j-1]` | Branch executed | `dp[3][j]` |
|:---:|:---:|:---|:---:|
| 1 | `c` | else-if: `matches('b','c')`=false | ❌️ |
| 2 | `*` | zero `dp[3][0]`=❌️; one+ `matches('b','c')`=false | ❌️ |
| 3 | `.` | else-if: `matches('b','.')`=true → `dp[2][2]`=❌️ | ❌️ |
| 4 | `*` | zero `dp[3][2]`=❌️; one+ `matches('b','.')`=true → `dp[2][4]`=✅ | ✅ |
| 5 | `b` | else-if: `matches('b','b')`=true → `dp[2][4]`=✅ | ✅ ← **answer** |

**Result:** `dp[3][5] = true` → `"aab"` matches `"c*.*b"` (`c*` → zero c's, `.*` → `"aa"`, `b` → `"b"`).

> 🔑 The two `*` moves to internalise, both visible above: **erase the pair** — `dp[i][j-2]`, look *two columns back* (e.g. `dp[1][4]` falling back to `dp[1][2]`); and **consume one char** — `dp[i-1][j]`, stay in the *same column* and step one row up (e.g. `dp[2][4]` pulling from `dp[1][4]`). Everything else is a plain diagonal match (`dp[i-1][j-1]`).

> 💡 **Contrast with Edit Distance (§9):** both walk an `(m+1) × (n+1)` grid, but Edit Distance *minimises a cost* while Regex Matching *propagates a boolean*. The twist here is `*` looking **two columns back** (`j-2`) instead of one — that's the whole difficulty.

---

## 🟡 1D Linear & Sequence DP 🔥🔥

> 🧩 **Pattern:** `dp[i]` depends only on a constant number of earlier states (`dp[i-1]`, `dp[i-2]`, …). Usually collapsible to **O(1) space**. House Robber, Climbing Stairs, and Jump Game live here.

---

<a id="11-maximum-sum-with-no-two-consecutive-elements"></a>
## 11. Maximum Sum with No Two Consecutive Elements — LC 198 ⚡

> 🔗 **Practice:** [LeetCode 198 — House Robber](https://leetcode.com/problems/house-robber/)

### Problem

Given an array of **positive integers**, find the **maximum sum** such that no two selected elements are adjacent (contiguous) in the array.

> 📝 **Note:** This is the classic **House Robber** problem on LeetCode.

**Examples:**

| Array | Max Sum | Selected |
|:---|:---|:---|
| `[1, 10, 2]` | **10** | {10} |
| `[8, 7, 6, 10]` | **18** | {8, 10} |
| `[10, 5, 15, 20]` | **30** | {10, 20} |
| `[10, 20, 30, 40, 50]` | **90** | {10, 30, 50} |

### Recursive Solution

For the last element, two choices:
1. **Exclude** it: result = `solve(n-1)`
2. **Include** it: result = `arr[n-1] + solve(n-2)` (skip the adjacent element)

Take the **maximum** of both choices.

**Base cases:** `n == 1` → return `arr[0]`; `n == 2` → return `max(arr[0], arr[1])`

**⚡ Time Complexity:** O(2^n) — same recurrence as Fibonacci

### DP Tabulation Solution

```java
static int maxSum(int[] arr, int n) {
    if (n == 1) return arr[0];

    int[] dp = new int[n + 1];
    dp[1] = arr[0];
    dp[2] = Math.max(arr[0], arr[1]);

    for (int i = 3; i <= n; i++)
        dp[i] = Math.max(dp[i - 1], dp[i - 2] + arr[i - 1]);

    return dp[n];
}
```

**⚡ Time Complexity:** Θ(n)  
**💾 Auxiliary Space:** Θ(n)

### Space-Optimized Solution (Θ(1) space)

Since each value only depends on the previous two, use two variables instead of an array:

```java
static int maxSum(int[] arr, int n) {
    if (n == 1) return arr[0];

    int prevPrev = arr[0];
    int prev = Math.max(arr[0], arr[1]);
    int result = prev;

    for (int i = 3; i <= n; i++) {
        result = Math.max(prev, prevPrev + arr[i - 1]);
        prevPrev = prev;
        prev = result;
    }

    return result;
}
```

**⚡ Time Complexity:** Θ(n)  
**💾 Auxiliary Space:** Θ(1)

### Dry-Run: [10, 5, 15, 20]

| i | dp[i-1] (exclude) | dp[i-2] + arr[i-1] (include) | dp[i] |
|:---|:---|:---|:---|
| 1 | — | — | **10** |
| 2 | — | — | max(10, 5) = **10** |
| 3 | dp[2]=10 | dp[1]+15=25 | max(10, 25) = **25** |
| 4 | dp[3]=25 | dp[2]+20=30 | max(25, 30) = **30** |

**Result:** dp[4] = **30** (select 10 and 20)

### Practice Problem — LeetCode 198: House Robber

**Approach:**
- Same as "Maximum Sum with No Two Consecutive Elements" from theory
- `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`
- Can be space-optimized to O(1) using two variables

**Time:** O(n) | **Space:** O(1)

---

<a id="12-minimum-jumps-to-reach-end"></a>
## 12. Minimum Jumps to Reach End ⚡

> 🔗 **Practice:** [LeetCode 45 — Jump Game II](https://leetcode.com/problems/jump-game-ii/)

### Problem

Given an array where each value represents the **maximum number of jumps** from that position, find the **minimum number of jumps** to reach the last element from the first. Return infinite if not reachable.

**Examples:**

| Array | Min Jumps | Path |
|:---|:---|:---|
| `[3, 4, 2, 1, 2, 1]` | **2** | Index 0 → 1 → 5 |
| `[4, 1, 5, 3, 1, 3, 2, 8]` | **3** | Index 0 → 2 → 5 → 7 |

### Recursive Solution

Start from the **last cell**. Consider all cells from which we can reach the last cell. Recursively find minimum jumps to reach each of those cells, take the minimum, and add 1.

**Base case:** If `n == 1` (already at the destination), return 0.

```java
static int minJumps(int[] arr, int n) {
    if (n == 1) return 0;

    int result = Integer.MAX_VALUE;
    for (int i = 0; i < n - 1; i++) {
        if (i + arr[i] >= n - 1) {
            int subResult = minJumps(arr, i + 1);
            if (subResult != Integer.MAX_VALUE)
                result = Math.min(result, subResult + 1);
        }
    }
    return result;
}
```

### DP Tabulation Solution

Create a 1D array `dp[n]` where `dp[i]` = minimum jumps to reach index `i`.

```java
static int minJumps(int[] arr, int n) {
    int[] dp = new int[n];
    dp[0] = 0;

    for (int i = 1; i < n; i++)
        dp[i] = Integer.MAX_VALUE;

    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (j + arr[j] >= i && dp[j] != Integer.MAX_VALUE) {
                dp[i] = Math.min(dp[i], dp[j] + 1);
            }
        }
    }

    return dp[n - 1];
}
```

**⚡ Time Complexity:** Θ(n²)  
**💾 Auxiliary Space:** Θ(n)

### Dry-Run: [3, 4, 2, 1, 2, 1]

| Index | Element | Reachable from | dp[i] |
|:---|:---|:---|:---|
| 0 | 3 | — (start) | **0** |
| 1 | 4 | 0 (0+3≥1) | dp[0]+1 = **1** |
| 2 | 2 | 0 (0+3≥2), 1 (1+4≥2) | min(dp[0]+1, dp[1]+1) = **1** |
| 3 | 1 | 0 (0+3≥3), 1 (1+4≥3), 2 (2+2≥3) | min(1, 2, 2) = **1** |
| 4 | 2 | 1 (1+4≥4), 2 (2+2≥4) | min(dp[1]+1, dp[2]+1) = **2** |
| 5 | 1 | 1 (1+4≥5), 4 (4+2≥5) | min(dp[1]+1, dp[4]+1) = **2** |

**Result:** `dp[5] = 2`

### Practice Problem — LeetCode 45: Jump Game II

**Approach:**
- DP: O(n²) as shown in theory section
- Greedy: O(n) — track the farthest reachable position and number of jumps at each step
- LeetCode expects the O(n) greedy approach

**Time:** O(n) greedy | **Space:** O(1)

### Practice Problem — LeetCode 55: Jump Game

**Approach:**
- Track `maxReach`: farthest index reachable so far
- For each index `i`, if `i > maxReach`, return false (can't be reached)
- Update `maxReach = max(maxReach, i + nums[i])`
- Return true if loop completes

**Time:** O(n) | **Space:** O(1)

---

<a id="13-1d-linear-dp-patterns"></a>
## 13. 1D Linear DP Patterns 🔥🔥

> 🎯 **This section covers the most-asked "warmup" DP problems** — Climbing Stairs, House Robber II, Unique Paths, Decode Ways, and Word Break. These are asked in almost every DSA round as the first DP problem, regardless of company tier. Master these early — they are broken out as **§15–§25** below.

The pattern for all problems here:
- Define `dp[i]` = answer for first `i` elements (or index `i`)
- Base cases are small and explicit
- Recurrence uses 1–3 previous states
- Space can always be optimized to O(1) or O(small constant)

---

<a id="14-climbing-stairs"></a>
## 14. Climbing Stairs 🔥🔥

> 🔗 **Practice:** [LeetCode 70 — Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) 🔥🔥

**Problem:** Given `n` steps, you can climb 1 or 2 steps at a time. How many distinct ways can you reach the top?

**Examples:**

| n | Ways | Paths |
|:---|:---|:---|
| 1 | **1** | {1} |
| 2 | **2** | {1,1}, {2} |
| 3 | **3** | {1,1,1}, {1,2}, {2,1} |
| 4 | **5** | {1,1,1,1},{1,1,2},{1,2,1},{2,1,1},{2,2} |

> 🔑 **Key Insight:** This is Fibonacci in disguise. To reach step `n`, you came from step `n-1` (took 1 step) or step `n-2` (took 2 steps). So `dp[n] = dp[n-1] + dp[n-2]`.

**Recurrence:** `dp[i] = dp[i-1] + dp[i-2]`  
**Base cases:** `dp[1] = 1`, `dp[2] = 2`

```java
public class Solution {
    public int climbStairs(int n) {
        if (n <= 2) return n;
        int prev2 = 1, prev1 = 2;
        for (int i = 3; i <= n; i++) {
            int curr = prev1 + prev2;
            prev2 = prev1;
            prev1 = curr;
        }
        return prev1;
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1)

**Dry-Run: n = 5**

| i | dp[i] | Computation |
|:---|:---|:---|
| 1 | 1 | base case |
| 2 | 2 | base case |
| 3 | **3** | 2 + 1 |
| 4 | **5** | 3 + 2 |
| 5 | **8** | 5 + 3 |

### Practice Problem — LeetCode 70: Climbing Stairs

**Approach:**
- `dp[i] = dp[i-1] + dp[i-2]` with base cases `dp[1]=1`, `dp[2]=2`
- Space-optimized: use two variables `prev1`, `prev2` instead of an array

**Time:** O(n) | **Space:** O(1)

---

<a id="15-min-cost-climbing-stairs"></a>
## 15. Min Cost Climbing Stairs 🔥

> 🔗 **Practice:** [LeetCode 746 — Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/)

**Problem:** Given an array `cost[]` where `cost[i]` is the cost to step on stair `i`, find the minimum total cost to reach the top. You can start from index 0 or 1 and take 1 or 2 steps from any stair.

**Examples:**

| cost | Min Cost | Path |
|:---|:---|:---|
| `[10, 15, 20]` | **15** | Start at 1 (pay 15), jump 2 to top |
| `[1, 100, 1, 1, 1, 100, 1, 1, 100, 1]` | **6** | Steps 0,2,3,4,6,7,9 |

**Recurrence:** `dp[i] = cost[i] + min(dp[i-1], dp[i-2])`  
**Base cases:** `dp[0] = cost[0]`, `dp[1] = cost[1]`  
**Answer:** `min(dp[n-1], dp[n-2])`

```java
public class Solution {
    public int minCostClimbingStairs(int[] cost) {
        int n = cost.length;
        int prev2 = cost[0], prev1 = cost[1];
        for (int i = 2; i < n; i++) {
            int curr = cost[i] + Math.min(prev1, prev2);
            prev2 = prev1;
            prev1 = curr;
        }
        return Math.min(prev1, prev2);
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1)

### Practice Problem — LeetCode 746: Min Cost Climbing Stairs

**Approach:**
- `dp[i] = cost[i] + min(dp[i-1], dp[i-2])`
- Answer is `min(dp[n-1], dp[n-2])` — can reach top from either of last two stairs
- Optimizable to O(1) space using two variables

**Time:** O(n) | **Space:** O(1)

---

<a id="16-house-robber-ii"></a>
## 16. House Robber II 🔥🔥

> 🔗 **Practice:** [LeetCode 213 — House Robber II](https://leetcode.com/problems/house-robber-ii/)

**Problem:** Same as House Robber (§12) but the houses are arranged in a **circle** — the first and last houses are adjacent. No two adjacent houses can be robbed. Find the maximum amount.

**Examples:**

| nums | Max Amount | Strategy |
|:---|:---|:---|
| `[2, 3, 2]` | **3** | Rob house 1 only |
| `[1, 2, 3, 1]` | **4** | Rob houses 0 and 2 |
| `[1, 2, 3]` | **3** | Rob house 2 only |

> 🔑 **Key Insight:** Because the array is circular, house 0 and house n-1 cannot both be robbed. Split into two overlapping linear sub-problems: rob `nums[0..n-2]` OR rob `nums[1..n-1]`. Take the max of both results. Each sub-problem is standard House Robber (§12).

```java
public class Solution {
    public int rob(int[] nums) {
        int n = nums.length;
        if (n == 1) return nums[0];
        if (n == 2) return Math.max(nums[0], nums[1]);
        return Math.max(
            robLinear(nums, 0, n - 2),   // Exclude last house
            robLinear(nums, 1, n - 1)    // Exclude first house
        );
    }

    private int robLinear(int[] nums, int start, int end) {
        int prev2 = 0, prev1 = 0;
        for (int i = start; i <= end; i++) {
            int curr = Math.max(prev1, prev2 + nums[i]);
            prev2 = prev1;
            prev1 = curr;
        }
        return prev1;
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1)

**Dry-Run: [2, 3, 2]**

- Sub-problem 1 (indices 0–1 = `[2, 3]`): rob house 0 or 1 → max = **3**
- Sub-problem 2 (indices 1–2 = `[3, 2]`): rob house 1 or 2 → max = **3**
- Result: max(3, 3) = **3**

### Practice Problem — LeetCode 213: House Robber II

**Approach:**
- Split: run linear House Robber on `nums[0..n-2]` and `nums[1..n-1]`
- Return max of both results
- This works because first and last house can't both be included

**Time:** O(n) | **Space:** O(1)

---

<a id="17-unique-paths"></a>
## 17. Unique Paths 🔥🔥

> 🔗 **Practice:** [LeetCode 62 — Unique Paths](https://leetcode.com/problems/unique-paths/)

**Problem:** A robot is on an `m × n` grid at the top-left corner. It can only move **right** or **down**. How many unique paths reach the bottom-right corner?

**Examples:**

| m | n | Unique Paths |
|:---|:---|:---|
| 3 | 7 | **28** |
| 3 | 2 | **3** |
| 1 | 1 | **1** |

> 🔑 **Key Insight:** `dp[i][j]` = number of ways to reach cell `(i, j)`. You can only arrive from the left `dp[i][j-1]` or from above `dp[i-1][j]`. So `dp[i][j] = dp[i-1][j] + dp[i][j-1]`. First row and column are all 1 (only one way to reach any cell in the first row/column).

```java
public class Solution {
    public int uniquePaths(int m, int n) {
        int[][] dp = new int[m][n];

        // First row: only one way (keep going right)
        for (int j = 0; j < n; j++) dp[0][j] = 1;
        // First col: only one way (keep going down)
        for (int i = 0; i < m; i++) dp[i][0] = 1;

        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
            }
        }
        return dp[m - 1][n - 1];
    }
}
```

**⚡ Time Complexity:** O(m × n)  
**💾 Auxiliary Space:** O(m × n), optimizable to O(n)

**Dry-Run: m=3, n=3**

|  | **col 0** | **col 1** | **col 2** |
|:---|:---|:---|:---|
| **row 0** | 1 | 1 | 1 |
| **row 1** | 1 | 2 | 3 |
| **row 2** | 1 | 3 | **6** |

Result: `dp[2][2] = 6`

### Practice Problem — LeetCode 62: Unique Paths

**Approach:**
- Initialize first row and column to 1
- Fill remaining: `dp[i][j] = dp[i-1][j] + dp[i][j-1]`
- Space optimize: use a single 1D array of size `n`, update in-place

**Time:** O(m × n) | **Space:** O(n) with optimization

---

<a id="18-decode-ways"></a>
## 18. Decode Ways 🔥

> 🔗 **Practice:** [LeetCode 91 — Decode Ways](https://leetcode.com/problems/decode-ways/)

**Problem:** A message is encoded by mapping 'A'→"1", 'B'→"2", ..., 'Z'→"26". Given a string of digits, count the number of ways to decode it.

**Examples:**

| s | Ways | Decodings |
|:---|:---|:---|
| `"12"` | **2** | "AB"(1,2) or "L"(12) |
| `"226"` | **3** | "BZ"(2,26), "VF"(22,6), "BBF"(2,2,6) |
| `"06"` | **0** | '0' cannot start a valid encoding |

**Edge cases:** `'0'` has no single-digit mapping. A two-digit group is valid only if it's between 10 and 26.

**Recurrence:**  
- `dp[i]` = number of ways to decode `s[0..i-1]`
- `dp[0] = 1` (empty string — one way)
- `dp[1] = (s[0] != '0') ? 1 : 0`
- For `i >= 2`:
  - One-digit: if `s[i-1] != '0'` → add `dp[i-1]`
  - Two-digit: if `s[i-2..i-1]` is between 10 and 26 → add `dp[i-2]`

```java
public class Solution {
    public int numDecodings(String s) {
        int n = s.length();
        int[] dp = new int[n + 1];
        dp[0] = 1;
        dp[1] = s.charAt(0) != '0' ? 1 : 0;

        for (int i = 2; i <= n; i++) {
            // Single digit
            if (s.charAt(i - 1) != '0')
                dp[i] += dp[i - 1];

            // Two digits
            int twoDigit = Integer.parseInt(s.substring(i - 2, i));
            if (twoDigit >= 10 && twoDigit <= 26)
                dp[i] += dp[i - 2];
        }
        return dp[n];
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(n), optimizable to O(1)

**Dry-Run: "226"**

| i | s[i-1] | dp[i] from single | two-digit | dp[i] |
|:---|:---|:---|:---|:---|
| 0 | — | — | — | **1** |
| 1 | '2' | ≠ '0' → dp[0]=1 | — | **1** |
| 2 | '2' | ≠ '0' → dp[1]=1 | "22"=22 ✓ → dp[0]=1 | **2** |
| 3 | '6' | ≠ '0' → dp[2]=2 | "26"=26 ✓ → dp[1]=1 | **3** |

Result: `dp[3] = 3`

<details>
<summary><b>🐛 Bug: '0' handling in Decode Ways</b></summary>

Two common bugs:

1. **`s[i-1] == '0'`** — Do NOT add `dp[i-1]` for the one-digit case. '0' is not a valid single-digit code (no letter maps to 0).

2. **Two-digit starting with '0'** — "05", "00", "09" etc. are invalid. The check `twoDigit >= 10` handles this automatically since 05 = 5 which is < 10.

3. **Leading '0'** — If `s[0] == '0'`, `dp[1] = 0` and the entire result will be 0 because all subsequent dp values depend on dp[1] or dp[0].

**Interview pattern:** Whenever you see `'0'` handling in DP problems, add explicit guards for both single-digit and two-digit paths.

---

</details>
<br/>

### Practice Problem — LeetCode 91: Decode Ways

**Approach:**
- `dp[i]` = number of decodings for first `i` chars
- Add `dp[i-1]` if current char != '0'; add `dp[i-2]` if two-digit substring is 10–26
- Handle '0' carefully — it invalidates the one-digit path

**Time:** O(n) | **Space:** O(n)

---

<a id="19-word-break"></a>
## 19. Word Break 🔥

> 🔗 **Practice:** [LeetCode 139 — Word Break](https://leetcode.com/problems/word-break/)

**Problem:** Given a string `s` and a dictionary `wordDict`, return true if `s` can be segmented into a sequence of dictionary words.

**Examples:**

| s | wordDict | Result |
|:---|:---|:---|
| `"leetcode"` | `["leet","code"]` | **true** — "leet"+"code" |
| `"applepenapple"` | `["apple","pen"]` | **true** — "apple"+"pen"+"apple" |
| `"catsandog"` | `["cats","dog","sand","and","cat"]` | **false** |

**Approach:** `dp[i]` = true if `s[0..i-1]` can be segmented. For each position `i`, check all substrings `s[j..i-1]` — if `dp[j]` is true AND `s[j..i-1]` is in the dictionary, then `dp[i]` is true.

```java
public class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        Set<String> dict = new HashSet<>(wordDict);
        int n = s.length();
        boolean[] dp = new boolean[n + 1];
        dp[0] = true;   // empty string is always valid

        for (int i = 1; i <= n; i++) {
            for (int j = 0; j < i; j++) {
                if (dp[j] && dict.contains(s.substring(j, i))) {
                    dp[i] = true;
                    break;
                }
            }
        }
        return dp[n];
    }
}
```

**⚡ Time Complexity:** O(n² × m) where m = avg word length for substring check; O(n²) with a trie  
**💾 Auxiliary Space:** O(n + dict size)

**Dry-Run: s = "leetcode", dict = {"leet", "code"}**

| i | j range | dp[j] && dict contains s[j..i-1]? | dp[i] |
|:---|:---|:---|:---|
| 0 | — | — | **true** |
| 1–3 | — | no valid split | **false** |
| 4 | j=0 | dp[0]=true, "leet" ∈ dict ✓ | **true** |
| 5–7 | — | no valid split | **false** |
| 8 | j=4 | dp[4]=true, "code" ∈ dict ✓ | **true** |

Result: `dp[8] = true`

### Practice Problem — LeetCode 139: Word Break

**Approach:**
- `dp[i]` = true if `s[0..i-1]` can be formed from dictionary words
- For each `i`, check all splits `s[j..i-1]`: if `dp[j]` is true and the substring is in dict, `dp[i] = true`
- Use a HashSet for O(1) word lookup

**Time:** O(n²) | **Space:** O(n)

---

<a id="20-max-product-subarray"></a>
## 20. Maximum Product Subarray 🔥🔥

> 🔗 **Practice:** [LeetCode 152 — Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/)

**Problem:** Find the contiguous subarray with the largest product.

**Examples:**

| nums | Max Product | Subarray |
|:---|:---|:---|
| `[2, 3, -2, 4]` | **6** | `[2, 3]` |
| `[-2, 0, -1]` | **0** | `[0]` |
| `[-2, 3, -4]` | **24** | `[-2, 3, -4]` |

> 🔑 **Key Insight:** Unlike Maximum Subarray Sum (Kadane's), you must track **both** the current maximum AND minimum product. A large negative number can become the maximum product if multiplied by another negative number.

**Recurrence:**
- `maxProd[i] = max(nums[i], maxProd[i-1] × nums[i], minProd[i-1] × nums[i])`
- `minProd[i] = min(nums[i], maxProd[i-1] × nums[i], minProd[i-1] × nums[i])`

```java
public class Solution {
    public int maxProduct(int[] nums) {
        int maxProd = nums[0], minProd = nums[0], result = nums[0];

        for (int i = 1; i < nums.length; i++) {
            int tempMax = Math.max(nums[i],
                          Math.max(maxProd * nums[i], minProd * nums[i]));
            minProd = Math.min(nums[i],
                     Math.min(maxProd * nums[i], minProd * nums[i]));
            maxProd = tempMax;
            result = Math.max(result, maxProd);
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1)

**Dry-Run: [2, 3, -2, 4]**

| i | nums[i] | maxProd | minProd | result |
|:---|:---|:---|:---|:---|
| 0 | 2 | **2** | 2 | **2** |
| 1 | 3 | **6** | 3 | **6** |
| 2 | -2 | **-2** | -12 | **6** |
| 3 | 4 | **-8** | -48 | **6** |

Wait — for i=2, nums[i]=-2: max(-2, 6×-2=-12, 2×-2=-4) = **-2**; min = -12. For i=3, nums[i]=4: max(4, -2×4=-8, -12×4=-48) = **4**. Let me redo:

| i | nums[i] | candidates | maxProd | minProd | result |
|:---|:---|:---|:---|:---|:---|
| 0 | 2 | — | **2** | 2 | **2** |
| 1 | 3 | max(3,6,6)=6; min(3,6,6) | **6** | 3 | **6** |
| 2 | -2 | max(-2,-12,-6)=-2; min(-2,-12,-6) | **-2** | -12 | **6** |
| 3 | 4 | max(4,-8,-48)=4; min(4,-8,-48) | **4** | -48 | **6** |

Result: **6**

> ⚠️ **Warning:** Save `tempMax` before updating `minProd` — both use the old `maxProd`. If you update `maxProd` first, `minProd` computation will use the wrong value.

### Practice Problem — LeetCode 152: Maximum Product Subarray

**Approach:**
- Maintain `maxProd`, `minProd`, and global `result`
- At each step, candidate = `nums[i]`, `maxProd×nums[i]`, `minProd×nums[i]`
- Update both max and min from these three candidates (save temp before updating)

**Time:** O(n) | **Space:** O(1)

---

<a id="21-combination-sum-iv"></a>
## 21. Combination Sum IV 🔥

> 🔗 **Practice:** [LeetCode 377 — Combination Sum IV](https://leetcode.com/problems/combination-sum-iv/)

**Problem:** Given an array of distinct integers `nums` and a target, return the number of possible **ordered** combinations that sum to target. (Order matters: `[1,2]` and `[2,1]` are different.)

**Examples:**

| nums | target | Result |
|:---|:---|:---|
| `[1, 2, 3]` | 4 | **7** |
| `[9]` | 3 | **0** |

> ⚠️ **Do not confuse with Coin Change II (§6)** which counts UNORDERED combinations. Here, `[1,2]` and `[2,1]` are different — this counts permutations.

**Key difference:**

| Problem | Table orientation | Same coin reusable | Order matters |
|:---|:---|:---|:---|
| Coin Change II (§6) | Coins in outer loop, sum in inner | Yes | No |
| **Combination Sum IV** | Sum in outer loop, coins in inner | Yes | **Yes** |

**Recurrence:** `dp[i] = sum of dp[i - num]` for all `num` in `nums` where `num <= i`  
**Base case:** `dp[0] = 1`

```java
public class Solution {
    public int combinationSum4(int[] nums, int target) {
        int[] dp = new int[target + 1];
        dp[0] = 1;
        for (int i = 1; i <= target; i++) {
            for (int num : nums) {
                if (num <= i)
                    dp[i] += dp[i - num];
            }
        }
        return dp[target];
    }
}
```

**⚡ Time Complexity:** O(target × nums.length)  
**💾 Auxiliary Space:** O(target)

**Dry-Run: nums=[1,2,3], target=4**

| i | dp[i-1] | dp[i-2] | dp[i-3] | dp[i] |
|:---|:---|:---|:---|:---|
| 0 | — | — | — | **1** |
| 1 | dp[0]=1 | — | — | **1** |
| 2 | dp[1]=1 | dp[0]=1 | — | **2** |
| 3 | dp[2]=2 | dp[1]=1 | dp[0]=1 | **4** |
| 4 | dp[3]=4 | dp[2]=2 | dp[1]=1 | **7** |

### Practice Problem — LeetCode 377: Combination Sum IV

**Approach:**
- `dp[i]` = number of ordered combinations summing to `i`
- Loop: for each target value, try all nums — this counts permutations
- Contrast: Coin Change II loops nums in outer loop (counts combinations only)

**Time:** O(target × n) | **Space:** O(target)

---

<a id="22-best-time-cooldown"></a>
## 22. Best Time to Buy and Sell Stock with Cooldown 🔥

> 🔗 **Practice:** [LeetCode 309 — Best Time to Buy and Sell Stock with Cooldown](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/)

**Problem:** Given stock prices, find the maximum profit. You may complete multiple transactions but must wait 1 day after selling (cooldown) before buying again.

**Examples:**

| prices | Max Profit | Explanation |
|:---|:---|:---|
| `[1, 2, 3, 0, 2]` | **3** | Buy day 0, sell day 1, cooldown, buy day 3, sell day 4 |
| `[1]` | **0** | Only one price, no transaction possible |

> 🔑 **Key Insight — State Machine DP:** Model three states per day:  
> - **hold**: currently holding a stock  
> - **sold**: just sold today (must cooldown tomorrow)  
> - **rest**: in cooldown or idle (can buy tomorrow)

**Transitions:**
- `hold[i] = max(hold[i-1], rest[i-1] - prices[i])` — keep holding OR buy today (can only buy from rest state)
- `sold[i] = hold[i-1] + prices[i]` — sell today (was holding)
- `rest[i] = max(rest[i-1], sold[i-1])` — idle or came from cooldown

**Answer:** `max(sold[n-1], rest[n-1])` — best is to have just sold or be idle (never profitable to end while holding)

```java
public class Solution {
    public int maxProfit(int[] prices) {
        int n = prices.length;
        int hold = -prices[0], sold = 0, rest = 0;

        for (int i = 1; i < n; i++) {
            int prevHold = hold, prevSold = sold, prevRest = rest;
            hold = Math.max(prevHold, prevRest - prices[i]);
            sold = prevHold + prices[i];
            rest = Math.max(prevRest, prevSold);
        }
        return Math.max(sold, rest);
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1)

**Dry-Run: [1, 2, 3, 0, 2]**

| i | prices[i] | hold | sold | rest | note |
|:---|:---|:---|:---|:---|:---|
| 0 | 1 | -1 | 0 | 0 | buy on day 0 |
| 1 | 2 | max(-1, 0-2)=-1 | -1+2=1 | max(0,0)=0 | sell on day 1 |
| 2 | 3 | max(-1, 0-3)=-1 | -1+3=2 | max(0,1)=1 | sell on day 2 |
| 3 | 0 | max(-1, 1-0)=1 | -1+0=-1 | max(1,2)=2 | buy on day 3 |
| 4 | 2 | max(1, 2-2)=1 | 1+2=3 | max(2,-1)=2 | sell on day 4 |

Result: max(sold=3, rest=2) = **3**

### Practice Problem — LeetCode 309: Best Time to Buy/Sell with Cooldown

**Approach:**
- Track three states: `hold`, `sold`, `rest`
- `hold = max(hold, rest - price)` · `sold = hold + price` · `rest = max(rest, sold)`
- Save previous values before updating (all transitions use previous day's state)
- Answer: `max(sold, rest)` at end

**Time:** O(n) | **Space:** O(1)

---

<a id="23-palindromic-substrings"></a>
## 23. Palindromic Substrings 🔥

> 🔗 **Practice:** [LeetCode 647 — Palindromic Substrings](https://leetcode.com/problems/palindromic-substrings/) 🔥 *(solved via expand-around-center — worked in [`09_String.md` §10](09_String.md#10-palindromic-substrings); this section is the DP-table framing)*

**Problem:** Count the number of palindromic substrings in a string.

**Examples:**

> 🔑 **Key Insight:** Same expand-around-center technique as Longest Palindromic Substring ([`09_String.md` §11](09_String.md#11-longest-palindromic-substring)), but instead of tracking the longest, **count** every valid palindrome found.

```java
public class Solution {
    private int count = 0;

    public int countSubstrings(String s) {
        for (int i = 0; i < s.length(); i++) {
            expand(s, i, i);       // Odd-length
            expand(s, i, i + 1);   // Even-length
        }
        return count;
    }

    private void expand(String s, int lo, int hi) {
        while (lo >= 0 && hi < s.length() && s.charAt(lo) == s.charAt(hi)) {
            count++;
            lo--;
            hi++;
        }
    }
}
```

**⚡ Time Complexity:** O(n²)  
**💾 Auxiliary Space:** O(1)

### Practice Problem — LeetCode 647: Palindromic Substrings

**Approach:**
- For each center (n odd centers + n-1 even centers), expand while characters match
- Increment count for each valid palindrome found during expansion

**Time:** O(n²) | **Space:** O(1)

---

<a id="24-maximal-square"></a>
## 24. Maximal Square — LC 221 🔥

**Problem:** Given an `m × n` binary matrix filled with `'0'`s and `'1'`s, find the largest **square** containing only `'1'`s and return its area.

**Examples:**

| Matrix | Largest Side | Area |
|:---|:---|:---|
| `[["1","0","1","0","0"],["1","0","1","1","1"],["1","1","1","1","1"],["1","0","0","1","0"]]` | **2** | **4** |
| `[["0","1"],["1","0"]]` | **1** | **1** |

> 🔑 **Key Insight:** `dp[i][j]` = side length of the largest square whose **bottom-right corner** is at `(i, j)`. Every square has exactly one bottom-right corner, so this covers every possible square exactly once. The recurrence is `dp[i][j] = min(top, left, diagonal) + 1` if `matrix[i][j] == '1'`, else `0`.

<details>
<summary><b>🤔 Doubt: How does the DP recurrence work?</b></summary>

To form a square of side `k` ending at `(i, j)`, three neighboring cells must simultaneously support a `(k-1) × (k-1)` square:

```
┌─────────────┬──────┐
│             │      │
│  diagonal   │ top  │
│  (i-1,j-1)  │(i-1,j)│
├─────────────┼──────┤
│    left     │ here │
│   (i,j-1)   │ (i,j)│
└─────────────┴──────┘
```

- **top** `dp[i-1][j]` — column above must support `k-1` rows upward
- **left** `dp[i][j-1]` — row to the left must support `k-1` columns leftward
- **diagonal** `dp[i-1][j-1]` — top-left block must already be `(k-1) × (k-1)`

If any one is smaller, the square can't grow to size `k`. So the max is the **min** of all three, plus 1 for the current cell.

**Why `min(h, width)` not `h * width` like LC 85?**

`h * width` allows non-square rectangles (e.g. 3×1). Taking `min(h, width)` forces equal sides — you discard the excess dimension that can't be matched on the other side.

---

</details>
<br/>

```
dp[i][j] = min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1]) + 1
```

```java
class Solution {
    public int maximalSquare(char[][] matrix) {
        int m = matrix.length, n = matrix[0].length;
        int[][] dp = new int[m + 1][n + 1];
        int maxSide = 0;

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (matrix[i - 1][j - 1] == '1') {
                    dp[i][j] = Math.min(dp[i-1][j], Math.min(dp[i][j-1], dp[i-1][j-1])) + 1;
                    maxSide = Math.max(maxSide, dp[i][j]);
                }
            }
        }

        return maxSide * maxSide;
    }
}
```

**⚡ Time Complexity:** O(m × n)
**💾 Auxiliary Space:** O(m × n), optimizable to O(n)

**Dry-Run:** `matrix = [[1,0,1,0,0],[1,0,1,1,1],[1,1,1,1,1],[1,0,0,1,0]]`

`dp` is 1-indexed with a padding row and column of zeros. Cell is 0 if `matrix[i-1][j-1] = '0'`.

```
         j=1  j=2  j=3  j=4  j=5
i=0:  0   0    0    0    0    0     ← padding row
i=1:  0   1    0    1    0    0     matrix row 0: 1 0 1 0 0
i=2:  0   1    0    1    1    1     matrix row 1: 1 0 1 1 1
i=3:  0   1    1    1   [2]   2     matrix row 2: 1 1 1 1 1
i=4:  0   1    0    0    1    0     matrix row 3: 1 0 0 1 0
      ↑
   padding col
```

Key cells:

| Cell | matrix | top | left | diag | dp value |
|------|--------|-----|------|------|----------|
| dp[1][1] | '1' | dp[0][1]=0 | dp[1][0]=0 | dp[0][0]=0 | min(0,0,0)+1 = **1** |
| dp[2][3] | '1' | dp[1][3]=1 | dp[2][2]=0 | dp[1][2]=0 | min(1,0,0)+1 = **1** |
| dp[3][4] | '1' | dp[2][4]=1 | dp[3][3]=1 | dp[2][3]=1 | min(1,1,1)+1 = **2** ← max |
| dp[3][5] | '1' | dp[2][5]=1 | dp[3][4]=2 | dp[2][4]=1 | min(1,2,1)+1 = **2** |

`maxSide = 2` → area = 2 × 2 = **4** ✓

The 2×2 square sits at matrix rows 1–2, cols 3–4:
```
1 1   ← row 1
1 1   ← row 2
```

<details>
<summary><b>🤔 Doubt: How do you reduce space from O(m×n) to O(n)?</b></summary>

Each cell depends only on the **previous row** (`top`, `diagonal`) and the **current row** (`left`) — never two rows back. So you don't need the whole grid; keep **one 1-D row** and overwrite it left → right.

The only catch is the **diagonal** `dp[i-1][j-1]`: in a single array, `dp[j-1]` is overwritten to the *current* row's value before you need it as the diagonal, so stash the pre-overwrite value in a `prev` scalar.

```java
public int maximalSquare(char[][] matrix) {
    int m = matrix.length, n = matrix[0].length;
    int[] dp = new int[n + 1];     // one row, not m rows
    int maxSide = 0;
    for (int i = 1; i <= m; i++) {
        int prev = 0;              // dp[i-1][j-1] (diagonal); 0 at the left border
        for (int j = 1; j <= n; j++) {
            int top = dp[j];       // save dp[i-1][j] BEFORE overwriting
            if (matrix[i - 1][j - 1] == '1') {
                dp[j] = 1 + Math.min(dp[j],          // top
                             Math.min(dp[j - 1],     // left
                                      prev));        // diagonal
                maxSide = Math.max(maxSide, dp[j]);
            } else {
                dp[j] = 0;         // MUST reset — stale value corrupts the next row
            }
            prev = top;            // this row's top becomes next column's diagonal
        }
    }
    return maxSide * maxSide;
}
```

**Mapping back to the 2-D recurrence:**

- `dp[j]` *before* overwrite = `dp[i-1][j]` → **top**
- `dp[j-1]` (already updated this row) = `dp[i][j-1]` → **left**
- `prev` (carried from the previous column) = `dp[i-1][j-1]` → **diagonal**

**Two gotchas:**

- The `else { dp[j] = 0; }` is mandatory here — unlike the 2-D version (whose array starts zeroed), a stale `dp[j]` would poison every row below it.
- "O(n)" is really **O(min(m, n))** — size the array to the shorter dimension and loop over the longer. Time is unchanged at O(m×n).

**Interview tip:** lead with the 2-D version (clearer to explain and dry-run, lower bug risk), then *name* this optimization — "each cell only needs the previous row, so I can roll to a 1-D array with a `prev` scalar for the diagonal." Code it only if asked; the `prev`/`top` shuffle is an easy place to introduce a live bug.

---

</details>
<br/>

> 🪄 **Alternative — Histogram approach:** Treat each row as the bottom of a histogram of consecutive 1's stacking upward, then run a stack-based scan. Slower in practice (stack overhead per row) but reuses the LC 85 scaffold. See [`11_Stack.md → §11.b`](11_Stack.md#11b-maximal-square-lc-221) for the variant.

### Practice Problem — LeetCode 221: Maximal Square

**Approach:**
- `dp[i][j]` = side of largest square ending at `(i, j)` as bottom-right corner
- Use padding row/col to avoid boundary checks
- Track running `maxSide`; final answer is `maxSide²`
- Space optimize: a single 1D array of size `n+1` works since each cell only depends on the previous row and the cell to its left

**Time:** O(m × n) | **Space:** O(n) with optimization

---

## 🔴 Interval & Game DP ⚡

> 🧩 **Pattern:** `dp[i][j]` over a range `[i..j]`, filled by **increasing interval length** (diagonal order). Try every split / partition point `k` inside the range. MCM, Burst Balloons, and Egg Drop follow this shape.

---

<a id="25-optimal-strategy-for-a-game"></a>
## 25. Optimal Strategy for a Game ⚡

> 🔗 **Practice:** [GFG — Optimal Strategy For A Game](https://www.geeksforgeeks.org/problems/optimal-strategy-for-a-game-1587115620/1)

### Problem

Given an **even number** of coins in a row, two players take turns picking a coin from either end. The first player goes first. Both play optimally. Find the **maximum value** the first player can guarantee.

**Examples:**

| Coins | First Player Max | Strategy |
|:---|:---|:---|
| `[20, 5, 4, 6]` | **25** | Pick 20, opponent picks 6, pick 5 → 20+5=25 |
| `[2, 3, 15, 7]` | **17** | Pick 2, opponent picks 7, pick 15 → 2+15=17 |

> 📝 **Note:** A simpler related problem is "never lose the game" — always pick even-indexed or odd-indexed coins (whichever sum is larger). This guarantees at least a tie, but doesn't always maximize the value.

### Recursive Solution (without sum parameter)

When you pick coin `i` or coin `j`, the **opponent** will leave you the **minimum** of the two options (opponent plays optimally).

```java
static int solve(int[] arr, int i, int j) {
    if (i + 1 == j)
        return Math.max(arr[i], arr[j]);

    return Math.max(
        arr[i] + Math.min(solve(arr, i + 2, j), solve(arr, i + 1, j - 1)),
        arr[j] + Math.min(solve(arr, i + 1, j - 1), solve(arr, i, j - 2))
    );
}
```

**Logic breakdown:**
- Pick `arr[i]`: opponent picks whichever gives you **minimum** → `min(solve(i+2, j), solve(i+1, j-1))`
- Pick `arr[j]`: opponent picks whichever gives you **minimum** → `min(solve(i+1, j-1), solve(i, j-2))`
- Take the **max** of these two choices

### DP Tabulation (Diagonal Filling)

Two parameters `i` and `j`. Create an `n × n` table. Fill **diagonally** because `dp[i][j]` depends on entries 2 rows below in the same or adjacent columns.

```java
static int solve(int[] arr, int n) {
    int[][] dp = new int[n][n];

    // Base case: gap = 1 (two elements)
    for (int i = 0; i < n - 1; i++)
        dp[i][i + 1] = Math.max(arr[i], arr[i + 1]);

    // Fill for gaps 3, 5, 7, ... (always even number of coins between i and j)
    for (int gap = 3; gap < n; gap += 2) {
        for (int i = 0; i + gap < n; i++) {
            int j = i + gap;
            dp[i][j] = Math.max(
                arr[i] + Math.min(dp[i + 2][j], dp[i + 1][j - 1]),
                arr[j] + Math.min(dp[i + 1][j - 1], dp[i][j - 2])
            );
        }
    }

    return dp[0][n - 1];
}
```

**⚡ Time Complexity:** Θ(n²)  
**💾 Auxiliary Space:** Θ(n²)

### Dry-Run: [20, 5, 4, 6]

**Gap 1 (base case):**

| Cell | Coins | Value |
|:---|:---|:---|
| dp[0][1] | {20, 5} | max(20, 5) = **20** |
| dp[1][2] | {5, 4} | max(5, 4) = **5** |
| dp[2][3] | {4, 6} | max(4, 6) = **6** |

**Gap 3 (full array):**

dp[0][3]:
- Pick arr[0]=20: 20 + min(dp[2][3], dp[1][2]) = 20 + min(6, 5) = 20 + 5 = **25**
- Pick arr[3]=6: 6 + min(dp[1][2], dp[0][1]) = 6 + min(5, 20) = 6 + 5 = **11**
- Result: max(25, 11) = **25**

> 🔑 **Key Insight:** The diagonal filling pattern is necessary because `dp[i][j]` needs values from lower diagonals. Normal row-by-row filling would try to use values not yet computed.

### Practice Problem — GFG: Optimal Strategy For A Game

**Approach:**
- Use the diagonal DP approach from theory section
- For each pair (i, j), pick the corner that gives maximum value considering opponent's optimal play

**Time:** O(n²) | **Space:** O(n²)

---

<a id="26-count-bsts-with-n-keys-catalan-numbers"></a>
## 26. Count BSTs with N Keys (Catalan Numbers) 💤

> 🔗 **Practice:** [LeetCode 96 — Unique Binary Search Trees](https://leetcode.com/problems/unique-binary-search-trees/)

### Problem

Given `n` distinct keys, count the number of **structurally unique BSTs** that can be formed.

**Examples:**

### Recursive Structure

For `n` keys, try each key as the root. If key `k` is root:
- Left subtree has `k-1` keys → `result(k-1)` structures
- Right subtree has `n-k` keys → `result(n-k)` structures
- Total for this root: `result(k-1) × result(n-k)`

**Formula:**

```
result(n) = Σ result(i) × result(n - i - 1)    for i = 0 to n-1
```

**Base case:** `result(0) = 1`

### DP Tabulation Solution

```java
static int countBSTs(int n) {
    int[] dp = new int[n + 1];
    dp[0] = 1;

    for (int i = 1; i <= n; i++) {
        dp[i] = 0;
        for (int j = 0; j < i; j++)
            dp[i] += dp[j] * dp[i - j - 1];
    }

    return dp[n];
}
```

**⚡ Time Complexity:** O(n²)  
**💾 Auxiliary Space:** Θ(n)

### Dry-Run

| i | Computation | dp[i] |
|:---|:---|:---|
| 0 | Base case | **1** |
| 1 | dp[0] × dp[0] = 1 | **1** |
| 2 | dp[0]×dp[1] + dp[1]×dp[0] = 1+1 | **2** |
| 3 | dp[0]×dp[2] + dp[1]×dp[1] + dp[2]×dp[0] = 2+1+2 | **5** |
| 4 | dp[0]×dp[3] + dp[1]×dp[2] + dp[2]×dp[1] + dp[3]×dp[0] = 5+2+2+5 | **14** |

> 📝 **Note:** This is the **nth Catalan number**. The direct formula is `C(n) = (2n)! / ((n+1)! × n!)`, which can be computed in Θ(n) time and Θ(1) space. The DP approach is still valuable for understanding the recursive structure.

---

<a id="27-allocate-minimum-pages"></a>
## 27. Allocate Minimum Pages ⚡

> 🔗 **Practice:** [GFG — Allocate Minimum Number of Pages](https://www.geeksforgeeks.org/problems/allocate-minimum-number-of-pages0937/1)

### Problem

Given `n` books with page counts and `k` students, allocate books such that:
1. Each student gets **contiguous** books
2. Every book is allocated to exactly one student
3. **Minimize the maximum** pages any student reads

**Examples:**

| Pages | k | Min of Max | Allocation |
|:---|:---|:---|:---|
| `[10, 20, 30, 40]` | 2 | **60** | {10,20,30} and {40} |
| `[10, 20, 30]` | 1 | **60** | One student reads all |
| `[10, 5, 30, 1, 2, 5, 10, 10]` | 3 | **30** | {10,5}, {30}, {1,2,5,10,10} |

### Recursive Solution

Try all possible positions for the first partition. Assign one contiguous segment to the current student, recursively allocate the remaining books to `k-1` students.

```java
static int allocate(int[] arr, int n, int k) {
    if (k == 1) return sum(arr, 0, n - 1);
    if (n == 1) return arr[0];

    int result = Integer.MAX_VALUE;
    for (int i = 1; i < n; i++) {
        int maxPages = Math.max(
            allocate(arr, i, k - 1),        // k-1 students for first i books
            sum(arr, i, n - 1)               // Current student gets remaining
        );
        result = Math.min(result, maxPages);
    }
    return result;
}
```

### DP Tabulation Solution

Two parameters: `n` (number of books) and `k` (number of students). Create a 2D array `dp[k+1][n+1]`.

```java
static int allocate(int[] arr, int n, int k) {
    int[][] dp = new int[k + 1][n + 1];

    // 1 student: reads all books
    for (int j = 1; j <= n; j++)
        dp[1][j] = sum(arr, 0, j - 1);

    // 1 book: allocated to one student
    for (int i = 1; i <= k; i++)
        dp[i][1] = arr[0];

    // Fill remaining
    for (int i = 2; i <= k; i++) {
        for (int j = 2; j <= n; j++) {
            dp[i][j] = Integer.MAX_VALUE;
            for (int p = 1; p < j; p++) {
                int val = Math.max(dp[i - 1][p], sum(arr, p, j - 1));
                dp[i][j] = Math.min(dp[i][j], val);
            }
        }
    }

    return dp[k][n];
}
```

**⚡ Time Complexity:** O(n³ × k) — can be optimized to O(n² × k) with prefix sums  
**💾 Auxiliary Space:** Θ(n × k)

### Dry-Run: pages = [10, 20, 30, 40], k = 2

| | **1 book** | **2 books** | **3 books** | **4 books** |
|:---|:---|:---|:---|:---|
| **1 student** | 10 | 30 | 60 | 100 |
| **2 students** | 10 | 20 | 30 | **60** |

**Key cell dp[2][4]** (2 students, 4 books):
- p=1: max(dp[1][1], sum(1..3)) = max(10, 90) = 90
- p=2: max(dp[1][2], sum(2..3)) = max(30, 70) = 70
- p=3: max(dp[1][3], sum(3..3)) = max(60, 40) = **60**
- Result: min(90, 70, 60) = **60**

> 📝 **Note:** A **binary search** solution exists with time complexity O(n × log(sum)), which may be faster when the sum of pages is not too large. The binary search approach searches for the answer (maximum pages) and checks feasibility using a greedy allocation.

---

<a id="28-quick-reference--all-practice-problems"></a>
## 28. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode** and **GeeksforGeeks** problem referenced in this document, organized by topic with difficulty and relevance.

### 🟢 Subsequence & String DP

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) · [GFG](https://www.geeksforgeeks.org/problems/longest-common-subsequence-1587115620/1) | LC + GFG | 🟡 Medium | [§4 LCS Tabulation](#4-longest-common-subsequence) | 🔥 High |
| 2 | [Edit Distance](https://leetcode.com/problems/edit-distance/) | LC | 🟡 Medium | [§9 Edit Distance DP](#9-edit-distance) | 🔥 High |
| 3 | [Longest Palindromic Subsequence](https://leetcode.com/problems/longest-palindromic-subsequence/) | LC | 🟡 Medium | [§4 Variations of LCS](#4-longest-common-subsequence) | 🔥 High |
| 4 | [Shortest Common Supersequence](https://leetcode.com/problems/shortest-common-supersequence/) | LC | 🔴 Hard | [§4 Variations of LCS](#4-longest-common-subsequence) | ⭐ Medium |
| 24 | [Delete Operation for Two Strings](https://leetcode.com/problems/delete-operation-for-two-strings/) | LC | 🟡 Medium | [§4 Variations of LCS](#4-longest-common-subsequence) | 🔥 High |
| 25 | [Longest Repeating Subsequence](https://www.geeksforgeeks.org/problems/longest-repeating-subsequence2004/1) | GFG | 🟡 Medium | [§4 Variations of LCS](#4-longest-common-subsequence) | ⭐ Medium |
| 26 | [Print All LCS Sequences](https://www.geeksforgeeks.org/problems/print-all-lcs-sequences3413/1) | GFG | 🟡 Medium | [§4 Variations of LCS](#4-longest-common-subsequence) | ⭐ Medium |
| 27 | [Min Deletions and Insertions](https://www.geeksforgeeks.org/problems/minimum-number-of-deletions-and-insertions0209/1) | GFG | 🟡 Medium | [§4 Variations of LCS](#4-longest-common-subsequence) | 🔥🔥 High |
| 50 | [Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching/) | LC | 🔴 Hard | [§10 Regex Matching](#regular-expression-matching--lc-10-) | 🔥 High |
| 51 | [Shortest Common Supersequence (GFG)](https://www.geeksforgeeks.org/problems/shortest-common-supersequence0322/1) | GFG | 🔴 Hard | [§4 Variations of LCS](#4-longest-common-subsequence) | 🔥 High |
| 52 | [Uncrossed Lines](https://leetcode.com/problems/uncrossed-lines/) | LC | 🟡 Medium | [§4 Variations of LCS](#4-longest-common-subsequence) | 🔥 High |
| 53 | [Maximum Length of Repeated Subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/) | LC | 🟡 Medium | [§4 Var · #1 Longest Common Substring](#longest-common-substring) | 🔥🔥 High |
| 54 | [Is Subsequence](https://leetcode.com/problems/is-subsequence/) | LC | 🟢 Easy | [§4 Var · #10 Sequence Pattern Matching](#sequence-pattern-matching) | ⚡ Medium |
| 55 | [Minimum ASCII Delete Sum for Two Strings](https://leetcode.com/problems/minimum-ascii-delete-sum-for-two-strings/) | LC | 🟡 Medium | [§4 Var · #3 Min Insertions & Deletions](#4-longest-common-subsequence) | ⚡ Medium |
| 57 | [Minimum Insertion Steps to Make a String Palindrome](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome/) | LC | 🔴 Hard | [§4 Var · #4 Min Insertions to Palindrome](#minimum-insertions-to-make-palindrome) | 🔥🔥 High |
| 58 | [Minimum Deletions to Make String Palindrome](https://www.geeksforgeeks.org/problems/minimum-deletitions1648/1) | GFG | 🟡 Medium | [§4 Var · #5 Min Deletions to Palindrome](#minimum-deletions-to-make-palindrome) | 🔥 High |

### 🟡 Sequence & Array DP — LIS Variations

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 10 | [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | LC | 🟡 Medium | [§5 LIS](#5-longest-increasing-subsequence-lis) | 🔥🔥 High |
| 28 | [Minimum Deletions to Make Sorted](https://www.geeksforgeeks.org/problems/minimum-number-of-deletions-to-make-a-sorted-sequence3248/1) | GFG | 🟡 Medium | [§5 Var.1 — Min Deletions](#variations-of-lis-) | 🔥 High |
| 29 | [Minimum Operations to Make a Subsequence](https://leetcode.com/problems/minimum-operations-to-make-a-subsequence/) | LC | 🔴 Hard | [§5 Var.5 — Min Operations](#variations-of-lis-) | 🔥 High |
| 30 | [Maximum Sum Increasing Subsequence](https://www.geeksforgeeks.org/problems/maximum-sum-increasing-subsequence4749/1) | GFG | 🟡 Medium | [§5 Var.2 — MSIS](#variations-of-lis-) | 🔥 High |
| 31 | [Longest Bitonic Subsequence](https://www.geeksforgeeks.org/problems/longest-bitonic-subsequence0824/1) | GFG | 🟡 Medium | [§5 Var.3 — Bitonic](#variations-of-lis-) | 🔥🔥 High |
| 32 | [Minimum Number of Removals to Make Mountain Array](https://leetcode.com/problems/minimum-number-of-removals-to-make-mountain-array/) | LC | 🔴 Hard | [§5 Var.3 — Bitonic](#variations-of-lis-) | 🔥🔥 High |
| 33 | [Russian Doll Envelopes](https://leetcode.com/problems/russian-doll-envelopes/) *(Building Bridges twin)* | LC | 🔴 Hard | [§5 Var.4 — Bridges](#variations-of-lis-) | 🔥 High |

### 🔵 Knapsack & Subset Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 5 | [0-1 Knapsack](https://www.geeksforgeeks.org/problems/0-1-knapsack-problem0945/1) | GFG | 🟡 Medium | [§6.a 0-1 Knapsack](#6a-0-1-knapsack) | 🔥 High |
| 6 | [Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) | LC | 🟡 Medium | [§6.b #2 Equal Sum Partition](#knap-equal-partition) | 🔥 High |
| 7 | [Target Sum](https://leetcode.com/problems/target-sum/) | LC | 🟡 Medium | [§6.b #6 Target Sum](#knap-target-sum) | 🔥 High |
| 8 | [Coin Change](https://leetcode.com/problems/coin-change/) | LC | 🟡 Medium | [§6.b #9 Min Coins](#knap-coin-change-min) | 🔥 High |
| 9 | [Coin Change II](https://leetcode.com/problems/coin-change-ii/) | LC | 🟡 Medium | [§6.b #8 Coin Change Count](#knap-coin-change-count) | 🔥 High |
| 79 | [Coin Change — Number of Ways](https://www.geeksforgeeks.org/problems/coin-change2448/1) | GFG | 🟡 Medium | [§6.b #8 Coin Change Count](#knap-coin-change-count) | 🔥 High |
| 59 | [Subset Sum Problem](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1) | GFG | 🟡 Medium | [§6.b #1 Subset Sum — Boolean](#knap-subset-sum) | 🔥🔥 High |
| 60 | [Minimum Sum Partition](https://www.geeksforgeeks.org/problems/minimum-sum-partition3317/1) | GFG | 🟡 Medium | [§6.b #4 Min Subset Sum Diff](#knap-min-subset-diff) | 🔥 High |
| 61 | [Last Stone Weight II](https://leetcode.com/problems/last-stone-weight-ii/) | LC | 🟡 Medium | [§6.b #4 Min Subset Sum Diff](#knap-min-subset-diff) | ⚡ Medium |
| 62 | [Partitions with Given Difference](https://www.geeksforgeeks.org/problems/partitions-with-given-difference/1) | GFG | 🟡 Medium | [§6.b #5 Count Subsets w/ Diff](#knap-count-subsets-diff) | 🔥 High |
| 78 | [Perfect Sum Problem](https://www.geeksforgeeks.org/problems/perfect-sum-problem5633/1) | GFG | 🟡 Medium | [§6.b #3 Count Subsets w/ Sum](#knap-count-subsets-sum) | 🔥🔥 High |
| 63 | [Unbounded Knapsack](https://www.geeksforgeeks.org/problems/knapsack-with-duplicate-items4201/1) | GFG | 🟡 Medium | [§6.b #7 Unbounded Knapsack](#knap-unbounded) | 🔥🔥 High |
| 64 | [Perfect Squares](https://leetcode.com/problems/perfect-squares/) | LC | 🟡 Medium | [§6.b #12 Perfect Squares](#knap-perfect-squares) | 🔥 High |
| 70 | [Partition to K Equal Sum Subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/) | LC | 🟡 Medium | [§6.b #2 Equal Sum Partition](#knap-equal-partition) | ⚡ Medium |
| 71 | [Minimize Sum Difference of Two Subsets](https://leetcode.com/problems/partition-array-into-two-arrays-to-minimize-sum-difference/) | LC | 🔴 Hard | [§6.b #4 Min Subset Sum Diff](#knap-min-subset-diff) | ⚡ Medium |
| 72 | [Minimum Cost For Tickets](https://leetcode.com/problems/minimum-cost-for-tickets/) | LC | 🟡 Medium | [§6.b #9 Min Coins](#knap-coin-change-min) | ⚡ Medium |
| 73 | [Integer Break](https://leetcode.com/problems/integer-break/) | LC | 🟡 Medium | [§6.b #10 Rod Cutting](#knap-rod-cutting) | ⚡ Medium |

### 🟡 Sequence & Array DP

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 11 | [House Robber](https://leetcode.com/problems/house-robber/) | LC | 🟡 Medium | [§11 Max Sum No Adjacent](#11-maximum-sum-with-no-two-consecutive-elements) | 🔥 High |
| 12 | [Jump Game II](https://leetcode.com/problems/jump-game-ii/) | LC | 🟡 Medium | [§12 Min Jumps](#12-minimum-jumps-to-reach-end) | ⭐ Medium |
| 13 | [Optimal Strategy For A Game](https://www.geeksforgeeks.org/problems/optimal-strategy-for-a-game-1587115620/1) | GFG | 🟡 Medium | [§25 Game Strategy](#25-optimal-strategy-for-a-game) | ⭐ Medium |
| 14 | [Rod Cutting](https://www.geeksforgeeks.org/problems/rod-cutting0840/1) | GFG | 🟡 Medium | [§6.b Classic Rod Cutting](#knap-rod-cutting) | ⭐ Medium |
| 49 | [Maximize The Cut Segments](https://www.geeksforgeeks.org/problems/cutted-segments1642/1) | GFG | 🟡 Medium | [§6 Maximum Cuts in a Rod](#knap-max-cuts-rod) | ⚡ Medium |
| 19 | [Arithmetic Slices II - Subsequence](https://leetcode.com/problems/arithmetic-slices-ii-subsequence/) | LC | 🔴 Hard | — | ⭐ Medium |
| 20 | [Ugly Number II](https://leetcode.com/problems/ugly-number-ii/) | LC | 🟡 Medium | — | 💡 Medium |
| 21 | [Arithmetic Slices](https://leetcode.com/problems/arithmetic-slices/) | LC | 🟡 Medium | — | ⭐ Medium |
| 22 | [Count Numbers with Unique Digits](https://leetcode.com/problems/count-numbers-with-unique-digits/) | LC | 🟡 Medium | — | 💡 Medium |
| 23 | [Number of Digit One](https://leetcode.com/problems/number-of-digit-one/) | LC | 🔴 Hard | — | ⭐ Medium |

### 🟢 1D Linear DP Patterns

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 36 | [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | LC | 🟢 Easy | [§14 Climbing Stairs](#14-climbing-stairs) | 🔥🔥 High |
| 37 | [Min Cost Climbing Stairs](https://leetcode.com/problems/min-cost-climbing-stairs/) | LC | 🟢 Easy | [§15 Min Cost Climbing Stairs](#15-min-cost-climbing-stairs) | 🔥 High |
| 38 | [House Robber II](https://leetcode.com/problems/house-robber-ii/) | LC | 🟡 Medium | [§16 House Robber II](#16-house-robber-ii) | 🔥🔥 High |
| 39 | [Unique Paths](https://leetcode.com/problems/unique-paths/) | LC | 🟡 Medium | [§17 Unique Paths](#17-unique-paths) | 🔥🔥 High |
| 40 | [Decode Ways](https://leetcode.com/problems/decode-ways/) | LC | 🟡 Medium | [§18 Decode Ways](#18-decode-ways) | 🔥 High |
| 41 | [Word Break](https://leetcode.com/problems/word-break/) | LC | 🟡 Medium | [§19 Word Break](#19-word-break) | 🔥 High |
| 42 | [Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) | LC | 🟡 Medium | [§20 Maximum Product Subarray](#20-max-product-subarray) | 🔥🔥 High |
| 43 | [Combination Sum IV](https://leetcode.com/problems/combination-sum-iv/) | LC | 🟡 Medium | [§21 Combination Sum IV](#21-combination-sum-iv) | 🔥 High |
| 44 | [Best Time to Buy/Sell Stock with Cooldown](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) | LC | 🟡 Medium | [§22 Best Time with Cooldown](#22-best-time-cooldown) | 🔥 High |
| 45 | [Palindromic Substrings](https://leetcode.com/problems/palindromic-substrings/) | LC | 🟡 Medium | [§23 Palindromic Substrings](#23-palindromic-substrings) | 🔥 High |
| 46 | [Jump Game](https://leetcode.com/problems/jump-game/) | LC | 🟡 Medium | [§12 Min Jumps — LC 55 card](#12-minimum-jumps-to-reach-end) | 🔥 High |
| 48 | [Maximal Square](https://leetcode.com/problems/maximal-square/) | LC | 🟡 Medium | [§24 Maximal Square](#24-maximal-square) | 🔥 High |

### 🟣 MCM & Partition DP

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 15 | [Matrix Chain Multiplication](https://www.geeksforgeeks.org/problems/matrix-chain-multiplication0303/1) | GFG | 🔴 Hard | [§7.a MCM Core](#7a-mcm-core) | ⭐ Medium |
| 16 | [Burst Balloons](https://leetcode.com/problems/burst-balloons/) | LC | 🔴 Hard | [§7.b #4 Burst Balloons](#mcm-burst-balloons) | 🔥 High |
| 17 | [Palindrome Partitioning II](https://leetcode.com/problems/palindrome-partitioning-ii/) | LC | 🔴 Hard | [§7.b #1 Palindrome Partitioning](#mcm-palindrome-partition) | 🔥 High |
| 18 | [Super Egg Drop](https://leetcode.com/problems/super-egg-drop/) | LC | 🔴 Hard | [§7.b #5 Egg Dropping](#mcm-egg-dropping) | ⭐ Medium |
| 65 | [Boolean Parenthesization](https://www.geeksforgeeks.org/problems/boolean-parenthesization5610/1) | GFG | 🔴 Hard | [§7.b #2 Boolean Parenthesization](#mcm-boolean-parenthesization) | 🔥 High |
| 74 | [Palindrome Partitioning III](https://leetcode.com/problems/palindrome-partitioning-iii/) | LC | 🔴 Hard | [§7.b #1 Palindrome Partitioning](#mcm-palindrome-partition) | ⚡ Medium |
| 75 | [Different Ways to Add Parentheses](https://leetcode.com/problems/different-ways-to-add-parentheses/) | LC | 🟡 Medium | [§7.b #2 Boolean Parenthesization](#mcm-boolean-parenthesization) | ⚡ Medium |
| 76 | [Egg Drop With 2 Eggs and N Floors](https://leetcode.com/problems/egg-drop-with-2-eggs-and-n-floors/) | LC | 🟡 Medium | [§7.b #5 Egg Dropping](#mcm-egg-dropping) | ⚡ Medium |
| 77 | [Unique Binary Search Trees](https://leetcode.com/problems/unique-binary-search-trees/) | LC | 🟡 Medium | [§26 Count BSTs (Catalan)](#26-count-bsts-with-n-keys-catalan-numbers) | ⚡ Medium |
| 66 | [Scramble String](https://leetcode.com/problems/scramble-string/) | LC | 🔴 Hard | [§7.b #3 Scrambled String](#mcm-scrambled-string) | 💡 Medium |

### 🌳 Tree DP

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 67 | [Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) | LC | 🟢 Easy | [§8.a Diameter](#8a-tree-diameter) | 🔥🔥 High |
| 68 | [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | LC | 🔴 Hard | [§8.b Max Path — Any to Any](#8b-tree-max-path-any) | 🔥🔥 High |
| 69 | [Max Path Sum between 2 Leaves](https://practice.geeksforgeeks.org/problems/maximum-path-sum/1) | GFG | 🔴 Hard | [§8.c Max Path — Leaf to Leaf](#8c-tree-max-path-leaf) | 🔥 High |

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  :  4 problems  █░░░░░░░░░░░░░░░░░░░░░░░░  ( 5%)
🟡 Medium        : 50 problems  █████████████████░░░░░░░░  (68%)
🔴 Hard          : 19 problems  ███████░░░░░░░░░░░░░░░░░░  (26%)
─────────────────────────────
📌 Total         : 73 problems
🔗 LeetCode      : 54 problems
🔗 GeeksforGeeks : 20 problems
   (1 problem — LCS — is listed on both platforms, so these sum to 74)
```

> 💡 **Tip:** Start with 🟢 Easy problems to build fundamentals, then progress to 🟡 Medium. The 🔴 Hard problems are frequently asked in **FAANG** interviews.

---

<a id="29-section-coverage-tracker"></a>