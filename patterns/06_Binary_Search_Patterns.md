# Binary Search Patterns 🔥

> **Source:** [LeetCode Discuss — Python Powerful Ultimate Binary Search Template](https://leetcode.com/discuss/study-guide/786126/Python-Powerful-Ultimate-Binary-Search-Template.-Solved-many-problems)  
> **Priority:** 🔥 H — almost always asked in Tier-1 screening rounds  
> **Cross-ref:** `dsa-algo/06_Searching.md`  
> **Cross-ref:** `patterns/09_Heap_Patterns.md` — LC 378 (Kth Smallest in Matrix) can also be solved with K-way heap merge  
> **Cross-ref:** `patterns/03_Dynamic_Programming_Patterns.md` — LC 410 (Split Array Largest Sum) has both a BS-on-answer solution and a DP solution

---

## Table of Contents

1. [The Core Insight](#1-the-core-insight)
2. [Template 1 — Find Exact Target](#2-template-1--find-exact-target)
3. [Template 2 — Find Left Boundary (First True)](#3-template-2--find-left-boundary-first-true)
4. [Template 3 — Find Right Boundary (Last True)](#4-template-3--find-right-boundary-last-true)
5. [Pattern 1 — Binary Search on Answer (Search Space)](#5-pattern-1--binary-search-on-answer-search-space)
6. [Pattern 2 — Binary Search on Rotated/Modified Array](#6-pattern-2--binary-search-on-rotatedmodified-array)
7. [Pattern 3 — Binary Search on Matrix](#7-pattern-3--binary-search-on-matrix)
8. [Quick Identification Guide](#8-quick-identification-guide)
9. [Problem List](#9-problem-list)

---

## 1. The Core Insight

Binary search works on any **monotonic / sorted property**, not just sorted arrays.

**The universal condition:**
```
If you can write a function isValid(mid) → boolean
AND the results look like: [false, false, ..., true, true, ...]  (or reversed)
THEN binary search applies.
```

---

### One loop for every case — `lo <= hi`

> **Use one template only** — the same one as [06 Searching — 🧭 The One Template](../06_Searching.md#binary-search-template-selector). Mixing `lo < hi` and `lo <= hi` styles is the most common binary search bug.

1. `lo` and `hi` are both **valid** positions (or answers): `lo = 0, hi = n - 1`.
2. The loop is always `while (lo <= hi)`.
3. Only `lo = mid + 1` or `hi = mid - 1`. **Never** `lo = mid`. **Never** `hi = mid`.
4. Ask one question: ***"Can `mid` be the answer?"*** If yes, save it (`ans = mid`), then go **left** for the smallest answer or **right** for the largest.

**Why it always ends:** every step removes `mid` from the range, so the range gets smaller by at least one. You never need an "upper mid".

**How to seed `ans`:** set it to the answer for "no candidate found" — `-1` for a search, `n` for "insert at the end".

---

## 2. Template 1 — Find Exact Target

```java
// Standard — find target in sorted array
int binarySearch(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;  // avoid overflow
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
```

**Canonical problems:**
| # | Problem |
|---|---------|
| [LC 704](https://leetcode.com/problems/binary-search/) | Binary Search 🔥🔥 |
| [LC 35](https://leetcode.com/problems/search-insert-position/) | Search Insert Position ⚡ |

---

## 3. Template 2 — Find Left Boundary (First True / First ≥ target)

```java
// Find leftmost position where condition is true
// PATTERN: lo <= hi; on true save ans = mid, then hi = mid - 1 (look left)
int leftBound(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1, ans = nums.length;   // n = "no index qualifies"
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] >= target) {
            ans = mid;               // mid could be the answer — save it
            hi = mid - 1;            // look for an earlier one
        } else {
            lo = mid + 1;
        }
    }
    return ans;  // first index where nums[i] >= target
}
```

**Mental model:** `[false, false, TRUE, true, true]` → find first TRUE.

**Canonical problems:**
| # | Problem |
|---|---------|
| [LC 34](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) | Find First and Last Position 🔥🔥 |

---

## 4. Template 3 — Find Right Boundary (Last True / Last ≤ target)

```java
// Find rightmost position where condition is true
// PATTERN: lo <= hi; on true save ans = mid, then lo = mid + 1 (look right)
int rightBound(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1, ans = -1;   // -1 = "no index qualifies"
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] <= target) {
            ans = mid;               // mid could be the answer — save it
            lo = mid + 1;            // look for a later one
        } else {
            hi = mid - 1;
        }
    }
    return ans;  // last index where nums[i] <= target — no "lo - 1" fix-up needed
}
```

**Mental model:** `[true, true, TRUE, false, false]` → find last TRUE.

---

## 5. Pattern 1 — Binary Search on Answer (Search Space)

**When to use:** "Minimize the maximum X" or "Maximize the minimum X" or "Find minimum/maximum value satisfying condition."

**Key trick:** Binary search on the **answer value**, not the array index.

```java
// Template: Binary search on answer space
// "Is mid a feasible answer?" → define canAchieve(mid)

int lo = minPossible, hi = maxPossible, ans = maxPossible;
while (lo <= hi) {
    int mid = lo + (hi - lo) / 2;
    if (canAchieve(mid)) {
        ans = mid;       // mid works — save it
        hi = mid - 1;    // try smaller (minimize); to maximize, use lo = mid + 1 here
    } else {
        lo = mid + 1;    // mid doesn't work; need larger (maximize: hi = mid - 1)
    }
}
return ans;
```

### Common `[lo, hi]` Bounds for Answer-Space Problems

| Problem Type | lo | hi |
|---|---|---|
| Minimize maximum (ship packages, split array) | `max(arr)` | `sum(arr)` |
| Minimize days / time | `1` or `min(arr)` | `max(arr)` or `sum(arr)` |
| Maximize minimum distance | `1` | `(max - min) / (m - 1)` |
| Kth smallest in matrix | `matrix[0][0]` | `matrix[n-1][n-1]` |
| Eating bananas (Koko) | `1` | `max(piles)` |

**Example — Koko Eating Bananas (LC 875):**
```java
boolean canFinish(int[] piles, int h, int k) {
    long hours = 0;                                  // long: k = 1 can sum past Integer.MAX_VALUE
    for (int p : piles) hours += p / k + (p % k == 0 ? 0 : 1);   // ceil without overflow
    return hours <= h;
}
int minEatingSpeed(int[] piles, int h) {
    int lo = 1, hi = Arrays.stream(piles).max().getAsInt(), ans = hi;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (canFinish(piles, h, mid)) {
            ans = mid;       // mid works — try a smaller speed
            hi = mid - 1;
        } else {
            lo = mid + 1;
        }
    }
    return ans;
}
```

**Symmetric case — Maximize the minimum** (LC 1552): Same structure but `canAchieve(mid)` checks whether placing balls with minimum distance ≥ mid is possible.

<details>
<summary><b>💡 Java Solution — Magnetic Force Between Two Balls (LC 1552)</b></summary>

```java
// LC 1552 — Magnetic Force Between Two Balls
// Maximize the minimum distance between any two balls
int maxDistance(int[] position, int m) {
    Arrays.sort(position);
    int lo = 1, hi = position[position.length - 1] - position[0], ans = 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;      // plain mid — no "upper mid" needed
        if (canPlace(position, m, mid)) {
            ans = mid;                     // mid works — try a larger distance (maximize)
            lo = mid + 1;
        } else {
            hi = mid - 1;
        }
    }
    return ans;
}
private boolean canPlace(int[] pos, int m, int minDist) {
    int count = 1, last = pos[0];
    for (int i = 1; i < pos.length; i++) {
        if (pos[i] - last >= minDist) { count++; last = pos[i]; }
    }
    return count >= m;
}
```

---

</details>
<br/>

**Canonical problems:**
| # | Problem | Search Space |
|---|---------|-------------|
| [LC 875](https://leetcode.com/problems/koko-eating-bananas/) | Koko Eating Bananas 🔥🔥 | speed [1, max(piles)] |
| [LC 1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) | Capacity to Ship Packages 🔥 | capacity [max(wt), sum(wt)] |
| [LC 410](https://leetcode.com/problems/split-array-largest-sum/) | Split Array Largest Sum 🔥 | split [max(arr), sum(arr)] |
| [LC 1482](https://leetcode.com/problems/minimum-number-of-days-to-make-m-bouquets/) | Minimum Days to Make m Bouquets 🔥 | Binary search on answer [1, max(bloomDay)] |
| [LC 378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) | Kth Smallest Element in a Sorted Matrix 🔥🔥 | BS on value range [min, max]; count elements ≤ mid |
| [LC 1231](https://leetcode.com/problems/divide-chocolate/) | Divide Chocolate (premium) ⚡ | sweetness chunk |
| [LC 774](https://leetcode.com/problems/minimize-max-distance-to-gas-station/) | Minimize Max Distance (premium) ⚡ | distance |

<details>
<summary><b>💡 Java Solution — Kth Smallest Element in a Sorted Matrix (LC 378)</b></summary>

```java
// LC 378 — Kth Smallest in Sorted Matrix
// Binary search on value range, not index
int kthSmallest(int[][] matrix, int k) {
    int n = matrix.length;
    int lo = matrix[0][0], hi = matrix[n - 1][n - 1], ans = hi;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        int count = countLessEqual(matrix, mid, n);
        if (count >= k) {
            ans = mid;       // mid could be the answer — try a smaller value
            hi = mid - 1;
        } else {
            lo = mid + 1;
        }
    }
    return ans;
}
private int countLessEqual(int[][] matrix, int mid, int n) {
    int count = 0, row = n - 1, col = 0;
    while (row >= 0 && col < n) {
        if (matrix[row][col] <= mid) { count += row + 1; col++; }
        else row--;
    }
    return count;
}
```

---

</details>
<br/>

---

## 6. Pattern 2 — Binary Search on Rotated/Modified Array

```java
// Search in Rotated Sorted Array — LC 33
int search(int[] nums, int target) {
    int lo = 0, hi = nums.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        if (nums[lo] <= nums[mid]) {             // left half is sorted
            if (nums[lo] <= target && target < nums[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else {                                  // right half is sorted
            if (nums[mid] < target && target <= nums[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return -1;
}

// Find minimum in rotated array — LC 153
int findMin(int[] nums) {
    int n = nums.length;
    int lo = 0, hi = n - 1, ans = n - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] <= nums[n - 1]) {   // mid is in the lower (right) part → candidate
            ans = mid;
            hi = mid - 1;                  // look for an earlier index of that part
        } else {
            lo = mid + 1;                  // mid is in the higher (left) part
        }
    }
    return nums[ans];
}
```

**Canonical problems:**
| # | Problem |
|---|---------|
| [LC 33](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Search in Rotated Sorted Array 🔥🔥 |
| [LC 81](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/) | Search in Rotated Sorted Array II (with duplicates) ⚡ |
| [LC 153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Find Minimum in Rotated Sorted Array 🔥🔥 |
| [LC 154](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii/) | Find Minimum in Rotated Sorted Array II ⚡ |
| [LC 162](https://leetcode.com/problems/find-peak-element/) | Find Peak Element 🔥 |

---

## 7. Pattern 3 — Binary Search on Matrix

```java
// Search a 2D Matrix — LC 74
// Treat as 1D sorted array, map index: row = mid/n, col = mid%n
boolean searchMatrix(int[][] matrix, int target) {
    int m = matrix.length, n = matrix[0].length;
    int lo = 0, hi = m * n - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        int val = matrix[mid / n][mid % n];
        if (val == target) return true;
        else if (val < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return false;
}

// Search a 2D Matrix II — LC 240 (NOT fully sorted — use staircase search)
boolean searchMatrix2(int[][] matrix, int target) {
    int r = 0, c = matrix[0].length - 1;         // start from top-right
    while (r < matrix.length && c >= 0) {
        if (matrix[r][c] == target) return true;
        else if (matrix[r][c] < target) r++;
        else c--;
    }
    return false;
}
```

---

## 8. Quick Identification Guide

```
"sorted array / search for value"              → Template 1 (exact)
"first position satisfying condition"          → Template 2 (left bound)
"last position satisfying condition"           → Template 3 (right bound)
"minimize the maximum / maximize the minimum"  → Binary search on answer
"rotated sorted array"                         → Pattern 2 (identify sorted half)
"matrix search (rows+cols sorted)"             → Staircase search
"K-th smallest in sorted matrix/merged"        → Binary search on value
"find peak element"                            → Binary search (compare with neighbors)
"find kth smallest in sorted matrix"           → BS on value range [min, max], not index
"check feasibility for each candidate answer"  → Answer-space binary search
"maximize the minimum distance / value"        → Answer-space BS, use upper-mid (lo + (hi-lo+1)/2)
"sorted matrix, search for target"             → Staircase search O(n+m), not binary search
```

---

## 9. Problem List

### LinkedIn Core 4 — Starter Checklist
| # | Problem | Difficulty | Key Idea |
|---|---------|-----------|----------|
| [LC 33](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Search in Rotated Sorted Array 🔥🔥 | Medium | Rotated — determine sorted half |
| [LC 153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Find Minimum in Rotated Array 🔥🔥 | Medium | Rotated — compare with right |
| [LC 875](https://leetcode.com/problems/koko-eating-bananas/) | Koko Eating Bananas 🔥🔥 | Medium | Answer-space binary search |
| [LC 1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) | Capacity to Ship Packages 🔥 | Medium | Answer-space binary search |

---

### NeetCode 150 — Binary Search Set
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 704](https://leetcode.com/problems/binary-search/) | Binary Search 🔥🔥 | Easy | Template 1 |
| [LC 74](https://leetcode.com/problems/search-a-2d-matrix/) | Search a 2D Matrix 🔥 | Medium | Matrix BS |
| [LC 875](https://leetcode.com/problems/koko-eating-bananas/) | Koko Eating Bananas 🔥🔥 | Medium | Answer space |
| [LC 153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Find Min in Rotated Array 🔥🔥 | Medium | Rotated |
| [LC 33](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Search in Rotated Array 🔥🔥 | Medium | Rotated |
| [LC 981](https://leetcode.com/problems/time-based-key-value-store/) | Time Based Key-Value Store 🔥 | Medium | Left bound |
| [LC 4](https://leetcode.com/problems/median-of-two-sorted-arrays/) | Median of Two Sorted Arrays 🔥 | Hard | Answer space |
| [LC 378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) | Kth Smallest Element in a Sorted Matrix 🔥🔥 | Medium | BS on value range |

### Additional Must-Solve
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 35](https://leetcode.com/problems/search-insert-position/) | Search Insert Position ⚡ | Easy | Left bound |
| [LC 34](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) | First and Last Position of Element 🔥🔥 | Medium | Both bounds |
| [LC 1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) | Capacity to Ship Packages 🔥 | Medium | Answer space |
| [LC 410](https://leetcode.com/problems/split-array-largest-sum/) | Split Array Largest Sum 🔥 | Hard | Answer space |
| [LC 162](https://leetcode.com/problems/find-peak-element/) | Find Peak Element 🔥 | Medium | Compare neighbors |
| [LC 240](https://leetcode.com/problems/search-a-2d-matrix-ii/) | Search 2D Matrix II ⚡ | Medium | Staircase |
| [LC 1482](https://leetcode.com/problems/minimum-number-of-days-to-make-m-bouquets/) | Min Days to Make m Bouquets 🔥 | Medium | Answer-space BS |
| [LC 1552](https://leetcode.com/problems/magnetic-force-between-two-balls/) | Magnetic Force Between Two Balls 🔥 | Medium | Answer-space BS (maximize min) |
| [LC 2300](https://leetcode.com/problems/successful-pairs-of-spells-and-potions/) | Successful Pairs of Spells and Potions 🔥 | Medium | Sort + left-bound binary search |
