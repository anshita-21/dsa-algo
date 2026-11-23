# Backtracking

> 🎯 **Backtracking** — A systematic algorithmic technique for solving constraint-satisfaction and optimization problems by incrementally building candidates and abandoning them as soon as they violate constraints.

> ### Interview Relevance Guide — Theory Sections
>
> #### Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**N-Queens Problem**](#n-queens-problem) | Classic FAANG interview problem; tests constraint checking, recursion, and pruning |  
> | [**Rat in a Maze**](#rat-in-a-maze) | Tests grid-based backtracking; foundation for pathfinding problems |  
> | [**Sudoku Solver**](#sudoku-solver) | Tests multi-constraint satisfaction; frequently asked in interviews |
>
> #### Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**Introduction to Backtracking**](#introduction-to-backtracking) | Provides the general pattern and helps identify when backtracking applies vs naive brute force |
>
> **~100% of the theory is interview-relevant.** All four sections cover core backtracking patterns. Focus on understanding the `isSafe()` function design for each problem — that's the key differentiator interviewers look for.

---

- [1. Introduction to Backtracking 🔥🔥](#1-introduction-to-backtracking)
  - [Motivating Example — Permutations Without "AB"](#motivating-example--permutations-without-ab)
  - [The Backtracking Pattern](#the-backtracking-pattern)
  - [Classic Backtracking Problems](#classic-backtracking-problems)
- [2. Rat in a Maze 🔥](#2-rat-in-a-maze)
  - [Java Implementation](#java-implementation)
- [3. N-Queens Problem 🔥](#3-n-queens-problem)
  - [The isSafe Function](#the-issafe-function)
  - [Java Implementation](#java-implementation-1)
- [4. Sudoku Solver 🔥](#4-sudoku-solver)
  - [The isSafe Function](#the-issafe-function-1)
  - [Java Implementation](#java-implementation-2)
- 🟢 **Permutations & Combinations**
  - [5. Permutations of a String 🔥](#5-permutations-of-a-string)
  - [6. Permutations of an Integer Array 🔥](#6-permutations-of-an-integer-array)
  - [7. Permutations II 🔥](#7-permutations-ii)
  - [8. Subsets 🔥](#8-subsets)
  - [9. Subsets II 🔥](#9-subsets-ii)
- 🔵 **Combination Sum**
  - [10. Combination Sum 🔥](#10-combination-sum)
  - [11. Combination Sum II 🔥](#11-combination-sum-ii)
  - [12. Letter Combinations of a Phone Number 🔥](#12-letter-combinations-of-a-phone-number)
- 🟡 **String & Partitioning**
  - [13. Generate Parentheses 🔥](#13-generate-parentheses)
  - [14. Palindrome Partitioning 🔥🔥](#14-palindrome-partitioning)
- 🔴 **Grid & Board**
  - [15. Word Search 🔥](#15-word-search)
  - [16. Unique Paths III 🔥🔥](#16-unique-paths-iii)
- [17. Quick Reference — All Practice Problems](#17-quick-reference--all-practice-problems)

#### 📚 Reference

---

<a id="introduction-to-backtracking"></a>
<a id="1-introduction-to-backtracking"></a>
## 1. Introduction to Backtracking 🔥🔥

Backtracking is a general algorithmic technique that **incrementally builds candidates** to a solution and **abandons ("backtracks")** a candidate as soon as it determines the candidate cannot lead to a valid solution. Instead of generating all possibilities first and filtering later, backtracking prunes the recursion tree early.

<a id="motivating-example--permutations-without-ab"></a>
### Motivating Example — Permutations Without "AB"

**Problem:** Given a string, generate all permutations that do **not** contain `"AB"` as a substring.

For the string `"ABC"`, there are 6 total permutations:

| # | Permutation | Contains "AB"? | Valid? |
|---|-------------|---------------|--------|
| 1 | A B C       | Yes           | No     |
| 2 | A C B       | No            | Yes    |
| 3 | B A C       | No            | Yes    |
| 4 | B C A       | No            | Yes    |
| 5 | C A B       | Yes           | No     |
| 6 | C B A       | No            | Yes    |

**4 valid permutations** are printed: `ACB`, `BAC`, `BCA`, `CBA`.

### Naive Approach — Generate Then Filter

The standard permutation algorithm fixes one character at each position, swaps it in, recurses on the remaining positions, and swaps back to restore the original order before trying the next character.

```java
class NaivePermutations {
    static void swap(char[] arr, int i, int j) {
        char temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }

    static void permute(String str, int l, int r) {
        if (l == r) {
            // Print only if "AB" is NOT a substring
            if (!str.contains("AB")) {
                System.out.println(str);
            }
        } else {
            char[] arr = str.toCharArray();
            for (int i = l; i <= r; i++) {
                swap(arr, l, i);
                permute(new String(arr), l + 1, r);
                swap(arr, l, i); // Swap back to restore original string
            }
        }
    }

    public static void main(String[] args) {
        String str = "ABC";
        permute(str, 0, str.length() - 1);
    }
}
```

**⚡ Time Complexity:** O(N! × N) — generates all N! permutations and checks each for the substring  
**💾 Auxiliary Space:** O(N) — recursion stack depth

> ⚠️ **Warning:** The naive approach does **all** the work upfront — every single permutation is generated regardless of whether it could ever be valid.

<details>
<summary><b>🤔 Doubt: Why is it `permute(arr, l + 1, r)` and not `permute(arr, i + 1, r)`?</b></summary>

- **`l`** = the position we're currently **fixing** (deciding which character goes here)
- **`i`** = which character (from index `l` to `r`) we're **trying** at position `l`

After swapping `arr[l]` with `arr[i]`, position `l` is fixed. The next position to fix is always `l + 1`, regardless of which `i` we picked.

```
For "ABC", l=0:
  i=0: swap(0,0) → [A,B,C] → recurse(l+1=1) → fix positions 1,2
  i=1: swap(0,1) → [B,A,C] → recurse(l+1=1) → fix positions 1,2
  i=2: swap(0,2) → [C,B,A] → recurse(l+1=1) → fix positions 1,2
```

**What goes wrong with `i + 1`?** When `i=2` and `l=0`, you'd recurse with `3` — skipping positions 1 and 2 entirely, producing incomplete 1-character "permutations" instead of full 3-character ones.

**Rule of thumb:** Recurse on the **position** counter (`l + 1`), not the **loop** counter (`i + 1`). The loop picks *which* character; `l` tracks *where* we are in building the permutation.

---

</details>
<br/>

<details>
<summary><b>🤔 Doubt: Why do we swap at all? What does `swap(arr, l, i)` achieve?</b></summary>

The swap is **how we try each character at position `l`**. At position `l`, we want to place every character from index `l` to `r` one by one. The swap brings character at index `i` to position `l`.

**Example with `"ABC"` at `l=0`:**

```
Original: [A, B, C]

i=0: swap(arr, 0, 0) → [A, B, C]  → generate all permutations starting with A
i=1: swap(arr, 0, 1) → [B, A, C]  → generate all permutations starting with B
i=2: swap(arr, 0, 2) → [C, B, A]  → generate all permutations starting with C
```

Without the swap, character at position `l` would never change — you'd only get permutations starting with `A` and miss all permutations starting with `B` or `C`.

**The two swaps serve different purposes:**

| Swap | Purpose |
|---|---|
| **First** `swap(arr, l, i)` | Place character `i` at position `l` — "make the choice" |
| **Second** `swap(arr, l, i)` | Restore original order — "undo the choice" so next iteration can try the next character |

It's the classic backtracking pattern: **choose → explore → unchoose**.

---

</details>
<br/>

### Why Swap Back?

The swap-back step after the recursive call restores the string to its original order. This is essential so that the next iteration of the loop can correctly place the next character at position `l`.

```
Original:  A B C
Swap A↔A:  A B C  → recurse(l+1) → swap back → A B C
Swap A↔B:  B A C  → recurse(l+1) → swap back → A B C
Swap A↔C:  C B A  → recurse(l+1) → swap back → A B C
```

### Backtracking Approach — Prune Early

Instead of generating all permutations and filtering, **add an `isSafe()` check before** making the recursive call. If placing a character would create `"AB"` as a substring, skip the entire subtree.

**Algorithm:**
1. For each position `l`, try swapping each character from index `l` to `r` into position `l`
2. Before swapping, call `isSafe()` to check if placing this character would form the forbidden substring "AB"
3. If safe, swap the character in, recurse on the remaining positions, then swap back (backtrack)
4. If unsafe, skip the entire subtree rooted at that choice

```java
class BacktrackingPermutations {
    static void swap(char[] arr, int i, int j) {
        char temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }

    static boolean isSafe(char[] str, int l, int i) {
        // If previous char is 'A' and current swap brings 'B' to position l
        if (l != 0 && str[l - 1] == 'A' && str[i] == 'B') {
            return false;
        }
        // At the second-last position (l+1 == r), the last char is decided too.
        // Case 1: str[l] is 'B' and we swap 'A' into l. The 'B' moves to the end -> "AB" tail.
        int r = str.length - 1;
        if (l + 1 == r && str[l] == 'B' && str[i] == 'A') {
            return false;
        }
        // Case 2: no swap (i == l), 'A' stays at l and the last char is 'B' -> "AB" tail.
        if (l + 1 == r && i == l && str[l] == 'A' && str[r] == 'B') {
            return false;
        }
        return true;
    }

    static void permute(char[] str, int l, int r) {
        if (l == r) {
            System.out.println(new String(str)); // char[] → String conversion, necessary
        } else {
            for (int i = l; i <= r; i++) {
                if (isSafe(str, l, i)) {
                    swap(str, l, i);
                    permute(str, l + 1, r);
                    swap(str, l, i); // Swap back (backtrack)
                }
            }
        }
    }

    public static void main(String[] args) {
        char[] str = "ABC".toCharArray();
        permute(str, 0, str.length - 1);
    }
}
```

**⚡ Time Complexity:** O(N!) in the worst case (no pruning possible), but **significantly better** in practice when many branches are pruned  
**💾 Auxiliary Space:** O(N) — recursion stack depth

### How `isSafe()` Prunes the Tree

The function checks two conditions:

| Condition | What it catches | Example |
|-----------|----------------|---------|
| `str[l-1] == 'A' && str[i] == 'B'` | Placing `B` immediately after `A` | String `A_` → trying to place `B` at `_` |
| End-of-string check (`l+1 == r`) | The last two chars would form `AB` — after a swap, or with no swap | String `C B A` → swapping `B` and `A` gives `C A B` |

> 🔑 **Key Insight:** The `isSafe()` check **before** the recursive call prevents generating the entire subtree of invalid permutations. For a string with hundreds of characters starting with `"AB"`, this saves an enormous number of recursive calls.

### Recursion Tree — Naive vs Backtracking

```
                        ABC (l=0)
                       / | \
                      /  |  \
                 fix A  fix B  fix C
                 /  \    / \    / \
              AB  AC  BA BC  CB CA
              |   |   |   |   |   |
             ABC ACB BAC BCA CBA CAB

Naive:        ✗   ✓   ✓   ✓   ✓   ✗    → visits ALL 6 leaves
Backtracking: ╳   ✓   ✓   ✓   ✓   ╳    → PRUNES branches leading to ABC and CAB
```

<img src="img/backtracking_recursion_tree_pruning.png" alt="Recursion Tree — Naive vs Backtracking Pruning" width="500"/>

<a id="the-backtracking-pattern"></a>
### The Backtracking Pattern

Every backtracking problem follows this template:

```
solve(parameters):
    if reached goal:
        record/print solution
        return true

    for each possible move:
        if isSafe(move):             ← PRUNE here
            make the move
            if solve(next state):     ← RECURSE
                return true
            undo the move             ← BACKTRACK

    return false
```

> 📝 **Note:** The three core steps are always: **(1)** check safety, **(2)** make the move and recurse, **(3)** undo the move (backtrack) if the path fails.

<img src="img/backtracking_template_flowchart.png" alt="Backtracking Template — General Pattern Flowchart" width="500"/>

<a id="classic-backtracking-problems"></a>
### Classic Backtracking Problems

| Problem | What you generate | What `isSafe()` checks |
|---------|------------------|----------------------|
| 🔢 Permutations without "AB" | All permutations | "AB" not formed as substring |
| 🐀 Rat in a Maze | All paths from source to destination | Cell within bounds and not blocked |
| 👑 N-Queens | All placements of N queens on N×N board | No two queens attack each other |
| 🔲 Sudoku Solver | All digit placements | No duplicate in row, column, or sub-grid |

<img src="img/backtracking_problem_taxonomy.png" alt="Classic Backtracking Problems — Visual Taxonomy" width="500"/>

> 💡 **Tip:** Whenever you have a solution that generates all permutations/combinations and then filters valid ones, you can **always** optimize it with backtracking by adding an `isSafe()` check before proceeding with recursive calls.

### When to Use `start` Index vs `used[]` Array

A common interview decision point: *"Should I pass a `start` index or a `used[]` boolean array?"*

| Criteria | `start` index | `used[]` array |
|---|---|---|
| **Goal** | Combinations / subsets — order doesn't matter | Permutations — order matters |
| **`[1,2]` == `[2,1]`?** | Yes (same combination) | No (different permutations) |
| **Recursion pattern** | `backtrack(i + 1, ...)` — only look ahead | Iterate all indices, skip `used[i]` |
| **Key examples** | LC 39 Combination Sum, LC 78 Subsets, LC 131 Palindrome Partitioning | LC 46 Permutations, LC 47 Permutations II |
| **Tree shape** | Each level picks from remaining elements only | Each level scans all elements minus used ones |

> 🔑 **Rule:** If `[1,2]` and `[2,1]` are the **same answer** → use `start`. If they are **different answers** → use `used[]`.

---

<a id="rat-in-a-maze"></a>
<a id="2-rat-in-a-maze"></a>
## 2. Rat in a Maze 🔥

### Problem Statement

Given an **N × N binary matrix** representing a maze:
- `1` = open cell (rat can pass through)
- `0` = blocked cell (rat cannot pass through)

The **rat starts** at the **top-left corner** `(0, 0)` and must reach the **cheese** at the **bottom-right corner** `(N-1, N-1)`.

**Allowed moves** from cell `(i, j)`:
- 🔽 **Down:** `(i+1, j)`
- ▶️ **Right:** `(i, j+1)`

**Output:**
- `true` if a path exists, `false` otherwise
- If a path exists, print a **solution matrix** where `1` marks the cells on the path

### Example 1 — Path Exists

```
Maze:                    Solution:
┌───┬───┬───┐            ┌───┬───┬───┐
│ 1 │ 0 │ 1 │            │ 1 │ 0 │ 0 │
├───┼───┼───┤            ├───┼───┼───┤
│ 1 │ 1 │ 1 │            │ 1 │ 1 │ 0 │
├───┼───┼───┤            ├───┼───┼───┤
│ 0 │ 1 │ 1 │            │ 0 │ 1 │ 1 │
└───┴───┴───┘            └───┴───┴───┘

Path: (0,0) → (1,0) → (1,1) → (2,1) → (2,2) ✓
```

### Example 2 — No Path

```
Maze:
┌───┬───┬───┐
│ 1 │ 0 │ 1 │
├───┼───┼───┤
│ 0 │ 1 │ 1 │
├───┼───┼───┤
│ 0 │ 1 │ 1 │
└───┴───┴───┘

Rat at (0,0):
  → Right (0,1) = 0  BLOCKED
  → Down  (1,0) = 0  BLOCKED

Output: false (no path exists)
```

> ⚠️ **Warning:** The rat can **only** move down or right — not up or left. A cell that is reachable from above or the left may still be a dead end if both its down and right neighbors are blocked.

### Naive vs Backtracking

| Approach | Strategy | Efficiency |
|----------|----------|------------|
| **Naive** | Generate ALL paths from `(0,0)` to `(N-1, N-1)`, then check each | Explores every possible path fully |
| **Backtracking** | Build path step-by-step; abandon as soon as a step hits a blocked/out-of-bounds cell | Prunes dead-end branches early |

<details>
<summary><b>🤔 Doubt: Do interviewers expect the naive (generate-all-paths) code for Rat in a Maze?</b></summary>

No. The naive approach — generate every possible path from `(0,0)` to `(N-1,N-1)` and then filter valid ones — is **purely conceptual**. No interviewer expects or wants that code. It's only mentioned to explain *why* backtracking is better.

What interviewers actually evaluate:
1. A clean `isSafe()` function (bounds + blocked cell check)
2. Recursive backtracking with **mark → recurse → unmark**
3. Correct base case handling

The comparison table above gives enough context to explain the contrast verbally if asked.

---

</details>
<br/>

### Algorithm Flowchart

**① Base case and safety check — the two exits before any recursion:**

```mermaid
flowchart TD
    A["Start at cell i,j"] --> B{"Is i,j the<br/>destination?"}
    B -->|Yes| C["Mark solution,<br/>return TRUE"]
    B -->|No| D{"Is i,j safe?"}
    D -->|No| E["Return FALSE"]
    D -->|Yes| F["Mark cell in<br/>solution matrix"]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff

    class A,F purple
    class B,D cyan
    class C green
    class E red
```

**② Explore the two moves, then undo the choice — the backtracking step itself:**

```mermaid
flowchart TD
    F["Mark cell in<br/>solution matrix"] --> G["Try DOWN:<br/>recurse i+1,j"]
    G -->|TRUE| H["Return TRUE"]
    G -->|FALSE| I["Try RIGHT:<br/>recurse i,j+1"]
    I -->|TRUE| J["Return TRUE"]
    I -->|FALSE| K["Unmark cell<br/>BACKTRACK"]
    K --> L["Return FALSE"]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff

    class F purple
    class H,J green
    class L red
    class G,I,K orange
```

> `F` (mark the cell) is the same node in both diagrams — it is the *choose* step. ① is choose-or-reject; ② is explore-then-**un**choose, which is the whole of backtracking.

<a id="java-implementation"></a>
### Java Implementation

**Algorithm:**
1. Start at cell `(0, 0)` and check if it is the destination — if so, mark it and return true
2. If the current cell is safe (within bounds and not blocked), mark it in the solution matrix
3. Recursively try moving down, then right — if either leads to a solution, return true
4. If both directions fail, unmark the cell (backtrack) and return false to try alternative paths

```java
class RatInMaze {
    static final int N = 3;

    // Check if cell (i, j) is valid and not blocked
    static boolean isSafe(int[][] maze, int i, int j) {
        return (i < N && j < N && maze[i][j] == 1);
    }

    // Recursive backtracking solver
    static boolean solveMazeRecursive(int[][] maze, int i, int j, int[][] solution) {
        // Base case: reached destination
        if (i == N - 1 && j == N - 1) {
            solution[i][j] = 1;
            return true;
        }

        // Check if current cell is safe
        if (isSafe(maze, i, j)) {
            // Mark cell as part of solution path
            solution[i][j] = 1;

            // Try moving DOWN
            if (solveMazeRecursive(maze, i + 1, j, solution)) {
                return true;
            }

            // Try moving RIGHT
            if (solveMazeRecursive(maze, i, j + 1, solution)) {
                return true;
            }

            // BACKTRACK: unmark cell
            solution[i][j] = 0;
            return false;
        }

        return false;
    }

    // Entry point
    static boolean solveMaze(int[][] maze) {
        int[][] solution = new int[N][N];

        if (!solveMazeRecursive(maze, 0, 0, solution)) {
            System.out.println("No path exists");
            return false;
        }

        // Print solution matrix
        System.out.println("Path found:");
        for (int i = 0; i < N; i++) {
            for (int j = 0; j < N; j++) {
                System.out.print(solution[i][j] + " ");
            }
            System.out.println();
        }
        return true;
    }

    public static void main(String[] args) {
        int[][] maze = {
            {1, 0, 1},
            {1, 1, 1},
            {0, 1, 1}
        };

        solveMaze(maze);
    }
}
```

**⚡ Time Complexity:** O(2^(N²)) — in the worst case, each cell has two choices (down or right), but pruning reduces this significantly in practice  
**💾 Auxiliary Space:** O(N²) — for the solution matrix, plus O(N) recursion stack depth

### Dry-Run — Example 1

**Maze:**
```
1 0 1
1 1 1
0 1 1
```

| Step | Call | Cell Value | Safe? | Action | Solution Matrix |
|------|------|-----------|-------|--------|-----------------|
| 1 | `SMR(0,0)` | 1 | Yes | Mark `sol[0][0]=1`, try DOWN | `1 0 0 / 0 0 0 / 0 0 0` |
| 2 | `SMR(1,0)` | 1 | Yes | Mark `sol[1][0]=1`, try DOWN | `1 0 0 / 1 0 0 / 0 0 0` |
| 3 | `SMR(2,0)` | 0 | No | Return `false` | — |
| 4 | Back to `SMR(1,0)` | — | — | Try RIGHT → `SMR(1,1)` | — |
| 5 | `SMR(1,1)` | 1 | Yes | Mark `sol[1][1]=1`, try DOWN | `1 0 0 / 1 1 0 / 0 0 0` |
| 6 | `SMR(2,1)` | 1 | Yes | Mark `sol[2][1]=1`, try DOWN | `1 0 0 / 1 1 0 / 0 1 0` |
| 7 | `SMR(3,1)` | — | No (i=3 ≥ N) | Return `false` | — |
| 8 | Back to `SMR(2,1)` | — | — | Try RIGHT → `SMR(2,2)` | — |
| 9 | `SMR(2,2)` | 1 | — | **Destination reached!** Mark `sol[2][2]=1`, return `true` | `1 0 0 / 1 1 0 / 0 1 1` |
| 10 | `true` propagates up | — | — | All parent calls return `true` | **Final solution** |

**Final Solution Matrix:**
```
1 0 0
1 1 0
0 1 1
```

### Recursion Tree for Example 1

```
                    SMR(0,0) ✓
                       |
                    SMR(1,0) ✓
                    /       \
              SMR(2,0)     SMR(1,1) ✓
              [blocked]     /       \
              return F   SMR(2,1) ✓  (not reached)
                         /       \
                    SMR(3,1)   SMR(2,2) ✓
                  [out of bounds]  DESTINATION!
                    return F     return T
```

<img src="img/backtracking_rat_in_maze.png" alt="Rat in a Maze — call order, walls, and the out-of-bounds call" width="500"/>

> 🔑 **Key Insight:** As soon as `SMR(2,2)` finds the destination, `true` propagates all the way up the call stack. The parent calls **never** try their RIGHT alternative because the DOWN call already succeeded. This is the power of early termination in backtracking.

### The Backtrack Step

The critical line `solution[i][j] = 0` (the backtrack) executes only when **both** the down move and right move fail. This "unmarks" the cell, indicating it is **not** part of any valid path. Without this step, dead-end cells would incorrectly remain marked in the solution matrix.

```
Mark cell → Try Down → Try Right → Both failed? → UNMARK cell (backtrack)
```

> 🔑 **Key Point:** The `isSafe()` function handles **two** responsibilities: checking that the cell is within the matrix bounds (`i < N`, `j < N`) **and** checking that the cell is not blocked (`maze[i][j] == 1`). This avoids needing boundary checks before every recursive call.

### How Return Values Propagate

```
solveMaze()
  └── SMR(0,0) → marks (0,0), calls ↓
        └── SMR(1,0) → marks (1,0), DOWN fails, calls →
              └── SMR(1,1) → marks (1,1), calls ↓
                    └── SMR(2,1) → marks (2,1), DOWN fails, calls →
                          └── SMR(2,2) → DESTINATION! returns TRUE
                        ← TRUE
                  ← TRUE
            ← TRUE
      ← TRUE
  ← TRUE → prints solution matrix
```

> 💡 **Tip:** This same pattern extends to harder variants — allowing 4 directions (up, down, left, right), finding all paths instead of just one, or counting the number of valid paths. The backtracking skeleton remains identical; only the move set and `isSafe()` logic change.

> 🎯 **Practice:** [GFG — Rat in a Maze Problem](https://www.geeksforgeeks.org/problems/rat-in-a-maze-problem/1) — 4-direction variant; find all paths and return in lexicographic order.

---

<a id="n-queens-problem"></a>
<a id="3-n-queens-problem"></a>
## 3. N-Queens Problem 🔥

The **N-Queens Problem** asks: given a number `n`, place `n` queens on an `n x n` chessboard such that **no two queens attack each other**.

### Queen's Attack Range

A queen can move **horizontally**, **vertically**, and **diagonally** — any number of squares in each direction. If a queen is placed at a position, every cell in its row, column, and both diagonals is blocked.

```
  Blocked cells for a queen at (2,2) on a 5x5 board:

    0   1   2   3   4
  +---+---+---+---+---+
0 | \ |   | | |   | / |
  +---+---+---+---+---+
1 |   | \ | | | / |   |
  +---+---+---+---+---+
2 | - | - | Q | - | - |
  +---+---+---+---+---+
3 |   | / | | | \ |   |
  +---+---+---+---+---+
4 | / |   | | |   | \ |
  +---+---+---+---+---+
```

### Problem Examples

| n | Solvable? | One Valid Arrangement |
|---|-----------|---------------------|
| 2 | No | No valid placement exists |
| 3 | No | No valid placement exists |
| 4 | Yes | Queens at (0,1), (1,3), (2,0), (3,2) |
| 5 | Yes | Queens at (0,0), (1,2), (2,4), (3,1), (4,3) |

**N = 4 — Valid Placement:**

There are many solution, one of them is:-

```
    0   1   2   3
  +---+---+---+---+
0 |   | Q |   |   |
  +---+---+---+---+
1 |   |   |   | Q |
  +---+---+---+---+
2 | Q |   |   |   |
  +---+---+---+---+
3 |   |   | Q |   |
  +---+---+---+---+
```

### Three Approaches Compared

| Approach | Strategy | Configurations for N=4 |
|----------|----------|----------------------|
| Super Naive | All ways to place n queens on n² cells | C(16, 4) = **1820** |
| Permutation-Based | All permutations of row indices | 4! = **24** |
| **Backtracking** | Build column-by-column, prune on conflict | **Far fewer** than 24 |

<img src="img/backtracking_config_comparison.png" alt="4-Queens work: 1820 naive vs 24 permutations vs 8 backtracking placements" width="500"/>

> 🔑 **Key Insight:** Each permutation represents a unique row assignment for columns 0 through n-1. For example, permutation `[1, 3, 0, 2]` means: column 0 → row 1, column 1 → row 3, column 2 → row 0, column 3 → row 2.

### Algorithm Steps

1. Start with `column = 0`
2. If `column == n`, all queens are placed — return `true`
3. Try placing the queen at each row (0 to n-1) in the current column
4. For each row, call `isSafe()` to check if placement is valid
5. If safe, place the queen and **recurse** for `column + 1`
6. If the recursive call returns `true`, propagate `true` upward
7. If it returns `false`, **remove the queen** (backtrack) and try the next row
8. If no row works, return `false`

**① The root — four candidate rows for the queen in column 0:**

```mermaid
graph TD
    A["Start: Column 0"] --> B["Row 0"]
    A --> C["Row 1 ✅"]
    A --> D["Row 2"]
    A --> E["Row 3"]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A purple
    class C cyan
    class B,D,E neutral
```

**② The branch that wins — `Row 1` in column 0 leads all the way to a solution:**

```mermaid
graph TD
    C["Row 1 ✅"] --> F["Col 1, Row 3 ✅"]
    F --> G["Col 2, Row 0 ✅"]
    G --> H["Col 3, Row 2 ✅"]
    H --> I["✅ Solution Found!<br/>1, 3, 0, 2"]

    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff

    class I green
    class C,F,G,H cyan
```

**③ The branch that dies — `Row 0` in column 0 exhausts both sub-branches and backtracks:**

```mermaid
graph TD
    B["Row 0"] --> B1["Col 1, Row 2 ✅"]
    B1 --> B2["Col 2: All rows fail ✗"]
    B --> B3["Col 1, Row 3 ✅"]
    B3 --> B4["Col 2, Row 1 ✅"]
    B4 --> B5["Col 3: All rows fail ✗"]

    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class B2,B5 red
    class B1,B3,B4 cyan
    class B neutral
```

> Diagrams ② and ③ are the two children of `A` in ① expanded. The search tries `Row 0` first (③), burns through both of its sub-branches, backtracks all the way to column 0, and only then tries `Row 1` (②) — which succeeds.

<a id="the-issafe-function"></a>
### The isSafe Function

The safety check examines **three directions** (only looking at previously placed queens in columns 0 to `col-1`):

| Check | Direction | Loop Logic |
|-------|-----------|------------|
| Same Row | Left horizontal | Iterate `j` from `col-1` to `0`, same `row` |
| Upper Diagonal | Upper-left | `i--`, `j--` simultaneously |
| Lower Diagonal | Lower-left | `i++`, `j--` simultaneously |

> 📝 **Note:** No need to check the same column — queens are always placed in distinct columns by design. No need to check right side — no queens have been placed there yet.

<img src="img/backtracking_nqueens_isafe_directions.png" alt="N-Queens isSafe(1,2) example — row and upper-left clear, lower-left finds a queen" width="500"/>

### Dry Run: N = 4

| Step | Action | Column | Row | Safe? | Board State | Result |
|------|--------|--------|-----|-------|-------------|--------|
| 1 | Place Q1 | 0 | 0 | Yes | Q at (0,0) | Recurse |
| 2 | Try Q2 | 1 | 0 | No (same row) | — | Skip |
| 3 | Try Q2 | 1 | 1 | No (diagonal) | — | Skip |
| 4 | Place Q2 | 1 | 2 | Yes | Q at (0,0), (1,2) | Recurse |
| 5 | Try Q3 | 2 | all | All fail | — | Backtrack |
| 6 | Place Q2 | 1 | 3 | Yes | Q at (0,0), (1,3) | Recurse |
| 7 | Place Q3 | 2 | 1 | Yes | Q at (0,0), (1,3), (2,1) | Recurse |
| 8 | Try Q4 | 3 | all | All fail | — | Backtrack |
| 9 | Backtrack to Q1 | 0 | — | — | Clear board | Try row 1 |
| 10 | Place Q1 | 0 | 1 | Yes | Q at (0,1) | Recurse |
| 11 | Try Q2 | 1 | 0 | No (diagonal) | — | Skip |
| 12 | Try Q2 | 1 | 1 | No (same row) | — | Skip |
| 13 | Try Q2 | 1 | 2 | No (diagonal) | — | Skip |
| 14 | Place Q2 | 1 | 3 | Yes | Q at (0,1), (1,3) | Recurse |
| 15 | Place Q3 | 2 | 0 | Yes | Q at (0,1), (1,3), (2,0) | Recurse |
| 16 | Place Q4 | 3 | 2 | Yes | Q at (0,1), (1,3), (2,0), (3,2) | **Solution!** |

**Final Board:**

```
    0   1   2   3
  +---+---+---+---+
0 |   |   | Q |   |
  +---+---+---+---+
1 | Q |   |   |   |
  +---+---+---+---+
2 |   |   |   | Q |
  +---+---+---+---+
3 |   | Q |   |   |
  +---+---+---+---+

  Solution permutation: [1, 3, 0, 2]
```

<img src="img/backtracking_nqueens_4x4_board.png" alt="N-Queens — 4×4 Board Solution" width="500"/>

<a id="java-implementation-1"></a>
### Java Implementation

```java
public class NQueens {

    static int[][] board;
    static int n;

    public static boolean solveNQueens(int size) {
        n = size;
        board = new int[n][n]; // Java initializes int arrays to 0 by default

        if (!solve(0)) {
            return false;
        }

        printBoard();
        return true;
    }

    static boolean solve(int col) {
        // Base case: all queens placed
        if (col == n) {
            return true;
        }

        // Try placing queen in each row of current column
        for (int row = 0; row < n; row++) {
            if (isSafe(row, col)) {
                board[row][col] = 1; // Place queen

                if (solve(col + 1)) {
                    return true; // Solution found
                }

                board[row][col] = 0; // Backtrack: remove queen
            }
        }

        return false; // No valid row found in this column
    }

    static boolean isSafe(int row, int col) {
        // Check row on left side
        for (int j = 0; j < col; j++) {
            if (board[row][j] == 1) {
                return false;
            }
        }

        // Check upper diagonal on left side
        for (int i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--) {
            if (board[i][j] == 1) {
                return false;
            }
        }

        // Check lower diagonal on left side
        for (int i = row + 1, j = col - 1; i < n && j >= 0; i++, j--) {
            if (board[i][j] == 1) {
                return false;
            }
        }

        return true;
    }

    static void printBoard() {
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                System.out.print(board[i][j] + " ");
            }
            System.out.println();
        }
    }

    public static void main(String[] args) {
        int size = 4;
        if (!solveNQueens(size)) {
            System.out.println("No solution exists for n = " + size);
        }
    }
}
```

**⚡ Time Complexity:** O(N!) — in the worst case, the first column has N choices, the second has at most N-1, and so on. Backtracking prunes many branches, making it much faster in practice.  
**💾 Auxiliary Space:** O(N²) — for the board matrix, plus O(N) recursion stack depth

### Backtracking vs Naive: Comparison

| Aspect | Naive (All Permutations) | Backtracking |
|--------|--------------------------|--------------|
| Approach | Generate all N! permutations, validate each | Build solution incrementally, prune early |
| When conflict detected | After full permutation is generated | Immediately — subtree is cut |
| Work for N=4 | Explores all 24 permutations | Explores far fewer partial placements |
| Scalability | Impractical for large N | Handles N=8, N=12+ efficiently |

> ⚠️ **Warning:** For `n = 2` and `n = 3`, no valid solution exists. The smallest board with a solution is `n = 4`.

> 💡 **Tip:** To print **all** valid configurations instead of just one, do not return `true` immediately upon finding a solution. Instead, print the board and continue the loop to explore remaining placements.

> 🎯 **Practice:** [LeetCode 51 — N-Queens](https://leetcode.com/problems/n-queens/) — return all distinct board configurations.  
> 🎯 **Practice:** [LeetCode 52 — N-Queens II](https://leetcode.com/problems/n-queens-ii/) — return only the count of distinct solutions (increment counter instead of storing boards).

---

<a id="sudoku-solver"></a>
<a id="4-sudoku-solver"></a>
## 4. Sudoku Solver 🔥

The **Sudoku problem** is a constraint-satisfaction puzzle where a partially filled grid must be completed following specific placement rules.

### Problem Description

Given a partially filled `n x n` grid (where empty cells are represented as `0`), fill in the empty cells such that:

| Rule | Description |
|------|-------------|
| 🔢 Row constraint | Every number in each row must be unique |
| 📊 Column constraint | Every number in each column must be unique |
| 🔲 Sub-grid constraint | Every number in each sub-grid of size `√n x √n` must be unique |

### Grid Properties

| Grid Size | Sub-grid Size | Number Range | Sub-grid Count |
|-----------|---------------|--------------|----------------|
| 4 x 4 | 2 x 2 | 1 to 4 | 4 |
| 9 x 9 | 3 x 3 | 1 to 9 | 9 |
| 25 x 25 | 5 x 5 | 1 to 25 | 25 |

> 🔑 **Key Insight:** The grid size is always a **perfect square** (4, 9, 25, ...). The sub-grid dimension is always `√n`.

### Example: 4x4 Sudoku

```
  Input:                  Output:
  +---+---+---+---+       +---+---+---+---+
  | 1 | 0 | 3 | 0 |       | 1 | 2 | 3 | 4 |
  +---+---+---+---+       +---+---+---+---+
  | 0 | 0 | 2 | 1 |       | 3 | 4 | 2 | 1 |
  +---+---+---+---+       +---+---+---+---+
  | 0 | 1 | 0 | 0 |       | 2 | 1 | 4 | 3 |
  +---+---+---+---+       +---+---+---+---+
  | 0 | 0 | 0 | 0 |       | 4 | 3 | 1 | 2 |
  +---+---+---+---+       +---+---+---+---+
```

### Naive vs Backtracking Approach

| Aspect | Naive | Backtracking |
|--------|-------|--------------|
| Strategy | Generate all n^X configurations, validate each | Place numbers one by one, prune on conflict |
| Configurations | n^X (X = empty cells) | Dramatically fewer due to early pruning |
| Efficiency | Extremely slow | Practical for real puzzles |

> 📝 **Note:** If there are X empty cells and the grid is `n x n`, the naive approach generates `n^X` configurations — completely impractical for a 9x9 grid with 40+ empty cells.

### Backtracking Algorithm Steps

1. **Find an empty cell** — traverse the grid row by row to locate the first cell containing `0`
2. If **no empty cell** exists, the puzzle is solved — return `true`
3. Try placing numbers **1 to n** in the empty cell
4. For each number, call `isSafe()` to verify all three constraints
5. If safe, **place the number** and **recurse** for remaining empty cells
6. If recursion returns `true`, propagate `true` (solution found)
7. If recursion returns `false`, **remove the number** (set cell back to `0`) and try the next number
8. If no number from 1 to n works, return `false` (triggers backtracking in parent)

**① Base case — no empty cell left means the grid is complete:**

```mermaid
graph TD
    A["Find Empty Cell"] --> B{"Found?"}
    B -->|No| C["Return TRUE<br/>Puzzle Solved!"]
    B -->|Yes| D["Try num = 1 to N"]

    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class C green
    class A purple
    class B,D neutral
```

**② Choose → explore → un-choose for one candidate number:**

```mermaid
graph TD
    D["Try num = 1 to N"] --> E{"isSafe?"}
    E -->|No| F["Try next num"]
    E -->|Yes| G["Place num"]
    G --> H["Recurse for<br/>remaining cells"]
    H --> I{"Solved?"}
    I -->|Yes| J["Return TRUE"]
    I -->|No| K["Remove num<br/>(Backtrack)"]
    K --> F

    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class J green
    class G,H cyan
    class K orange
    class D,E,F,I neutral
```

**③ Exhaustion — all N candidates failed for this cell, so fail upward:**

```mermaid
graph TD
    F["Try next num"] --> L{"All nums<br/>tried?"}
    L -->|Yes| M["Return FALSE"]
    L -->|No| D["Try num = 1 to N"]

    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class M red
    class F,L,D neutral
```

> `D` (try the next number) and `F` (advance the candidate) are the shared nodes that stitch the three diagrams into one loop: ① enters the cell, ② tries one number, ③ decides whether to loop back to ② or fail the cell and let the caller backtrack.

<a id="the-issafe-function-1"></a>
### The isSafe Function

The function checks three constraints before placing number `num` at position `(row, col)`:

**1. Row Check** — scan the entire row for duplicates:
```
for (int j = 0; j < n; j++)
    if (grid[row][j] == num) return false;
```

**2. Column Check** — scan the entire column for duplicates:
```
for (int i = 0; i < n; i++)
    if (grid[i][col] == num) return false;
```

**3. Sub-grid Check** — find the sub-grid's top-left corner and scan it:

> 🔑 **Key Insight:** Sub-grid starting coordinates are always multiples of `√n`. To find the starting corner for cell `(i, j)`: compute `startRow = i - (i % √n)` and `startCol = j - (j % √n)`.

```
  For a 9x9 grid, sub-grid starts:
  (0,0)  (0,3)  (0,6)
  (3,0)  (3,3)  (3,6)
  (6,0)  (6,3)  (6,6)

  All starting coordinates are multiples of 3 (= √9)
```

<img src="img/backtracking_sudoku_constraints.png" alt="Sudoku — 3-Constraint Check Visualization" width="500"/>

### Dry Run: 4x4 Sudoku

Starting grid:

```
  1  0  3  0
  0  0  2  1
  0  1  0  0
  0  0  0  0
```

| Step | Empty Cell | Try | Row Safe? | Col Safe? | Grid Safe? | Action |
|------|-----------|-----|-----------|-----------|------------|--------|
| 1 | (0,1) | 1 | No (row has 1) | — | — | Skip |
| 2 | (0,1) | 2 | Yes | Yes | Yes | Place 2, recurse |
| 3 | (0,3) | 1 | No (row has 1) | — | — | Skip |
| 4 | (0,3) | 4 | Yes | Yes | Yes | Place 4, recurse |
| 5 | (1,0) | 1 | No (row has 1) | — | — | Skip |
| 6 | (1,0) | 2 | No (col has 2) | — | — | Skip |
| 7 | (1,0) | 3 | Yes | Yes | Yes | Place 3, recurse |
| 8 | (1,1) | 4 | Yes | Yes | Yes | Place 4, recurse |
| 9 | (2,0) | 2 | Yes | Yes | Yes | Place 2, recurse |
| 10 | (2,2) | 4 | Yes | Yes | Yes | Place 4, recurse |
| 11 | (2,3) | 3 | Yes | Yes | Yes | Place 3, recurse |
| 12 | (3,0) | 4 | Yes | Yes | Yes | Place 4, recurse |
| 13 | (3,1) | 3 | Yes | Yes | Yes | Place 3, recurse |
| 14 | (3,2) | 1 | Yes | Yes | Yes | Place 1, recurse |
| 15 | (3,3) | 2 | Yes | Yes | Yes | Place 2, recurse |
| 16 | No empty | — | — | — | — | Return TRUE |

**Final solved grid:**

```
  1  2  3  4
  3  4  2  1
  2  1  4  3
  4  3  1  2
```

<a id="java-implementation-2"></a>
### Java Implementation

```java
public class SudokuSolver {

    static int n;

    public static boolean solveSudoku(int[][] grid, int size) {
        n = size;
        return solve(grid);
    }

    static boolean solve(int[][] grid) {
        int row = -1, col = -1;
        boolean isEmpty = false;

        // Find the next empty cell
        for (int i = 0; i < n && !isEmpty; i++) {
            for (int j = 0; j < n && !isEmpty; j++) {
                if (grid[i][j] == 0) {
                    row = i;
                    col = j;
                    isEmpty = true;
                }
            }
        }

        // No empty cell found — puzzle is solved
        if (!isEmpty) {
            return true;
        }

        // Try placing numbers 1 to n
        for (int num = 1; num <= n; num++) {
            if (isSafe(grid, row, col, num)) {
                grid[row][col] = num; // Place number

                if (solve(grid)) {
                    return true; // Solution found
                }

                grid[row][col] = 0; // Backtrack: remove number
            }
        }

        return false; // No valid number found — trigger backtracking
    }

    static boolean isSafe(int[][] grid, int row, int col, int num) {
        // Check row and column
        for (int k = 0; k < n; k++) {
            if (grid[row][k] == num) return false; // Row check
            if (grid[k][col] == num) return false; // Column check
        }

        // Check sub-grid
        int s = (int) Math.sqrt(n);
        int startRow = row - (row % s);
        int startCol = col - (col % s);

        for (int i = startRow; i < startRow + s; i++) {
            for (int j = startCol; j < startCol + s; j++) {
                if (grid[i][j] == num) {
                    return false;
                }
            }
        }

        return true;
    }

    static void printGrid(int[][] grid) {
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                System.out.print(grid[i][j] + " ");
            }
            System.out.println();
        }
    }

    public static void main(String[] args) {
        int[][] grid = {
            {1, 0, 3, 0},
            {0, 0, 2, 1},
            {0, 1, 0, 0},
            {0, 0, 0, 0}
        };

        if (solveSudoku(grid, 4)) {
            System.out.println("Solution found:");
            printGrid(grid);
        } else {
            System.out.println("No solution exists.");
        }
    }
}
```

**⚡ Time Complexity:** O(n^X) where X is the number of empty cells — in the worst case, each empty cell tries all n values. Backtracking prunes heavily, making it feasible for standard 9x9 puzzles.  
**💾 Auxiliary Space:** O(X) — recursion stack depth equals the number of empty cells. The grid is modified in-place.

### How Backtracking Saves Work

```mermaid
graph LR
    A["Empty Cell<br/>(2,2)"] --> B["Try 1: ✗ unsafe"]
    A --> C["Try 2: ✗ unsafe"]
    A --> D["Try 3: ✗ unsafe"]
    A --> E["Try 4: ✗ unsafe"]
    E --> F["Backtrack to<br/>parent cell"]
    F --> G["Parent tries<br/>next number"]
    G --> H["New path<br/>explored"]

    classDef red fill:#DC2626,color:#fff
    classDef orange fill:#D97706,color:#fff
    classDef green fill:#059669,color:#fff

    class B,C,D,E red
    class F,G orange
    class H green
```

> 💡 **Tip:** When no number from 1 to n can be placed in a cell, the algorithm backtracks to the **previous** cell and tries its next candidate. This cascading backtrack can ripple back several levels before finding a new viable path.

> ⚠️ **Warning:** The input puzzle must have a valid solution. If the initial filled values violate Sudoku constraints, the solver will return `false` after exhausting all possibilities.

> 🎯 **Practice:** [LeetCode 37 — Sudoku Solver](https://leetcode.com/problems/sudoku-solver/) — fill empty cells (represented as `.`) in a 9×9 grid.

---

<a id="5-permutations-of-a-string"></a>
## 5. Permutations of a String 🔥

**🎯 Problem:** [LeetCode 46 — Permutations](https://leetcode.com/problems/permutations/) · **Related:** [GFG — Permutations of a String](https://www.geeksforgeeks.org/problems/permutations-of-a-given-string2041/1)

**📖 Problem:** Given a string, print all its permutations. For a string of length N there are N! permutations.

**📊 Examples:**
- **Input:** `"ABCD"` → 4! = 24 permutations
- **Input:** `"AB"` → `AB BA`

**🔄 Permutation Tree for "ABCD":**

```
                              ABC --- ABCD
                    AB ---<
                              ABD --- ABDC

                              ACB --- ACBD
A ---<              AC ---<
                              ACD --- ACDB

                              ADB --- ADBC
                    AD ---<
                              ADC --- ADCB

                    BA ---<  ...
B ---<              BC ---<  ...       (6 permutations)
                    BD ---<  ...

                    CA ---<  ...
C ---<              CB ---<  ...       (6 permutations)
                    CD ---<  ...

                    DA ---<  ...
D ---<              DB ---<  ...       (6 permutations)
                    DC ---<  ...

                                       Total = 4! = 24
```

**✅ Naive — Pure Recursion (prefix + substring):**

At each step, pick one character, build a new `remaining` string, and recurse. No undo needed — each call gets brand new strings. This is **pure recursion, not backtracking**.

```java
import java.util.ArrayList;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        String str = "ABCD";
        List<String> result = new ArrayList<>();
        permute(str, "", result);
        System.out.println(result);
    }

    private static void permute(String str, String prefix, List<String> result) {
        if (str.length() == 0) {
            result.add(prefix);
        } else {
            for (int i = 0; i < str.length(); i++) {
                char ch = str.charAt(i);
                String remaining = str.substring(0, i) + str.substring(i + 1);
                permute(remaining, prefix + ch, result);
            }
        }
    }
}
```

**⚡ Time Complexity:** O(N × N!) &nbsp; **💾 Auxiliary Space:** O(N²) — new String objects created at every node

---

**🚀 Optimal — Backtracking (in-place swap):**

Swap the current character with each character ahead, recurse on the suffix, then swap back. Single `char[]` is reused throughout — no new String allocations per node.

```java
import java.util.ArrayList;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        char[] arr = "ABCD".toCharArray();
        List<String> result = new ArrayList<>();
        permute(arr, 0, result);
        System.out.println(result);
    }

    private static void permute(char[] arr, int start, List<String> result) {
        if (start == arr.length) {
            result.add(new String(arr));
            return;
        }
        for (int i = start; i < arr.length; i++) {
            swap(arr, start, i);              // choose
            permute(arr, start + 1, result);  // explore
            swap(arr, start, i);              // unchoose (restore)
        }
    }

    private static void swap(char[] arr, int i, int j) {
        char tmp = arr[i]; arr[i] = arr[j]; arr[j] = tmp;
    }
}
```

**⚡ Time Complexity:** O(N × N!) &nbsp; **💾 Auxiliary Space:** O(N) — single `char[]` reused, O(N) recursion depth

**📊 Complexity Comparison:**

| | Substring (Naive) | Swap (Optimal) |
|---|---|---|
| Time | O(N × N!) | O(N × N!) |
| Aux Space | **O(N²)** | **O(N)** |
| Technique | Pure recursion | Backtracking |
| Output order | Lexicographic | Not sorted |

> 💡 **Interview Progression:**  
> *"I'll start with the prefix+substring approach — each call gets brand-new strings, so no undo logic needed. It's pure recursion, easy to reason about. The downside is O(N²) auxiliary space due to new String allocations at every node. We can bring that down to O(N) by swapping characters in-place and restoring after recursion — same O(N × N!) time, but we reuse a single `char[]` throughout."*

> ⚠️ **Caveat — Output order:** The swap approach does **not** generate permutations in sorted (lexicographic) order. For `"ABC"`, swap gives: `ABC, ACB, BAC, BCA, CBA, CAB`. The substring approach gives them in natural order. If the interviewer asks for **sorted output**, either sort the result at the end, or stick with the substring approach.

---

<a id="6-permutations-of-an-integer-array"></a>
## 6. Permutations of an Integer Array 🔥

**🎯 Problem:** [LeetCode 46 — Permutations](https://leetcode.com/problems/permutations/) · **Extended:** [LeetCode 47 — Permutations II](https://leetcode.com/problems/permutations-ii/)

**📖 Problem:** Given an array of distinct integers, return all possible permutations.

**📊 Examples:**
- **Input:** `nums = [1, 2, 3]`
  **Output:** `[[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]`

**✅ Backtracking with `used[]`:**

Use a `boolean[] used` to mark which elements are already in the current path. At each step, iterate all indices, skip used ones, mark/add, recurse, then unmark/remove. No array-to-list conversion needed — works directly on `int[]`.

```java
import java.util.*;

public class Solution {
    public static void main(String[] args) {
        Solution sol = new Solution();
        System.out.println(sol.permute(new int[]{1, 2, 3}));
    }

    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, new ArrayList<>(), new boolean[nums.length], result);
        return result;
    }

    private void backtrack(int[] nums, List<Integer> path, boolean[] used, List<List<Integer>> result) {
        if (path.size() == nums.length) {
            result.add(new ArrayList<>(path));
            return;
        }
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            used[i] = true;                             // choose
            path.add(nums[i]);
            backtrack(nums, path, used, result);        // explore
            path.remove(path.size() - 1);              // unchoose
            used[i] = false;
        }
    }
}
```

**⚡ Time Complexity:** O(N × N!) &nbsp; **💾 Auxiliary Space:** O(N) — O(1) mark/unmark, O(N) recursion depth

---

<a id="7-permutations-ii"></a>
## 7. Permutations II 🔥

**🎯 Problem:** [LeetCode 47 — Permutations II](https://leetcode.com/problems/permutations-ii/) · **Related:** [LeetCode 46 — Permutations](https://leetcode.com/problems/permutations/)

📖 **Problem Statement:** Given an array that **may contain duplicates**, return all unique permutations.

**Examples:**
- **Input:** `nums = [1,1,2]`
  **Output:** `[[1,1,2],[1,2,1],[2,1,1]]`

> 🔑 **Key Insight:** Sort the array first. Skip duplicates at the same recursion level: if `nums[i] == nums[i-1]` and `used[i-1] == false`, skip `i`.

**Algorithm:**
1. Sort the array to group duplicates together
2. Build permutations using a `used[]` array, same as standard permutations
3. At each level, skip an element if it equals the previous element and the previous was not used (avoids generating duplicate permutations)
4. Backtrack by removing the last element and unmarking it

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        int[] nums = {1, 1, 2};
        Arrays.sort(nums);
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, new ArrayList<>(), new boolean[nums.length], result);
        System.out.println(result);
    }

    static void backtrack(int[] nums, List<Integer> path, boolean[] used, List<List<Integer>> result) {
        if (path.size() == nums.length) {
            result.add(new ArrayList<>(path));
            return;
        }
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            // Skip duplicates at the same level
            if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;
            used[i] = true;
            path.add(nums[i]);
            backtrack(nums, path, used, result);
            path.remove(path.size() - 1);
            used[i] = false;
        }
    }
}
```

**⚡ Time Complexity:** O(N × N!)  
**💾 Auxiliary Space:** O(N)

---

<a id="8-subsets"></a>
## 8. Subsets 🔥

**🎯 Problem:** [LeetCode 78 — Subsets](https://leetcode.com/problems/subsets/)

📖 **Problem Statement:** Given an array of distinct integers, return all possible subsets (the power set).

**Examples:**
- **Input:** `nums = [1,2,3]`
  **Output:** `[[],[1],[1,2],[1,2,3],[1,3],[2],[2,3],[3]]`

**Algorithm:**
1. At each recursion call, add the current path as a valid subset (every partial path is a subset)
2. Iterate from a `start` index to avoid revisiting earlier elements and generating duplicate subsets
3. Add the current element, recurse with `start = i + 1`, then remove it (backtrack)

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        int[] nums = {1, 2, 3};
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, 0, new ArrayList<>(), result);
        System.out.println(result);
    }

    static void backtrack(int[] nums, int start, List<Integer> path, List<List<Integer>> result) {
        result.add(new ArrayList<>(path)); // every path is a valid subset
        for (int i = start; i < nums.length; i++) {
            path.add(nums[i]);
            backtrack(nums, i + 1, path, result);
            path.remove(path.size() - 1);
        }
    }
}
```

**⚡ Time Complexity:** O(N × 2^N)  
**💾 Auxiliary Space:** O(N) — recursion depth

<img src="img/backtracking_subsets_decision_tree.png" alt="Subsets — Include/Exclude Decision Tree" width="500"/>

---

<a id="9-subsets-ii"></a>
## 9. Subsets II 🔥

**🎯 Problem:** [LeetCode 90 — Subsets II](https://leetcode.com/problems/subsets-ii/) · **Related:** [LeetCode 78 — Subsets](https://leetcode.com/problems/subsets/)

📖 **Problem Statement:** Given an array that **may contain duplicates**, return all unique subsets.

**Examples:**
- **Input:** `nums = [1,2,2]`
  **Output:** `[[],[1],[1,2],[1,2,2],[2],[2,2]]`

> 🔑 **Key Insight:** Sort first. Skip duplicates at the same level: `if (i > start && nums[i] == nums[i-1]) continue`.

**Algorithm:**
1. Sort the array to group duplicates together
2. Generate subsets using the same include/exclude backtracking pattern as standard Subsets
3. At each recursion level, skip an element if it equals the previous element at the same level (`i > start && nums[i] == nums[i-1]`) to avoid duplicate subsets

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        int[] nums = {1, 2, 2};
        Arrays.sort(nums);
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, 0, new ArrayList<>(), result);
        System.out.println(result);
    }

    static void backtrack(int[] nums, int start, List<Integer> path, List<List<Integer>> result) {
        result.add(new ArrayList<>(path));
        for (int i = start; i < nums.length; i++) {
            if (i > start && nums[i] == nums[i - 1]) continue; // skip duplicates
            path.add(nums[i]);
            backtrack(nums, i + 1, path, result);
            path.remove(path.size() - 1);
        }
    }
}
```

**⚡ Time Complexity:** O(N × 2^N)  
**💾 Auxiliary Space:** O(N)

---

<a id="10-combination-sum"></a>
## 10. Combination Sum 🔥

**🎯 Problem:** [LeetCode 39 — Combination Sum](https://leetcode.com/problems/combination-sum/)

📖 **Problem Statement:** Given an array of distinct integers `candidates` and a target, return all unique combinations where the chosen numbers sum to `target`. The **same number may be used unlimited times**.

**Examples:**
- **Input:** `candidates = [2,3,6,7]`, `target = 7`
  **Output:** `[[2,2,3],[7]]`

**Algorithm:**
1. Start with a `remaining` target and a `start` index to avoid duplicate combinations
2. If `remaining == 0`, the current path sums to the target — record it
3. For each candidate from `start` onward, add it to the path and recurse with the same index `i` (allowing reuse), then backtrack
4. If `remaining < 0`, prune the branch immediately

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        int[] candidates = {2, 3, 6, 7};
        List<List<Integer>> result = new ArrayList<>();
        backtrack(candidates, 0, 7, new ArrayList<>(), result);
        System.out.println(result);
    }

    static void backtrack(int[] candidates, int start, int remaining,
                           List<Integer> path, List<List<Integer>> result) {
        if (remaining == 0) { result.add(new ArrayList<>(path)); return; }
        if (remaining < 0) return;

        for (int i = start; i < candidates.length; i++) {
            path.add(candidates[i]);
            backtrack(candidates, i, remaining - candidates[i], path, result); // i, not i+1
            path.remove(path.size() - 1);
        }
    }
}
```

**⚡ Time Complexity:** O(N^(T/M)) where T = target, M = min candidate  
**💾 Auxiliary Space:** O(T/M) — recursion depth

---

<a id="11-combination-sum-ii"></a>
## 11. Combination Sum II 🔥

**🎯 Problem:** [LeetCode 40 — Combination Sum II](https://leetcode.com/problems/combination-sum-ii/) · **Related:** [LeetCode 39 — Combination Sum](https://leetcode.com/problems/combination-sum/)

📖 **Problem Statement:** Each number may be used **only once**. Find all unique combinations summing to `target`.

**Examples:**
- **Input:** `candidates = [10,1,2,7,6,1,5]`, `target = 8`
  **Output:** `[[1,1,6],[1,2,5],[1,7],[2,6]]`

> 🔑 **Key Insight:** Sort first. Use `i + 1` (not `i`) for recursion, and skip duplicates at same level.

**Algorithm:**
1. Sort candidates to group duplicates and enable early termination
2. Recurse with `i + 1` (each element used at most once) and skip duplicates at the same level
3. If the current candidate exceeds the remaining target, break early (sorted order guarantees no smaller candidates follow)
4. When `remaining == 0`, record the current path as a valid combination

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        int[] candidates = {10, 1, 2, 7, 6, 1, 5};
        Arrays.sort(candidates);
        List<List<Integer>> result = new ArrayList<>();
        backtrack(candidates, 0, 8, new ArrayList<>(), result);
        System.out.println(result);
    }

    static void backtrack(int[] candidates, int start, int remaining,
                           List<Integer> path, List<List<Integer>> result) {
        if (remaining == 0) { result.add(new ArrayList<>(path)); return; }

        for (int i = start; i < candidates.length; i++) {
            if (candidates[i] > remaining) break;
            if (i > start && candidates[i] == candidates[i - 1]) continue;
            path.add(candidates[i]);
            backtrack(candidates, i + 1, remaining - candidates[i], path, result);
            path.remove(path.size() - 1);
        }
    }
}
```

**⚡ Time Complexity:** O(2^N)  
**💾 Auxiliary Space:** O(N)

---

<a id="12-letter-combinations-of-a-phone-number"></a>
## 12. Letter Combinations of a Phone Number 🔥

**🎯 Problem:** [LeetCode 17 — Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)

📖 **Problem Statement:** Given a string of digits `2-9`, return all possible letter combinations the digits could represent (phone keypad mapping).

**Examples:**
- **Input:** `digits = "23"`
  **Output:** `["ad","ae","af","bd","be","bf","cd","ce","cf"]`

**Algorithm:**
1. Map each digit to its corresponding letters using a lookup array
2. For each digit (by index), iterate over its mapped letters, append one letter, and recurse for the next digit
3. When the index equals the digits length, record the built string as a result
4. After recursing, remove the last character (backtrack) to try the next letter

```java
import java.util.*;

public class Test {
    static final String[] MAPPING = {"", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"};

    public static void main(String[] args) {
        String digits = "23";
        List<String> result = new ArrayList<>();
        if (!digits.isEmpty()) backtrack(digits, 0, new StringBuilder(), result);
        System.out.println(result);
    }

    static void backtrack(String digits, int index, StringBuilder sb, List<String> result) {
        if (index == digits.length()) { result.add(sb.toString()); return; }
        String letters = MAPPING[digits.charAt(index) - '0'];
        for (char c : letters.toCharArray()) {
            sb.append(c);
            backtrack(digits, index + 1, sb, result);
            sb.deleteCharAt(sb.length() - 1);
        }
    }
}
```

**⚡ Time Complexity:** O(4^N) where N = length of digits (worst case: digits with 4 letters like 7, 9)  
**💾 Auxiliary Space:** O(N) — recursion depth

---

<a id="13-generate-parentheses"></a>
## 13. Generate Parentheses 🔥

**🎯 Problem:** [LeetCode 22 — Generate Parentheses](https://leetcode.com/problems/generate-parentheses/)

📖 **Problem Statement:** Given `n` pairs of parentheses, generate all valid (well-formed) combinations.

**Examples:**
- **Input:** `n = 3`
  **Output:** `["((()))","(()())","(())()","()(())","()()()"]`

> 🔑 **Key Insight:** At each step, you can add `(` if open count < n, or `)` if close count < open count. This `isSafe()` check is the backtracking pruning.

**Algorithm:**
1. Track counts of open and close parentheses placed so far
2. If `open < n`, append `(` and recurse, then backtrack
3. If `close < open`, append `)` and recurse, then backtrack
4. When the string length reaches `2 * n`, record it as a valid combination

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        List<String> result = new ArrayList<>();
        backtrack(3, 0, 0, new StringBuilder(), result);
        System.out.println(result);
    }

    static void backtrack(int n, int open, int close, StringBuilder sb, List<String> result) {
        if (sb.length() == 2 * n) { result.add(sb.toString()); return; }
        if (open < n) {
            sb.append('(');
            backtrack(n, open + 1, close, sb, result);
            sb.deleteCharAt(sb.length() - 1);
        }
        if (close < open) {
            sb.append(')');
            backtrack(n, open, close + 1, sb, result);
            sb.deleteCharAt(sb.length() - 1);
        }
    }
}
```

**⚡ Time Complexity:** O(4^N / √N) — Catalan number  
**💾 Auxiliary Space:** O(N)

---

<a id="14-palindrome-partitioning"></a>
## 14. Palindrome Partitioning 🔥🔥

**🎯 Problem:** [LeetCode 131 — Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/)

📖 **Problem Statement:** Given a string `s`, partition it such that every substring is a palindrome. Return all possible palindrome partitionings.

**Examples:**
- **Input:** `s = "aab"`
  **Output:** `[["a","a","b"],["aa","b"]]`

> 🔑 **Key Insight:** At each position, try all substrings starting there. If the substring is a palindrome, recurse on the remainder.

**Algorithm:**
1. From the current `start` index, try every possible substring ending at `end` (from `start+1` to string length)
2. If the substring is a palindrome, add it to the current partition and recurse for the remainder starting at `end`
3. When `start` reaches the end of the string, record the current partition as a valid result
4. After recursing, remove the last substring (backtrack) and try longer substrings

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        List<List<String>> result = new ArrayList<>();
        backtrack("aab", 0, new ArrayList<>(), result);
        System.out.println(result);
    }

    static void backtrack(String s, int start, List<String> path, List<List<String>> result) {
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

    static boolean isPalindrome(String s) {
        int l = 0, r = s.length() - 1;
        while (l < r) { if (s.charAt(l++) != s.charAt(r--)) return false; }
        return true;
    }
}
```

**⚡ Time Complexity:** O(N × 2^N)  
**💾 Auxiliary Space:** O(N)

---

<a id="15-word-search"></a>
## 15. Word Search 🔥

**🎯 Problem:** [LeetCode 79 — Word Search](https://leetcode.com/problems/word-search/) · **Related:** [LeetCode 212 — Word Search II](https://leetcode.com/problems/word-search-ii/)

📖 **Problem Statement:** Given an `m × n` board and a word, find if the word exists in the grid. The word can be constructed from letters of sequentially adjacent cells (horizontal/vertical). Each cell may be used once.

**Examples:**
- **Input:** `board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]]`, `word = "ABCCED"`
  **Output:** `true`

> 🔑 **Key Insight:** Start DFS from every cell matching the first character. Mark visited cells (e.g., replace with `#`) and backtrack by restoring the original character.

**Algorithm:**
1. For each cell in the grid, start a backtracking search if the cell matches the first character of the word
2. At each step, check bounds, visited status, and character match — return false if any fail
3. Mark the cell as visited (replace with `#`), then recurse in all 4 directions for the next character
4. After recursing, restore the cell's original character (backtrack); return true if any direction succeeds

```java
public class Test {
    public static void main(String[] args) {
        char[][] board = {{'A','B','C','E'},{'S','F','C','S'},{'A','D','E','E'}};
        System.out.println(exist(board, "ABCCED")); // true
    }

    static boolean exist(char[][] board, String word) {
        for (int i = 0; i < board.length; i++)
            for (int j = 0; j < board[0].length; j++)
                if (backtrack(board, word, i, j, 0)) return true;
        return false;
    }

    static boolean backtrack(char[][] board, String word, int i, int j, int k) {
        if (k == word.length()) return true;
        if (i < 0 || i >= board.length || j < 0 || j >= board[0].length) return false;
        if (board[i][j] != word.charAt(k)) return false;

        char temp = board[i][j];
        board[i][j] = '#'; // mark visited

        boolean found = backtrack(board, word, i+1, j, k+1)
                      || backtrack(board, word, i-1, j, k+1)
                      || backtrack(board, word, i, j+1, k+1)
                      || backtrack(board, word, i, j-1, k+1);

        board[i][j] = temp; // backtrack
        return found;
    }
}
```

**⚡ Time Complexity:** O(M × N × 4^L) where L = word length  
**💾 Auxiliary Space:** O(L) — recursion depth

---

<a id="16-unique-paths-iii"></a>
## 16. Unique Paths III 🔥🔥

**🎯 Problem:** [LeetCode 980 — Unique Paths III](https://leetcode.com/problems/unique-paths-iii/)

📖 **Problem Statement:** On a 2D grid, `1` = start, `2` = end, `0` = empty, `-1` = obstacle. Return the number of 4-directional paths from start to end that walk over **every non-obstacle square exactly once**.

**Examples:**
- **Input:** `grid = [[1,0,0,0],[0,0,0,0],[0,0,2,-1]]`
  **Output:** `2`

> 🔑 **Key Insight:** Count empty cells first. Use backtracking with visited tracking. A path is valid only if it reaches the end **and** has visited all empty cells.

**Algorithm:**
1. Count all walkable cells (empty + start) and locate the start cell
2. From the start, recursively explore all 4 directions, decrementing a `remaining` counter for each cell visited
3. When reaching the end cell, increment the result only if all walkable cells have been visited (`remaining == 0`)
4. Mark cells as obstacles during exploration and restore them on backtrack

```java
public class Test {
    static int result = 0;

    public static void main(String[] args) {
        int[][] grid = {{1,0,0,0},{0,0,0,0},{0,0,2,-1}};
        int startR = 0, startC = 0, empty = 1; // count start as walkable

        for (int i = 0; i < grid.length; i++)
            for (int j = 0; j < grid[0].length; j++) {
                if (grid[i][j] == 0) empty++;
                else if (grid[i][j] == 1) { startR = i; startC = j; }
            }

        backtrack(grid, startR, startC, empty);
        System.out.println(result); // 2
    }

    static void backtrack(int[][] grid, int r, int c, int remaining) {
        if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length) return;
        if (grid[r][c] == -1) return;
        if (grid[r][c] == 2) { if (remaining == 0) result++; return; }

        grid[r][c] = -1; // mark visited
        backtrack(grid, r+1, c, remaining-1);
        backtrack(grid, r-1, c, remaining-1);
        backtrack(grid, r, c+1, remaining-1);
        backtrack(grid, r, c-1, remaining-1);
        grid[r][c] = 0; // backtrack
    }
}
```

**⚡ Time Complexity:** O(4^(M×N)) worst case, but heavily pruned  
**💾 Auxiliary Space:** O(M × N)

---

<a id="17-quick-reference--all-practice-problems"></a>
## 17. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode** and **GeeksforGeeks** problem referenced in this document, organized by topic with difficulty and relevance.

### 🟢 Permutations & Combinations

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [46 — Permutations](https://leetcode.com/problems/permutations/) | LC | 🟡 Medium | [§5/§6 Permutations](#5-permutations-of-a-string) | 🔥 High |
| 2 | [47 — Permutations II](https://leetcode.com/problems/permutations-ii/) | LC | 🟡 Medium | [§7 Permutations II](#7-permutations-ii) | 🔥 High |
| 3 | [78 — Subsets](https://leetcode.com/problems/subsets/) | LC | 🟡 Medium | [§8 Subsets](#8-subsets) | 🔥 High |
| 4 | [90 — Subsets II](https://leetcode.com/problems/subsets-ii/) | LC | 🟡 Medium | [§9 Subsets II](#9-subsets-ii) | 🔥 High |
| 5 | [77 — Combinations](https://leetcode.com/problems/combinations/) | LC | 🟡 Medium | [§5/§6 Permutations](#5-permutations-of-a-string) | 🔥 High |
| 6 | [31 — Next Permutation](https://leetcode.com/problems/next-permutation/) | LC | 🟡 Medium | [§5/§6 Permutations](#5-permutations-of-a-string) | 🔥🔥 |
| 7 | [60 — Permutation Sequence](https://leetcode.com/problems/permutation-sequence/) | LC | 🔴 Hard | [§5/§6 Permutations](#5-permutations-of-a-string) | ⚡ Medium |

### 🔵 Combination Sum

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 8 | [39 — Combination Sum](https://leetcode.com/problems/combination-sum/) | LC | 🟡 Medium | [§10 Combo Sum](#10-combination-sum) | 🔥 High |
| 9 | [40 — Combination Sum II](https://leetcode.com/problems/combination-sum-ii/) | LC | 🟡 Medium | [§11 Combo Sum II](#11-combination-sum-ii) | 🔥 High |
| 10 | [216 — Combination Sum III](https://leetcode.com/problems/combination-sum-iii/) | LC | 🟡 Medium | [§10 Combo Sum](#10-combination-sum) | ⚡ Medium |
| 11 | [17 — Letter Combinations](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | LC | 🟡 Medium | [§12 Phone Letters](#12-letter-combinations-of-a-phone-number) | 🔥 High |

### 🟡 String & Partitioning

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 12 | [22 — Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | LC | 🟡 Medium | [§13 Parentheses](#13-generate-parentheses) | 🔥 High |
| 13 | [131 — Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/) | LC | 🟡 Medium | [§14 Palindrome](#14-palindrome-partitioning) | ⚡ Medium |

### 🔴 Grid & Board

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 14 | [51 — N-Queens](https://leetcode.com/problems/n-queens/) | LC | 🔴 Hard | [§3 N-Queens](#3-n-queens-problem) | 🔥 High |
| 15 | [52 — N-Queens II](https://leetcode.com/problems/n-queens-ii/) | LC | 🔴 Hard | [§3 N-Queens](#3-n-queens-problem) | ⚡ Medium |
| 16 | [37 — Sudoku Solver](https://leetcode.com/problems/sudoku-solver/) | LC | 🔴 Hard | [§4 Sudoku](#4-sudoku-solver) | 🔥 High |
| 17 | [79 — Word Search](https://leetcode.com/problems/word-search/) | LC | 🟡 Medium | [§15 Word Search](#15-word-search) | 🔥 High |
| 18 | [Rat in a Maze](https://www.geeksforgeeks.org/problems/rat-in-a-maze-problem/1) | GFG | 🟡 Medium | [§2 Rat in a Maze](#2-rat-in-a-maze) | ⚡ Medium |
| 19 | [980 — Unique Paths III](https://leetcode.com/problems/unique-paths-iii/) | LC | 🔴 Hard | [§16 Unique Paths III](#16-unique-paths-iii) | ⚡ Medium |

---

### 📊 Difficulty Distribution

```
🟡 Medium        : 14 problems  █████████████████████░░░░░  (74%)
🔴 Hard          :  5 problems  ████████░░░░░░░░░░░░░░░░░░  (26%)
─────────────────────────────
📌 Total         : 19 problems
🔗 LeetCode      : 18 problems
🔗 GeeksforGeeks :  1 problem
```

> 💡 **Tip:** Start with Permutations and Subsets — they build the core backtracking pattern (choose → explore → unchoose). Then tackle Combination Sum problems which add constraints. The 🔴 Hard board problems (N-Queens, Sudoku) are direct applications of the `isSafe()` pattern covered in the theory sections.

---

<a id="18-section-coverage-tracker"></a>