# Backtracking Patterns 🔥

> **Source:** [LeetCode Discuss — A General Approach to Backtracking Questions in Java](https://leetcode.com/problems/permutations/solutions/18239/A-general-approach-to-backtracking-questions-in-Java-(Subsets-Permutations-Combination-Sum-Palindrome-Partioning)/)  
> **Priority:** 🔥 H — frequently asked in Tier-1 interviews (subsets, permutations, combinations)  
> **Cross-ref:** `dsa-algo/18_Backtracking.md`

---

## Table of Contents

1. [The Universal Backtracking Template](#1-the-universal-backtracking-template)
2. [Backtracking Complexity Reference](#backtracking-complexity-reference)
3. [Pattern 1 — Subsets](#3-pattern-1--subsets)
4. [Pattern 2 — Permutations](#4-pattern-2--permutations)
5. [Pattern 3 — Combinations / Combination Sum](#5-pattern-3--combinations--combination-sum)
6. [Pattern 4 — Palindrome Partitioning](#6-pattern-4--palindrome-partitioning)
7. [Pattern 5 — N-Queens / Board Problems](#7-pattern-5--n-queens--board-problems)
8. [Pattern 6 — Word Search / Grid Backtracking](#8-pattern-6--word-search--grid-backtracking)
9. [Pattern 7 — Counter-Based Backtracking](#9-pattern-7--counter-based-backtracking)
10. [Pruning Strategies](#10-pruning-strategies)
11. [Quick Identification Guide](#11-quick-identification-guide)
12. [Problem List](#12-problem-list)

---

## 1. The Universal Backtracking Template

All backtracking problems follow the same skeleton:

```java
void backtrack(/* params: current state, start index, path, result */) {
    // 1. BASE CASE — record answer
    if (/* goal reached */) {
        result.add(new ArrayList<>(path));  // always copy!
        return;
    }

    // 2. ITERATE choices
    for (int i = start; i < n; i++) {
        // 3. PRUNE — skip invalid choices early
        if (/* invalid */) continue;

        // 4. CHOOSE
        path.add(candidates[i]);

        // 5. RECURSE
        backtrack(candidates, i + 1, path, result);  // i+1 = no reuse
        // OR: backtrack(candidates, i, path, result);  // i = allow reuse

        // 6. UNDO (backtrack)
        path.remove(path.size() - 1);
    }
}
```

**The three axes of variation:**
```
Start index: i+1 → no reuse of same element (subsets, combos)
             i   → reuse allowed (combination sum with repetition)
             0   → all elements available (permutations)

Dedup: Sort + skip duplicates (nums[i] == nums[i-1]) for duplicate input
       OR use boolean[] used array

Goal: fixed size → check path.size() == k
      any size   → add at every level (subsets)
      sum target → check running sum
```

---

## Backtracking Complexity Reference

| Problem Type | Time Complexity | Space (recursion depth) |
|---|---|---|
| Subsets of n elements | O(2ⁿ · n) | O(n) |
| Permutations of n elements | O(n! · n) | O(n) |
| Combinations C(n, k) | O(C(n,k) · k) | O(k) |
| Generate Parentheses (n pairs) | O(4ⁿ / √n) — Catalan number | O(n) |
| N-Queens | O(N!) | O(N) |
| Word Search (m×n grid, word len L) | O(m · n · 4ᴸ) | O(L) |

> For interviews: state the upper bound, then note that pruning significantly reduces actual runtime.

---

## 3. Pattern 1 — Subsets

**Goal:** Generate all possible subsets. Add result at every recursive call (not just leaf).

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 78](https://leetcode.com/problems/subsets/) | Subsets 🔥🔥 | add at every level, no dedup |
| [LC 90](https://leetcode.com/problems/subsets-ii/) | Subsets II 🔥🔥 | sort + skip duplicates |

```java
// Subsets — no duplicates (LC 78)
List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(nums, 0, new ArrayList<>(), result);
    return result;
}
void backtrack(int[] nums, int start, List<Integer> path, List<List<Integer>> result) {
    result.add(new ArrayList<>(path));   // add at every level
    for (int i = start; i < nums.length; i++) {
        path.add(nums[i]);
        backtrack(nums, i + 1, path, result);
        path.remove(path.size() - 1);
    }
}

// Subsets II — with duplicates (LC 90)
// Sort first, then skip nums[i] == nums[i-1] when i > start
Arrays.sort(nums);
void backtrack(int[] nums, int start, List<Integer> path, List<List<Integer>> result) {
    result.add(new ArrayList<>(path));
    for (int i = start; i < nums.length; i++) {
        if (i > start && nums[i] == nums[i-1]) continue;  // skip duplicate
        path.add(nums[i]);
        backtrack(nums, i + 1, path, result);
        path.remove(path.size() - 1);
    }
}
```

---

## 4. Pattern 2 — Permutations

**Goal:** All orderings. Use `used[]` boolean array (no start index).

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 46](https://leetcode.com/problems/permutations/) | Permutations 🔥🔥 | used[] array, start=0 |
| [LC 47](https://leetcode.com/problems/permutations-ii/) | Permutations II 🔥🔥 | sort + !used[i-1] dedup |

```java
// Permutations — no duplicates (LC 46)
void backtrack(int[] nums, boolean[] used, List<Integer> path, List<List<Integer>> result) {
    if (path.size() == nums.length) {
        result.add(new ArrayList<>(path));
        return;
    }
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        used[i] = true;
        path.add(nums[i]);
        backtrack(nums, used, path, result);
        path.remove(path.size() - 1);
        used[i] = false;
    }
}

// Permutations II — with duplicates (LC 47)
// Sort + skip: if nums[i] == nums[i-1] && !used[i-1] → skip
Arrays.sort(nums);
for (int i = 0; i < nums.length; i++) {
    if (used[i]) continue;
    if (i > 0 && nums[i] == nums[i-1] && !used[i-1]) continue;  // key dedup
    // ... rest same
}
```

---

## 5. Pattern 3 — Combinations / Combination Sum

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 77](https://leetcode.com/problems/combinations/) | Combinations ⚡ | pick k from [1..n] |
| [LC 39](https://leetcode.com/problems/combination-sum/) | Combination Sum 🔥🔥 | reuse allowed (pass i not i+1) |
| [LC 40](https://leetcode.com/problems/combination-sum-ii/) | Combination Sum II 🔥🔥 | no reuse + dedup |
| [LC 216](https://leetcode.com/problems/combination-sum-iii/) | Combination Sum III 🔥🔥 | Pick k numbers from [1-9] summing to n |

```java
// Combinations — choose k from n (LC 77)
void backtrack(int n, int k, int start, List<Integer> path, List<List<Integer>> result) {
    if (path.size() == k) { result.add(new ArrayList<>(path)); return; }
    for (int i = start; i <= n; i++) {
        path.add(i);
        backtrack(n, k, i + 1, path, result);
        path.remove(path.size() - 1);
    }
}

// Combination Sum — reuse allowed, hit target (LC 39)
void backtrack(int[] candidates, int target, int start,
               List<Integer> path, List<List<Integer>> result) {
    if (target == 0) { result.add(new ArrayList<>(path)); return; }
    if (target < 0) return;  // prune
    for (int i = start; i < candidates.length; i++) {
        path.add(candidates[i]);
        backtrack(candidates, target - candidates[i], i, path, result);  // i not i+1
        path.remove(path.size() - 1);
    }
}

// Combination Sum II — no reuse, duplicates in input (LC 40)
Arrays.sort(candidates);
void backtrack(int[] candidates, int target, int start, ...) {
    if (target == 0) { result.add(new ArrayList<>(path)); return; }
    for (int i = start; i < candidates.length; i++) {
        if (i > start && candidates[i] == candidates[i-1]) continue;  // dedup
        if (candidates[i] > target) break;                             // prune
        path.add(candidates[i]);
        backtrack(candidates, target - candidates[i], i + 1, path, result);
        path.remove(path.size() - 1);
    }
}
```

<details>
<summary><b>💡 Java Solution — Combination Sum III (LC 216)</b></summary>

```java
// LC 216 — Combination Sum III
// Choose k numbers from [1-9], no repetition, sum = n
List<List<Integer>> combinationSum3(int k, int n) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(k, n, 1, new ArrayList<>(), result);
    return result;
}
void backtrack(int k, int remaining, int start, List<Integer> path, List<List<Integer>> result) {
    if (path.size() == k && remaining == 0) { result.add(new ArrayList<>(path)); return; }
    if (path.size() == k || remaining <= 0) return;
    for (int i = start; i <= 9; i++) {
        path.add(i);
        backtrack(k, remaining - i, i + 1, path, result);
        path.remove(path.size() - 1);
    }
}
```

---

</details>
<br/>

---

## 6. Pattern 4 — Palindrome Partitioning

**Goal:** Partition string so every part is a palindrome.

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 131](https://leetcode.com/problems/palindrome-partitioning/) | Palindrome Partitioning 🔥🔥 | check isPalin before recurse |
| [LC 132](https://leetcode.com/problems/palindrome-partitioning-ii/) | Palindrome Partitioning II 💤 | min cuts — DP |

```java
// LC 131 — Palindrome Partitioning
void backtrack(String s, int start, List<String> path, List<List<String>> result) {
    if (start == s.length()) { result.add(new ArrayList<>(path)); return; }
    for (int end = start + 1; end <= s.length(); end++) {
        String sub = s.substring(start, end);
        if (isPalindrome(sub)) {
            path.add(sub);
            backtrack(s, end, path, result);
            path.remove(path.size() - 1);
        }
    }
}
boolean isPalindrome(String s) {
    int l = 0, r = s.length() - 1;
    while (l < r) { if (s.charAt(l++) != s.charAt(r--)) return false; }
    return true;
}
```

**Optimization:** Precompute a `isPalin[i][j]` table for O(1) palindrome checks instead of O(n) per call.

<details>
<summary><b>💡 Java Solution — Palindrome Partitioning DP Precomputation</b></summary>

```java
// Precompute isPalin[i][j] in O(n²) — then check in O(1)
boolean[][] isPalin = new boolean[n][n];
for (int i = n - 1; i >= 0; i--)
    for (int j = i; j < n; j++)
        isPalin[i][j] = s.charAt(i) == s.charAt(j) && (j - i <= 2 || isPalin[i + 1][j - 1]);
// Replace isPalindrome(sub) calls with isPalin[start][end]
```

---

</details>
<br/>

---

## 7. Pattern 5 — N-Queens / Board Problems

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 51](https://leetcode.com/problems/n-queens/) | N-Queens 🔥🔥 | col/diag attack sets |
| [LC 37](https://leetcode.com/problems/sudoku-solver/) | Sudoku Solver 🔥🔥 | row/col/box validity |

```java
// N-Queens — LC 51
boolean[] col, diag1, diag2;  // col, (r-c), (r+c) attack sets
void solve(int row, char[][] board, List<List<String>> result) {
    if (row == n) { result.add(construct(board)); return; }
    for (int c = 0; c < n; c++) {
        if (col[c] || diag1[row - c + n] || diag2[row + c]) continue;
        col[c] = diag1[row - c + n] = diag2[row + c] = true;
        board[row][c] = 'Q';
        solve(row + 1, board, result);
        col[c] = diag1[row - c + n] = diag2[row + c] = false;
        board[row][c] = '.';
    }
}

// Helper: construct board snapshot as List<String>
private List<String> construct(char[][] board) {
    List<String> path = new ArrayList<>();
    for (char[] row : board) path.add(new String(row));
    return path;
}
```

<details>
<summary><b>💡 Java Solution — Sudoku Solver (LC 37)</b></summary>

```java
// LC 37 — Sudoku Solver
void solveSudoku(char[][] board) {
    solve(board);
}
boolean solve(char[][] board) {
    for (int i = 0; i < 9; i++) {
        for (int j = 0; j < 9; j++) {
            if (board[i][j] != '.') continue;
            for (char c = '1'; c <= '9'; c++) {
                if (isValid(board, i, j, c)) {
                    board[i][j] = c;
                    if (solve(board)) return true;
                    board[i][j] = '.'; // undo
                }
            }
            return false; // no valid digit — backtrack
        }
    }
    return true; // all cells filled
}
boolean isValid(char[][] board, int row, int col, char c) {
    for (int i = 0; i < 9; i++) {
        if (board[row][i] == c) return false; // row conflict
        if (board[i][col] == c) return false; // col conflict
        // box conflict — map (i) to 3x3 box cell
        int r = 3 * (row / 3) + i / 3;
        int cl = 3 * (col / 3) + i % 3;
        if (board[r][cl] == c) return false;
    }
    return true;
}
```

---

</details>
<br/>

---

## 8. Pattern 6 — Word Search / Grid Backtracking

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 79](https://leetcode.com/problems/word-search/) | Word Search 🔥🔥 | DFS with in-place '#' marking |
| [LC 212](https://leetcode.com/problems/word-search-ii/) | Word Search II 🔥🔥 | Trie + grid DFS |

```java
// Word Search — LC 79
boolean exist(char[][] board, String word) {
    for (int r = 0; r < board.length; r++)
        for (int c = 0; c < board[0].length; c++)
            if (dfs(board, word, r, c, 0)) return true;
    return false;
}
boolean dfs(char[][] board, String word, int r, int c, int idx) {
    if (idx == word.length()) return true;
    if (r < 0 || r >= board.length || c < 0 || c >= board[0].length
            || board[r][c] != word.charAt(idx)) return false;
    char temp = board[r][c];
    board[r][c] = '#';              // mark visited
    boolean found = dfs(board, word, r+1, c, idx+1) ||
                    dfs(board, word, r-1, c, idx+1) ||
                    dfs(board, word, r, c+1, idx+1) ||
                    dfs(board, word, r, c-1, idx+1);
    board[r][c] = temp;             // restore
    return found;
}
```

---

## 9. Pattern 7 — Counter-Based Backtracking

**When to use:** Generate all valid strings satisfying a balance invariant (e.g., valid parentheses, balanced brackets).

**Key insight:** Instead of iterating over an array, make binary choices at each step based on counter invariants. No `start` index needed.

```java
// Counter-based backtracking template
void backtrack(int open, int close, int n, StringBuilder sb, List<String> result) {
    if (sb.length() == 2 * n) { result.add(sb.toString()); return; }
    if (open < n) {
        sb.append('(');
        backtrack(open + 1, close, n, sb, result);
        sb.deleteCharAt(sb.length() - 1);
    }
    if (close < open) {  // can only close if there's an unmatched open
        sb.append(')');
        backtrack(open, close + 1, n, sb, result);
        sb.deleteCharAt(sb.length() - 1);
    }
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 22](https://leetcode.com/problems/generate-parentheses/) | Generate Parentheses 🔥🔥 | open/close counters with invariant |
| [LC 17](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | Letter Combinations of Phone Number 🔥🔥 | iterate over mapped chars |

<details>
<summary><b>💡 Java Solution — Generate Parentheses (LC 22)</b></summary>

```java
// LC 22 — Generate Parentheses
List<String> generateParenthesis(int n) {
    List<String> result = new ArrayList<>();
    backtrack(0, 0, n, new StringBuilder(), result);
    return result;
}
void backtrack(int open, int close, int n, StringBuilder sb, List<String> result) {
    if (sb.length() == 2 * n) { result.add(sb.toString()); return; }
    if (open < n) {
        sb.append('(');
        backtrack(open + 1, close, n, sb, result);
        sb.deleteCharAt(sb.length() - 1);
    }
    if (close < open) {
        sb.append(')');
        backtrack(open, close + 1, n, sb, result);
        sb.deleteCharAt(sb.length() - 1);
    }
}
```

---

</details>
<br/>

<details>
<summary><b>💡 Java Solution — Letter Combinations of Phone Number (LC 17)</b></summary>

```java
// LC 17 — Letter Combinations of Phone Number
private static final Map<Character, String> map = Map.of(
    '2',"abc", '3',"def", '4',"ghi", '5',"jkl",
    '6',"mno", '7',"pqrs", '8',"tuv", '9',"wxyz");

List<String> letterCombinations(String digits) {
    if (digits.isEmpty()) return new ArrayList<>();
    List<String> result = new ArrayList<>();
    backtrack(digits, 0, new StringBuilder(), result);
    return result;
}
void backtrack(String digits, int idx, StringBuilder path, List<String> result) {
    if (idx == digits.length()) { result.add(path.toString()); return; }
    for (char c : map.get(digits.charAt(idx)).toCharArray()) {
        path.append(c);
        backtrack(digits, idx + 1, path, result);
        path.deleteCharAt(path.length() - 1);
    }
}
```

---

</details>
<br/>

---

## 10. Pruning Strategies

The difference between a slow and fast backtracking solution is pruning:

| Strategy | When to apply |
|----------|--------------|
| `if (candidates[i] > target) break` | Sorted array, running sum exceeds target |
| `if (i > start && nums[i] == nums[i-1]) continue` | Dedup in sorted array |
| `if (path.size() + (n - i + 1) < k) break` | Not enough elements left (combinations) |
| `if (!used[i-1] && nums[i] == nums[i-1]) continue` | Permutation dedup |
| Early termination when answer found | `boolean` return type |

---

## 11. Quick Identification Guide

```
"all subsets / power set"                              → Pattern 1 (Subsets)
"all permutations / orderings"                         → Pattern 2 (Permutations)
"all combinations of size k"                           → Pattern 3 (Combinations)
"combinations that sum to target"                      → Combination Sum
"partition string into palindromes"                    → Pattern 4
"place N non-attacking queens"                         → Pattern 5 (N-Queens)
"solve Sudoku"                                         → Grid backtracking (Pattern 5)
"find word in grid"                                    → Pattern 6 (Word Search)
"find all words in a grid from a word list"            → Trie + Grid backtracking (LC 212)
"generate all valid parentheses"                       → Counter-based BT: open/close invariant (LC 22)
"generate all valid bracket strings"                   → Counter-based BT: open/close invariant (LC 22)
"generate strings from digit phone map"                → Counter-based BT: iterate mapped chars (LC 17)
"partition string, each segment must be palindrome"    → String backtracking with isPalin check (LC 131)
"place k numbers from [1-9] summing to n"              → Combination Sum III pattern (LC 216)
"exponential choices at each step"                     → Backtracking (not DP — no overlapping subproblems)
```

---

## 12. Problem List

### NeetCode 150 — Backtracking Set
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 78](https://leetcode.com/problems/subsets/) | Subsets 🔥🔥 | Medium | Subsets |
| [LC 90](https://leetcode.com/problems/subsets-ii/) | Subsets II 🔥🔥 | Medium | Subsets + dedup |
| [LC 46](https://leetcode.com/problems/permutations/) | Permutations 🔥🔥 | Medium | Permutations |
| [LC 47](https://leetcode.com/problems/permutations-ii/) | Permutations II 🔥🔥 | Medium | Permutations + dedup |
| [LC 39](https://leetcode.com/problems/combination-sum/) | Combination Sum 🔥🔥 | Medium | Combo sum (reuse) |
| [LC 40](https://leetcode.com/problems/combination-sum-ii/) | Combination Sum II 🔥🔥 | Medium | Combo sum (no reuse) |
| [LC 216](https://leetcode.com/problems/combination-sum-iii/) | Combination Sum III 🔥🔥 | Medium | BT with [1-9] pool |
| [LC 131](https://leetcode.com/problems/palindrome-partitioning/) | Palindrome Partitioning 🔥🔥 | Medium | Partition |
| [LC 17](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | Letter Combinations of Phone Number 🔥🔥 | Medium | Counter-based BT |
| [LC 22](https://leetcode.com/problems/generate-parentheses/) | Generate Parentheses 🔥🔥 | Medium | Counter-based BT |
| [LC 51](https://leetcode.com/problems/n-queens/) | N-Queens 🔥🔥 | Hard | Board problems |
| [LC 37](https://leetcode.com/problems/sudoku-solver/) | Sudoku Solver 🔥🔥 | Hard | Grid BT with row/col/box check |
| [LC 79](https://leetcode.com/problems/word-search/) | Word Search 🔥🔥 | Medium | Grid backtracking |
| [LC 212](https://leetcode.com/problems/word-search-ii/) | Word Search II 🔥🔥 | Hard | Trie + Grid BT |

### Additional Must-Solve
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 93](https://leetcode.com/problems/restore-ip-addresses/) | Restore IP Addresses 🔥 | Medium | BT with segment validation |
