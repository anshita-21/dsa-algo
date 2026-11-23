# 📊 Arrays — Data Structures & Algorithms

> 🎯 **A comprehensive guide** covering essential array algorithms including **Kadane's Algorithm**, **Boyer-Moore Voting**, **Prefix Sum**, **Two-Pointer**, and **Sliding Window** techniques.

### ⚡ Time Complexity at a Glance

| Operation | Complexity | Notes |
|:---|:---:|:---|
| 🔍 **Search** | `O(n)` / `O(log n)` | Unsorted / Sorted (Binary Search) |
| ➕ **Insert** | `O(n)` | `O(1)` at the end |
| ❌️ **Delete** | `O(n)` | `O(1)` from the end |
| 📖 **Access (i-th)** | `O(1)` | Direct index access |
| ✏️ **Update (i-th)** | `O(1)` | Direct index update |

---

### 🧭 Array Interview Patterns — Quick Decision Map

> Match the **cue** in the problem statement to the **technique** — the fastest way to pick an approach under interview pressure.

| When you see… | Reach for… | In this doc |
|:---|:---|:---:|
| Contiguous subarray with **max / min sum** | **Kadane's Algorithm** | §18 |
| **Fixed** window — "of size k" | **Fixed Sliding Window** | §21.a–f |
| **Variable** window — "longest / shortest … satisfying X" | **Variable Sliding Window** | §21.g–k |
| **Sorted** array — find a pair / triplet | **Two Pointers** | §23 |
| Repeated **range-sum** queries | **Prefix Sum** | §22 |
| Many **range updates** `(L, R, +x)` | **Difference Array / Scanline** | §22.b |
| Element appearing **> n/2 times** | **Boyer-Moore Voting** | §19 |
| **In-place** rotate / reverse | **Reversal Algorithm** | §10 |
| Subarray sum **with negatives** | **Prefix Sum + HashMap** | §21.d |
| Aggregate of **"all except self"** | **Prefix + Suffix pass** | §22.e |

---

<a id="1-table-of-contents"></a>
## 1. 📑 Table of Contents 💤

