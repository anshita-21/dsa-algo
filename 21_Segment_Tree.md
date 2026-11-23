# Segment Trees and Binary Indexed Trees

> 🎯 **Advanced data structures for efficient range queries and point updates** — covering Segment Tree construction, range sum/min queries, point updates, and Binary Indexed Tree (Fenwick Tree) with bit manipulation techniques.

> ### 🎯 Interview Relevance Guide — Theory Sections
>
> #### 🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**1. Introduction to Segment Trees**](#1-introduction-to-segment-trees) | Core motivation — understand when and why to use segment trees |  
> | [**2. Constructing a Segment Tree**](#2-constructing-a-segment-tree) | You'll code this in every segment tree problem |  
> | [**3. Range Query on Segment Tree**](#3-range-query-on-segment-tree) | The three-case pattern is the foundation of all segment tree queries |  
> | [**4. Update Query on Segment Tree**](#4-update-query-on-segment-tree) | Point update completes the core segment tree toolkit |  
> | [**5. Introduction to Binary Indexed Tree (Fenwick Tree)**](#5-introduction-to-binary-indexed-tree-fenwick-tree) | BIT vs Segment Tree decision is asked in interviews |  
> | [**8. BIT — getSum Implementation**](#8-bit--getsum-prefix-sum-query-implementation) | Bit manipulation trick `i & -i` is a must-know |  
> | [**9. BIT — Update Implementation**](#9-bit--update-operation-implementation) | Completes the BIT toolkit + comparison summary |
>
> #### ⭐ Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**6. BIT vs Other Approaches — Problem Analysis**](#6-bit-vs-other-approaches--problem-analysis) | Reinforces why O(log n) matters through concrete examples |  
> | [**7. Binary Indexed Tree — Theoretical Foundation**](#7-binary-indexed-tree--theoretical-foundation) | Powers-of-2 decomposition helps debug BIT code |
>
> 💡 **~90% of the theory is interview-relevant.** Focus on sections 1-5 and 8-9 for core operations. Your time is better spent on the **problem sections** that follow.

---

📑 **Table of Contents**

> [Quick Reference — All Practice Problems 💤](#25-quick-reference--all-practice-problems)

#### 📚 Theory
- [1. 🔥🔥 Introduction to Segment Trees](#1-introduction-to-segment-trees)
- [2. 🔥🔥 Constructing a Segment Tree](#2-constructing-a-segment-tree)
- [3. 🔥🔥 Range Query on Segment Tree](#3-range-query-on-segment-tree)
- [4. 🔥🔥 Update Query on Segment Tree](#4-update-query-on-segment-tree)
- [5. 🔥 Introduction to Binary Indexed Tree (Fenwick Tree)](#5-introduction-to-binary-indexed-tree-fenwick-tree)
- [6. ⚡ BIT vs Other Approaches — Problem Analysis](#6-bit-vs-other-approaches--problem-analysis)
- [7. ⚡ Binary Indexed Tree — Theoretical Foundation](#7-binary-indexed-tree--theoretical-foundation)
- [8. 🔥 BIT — getSum Implementation](#8-bit--getsum-prefix-sum-query-implementation)
- [9. 🔥 BIT — Update Implementation](#9-bit--update-operation-implementation)

#### 🟢 Basic Range Queries
- [10. 🔥 Range Sum Query - Immutable](#10-range-sum-query---immutable)
- [11. 🔥🔥 Range Sum Query - Mutable](#11-range-sum-query---mutable)
- [12. ⚡ Range Sum Query 2D - Mutable](#12-range-sum-query-2d---mutable)

#### 🔵 Segment Tree Applications
- [13. 🔥 Range Minimum Query](#13-range-minimum-query-segment-tree)
- [13.1 🔥🔥 Lazy Propagation — Range Update + Range Query](#13-1-lazy-propagation)
- [14. ⚡ My Calendar I](#14-my-calendar-i)
- [15. 💤 Count of Range Sum](#15-count-of-range-sum)
- [16. ⚡ My Calendar III](#16-my-calendar-iii)

#### 🟡 BIT / Fenwick Tree Applications
- [17. 🔥 Count of Smaller Numbers After Self](#17-count-of-smaller-numbers-after-self)
- [18. ⚡ Global and Local Inversions](#18-global-and-local-inversions)
- [19. 🔥 Count Inversions](#19-count-inversions-gfg)
- [20. ⚡ Reverse Pairs](#20-reverse-pairs)
- [21. ⚡ Create Sorted Array through Instructions](#21-create-sorted-array-through-instructions)

#### 🔴 Advanced Range Query Problems
- [22. 💤 Amount of New Area Painted Each Day](#22-amount-of-new-area-painted-each-day)
- [23. 💤 Falling Squares](#23-falling-squares)
- [24. 💤 Range Module](#24-range-module)

#### 📚 Reference

---

<a id="1-introduction-to-segment-trees"></a>
## 1. Introduction to Segment Trees 🔥🔥

> 🔗 **Practice:** [LC 307 — Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) (§11)

A **Segment Tree** is a data structure designed for scenarios where you have a **fixed-size array** (number of elements does not change) and need to handle thousands of queries of two types efficiently:

| # | Query Type | Description |
|:---:|:---|:---|
| 1 | **Range Query** | Given a starting index and ending index, compute a value (e.g., sum) over that range |
| 2 | **Point Update** | Given an index and a new value, update the element at that index |

### Problem Example

Given array: `[10, 20, 30, 40, 50]` with indices `0` through `4`:

| # | Query | Computation | Result |
|:---:|:---|:---|:---:|
| 1 | `getSum(0, 2)` | 10 + 20 + 30 | **60** |
| 2 | `getSum(1, 3)` | 20 + 30 + 40 | **90** |
| 3 | `update(1, 60)` | arr[1] = 60 | -- |
| 4 | `getSum(0, 2)` | 10 + 60 + 30 | **100** |
| 5 | `getSum(1, 3)` | 60 + 30 + 40 | **130** |

### Method 1: Naive Approach

In the naive approach, `getSum` iterates from `qs` to `qe` and accumulates the sum. The `update` operation directly assigns the new value at the given index.

```java
public class Test {
    public static int getSum(int[] arr, int qs, int qe) {
        int sum = 0;
        for (int i = qs; i <= qe; i++) {
            sum += arr[i];
        }
        return sum;
    }

    public static void update(int[] arr, int index, int newVal) {
        arr[index] = newVal;
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40, 50};
        System.out.println(getSum(arr, 0, 2)); // 60
        update(arr, 1, 60);
        System.out.println(getSum(arr, 0, 2)); // 100
    }
}
```

- **⚡ Time Complexity:** `getSum` = O(n), `update` = O(1)
- **💾 Auxiliary Space:** O(1)

### Method 2: Prefix Sum Approach

Pre-compute a prefix sum array where `preSum[i]` stores the sum of elements from `arr[0]` to `arr[i]`.

**Prefix sum construction:**
1. `preSum[0] = arr[0]`
2. For `i` from 1 to `n-1`: `preSum[i] = preSum[i-1] + arr[i]`

**For array `[10, 20, 30, 40, 50]`:**

| Index | 0 | 1 | 2 | 3 | 4 |
|:---|:---:|:---:|:---:|:---:|:---:|
| `arr` | 10 | 20 | 30 | 40 | 50 |
| `preSum` | 10 | 30 | 60 | 100 | 150 |

**getSum query:**
- If `qs == 0`: return `preSum[qe]`
- Otherwise: return `preSum[qe] - preSum[qs - 1]`

**Update query:** When `arr[i]` changes, compute `diff = newVal - oldVal` and add `diff` to every `preSum[j]` for `j` from `i` to `n-1`.

- **⚡ Time Complexity:** `getSum` = O(1), `update` = O(n), preprocessing = O(n)
- **💾 Auxiliary Space:** O(n)

### Why Neither Approach Is Ideal

Consider a mix of queries: `x/4` queries of one type and `3x/4` of the other. Even picking the method that makes the more frequent query O(1), the average time per query works out to:

`(x/4 * O(n) + 3x/4 * O(1)) / x = O(n/4) = O(n)`

You still get **linear** average time complexity.

### Comparison of All Three Approaches

| Approach | getSum | update | Preprocessing Time | Auxiliary Space |
|:---|:---:|:---:|:---:|:---:|
| **Naive** | O(n) | O(1) | -- | O(1) |
| **Prefix Sum** | O(1) | O(n) | O(n) | O(n) |
| **Segment Tree** | O(log n) | O(log n) | θ(n) | θ(n) |

> 🔑 **Key Point:** The Segment Tree provides **O(log n) for BOTH** query types, making it the optimal choice when you have a balanced mix of range queries and point updates.

### Segment Tree Structure Overview

A segment tree is represented as an **array** (similar to a binary heap). Each node stores the sum of elements in a particular range. 🌲

```
                    [0-4] 150
                   /          \
            [0-2] 60          [3-4] 90
           /       \          /       \
      [0-1] 30   [2-2] 30  [3-3] 40  [4-4] 50
      /     \
 [0-0] 10  [1-1] 20
```

**Key structural properties:**
- 📖 **Root** always represents the sum of ALL elements (range `0` to `n-1`)
- 🌿 **Leaves** represent individual array elements (single-element ranges)
- 🔗 **Internal nodes** store the sum of their children's values
- 🔢 **Heap-like indexing:** left child = `2*i + 1`, right child = `2*i + 2`, parent = `(i - 1) / 2`

> ⚠️ **Warning:** A segment tree is **NOT a complete binary tree** — it may have gaps (dummy nodes) in the array representation. These dummy nodes are never accessed; they exist solely to maintain the heap-like indexing relationship.

### Segment Tree Size Formula

| Input Size (`n`) | Condition | Segment Tree Size |
|:---|:---|:---|
| Power of 2 | `n` = 2, 4, 8, 16... | `2n - 1` (perfect binary tree, no dummy nodes) |
| Not a power of 2 | `n` = 3, 5, 6, 7... | `2x - 1` where `x` is the smallest power of 2 greater than `n` |

**Exact formula:** `2 * 2^(ceil(log₂ n)) - 1`

**Example:** For `n = 6`, `log₂(6) ≈ 2.58`, `ceil(2.58) = 3`, so size = `2 * 2³ - 1 = 15`

> 💡 **Tip:** Instead of computing the exact formula, use the **safe upper bound of `4n`**. For example, if `n = 9`, the exact size is 31 while `4n = 36` — a small overhead that avoids complex computation.

### When to Use a Segment Tree

**① Gate check — is a Segment Tree even in scope, and what are you being asked to support?**

```mermaid
flowchart TD
    A["Fixed-size array with<br/>multiple queries?"] -->|Yes| B["Query types?"]
    A -->|No| Z["Other data structures"]
    B --> C["Range queries only<br/>(no updates)"]
    B --> D["Updates only<br/>(no range queries)"]
    B --> E["Both range queries<br/>AND point updates"]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff

    class A purple
    class B cyan
    class C,D,E orange
    class Z red
```

**② The verdict — each of the three query mixes has one right answer:**

```mermaid
flowchart LR
    C["Range queries only<br/>(no updates)"] --> F["🟢 Prefix Sum Array<br/>O(1) query"]
    D["Updates only<br/>(no range queries)"] --> G["🟢 Simple Array<br/>O(1) update"]
    E["Both range queries<br/>AND point updates"] --> H["🟣 Segment Tree<br/>O(log n) for both"]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff

    class C,D,E orange
    class F,G green
    class H purple
```

> The three amber nodes are the same in both diagrams — ① tells you which branch you're on, ② tells you what to build. **The Segment Tree earns its complexity only in the third case**: mixed queries *and* updates, where the O(1) shortcuts each break the other.

<img src="img/when_to_use_which.png" alt="When to use Segment Tree vs BIT — decision guide" width="700">

- **⚡ Preprocessing Time:** θ(n)
- **💾 Auxiliary Space:** θ(n)

---

<a id="2-constructing-a-segment-tree"></a>
## 2. Constructing a Segment Tree 🔥🔥

> 🔗 **Practice:** [LC 307 — Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) (§11)

### Construction Algorithm

The segment tree is built using a **recursive** approach. We create a `tree` array of size `4n` and fill it by recursively dividing the input array into halves.

**Parameters:**
- `ss` (segment start) — starting index of the segment whose sum is represented by the current node
- `se` (segment end) — ending index of the segment
- `si` (segment index) — index of the current node in the `tree` array

**Algorithm steps:**

1. **Initial call:** `constructST(0, n-1, 0)` — start from root with full range
2. **Base case:** If `ss == se` (single element), store `arr[ss]` at `tree[si]` and return that value
3. **Recursive case:**
   - Compute `mid = (ss + se) / 2`
   - Recursively build left subtree: `constructST(ss, mid, 2*si + 1)`
   - Recursively build right subtree: `constructST(mid + 1, se, 2*si + 2)`
   - Store the sum of both return values at `tree[si]`
   - Return `tree[si]` to the parent call

> 🔑 **Key Point:** Although recursive calls begin at the root (top-down), values are filled in a **bottom-up** manner. Leaf nodes get their values first, then internal nodes are computed from their children's return values.

### Dry-Run for Array `[10, 20, 30, 40]`

| Step | Call | `ss` | `se` | `si` | `mid` | Action | `tree[si]` | Returns |
|:---:|:---|:---:|:---:|:---:|:---:|:---|:---:|:---:|
| 1 | `cst(0,3,0)` | 0 | 3 | 0 | 1 | Recurse left → `cst(0,1,1)` | -- | -- |
| 2 | `cst(0,1,1)` | 0 | 1 | 1 | 0 | Recurse left → `cst(0,0,3)` | -- | -- |
| 3 | `cst(0,0,3)` | 0 | 0 | 3 | -- | Base case: `tree[3] = arr[0]` | **10** | 10 |
| 4 | `cst(1,1,4)` | 1 | 1 | 4 | -- | Base case: `tree[4] = arr[1]` | **20** | 20 |
| 5 | Back to `cst(0,1,1)` | 0 | 1 | 1 | -- | `tree[1] = 10 + 20` | **30** | 30 |
| 6 | `cst(2,3,2)` | 2 | 3 | 2 | 2 | Recurse left → `cst(2,2,5)` | -- | -- |
| 7 | `cst(2,2,5)` | 2 | 2 | 5 | -- | Base case: `tree[5] = arr[2]` | **30** | 30 |
| 8 | `cst(3,3,6)` | 3 | 3 | 6 | -- | Base case: `tree[6] = arr[3]` | **40** | 40 |
| 9 | Back to `cst(2,3,2)` | 2 | 3 | 2 | -- | `tree[2] = 30 + 40` | **70** | 70 |
| 10 | Back to `cst(0,3,0)` | 0 | 3 | 0 | -- | `tree[0] = 30 + 70` | **100** | 100 |

### ASCII Art — Tree Structure with Values and Ranges

```
                     [100]
                    (0 - 3)
                   /        \
              [30]            [70]
             (0-1)           (2-3)
            /     \         /     \
         [10]    [20]    [30]    [40]
        (0-0)   (1-1)   (2-2)   (3-3)
```

**Final `tree` array:** 📦

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Value | 100 | 30 | 70 | 10 | 20 | 30 | 40 |
| Range | 0-3 | 0-1 | 2-3 | 0-0 | 1-1 | 2-2 | 3-3 |

<img src="img/segment_tree_structure.png" alt="Segment tree structure — array to tree node mapping with ranges" width="700">

### Complete Java Implementation

```java
public class Test {
    static int[] tree;

    public static int constructST(int[] arr, int ss, int se, int si) {
        if (ss == se) {
            tree[si] = arr[ss];
            return arr[ss];
        }
        int mid = (ss + se) / 2;
        int leftSum = constructST(arr, ss, mid, 2 * si + 1);
        int rightSum = constructST(arr, mid + 1, se, 2 * si + 2);
        tree[si] = leftSum + rightSum;
        return tree[si];
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40};
        int n = arr.length;
        tree = new int[4 * n];
        constructST(arr, 0, n - 1, 0);

        // tree = [100, 30, 70, 10, 20, 30, 40]
        for (int i = 0; i < 2 * n - 1; i++) {
            System.out.print(tree[i] + " ");
        }
    }
}
```

- **⚡ Time Complexity:** θ(n) — constant work per node, θ(n) nodes total
- **💾 Auxiliary Space:** θ(n) — the `tree` array of size `4n`

> 📝 **Note:** The `tree` array must be accessible to the `constructST` function — either as a global/class-level variable or passed as a parameter.

---

<a id="3-range-query-on-segment-tree"></a>
## 3. Range Query on Segment Tree 🔥🔥

> 🔗 **Practice:** [LC 303 — Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) (§10)

The `getSum` function answers range sum queries on a pre-built segment tree in O(log n) time.

### Function Parameters

| Parameter | Description |
|:---|:---|
| `qs` | Query start index (user input) |
| `qe` | Query end index (user input) |
| `ss` | Segment start — starting index of the range represented by the current node |
| `se` | Segment end — ending index of the range represented by the current node |
| `si` | Segment index — index of the current node in the `tree` array |

**Initial call:** `getSum(0, n-1, qs, qe, 0)` — always begin at the root node.

### Three Cases at Every Node

| Case | Condition | Action |
|:---|:---|:---|
| **Completely outside** | `se < qs` OR `ss > qe` | Return `0` |
| **Completely inside** | `ss >= qs` AND `se <= qe` | Return `tree[si]` |
| **Partial overlap** | Otherwise | Recurse on BOTH children, return their sum |

<img src="img/segment_tree_query_cases.png" alt="Segment tree query — total overlap, partial overlap, no overlap cases" width="700">

> 🔑 **Key Point:** Unlike binary search (which goes left OR right), the segment tree query may recurse into **both** children. Despite this, it remains O(log n) because at most **4 nodes** are visited per level.

### Dry-Run 1: `getSum(2, 3)` on array `[10, 20, 30, 40]`

```
                     [100]          ← Partial overlap (0-3 vs 2-3)
                    (0 - 3)            recurse both
                   /        \
              [30]            [70]   ← Right: completely inside
             (0-1)           (2-3)      return 70
            OUTSIDE
          return 0
```

| Step | Node Range | `si` | Query `(2,3)` | Case | Returns |
|:---:|:---:|:---:|:---|:---|:---:|
| 1 | 0-3 | 0 | Partial overlap | Recurse both children | -- |
| 2 | 0-1 | 1 | Completely outside (`se=1 < qs=2`) | **0** |
| 3 | 2-3 | 2 | Completely inside (`ss=2 >= 2, se=3 <= 3`) | **70** |
| 4 | Back to 0-3 | 0 | Sum children: `0 + 70` | **70** |

**Result:** `getSum(2, 3) = 70` (which is 30 + 40) ✅

### Dry-Run 2: `getSum(0, 2)` on array `[10, 20, 30, 40]`

```
                     [100]          ← Partial overlap (0-3 vs 0-2)
                    (0 - 3)            recurse both
                   /        \
              [30]            [70]   ← Partial overlap (2-3 vs 0-2)
             (0-1)           (2-3)      recurse both
          INSIDE                     /           \
        return 30              [30]              [40]
                              (2-2)             (3-3)
                             INSIDE            OUTSIDE
                            return 30         return 0
```

| Step | Node Range | `si` | Query `(0,2)` | Case | Returns |
|:---:|:---:|:---:|:---|:---|:---:|
| 1 | 0-3 | 0 | Partial overlap | Recurse both | -- |
| 2 | 0-1 | 1 | Completely inside (`0>=0, 1<=2`) | **30** |
| 3 | 2-3 | 2 | Partial overlap | Recurse both | -- |
| 4 | 2-2 | 5 | Completely inside (`2>=0, 2<=2`) | **30** |
| 5 | 3-3 | 6 | Completely outside (`ss=3 > qe=2`) | **0** |
| 6 | Back to 2-3 | 2 | Sum: `30 + 0` | **30** |
| 7 | Back to 0-3 | 0 | Sum: `30 + 30` | **60** |

**Result:** `getSum(0, 2) = 60` (which is 10 + 20 + 30) ✅

<img src="img/segment_tree_query_walkthrough.png" alt="Segment tree getSum(0,2) walkthrough — visited nodes and returns, result 60" width="700">

### Complete Java Implementation

```java
public class Test {
    static int[] tree;

    public static int constructST(int[] arr, int ss, int se, int si) {
        if (ss == se) {
            tree[si] = arr[ss];
            return arr[ss];
        }
        int mid = (ss + se) / 2;
        int leftSum = constructST(arr, ss, mid, 2 * si + 1);
        int rightSum = constructST(arr, mid + 1, se, 2 * si + 2);
        tree[si] = leftSum + rightSum;
        return tree[si];
    }

    public static int getSum(int ss, int se, int qs, int qe, int si) {
        // Case 1: Completely outside
        if (se < qs || ss > qe) {
            return 0;
        }
        // Case 2: Completely inside
        if (ss >= qs && se <= qe) {
            return tree[si];
        }
        // Case 3: Partial overlap — recurse both children
        int mid = (ss + se) / 2;
        int leftSum = getSum(ss, mid, qs, qe, 2 * si + 1);
        int rightSum = getSum(mid + 1, se, qs, qe, 2 * si + 2);
        return leftSum + rightSum;
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40};
        int n = arr.length;
        tree = new int[4 * n];
        constructST(arr, 0, n - 1, 0);

        System.out.println(getSum(0, n - 1, 2, 3, 0)); // 70
        System.out.println(getSum(0, n - 1, 0, 2, 0)); // 60
    }
}
```

- **⚡ Time Complexity:** O(log n) — at most 4 nodes visited per level, height = O(log n)
- **💾 Auxiliary Space:** O(log n) — recursion stack depth

> 📝 **Note:** The `getSum` function can be adapted for range minimum, range maximum, or other associative operations by replacing the sum logic with the appropriate operation (e.g., `Math.min` for range minimum query).

---

<a id="4-update-query-on-segment-tree"></a>
## 4. Update Query on Segment Tree 🔥🔥

> 🔗 **Practice:** [LC 307 — Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) (§11)

### Point Update Strategy

When `arr[i]` is updated to a new value, **all segment tree nodes whose range contains index `i`** must be updated. Only nodes on the **path from root to the leaf** representing index `i` are affected. 🎯

**Algorithm steps:**

1. Compute `diff = newValue - arr[i]` (difference between new and old value)
2. Starting from the root, for each node:
   - If index `i` is **outside** the node's range (`i < ss` or `i > se`) — return immediately
   - If index `i` is **within** the range — add `diff` to `tree[si]`
   - If the node is not a leaf (`ss != se`) — recursively update left and right children

> 🔑 **Key Point:** Only nodes whose range **contains** index `i` are updated. The `diff` value is added (not the new value directly), which efficiently propagates the change through all affected ancestor nodes.

### Dry-Run: `update(1, 25)` on array `[10, 20, 30, 40]`

**Initial state:** `diff = 25 - 20 = 5`

```
  BEFORE                              AFTER
     [100]                              [105]  ← +5
    (0 - 3)                            (0 - 3)
   /        \                         /        \
 [30]      [70]                    [35]       [70]   ← unchanged
(0-1)     (2-3)                   (0-1)      (2-3)
/    \    /    \                  /    \      /    \
[10] [20] [30] [40]           [10]  [25]  [30]  [40]
                               ↑      ↑
                          unchanged   +5
```

<img src="img/segment_tree_update_path.png" alt="Segment tree update — path from leaf to root recalculation" width="700">

| Step | Call | `ss` | `se` | `si` | Index `i` | Action | `tree[si]` |
|:---:|:---|:---:|:---:|:---:|:---:|:---|:---:|
| 1 | `update(0,3,0,1,5)` | 0 | 3 | 0 | 1 | `i` in range → add diff | 100 → **105** |
| 2 | `update(0,1,1,1,5)` | 0 | 1 | 1 | 1 | `i` in range → add diff | 30 → **35** |
| 3 | `update(0,0,3,1,5)` | 0 | 0 | 3 | 1 | `i` outside (`1 > 0`) → return | unchanged |
| 4 | `update(1,1,4,1,5)` | 1 | 1 | 4 | 1 | `i` in range → add diff, leaf → stop | 20 → **25** |
| 5 | `update(2,3,2,1,5)` | 2 | 3 | 2 | 1 | `i` outside (`1 < 2`) → return | unchanged |

> 💡 **Tip:** At most **2 nodes per level** are visited during an update operation — the node on the path from root to the target leaf and potentially one sibling that is immediately pruned. This guarantees O(log n) performance.

### Complete Java Implementation

```java
public class Test {
    static int[] tree;

    public static int constructST(int[] arr, int ss, int se, int si) {
        if (ss == se) {
            tree[si] = arr[ss];
            return arr[ss];
        }
        int mid = (ss + se) / 2;
        int leftSum = constructST(arr, ss, mid, 2 * si + 1);
        int rightSum = constructST(arr, mid + 1, se, 2 * si + 2);
        tree[si] = leftSum + rightSum;
        return tree[si];
    }

    public static int getSum(int ss, int se, int qs, int qe, int si) {
        if (se < qs || ss > qe) return 0;
        if (ss >= qs && se <= qe) return tree[si];
        int mid = (ss + se) / 2;
        return getSum(ss, mid, qs, qe, 2 * si + 1)
             + getSum(mid + 1, se, qs, qe, 2 * si + 2);
    }

    public static void update(int ss, int se, int si, int i, int diff) {
        // Index outside current node's range
        if (i < ss || i > se) return;
        // Index is within range — update current node
        tree[si] += diff;
        // If not a leaf, recurse into children
        if (ss != se) {
            int mid = (ss + se) / 2;
            update(ss, mid, 2 * si + 1, i, diff);
            update(mid + 1, se, 2 * si + 2, i, diff);
        }
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40};
        int n = arr.length;
        tree = new int[4 * n];
        constructST(arr, 0, n - 1, 0);

        System.out.println(getSum(0, n - 1, 0, 3, 0)); // 100

        // Update arr[1] from 20 to 25
        int i = 1, newVal = 25;
        int diff = newVal - arr[i];
        update(0, n - 1, 0, i, diff);
        arr[i] = newVal;

        System.out.println(getSum(0, n - 1, 0, 1, 0)); // 35
        System.out.println(getSum(0, n - 1, 1, 2, 0)); // 55
    }
}
```

- **⚡ Time Complexity:** O(log n) — at most 2 nodes visited per level, height = O(log n)
- **💾 Auxiliary Space:** O(log n) — recursion stack depth

> ⚠️ **Warning:** After calling `update` on the segment tree, remember to also update the original `arr[i] = newVal` so that future `diff` calculations are correct. The `getSum` queries only use the `tree` array, but the `diff` computation depends on the original array values.

---

<a id="5-introduction-to-binary-indexed-tree-fenwick-tree"></a>
## 5. Introduction to Binary Indexed Tree (Fenwick Tree) 🔥

> 🔗 **Practice:** [LC 307 — Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) (§11)

Binary Indexed Tree (BIT), also known as **Fenwick Tree**, is an array-based data structure used for problems involving a **fixed-size array** with two types of repeated queries:

1. 📊 **Prefix operations** — prefix sum, prefix product, prefix XOR, prefix OR (given index `i`, compute the operation over elements from `0` to `i`)
2. ✏️ **Point updates** — given an index `i` and a new value `x`, update `arr[i] = x`

> 🔑 **Key Point:** BIT works only on **fixed-size arrays** — elements are never added to or removed from the array. Only values at existing indices are updated.

### Preprocessing

| Metric | Value |
|:---|:---|
| **Preprocessing Time** | O(n log n) — built using `n` update operations, each O(log n) |
| **Auxiliary Space** | θ(n) — BIT is stored in a separate array of size `n + 1` |

> 📝 **Note:** The BIT array is of size `n + 1` (index `0` is a dummy node never accessed). This keeps the implementation simple.

### BIT vs Segment Tree

| Criteria | Binary Indexed Tree | Segment Tree |
|:---|:---|:---|
| Query Time (asymptotic) | O(log n) | O(log n) |
| Query Time (actual upper bound) | **log n** | **4 log n** (up to 4 node visits per level) |
| Update Time | O(log n) | O(log n) |
| Auxiliary Space | O(n) — array of size `n + 1` | O(4n) — array of size `4n` |
| Primary Query Type | Prefix queries | Range queries (takes two indices `i`, `j`) |
| Range Sum Queries | Yes — convert using `getSum(j) - getSum(i-1)` | Yes — directly supported |
| Range Min / Max Queries | ❌️ Not supported | ✅ Supported |
| Implementation Complexity | Simpler 🔧 | More involved |

<img src="img/bit_vs_segment_tree.png" alt="BIT vs Segment Tree — complexity and capability comparison" width="700">

### Converting Prefix Queries to Range Queries

BIT natively supports prefix queries (`getSum(0..i)`), but range sum queries can be derived:

```
getSum(i, j) = getSum(0..j) - getSum(0..i-1)
```

> ⚠️ **Warning:** BIT **cannot** be used for range minimum or range maximum queries. These cannot be decomposed into prefix operations. Use a Segment Tree for such problems.

### When to Use BIT vs Segment Tree

```mermaid
flowchart TD
    A["Fixed-size array with<br/>multiple queries?"] -->|Yes| B{"Query type?"}
    B -->|"Prefix sum / XOR / OR\n+ point update"| C{"Need minimal\nspace & time?"}
    B -->|"Range min / max"| D["Use Segment Tree"]
    B -->|"Range sum + update"| E{"Can convert to\nprefix queries?"}
    C -->|Yes| F["Use BIT ✅"]
    C -->|No| G["Either works"]
    E -->|"Yes: getSum(j) − getSum(i−1)"| F
    E -->|No| D

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff

    class A purple
    class B cyan
    class C orange
    class D red
    class E cyan
    class F green
    class G orange
```

> 💡 **Tip:** If BIT **can** be applied to a problem, it is generally the better choice over Segment Tree — it uses less space, requires less code, and has smaller constant factors despite identical asymptotic complexity.

---

<a id="6-bit-vs-other-approaches--problem-analysis"></a>
## 6. BIT vs Other Approaches — Problem Analysis ⚡

### Problem Statement

Given an array of **fixed size**, handle multiple queries of two types:

1. **`getSum(i)`** — return the sum of elements from index `0` to `i`
2. **`update(i, x)`** — update the element at index `i` to value `x`

### Example Walkthrough

**Initial array:**

| Index | 0 | 1 | 2 | 3 | 4 |
|:---|:---|:---|:---|:---|:---|
| Value | 10 | 20 | 30 | 40 | 50 |

**Query execution (dry-run):**

| Query | Operation | Result / Effect |
|:---|:---|:---|
| `getSum(2)` | Sum of `arr[0..2]` = 10 + 20 + 30 | **60** |
| `getSum(4)` | Sum of `arr[0..4]` = 10 + 20 + 30 + 40 + 50 | **150** |
| `update(3, 45)` | Set `arr[3] = 45` | Array becomes `[10, 20, 30, 45, 50]` |
| `getSum(4)` | Sum of `arr[0..4]` = 10 + 20 + 30 + 45 + 50 | **155** |

### Four Methods Comparison

| Method | `getSum` Time | `update` Time | Auxiliary Space | Notes |
|:---|:---|:---|:---|:---|
| **Method 1** — Naive | O(n) | O(1) | O(1) | Linear scan for sum |
| **Method 2** — Prefix Sum | O(1) | O(n) | O(n) | Must update all suffix entries |
| **Method 3** — Segment Tree | O(log n) | O(log n) | O(4n) | Up to 4 log n work for getSum |
| **Method 4** — BIT | O(log n) | O(log n) | O(n) | At most log n work for getSum |

> 🔑 **Key Point:** If one operation is O(n) and you have a good mix of both operations (e.g., `x/4` getSum + `3x/4` update queries), the **average** time per query is still **O(n)**. Both Method 1 and Method 2 degrade to linear time on average.

### Why BIT over Segment Tree

| Factor | BIT Advantage |
|:---|:---|
| Upper bound on `getSum` | log n vs 4 log n |
| Space | `n + 1` vs `4n` |
| Implementation | Shorter, simpler code 🔧 |
| Applicability | Only for prefix-convertible queries |

---

<a id="7-binary-indexed-tree--theoretical-foundation"></a>
## 7. Binary Indexed Tree — Theoretical Foundation ⚡

### Core Idea: Powers of 2 Decomposition

> 🔑 **Key Point:** Every positive integer can be expressed as a **sum of distinct powers of 2**. This is simply the binary representation of the number.

**Examples:**

| Number | Powers of 2 | Binary |
|:---|:---|:---|
| 14 | 2³ + 2² + 2¹ = 8 + 4 + 2 | `1110` |
| 10 | 2³ + 2¹ = 8 + 2 | `1010` |
| 5 | 2² + 2⁰ = 4 + 1 | `101` |
| 13 | 2³ + 2² + 2⁰ = 8 + 4 + 1 | `1101` |

### How This Applies to Prefix Sum

To compute `getSum(0..i)`, we need the sum of `i + 1` elements. We decompose `i + 1` into powers of 2 and sum the corresponding BIT values.

**Example:** `getSum(0..13)` — total 14 elements, and 14 = 8 + 4 + 2

| Range | Size | Corresponds to |
|:---|:---|:---|
| `arr[0..7]` | 8 = 2³ | Sum stored in BIT |
| `arr[8..11]` | 4 = 2² | Sum stored in BIT |
| `arr[12..13]` | 2 = 2¹ | Sum stored in BIT |

<img src="img/bit_powers_of_2_decomposition.png" alt="BIT powers of 2 decomposition — prefix sum via lowbit" width="700">

> 🔑 **Key Point:** The number of terms in the decomposition equals the number of **set bits** in the binary representation, which is always **≤ log n**. This guarantees O(log n) query time.

### BIT Array Structure

For an array of size `n`, the BIT array has size `n + 1`:
- **Index 0** is a **dummy node** (never accessed)
- **Indices 1 to n** store prefix range sums where each range size is a power of 2

### Detailed Example: Array of Size 10

**Original array:**

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| Value | 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 | 100 |

**BIT node range table:**

| BIT Index | Range | Range Size | Stored Value |
|:---|:---|:---|:---|
| 1 | `arr[0..0]` | 1 | 10 |
| 2 | `arr[0..1]` | 2 | 30 |
| 3 | `arr[2..2]` | 1 | 30 |
| 4 | `arr[0..3]` | 4 | 100 |
| 5 | `arr[4..4]` | 1 | 50 |
| 6 | `arr[4..5]` | 2 | 110 |
| 7 | `arr[6..6]` | 1 | 70 |
| 8 | `arr[0..7]` | 8 | 360 |
| 9 | `arr[8..8]` | 1 | 90 |
| 10 | `arr[8..9]` | 2 | 190 |

> 📝 **Note:** Range sizes are always powers of 2: {1, 2, 4, 8}. The BIT index `0` is a dummy root with value 0 and is never accessed.

### BIT Tree Structure (ASCII Art)

```
                              0 (dummy root)
         _____________________|______________________________
        |           |                    |                   |
      1[0-0]      2[0-1]               4[0-3]              8[0-7]
        10          30           ________|________        ___|______
                    |           |                 |      |          |
                  3[2-2]      5[4-4]            6[4-5] 9[8-8]     10[8-9]
                    30          50               110     90        190
                                                  |
                                                7[6-6]
                                                  70

    Legend: index[range] = stored value
```

<img src="img/bit_tree_structure.png" alt="BIT getSum tree for n=10 — range and value per index, getSum(6) path 7→6→4" width="700">

### Query Example: `getSum(0..5)`

Sum of first 6 elements. Decompose 6 into powers of 2: **6 = 4 + 2** (i.e., 2² + 2¹).

| Component | Range | BIT Index | Value |
|:---|:---|:---|:---|
| 2² = 4 | `arr[0..3]` | `BIT[4]` | 100 |
| 2¹ = 2 | `arr[4..5]` | `BIT[6]` | 110 |
| **Total** | | | **210** |

> 💡 **Tip:** In actual implementation, the BIT array is initialized to all zeros, then each element is inserted using the `update` operation. This avoids manual range computation.

---

<a id="8-bit--getsum-prefix-sum-query-implementation"></a>
## 8. BIT — getSum (Prefix Sum Query) Implementation 🔥

> 🔗 **Practice:** [LC 303 — Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) (§10)

The `getSum(i)` function computes the prefix sum from index `0` to index `i` by traversing the BIT from a given node upward to the root using a bit-manipulation trick.

### Finding the Parent — Turn Off the Last Set Bit

```
parent = i - (i & -i)
```

> 🔑 **Key Point:** The expression `i & -i` isolates the **last set bit** of `i`. Subtracting it from `i` turns off that bit, giving the parent index.

### How `i & -i` Works — Two's Complement

**Detailed Example:** `i = 9`

```
Step 1: Binary of 9          →  1 0 0 1
Step 2: One's complement     →  0 1 1 0
Step 3: Add 1 (Two's comp)   →  0 1 1 1   (this is -9 in storage)
Step 4: 9 & -9               →  1 0 0 1
                              &  0 1 1 1
                              ─────────
                                 0 0 0 1   (last set bit = 1)
Step 5: parent = 9 - 1 = 8
```

### getSum Algorithm

1. Convert to 1-based index: `i = i + 1`
2. Initialize `result = 0`
3. While `i > 0`:
   - Add `BIT[i]` to `result`
   - Move to parent: `i = i - (i & -i)`
4. Return `result`

### Dry-Run: `getSum(6)` on array `[10, 20, 30, 40, 50, 60, 70, 80, 90]`

Convert to 1-based: `i = 6 + 1 = 7`

| Iteration | `i` (decimal) | `i` (binary) | `BIT[i]` | `result` so far | `i & -i` | Next `i` |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 7 | `0111` | 70 | 70 | 1 | 7 - 1 = **6** |
| 2 | 6 | `0110` | 110 | 180 | 2 | 6 - 2 = **4** |
| 3 | 4 | `0100` | 100 | 280 | 4 | 4 - 4 = **0** |
| — | 0 | `0000` | — | — | — | Loop ends |

**Result: 280** ✅

<img src="img/bit_getsum_path.png" alt="BIT getSum — path using i -= (i & -i) lowbit traversal" width="700">

> 💡 **Tip:** The number of loop iterations equals the **number of set bits** in the 1-based index. Index `7` = `0111` has 3 set bits → 3 iterations.

### Iteration Count = Number of Set Bits

| Index (1-based) | Binary | Set Bits | Iterations |
|:---:|:---:|:---:|:---:|
| 7 | `0111` | 3 | 3 |
| 9 | `1001` | 2 | 2 |
| 15 | `1111` | 4 | 4 |
| 8 | `1000` | 1 | 1 |

> 🔑 **Key Point:** The worst case is when all bits are set (e.g., `i = 15 = 1111`), giving `log n` iterations. The best case is a pure power of two (e.g., `i = 8 = 1000`), giving just **1 iteration**.

### Complete Java Implementation

```java
public class Test {
    static int[] BIT;
    static int n;

    static void constructBIT(int[] arr) {
        n = arr.length;
        BIT = new int[n + 1]; // 1-based indexing
        for (int i = 0; i < n; i++) {
            updateBIT(i, arr[i]);
        }
    }

    static void updateBIT(int idx, int val) {
        int i = idx + 1;
        while (i <= n) {
            BIT[i] += val;
            i += (i & -i);
        }
    }

    static int getSum(int idx) {
        int i = idx + 1;
        int result = 0;
        while (i > 0) {
            result += BIT[i];
            i -= (i & -i);
        }
        return result;
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40, 50, 60, 70, 80, 90};
        constructBIT(arr);

        System.out.println("Sum of [0..6]: " + getSum(6)); // 280
        System.out.println("Sum of [0..4]: " + getSum(4)); // 150

        // Range sum from index 2 to 5: getSum(5) - getSum(1)
        System.out.println("Sum of [2..5]: " + (getSum(5) - getSum(1))); // 200
    }
}
```

**⚡ Time Complexity:** O(log n) per `getSum` query | O(n log n) for BIT construction  
**💾 Auxiliary Space:** O(n) for the BIT array

> 📝 **Note:** To compute a **range sum** from index `i` to `j`, use `getSum(j) - getSum(i - 1)`. This avoids the need for a separate range query function.

---

<a id="9-bit--update-operation-implementation"></a>
## 9. BIT — Update Operation Implementation 🔥

> 🔗 **Practice:** [LC 307 — Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) (§11)

The `update` operation modifies a value in the original array and propagates the change to all affected nodes in the BIT. While `getSum` traverses **upward** (child → parent), `update` traverses in the **opposite direction**.

### Key Insight — Add the Last Set Bit

```
next = i + (i & -i)
```

> 🔑 **Key Point:** `getSum` **subtracts** the last set bit to move to the parent. `update` **adds** the last set bit to move to the next affected node. These are **opposite** operations.

| Operation | Direction | Formula |
|:---|:---:|:---|
| `getSum` | Toward root (smaller indices) | `i = i - (i & -i)` |
| `update` | Away from root (larger indices) | `i = i + (i & -i)` |

### Update Algorithm

1. Compute `diff = new_value - arr[index]`
2. Update the original array: `arr[index] = new_value`
3. Convert to 1-based: `i = index + 1`
4. While `i <= n`: `BIT[i] += diff`, then `i = i + (i & -i)`

### Dry-Run: Update Index 2 to 35

Array: `[10, 20, 30, 40, 50]`, update `arr[2]` from `30` to `35` → `diff = 5`

| Iteration | `i` (decimal) | `i` (binary) | Action | BIT Change | `i & -i` | Next `i` |
|:---:|:---:|:---:|:---|:---|:---:|:---:|
| 1 | 3 | `0011` | `BIT[3] += 5` | 30 → 35 | 1 | 3 + 1 = **4** |
| 2 | 4 | `0100` | `BIT[4] += 5` | 100 → 105 | 4 | 4 + 4 = **8** |
| — | 8 | `1000` | — | — | — | 8 > n=5, stop |

### Dry-Run: Update Index 4 to 55

Array: `[10, 20, 35, 40, 50]`, update `arr[4]` from `50` to `55` → `diff = 5`

| Iteration | `i` (decimal) | `i` (binary) | Action | BIT Change | `i & -i` | Next `i` |
|:---:|:---:|:---:|:---|:---|:---:|:---:|
| 1 | 5 | `0101` | `BIT[5] += 5` | 50 → 55 | 1 | 5 + 1 = **6** |
| — | 6 | `0110` | — | — | — | 6 > n=5, stop |

### Complete Java Implementation — Full BIT Class

```java
public class Test {
    static int[] BIT;
    static int[] arr;
    static int n;

    static void constructBIT(int[] input) {
        n = input.length;
        arr = new int[n];
        BIT = new int[n + 1];

        for (int i = 0; i < n; i++) {
            arr[i] = 0;
        }
        for (int i = 0; i < n; i++) {
            update(i, input[i]);
        }
    }

    static void update(int index, int newVal) {
        int diff = newVal - arr[index];
        arr[index] = newVal;

        int i = index + 1;
        while (i <= n) {
            BIT[i] += diff;
            i += (i & -i);
        }
    }

    static int getSum(int idx) {
        int i = idx + 1;
        int result = 0;
        while (i > 0) {
            result += BIT[i];
            i -= (i & -i);
        }
        return result;
    }

    static int rangeSum(int l, int r) {
        if (l == 0) return getSum(r);
        return getSum(r) - getSum(l - 1);
    }

    public static void main(String[] args) {
        int[] input = {10, 20, 30, 40, 50, 60, 70, 80, 90};
        constructBIT(input);

        System.out.println("Prefix sum [0..4]: " + getSum(4));      // 150
        System.out.println("Prefix sum [0..8]: " + getSum(8));      // 450
        System.out.println("Range sum  [2..5]: " + rangeSum(2, 5)); // 200

        update(2, 35);  // arr[2]: 30 → 35
        update(4, 55);  // arr[4]: 50 → 55

        System.out.println("Prefix sum [0..4]: " + getSum(4));      // 160
        System.out.println("Range sum  [2..5]: " + rangeSum(2, 5)); // 210
    }
}
```

**⚡ Time Complexity:** O(log n) per `update` | O(log n) per `getSum` | O(n log n) for construction  
**💾 Auxiliary Space:** O(n) for the BIT array

### Segment Tree vs Binary Indexed Tree — Complete Comparison

| Feature | Segment Tree | Binary Indexed Tree (BIT) |
|:---|:---:|:---:|
| Time (query) | O(log n) | O(log n) |
| Time (update) | O(log n) | O(log n) |
| Space | O(4n) | O(n) |
| Construction | θ(n) | O(n log n) |
| Range sum query | Direct | Via prefix: `getSum(j) - getSum(i-1)` |
| Range min/max | ✅ Supported | ❌️ Not supported |
| Implementation | Complex (~40 lines) | Simple (~20 lines) |
| Preferred when | Range min/max needed, or arbitrary range queries | Prefix-based operations (sum, XOR, etc.) |

> ⚠️ **Warning:** BIT **cannot** handle range minimum/maximum queries. If your problem requires min/max over arbitrary ranges, use a Segment Tree instead.

> 🔑 **Key Point:** When the problem only involves **prefix sums and point updates**, always prefer BIT over Segment Tree — it uses **4x less memory**, requires **half the code**, and has smaller constant factors despite identical asymptotic complexity.

---

# 🟢 Basic Range Queries

---

<a id="10-range-sum-query---immutable"></a>
## 10. Range Sum Query - Immutable 🔥

**🎯 Problem:** [LeetCode 303 — Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) · **Related:** [LeetCode 304 — Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable/)

📖 **Problem Statement:** Given an integer array `nums`, handle multiple queries of the following type: calculate the sum of the elements of `nums` between indices `left` and `right` inclusive.

**Examples:**
- **Input:** `nums = [-2, 0, 3, -5, 2, -1]`, `sumRange(0, 2)`
  **Output:** `1`
- **Input:** `nums = [-2, 0, 3, -5, 2, -1]`, `sumRange(2, 5)`
  **Output:** `-1`

> 🔑 **Key Insight:** Precompute a prefix sum array so that `sumRange(l, r) = prefix[r+1] - prefix[l]`. This is the foundational concept before moving to BIT/Segment Tree — understand when simple prefix sums suffice (no updates).

**Algorithm:**
1. Build a prefix sum array where `prefix[i+1] = prefix[i] + nums[i]`
2. Answer each range query as `prefix[right+1] - prefix[left]` in O(1)

```java
public class Test {
    static int[] prefix;

    static void buildPrefix(int[] nums) {
        int n = nums.length;
        prefix = new int[n + 1];
        for (int i = 0; i < n; i++) {
            prefix[i + 1] = prefix[i] + nums[i];
        }
    }

    static int sumRange(int left, int right) {
        return prefix[right + 1] - prefix[left];
    }

    public static void main(String[] args) {
        int[] nums = {-2, 0, 3, -5, 2, -1};
        buildPrefix(nums);
        System.out.println(sumRange(0, 2)); // 1
        System.out.println(sumRange(2, 5)); // -1
        System.out.println(sumRange(0, 5)); // -3
    }
}
```

**⚡ Time Complexity:** O(n) build, O(1) per query    
**💾 Space Complexity:** O(n) for the prefix array

---

<a id="11-range-sum-query---mutable"></a>
## 11. Range Sum Query - Mutable 🔥🔥

**🎯 Problem:** [LeetCode 307 — Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) · **Related:** [GFG — Binary Indexed Tree](https://www.geeksforgeeks.org/binary-indexed-tree-or-fenwick-tree-2/)

📖 **Problem Statement:** Given an integer array `nums`, implement a class that supports: `update(index, val)` — update the element at `index` to `val`, and `sumRange(left, right)` — return the sum of elements between `left` and `right` inclusive.

**Examples:**
- **Input:** `nums = [1, 3, 5]`, `sumRange(0, 2)`, `update(1, 2)`, `sumRange(0, 2)`
  **Output:** `9, null, 8`

> 🔑 **Key Insight:** This is THE classic problem that motivates both BIT and Segment Tree. A prefix sum array can't handle updates efficiently. BIT gives O(log n) for both operations using `i & (-i)` to determine parent/child relationships.

#### 🔍 Dry Run — BIT Construction for `[1, 3, 5]`

| Step | Action | BIT[1] | BIT[2] | BIT[3] | BIT[4] |
|:---:|:---|:---:|:---:|:---:|:---:|
| 1 | Insert 1 at index 0 | 1 | 1 | 0 | 1 |
| 2 | Insert 3 at index 1 | 1 | 4 | 0 | 4 |
| 3 | Insert 5 at index 2 | 1 | 4 | 5 | 9 |

**Algorithm:**
1. Build the BIT by inserting each element via `update` — propagate the value up through BIT parent indices using `i += i & (-i)`
2. **Update:** Compute `delta = newVal - oldVal`, then propagate delta upward through all responsible BIT nodes
3. **Query:** Compute prefix sum by accumulating values downward through BIT nodes using `i -= i & (-i)`; range sum uses `query(right) - query(left - 1)`

```java
public class Test {
    static int[] bit;
    static int[] nums;
    static int n;

    static void buildBIT(int[] arr) {
        n = arr.length;
        nums = new int[n];
        bit = new int[n + 1];
        for (int i = 0; i < n; i++) {
            update(i, arr[i]);
        }
    }

    static void update(int idx, int val) {
        int delta = val - nums[idx];
        nums[idx] = val;
        idx++;
        while (idx <= n) {
            bit[idx] += delta;
            idx += idx & (-idx);
        }
    }

    static int query(int idx) {
        int sum = 0;
        idx++;
        while (idx > 0) {
            sum += bit[idx];
            idx -= idx & (-idx);
        }
        return sum;
    }

    static int sumRange(int left, int right) {
        return left == 0 ? query(right) : query(right) - query(left - 1);
    }

    public static void main(String[] args) {
        int[] arr = {1, 3, 5};
        buildBIT(arr);
        System.out.println(sumRange(0, 2)); // 9
        update(1, 2);
        System.out.println(sumRange(0, 2)); // 8
    }
}
```

**⚡ Time Complexity:** O(n log n) build, O(log n) per update/query    
**💾 Space Complexity:** O(n) for the BIT array

<details>
<summary><b>💡 Insight: Why BIT beats Segment Tree for LC 307 specifically</b></summary>

Both BIT and Segment Tree pass LC 307, but BIT is the cleaner signal in an interview:

| Factor | BIT | Segment Tree |
|:---|:---|:---|
| `getSum` node visits | at most `log n` | up to `4 log n` |
| Memory | `n + 1` | `4n` |
| Code size | ~15 lines | ~35 lines |

**Rule of thumb:** If the problem only needs prefix sums + point updates, always use BIT. Only switch to Segment Tree when you need range min/max, or range updates requiring lazy propagation (§13.1). Demonstrating this decision in an interview signals pattern-level thinking, not just problem-solving.

---

</details>
<br/>

---

<a id="12-range-sum-query-2d---mutable"></a>
## 12. Range Sum Query 2D - Mutable ⚡

**🎯 Problem:** [LeetCode 308 — Range Sum Query 2D - Mutable](https://leetcode.com/problems/range-sum-query-2d-mutable/) · **Related:** [LeetCode 304 — Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable/)

📖 **Problem Statement:** Given a 2D matrix, support `update(row, col, val)` and `sumRegion(row1, col1, row2, col2)` — return the sum of elements inside the rectangle.

**Examples:**
- **Input:** `matrix = [[3,0,1,4,2],[5,6,3,2,1],[1,2,0,1,5],[4,1,0,1,7],[1,0,3,0,5]]`, `sumRegion(2,1,4,3)`
  **Output:** `8`

> 🔑 **Key Insight:** Extend 1D BIT to 2D by nesting BITs — for each row index in the BIT, maintain a BIT over columns. Use inclusion-exclusion: `sum(r2,c2) - sum(r1-1,c2) - sum(r2,c1-1) + sum(r1-1,c1-1)`.

**Algorithm:**
1. Build a 2D BIT array by inserting each matrix element — propagate through both row and column BIT parent indices
2. **Update:** Compute delta, then propagate through nested BIT loops: outer loop over rows (`i += i & (-i)`), inner loop over columns (`j += j & (-j)`)
3. **Query:** Use 2D prefix sum with inclusion-exclusion: `sum(r2,c2) - sum(r1-1,c2) - sum(r2,c1-1) + sum(r1-1,c1-1)`

```java
public class Test {
    static int[][] bit;
    static int[][] matrix;
    static int rows, cols;

    static void build(int[][] mat) {
        rows = mat.length;
        cols = mat[0].length;
        bit = new int[rows + 1][cols + 1];
        matrix = new int[rows][cols];
        for (int i = 0; i < rows; i++)
            for (int j = 0; j < cols; j++)
                update(i, j, mat[i][j]);
    }

    static void update(int row, int col, int val) {
        int delta = val - matrix[row][col];
        matrix[row][col] = val;
        for (int i = row + 1; i <= rows; i += i & (-i))
            for (int j = col + 1; j <= cols; j += j & (-j))
                bit[i][j] += delta;
    }

    static int query(int row, int col) {
        int sum = 0;
        for (int i = row + 1; i > 0; i -= i & (-i))
            for (int j = col + 1; j > 0; j -= j & (-j))
                sum += bit[i][j];
        return sum;
    }

    static int sumRegion(int r1, int c1, int r2, int c2) {
        int total = query(r2, c2);
        if (r1 > 0) total -= query(r1 - 1, c2);
        if (c1 > 0) total -= query(r2, c1 - 1);
        if (r1 > 0 && c1 > 0) total += query(r1 - 1, c1 - 1);
        return total;
    }

    public static void main(String[] args) {
        int[][] mat = {
            {3, 0, 1, 4, 2}, {5, 6, 3, 2, 1},
            {1, 2, 0, 1, 5}, {4, 1, 0, 1, 7}, {1, 0, 3, 0, 5}
        };
        build(mat);
        System.out.println(sumRegion(2, 1, 4, 3)); // 8
        update(3, 2, 2);
        System.out.println(sumRegion(2, 1, 4, 3)); // 10
    }
}
```

**⚡ Time Complexity:** O(log(m) * log(n)) per update/query    
**💾 Space Complexity:** O(m * n) for the 2D BIT

---

# 🔵 Segment Tree Applications

---

<a id="13-range-minimum-query-segment-tree"></a>
## 13. Range Minimum Query (Segment Tree) 🔥

**🎯 Problem:** [GFG — Range Minimum Query](https://www.geeksforgeeks.org/problems/range-minimum-query/1) · **Related:** [LeetCode 2286 — Booking Concert Tickets in Groups](https://leetcode.com/problems/booking-concert-tickets-in-groups/)

📖 **Problem Statement:** Given an array and multiple queries `(l, r)`, find the minimum element in range `[l, r]` with point update support.

**Examples:**
- **Input:** `arr = [1, 3, 2, 7, 9, 11]`, `query(0, 4)` → **Output:** `1`
- **Input:** `arr = [1, 3, 2, 7, 9, 11]`, `query(2, 5)` → **Output:** `2`

> 🔑 **Key Insight:** Build a segment tree where each node stores the minimum of its range. Replace sum with `Math.min` — this is the template for ALL segment tree range queries.

**Algorithm:**
1. **Build:** Recursively construct a segment tree where each leaf holds an array element and each internal node stores the minimum of its two children
2. **Query:** Recurse through the tree — return `MAX_VALUE` for no-overlap, return the node's value for total overlap, and take `min` of both children for partial overlap
3. **Update:** Descend to the target leaf, set the new value, then propagate the minimum back up through all ancestors

```java
public class Test {
    static int[] tree;

    static void build(int[] arr, int node, int start, int end) {
        if (start == end) { tree[node] = arr[start]; return; }
        int mid = (start + end) / 2;
        build(arr, 2 * node + 1, start, mid);
        build(arr, 2 * node + 2, mid + 1, end);
        tree[node] = Math.min(tree[2 * node + 1], tree[2 * node + 2]);
    }

    static int query(int node, int start, int end, int l, int r) {
        if (r < start || end < l) return Integer.MAX_VALUE;
        if (l <= start && end <= r) return tree[node];
        int mid = (start + end) / 2;
        return Math.min(query(2 * node + 1, start, mid, l, r),
                        query(2 * node + 2, mid + 1, end, l, r));
    }

    static void update(int node, int start, int end, int idx, int val) {
        if (start == end) { tree[node] = val; return; }
        int mid = (start + end) / 2;
        if (idx <= mid) update(2 * node + 1, start, mid, idx, val);
        else update(2 * node + 2, mid + 1, end, idx, val);
        tree[node] = Math.min(tree[2 * node + 1], tree[2 * node + 2]);
    }

    public static void main(String[] args) {
        int[] arr = {1, 3, 2, 7, 9, 11};
        int n = arr.length;
        tree = new int[4 * n];
        build(arr, 0, 0, n - 1);
        System.out.println(query(0, 0, n - 1, 0, 4)); // 1
        System.out.println(query(0, 0, n - 1, 2, 5)); // 2
        update(0, 0, n - 1, 0, 10);
        System.out.println(query(0, 0, n - 1, 0, 4)); // 2
    }
}
```

**⚡ Time Complexity:** O(n) build, O(log n) per query/update    
**💾 Space Complexity:** O(n) for the segment tree

---

<a id="13-1-lazy-propagation"></a>
## 13.1 Lazy Propagation — Range Update + Range Query 🔥🔥

> 🔗 **Applied in:** [§23 Falling Squares](#23-falling-squares) (range max + lazy) · **Pattern:** Range update → Range query in O(log n)

📖 **Core Problem:** Support two operations on an array efficiently:
1. **Range update** `update(l, r, val)` — add `val` to every element in `[l, r]`
2. **Range query** `query(l, r)` — return the sum of elements in `[l, r]`

A standard Segment Tree handles **point updates** in O(log n). For **range updates**, applying the change to every leaf takes O(n) per call. Lazy Propagation defers range updates — store the pending change in a `lazy[]` array and push it down to children only when those children are actually visited.

> 🔑 **Key Insight:** "Lazy" means: mark a node with a pending value and propagate it downward only when you must recurse into that node's children. This guarantees every operation stays O(log n).

### The Problem with Naive Range Updates

With a standard Segment Tree, `update(l, r, val)` visits every leaf in `[l, r]`:
- **Best case:** `[l, r]` = full range → 1 node → O(1)
- **Worst case:** `[l, r]` = n leaves → O(n) per call

With Lazy Propagation: always O(log n), regardless of range size.

### Data Structures

Two parallel arrays of size `4n`:
- `tree[node]` — actual sum of the node's range (kept up-to-date)
- `lazy[node]` — pending increment that must be applied to ALL elements in this node's range before recursing into children

### Three Cases (same as point-update, with pushDown added)

| Case | Condition | Action |
|:---|:---|:---|
| **No overlap** | `r < ss OR se < l` | Return immediately |
| **Complete overlap** | `l <= ss AND se <= r` | Apply to node: `tree[node] += val × (se−ss+1)`, store in `lazy[node]` |
| **Partial overlap** | Otherwise | **pushDown first**, then recurse both children, recompute `tree[node]` |

### pushDown Operation

Before recursing into children, flush the parent's pending lazy value:

```java
static void pushDown(int node, int ss, int se) {
    if (lazy[node] != 0) {
        int mid = (ss + se) / 2;
        // left child covers (mid - ss + 1) elements
        tree[2*node+1] += lazy[node] * (mid - ss + 1);
        lazy[2*node+1] += lazy[node];
        // right child covers (se - mid) elements
        tree[2*node+2] += lazy[node] * (se - mid);
        lazy[2*node+2] += lazy[node];
        lazy[node] = 0;
    }
}
```

> ⚠️ **Warning:** `tree[node]` stores the **total sum** of its range. When adding `val` to a range of size `k`, increment `tree[node]` by `val × k`. Do not add `val` directly.

### Dry-Run: `update(1, 3, 5)` on `[10, 20, 30, 40, 50]`

Initial tree (root = sum of all):
```
                [150]
               (0 - 4)
             /          \
         [60]            [90]
        (0 - 2)         (3 - 4)
       /       \        /      \
   [10]       [50]  [40]      [50]
  (0-0)      (1-2) (3-3)     (4-4)
             /    \
           [20]  [30]
          (1-1) (2-2)
```

**Step-by-step `update(node=0, ss=0, se=4, l=1, r=3, val=5)`:**

| Node Range | Overlap with `[1,3]` | Action |
|:---:|:---|:---|
| 0-4 | Partial | `lazy[0-4]=0` → no pushDown needed; recurse both children |
| 0-2 | Partial | `lazy[0-2]=0` → no pushDown needed; recurse both children |
| 0-0 | None (`0 < l=1`) | Return immediately |
| 1-2 | **Complete** | `tree[1-2] += 5×2=10` → **60**; `lazy[1-2] = 5` |
| 3-4 | Partial | `lazy[3-4]=0` → no pushDown needed; recurse both children |
| 3-3 | **Complete** | `tree[3-3] += 5×1=5` → **45**; `lazy[3-3] = 5` |
| 4-4 | None (`4 > r=3`) | Return immediately |
| Back 3-4 | Merge: `tree[3-4] = 45+50` | **95** |
| Back 0-2 | Merge: `tree[0-2] = 10+60` | **70** |
| Back 0-4 | Merge: `tree[0-4] = 70+95` | **165** |

**After update — tree state:**
```
                [165]           ← 150 + (3 elements × 5)
               (0 - 4)
             /          \
         [70]            [95]
        (0 - 2)         (3 - 4)
       /       \        /      \
   [10]     [60*]   [45*]    [50]
  (0-0)    (1-2)  (3-3)    (4-4)
           lazy=5  lazy=5
```

`*` = lazy pending; leaves `[1-1]` and `[2-2]` still hold old values (20, 30) — they get corrected via pushDown on the next access to their parent.

**Query `(1, 3)` after update** — must pushDown `[1-2]` before visiting children:
- `lazy[1-2]=5` → `tree[1-1] += 5×1=5` → 25; `tree[2-2] += 5×1=5` → 35; `lazy[1-2]=0`
- `tree[3-3]=45` (leaf, no pushDown needed)
- Result: 25 + 35 + 45 = **105** ✅

### Complete Java Implementation

```java
public class Test {
    static int[] tree, lazy;

    static void build(int[] arr, int node, int ss, int se) {
        lazy[node] = 0;
        if (ss == se) { tree[node] = arr[ss]; return; }
        int mid = (ss + se) / 2;
        build(arr, 2*node+1, ss, mid);
        build(arr, 2*node+2, mid+1, se);
        tree[node] = tree[2*node+1] + tree[2*node+2];
    }

    static void pushDown(int node, int ss, int se) {
        if (lazy[node] != 0) {
            int mid = (ss + se) / 2;
            tree[2*node+1] += lazy[node] * (mid - ss + 1);
            lazy[2*node+1] += lazy[node];
            tree[2*node+2] += lazy[node] * (se - mid);
            lazy[2*node+2] += lazy[node];
            lazy[node] = 0;
        }
    }

    static void update(int node, int ss, int se, int l, int r, int val) {
        if (r < ss || se < l) return;
        if (l <= ss && se <= r) {
            tree[node] += val * (se - ss + 1);
            lazy[node] += val;
            return;
        }
        pushDown(node, ss, se);
        int mid = (ss + se) / 2;
        update(2*node+1, ss, mid, l, r, val);
        update(2*node+2, mid+1, se, l, r, val);
        tree[node] = tree[2*node+1] + tree[2*node+2];
    }

    static int query(int node, int ss, int se, int l, int r) {
        if (r < ss || se < l) return 0;
        if (l <= ss && se <= r) return tree[node];
        pushDown(node, ss, se);
        int mid = (ss + se) / 2;
        return query(2*node+1, ss, mid, l, r)
             + query(2*node+2, mid+1, se, l, r);
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40, 50};
        int n = arr.length;
        tree = new int[4*n]; lazy = new int[4*n];
        build(arr, 0, 0, n-1);

        System.out.println(query(0, 0, n-1, 1, 3)); // 90
        update(0, 0, n-1, 1, 3, 5);
        System.out.println(query(0, 0, n-1, 1, 3)); // 105
        System.out.println(query(0, 0, n-1, 0, 4)); // 165
    }
}
```

**⚡ Time Complexity:** O(log n) per range update, O(log n) per range query    
**💾 Auxiliary Space:** O(n) for `tree[]` + O(n) for `lazy[]`

### When Lazy Propagation Is Needed

| Operation Mix | Best Approach |
|:---|:---|
| Point update + Range query | Standard Segment Tree (no lazy) |
| Range update + Point query | Difference Array → O(1) update, O(n) prefix |
| **Range update + Range query** | **Lazy Propagation Segment Tree** ✅ |
| Range max update + Range max query | Lazy Propagation (replace `+=` with `Math.max`) |

> 🔑 **Key Interview Signal:** The moment a problem says "add/set a value to all elements in a range AND query sums/min/max over ranges", reach for lazy propagation. It is the **only** approach that achieves O(log n) for both operations simultaneously.

---

<a id="14-my-calendar-i"></a>
## 14. My Calendar I ⚡

**🎯 Problem:** [LeetCode 729 — My Calendar I](https://leetcode.com/problems/my-calendar-i/) · **Related:** [LeetCode 731 — My Calendar II](https://leetcode.com/problems/my-calendar-ii/)

📖 **Problem Statement:** Implement a `MyCalendar` class to store events. `book(start, end)` returns `true` if the event can be added without double booking.

**Examples:**
- **Input:** `book(10, 20)`, `book(15, 25)`, `book(20, 30)`
  **Output:** `true, false, true`

> 🔑 **Key Insight:** Use a TreeMap to store intervals. For each booking, check the floor and ceiling keys for overlap. This teaches the interval-based pattern used in scheduling problems.

**Algorithm:**
1. Store booked events in a TreeMap as `{start -> end}` pairs
2. For each new booking `(start, end)`, find the `floorKey` and `ceilingKey` of `start` in the TreeMap
3. If the floor entry's end overlaps `start`, or the ceiling entry's start is before `end`, reject the booking; otherwise insert it

```java
import java.util.TreeMap;

public class Test {
    static TreeMap<Integer, Integer> calendar;

    static void init() {
        calendar = new TreeMap<>();
    }

    static boolean book(int start, int end) {
        Integer prev = calendar.floorKey(start);
        Integer next = calendar.ceilingKey(start);
        if (prev != null && calendar.get(prev) > start) return false;
        if (next != null && next < end) return false;
        calendar.put(start, end);
        return true;
    }

    public static void main(String[] args) {
        init();
        System.out.println(book(10, 20)); // true
        System.out.println(book(15, 25)); // false
        System.out.println(book(20, 30)); // true
    }
}
```

**⚡ Time Complexity:** O(log n) per booking    
**💾 Space Complexity:** O(n)

---

<a id="15-count-of-range-sum"></a>
## 15. Count of Range Sum 💤

**🎯 Problem:** [LeetCode 327 — Count of Range Sum](https://leetcode.com/problems/count-of-range-sum/) · **Related:** [LeetCode 315 — Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/)

📖 **Problem Statement:** Given an integer array `nums` and two integers `lower` and `upper`, return the number of range sums that lie in `[lower, upper]` inclusive.

**Examples:**
- **Input:** `nums = [-2, 5, -1]`, `lower = -2`, `upper = 2`
  **Output:** `3`

> 🔑 **Key Insight:** Compute prefix sums. The range sum `S(i,j) = prefix[j+1] - prefix[i]`. Use merge sort: for each `j`, count valid `prefix[i]` in the sorted left half.

**Algorithm:**
1. Compute prefix sums so that range sum `S(i,j) = prefix[j+1] - prefix[i]`
2. Apply merge sort on the prefix array; during the merge step, for each `prefix[i]` in the left half, use two pointers to count how many `prefix[j]` in the right half satisfy `lower <= prefix[j] - prefix[i] <= upper`
3. Merge the two halves to maintain sorted order for future passes; accumulate counts recursively

```java
public class Test {
    static int lower, upper;

    static int countRangeSum(int[] nums, int lo, int up) {
        lower = lo; upper = up;
        int n = nums.length;
        long[] prefix = new long[n + 1];
        for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] + nums[i];
        return mergeSort(prefix, 0, prefix.length);
    }

    static int mergeSort(long[] sums, int lo, int hi) {
        if (hi - lo <= 1) return 0;
        int mid = (lo + hi) / 2;
        int count = mergeSort(sums, lo, mid) + mergeSort(sums, mid, hi);

        int left = mid, right = mid;
        for (int i = lo; i < mid; i++) {
            while (left < hi && sums[left] - sums[i] < lower) left++;
            while (right < hi && sums[right] - sums[i] <= upper) right++;
            count += right - left;
        }

        long[] sorted = new long[hi - lo];
        int p1 = lo, p2 = mid, idx = 0;
        while (p1 < mid && p2 < hi)
            sorted[idx++] = sums[p1] <= sums[p2] ? sums[p1++] : sums[p2++];
        while (p1 < mid) sorted[idx++] = sums[p1++];
        while (p2 < hi) sorted[idx++] = sums[p2++];
        System.arraycopy(sorted, 0, sums, lo, hi - lo);
        return count;
    }

    public static void main(String[] args) {
        System.out.println(countRangeSum(new int[]{-2, 5, -1}, -2, 2)); // 3
    }
}
```

**⚡ Time Complexity:** O(n log n)    
**💾 Space Complexity:** O(n)

---

<a id="16-my-calendar-iii"></a>
## 16. My Calendar III ⚡

**🎯 Problem:** [LeetCode 732 — My Calendar III](https://leetcode.com/problems/my-calendar-iii/) · **Related:** [LeetCode 731 — My Calendar II](https://leetcode.com/problems/my-calendar-ii/)

📖 **Problem Statement:** Return the maximum number of concurrent ongoing events after each new booking.

**Examples:**
- **Input:** `book(10,20)`, `book(50,60)`, `book(10,40)`, `book(5,15)`, `book(5,10)`, `book(25,55)`
  **Output:** `1, 1, 2, 3, 3, 3`

> 🔑 **Key Insight:** Classic sweep line with TreeMap — increment at `start`, decrement at `end`, scan for max prefix sum.

**Algorithm:**
1. For each booking, record `+1` at `start` and `-1` at `end` in a TreeMap (sweep line events)
2. After each booking, sweep through the TreeMap in sorted order, maintaining a running sum of overlapping events
3. Track and return the maximum running sum — this is the maximum number of concurrent bookings

```java
import java.util.TreeMap;

public class Test {
    static TreeMap<Integer, Integer> timeline;

    static void init() {
        timeline = new TreeMap<>();
    }

    static int book(int start, int end) {
        timeline.merge(start, 1, Integer::sum);
        timeline.merge(end, -1, Integer::sum);
        int maxBooking = 0, ongoing = 0;
        for (int val : timeline.values()) {
            ongoing += val;
            maxBooking = Math.max(maxBooking, ongoing);
        }
        return maxBooking;
    }

    public static void main(String[] args) {
        init();
        System.out.println(book(10, 20)); // 1
        System.out.println(book(50, 60)); // 1
        System.out.println(book(10, 40)); // 2
        System.out.println(book(5, 15));  // 3
        System.out.println(book(5, 10));  // 3
        System.out.println(book(25, 55)); // 3
    }
}
```

**⚡ Time Complexity:** O(n) per book call    
**💾 Space Complexity:** O(n)

---

# 🟡 BIT / Fenwick Tree Applications

---

<a id="17-count-of-smaller-numbers-after-self"></a>
## 17. Count of Smaller Numbers After Self 🔥

**🎯 Problem:** [LeetCode 315 — Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) · **Related:** [LeetCode 493 — Reverse Pairs](https://leetcode.com/problems/reverse-pairs/)

📖 **Problem Statement:** Given an integer array `nums`, return a list `counts` where `counts[i]` is the number of smaller elements to the right of `nums[i]`.

**Examples:**
- **Input:** `nums = [5, 2, 6, 1]`
  **Output:** `[2, 1, 1, 0]`

> 🔑 **Key Insight:** Traverse right to left. For each element, query the BIT for "how many smaller elements inserted so far?" then insert current element. Coordinate compression maps values to [1..n]. FAANG favorite.

#### 🔍 Dry Run

`nums = [5, 2, 6, 1]` → rank: `{1:1, 2:2, 5:3, 6:4}`

| Step (R→L) | Element | Rank | Query(rank-1) | counts[i] |
|:---:|:---:|:---:|:---:|:---:|
| i=3 | 1 | 1 | query(0) = 0 | 0 |
| i=2 | 6 | 4 | query(3) = 1 | 1 |
| i=1 | 2 | 2 | query(1) = 1 | 1 |
| i=0 | 5 | 3 | query(2) = 2 | 2 |

**Algorithm:**
1. Coordinate-compress the values by sorting and assigning ranks `1..n` to eliminate gaps
2. Traverse the array right-to-left; for each element, query the BIT for the prefix sum up to `rank - 1` — this gives the count of smaller elements already inserted (to the right)
3. Insert the current element by updating the BIT at its rank; collect results in reverse order

```java
import java.util.*;

public class Test {
    static int[] bit;
    static int bitSize;

    static void update(int idx, int delta) {
        for (; idx <= bitSize; idx += idx & (-idx)) bit[idx] += delta;
    }

    static int query(int idx) {
        int sum = 0;
        for (; idx > 0; idx -= idx & (-idx)) sum += bit[idx];
        return sum;
    }

    static List<Integer> countSmaller(int[] nums) {
        int[] sorted = nums.clone();
        Arrays.sort(sorted);
        Map<Integer, Integer> rank = new HashMap<>();
        int r = 1;
        for (int val : sorted) if (!rank.containsKey(val)) rank.put(val, r++);

        bitSize = rank.size();
        bit = new int[bitSize + 1];
        Integer[] result = new Integer[nums.length];

        for (int i = nums.length - 1; i >= 0; i--) {
            int rnk = rank.get(nums[i]);
            result[i] = query(rnk - 1);
            update(rnk, 1);
        }
        return Arrays.asList(result);
    }

    public static void main(String[] args) {
        System.out.println(countSmaller(new int[]{5, 2, 6, 1})); // [2, 1, 1, 0]
    }
}
```

**⚡ Time Complexity:** O(n log n)    
**💾 Space Complexity:** O(n)

<details>
<summary><b>🐛 Bug: Coordinate compression breaks silently with duplicates</b></summary>

A common mistake in the coordinate compression step is iterating over a sorted array without a duplicate guard:

```java
// ❌️ Wrong — each duplicate entry increments r, leaving gaps in rank assignments
for (int val : sorted) rank.put(val, r++);

// ✅ Correct — each unique value gets exactly one rank
for (int val : sorted) if (!rank.containsKey(val)) rank.put(val, r++);
```

Without the `containsKey` guard, duplicate values still overwrite each other in the map (HashMap `put` is idempotent on the key), but `r` keeps incrementing. This creates rank gaps: if `5` appears twice and is assigned ranks 3 and 4, then `query(rank[5] - 1) = query(3)` counts elements with rank ≤ 3 but misses elements with rank 3 itself. The result is a silently wrong count with no runtime error. Always guard the loop.

---

</details>
<br/>

---

<a id="18-global-and-local-inversions"></a>
## 18. Global and Local Inversions ⚡

**🎯 Problem:** [LeetCode 775 — Global and Local Inversions](https://leetcode.com/problems/global-and-local-inversions/) · **Related:** [GFG — Count Inversions](https://www.geeksforgeeks.org/problems/inversion-of-array-1587115620/1)

📖 **Problem Statement:** Given a permutation `nums` of `[0, 1, ..., n-1]`, return `true` if global inversions equals local inversions.

**Examples:**
- **Input:** `nums = [1, 0, 2]` → **Output:** `true`
- **Input:** `nums = [1, 2, 0]` → **Output:** `false`

> 🔑 **Key Insight:** Every local inversion is a global inversion. The question reduces to: "Is any element more than 1 position from its sorted position?" Check `|nums[i] - i| > 1`.

**Algorithm:**
1. Iterate through the array and check if any element is displaced by more than 1 position from its sorted position (`|nums[i] - i| > 1`)
2. If any element is displaced by more than 1, return `false` (a non-local global inversion exists); otherwise return `true`

```java
public class Test {
    static boolean isIdealPermutation(int[] nums) {
        for (int i = 0; i < nums.length; i++) {
            if (Math.abs(nums[i] - i) > 1) return false;
        }
        return true;
    }

    public static void main(String[] args) {
        System.out.println(isIdealPermutation(new int[]{1, 0, 2}));  // true
        System.out.println(isIdealPermutation(new int[]{1, 2, 0}));  // false
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Space Complexity:** O(1)

---

<a id="19-count-inversions-gfg"></a>
## 19. Count Inversions (GFG) 🔥

**🎯 Problem:** [GFG — Count Inversions](https://www.geeksforgeeks.org/problems/inversion-of-array-1587115620/1) · **Related:** [LeetCode 315 — Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/)

📖 **Problem Statement:** Given an array, find the inversion count (`arr[i] > arr[j]` where `i < j`).

**Examples:**
- **Input:** `arr = [2, 4, 1, 3, 5]` → **Output:** `3`
- **Input:** `arr = [5, 4, 3, 2, 1]` → **Output:** `10`

> 🔑 **Key Insight:** Classic BIT problem for Indian tech interviews. Traverse right to left — query BIT for smaller elements already inserted, then insert current. Also solvable via merge sort.

**Algorithm:**
1. Coordinate-compress the array values into ranks `1..n`
2. Traverse right-to-left; for each element, query the BIT for prefix sum up to `rank - 1` to count how many smaller elements have already been inserted (these form inversions)
3. Insert the current element by incrementing its rank in the BIT; accumulate the total inversion count

```java
import java.util.*;

public class Test {
    static int[] bit;

    static void update(int idx, int n) {
        for (; idx <= n; idx += idx & (-idx)) bit[idx]++;
    }

    static int query(int idx) {
        int sum = 0;
        for (; idx > 0; idx -= idx & (-idx)) sum += bit[idx];
        return sum;
    }

    static long countInversions(int[] arr) {
        int n = arr.length;
        int[] sorted = arr.clone();
        Arrays.sort(sorted);
        Map<Integer, Integer> rank = new HashMap<>();
        int r = 1;
        for (int val : sorted) if (!rank.containsKey(val)) rank.put(val, r++);

        int maxRank = rank.size();
        bit = new int[maxRank + 1];
        long inversions = 0;

        for (int i = n - 1; i >= 0; i--) {
            int rnk = rank.get(arr[i]);
            inversions += query(rnk - 1);
            update(rnk, maxRank);
        }
        return inversions;
    }

    public static void main(String[] args) {
        System.out.println(countInversions(new int[]{2, 4, 1, 3, 5})); // 3
        System.out.println(countInversions(new int[]{5, 4, 3, 2, 1})); // 10
    }
}
```

**⚡ Time Complexity:** O(n log n)    
**💾 Space Complexity:** O(n)

<details>
<summary><b>💡 Insight: Merge Sort vs BIT — which approach to show in interviews</b></summary>

Both are O(n log n) but signal different things to the interviewer:

| Approach | Code complexity | When to use |
|:---|:---|:---|
| **Merge Sort** | No coordinate compression, ~20 lines | Problem says "count inversions" in isolation — merge sort is the textbook answer |
| **BIT + coordinate compression** | ~30 lines, extra setup | Interviewer asks for a Fenwick/BIT solution, or the problem is a step toward LC 315 / LC 493 |

**The transferable pattern:** The right-to-left BIT approach used here is identical to LC 315 (Count of Smaller Numbers After Self, §17) and LC 1649 (Create Sorted Array, §21). Learning it once unlocks three FAANG-asked problems. If you have the choice, demonstrate BIT — it signals you recognize cross-problem patterns, not just isolated solutions.

---

</details>
<br/>

---

<a id="20-reverse-pairs"></a>
## 20. Reverse Pairs ⚡

**🎯 Problem:** [LeetCode 493 — Reverse Pairs](https://leetcode.com/problems/reverse-pairs/) · **Related:** [LeetCode 315 — Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/)

📖 **Problem Statement:** Return the number of reverse pairs `(i, j)` where `i < j` and `nums[i] > 2 * nums[j]`.

**Examples:**
- **Input:** `nums = [1, 3, 2, 3, 1]` → **Output:** `2`
- **Input:** `nums = [2, 4, 3, 5, 1]` → **Output:** `3`

> 🔑 **Key Insight:** Modified merge sort — count pairs where `left[i] > 2 * right[j]` before merging. The `2*` factor means counting and merging must be separate steps.

**Algorithm:**
1. Recursively divide the array via merge sort; after sorting each half, count reverse pairs before merging
2. For each element in the left half, use a pointer to count how many elements in the right half satisfy `left[i] > 2 * right[j]` (both halves are sorted, so the pointer only moves forward)
3. Merge the two sorted halves normally; return the total count from left + right + cross-half pairs

```java
public class Test {
    static int reversePairs(int[] nums) {
        return mergeSort(nums, 0, nums.length - 1);
    }

    static int mergeSort(int[] nums, int lo, int hi) {
        if (lo >= hi) return 0;
        int mid = lo + (hi - lo) / 2;
        int count = mergeSort(nums, lo, mid) + mergeSort(nums, mid + 1, hi);

        int j = mid + 1;
        for (int i = lo; i <= mid; i++) {
            while (j <= hi && (long) nums[i] > 2L * nums[j]) j++;
            count += (j - (mid + 1));
        }

        int[] temp = new int[hi - lo + 1];
        int p1 = lo, p2 = mid + 1, idx = 0;
        while (p1 <= mid && p2 <= hi)
            temp[idx++] = nums[p1] <= nums[p2] ? nums[p1++] : nums[p2++];
        while (p1 <= mid) temp[idx++] = nums[p1++];
        while (p2 <= hi) temp[idx++] = nums[p2++];
        System.arraycopy(temp, 0, nums, lo, temp.length);
        return count;
    }

    public static void main(String[] args) {
        System.out.println(reversePairs(new int[]{1, 3, 2, 3, 1})); // 2
        System.out.println(reversePairs(new int[]{2, 4, 3, 5, 1})); // 3
    }
}
```

**⚡ Time Complexity:** O(n log n)    
**💾 Space Complexity:** O(n)

---

<a id="21-create-sorted-array-through-instructions"></a>
## 21. Create Sorted Array through Instructions ⚡

**🎯 Problem:** [LeetCode 1649 — Create Sorted Array through Instructions](https://leetcode.com/problems/create-sorted-array-through-instructions/) · **Related:** [LeetCode 315 — Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/)

📖 **Problem Statement:** Create a sorted array by inserting elements one by one. Before each insertion, cost = min(elements strictly less, elements strictly greater). Return total cost mod 10⁹+7.

**Examples:**
- **Input:** `instructions = [1, 5, 6, 2]` → **Output:** `1`
- **Input:** `instructions = [1, 2, 3, 6, 5, 4]` → **Output:** `3`

> 🔑 **Key Insight:** Maintain a frequency BIT. For each element `x`: `less = query(x-1)`, `greater = totalInserted - query(x)`. Cost = `min(less, greater)`.

**Algorithm:**
1. Initialize a frequency BIT sized to the maximum element value
2. For each element `x` in order: query `less = BIT.query(x-1)` for strictly smaller count, compute `greater = i - BIT.query(x)` for strictly greater count
3. Add `min(less, greater)` to the total cost (mod 10^9+7), then insert `x` into the BIT by incrementing its frequency

```java
public class Test {
    static int[] bit;
    static int maxVal;
    static final int MOD = 1_000_000_007;

    static void update(int idx) {
        for (; idx <= maxVal; idx += idx & (-idx)) bit[idx]++;
    }

    static int query(int idx) {
        int sum = 0;
        for (; idx > 0; idx -= idx & (-idx)) sum += bit[idx];
        return sum;
    }

    static int createSortedArray(int[] instructions) {
        maxVal = 0;
        for (int x : instructions) maxVal = Math.max(maxVal, x);
        bit = new int[maxVal + 1];
        long totalCost = 0;

        for (int i = 0; i < instructions.length; i++) {
            int x = instructions[i];
            int less = query(x - 1);
            int greater = i - query(x);
            totalCost = (totalCost + Math.min(less, greater)) % MOD;
            update(x);
        }
        return (int) totalCost;
    }

    public static void main(String[] args) {
        System.out.println(createSortedArray(new int[]{1, 5, 6, 2}));       // 1
        System.out.println(createSortedArray(new int[]{1, 2, 3, 6, 5, 4})); // 3
    }
}
```

**⚡ Time Complexity:** O(n log m) where m = max element value    
**💾 Space Complexity:** O(m)

---

# 🔴 Advanced Range Query Problems

---

<a id="22-amount-of-new-area-painted-each-day"></a>
## 22. Amount of New Area Painted Each Day 💤

**🎯 Problem:** [LeetCode 2158 — Amount of New Area Painted Each Day](https://leetcode.com/problems/amount-of-new-area-painted-each-day/) · **Related:** [LeetCode 732 — My Calendar III](https://leetcode.com/problems/my-calendar-iii/)

📖 **Problem Statement:** Given daily painting ranges on a number line, return how much new area is painted each day.

**Examples:**
- **Input:** `paint = [[1,4],[4,7],[5,8]]`
  **Output:** `[3, 3, 1]`

> 🔑 **Key Insight:** Use jump pointers with path compression (union-find style). For each unpainted position, point to the next unpainted position. This gives near-optimal amortized performance.

**Algorithm:**
1. Initialize a `next` array where `next[i] = i` (each position points to itself, meaning it is unpainted)
2. For each day's range `[start, end)`, use `find(start)` with path compression to jump to the first unpainted position; paint it and set `next[i] = i + 1` to skip it in future
3. Count how many positions were newly painted (each `find` jump that lands within range) and record as the day's result

```java
public class Test {
    static int[] next;

    static int find(int x) {
        if (next[x] == x) return x;
        next[x] = find(next[x]);
        return next[x];
    }

    static int[] amountPainted(int[][] paint) {
        next = new int[50002];
        for (int i = 0; i <= 50001; i++) next[i] = i;
        int[] result = new int[paint.length];

        for (int day = 0; day < paint.length; day++) {
            int start = paint[day][0], end = paint[day][1];
            int count = 0, i = find(start);
            while (i < end) {
                count++;
                next[i] = i + 1;
                i = find(i + 1);
            }
            result[day] = count;
        }
        return result;
    }

    public static void main(String[] args) {
        int[] res = amountPainted(new int[][]{{1,4},{4,7},{5,8}});
        System.out.println(java.util.Arrays.toString(res)); // [3, 3, 1]
    }
}
```

**⚡ Time Complexity:** O(n * α(m)) amortized where α = inverse Ackermann    
**💾 Space Complexity:** O(m)

---

<a id="23-falling-squares"></a>
## 23. Falling Squares 💤

**🎯 Problem:** [LeetCode 699 — Falling Squares](https://leetcode.com/problems/falling-squares/) · **Related:** [LeetCode 218 — The Skyline Problem](https://leetcode.com/problems/the-skyline-problem/)

📖 **Problem Statement:** Squares fall onto the X-axis. Each lands on the highest existing surface in its range. After each drop, return the current max height.

**Examples:**
- **Input:** `positions = [[1,2],[2,3],[6,1]]`
  **Output:** `[2, 5, 5]`

> 🔑 **Key Insight:** Range max query + range update — segment tree with lazy propagation + coordinate compression. For each square: query max height in range, set new height, update global max.

**Algorithm:**
1. Coordinate-compress all x-coordinates from the square positions to reduce the range
2. Build a segment tree with lazy propagation supporting range max update and range max query
3. For each falling square, query the max height in its range, compute the new height (`existing max + side length`), update the range, and track the global maximum

```java
import java.util.*;

public class Test {
    static int[] tree, lazy;

    static void pushDown(int node) {
        if (lazy[node] != 0) {
            for (int c : new int[]{2*node, 2*node+1}) {
                tree[c] = Math.max(tree[c], lazy[node]);
                lazy[c] = Math.max(lazy[c], lazy[node]);
            }
            lazy[node] = 0;
        }
    }

    static void update(int node, int s, int e, int l, int r, int val) {
        if (r < s || e < l) return;
        if (l <= s && e <= r) {
            tree[node] = Math.max(tree[node], val);
            lazy[node] = Math.max(lazy[node], val);
            return;
        }
        pushDown(node);
        int mid = (s + e) / 2;
        update(2*node, s, mid, l, r, val);
        update(2*node+1, mid+1, e, l, r, val);
        tree[node] = Math.max(tree[2*node], tree[2*node+1]);
    }

    static int query(int node, int s, int e, int l, int r) {
        if (r < s || e < l) return 0;
        if (l <= s && e <= r) return tree[node];
        pushDown(node);
        int mid = (s + e) / 2;
        return Math.max(query(2*node, s, mid, l, r), query(2*node+1, mid+1, e, l, r));
    }

    static List<Integer> fallingSquares(int[][] positions) {
        Set<Integer> coords = new TreeSet<>();
        for (int[] p : positions) { coords.add(p[0]); coords.add(p[0]+p[1]-1); }
        Map<Integer, Integer> idx = new HashMap<>();
        int i = 0;
        for (int c : coords) idx.put(c, i++);

        int n = idx.size();
        tree = new int[4*n]; lazy = new int[4*n];
        List<Integer> result = new ArrayList<>();
        int max = 0;

        for (int[] p : positions) {
            int l = idx.get(p[0]), r = idx.get(p[0]+p[1]-1);
            int h = query(1, 0, n-1, l, r) + p[1];
            update(1, 0, n-1, l, r, h);
            max = Math.max(max, h);
            result.add(max);
        }
        return result;
    }

    public static void main(String[] args) {
        System.out.println(fallingSquares(new int[][]{{1,2},{2,3},{6,1}})); // [2, 5, 5]
    }
}
```

**⚡ Time Complexity:** O(n log n)    
**💾 Space Complexity:** O(n)

---

<a id="24-range-module"></a>
## 24. Range Module 💤

**🎯 Problem:** [LeetCode 715 — Range Module](https://leetcode.com/problems/range-module/) · **Related:** [LeetCode 352 — Data Stream as Disjoint Intervals](https://leetcode.com/problems/data-stream-as-disjoint-intervals/)

📖 **Problem Statement:** Track ranges of numbers with `addRange`, `queryRange`, and `removeRange` on half-open intervals.

**Examples:**
- **Input:** `addRange(10,20)`, `removeRange(14,16)`, `queryRange(10,14)`, `queryRange(13,15)`, `queryRange(16,17)`
  **Output:** `null, null, true, false, true`

> 🔑 **Key Insight:** TreeMap interval merge approach — merge overlapping intervals on add, split intervals on remove. Cleaner than segment tree for interview.

**Algorithm:**
1. Store tracked ranges in a TreeMap as `{start -> end}` pairs
2. **addRange:** Find all overlapping intervals using `floorKey`/`ceilingKey`, merge them into one expanded interval, remove the old entries, and insert the merged range
3. **removeRange:** Find all overlapping intervals, trim or split them as needed (an interval fully inside is removed; a partially overlapping interval is truncated)
4. **queryRange:** Check if there is a single interval that completely covers the query range using `floorKey`

```java
import java.util.TreeMap;

public class Test {
    static TreeMap<Integer, Integer> intervals;

    static void init() {
        intervals = new TreeMap<>();
    }

    static void addRange(int left, int right) {
        Integer s = intervals.floorKey(left), e = intervals.floorKey(right);
        if (s != null && intervals.get(s) >= left) left = s;
        if (e != null && intervals.get(e) > right) right = intervals.get(e);
        intervals.subMap(left, right).clear();
        intervals.put(left, right);
    }

    static boolean queryRange(int left, int right) {
        Integer s = intervals.floorKey(left);
        return s != null && intervals.get(s) >= right;
    }

    static void removeRange(int left, int right) {
        Integer s = intervals.floorKey(left), e = intervals.floorKey(right);
        if (e != null && intervals.get(e) > right) intervals.put(right, intervals.get(e));
        if (s != null && intervals.get(s) > left) intervals.put(s, left);
        intervals.subMap(left, true, right, false).clear();
    }

    public static void main(String[] args) {
        init();
        addRange(10, 20);
        removeRange(14, 16);
        System.out.println(queryRange(10, 14)); // true
        System.out.println(queryRange(13, 15)); // false
        System.out.println(queryRange(16, 17)); // true
    }
}
```

**⚡ Time Complexity:** O(n) worst case per operation, O(log n) amortized    
**💾 Space Complexity:** O(n)

---

<a id="25-quick-reference--all-practice-problems"></a>
## 25. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode** and **GeeksforGeeks** problem referenced in this document, organized by topic with difficulty and relevance.

### 🟢 Basic Range Queries

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 10 | [Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) | LC | 🟢 Easy | [§10](#10-range-sum-query---immutable) | 🔥 High |
| 11 | [Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) | LC | 🟡 Medium | [§11](#11-range-sum-query---mutable) | 🔥 High |
| 12 | [Range Sum Query 2D - Mutable](https://leetcode.com/problems/range-sum-query-2d-mutable/) | LC | 🔴 Hard | [§12](#12-range-sum-query-2d---mutable) | ⭐ Medium |

### 🔵 Segment Tree Applications

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 13 | [Range Minimum Query](https://www.geeksforgeeks.org/problems/range-minimum-query/1) | GFG | 🟡 Medium | [§13](#13-range-minimum-query-segment-tree) | 🔥 High |
| 14 | [My Calendar I](https://leetcode.com/problems/my-calendar-i/) | LC | 🟡 Medium | [§14](#14-my-calendar-i) | ⭐ Medium |
| 15 | [Count of Range Sum](https://leetcode.com/problems/count-of-range-sum/) | LC | 🔴 Hard | [§15](#15-count-of-range-sum) | 🔥 High |
| 16 | [My Calendar III](https://leetcode.com/problems/my-calendar-iii/) | LC | 🔴 Hard | [§16](#16-my-calendar-iii) | ⭐ Medium |

### 🟡 BIT / Fenwick Tree Applications

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 17 | [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) | LC | 🔴 Hard | [§17](#17-count-of-smaller-numbers-after-self) | 🔥 High |
| 18 | [Global and Local Inversions](https://leetcode.com/problems/global-and-local-inversions/) | LC | 🟡 Medium | [§18](#18-global-and-local-inversions) | ⭐ Medium |
| 19 | [Count Inversions](https://www.geeksforgeeks.org/problems/inversion-of-array-1587115620/1) | GFG | 🟡 Medium | [§19](#19-count-inversions-gfg) | 🔥 High |
| 20 | [Reverse Pairs](https://leetcode.com/problems/reverse-pairs/) | LC | 🔴 Hard | [§20](#20-reverse-pairs) | 🔥 High |
| 21 | [Create Sorted Array through Instructions](https://leetcode.com/problems/create-sorted-array-through-instructions/) | LC | 🔴 Hard | [§21](#21-create-sorted-array-through-instructions) | ⭐ Medium |

### 🔴 Advanced Range Query Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 22 | [Amount of New Area Painted](https://leetcode.com/problems/amount-of-new-area-painted-each-day/) | LC | 🔴 Hard | [§22](#22-amount-of-new-area-painted-each-day) | ⭐ Medium |
| 23 | [Falling Squares](https://leetcode.com/problems/falling-squares/) | LC | 🔴 Hard | [§23](#23-falling-squares) | 🔥 High |
| 24 | [Range Module](https://leetcode.com/problems/range-module/) | LC | 🔴 Hard | [§24](#24-range-module) | ⭐ Medium |

---

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  :  1 problem   ██░░░░░░░░░░░░░░░░░░░░░░░░  ( 7%)
🟡 Medium        :  5 problems  ████████░░░░░░░░░░░░░░░░░░  (33%)
🔴 Hard          :  9 problems  ████████████████░░░░░░░░░░  (60%)
─────────────────────────────
📌 Total         : 15 problems
🔗 LeetCode      : 13 problems
🔗 GeeksforGeeks :  2 problems
```

> 💡 **Tip:** Start with 🟢 Easy problems to build fundamentals, then progress to 🟡 Medium. The 🔴 Hard problems are frequently asked in **FAANG** interviews — segment tree and BIT problems tend to be harder by nature.

---

<a id="26-section-coverage-tracker"></a>