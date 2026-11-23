# 🔍 Searching Algorithms

> 🎯 **Comprehensive guide to searching algorithms and techniques** — covering Linear Search, Binary Search and its variants, Two Pointer technique, Floyd's Tortoise & Hare cycle detection, and Binary Search on answers.

| Algorithm | Time Complexity | Space Complexity |
|:---|:---:|:---:|
| Linear Search | O(n) | O(1) |
| Binary Search | O(log n) | O(1) |
| Unbounded Binary Search | O(log pos) | O(1) |
| Two Pointer | O(n) | O(1) |
| Floyd's Tortoise & Hare | O(n) | O(1) |

> ### 🎯 Interview Relevance Guide — Searching Algorithms
>
> #### 🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**Binary Search**](#3-binary-search) | Core interview topic — asked in nearly every technical round |  
> | [**Search in Rotated Array**](#11-search-in-a-sorted-rotated-array) | Classic binary search variation — very frequently asked |  
> | [**Find Peak Element**](#12-find-peak-element-in-an-unsorted-array) | Binary search on unsorted data — tests deeper understanding |  
> | [**Two Pointer Approach**](#13-two-pointer-approach) | Essential pattern for pair/triplet sum problems |  
> | [**Median of Two Sorted Arrays**](#14-median-of-two-sorted-arrays) | Hard FAANG favourite — binary search mastery test |  
>
> #### ⭐ Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**First / Last Occurrence**](#4-index-of-first-occurrence-in-a-sorted-array) | Natural binary search extension — worth knowing |  
> | [**Square Root**](#9-square-root-of-a-number) | Binary search on answer practice — occasionally asked |  
> | [**Unbounded Binary Search**](#10-unbounded-binary-search-search-in-an-infinite-sorted-array) | Exponential range finding — low interview frequency |  
> | [**Allocate Minimum Pages**](#20-allocate-the-minimum-number-of-pages) | Binary search on answer — same pattern as LC 1011 and LC 410 |  
> | [**Linear Search**](#2-linear-search) | Foundational only — rarely asked directly |
>
> 💡 **~70% of these topics are interview-relevant.** Focus on **Binary Search** variants and the **Two Pointer** pattern. Skip the deep dive into §9 — your time is better spent on problem practice.

---

<a id="binary-search-template-selector"></a>
## 🧭 Binary Search — The One Template (use it for *every* binary search) 🔥🔥

> **Use one template only.** Exact match, first / last occurrence, floor, ceiling, LC 35, square root, minimum in a rotated array, peak, single element, binary search on the answer — every binary search in this file uses the same loop. Do not learn a second template. **Mixing two templates is the most common binary search bug.**

**Four rules — never break them:**

1. `low` and `high` are both **valid** positions (or valid answers): `low = 0, high = n - 1`.
2. The loop is always `while (low <= high)`.
3. Only `low = mid + 1` or `high = mid - 1`. **Never** `low = mid`. **Never** `high = mid`.
4. Ask one question: ***"Can `mid` be the answer?"*** If yes, save it (`ans = mid`), then move to look for a **better** answer.

```java
int low = 0, high = n - 1, ans = -1;    // ans = what to return if no candidate is found
while (low <= high) {
    int mid = low + (high - low) / 2;   // never (low + high) / 2 — it can overflow
    if (isCandidate(mid)) {
        ans = mid;                      // save it, do not stop
        high = mid - 1;                 // want the SMALLEST? look left
                                        // (want the LARGEST? use low = mid + 1 here)
    } else {
        low = mid + 1;                  // (for LARGEST: high = mid - 1 here)
    }
}
return ans;
```

**Which direction?** Want the **smallest** answer → after saving, go **left** (`high = mid - 1`). Want the **largest** → go **right** (`low = mid + 1`).

| Problem | `mid` is a candidate when | After saving `ans` | Otherwise |
|:---|:---|:---|:---|
| Exact match (§3) | `arr[mid] == x` → just `return mid` | — | `arr[mid] < x` → `low = mid + 1`, else `high = mid - 1` |
| First occurrence (§4) | `arr[mid] == x` | `high = mid - 1` | as in exact match |
| Last occurrence (§5) | `arr[mid] == x` | `low = mid + 1` | as in exact match |
| Ceiling / lower bound (LC 35) | `arr[mid] >= x` | `high = mid - 1` | `low = mid + 1` |
| Floor | `arr[mid] <= x` | `low = mid + 1` | `high = mid - 1` |
| Square root (§9) | `(long) mid * mid <= n` | `low = mid + 1` | `high = mid - 1` |
| Min in rotated array (LC 153) | `nums[mid] <= nums[n - 1]` | `high = mid - 1` | `low = mid + 1` |
| Peak element (§12) | `arr[mid] >= arr[mid + 1]` | `high = mid - 1` | `low = mid + 1` |
| Single element (LC 540) | the pair at `mid` is broken | `high = mid - 1` | `low = mid + 1` |
| Koko / First Bad Version / Allocate Pages | `feasible(mid)` | `high = mid - 1` | `low = mid + 1` |

**Why it can never loop forever:** every step removes `mid` from the range (`mid + 1` or `mid - 1`). So the range gets smaller by at least one each time. You never have to think about "floor mid vs ceil mid".

**How to seed `ans`:** set it to the answer for "no candidate found" — `-1` for a search, `n` for LC 35 (insert at the end), `n - 1` for LC 153 and peak (the last index is the answer if nothing earlier is).

> 🐛 **The two bugs this template prevents:**
> 1. **Both branches test the same thing.** `if (x < arr[mid]) … else if (arr[mid] > x) …` — these are the *same* check, and the first one also moves the wrong pointer. When `x > arr[mid]`, no branch matches and the code treats `mid` as a match. On LC 34 with `[2,2]`, target `3`, it returns `[0,1]`. Write every comparison as `arr[mid] ? x`, with `arr[mid]` on the left.
> 2. **The hybrid loop.** A saved `ans` + `high = mid - 1` + `while (low < high)` stops one step early and never checks the last candidate. Square root of `2`: `low = 1, high = 1`, the loop never runs, it returns `0`. The fix is rule 2: always `low <= high`.

---

<a id="1-table-of-contents"></a>
## 1. 📑 Table of Contents 💤

#### 🟢 Binary Search Fundamentals
- [2. Linear Search 💤](#2-linear-search)
- [3. Binary Search 🔥🔥](#3-binary-search)
  - [Variant: Search Insert Position (LC 35) — Lower Bound 🔥](#variant-search-insert-position-lc-35)
  - [Variant: Single Element in a Sorted Array (LC 540) ⚡](#variant-single-element-in-a-sorted-array-lc-540)
- [4. Index of First Occurrence in a Sorted Array 🔥](#4-index-of-first-occurrence-in-a-sorted-array)
- [5. Index of Last Occurrence in a Sorted Array 🔥](#5-index-of-last-occurrence-in-a-sorted-array)
- [6. Count Occurrence in a Sorted Array ⚡](#6-count-occurrence-in-a-sorted-array)
- [7. Majority Element in Sorted Array ⚡](#7-majority-element-in-sorted-array)
- [8. Count 1's in a Sorted Binary Array ⚡](#8-count-1s-in-a-sorted-binary-array)
- [9. Square Root of a Number ⚡](#9-square-root-of-a-number)

#### 🟡 Intermediate
- [10. Unbounded Binary Search (Infinite Sorted Array) ⚡](#10-unbounded-binary-search-search-in-an-infinite-sorted-array)
- [11. Search in a Sorted Rotated Array 🔥🔥](#11-search-in-a-sorted-rotated-array)
  - [Variant: Search in Rotated Array with Duplicates ⚡](#variant-search-in-rotated-array-with-duplicates)
  - [Variant: Find Minimum in Rotated Sorted Array 🔥🔥](#variant-find-minimum-in-rotated-sorted-array-)
- [12. Find Peak Element in an Unsorted Array 🔥](#12-find-peak-element-in-an-unsorted-array)
- [13. Two Pointer Approach 🔥🔥](#13-two-pointer-approach)
  - [a. Pair Sum in Unsorted Array — Hashing (LC 1 Two Sum) 🔥🔥](#a-pair-sum-in-unsorted-array)
  - [b. Pair Sum in Sorted Array — Two Pointers (LC 167) 🔥](#b-pair-sum-in-sorted-array)
  - [c. Count All Pairs in Sorted Array — Two Pointers ⚡](#c-count-pairs-in-sorted-array)
  - [d. Triplet Sum Exists (Sorted / Unsorted) ⚡](#d-triplet-sum-exists)
  - [e. 3Sum — All Unique Triplets (LC 15) 🔥🔥](#e-3sum-all-unique-triplets)
    - [Variant: 4Sum (LC 18) ⚡](#variant-4sum-lc-18)
  - [f. Container With Most Water (LC 11) 🔥](#f-container-with-most-water)
  - [g. Pythagorean Triplet Problem 💤 ⏭️](#g-pythagorean-triplet-problem)
- [16. Koko Eating Bananas (Binary Search on Answer) 🔥](#16-koko-eating-bananas-binary-search-on-answer-)
  - [Variant: First Bad Version (LC 278) — Binary Search on a Predicate 🔥](#variant-first-bad-version-lc-278)
- [17. Search a 2D Matrix 🔥](#17-search-a-2d-matrix-)
  - [Variant: Search a 2D Matrix II (LC 240) — Staircase 🔥](#variant--lc-240-search-a-2d-matrix-ii)
- [19. Kth Missing Positive Number (LC 1539) 🔥](#19-kth-missing-positive-number)

#### 🔴 Advanced
> ⚠️ **FAANG / Product-Based Interview Note:** §14 (Median of Two Arrays) is a must-know Hard problem.

- [14. Median of Two Sorted Arrays 🔥🔥](#14-median-of-two-sorted-arrays)
- [18. Time Based Key-Value Store 🔥](#18-time-based-key-value-store-)
- [20. Allocate the Minimum Number of Pages (+ LC 1011 Ship Packages) 🔥](#20-allocate-the-minimum-number-of-pages)

#### 📊 Reference

---

<a id="2-linear-search"></a>
## 2. Linear Search 💤

**🎯 Practice Problem:** [GFG — Searching a number](https://www.geeksforgeeks.org/problems/searching-a-number0324/1) 💤

🔍 Linear Search is a straightforward search algorithm that checks each element in a list sequentially until the target element is found or the list is exhausted.

### Problem Statement

Given an array of elements and a target value, find the index of the target value in the array. If the target value is not found, return -1.

### Example

**Input:**  
- Array: `[10, 20, 30, 40, 50]`
- Target: `30`

**Output:** `2`

**Algorithm:**
1. Iterate through each element of the array from index 0 to n-1
2. Compare each element with the target value
3. If a match is found, return the current index immediately
4. If the loop completes without a match, return -1 (not found)

```java
class LinearSearch {
    // perform linear search
    public static int linearSearch(int[] arr, int target) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == target) {
                return i;
            }
        }
        return -1; // Target not found
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40, 50};
        int target = 30;
        int result = linearSearch(arr, target);

        if (result == -1) {
            System.out.println("Element not present");
        } else {
            System.out.println("Element found at index " + result);
        }
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

### Optimized Approach

⚡ We can reduce the iteration to half by checking for the target element from both the start and end index simultaneously:

**Algorithm:**
1. Use two pointers starting from the beginning (`i`) and end (`j`) of the array
2. Compare both `arr[i]` and `arr[j]` with the target in each iteration
3. If either matches, return that index immediately
4. Move both pointers inward until they cross

```java
// Perform linear search
public static int linearSearch(int[] arr, int target) {
    for (int i = 0, j = arr.length - 1; i <= j; i++, j--) {
        if (arr[i] == target) {
            return i;
        } else if (arr[j] == target) {
            return j;
        }
    }
    return -1; // Target not found
}
```

**⚡ Time Complexity:** O(n/2) = O(n)    
**💾 Auxiliary Space:** O(1)

---

<a id="3-binary-search"></a>
## 3. Binary Search 🔥🔥

**🎯 Practice Problem:** [LeetCode 704 — Binary Search](https://leetcode.com/problems/binary-search/description/) 🔥🔥 | [GFG — Binary Search](https://www.geeksforgeeks.org/problems/binary-search-1587115620/1) 🔥🔥

⚡ Binary Search is an efficient algorithm for **finding an item from a sorted list of items**. It works by repeatedly dividing the portion of the list that could contain the item in half until you've narrowed the possible locations to just one.

### Problem Statement

Given a sorted array of n elements and a target value, find the index of the target value in the array. If the target value is not found in the array, return -1. In case of multiple occurrences, return the index of any occurrence.

### Examples

**Example 1:**
- **Input:** Array: `[2, 3, 4, 10, 40]`, Target: `10`
- **Output:** `3`

**Example 2:**
- **Input:** Array: `[1, 2, 2, 2, 5]`, Target: `2`
- **Output:** `1` (or `2` or `3`)

**Example 3:**
- **Input:** Array: `[10, 20, 30, 40, 50]`, Target: `25`
- **Output:** `-1`

**Example 4:**
- **Input:** Array: `[5, 15, 25, 35, 45]`, Target: `5`
- **Output:** `0`

**Example 5:**
- **Input:** Array: `[8, 16, 24, 32, 40, 40]`, Target: `40`
- **Output:** `4` (or `5`)

### Algorithm Steps

1. **Initialization:** Start with the entire array (set `low = 0` and `high = n-1`).
2. **Iteration:** While `low <= high`:
   - Calculate the middle index: `mid = low + (high - low) / 2`
   - Compare the target value with `arr[mid]`
   - If `arr[mid] == target`, return `mid`
   - If `arr[mid] > target`, search left half: `high = mid - 1`
   - If `arr[mid] < target`, search right half: `low = mid + 1`
3. **Completion:** If `low > high`, return `-1` (target not found)

> **Note:** The array must be sorted for binary search to work correctly.

**① Loop guard, mid computation, and the hit case — the two ways the search *ends*:**

```mermaid
flowchart TD
    A[Start: Array & Target] --> B[Set low = 0, high = n-1]
    B --> C{low <= high?}
    C -->|No| Z[Return -1: Not Found]
    C -->|Yes| D["Calculate mid = low + (high-low)/2"]
    D --> E{"arr[mid] == target?"}
    E -->|Yes| F[Return mid: Found!]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class A primary
    class F success
    class Z danger
    class C warning
    class E secondary
```

**② The miss case — discard half the range and loop back to the guard:**

```mermaid
flowchart TD
    E{"arr[mid] == target?"} -->|No| G{"arr[mid] > target?"}
    G -->|Yes| H[Search Left: high = mid - 1]
    G -->|No| I[Search Right: low = mid + 1]
    H --> C{low <= high?}
    I --> C

    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class C warning
    class E,G secondary
    class H,I warning
```

> The 🔵 `arr[mid] == target?` check and the 🟠 `low <= high?` guard appear in both diagrams — they are the loop's two ends. Note in ② that `mid` is always **discarded** (`mid ± 1`); that is the one-template rule, and it is what guarantees the loop ends.

<img src="img/binary_search_narrowing.png" alt="Binary Search — step-by-step narrowing with lo/mid/hi pointers and search space shrinking" width="700">

```java
public class Test {
    public static void main(String[] args) {
        int[] array = { 2, 3, 4, 10, 40 };
        int item = 10;
        System.out.println(binarySearch(array, item));
    }

    private static int binarySearch(int[] array, int target) {
        int low = 0;
        int high = array.length - 1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            // Check if target is present at mid
            if (array[mid] == target) {
                return mid;
            }

            // If target is smaller, ignore the right half
            if (array[mid] > target) {
                high = mid - 1;
            }
            // If target is greater, ignore the left half
            else {
                low = mid + 1;
            }
        }

        // Target is not present in the array
        return -1;
    }
}
```

**⚡ Time Complexity:** O(log n)    
**💾 Auxiliary Space:** O(1)

#### ❓ Why `high = n - 1` and not `n`?

When using the `while (low <= high)` loop condition, we must set `high = n - 1` (the last valid index). If we used `high = n` (one past the end), we would encounter an **ArrayIndexOutOfBoundsException**.

**Example: Array with 1 element**
- `arr = [10]`, `target = 15`, `n = 1`
- **If we use `high = n` (1):**
    1.  `low = 0, high = 1`
    2.  `low <= high` is true
    3.  `mid = 0 + (1 - 0) / 2 = 0`
    4.  `arr[0] = 10 < 15` → `low = mid + 1 = 1`
    5.  **Loop continues** because `low <= high` (1 <= 1) is true
    6.  `mid = 1 + (1 - 1) / 2 = 1`
    7.  `arr[1]` → **💥 ArrayIndexOutOfBoundsException** (index 1 doesn't exist!)

- **If we use `high = n - 1` (0):**
    1.  `low = 0, high = 0`
    1.  `low <= high` is true
    2.  `mid = 0 + (0 - 0) / 2 = 0`
    3.  `arr[0] = 10 < 15` → `low = mid + 1 = 1`
    4.  **Loop ends** because `low <= high` (1 <= 0) is false.
    5.  Returns `-1` correctly. ✅

### Recursive Approach

The same can be implemented using recursion:

```java
public class Test {
    public static void main(String[] args) {
        int[] array = { 2, 3, 4, 10, 40 };
        int item = 10;
        System.out.println(binarySearch(array, 0, array.length, item));
    }

    private static int binarySearch(int[] arr, int low, int high, int target) {
        if (low > high) {
            return -1;
        }
        int mid = low + (high - low) / 2;
        if (arr[mid] == target)
            return mid;
        if (arr[mid] > target)
            return binarySearch(arr, low, mid - 1, target);
        return binarySearch(arr, mid + 1, high, target);
    }
}
```

**⚡ Time Complexity:** O(log n)    
**💾 Auxiliary Space:** O(log n) due to the recursion stack

### Comparison

| Approach | Time Complexity | Space Complexity |
|----------|-----------------|------------------|
| Iterative | O(log n) | O(1) |
| Recursive | O(log n) | O(log n) |

```mermaid
graph LR
    A[Binary Search] --> B[Iterative]
    A --> C[Recursive]
    B --> D["O(log n) time<br/>O(1) space"]
    C --> E["O(log n) time<br/>O(log n) space"]
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class A primary
    class B,D success
    class C,E warning
```

> **Note:** The iterative approach is more space-efficient, making it better suited for environments where memory usage is a concern.

### Built-in Java Method

The Java Arrays class contains a pre-defined binarySearch() method which uses the iterative approach:

```java
import java.util.Arrays;

int[] array = { 2, 3, 4, 10, 40 };
int item = 10;
System.out.println(Arrays.binarySearch(array, item));
```

<a id="variant-search-insert-position-lc-35"></a>
### Variant: Search Insert Position (LC 35) — Lower Bound 🔥

**🎯 Practice Problem:** [LeetCode 35 — Search Insert Position](https://leetcode.com/problems/search-insert-position/) 🔥

Return the index of `target`; if absent, return the index where it **would be inserted** to keep the array sorted. This is the canonical **lower bound** (`first index with nums[i] >= target`) — the building block behind `Arrays.binarySearch`'s insertion-point contract and most "leftmost/rightmost" binary searches.

```java
// returns index of target, or the insertion point if absent
public int searchInsert(int[] nums, int target) {
    int low = 0, high = nums.length - 1, ans = nums.length;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (nums[mid] >= target) {   // candidate — record it, then look further left
            ans = mid;
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return ans;
}
```

> **Pattern:** "find the smallest index satisfying a condition" → keep a running `ans`, and when the condition holds at `mid`, record it and shrink right (`high = mid - 1`). Flip the comparison to `>` for an **upper bound** (first index strictly greater than target).

**⚡ Time Complexity:** O(log n) · **💾 Auxiliary Space:** O(1)

<a id="variant-single-element-in-a-sorted-array-lc-540"></a>
### Variant: Single Element in a Sorted Array (LC 540) ⚡

**🎯 Practice Problem:** [LeetCode 540 — Single Element in a Sorted Array](https://leetcode.com/problems/single-element-in-a-sorted-array/) ⚡

Every element appears exactly twice except one. Find the single element in **O(log n)**.

**Key Insight — parity of indices:** Before the single element, each pair starts at an **even** index (`(0,1), (2,3), …`). After it, that pairing shifts by one and pairs start at **odd** indices.

So binary search over **pair numbers**, not indexes. Pair `k` is `(nums[2k], nums[2k+1])`. A pair is **broken** when `nums[2k] != nums[2k+1]`. Every pair before the single element is intact; every pair from it onward is broken. We want the **first broken pair** — the single element is `nums[2k]`.

- Pairs go from `0` to `n/2 - 1`. If none of them is broken, the single element is the last index `n - 1 = 2 * (n/2)`. So seed `ans = n / 2`.
- Searching over pair numbers means `mid` never needs the `mid--` alignment trick, and the pointers stay `mid ± 1`.

```java
public int singleNonDuplicate(int[] nums) {
    int low = 0, high = nums.length / 2 - 1;
    int ans = nums.length / 2;                // no broken pair → single is the last element
    while (low <= high) {
        int mid = low + (high - low) / 2;     // mid is a PAIR number
        int i = 2 * mid;                      // first index of that pair
        if (nums[i] != nums[i + 1]) {         // pair broken → candidate
            ans = mid;
            high = mid - 1;                   // look for an earlier broken pair
        } else {                              // pair intact → single is to the right
            low = mid + 1;
        }
    }
    return nums[2 * ans];
}
```

**🧪 Dry Run — `nums = [1, 1, 2, 3, 3, 4, 4, 8, 8]`** (`n = 9`, answer `2`)

First, split the array into pairs. There are `n/2 = 4` pairs, numbered `0 … 3`:

| Pair `k` | Indexes `(2k, 2k+1)` | Values | Status |
|:---:|:---:|:---:|:---|
| 0 | (0, 1) | (1, 1) | ✅ intact |
| 1 | (2, 3) | (2, 3) | ❌️ broken ← first broken pair |
| 2 | (4, 5) | (3, 4) | ❌️ broken |
| 3 | (6, 7) | (4, 8) | ❌️ broken |

The pattern is `intact … intact, broken … broken`. We want the **first broken** pair.

```
start: low=0, high=n/2-1=3, ans=n/2=4

low=0, high=3, mid=1 → i=2: nums[2]=2 vs nums[3]=3 → broken → candidate ans=1 → high=0
low=0, high=0, mid=0 → i=0: nums[0]=1 vs nums[1]=1 → intact               → low=1
low=1 > high=0       → loop ends → return nums[2 * ans] = nums[2] = 2 ✅
```

> **Why `ans = n/2` at the start:** if the single element is the **last** element (e.g. `[1, 1, 2, 2, 3]`), every pair is intact. No candidate is ever saved, so `ans` keeps its starting value `n/2 = 2`, and `nums[2 * 2] = nums[4] = 3` is the right answer.

**⚡ Time Complexity:** O(log n) · **💾 Auxiliary Space:** O(1)

---

<a id="4-index-of-first-occurrence-in-a-sorted-array"></a>
## 4. Index of First Occurrence in a Sorted Array 🔥

**🎯 Practice Problem:** [LeetCode 34 — Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/description/) 🔥

> 👀 **Keep getting confused by first-vs-last occurrence?** Read this 💡 Insight *first* — it likely clears up all the confusion before you even start.

<details>
<summary><b>💡 Insight: First vs Last occurrence — decode branches by meaning, not by how they're written</b></summary>

The two *not-equal* branches in the first- and last-occurrence solutions look different but do the **exact same thing**. Decode each branch by *what it means*:

- `nums[mid] < target` → target is to the **right** → `low = mid + 1`
- `nums[mid] > target` → target is to the **left** → `high = mid - 1`

Writing the condition as `target < nums[mid]` instead of `nums[mid] > target` changes nothing — same comparison, flipped operands. **Don't compare those two branches across the two solutions; they're identical.**

The *only* real difference is the `==` branch:

| | On `nums[mid] == target` | Why |
|---|---|---|
| **First** | save `mid`, then `high = mid - 1` | a duplicate may exist **further left** |
| **Last** | save `mid`, then `low = mid + 1` | a duplicate may exist **further right** |

**One template — derive both:**

```java
int find(int[] nums, int target, boolean first) {
    int low = 0, high = nums.length - 1, ans = -1;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (nums[mid] == target) {
            ans = mid;                  // candidate — don't stop
            if (first) high = mid - 1;  // first → hunt LEFT
            else       low  = mid + 1;  // last  → hunt RIGHT
        } else if (nums[mid] < target) {
            low = mid + 1;              // target is to the right
        } else {
            high = mid - 1;            // target is to the left
        }
    }
    return ans;
}
```

🧠 **One rule to hold:** `<` → go right, `>` → go left. Equal → save-and-keep-going (left for first, right for last). Everything else is plain binary search.

---

</details>
<br/>

### Problem Statement

Given a sorted array (which might contain duplicates) and a target element, find the index of the first occurrence of the target element. Consider 0-based indexing.

### Examples

**Example 1:**
- **Input:** Array: `{1, 10, 10, 20, 20, 40}`, Target: `20`
- **Output:** `3`

**Example 2:**
- **Input:** Array: `{10, 20, 30}`, Target: `15`
- **Output:** `-1`

**Example 3:**
- **Input:** Array: `{15, 15, 15}`, Target: `15`
- **Output:** `0`

### Approach

💡 The naive solution (linear search) has time complexity O(n) and space complexity O(1). We can optimize this to O(log n) using binary search.

<img src="img/first_last_occurrence.png" alt="First & Last Occurrence — side-by-side binary search variants showing boundary check logic" width="700">

### Recursive Approach

**Algorithm:**
1. Use binary search to narrow the range — if `arr[mid] > target`, search left; if `arr[mid] < target`, search right
2. When `arr[mid] == target`, check if it is the first occurrence by verifying `mid == 0` or `arr[mid-1] != arr[mid]`
3. If not the first occurrence, continue searching in the left half to find an earlier match
4. Return -1 if the element is not found

```java
public class Test {
    // recursive
    public static int firstOcc(int[] arr, int low, int high, int target) {
        if (low > high) {
            return -1;
        }
        int mid = low + (high - low) / 2;

        if (arr[mid] > target) {
            return firstOcc(arr, low, mid - 1, target);
        } else if (arr[mid] < target) {
            return firstOcc(arr, mid + 1, high, target);
        }

        if (mid == 0 || arr[mid - 1] != arr[mid]) {
            return mid;
        } 
        return firstOcc(arr, low, mid - 1, target);
    }

    public static void main(String[] args) {
        int[] arr = { 5, 10, 10, 20, 20, 20 };
        int target = 20;
        int result = firstOcc(arr, 0, arr.length, target);
        System.out.println(result);
    }
}
```

### Iterative Approach

**Algorithm:**
1. Perform binary search with `low` and `high` pointers
2. When `arr[mid] == target`, check if it is the first occurrence (either `mid == 0` or `arr[mid-1] != target`)
3. If it is the first, return `mid`; otherwise, search left by setting `high = mid - 1`
4. Return -1 if the target is not found

```java
public class Test {
    // iterative
    public static int firstOcc(int[] arr, int target) {
        int low = 0, high = arr.length - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] == target && (mid == 0 || arr[mid - 1] != target)) {
                return mid;
            } else if (arr[mid] < target) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        int[] arr = { 5, 10, 10, 20, 20, 20 };
        int target = 20;
        int result = firstOcc(arr, target);
        System.out.println(result);
    }
}
```

**⚡ Time Complexity:** O(log n)    
**💾 Auxiliary Space:** 
- Recursive: O(log n)
- Iterative: O(1)

---

<a id="5-index-of-last-occurrence-in-a-sorted-array"></a>
## 5. Index of Last Occurrence in a Sorted Array 🔥

**🎯 Practice Problem:** [LeetCode 34 — Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/description/) 🔥

### Problem Statement

Given a sorted array (which might contain duplicates) and a target element, find the index of the last occurrence of the target element. Consider 0-based indexing.

### Examples

**Example 1:**
- **Input:** Array: `{1, 10, 10, 20, 20, 40}`, Target: `20`
- **Output:** `4`

**Example 2:**
- **Input:** Array: `{10, 20, 30}`, Target: `15`
- **Output:** `-1`

**Example 3:**
- **Input:** Array: `{15, 15, 15}`, Target: `15`
- **Output:** `2`

**Algorithm:**
1. Perform binary search with `low` and `high` pointers
2. When `arr[mid] == target`, check if it is the last occurrence (`mid == arr.length - 1` or `arr[mid+1] != target`)
3. If it is the last, return `mid`; otherwise, search right by setting `low = mid + 1`
4. Return -1 if the target is not found

```java
public class Test {
    // iterative
    public static int lastOcc(int[] arr, int target) {
        int low = 0, high = arr.length - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] == target && (mid == arr.length - 1 || arr[mid + 1] != target)) {
                return mid;
            } else if (arr[mid] > target) {
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        int[] arr = { 5, 10, 10, 20, 20, 40 };
        int target = 20;
        int result = lastOcc(arr, target);
        System.out.println(result);
    }
}
```

---

<a id="6-count-occurrence-in-a-sorted-array"></a>
## 6. Count Occurrence in a Sorted Array ⚡

### Problem Statement

Given a sorted array (which might contain duplicates) and a target element, count the number of occurrences of the target element.

### Examples

**Example 1:**
- **Input:** Array: `{10, 20, 20, 20, 30, 30}`, Target: `20`
- **Output:** `3`

**Example 2:**
- **Input:** Array: `{10, 10, 10, 10, 10}`, Target: `10`
- **Output:** `5`

**Example 3:**
- **Input:** Array: `{5, 8, 10}`, Target: `7`
- **Output:** `0`

**Algorithm:**
1. Find the first occurrence of the target using binary search
2. If not found (returns -1), the count is 0
3. Find the last occurrence of the target using binary search, starting from the first occurrence
4. Count = `lastOcc - firstOcc + 1`

```java
public class Test {
    // iterative
    public static int countOcc(int[] arr, int target) {
        int first = firstOcc(arr, target);
        if (first == -1) {
            return 0;
        }
        return lastOcc(arr, target, first) - first + 1;
    }

    public static int lastOcc(int[] arr, int target, int low) {
        int high = arr.length - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] > target) {
                high = mid - 1;
            } else if (arr[mid] < target) {
                low = mid + 1;
            } else {
                if (mid == arr.length - 1 || arr[mid + 1] != arr[mid]) {
                    return mid;
                }
                low = mid + 1;
            }
        }
        return -1;
    }

    public static int firstOcc(int[] arr, int target) {
        int low = 0;
        int high = arr.length - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] > target) {
                high = mid - 1;
            } else if (arr[mid] < target) {
                low = mid + 1;
            } else {
                if (mid == 0 || arr[mid - 1] != arr[mid]) {
                    return mid;
                }
                high = mid - 1;
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        int[] arr = { 5, 10, 10, 20, 20, 40 };
        int target = 20;
        int result = countOcc(arr, target);
        System.out.println(result);
    }
}
```

**⚡ Time Complexity:** O(log n)    
**💾 Auxiliary Space:** O(1)

The duplicate can be reduced by having one single method to find both first and last occurrence.

```java
// unified: findFirst=true → first occurrence, findFirst=false → last occurrence
public static int findOcc(int[] arr, int target, boolean findFirst) {
    int low = 0, high = arr.length - 1;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (arr[mid] == target) {
            boolean isEdge = findFirst
                    ? (mid == 0 || arr[mid - 1] != target)
                    : (mid == arr.length - 1 || arr[mid + 1] != target);
            if (isEdge) {
                return mid;
            } else if (findFirst) {
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        } else if (arr[mid] < target) {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    return -1;
}
```

<details><summary>Which Version to Present in an Interview?</summary>

**Start with the two-method version. Offer the unified one as a follow-up.**

Here's the reasoning:

#### 🥇 Lead With: Two Separate Methods (`firstOcc` / `lastOcc`)

```java
// Clear intent — interviewer immediately knows what each does
int first = firstOcc(arr, target);
int last  = lastOcc(arr, target);
```

**Why:**
- ✅ **Readability first** — interviewers evaluate clarity above cleverness
- ✅ **Single Responsibility** — each method does exactly one thing
- ✅ **Easier to explain** — you can walk through one without referencing the other
- ✅ **Less cognitive load** — no boolean flag to mentally track
- ✅ **Safer** — no risk of the interviewer misreading the ternary `isEdge` logic

#### 🥈 Then Offer: `findOcc` with boolean flag

After presenting the two-method version, proactively say:

> *"I noticed these two methods are nearly identical — the only difference is which boundary we check and which pointer we move. I could unify them into a single `findOcc(arr, target, findFirst)` to avoid the duplication. Want me to refactor?"*

**Why this is smart:**
- 🧠 Shows **design awareness** — you spotted the duplication
- 🤝 Shows **communication** — you ask before refactoring, not just do it
- ⚡ Shows **DRY principle** — a sign of production-code thinking

#### ⚠️ Pitfall of leading with `findOcc`

```java
boolean isEdge = findFirst
        ? (mid == 0 || arr[mid - 1] != target)
        : (mid == arr.length - 1 || arr[mid + 1] != target);
```

If you open with this, the interviewer will ask *"what does `findFirst` do here?"* and you'll spend time explaining the abstraction instead of the **core algorithm**. You want their attention on binary search, not on your flag design.

#### 📋 Summary

| | Two Methods | Unified `findOcc` |
|:---|:---:|:---:|
| Clarity | ✅ High | ⚠️ Medium |
| Interview-friendliness | ✅ Lead with this | ✅ Follow-up offer |
| Demonstrates DRY | ❌️ | ✅ |
| Risk of confusion | Low | Medium |

**Rule of thumb:** In interviews, **clear > clever**. Bring out the clever version *after* you've already solved it correctly.

---

</details>

---

<a id="7-majority-element-in-sorted-array"></a>
## 7. Majority Element in Sorted Array ⚡

**🎯 Practice Problem:** [LeetCode 1150 — Check if a Number is Majority Element in a Sorted Array](https://leetcode.com/problems/check-if-a-number-is-majority-element-in-a-sorted-array/) ⚡ · 🔒 LC Premium — free practice mirror: [GfG — Majority in a Sorted Array (judge)](https://www.geeksforgeeks.org/problems/find-duplicates-under-given-constraints0856/1)

### Problem Statement

An element in a given array is called a **majority element** if it exists more than `n/2` times, where `n` is the length of the array.

### Examples

**Example 1:**
- **Input:** Array: `{3, 4, 8, 8, 8}`
- **Output:** Any index of `8` (majority element)

**Example 2:**
- **Input:** Array: `{3, 4, 5, 7, 7, 7}`
- **Output:** `-1` (no majority element)

**Example 3:**
- **Input:** Array: `{20, 30, 40, 50, 50, 50, 50}`
- **Output:** Any index of `50` (majority element)

### Approach

💡 For unsorted arrays, we can use the [Boyer-Moore Voting Algorithm](04_Arrays.md#17-majority-element-in-an-array) with O(n) time and O(1) space. For sorted arrays, we can optimize to O(log n) using binary search:

1. **Middle Index Observation:** Since the majority element appears more than half the time, it **must be present at the middle index** of the array.
2. **Binary Search:** Use binary search to find the first and last occurrences of the element at the middle index.
3. **Verification:** Count the occurrences and verify if the count is greater than `n/2`.

**⚡ Time Complexity:** O(log n)    
**💾 Auxiliary Space:** O(1)

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 20, 30, 40, 50, 50, 50, 50 };
        System.out.println(majorityElementIndex(arr)); // 3
    }

    // majority element must be available at middle
    private static int majorityElementIndex(int[] arr) {
        int n = arr.length, mid = n / 2, majorityEle = arr[mid];
        int firstOcc = firstIndex(arr, majorityEle, mid);

        // expected last occurrence
        int lastOcc = firstOcc + n / 2;

        // verify if it is a majority element
        if (lastOcc < n && arr[lastOcc] == majorityEle) {
            return mid;
        }
        return -1;
    }

    private static int firstIndex(int[] arr, int target, int high) {
        int low = 0;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] > target) {
                high = mid - 1;
            } else if (arr[mid] < target) {
                low = mid + 1;
            } else {
                if (mid == 0 || arr[mid - 1] != arr[mid]) {
                    return mid;
                }
                high = mid - 1;
            }
        }
        return -1;
    }
}
```

#### 🎯 Why this logic works:
Since the array is sorted, find the **first occurrence** of the candidate element (the one at the middle). If it truly is a majority element, then the index at `firstOcc + n/2` **must** also contain that same element.

**Example:** `arr = {20, 30, 40, 50, 50, 50, 50}`, `n = 7`
1. `mid = 3`, `majorityEle = 50`
2. `firstOcc(50)` returns index `3`
3. `lastOcc = 3 + (7/2) = 6`
4. `arr[6]` is `50` → **Majority Element Verified!** 

---

<a id="8-count-1s-in-a-sorted-binary-array"></a>
## 8. Count 1's in a Sorted Binary Array ⚡

**🎯 Practice Problem:** [GFG — Count Zeros (Count 1's in Binary Array)](https://www.geeksforgeeks.org/problems/count-the-zeros2550/1) ⚡

### Problem Statement

Given a sorted binary array (containing only 0s and 1s), count the number of 1s in the array.

### Examples

**Example 1:**
- **Input:** Array: `{0, 0, 0, 1, 1, 1, 1}`
- **Output:** `4`

**Example 2:**
- **Input:** Array: `{1, 1, 1, 1, 1, 1, 1}`
- **Output:** `7`

**Example 3:**
- **Input:** Array: `{0, 0, 0, 0, 0, 0, 0}`
- **Output:** `0`

### Approach

Since the array is sorted, we can find the last occurrence of 0. The count of 1s = `length - (last index of 0 + 1)`.

**Algorithm:**
- If `arr[mid] == 0`, check in the right part
- If `arr[mid] == 1` and (`mid == 0` or `arr[mid-1] == 0`), this is the first occurrence of 1
- Otherwise, check in the left part

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 0, 0, 0, 0, 1, 1, 1 };
        int result = countOcc(arr);
        System.out.println(result);
    }

    private static int countOcc(int[] arr) {
        int low = 0, high = arr.length - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] == 0) {
                low = mid + 1;
            } else {
                if (mid == 0 || arr[mid - 1] == 0) {
                    return arr.length - mid;
                }
                high = mid - 1;
            }
        }
        return 0;
    }
}
```

---

<a id="9-square-root-of-a-number"></a>
## 9. Square Root of a Number ⚡

**🎯 Practice Problem:** [LeetCode 69 — Sqrt(x)](https://leetcode.com/problems/sqrtx) ⚡ | [GFG — Square root of a number](https://www.geeksforgeeks.org/problems/square-root/1) ⚡

### Problem Statement

Given a number N, if N is a perfect square, return its square root. Otherwise, return the floor of the square root. Do not use any pre-defined method/function.

### Examples

**Example 1:**
- **Input:** `N = 4`
- **Output:** `2`

**Example 2:**
- **Input:** `N = 14`
- **Output:** `3`

**Example 3:**
- **Input:** `N = 25`
- **Output:** `5`

**Algorithm:**
1. Start with `i = 1` and increment while `i * i <= n`
2. When the loop exits, `i - 1` is the floor of the square root

```java
// naive solution
public class Test {
    private static int sqrt(int n) {
        int i = 1;
        while (i * i <= n) {
            i++;
        }
        return i - 1;
    }

    public static void main(String[] args) {
        System.out.println(sqrt(15));
    }
}
```

**⚡ Time Complexity:** O(√n)    
**💾 Auxiliary Space:** O(1)

### Optimized Approach using Binary Search

⚡ We can optimize this to O(log n) using binary search. For numbers greater than or equal to 4, the square root will always be less than or equal to `n / 2`.

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(sqrt(15));
    }

    private static int sqrt(int n) {
        if (n == 0 || n == 1) {
            return n;
        }
        int low = 1, high = n / 2, res = -1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            long product = (long) mid * mid; // cast to long to avoid overflow
            if (product == n) {
                return mid;
            } else if (product > n) {
                high = mid - 1;
            } else {
                low = mid + 1;
                res = mid;
            }
        }
        return res;
    }
}
```

**⚡ Time Complexity:** O(log n)    
**💾 Auxiliary Space:** O(1)

> ⚠️ **Overflow Warning:** Always use `long product = (long) mid * mid` — **not** `int product = mid * mid`. For large inputs (e.g. `x = 2,147,395,599`), `mid` can exceed `~46,340`, and `mid * mid` overflows `int` (max `~2.1B`), producing negative or garbage values and causing completely wrong results. Note that `(long)(mid * mid)` does **not** fix this — the overflow happens before the cast. You must cast `mid` first: `(long) mid * mid`.

The algorithm narrows down the potential square root value by repeatedly dividing the search range in half, efficiently finding the floor value. This approach finds the largest integer `x` such that `x² ≤ n`.

---

<a id="10-unbounded-binary-search-search-in-an-infinite-sorted-array"></a>
## 10. Unbounded Binary Search (Search in an Infinite Sorted Array) ⚡

### Problem Statement

Given an infinite sorted array (we cannot use `array.length`), find the index of a target element X.

### Examples

**Example 1:**
- **Input:** Array: `{1, 10, 15, 20, 40, 80, 90, 100, 120, 500, …}`, Target: `100`
- **Output:** `7`

**Example 2:**
- **Input:** Array: `{20, 40, 100, 300, …}`, Target: `50`
- **Output:** `-1`

### Naive Approach

**Algorithm:**
1. Start from index 0 and check each element sequentially
2. If the element equals the target, return the index
3. If the element exceeds the target, return -1 (since the array is sorted, the target cannot appear later)

```java
public class Test {
    // naive solution
    private static int search(int[] arr, int x) {
        int i = 0;
        while (true) {
            if (arr[i] == x) {
                return i;
            }
            if (arr[i] > x) {
                return -1;
            }
            i++;
        }
    }

    public static void main(String[] args) {
        int[] arr = { 1, 10, 15, 20, 40, 80, 90, 100, 120, 500 };
        System.out.println(search(arr, 40));
    }
}
```

**⚡ Time Complexity:** O(position)    
**💾 Auxiliary Space:** O(1)

### Optimized Approach using Unbounded Binary Search

⚡ We can optimize this to O(log position) using unbounded binary search:

1. Start from index 1, then go to indices 2, 4, 8, 16, ... (exponential search)
2. Continue while `arr[i] < x`
3. Once `arr[i] >= x`, the element must be in the range `[(i/2) + 1, i-1]`
4. Apply binary search on this range

```java
public class Test {
    private static int search(int[] arr, int x) {
        if (arr[0] == x) {
            return 0;
        }
        int i = 1;
        while (arr[i] < x) {
            i = i * 2;
        }
        if (arr[i] == x) {
            return i;
        }
        return binarySearch(arr, (i / 2) + 1, i - 1, x);
    }

    private static int binarySearch(int[] arr, int low, int high, int x) {
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] > x) {
                high = mid - 1;
            } else if (arr[mid] < x) {
                low = mid + 1;
            } else {
                return mid;
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        int[] arr = { 1, 10, 15, 20, 40, 80, 90, 100, 120, 500 };
        System.out.println(search(arr, 40)); // 4
    }
}
```

**⚡ Time Complexity:** O(log position)    
**💾 Auxiliary Space:** O(1)

> **Note:** This algorithm is commonly known as **Unbounded Binary Search** or **Exponential Search**.

---

<a id="11-search-in-a-sorted-rotated-array"></a>
## 11. Search in a Sorted Rotated Array — LC 33 🔥🔥

**🎯 Practice Problems:** 🔥🔥

> **LC 33** — [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/description/)  
> **GFG** — [Search in a Rotated Array](https://www.geeksforgeeks.org/problems/search-in-a-rotated-array4618/1) *(marked from the LC 33 solve — same spec)*  
> ⚖️ **Same spec** — distinct elements, return the index of the key or `-1`.

### Problem Statement

Given a sorted rotated array (distinct elements, no duplicates) and a target value, find the index of the target. Return -1 if not found.

### Examples

**Example 1:**
- **Input:** Array: `{10, 20, 30, 40, 50, 8, 9}`, Target: `30`
- **Output:** `2`

**Example 2:**
- **Input:** Array: `{100, 200, 300, 10, 20}`, Target: `40`
- **Output:** `-1`

### Approach

**Key Observation:** In a sorted rotated array, at least one half (left or right) will always be sorted.

**Algorithm:**
1. Find the middle element
2. Determine which half is sorted:
   - If `arr[low] <= arr[mid]`, the left half is sorted
   - Otherwise, the right half is sorted
3. Check if target is in the sorted half:
   - If left half is sorted and `arr[low] <= target < arr[mid]`, search left
   - If right half is sorted and `arr[mid] < target <= arr[high]`, search right
   - Otherwise, search the other half

**⚡ Time Complexity:** O(log n)    
**💾 Auxiliary Space:** O(1)

<img src="img/rotated_array_search.png" alt="Search in Rotated Sorted Array — identifying sorted half and rotation point with lo/mid/hi" width="700">

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 10, 20, 40, 60, 5, 8 };
        System.out.println(binarySearch(arr, 40)); // 2
    }

    private static int binarySearch(int[] arr, int x) {
        int low = 0, high = arr.length - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] == x) {
                return mid;
            }
            // left half is sorted
            if (arr[low] <= arr[mid]) {
                // check element present in this part?
                if (arr[low] <= x && x < arr[mid]) {
                    high = mid - 1; // yes => check in left half
                } else {
                    low = mid + 1; // no => right half
                }
            }
            // right half is sorted
            else {
                // check element present in this part?
                if (arr[mid] < x && x <= arr[high]) {
                    low = mid + 1; // yes => check in right half
                } else {
                    high = mid - 1; // no => left half
                }
            }
        }
        return -1;
    }
}
```

### 🧪 Dry Run

**Input:** `arr = {10, 20, 30, 40, 50, 8, 9}`, `target = 9`

```
Index:   0   1   2   3   4   5  6
Array: [ 10, 20, 30, 40, 50,  8, 9 ]
```

**Iteration 1:** `low=0, high=6`
```
Index:   0   1   2   3   4   5  6
Array: [ 10, 20, 30, 40, 50,  8, 9 ]
         ↑           ↑           ↑
        low          mid        high

mid = 0 + (6-0)/2 = 3  →  arr[3] = 40  ≠  9

arr[low]=10 <= arr[mid]=40  →  LEFT half [0..2] is sorted
Is target in left half? 9 >= arr[0]=10 && 9 < arr[3]=40  →  NO (9 < 10)
→ Search right half:  low = mid + 1 = 4
```

**Iteration 2:** `low=4, high=6`
```
Index:   0   1   2   3   4   5  6
Array: [ 10, 20, 30, 40, 50,  8, 9 ]
                         ↑   ↑  ↑
                        low mid high

mid = 4 + (6-4)/2 = 5  →  arr[5] = 8  ≠  9

arr[low]=50 <= arr[mid]=8?  NO  →  RIGHT half [5..6] is sorted
Is target in right half? 9 > arr[mid]=8 && 9 <= arr[high]=9  →  YES
→ Search right half:  low = mid + 1 = 6
```

**Iteration 3:** `low=6, high=6`
```
Index:   0   1   2   3   4   5  6
Array: [ 10, 20, 30, 40, 50,  8, 9 ]
                                ↑
                           low=mid=high

mid = 6 + (6-6)/2 = 6  →  arr[6] = 9  ==  9  ✅
→ return 6
```

**Result:** Target `9` found at **index 6** ✅

<a id="variant-search-in-rotated-array-with-duplicates"></a>
### Variant: Search in Rotated Array with Duplicates ⚡

**🎯 Practice Problem:** [LeetCode 81 — Search in Rotated Sorted Array II](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/description/) ⚡

Same problem but the array may contain duplicate elements. Return `true` if target exists, `false` otherwise.

**Examples:**

**Example 1:**
- **Input:** Array: `[2,5,6,0,0,1,2]`, Target: `0`
- **Output:** `true`

**Example 2:**
- **Input:** Array: `[2,5,6,0,0,1,2]`, Target: `3`
- **Output:** `false`

**Additional Handling:** When `arr[low] == arr[mid] == arr[high]`, we cannot determine which half is sorted. In this case, increment `low` and decrement `high`.

> ⚖️ **LC 33 vs LC 81 — this one `if` is the only difference.** The rest of the code is the same.  
> **Why it is needed:** in `[1, 0, 1, 1, 1]` with target `0`, we get `l = 0`, `mid = 2`, `h = 4`, and all three are `1`. LC 33's check `nums[l] <= nums[mid]` says "left half is sorted". But it is not — the `0` is hidden there. The target is not in `[1, 1]`, so the code moves `l = mid + 1` and misses the `0`.  
> **Why shrinking both ends is safe:** `nums[mid] != target` was checked first, and `nums[l] == nums[h] == nums[mid]`, so neither end can be the target.  
> **Cost:** worst case becomes **O(n)** (e.g. all `1`s and one `0`), not O(log n). LC 33 has distinct elements, so it never needs this step.

**Algorithm:**
1. Use binary search with `low` and `high` pointers
2. If `arr[low] == arr[mid] == arr[high]`, shrink both ends by one (ambiguous case with duplicates)
3. Determine which half is sorted and check if the target lies in that sorted half
4. Narrow the search to the appropriate half based on the comparison

```java
class Solution {
    public boolean search(int[] nums, int target) {
        int l = 0, h = nums.length - 1;
        while (l <= h) {
            int mid = l + (h - l) / 2;
            if (nums[mid] == target) {
                return true;
            }
            if (nums[l] == nums[mid] && nums[mid] == nums[h]) {
                l = l + 1;
                h = h - 1;
                continue;
            }
            // left half is sorted
            if (nums[l] <= nums[mid]) {
                if (nums[l] <= target && nums[mid] > target) {
                    h = mid - 1;
                } else {
                    l = mid + 1;
                }
            }
            // right half is sorted
            else {
                if (nums[mid] < target && nums[h] >= target) {
                    l = mid + 1;
                } else {
                    h = mid - 1;
                }
            }
        }
        return false;
    }
}
```

---

<a id="variant-find-minimum-in-rotated-sorted-array-"></a>
### Variant: Find Minimum in Rotated Sorted Array — LC 153 🔥🔥

**🎯 Practice Problem:** [LeetCode 153 — Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) 🔥🔥

---

**Problem Statement:**
Given an array of distinct integers `nums` that has been sorted in ascending order and then rotated between 1 and n times, find the minimum element. You must write an algorithm that runs in O(log n) time.

**Examples:**

**Example 1:**
- **Input:** `nums = [3, 4, 5, 1, 2]`
- **Output:** `1` — original array was `[1, 2, 3, 4, 5]`, rotated 3 times

**Example 2:**
- **Input:** `nums = [4, 5, 6, 7, 0, 1, 2]`
- **Output:** `0` — original array was `[0, 1, 2, 3, 4, 5, 6, 7]`, rotated 4 times

**Example 3:**
- **Input:** `nums = [11, 13, 15, 17]`
- **Output:** `11` — array was not rotated (or rotated 4 times = full cycle)

---

**Key Insight:**

The minimum element is always at the **rotation point** — the single index where the sorted order "breaks". Compare `nums[mid]` with the **last element** `nums[n - 1]`:

- If `nums[mid] <= nums[n - 1]` → `mid` is in the lower, right-hand sorted part. The minimum is the **first** index of that part, so `mid` is a **candidate**: save it, then look left (`high = mid - 1`).
- If `nums[mid] > nums[n - 1]` → `mid` is in the higher, left-hand part. The minimum is to the right (`low = mid + 1`).

> ⚠️ **Compare with `nums[n - 1]`, not `nums[high]`.** In the one template, `high` moves *past* saved candidates (`high = mid - 1`), so `nums[high]` may no longer be in the right-hand part. `nums[n - 1]` never moves. The condition `nums[i] <= nums[n - 1]` is `false … false, true … true` across the array — and the minimum is the first `true`.

**Dry Run — `[4, 5, 6, 7, 0, 1, 2]`** (`nums[n-1] = 2`):

```
low=0, high=6, mid=3  → nums[3]=7 > 2   → left part        → low=4
low=4, high=6, mid=5  → nums[5]=1 <= 2  → candidate ans=5  → high=4
low=4, high=4, mid=4  → nums[4]=0 <= 2  → candidate ans=4  → high=3
low=4 > high=3        → loop ends → answer = nums[ans] = nums[4] = 0
```

---

**Java Solution:**

```java
public int findMin(int[] nums) {
    int n = nums.length;
    int low = 0, high = n - 1, ans = n - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (nums[mid] <= nums[n - 1]) {   // mid is in the right (lower) part → candidate
            ans = mid;
            high = mid - 1;               // look for an earlier index of that part
        } else {                          // mid is in the left (higher) part
            low = mid + 1;
        }
    }

    return nums[ans];
}
```

**⚡ Time Complexity:** O(log n)
**💾 Auxiliary Space:** O(1)

---

**How This Differs from LC 33 (Search in Rotated Sorted Array):**

| Aspect | LC 33 | LC 153 |
|---|---|---|
| Goal | Find index of a target value | Find the minimum value |
| Termination | `nums[mid] == target` | range empty — answer is the saved `ans` |
| Comparison used | `nums[mid]` vs `target` + sorted-half check | `nums[mid]` vs `nums[n - 1]` only |

> **Rotation count bonus:** The index at which the minimum is found (`ans` after the loop) also answers *"how many times was the array rotated?"* — the array was rotated exactly `low` times.

---

<a id="12-find-peak-element-in-an-unsorted-array"></a>
## 12. Find Peak Element in an Unsorted Array 🔥

**🎯 Practice Problems:** 🔥

> **LC 162** — [Find Peak Element](https://leetcode.com/problems/find-peak-element/description/)  
> **GFG** — [Peak element](https://www.geeksforgeeks.org/problems/peak-element/1)  
> ⚠️ **Peak definition differs** — LC guarantees `nums[i] != nums[i+1]` (strict peak); GFG allows equal neighbours (peak = not smaller than both, `>=`).

### Problem Statement

A **peak element** is an element that is not smaller than its neighbors (greater than or equal to both left and right neighbors). For a given unsorted array, return one of its peak elements.

**Note:** For the first element, check only the right neighbor. For the last element, check only the left neighbor.

### Examples

**Example 1:**
- **Input:** Array: `{5, 10, 20, 15, 7}`
- **Output:** `20` (peak element)

**Example 2:**
- **Input:** Array: `{10, 20, 15, 5, 23, 90, 67}`
- **Output:** `20` or `90` (multiple peaks exist)

**Example 3:**
- **Input:** Array: `{80, 70, 60}`
- **Output:** `80` (first element is peak)

**Example 4:**
- **Input:** Array: `{80, 70, 90}`
- **Output:** `80` or `90` (both are peaks)

**Algorithm:**
1. Handle edge cases: single element, first element is peak, last element is peak
2. Traverse from index 1 to n-2, checking if each element is greater than or equal to both its neighbors
3. Return the first such peak element found

```java
// naive solution
public class Test {
    public static void main(String[] args) {
        int[] arr = { 5, 10, 20, 15, 7 };
        System.out.println(peakElement(arr)); // 20
    }

    private static int peakElement(int[] arr) {
        int n = arr.length;
        if (n == 1) return arr[0];
        if (arr[0] >= arr[1]) return arr[0]; // first element
        if (arr[n - 1] >= arr[n - 2]) return arr[n - 1]; // last element
        for (int i = 1; i < n - 1; i++) {
            if (arr[i - 1] <= arr[i] && arr[i] >= arr[i + 1]) {
                return arr[i];
            }
        }
        return -1;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

### Optimized Approach using Binary Search

⚡ We can optimize this to O(log n) using binary search, even though the array is not sorted!

**Key Insight:** If `arr[mid] < arr[mid+1]`, you are walking uphill, so there must be a peak in the right half. Otherwise `mid` itself or something to its left is a peak.

**Why it always works (invariant):** treat `arr[-1] = arr[n] = -∞`. Call `mid` a **candidate** when it goes downhill: `arr[mid] >= arr[mid + 1]`.

- Every index left of `low` goes **uphill** — we only move `low` past an uphill step. So `arr[low - 1] < arr[low]`.
- `ans` is always a **downhill** index, and `ans == high + 1` the whole time (both change together; we start with `high = n - 2`, `ans = n - 1`).
- When the loop ends, `low == high + 1 == ans`. So `ans` has uphill coming in from the left and downhill going out on the right — it is a peak.

<img src="img/find_peak_element.png" alt="Find Peak Element: binary search comparing arr[mid] with arr[mid+1] on {5,10,20,15,7} and the dry run [1,3,2,4,6,5]" width="700">

**Algorithm:**
1. Search only `0 … n-2`, so `arr[mid + 1]` always exists. Seed `ans = n - 1` (the last index is a peak if no earlier one is found)
2. Compare `arr[mid]` with its right neighbour `arr[mid+1]`
3. If `arr[mid] >= arr[mid+1]` (downhill), `mid` is a candidate: `ans = mid`, then look left (`high = mid - 1`)
4. Otherwise (uphill), a peak is on the right: `low = mid + 1`
5. When the loop ends, `ans` is a peak

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 5, 10, 20, 15, 7 };
        System.out.println(arr[peakElement(arr)]); // 20
    }

    // returns the index of a peak (LC 162 style)
    private static int peakElement(int[] arr) {
        int n = arr.length;
        int low = 0, high = n - 2, ans = n - 1;   // high = n-2 → arr[mid+1] always exists
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] >= arr[mid + 1]) {
                ans = mid;       // downhill → candidate; a peak is at mid or left of it
                high = mid - 1;
            } else {
                low = mid + 1;   // uphill → peak on the right
            }
        }
        return ans;
    }
}
```

**🧪 Dry Run — `arr = [1, 3, 2, 4, 6, 5]`** (`n = 6`)

This array has **two** peaks: index `1` (value `3`) and index `4` (value `6`). The problem accepts any peak.

| Index | 0 | 1 | 2 | 3 | 4 | 5 |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| Value | 1 | **3** | 2 | 4 | **6** | 5 |
| `arr[i] >= arr[i+1]`? | no ↗ | **yes ↘** | no ↗ | no ↗ | **yes ↘** | — (last) |

```
start: low=0, high=n-2=4, ans=n-1=5

low=0, high=4, mid=2 → arr[2]=2 vs arr[3]=4 → uphill   → peak on the right   → low=3
low=3, high=4, mid=3 → arr[3]=4 vs arr[4]=6 → uphill   → peak on the right   → low=4
low=4, high=4, mid=4 → arr[4]=6 vs arr[5]=5 → downhill → candidate ans=4     → high=3
low=4 > high=3       → loop ends → return ans = 4 (value 6) ✅
```

> **Why it skipped the peak at index 1:** the first `mid` was `2`, which is uphill (`2 < 4`). Going uphill guarantees a peak on the **right**, so the search threw away the left side, peak `3` included. That is fine — the problem asks for **any** peak, not the first one. Note also `low == high + 1 == ans` at the end, as the invariant says.

**⚡ Time Complexity:** O(log n)    
**💾 Auxiliary Space:** O(1)

---

<a id="13-two-pointer-approach"></a>
## 13. Two Pointer Approach 🔥🔥

👆 The two-pointer technique uses two pointers that traverse the array from different positions to solve problems efficiently.

```mermaid
graph LR
    A[Two Pointer Technique] --> B[Left Pointer]
    A --> C[Right Pointer]
    B --> D[Start: Index 0]
    C --> E[Start: Index n-1]
    D --> F[Move Forward]
    E --> G[Move Backward]
    F --> H[Meet in Middle]
    G --> H
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class A primary
    class B success
    class C danger
    class H secondary
```

<a id="a-pair-sum-in-unsorted-array"></a>
### a. Pair Sum in Unsorted Array — Hashing (LC 1 Two Sum) 🔥🔥

**🎯 Practice Problems:** 🔥🔥

> **LC 1** — [Two Sum](https://leetcode.com/problems/two-sum/)  
> **GFG** — [Pairs with 0 Sum](https://www.geeksforgeeks.org/problems/count-pairs-with-given-sum5022/1) ⚡  
> ⚠️ **Different outputs** — LC returns the indices of the one pair; GFG returns **every distinct value pair** summing to 0, sorted, no duplicates (variant ④).

> 💡 **Unsorted → hashing, not two pointers.** Sorting costs O(n log n) *and* destroys the indices LC 1 asks for; one hash pass is O(n). Two pointers only win when the array is **already sorted** (§13b).

All four variants are one idea — for each `x`, ask whether its complement `target - x` has **already been seen**:

| Variant | Store | Returns |
|---|---|---|
| ① Does a pair exist? 🔥 | `HashSet` of values | `true` / `false` |
| ② Indices of the pair (LC 1) 🔥🔥 | `HashMap` value → index | `[i, j]` |
| ③ Count all pairs ⚡ | `HashMap` value → frequency | count |
| ④ All **distinct** pairs, sorted (GFG) ⚡ | `HashMap` value → frequency | `[[a, b], …]` |

**① Pair exists — HashSet**

- **Input:** `{3, 2, 8, 15, -8}`, Sum: `17` → **Output:** `true` (pair: `15, 2`)

```java
private static boolean hasPair(int[] arr, int sum) {
    Set<Integer> seen = new HashSet<>();
    for (int x : arr) {
        if (seen.contains(sum - x)) {
            return true;
        }
        seen.add(x);
    }
    return false;
}
```

**② Return indices — LC 1 Two Sum**

| Input | Output |
|:---|:---|
| `nums = [2,7,11,15]`, `target = 9` | `[0,1]` |
| `nums = [3,2,4]`, `target = 6` | `[1,2]` |
| `nums = [3,3]`, `target = 6` | `[0,1]` |

```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> map = new HashMap<>(); // value -> index
        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];
            if (map.containsKey(complement)) {
                return new int[] { map.get(complement), i };
            }
            map.put(nums[i], i);
        }
        return new int[] { -1, -1 };
    }
}
```

> ⚠️ **Look up before you insert.** Checking the map *before* `put` is what stops `nums[i]` pairing with itself — with `[3, 2, 4]`, `target = 6`, inserting first would return `[0, 0]`.

**③ Count all pairs — frequency map**

- **Input:** `[1, 5, 7, -1, 5]`, target `6` → **Output:** `3` — `(1,5)`, `(7,-1)`, `(1,5)`

```java
private static int countPairs(int[] arr, int target) {
    Map<Integer, Integer> freq = new HashMap<>();
    int count = 0;
    for (int x : arr) {
        count += freq.getOrDefault(target - x, 0); // pairs x makes with earlier elements
        freq.merge(x, 1, Integer::sum);
    }
    return count;
}
```

**④ All distinct pairs summing to 0 — GFG Pairs with 0 Sum**

| Input | Output |
|:---|:---|
| `arr = [-1, 0, 1, 2, -1, -4]` | `[[-1, 1]]` |
| `arr = [6, 1, 8, 0, 4, -9, -1, -10, -6, -5]` | `[[-6, 6], [-1, 1]]` |

> 💡 **"Distinct pairs" is a question about values, not indices.** ③ counts `(1,5)` twice because two index pairs exist; here `[-1, 1]` appears once however many `-1`s there are. So build the frequency map first, then walk the **distinct keys** — each pair is emitted exactly once, from its negative side.

```java
public List<List<Integer>> getPairs(int[] arr) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int x : arr) {
        freq.merge(x, 1, Integer::sum);
    }
    List<List<Integer>> result = new ArrayList<>();
    for (int x : freq.keySet()) {
        if (x < 0 && freq.containsKey(-x)) {      // emit from the negative side only
            result.add(Arrays.asList(x, -x));
        }
    }
    if (freq.getOrDefault(0, 0) >= 2) {           // 0 pairs with itself only if it occurs twice
        result.add(Arrays.asList(0, 0));
    }
    result.sort((p, q) -> Integer.compare(p.get(0), q.get(0)));
    return result;
}
```

> ⚠️ **Two traps.** ① `[0, 0]` needs **two** zeros — a single `0` is its own complement, the same self-pairing bug the look-up-before-insert rule prevents in ②. ② `HashMap` iteration order is arbitrary, so the final sort is required, not cosmetic.
>
> **Generalised to any `target`:** emit `[x, target - x]` when `x < target - x` and both are present; when `x == target - x`, require `freq ≥ 2`.  
>
> **Alternative — sort + two pointers:** sort, then close in from both ends, skipping runs of equal values after each match. O(n log n), O(1) extra, and output comes out sorted for free. It is exactly the inner loop of **3Sum (§13e)** — if you can write the duplicate-skip here, 3Sum is this plus one outer loop.

**⚡ Time Complexity:** O(n) for ①–③ · O(n + k log k) for ④ (k = pairs found)
**💾 Auxiliary Space:** O(n)

<a id="b-pair-sum-in-sorted-array"></a>
### b. Pair Sum in Sorted Array — Two Pointers (LC 167) 🔥

**🎯 Practice Problem:** [LeetCode 167 — Two Sum II — Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) 🔥

**Problem Statement**

Given a sorted array and a number x, determine if there exists a pair with sum equal to x.

**Examples**

**Example 1:**
- **Input:** Array: `{2, 5, 8, 12, 30}`, Sum: `17`
- **Output:** `Yes` (pair: `5, 12`)

**Example 2:**
- **Input:** Array: `{3, 8, 13, 18}`, Sum: `14`
- **Output:** `No`

**Example 3:**
- **Input:** Array: `{2, 4, 8, 9, 11, 12, 20, 30}`, Sum: `23`
- **Output:** `Yes` (pair: `11, 12`)

**Algorithm Steps:**

1. Initialize two pointers: `left = 0`, `right = n-1`
2. While `left < right`:
   - If `arr[left] + arr[right] == sum`, return `true`
   - If `arr[left] + arr[right] > sum`, decrement `right`
   - If `arr[left] + arr[right] < sum`, increment `left`
3. Return `false` if no pair found

**① Loop guard and the hit case — the two ways the scan *ends*:**

```mermaid
flowchart LR
    A[Start: Sorted Array] --> B[left = 0<br/>right = n-1]
    B --> C{left < right?}
    C -->|No| Z[Return false]
    C -->|Yes| D[sum = arr left + arr right]
    D --> E{sum == target?}
    E -->|Yes| F[Return true: Pair Found!]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class A primary
    class F success
    class Z danger
    class E secondary
```

**② The miss case — move the pointer that can possibly help, then loop back:**

```mermaid
flowchart LR
    E{sum == target?} -->|No| G{sum > target?}
    G -->|Yes| H[right--]
    G -->|No| I[left++]
    H --> C{left < right?}
    I --> C

    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class E,G secondary
    class H,I warning
    class C warning
```

> `left < right?` and `sum == target?` appear in both diagrams — they are the loop's two ends. The whole correctness argument lives in ②: because the array is sorted, a too-large sum can only shrink by moving `right` in, and a too-small sum only by moving `left` out, so no pair is ever skipped.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 2, 5, 8, 12, 30 };
        int sum = 17;
        System.out.println(isPair(arr, sum)); // true
    }

    private static boolean isPair(int[] arr, int sum) {
        int left = 0;
        int right = arr.length - 1;
        while (left < right) {
            int currentSum = arr[left] + arr[right];
            if (currentSum > sum) {
                right--;
            } else if (currentSum < sum) {
                left++;
            } else {
                return true;
            }
        }
        return false;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

**LC 167 version** — same loop, but return the **1-indexed** positions instead of `true`:

| Input | Output |
|:---|:---|
| `numbers = [2,7,11,15]`, `target = 9` | `[1,2]` |
| `numbers = [2,3,4]`, `target = 6` | `[1,3]` |
| `numbers = [-1,0]`, `target = -1` | `[1,2]` |

```java
class Solution {
    public int[] twoSum(int[] numbers, int target) {
        int left = 0, right = numbers.length - 1;
        while (left < right) {
            int sum = numbers[left] + numbers[right];
            if (sum == target) {
                return new int[] { left + 1, right + 1 };
            } else if (sum > target) {
                right--;
            } else {
                left++;
            }
        }
        return new int[] { -1, -1 };
    }
}
```

<a id="c-count-pairs-in-sorted-array"></a>
### c. Count All Pairs in Sorted Array — Two Pointers ⚡

**🎯 Practice Problem:** [GFG — Pair with Given Sum in a Sorted Array](https://www.geeksforgeeks.org/problems/pair-with-given-sum-in-a-sorted-array4940/1) ⚡

**Problem Statement**

Given a **sorted** array (duplicates allowed) and a target, count the pairs `i < j` with `arr[i] + arr[j] == target`.

**Examples:**
- `[-1, 1, 5, 5, 7]`, target `6` → `3` — `(-1,7)`, `(1,5)`, `(1,5)`
- `[1, 1, 1, 1]`, target `2` → `6` — every one of the C(4,2) index pairs

**Why §13b's loop is not enough:** on a hit it moves both pointers by one, so each hit counts **one** pair. With duplicates, one hit stands for a whole *block* of pairs — `[1,1,1,1]` would count 2 instead of 6.

**Algorithm** — on a hit, count the runs instead of stepping:
1. `arr[left] != arr[right]` → count the run of `arr[left]` values (`cl`) and the run of `arr[right]` values (`cr`); they form `cl × cr` pairs. Skip both runs.
2. `arr[left] == arr[right]` → every element between them is the same value: `k = right - left + 1` elements give `k(k-1)/2` pairs. Stop.
3. Sum too small → `left++`; too large → `right--`.

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(countPairs(new int[] { -1, 1, 5, 5, 7 }, 6)); // 3
        System.out.println(countPairs(new int[] { 1, 1, 1, 1 }, 2));     // 6
    }

    private static int countPairs(int[] arr, int target) {
        int left = 0, right = arr.length - 1, count = 0;
        while (left < right) {
            int sum = arr[left] + arr[right];
            if (sum < target) {
                left++;
            } else if (sum > target) {
                right--;
            } else if (arr[left] == arr[right]) {
                int k = right - left + 1;       // everything in between is equal too
                count += k * (k - 1) / 2;
                break;
            } else {
                int lv = arr[left], rv = arr[right], cl = 0, cr = 0;
                while (arr[left] == lv) {        // run of the smaller value
                    cl++;
                    left++;
                }
                while (arr[right] == rv) {       // run of the larger value
                    cr++;
                    right--;
                }
                count += cl * cr;
            }
        }
        return count;
    }
}
```

**⚡ Time Complexity:** O(n) — each index is passed once
**💾 Auxiliary Space:** O(1)

<details>
<summary><b>🤔 Doubt: What does the last <code>else</code> do?</b></summary>

It runs on a **hit** (`sum == target`) where the two values are **different** (`arr[left] != arr[right]`). With duplicates, one hit stands for many pairs. So it counts **every** pair the two blocks of equal values can make, not just one.

**Line by line:**

| Line | What it does |
|:---|:---|
| `lv = arr[left], rv = arr[right]` | Save the two values that matched. `cl` / `cr` will count their copies. |
| `while (arr[left] == lv)` | Walk `left` forward over every copy of `lv`. It stops on the first bigger value. |
| `while (arr[right] == rv)` | Walk `right` backward over every copy of `rv`. It stops on the first smaller value. |
| `count += cl * cr` | Any copy of `lv` pairs with any copy of `rv`, and each pair sums to `target`. |

**Example — `[1, 1, 2, 3, 5, 5, 5]`, target `6`:**

```
left=0, right=6 → 1 + 5 = 6, values differ → else
   lv=1: indices 0,1 are 1   → cl=2, left stops at 2
   rv=5: indices 6,5,4 are 5 → cr=3, right stops at 3
   count += 2 × 3 = 6
left=2, right=3 → 2 + 3 = 5 < 6 → left++
left=3, right=3 → loop ends → answer 6
```

Six pairs: each of the two `1`s with each of the three `5`s. §13b's loop moves each pointer one step per hit, so it would count only **2**.

**Why both blocks can be skipped:** `lv` can only pair with `target - lv = rv`, and every `rv` is now used up. The same is true the other way round. So no pair is lost.

**Why the inner `while` loops cannot go out of bounds:** they have no `left < right` check, and they do not need one. The `left` loop stops at the `rv` block at the latest, because `rv != lv`. The `right` loop stops at the `lv` block at the latest. This only holds because the `arr[left] == arr[right]` branch comes **first**. If `lv == rv`, the `left` loop could run off the end of the array. That is why the equal case has its own branch: everything between the two ends is the same value, so it adds `k(k-1)/2` and stops.

---

</details>
<br/>

<a id="d-triplet-sum-exists"></a>
### d. Triplet Sum Exists (Sorted / Unsorted) ⚡

**🎯 Practice Problem:** [GFG — Triplet Sum in Array](https://www.geeksforgeeks.org/problems/triplet-sum-in-array-1587115621/1) ⚡

**Problem Statement**

Given an array (sorted **or unsorted**) and a target, determine if there exists a triplet whose sum equals the target. Return `true` / `false`.

**Examples:**
- **Sorted input:** Array: `{2, 3, 4, 8, 9, 20, 40}`, Sum: `32` → `true` (triplet: `4, 8, 20`)
- **Unsorted input (GFG):** Array: `{1, 4, 45, 6, 10, 8}`, Sum: `13` → `true` (triplet: `1, 4, 8`)
- **Unsorted input (GFG):** Array: `{40, 20, 10, 3, 6, 7}`, Sum: `24` → `false`

> 💡 **Unsorted input changes nothing asymptotically** — sort first (O(n log n)), then run the sorted-array solution (O(n²)). Total stays O(n²). Or skip sorting and use a hash set per fixed element (second solution below).

**Approach**

**Naive Solution:** Three nested loops - O(n³) time complexity.

**Optimized Solution:** O(n²) using two-pointer technique:
0. If the array is unsorted, sort it first — `Arrays.sort(arr)`
1. Fix each element as the first element of the triplet
2. For each fixed element, use two-pointer approach to find a pair in the remaining array with sum = `target - arr[i]`

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 2, 3, 4, 8, 9, 20, 40 };
        int sum = 32;
        System.out.println(hasTriplet(arr, sum)); // true
    }

    private static boolean hasTriplet(int[] arr, int sum) {
        Arrays.sort(arr); // no-op cost on sorted input; required for unsorted
        for (int i = 0; i < arr.length; i++) {
            if (isPair(arr, i + 1, arr.length - 1, sum - arr[i])) {
                return true;
            }
        }
        return false;
    }

    private static boolean isPair(int[] arr, int left, int right, int sum) {
        while (left < right) {
            int currentSum = arr[left] + arr[right];
            if (currentSum > sum) {
                right--;
            } else if (currentSum < sum) {
                left++;
            } else {
                return true;
            }
        }
        return false;
    }
}
```

**⚡ Time Complexity:** O(n²)    
**💾 Auxiliary Space:** O(1)

**Alternative — Hash Set (no sorting):** fix `arr[i]`, then run hash-set Two Sum on `arr[i+1..]` for `target - arr[i]`.

```java
public static boolean hasTripletSum(int[] arr, int target) {
    for (int i = 0; i < arr.length; i++) {
        if (twoSum(arr, target - arr[i], i + 1)) {
            return true;
        }
    }
    return false;
}

private static boolean twoSum(int[] arr, int sum, int start) {
    Set<Integer> seen = new HashSet<>();
    for (int j = start; j < arr.length; j++) { // ⚠️ must start at `start`, not 0
        if (seen.contains(sum - arr[j])) {
            return true;
        }
        seen.add(arr[j]);
    }
    return false;
}
```

**⚡ Time Complexity:** O(n²)    
**💾 Auxiliary Space:** O(n)

<details>
<summary><b>🐛 Bug: Inner loop starting at 0 reuses the fixed element</b></summary>

If `twoSum` scans from index `0` instead of `start`, the fixed `arr[i]` (and every element before it) can be picked again. `arr = [1, 2, 4]`, `target = 4` → returns `true` via `1 + 1 + 2`, though the only triplet sums to 7. The GFG examples don't catch it — they all have a real triplet or none even with reuse.

---

</details>
<br/>

<a id="e-3sum-all-unique-triplets"></a>
### e. 3Sum — All Unique Triplets (LC 15) 🔥🔥

**🎯 Practice Problems:** 🔥🔥

> **LC 15** — [3Sum](https://leetcode.com/problems/3sum/) 🔥🔥  
> **LC 18** — [4Sum](https://leetcode.com/problems/4sum/) ⚡ — see [Variant: 4Sum](#variant-4sum-lc-18)  
> ⚖️ **Same pattern, one more level** — 4Sum wraps 3Sum in another outer loop, with the same duplicate skip at every level.

**Problem Statement**

Return all **unique** triplets `[a, b, c]` (by value) with `a + b + c == 0`. The same triplet of values must not appear twice, even if it can be formed from different indices.

| Input | Output |
|:---|:---|
| `nums = [-1,0,1,2,-1,-4]` | `[[-1,-1,2],[-1,0,1]]` |
| `nums = [0,1,1]` | `[]` |
| `nums = [0,0,0]` | `[[0,0,0]]` |

**Approach** — §13d plus **duplicate skipping**, which is the whole difficulty:
1. Sort. Fix `nums[i]`; skip it if it equals `nums[i-1]` (that first value already produced every triplet it can). Optional: stop early once `nums[i] > 0` — the array is sorted, so `left` and `right` are also positive and no sum can reach 0
2. Two pointers on `i+1 .. n-1` for pairs summing to `-nums[i]`
3. On a hit, record it, then move `left` past all copies of `nums[left]` and `right` past all copies of `nums[right]`

```java
class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> result = new ArrayList<>();
        for (int i = 0; i < nums.length - 2; i++) {
            if (i > 0 && nums[i] == nums[i - 1]) continue; // skip duplicate pivots
            if (nums[i] > 0) break;   // optional: sorted, so no triplet can sum to 0
            int left = i + 1, right = nums.length - 1;
            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];
                if (sum == 0) {
                    result.add(Arrays.asList(nums[i], nums[left], nums[right]));
                    while (left < right && nums[left] == nums[left + 1]) left++;
                    while (left < right && nums[right] == nums[right - 1]) right--;
                    left++;
                    right--;
                } else if (sum < 0) {
                    left++;
                } else {
                    right--;
                }
            }
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(n²)
**💾 Auxiliary Space:** O(1) excluding the output (sorting aside)

<details>
<summary><b>🐛 Bug: Without the skips, the same triplet is returned twice</b></summary>

Drop the two skip steps and `[-1,0,1,2,-1,-4]` (sorted: `[-4,-1,-1,0,1,2]`) returns `[-1,0,1]` **twice** — once for the pivot at index 1 and again for the equal pivot at index 2. LC 15 rejects it. The `i > 0` guard matters too: `nums[i] == nums[i-1]` without it reads `nums[-1]`.

---

</details>
<br/>

<a id="variant-4sum-lc-18"></a>
#### Variant: 4Sum (LC 18) ⚡

Return all **unique** quadruplets `[a, b, c, d]` with `a + b + c + d == target`. Same as 3Sum with **one more outer loop**: fix `nums[i]`, then run 3Sum on `i+1 .. n-1` for `target - nums[i]`.

| Input | Output |
|:---|:---|
| `nums = [1,0,-1,0,-2,2]`, `target = 0` | `[[-2,-1,1,2],[-2,0,0,2],[-1,0,0,1]]` |
| `nums = [2,2,2,2,2]`, `target = 8` | `[[2,2,2,2]]` |

> 📌 **Interview role:** usually a **follow-up** after 3Sum ("now 4 — now k"), not a first question. Get 3Sum solid first; then be able to *say* the two traps below and the `kSum` idea.

```java
class Solution {
    public List<List<Integer>> fourSum(int[] nums, int target) {
        Arrays.sort(nums);
        int n = nums.length;
        List<List<Integer>> result = new ArrayList<>();
        for (int i = 0; i < n - 3; i++) {
            if (i > 0 && nums[i] == nums[i - 1]) {
                continue;                                   // skip duplicate first value
            }
            if ((long) nums[i] + nums[i + 1] + nums[i + 2] + nums[i + 3] > target) {
                break;                                      // smallest quad from here is too big
            }
            if ((long) nums[i] + nums[n - 3] + nums[n - 2] + nums[n - 1] < target) {
                continue;                                   // largest quad with nums[i] is too small
            }
            threeSum(nums, i + 1, (long) target - nums[i], nums[i], result);
        }
        return result;
    }

    // all unique triplets in nums[start..n-1] summing to target, each added with `first`
    private void threeSum(int[] nums, int start, long target, int first, List<List<Integer>> result) {
        int n = nums.length;
        for (int j = start; j < n - 2; j++) {
            if (j > start && nums[j] == nums[j - 1]) {
                continue;                                   // j > start, NOT j > 0
            }
            if ((long) nums[j] + nums[j + 1] + nums[j + 2] > target) {
                break;
            }
            if ((long) nums[j] + nums[n - 2] + nums[n - 1] < target) {
                continue;
            }
            int left = j + 1, right = n - 1;
            while (left < right) {
                long sum = (long) nums[j] + nums[left] + nums[right];
                if (sum == target) {
                    result.add(List.of(first, nums[j], nums[left], nums[right]));
                    while (left < right && nums[left] == nums[left + 1]) {
                        left++;
                    }
                    while (left < right && nums[right] == nums[right - 1]) {
                        right--;
                    }
                    left++;
                    right--;
                } else if (sum < target) {
                    left++;
                } else {
                    right--;
                }
            }
        }
    }
}
```

**⚡ Time Complexity:** O(n³) — this is the expected answer. The pruning makes it faster in practice, not in Big-O.  
**💾 Auxiliary Space:** O(1) excluding the output (sorting aside)

**Changes from a first draft, and why:**
- Loops run to `n - 3` and `n - 2`. So `nums[i + 3]` / `nums[j + 2]` always exist, and no `nums.length < 4` check is needed — the loop simply does not run.
- `threeSum` adds each quad straight into `result`. No temporary list of triplets, and no copy per result.
- Pruning at **both** levels, not only the outer one.

<details>
<summary><b>🐛 Bug: Two traps that 3Sum hides</b></summary>

**1. The inner duplicate skip must use `j > start`, not `j > 0`.**
On the first inner step `j == start`, so `nums[j - 1]` is the **outer** value `nums[i]` — not part of the inner range. If the two are equal, the inner value is wrongly skipped.
- `[2, 2, 2, 2, 2]`, target `8` → with `j > 0` every inner `2` is skipped → returns `[]` instead of `[[2,2,2,2]]`.
- Rule: a level may only compare with the previous element **in its own range**. In 3Sum the range starts at `0`, so `i > 0` and `i > start` are the same check — that is why 3Sum never shows the bug.

**2. Int overflow.** LC 18 allows `-10⁹ ≤ nums[i], target ≤ 10⁹`. Four values can reach `4 × 10⁹`; `int` max is about `2.147 × 10⁹`.
- `[10⁹, 10⁹, 10⁹, 10⁹]`, target `-294967296` → with an `int` sum, `3 × 10⁹` wraps around and a fake quad is returned.
- Fix: `long` for the inner target (`(long) target - nums[i]`) **and** for every sum, including the pruning sums.

---

</details>
<br/>

<details>
<summary><b>💡 Insight: Extend it to kSum</b></summary>

The follow-up answer is one recursive function. Each level fixes one value, skips duplicates **within its own range**, and calls itself with `k - 1`. When `k == 2`, it runs the two-pointer loop. Time is O(n^(k-1)).

A pair-sum hash map ("meet in the middle") is O(n²) on average for 4Sum. But removing duplicate quads and keeping the two pairs on different indices is messy, and interviewers do not expect it. Mention it in one line only if they ask for better than O(n³).

---

</details>
<br/>

<a id="f-container-with-most-water"></a>
### f. Container With Most Water (LC 11) 🔥

**🎯 Practice Problem:** [LeetCode 11 — Container With Most Water](https://leetcode.com/problems/container-with-most-water/) 🔥

> 💡 Two pointers from both ends. Area = `min(height[left], height[right]) × (right - left)`. Always move the pointer with the **shorter** height — it is the bottleneck; moving the taller one can only keep or shrink the area, since the width drops and the height cannot rise above the shorter wall.

**Naive:** O(n²) nested loop — try every pair of lines.

| Input | Output |
|:---|:---|
| `height = [1,8,6,2,5,4,8,3,7]` | `49` |
| `height = [1,1]` | `1` |

```java
class Solution {
    public int maxArea(int[] height) {
        int left = 0, right = height.length - 1, maxWater = 0;
        while (left < right) {
            int water = Math.min(height[left], height[right]) * (right - left);
            maxWater = Math.max(maxWater, water);
            if (height[left] < height[right]) {
                left++;
            } else {
                right--;
            }
        }
        return maxWater;
    }
}
```

**⚡ Time Complexity:** O(n)
**💾 Auxiliary Space:** O(1)

<a id="g-pythagorean-triplet-problem"></a>
### g. Pythagorean Triplet Problem 💤

> ⏭️ **Optional — can be skipped.** GFG-style, low interview frequency. The one idea worth taking away is in the collapsed notes below: *dedup bounded values before two-pointer*.

**🎯 Practice Problem:** [GFG — Pythagorean Triplet](https://www.geeksforgeeks.org/problems/pythagorean-triplet3018/1)

**Problem Statement**

Find if there exists a triplet (a, b, c) such that `a² + b² = c²`.

**Example:**
- **Input:** Array: `{3, 1, 4, 6, 5}`
- **Output:** `Yes` (triplet: `[3, 4, 5]` satisfies `3² + 4² = 5²`)

**Algorithm Steps:**

1. Square all elements
2. Sort the squared array
3. For each element as potential `c`:
   - Use hash set or two-pointer to find `a` and `b` such that `a² + b² = c²`

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 5, 12, 13, 9, 3, 4, 15, 8, 20 };
        System.out.println(pythagoreanTriplet(arr)); 
        // [[15, 12, 9], [13, 12, 5], [5, 4, 3]]
    }

    private static List<List<Integer>> pythagoreanTriplet(int[] arr) {
        List<List<Integer>> result = new ArrayList<>();
        // square all elements
        for (int i = 0; i < arr.length; i++) {
            arr[i] = arr[i] * arr[i];
        }
        // sort the squared array
        Arrays.sort(arr);

        // fix one element and use hashset for the other two
        for (int i = arr.length - 1; i > 1; i--) {
            Set<Integer> set = new HashSet<>();
            int targetSum = arr[i];
            for (int j = 0; j < i; j++) {
                if (set.contains(targetSum - arr[j])) {
                    result.add(List.of((int) Math.sqrt(targetSum), (int) Math.sqrt(arr[j]),
                            (int) Math.sqrt(targetSum - arr[j])));
                }
                set.add(arr[j]);
            }
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(n²)
- O(n log n) for sorting
- O(n²) for finding pairs
  
**💾 Auxiliary Space:** O(n) for the hash set

**Alternative:** Since the array is sorted, you can use the two-pointer approach for O(1) extra space (excluding result storage).

```java
// Apply two pointer considering each element as c
for (int i = arr.length - 1; i > 1; i--) {
    int low = 0, high = i - 1;
    while (low < high) {
        int sum = arr[low] + arr[high];
        if (sum == arr[i]) {
            result.add(List.of((int) Math.sqrt(arr[low]),
                (int) Math.sqrt(arr[high]), (int) Math.sqrt(arr[i])));
            break;
        } else if (sum < arr[i]) {
            low++;
        } else {
            high--;
        }
    }
}
```

<details>
<summary><b>⚠️ TLE Fix: Resolving Time Limit Issue (GFG)</b></summary>

**Why TLE occurs:**
- Both HashSet and two-pointer approaches are **O(n²)**
- When `n` is large (up to 10⁵), O(n²) = O(10¹⁰) — too slow
- HashSet is worse in practice: a **new `HashSet` is allocated per `k` iteration**, adding GC and allocation overhead on top

**Key insight — GFG constraint: `arr[i] ≤ 1000`**

After squaring, there are at most **1000 unique values**. Deduplicating first reduces the two-pointer from O(n²) to O(1000²) = O(10⁶).

**⚠️ Common bug — don't combine squaring + dedup in one pass:**

```java
// ❌️ WRONG — arr[m-1] is already squared, k is still original
for (int k : arr) {
    if (m == 0 || arr[m - 1] != k) arr[m++] = k * k;
}
// arr[m-1] holds a squared value, but k is unsquared
// e.g. arr=[3,9] → after writing 3²=9, check 9!=9 → falsely skips 9
```

**✅ Correct approach — square first, dedup after:**

```java
class Solution {
    boolean pythagoreanTriplet(int[] arr) {
        int n = arr.length;
        for (int i = 0; i < n; i++) arr[i] *= arr[i];  // Step 1: square
        Arrays.sort(arr);                                // Step 2: sort

        // Step 3: dedup — at most 1000 unique values since arr[i] <= 1000
        int[] t = new int[n];
        int m = 0;
        for (int x : arr) {
            if (m == 0 || t[m - 1] != x) t[m++] = x;
        }

        // Step 4: two-pointer on deduplicated array — O(1000²) = O(10⁶)
        for (int k = m - 1; k > 1; k--) {
            int left = 0, right = k - 1;
            while (left < right) {
                int sum = t[left] + t[right];
                if (sum == t[k]) return true;
                else if (sum < t[k]) left++;
                else right--;
            }
        }
        return false;
    }
}
```

**Generic rule for interviews:** When values are bounded (e.g. ≤ 1000), always dedup before two-pointer. If `a = b` is a valid pair (needs same value twice), keep at most 2 copies:

```java
if (m < 2 || t[m - 2] != x) t[m++] = x;  // keeps at most 2 copies
```

| | Before (no dedup) | After (dedup) |
|---|---|---|
| Outer loop | O(n) | O(1000) |
| Inner two-pointer | O(n) | O(1000) |
| **Total** | **O(n²) = O(10¹⁰) ❌️** | **O(10⁶) ✅** |

---

</details>
<br/>

<details>
<summary><b>💡 Insight: Where This Technique Applies</b></summary>

The technique here has two layers:

#### Layer 1: Dedup before two-pointer (the specific optimization)
Applies when **values are bounded** and **array can have many duplicates**:

| Problem | Link | Why dedup helps |
|---|---|---|
| 3Sum | [LC 15](https://leetcode.com/problems/3sum/) | Sort + dedup + two-pointer; skipping duplicates essential to avoid TLE on large inputs with repeated values |
| 4Sum | [LC 18](https://leetcode.com/problems/4sum/) | Two nested loops + two-pointer; same duplicate-skip pattern at every level |
| 3Sum with Multiplicity | [LC 923](https://leetcode.com/problems/3sum-with-multiplicity/) | Values 0–100 explicitly — classic bounded case, count by unique value pairs |

#### Layer 2: Two-pointer on sorted array (the broader pattern)
Dedup is just an optimization — the **core two-pointer technique** applies to a much wider set:

| Problem | Link | Pattern |
|---|---|---|
| Two Sum II | [LC 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/description/) | Shrink window based on sum vs target |
| 3Sum Closest | [LC 16](https://leetcode.com/problems/3sum-closest/) | Track minimum diff instead of exact match |
| Valid Triangle Number | [LC 611](https://leetcode.com/problems/valid-triangle-number/) | Fix longest side, two-pointer for valid pairs |
| Container With Most Water | [LC 11](https://leetcode.com/problems/container-with-most-water/) | Move the shorter wall inward |
| Trapping Rain Water | [LC 42](https://leetcode.com/problems/trapping-rain-water/) | Two-pointer tracking left/right max |
| Sort Colors | [LC 75](https://leetcode.com/problems/sort-colors/) | Dutch flag — three pointers |

#### Mental trigger for interviews

> **"Sort + fix one element + two-pointer for the rest"** → anytime you see a **k-sum** or **k-element relationship** problem (pair sum, triplet sum, pythagorean triplet, triangle inequality, etc.)

> **"Values are bounded (≤ 1000)"** → always dedup first to avoid TLE.

💡 **LC 15 (3Sum)** is the one most often asked in FAANG rounds, and it uses everything covered here. **LC 18 (4Sum)** usually comes as its follow-up.

---

</details>
<br/>

---

<a id="14-median-of-two-sorted-arrays"></a>
## 14. Median of Two Sorted Arrays 🔥🔥

**🎯 Practice Problem:** [LeetCode 4 — Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) 🔥🔥

### Problem Statement

Given two sorted arrays, find the median of the merged array.

**Note:** 
- If merged array length is **odd**, median is the middle element
- If merged array length is **even**, median is the average of the two middle elements

### Examples

**Example 1:**
- **Input:** 
  - Array 1: `{1, 2, 3, 4, 5, 6}`
  - Array 2: `{10, 20, 30, 40, 50}`
- **Output:** `6` (merged: `{1, 2, 3, 4, 5, 6, 10, 20, 30, 40, 50}`)

**Example 2:**
- **Input:**
  - Array 1: `{10, 20, 30, 40, 50, 60}`
  - Array 2: `{1, 2, 3, 4, 5}`
- **Output:** `10` (merged: `{1, 2, 3, 4, 5, 10, 20, 30, 40, 50, 60}`)

**Example 3:**
- **Input:**
  - Array 1: `{10, 20, 30, 40, 50}`
  - Array 2: `{5, 15, 25, 35, 45}`
- **Output:** `27.5` (merged: `{5, 10, 15, 20, 25, 30, 35, 40, 45, 50}`)

### Naive Approach

**⚡ Time Complexity:** O((n1 + n2) × log(n1 + n2))

**Steps:**
1. Create array `temp[]` of size `n1 + n2`
2. Copy both arrays to `temp[]`
3. Sort `temp[]`
4. If `(n1 + n2)` is odd, return `temp[(n1+n2)/2]`
5. Else return `(temp[(n1+n2)/2] + temp[(n1+n2)/2 - 1]) / 2.0`

```java
// naive solution
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int a1[] = { 10, 20, 30, 40, 50 };
        int a2[] = { 5, 15, 25, 35, 45 };
        System.out.println(median(a1, a2)); // 27.5
    }

    private static double median(int[] a1, int[] a2) {
        int tempLength = a1.length + a2.length;
        int[] temp = new int[tempLength];
        System.arraycopy(a1, 0, temp, 0, a1.length);
        System.arraycopy(a2, 0, temp, a1.length, a2.length);
        Arrays.sort(temp);
        System.out.println(Arrays.toString(temp));
        return (tempLength & 1) == 1 ? temp[tempLength / 2] : 
            (double)(temp[tempLength / 2] + temp[(tempLength / 2) - 1]) / 2;
    }
}
```

**Output:**  
```
[5, 10, 15, 20, 25, 30, 35, 40, 45, 50]
27.5
```

### Optimized Approach using Binary Search

**⚡ Time Complexity:** O(log(min(n1, n2)))    
**💾 Auxiliary Space:** O(1)

**Key Insight:** Always consider the smaller array for binary search to minimize operations.

**Algorithm Steps:**

1. **Ensure A is smaller:** If `A.length > B.length`, swap them
2. **Binary Search on Smaller Array:**
   - Perform binary search on array A
   - Calculate partition indices `i` for A and `j` for B
3. **Partitioning:**
   - Divide both arrays into left and right parts
   - Ensure: `max(left parts) <= min(right parts)`
4. **Find Median:**
   - If total length is **odd:** median = `max(left parts)`
   - If total length is **even:** median = `(max(left parts) + min(right parts)) / 2.0`

<img src="img/median_two_sorted_arrays.png" alt="Median of two sorted arrays — 3 binary-search steps on A=[1,3,8], B=[7,9,10,11], median 8" width="700">

```java
public class Test {
    public static void main(String[] args) {
        int[] arr1 = { 1, 3, 8 };
        int[] arr2 = { 7, 9, 10, 11 };
        double median = findMedianInSortedArrays(arr1, arr2);
        System.out.println("Median is: " + median); // Output: 8.0
    }

    private static double findMedianInSortedArrays(int[] a1, int[] a2) {
        // consider a1.length <= a2.length
        if (a2.length < a1.length) {
            return findMedianInSortedArrays(a2, a1);
        }
        int n1 = a1.length, n2 = a2.length, begin = 0, end = n1;

        while (begin <= end) {
            int i1 = begin + (end - begin) / 2;
            int i2 = ((n1 + n2 + 1) / 2) - i1;

            int min1 = i1 == n1 ? Integer.MAX_VALUE : a1[i1];
            int max1 = i1 == 0 ? Integer.MIN_VALUE : a1[i1 - 1];
            int min2 = i2 == n2 ? Integer.MAX_VALUE : a2[i2];
            int max2 = i2 == 0 ? Integer.MIN_VALUE : a2[i2 - 1];

            if (min1 >= max2 && max1 <= min2) {
                if ((n1 + n2) % 2 == 0) {
                    return (Math.max(max1, max2) + Math.min(min1, min2)) / 2.0;
                }
                return Math.max(max1, max2);
            }

            if (max1 > min2) {
                end = i1 - 1;
            } else {
                begin = i1 + 1;
            }
        }
        throw new IllegalArgumentException("Input arrays are not sorted");
    }
}
```

**Variable Definitions:**
- `min1` = Minimum element on the right side of array1
- `max1` = Maximum element on the left side of array1
- `min2` = Minimum element on the right side of array2
- `max2` = Maximum element on the left side of array2

### 🧪 Dry Run

**Input:** `a1 = {1, 3, 8}` (n1=3), `a2 = {7, 9, 10, 11}` (n2=4), total = 7 (**odd**)

We binary-search the cut `i1` on the smaller array `a1`. The partner cut is `i2 = (n1+n2+1)/2 - i1 = 4 - i1`, so the **left half always holds exactly `⌈7/2⌉ = 4` elements**. A cut is valid when `max(left) ≤ min(right)` across *both* arrays, i.e. `max1 ≤ min2` **and** `max2 ≤ min1`.

```
Iteration 1:  begin=0, end=3  →  i1=1, i2=3
   a1 left | right :  [1] | [3, 8]          max1=1   min1=3
   a2 left | right :  [7,9,10] | [11]       max2=10  min2=11
   max2(10) ≤ min1(3)?  ❌️  left of a2 is too big  →  push a1's cut RIGHT  →  begin = 2

Iteration 2:  begin=2, end=3  →  i1=2, i2=2
   a1 left | right :  [1,3] | [8]           max1=3   min1=8
   a2 left | right :  [7,9] | [10,11]       max2=9   min2=10
   max2(9) ≤ min1(8)?  ❌️  still too big     →  push a1's cut RIGHT  →  begin = 3

Iteration 3:  begin=3, end=3  →  i1=3, i2=1
   a1 left | right :  [1,3,8] | []          max1=8   min1=+∞   (i1==n1)
   a2 left | right :  [7] | [9,10,11]       max2=7   min2=9
   max1(8) ≤ min2(9)? ✅  AND  max2(7) ≤ min1(+∞)? ✅  →  VALID cut
   odd total → median = max(max1, max2) = max(8, 7) = 8.0 ✅
```

> **Why `i1==n1` → `min1 = +∞`:** when the entire smaller array is on the left, there is no right-side element to compare, so we use `Integer.MAX_VALUE` as a sentinel that never blocks the `max ≤ min` check. The symmetric sentinel `Integer.MIN_VALUE` handles `i1==0` (empty left).

---

<a id="16-koko-eating-bananas-binary-search-on-answer-"></a>
## 16. Koko Eating Bananas (Binary Search on Answer) 🔥

**🎯 Practice Problem:** [LeetCode 875 — Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) 🔥

> 📺 **Video — take U forward (Striver):** [BS-12. Koko Eating Bananas](https://www.youtube.com/watch?v=qyfekrNni90) — part of his binary search series, which uses `low <= high` with `mid ± 1`, the same loop as the one template above.  
> 📺 **Shorter alternative — NeetCode:** [Koko Eating Bananas - Binary Search - Leetcode 875 - Python](https://www.youtube.com/watch?v=U2SozAs9RzA). The code is in Python, but the idea is the same: binary search on the speed `k` from `1` to `max(piles)`.

Koko has `n` piles of bananas (`piles[i]` bananas in pile i). The guards return in `h` hours. Koko eats at most `k` bananas per hour from one pile; if a pile has fewer than `k` left, she eats the remainder and waits. Find the **minimum integer k** such that she finishes all bananas within `h` hours.

### Problem Statement

**Example 1:**
- **Input:** `piles = [3, 6, 7, 11]`, `h = 8`
- **Output:** `4`
- **Explanation:** Speed 4 → ⌈3/4⌉+⌈6/4⌉+⌈7/4⌉+⌈11/4⌉ = 1+2+2+3 = 8 hours ✅; Speed 3 → 1+2+3+4 = 10 hours ❌️

**Example 2:**
- **Input:** `piles = [30, 11, 23, 4, 20]`, `h = 5`
- **Output:** `30` — `h == n`, so she must finish each pile in 1 hour → `k = max(piles)`

### Why Binary Search on Answer

The answer space `k` ranges from `1` to `max(piles)`. Feasibility is **monotone**:

```
k too small → cannot finish in h hours (infeasible)
k = answer → just barely finishes
k > answer → also finishes (feasible)
```

Once `k` is feasible, all larger `k` values are also feasible — so we binary search for the **minimum feasible k**.

### Naive Approach

Iterate `k` from 1 to `max(piles)` and compute total hours for each `k`. Returns in O(max(piles) × n) — too slow when max pile ≈ 10⁹.

### Optimized Binary Search Solution

```java
public int minEatingSpeed(int[] piles, int h) {
    int low = 1, high = 0;
    for (int pile : piles) high = Math.max(high, pile);
    int ans = high;                       // speed = max(piles) always works

    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (canFinish(piles, mid, h)) {   // mid works → candidate
            ans = mid;
            high = mid - 1;               // try a slower speed
        } else {
            low = mid + 1;                // too slow → go faster
        }
    }

    return ans;
}

private boolean canFinish(int[] piles, int speed, int h) {
    long hours = 0;
    for (int pile : piles) {
        hours += pile / speed + (pile % speed == 0 ? 0 : 1);   // ceil(pile / speed), integers only
        if (hours > h) {
            return false;                      // already too slow — stop early
        }
    }
    return true;
}
```

> **Ceiling division:** `pile / speed` rounds down, so add `1` when there is a remainder. This is integer-only `Math.ceil(pile / speed)` — no floating point, and it cannot overflow for any limits. The shorter `(pile + speed - 1) / speed` also works — see the 💡 block below.  
> **Early stop:** once `hours > h`, this speed has already failed. Adding the other piles cannot make `hours` smaller, so return `false` at once. At slow speeds this skips most of the loop.  
> **Use `long` for hours:** without the early stop, up to 10⁴ piles at speed=1 can reach 10¹³ hours — that overflows `int`. With the early stop, `hours` stays at most `h + max(piles)` ≈ 2 × 10⁹, which only just fits in `int`. Keep `long` anyway — it is safe even if the limits change.  
> ⚠️ **Start at `low = 1`, never `low = 0`.** Speed `0` is not a valid answer. With `low = 0`, `mid` becomes `0` once `high` drops to `1` (e.g. `piles = [1], h = 1`), and `pile % mid` throws `ArithmeticException: / by zero`. Fix the range — do not add an `if (mid == 0)` guard.

> ⚠️ **Do not use `int hours` with `Math.ceil`.** `hours += Math.ceil(...)` works only by luck: a `double` that is too big for an `int` stops at `Integer.MAX_VALUE` instead of wrapping around. Change it to the integer ceiling and keep `int`, and it wraps to a small number — a speed that is too slow then passes.

<details>
<summary><b>💡 Insight: Why <code>(pile + speed - 1) / speed</code> is the ceiling</b></summary>

Integer division in Java **rounds down** (floor): `7 / 3 = 2`. Koko needs to **round up** (ceiling): 7 bananas at 3 per hour take 3 hours, not 2 — the last hour eats just 1.

**The trick:** add `speed - 1` before dividing. This pushes the number past the next multiple of `speed` **only when there is a remainder**.

| `pile` | `speed` | Real value | Want (ceil) | `(pile + speed - 1) / speed` |
|:---:|:---:|:---:|:---:|:---|
| 7 | 3 | 2.33 | 3 | `(7 + 2) / 3 = 9 / 3 = 3` ✅ |
| 6 | 3 | 2.00 | 2 | `(6 + 2) / 3 = 8 / 3 = 2` ✅ |
| 1 | 3 | 0.33 | 1 | `(1 + 2) / 3 = 3 / 3 = 1` ✅ |
| 9 | 3 | 3.00 | 3 | `(9 + 2) / 3 = 11 / 3 = 3` ✅ |

**Proof.** Write `pile = q × speed + r`, where `r` is the remainder (`0 ≤ r < speed`). Then:

`pile + speed - 1 = q × speed + (r + speed - 1)`

- **`r = 0`** (divides exactly): the extra part is `speed - 1`, which is **less than** `speed`. It is not enough to make one more full `speed`, so the result stays `q`. ✅ (exact division is not rounded up)
- **`r ≥ 1`** (there is a remainder): the extra part is between `speed` and `2 × speed - 2`. That is **one** full `speed` more, never two, so the result is `q + 1`. ✅

**Why `speed - 1` and not `speed`?** With `+ speed`, the exact case breaks: `(6 + 3) / 3 = 3`, but 6 bananas at 3 per hour take only 2 hours. `speed - 1` is the largest amount you can add that never pushes an exact division up.

**Overflow check:** `pile + speed - 1` is at most `10⁹ + 10⁹ - 1 ≈ 2 × 10⁹`, which is below `Integer.MAX_VALUE` (≈ 2.147 × 10⁹). So it is safe for LC 875's limits. If the limits were bigger, it could overflow — which is why the code above uses the form that never can:

```java
hours += pile / speed + (pile % speed == 0 ? 0 : 1);   // floor, plus 1 if there is a remainder
```

---

</details>
<br/>

**⚡ Time Complexity:** O(n log m) where n = number of piles, m = max(piles)
**💾 Auxiliary Space:** O(1)

### Connection to LC 1011 — Capacity to Ship Packages

| | LC 875 (Koko) | LC 1011 (Ship Packages) |
|---|---|---|
| Binary search on | Eating speed k | Ship capacity cap |
| Search range | `[1, max(piles)]` | `[max(weights), sum(weights)]` |
| Feasibility check | `⌈pile / speed⌉` per pile | Accumulate, new day when cap exceeded |

Same template — binary search on the answer, greedy feasibility check. The only difference is the feasibility function.

<a id="variant-first-bad-version-lc-278"></a>
### Variant: First Bad Version (LC 278) — Binary Search on a Predicate 🔥

**🎯 Practice Problem:** [LeetCode 278 — First Bad Version](https://leetcode.com/problems/first-bad-version/) 🔥

Versions `1..n` are all good, then all bad once a bad one is introduced — a **monotone predicate** `false…false,true…true`. Find the **first bad version** while minimizing calls to the `isBadVersion(v)` API. This is the purest form of "binary search on a predicate" — the same skeleton as Koko/Allocate Pages, but the feasibility check is a single API call instead of a greedy scan.

```java
// find the first version where isBadVersion(v) flips false → true
public int firstBadVersion(int n) {
    int low = 1, high = n, ans = n;         // version n is always bad
    while (low <= high) {
        int mid = low + (high - low) / 2;   // (low + high) would overflow int for large n
        if (isBadVersion(mid)) {
            ans = mid;         // mid is bad → candidate; save it
            high = mid - 1;    // look for an earlier bad version
        } else {
            low = mid + 1;     // mid is good — first bad is strictly to the right
        }
    }
    return ans;
}
```

> **Why save `ans` instead of returning:** a bad `mid` *might* be the first bad version, but there may be an earlier one. So save it and keep searching left. `mid` is removed from the range every step (`mid ± 1`), so the loop always ends. `mid = low + (high-low)/2` is essential here — `(low+high)/2` overflows when `n` is near `Integer.MAX_VALUE`, which is exactly the LC 278 stress case.

**⚡ Time Complexity:** O(log n) · **💾 Auxiliary Space:** O(1)

---

<a id="17-search-a-2d-matrix-"></a>
## 17. Search a 2D Matrix 🔥

**🎯 Practice Problem:** [LeetCode 74 — Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) 🔥

Given an `m × n` integer matrix where each row is sorted and the first integer of each row is greater than the last integer of the previous row, return `true` if `target` is in the matrix. Solve in O(log(m × n)).

### Problem Statement

**Example 1:**
- **Input:** `matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]]`, `target = 3`
- **Output:** `true`

**Example 2:**
- **Input:** `matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]]`, `target = 13`
- **Output:** `false`

### Key Insight — Flatten the Matrix

Because each row is sorted and `matrix[i][0] > matrix[i-1][cols-1]`, the entire matrix is one long sorted array of size `m × n`. Run a single binary search on virtual flat index `[0, m*n - 1]`.

Convert flat `mid` back to 2D: `row = mid / cols`, `col = mid % cols`.

```
Flat index:   0   1   2   3   4   5   6   7   8   9  10  11
Values:     [ 1,  3,  5,  7, 10, 11, 16, 20, 23, 30, 34, 60]

mid=5 → row=5/4=1, col=5%4=1 → matrix[1][1] = 11
```

### Java Solution

```java
public boolean searchMatrix(int[][] matrix, int target) {
    int rows = matrix.length, cols = matrix[0].length;
    int low = 0, high = rows * cols - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;
        int val = matrix[mid / cols][mid % cols];

        if (val == target) {
            return true;
        } else if (val < target) {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }

    return false;
}
```

**⚡ Time Complexity:** O(log(m × n))
**💾 Auxiliary Space:** O(1)

<a id="variant--lc-240-search-a-2d-matrix-ii"></a>
### Variant — LC 240: Search a 2D Matrix II

**🎯 Practice Problems:** 🔥

> **LC 240** — [Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/)  
> **GFG** — [Search in a Matrix](https://www.geeksforgeeks.org/problems/search-in-a-matrix-1587115621/1)  
> ⚖️ **Same algorithm** — both are row-wise and column-wise sorted, so both use the staircase search. Check the GFG function signature before you code it.

In LC 240, each row and column is sorted independently, but there is **no** guarantee that `matrix[i][0] > matrix[i-1][cols-1]`. The flat-index trick does not apply.

Use the **staircase search** — start from top-right corner, move left if too large, move down if too small:

| | LC 74 | LC 240 |
|---|---|---|
| Global sort guarantee | Yes | No |
| Approach | Flat binary search | Staircase (top-right) |
| Time | O(log(m×n)) | O(m + n) |

**Example 1:**

**Input:**
```java
int[][] matrix = {
    {10, 20, 30, 40},
    {15, 25, 35, 45},
    {27, 29, 37, 48},
    {32, 33, 39, 50}
};
int target = 29;
```

**Output:** `true` — found at row 2, col 1

<img src="img/matrix_staircase_search.png" alt="Staircase search — elimination path for target=29 in sorted matrix" width="700">

**Example 2:**

**Input:**
```java
int[][] matrix = {
    {1, 4, 7, 11},
    {2, 5, 8, 12},
    {3, 6, 9, 16},
    {10, 13, 14, 17}
};
int target = 15;
```

**Output:** `false`

💡 A naive solution is to iterate all the elements of the matrix and compare it with the target element. If it matches then display the index of row and column. The time complexity will be O(m * n) where m is the number of rows, and n is the number of columns.

Steps for an efficient solution O(m + n):-

  * Begin from the top right corner.
  * If x is same, print position and return.
  * If x is smaller, move left (reduce column).
  * If x is greater, move down (increase row).
  * Repeat the above steps

```mermaid
flowchart TD
    A[Start: Top Right Corner] --> B{Current == Target?}
    B -->|Yes| C[Found! Return Position]
    B -->|No| D{Current > Target?}
    D -->|Yes| E[Move Left: col--]
    D -->|No| F[Move Down: row++]
    E --> G{Valid Position?}
    F --> G
    G -->|Yes| B
    G -->|No| H[Not Found: Return -1]
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    class A primary
    class C success
    class H danger
    class B warning
    class E warning
    class F secondary
```

```java
class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        int rows = matrix.length, cols = matrix[0].length;
        // target is outside the range of the whole matrix
        if (target < matrix[0][0] || target > matrix[rows - 1][cols - 1]) {
            return false;
        }

        int row = 0, col = cols - 1; // start at the top-right corner
        while (row < rows && col >= 0) {
            int val = matrix[row][col];
            if (val == target) {
                return true;
            } else if (val > target) {
                col--; // too big: everything below in this column is bigger, so move left
            } else {
                row++; // too small: everything left in this row is smaller, so move down
            }
        }
        return false;
    }
}
```

**⚡ Time Complexity:** O(rows + cols)  
**💾 Auxiliary Space:** O(1)

---

<a id="18-time-based-key-value-store-"></a>
## 18. Time Based Key-Value Store 🔥

**🎯 Practice Problem:** [LeetCode 981 — Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) 🔥

Design a time-based key-value store with two operations:
- `set(key, value, timestamp)` — stores the pair with its timestamp
- `get(key, timestamp)` — returns the value with the **largest stored timestamp ≤ given timestamp**, or `""` if none exists

All timestamps passed to `set` are **strictly increasing**.

### Problem Statement

```
TimeMap timeMap = new TimeMap();
timeMap.set("foo", "bar", 1);
timeMap.get("foo", 1);   → "bar"
timeMap.get("foo", 3);   → "bar"   (largest ts ≤ 3 is ts=1)
timeMap.set("foo", "bar2", 4);
timeMap.get("foo", 4);   → "bar2"
timeMap.get("foo", 5);   → "bar2"  (largest ts ≤ 5 is ts=4)
timeMap.get("foo", 0);   → ""      (no ts ≤ 0 exists)
```

### Key Insight

Since `set` always receives strictly increasing timestamps, entries per key form a **sorted list** — binary search applies directly. We need a **floor query**: largest timestamp ≤ t.

### Solution 1 — TreeMap with `floorKey` (preferred)

`TreeMap.floorKey(t)` returns the greatest key ≤ t in O(log n):

```java
class TimeMap {
    private Map<String, TreeMap<Integer, String>> store;

    public TimeMap() {
        store = new HashMap<>();
    }

    public void set(String key, String value, int timestamp) {
        store.computeIfAbsent(key, k -> new TreeMap<>()).put(timestamp, value);
    }

    public String get(String key, int timestamp) {
        TreeMap<Integer, String> map = store.get(key);
        if (map == null) return "";
        Integer floorTs = map.floorKey(timestamp);
        return floorTs == null ? "" : map.get(floorTs);
    }
}
```

### Solution 2 — Manual Binary Search (follow-up)

For languages without sorted maps, or if asked to implement explicitly:

```java
class TimeMap {
    private Map<String, List<int[]>> timestamps;
    private Map<String, List<String>> values;

    public TimeMap() {
        timestamps = new HashMap<>();
        values = new HashMap<>();
    }

    public void set(String key, String value, int timestamp) {
        timestamps.computeIfAbsent(key, k -> new ArrayList<>()).add(new int[]{timestamp});
        values.computeIfAbsent(key, k -> new ArrayList<>()).add(value);
    }

    public String get(String key, int timestamp) {
        List<int[]> tsList = timestamps.get(key);
        if (tsList == null) return "";

        int low = 0, high = tsList.size() - 1, result = -1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (tsList.get(mid)[0] <= timestamp) {
                result = mid;
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        return result == -1 ? "" : values.get(key).get(result);
    }
}
```

> The binary search finds the **rightmost index** where `ts ≤ query` — keep updating `result = mid` while condition holds, push `low` right.

**⚡ Time Complexity:** O(log n) per `get`; O(log n) per `set` (TreeMap) or O(1) amortized per `set` (List)
**💾 Auxiliary Space:** O(n) where n = total number of `set` calls

---

---

<a id="19-kth-missing-positive-number"></a>
## 19. Kth Missing Positive Number (LC 1539) 🔥

> 🔗 **LeetCode:** [LC 1539 — Kth Missing Positive Number](https://leetcode.com/problems/kth-missing-positive-number/) | Easy 🟢 — 🔥  
> **Related:** [LC 268 — Missing Number](https://leetcode.com/problems/missing-number/) (unsorted, O(n) — see `02_Bit_Operations.md` §9) · [LC 1060 — Missing Element in Sorted Array](https://leetcode.com/problems/missing-element-in-sorted-array/) 🔒

### Problem Statement

You get a **sorted**, strictly increasing array `arr` of positive integers and an integer `k`. Return the **k-th positive integer that is missing** from the array.

**📊 Examples:**
- **Input:** `arr = [2, 3, 4, 7, 11]`, `k = 5`  
  **Output:** `9` — the missing numbers are `1, 5, 6, 8, 9, 10, …`; the 5th is `9`.
- **Input:** `arr = [1, 2, 3, 4]`, `k = 2`  
  **Output:** `6` — nothing is missing inside the array, so the answer is past the end.

### Key Insight — Search on a Derived Value

If nothing were missing, `arr[i]` would equal `i + 1`. So the count of numbers missing **before** index `i` is:

```
missing(i) = arr[i] - (i + 1)
```

`missing(i)` never goes down as `i` grows. So you can binary search on it — not on `arr[mid]` itself.

| `i` | 0 | 1 | 2 | 3 | 4 |
|:---|:---:|:---:|:---:|:---:|:---:|
| `arr[i]` | 2 | 3 | 4 | 7 | 11 |
| `missing(i)` | 1 | 1 | 1 | 3 | 6 |

Find the **last** index `i` where `missing(i) < k`. The answer comes just after `arr[i]`:

```
answer = arr[i] + (k - missing(i)) = i + 1 + k
```

If no index qualifies (`i = -1`), the answer is simply `k`. The same formula `i + 1 + k` gives that too.

For the example: last `i` with `missing(i) < 5` is `i = 3` → `3 + 1 + 5 = 9` ✅

### Java Solution — The One Template (largest candidate)

```java
class Solution {
    public int findKthPositive(int[] arr, int k) {
        int low = 0, high = arr.length - 1, ans = -1;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            int missing = arr[mid] - (mid + 1);
            if (missing < k) {
                ans = mid;          // mid can be the answer — save it
                low = mid + 1;      // want the LARGEST such index → look right
            } else {
                high = mid - 1;
            }
        }
        return ans + 1 + k;         // ans = -1 → the answer is k
    }
}
```

**⚡ Time Complexity:** O(log n)  
**💾 Auxiliary Space:** O(1)

> ⚠️ **Floor/ceiling trap:** this is a **floor**-style search — "last index where `missing < k`". When the loop ends, `low == ans + 1`, so `return low + k;` is the same answer. Decide which form you use *before* you code.

> 💡 **The O(n) scan is easy — and proves nothing.** Walk the array and subtract each gap from `k`. An interviewer wants the O(log n) version above.

---

<a id="20-allocate-the-minimum-number-of-pages"></a>
## 20. Allocate the Minimum Number of Pages 🔥

**🎯 Practice Problems:** 🔥

> **GFG** — [Allocate Minimum Number of Pages](https://www.geeksforgeeks.org/problems/allocate-minimum-number-of-pages0937/1)  
> **LC 1011** — [Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/description/)  
> ⚖️ **Same algorithm** — books = packages, students = days, max pages = ship capacity. See [LC 1011 below](#variant-lc-1011-capacity-to-ship-packages).

> 💡 **Why this is 🔥:** it is the classic **"minimise the maximum"** form of binary search on the answer. The same code solves Allocate Pages, LC 1011 (Ship Packages), LC 410 (Split Array Largest Sum) and Painter's Partition. If you know Koko (§16), only the bounds and the check change.

### Problem Statement

📚 Given an array of integers (pages in books) and an integer `k` (number of students), allocate books such that:
- Books are allocated in **contiguous manner**
- Each student gets at least one book
- Each book is assigned to exactly one student
- **Minimize** the maximum number of pages assigned to any student

If `k > n`, some student gets no book, so return `-1`.

This is a popular interview question, typically solved using binary search combined with a greedy algorithm.

### Examples

**Example 1:**
- **Input:** Pages: `[12, 34, 67, 90]`, Students: `2`
- **Output:** `113` (Allocation: `[12, 34, 67]` and `[90]`)

**Example 2:**
- **Input:** Pages: `{10, 20, 30, 40}`, Students: `2`
- **Output:** `60` (Allocation: `{10, 20, 30}` and `{40}`)

**Example 3:**
- **Input:** Pages: `{10, 20, 30}`, Students: `1`
- **Output:** `60` (All allocation: `{10, 20, 30}`)

**Example 4:**
- **Input:** Pages: `{10, 5, 30, 1, 2, 5, 10, 10}`, Students: `3`
- **Output:** `30` (Allocation: `{10, 5}`, `{30}`, `{1, 2, 5, 10, 10}`)

### Approach 1: Naive Recursive Solution

We need to choose `k-1` cuts out of `n-1` possible cuts.

**Total ways:** `(n-1)C(k-1)`

**Example:** For `{10, 20, 30, 40}`, `k=2`:
- Total ways: `3C1 = 3`
- Need to choose 1 cut out of 3 possible positions

**Formula:** `nCr = n! / (r! × (n-r)!)`

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 10, 20, 30, 40 };
        int k = 2;
        System.out.println(minPages(arr, arr.length, k)); // 60
    }

    private static int minPages(int[] arr, int n, int k) {
        if (k == 1) {
            return sum(arr, 0, n - 1);
        }
        if (n == 1) {
            return arr[0];
        }
        int result = Integer.MAX_VALUE;
        // the last student takes arr[i..n-1]; the first i books go to k-1 students
        for (int i = 1; i < n; i++) {
            result = Math.min(result,
                Math.max(minPages(arr, i, k - 1), sum(arr, i, n - 1)));
        }
        return result;
    }

    private static int sum(int[] arr, int start, int end) {
        int sum = 0;
        for (int i = start; i <= end; i++) {
            sum += arr[i];
        }
        return sum;
    }
}
```

**⚡ Time Complexity:** O(n^(k+1))    
**💾 Auxiliary Space:** O(k)

### Approach 2: Binary Search-Based Solution

💡 **Key Insight:** Even though the array is not sorted, we can use binary search on the answer range.

**Range:** Answer lies between `[max(arr), sum(arr)]`

**Example:** For `{10, 20, 10, 30}`, `k=2`:
- Sum = 70, Max = 30
- Range: `[30, 70]`
- Binary search on this range

**Algorithm Steps:**

1. **Find range:** `low = max(arr)`, `high = sum(arr)`
2. **Binary search:**
   - Calculate `mid = (low + high) / 2`
   - Check if `mid` is feasible (can allocate with ≤ k students)
   - If feasible: update result, search left (`high = mid - 1`)
   - If not feasible: search right (`low = mid + 1`)
3. **Feasibility check:** Count how many students are needed if max pages per student = `mid`

<img src="img/binary_search_on_answer.png" alt="Binary search on the answer for Allocate Pages {10,20,30,40}, k=2: feasibility flips at 60; full 6-step trace" width="700">

```mermaid
flowchart TD
    A[Start: Pages Array & k students] --> B[low = max arr<br/>high = sum arr]
    B --> C{low <= high?}
    C -->|No| Z[Return result]
    C -->|Yes| D["mid = low + (high - low) / 2"]
    D --> E[Check Feasibility: Can allocate with ≤ k students?]
    E -->|Yes| F[Update result = mid<br/>Search left: high = mid - 1]
    E -->|No| G[Search right: low = mid + 1]
    F --> C
    G --> C
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class A primary
    class E secondary
    class F success
    class G danger
    class Z warning
```

**Feasibility Function:** Give books to one student until the next book would push them over `mid`. Then start a new student. Count the students used, starting from **1** (the first student). Return `students <= k`.

> ⚠️ **Start the count at 1, not 0.** If you count from 0, you count the *cuts*, not the students. Then `req <= k` accepts one student too many. For `{10, 20, 30, 40}`, `k = 2`, it returns `40` instead of `60`.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 10, 20, 30, 40 };
        int k = 2;
        System.out.println(minPages(arr, k)); // 60
    }

    private static int minPages(int[] arr, int k) {
        if (k > arr.length) {
            return -1; // not every student can get a book
        }
        // find max & sum of array elements
        int max = 0, sum = 0;
        for (int i : arr) {
            sum += i;
            max = Math.max(max, i);
        }

        // binary search
        int low = max, high = sum, res = 0;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (isFeasible(arr, mid, k)) {
                res = mid;
                // check number < mid (left half)
                high = mid - 1;
            } else {
                // check number > mid (right half)
                low = mid + 1;
            }
        }

        return res;
    }

    private static boolean isFeasible(int[] arr, int mid, int k) {
        int students = 1, sum = 0; // the first student is already in use
        for (int a : arr) {
            if (sum + a > mid) {
                students++; // this book goes to a new student
                sum = a;
            } else {
                sum += a;
            }
        }
        return students <= k;
    }
}
```

**⚡ Time Complexity:** O(n × log(sum - max)) ≈ O(n × log sum)    
**💾 Auxiliary Space:** O(1)

> **Note:** The loop runs only `log(sum - max)` times, so a large sum is not a problem. Use `long` for `sum` if the total can go above `Integer.MAX_VALUE`.

<a id="variant-lc-1011-capacity-to-ship-packages"></a>
### Variant: Capacity To Ship Packages Within D Days (LC 1011) 🔥

Packages must ship **in order**. Each day the ship carries packages until the next one would go over its capacity. Find the **smallest capacity** that ships everything within `days` days.

This is Allocate Pages with new names:

| Allocate Pages | LC 1011 |
|---|---|
| pages of a book | weight of a package |
| students `k` | days |
| max pages per student | ship capacity |

- **Lower bound:** `max(weights)` — the ship must carry the heaviest package.
- **Upper bound:** `sum(weights)` — ship everything in one day.
- There is no `-1` case: one package a day is always allowed, and `days ≤ weights.length`.

**Example:** `weights = [1,2,3,4,5,6,7,8,9,10]`, `days = 5` → `15` (`[1,2,3,4,5]`, `[6,7]`, `[8]`, `[9]`, `[10]`)

```java
class Solution {
    public int shipWithinDays(int[] weights, int days) {
        int low = 0, high = 0;
        for (int w : weights) {
            low = Math.max(low, w);
            high += w;
        }

        int ans = high;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (canShip(weights, mid, days)) {
                ans = mid;
                high = mid - 1; // works: try a smaller capacity
            } else {
                low = mid + 1;  // too small: try a bigger capacity
            }
        }
        return ans;
    }

    private boolean canShip(int[] weights, int capacity, int days) {
        int daysUsed = 1, load = 0;
        for (int w : weights) {
            if (load + w > capacity) {
                daysUsed++; // this package goes on the next day
                load = w;
            } else {
                load += w;
            }
        }
        return daysUsed <= days;
    }
}
```

**⚡ Time Complexity:** O(n × log(sum - max))  
**💾 Auxiliary Space:** O(1)

---

<a id="22-quick-reference--all-practice-problems"></a>
## 22. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode** and **GeeksforGeeks** problem referenced in this document, organised by topic.

### 🟢 Fundamentals

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [GFG — Searching a number](https://www.geeksforgeeks.org/problems/searching-a-number0324/1) | GFG | 🟢 Basic | [§2 Linear Search](#2-linear-search) | 🔵 Low |
| 2 | [LeetCode 704 — Binary Search](https://leetcode.com/problems/binary-search/description/) | LC | 🟢 Easy | [§3 Binary Search](#3-binary-search) | 🔥 Very High |
| 3 | [GFG — Binary Search](https://www.geeksforgeeks.org/problems/binary-search-1587115620/1) | GFG | 🟢 Basic | [§3 Binary Search](#3-binary-search) | 🔥 High |
| 4 | [LeetCode 35 — Search Insert Position](https://leetcode.com/problems/search-insert-position/) | LC | 🟢 Easy | [§3v Search Insert (Lower Bound)](#variant-search-insert-position-lc-35) | 🔥 High |
| 5 | [LeetCode 540 — Single Element in a Sorted Array](https://leetcode.com/problems/single-element-in-a-sorted-array/) | LC | 🟡 Medium | [§3v Single Element](#variant-single-element-in-a-sorted-array-lc-540) | ⚡ Medium |
| 6 | [LeetCode 34 — Find First and Last Position](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/description/) | LC | 🟡 Medium | [§4 First Occurrence](#4-index-of-first-occurrence-in-a-sorted-array) | 💡 Medium |
| 7 | [LeetCode 1150 — Check if Majority Element](https://leetcode.com/problems/check-if-a-number-is-majority-element-in-a-sorted-array/) 🔒 ·  [GfG practice — Majority in a Sorted Array](https://www.geeksforgeeks.org/problems/find-duplicates-under-given-constraints0856/1) | LC | 🟢 Easy | [§7 Majority Element](#7-majority-element-in-sorted-array) | 🔵 Low |
| 8 | [GFG — Count Zeros](https://www.geeksforgeeks.org/problems/count-the-zeros2550/1) | GFG | 🟢 Basic | [§8 Count 1's](#8-count-1s-in-a-sorted-binary-array) | 🔵 Low |
| 9 | [LeetCode 69 — Sqrt(x)](https://leetcode.com/problems/sqrtx) | LC | 🟢 Easy | [§9 Square Root](#9-square-root-of-a-number) | 💡 Medium |
| 10 | [GFG — Square root of a number](https://www.geeksforgeeks.org/problems/square-root/1) | GFG | 🟢 Basic | [§9 Square Root](#9-square-root-of-a-number) | 💡 Medium |
| 11 | [LeetCode 367 — Valid Perfect Square](https://leetcode.com/problems/valid-perfect-square/) | LC | 🟢 Easy | [§9 Square Root](#9-square-root-of-a-number) | 💡 Medium |

### 🟡 Intermediate

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 12 | [LeetCode 33 — Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/description/) | LC | 🟡 Medium | [§11 Rotated Array](#11-search-in-a-sorted-rotated-array) | 🔥 High |
| 13 | [GFG — Search in Rotated Array](https://www.geeksforgeeks.org/problems/search-in-a-rotated-array4618/1) | GFG | 🟡 Medium | [§11 Rotated Array](#11-search-in-a-sorted-rotated-array) | 🔥 High |
| 14 | [LeetCode 81 — Search in Rotated Sorted Array II](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/description/) | LC | 🟡 Medium | [§11 Rotated Array (dups)](#variant-search-in-rotated-array-with-duplicates) | 💡 Medium |
| 15 | [LeetCode 162 — Find Peak Element](https://leetcode.com/problems/find-peak-element/description/) | LC | 🟡 Medium | [§12 Peak Element](#12-find-peak-element-in-an-unsorted-array) | 🔥 High |
| 16 | [GFG — Peak element](https://www.geeksforgeeks.org/problems/peak-element/1) | GFG | 🟢 Basic | [§12 Peak Element](#12-find-peak-element-in-an-unsorted-array) | 🔥 High |
| 17 | [LeetCode 1 — Two Sum](https://leetcode.com/problems/two-sum/description/) | LC | 🟢 Easy | [§13a Pair Sum (Unsorted)](#a-pair-sum-in-unsorted-array) | 🔥 Very High |
| 18 | [LeetCode 167 — Two Sum II](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | LC | 🟡 Medium | [§13b Pair Sum (Sorted)](#b-pair-sum-in-sorted-array) | 🔥 High |
| 19 | [GFG — Triplet Sum in Array](https://www.geeksforgeeks.org/problems/triplet-sum-in-array-1587115621/1) | GFG | 🟡 Medium | [§13d Triplet Exists](#d-triplet-sum-exists) | 💡 Medium |
| 20 | [LeetCode 15 — 3Sum](https://leetcode.com/problems/3sum/) | LC | 🟡 Medium | [§13e 3Sum](#e-3sum-all-unique-triplets) | 🔥 High |
| 21 | [GFG — Pairs with 0 Sum](https://www.geeksforgeeks.org/problems/count-pairs-with-given-sum5022/1) | GFG | 🟢 Basic | [§13a Pair Sum (Unsorted)](#a-pair-sum-in-unsorted-array) | 💡 Medium |
| 22 | [GFG — Pythagorean Triplet](https://www.geeksforgeeks.org/problems/pythagorean-triplet3018/1) | GFG | 🟡 Medium | [§13g Pythagorean Triplet](#g-pythagorean-triplet-problem) | 🔵 Low |
| 23 | [LeetCode 153 — Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | LC | 🟡 Medium | [§11v Find Min Rotated](#variant-find-minimum-in-rotated-sorted-array-) | 🔥 High |
| 24 | [LeetCode 875 — Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) | LC | 🟡 Medium | [§16 Koko Eating Bananas](#16-koko-eating-bananas-binary-search-on-answer-) | 🔥 High |
| 25 | [LeetCode 278 — First Bad Version](https://leetcode.com/problems/first-bad-version/) | LC | 🟢 Easy | [§16v First Bad Version (Predicate)](#variant-first-bad-version-lc-278) | 🔥 High |
| 26 | [LeetCode 74 — Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) | LC | 🟡 Medium | [§17 Search 2D Matrix](#17-search-a-2d-matrix-) | 🔥 High |
| 38 | [LeetCode 240 — Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/) | LC | 🟡 Medium | [§17v Search 2D Matrix II](#variant--lc-240-search-a-2d-matrix-ii) | 🔥 High |
| 27 | [GFG — Pair with Given Sum in a Sorted Array](https://www.geeksforgeeks.org/problems/pair-with-given-sum-in-a-sorted-array4940/1) | GFG | 🟢 Easy | [§13c Count Pairs (Sorted)](#c-count-pairs-in-sorted-array) | 💡 Medium |
| 28 | [LeetCode 18 — 4Sum](https://leetcode.com/problems/4sum/) | LC | 🟡 Medium | [§13e 4Sum](#variant-4sum-lc-18) | 💡 Medium |
| 29 | [LeetCode 11 — Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | LC | 🟡 Medium | [§13f Container](#f-container-with-most-water) | 🔥 High |
| 37 | [LeetCode 1539 — Kth Missing Positive Number](https://leetcode.com/problems/kth-missing-positive-number/) | LC | 🟢 Easy | [§19 Kth Missing Positive](#19-kth-missing-positive-number) | 🔥 High |

### 🔴 Advanced

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 30 | [LeetCode 4 — Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) | LC | 🔴 Hard | [§14 Median of Two Arrays](#14-median-of-two-sorted-arrays) | 🔥 Very High |
| 33 | [GFG — Allocate Minimum Pages](https://www.geeksforgeeks.org/problems/allocate-minimum-number-of-pages0937/1) | GFG | 🔴 Hard | [§20 Allocate Pages](#20-allocate-the-minimum-number-of-pages) | 🔥 High |
| 34 | [LeetCode 1011 — Capacity To Ship Packages](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/description/) | LC | 🟡 Medium | [§20v Ship Packages](#variant-lc-1011-capacity-to-ship-packages) | 🔥 High |
| 36 | [LeetCode 981 — Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) | LC | 🟡 Medium | [§18 Time Based KV Store](#18-time-based-key-value-store-) | 🔥 High |

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  : 15 problems  ███████████░░░░░░░░░░░░░░  (43%)
🟡 Medium        : 18 problems  █████████████░░░░░░░░░░░░  (51%)
🔴 Hard          :  2 problems  █░░░░░░░░░░░░░░░░░░░░░░░░  ( 6%)
─────────────────────────────
📌 Total         : 35 problems
🔗 LeetCode      : 24 problems
🔗 GeeksforGeeks : 11 problems
```

> 💡 **Tip:** Start with 🟢 Easy problems to build fundamentals, then progress to 🟡 Medium Binary Search variants. The 🔴 Hard problems (Median of Two Arrays, Allocate Pages) are frequently asked in **FAANG** interviews.

---

<a id="23-section-coverage-tracker"></a>