#### 🟢 Fundamentals
- [2. Search Operations (Unsorted Array) 💤](#2-search-operations-unsorted-array)
- [3. Largest Element in Array 💤](#3-largest-element-in-array)
- [4. Check If the Array is Sorted or Not ⚡](#4-check-if-the-array-is-sorted-or-not)
- [5. Find Second Largest Element 🔥](#5-find-second-largest-element)
- [6. Find Unique Elements From Sorted Array 🔥🔥](#6-find-unique-elements-from-sorted-array)

#### 🔵 Array Manipulation
- [7. Move All Zeros to the End 🔥🔥](#7-move-all-zeros-to-the-end)
- [8. Reverse an Array 🔥](#8-reverse-an-array)
- [9. Left Rotate an Array by One ⚡](#9-left-rotate-an-array-by-one)
- [10. Left Rotate an Array by D 🔥🔥](#10-left-rotate-an-array-by-d)

#### 🟡 Classic Problems
- [11. Leaders in an Array ⚡](#11-leaders-in-an-array)
- [12. Frequencies in a Sorted Array ⚡](#12-frequencies-in-a-sorted-array)
- [13. Best Time to Buy and Sell Stock 🔥🔥](#13-best-time-to-buy-and-sell-stock)
- [14. Stock Buy and Sell 🔥🔥](#14-stock-buy-and-sell)
- [15. Trapping Rain Water 🔥🔥](#15-trapping-rain-water)
- [16. Maximum Consecutive 1s 🔥](#16-maximum-consecutive-1s)
- [17. Longest Turbulent Subarray ⚡](#17-maximum-length-even-odd-subarray)

#### 🔴 Advanced Algorithms
- [18. Kadane's Algorithm 🔥🔥](#18-kadanes-algorithm)
  - [a. Maximum Sum Subarray 🔥🔥](#a-maximum-sum-subarray)
  - [b. Minimum Sum Subarray ⚡](#b-minimum-sum-subarray)
  - [c. Maximum Circular Subarray Sum 🔥](#c-maximum-circular-subarray-sum)
- [19. Majority Element — Boyer-Moore Voting 🔥🔥](#19-majority-element-in-an-array)
  - [19.1. Majority Element II 🔥](#19-1-majority-element-ii)
- [20. Minimum Group Flips 💤](#20-minimum-group-flips-to-make-the-same)

#### 🟣 Sliding Window & Prefix Sum
- [21. Sliding Window Techniques 🔥🔥](#21-sliding-window-techniques)
  - [a. Max Sum Subarray of size K 🔥🔥](#a-max-sum-subarray-of-size-k)
  - [b. Subarray of size K with Given Sum ⚡](#b-subarray-of-size-k-with-given-sum)
  - [c. Subarray with Given Sum (+ve only) 🔥](#c-subarray-with-given-sum-only-positive-elements)
  - [d. Subarray with Given Sum (±) 🔥🔥](#d-subarray-with-given-sum--elements)
  - [e. N-bonacci Number 💤](#e-n-bonacci-number)
  - [f. Count Distinct in Every Window of K 🔥🔥](#f-count-distinct-elements-in-every-window-of-size-k)
  - [g. Longest Substring Without Repeating Characters (LC 3) 🔥🔥](#g-longest-substring-without-repeating-characters--lc-3)
  - [h. Longest Repeating Character Replacement (LC 424) 🔥](#h-longest-repeating-character-replacement--lc-424)
  - [i. Anagram Search — Permutation in String (LC 567) & Find All Anagrams (LC 438) 🔥🔥](#i-anagram-search--lc-567--lc-438)
  - [j. Minimum Window Substring (LC 76) 🔥🔥](#j-minimum-window-substring--lc-76)
  - [k. Max Consecutive Ones III (LC 1004) 🔥](#k-max-consecutive-ones-iii--lc-1004)
- [22. Prefix Sum 🔥🔥](#22-prefix-sum)
  - [a. Find Equilibrium Point ⚡](#a-find-equilibrium-point)
  - [b. Range Update Queries (Scanline) ⚡](#b-range-update-queries-on-array-scanline-algorithm)
  - [c. Max Overlapping Intervals (Sweep Line) 🔥](#c-max-overlapping-intervals-sweep-line)
  - [d. Array Divided into 3 Equal Parts ⚡](#d-array-divided-into-3-parts-with-equal-sum)
  - [e. Product of Array Except Self (LC 238) 🔥🔥](#e-product-of-array-except-self--lc-238)

Two-pointer classics (Two Sum, 3Sum, Container With Most Water) → [Searching §13](06_Searching.md#13-two-pointer-approach)

---

### ⚠️ Java Gotcha — `substring` takes an *end index*, not a length

> **`s.substring(int beginIndex, int endIndex)`** — the second argument is an **exclusive end index**, never a length.

If you are tracking a window **length**, you must add it to the start:

```java
// ❌️ WRONG — passes a length where an end index is expected
return s.substring(minStart, minLen);

// ✅ RIGHT — end index = start + length
return s.substring(minStart, minStart + minLen);
```

This is the single most common Java string bug in sliding-window problems (§21.g–k, especially [§21.j Minimum Window Substring](#j-minimum-window-substring--lc-76)). An IDE catches it in seconds; a whiteboard does not. **Muscle memory: if you're tracking a length, you always add it to the start.**

---

<a id="2-search-operations-unsorted-array"></a>
## 2. Search Operations (Unsorted Array) 💤

**🎯 Problem:** [GFG — Search an Element in an Array](https://www.geeksforgeeks.org/problems/search-an-element-in-an-array-1587115621/1) 💤

> 🔍 Perform a **linear search** — iterate through every element until a match is found.

| Input | Output |
|:---|:---|
| `arr = {20, 5, 7, 25}`, `x = 5` | `1` |
| `arr = {20, 5, 7, 25}`, `x = 99` | `-1` (not found) |

```java
public class Test {

    public static void main(String[] args) {
        int arr[] = { 20, 5, 7, 25 };
        int x = 5;
        System.out.println(search(arr, x));
    }

    // linear search: iterate and return the index of the first occurrence of x
    private static int search(int[] arr, int x) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == x) {
                return i;
            }
        }
        return -1; // return -1 if x is not present in the array
    }
}
```

**⚡ Time Complexity:** `O(n)` for the unsorted array.
**💾 Space:** `O(1)`

---

<a id="3-largest-element-in-array"></a>
## 3. Largest Element in Array 💤

**🎯 Problem:** [GFG — Largest Element in Array](https://www.geeksforgeeks.org/problems/largest-element-in-array4009/0) 💤

**Algorithm:**
1. Assume the first element is the largest (`max = arr[0]`).
2. Iterate through the remaining elements; update `max` whenever a larger element is found.
3. Return `max`.

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 20, 5, 7, 25 };
        System.out.println(largest(arr));
    }

    private static int largest(int[] arr) {
        int max = arr[0]; // assume the first element is the largest
        for (int i = 1; i < arr.length; i++) {
            if (max < arr[i]) {
                max = arr[i]; // update max if a larger element is found
            }
        }
        return max;
    }
}
```

**🧩 Java 8 Stream Alternative:**

```java
import java.util.Arrays;

int largestElement = Arrays.stream(arr).max().getAsInt();
System.out.println(largestElement);
```

> ⚡ **Time:** `O(n)` · 💾 **Space:** `O(1)`

---

<a id="4-check-if-the-array-is-sorted-or-not"></a>
## 4. Check If the Array is Sorted or Not ⚡

<a id="4a-check-if-array-is-sorted-basic"></a>

### 4.a Check if Array is Sorted (Basic) ⚡

**🎯 Problem:** [GFG — Check if Array is Sorted](https://www.geeksforgeeks.org/problems/check-if-an-array-is-sorted0701/1) ⚡

> 💡 Compare each element with its predecessor. If any `arr[i-1] > arr[i]`, the array is **not sorted**.

**Algorithm:**
1. Start from the second element and compare each element with its predecessor.
2. If any `arr[i-1] > arr[i]`, the array is not sorted — break early and return false.
3. If the entire traversal completes without violation, the array is sorted.

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 2, 5, 7, 25 };
        boolean sorted = true;
        for (int i = 1; i < arr.length; i++) {
            if (arr[i - 1] > arr[i]) {
                sorted = false;
                break;
            }
        }
        System.out.println(sorted);
    }
}
```

**⚡ Time Complexity:** O(n) &nbsp; **💾 Space:** O(1)

---

<a id="4b-check-if-array-is-sorted-and-rotated"></a>

### 4.b Check if Array Is Sorted and Rotated 🔥

**🎯 Problem:** [1752 — Check if Array Is Sorted and Rotated](https://leetcode.com/problems/check-if-array-is-sorted-and-rotated/description/) 🔥

> 💡 A sorted-and-rotated array has **at most one descent point** — one place where `nums[i] > nums[(i+1) % n]`. Count those; if count ≤ 1 the array qualifies.

**Example:**

| Input | Descent points | Output |
|:---|:---|:---:|
| `[3, 4, 5, 1, 2]` | `5 > 1` → count = 1 | `true` |
| `[2, 1, 3, 4]` | `2 > 1` and `4 > 2` (wrap) → count = 2 | `false` |
| `[1, 2, 3]` | none → count = 0 | `true` |

**Algorithm:**
1. Loop `i = 0` to `n-1`, compare `nums[i]` with `nums[(i+1) % n]` (the `% n` handles the wrap-around).
2. Count every position where `nums[i] > nums[(i+1) % n]`.
3. Return `count <= 1`.

```java
class Solution {
    public boolean check(int[] nums) {
        int n = nums.length;
        int count = 0;
        for (int i = 0; i < n; i++) {
            if (nums[i] > nums[(i + 1) % n]) {
                count++;
            }
            if (count > 1) return false;
        }
        return true;
    }
}
```

**⚡ Time Complexity:** O(n) &nbsp; **💾 Space:** O(1)

**🔍 Dry Run — `[2, 1, 3, 4]` → expected `false`**

`n = 4`

| i | nums[i] | nums[(i+1) % n] | nums[i] > next? | count |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 2 | nums[1] = 1 | 2 > 1 ✅ | 1 |
| 1 | 1 | nums[2] = 3 | 1 > 3 ❌️ | 1 |
| 2 | 3 | nums[3] = 4 | 3 > 4 ❌️ | 1 |
| 3 | 4 | nums[0] = 2 | 4 > 2 ✅ | **2** → return `false` |

> Count hit 2 — two descent points means the array was **not** simply rotated from a sorted order.

**🔍 Dry Run — `[3, 4, 5, 1, 2]` → expected `true`**

`n = 5`

| i | nums[i] | nums[(i+1) % n] | nums[i] > next? | count |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 3 | nums[1] = 4 | 3 > 4 ❌️ | 0 |
| 1 | 4 | nums[2] = 5 | 4 > 5 ❌️ | 0 |
| 2 | 5 | nums[3] = 1 | 5 > 1 ✅ | 1 |
| 3 | 1 | nums[4] = 2 | 1 > 2 ❌️ | 1 |
| 4 | 2 | nums[0] = 3 | 2 > 3 ❌️ | 1 |

> Count = 1 — exactly one descent point (the rotation boundary `5 → 1`). Return `true`.

> 🔗 **See also — searching *within* a rotated sorted array** (binary search): [Search in Rotated Sorted Array — LC 33](06_Searching.md#11-search-in-a-sorted-rotated-array) · [Find Minimum in Rotated Sorted Array — LC 153](06_Searching.md#variant-find-minimum-in-rotated-sorted-array-)

---

<a id="5-find-second-largest-element"></a>
## 5. Find Second Largest Element 🔥

**🎯 Problem:** [GFG — Second Largest](https://www.geeksforgeeks.org/problems/second-largest3735/1) 🔥

> 📌 If the largest element appears multiple times, all occurrences are the **largest** — the second largest must be a *distinct* smaller value.

**📊 Example:** `arr = {20, 5, 7, 20, 15}` → Second largest: **15** *(since 20 appears twice)*

**Algorithm:**
1. Initialize `max` to the first element and `secLg` to `Integer.MIN_VALUE`.
2. For each element: if it exceeds `max`, demote the old `max` to `secLg` and update `max`; else if it is strictly between `secLg` and `max`, update `secLg`.
3. Return `secLg` (or -1 if no distinct second largest exists).

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 20, 5, 7, 20, 15 };
        System.out.println(secondLargest(arr));
    }

    private static int secondLargest(int[] arr) {
        int max = arr[0], secLg = Integer.MIN_VALUE;
        for (int k : arr) {
            if (max < k) {
                secLg = max; // the previous max becomes the second largest
                max = k;     // update the current max
            } else if (k < max && k > secLg) {
                // update second largest if current element is between max and secLg
                secLg = k;
            }
        }
        return secLg == Integer.MIN_VALUE ? -1 : secLg;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1) In the array 20 occurs 2 times, so both should be considered the largest number. Hence, 15 is the second largest number.

---

<a id="6-find-unique-elements-from-sorted-array"></a>
## 6. Find Unique Elements From Sorted Array 🔥🔥

**🎯 Problem:** [26 — Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) 🔥🔥 · **Extended:** [80 — Remove Duplicates from Sorted Array II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/) 🔥

Find the unique elements from the array, and put them in the same array at the beginning. Use the same array to store the unique elements at the beginning of the array. While display ignore the remaining part of the array.

**Algorithm:**
1. `j` is the write-pointer, starts at 0 (pointing to the last placed unique element).
2. `i` scans from 1; whenever `nums[i] != nums[j]`, write `nums[i]` at `nums[++j]`.
3. Return `j + 1` — the count of unique elements.

```java
class Solution {
    public int removeDuplicates(int[] nums) {
        int j = 0;
        for (int i = 1; i < nums.length; i++) {
            if (nums[i] != nums[j]) {
                nums[++j] = nums[i];
            }
        }
        return j + 1;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

---

<a id="7-move-all-zeros-to-the-end"></a>
## 7. Move All Zeros to the End 🔥🔥

A given array can contain multiple zeros. Move all the zeros to the end of the array and preserve the order of other elements.

**🎯 Problem:** [283 — Move Zeroes](https://leetcode.com/problems/move-zeroes/) 🔥🔥 · **Similar:** [27 — Remove Element](https://leetcode.com/problems/remove-element/) ⚡

**📊 Example:** `{8, 5, 0, 10, 0, 20}` → `{8, 5, 10, 20, 0, 0}`

**Algorithm:**
1. Maintain a `nonZero` pointer that tracks the next position for a non-zero element.
2. Iterate through the array; whenever a non-zero element is found, swap it with the element at `nonZero` and advance the pointer.
3. After traversal, all zeros are naturally pushed to the end while preserving the order of non-zero elements.

<img src="img/two_pointer_move_zeros.png" alt="Two-Pointer Move Zeros Partitioning" width="600"/>

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int arr[] = { 8, 5, 0, 10, 0, 20 };
        int nonZero = 0; // index to place the next non-zero element
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] != 0) {
                // swap current non-zero element with the element at nonZero index
                swap(arr, i, nonZero);
                nonZero++; // ✅ only advances when nums[i] != 0
            }
        }
        System.out.println(Arrays.toString(arr));
    }

    private static void swap(int arr[], int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

**🛡️ Optimization** — avoid swapping with itself:

```java
for (int i = 0; i < n; i++) {
    if (arr[i] != 0) {
        // to avoid swapping with itself
        if (i != nonZero) {
            swap(arr, i, nonZero);
        }
        nonZero++;
    }
}
```

---

<a id="8-reverse-an-array"></a>
## 8. Reverse an Array 🔥

**🎯 Problem:** [344 — Reverse String](https://leetcode.com/problems/reverse-string/) 🔥 · **Related:** [GFG — Reverse an Array](https://www.geeksforgeeks.org/problems/reverse-an-array/0) 💤

**Algorithm:**
1. Use two pointers: `i` at the start and `j` at the end of the array.
2. Swap `arr[i]` and `arr[j]`, then move both pointers inward.
3. Repeat until the pointers meet or cross.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int arr[] = { 8, 5, 0, 10, 0, 20 };
        // two-pointer approach: i from start, j from end
        for (int i = 0, j = arr.length - 1; i < j; i++, j--) {
            swap(arr, i, j); // swap elements at i and j to reverse
        }
        System.out.println(Arrays.toString(arr));
    }
    private static void swap(int arr[], int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

---

<a id="9-left-rotate-an-array-by-one"></a>
## 9. Left Rotate An array by One ⚡

**🎯 Problem:** [GFG — Cyclically Rotate an Array by One](https://www.geeksforgeeks.org/problems/cyclically-rotate-an-array-by-one2614/1) 💤

**📊 Example:**
- **I/P:** {1, 2, 3, 4, 5}  
- **O/P:** {2, 3, 4, 5, 1}

| Input | Output |
|:---|:---|
| `{1, 2, 3, 4, 5}` | `{2, 3, 4, 5, 1}` |

> ↩️ **Counterclockwise rotation** = Left rotation. Store the first element, shift everything left, place it at the end.
**💡 Note:** The counterclockwise rotation is called as left rotation.

**Algorithm:**
1. Save the first element in a temporary variable.
2. Shift all remaining elements one position to the left.
3. Place the saved element at the last position.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 1, 2, 3, 4, 5 };
        int temp = arr[0]; // store the first element
        // shift all elements to the left by one position
        for (int i = 1; i < arr.length; i++) {
            arr[i - 1] = arr[i];
        }
        // place the first element at the last position
        arr[arr.length - 1] = temp;
        System.out.println(Arrays.toString(arr));
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

---

<a id="10-left-rotate-an-array-by-d"></a>
## 10. Left Rotate an array by D 🔥🔥

**🎯 Problem:** [189 — Rotate Array](https://leetcode.com/problems/rotate-array/) 🔥🔥 · **Related:** [GFG — Rotate Array](https://www.geeksforgeeks.org/problems/rotate-array-by-n-elements-1587115621/1) 🔥

The solution should be in place, i.e. without using another array. Assume D <= Number of elements in the array. If D is greater than n then modify it as:- d = d % n.

> 🔄 In-place rotation using the **Reversal Algorithm**. If `D > n`, normalize: `d = d % n`.

**↔️ Left vs Right Rotate — Visual Comparison (D = 2)**

```
Original:     [ 1,  2,  3,  4,  5 ]
               ↑↑   ←←←←←←←←←←←
Left  by 2:  [ 3,  4,  5,  1,  2 ]   (first D elements wrap to the end)

Original:     [ 1,  2,  3,  4,  5 ]
                         →→→→→→→↑↑
Right by 2:  [ 4,  5,  1,  2,  3 ]   (last D elements wrap to the front)
```

> 💡 **Key insight:** Left rotate by D  ≡  Right rotate by (n − D)

| Input | Output |
|:---|:---|
| `arr = {1, 2, 3, 4, 5}`, `D = 2` (left) | `{3, 4, 5, 1, 2}` |
| `arr = {1, 2, 3, 4, 5}`, `D = 2` (right) | `{4, 5, 1, 2, 3}` |

**🧠 How to Remember the Reversal Order**

> **Reverse MOVERS → Reverse STAYERS → Reverse ALL**
>
> *Movers* = the elements that travel across the array.

| | Left Rotate by D | Right Rotate by D |
|:---|:---|:---|
| **Movers** | first D elements (travel to end) | last D elements (travel to front) |
| **Stayers** | `[D .. n-1]` | `[0 .. n-D-1]` |
| **Step 1** | reverse `[0 .. D-1]` | reverse `[n-D .. n-1]` |
| **Step 2** | reverse `[D .. n-1]` | reverse `[0 .. n-D-1]` |
| **Step 3** | reverse `[0 .. n-1]` | reverse `[0 .. n-1]` |

> 🎯 **Quick recall:** *Which end are elements moving from?* → That's your movers chunk. Reverse movers, reverse stayers, reverse all.

**🧠 Algorithm — Three Reversals:**

```mermaid
flowchart LR
    A["🟦 Original<br/>[1, 2, 3, 4, 5]"] --> B["🟨 Step 1: Reverse<br/>first k elements<br/>[2, 1, 3, 4, 5]"]
    B --> C["🟨 Step 2: Reverse<br/>remaining elements<br/>[2, 1, 5, 4, 3]"]
    C --> D["🟩 Step 3: Reverse<br/>entire array<br/>[3, 4, 5, 1, 2]"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B warning
    class C warning
    class D success
```

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 1, 2, 3, 4, 5 };
        int d = 2;
        leftRotate(arr, d);
        System.out.println(Arrays.toString(arr));
    }

    private static void leftRotate(int[] arr, int d) {
        // Step 1: Reverse the first d elements
        reverse(arr, 0, d - 1);
        // Step 2: Reverse the remaining part of the array
        reverse(arr, d, arr.length - 1);
        // Step 3: Reverse the entire array to get the final left rotation
        reverse(arr, 0, arr.length - 1);
    }

    // reverse helper function using two pointers
    private static void reverse(int[] arr, int i, int j) {
        while (i < j) {
            int temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;
            i++;
            j--;
        }
    }
}
```

**⚡ Time Complexity:** θ(d + (n-d) + n) = θ(2n) = θ(n)      
**💾 Space Complexity:** θ(1)

**↪️ Right Rotate by D**

To right-rotate the array by k positions, you can follow a similar approach to the left rotation but with a slight modification in the steps. Instead of reversing the first `k` elements and then the remaining elements, you need to reverse the last `k` elements first, then the first `n - k` elements, and finally reverse the entire array. Here's how you can do it:

```java
private static void rightRotateByK(int[] arr, int d) {
    int n = arr.length;
    d = d % n; // in case d is larger than n
    // Step 1: Reverse the last d elements
    reverse(arr, n - d, n - 1);  
    // Step 2: Reverse the first n - d elements
    reverse(arr, 0, n - d - 1);  
    // Step 3: Reverse the entire array to get the final right rotation
    reverse(arr, 0, n - 1);  
}
```

---

<a id="11-leaders-in-an-array"></a>
## 11. Leaders in an array ⚡

**🎯 Problem:** [GFG — Leaders in an Array](https://www.geeksforgeeks.org/problems/leaders-in-an-array-1587115620/1) 🔥

For a given array find all the leader elements. You can display elements in any order.

**📊 Example:**
- **I/P:** arr = {7, 10, 4, 3, 6, 5, 2}  
- **O/P:** 10 6 5 2

**💡 Definition:** A "leader" in an array is an element that is greater than or equal to all the elements to its right. For example, in the array [16, 17, 4, 3, 5, 2], the leaders are 17, 5, and 2. They are leaders because no elements to their right are larger than themselves. The rightmost element in the array will be always a leader because there is no element to its right.

In the case of ascending sorted array { 10, 20, 30 }, only the last element is the leader whereas in the case of descending sorted array like { 30, 20, 10 } every element is a leader.

**📊 Special Cases:**
- **I/P:** {10, 20, 30}
  **O/P:** 30
- **I/P:** {30, 20, 10}
  **O/P:** 10 20 30

> 🏆 A **leader** is an element that is **≥ all elements to its right**. The rightmost element is always a leader.

| Input | Output |
|:---|:---|
| `{7, 10, 4, 3, 6, 5, 2}` | `10 6 5 2` |
| `{10, 20, 30}` *(ascending)* | `30` *(only last)* |
| `{30, 20, 10}` *(descending)* | `10 20 30` *(all are leaders)* |

> 💡 **Strategy:** Scan from **right to left**, keeping track of the maximum seen so far.

**Algorithm:**
1. Start with the rightmost element as the current leader (it is always a leader).
2. Traverse the array from right to left; whenever an element exceeds the current leader, update the leader and print it.
3. All printed elements are the leaders of the array.

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 7, 10, 4, 3, 6, 5, 2 };
        leaders(arr);
    }

    private static void leaders(int[] arr) {
        int n = arr.length;
        int leader = arr[n - 1]; // rightmost element is always a leader
        System.out.print(leader + " ");

        // scan the array from right to left
        for (int i = n - 2; i >= 0; i--) {
            // if current element is >= the leader to its right (GFG counts equals)
            if (arr[i] >= leader) {
                leader = arr[i]; // update leader
                System.out.print(leader + " ");
            }
        }
    }
}
```

<details>
<summary><b>💡 Insight: Use add() + reverse instead of addFirst() when returning a list</b></summary>

When returning an `ArrayList` instead of printing, the natural instinct is to use `addFirst()` (Java 21+) to maintain left-to-right order while scanning right-to-left. **Don't — it makes the solution O(n²).**

**Why `addFirst()` is O(n):** `ArrayList` is backed by a plain array. Inserting at index 0 shifts every existing element one position right. With k elements already in the list, each `addFirst()` costs O(k). Over n calls: 0+1+2+...+(n-1) = **O(n²)** total.

**Worst case:** a fully descending array (e.g. `{5,4,3,2,1}`) — every element is a leader, so `addFirst()` is called n times.

**Fix — use `add()` + `Collections.reverse()` at the end:**

```java
static ArrayList<Integer> leaders(int arr[]) {
    int n = arr.length, leader = Integer.MIN_VALUE;
    ArrayList<Integer> result = new ArrayList<>();
    for (int i = n - 1; i >= 0; i--) {
        if (arr[i] >= leader) {
            leader = arr[i];
            result.add(leader);       // O(1) amortized — appends to end
        }
    }
    Collections.reverse(result);      // O(k), one pass
    return result;
}
```

`add()` appends to the end of the backing array — O(1) amortized. `Collections.reverse()` is a single O(k) pass. Total: **O(n)**.

> Use `ArrayDeque` / `LinkedList` if you truly need O(1) `addFirst()`, but `add() + reverse` is cleaner and more interview-friendly.

---

</details>
<br/>

---

<a id="12-frequencies-in-a-sorted-array"></a>
## 12. Frequencies in a sorted Array ⚡

**🎯 Problem:** [GFG — Frequency in a Sorted Array](https://www.geeksforgeeks.org/problems/frequency-of-array-elements-1587115620/0) ⚡ · *full write-up in [Hashing §10](07_Hashing.md#10-in-place-frequency-count-in-an-array)*

> 📊 Since the array is **already sorted**, identical elements are contiguous — count them in a single pass without a HashMap.

**📊 Example:** `{10, 10, 10, 25, 30, 30}` → `10=3, 25=1, 30=2`

You may approach using HashMap. However, since the array is sorted, you can take advantage of that property to make your solution more efficient and concise. You can count the frequency of each element in a single pass without needing a `HashMap`.

> 🔗 **Also see:** [Frequencies in an unsorted array](07_Hashing.md#9-frequencies-of-array-elements)

**Algorithm:**
1. Initialize a counter to 1 and iterate from the second element.
2. If the current element equals the previous one, increment the counter; otherwise, print the previous element with its count and reset the counter.
3. After the loop, print the last group's element and count.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 10, 10, 10, 25, 30, 30 };
        frequencyInSortedArray(arr);
    }

    private static void frequencyInSortedArray(int[] arr) {
        int count = 1, n = arr.length;
        for (int i = 1; i < n; i++) {
            // if current element is same as previous, increment count
            if (arr[i] == arr[i - 1]) {
                count++;
            } else {
                // print previous element and its count
                System.out.println(arr[i - 1] + ": " + count);
                count = 1; // reset count for the new element
            }
        }
        // print the count for the last group of elements
        System.out.println(arr[n - 1] + ": " + count);
    }
}
```

**⚡ Time Complexity:** O(n) &nbsp; **💾 Space:** O(1)

---

<a id="13-best-time-to-buy-and-sell-stock"></a>
## 13. Best Time to Buy and Sell Stock 🔥🔥

**🎯 Problem:** [121 — Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) 🔥🔥

> 📈 Given daily stock prices, buy on one day and sell on a **later** day for the **maximum profit** (`arr[j] – arr[i]` with `j > i`). If no later day is priced higher, the profit is **0** — you simply don't transact.

| Input | Output | Explanation |
|:---|:---:|:---|
| `{2, 3, 10, 6, 4, 8, 1}` | **8** | Buy@2, sell@10 |
| `{7, 9, 5, 6, 3, 2}` | **2** | Buy@7, sell@9 |
| `{10, 20, 30}` | **20** | Buy@10, sell@30 |
| `{30, 10, 8, 2}` | **0** | Descending → no profit, don't transact |

If the array is ascending sorted like {10, 20, 30}, the result is `lastElement - firstElement`. If the array is in descending order like {30, 10, 8, 2}, no buy-then-sell pair yields a gain, so the answer is `0`.

**⚠️ Naive — O(n²):**

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 2, 3, 10, 6, 4, 8, 1 };
        System.out.println(maxProfit(arr));
    }

    // Naive solution: Consider all pairs (i, j) such that j > i
    private static int maxProfit(int[] arr) {
        int res = 0; // 0 = no transaction is always an option
        for (int i = 0; i < arr.length - 1; i++) {
            for (int j = i + 1; j < arr.length; j++) {
                res = Math.max(res, arr[j] - arr[i]);
            }
        }
        return res;
    }
}
```

**⚡ Time Complexity:** θ(n²)      
**💾 Space Complexity:** θ(1)

**⚡ Efficient Solution O(n):** We consider every element of the array as `j` and also keep track of the minimum element so far.

**Algorithm:**
1. Initialize `minVal` to the first element and `res` to `0` (the profit of doing nothing).
2. For each subsequent element `arr[j]`, update `res` with `max(res, arr[j] - minVal)`.
3. Update `minVal` to the minimum of itself and `arr[j]`, ensuring we always track the lowest buy price seen before index j.

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 2, 3, 10, 6, 4, 8, 1 };
        System.out.println(maxProfit(arr));
    }

    // Efficient solution: track the lowest buy price seen so far
    private static int maxProfit(int[] arr) {
        int res = 0;          // best profit so far; 0 = don't transact
        int minVal = arr[0];  // lowest buy price seen so far
        for (int j = 1; j < arr.length; j++) {
            // sell at arr[j] after buying at the cheapest earlier price
            res = Math.max(res, arr[j] - minVal);
            // update the cheapest buy price for the next iteration
            minVal = Math.min(minVal, arr[j]);
        }
        return res;
    }
}
```

<details>
<summary>📝 Dry Run for <code>arr = {2, 3, 10, 6, 4, 8, 1}</code></summary>

| j | `arr[j]` | `res` | `minVal` |
|:---:|:---:|:---:|:---:|
| init | — | 0 | 2 |
| 1 | 3 | max(0, 3-2) = **1** | min(2, 3) = **2** |
| 2 | 10 | max(1, 10-2) = **8** | min(2, 10) = **2** |
| 3 | 6 | max(8, 6-2) = **8** | min(2, 6) = **2** |

---

</details>

---

<a id="14-stock-buy-and-sell"></a>
## 14. Stock Buy and Sell 🔥🔥

**🎯 Problem:** [122 — Best Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) 🔥🔥 · **Related:** [GFG — Stock Buy and Sell](https://www.geeksforgeeks.org/problems/stock-buy-and-sell2615/0) 🔥

> 💹 Given stock prices for upcoming days, find the **maximum profit** by buying and selling multiple times.

The array contains the price of the stock in upcoming days. We have to buy the stock and sell it in upcoming days. Find the maximum profit. Stocks can't be sold on the same day.

**📊 Examples:**

| Input | Output | Strategy |
|:---|:---:|:---|
| `{1, 5, 3, 8, 12}` | **13** | Buy@1 sell@5, buy@3 sell@12 |
| `{30, 20, 10}` | **0** | Prices only fall → no profit |
| `{10, 20, 30}` | **20** | Buy@10 sell@30 |
| `{1, 5, 3, 1, 2, 8}` | **11** | Buy@1 sell@5, buy@1 sell@8 |

For arr[] = {1, 5, 3, 8, 12} buy at 1 and sell at 5. Again buy at 3 and sell at 12. Total profit = (5-1) + (12-3) = 13

If prices are sorted in ascending order {10, 20, 30} then maximum profit can be achieved when buying on 1st day and selling on the last day. Similarly, if prices are sorted in descending order {30, 20, 10} then maximum profit = 0.

If the prices are going down then we will let them go down. Once the price reaches the bottom then we will buy the stock. When prices are going up we will let them go up. Once it reaches a peak then we will sell the stock. So, we will have to find the bottom and peak points.

> 💡 **Key Insight:** Sell whenever the price rises — every upward step contributes to profit. `profit += arr[i] - arr[i-1]` whenever `arr[i] > arr[i-1]`.

**We sell whenever we see a rise in the price. Consider prices {1, 5, 3, 8, 12} buy at 3, sell at 8, again sell 12 so it will give 12 – 3 = 9 (cumulative effect).**

**Algorithm:**
1. Initialize profit to 0.
2. For each consecutive pair, if today's price is higher than yesterday's, add the difference to profit (buy yesterday, sell today).
3. Return the accumulated profit -- every upward step is captured.

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 1, 5, 3, 8, 12 };
        int profit = 0;
        for (int i = 1; i < arr.length; i++) {
            // whenever the price goes up, buy on the previous day and sell on the current day
            if (arr[i] > arr[i - 1]) {
                profit += arr[i] - arr[i - 1];
            }
        }
        System.out.println(profit);
    }
}
```

**⚡ Time Complexity:** O(n) &nbsp; **💾 Space:** O(1)

---

<a id="15-trapping-rain-water"></a>
## 15. Trapping Rain Water 🔥🔥

**🎯 Problem:** [42 — Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) 🔥🔥 *(solved via O(n)-space lmax/rmax; two-pointer O(1) still needs fluency)* · **Related:** [GFG — Trapping Rain Water](https://www.geeksforgeeks.org/problems/trapping-rain-water-1587115621/1)

> 🌧️ A frequently asked DSA problem. Given `n` bars of different heights, compute how much **water** they can trap after rain.

| Input | Output |
|:---|:---:|
| `{2, 0, 2}` | **2** |
| `{3, 0, 1, 2, 5}` | **6** |
| `{5, 0, 6, 2, 3}` | **6** |

![Trapping Rain Water](img/trapping-rain-water.webp)

<img src="img/trapping_rain_water_lmax_rmax.png" alt="Trapping Rain Water — Left Max / Right Max" width="680"/>

If the array is sorted either in ascending or descending then we can’t collect any water because there is nothing to stop the water, it will flow.

  * Rightmost and leftmost bars can’t store the water, only middle ones can. Therefore iterate through i=1 to n-1 (considering 0-based index of the array).
  * In the ith bar how much water we can store? It depends upon 3 things:- left highest bar, right highest bar, and ith bar width. If ith bar width is 0 then max water that can be stored at ith bar = min(leftMaxBar, rightMaxBar). Considering the ith bar width, **`res[i] = min(leftMaxBar, rightMaxBar) - arr[i]`**.

> 📌 **Formula per bar:** `res[i] = min(leftMaxBar, rightMaxBar) - arr[i]`
> 
> Rightmost and leftmost bars can't store water — only middle bars can.  
> If the array is sorted (ascending or descending), no water can be trapped.

**⚠️ Naive — O(n²):** For every bar, re-scan the array to find the tallest bar on its left and on its right, then apply the formula directly. Correct, but it recomputes the same maxes for every index.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 5, 0, 6, 2, 3 };
        System.out.println(maxWater(arr)); // 6
    }

    private static int maxWater(int[] arr) {
        int n = arr.length, res = 0;
        for (int i = 0; i < n; i++) {
            // tallest bar in 0..i (includes arr[i] itself)
            int leftMax = 0;
            for (int j = 0; j <= i; j++) {
                leftMax = Math.max(leftMax, arr[j]);
            }
            // tallest bar in i..n-1
            int rightMax = 0;
            for (int j = i; j < n; j++) {
                rightMax = Math.max(rightMax, arr[j]);
            }
            // water above bar i = shorter wall - bar height
            res += Math.min(leftMax, rightMax) - arr[i];
        }
        return res;
    }
}
```

**⚡ Time Complexity:** O(n²) &nbsp; **💾 Space:** O(1)

<details>
<summary>📝 Dry Run — Naive · <code>arr = {5, 0, 6, 2, 3}</code> → 6</summary>

For each bar `i`, scan `0..i` for `leftMax` and `i..n-1` for `rightMax` (both ranges include `arr[i]`), then `water = min(leftMax, rightMax) - arr[i]`.

| i | arr[i] | leftMax (0..i) | rightMax (i..n-1) | min(L, R) | water = min − arr[i] | total |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 5 | 5 | 6 | 5 | 0 | 0 |
| 1 | 0 | 5 | 6 | 5 | **5** | 5 |
| 2 | 6 | 6 | 6 | 6 | 0 | 5 |
| 3 | 2 | 6 | 3 | 3 | **1** | 6 |
| 4 | 3 | 6 | 3 | 3 | 0 | **6** |

Total water trapped = **6**. Every `leftMax` / `rightMax` is recomputed from scratch — that is the O(n²) cost.

---

</details>
<br/>

**✅ Better — Pre-compute Left & Right Max Arrays:**

**🧠 Algorithm:**

1. Build a `lmax` array where `lmax[i]` is the tallest bar from the left up to index i.
2. Build an `rmax` array where `rmax[i]` is the tallest bar from the right up to index i.
3. For each bar i, the water trapped is `min(lmax[i], rmax[i]) - arr[i]`; sum all positive contributions.

```mermaid
flowchart TD
    A["🌧️ Array: [5, 0, 6, 2, 3]"] --> B["⬅️ Compute Left Max<br/>[5, 5, 6, 6, 6]"]
    A --> C["➡️ Compute Right Max<br/>[6, 6, 6, 3, 3]"]
    B --> D["🔢 water[i] = min(lMax, rMax) - arr[i]"]
    C --> D
    D --> E["💧 Total = 0 + 5 + 0 + 1 + 0 = 6"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B secondary
    class C secondary
    class D warning
    class E success
```

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 5, 0, 6, 2, 3 };
        int res = 0;
        int n = arr.length;
        int[] lmax = new int[n];
        int[] rmax = new int[n];

        // pre-compute max height to the left for each bar
        lmax[0] = arr[0];
        for (int i = 1; i < n; i++) {
            lmax[i] = Math.max(lmax[i - 1], arr[i]);
        }

        // pre-compute max height to the right for each bar
        rmax[n - 1] = arr[n - 1];
        for (int i = n - 2; i >= 0; i--) {
            rmax[i] = Math.max(rmax[i + 1], arr[i]);
        }

        // water trapped at bar i: min(lmax[i], rmax[i]) - arr[i]
        for (int i = 0; i < n; i++) {
            res += (Math.min(lmax[i], rmax[i]) - arr[i]);
        }
        System.out.println("Total water trapped: " + res);
    }
}
```

**⚡ Time Complexity:** O(n)      
**💾 Space Complexity:** O(n)

<details>
<summary>📝 Dry Run — Pre-computed Arrays · <code>arr = {5, 0, 6, 2, 3}</code> → 6</summary>

**Step 1 — build `lmax` (running max from the left):**

| index | 0 | 1 | 2 | 3 | 4 |
|:---|:---:|:---:|:---:|:---:|:---:|
| arr | 5 | 0 | 6 | 2 | 3 |
| lmax | 5 | 5 | 6 | 6 | 6 |

**Step 2 — build `rmax` (running max from the right):**

| index | 0 | 1 | 2 | 3 | 4 |
|:---|:---:|:---:|:---:|:---:|:---:|
| arr | 5 | 0 | 6 | 2 | 3 |
| rmax | 6 | 6 | 6 | 3 | 3 |

**Step 3 — sum `min(lmax[i], rmax[i]) - arr[i]` over all bars:**

| i | arr[i] | lmax[i] | rmax[i] | min(L, R) | water | total |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 5 | 5 | 6 | 5 | 0 | 0 |
| 1 | 0 | 5 | 6 | 5 | **5** | 5 |
| 2 | 6 | 6 | 6 | 6 | 0 | 5 |
| 3 | 2 | 6 | 3 | 3 | **1** | 6 |
| 4 | 3 | 6 | 3 | 3 | 0 | **6** |

Total water trapped = **6**. The two precomputed arrays turn each lookup into O(1) — O(n) time, but O(n) extra space.

---

</details>
<br/>

**🏆 Optimal — Two Pointers · O(n) time, O(1) space:**

> 💡 **Intuition:** Walk two pointers inward from both ends and always advance the side with the **shorter bar**. If `arr[left] < arr[right]`, the true right wall is *at least* `arr[right]`, which already beats `arr[left]` — so the water above the left bar is decided **solely by `leftMax`**. That removes the need to store either max array. Symmetric logic on the right.

**Algorithm:**
1. Start `left = 0`, `right = n - 1`, with running `leftMax` and `rightMax` both at 0.
2. Process the shorter side: if `arr[left] < arr[right]`, update `leftMax`; when the current bar is below `leftMax`, add `leftMax - arr[left]` to the result. Advance `left`.
3. Otherwise do the mirror on the right and advance `right`. Stop when the pointers meet.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 5, 0, 6, 2, 3 };
        System.out.println(maxWater(arr)); // 6
    }

    private static int maxWater(int[] arr) {
        int left = 0, right = arr.length - 1;
        int leftMax = 0, rightMax = 0, res = 0;
        while (left < right) {
            // always work on the side with the shorter bar — it is the bottleneck
            if (arr[left] < arr[right]) {
                if (arr[left] >= leftMax) {
                    leftMax = arr[left];        // taller bar → new wall, traps nothing
                } else {
                    res += leftMax - arr[left]; // water sits on top of this bar
                }
                left++;
            } else {
                if (arr[right] >= rightMax) {
                    rightMax = arr[right];
                } else {
                    res += rightMax - arr[right];
                }
                right--;
            }
        }
        return res;
    }
}
```

**⚡ Time Complexity:** O(n) &nbsp; **💾 Space:** O(1)

<details>
<summary>📝 Dry Run — Two Pointers · <code>arr = {5, 0, 6, 2, 3}</code> → 6</summary>

State shown is **after** each iteration; `left`/`right` are the pointers at the **start** of that iteration. **Each iteration settles exactly one bar** — the one at the pointer being advanced.

| left | right | arr[left] | arr[right] | Side processed | Bar settled | Water | leftMax | rightMax | res |
|:---:|:---:|:---:|:---:|:---|:---:|:---:|:---:|:---:|:---:|
| 0 | 4 | 5 | 3 | right (5 ≥ 3): new wall, `rightMax → 3` | **#4** (h 3) | 0 | 0 | 3 | 0 |
| 0 | 3 | 5 | 2 | right (5 ≥ 2): valley, `+ 3 − 2` | **#3** (h 2) | **1** | 0 | 3 | 1 |
| 0 | 2 | 5 | 6 | left (5 < 6): new wall, `leftMax → 5` | **#0** (h 5) | 0 | 5 | 3 | 1 |
| 1 | 2 | 0 | 6 | left (0 < 6): valley, `+ 5 − 0` | **#1** (h 0) | **5** | 5 | 3 | **6** |

Pointers meet at index 2 → **bar #2 (h 6) is the peak — never settled, traps 0**. Total trapped = 0 + 1 + 0 + 5 = **6**.

---

</details>

---

<a id="16-maximum-consecutive-1s"></a>
## 16. Maximum Consecutive 1s 🔥

> 🔢 Count the **longest streak** of consecutive `1`s in the array.

**🎯 Problem:** [485 — Max Consecutive Ones](https://leetcode.com/problems/max-consecutive-ones/) 🔥

| Input | Output |
|:---|:---:|
| `{0, 1, 1, 0, 1, 0}` | **2** |
| `{1, 1, 1, 1}` | **4** |
| `{0, 0, 0}` | **0** |

**Algorithm:**
1. Maintain `currentCount` for the running streak length and `maxCount` for the best seen so far.
2. For each element: if it is 1, increment `currentCount` and update `maxCount`; otherwise reset `currentCount` to 0.
3. Return `maxCount`.

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 0, 1, 1, 0, 1, 0 };
        int maxCount = 0;
        int currentCount = 0;
        for (int k : arr) {
            if (k == 1) {
                currentCount++;
                // update maxCount if current consecutive sequence is longer
                maxCount = Math.max(maxCount, currentCount);
            } else {
                // reset count when a 0 is encountered
                currentCount = 0;
            }
        }
        System.out.println(maxCount);
    }
}
```

**⚡ Time Complexity:** O(n) &nbsp; **💾 Space:** O(1)

---

<a id="17-maximum-length-even-odd-subarray"></a>
## 17. Longest Turbulent Subarray ⚡

**🎯 Problem:** [978 — Longest Turbulent Subarray](https://leetcode.com/problems/longest-turbulent-subarray/) ⚡

> 🌊 Find the length of the longest **turbulent** subarray — one where the comparison sign **flips between every adjacent pair**: `< > < >` … or `> < > <` …

| Input | Output | Why |
|:---|:---:|:---|
| `{9, 4, 2, 10, 7, 8, 8, 1, 9}` | **5** | `{4, 2, 10, 7, 8}` → signs `> < > <` |
| `{4, 8, 12, 16}` | **2** | strictly rising — no flip; any adjacent pair still counts |
| `{100}` | **1** | a single element is trivially turbulent |
| `{8, 8, 8}` | **1** | an equal pair is never turbulent |

> 💡 **Decoding the formal definition.** LeetCode words it with "`k` is odd / even" and gives **two** bullets — that is just the rigorous way to write *"the comparison signs strictly alternate."* The two bullets are the two **phases** (a run starting with `<` vs one starting with `>`); a turbulent subarray matches one of them. **Turbulence has nothing to do with global index parity** — never gate the logic on `i % 2`.

**🧠 Approach — two-variable scan · O(n) time, O(1) space**

Walk the **comparisons**, not the elements. Keep two running lengths:

- `up` — longest turbulent run ending here whose **last step was an ascent** (`arr[i-1] < arr[i]`)
- `down` — … whose **last step was a descent**

An ascent can only extend a run that previously **descended** → `up = down + 1`, and `down` resets to `1`. Mirror for a descent. An **equal** pair breaks turbulence → reset both to `1`.

```java
class Solution {
    public int maxTurbulenceSize(int[] arr) {
        int best = 1;          // a single element is always turbulent
        int up = 1, down = 1;  // run ending at i — last step ascent / descent
        for (int i = 1; i < arr.length; i++) {
            if (arr[i - 1] < arr[i]) {
                up = down + 1;     // ascent extends a run that just descended
                down = 1;
            } else if (arr[i - 1] > arr[i]) {
                down = up + 1;     // descent extends a run that just ascended
                up = 1;
            } else {               // equal → turbulence breaks
                up = 1;
                down = 1;
            }
            best = Math.max(best, Math.max(up, down));
        }
        return best;
    }
}
```

**⚡ Time Complexity:** O(n) &nbsp; **💾 Space:** O(1)

<details>
<summary>📝 Dry Run — <code>arr = {9, 4, 2, 10, 7, 8, 8, 1, 9}</code> → 5</summary>

**Mental model:** write the comparison sign of each adjacent pair, then find the longest **alternating** run of signs — the answer is that run length **+ 1**.

| pair | 9,4 | 4,2 | 2,10 | 10,7 | 7,8 | 8,8 | 8,1 | 1,9 |
|:---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| sign | `>` | `>` | `<` | `>` | `<` | `=` | `>` | `<` |

`> >` repeats (breaks); `> < > <` (pairs 2–5) alternates 4× → subarray of `4 + 1 = 5` elements (`{4,2,10,7,8}`).

**Two-variable trace** — `up` / `down` shown after each step:

| i | step | up | down | best |
|:---:|:---|:---:|:---:|:---:|
| — | init | 1 | 1 | 1 |
| 1 | 4 < 9 | 1 | 2 | 2 |
| 2 | 2 < 4 | 1 | 2 | 2 |
| 3 | 10 > 2 | 3 | 1 | 3 |
| 4 | 7 < 10 | 1 | 4 | 4 |
| 5 | 8 > 7 | 5 | 1 | **5** |
| 6 | 8 = 8 | 1 | 1 | 5 |
| 7 | 1 < 8 | 1 | 2 | 5 |
| 8 | 9 > 1 | 3 | 1 | 5 |

---

</details>

---

<a id="18-kadanes-algorithm"></a>
## 18. Kadane's Algorithm 🔥🔥

<a id="a-maximum-sum-subarray"></a>
### a. Maximum Sum Subarray 🔥🔥

**🎯 Problem:** [53 — Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) 🔥🔥  
**Extended:** [152 — Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) - **DP Question**

Given an array of integers, find the contiguous subarray (containing at least one number) that has the **largest sum** and return that sum.

**🎯 Key Concepts:**

| Term | Definition | Example from `{1,2,3}` |
|:---|:---|:---|
| **Subarray** | Contiguous part of array | `{1,2}` |
| **Subsequence** | Ordered, non-contiguous | `{1,3}` |
| **Subset** | Any collection, unordered | `{2,3}` |

> 💡 If an array has $N$ elements, there are $N(N+1)/2$ non-empty subarrays.

| Input | Output | Subarray |
|:---|:---:|:---|
| `{2, 3, -8, 7, -1, 2, 3}` | **11** | `{7, -1, 2, 3}` |
| `{5, 8, 3}` | **16** | Entire array |
| `{-6, -1, -8}` | **-1** | `{-1}` |

**⚠️ Naive — O(n²):**

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 2, 3, -8, 7, -1, 2, 3 };
        System.out.println(maxSumSubArray(arr));
    }
    // Naive solution: check all contiguous subarrays and find the max sum
    private static int maxSumSubArray(int[] arr) {
        int res = arr[0];
        for (int i = 0; i < arr.length; i++) {
            int curr = 0;
            for (int j = i; j < arr.length; j++) {
                curr = curr + arr[j];
                res = Math.max(curr, res);
            }
        }
        return res;
    }
}
```

**✅ Kadane's Algorithm — O(n)**

Kadane's Algorithm is a popular and efficient way to find the maximum sum subarray in linear time O(n). Traverse the array from left to right. For each ith element, find the max sum array that will end with the ith subarray. The overall result will be the maximum of these values.

**🔄 Algorithm Flow:**

The max sum sub array at i=1 is Max(arr[1], maxSum[0] + arr[1]).  
Similarly at i = 2: max(arr[2], maxSum[1] + arr[2])  
Hence, the max sum of the sub-array at **`i = max(arr[i], maxSum + arr[i])`**  
Find the largest element of this resultant array.

**📊 Example:** arr = { 2, 3, -8, 7, -1, 2, 3 };  
maxSumArray = { 2, 5, -3, 7, 6, 8, 11 }; // max element = 11

**💡 Intuition (The Greedy Logic):**
At any index `i`, we have two choices for the maximum sum subarray ending at `i`:
1.  **Extend:** Add `arr[i]` to the maximum sum subarray ending at `i-1`.
2.  **Start fresh:** Start a new subarray beginning at `arr[i]`.

We choose to **start fresh** only if the sum of the previous subarray + `arr[i]` is smaller than `arr[i]` itself (i.e., the previous sum was negative and "dragging us down").

> At each index `i`, choose: **extend** the previous subarray or **start fresh**.  
> Start fresh only when the previous sum was negative (dragging us down).
>
> **Formula:** `maxSum[i] = max(arr[i], maxSum[i-1] + arr[i])`

**📊 Example:** `arr = {2, 3, -8, 7, -1, 2, 3}` → maxSumArray = `{2, 5, -3, 7, 6, 8, 11}` → **Result: 11**

<img src="img/kadanes_extend_vs_start.png" alt="Kadane's Algorithm — Extend vs Start Fresh" width="620"/>

<details>
<summary>📝 Detailed Dry Run — <code>{2, 3, -8, 7, -1, 2, 3}</code></summary>

| Index | Element | Max Ending Here | Global Max | Decision |
|:---:|:---:|:---:|:---:|:---|
| 0 | 2 | 2 | 2 | Start |
| 1 | 3 | 5 (2+3) | 5 | Extend |
| 2 | -8 | -3 (5-8) | 5 | Extend *(sum drops)* |
| 3 | 7 | **7** (max of -3+7, 7) | 7 | 🔄 **Start New** |
| 4 | -1 | 6 (7-1) | 7 | Extend |
| 5 | 2 | 8 (6+2) | 8 | Extend |
| 6 | 3 | 11 (8+3) | **11** | Extend ✅ |

---

</details>

**🔄 Step-by-Step Visualization:**

**① i = 0 → 3 — the running sum goes negative at `i=2`, so `i=3` restarts from the element itself:**

```mermaid
flowchart LR
    A["📥 arr = [2, 3, -8, 7, -1, 2, 3]"] --> B["maxSum = 2<br/>res = 2"]
    B --> C["i=1: maxSum = 5<br/>res = 5"]
    C --> D["i=2: maxSum = -3<br/>res = 5"]
    D --> E["i=3: maxSum = 7 🔄<br/>res = 7"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef neutral fill:#1E1E2E,stroke:#3B82F6,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,C neutral
    class D warning
    class E success
```

**② i = 4 → 6 — the restarted window keeps growing and takes the answer:**

```mermaid
flowchart LR
    E["i=3: maxSum = 7 🔄<br/>res = 7"] --> F["i=4: maxSum = 6<br/>res = 7"]
    F --> G["i=5: maxSum = 8<br/>res = 8"]
    G --> H["i=6: maxSum = 11 🟢<br/>res = 11"]
    H --> I["🏆 Result: 11"]

    classDef neutral fill:#1E1E2E,stroke:#3B82F6,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class E,H,I success
    class F,G neutral
```

> `i=3` is the hinge and appears in both diagrams. Amber marks the moment `maxSum` goes negative (`-3`) — Kadane's whole insight is that a negative prefix is worth discarding, which is why `i=3` starts fresh at `7` instead of `-3 + 7 = 4`.

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 2, 3, -8, 7, -1, 2, 3 };
        System.out.println(maxSumSubArray(arr)); // 11
    }

    private static int maxSumSubArray(int[] arr) {
        int res = arr[0];
        int maxSum = arr[0];
        for (int i = 1; i < arr.length; i++) {
            // Either continue the current subarray or start a new subarray from the current element
            maxSum = Math.max(arr[i], maxSum + arr[i]);
            // Update the global maximum sum found so far
            res = Math.max(res, maxSum);
        }
        return res;
    }
}
```

**📍 With Subarray Indices:**

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 2, 3, -8, 7, -1, 2, 3 };
        System.out.println(maxSubarraySum(arr));
    }

    private static int maxSubarraySum(int[] arr) {
        int res = arr[0];     // global best (same role as in the canonical block)
        int maxSum = arr[0];  // best subarray sum ending at i
        int start = 0;        // start of the current window
        int ansStart = 0;     // final start index
        int ansEnd = 0;       // final end index

        for (int i = 1; i < arr.length; i++) {
            // Same decision as: maxSum = Math.max(arr[i], maxSum + arr[i])
            // split into branches so we can record where a fresh subarray starts.
            if (arr[i] > maxSum + arr[i]) {   // ⟺ maxSum < 0 → start fresh
                maxSum = arr[i];
                start = i;
            } else {                          // extend previous subarray
                maxSum += arr[i];
            }

            if (maxSum > res) {
                res = maxSum;
                ansStart = start;
                ansEnd = i;
            }
        }

        System.out.println("Subarray Index: [" + ansStart + ", " + ansEnd + "]");
        return res;
    }
}
```

**⚡ Complexity Analysis:**
| Metric | Complexity |
| :--- | :--- |
| **Time Complexity** | $O(N)$ - Single pass through the array. |
| **Space Complexity**| $O(1)$ - Only two variables (`res`, `maxSum`) needed. |

---

<a id="b-minimum-sum-subarray"></a>
### b. Minimum Sum Subarray ⚡

**🎯 Problem:** No standalone LeetCode equivalent — the minimum-sum mirror of Kadane's.

> 🔻 Find the contiguous subarray with the **smallest sum** — an inverse of Kadane's.

Given an array of integers, find the contiguous subarray (containing at least one number) which has the smallest sum and return that sum.

| Input | Output |
|:---|:---:|
| `{2, 3, -8, 7, -1, 2, 3}` | **-8** |
| `{-6, -1, -8}` | **-15** *(entire array)* |

> 💡 Adaptation: We can use an adaptation of Kadane's Algorithm to find the minimum sum subarray. Instead of tracking the maximum sum subarray, we track the minimum sum subarray.

**Algorithm:**
1. Track `minEnding` -- the minimum sum subarray ending at the current position.
2. At each element, choose to either extend the previous minimum subarray or start fresh: `minEnding = min(minEnding + k, k)`.
3. Update the global minimum `res` at each step.

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 2, 3, -8, 7, -1, 2, 3 };
        System.out.println(minSumSubarray(arr)); // -8
    }

    private static int minSumSubarray(int[] arr) {
        int res = Integer.MAX_VALUE, minEnding = 0;
        for (int k : arr) {
            // Either extend the previous minimum sum subarray or start fresh from current element
            minEnding = Math.min(minEnding + k, k);
            // Update the global minimum sum found so far
            res = Math.min(res, minEnding);
        }
        return res;
    }
}
```

**🔁 Alternative** — invert all elements and reuse `maxSumSubArray()`:

```java
private static int minSumSubarray(int[] arr) {
    // Trick: Invert all elements and find the maximum sum subarray
    for (int i = 0; i < arr.length; i++) {
        arr[i] = -arr[i];
    }
    // negate the result of maxSumSubArray of inverted array to get minimum sum
    return -maxSumSubArray(arr);
}
```

---

<a id="c-maximum-circular-subarray-sum"></a>
### c. Maximum Circular Subarray Sum 🔥

**🎯 Problem:** [918 — Maximum Sum Circular Subarray](https://leetcode.com/problems/maximum-sum-circular-subarray/) 🔥

> 🔄 Extends Kadane's to handle **wrap-around** subarrays (elements from the end + beginning).

**All subarrays of `{10, 5, -5}`:**
- **Normal:** `{10}`, `{5}`, `{-5}`, `{10,5}`, `{5,-5}`, `{10,5,-5}`
- **Circular:** `{5,-5,10}`, `{-5,10}`, `{-5,10,5}`

| Input | Output | Subarray |
|:---|:---:|:---|
| `{10, 5, -5}` | **15** | `{10, 5}` |
| `{5, -2, 3, 4}` | **12** | `{3, 4, 5}` 🔄 |
| `{8, -4, 3, -5, 4}` | **12** | `{4, 8}` 🔄 |
| `{3, -4, 5, 6, -8, 7}` | **17** | `{7, 3, -4, 5, 6}` 🔄 |

**⚠️ Naive — O(n²):** Try every element as starting point. Find out the maximum sum that can be obtained by considering this as the beginning element.

```java
public class Test {

    public static void main(String[] args) {
        int arr[] = { 5, -2, 3, 4 };
        System.out.println(maxCircularSum(arr));
    }

    private static int maxCircularSum(int[] arr) {
        int n = arr.length;
        int res = arr[0];
        // naive: consider every element as the start of a potential circular subarray
        for (int i = 0; i < n; i++) {
            int curr_max = arr[i];
            int curr_sum = arr[i];
            for (int j = 1; j < n; j++) {
                int index = (i + j) % n; // wrap around indexing using modulo
                curr_sum += arr[index];
                curr_max = Math.max(curr_max, curr_sum);
            }
            res = Math.max(res, curr_max);
        }
        return res;
    }
}
```

**✅ Efficient — O(n):**

> 💡 **Key Idea:** `maxCircularSum = totalSum - minSubarraySum`
>
> Result = max(**normal** Kadane's, **circular** sum)

**Algorithm:**
1. Compute `maxNormal` using standard Kadane's algorithm. If all elements are negative, return `maxNormal`.
2. Compute the total array sum, then invert all elements and run Kadane's again to find the minimum subarray sum indirectly.
3. The circular max = totalSum + maxInverted (which equals totalSum - minSubarraySum). Return `max(maxNormal, maxCircular)`.

```mermaid
flowchart TD
    A["📥 Array: [5, -2, 3, 4]"] --> B["1️⃣ maxNormal<br/>= Kadane's(arr)"]
    A --> C["2️⃣ totalSum<br/>= 10"]
    A --> D["3️⃣ Invert array<br/>[-5, 2, -3, -4]"]
    D --> E["4️⃣ maxInverted<br/>= Kadane's(inverted)"]
    C --> F["5️⃣ maxCircular<br/>= total + maxInverted"]
    B --> G["🏆 return max<br/>(maxNormal, maxCircular)"]
    F --> G

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B secondary
    class C warning
    class D danger
    class E secondary
    class F warning
    class G success
```

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 5, -2, 3, 4 };
        System.out.println(maxCircularSum(arr)); // 12
    }

    private static int maxCircularSum(int[] arr) {
        // Step 1: Find the maximum sum of a normal subarray using Kadane's
        int maxNormal = maxSumSubArray(arr);

        // Optimization: If all elements are negative, maxNormal is the answer
        if (maxNormal < 0) {
            return maxNormal;
        }

        int sumArr = 0;
        // Step 2: Find total sum and invert elements to find the minimum sum subarray
        for (int i = 0; i < arr.length; i++) {
            sumArr += arr[i];
            arr[i] = -arr[i];
        }

        // Step 3: max Circular sum = Total Sum - Min Subarray Sum
        // Min Subarray Sum = -(maxSumSubArray of inverted array)
        int maxInverted = maxSumSubArray(arr);
        int maxCircular = sumArr + maxInverted;

        return Math.max(maxNormal, maxCircular);
    }

    // Standard Kadane's Algorithm
    private static int maxSumSubArray(int[] arr) {
        int maxEnding = arr[0], res = arr[0];
        for (int i = 1; i < arr.length; i++) {
            maxEnding = Math.max(maxEnding + arr[i], arr[i]);
            res = Math.max(res, maxEnding);
        }
        return res;
    }
}
```

---

<a id="19-majority-element-in-an-array"></a>
## 19. Majority Element in an Array 🔥🔥

**🎯 Problem:** [169 — Majority Element](https://leetcode.com/problems/majority-element/) 🔥🔥

> 🗳️ An element is a **majority element** if it appears **more than `n/2` times**.

| Input | Output |
|:---|:---|
| `{8, 3, 4, 8, 8}` | Any index of **8** |
| `{3, 7, 4, 7, 7, 5}` | **-1** *(no majority)* |
| `{20, 30, 40, 50, 50, 50, 50}` | Any index of **50** |

> 💡 HashMap gives `O(n)` time but `O(n)` space. **Boyer-Moore Voting** achieves `O(n)` time with `O(1)` space!

You may use hashing (HashMap) but it will have time complexity O(n) and space complexity O(n). We can solve this through Boyer-Moore Voting Algorithm which ensures O(n) time complexity and O(1) space complexity.

---

### Boyer-Moore Voting Algorithm

**🔄 Algorithm Steps:**

1. **Initialization:** Start with the first element as the candidate and set a count to 1.
2. **Traverse the Array:**
   - If the next element is the same as the candidate, increment the count.
   - If the next element is different, decrease the count.
   - If the count reaches zero, update the candidate to the next element and reset the count to 1.
3. **Verification (Optional):** After one pass, the candidate is the majority element. You can make a second pass to verify that it appears more than n/2 times if necessary. This part is optional, if the question mentions that the array must contain one majority element then this part is not required. The need for this part is only there if the array may not contain a majority element.

**🔄 Visualization:**

**① Phase 1 (i = 0 → 3) — candidate `8` is voted down to `count == 0`:**

```mermaid
flowchart LR
    A["📥 Array: [8, 8, 6, 6, 6, 4, 6]"] --> B["🏁 Initialize:<br/>candidate = 8, count = 1"]
    B --> C["i=1: arr[1]=8<br/>count++ → 2"]
    C --> D["i=2: arr[2]=6<br/>count-- → 1"]
    D --> E["i=3: arr[3]=6<br/>count-- → 0"]
    E --> F["🔄 count == 0:<br/>candidate = 6, count = 1"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#1E1E2E,stroke:#3B82F6,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff

    class A primary
    class B warning
    class C,D,E neutral
    class F danger
```

**② Phase 2 (i = 4 → 6) — the new candidate `6` survives to the end, then is verified:**

```mermaid
flowchart LR
    F["🔄 count == 0:<br/>candidate = 6, count = 1"] --> G["i=4: arr[4]=6<br/>count++ → 2"]
    G --> H["i=5: arr[5]=4<br/>count-- → 1"]
    H --> I["i=6: arr[6]=6<br/>count++ → 2"]
    I --> J["🔍 Verify: Count 6s<br/>in array = 4 > 7/2"]
    J --> K["✅ Return index of 6"]

    classDef neutral fill:#1E1E2E,stroke:#3B82F6,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef info fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class F danger
    class G,H,I neutral
    class J info
    class K success
```

> The red node is the same in both diagrams — it is the **candidate-swap moment**, the only interesting event in the algorithm. Everything before it is voting `8` out; everything after is `6` holding on. The blue verify step is what makes the answer trustworthy when the array might have *no* majority element.

<img src="img/boyer_moore_voting_tracking.png" alt="Boyer-Moore Voting — Candidate Tracking" width="620"/>

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 8, 8, 6, 6, 6, 4, 6 };
        System.out.println(findMajority(arr)); // 3
    }

    private static int findMajority(int[] arr) {
        int n = arr.length, count = 1, majorityIndex = 0;

        // Part-1: find a candidate for the majority element
        for (int i = 1; i < n; i++) {
            if (arr[i] == arr[majorityIndex]) {
                count++; // increment count if current element is same as candidate
            } else {
                count--; // decrement count if different
            }
            if (count == 0) {
                // reset candidate to the current element if count reaches zero
                majorityIndex = i;
                count = 1;
            }
        }

        // Part-2: verify if the candidate actually appears more than n/2 times
        count = 0;
        for (int k : arr) {
            if (k == arr[majorityIndex])
                count++;
        }
        // return the index if it's a majority, else -1
        return count > n / 2 ? majorityIndex : -1;
    }
}
```

<a id="19-1-majority-element-ii"></a>
### 19.1. Majority Element II 🔥

🗳️ **Problem Statement:** This problem is an extension of the Boyer-Moore Voting Algorithm. You are given an array of integer `arr[]`  where each number represents a vote to a candidate. Return the candidates that have votes greater than one-third of the total votes, If there's not a majority vote, return an empty array. The answer may be returned in any order. **Extended:** [229 — Majority Element II](https://leetcode.com/problems/majority-element-ii/) 🔥

**① Outer skeleton — two candidate slots, one pass, then a mandatory validation pass:**

```mermaid
flowchart LR
    A["Start: array nums"] --> B["Initialize:<br/>ele1, ele2, count1, count2"]
    B --> C["For each num in nums"]
    C --> BODY["Process num<br/>(see ② and ③)"]
    BODY --> M{"More numbers?"}
    M -->|Yes| C
    M -->|No| N["Validate candidates"]
    N --> O["Return result"]

    classDef info fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A info
    class B,C secondary
    class BODY primary
    class M secondary
    class N info
    class O success
```

**② Body, step 1 — does `num` already own one of the two slots?**

```mermaid
flowchart LR
    D{"num == ele1?"} -->|Yes| E["count1++"]
    D -->|No| F{"num == ele2?"}
    F -->|Yes| G["count2++"]
    F -->|No| NEXT["No slot matched<br/>→ go to ③"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class D,F secondary
    class E,G success
    class NEXT warning
```

**③ Body, step 2 — no slot matched, so claim a free slot or vote both down:**

```mermaid
flowchart LR
    H{"count1 == 0?"} -->|Yes| I["ele1 = num, count1++"]
    H -->|No| J{"count2 == 0?"}
    J -->|Yes| K["ele2 = num, count2++"]
    J -->|No| L["count1--, count2--"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff

    class H,J secondary
    class I,K success
    class L danger
```

> Diagrams ② and ③ are the violet **Process num** node of ①, expanded. Every leaf of ② and ③ (`count1++`, `count2++`, a slot claim, or the double decrement) falls straight back to the `More numbers?` check. Note the red node: when neither slot is free and neither matches, *both* counters drop — that is what generalises Boyer-Moore from n/2 to n/3, and it is also why the final `Validate candidates` pass is **not optional** here.

**Input:** arr[] = [2, 1, 5, 5, 5, 5, 6, 6, 6, 6, 6]  
**Output:** [5, 6]  
**Explanation:** 5 and 6 occur more n/3 times.

**Input:** arr[] = [1, 2, 3, 4, 5]  
**Output:** []  
**Explanation:** no candidate occur more than n/3 times.

**Algorithm:**
1. **Find candidates**: Use extended Boyer-Moore voting with two candidate slots (`ele1`, `ele2`) and their counts. For each element, increment the matching candidate's count, assign to an empty slot, or decrement both counts.
2. **Validate candidates**: Make a second pass to count actual occurrences of each candidate.
3. **Return results**: Include only candidates whose count exceeds `n/3` (any order is accepted).

```java
import java.util.ArrayList;
import java.util.List;

public class Test {

    public static void main(String[] args) {
        int arr[] = { 2, 1, 5, 5, 5, 5, 6, 6, 6, 6, 6 };
        System.out.println(findMajority(arr));
    }

    public static List<Integer> findMajority(int[] nums) {
        int ele1 = -1, ele2 = -1, count1 = 0, count2 = 0, n = nums.length;
        for (int k : nums) {
            if (k == ele1) {
                count1++;
            } else if (k == ele2) {
                count2++;
            } else if (count1 == 0) {
                ele1 = k;
                count1++;
            } else if (count2 == 0) {
                ele2 = k;
                count2++;
            } else {
                count1--;
                count2--;
            }
        }
        // validate
        count1 = count2 = 0;
        for (int k : nums) {
            if (k == ele1) {
                count1++;
            } else if (k == ele2) {
                count2++;
            }
        }
        // Add to result if they are majority elements
        List<Integer> result = new ArrayList<>();
        if (count1 > n / 3) {
            result.add(ele1);
        }
        if (count2 > n / 3) {
            result.add(ele2);
        }
        return result;
    }
}
```

---

<a id="20-minimum-group-flips-to-make-the-same"></a>
## 20. Minimum Group Flips to Make the Same 💤

**🎯 Problem:** No standalone practice problem — a GfG course topic with no direct LC/GFG equivalent.

> ⚠️ **Do not re-attach LC 3191.** [Min Ops to Make Binary Array Equal to One I](https://leetcode.com/problems/minimum-operations-to-make-binary-array-elements-equal-to-one-i/) is a **different problem** — it flips exactly **3 consecutive** elements to make every element `1` (returning `-1` if impossible). This section flips **contiguous groups of identical elements**, of any length, and prints the flipped ranges.

> 🔄 We can flip either 0 or 1, but not both. Find the **minimum number of group flips** to make an array containing the same element. Print those ranges which will require a flip.

**📊 Examples:**
- **I/P:** arr[ ] = {1, 1, 0, 0, 0, 1}  
  **O/P:** 1 group flip; From 2 to 4
- **I/P:** arr[ ] = {1, 0, 0, 0, 1, 0, 0, 1, 1, 1, 1}  
  **O/P:** 2 group flip; From 1 to 3, From 5 to 6
- **I/P:** arr[ ] = {1, 1, 1}  
  **O/P:** 0; Already same element
- **I/P:** arr[ ] = {0, 1}  
  **O/P:** 1 group flip; From 0 to 0 or From 1 to 1

**⚠️ Solution-1:** Traverse the array and count the number of groups of 1's and 0's. If the number of 1's group is less than the number of 0's group then the minimum flip required is by 1's group. Therefore again traverse the array and print indexes of 1's in the array. It will require 2 traversals.

**⚡ How it can be done in a single traversal?**

**💡 Fact:** There are only two possibilities:
1. Group count differs by one. Example:- 11000111001, 00110001100, 1111, 0000
2. The group count are same. Example:- 0011100011, 1100011110

**🔑 Key Insight:** If the beginning and ending elements are the same then the group count differs by one. Whereas if the beginning and ending elements are different then the group count is the same.

We can get minimum flips only if we flip the second group in the array (starting from the beginning). The second group is the only group whose count will be either the same or less than its counterpart. Example:- 11000111001 here 0's group is the second group, in 00110001100 1's group is the second group.

**⚡ Solution 2:** Traverse the array, and start from the second element. If the current element and the previous element are the same then it is part of the previous group else it is part of the new group.

**Algorithm:**
1. Traverse from the second element; whenever a group boundary is found (`arr[i-1] != arr[i]`), check if the current element differs from the first element.
2. If it differs from the first element, it is the start of a flip group -- print "From i to". If it matches the first element, the previous flip group just ended -- print the end index.
3. After the loop, if the last element differs from the first, close the final flip group.

```java
public class Test {

    public static void main(String[] args) {
        int arr[] = { 0, 0, 1, 1, 0, 0, 1, 1, 0 };
        printGroups(arr);
    }

    private static void printGroups(int[] arr) {
        // start from the second element
        for (int i = 1; i < arr.length; i++) {
            // if current element is different from the previous one, a new group starts
            if (arr[i - 1] != arr[i]) {
                // if current element is different from the first element, it's the start of a flip group
                if (arr[i] != arr[0]) {
                    System.out.print("From " + i + " to ");
                } else {
                    // if it's the same as the first element, it's the end of a flip group
                    System.out.println(i - 1);
                }
            }
        }
        // if the last element is different from the first element, it's the end of the last flip group
        if (arr[arr.length - 1] != arr[0]) {
            System.out.println(arr.length - 1);
        }
    }
}
```

**⚡ Time Complexity:** O(n) &nbsp; **💾 Space:** O(1) — single traversal, no extra storage.

**📤 Output:**

```
From 2 to 3  
From 6 to 7
```

---

<a id="21-sliding-window-techniques"></a>
## 21. Sliding Window Techniques 🔥🔥

> 🧭 **Three archetypes, and every problem below is one of them.** They differ only in what the window optimizes and how validity is tested:

| Archetype | Sections | Goal | Validity test | Shrink rule |
|:---|:---:|:---|:---|:---|
| **Fixed** width | [§21.a](#a-max-sum-subarray-of-size-k) · [§21.f](#f-count-distinct-elements-in-every-window-of-size-k) · [§21.i](#i-anagram-search--lc-567--lc-438) | any / every valid window | frequency arrays equal (§21.i) | slide — always width `k` |
| **Maximum** window | [§21.g](#g-longest-substring-without-repeating-characters--lc-3) · [§21.h](#h-longest-repeating-character-replacement--lc-424) · [§21.k](#k-max-consecutive-ones-iii--lc-1004) | **largest** valid window | all-distinct (§21.g) · `len − maxFreq ≤ k` (§21.h) | shrink **only while invalid**, by one |
| **Minimum** window | [§21.c](#c-subarray-with-given-sum-only-positive-elements) · [§21.j](#j-minimum-window-substring--lc-76) | **smallest** valid window | `have == required` (§21.j) | shrink **while valid**, greedily |

> ⚠️ **Note the asymmetry — it is the single most common bug when these get mixed up.** A *minimum*-window problem shrinks with a `while` loop **while the window is valid** (squeezing to find the smallest). A *maximum*-window problem shrinks **while the window is invalid**, and because `right` advances one step at a time, one `left++` per iteration is always enough — an `if` suffices, no inner loop.

---

<a id="a-max-sum-subarray-of-size-k"></a>
### a. Max Sum Subarray of size K 🔥🔥

Given an array of integers and a number k, find the maximum sum of k consecutive elements.

**🎯 Problem:** [Max Sum Subarray of size K](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1) 🔥🔥

**📊 Examples:**
- **I/P:** arr[ ] = { 1, 8, 30, -5, 20, 7 }; k = 3  
  **O/P:** 45
- **I/P:** arr[ ] = { 5, -10, 6, 90, 3 }; k = 2  
  **O/P:** 96

**🔄 Sliding Window Technique:**

```mermaid
flowchart LR
    A["🪟 Window 1:<br/>[1, 8, 30] = 39"] --> B["🪟 Window 2:<br/>[8, 30, -5] = 33"]
    B --> C["🪟 Window 3:<br/>[30, -5, 20] = 45 ✨"]
    C --> D["🪟 Window 4:<br/>[-5, 20, 7] = 22"]
    D --> E["🏆 Max = 45"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef neutral fill:#1E1E2E,stroke:#3B82F6,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B neutral
    class C success
    class D neutral
    class E success
```

<img src="img/sliding_window_fixed_k.png" alt="Sliding Window — Fixed Window of Size K" width="620"/>

Consider 1st window as index 0 to k-1, and calculate its sum. For 2nd window => 1st window sum + arr[k] – arr[0]. Similarly for 3rd window => 2nd window sum + arr[k+1] – arr[2], and so on. With this, we can find the sum of each window in a single iteration and the max sum in that iteration.

**Algorithm:**
1. Expand the window by adding elements one at a time from the leading pointer `end`.
2. Once the window reaches size k, compare `windowSum` with `maxSum` and update if larger.
3. Slide the window forward by subtracting the element at the trailing pointer `start` and incrementing `start`.

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 1, 8, 30, -5, 20, 7 };
        int k = 3;
        System.out.println(maxSum(arr, k)); // 45
    }

    private static int maxSum(int[] arr, int k) {
        int maxSum = Integer.MIN_VALUE, windowSum = 0; // not 0: all window sums may be negative
        // sliding window: 'end' is the leading pointer, 'start' is the trailing pointer
        for (int end = 0, start = 0; end < arr.length; end++) {
            windowSum += arr[end]; // add current element to the window
            // once we reach the window size k
            if (end >= k - 1) {
                maxSum = Math.max(maxSum, windowSum); // update max if needed
                windowSum -= arr[start++]; // remove the element leaving the window
            }
        }
        return maxSum;
    }
}
```

**⚡ Time Complexity:** O(n)      
**💾 Space Complexity:** O(1)

---

<a id="b-subarray-of-size-k-with-given-sum"></a>
### b. Subarray of size K with Given Sum ⚡

> 🔍 Given an array of integers, a target `sum`, and a window size `k`, check whether **any contiguous subarray of exactly size `k`** sums to the target.

| Input | `k` | `sum` | Output | Matching Subarray |
|:---|:---:|:---:|:---:|:---|
| `{1, 8, 30, -5, 20, 7}` | 3 | 45 | **true** | `{30, -5, 20}` |
| `{1, 4, 20, 3, 10, 5}` | 2 | 23 | **true** | `{20, 3}` |
| `{2, 3, 5, 1}` | 3 | 20 | **false** | — |

> 💡 **Logic:** Maintain a **fixed-size sliding window** of `k` elements. Slide it one position at a time — add the incoming element, remove the outgoing one — and check if the window sum equals the target. This avoids recalculating the sum from scratch each time.

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 1, 8, 30, -5, 20, 7 };
        int k = 3, sum=45;
        System.out.println(windowSumExist(arr, k, sum)); // true
    }

    private static boolean windowSumExist(int[] arr, int k, int sum) {
        int windowSum = 0;
        // sliding window to find if any window of size k matches the target sum
        for (int end = 0, start = 0; end < arr.length; end++) {
            windowSum += arr[end];
            if (end >= k - 1) {
                // check if current window sum matches the target sum
                if(windowSum == sum) {
                    return true;
                }
                windowSum -= arr[start++]; // slide the window
            }
        }
        return false;
    }
}
```

---

<a id="c-subarray-with-given-sum-only-positive-elements"></a>
### c. Subarray with Given Sum (Only positive elements) 🔥

> 🔍 Given an unsorted array of **non-negative** integers, find if there is a subarray with the given sum (k is not fixed).

**🎯 Problem:** [Subarray with Given Sum](https://www.geeksforgeeks.org/problems/subarray-with-given-sum-1587115621/1) 🔥

| Input | Output |
|:---|:---:|
| `arr = {1, 4, 20, 3, 10, 5}, sum = 33` | **Yes** |
| `arr = {1, 4, 0, 0, 3, 10, 5}, sum = 7` | **Yes** |
| `arr = {2, 4}, sum=3` | **No** |

> **Strategy:** Expand window by adding elements. If `windowSum > sum`, shrink from left until `windowSum <= sum`. Iterate through the array, take currentWindowSum=0. Keep adding elements to the current window. Whenever currentWindowSum > sum, start removing from the beginning element. We will get either smaller sum or equal sum. If the sum is equal then return true.

**Algorithm:**
1. Use two pointers (`i` and `j`) defining a variable-size sliding window; keep adding `arr[i]` to `windowSum`.
2. If `windowSum` exceeds the target, shrink from the left by subtracting `arr[j]` and advancing `j`.
3. If `windowSum` equals the target at any point, return true.

```java
public class Test {

    public static void main(String[] args) {
        int arr[] = { 1, 8, 30, 20, 7 };
        int sum = 45;
        System.out.println(existSum(arr, sum)); // false
    }

    private static boolean existSum(int[] arr, int sum) {
        int i = 0, j = 0, windowSum = 0, n = arr.length;
        // use two pointers to create a dynamic sliding window
        while (i < n) {
            windowSum += arr[i++]; // expand window by adding element at i
            
            // if windowSum exceeds target sum, shrink window from the left
            while (windowSum > sum && j < i) {
                windowSum -= arr[j++];
            }
            
            // check if current window matches the target sum
            if (windowSum == sum) {
                return true;
            }
        }
        return false;
    }
}
```

> ⚡ **Time:** `O(n)`

If you want to return 1-based indexes of windows start and end point then:

```java
import java.util.ArrayList;

public class Test {
    public static void main(String[] args) {
        int arr[] = { 5, 1, 2, 3, 4 };
        int sum = 10;
        System.out.println(subarraySum(arr, sum)); // [2, 5]
    }

    public static ArrayList<Integer> subarraySum(int[] arr, int sum) {
        ArrayList<Integer> rs = new ArrayList<>();
        if (sum == 0) {
            return rs;
        }
        int windowSum = 0, start = 0, n = arr.length;
        // iterate through the array to find a contiguous subarray matching target sum
        for (int end = 0; end < n; end++) {
            windowSum += arr[end]; // add current element to window
            // shrink window from left if sum exceeded
            while (windowSum > sum && start < end) {
                windowSum -= arr[start++];
            }
            // if sum matches, add 1-based indices to the list
            if (windowSum == sum) {
                rs.add(start + 1);
                rs.add(end + 1);
                return rs;
            }
        }
        return rs;
    }
}
```

---

<a id="d-subarray-with-given-sum--elements"></a>
<a id="d-subarray-with-given-sum-elements"></a>
### d. Subarray With Given Sum (± elements) — LC 560 🔥🔥

**🎯 Problem:** [560 — Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) 

> ⚠️ If the array contains **negative numbers**, the sliding window method **fails** because adding an element might decrease the sum.

**Example:** `arr = {4, 7, -3, 1, 2}, sum = 9`. Window `{4, 7}` exceeds 9, so sliding window would remove 4. But `{4, 7, -3, 1}` sums to 9. The standard sliding window misses this.

> ✅ **Solution:** Use a **HashMap** with **Prefix Sum**.  
> 🔗 **See:** [Subarray with given sum (HashMap)](07_Hashing.md#20-subarray-with-given-sum) — *full write-up there*

---

<a id="e-n-bonacci-number"></a>
### e. N-bonacci Number 💤

> 🔢 **Concept:**  
> - **Fibonacci (2-bonacci):** sum of prev 2  
> - **3-bonacci:** sum of prev 3  
> - **N-bonacci:** sum of prev N

**Print first M N-bonacci numbers:**

| Input | Output |
|:---|:---|
| `N = 3, M = 8` | `0 0 1 1 2 4 7 13` |
| `N=4, M=10` | `0 0 0 1 1 2 4 8 15 29` |

**Algorithm:**
1. Initialize an array of size M with the (k-1)th element set to 1 (all others default to 0).
2. Build the initial window sum from the first k base-case elements.
3. For each subsequent position i, set `nums[i] = windowSum`, then slide the window by adding `nums[i]` and subtracting `nums[i - k]`.

```java
import java.util.Arrays;

public class Test {

    public static void main(String[] args) {
        System.out.println(Arrays.toString(nBonacciNums(3, 8)));
        System.out.println(Arrays.toString(nBonacciNums(4, 10)));
    }

    private static int[] nBonacciNums(int k, int n) {
        int windowSum = 0;
        int[] nums = new int[n];
        // by definition, the (k-1)th element in n-bonacci is 1
        nums[k - 1] = 1;
        for (int i = 0; i < n; i++) {
            if (i < k) {
                // first k elements are the base cases (mostly 0s and one 1)
                windowSum += nums[i];
            } else {
                // current number is the sum of previous k numbers (windowSum)
                nums[i] = windowSum;
                // update windowSum to include nums[i] and exclude the element that is no longer in the window
                windowSum += (nums[i] - nums[i - k]);
            }
        }
        return nums;
    }
}
```

Output:-

[0, 0, 1, 1, 2, 4, 7, 13]  
[0, 0, 0, 1, 1, 2, 4, 8, 15, 29]

---

<a id="f-count-distinct-elements-in-every-window-of-size-k"></a>
### f. Count distinct elements in every window of size K 🔥🔥

**📊 Example:**
- **I/P:** arr = {1, 2, 1, 3, 4, 3, 3}, k = 4  
- **O/P:** 3 4 3 2

**🎯 Problem:** [Count distinct elements in every window](https://www.geeksforgeeks.org/problems/count-distinct-elements-in-every-window/1) 🔥🔥

We can solve this problem using hashing (HashMap) but it will have time complexity O(n * k). How can we optimize it in O(n)?

To solve this problem in O(n) time complexity, you can use a sliding window approach combined with a HashMap to track each element’s frequency within the current window.

Steps:

- Create a frequency map of the first k items.
- Print the size of the frequency map.
- Traverse through the loop from i=k to n.
  - Decrease frequency of arr[i – k].
  - If the frequency of arr[i – k] becomes 0, remove it from the map.
  - If arr[i] does not exist in the map, insert it or else increase its frequency in the map.
  - Print the size of the map.

> 💡 **Optimization:** Use a **Sliding Window + Frequency Map**.  
> When an element slides out, decrement its count. If count becomes 0, remove it.  
> When an element slides in, increment/add to map. Map size = distinct count.

```java
import java.util.HashMap;
import java.util.Map;

public class Test {

    public static void main(String[] args) {
        int arr[] = { 1, 2, 1, 3, 4, 3, 3 };
        int k = 4;
        countDistinctElements(arr, k); // 3 4 3 2 
    }

    private static void countDistinctElements(int[] arr, int k) {
        Map<Integer, Integer> unique = new HashMap<>(); // map to store element frequencies in the window
        for (int i = 0; i < arr.length; i++) {
            // once window size k is surpassed, print size and remove the element that is sliding out
            if (i >= k) {
                System.out.print(unique.size() + " ");
                int ele = arr[i - k];
                // decrement frequency or remove if count is 1
                if (unique.get(ele) > 1) {
                    unique.put(ele, unique.get(ele) - 1);
                } else {
                    unique.remove(ele);
                }
            }
            // add or increment the current element into the map
            unique.put(arr[i], unique.getOrDefault(arr[i], 0) + 1);
        }
        // print results for the last window
        System.out.print(unique.size() + " ");
    }
}
```

---

<a id="g-longest-substring-without-repeating-characters--lc-3"></a>
### g. Longest Substring Without Repeating Characters — LC 3 🔥🔥

**🎯 Problem:** [3 — Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) 🔥🔥

> 💡 Variable sliding window + HashMap. Shrink the window when a duplicate enters — jump `left` past the duplicate's last seen index.

| Input | Output |
|:---|:---|
| `s = "abcabcbb"` | `3` (`"abc"`) |
| `s = "bbbbb"` | `1` (`"b"`) |
| `s = "pwwkew"` | `3` (`"wke"`) |

<details>
<summary><b>💡 Insight: the brute-force ladder — what to narrate before writing the window</b></summary>

Useful when the interviewer opens with *"start with the naive approach."* Three rungs, each removing one redundancy:

| Approach | Time | Space | What it does | What's wasteful |
|:---|:---:|:---:|:---|:---|
| Brute force | O(n³) | O(K) | every substring `(i, j)`, re-scan it for duplicates | re-scans a prefix already known distinct |
| Improved | O(n²) | O(K) | one `visited[]` per start `i`, extend `j`, break on repeat | restarts from scratch at every `i` |
| **Optimal** | **O(n)** | **O(1)** | one pass, jump `left` past the duplicate's last index | — |

Rung 2 is the one worth being able to write, because it's the direct ancestor of the window:

```java
static int longestDistinct(String s) {
    int n = s.length(), res = 0;
    for (int i = 0; i < n; i++) {
        boolean[] visited = new boolean[128];
        for (int j = i; j < n; j++) {
            if (visited[s.charAt(j)]) {
                break;                       // window from i can't extend past j
            }
            visited[s.charAt(j)] = true;
            res = Math.max(res, j - i + 1);
        }
    }
    return res;
}
```

**The jump to O(n):** rung 2 throws away everything it learned when `i` advances. But when a duplicate at `j` kills the window starting at `i`, it kills every window starting before the duplicate's previous occurrence too — so `left` can leap straight past it instead of stepping. That is exactly the `lastIdx` jump below.

---

</details>
<br/>

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        Map<Character, Integer> lastIndex = new HashMap<>();
        int maxLen = 0, left = 0;
        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            if (lastIndex.containsKey(c) && lastIndex.get(c) > left) {
                left = lastIndex.get(c); // forward-only jump past the duplicate
            }
            lastIndex.put(c, right + 1);
            maxLen = Math.max(maxLen, right - left + 1);
        }
        return maxLen;
    }
}
```

> ⚡ **Time:** `O(n)` · 💾 **Space:** `O(min(n, alphabet))`

> 💡 **The `> left` guard is the key.** It checks the duplicate is still *inside* the window before jumping, so `left` only ever moves forward — a stale index from before the window is ignored. (The array version stores `idx + 1` purely to skip `Arrays.fill(-1)`; the HashMap needs no such trick since an absent key is naturally "unseen.")

**🏆 Optimal — array as last-index map · O(n) time, O(1) space**

> 💡 Replace the `HashMap` with a fixed `int[128]` (ASCII) holding each character's last index. No hashing, no `Character` boxing, and the space is **constant** — independent of input length. Store **`right + 1`** (not `right`), so a fresh `0` already means *"not seen"* and no `Arrays.fill(-1)` is needed. The `left` pointer only ever moves forward, so it's a strict single pass.

**Algorithm:**
1. Keep `lastIdx[c] = lastOccurrence + 1` (so a default `0` means unseen).
2. For each `right`, if `lastIdx[c] > left` the duplicate is **inside** the window — jump `left = lastIdx[c]` (which is `lastOccurrence + 1`).
3. Record `lastIdx[c] = right + 1` and update `maxLen = max(maxLen, right - left + 1)`.

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int[] lastIdx = new int[128];   // ASCII; 0 = "not seen" (no fill), O(1) space
        int maxLen = 0, left = 0;
        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            if (lastIdx[c] > left) {    // duplicate inside the window
                left = lastIdx[c];      // jump past it; = lastOccurrence + 1
            }
            lastIdx[c] = right + 1;     // store idx + 1 so 0 stays "unseen"
            maxLen = Math.max(maxLen, right - left + 1);
        }
        return maxLen;
    }
}
```

> ⚡ **Time:** `O(n)` · 💾 **Space:** `O(1)` (fixed 128-entry array; use `int[256]` for extended ASCII, or fall back to the `HashMap` version for full Unicode). The whole `if` also collapses to `left = Math.max(left, lastIdx[c])`.

> ⚠️ **Correctness trap — the forward-only guard is mandatory.** The array retains *stale* indices from before the current window, so the jump must never move `left` backward. Guarding with `if (lastIdx[c] > left)` (equivalently `left = Math.max(left, lastIdx[c])`) ensures that. Drop the guard — jump unconditionally with `left = lastIdx[c]` — and a stale occurrence drags `left` back: `"abba"` returns **3** instead of the correct **2**. (A `HashSet` that actively removes evicted chars avoids this by construction, but costs `O(min(n, Σ))` space and an extra op per step.)

---

<a id="h-longest-repeating-character-replacement--lc-424"></a>
### h. Longest Repeating Character Replacement — LC 424 🔥

**🎯 Problem:** [424 — Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) 🔥

> 📺 **Video — watch in this order:** [Striver — L8. Longest Repeating Character Replacement](https://www.youtube.com/watch?v=_eNhaDCr6P0) *(derives the `(windowSize - maxFreq) ≤ k` condition brute → better → optimal, and explains why `maxFreq` need not be recomputed after a shrink — the `O(26n)` → `O(n)` step)* → [NeetCode — Leetcode 424 (Python)](https://www.youtube.com/watch?v=gqXU1UyA8pk) *(~10 min refresher; best on the "why replace with the most frequent char" intuition)*. Write-up: [takeuforward.org](https://takeuforward.org/data-structure/longest-repeating-character-replacement) · [neetcode.io](https://neetcode.io/solutions/longest-repeating-character-replacement)

> 💡 Sliding window. Track frequency of the most-frequent character (`maxFreq`). Window is valid when `(windowSize - maxFreq) ≤ k`. Shrink `left` when the window becomes invalid.

| Input | Output |
|:---|:---|
| `s = "ABAB"`, `k = 2` | `4` (replace both A or B) |
| `s = "AABABBA"`, `k = 1` | `4` |

```java
class Solution {
    public int characterReplacement(String s, int k) {
        int[] freq = new int[26];
        int left = 0, maxFreq = 0, maxLen = 0;
        for (int right = 0; right < s.length(); right++) {
            freq[s.charAt(right) - 'A']++;
            maxFreq = Math.max(maxFreq, freq[s.charAt(right) - 'A']);
            // if replacements needed exceed k, shrink window
            while ((right - left + 1) - maxFreq > k) {
                freq[s.charAt(left) - 'A']--;
                left++;
            }
            maxLen = Math.max(maxLen, right - left + 1);
        }
        return maxLen;
    }
}
```

> ⚡ **Time:** `O(n)` · 💾 **Space:** `O(1)`

<details>
<summary>📝 Dry Run — <code>s = "AABABBA"</code>, <code>k = 1</code> → 4</summary>

Window is `[left, right]`; `freq` shown for A/B only. Validity check: `(window size) - maxFreq ≤ k`.

| right | ch | freq A,B | maxFreq | window | size − maxFreq | > k? | action | left | maxLen |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---|:---:|:---:|
| 0 | A | 1,0 | 1 | [0,0] | 0 | no | grow | 0 | 1 |
| 1 | A | 2,0 | 2 | [0,1] | 0 | no | grow | 0 | 2 |
| 2 | B | 2,1 | 2 | [0,2] | 1 | no | grow | 0 | 3 |
| 3 | A | 3,1 | 3 | [0,3] | 1 | no | grow | 0 | **4** |
| 4 | B | 3,2 | 3 | [0,4] | 2 | **yes** | drop A@0 → freq A=2, left→1 | 1 | 4 |
| 5 | B | 2,3 | 3 | [1,5] | 2 | **yes** | drop A@1 → freq A=1, left→2 | 2 | 4 |
| 6 | A | 2,3 | 3 | [2,6] | 2 | **yes** | drop B@2 → freq B=2, left→3 | 3 | 4 |

**Answer: 4** — e.g. `"AABA"` (one B→A) or `"ABBA"` (one A→B).

> 💡 **The crux — why `maxFreq` is never recomputed after a shrink.** At rights 4–6 we decrement the evicted char's `freq` but **never lower `maxFreq`** (it stays 3 even though no char is at frequency 3 in the live window). That's not a bug: each shrink contracts the window by exactly one step when it goes invalid, so the window size can only ever **stay the same or grow**. A stale (too-high) `maxFreq` merely means we never claim a window *longer* than the true best — and we only care about the maximum, so skipping the recompute is safe and keeps it O(n). Recomputing `maxFreq` on every shrink would be correct but pointless work.

---

</details>
<br/>

---

<a id="i-anagram-search--lc-567--lc-438"></a>
### i. Anagram Search — Permutation in String (LC 567) & Find All Anagrams (LC 438) 🔥🔥

🔎 Given a text and a pattern, does **any permutation (anagram)** of the pattern occur as a contiguous substring of the text? Unlike exact pattern search the order inside the window is irrelevant — only character counts are. This is the canonical **fixed-width** sliding window: the window never changes size, so there is no shrink loop, only add-one / evict-one.

**🎯 Practice Problems:** 🔥🔥

> **LC 567** — [Permutation in String](https://leetcode.com/problems/permutation-in-string/)  
> **LC 438** — [Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/)  
> ⚖️ **Same scan, different accumulator** — LC 567 returns `boolean` and exits on the first matching window; LC 438 drops the early exit, appends `i - k + 1` to a result list, and keeps sliding. Write the code once; the only thing that changes is what happens inside the `if (Arrays.equals(...))`.

| Input | Output |
|:---|:---|
| `s1 = "ab"`, `s2 = "eidbaooo"` | `true` (`"ba"` is a permutation of `"ab"`) |
| `s1 = "ab"`, `s2 = "eidboaoo"` | `false` |
| `p = "abc"`, `s = "cbaebabacd"` | `[0, 6]` — LC 438, every anagram start index |

> 💡 **The naive version is O((n − k + 1) × k)** — rebuild the window's frequency array from scratch at every position. The fix is incremental: **add** the character entering on the right, **remove** the one leaving on the left. Each slide becomes O(1) instead of O(k).

**One loop, not two.** The obvious structure is "build the first window, check it, *then* loop" — but that writes the anagram check in two places, and for LC 438 (collect *every* match) you have to remember to record a hit in both. Instead do the add unconditionally and gate the check on `i >= k - 1`:

```text
For each i in 0 .. n-1:

  1. window[s.charAt(i)]++                 ← char entering

  2. if i >= k-1:                          ← window is full for the first time at i = k-1
       compare window vs need              ← window is exactly s[i-k+1 .. i]
       window[s.charAt(i-k+1)]--           ← evict leftmost, so i+1 starts clean
```

The invariant is worth saying out loud in an interview: **at the compare, `window` holds exactly `s[i-k+1 .. i]` — no more, no less.** Evicting *after* the compare rather than before is what buys that.

**🔍 Dry Run** — text `"GEEKSFORGEEKS"`, pattern `"FROG"` (k = 4)

Indices: `G0 E1 E2 K3 S4 F5 O6 R7 G8 E9 E10 K11 S12`. The window is full from `i = 3` onward, so the check first fires there.

| Step | Add | Window `s[i-3..i]` | Window counts (relevant entries) | Match? | Then evict |
|:---:|:---:|:---|:---|:---:|:---:|
| i=0 | G | *(not full)* | G=1 | — | — |
| i=1 | E | *(not full)* | G=1, E=1 | — | — |
| i=2 | E | *(not full)* | G=1, E=2 | — | — |
| i=3 | K | `GEEK` | G=1, E=2, K=1 | No | G |
| i=4 | S | `EEKS` | E=2, K=1, S=1 | No | E |
| i=5 | F | `EKSF` | E=1, K=1, S=1, F=1 | No | E |
| i=6 | O | `KSFO` | K=1, S=1, F=1, O=1 | No | K |
| i=7 | R | `SFOR` | S=1, F=1, O=1, R=1 | No | S |
| i=8 | G | `FORG` | F=1, O=1, R=1, G=1 | **Yes** 🎉 | — |

**Found** — window `"FORG"` is an anagram of `"FROG"` → return `true`.

**Java — LC 567 (returns `boolean`, exits on the first hit)**

```java
class Solution {
    public boolean checkInclusion(String s1, String s2) {
        int k = s1.length(), n = s2.length();
        if (k > n) return false;

        int[] need = new int[26], window = new int[26];
        for (char c : s1.toCharArray()) need[c - 'a']++;

        for (int i = 0; i < n; i++) {
            window[s2.charAt(i) - 'a']++;                  // char entering the window
            if (i >= k - 1) {                              // window is exactly s2[i-k+1 .. i]
                if (Arrays.equals(need, window)) return true;
                window[s2.charAt(i - k + 1) - 'a']--;      // evict leftmost, then slide
            }
        }
        return false;
    }
}
```

**Java — LC 438 (same scan, collects every start index)**

```java
class Solution {
    public List<Integer> findAnagrams(String s, String p) {
        List<Integer> res = new ArrayList<>();
        int k = p.length(), n = s.length();
        if (k > n) return res;

        int[] need = new int[26], window = new int[26];
        for (char c : p.toCharArray()) need[c - 'a']++;

        for (int i = 0; i < n; i++) {
            window[s.charAt(i) - 'a']++;
            if (i >= k - 1) {
                if (Arrays.equals(need, window)) res.add(i - k + 1);   // record, don't return
                window[s.charAt(i - k + 1) - 'a']--;
            }
        }
        return res;
    }
}
```

> ⚡ **Time:** `O(n × K)` where K = alphabet size — **`O(n)`** for constant K · 💾 **Space:** `O(K)` → **`O(1)`** for lowercase-only input

> 💡 **Use `Arrays.equals`, not a hand-rolled comparison loop.** It is one line, obviously correct, and signals library fluency — three things a hand-written `areSame` costs you for nothing. Same `O(K)` either way. Both problems constrain the input to lowercase English letters, so `int[26]` with `c - 'a'`; for arbitrary bytes use `int[256]` and index by the char directly.

**This is the version to write in an interview.** `Arrays.equals` rescans all K slots per window, so the K is real work rather than a constant you get to wave away — but at LC constraints (n ≤ 3·10⁴, K = 26) that is under a million int comparisons, and removing it buys nothing measurable.

> 🗣️ **Mention `matchCount` out loud; don't code it unless asked.** Naming the optimization earns nearly all the credit that writing it does, at none of the risk — the four ordering-sensitive branches below are exactly what you fumble under pressure, and a wrong one still passes small tests. Say this after your first solution runs:
>
> *"The compare is O(K) per window. If the alphabet were large — Unicode, or arbitrary bytes — I'd maintain a `matchCount` of how many slots currently agree and adjust it by ±1 around each mutation, making the check O(1) and the whole thing O(n + K)."*
>
> Then write it only if they ask, if K is large or unbounded, or if it comes as a follow-up once a working baseline is already on the board.

<details>
<summary><b>💡 Insight: <code>matchCount</code> implementation — O(n + k + K)</b></summary>

**Idea:** the two arrays differ in at most **two** slots per slide — the character that entered and the character that left. So don't recount agreement from scratch; maintain it. `matchCount` tracks **how many of the K slots currently hold equal frequencies**, and the window is an anagram exactly when `matchCount == K`.

Every mutation of `window[c]` follows the same three-step dance: check whether that slot agreed *before*, mutate, check whether it agrees *after*. The pre-check must read `window` before the mutation and the post-check after — a single post-mutation check never *removes* credit for a slot that used to agree and no longer does.

```java
static final int K = 26;

static boolean anagramSearchFast(String s, String p) {
    int n = s.length(), k = p.length();
    if (k > n) return false;

    int[] need = new int[K];
    int[] window = new int[K];
    for (int i = 0; i < k; i++) {
        need[p.charAt(i) - 'a']++;
    }

    // window is still empty, so every slot the pattern does not use already agrees
    int matchCount = 0;
    for (int i = 0; i < K; i++) {
        if (need[i] == window[i]) {
            matchCount++;
        }
    }

    for (int i = 0; i < n; i++) {
        int in = s.charAt(i) - 'a';                  // char entering the window
        if (need[in] == window[in]) matchCount--;
        window[in]++;
        if (need[in] == window[in]) matchCount++;

        if (i >= k - 1) {
            if (matchCount == K) {
                return true;
            }
            int out = s.charAt(i - k + 1) - 'a';     // evict leftmost, then slide
            if (need[out] == window[out]) matchCount--;
            window[out]--;
            if (need[out] == window[out]) matchCount++;
        }
    }

    return false;
}
```

**⚡ Time Complexity:** **O(n + k + K)** — each slide does 4 comparisons, not K. The K term is the one-time `matchCount` seed, not per-window work.  
**💾 Auxiliary Space:** O(K)

---

</details>
<br/>

---

<a id="j-minimum-window-substring--lc-76"></a>
### j. Minimum Window Substring — LC 76 🔥🔥

**🎯 Problem:** [76 — Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) 🔥🔥

> 💡 Variable sliding window + two frequency maps. Expand `right` until all chars of `t` are covered. Then shrink `left` while still valid, tracking the minimum window length.

| Input | Output |
|:---|:---|
| `s = "ADOBECODEBANC"`, `t = "ABC"` | `"BANC"` |
| `s = "a"`, `t = "a"` | `"a"` |
| `s = "a"`, `t = "aa"` | `""` |

```java
class Solution {
    public String minWindow(String s, String t) {
        Map<Character, Integer> need = new HashMap<>(), window = new HashMap<>();
        for (char c : t.toCharArray()) need.merge(c, 1, Integer::sum);
        int left = 0, formed = 0, required = need.size();
        int minLen = Integer.MAX_VALUE, minLeft = 0;
        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            window.merge(c, 1, Integer::sum);
            if (need.containsKey(c) && window.get(c).equals(need.get(c))) formed++;
            while (formed == required) {
                if (right - left + 1 < minLen) {
                    minLen = right - left + 1;
                    minLeft = left;
                }
                char lc = s.charAt(left++);
                window.merge(lc, -1, Integer::sum);
                if (need.containsKey(lc) && window.get(lc) < need.get(lc)) formed--;
            }
        }
        return minLen == Integer.MAX_VALUE ? "" : s.substring(minLeft, minLeft + minLen);
    }
}
```

> ⚡ **Time:** `O(n + m)` · 💾 **Space:** `O(n + m)`

**🏆 Optimal — `int[128]` counters · O(\|s\| + \|t\|) time, O(1) space**

> 💡 Same `have`/`required` logic, but swap the two `HashMap`s for fixed `int[128]` arrays (ASCII). Validity stays an O(1) check — no per-step alphabet scan, no hashing/boxing — and space becomes **constant**. `required` = number of *distinct* chars `t` demands.

**Algorithm:**
1. Build `need[c]` for every char of `t`; count `required` = distinct chars needed.
2. Expand `right`, incrementing `window[c]`. When `window[c]` **exactly equals** `need[c]`, one more char is fully satisfied → `have++`.
3. While `have == required` (valid), record `(minLen, bestStart)`, then shrink from `left`; when `window[l]` drops **below** `need[l]`, `have--`.

```java
class Solution {
    public String minWindow(String s, String t) {
        if (t.length() > s.length()) return "";
        int[] need = new int[128];
        int required = 0;
        for (char c : t.toCharArray())
            if (need[c]++ == 0) required++;          // distinct chars t demands

        int[] window = new int[128];
        int have = 0, left = 0, min = Integer.MAX_VALUE, bestStart = 0;
        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            window[c]++;
            if (window[c] == need[c]) have++;         // char just fully satisfied
            while (have == required) {                // valid → try to shrink
                if (right - left + 1 < min) {
                    min = right - left + 1;
                    bestStart = left;                 // remember WHERE the best window is
                }
                char l = s.charAt(left++);
                window[l]--;
                if (window[l] < need[l]) have--;      // dropped below requirement
            }
        }
        return min == Integer.MAX_VALUE ? "" : s.substring(bestStart, bestStart + min);
    }
}
```

> ⚡ **Time:** `O(|s| + |t|)` · 💾 **Space:** `O(1)` (two fixed 128-entry arrays)

> ⚠️ **Two traps that cause wrong answers here:**  
> 1. **Record `bestStart` when you update `min`** — tracking only the minimum *length* and rebuilding the substring from the final `left`/`right` returns garbage for any window not ending at the last character.  
> 2. **`have++` only on `window[c] == need[c]` (exact), `have--` only on `window[l] < need[l]` (strict below).** Surplus copies of a char beyond what `t` needs must not change `have`, or multiplicities break (e.g. `t = "aa"`).

---

<a id="k-max-consecutive-ones-iii--lc-1004"></a>
### k. Max Consecutive Ones III — LC 1004 🔥

**🎯 Problem:** [1004 — Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/) 🔥

> 💡 Variable sliding window. The window is valid while it holds **at most `k` zeros** (those are the zeros we "flip" to 1). Expand `right`; when the zero count exceeds `k`, shrink `left` until valid again. The answer is the largest valid window seen.

> 🧩 This is the **`k`-flips generalization of [§16 Maximum Consecutive 1s](#16-maximum-consecutive-1s)** (the `k = 0` case), and the structural **twin of [§21.h Longest Repeating Character Replacement](#h-longest-repeating-character-replacement--lc-424)** — both are "longest window with at most `k` violations."

| Input | Output |
|:---|:---|
| `nums = [1,1,1,0,0,0,1,1,1,1,0]`, `k = 2` | `6` |
| `nums = [0,0,1,1,0,0,1,1,1,0,1,1,0,0,0,1,1,1,1]`, `k = 3` | `10` |

**⚠️ Why not binary search?** LeetCode also tags this *Binary Search* — you can binary-search the answer length and verify each candidate with prefix sums — but that is `O(n log n)`. The sliding window below is `O(n)` and is the expected interview answer.

```java
class Solution {
    public int longestOnes(int[] nums, int k) {
        int left = 0, zeros = 0, maxLen = 0;
        for (int right = 0; right < nums.length; right++) {
            if (nums[right] == 0) zeros++;
            // more zeros than we can flip → shrink the window from the left
            while (zeros > k) {
                if (nums[left] == 0) zeros--;
                left++;
            }
            maxLen = Math.max(maxLen, right - left + 1);
        }
        return maxLen;
    }
}
```

> ⚡ **Time:** `O(n)` · 💾 **Space:** `O(1)`

---

<a id="22-prefix-sum"></a>
## 22. Prefix Sum 🔥🔥

**🎯 Problem:** [303 — Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) 🔥

Given a fixed array and multiple queries of the following type on the array, how to efficiently perform these queries:-

**📊 Example:**
- **Array:** `{2, 8, 3, 9, 6, 5, 4}`
- **Query:** `sum(1, 3)` (elements 8, 3, 9) → **20**

**🔄 Prefix Sum Construction:**

```mermaid
flowchart LR
    A["🟦 Original:<br/>[2, 8, 3, 9, 6, 5, 4]"] --> B["🟪 Prefix Sum (n+1, 0-sentinel):<br/>[0, 2, 10, 13, 22, 28, 33, 37]"]
    B --> C["🟢 sum(0,2) = pre[3] - pre[0] = 13"]
    B --> D["🟡 sum(1,3) = pre[4] - pre[1] = 20"]
    B --> E["🔴 sum(2,6) = pre[7] - pre[2] = 27"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff

    class A primary
    class B secondary
    class C success
    class D warning
    class E danger
```

<img src="img/prefix_sum_construction_query.png" alt="Prefix Sum — n+1 array with 0 sentinel, sum(1,3) = pre[4] − pre[1] = 20" width="600"/>

We build a prefix-sum array of size **`n + 1`** with a leading **`0` sentinel**: `pre[0] = 0` and `pre[i]` = the sum of the **first `i` elements** (`arr[0..i-1]`). The sentinel is what makes every range query branch-free.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 2, 8, 3, 9, 6, 5, 4 };
        int n = arr.length;
        int[] pre = new int[n + 1]; // size n+1, pre[0] = 0 sentinel

        // pre[i] = sum of the first i elements (arr[0..i-1])
        for (int i = 1; i <= n; i++) {
            pre[i] = pre[i - 1] + arr[i - 1];
        }

        System.out.println(Arrays.toString(pre));
        // [0, 2, 10, 13, 22, 28, 33, 37]
    }
}
```

The inclusive range `[l, r]` is then simply **`pre[r + 1] - pre[l]`** — with **no special case for `l == 0`** (the leading `pre[0] = 0` handles it automatically).

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 2, 8, 3, 9, 6, 5, 4 };
        int n = arr.length;
        int[] pre = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            pre[i] = pre[i - 1] + arr[i - 1];
        }

        System.out.println(sum(pre, 0, 2)); // 13
        System.out.println(sum(pre, 1, 3)); // 20
        System.out.println(sum(pre, 2, 6)); // 27
    }

    // inclusive range [l, r] — no l == 0 branch needed
    private static int sum(int[] pre, int l, int r) {
        return pre[r + 1] - pre[l];
    }
}
```

> 💡 **Why the `n+1` sentinel (interview-preferred).** The naive `n`-size array (`pre[i] = arr[0..i]`) forces a boundary branch on every query — `pre[r] - pre[l-1]` blows up to index `-1` when `l == 0`, so you must special-case it (`l == 0 ? pre[r] : pre[r] - pre[l-1]`). The leading-zero version folds that edge case into the array, so `pre[r+1] - pre[l]` is always correct. One extra `int` of space removes the single most common prefix-sum off-by-one. **State the convention out loud** before coding: *"`pre` is size `n+1`, `pre[i]` = sum of the first `i` elements, `pre[0] = 0`, so `[l, r]` is `pre[r+1] - pre[l]`."*

**⚡ Time Complexity:** O(n) build, O(1) per query &nbsp; **💾 Space:** O(n)

> **Also see:** [Prefix Sum for 2D Array](08_Matrix.md#2d-prefix-sum)

---

<a id="a-find-equilibrium-point"></a>
### a. Find Equilibrium Point — LC 724 ⚡

**🎯 Problem:** [724 — Find Pivot Index](https://leetcode.com/problems/find-pivot-index/) 🔥 · **Related:** [GFG — Equilibrium Point](https://www.geeksforgeeks.org/problems/equilibrium-point-1587115620/1) 🔥 · [1991 — Find the Middle Index in Array](https://leetcode.com/problems/find-the-middle-index-in-array/) ⚡

> ⚖️ An **Equilibrium Point** is an index where **sum(left elements) == sum(right elements)**.

**📊 Examples:**
- **I/P:** `arr = {3, 4, 8, -9, 20, 6}`  
  **O/P:** **Yes (20)** *(Left: 3+4+8-9=6, Right: 6)*
- **I/P:** `arr = {4, 2, -2}`  
  **O/P:** **Yes (4)** *(Left: 0, Right: 2-2=0)*
- **I/P:** `arr = {4, 2, 2}`  
  **O/P:** **No**

To solve this, we can find the prefixSum array and reversePrefixSum array (where the prefixSum array is calculated from the last index to the first index i.e. in reverse order. Then compare both arrays, if it has an equal element at any index then it has an equilibrium point.

**Algorithm:**
1. Compute a prefix sum array (left-to-right cumulative sums).
2. Compute a reverse prefix sum array (right-to-left cumulative sums).
3. If `prefixSum[i] == revPrefixSum[i]` for any index i, that index is the equilibrium point.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 3, 4, 8, -9, 20, 6 };
        System.out.println(containsEquilibriumPoint(arr));
    }

    private static boolean containsEquilibriumPoint(int[] arr) {
        int[] prefixSum = new int[arr.length];
        int[] revPrefixSum = new int[arr.length];

        // compute prefix sums from left
        prefixSum[0] = arr[0];
        for (int i = 1; i < arr.length; i++) {
            prefixSum[i] = prefixSum[i - 1] + arr[i];
        }

        // compute prefix sums from right (reverse prefix)
        revPrefixSum[arr.length - 1] = arr[arr.length - 1];
        for (int i = arr.length - 2; i >= 0; i--) {
            revPrefixSum[i] = revPrefixSum[i + 1] + arr[i];
        }

        // compare prefix sums and reverse prefix sums at each index
        for (int i = 0; i < arr.length; i++) {
            // if both are equal, the element at index i is the equilibrium point
            if (prefixSum[i] == revPrefixSum[i]) {
                return true;
            }
        }
        return false;
    }
}
```

Output:-

[3, 7, 15, 6, 26, 32]  
[32, 29, 25, 17, 26, 6]  
true

The above program has time complexity O(n) and auxiliary space O(n). We can optimize it without creating arrays. Instead, find the sum of all array elements from left to right then start iterating from right to left. In this way, it will have auxiliary space O(1).

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 3, 4, 8, -9, 20, 6 };
        System.out.println(containsEquilibriumPoint(arr));
    }

    // efficient solution: space O(1)
    private static int containsEquilibriumPoint(int[] arr) {
        int prefixSum = 0;
        // calculate total sum of the array
        for (int k : arr) {
            prefixSum += k;
        }
        int suffixSum = 0;
        // scan from right to left while updating prefix and suffix sums
        for (int i = arr.length - 1; i >= 0; i--) {
            prefixSum -= arr[i]; // current prefixSum is everything before index i
            // check if prefix sum == suffix sum
            if (prefixSum == suffixSum) {
                return arr[i];
            }
            suffixSum += arr[i]; // add current element to suffix sum for next iteration
        }
        return -1;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

**✅ LC 724 version — leftmost pivot *index*, O(1) space**

> ⚠️ **The O(1) code above does not pass LC 724.** It scans **right → left** and returns the **element**, so it finds the **rightmost** equilibrium point. LC 724 asks for the **leftmost index**. On `[0, 0]` both indices are pivots (0 on each side of either), so a right-to-left scan returns `1` where LC expects `0`.  
> **Rule:** when the problem says *leftmost*, scan left → right and return on the first hit. The scan direction decides which match you return.

```java
class Solution {
    public int pivotIndex(int[] nums) {
        int total = 0;
        for (int x : nums) {
            total += x;
        }
        int leftSum = 0;
        for (int i = 0; i < nums.length; i++) {
            // rightSum = total − leftSum − nums[i]; nums[i] belongs to neither side
            if (leftSum == total - leftSum - nums[i]) {
                return i;
            }
            leftSum += nums[i];
        }
        return -1;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

---

<a id="b-range-update-queries-on-array-scanline-algorithm"></a>
### b. Range Update Queries on Array (Scanline Algorithm) — LC 370 · LC 1109 ⚡

**🎯 Problem:** [370 — Range Addition](https://leetcode.com/problems/range-addition/) *(Premium)* (premium) · **Related:** [1109 — Corporate Flight Bookings](https://leetcode.com/problems/corporate-flight-bookings/) 🔥

Given an array of integers, perform multiple update queries. Each query specifies a range and an increment value. For each query, increase every element in the specified range by the given value. After performing all queries, print the resultant array.

> 📈 Efficiently apply multiple updates `(L, R, x)` — add `x` to all elements from index `L` to `R`.

**🔄 Scanline Algorithm Visualization:**

```mermaid
flowchart TD
    A["🟦 Original: [2, 3, 2, 3, 5]"] --> B["1️⃣ Query 1: (0, 2, 1)<br/>diff[0] += 1, diff[3] -= 1"]
    B --> C["2️⃣ Query 2: (1, 4, 2)<br/>diff[1] += 2, diff[5] -= 2"]
    C --> D["3️⃣ Query 3: (3, 3, 3)<br/>diff[3] += 3, diff[4] -= 3"]
    D --> E["🟪 Prefix Sum of diff:<br/>[1, 3, 3, 5, 2]"]
    E --> F["✅ Add to original:<br/>[3, 6, 5, 8, 7]"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef neutral fill:#1E1E2E,stroke:#3B82F6,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B neutral
    class C neutral
    class D neutral
    class E secondary
    class F success
```

**📊 Example:** `n = 5`, `arr = {2, 3, 2, 3, 5}`
- **Query 1:** `(0, 2, 1)` → Add 1 to index 0...2
- **Query 2:** `(1, 4, 2)` → Add 2 to index 1...4
- **Query 3:** `(3, 3, 3)` → Add 3 to index 3
- **Output:** `{3, 6, 5, 8, 7}`

> **Why Scanline?** Instead of iterating `O(n)` per query, we mark start/end in `O(1)`.  
> `diff[L] += x` and `diff[R+1] -= x`. Finally, `prefixSum(diff)` gives total adjustment at each index.

Input:-

  1. An integer 𝑛 represents the size of the array.
  2. An array of integers of size 𝑛.
  3. An integer 𝑄 representing the number of queries.
  4. 𝑄 queries, each having three integers 𝐿, 𝑅, and 𝑥:
     * 𝐿: Starting index of the range (0-based).
     * 𝑅: Ending index of the range (0-based).
     * 𝑥: The value by which elements within the range are to be incremented.

n = 5  
Array = {2, 3, 2, 3, 5}  
𝑄 queries:  
(0, 2, 1)  
(1, 4, 2)  
(3, 3, 3)

Output:- {3, 6, 5, 8, 7}

Initial array = {2, 3, 2, 3, 5}  
After query (0, 2, 1), array = {3, 4, 3, 3, 5}  
After query (1, 4, 2), array = {3, 6, 5, 5, 7}  
After query (3, 3, 3), array = {3, 6, 5, 8, 7}

**Scanline Algorithm**: The technique we used with the difference array (or delta array) to handle range updates efficiently is often referred to as a form of scanline algorithm. Originally, scanline algorithms are widely used in computer graphics and computational geometry. They process objects line by line (or scanline by scanline) to determine positions or intersections.

In Context of Range Updates: The difference array approach can be considered a type of scanline algorithm for range updates in arrays. It involves marking the start and end of an interval (or range) and then processing these marks to apply the increments efficiently.

This technique involves maintaining a difference array to handle range increments efficiently.

- **Initialize Difference Array**: Create a difference array diff of size n + 1 to handle boundary conditions with all elements 0 (default).
- **Process Queries**: For each query, update the start index L by adding x and update the index R + 1 by subtracting x (if R + 1 is within bounds).
- **Compute Resultant Array**: Iterate through the difference array to compute the **prefix sum**, which gives the final array.
- Add the original array and prefix-sum array. Ignore the last element of the prefix sum array.

Example:-  
Array = {2, 3, 2, 3, 5}  
𝑄 queries:  
(0, 2, 1)  
(1, 4, 2)  
(3, 3, 3)

Difference array = {0, 0, 0, 0, 0, 0}  
For 1st query (0, 2, 1), diff array = {1, 0, 0, -1, 0, 0}  
For 2nd query (1, 4, 2), diff array = {1, 2, 0, -1, 0, -2}  
For 3rd query (3, 3, 3), diff array = {1, 2, 0, 2, -3, -2}  
The prefix sum of diff array = {1, 3, 3, 5, 2, 0}  
Add the original array and prefix sum by ignoring the (n+1)th index =  
{2, 3, 2, 3, 5} + {1, 3, 3, 5, 2} = {3, 6, 5, 8, 7}

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int n = 5;
        int[] array = { 2, 3, 2, 3, 5 }; 
        
        // Queries: {L, R, x}
        int[][] queries = { 
                {0, 2, 1}, 
                {1, 4, 2}, 
                {3, 3, 3} 
        };
        
        applyRangeUpdateQueries(array, n, queries);
        System.out.println(Arrays.toString(array)); 
        // [3, 6, 5, 8, 7]
    }

    private static void applyRangeUpdateQueries(int[] array, int n, int[][] queries) {
        int[] diff = new int[n + 1]; // difference array to mark starting and ending of updates
        for (int[] query : queries) {
            int l = query[0], r = query[1], x = query[2];
            diff[l] += x; // mark start of the range
            diff[r + 1] -= x; // mark end of the range
        }
        // compute prefix sum of the difference array to get cumulative updates
        for (int i = 1; i < diff.length; i++) {
            diff[i] = diff[i - 1] + diff[i];
        }
        // apply the updates back to the original array
        for (int i = 0; i < array.length; i++) {
            array[i] += diff[i];
        }
    }
}
```

> **Also see:** [Range Update Queries on a 2D Array](08_Matrix.md#range-update-queries-on-a-2d-array)

---

<a id="c-max-overlapping-intervals-sweep-line"></a>
### c. Max Overlapping Intervals (Sweep Line) 🔥

> 🧹 **Pattern — Sweep Line / Difference Array.** Same tool as [§22.b](#b-range-update-queries-on-array-scanline-algorithm), but instead of *applying* range updates you *count overlaps*: `diff[start]++`, `diff[end+1]--`, prefix-sum, then read off the **max**. This is the canonical **"maximum number of overlapping intervals"** pattern — a genuine FAANG favorite (Meeting Rooms II et al.). The obscure GFG problem below is just one worked instance.

> 🎥 **Video:** [Meeting Rooms II — Leetcode 253 (NeetCode)](https://www.youtube.com/watch?v=FdzJmTCVyJU) — the same max-overlap count done with sorted start/end arrays and two pointers, which is the sweep without the `diff[]` array. Use it when the coordinate range is too large to allocate.

**🎯 Worked problem:** [GFG — Maximum Occurred Integer](https://www.geeksforgeeks.org/problems/maximum-occured-integer4602/1) 🔥

**🎯 Practice — same pattern:**
- [253 — Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/) *(premium — use the free twin below)*
- [GFG — Minimum Platforms](https://www.geeksforgeeks.org/problems/minimum-platforms-1587115620/1) 🔥 *(free twin of Meeting Rooms II)*
- [1094 — Car Pooling](https://leetcode.com/problems/car-pooling/) 🔥
- [1854 — Maximum Population Year](https://leetcode.com/problems/maximum-population-year/) ⚡
- [731 — My Calendar II](https://leetcode.com/problems/my-calendar-ii/) ⚡

You have a set of ranges, and you need to find the element that appears most of the time within those ranges (equivalently, the point covered by the **most intervals**).

**📋 Given:**
- **Start Points (S/p):** Array of integers representing the starting points of ranges.
- **End Points (R/p):** Array of integers representing the endpoints of ranges.

**📊 Output:** The element that appears the most within these ranges.

**📊 Example:**
- **Given ranges:**  
  S/p = {1, 2, 5, 15}  
  R/p = {5, 8, 7, 18}
- **The ranges are:** [1, 5], [2, 8], [5, 7], [15, 18]
- **Based on the given ranges, it contains the following elements:**
  - [1, 5]:- {1, 2, 3, 4, 5}
  - [2, 8]:- {2, 3, 4, 5, 6, 7, 8}
  - [5, 7]:- {5, 6, 7}
  - [15, 18]:- {15, 16, 17, 18}
- **In these elements, 5 often appear (3 times). Hence output is 5.**

**Example:**
- **Ranges:** `[1, 5]`, `[2, 8]`, `[5, 7]`, `[15, 18]`
- **Occurrences:**
  - `5` appears in `[1, 5]`, `[2, 8]`, `[5, 7]` → **3 times** (Max)
- **Output:** **5**

> **Optimization:** If range is small (e.g., < 1000), use **Scanline Algorithm**.  
> `diff[start]++`, `diff[end+1]--`. Max value in prefix sum is the answer.
**If the range never goes beyond 1000 elements then we can optimize** using the scanline algorithm (difference array approach):

- **Difference Array**: Create a difference array diff of size maxRange + 2 (or simply 1000) to account for the boundary conditions.
- **Process Ranges**: For each range defined by startPoints and endPoints, increment the start index and decrement the position right after the end index in the difference array.
- **Compute Frequency**: Compute the prefix sum of the difference array to get the frequency of appearances for each element. Store the prefix sum results in an array freq.
- **Find Maximum Frequency**: Iterate through the freq array to find the element with the maximum frequency of appearances.

```java
public class Test {
    public static void main(String[] args) {
        int[] l = { 1, 2, 3 };
        int[] r = { 3, 5, 7 };
        System.out.println(max(l, r)); // 3
    }

    private static int max(int[] l, int[] r) {
        // Initialize the difference array of size 1000
        // (assuming the range never goes beyond 1000)
        int[] diff = new int[1000];

        for (int i = 0; i < l.length; i++) {
            // Increment the start index of the range
            diff[l[i]]++;
            // Decrement the element right after the end index of the range
            diff[r[i] + 1]--;
        }

        int max = diff[0], res = 0;
        // prefix sum
        for (int i = 1; i < diff.length; i++) {
            diff[i] += diff[i - 1];

            // Update the maximum frequency and the result element
            // if the current frequency is higher
            if (max < diff[i]) {
                max = diff[i];
                res = i;
            }
        }
        return res;
    }
}
```

**⚡ Time Complexity:** O(n + R) &nbsp; **💾 Space:** O(R) — `n` ranges marked in O(1) each, then one prefix-sum pass over the diff array of size `R` (the max range bound, ~1000).

<details>
<summary>📝 Dry Run — ranges <code>[1,3], [2,5], [3,7]</code> → 3</summary>

**Step 1 — mark the difference array** (`diff[start]++`, `diff[end+1]--`):

| range | `diff[start]++` | `diff[end+1]--` |
|:---|:---|:---|
| [1, 3] | diff[1] = 1 | diff[4] = -1 |
| [2, 5] | diff[2] = 1 | diff[6] = -1 |
| [3, 7] | diff[3] = 1 | diff[8] = -1 |

`diff` (indices 0–8): `[0, 1, 1, 1, -1, 0, -1, 0, -1]`

**Step 2 — prefix-sum turns the marks into a coverage count at each point; track the running max:**

| i | `diff[i] += diff[i-1]` | coverage at i | max | res |
|:---:|:---:|:---:|:---:|:---:|
| 0 | — | 0 | 0 | 0 |
| 1 | 1 + 0 | 1 | 1 | 1 |
| 2 | 1 + 1 | 2 | 2 | 2 |
| 3 | 1 + 2 | **3** | **3** | **3** |
| 4 | -1 + 3 | 2 | 3 | 3 |
| 5 | 0 + 2 | 2 | 3 | 3 |
| 6 | -1 + 2 | 1 | 3 | 3 |
| 7 | 0 + 1 | 1 | 3 | 3 |
| 8 | -1 + 1 | 0 | 3 | 3 |

Point **3** is the only point covered by **all three** ranges (`[1,3]`, `[2,5]`, `[3,7]` each include 3) → coverage 3, the maximum. The `diff[end+1]--` marks (at 4, 6, 8) are what pull the coverage back down past each range's end. **Answer: 3.**

---

</details>
<br/>

<details>
<summary><b>💡 Insight: inclusive vs half-open boundary — the one decision that flips the answer</b></summary>

Every problem on this pattern is the same machinery — `+x` at the start, `−x` at the end, prefix-sum, take the max. The **only** thing that changes is *where* the end-mark goes, decided by whether the interval endpoint is **inclusive** or **exclusive**:

| Problem | Interval | Decrement at | Why |
|:---|:---:|:---:|:---|
| **Minimum Platforms** | closed `[arr, dep]` | `dep + 1` | a train still occupies the platform **at** its departure minute; `arrive == depart` must need **2** platforms |
| **Car Pooling** (LC 1094) | half-open `[from, to)` | `to` | a passenger is gone **at** `to`; a drop-off and a pickup at the same point must **cancel** |
| **Max Occurred Integer** | closed `[L, R]` | `R + 1` | point `R` is itself covered by the range |

So before coding, ask one question: **is the endpoint inside the interval or not?**
- **Inside** (closed `[a, b]`) → decrement at `b + 1`.
- **Outside** (half-open `[a, b)`) → decrement at `b`.

Get it backwards and you create (or miss) a **phantom overlap** exactly at shared endpoints — e.g. Car Pooling with `to + 1` keeps a dropped-off group "onboard" as the next group boards, blowing past capacity.

> **Mirror gotcha — what you *return*:** *Max Occurred Integer* wants the **index** of the peak (`res`); *Minimum Platforms* / *Car Pooling* want the **peak value** itself (`maxVal`). Same sweep, different read-off.

---

</details>
<br/>

---

<a id="d-array-divided-into-3-parts-with-equal-sum"></a>
### d. Array Divided into 3 Parts with Equal Sum ⚡

**🎯 Problem:** [1013 — Partition Array Into Three Parts With Equal Sum](https://leetcode.com/problems/partition-array-into-three-parts-with-equal-sum/) ⚡

> ➗ Check if a given array can be divided into **three contiguous parts** with **equal sum**.

**📊 Example:** `{1, 2, 3, 0, 3}` → Total Sum 9. Target Part Sum 3. `{1,2}`, `{3}`, `{0,3}`. **Yes.**

Steps to solve the problem:

- Calculate Total Sum: If the total sum is not divisible by 3, it's impossible.
- Find Subarray sums: Traverse the array to check if we can find three subarrays with the target sum.

> **Algorithm:**  
> 1. Calculate `Total Sum`. If not divisible by 3, return **False**.  
> 2. `Target Sum = Total / 3`.  
> 3. Iterate and summing blocks. If `currentSum == Target`, reset and count.  
> 4. If `count >= 3`, return **True**.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 1, 2, 3, 0, 3 }; // total sum: 9
        System.out.println(equalThreeSubArrayExist(arr));
    }

    private static boolean equalThreeSubArrayExist(int[] arr) {
        int totalSum = 0;
        // Step 1: calculate the total sum of the array
        for (int k : arr) {
            totalSum += k;
        }
        // if total sum is not divisible by 3, we cannot divide it into 3 equal parts
        if (totalSum % 3 != 0) {
            return false;
        }
        int targetSum = totalSum / 3;
        int currentSum = 0;
        int count = 0;
        // Step 2: traverse and find parts that sum up to targetSum
        for (int k : arr) {
            currentSum += k;
            if (currentSum == targetSum) {
                count++; // found one part
                currentSum = 0; // reset currentSum to find the next part
            }
        }

        // if we found at least 3 such parts, the condition is satisfied
        return count >= 3;
    }
}
```

**⚡ Time Complexity:** O(n) &nbsp; **💾 Space:** O(1) — two linear passes (total sum, then block accumulation).

---

<a id="e-product-of-array-except-self--lc-238"></a>
### e. Product of Array Except Self — LC 238 🔥🔥

**🎯 Problem:** [238 — Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) 🔥🔥

> 💡 Two-pass prefix-suffix product — no division needed. First pass builds prefix products left→right into the result array. Second pass multiplies suffix products right→left into the same result array.

**Key insight:** `result[i] = product of all elements to the LEFT of i × product of all elements to the RIGHT of i`

| Input | Output |
|:---|:---|
| `nums = [1,2,3,4]` | `[24,12,8,6]` |
| `nums = [-1,1,0,-3,3]` | `[0,0,9,0,0]` |

```java
class Solution {
    public int[] productExceptSelf(int[] nums) {
        int n = nums.length;
        int[] result = new int[n];
        // prefix pass: result[i] = product of nums[0..i-1]
        result[0] = 1;
        for (int i = 1; i < n; i++) {
            result[i] = result[i - 1] * nums[i - 1];
        }
        // suffix pass: multiply right-side product into result
        int suffix = 1;
        for (int i = n - 1; i >= 0; i--) {
            result[i] *= suffix;
            suffix *= nums[i];
        }
        return result;
    }
}
```

> ⚡ **Time:** `O(n)` · 💾 **Space:** `O(1)` auxiliary (output array doesn't count)

---

Two-pointer classics — Two Sum (LC 1), Two Sum II (LC 167), 3Sum (LC 15) and Container With Most Water (LC 11) — are covered in [Searching §13 — Two Pointer Approach](06_Searching.md#13-two-pointer-approach).

---

<a id="23-quick-reference--all-practice-problems"></a>
## 23. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode** and **GeeksforGeeks** problem referenced in this document, organized by topic with difficulty and relevance.

The table contains **52 problems** organized into **6 category sections** matching the document structure:

| Category | Problems | Topics Covered |
|:---|:---:|:---|
| 🟢 **Fundamentals** | 5 | Search, Largest, Sorted check, Second Largest |
| 🔵 **Array Manipulation** | 9 | Remove duplicates, Move zeros, Reverse, Rotate |
| 🟡 **Classic Problems** | 11 | Leaders, Stock, Trapping Rain Water, Frequencies |
| 🔴 **Advanced Algorithms** | 8 | Kadane's, Boyer-Moore, Binary flips |
| 🟣 **Sliding Window** | 10 | Fixed/variable window, Distinct count, Min Window |
| 🟣 **Prefix Sum** | 12 | Range queries, Equilibrium, Scanline, Sweep line, Product Except Self |

### 🟢 Fundamentals

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [Search an Element in an Array](https://www.geeksforgeeks.org/problems/search-an-element-in-an-array-1587115621/1) | GFG | 🟢 Basic | [§2 Search Operations](#2-search-operations-unsorted-array) | 🔵 Low — Basic warmup |
| 2 | [Largest Element in Array](https://www.geeksforgeeks.org/problems/largest-element-in-array4009/0) | GFG | 🟢 Basic | [§3 Largest Element](#3-largest-element-in-array) | 🔵 Low — Basic warmup |
| 3 | [1752 — Check if Array Is Sorted and Rotated](https://leetcode.com/problems/check-if-array-is-sorted-and-rotated/description/) | LC | 🟢 Easy | [§4.b Sorted & Rotated](#4b-check-if-array-is-sorted-and-rotated) | 🟡 Medium — Sorted + rotation twist |
| 4 | [Check if Array is Sorted](https://www.geeksforgeeks.org/problems/check-if-an-array-is-sorted0701/1) | GFG | 🟢 Basic | [§4.a Check if Sorted](#4a-check-if-array-is-sorted-basic) | 🔵 Low — Basic practice |
| 5 | [Second Largest](https://www.geeksforgeeks.org/problems/second-largest3735/1) | GFG | 🟢 Easy | [§5 Second Largest](#5-find-second-largest-element) | ⭐ High — Often asked in screening |

### 🔵 Array Manipulation

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 6 | [26 — Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | LC | 🟢 Easy | [§6 Unique Elements](#6-find-unique-elements-from-sorted-array) | 🔥 Very High — Top interview classic |
| 7 | [80 — Remove Duplicates from Sorted Array II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/) | LC | 🟡 Medium | [§6 Unique Elements](#6-find-unique-elements-from-sorted-array) | ⭐ High — Good follow-up |
| 8 | [283 — Move Zeroes](https://leetcode.com/problems/move-zeroes/) | LC | 🟢 Easy | [§7 Move Zeros](#7-move-all-zeros-to-the-end) | 🔥 Very High — Asked in almost every company |
| 9 | [27 — Remove Element](https://leetcode.com/problems/remove-element/) | LC | 🟢 Easy | [§7 Move Zeros](#7-move-all-zeros-to-the-end) | 🟡 Medium — Similar pattern |
| 10 | [344 — Reverse String](https://leetcode.com/problems/reverse-string/) | LC | 🟢 Easy | [§8 Reverse Array](#8-reverse-an-array) | ⭐ High — Two-pointer fundamental |
| 11 | [Reverse an Array](https://www.geeksforgeeks.org/problems/reverse-an-array/0) | GFG | 🟢 Basic | [§8 Reverse Array](#8-reverse-an-array) | 🔵 Low — Basic practice |
| 12 | [Cyclically Rotate an Array by One](https://www.geeksforgeeks.org/problems/cyclically-rotate-an-array-by-one2614/1) | GFG | 🟢 Basic | [§9 Left Rotate by One](#9-left-rotate-an-array-by-one) | 🔵 Low — Basic rotation |
| 13 | [189 — Rotate Array](https://leetcode.com/problems/rotate-array/) | LC | 🟡 Medium | [§10 Left Rotate by D](#10-left-rotate-an-array-by-d) | 🔥 Very High — Reversal algorithm is must-know |
| 14 | [Rotate Array](https://www.geeksforgeeks.org/problems/rotate-array-by-n-elements-1587115621/1) | GFG | 🟡 Medium | [§10 Left Rotate by D](#10-left-rotate-an-array-by-d) | ⭐ High — GFG version |

### 🟡 Classic Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 15 | [Leaders in an Array](https://www.geeksforgeeks.org/problems/leaders-in-an-array-1587115620/1) | GFG | 🟢 Easy | [§11 Leaders](#11-leaders-in-an-array) | ⭐ High — Good traversal pattern |
| 16 | [121 — Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | LC | 🟢 Easy | [§13 Best Time to Buy & Sell Stock](#13-best-time-to-buy-and-sell-stock) | 🔥 Very High — Top 5 interview question |
| 17 | [Frequency of Array Elements](https://www.geeksforgeeks.org/problems/frequency-of-array-elements-1587115620/0) | GFG | 🟢 Easy | [§12 Frequencies](#12-frequencies-in-a-sorted-array) | 🟡 Medium — Useful technique |
| 18 | [122 — Best Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) | LC | 🟡 Medium | [§14 Stock Buy & Sell](#14-stock-buy-and-sell) | 🔥 Very High — Greedy classic |
| 19 | [Stock Buy and Sell](https://www.geeksforgeeks.org/problems/stock-buy-and-sell2615/0) | GFG | 🟡 Medium | [§14 Stock Buy & Sell](#14-stock-buy-and-sell) | ⭐ High — GFG version |
| 20 | [42 — Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | LC | 🔴 Hard | [§15 Trapping Rain Water](#15-trapping-rain-water) | 🔥 Very High — FAANG favorite |
| 21 | [Trapping Rain Water](https://www.geeksforgeeks.org/problems/trapping-rain-water-1587115621/1) | GFG | 🟡 Medium | [§15 Trapping Rain Water](#15-trapping-rain-water) | ⭐ High — GFG version |
| 22 | [485 — Max Consecutive Ones](https://leetcode.com/problems/max-consecutive-ones/) | LC | 🟢 Easy | [§16 Max Consecutive 1s](#16-maximum-consecutive-1s) | ⭐ High — Frequently asked |
| 23 | [1004 — Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/) | LC | 🟡 Medium | [§21.k Max Consecutive Ones III](#k-max-consecutive-ones-iii--lc-1004) | 🔥 Very High — Sliding window classic |
| 24 | [Longest Even Odd Subarray (article)](https://www.geeksforgeeks.org/dsa/length-of-the-longest-alternating-even-odd-subarray/) | GFG | 🟢 Easy | [§17 Even Odd Subarray](#17-maximum-length-even-odd-subarray) | 🟡 Medium — Good practice |
| 25 | [978 — Longest Turbulent Subarray](https://leetcode.com/problems/longest-turbulent-subarray/) | LC | 🟡 Medium | [§17 Longest Turbulent Subarray](#17-maximum-length-even-odd-subarray) | 🟡 Medium — Alternating-run drill |

### 🔴 Advanced Algorithms

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 26 | [53 — Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | LC | 🟡 Medium | [§18a Max Sum Subarray](#a-maximum-sum-subarray) | 🔥 Very High — Kadane's is a must-know |
| 27 | [152 — Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) | LC | 🟡 Medium | [§18a Max Sum Subarray](#a-maximum-sum-subarray) | 🔥 Very High — Tricky DP variation |
| 28 | [918 — Maximum Sum Circular Subarray](https://leetcode.com/problems/maximum-sum-circular-subarray/) | LC | 🟡 Medium | [§18c Circular Subarray Sum](#c-maximum-circular-subarray-sum) | ⭐ High — Great Kadane's extension |
| 29 | [169 — Majority Element](https://leetcode.com/problems/majority-element/) | LC | 🟢 Easy | [§19 Majority Element](#19-majority-element-in-an-array) | 🔥 Very High — Boyer-Moore voting |
| 30 | [229 — Majority Element II](https://leetcode.com/problems/majority-element-ii/) | LC | 🟡 Medium | [§19.1 Majority Element II](#19-1-majority-element-ii) | ⭐ High — n/3 extended version |

> 🔵 **Two Pointer Classics** (Two Sum, Two Sum II, 3Sum, Container With Most Water) → tracked in [Searching §22 Quick Reference](06_Searching.md#22-quick-reference--all-practice-problems).

### 🟣 Sliding Window

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 31 | [Max Sum Subarray of size K](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1) | GFG | 🟢 Easy | [§21a Max Sum of K](#a-max-sum-subarray-of-size-k) | ⭐ High — Sliding window fundamental |
| 32 | [Subarray with Given Sum](https://www.geeksforgeeks.org/problems/subarray-with-given-sum-1587115621/1) | GFG | 🟡 Medium | [§21c Subarray Sum (+ve)](#c-subarray-with-given-sum-only-positive-elements) | ⭐ High — Variable-size window |
| 33 | [N-bonacci Numbers](https://www.geeksforgeeks.org/n-bonacci-numbers/) | GFG | 🟢 Easy | [§21e N-bonacci](#e-n-bonacci-number) | 🔵 Low — Fun concept |
| 34 | [1137 — N-th Tribonacci Number](https://leetcode.com/problems/n-th-tribonacci-number/) | LC | 🟢 Easy | [§21e N-bonacci](#e-n-bonacci-number) | 🟡 Medium — Simple DP |
| 35 | [Count Distinct Elements in Every Window](https://www.geeksforgeeks.org/problems/count-distinct-elements-in-every-window/1) | GFG | 🟡 Medium | [§21f Distinct in Window K](#f-count-distinct-elements-in-every-window-of-size-k) | ⭐ High — Sliding window + HashMap |
| 36 | [3 — Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | LC | 🟡 Medium | [§21g Longest Substr No Repeat](#g-longest-substring-without-repeating-characters--lc-3) | 🔥🔥 Very High — Blind 75 essential |
| 37 | [424 — Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) | LC | 🟡 Medium | [§21h Char Replacement](#h-longest-repeating-character-replacement--lc-424) | 🔥 High — Sliding window + maxFreq trick |
| 38 | [567 — Permutation in String](https://leetcode.com/problems/permutation-in-string/) | LC | 🟡 Medium | [§21i Anagram Search](#i-anagram-search--lc-567--lc-438) | 🔥🔥 Very High — Canonical fixed-window anagram template |
| 39 | [438 — Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/) | LC | 🟡 Medium | [§21i Anagram Search](#i-anagram-search--lc-567--lc-438) | 🔥🔥 Very High — Same scan, collects every match |
| 40 | [76 — Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | LC | 🔴 Hard | [§21j Min Window Substring](#j-minimum-window-substring--lc-76) | 🔥🔥 Very High — FAANG favorite |

### 🟣 Prefix Sum

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 41 | [303 — Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) | LC | 🟢 Easy | [§22 Prefix Sum](#22-prefix-sum) | ⭐ High — Prefix sum foundation |
| 42 | [724 — Find Pivot Index](https://leetcode.com/problems/find-pivot-index/) | LC | 🟢 Easy | [§22a Equilibrium Point](#a-find-equilibrium-point) | 🔥 Very High — Frequently asked |
| 43 | [Equilibrium Point](https://www.geeksforgeeks.org/problems/equilibrium-point-1587115620/1) | GFG | 🟢 Easy | [§22a Equilibrium Point](#a-find-equilibrium-point) | ⭐ High — GFG version |
| 44 | [1991 — Find the Middle Index in Array](https://leetcode.com/problems/find-the-middle-index-in-array/) | LC | 🟢 Easy | [§22a Equilibrium Point](#a-find-equilibrium-point) | 🟡 Medium — Same concept, different name |
| 45 | [370 — Range Addition](https://leetcode.com/problems/range-addition/) | LC | 🟡 Medium | [§22b Scanline / Range Update](#b-range-update-queries-on-array-scanline-algorithm) | 🔥 Very High — Difference array technique 🔒 |
| 46 | [1109 — Corporate Flight Bookings](https://leetcode.com/problems/corporate-flight-bookings/) | LC | 🟡 Medium | [§22b Scanline / Range Update](#b-range-update-queries-on-array-scanline-algorithm) | ⭐ High — Real-world scanline |
| 47 | [Maximum Occurred Integer](https://www.geeksforgeeks.org/problems/maximum-occured-integer4602/1) | GFG | 🟡 Medium | [§22c Max Overlapping Intervals](#c-max-overlapping-intervals-sweep-line) | 🔥 High — Sweep line / max overlap |
| 48 | [Minimum Platforms](https://www.geeksforgeeks.org/problems/minimum-platforms-1587115620/1) | GFG | 🟡 Medium | [§22c Max Overlapping Intervals](#c-max-overlapping-intervals-sweep-line) | 🔥 High — Sweep line / max overlap (SDE sheet) |
| 49 | [1094 — Car Pooling](https://leetcode.com/problems/car-pooling/) | LC | 🟡 Medium | [§22c Max Overlapping Intervals](#c-max-overlapping-intervals-sweep-line) | 🔥 High — Sweep line (half-open `[from, to)`) |
| 50 | [1854 — Maximum Population Year](https://leetcode.com/problems/maximum-population-year/) | LC | 🟢 Easy | [§22c Max Overlapping Intervals](#c-max-overlapping-intervals-sweep-line) | 🟡 Medium — Sweep line (Easy variant) |
| 51 | [1013 — Partition Array Into Three Parts](https://leetcode.com/problems/partition-array-into-three-parts-with-equal-sum/) | LC | 🟢 Easy | [§22d 3 Equal Parts](#d-array-divided-into-3-parts-with-equal-sum) | 🟡 Medium — Prefix sum partition |
| 52 | [238 — Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | LC | 🟡 Medium | [§22e Product Except Self](#e-product-of-array-except-self--lc-238) | 🔥🔥 Very High — Blind 75 prefix-suffix |

---

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  : 26 problems  ████████████░░░░░░░░░░░░░  (50%)
🟡 Medium        : 24 problems  ████████████░░░░░░░░░░░░░  (46%)
🔴 Hard          :  2 problems  █░░░░░░░░░░░░░░░░░░░░░░░░  ( 4%)
─────────────────────────────
📌 Total         : 52 problems
🔗 LeetCode      : 33 problems
🔗 GeeksforGeeks : 19 problems
```

> 💡 **Tip:** Start with 🟢 Easy problems to build fundamentals, then progress to 🟡 Medium. The 🔴 Hard problems (Trapping Rain Water, Minimum Window Substring) are frequently asked in **FAANG** interviews.

---

<a id="24-section-coverage-tracker"></a>