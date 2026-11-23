# Dynamic Programming Patterns 🔥🔥

> **Source:** [LeetCode Discuss — Dynamic Programming Patterns](https://leetcode.com/discuss/study-guide/458695/Dynamic-Programming-Patterns)  
> **Priority:** 🔥🔥 VH — highest ROI topic for Tier-1 interviews (Razorpay, PhonePe, Swiggy)  
> **Cross-ref:** `dsa-algo/19_Dynamic_Programming.md`

---

## Table of Contents

1. [The DP Framework](#1-the-dp-framework)
2. [Pattern 1 — Fibonacci / 1D Linear DP](#2-pattern-1--fibonacci--1d-linear-dp)
3. [Pattern 2 — 0/1 Knapsack](#3-pattern-2--01-knapsack)
4. [Pattern 3 — Unbounded Knapsack](#4-pattern-3--unbounded-knapsack)
5. [Pattern 4 — Longest Common Subsequence (LCS)](#5-pattern-4--longest-common-subsequence-lcs)
6. [Pattern 5 — Palindrome DP](#6-pattern-5--palindrome-dp)
7. [Pattern 6 — Matrix / Grid DP](#7-pattern-6--matrix--grid-dp)
8. [Pattern 7 — Interval DP](#8-pattern-7--interval-dp)
9. [Pattern 8 — State Machine DP](#9-pattern-8--state-machine-dp)
10. [Pattern 9 — Digit DP](#10-pattern-9--digit-dp)
11. [Quick Identification Guide](#11-quick-identification-guide)
12. [Problem List](#12-problem-list)

---

## What Makes a Problem a DP Problem?

Two necessary conditions:
1. **Overlapping subproblems** — the same subproblem is solved multiple times (recursion tree has repeated nodes)
2. **Optimal substructure** — the optimal solution to the whole problem can be built from optimal solutions to subproblems

**3-Question Framework for any DP problem:**
1. **DEFINE** — what does `dp[i]` represent?
2. **RECURRENCE** — how does `dp[i]` relate to previous states?
3. **BASE CASE** — what are the smallest known values?

---

## 1. The DP Framework

Every DP solution answers 3 questions:

```
1. DEFINE: What does dp[i] (or dp[i][j]) represent?
2. RECURRENCE: How does dp[i] relate to dp[i-1], dp[i-k]...?
3. BASE CASE: What is dp[0], dp[1]...?
```

**Top-down (memoization) vs Bottom-up (tabulation):**
```java
// Top-down template
Map<Integer, Integer> memo = new HashMap<>();
int solve(int n) {
    if (n <= 1) return n;                          // base case
    if (memo.containsKey(n)) return memo.get(n);   // cached
    int res = solve(n-1) + solve(n-2);
    memo.put(n, res);
    return res;
}

// Bottom-up template
int[] dp = new int[n + 1];
dp[0] = 0; dp[1] = 1;                             // base cases
for (int i = 2; i <= n; i++) {
    dp[i] = dp[i-1] + dp[i-2];                    // recurrence
}
return dp[n];
```

---

## 2. Pattern 1 — Fibonacci / 1D Linear DP

> 📖 **Deep dive →** [§15 1D Linear DP Patterns](../19_Dynamic_Programming.md#15-1d-linear-dp-patterns) · [§13 House Robber](../19_Dynamic_Programming.md#13-maximum-sum-with-no-two-consecutive-elements) · [§14 Jump Game](../19_Dynamic_Programming.md#14-minimum-jumps-to-reach-end) · [§6 LIS](../19_Dynamic_Programming.md#6-longest-increasing-subsequence-lis)

**Signature:** `dp[i]` depends only on `dp[i-1]`, `dp[i-2]`, or `dp[i-k]`.

```java
// Climbing Stairs — LC 70
// dp[i] = number of ways to reach step i
// dp[i] = dp[i-1] + dp[i-2]
int[] dp = new int[n + 1];
dp[1] = 1; dp[2] = 2;
for (int i = 3; i <= n; i++) dp[i] = dp[i-1] + dp[i-2];
return dp[n];

// Space-optimized (O(1)):
int a = 1, b = 2;
for (int i = 3; i <= n; i++) { int c = a + b; a = b; b = c; }
return b;
```

**Canonical problems:**
| # | Problem | Recurrence |
|---|---------|-----------|
| [LC 70](https://leetcode.com/problems/climbing-stairs/) | Climbing Stairs 🔥🔥 | `dp[i] = dp[i-1] + dp[i-2]` |
| [LC 198](https://leetcode.com/problems/house-robber/) | House Robber 🔥🔥 | `dp[i] = max(dp[i-1], dp[i-2] + nums[i])` |
| [LC 213](https://leetcode.com/problems/house-robber-ii/) | House Robber II 🔥🔥 | Run LC 198 on two subarrays |
| [LC 746](https://leetcode.com/problems/min-cost-climbing-stairs/) | Min Cost Climbing Stairs ⚡ | `dp[i] = cost[i] + min(dp[i-1], dp[i-2])` |
| [LC 300](https://leetcode.com/problems/longest-increasing-subsequence/) | Longest Increasing Subsequence 🔥🔥 | `dp[i] = max(dp[j]+1) for j<i, nums[j]<nums[i]` |
| [LC 91](https://leetcode.com/problems/decode-ways/) | Decode Ways 🔥🔥 | `dp[i] = dp[i-1] (if valid 1-digit) + dp[i-2] (if valid 2-digit)` |
| [LC 55](https://leetcode.com/problems/jump-game/) | Jump Game I 🔥🔥 | Greedy: track max reachable index |
| [LC 152](https://leetcode.com/problems/maximum-product-subarray/) | Maximum Product Subarray 🔥🔥 | Track both max and min (negatives flip sign) |
| [LC 139](https://leetcode.com/problems/word-break/) | Word Break ⚡ | `dp[i] = dp[j] && s[j..i] in dict` |

<details>
<summary><b>💡 Java Solution — Maximum Product Subarray</b></summary>

```java
// LC 152 — Maximum Product Subarray
// Key: track both max and min because a negative * negative = positive
int maxProduct(int[] nums) {
    int maxProd = nums[0], minProd = nums[0], result = nums[0];
    for (int i = 1; i < nums.length; i++) {
        int tempMax = Math.max(nums[i], Math.max(maxProd * nums[i], minProd * nums[i]));
        minProd     = Math.min(nums[i], Math.min(maxProd * nums[i], minProd * nums[i]));
        maxProd     = tempMax;
        result = Math.max(result, maxProd);
    }
    return result;
}
```

---

</details>
<br/>

<details>
<summary><b>💡 Java Solution — Jump Game I</b></summary>

```java
// LC 55 — Jump Game I (Greedy beats O(n²) DP)
boolean canJump(int[] nums) {
    int maxReach = 0;
    for (int i = 0; i < nums.length; i++) {
        if (i > maxReach) return false;  // can't reach index i
        maxReach = Math.max(maxReach, i + nums[i]);
    }
    return true;
}
// Note: O(n²) DP works but greedy O(n) is the expected interview answer
```

---

</details>
<br/>

<details>
<summary><b>💡 Java Solution — Decode Ways</b></summary>

```java
// LC 91 — Decode Ways
// dp[i] = number of ways to decode s[0..i-1]
int numDecodings(String s) {
    int n = s.length();
    int[] dp = new int[n + 1];
    dp[0] = 1;
    dp[1] = s.charAt(0) == '0' ? 0 : 1;
    for (int i = 2; i <= n; i++) {
        int oneDigit = s.charAt(i - 1) - '0';
        int twoDigit = Integer.parseInt(s.substring(i - 2, i));
        if (oneDigit >= 1) dp[i] += dp[i - 1];     // single char decode
        if (twoDigit >= 10 && twoDigit <= 26) dp[i] += dp[i - 2];  // two-char decode
    }
    return dp[n];
}
// Edge cases: '0' alone is invalid; "10" and "20" are valid but "30" is not
```

---

</details>
<br/>

**Follow-up (LIS):** Can you do O(n log n)? — Use patience sorting with binary search on a `tails` array.

<details>
<summary><b>💡 Java Solution — Longest Increasing Subsequence O(n log n)</b></summary>

```java
// LC 300 — Longest Increasing Subsequence O(n log n)
// tails[i] = smallest tail element for LIS of length i+1
int lengthOfLIS(int[] nums) {
    int[] tails = new int[nums.length];
    int size = 0;
    for (int num : nums) {
        int pos = Arrays.binarySearch(tails, 0, size, num);
        if (pos < 0) pos = -(pos + 1);  // insertion point
        tails[pos] = num;
        if (pos == size) size++;
    }
    return size;
}
```

---

</details>
<br/>

---

## 3. Pattern 2 — 0/1 Knapsack

> 📖 **Deep dive →** [§8 0-1 Knapsack](../19_Dynamic_Programming.md#8-0-1-knapsack-problem) · [§12 Subset Sum](../19_Dynamic_Programming.md#12-subset-sum-problem--count-subsets-with-given-sum)

**Signature:** Each item can be used **at most once**. Choose items to maximize/minimize with a weight constraint.

**State:** `dp[i][w]` = best value using first `i` items with capacity `w`.

```java
// 0/1 Knapsack
int[][] dp = new int[n + 1][W + 1];
for (int i = 1; i <= n; i++) {
    for (int w = 0; w <= W; w++) {
        dp[i][w] = dp[i-1][w];                               // skip item i
        if (w >= wt[i-1])
            dp[i][w] = Math.max(dp[i][w], dp[i-1][w-wt[i-1]] + val[i-1]); // take
    }
}

// 1D space-optimized (iterate w in REVERSE to avoid reuse)
int[] dp = new int[W + 1];
for (int i = 0; i < n; i++)
    for (int w = W; w >= wt[i]; w--)    // ← reverse is critical
        dp[w] = Math.max(dp[w], dp[w - wt[i]] + val[i]);
```

**Canonical problems:**
| # | Problem | Key Twist |
|---|---------|----------|
| [LC 416](https://leetcode.com/problems/partition-equal-subset-sum/) | Partition Equal Subset Sum 🔥🔥 | Target = sum/2; boolean dp |
| [LC 494](https://leetcode.com/problems/target-sum/) | Target Sum 🔥 | Count ways; `dp[j] += dp[j-num]` |
| [LC 474](https://leetcode.com/problems/ones-and-zeroes/) | Ones and Zeroes ⚡ | 2D knapsack (m zeros, n ones) |
| [LC 1049](https://leetcode.com/problems/last-stone-weight-ii/) | Last Stone Weight II 🔥 | Minimize \|subset1 − subset2\| |

<details>
<summary><b>💡 Java Solution — Partition Equal Subset Sum</b></summary>

```java
// LC 416 — Partition Equal Subset Sum
// Reduce to: can we select a subset summing to totalSum/2?
boolean canPartition(int[] nums) {
    int total = Arrays.stream(nums).sum();
    if (total % 2 != 0) return false;
    int target = total / 2;
    boolean[] dp = new boolean[target + 1];
    dp[0] = true;
    for (int num : nums)
        for (int j = target; j >= num; j--)  // reverse to prevent reuse
            dp[j] |= dp[j - num];
    return dp[target];
}
```

---

</details>
<br/>

---

## 4. Pattern 3 — Unbounded Knapsack

> 📖 **Deep dive →** [§9 Coin Change (count)](../19_Dynamic_Programming.md#9-coin-change--count-combinations) · [§10 Min Coins](../19_Dynamic_Programming.md#10-minimum-coins-to-make-a-value) · [§11 Rod Cutting](../19_Dynamic_Programming.md#11-maximum-cuts-in-a-rod-rod-cutting-problem)

**Signature:** Each item can be used **unlimited times**.

```java
// Coin Change — minimum coins (unbounded)
int[] dp = new int[amount + 1];
Arrays.fill(dp, Integer.MAX_VALUE);
dp[0] = 0;
for (int i = 1; i <= amount; i++) {
    for (int coin : coins) {
        if (coin <= i && dp[i - coin] != Integer.MAX_VALUE)
            dp[i] = Math.min(dp[i], dp[i - coin] + 1);
    }
}

// 1D space-optimized (iterate w FORWARD — allows reuse)
int[] dp = new int[W + 1];
for (int i = 0; i < n; i++)
    for (int w = wt[i]; w <= W; w++)    // ← forward allows reuse
        dp[w] = Math.max(dp[w], dp[w - wt[i]] + val[i]);
```

**Canonical problems:**
| # | Problem | Key Twist |
|---|---------|----------|
| [LC 322](https://leetcode.com/problems/coin-change/) | Coin Change 🔥🔥 | Min coins — `dp[i] = 1 + min(dp[i-c])` |
| [LC 518](https://leetcode.com/problems/coin-change-ii/) | Coin Change II 🔥🔥 | Count ways — `dp[i] += dp[i-c]` |
| [LC 377](https://leetcode.com/problems/combination-sum-iv/) | Combination Sum IV ⚡ | Order matters — outer loop = amount |
| [LC 279](https://leetcode.com/problems/perfect-squares/) | Perfect Squares ⚡ | Coins = perfect squares |

---

## 5. Pattern 4 — Longest Common Subsequence (LCS)

> 📖 **Deep dive →** [§4 LCS + variations](../19_Dynamic_Programming.md#4-longest-common-subsequence) · [§5 Edit Distance](../19_Dynamic_Programming.md#5-edit-distance)

**Signature:** Two sequences. `dp[i][j]` compares `s1[0..i-1]` vs `s2[0..j-1]`.

```java
// LCS base template
int[][] dp = new int[m + 1][n + 1];
for (int i = 1; i <= m; i++) {
    for (int j = 1; j <= n; j++) {
        if (s1.charAt(i-1) == s2.charAt(j-1))
            dp[i][j] = 1 + dp[i-1][j-1];
        else
            dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
    }
}
return dp[m][n];
```

**LCS family — all use same skeleton:**
| # | Problem | Modification |
|---|---------|-------------|
| [LC 1143](https://leetcode.com/problems/longest-common-subsequence/) | Longest Common Subsequence 🔥🔥 | Base template |
| [LC 1035](https://leetcode.com/problems/uncrossed-lines/) | Uncrossed Lines ⚡ | Same as LCS (re-framing) |
| [LC 72](https://leetcode.com/problems/edit-distance/) | Edit Distance 🔥🔥 | 3-way: replace, insert, delete |
| [LC 115](https://leetcode.com/problems/distinct-subsequences/) | Distinct Subsequences ⚡ | Count ways s matches t |
| [LC 516](https://leetcode.com/problems/longest-palindromic-subsequence/) | Longest Palindromic Subsequence ⚡ | LCS(s, reverse(s)) |
| [LC 583](https://leetcode.com/problems/delete-operation-for-two-strings/) | Delete Operations for Two Strings ⚡ | `m + n - 2*LCS` |
| [LC 1458](https://leetcode.com/problems/max-dot-product-of-two-subsequences/) | Max Dot Product of Two Subsequences ⚡ | LCS variant |

---

## 6. Pattern 5 — Palindrome DP

> 📖 **Deep dive →** [§11 Longest Palindromic Substring](../09_String.md#11-longest-palindromic-substring) · [§23 Palindromic Substrings](../19_Dynamic_Programming.md#23-palindromic-substrings)

**Signature:** `dp[i][j]` = whether/how many palindromes in `s[i..j]`.

```java
// Longest Palindromic Substring
int[][] dp = new int[n][n];
int start = 0, maxLen = 1;
// All single chars are palindromes
for (int i = 0; i < n; i++) dp[i][i] = 1;

for (int len = 2; len <= n; len++) {
    for (int i = 0; i <= n - len; i++) {
        int j = i + len - 1;
        if (s.charAt(i) == s.charAt(j)) {
            dp[i][j] = (len == 2) ? 1 : dp[i+1][j-1];
        }
        if (dp[i][j] == 1 && len > maxLen) { start = i; maxLen = len; }
    }
}
return s.substring(start, start + maxLen);
```

**O(n) space alternative:** Expand around center — preferred in interviews for its simplicity.

<details>
<summary><b>💡 Java Solution — Longest Palindromic Substring (expand around center)</b></summary>

```java
// LC 5 — Longest Palindromic Substring (expand around center)
// O(n) space, O(n²) time — cleaner than 2D DP
String longestPalindrome(String s) {
    int start = 0, maxLen = 1;
    for (int i = 0; i < s.length(); i++) {
        // odd length
        int len1 = expand(s, i, i);
        // even length
        int len2 = expand(s, i, i + 1);
        int len = Math.max(len1, len2);
        if (len > maxLen) {
            maxLen = len;
            start = i - (len - 1) / 2;
        }
    }
    return s.substring(start, start + maxLen);
}
private int expand(String s, int l, int r) {
    while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) { l--; r++; }
    return r - l - 1;
}
```

---

</details>
<br/>

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|---------|
| [LC 5](https://leetcode.com/problems/longest-palindromic-substring/) | Longest Palindromic Substring 🔥🔥 | Expand around center OR dp[i][j] |
| [LC 647](https://leetcode.com/problems/palindromic-substrings/) | Palindromic Substrings 🔥🔥 | Count all `dp[i][j] == true` |
| [LC 516](https://leetcode.com/problems/longest-palindromic-subsequence/) | Longest Palindromic Subsequence ⚡ | LCS(s, reverse(s)) |
| [LC 132](https://leetcode.com/problems/palindrome-partitioning-ii/) | Palindrome Partitioning II ⚡ | Min cuts using palindrome precompute |

---

## 7. Pattern 6 — Matrix / Grid DP

> 📖 **Deep dive →** [§19 Unique Paths](../19_Dynamic_Programming.md#19-unique-paths) · [§26 Maximal Square](../19_Dynamic_Programming.md#26-maximal-square)

**Signature:** `dp[i][j]` = answer at cell (i, j), transitions from top/left/diagonal.

```java
// Unique Paths — LC 62
int[][] dp = new int[m][n];
for (int i = 0; i < m; i++) dp[i][0] = 1;
for (int j = 0; j < n; j++) dp[0][j] = 1;
for (int i = 1; i < m; i++)
    for (int j = 1; j < n; j++)
        dp[i][j] = dp[i-1][j] + dp[i][j-1];
return dp[m-1][n-1];
```

> **Cross-ref:** `patterns/05_Graph_Patterns.md` — LC 329 uses DFS + memo on a DAG, not standard bottom-up grid DP

**Canonical problems:**
| # | Problem | Recurrence |
|---|---------|-----------|
| [LC 62](https://leetcode.com/problems/unique-paths/) | Unique Paths 🔥🔥 | `dp[i][j] = dp[i-1][j] + dp[i][j-1]` |
| [LC 63](https://leetcode.com/problems/unique-paths-ii/) | Unique Paths II 🔥 | Same + skip obstacles |
| [LC 64](https://leetcode.com/problems/minimum-path-sum/) | Minimum Path Sum 🔥🔥 | `dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])` |
| [LC 120](https://leetcode.com/problems/triangle/) | Triangle ⚡ | Bottom-up from last row |
| [LC 221](https://leetcode.com/problems/maximal-square/) | Maximal Square ⚡ | `dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])` |

---

## 8. Pattern 7 — Interval DP

> 📖 **Deep dive →** [§30 Matrix Chain Multiplication](../19_Dynamic_Programming.md#30-matrix-chain-multiplication) · [§27 Optimal Game Strategy](../19_Dynamic_Programming.md#27-optimal-strategy-for-a-game) · [§31 Palindrome Partitioning](../19_Dynamic_Programming.md#31-palindrome-partitioning--minimum-cuts)

**Signature:** `dp[i][j]` = answer for subarray/substring `[i..j]`. Fill diagonally (by length).

```java
// Matrix Chain Multiplication skeleton
for (int len = 2; len <= n; len++) {           // length of interval
    for (int i = 0; i <= n - len; i++) {
        int j = i + len - 1;
        dp[i][j] = Integer.MAX_VALUE;
        for (int k = i; k < j; k++) {          // split point
            dp[i][j] = Math.min(dp[i][j], dp[i][k] + dp[k+1][j] + cost(i, k, j));
        }
    }
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|---------|
| [LC 312](https://leetcode.com/problems/burst-balloons/) | Burst Balloons ⚡ | `dp[i][j]` = max coins bursting all in `(i,j)` |
| [LC 516](https://leetcode.com/problems/longest-palindromic-subsequence/) | Longest Palindromic Subsequence ⚡ | Fill by length |
| [LC 1312](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome/) | Minimum Insertions to Make Palindrome ⚡ | `dp[i][j]` = min insertions |
| [LC 375](https://leetcode.com/problems/guess-number-higher-or-lower-ii/) | Guess Number Higher or Lower II ⚡ | Min cost to guarantee win |

---

## 9. Pattern 8 — State Machine DP

> 📖 **Deep dive →** [§24 Best Time to Buy/Sell with Cooldown](../19_Dynamic_Programming.md#24-best-time-cooldown)

**Signature:** Problem has distinct states (hold/sold/cooldown). Define dp for each state.

```java
// Best Time to Buy and Sell Stock with Cooldown — LC 309
// States: held (own stock), sold (just sold), rest (cooldown)
int held = Integer.MIN_VALUE, sold = 0, rest = 0;
for (int price : prices) {
    int prevHeld = held, prevSold = sold;
    held = Math.max(prevHeld, rest - price);   // buy (from rest only)
    sold = prevHeld + price;                   // sell
    rest = Math.max(rest, prevSold);           // cooldown or stay rest
}
return Math.max(sold, rest);
```

**Canonical problems:**
| # | Problem | States |
|---|---------|--------|
| [LC 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | Best Time to Buy/Sell (once) 🔥🔥 | hold / sold |
| [LC 122](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) | Best Time (unlimited) 🔥🔥 | hold / cash |
| [LC 123](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) | Best Time (at most 2) 🔥🔥 | 4 states |
| [LC 188](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/) | Best Time (at most k) 🔥🔥 | 2k states |
| [LC 309](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) | With Cooldown 🔥🔥 | held / sold / rest |
| [LC 714](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/) | With Transaction Fee 🔥🔥 | hold / cash |

---

## 10. Pattern 9 — Digit DP

**When to use:** Count numbers in `[1, N]` satisfying some digit-level constraint.

```java
// Count numbers with no consecutive 1s in binary — skeleton
// State: (position, last_digit, is_tight)
// is_tight: whether current prefix is still bounded by N
int countNumbers(int n) {
    String s = Integer.toBinaryString(n);
    Integer[][] memo = new Integer[s.length()][2];
    return dp(s, 0, false, memo);
}
int dp(String s, int pos, boolean tight, Integer[][] memo) {
    if (pos == s.length()) return 1;
    if (memo[pos][tight ? 1 : 0] != null) return memo[pos][tight ? 1 : 0];
    int limit = tight ? (s.charAt(pos) - '0') : 1;
    int res = 0;
    for (int d = 0; d <= limit; d++) {
        res += dp(s, pos + 1, tight && (d == limit), memo);
    }
    return memo[pos][tight ? 1 : 0] = res;
}
```

**Canonical problems:**
| # | Problem |
|---|---------|
| [LC 233](https://leetcode.com/problems/number-of-digit-one/) | Number of Digit One ⚡ |
| [LC 357](https://leetcode.com/problems/count-numbers-with-unique-digits/) | Count Numbers with Unique Digits ⚡ |
| [LC 600](https://leetcode.com/problems/non-negative-integers-without-consecutive-ones/) | Non-negative Integers without Consecutive Ones ⚡ |

---

## 11. Quick Identification Guide

```
"Choices at each step, maximize/minimize final value" → DP
"How many ways to reach / achieve X"                  → DP (count)
"Subsequence (non-contiguous)"                        → LCS or 1D DP
"Subarray (contiguous)"                               → Sliding window first; DP if complex
"Each item used at most once"                         → 0/1 Knapsack
"Each item used unlimited times"                      → Unbounded Knapsack
"Two strings being compared"                          → LCS family
"Grid/matrix path"                                    → Grid DP
"Stock prices with state"                             → State Machine DP
"Burst/merge intervals optimally"                     → Interval DP
"Palindrome in a string"                              → Palindrome DP
"max/min product with negatives involved"             → Dual min/max state DP (LC 152)
"regex or wildcard pattern match two strings"         → 2D DP, not LCS family (LC 10, LC 44)
"count numbers in range [1..N] with digit rule"       → Digit DP
```

---

## 12. Problem List

### LinkedIn Core 4 — Starter Checklist
| # | Problem | Difficulty | Key Idea |
|---|---------|-----------|----------|
| [LC 70](https://leetcode.com/problems/climbing-stairs/) | Climbing Stairs 🔥🔥 | Easy | Fibonacci DP — dp[i] = dp[i-1] + dp[i-2] |
| [LC 198](https://leetcode.com/problems/house-robber/) | House Robber 🔥🔥 | Medium | Fibonacci DP — rob or skip |
| [LC 322](https://leetcode.com/problems/coin-change/) | Coin Change 🔥🔥 | Medium | Unbounded knapsack — min coins |
| [LC 300](https://leetcode.com/problems/longest-increasing-subsequence/) | Longest Increasing Subsequence 🔥🔥 | Medium | 1D DP or patience sorting (O(n log n)) |

---

### NeetCode 150 — DP Set (priority order)
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 70](https://leetcode.com/problems/climbing-stairs/) | Climbing Stairs 🔥🔥 | Easy | Fibonacci |
| [LC 746](https://leetcode.com/problems/min-cost-climbing-stairs/) | Min Cost Climbing Stairs ⚡ | Easy | Fibonacci |
| [LC 198](https://leetcode.com/problems/house-robber/) | House Robber 🔥🔥 | Medium | Fibonacci |
| [LC 213](https://leetcode.com/problems/house-robber-ii/) | House Robber II 🔥🔥 | Medium | Fibonacci |
| [LC 5](https://leetcode.com/problems/longest-palindromic-substring/) | Longest Palindromic Substring 🔥🔥 | Medium | Palindrome |
| [LC 647](https://leetcode.com/problems/palindromic-substrings/) | Palindromic Substrings 🔥🔥 | Medium | Palindrome |
| [LC 91](https://leetcode.com/problems/decode-ways/) | Decode Ways 🔥🔥 | Medium | 1D DP |
| [LC 322](https://leetcode.com/problems/coin-change/) | Coin Change 🔥🔥 | Medium | Unbounded Knapsack |
| [LC 518](https://leetcode.com/problems/coin-change-ii/) | Coin Change II 🔥🔥 | Medium | Unbounded Knapsack |
| [LC 139](https://leetcode.com/problems/word-break/) | Word Break ⚡ | Medium | 1D DP |
| [LC 300](https://leetcode.com/problems/longest-increasing-subsequence/) | Longest Increasing Subsequence 🔥🔥 | Medium | 1D DP |
| [LC 1143](https://leetcode.com/problems/longest-common-subsequence/) | Longest Common Subsequence 🔥🔥 | Medium | LCS |
| [LC 416](https://leetcode.com/problems/partition-equal-subset-sum/) | Partition Equal Subset Sum 🔥🔥 | Medium | 0/1 Knapsack |
| [LC 62](https://leetcode.com/problems/unique-paths/) | Unique Paths 🔥🔥 | Medium | Grid DP |
| [LC 72](https://leetcode.com/problems/edit-distance/) | Edit Distance 🔥🔥 | Medium | LCS (Edit) |
| [LC 55](https://leetcode.com/problems/jump-game/) | Jump Game I 🔥🔥 | Medium | Greedy / 1D DP |
| [LC 45](https://leetcode.com/problems/jump-game-ii/) | Jump Game II 🔥 | Medium | Greedy — min jumps to reach end |
| [LC 152](https://leetcode.com/problems/maximum-product-subarray/) | Maximum Product Subarray 🔥🔥 | Medium | 1D DP |
| [LC 312](https://leetcode.com/problems/burst-balloons/) | Burst Balloons ⚡ | Hard | Interval DP |
| [LC 115](https://leetcode.com/problems/distinct-subsequences/) | Distinct Subsequences ⚡ | Hard | LCS variant |
| [LC 329](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) | Longest Increasing Path in a Matrix 🔥 | Hard | DFS + Memoization on grid (DAG) |
