# 🔄 Sorting DSA

> 🎯 **Comprehensive guide to sorting algorithms and techniques** — covers Java's built-in sorting, Bubble Sort, Selection Sort, Insertion Sort, Merge Sort, Quick Sort, Heap Sort, Cycle Sort, Counting Sort, Radix Sort, and Bucket Sort, along with key interview problems.

---
> ### 🎯 Interview Relevance Guide — Theory Sections
>
> #### 🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**Sorting in Java**](#3-sorting-in-java) | Foundation — Java's Arrays.sort() & Collections.sort(), stability concept |  
> | [**Merge Sort**](#8-merge-sort) | Divide & conquer, stable O(n log n), used in libraries |  
> | [**Quick Sort**](#14-quick-sort-algorithm) | Most asked sorting algo — Lomuto/Hoare partitions, tail call optimization |  
> | [**Counting Sort**](#24-counting-sort-algorithm) | Linear time sorting for limited range — subroutine for Radix Sort |  
> | [**Overview**](#27-overview-of-the-sorting-algorithm) | When to use which sorting algorithm — frequently asked in interviews |
>
> #### ⭐ Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**Bubble Sort**](#4-bubble-sort-algorithm) | Simple but rarely asked — understand concept, skip implementation details |  
> | [**Selection Sort**](#5-selection-sort-algorithm) | Basic idea for Heap Sort — low direct interview relevance |  
> | [**Insertion Sort**](#6-insertion-sort-algorithm) | Used in hybrid algorithms (TimSort, IntroSort) — know the idea |  
> | [**Heap Sort**](#23-heap-sort-algorithm) | Good to know but Heap problems are more common than Heap Sort itself |  
> | [**Cycle Sort**](#22-cycle-sort-algorithm) | Niche — useful for minimum swaps problems |  
> | [**Radix Sort**](#25-radix-sort-algorithm) | Extension of Counting Sort — know when to use |  
> | [**Bucket Sort**](#26-bucket-sort-algorithm) | Useful for uniformly distributed data — low direct interview frequency |
>
> 💡 **~40% of the theory is interview-relevant.** Focus on **Quick Sort**, **Merge Sort**, **Counting Sort**, and the **Overview** section. Your time is better spent on the **problem sections**.

---

<a id="1-table-of-contents"></a>
## 1. 📑 Table of Contents 💤

#### 📚 Theory
- [2. Sorting Algorithm Summary 🔥](#2-sorting-algorithm-summary)
- [3. Sorting in Java 🔥🔥](#3-sorting-in-java)
- [4. Bubble Sort Algorithm 💤](#4-bubble-sort-algorithm)
- [5. Selection Sort Algorithm 💤](#5-selection-sort-algorithm)
- [6. Insertion Sort Algorithm ⚡](#6-insertion-sort-algorithm)
- [8. Merge Sort 🔥🔥](#8-merge-sort)
    - [a. Merge Function of Merge Sort](#a-merge-function-of-merge-sort)
    - [b. Merge Sort Algorithm](#b-merge-sort-algorithm)
- [13. Partition of a Given Array 🔥🔥](#13-partition-of-a-given-array)
    - [Naive Partition](#naive-partition)
    - [Lomuto Partition Algorithm](#lomuto-partition-algorithm)
    - [Hoare Partition Algorithm](#hoare-partition-algorithm)
- [14. Quick Sort Algorithm 🔥🔥](#14-quick-sort-algorithm)
    - [a. Quick Sort Using Lomuto Partition](#a-quick-sort-using-lomuto-partition)
    - [b. Quick Sort Using Hoare Partition](#b-quick-sort-using-hoare-partition)
    - [c. Using Random Index for Pivot](#c-using-random-index-for-pivot)
    - [d. Tail Call Elimination in Quick Sort and Optimized Code for Quick Sort](#d-tail-call-elimination-in-quick-sort-and-optimized-code-for-quick-sort)
- [22. Cycle Sort Algorithm ⚡](#22-cycle-sort-algorithm)
- [23. Heap Sort Algorithm ⚡](#23-heap-sort-algorithm)
- [24. Counting Sort Algorithm 🔥](#24-counting-sort-algorithm)
- [25. Radix Sort Algorithm ⚡](#25-radix-sort-algorithm)
- [26. Bucket Sort Algorithm ⚡](#26-bucket-sort-algorithm)
- [27. Overview — Which Sort When? 🔥](#27-overview-of-the-sorting-algorithm) 🎯 *decision cheat-sheet — read last, use first*

#### 🟡 Basic Problems
- [7. Merge Two Sorted Arrays 🔥](#7-merge-two-sorted-arrays)
    - [a. Merge Two Sorted Arrays (With Extra Space) ⚡](#a-merge-two-sorted-arrays-with-extra-space)
    - [b. LeetCode 88 - Merge Sorted Array 🔥](#b-leetcode-88---merge-sorted-array)
    - [c. GFG - Merge Without Extra Space ⚡](#c-gfg---merge-without-extra-space)
- [9. Intersection of Two Sorted Arrays ⚡](#9-intersection-of-two-sorted-arrays)
- [10. Common in 3 Sorted Arrays 💤](#10-common-in-3-sorted-arrays)
- [11. Union of Two-Sorted Arrays ⚡](#11-union-of-two-sorted-arrays)
- [16. Chocolate Distribution Problem ⚡](#16-chocolate-distribution-problem)
- [17. Sort an Array with Two Types 🔥](#17-sort-an-array-with-two-types)
- [19. Minimum Difference in an Array ⚡](#19-minimum-difference-in-an-array)

#### 🔴 Advanced Problems
- [12. Count Inversions in an Array 🔥🔥](#12-count-inversions-in-an-array)
    - [a. Reverse Pairs (LC 493) 🔥🔥](#a-reverse-pairs-lc-493)
    - [b. Count of Smaller Numbers After Self (LC 315) 🔥🔥](#b-count-of-smaller-numbers-after-self-lc-315)
- [15. Quick Select Algorithm (Kth Smallest in the Array) 🔥🔥](#15-quick-select-algorithm-kth-smallest-in-the-array)
- [18. Dutch National Flag Algorithm (Sort an Array with Three Types) 🔥🔥](#18-dutch-national-flag-algorithm-sort-an-array-with-three-types)
- [20. Merge Overlapping Intervals 🔥🔥](#20-merge-overlapping-intervals)
- [21. Meeting Maximum Guests 🔥](#21-meeting-maximum-guests)

#### 📊 Reference

---

<a id="2-sorting-algorithm-summary"></a>
## 2. Sorting Algorithm Summary 🔥

| Algorithm | Best Time | Average Time | Worst Time | Space | Stable | Core Logic (The "How") | Example |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| [**Bubble Sort**](#4-bubble-sort-algorithm) | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Yes | Repeatedly swap adjacent elements that are out of order until the largest "bubbles up" to the end. | ![Bubble Sort](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2F754ng571t8qjm6net5k8.png) |
| [**Selection Sort**](#5-selection-sort-algorithm) | $O(n^2)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | No | Repeatedly find the minimum element from the unsorted part and swap it with the first unsorted element. | ![Selection Sort](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*5WXRN62ddiM_Gcf4GDdCZg.gif) |
| [**Insertion Sort**](#6-insertion-sort-algorithm) | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Yes | Virtually split the array into sorted/unsorted parts; pick an element and "insert" it at its correct spot in the sorted part. | ![Insertion Sort](https://miro.medium.com/v2/resize:fit:600/format:webp/1*bmfRxyIQZEK0Iu5T6YV1sw.gif) |
| [**Merge Sort**](#8-merge-sort) | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ | Yes | Recursively divide the array into halves, sort them, and merge the sorted halves back together (Divide & Conquer). | ![Merge Sort](https://upload.wikimedia.org/wikipedia/commons/c/cc/Merge-sort-example-300px.gif) |

> 💡 **Note:** Bubble Sort and Insertion Sort can achieve $O(n)$ best-case time when the array is already sorted. Selection sort always performs $O(n^2)$ comparisons regardless of the input state.

---

<a id="3-sorting-in-java"></a>
## 3. Sorting in Java 🔥🔥

Java contains the pre-defined sort() method in the following two classes:

- **`Arrays.sort()`**: It can be used for both arrays of primitives and objects.
- **`Collections.sort(List<T> list)` & `Collections.sort(List<T> list, Comparator<? super T> c)`**: It can be used for lists (ArrayList, LinkedList, etc).

**🔑 Stability in Sorting**

Consider a list of students, each with a branch code and a student:- `{CS, 101}, {ECE, 102}, {CS, 104}, {CS, 105}, {ECE, 107}.`  
After performing a stable sort based on the branch code, the list would be:- `{CS, 101}, {CS, 104}, {CS, 105}, {ECE, 102}, {ECE, 107}.`

Stable sorting according to branch means it sorts based on branch, but when two students have the same branch, stable sorting maintains their insertion order. Stable sorting maintains the relative order of records with equal keys. In this example, students within the same branch retain their original insertion order.

**💡 Key Point:** Stable sorting is not necessary for primitive arrays. Consequently, Java utilizes the **Dual-Pivot Quicksort algorithm for sorting primitives**. However, stable sorting is essential **for objects** , where Java employs a **MergeSort adaptation of Timsort** to ensure stability.

**📊 Examples:**
- **Stable Sorting Algorithms:** Bubble Sort, Insertion Sort, Merge Sort, etc.
- **Unstable Sorting Algorithms:** Selection Sort, Quick Sort, Heap Sort, etc.

<img src="img/stable_vs_unstable_sort.png" alt="Stable vs unstable sort of student records by branch: stable keeps CS #1,#3,#4 and ECE #2,#5 in input order" width="700">

**Arrays.sort() Example**

```java
import java.util.Arrays;
public class Test {
    public static void main(String[] args) {
        int[] arr = { 50, 25, 30, 55, 15 };
        char[] charArr = { 'p', 'r', 'o', 'g', 'r', 'a', 'm' };
        Arrays.sort(arr);
        Arrays.sort(charArr);
        System.out.println(Arrays.toString(arr));
        System.out.println(Arrays.toString(charArr));
    }
}
```

**Output:**

```
[15, 25, 30, 50, 55]
[a, g, m, o, p, r, r]
```

**📝 Note:** `Arrays.sort()` for primitive types doesn't offer a custom comparator, therefore we can sort them only in ascending order by default. Java does not provide a direct method to sort primitive arrays in descending order. However, we can achieve this by sorting in ascending order and then reversing the array.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 50, 25, 30, 55, 15 };
        Arrays.sort(arr);
        // reverse the array
        for (int i = 0; i < arr.length / 2; i++) {
            int temp = arr[i];
            arr[i] = arr[arr.length - 1 - i];
            arr[arr.length - 1 - i] = temp;
        }
        System.out.println(Arrays.toString(arr));
    }
}
```

If it is an array/list of wrapper classes then we can use the predefined `Collections.reverseOrder()` method along with the `Arrays.sort()` method to sort in descending order.

```java
import java.util.Arrays;
import java.util.Collections;

public class Test {
    public static void main(String[] args) {
        Integer[] arr = { 50, 25, 30, 55, 15 };
        Arrays.sort(arr, Collections.reverseOrder());
        System.out.println(Arrays.toString(arr));
    }
}
```

Arrays.sort() has one more version where we can sort sub-array of an array: `Arrays.sort(array, int fromIndexInclusive, int toIndexExclusive)`. The start index is inclusive, and the end index is exclusive.

```java
import java.util.Arrays;

int[] arr = { 50, 25, 30, 55, 15 };
Arrays.sort(arr, 1, 5); 
System.out.println(Arrays.toString(arr)); // [50, 15, 25, 30, 55]
```

For objects we can pass Comparator, hence we can provide a custom way of sorting.

**Write a program to sort an array of Integers so that all even numbers appear first, and then all odd numbers appear.**

**🎯 Problem:** [LeetCode 905 - Sort Array By Parity](https://leetcode.com/problems/sort-array-by-parity/description/) 🔥

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        Integer[] arr = { 50, 25, 30, 55, 15 };
        Arrays.sort(arr, (a, b) -> a % 2 - b % 2);
        System.out.println(Arrays.toString(arr)); // [50, 30, 25, 55, 15]
    }
}
```

**Comparator Logic:**

- If both integers are even or both are odd, the comparator returns 0 (no change in order).
- If a is even and b is odd, a % 2 – b % 2 results in a negative number, and a will be placed before b.
- If a is odd and b is even, a % 2 – b % 2 results in a positive number, and a will be placed after b.

<details>
<summary><b>🤔 Doubt: Explain <code>Arrays.sort(arr, (a, b) -> a % 2 - b % 2)</code></b></summary>

It sorts an `Integer[]` so **all even numbers come before all odd numbers**. It does *not* fully sort — it only partitions by parity.

```java
Integer[] arr = {5, 2, 7, 4, 1, 8};
Arrays.sort(arr, (a, b) -> a % 2 - b % 2);
// → [2, 4, 8, 5, 7, 1]   (evens first, odds after)
```

**How the comparator works** — a `Comparator` returns: **negative** → `a` before `b`, **zero** → keep order (equal), **positive** → `a` after `b`. For non-negative ints, `a % 2` is `0` (even) or `1` (odd):

| `a` | `b` | `a%2 - b%2` | Result |
|---|---|---|---|
| even | odd | `0 - 1 = -1` | a before b ✅ |
| odd | even | `1 - 0 = +1` | a after b ✅ |
| even | even | `0` | equal — order preserved |
| odd | odd | `0` | equal — order preserved |

Evens get pushed left, odds right. Within each group original order is kept because `Arrays.sort` on objects is **stable** (TimSort).

**Three interview gotchas:**

1. **Only works on `Integer[]`, not `int[]`.** A `Comparator` needs objects — `Arrays.sort(int[], comparator)` doesn't compile.
2. **The subtraction trick is a bug magnet.** Safe here (values are `0`/`1`), but the general `(a, b) -> a - b` **overflows** for large/negative ints (e.g. `Integer.MAX_VALUE - (-5)` wraps negative → wrong order). Robust habit: `Integer.compare(a % 2, b % 2)`.
3. **Negatives break the parity logic.** In Java `-3 % 2 == -1` (not `1`), so an odd negative would sort *before* evens. Fine for non-negative input, but the assumption is invisible.

It's `O(n log n)`; the two-pointer version below is `O(n)`. Use the comparator only when you also need within-group order.

---

</details>
<br/>

However, the LeetCode problem [905](https://leetcode.com/problems/sort-array-by-parity/description/) uses primitives and we can't use comparators with primitives. We have boxed and unboxed which increases the ⚡**Time Complexity:** unnecessarily. In that case, using a two-pointer approach is better and can be solved as [moving all zeros to the end](04_Arrays.md#7-move-all-zeros-to-the-end).

**Algorithm (Two-Pointer):**
1. 👣 **Initialize** two pointers: `i` at the start (index 0) and `j` at the end (`nums.length - 1`).
2. 🔄 **Skip correctly placed elements**: 
   - Move `i` forward while `nums[i]` is even.
   - Move `j` backward while `nums[j]` is odd.
3. 🔁 **Swap misplaced pair**: If `i < j`, swap `nums[i]` and `nums[j]`, then move both pointers further (`i++`, `j--`).
4. 🏁 **Repeat** until `i` and `j` cross.

```java
// Two-pointer approach (fewer swaps, optimal)
class Solution {
    public int[] sortArrayByParity(int[] nums) {
        int i = 0, j = nums.length - 1;
        while (i < j) {
            while (i < j && nums[i] % 2 == 0) i++;
            while (i < j && nums[j] % 2 == 1) j--;
            if (i < j) {
                int temp = nums[i];
                nums[i] = nums[j];
                nums[j] = temp;
                
                // Move pointers
                i++;
                j--;
            }
        }
        return nums;
    }
}
```

**📝 Note:** If **stability is required** (i.e., preserving the relative order of even elements among themselves), use the following single-pointer approach instead:

**Algorithm (Single-Pointer):**
1. 📍 **Maintain** an `evenIdx` pointer starting at 0 to track where the next even element should be placed.
2. 🔄 **Iterate** through the array with pointer `i`.
3. 🎯 **When an even element is found** at `nums[i]`:
   - If `i` is not already at `evenIdx`, swap `nums[i]` with `nums[evenIdx]`.
   - 🆙 **Increment** the `evenIdx` pointer.
4. 🏁 **Continue** until the end of the array.

```java
// Single-pointer approach (stable partition — preserves relative order of even elements)
class Solution {
    public int[] sortArrayByParity(int[] nums) {
        int evenIdx = 0;
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] % 2 == 0) {
                if (evenIdx != i) {
                    int temp = nums[evenIdx];
                    nums[evenIdx] = nums[i];
                    nums[i] = temp;
                }
                evenIdx++;
            }
        }
        return nums;
    }
}
```

#### 🔍 Dry Run — Single-Pointer Approach
**Input:** `nums = [3, 1, 2, 4]`

| Step | `i` | `nums[i]` | Parity | `evenIdx` | Action (swap) | Array State |
|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| Initial | - | - | - | 0 | - | `[3, 1, 2, 4]` |
| 1 | 0 | 3 | Odd ❌️ | 0 | Skip | `[3, 1, 2, 4]` |
| 2 | 1 | 1 | Odd ❌️ | 0 | Skip | `[3, 1, 2, 4]` |
| 3 | 2 | 2 | **Even** ✅ | 0 | `swap(nums[0], nums[2])` | `[2, 1, 3, 4]`, then `evenIdx++` (1) |
| 4 | 3 | 4 | **Even** ✅ | 1 | `swap(nums[1], nums[3])` | `[2, 4, 3, 1]`, then `evenIdx++` (2) |

**Result:** `[2, 4, 3, 1]` (Even numbers `2, 4` moved to front while maintaining their original relative order)

> ⚠️ **Same caveat applies:** The two-pointer approach does **not** preserve relative order of non-zero elements. The typical "move zeros" solution in `04_Arrays.md` uses the single-pointer approach which is stable (non-zeros stay in their original relative order). For [LeetCode 283 - Move Zeroes](https://leetcode.com/problems/move-zeroes/description/), stability is expected, so the single-pointer is the right choice there.

**Collections.sort()**

`Collections.sort()` is used to sort the list. All the collection classes only work with objects but not with the primitives. To work with primitives, we must use wrapper classes.

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>();
        list.add(100);
        list.add(9);
        list.add(20);
        list.add(18);

        Collections.sort(list);
        System.out.println(list); // [9, 18, 20, 100]

        // to sort in descending order
        Collections.sort(list, Collections.reverseOrder());
        // list.sort(Collections.reverseOrder());
        System.out.println(list); // [100, 20, 18, 9]
    }
}
```

Like an array, we can’t sort sublists. The collections class does not contain a method to sort sublists.

---

<a id="4-bubble-sort-algorithm"></a>
## 4. Bubble Sort Algorithm 💤

**🎯 Problem:** [GeeksforGeeks - Bubble Sort](https://www.geeksforgeeks.org/problems/bubble-sort/1) 💤

Bubble Sort is one of the simplest and most intuitive sorting algorithms. It works by repeatedly swapping adjacent elements if they are in the wrong order. The process continues until no swaps are needed, indicating that the array is sorted.

**🔄 Process:** We perform n passes. In the 1st pass, we move the largest element to the end, in the 2nd pass we move the 2nd largest element at the end-1 index, and so on.

![Bubble Sort](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2F754ng571t8qjm6net5k8.png)

```java
BubbleSort(A){
    for i = 0 to n - 1 {
        for j = 0 to n - i - 1{
            if A[j] > A[j + 1] {
                swap(A[j], A[j + 1]);
            }
        }
    }
}
```

Steps:

- Compare each pair of adjacent elements.
- Swap them if they are in the wrong order.
- Repeat the process for each pair of adjacent elements, "bubbling" the largest unsorted element to its correct position.
- Continue the passes through the list until no swaps are required.

There will be a total of n-1 passes.

```java
import java.util.Arrays;
public class Test {
    public static void main(String[] args) {
        int[] arr = { 10, 8, 20, 5 };
        bubbleSort(arr);
        System.out.println(Arrays.toString(arr));
    }

    private static void bubbleSort(int[] arr) {
        for (int i = 0; i < arr.length - 1; i++) {
            for (int j = 0; j < arr.length - 1; j++) {
                if (arr[j] > arr[j + 1]) {
                    swap(arr, j, j + 1);
                }
            }
        }
    }

    private static void swap(int[] arr, int j, int i) {
        int temp = arr[j];
        arr[j] = arr[i];
        arr[i] = temp;
    }
}
```

It can be optimized as follows:

- Instead of iterating till n-1 every time, **traverse only till n-1-i** because in ith iteration the last "i" elements are sorted.
- **Early Termination**: If no swaps are made during a pass (i.e., the array is already sorted), the `swapped` flag remains false and breaks the loop, thus avoiding unnecessary iterations.

```java
// optimized bubble sort
private static void bubbleSort(int[] arr) {
    for (int i = 0; i < arr.length - 1; i++) {
        boolean swapped = false;
        for (int j = 0; j < arr.length - 1 - i; j++) {
            if (arr[j] > arr[j + 1]) {
                swap(arr, j, j + 1);
                swapped = true;
            }
        }
        if (!swapped) {
            break;
        }
    }
}
```

⚡**Time Complexity:**
- **Best Case:** O(n) (when the array is already sorted)
- **Average and Worst Case:** O(n²) (due to nested loops)

**🔑 Properties:**
- **Stability:** Bubble sort is stable and in place (it doesn't use an extra array).

---

<a id="5-selection-sort-algorithm"></a>
## 5. Selection Sort Algorithm 💤

**🎯 Problem:** [GeeksforGeeks - Selection Sort](https://www.geeksforgeeks.org/problems/selection-sort/1)

Selection Sort is a simple, intuitive sorting algorithm. It works by repeatedly finding the minimum element from the unsorted part of the array and swapping it with the first unsorted element, thus growing the sorted portion of the array one element at a time.

**📊 Properties:**
- ⚡**Time Complexity:** O(n²) in all cases.
- **Memory Writes:** It uses less memory writes compared to Quick Sort, Merge Sort, Insertion Sort, etc. But Cycle Sort is optimal in terms of memory writes.
- **Relation to Heap Sort:** It provides the basic idea for Heap Sort. Heap Sort uses heap data structure to apply the selection sorting technique.
- **Stability:** It is not stable.
- **Space:** It is in place (doesn't use an extra array).

**🔄 Algorithm Visualization:**

![Selection Sort](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*5WXRN62ddiM_Gcf4GDdCZg.gif)

First, let us see it through using another array. The idea is to create a new array. Find the smallest element, place it in the first index of the new array, and put INFINITE in that position of the original array. At last copy everything from the new array to the original array. Example:

At start: Array = {10, 5, 7, 20, 2, 18}; New Array = {0, 0, 0, 0, 0, 0}.

- In 1st iteration, min = 2. Array = `{10, 5, 7, 20, INF, 18}`, Array = `{2, 0, 0, 0, 0, 0}`
- In 2nd iteration, min = 5. Array = `{10, INF, 7, 20, INF, 18}`, Array = `{2, 5, 0, 0, 0, 0}`
- In 3rd iteration, min = 7. Array = `{10, INF, INF, 20, INF, 18}`, Array = `{2, 5, 7, 0, 0, 0}`
- In 4th iteration, min = 10. Array = `{INF, INF, INF, 20, INF, 18}`, Array = `{2, 5, 7, 10, 0, 0}`
- In 5th iteration, min = 18. Array = `{INF, INF, INF, 20, INF, INF}`, Array = `{2, 5, 7, 10, 18, 0}`
- In 5th iteration, min = 20. Array = `{INF, INF, INF, INF, INF, INF}`, Array = `{2, 5, 7, 10, 18, 20}`

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 10, 8, 20, 5 };
        selectionSort(arr);
        System.out.println(Arrays.toString(arr));
    }

    private static void selectionSort(int[] arr) {
        int[] temp = new int[arr.length];
        for (int i = 0; i < arr.length; i++) {
            int min_ind = 0;
            for (int j = 1; j < arr.length; j++) {
                if (arr[j] < arr[min_ind]) {
                    min_ind = j;
                }
            }
            temp[i] = arr[min_ind];
            arr[min_ind] = Integer.MAX_VALUE;
        }

        // copy array
        for (int i = 0; i < arr.length; i++) {
            arr[i] = temp[i];
        }
    }
}
```

In the above program, we have an extra array for better understanding purposes. However, as per the selection sort algorithm, it should be in-place. Steps:

- **Find the Minimum**: Traverse the unsorted portion of the array to find the smallest element.
- **Swap**: Swap the smallest element found with the first element of the unsorted portion.
- **Repeat**: Move the boundary between the sorted and unsorted portions of one element to the right, and repeat until the entire array is sorted.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 10, 8, 20, 5 };
        selectionSort(arr);
        System.out.println(Arrays.toString(arr));
    }

    private static void selectionSort(int[] arr) {
        for (int i = 0; i < arr.length - 1; i++) {
            int minIndex = i;
            for (int j = i + 1; j < arr.length; j++) {
                if (arr[j] < arr[minIndex]) {
                    minIndex = j;
                }
            }
            // swap
            if (minIndex != i) {
                int temp = arr[minIndex];
                arr[minIndex] = arr[i];
                arr[i] = temp;
            }
        }
    }
}
```

⚡**Time Complexity:** Best, Average, and Worst Case: O(n²) (because of the nested loops).

**🔑 Stability:** Selection sort is **not stable** because it may change the order when two objects have the same value.

---

<a id="6-insertion-sort-algorithm"></a>
## 6. Insertion Sort Algorithm ⚡

**🎯 Problem:** [GeeksforGeeks - Insertion Sort](https://www.geeksforgeeks.org/problems/insertion-sort/1) ⚡

Insertion Sort is a simple and efficient sorting algorithm that builds the final sorted array one element at a time. It's much like sorting playing cards in your hands.

**📊 Properties:**
- **Worst Case ⚡**Time Complexity:** O(n²), when the input array is reverse sorted.
- **Best Case ⚡**Time Complexity:** O(n), when the input array is already sorted.
- **Best Used:** In practice for small arrays (TimSort and IntraSort).
- **Stability & Space:** It is in place and stable.

**Steps:**

  1. **Start** : Begin with the first element. Consider it as sorted.
  2. **Insert** : Pick the next element and compare it with the elements in the sorted portion.
  3. **Shift** : Move all elements in the sorted portion that are greater than the picked element one position to the right.
  4. **Place** : Insert the picked element into its correct position.
  5. **Repeat:** Repeat steps 2-4 until all elements are sorted.

![Insertion Sort](https://miro.medium.com/v2/resize:fit:600/format:webp/1*bmfRxyIQZEK0Iu5T6YV1sw.gif)

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 10, 8, 20, 5 };
        insertionSort(arr);
        System.out.println(Arrays.toString(arr));
    }

    private static void insertionSort(int[] arr) {
        for (int i = 1; i < arr.length; i++) {
            int key = arr[i];
            int j = i - 1;
            while (j >= 0 && arr[j] > key) {
                arr[j + 1] = arr[j];
                j--;
            }
            arr[j + 1] = key;
        }
    }
}
```

The `arr[j] > key` ensures that the resultant array will be stable.

⚡**Time Complexity:**
- **Best Case:** O(n) (when the array is already sorted)
- **Average and Worst Case:** O(n²) (due to nested loops)

---

<a id="7-merge-two-sorted-arrays"></a>
## 7. Merge Two Sorted Arrays 🔥

<a id="a-merge-two-sorted-arrays-with-extra-space"></a>
### a. Merge Two Sorted Arrays (With Extra Space) ⚡

**📊 Examples:**
- **Array1 = {10, 15, 20}; Array2 = {5, 6, 6, 15}**  
  **Resultant Array = {5, 6, 6, 10, 15, 15, 20}**
- **Array1 = {1, 1, 2}; Array2 = {3}**  
  **Resultant Array = {1, 1, 2, 3}**

**🔄 Merging Process:**

```mermaid
flowchart LR
    A["Array1: [10, 15, 20]<br/>Array2: [5, 6, 6, 15]"] --> B["Compare 10 & 5<br/>Add 5"]
    B --> C["Compare 10 & 6<br/>Add 6"]
    C --> D["Compare 10 & 6<br/>Add 6"]
    D --> E["Compare 10 & 15<br/>Add 10"]
    E --> F["Compare 15 & 15<br/>Add 15"]
    F --> G["Add remaining<br/>15, 20"]
    G --> H["Result: [5, 6, 6, 10, 15, 15, 20]"]
    

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class A secondary
    class B,C,D,E,F warning
    class G neutral
    class H success
```

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr1 = { 10, 15, 20 };
        int[] arr2 = { 5, 6, 6, 15 };
        int[] resultantArr = mergeSortedArray(arr1, arr2);
        System.out.println(Arrays.toString(resultantArr));
    }

    private static int[] mergeSortedArray(int[] left, int[] right) {
        int n1 = left.length, n2 = right.length, i = 0, j = 0, k = 0;
        int[] temp = new int[n1 + n2];
        while (i < n1 && j < n2) {
            if (left[i] <= right[j]) {
                temp[k++] = left[i++];
            } else {
                temp[k++] = right[j++];
            }
        }
        while (i < n1) {
            temp[k++] = left[i++];
        }
        while (j < n2) {
            temp[k++] = right[j++];
        }
        return temp;
    }
}
```

⚡**Time Complexity:** O(m + n) where m and n are array lengths of given two sorted arrays.

---

<a id="b-leetcode-88---merge-sorted-array"></a>
### b. LeetCode 88 - Merge Sorted Array 🔥

Merge nums1 and nums2 into a single array sorted in non-decreasing order. The final sorted array should not be returned by the function, but instead be stored inside the array nums1. To accommodate this, nums1 has a length of m + n, where the first m elements denote the elements that should be merged, and the last n elements are set to 0 and should be ignored. nums2 has a length of n.

**🎯 Problem:** [LeetCode 88 - Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/description/) 🔥🔥 | [Solution](https://www.youtube.com/watch?v=C4oBXLr3zos)

**💡 Key Insight:** Merge from the end to avoid overwriting elements in nums1.

**Algorithm:**
1. Use three pointers: `i` at the end of `nums1`'s valid elements (`m-1`), `j` at the end of `nums2` (`n-1`), and `k` at the last position of `nums1` (`m+n-1`).
2. Compare elements from the ends of both arrays while `j >= 0`.
3. If `nums1[i]` is larger (and `i` is valid), place it at `k` and decrement `i`.
4. Otherwise, place `nums2[j]` at `k` and decrement `j`.
5. This efficiently merges both arrays in $O(m+n)$ time and $O(1)$ space.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr1 = { 10, 15, 20, 0, 0, 0, 0 };
        int[] arr2 = { 5, 6, 6, 15 };
        merge(arr1, 3, arr2, 4);
        System.out.println(Arrays.toString(arr1));
    }

    public static void merge(int[] nums1, int m, int[] nums2, int n) {
        int i = m - 1;     // Pointer for valid nums1
        int j = n - 1;     // Pointer for nums2
        int k = m + n - 1; // Destination pointer at the end

        while (j >= 0) {
            if (i >= 0 && nums1[i] > nums2[j]) {
                nums1[k--] = nums1[i--];
            } else {
                nums1[k--] = nums2[j--];
            }
        }
    }
}
```

---

<a id="c-gfg---merge-without-extra-space"></a>
### c. GFG - Merge Without Extra Space ⚡

This can be considered as the follow-up question on the LeetCode 88 - Merge Sorted Array (previous question).

Given two sorted arrays `a[]` and `b[]` of size `n` and `m` respectively, the task is to merge them in sorted order without using any extra space. Modify `a[]` so that it contains the first `n` elements and modify `b[]` so that it contains the last `m` elements.

**🎯 Problem:** [GeeksforGeeks - Merge two sorted arrays](https://www.geeksforgeeks.org/problems/merge-two-sorted-arrays-1587115620/1) ⚡  
**Relevance:** ⚡ Medium (pattern is useful; this exact problem-form is not a frequent ask)

**📊 Example:**
- **Input:** `a[] = [2, 4, 7, 10]`, `b[] = [2, 3]`
- **Output:** `a[] = [2, 2, 3, 4]`, `b[] = [7, 10]`
- **Explanation:** After merging the two non-decreasing arrays, we get `[2, 2, 3, 4, 7, 10]`.

> ⚠️ **Interview note:** Two approaches below. **Approach 1 (Swap + Sort) is the brute** — it works but its $O(n \log n + m \log m)$ time means interviewers will push you to optimize. **Approach 2 (Gap method) is the gold answer** and the *whole reason* this problem exists as a separate question from LC 88. If you only know Approach 1, you're prepared at brute level only.

#### Approach 1 — Swap + Sort (Brute, O(n log n + m log m))

**💡 Key Insight:** Swap elements between the end of the first array and the start of the second array if they are out of order, then sort both arrays individually.

**Algorithm:**
1. Initialize pointer `i` at the end of `a[]` (`n-1`) and `j` at the start of `b[]` (`0`).
2. While `i >= 0` and `j < m`:
   - If `a[i] > b[j]`, swap `a[i]` and `b[j]`.
   - Decrement `i`, increment `j`.
3. Finally, sort both arrays `a[]` and `b[]` to restore their individual sorted order.

```java
import java.util.Arrays;

class Solution {
    public void mergeWithoutExtraSpace(int[] a, int[] b) {
        int n = a.length;
        int m = b.length;
        int i = n - 1;
        int j = 0;

        // Step 1: Swap elements from the end of a and start of b
        while (i >= 0 && j < m) {
            if (a[i] > b[j]) {
                int temp = a[i];
                a[i] = b[j];
                b[j] = temp;
                i--;
                j++;
            } else {
                // Since arrays are sorted, if a[i] <= b[j], 
                // all elements further left in a will also be <= b[j]
                break;
            }
        }

        // Step 2: Sort both arrays individually
        Arrays.sort(a);
        Arrays.sort(b);
    }
}
```

⚡ **Time Complexity:** $O(\min(n, m) + n \log n + m \log m)$  
💾 **Space Complexity:** $O(1)$ (ignoring sorting recursion stack)

<details>
<summary><b>💡 Insight: Dry Run — Approach 1 (Swap + Sort)</b></summary>

**Algorithm in plain English:**
> Walk pointer `i` backward from end of `a`, pointer `j` forward from start of `b`. Each step, if `a[i] > b[j]` they're in the wrong "half" — swap them. Stop when `a[i] ≤ b[j]` (everything left of `i` in `a` is already smaller than everything right of `j` in `b`). Then sort each half independently.

**Example:** `a = [2, 4, 7, 10]`, `b = [2, 3]` → expected `a=[2,2,3,4]`, `b=[7,10]`

**Initial:** `n=4`, `m=2`, `i = n-1 = 3`, `j = 0`

| Step | `i` | `j` | `a[i]` | `b[j]` | Compare | Action | `a` after | `b` after |
|:---:|:---:|:---:|:---:|:---:|:---:|:---|:---|:---|
| start | 3 | 0 | 10 | 2 | `10 > 2` ✓ | swap, `i--`, `j++` | `[2,4,7,**2**]` | `[**10**,3]` |
| 1 | 2 | 1 | 7 | 3 | `7 > 3` ✓ | swap, `i--`, `j++` | `[2,4,**3**,2]` | `[10,**7**]` |
| 2 | 1 | 2 | — | — | `j < m` fails (j=2, m=2) | exit loop | `[2,4,3,2]` | `[10,7]` |

**After swap phase:** `a = [2, 4, 3, 2]`, `b = [10, 7]`

🔑 **Invariant check:** every element in `a` (2, 4, 3, 2) is ≤ every element in `b` (10, 7). ✓ The two halves are correctly partitioned but each is now unsorted.

**Sort step:**
- `Arrays.sort(a)` → `a = [2, 2, 3, 4]`
- `Arrays.sort(b)` → `b = [7, 10]`

**Final:** `a = [2, 2, 3, 4]`, `b = [7, 10]` ✓

**Why the early `break` is safe**

When the loop hits `a[i] ≤ b[j]`:
- `a` is originally sorted ascending → everything **left of `i`** in `a` is `≤ a[i] ≤ b[j]`.
- `b` is originally sorted ascending → everything **right of `j`** in `b` is `≥ b[j] ≥ a[i]`.
- The swaps that already happened pushed the "big from a" into `b[0..j-1]` and "small from b" into `a[i+1..n-1]`.
- So at the break point, the partition `a ≤ b` is already complete — no more swaps needed.

That's the reason for the `else { break; }` instead of a plain `continue` with `i--, j++`.

**Takeaway:** the swap phase is just a **partitioner** — it doesn't sort, it just guarantees `max(a) ≤ min(b)`. The actual sorting is delegated to `Arrays.sort`. That's also why this is "brute" — the optimal Gap method (Approach 2) sorts as it partitions in a single shell-sort-style pass and avoids the explicit `Arrays.sort` calls.

---

</details>
<br/>

#### Approach 2 — Gap Method (Optimal, O((n+m) log(n+m))) ⭐

**💡 Key Insight:** Treat the two arrays as one virtual array of length `n+m`. Inspired by **Shell Sort**: pick a `gap`, compare element pairs that are `gap` apart, swap if out of order. Halve the gap each pass. When `gap = 1` finishes, the whole virtual array is sorted.

**Why it works:** Each pass partially sorts elements across the boundary between `a[]` and `b[]`. By the time `gap = 1`, every adjacent pair (including the boundary pair `a[n-1]` vs `b[0]`) has been compared, leaving both arrays individually sorted and correctly partitioned.

**Algorithm:**
1. Start with `gap = ⌈(n + m) / 2⌉`.
2. For each gap, run two pointers `i = 0`, `j = i + gap`:
   - If `j < total`, compare the element at virtual index `i` with the element at virtual index `j`. Swap if out of order.
   - Virtual index → real array: if `idx < n` → `a[idx]`, else → `b[idx - n]`.
3. After the pass, set `gap = ⌈gap / 2⌉`. Stop **after** the pass where `gap == 1` runs.

**Gap progression for n+m = 7:** `4 → 2 → 1 → stop`.

**🧩 Memorize trick:** Stop juggling 3 separate `if/else if/else` branches. Treat the two arrays as **one virtual array** of length `n+m` — for any virtual index `idx`, the element is `a[idx]` if `idx < n`, else `b[idx - n]`. Read both ends with that one rule, compare, and write back with the same rule. One method, no helpers, no state.

```java
class Solution {
    public void mergeWithoutExtraSpace(int[] a, int[] b) {
        int n = a.length, len = n + b.length;
        int gap = (len + 1) / 2;       // ceil(len / 2)

        while (gap > 0) {
            for (int i = 0, j = gap; j < len; i++, j++) {
                int vi = (i < n) ? a[i] : b[i - n];   // read virtual i
                int vj = (j < n) ? a[j] : b[j - n];   // read virtual j
                if (vi > vj) {                        // swap if out of order
                    if (i < n) a[i] = vj; else b[i - n] = vj;
                    if (j < n) a[j] = vi; else b[j - n] = vi;
                }
            }
            if (gap == 1) break;       // gap=1 pass just ran — done
            gap = (gap + 1) / 2;       // ceil division
        }
    }
}
```

**🧠 How to recall this in an interview** (5-line mental skeleton):
1. `len = n + m`, `gap = ⌈len / 2⌉`.
2. Loop while `gap > 0`: two pointers `i = 0`, `j = gap`, advance both till `j == len`.
3. **One rule for everything:** `idx < n` → use `a[idx]`, else use `b[idx - n]` — apply it for both reads and both writes.
4. Break after the `gap == 1` pass.
5. Next gap = `⌈gap / 2⌉`.

⚡ **Time Complexity:** $O((n + m) \log(n + m))$ — $\log(n+m)$ gap reductions, each pass is $O(n+m)$.  
💾 **Space Complexity:** $O(1)$ — truly in-place, no auxiliary array, no recursion.

<details>
<summary><b>🧪 Dry Run: a = [1, 5, 9, 10], b = [2, 3, 8]</b></summary>

**Setup:** `n = 4`, `m = 3`, `len = 7`, initial `gap = ⌈7/2⌉ = 4`.

**Virtual view of the combined array:**
```
Virtual idx:  0  1  2  3  | 4  5  6
Value     :   1  5  9  10 | 2  3  8
              └──── a ────┘ └─ b ──┘
```

**Pass 1 — gap = 4** (compares element at `i` with element 4 positions ahead)

| i | j | vi (read i) | vj (read j) | Compare | After swap                          |
|---|---|-------------|-------------|---------|-------------------------------------|
| 0 | 4 | a[0]=1      | b[0]=2      | 1 < 2 → skip | a=[1,5,9,10], b=[2,3,8]       |
| 1 | 5 | a[1]=5      | b[1]=3      | 5 > 3 → **swap** | a=[1,**3**,9,10], b=[2,**5**,8] |
| 2 | 6 | a[2]=9      | b[2]=8      | 9 > 8 → **swap** | a=[1,3,**8**,10], b=[2,5,**9**] |
| 3 | 7 | —           | —           | j == len → stop pass | |

State after gap=4 → **a = [1, 3, 8, 10], b = [2, 5, 9]**
Next gap = `⌈4/2⌉ = 2`.

**Pass 2 — gap = 2**

| i | j | vi (read i) | vj (read j) | Compare | After swap                              |
|---|---|-------------|-------------|---------|-----------------------------------------|
| 0 | 2 | a[0]=1      | a[2]=8      | 1 < 8 → skip | — |
| 1 | 3 | a[1]=3      | a[3]=10     | 3 < 10 → skip | — |
| 2 | 4 | a[2]=8      | b[0]=2      | 8 > 2 → **swap** | a=[1,3,**2**,10], b=[**8**,5,9] |
| 3 | 5 | a[3]=10     | b[1]=5      | 10 > 5 → **swap** | a=[1,3,2,**5**], b=[8,**10**,9] |
| 4 | 6 | b[0]=8      | b[2]=9      | 8 < 9 → skip | — |
| 5 | 7 | —           | —           | j == len → stop pass | |

State after gap=2 → **a = [1, 3, 2, 5], b = [8, 10, 9]**
Next gap = `⌈2/2⌉ = 1`.

**Pass 3 — gap = 1** (adjacent comparisons across the boundary too)

| i | j | vi (read i) | vj (read j) | Compare | After swap                  |
|---|---|-------------|-------------|---------|-----------------------------|
| 0 | 1 | a[0]=1      | a[1]=3      | 1 < 3 → skip | — |
| 1 | 2 | a[1]=3      | a[2]=2      | 3 > 2 → **swap** | a=[1,**2**,**3**,5] |
| 2 | 3 | a[2]=3      | a[3]=5      | 3 < 5 → skip | — |
| 3 | 4 | a[3]=5      | b[0]=8      | 5 < 8 → skip ← *boundary check* |
| 4 | 5 | b[0]=8      | b[1]=10     | 8 < 10 → skip | — |
| 5 | 6 | b[1]=10     | b[2]=9      | 10 > 9 → **swap** | b=[8,**9**,**10**] |

`gap == 1` → **break**.

**Final result:** `a = [1, 2, 3, 5]`, `b = [8, 9, 10]` ✅ both sorted, boundary respected.

**What to notice:**
- The boundary pair `a[n-1] ↔ b[0]` only gets compared in the final `gap = 1` pass (row `i=3, j=4`) — that's why you must *run* the gap-1 pass and break *after*, not before.
- Earlier large-gap passes do most of the heavy lifting (e.g. moving `9` and `10` from `a` to `b` happened across passes 1 and 2 with very few comparisons).

---

</details>
<br/>

<details>
<summary><b>💡 Insight: Why ceil for the gap?</b></summary>

If you use floor division (`gap / 2`) starting from an odd total, the first gap can skip the middle element pair. Example: `total = 5`, floor start gap = `2 → 1` — but ceil gives `3 → 2 → 1`, which covers more pairs correctly. The ceil version is the standard interview-safe form.

Also: the loop must **run** the `gap = 1` pass and **then** stop — don't break before the gap-1 pass executes, or the final boundary pair never gets compared.

---

</details>
<br/>

---

<a id="8-merge-sort"></a>
## 8. Merge Sort 🔥🔥

<a id="a-merge-function-of-merge-sort"></a>
### a. Merge Function of Merge Sort

For an array, low, mid, and high indexes are given. Elements from low to mid are sorted, and (mid + 1) to high are sorted. Sort the sub-array between low to high.

**Example:**

- Array = {10, 15, 20, 11, 30}; low = 0, mid = 2, high = 4. Elements from index 0 to 2 are sorted and elements from index (2 + 1) to 4 are sorted. Sort the sub-array between low to high. Expected array = {10, 11, 15, 20, 30}.
- Array = {5, 8, 12, 14, 7}; low = 0, mid = 3, high = 4.  
  Sorted Array = {5, 7, 8, 12, 14}

Low and high indexes are not necessarily always 0 and n respectively. It could be anywhere between 0 to n as: 0 <= low <= mid < high <= n-1.

**Example:** Array: {5, 12, 3, 6, 18, 10, 15, 20}; low = 2, mid = 4, high = 7.

  * Elements from index 2 to 4 ({3, 6, 18}) are sorted.
  * Elements from index 5 to 7 ({10, 15, 20}) are sorted.
  * The task is to merge the subarray [3, 6, 18, 10, 15, 20] between low and high, resulting in {5, 12, 3, 6, 10, 15, 18, 20}.

Let us use the same technique we have used in the previous program. Create an array from index low to mid, and mid + 1 to high. Sort these two arrays and replace an element in the original array.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = {5, 12, 3, 6, 18, 10, 15, 20};
        int low = 2, mid = 4, high = 7;
        merge(arr, low, mid, high);
        System.out.println(Arrays.toString(arr));
        // Expected output: [5, 12, 3, 6, 10, 15, 18, 20]
    }

    public static void merge(int[] arr, int low, int mid, int high) {
        int n1 = mid - low + 1;
        int n2 = high - mid;

        int[] left = new int[n1];
        int[] right = new int[n2];

        for (int i = 0; i < n1; i++) {
            left[i] = arr[low + i];
        }
        for (int i = 0; i < n2; i++) {
            right[i] = arr[mid + 1 + i];
        }

        int i = 0, j = 0, k = low;
        while (i < n1 && j < n2) {
            if (left[i] <= right[j]) {
                arr[k++] = left[i++];
            } else {
                arr[k++] = right[j++];
            }
        }

        while (i < n1) {
            arr[k++] = left[i++];
        }

        while (j < n2) {
            arr[k++] = right[j++];
        }
    }
}
```

We are going to use this merge() method in the Merge sort algorithm.

- In Java for the lines, we can use built in methods for Array copy.:

```java
for (int i = 0; i < n1; i++) {
    left[i] = arr[low + i];
}
// can be replaced with
System.arraycopy(arr, low, left, 0, n1);

for (int i = 0; i < n2; i++) {
    right[i] = arr[mid + 1 + i];
}
// can be replaced with
System.arraycopy(arr, mid + 1, right, 0, n2);
```
The method `System.arraycopy()` is a built-in method in Java that copies elements from one array to another. It is more efficient than using a loop to copy elements, as it is implemented in native code and can take advantage of hardware optimizations. It is also type-safe, as it ensures that the source and destination arrays are of the same type. The method signature is as follows:

```java
public static void arraycopy(Object src, int srcPos, Object dest, int destPos, int length)
```

Where:
- `src` is the source array
- `srcPos` is the starting position in the source array
- `dest` is the destination array
- `destPos` is the starting position in the destination array
- `length` is the number of elements to copy

---

<a id="b-merge-sort-algorithm"></a>
### b. Merge Sort Algorithm

Merge Sort is a classic divide-and-conquer sorting algorithm. It's known for its efficiency and is particularly useful for large datasets. The algorithm works by dividing the array into smaller subarrays, sorting each subarray, and then merging them back together.

**🎯 Problem:** [LeetCode 912 - Sort an Array](https://leetcode.com/problems/sort-an-array/description/) 🔥🔥

**📊 Properties:**
- It uses Divide and Conquer technique (divide, conquer, and merge)
- It is a stable algorithm.
- ⚡**Time Complexity:** O(n log n) and **💾  Auxiliary Space:** O(n).
- It is well suited for linked lists, and works in O(1) **💾 Auxiliary Space:**.
- It is not an in-place algorithm, however, there are some variants (block merge sort) that are in place.
- It is used in external sorting.
- In general, for arrays, Quick sort outperforms the merge sort (but not for the list). However, merge sort is still used in many libraries. For example Java Arrays & Collections class uses both Quick sort and Merge sort based on input type.

![Merge Sort](https://upload.wikimedia.org/wikipedia/commons/c/cc/Merge-sort-example-300px.gif)

<img src="img/merge_sort_divide_conquer_tree.png" alt="Merge Sort — Divide & Conquer Tree for [38,27,43,3,9,82,10]" width="700"/>

**🔄 Steps:**
- **Divide**: Split the array into two halves until each subarray contains only one element.
- **Conquer**: Recursively sort each half.
- **Combine**: Merge the sorted halves to produce the sorted array.

⚡**Time Complexity:** Best, Average, and Worst Case: O(n log n)

**🔄 Divide and Conquer Visualization:**

**① Divide, levels 0 → 2 — halve until each part holds two elements:**

```mermaid
flowchart TD
    A["[5, 12, 3, 6, 18, 10, 15, 20]"] --> B["Divide"]
    B --> C["[5, 12, 3, 6]"]
    B --> D["[18, 10, 15, 20]"]
    C --> E["[5, 12]"]
    C --> F["[3, 6]"]
    D --> G["[18, 10]"]
    D --> H["[15, 20]"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    class A secondary
    class B warning
    class C,D,E,F,G,H neutral
```

**② Divide, final level — down to singletons, which are trivially sorted (the base case):**

```mermaid
flowchart TD
    E["[5, 12]"] --> I["[5] [12]"]
    F["[3, 6]"] --> J["[3] [6]"]
    G["[18, 10]"] --> K["[18] [10]"]
    H["[15, 20]"] --> L["[15] [20]"]

    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class E,F,G,H neutral
    class I,J,K,L success
```

**③ Merge, level 3 → 2 — pair up the singletons (note `[18] [10]` comes back as `[10, 18]`):**

```mermaid
flowchart TD
    I["[5] [12]"] --> M["Merge: [5, 12]"]
    J["[3] [6]"] --> N["Merge: [3, 6]"]
    K["[18] [10]"] --> O["Merge: [10, 18]"]
    L["[15] [20]"] --> P["Merge: [15, 20]"]

    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class I,J,K,L success
    class M,N,O,P warning
```

**④ Merge, level 2 → 0 — two sorted halves, then one final merge:**

```mermaid
flowchart TD
    M["Merge: [5, 12]"] --> Q["Merge: [3, 5, 6, 12]"]
    N["Merge: [3, 6]"] --> Q
    O["Merge: [10, 18]"] --> R["Merge: [10, 15, 18, 20]"]
    P["Merge: [15, 20]"] --> R
    Q --> S["Final: [3, 5, 6, 10, 12, 15, 18, 20]"]
    R --> S

    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class M,N,O,P,Q,R warning
    class S success
```

> Read ①→② downward (**divide** — no comparisons happen yet) and ③→④ upward (**conquer** — where all the work is). Each level merges O(n) elements and there are log n levels, hence **O(n log n)**. Node labels are reused across diagrams, so `[5, 12]` in ① is the same box as `[5, 12]` in ②.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 5, 12, 3, 6, 18, 10, 15, 20 };
        mergeSort(arr, 0, arr.length - 1);
        System.out.println(Arrays.toString(arr));
    }

    public static void mergeSort(int[] arr, int l, int r) {
        if (r > l) { // At least 2 elements should be there
            int m = l + (r - l) / 2;
            mergeSort(arr, l, m);
            mergeSort(arr, m + 1, r);
            merge(arr, l, m, r);
        }
    }

    // merge() method
}
```

---

<a id="9-intersection-of-two-sorted-arrays"></a>
## 9. Intersection of Two Sorted Arrays ⚡

Arrays may contain duplicate elements but the result should contain the unique elements.

**🎯 Problem:** [GeeksforGeeks - Intersection of Two Sorted Arrays](https://www.geeksforgeeks.org/problems/intersection-of-two-sorted-array-1587115620/1)

**📊 Examples:**
- **Array1 = {3, 5, 10, 10, 10, 15, 15, 20}; Array2 = {5, 10, 10, 15, 30}**  
  **Intersection = {5, 10, 15}**
- **Array1 = {1, 1, 3, 3, 3}, Array2 = {1, 1, 1, 1, 3, 5, 7}**  
  **Intersection = {1, 3}**

**🔄 Approach:**
Since both arrays are sorted, we can use the two-pointer technique to efficiently find the intersection:
1. To optimize, ensure the array with minimum length is processed as the primary array (`Array1`).
2. Initialize two pointers `i` and `j` at the start of both arrays.
3. Traverse both arrays simultaneously:
   - **Skip Duplicates:** If `Array1[i]` is identical to the previous element (`Array1[i] == Array1[i - 1]`), increment `i` and continue. This ensures the output contains only unique elements.
   - If `Array1[i] > Array2[j]`, increment `j`.
   - If `Array1[i] < Array2[j]`, increment `i`.
   - If they are equal (`Array1[i] == Array2[j]`), add the element to the result and increment both `i` and `j`.

```java
import java.util.ArrayList;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        int[] arr1 = { 3, 5, 10, 10, 10, 15, 15, 20 };
        int[] arr2 = { 5, 10, 10, 15, 30 };
        List<Integer> intersection = intersection(arr1, arr2);
        System.out.println(intersection);
    }

    // consider a.length <= b.length
    // process array having minimum length
    private static List<Integer> intersection(int[] a, int[] b) {
        if (a.length > b.length) {
            return intersection(b, a); // [10, 10, 15]
        }

        List<Integer> result = new ArrayList<>();
        int n1 = a.length, n2 = b.length;
        int i = 0, j = 0;
        while (i < n1 && j < n2) {
            // Skips Duplicates
            if (i > 0 && a[i] == a[i - 1]) {
                i++;
                continue;
            }
            if (a[i] > b[j]) {
                j++;
            } else if (a[i] < b[j]) {
                i++;
            } else {
                result.add(a[i]);
                i++;
                j++;
            }
        }
        return result;
    }
}
```

⚡**Time Complexity:** O(m + n) because the pointers i and j traverse through both arrays linearly, each potentially up to their full lengths.    
**💾  Auxiliary Space:** O(1) (If we ignore storing the result). 

Also see: [Intersection of two unsorted array](07_Hashing.md#17-intersection-of-two-array)

---

<a id="10-common-in-3-sorted-arrays"></a>
## 10. Common in 3 Sorted Arrays 💤

You are given three arrays sorted in increasing order. Find the elements that are common in all three arrays. If there are no such elements return an empty array. The resultant array should contain unique elements.

**🎯 Problem:** [Naukri 1113130 - Common Elements in Three Sorted Arrays](https://www.naukri.com/code360/problems/common-elements-in-three-sorted-arrays_1113130)

**📊 Example:**
- **arr1 = [1, 5, 10, 20, 40, 80], arr2 = [6, 7, 20, 80, 100], arr3 = [3, 4, 15, 20, 30, 70, 80, 120]**  
  **Output: [20, 80]**

```java
import java.util.ArrayList;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        List<Integer> a1 = List.of(1, 5, 10, 20, 40, 80);
        List<Integer> a2 = List.of(6, 7, 20, 80, 100);
        List<Integer> a3 = List.of(3, 4, 15, 20, 30, 70, 80, 120);
        List<Integer> common = commonElements(a1, a2, a3);
        System.out.println(common);
    }

    public static List<Integer> commonElements(List<Integer> a1, 
            List<Integer> a2, List<Integer> a3) {
        List<Integer> common = new ArrayList<>();
        int i = 0, j = 0, k = 0, n1 = a1.size(), n2 = a2.size(), n3 = a3.size();

        while (i < n1 && j < n2 && k < n3) {
            int val1 = a1.get(i);
            int val2 = a2.get(j);
            int val3 = a3.get(k);

            if (val1 == val2 && val1 == val3) {
                // to prevent adding duplicates
                if (common.isEmpty() || common.get(common.size() - 1) != val1) {
                    common.add(val1);
                }
                i++;
                j++;
                k++;

                // Skip duplicate elements
                while (i < n1 && a1.get(i - 1) == a1.get(i)) {
                    i++;
                }
                while (j < n2 && a2.get(j - 1) == a2.get(j)) {
                    j++;
                }
                while (k < n3 && a3.get(k - 1) == a3.get(k)) {
                    k++;
                }
            } else if (val1 < val2) {
                i++;
            } else if (val2 < val3) {
                j++;
            } else {
                k++;
            }
        }
        return common;
    }
}
```

---

<a id="11-union-of-two-sorted-arrays"></a>
## 11. Union of Two-Sorted Arrays ⚡

Arrays may contain duplicate elements but the result should contain the unique elements. The resultant array should be sorted.

**🎯 Problem:** [GeeksforGeeks - Union of Two Sorted Arrays](https://www.geeksforgeeks.org/problems/union-of-two-sorted-arrays-1587115621/1) 🔥

**📊 Examples:**
- **Array1 = {3, 5, 8}; Array2 = {2, 8, 9, 10, 15}**  
  **Union = {2, 3, 5, 8, 9, 10, 15}**
- **Array1 = {2, 3, 3, 3, 4, 4}, Array2 = {4, 4}**  
  **Union = {2, 3, 4}**

```java
import java.util.ArrayList;
import java.util.Arrays;

class Test {
    public static ArrayList<Integer> findUnion(int a[], int b[]) {
        int n1 = a.length, n2 = b.length, i = 0, j = 0;
        ArrayList<Integer> list = new ArrayList<>();

        while (i < n1 && j < n2) {
            // Skip duplicates in array a
            while (i > 0 && i < n1 && a[i] == a[i - 1]) {
                i++;
            }
            // Skip duplicates in array b
            while (j > 0 && j < n2 && b[j] == b[j - 1]) {
                j++;
            }

            if (i < n1 && j < n2) {
                if (a[i] < b[j]) {
                    list.add(a[i++]);
                } else if (a[i] > b[j]) {
                    list.add(b[j++]);
                } else {
                    list.add(a[i]);
                    i++;
                    j++;
                }
            }
        }

        while (i < n1) {
            if (i == 0 || a[i] != a[i - 1]) {
                list.add(a[i]);
            }
            i++;
        }

        while (j < n2) {
            if (j == 0 || b[j] != b[j - 1]) {
                list.add(b[j]);
            }
            j++;
        }

        return list;
    }

    public static void main(String[] args) {
        int[] a1 = {1, 2, 3, 4, 5};
        int[] b1 = {1, 2, 3, 6, 7};
        System.out.println(findUnion(a1, b1));

        int[] a2 = {2, 2, 3, 4, 5};
        int[] b2 = {1, 1, 2, 3, 4};
        System.out.println(findUnion(a2, b2));

        int[] a3 = {1, 1, 1, 1, 1};
        int[] b3 = {2, 2, 2, 2, 2};
        System.out.println(findUnion(a3, b3));
    }
}
```

⚡**Time Complexity:** O(m + n)    
**💾  Auxiliary Space:** O(1) (If we ignore storing the result).  

<details>
<summary><b>✨ Cleaner variant — dedup at the sink instead of at every pointer</b></summary>

The version above guards duplicates in **four** places: two `while` skip-loops inside the main
merge, plus an `i == 0 || a[i] != a[i-1]` check in each drain loop. That is the same idea
written out four times, and the `i < n1 && j < n2` re-check after the skip-loops exists only to
repair the bounds those loops can break.

Push the dedup down into the **one** place every element passes through — the `add` call — and
all four guards collapse into a single comparison against the last element already emitted. The
merge itself then only has to answer "which side is smaller", and the drain loops disappear
because `i == m` / `j == n` are handled as ordinary cases of the same loop.

```java
class Solution {
    public static ArrayList<Integer> findUnion(int a[], int b[]) {
        int i = 0, j = 0, m = a.length, n = b.length;
        ArrayList<Integer> res = new ArrayList<>();

        while (i < m || j < n) {
            if (i == m) {
                add(res, b[j]);
                j++;
            } else if (j == n) {
                add(res, a[i]);
                i++;
            } else {
                if (a[i] < b[j]) {
                    add(res, a[i]);
                    i++;
                } else if (a[i] > b[j]) {
                    add(res, b[j]);
                    j++;
                } else {
                    add(res, a[i]);
                    i++;
                    j++;
                }
            }
        }
        return res;
    }

    // Single dedup point: the output is sorted, so equal values are always adjacent.
    private static void add(ArrayList<Integer> out, int k) {
        if (out.isEmpty() || out.get(out.size() - 1).intValue() != k) {
            out.add(k);
        }
    }
}
```

Same O(m + n) / O(1) auxiliary. The loop condition is `||`, not `&&` — that is what lets one
array outlive the other without a separate drain phase.

> ⚠️ **The one line to get right:** `out.get(out.size() - 1).intValue() != k`.  
> `get()` returns an `Integer`, `k` is an `int`. Bare `!=` would also be correct here — mixing
> `Integer` with `int` triggers binary numeric promotion, which **unboxes** and compares values.
> `.intValue()` just makes that unboxing explicit so the line cannot be misread, and it stays
> correct if `k` is ever widened to `Integer`.
>
> **The rule worth memorising:** mixed `Integer`/`int` → `!=` compares **values** (safe). Both
> sides boxed → `!=` compares **references** (a bug) — it still passes for values ≤ 127 thanks
> to the `Integer` cache, then starts silently dropping duplicates above it. Constraints here go
> to 10⁶, well past the cache.
>
> Prefer `.intValue()` over `!out.get(...).equals(k)`: `equals` takes an `Object`, so passing an
> `int` **autoboxes on every call** — up to 10⁵ throwaway `Integer`s — to answer what one
> primitive compare already settles. Reach for `.equals` only when **both** sides are boxed.

---

</details>

Also see: [Union of two unsorted Array](07_Hashing.md#18-union-of-two-unsorted-array)

---

<a id="12-count-inversions-in-an-array"></a>
## 12. Count Inversions in an Array 🔥🔥

A pair (arr[i], arr[j]) forms an inversion when i < j and arr[i] > arr[j].

**🎯 Problem:** [GeeksforGeeks - Inversion of Array](https://www.geeksforgeeks.org/problems/inversion-of-array-1587115620/1) 🔥🔥

**📊 Examples:**
- **Array = {2, 4, 1, 3, 5}**  
  **Output:** 3 [as (4, 1), (4, 3), (2, 1)]
- **Array = {10, 20, 30, 40}**  
  **Output:** 0 [Elements are sorted in ascending order]
- **Array = {40, 30, 20, 10}**  
  **Output:** 6 [Total = 3 + 2 + 1 = 6]

If array is sorted in descending order then n th element will form total n – 1 inversions. Hence for array of length N, total inversion = (n-1) + (n-2) + (n-3) + … + 1 = (n * (n – 1) / 2).

**Naive Solution**

**Algorithm:**
1. Consider every pair (i, j) where j > i.
2. If `arr[i] > arr[j]`, it forms an inversion -- increment the count.
3. Return the total count.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 2, 4, 1, 3, 5 };
        System.out.println(countInversion(arr)); // 3
    }

    private static int countInversion(int[] arr) {
        int res = 0, n = arr.length;
        for (int i = 0; i < n - 1; i++) {
            for (int j = i + 1; j < n; j++) {
                if (arr[i] > arr[j]) {
                    res++;
                }
            }
        }
        return res;
    }
}
```

⚡**Time Complexity:** O(n²)

⚡**Solution using Merge Sort**

Divide the array into 2 halves, sort these halves recursively, and then merge these two halves. Count the inversion while sorting the array. Count inversion in the left half and right half, and while merging count inversion in the complete array.

**💡 Every inversion (x, y) where x > y has possibilities:**
1. Both x and y are in the left half.
2. Both x and y are in the right half.
3. X is in the left half and Y is in the right half.

**🔑 Key Insight:** We are computing `res = res + (n1 - i)` when `left[i] > right [j]` because there are total n1 elements in the left array and 0 to i-1 index elements are smaller than right[j] but the remaining n1 – i elements are greater than right[j].

**Algorithm:**
1. Recursively split the array into halves and count inversions in each half.
2. During the merge step, when `left[i] > right[j]`, all remaining elements in the left half (n1 - i) form inversions with `right[j]`.
3. Sum the inversions from the left half, right half, and merge step.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 2, 4, 1, 3, 5 };
        System.out.println(countInv(arr, 0, arr.length - 1)); // 3
    }

    private static int countInv(int[] arr, int low, int high) {
        int res = 0;
        if (low < high) {
            int mid = low + (high - low) / 2;
            res += countInv(arr, low, mid);
            res += countInv(arr, mid + 1, high);
            res += merge(arr, low, mid, high);
        }
        return res;
    }

    private static int merge(int[] arr, int low, int mid, int high) {
        int n1 = mid - low + 1, n2 = high - mid;
        int[] left = new int[n1];
        int[] right = new int[n2];
        System.arraycopy(arr, low, left, 0, n1);
        System.arraycopy(arr, mid + 1, right, 0, n2);

        int i = 0, j = 0, k = low, res = 0;
        while (i < n1 && j < n2) {
            if (left[i] <= right[j]) {
                arr[k++] = left[i++];
            } else {
                arr[k++] = right[j++];
                res = res + (n1 - i); // Count inversions
            }
        }
        while (i < n1) {
            arr[k++] = left[i++];
        }
        while (j < n2) {
            arr[k++] = right[j++];
        }
        return res;
    }
}
```

⚡**Time Complexity:** O(n log n)    
**💾 Auxiliary Space:** O(n) (for temporary arrays)

**💡 Why `res = res + (n1 - i)`?**

When `left[i] > right[j]`, it implies that the element `right[j]` is strictly smaller than `left[i]`. Because both the `left` and `right` arrays are independently sorted, if `right[j]` is smaller than `left[i]`, it must also be smaller than all the elements that come after `left[i]` in the `left` array (i.e., `left[i+1], left[i+2], ..., left[n1-1]`).

As a result, `right[j]` forms a valid inversion with `left[i]` and every subsequent element in the `left` array. The total count of these elements is exactly `n1 - i`, which is precisely what gets added to our result `res`.

**🔄 Dry Run:**

**Input:** `arr = {2, 4, 1, 3, 5}`

![Count Inversions Dry Run](img/count_inversions_dry_run.png)

| Step | Operation | Left Half | Right Half | Merging Result | Inversions Added | Total `res` |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| 1 | Merge(2, 4) | `[2]` | `[4]` | `[2, 4]` | 0 | 0 |
| 2 | Merge([2, 4], 1) | `[2, 4]` | `[1]` | `[1, 2, 4]` | `2 - 0 = 2` (2,1), (4,1) | 2 |
| 3 | Merge(3, 5) | `[3]` | `[5]` | `[3, 5]` | 0 | 2 |
| 4 | Merge([1,2,4], [3,5]) | `[1, 2, 4]` | `[3, 5]` | `[1, 2, 3, 4, 5]` | `3 - 2 = 1` (4,3) | **3** |

**Final count of inversions:** 3 [(2, 1), (4, 1), (4, 3)]

<details>
<summary><b>💡 Insight: Why merge step counts inversions — not the split step</b></summary>

During merge of two sorted halves `L` and `R`, when `R[j] < L[i]`, every element from `L[i]` to `L[end]` forms an inversion with `R[j]` — because all those elements are larger than `R[j]` and appear before it in the original array. The count added is `mid - i + 1` per such event.

The split step itself doesn't count because elements within each half are already sorted in their relative order — inversions only surface at merge time when we see a right-half element "jump over" left-half elements.

**Key interview line:** "I count inversions during the merge phase — whenever I pick from the right half, all remaining left-half elements are inversions."

---

</details>
<br/>

---

<a id="a-reverse-pairs-lc-493"></a>
### a. Reverse Pairs (LC 493) 🔥🔥

Given an integer array `nums`, return the number of **reverse pairs** in the array. A reverse pair is a pair `(i, j)` where `0 <= i < j < nums.length` and `nums[i] > 2 * nums[j]`.

**🎯 Problem:** [LeetCode 493 - Reverse Pairs](https://leetcode.com/problems/reverse-pairs/) 🔥🔥

**📊 Examples:**
- **Input:** `nums = [1, 3, 2, 3, 1]` → **Output:** `2` [pairs: (3, 1) at indices (1, 4), (3, 1) at indices (3, 4)]
- **Input:** `nums = [2, 4, 3, 5, 1]` → **Output:** `3` [pairs: (4, 1), (3, 1), (5, 1)]

**💡 Key Insight:** This looks like Count Inversions but with the strict condition `nums[i] > 2 * nums[j]`. We **cannot** combine counting with the merge step itself — the `2 * nums[j]` check would force us to rescan the left half for every right element, killing the O(n log n) bound. Instead, **count first, then merge** in two separate passes per recursion level.

**🔑 Why the "count separately" trick works:**
After the recursive calls, both `left` and `right` halves are individually sorted. For each `L[i]`, we find the smallest `j` such that `L[i] > 2 * R[j]` is **false** — all `R[0..j-1]` form valid reverse pairs with `L[i]`. Because both halves are sorted, the `j` pointer only moves forward across the whole `i` loop, giving O(n) per merge level.

**Algorithm:**
1. Recursively split the array into halves until single elements remain.
2. **Count step:** With both halves sorted, walk `i` over the left half; for each `L[i]`, advance `j` over the right half while `L[i] > 2 * R[j]`. Add `(j - mid - 1)` to the count.
3. **Merge step:** Standard merge of the two sorted halves (no extra counting here).
4. Return the total count.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 1, 3, 2, 3, 1 };
        System.out.println(reversePairs(arr)); // 2
    }

    public static int reversePairs(int[] nums) {
        return mergeSortAndCount(nums, 0, nums.length - 1);
    }

    private static int mergeSortAndCount(int[] arr, int low, int high) {
        if (low >= high) return 0;
        int mid = low + (high - low) / 2;
        int count = mergeSortAndCount(arr, low, mid)
                  + mergeSortAndCount(arr, mid + 1, high);

        // Count step — both halves are now sorted
        int j = mid + 1;
        for (int i = low; i <= mid; i++) {
            // Use long to avoid overflow on (2 * Integer.MIN_VALUE)
            while (j <= high && (long) arr[i] > 2L * arr[j]) j++;
            count += j - (mid + 1);
        }

        merge(arr, low, mid, high);
        return count;
    }

    private static void merge(int[] arr, int low, int mid, int high) {
        int n1 = mid - low + 1, n2 = high - mid;
        int[] left = new int[n1];
        int[] right = new int[n2];
        System.arraycopy(arr, low, left, 0, n1);
        System.arraycopy(arr, mid + 1, right, 0, n2);

        int i = 0, j = 0, k = low;
        while (i < n1 && j < n2) {
            arr[k++] = (left[i] <= right[j]) ? left[i++] : right[j++];
        }
        while (i < n1) arr[k++] = left[i++];
        while (j < n2) arr[k++] = right[j++];
    }
}
```

⚡**Time Complexity:** O(n log n) — count pass and merge pass are both O(n) per level, log n levels.
**💾 Auxiliary Space:** O(n) for the merge temp arrays.

<details>
<summary>📝 Dry Run — the count step on <code>nums = [1, 3, 2, 3, 1]</code> → 2</summary>

**The trap before you start:** the count step never sees the original array. It runs *after* both
recursive calls have returned, so by then `arr` has already been rewritten in place by the merges
below it. Dry-running with `[1, 3, 2, 3, 1]` at every level is the usual way to get a wrong answer
by hand.

**The call trace** — every line is a step in the order it actually executes. `L` / `R` are the
two halves *as they read at that moment*, and `arr` is shown after each merge rewrites it:

```text
mergeSortAndCount(0, 4)                 arr = [1, 3, 2, 3, 1]    mid = 2
│
├─ mergeSortAndCount(0, 2)                                       mid = 1
│  ├─ mergeSortAndCount(0, 1)                                    mid = 0
│  │  ├─ (0, 0) -> 0                    low >= high, base case
│  │  ├─ (1, 1) -> 0
│  │  ├─ count   L=[1]      R=[3]       1 > 2x3 ? no                    -> 0
│  │  └─ merge                          arr = [1, 3, 2, 3, 1]   (already ordered)
│  │                                    returns 0
│  ├─ mergeSortAndCount(2, 2) -> 0
│  ├─ count      L=[1, 3]   R=[2]       1 > 2x2 ? no · 3 > 2x2 ? no     -> 0
│  └─ merge                             arr = [1, 2, 3, 3, 1]
│                                       returns 0
│
├─ mergeSortAndCount(3, 4)                                       mid = 3
│  ├─ (3, 3) -> 0  ·  (4, 4) -> 0
│  ├─ count      L=[3]      R=[1]       3 > 2x1 ? YES                   -> 1
│  └─ merge                             arr = [1, 2, 3, 1, 3]
│                                       returns 1
│
├─ count         L=[1, 2, 3]  R=[1, 3]  walked in the table below       -> 1
└─ merge                                arr = [1, 1, 2, 3, 3]

                                        total = 0 + 1 + 1 = 2
```

Read the two hits back to the original array: `(3, 3, 4)` catches `3 > 2x1`, and `(0, 2, 4)`
catches the `3` in the left half against the `1` in the right. Those are indices `(1, 4)` and
`(3, 4)` in `[1, 3, 2, 3, 1]` — exactly the two pairs the problem statement names.

**Top-level count step in detail** — `low = 0`, `mid = 2`, `high = 4`, `arr = [1, 2, 3, 1, 3]`,
`j` starts at `mid + 1 = 3`:

| `i` | `arr[i]` | test `arr[i] > 2 × arr[j]` | `j` after | `count += j - (mid+1)` | running |
|:---:|:---:|:---|:---:|:---:|:---:|
| 0 | 1 | `1 > 2×arr[3]=2` ✗ | 3 | `3 - 3 = 0` | 0 |
| 1 | 2 | `2 > 2×arr[3]=2` ✗ *(strict `>`)* | 3 | `3 - 3 = 0` | 0 |
| 2 | 3 | `3 > 2×arr[3]=2` ✓ → `j=4`; `3 > 2×arr[4]=6` ✗ | 4 | `4 - 3 = 1` | **1** |

**The two things this shows:**

1. **`j` is never reset.** It carries over from one `i` to the next — that is the whole reason the
   count pass is O(n) per level and not O(n²). It works because the left half is sorted, so a
   larger `L[i]` can only push `j` further right, never back.
2. **`count += j - (mid + 1)`, not `+= 1`.** Once `j` stops, *every* right-half element before it
   pairs with `arr[i]`. At `i = 2` that happens to be one element; on larger inputs it is a block.

Row `i = 1` is worth pausing on: `2 > 2` is false because the condition is strict. Had it been
`>=`, this run would return 3 instead of 2.

---

</details>
<br/>

<details>
<summary><b>🐛 Bug: Integer overflow on <code>2 * arr[j]</code></b></summary>

If `arr[j]` is close to `Integer.MIN_VALUE` (e.g., `-2_147_483_648`), then `2 * arr[j]` overflows silently and produces a positive value — your `>` comparison flips. LeetCode's test cases include `Integer.MIN_VALUE`, so the naive `arr[i] > 2 * arr[j]` will WA.

**Fix:** Cast one side to `long`: `(long) arr[i] > 2L * arr[j]`.

**Key interview line:** "I cast to long inside the count condition because `2 * Integer.MIN_VALUE` overflows — the test cases will catch this."

---

</details>
<br/>

<details>
<summary><b>💡 Insight: Why we can't merge and count in the same pass (unlike Count Inversions)</b></summary>

In **Count Inversions** (§12), the condition is `L[i] > R[j]` — the same as the merge comparison. So when we pick from the right during merge, we automatically know `L[i..end] > R[j]` and count `n1 - i` inversions for free.

In **Reverse Pairs**, the condition is `L[i] > 2 * R[j]` — different from the merge comparison `L[i] > R[j]`. Mixing them breaks the invariant: an element can be a "reverse pair" without being a merge inversion, and vice versa. The two-pointer count-then-merge separation preserves O(n log n).

| Problem | Condition | Can fold count into merge? |
|---|---|:---:|
| Count Inversions | `L[i] > R[j]` | ✅ Yes — same condition |
| Reverse Pairs | `L[i] > 2 * R[j]` | ❌️ No — must count separately |
| Count Smaller | `L[i] > R[j]` per element | ❌️ No — need index-tracked count |

---

</details>
<br/>

---

<a id="b-count-of-smaller-numbers-after-self-lc-315"></a>
### b. Count of Smaller Numbers After Self (LC 315) 🔥🔥

Given an integer array `nums`, return an integer array `counts` where `counts[i]` is the number of elements to the right of `nums[i]` that are smaller than `nums[i]`.

**🎯 Problem:** [LeetCode 315 - Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/)

**📊 Examples:**
- **Input:** `nums = [5, 2, 6, 1]` → **Output:** `[2, 1, 1, 0]`
  - Right of `5`: `[2, 6, 1]` → 2 smaller (2 and 1)
  - Right of `2`: `[6, 1]` → 1 smaller (1)
  - Right of `6`: `[1]` → 1 smaller (1)
  - Right of `1`: `[]` → 0
- **Input:** `nums = [-1, -1]` → **Output:** `[0, 0]`

**💡 Key Insight:** This is Count Inversions **with attribution** — we need to know, for each *original index*, how many right-side elements are smaller. Merge sort still works, but we can't sort the raw values directly (we'd lose the original index). Instead, we sort an **array of indices** by their values; when merging, whenever we pick from the right half, we know all *remaining* left-half indices saw one more smaller element on their right.

**Algorithm:**
1. Create an `indices` array `[0, 1, 2, …, n-1]` and a `counts` array of zeros.
2. Merge-sort the `indices` array, comparing by `nums[indices[i]]`.
3. **During merge**, when `nums[left[i]] <= nums[right[j]]`, the left element is being placed; `(j - mid - 1)` right elements have already been picked, all of which were smaller — increment `counts[left[i]]` by that amount.
4. Return `counts`.

```java
import java.util.Arrays;
import java.util.ArrayList;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 5, 2, 6, 1 };
        System.out.println(countSmaller(arr)); // [2, 1, 1, 0]
    }

    public static List<Integer> countSmaller(int[] nums) {
        int n = nums.length;
        int[] indices = new int[n];
        int[] counts = new int[n];
        for (int i = 0; i < n; i++) indices[i] = i;

        mergeSort(nums, indices, counts, 0, n - 1);

        List<Integer> result = new ArrayList<>(n);
        for (int c : counts) result.add(c);
        return result;
    }

    private static void mergeSort(int[] nums, int[] idx, int[] counts, int low, int high) {
        if (low >= high) return;
        int mid = low + (high - low) / 2;
        mergeSort(nums, idx, counts, low, mid);
        mergeSort(nums, idx, counts, mid + 1, high);
        merge(nums, idx, counts, low, mid, high);
    }

    private static void merge(int[] nums, int[] idx, int[] counts, int low, int mid, int high) {
        int n1 = mid - low + 1, n2 = high - mid;
        int[] left = new int[n1];
        int[] right = new int[n2];
        System.arraycopy(idx, low, left, 0, n1);
        System.arraycopy(idx, mid + 1, right, 0, n2);

        int i = 0, j = 0, k = low, rightPicked = 0;
        while (i < n1 && j < n2) {
            if (nums[left[i]] <= nums[right[j]]) {
                // All `rightPicked` right elements were smaller than nums[left[i]]
                counts[left[i]] += rightPicked;
                idx[k++] = left[i++];
            } else {
                rightPicked++;
                idx[k++] = right[j++];
            }
        }
        while (i < n1) {
            counts[left[i]] += rightPicked; // all of right half was smaller
            idx[k++] = left[i++];
        }
        while (j < n2) idx[k++] = right[j++];
    }
}
```

⚡**Time Complexity:** O(n log n)
**💾 Auxiliary Space:** O(n) for the index + temp arrays.

<details>
<summary><b>💡 Insight: Why sort an indices array instead of the values</b></summary>

If we sort `nums` directly, we lose track of which original position each value came from — but `counts[i]` is indexed by *original position*. By sorting `indices` (and comparing via `nums[indices[i]]`), the value order is what drives the merge, while `counts[]` stays addressable by the original index.

This "sort an index array, write back to an attribute array" pattern is a recurring trick — comes up in:
- **LC 327 Count of Range Sum** — same merge-sort framework, condition is `lower <= prefix[j] - prefix[i] <= upper`
- **LC 315 Count Smaller** (this problem)
- **Reverse Pairs (§12.a)** — though that one doesn't need per-index attribution

**Key interview line:** "I sort an array of indices, not values, so I can attribute each pick back to its original position."

---

</details>
<br/>

---

<a id="13-partition-of-a-given-array"></a>
## 13. Partition of a Given Array 🔥🔥

Let us see the **partition method of the quick sort** algorithm. For a given unsorted array, and index of an element of the array, partition the array based on the given index.

In the context of Quicksort, partitioning means rearranging the elements of the array such that:

- All elements less than or equal to the pivot (element at the given index) are on the left side of the pivot.
- All elements greater than the pivot are on the right side of the pivot.
- The pivot itself is placed in its correct sorted position.

**📊 Example:**
- **Array = {3, 8, 6, 12, 10, 7}**  
- **P = 5** // index of the last element.  
- **Resultant array = {3, 6, 7, 8, 12, 10}** or {6, 3, 7, 12, 8, 10}, or …

**💡 Explanation:** In this example, p = 5, and at the 5th index 7 is suited. Therefore partition the array such that elements less than or equal to 7 should come on the left side and elements greater than 7 should be on the right side. Resultant array = `{ elements_less_than_or_equal_to_7, elements_greater_than_7 }`. There can be multiple possible outputs because the elements on the left and right can come in any order.

### 🏁 Comparison: Partitioning Methods

| **Feature** | **Naive Partition** | **Lomuto Partition** | **Hoare Partition** |
| :--- | :--- | :--- | :--- |
| **Pivot Selection** | Any given index `p` | Fixed as **Last** element | Fixed as **First** element |
| **Final Pivot Pos** | Pivot is fixed at correct pos | Pivot is fixed at correct pos | **Not** necessarily fixed |
| **Auxiliary Space** | $O(n)$ (Uses temp array) | **$O(1)$** (In-place) | **$O(1)$** (In-place) |
| **Stability** | **Stable** ✅ | Unstable ❌️ | Unstable ❌️ |
| **Performance** | Slow (3 passes) | Simple, moderate swaps | **Fastest** (3x fewer swaps) |
| **Quick Sort Logic** | `qs(l, p-1)` & `qs(p+1, h)` | `qs(l, p-1)` & `qs(p+1, h)` | `qs(l, p)` & `qs(p+1, h)` because pivot is not fixed |
| **Core Process** | Multi-pass copying to temp array (<=, >, then back) | Single pointer `i` grows the "smaller" region | Two pointers (`i`, `j`) meet in the middle |
| **Best For** | Preserving element order | **Quick Select** ($k^{th}$ smallest) | **Highly Optimized** Quick Sort |

---

<a id="naive-partition"></a>
### Naive Partition

**🎯 Problem:** [LeetCode 2161 - Partition Array According to Given Pivot](https://leetcode.com/problems/partition-array-according-to-given-pivot/description/)

**🔄 Steps:**
1. Create a temporary array `temp` of size `(high - low + 1)`.
2. **First Pass:** Traverse the array from `low` to `high`. If an element is less than or equal to the pivot, copy it to `temp`.
3. **Second Pass:** Traverse the array from `low` to `high` again. If an element is greater than the pivot, copy it to `temp`.
4. **Final Step:** Copy all elements from `temp` back to the original array from index `low` to `high`.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 5, 13, 6, 9, 12, 11, 8 };
        int p = 6; // partition-index (element = 8)
        partition(arr, 0, arr.length - 1, p);

        System.out.println(Arrays.toString(arr));
        // [5, 6, 8, 13, 9, 12, 11]
    }

    private static void partition(int[] arr, int l, int h, int p) {
        int n = h - l + 1;
        int[] temp = new int[n];
        int index = 0;

        // copy elements <= arr[p], Iterate from low to high
        for (int i = l; i <= h; i++) { 
            if (arr[i] <= arr[p]) {
                temp[index] = arr[i];
                index++;
            }
        }

        // copy elements > arr[p], Iterate from low to high
        for (int i = l; i <= h; i++) {
            if (arr[i] > arr[p]) {
                temp[index] = arr[i];
                index++;
            }
        }

        // copy back to original array
        for (int i = l; i <= h; i++) {
            arr[i] = temp[i - l];
        }
        // Or, use System.arraycopy(temp, 0, arr, l, n);
    }
}
```

⚡**Time Complexity:** O(n)    
**💾  Auxiliary Space:** O(n)  

**💡 Note:** But it uses 3 for loops, we can optimize it through the Lomuto partition or Hoare Partition.

---

<a id="lomuto-partition-algorithm"></a>
### a. Lomuto Partition Algorithm

Previously we have explicitly given partition index (p), but in the Lomuto partition, we will always **consider the last index as the partition index (pivot)**.

> **Why the name Lomuto?** This scheme is named after **Nico Lomuto**, who popularized this partitioning technique. It became widely known after being featured in Jon Bentley's classic book, *"Programming Pearls"*.

**🔄 Steps:**
- **Choose a Pivot:** The last element of the array.
- **Initialize Pointer:** `i = l` — `i` marks the **next slot** for an element `< pivot`.
- **Partition Loop:** For each element j from l to h, if `arr[j] < pivot`, swap `arr[i]` with `arr[j]` and then increment `i`.
- **Final Swap:** Swap `arr[i]` with the pivot i.e. `arr[h]`.
- **Return Pivot Index:** `i`

**🔄 Visualization:**

**① j = 0 → 2 — the only two swaps of the whole scan happen here:**

```mermaid
flowchart LR
    A["Array: [5, 13, 6, 9, 12, 11, 8]<br/>Pivot = 8 (last element)"] --> B["i = 0, j = 0"]
    B --> C["j=0: 5 < 8<br/>swap, i=1 → [5, 13, 6, 9, 12, 11, 8]"]
    C --> D["j=1: 13 > 8<br/>No swap"]
    D --> E["j=2: 6 < 8<br/>swap, i=2 → [5, 6, 13, 9, 12, 11, 8]"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    class A secondary
    class B warning
    class C,D,E neutral
```

**② j = 3 → 5, then the pivot swap — every remaining element exceeds the pivot:**

```mermaid
flowchart LR
    E["j=2: 6 < 8<br/>swap, i=2 → [5, 6, 13, 9, 12, 11, 8]"] --> F["j=3: 9 > 8<br/>No swap"]
    F --> G["j=4: 12 > 8<br/>No swap"]
    G --> H["j=5: 11 > 8<br/>No swap"]
    H --> I["Final: swap arr[i] with pivot<br/>[5, 6, 8, 9, 12, 11, 13]"]
    I --> J["Pivot index = 2"]

    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class E,F,G,H neutral
    class I,J success
```

> The `j=2` step is the hinge and appears in both diagrams. The invariant worth stating out loud in an interview: everything left of `i` is `< pivot`, everything from `i` to `j-1` is `>= pivot`. `i` advances **only** on a swap — which is why after the scan `i` is exactly where the pivot belongs.

<img src="img/lomuto_partition_steps.png" alt="Lomuto partition of {5,13,6,9,12,11,8}, pivot 8: i, j and swaps at each step, pivot ends at index 2" width="680"/>

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 5, 13, 6, 9, 12, 11, 8 };
        int pivot = lomutoPartition(arr, 0, arr.length - 1);

        System.out.println(Arrays.toString(arr));
        // [5, 6, 8, 9, 12, 11, 13]
        System.out.println(pivot); // 2
    }

    private static int lomutoPartition(int[] arr, int low, int high) {
        int pivot = arr[high]; // Pivot is the last element
        int i = low; // i = next slot for an element < pivot
        for (int j = low; j < high; j++) {
            if (arr[j] < pivot) {
                swap(arr, i, j);
                i++;
            }
        }
        swap(arr, i, high);
        return i; // Return the partition point
    }

    private static void swap(int[] arr, int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }
}
```

⚡**Time Complexity:** O(n)    
**💾  Auxiliary Space:** O(1)  

**💡 Note:** It uses a single for loop.

**Corner Cases:**

- {70, 60, 80, 40, 30} In this case, `i` stays at `low` (index 0) for the whole loop. So the pivot (the last element) is just placed at index 0.
- {30, 40, 20, 50, 80} In this case, every element is less than the pivot element, therefore there will be an n-1 swap as elements replace it with itself.

**How to handle the case when the pivot is not the last element?** Example: array = {50, 30, 20, 10, 5, 11}, and p = 2. In that case, we should simply call `swap(arr[p], arr[h])` before computing the main logic of `lomutoPartition()`. Then the array will become {50, 30, 11, 10, 5, 20}. Now we can apply the same logic.

---

<a id="hoare-partition-algorithm"></a>
### b. Hoare Partition Algorithm

Overall Hoare partition works best compared to Lomuto Partition. Like the Lomuto partition, it has also O(n) time and O(1) **💾 Auxiliary Space:** with only one traversal of the input array.

> **Why the name Hoare?** This scheme is named after **Sir Tony Hoare**, the British computer scientist who invented the Quicksort algorithm in 1959.

In Hoare's partition, we **consider the first element as the pivot element**.

**🔄 Algorithm Steps:**
1. Choose a pivot element from the array.
2. Initialize two pointers: one starting from the leftmost element and the other from the rightmost element.
3. Move the left pointer rightwards while the element is smaller than the pivot. It stops at an element greater than or equal to the pivot.
4. Move the right pointer leftwards while the element is greater than the pivot. It stops at an element less than or equal to the pivot.
5. Swap these two elements.
6. Repeat steps 3-5 until the pointers meet or cross each other.

**💡 Result:** When the pointers meet, the array is partitioned with elements **less than** the pivot on the left side and **greater than or equal to** the pivot on the right side.

**🔄 Visualization:**

**① Setup and iteration 1 — the pointers walk inward and make the first swap:**

```mermaid
flowchart LR
    A["Array: [5, 3, 8, 4, 2, 7, 1, 10]<br/>Pivot = 5 (first element)"] --> B["Initial: i = -1, j = 8"]
    B --> C["1st Iteration:<br/>i stops at 0: (5 < 5) is False<br/>j stops at 6: (1 > 5) is False"]
    C --> D["i < j: Swap(arr[0], arr[6])<br/>[1, 3, 8, 4, 2, 7, 5, 10]"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    class A secondary
    class B,C warning
    class D danger
```

**② Iterations 2–3 — one more swap, then the pointers cross and the scan stops:**

```mermaid
flowchart LR
    D["i < j: Swap(arr[0], arr[6])<br/>[1, 3, 8, 4, 2, 7, 5, 10]"] --> E["2nd Iteration:<br/>i moves to 2: (8 < 5) is False<br/>j moves to 4: (2 > 5) is False"]
    E --> F["i < j: Swap(arr[2], arr[4])<br/>[1, 3, 2, 4, 8, 7, 5, 10]"]
    F --> G["3rd Iteration (Crossing):<br/>i moves to 4: (8 < 5) is False<br/>j moves to 3: (4 > 5) is False"]
    G --> H["Pointers crossed (i=4, j=3)<br/>Stop & Return index j = 3"]
    H --> I["Partition Result:<br/>Left: [1, 3, 2, 4] | Right: [8, 7, 5, 10]<br/>(Pivot 5 is in the right part)"]

    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class E,G warning
    class D,F danger
    class H,I success
```

> The first-swap node is the hinge between the diagrams; red marks a swap, amber a pointer scan. The key difference from Lomuto: Hoare returns a **boundary**, not the pivot's final index — the pivot (`5`) ends up somewhere inside the right part, which is exactly why the recursive calls are `qs(low, j)` and `qs(j+1, high)` instead of skipping index `j`.

<img src="img/hoare_partition_two_pointer.png" alt="Hoare Partition — two-pointer convergence showing i/j meeting and partition boundary" width="700">

**💡 Final Check:**
- **Final array:** [1, 3, 2, 4, 8, 7, 5, 10] ✅
- **Pivot index = 3** ✅
- **Left of index 3:** [1, 3, 2, 4] — all < 5 ✅
- **Right of index 3:** [8, 7, 5, 10] — all >= 5 ✅

**💡 Note:** The pivot index is 3 which means the **left part contains all the smaller elements than the pivot** and the **right part contains elements greater than or equal to the pivot**.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 5, 3, 8, 4, 2, 7, 1, 10 };
        int index = hoarePartition(arr, 0, arr.length - 1);

        System.out.println(Arrays.toString(arr));
        // [1, 3, 2, 4, 8, 7, 5, 10]
        System.out.println("Pivot index: " + index);
    }

    private static int hoarePartition(int[] arr, int l, int h) {
        int pivot = arr[l]; // Consider the first element as the pivot
        int i = l - 1, j = h + 1;

        while (true) {
            // Increment i until an element greater than or equal to pivot is found
            do {
                i++;
            } while (arr[i] < pivot);

            // Decrement j until an element less than or equal to pivot is found
            do {
                j--;
            } while (arr[j] > pivot);

            // If pointers cross, return the partition point
            if (i >= j) {
                return j;
            }

            // Swap elements at i and j
            swap(arr, i, j);
        }
    }

    private static void swap(int[] arr, int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }
}
```

**Output:**

```
[1, 3, 2, 4, 8, 7, 5, 10]
Pivot index: 3
```

Lomuto vs Hoare partitions:- In the Lomuto partition we were picking up the pivot, and we were fixing that pivot at its correct position. However, in the Hoare partition, the pivot element is not at its correct position. If we want to ensure that the pivot element is placed at its correct index, then we should use the Lomuto partition.

However, in general, Hoare’s partition uses fewer comparisons than the Lomuto partition.

**Corner Cases:**

- Pivot is the smallest. Example: {5, 10, 9, 12}. The `i` will remain at 0, and `j` will reach at 0.
- Pivot is the largest. Example: {12, 10, 5, 9}. The `i` will stop at 0, and `j` will stop at `arr.length-1`, then `swap(arr, i, j)` will swap their position, and array becomes {9, 10, 5, 12}. Now the process continues.
- All elements are the same. This case explains how **Hoare's partition algorithm is unstable, (therefore it leads quick sort to unstable)**. Example: {5, 5, 5, 5}. The `i` is stop at 0 and `j` will stop at `arr.length-1`, then `swap(arr, i, j)` is called and `i++`, `j--` performs. Now `i` is at 1 and `j` is at `arr.length-2`, again `swap(arr, i, j)` is called and this process continues till `i < j`.

Similar swapping happens in Lomuto's partition also therefore both Lomuto and Hoare partitions are not stable. If we want stability, then we can go for the naive partition, it will provide stable results. Naive partition was not swapping, it was just copying the element.

---

<a id="14-quick-sort-algorithm"></a>
## 14. Quick Sort Algorithm 🔥🔥

**🎯 Problem:** [GeeksforGeeks - Quick Sort](https://www.geeksforgeeks.org/problems/quick-sort/1)

**📊 Properties:**
- It is a divide-and-conquer algorithm.
- Partition is the key function (Naive, Lomuto, Hoare).
- **Worst case** ⚡ **Time Complexity:** O(n²)
- Despite O(n²) worst case, it is considered fast because of the following reasons:
  - **In-place:** Extra space is required only for recursive calls but not for the array.
  - **Cache friendly:** Because we are using the array for modification.
  - **Average case:** ⚡ **Time Complexity:** O(n log n).
  - **Best case:** ⚡ **Time Complexity:** O(n log n).
  - **Tail Recursive.**

**🔄 Quick Sort with different partition approaches:**
- Quick Sort + Naive Partition = Stable (but inefficient)
- Quick Sort + Lomuto Partition = Unstable
- Quick Sort + Hoare Partition = Unstable (best)

**💡 Merge Sort vs Quick Sort:** If you don't need stability then quick sort (or its variation) is the fastest algorithm. But if you need stability then merge sort is best.

> ### Interview Quick Reference
>
> **🎯 For Interviews: Master Both, but prioritize differently**
>
> **✅ Lomuto — Learn it thoroughly (more interview-friendly)**
>
> - Simpler to write from scratch under pressure — single pointer `i`, one loop  
> - Pivot lands at its **correct final position** — easier to reason about  
> - Used in **Quick Select** (Kth smallest/largest) — very common interview problem  
> - Most textbooks, LeetCode editorials, and interviewers mentally default to Lomuto  
> - Easier to explain step-by-step to the interviewer
>
> **✅ Hoare — Know it conceptually + key differences**
>
> - Pivot = **first element**, uses two pointers moving inward  
> - Pivot is **NOT** at its final position after partition  
> - **~3x fewer swaps** than Lomuto on average — mention this as an optimization  
> - Recursive calls: `qs(low, pivotIdx)` + `qs(pivotIdx+1, high)` — **not** `pivotIdx-1` because pivot is not at its final position.  
> - Used for **Tail Call Elimination** and the **Optimized Quick Sort** variant
>
> **📌 Practical Strategy**
>
> | Interview Question | What to Do |  
> |---|---|  
> | "Implement Quick Sort" | Write **Lomuto** — simpler, cleaner, safer under pressure |  
> | "Optimize it" / "reduce swaps" | Mention **Hoare** as the optimization, explain the trade-off |  
> | "Quick Select / Kth smallest" | Use **Lomuto** — pivot at correct position is essential |
>
> **🔑 The One Thing to Always Mention**
>
> > *"Hoare's partition is generally faster in practice due to fewer comparisons and swaps, but the pivot doesn't end up at its correct sorted position, making it harder to directly apply to problems like Quick Select."*
>
> That single sentence signals strong understanding and earns you extra credit in any interview. 🏆
>
> | Priority | Topic | Action |  
> |---|---|---|  
> | 1 ✅ | Lomuto Partition + Quick Select (Kth smallest) | **Master** |  
> | 2 ✅ | Hoare Partition + key differences vs Lomuto | **Master** |  
> | 3 ⚠️ | Random pivot | Mention verbally as an optimization |  
> | 4 ❌️ | Tail Call Elimination | Know it exists, don't memorize |

---

<a id="a-quick-sort-using-lomuto-partition"></a>
### a. Quick Sort Using Lomuto Partition

Lomuto Partition is simpler and uses a single index to partition the array. Here’s how you can implement quicksort with Lomuto partition:

  * Choose a Pivot: Typically, the last element in the array is chosen as the pivot.
  * Partitioning: Reorder the array so that all elements less than the pivot come before it, and all elements greater than the pivot come after it.
  * Recursively Apply: Apply the above steps recursively to the sub-arrays.

**🔄 Quick Sort Visualization (Lomuto Partition):**

**① Root partition and the left branch — pivot `5` lands at index 2, then `[4, 3]` resolves:**

```mermaid
flowchart TD
    A["qs(0, 6)<br/>[8, 4, 7, 9, 3, 10, 5]<br/>pivot = 5 (last elem)"] --> B["✅ pivot 5 → idx 2 (correct pos)<br/>[4, 3, 5, 9, 8, 10, 7]"]
    B --> C["qs(0, 1)<br/>[4, 3]<br/>pivot = 3 (last elem)"]
    B --> D["qs(3, 6)<br/>[9, 8, 10, 7]<br/>→ see ②"]
    C --> E["✅ pivot 3 → idx 0 (correct pos)<br/>[3, 4, ...]"]
    E --> F["qs(0, -1) — empty ✅"]
    E --> G["qs(1, 1)<br/>[4] ✅"]
    G --> N["Sorted: [3, 4, 5, 7, 8, 9, 10] ✅"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class A secondary
    class C,D warning
    class B,E,F,G,N success
```

**② Right branch — `[9, 8, 10, 7]` needs one more level of recursion:**

```mermaid
flowchart TD
    D["qs(3, 6)<br/>[9, 8, 10, 7]<br/>pivot = 7 (last elem)"] --> H["✅ pivot 7 → idx 3 (correct pos)<br/>[..., 7, 8, 10, 9]"]
    H --> I["qs(3, 2) — empty ✅"]
    H --> J["qs(4, 6)<br/>[8, 10, 9]<br/>pivot = 9 (last elem)"]
    J --> K["✅ pivot 9 → idx 5 (correct pos)<br/>[..., 8, 9, 10]"]
    K --> L["qs(4, 4)<br/>[8] ✅"]
    K --> M["qs(6, 6)<br/>[10] ✅"]
    M --> N["Sorted: [3, 4, 5, 7, 8, 9, 10] ✅"]

    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class D,J warning
    class H,I,K,L,M,N success
```

> `qs(3, 6)` is the handover node and the final **Sorted** node closes both diagrams. The property to name in an interview: after each partition the pivot is at its **final** index and is never moved again — the recursion only ever touches the two sides around it, which is why quicksort sorts in place with no merge step.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 5, 3, 8, 4, 2, 7, 1, 10 };
        quickSort(arr, 0, arr.length - 1);
        System.out.println(Arrays.toString(arr));
    }

    private static void quickSort(int[] arr, int low, int high) {
        if (low < high) {
            int pivotIndex = lomutoPartition(arr, low, high);
            quickSort(arr, low, pivotIndex - 1); // pivotIndex is already at correct position
            quickSort(arr, pivotIndex + 1, high);
        }
    }
}
```

---

<a id="b-quick-sort-using-hoare-partition"></a>
### b. Quick Sort Using Hoare Partition

Here’s how it goes:-

  * Choose a Pivot: Typically, the first element is chosen as the pivot.
  * Partitioning: Using Hoare’s scheme, rearrange the array so elements less than the pivot are on one side, and greater elements are on the other.
  * Recursively Apply: Apply these steps to the sub-arrays.

**🔄 Quick Sort Visualization Using Hoare Partition:**

**① Top two levels — the root split and each half's own split:**

```mermaid
flowchart TD
    A["qs(0, 7)<br/>[5, 3, 8, 4, 2, 7, 1, 10]<br/>pivot = 5"] --> B["qs(0, 3)<br/>[1, 3, 2, 4]<br/>pivot = 1"]
    A --> C["qs(4, 7)<br/>[8, 7, 5, 10]<br/>pivot = 8"]
    B --> D["qs(0, 0)<br/>[1] ✅"]
    B --> E["qs(1, 3)<br/>[3, 2, 4]<br/>pivot = 3"]
    C --> F["qs(4, 5)<br/>[5, 7]<br/>pivot = 5"]
    C --> G["qs(6, 7)<br/>[8, 10]<br/>pivot = 8"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class A secondary
    class B,C,E,F,G warning
    class D success
```

**② Left subtree, deeper levels — `[3, 2, 4]` recurses one more time:**

```mermaid
flowchart TD
    E["qs(1, 3)<br/>[3, 2, 4]<br/>pivot = 3"] --> H["qs(1, 2)<br/>[2, 3]<br/>pivot = 3"]
    E --> I["qs(3, 3)<br/>[4] ✅"]
    H --> N["qs(1, 1)<br/>[2] ✅"]
    H --> O["qs(2, 2)<br/>[3] ✅"]

    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class E,H warning
    class I,N,O success
```

**③ Right subtree, deeper levels — both halves bottom out immediately:**

```mermaid
flowchart TD
    F["qs(4, 5)<br/>[5, 7]<br/>pivot = 5"] --> J["qs(4, 4)<br/>[5] ✅"]
    F --> K["qs(5, 5)<br/>[7] ✅"]
    G["qs(6, 7)<br/>[8, 10]<br/>pivot = 8"] --> L["qs(6, 6)<br/>[8] ✅"]
    G --> M["qs(7, 7)<br/>[10] ✅"]

    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class F,G warning
    class J,K,L,M success
```

> ② and ③ expand the amber leaves of ①. Amber = a call that still partitions, green = a base case (`low >= high`). Note the Hoare-specific detail: the left call is `qs(low, j)`, **not** `qs(low, j-1)` — index `j` is included, which is why `[3, 2, 4]` can still contain pivot `3` at the next level down.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 5, 3, 8, 4, 2, 7, 1, 10 };
        quickSort(arr, 0, arr.length - 1);
        System.out.println(Arrays.toString(arr));
    }

    private static void quickSort(int[] arr, int low, int high) {
        if (low < high) {
            int pivotIndex = hoarePartition(arr, low, high);
            quickSort(arr, low, pivotIndex);
            quickSort(arr, pivotIndex + 1, high);
        }
    }
}
```

---

<a id="c-using-random-index-for-pivot"></a>
### c. Using Random Index for Pivot

Using a random index for the pivot can help improve the average performance of quicksort, especially in cases where the input may be already sorted or nearly sorted, which can lead to poor performance with a fixed pivot. Here’s how you could implement it:-

  * Generate a random index between low and high.
  * Swap the element at the random index with the element at low to use it as the pivot.

```java
private static int hoarePartition(int[] arr, int low, int high) {
    // Use ThreadLocalRandom — avoids per-call `new Random()` allocation
    int pivotIndex = low + ThreadLocalRandom.current().nextInt(high - low + 1);
    swap(arr, low, pivotIndex); // Move pivot to the start

    int pivot = arr[low];
    int i = low - 1, j = high + 1;

    while (true) {
        do {
            i++;
        } while (arr[i] < pivot);

        do {
            j--;
        } while (arr[j] > pivot);

        if (i >= j) {
            return j;
        }

        swap(arr, i, j);
    }
}
```

---

<a id="d-tail-call-elimination-in-quick-sort-and-optimized-code-for-quick-sort"></a>
### d. Tail Call Elimination in Quick Sort and Optimized Code for Quick Sort

<details>
<summary><strong>Tail Call Elimination in Quick Sort</strong> <em>(Low interview priority — expand for reference)</em></summary>

Tail call elimination is a neat optimization technique that can make recursive algorithms like quicksort more efficient by reducing the depth of the recursive call stack. Here’s the trick for quicksort:

  * **Identify** : The tail-recursive part of the function, which is typically the last recursive call.
  * **Convert:** The tail-recursive call into an iterative loop.

For quicksort, after partitioning, you'll want to handle the smaller part first and turn the other part into a tail call. Here's a Java implementation that does this:

```java
private static void quickSort(int[] arr, int low, int high) {
    while (low < high) { // if replace with while loop
        // Partition the array
        int pivotIndex = hoarePartition(arr, low, high);

        // Recursively sort the smaller part
        if (pivotIndex - low < high - pivotIndex) {
            quickSort(arr, low, pivotIndex);
            low = pivotIndex + 1; // Tail call optimization
        } else {
            quickSort(arr, pivotIndex + 1, high);
            high = pivotIndex; // Tail call optimization
        }
    }
}
```

**🔄 Visualization — Array: `[5, 3, 8, 4, 2, 7, 1, 10]`**

**① Root call — the halves are equal, so the `else` branch recurses right and loops left:**

```mermaid
flowchart TD
    A["qs(0, 7)<br/>[5, 3, 8, 4, 2, 7, 1, 10]<br/>Partition → pivotIndex = 3"] --> B{"Smaller half?<br/>left size = 4, right size = 4<br/>Equal → go else"}
    B -->|"Recurse on right qs(4, 7)"| C["qs(4, 7)<br/>[8, 7, 5, 10]<br/>Partition → pivotIndex = 6<br/>→ see ②"]
    B -->|"high = 3 (loop continues)"| D["🔁 while: qs(0, 3)<br/>[1, 3, 2, 4]<br/>Partition → pivotIndex = 0<br/>→ see ③"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    class A secondary
    class C,D warning
    class B danger
```

**② The recursed-into right side — recurse on the small half, loop on the large one:**

```mermaid
flowchart TD
    C["qs(4, 7)<br/>[8, 7, 5, 10]<br/>Partition → pivotIndex = 6"] --> E{"Smaller half?<br/>left size = 3, right size = 1<br/>right is smaller → if"}
    E -->|"Recurse on right qs(7, 7)"| F["qs(7, 7)<br/>[10] ✅ Base case"]
    E -->|"low = 7 (loop ends)"| G["🔁 while: qs(4, 6)<br/>[5, 7, 8]<br/>Partition → pivotIndex = 4"]
    G --> K{"Smaller half?<br/>left size = 0, right size = 2<br/>left is smaller → if"}
    K -->|"Recurse on left qs(4, 4)"| L["qs(4, 4)<br/>[5] ✅ Base case"]
    K -->|"low = 5 (loop continues)"| M["🔁 while: qs(5, 6)<br/>[7, 8] → Sorted ✅"]

    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class C,G warning
    class E,K danger
    class F,L,M success
```

**③ The looped-on left side — same shape, reached without growing the stack:**

```mermaid
flowchart TD
    D["🔁 while: qs(0, 3)<br/>[1, 3, 2, 4]<br/>Partition → pivotIndex = 0"] --> H{"Smaller half?<br/>left size = 0, right size = 3<br/>left is smaller → if"}
    H -->|"Recurse on left qs(0, 0)"| I["qs(0, 0)<br/>[1] ✅ Base case"]
    H -->|"low = 1 (loop continues)"| J["🔁 while: qs(1, 3)<br/>[3, 2, 4]<br/>Partition → pivotIndex = 1"]
    J --> N{"Smaller half?<br/>left size = 0, right size = 2<br/>left is smaller → if"}
    N -->|"Recurse qs(1, 1)"| O["qs(1, 1)<br/>[2] ✅ Base case"]
    N -->|"low = 2 (loop continues)"| P["🔁 while: qs(2, 3)<br/>[3, 4] → Sorted ✅"]

    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class D,J warning
    class H,N danger
    class I,O success
```

> ② and ③ each start from an amber node of ①. Red nodes are the **"which half is smaller?"** decision — that is the entire optimisation: **recurse into the smaller half, iterate on the larger** via the `while` loop (the 🔁 nodes). Because the recursed half is at most n/2, stack depth is bounded at **O(log n)** even on adversarial input, where naive quicksort would recurse O(n) deep and blow the stack.

#### Optimized Code for Quick Sort

```java
import java.util.Arrays;
import java.util.concurrent.ThreadLocalRandom;

public class Test {

    public static void quickSort(int[] arr, int low, int high) {
        while (low < high) {
            // Partition the array
            int pivotIndex = hoarePartition(arr, low, high);

            // Recursively sort the smaller part
            if (pivotIndex - low < high - pivotIndex) {
                quickSort(arr, low, pivotIndex);
                low = pivotIndex + 1; // Tail call optimization
            } else {
                quickSort(arr, pivotIndex + 1, high);
                high = pivotIndex; // Tail call optimization
            }
        }
    }

    private static int hoarePartition(int[] arr, int low, int high) {
        // ⚠️ ThreadLocalRandom avoids the `new Random()` per-call overhead
        int pivotIndex = low + ThreadLocalRandom.current().nextInt(high - low + 1);
        swap(arr, low, pivotIndex); // Move pivot to the start
        int pivot = arr[low];
        int i = low - 1, j = high + 1;

        while (true) {
            do {
                i++;
            } while (arr[i] < pivot);

            do {
                j--;
            } while (arr[j] > pivot);

            if (i >= j) {
                return j;
            }
            swap(arr, i, j);
        }
    }

    private static void swap(int[] arr, int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }

    public static void main(String[] args) {
        int[] arr = { 9, 13, 6, 5, 12, 11, 8 };
        quickSort(arr, 0, arr.length - 1);
        System.out.println(Arrays.toString(arr)); // Output sorted array
    }
}
```

---

</details>

---

<a id="15-quick-select-algorithm-kth-smallest-in-the-array"></a>
## 15. Quick Select Algorithm (Kth Smallest in the Array) 🔥🔥

For a given unsorted array, find the kth smallest element in the array. Consider the array contains **distinct elements**.

**📊 Examples:**
- **Array = { 10, 5, 30, 12}, k = 2**  
  **Output:** 10
- **Array = { 30, 20, 5, 10, 8}, k = 4**  
  **Output:** 20

The naive solution is to sort the array and return (k-1)th element from the sorted array. ⚡**Time Complexity:** will be O(n log n). This approach modifies the original array. We can optimize it using the Lomuto partition.

Quick Select is a neat algorithm for finding the kth smallest (or largest) element in an **unsorted array with distinct elements**. It’s like quicksort but instead of sorting the entire array, it focuses on the partitioning step to narrow down the search.

> 🔗 **Applied in (must-know for Tier-1):** QuickSelect is the expected O(N)-average answer when the heap solution gets the "can you do better than O(N log k)?" follow-up. See it applied to the canonical heap problems in [Binary Heap → QuickSelect — O(N) Average for Kth Largest](14_Binary_Heap.md#quickselect-kth-largest) (LC 215 Kth Largest, LC 973 K Closest Points). Master the partition here first — it's the prerequisite.

**🎯 Problem:** [GFG - Kth Smallest](https://www.geeksforgeeks.org/problems/kth-smallest-element5635/1) | [LeetCode 215 - Kth Largest](https://leetcode.com/problems/kth-largest-element-in-an-array/) 🔥🔥

**Algorithm:**
1. Partition the array using Lomuto partition (pivot lands at its correct sorted position).
2. If the pivot index equals k-1, the kth smallest element is found; return it.
3. If pivot index > k-1, search the left sub-array; otherwise search the right sub-array. Repeat until found.

```java
import java.util.concurrent.ThreadLocalRandom;

public class Test {

    public static void main(String[] args) {
        int[] arr = { 10, 5, 30, 12 };
        int k = 2;
        System.out.println(kthSmallest(arr, k)); // 10
    }

    private static int kthSmallest(int[] arr, int k) {
        int low = 0, high = arr.length - 1;
        while (low <= high) { // should be low <= high
            int pivotIndex = lomutoPartition(arr, low, high);
            if (pivotIndex == k - 1) {
                return arr[pivotIndex];
            } else if (pivotIndex > k - 1) {
                high = pivotIndex - 1;
            } else {
                low = pivotIndex + 1;
            }
        }
        return -1;
    }

    private static int lomutoPartition(int[] arr, int low, int high) {
        // ⚠️ Use ThreadLocalRandom — NEVER `new Random()` per call
        // (heavy object allocation can turn O(n) Quick Select into a TLE)
        int pivotIndex = low + ThreadLocalRandom.current().nextInt(high - low + 1);
        swap(arr, pivotIndex, high); // Move pivot to the end

        int pivot = arr[high];
        int i = low;                 // i = next slot for an element < pivot
        for (int j = low; j < high; j++) {
            if (arr[j] < pivot) {
                swap(arr, i, j);
                i++;
            }
        }
        swap(arr, i, high);          // pivot to its final sorted position
        return i;
    }

    private static void swap(int[] arr, int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }
}
```

- **Worst Case:** O(n²)

**How it will work for the kth largest element?** For finding the k-th largest element, the Quick Select algorithm needs a slight adjustment. Instead of looking for the kth smallest element, you'll need to **look for the (n-k)-th smallest element**, where n is the size of the array. This essentially flips the problem.

```java
private static int kthSmallest(int[] arr, int k) {
    int low = 0, high = arr.length - 1;
    int kLargestIndex = arr.length - k; // Adjust index for k-th largest
    while (low <= high) {
        int pivotIndex = lomutoPartition(arr, low, high);
        if (pivotIndex == kLargestIndex) {
            return arr[pivotIndex];
        } else if (pivotIndex > kLargestIndex) {
            high = pivotIndex - 1;
        } else {
            low = pivotIndex + 1;
        }
    }
    return -1;
}
```

Note that the quick select algorithm modifies the original array. If you don’t want to modify the original array then you can create a separate copy of the original array.

---

### 🆚 Quick Select vs. PriorityQueue (Heap)

While Quick Select has a better theoretical average time complexity of $O(n)$, in practice (especially on LeetCode), using a **PriorityQueue (Min-Heap/Max-Heap)** is often faster and safer.

| Feature | Quick Select | PriorityQueue (Heap) |
| :--- | :--- | :--- |
| **Average Time** | $O(n)$ | **$O(n \log k)$** |
| **Space** | **$O(1)$** (Iterative) | $O(k)$ |
| **Stability** | Not stable | Not stable |
| **Interview Risk**| High (Easy to bug indexing) | **Low** (Standard Library) |
| **Leecode Perf** | ~50ms - 2400ms (High variance) | **~40ms** (Consistent) |

#### ⚠️ LeetCode Pro-Tip: The "Random" Overhead
In your manual Quick Select implementation, **NEVER** create `new Random()` inside the `partition` method.
*   **Why?** Creating the object is expensive. Doing it for every partition call can turn an $O(n)$ algorithm into a 2000ms+ TLE risk.
*   **Fix:** Use `ThreadLocalRandom.current().nextInt()` or create one `static Random` instance.

> [!TIP]  
> **Which to use?** In a real interview, lead with the **PriorityQueue approach** first. It's concise, hard to mess up, and performs great. Mention Quick Select as an $O(n)$ space optimization.
>
> 🔗 **Learn more:** [PriorityQueue in Java](14_Binary_Heap.md#10-priorityqueue-class-in-java) | [K Largest Elements using Heap](14_Binary_Heap.md#3-k-largest-elements)

<details>
<summary><b>💡 Insight: Quick Select vs. Heap — when to use which</b></summary>

| Scenario | Use | Why |
|---|---|---|
| Single Kth query, average fast | **Quick Select** | O(n) average, O(1) space |
| Streaming / online data | **Min/Max Heap** | Can insert new elements efficiently |
| Multiple Kth queries on same data | **Sort once** | O(n log n) amortized over queries |
| Guaranteed worst-case | **Median-of-Medians** | O(n) worst-case (rarely asked) |

**Quick Select worst case is O(n²)** — happens when pivot is always the min/max (sorted input). Fix with random pivot selection (`swap(arr, low + rand.nextInt(high - low + 1), high)` before calling partition).

LC 215 (Kth Largest): Use Quick Select with Lomuto partition on `arr.length - k`th smallest.

---

</details>
<br/>

---

<a id="16-chocolate-distribution-problem"></a>
## 16. Chocolate Distribution Problem ⚡

The Chocolate Distribution Problem is a classic problem in computer science and optimization. It typically involves distributing a certain number of chocolate packets among children in such a way that the difference between the number of chocolates in the packet with the most chocolates and the packet with the least chocolates is minimized. 🍫

**🎯 Problem:** [GFG - Chocolate Distribution Problem](https://www.geeksforgeeks.org/problems/chocolate-distribution-problem3825/1) ⚡
**LeetCode Equivalent:** [1984 — Minimum Difference Between Highest and Lowest of K Scores](https://leetcode.com/problems/minimum-difference-between-highest-and-lowest-of-k-scores/description/)

**📋 Problem Formulation:**
- **Given:** An array of n packets, where each packet has a certain number of chocolates, and a number m, which represents the number of children.
- **Constraints:** Each child must get exactly one packet, and the number of packets n should be at least as many as the number of children m (i.e., n >= m).
- **Objective:** Distribute the packets such that the difference between the maximum number of chocolates in a packet and the minimum number of chocolates in a packet given to the children is minimized.

**📊 Examples:**
- **Array = {7, 3, 2, 4, 9, 12, 56}, m = 3**  
  **Output:** 2 [as (3, 2, 4)]
- **Array = {3, 4, 1, 9, 56, 7, 9, 12}, m = 5**  
  **Output:** 6 [as (3, 4, 7, 9, 9)]

**🔄 Approach:**

  * **Sort the array** : Sort the array of chocolates.
  * **Find the minimum difference:** Iterate through the array, and for each window of size m, find the difference between the maximum and minimum chocolates. Keep track of the minimum of these differences.

**🔄 Algorithm Visualization:**

```mermaid
flowchart TD
    A["Array: [7, 3, 2, 4, 9, 12, 56]<br/>m = 3"] --> B["Sort: [2, 3, 4, 7, 9, 12, 56]"]
    B --> C["Window 1: [2, 3, 4]<br/>diff = 4 - 2 = 2"]
    C --> D["Window 2: [3, 4, 7]<br/>diff = 7 - 3 = 4"]
    D --> E["Window 3: [4, 7, 9]<br/>diff = 9 - 4 = 5"]
    E --> F["Window 4: [7, 9, 12]<br/>diff = 12 - 7 = 5"]
    F --> G["Window 5: [9, 12, 56]<br/>diff = 56 - 9 = 47"]
    G --> H["Minimum diff = 2"]
    

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class A secondary
    class B warning
    class C success
    class D,E,F,G neutral
    class H success
```

```java
import java.util.Arrays;

public class Test {

    public static void main(String[] args) {
        int[] arr = { 7, 3, 2, 4, 9, 12, 56 };
        int m = 3;
        System.out.println(minDiff(arr, m));
    }

    private static int minDiff(int[] arr, int m) {
        if (m > arr.length) {
            return -1;
        }
        Arrays.sort(arr);
        int res = arr[m - 1] - arr[0];
        for (int i = 1; (i + m - 1) < arr.length; i++) {
            res = Math.min(res, arr[i + m - 1] - arr[i]);
        }
        return res;
    }
}
```

⚡**Time Complexity:** O(n log n)

---

<a id="17-sort-an-array-with-two-types"></a>
## 17. Sort an Array with Two Types 🔥

This problem is asked in different forms. Here are the main 3 popular forms: 🔀

**🎯 Problem:** [GeeksforGeeks - Segregate Even and Odd numbers](https://www.geeksforgeeks.org/problems/segregate-even-and-odd-numbers4629/1)

**1. Segregate Positive and Negative.** Put all negatives first in the sorted array, and then the positives. The order between positive elements and negative elements may change.

- **Array = {15, -3, -2, 18}**  
  **Output:** {-3, -2, 15, 18} or {-2, -3, 18, 15} or ..

**2. Segregate Even and Odd.** Put all even elements first in the sorted array and then the odd elements. The order among odd/events may change.

- **Array = {15, 14, 13, 12}**  
  **Output:** {14, 12, 15, 13}

**3. Sort a Binary Array**

- **Array = {0, 1, 1, 1, 0}**  
  **Output:** {0, 0, 1, 1, 1}

This problem is mainly a variation of the partition of Quick Sort. Hoare or Lomuto partition can solve this in O(n) time and O(1) **💾 Auxiliary Space:**. ⚡

**Algorithm:**
1. Use two pointers: `i` starting from the left and `j` starting from the right.
2. Move `i` rightward until an element belonging to the second group is found; move `j` leftward until an element belonging to the first group is found.
3. Swap the two elements and repeat until the pointers cross.

**🔄 Visualization (Segregate Positive and Negative):**

```mermaid
flowchart LR
    A["Array: [15, -3, -2, 18]"] --> B["i = -1, j = 4"]
    B --> C["Move i: find positive<br/>i = 0 (15 > 0)"]
    C --> D["Move j: find negative<br/>j = 2 (-2 < 0)"]
    D --> E["Swap: [-3, -2, 15, 18]"]
    E --> F["Result: Negatives first"]
    

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class A secondary
    class B warning
    class C,D neutral
    class E danger
    class F success
```

```java
import java.util.Arrays;

public class Test {

    public static void main(String[] args) {
        int[] arr = { -12, 18, -10, 15 };
        segPosNeg(arr);
        System.out.println(Arrays.toString(arr));
        // [-12, -10, 18, 15]
    }

    private static void segPosNeg(int[] arr) {
        int i = -1, n = arr.length, j = n;
        while (true) {
            do {
                i++;
            } while (arr[i] < 0);
            do {
                j--;
            } while (arr[j] > 0);
            if (i >= j) {
                return;
            }
            swap(arr, i, j);
        }
    }

    private static void swap(int[] arr, int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }
}
```

---

<a id="18-dutch-national-flag-algorithm-sort-an-array-with-three-types"></a>
## 18. Dutch National Flag Algorithm (Sort an Array with Three Types) 🔥🔥

**🎯 Problem:** [LeetCode 75 - Sort Colors](https://leetcode.com/problems/sort-colors/description/)

This problem is asked in different forms. Here are the main popular forms:-

**1. Sort an array of 0s, 1s and 2s.**  
- **Array = {0, 1, 0, 2, 1, 2}**  
  **Output:** {0, 0, 1, 1, 2, 2}

**2. Three-way partitioning.** For a given array, partition the array around a pivot. There can be multiple occurrences of this pivot. All occurrences of the pivot should come together. All elements smaller than the pivot should come left side (in any order), and all elements greater than the pivot should come right side.

- **Array = {2, 1, 2, 20, 10, 20, 1}, Pivot = 2**  
  **Output:** {1, 1, 2, 2, 20, 10, 20}

**3. Partition Around a range.** In the below example, all the elements smaller than 5 should come first, elements between 5 to 10 should come, and then elements greater than 10 should come. The order of elements doesn't matter.

- **Array = {10, 5, 6, 3, 20, 9, 40}, Range = [5, 10]**  
  **Output:** {3, 5, 6, 9, 10, 20, 40}

The Dutch National Flag Algorithm is a variation of Hoare's partition.

The Dutch National Flag Algorithm, devised by Edsger Dijkstra, is a clever way to sort an array containing three distinct elements. Imagine you have an array of elements colored red, white, and blue (like the Dutch flag), and you need to sort them in this exact order.

![Dutch National Flag Algorithm](img/dutch_national_flag.png)

**🔄 Algorithm Steps:**

1. **Initialize three pointers:**
   - **low** (starting from the beginning of the array)
   - **mid** (also starting from the beginning)
   - **high** (starting from the end of the array)

2. **Iterate through the array:**
   - If the element at mid is red (0), swap it with the element at low, and increment both low and mid.
   - If the element at mid is white (1), just move mid ahead.
   - If the element at mid is blue (2), swap it with the element at high, and decrement high.

3. **Stop when mid crosses high.**

**🔄 Visualization:**

**① The 0s and 1s (mid = 0 → 2) — a `0` swaps to the front, a `1` just advances `mid`:**

```mermaid
flowchart LR
    A["Array: [0, 1, 0, 2, 1, 2]<br/>low=0, mid=0, high=5"] --> B["mid=0: arr[0]=0<br/>Swap with low, low++, mid++"]
    B --> C["[0, 1, 0, 2, 1, 2]<br/>low=1, mid=1, high=5"]
    C --> D["mid=1: arr[1]=1<br/>mid++"]
    D --> E["[0, 1, 0, 2, 1, 2]<br/>low=1, mid=2, high=5"]
    E --> F["mid=2: arr[2]=0<br/>Swap with low, low++, mid++"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    class A secondary
    class B,D,F warning
    class C,E neutral
```

**② The 2s (mid = 3) — each `2` swaps to the back and `mid` deliberately does *not* advance:**

```mermaid
flowchart LR
    F["mid=2: arr[2]=0<br/>Swap with low, low++, mid++"] --> G["[0, 0, 1, 2, 1, 2]<br/>low=2, mid=3, high=5"]
    G --> H["mid=3: arr[3]=2<br/>Swap with high, high--"]
    H --> I["[0, 0, 1, 2, 1, 2]<br/>low=2, mid=3, high=4"]
    I --> J["mid=3: arr[3]=2<br/>Swap with high, high--"]
    J --> K["[0, 0, 1, 1, 2, 2]<br/>Result: Sorted!"]

    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class F warning
    class G,I neutral
    class H,J danger
    class K success
```

> The `mid=2` step is the hinge. ⚠️ The trap the red nodes expose: on a `2` you swap with `high` and decrement `high` but **leave `mid` alone** — the value swapped in from the back is still unexamined, which is why `mid=3` is processed twice here. Incrementing `mid` on the `2` branch is the single most common bug in this problem.

⚡**Time Complexity:** O(n) with one traversal    
**💾  Auxiliary Space:** O(1)

**1. Sort an array of 0s, 1s and 2s**

```java
import java.util.Arrays;

public class Test {

    public static void main(String[] args) {
        int[] arr = { 0, 1, 0, 2, 1, 2 };
        partition(arr);
        System.out.println(Arrays.toString(arr));
        // [0, 0, 1, 1, 2, 2]
    }

    private static void partition(int[] arr) {
        int low = 0, mid = 0, high = arr.length - 1;
        while (mid <= high) {
            if (arr[mid] == 0) { // Red
                swap(arr, low++, mid++);
            } else if (arr[mid] == 1) { // White
                mid++;
            } else if (arr[mid] == 2) { // Blue
                swap(arr, mid, high--);
            }
        }
    }
}
```

**2. Three-way partitioning**

```java
public class PartitionExample {
    public static void main(String[] args) {
        int[] arr = { 2, 1, 2, 20, 10, 20, 1 };
        int pivot = 2;
        partition(arr, pivot);
        System.out.println(Arrays.toString(arr)); // [1, 1, 2, 2, 20, 10, 20]
    }

    private static void partition(int[] arr, int pivot) {
        int low = 0, mid = 0, high = arr.length - 1;

        while (mid <= high) {
            if (arr[mid] < pivot) {
                swap(arr, low++, mid++);
            } else if (arr[mid] == pivot) {
                mid++;
            } else if (arr[mid] > pivot) {
                swap(arr, mid, high--);
            }
        }
    }
}
```

---

<a id="19-minimum-difference-in-an-array"></a>
## 19. Minimum Difference in an Array ⚡

For a given array, find the minimum difference between any two elements. 🔍

**🎯 Problem:** [LeetCode 1200 - Minimum Absolute Difference](https://leetcode.com/problems/minimum-absolute-difference/description/)

**📊 Examples:**
- **Array = {1, 8, 12, 5, 18}**  
  **Minimum difference = 3** (for 8 & 5)
- **Array = {8, 15}**  
  **Minimum difference = 7**
- **Array = {8, -1, 0, 3}**  
  **Minimum difference = 1** (for -1 & 0)
- **Array = {10}**  
  **Minimum difference = Infinite**

**Naive Solution:**

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 1, 8, 12, 5, 18 };
        System.out.println(minimumDifference(arr));
    }

    private static int minimumDifference(int[] arr) {
        int res = Integer.MAX_VALUE;
        for (int i = 1; i < arr.length; i++) {
            for (int j = 0; j < i; j++) {
                res = Math.min(res, Math.abs(arr[j] - arr[i]));
            }
        }
        return res;
    }
}
```

⚡**Time Complexity:** O(n²)

We can find out the minimum difference only within the value of the closest elements. Therefore if we sort the array, then it will lot easier to compare the adjusted elements: 💡

1. Sort the array
2. Compute the difference between the adjacent elements.
3. Return the minimum difference.

**🔄 Visualization:**

```mermaid
flowchart TD
    A["Array: [1, 8, 12, 5, 18]"] --> B["Sort: [1, 5, 8, 12, 18]"]
    B --> C["Compare adjacent pairs:<br/>|1-5| = 4<br/>|5-8| = 3<br/>|8-12| = 4<br/>|12-18| = 6"]
    C --> D["Minimum difference = 3"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class A secondary
    class B warning
    class C neutral
    class D success
```

```java
private static int minimumDifference(int[] arr) {
    int res = Integer.MAX_VALUE;

    Arrays.sort(arr);

    for (int i = 0; i < arr.length - 1; i++) {
        res = Math.min(res, Math.abs(arr[i + 1] - arr[i]));
    }

    return res;
}
```

⚡**Time Complexity:** O(n log n)

---

<a id="20-merge-overlapping-intervals"></a>
## 20. Merge Overlapping Intervals 🔥🔥

Given a collection of intervals, merge all overlapping intervals. 🔗  
**🎯 Problem:** [LeetCode 56 - Merge Intervals](https://leetcode.com/problems/merge-intervals/) 🔥🔥

**📊 Examples:**
- **Input: { {1, 3}, {2, 6}, {8, 10}, {15, 18} }**  
  **Output: { {1, 6}, {8, 10}, {15, 18} }**

**💡 Explanation:**
- Intervals {1, 3} and {2, 6} overlap and are merged into {1, 6}.
- Intervals {8, 10} and {15, 18} do not overlap and remain as is.

**📋 Constraints:**
- All intervals are represented as pairs of integers [start, end].
- The intervals are not necessarily sorted initially.

**📊 More Examples:**
- **Input = { {1, 3}, {2, 4}, {5, 7}, {6, 8} }**  
  **Output = { {1, 4}, {5, 8} }**
- **Input = { {7, 9}, {6, 10}, {4, 5}, {1, 3}, {2, 4} }**  
  **Output = { {1, 5}, {6, 10} }**

**How to check if two intervals overlap?**  
i1 = {5, 10}, i2 = {1, 7}  
If the larger of one pair (7) lies between the other pair (l1) then they overlap. Here 7 >= 5 and 7 <= 10. Another example is: i1 = {10, 20}, i2 = {5, 15}. Here, 15 >= 10 and 15 <= 20.

In case of two interval overlap, the new interval becomes (since they are sorted by start time):  
`start` remains the same (as it is already the minimum).  
`end = max(i1[1], i2[1])`

**Algorithm:**
1. Sort intervals by their start time (`i[0]`).
2. Traverse left to right; if the current interval overlaps with the previous merged interval (`currentStart <= previousEnd`), merge them by extending the `end` of the previous interval.
3. If no overlap, add the current interval as a new entry in the list of merged intervals.

**🔄 Visualization:**

```mermaid
flowchart TD
    A["Intervals: [[1,3], [2,6], [8,10], [15,18]]"] --> B["Sort by start: [[1,3], [2,6], [8,10], [15,18]]"]
    B --> C["Compare [1,3] & [2,6]<br/>2 <= 3: Overlap!"]
    C --> D["Merge: [1, max(3,6)] = [1,6]"]
    D --> E["Compare [1,6] & [8,10]<br/>8 > 6: No overlap"]
    E --> F["Compare [8,10] & [15,18]<br/>15 > 10: No overlap"]
    F --> G["Result: [[1,6], [8,10], [15,18]]"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class A secondary
    class B,D warning
    class C danger
    class E,F neutral
    class G success
```

```java
import java.util.Arrays;
import java.util.ArrayList;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        int[][] intervals = {
                { 1, 3 },
                { 2, 6 },
                { 8, 10 },
                { 15, 18 }
        };
        System.out.println("Input:  " + Arrays.deepToString(intervals));
        int[][] mergedIntervals = mergeIntervals(intervals);
        System.out.println("Output: " + Arrays.deepToString(mergedIntervals));
    }

    public static int[][] mergeIntervals(int[][] intervals) {
        if (intervals.length <= 1) {
            return intervals;
        }

        // 1. Sort intervals by their start time
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

        List<int[]> result = new ArrayList<>();
        int[] currentInterval = intervals[0];
        result.add(currentInterval);

        for (int[] interval : intervals) {
            int currentEnd = currentInterval[1];
            int nextStart = interval[0];
            int nextEnd = interval[1];

            if (currentEnd >= nextStart) {
                // Overlapping intervals: extend the end of the current interval
                currentInterval[1] = Math.max(currentEnd, nextEnd);
            } else {
                // Non-overlapping interval: move pointer and add to result
                currentInterval = interval;
                result.add(currentInterval);
            }
        }

        return result.toArray(new int[result.size()][]);
    }
}
```

⚡**Time Complexity:** O(n log n) because of sorting (n log n) + linear traversal (n).

---

<a id="21-meeting-maximum-guests"></a>
## 21. Meeting Maximum Guests 🔥

This problem involves finding the maximum number of guests present at the same time during an event, given their arrival and departure times. 👥

**🎯 Problem:** [1353. Maximum Number of Events That Can Be Attended](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended/)

**📋 Given:**
- **arrival:** An array of times at which guests arrive.
- **departure:** An array of times at which guests leave.

**📊 Task:** Find the maximum number of guests present at the event at the same time and the time at which the maximum number of guests are present.

**💡 Note:** For simplicity, we will be using 940 instead of 9:40. 0 <= arr[i], dep[] <= 2359

**📊 Examples:**
- **Input:**
  - arrival = {900, 940}
  - departure = {1000, 1030}
- **Output:**
  - Maximum number of guests: 2
  - Time: 9:40 to 10:00

**📊 More Examples:**
- **Arrival = {800, 700, 600, 500}**  
  **Departure = {840, 820, 830, 530}**  
  **Maximum guests = 3** (time: 8:00 to 8:20)
- **Arrival = {900, 940, 950, 1100, 1500, 1800}**  
  **Departure = {910, 1200, 1120, 1130, 1900, 2000}**  
  **Maximum guests = 3** (time: 11:00 to 11:20)

**Algorithm:**
1. Sort both the arrival and departure arrays independently.
2. Use two pointers to merge-traverse both arrays: if the next event is an arrival, increment the guest count; if it is a departure, decrement it.
3. Track the maximum guest count seen during the traversal.

**🔄 Visualization:**

```mermaid
flowchart TD
    A["Arrival: [800, 700, 600, 500]<br/>Departure: [840, 820, 830, 530]"] --> B["Sort both arrays:<br/>Arrival: [500, 600, 700, 800]<br/>Departure: [530, 820, 830, 840]"]
    B --> C["Merge process:<br/>500: +1 guest (total: 1)<br/>530: -1 guest (total: 0)<br/>600: +1 guest (total: 1)<br/>700: +1 guest (total: 2)<br/>800: +1 guest (total: 3)<br/>820: -1 guest (total: 2)<br/>830: -1 guest (total: 1)<br/>840: -1 guest (total: 0)"]
    C --> D["Maximum guests = 3<br/>Time: 800 to 820"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class A secondary
    class B warning
    class C neutral
    class D success
```

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arrival = { 800, 700, 600, 500 };
        int[] departure = { 840, 820, 830, 530 };
        System.out.println(maxGuest(arrival, departure)); // 3
    }

    private static int maxGuest(int[] arrival, int[] departure) {
        Arrays.sort(arrival);
        Arrays.sort(departure);

        // in arrival start from 1st entry
        int i = 1, maxGuest = 1, currentGuest = 1;
        // in departure start from 0 index
        int j = 0, n = arrival.length;

        // merge both array
        while (i < n && j < n) {
            if (arrival[i] <= departure[j]) {
                currentGuest++;
                i++;
            } else {
                currentGuest--;
                j++;
            }
            maxGuest = Math.max(maxGuest, currentGuest);
        }
        return maxGuest;
    }
}
```

⚡**Time Complexity:** O(n log n) because of sorting (n log n) + linear traversal (m + n).

---

<a id="22-cycle-sort-algorithm"></a>
## 22. Cycle Sort Algorithm ⚡

Cycle Sort is an in-place, non-comparison-based sorting algorithm, and it's ideal for situations where memory writes are expensive. The key idea is to place elements directly into their correct positions. 🔄

**📊 Properties:**
- ⚡**Time Complexity:** The worst-case ⚡**Time Complexity:** is O(n²).
- **Specialty:** It does minimum memory writes (compared to other sorting algorithms) and can be useful for cases where memory writing is costly.
- **Stability & Space:** It is in place and not stable.
- **Use Case:** It is useful to solve questions like **finding the minimum swaps required to sort an array**.

Steps:-

  1. For each cycle:

  * Start with the element at the current index.
  * Find the correct position of this element by counting how many elements are smaller than it.
  * If the element is already in the correct position, skip it.
  * Otherwise, place it into the correct position and continue to place elements from this position until the cycle is complete.

  1. Repeat for all cycles in the array.

Example:- 20 40 50 10 30  
Item = 20, find its correct and place it, get the previous suited element as the item.  
1st cycle, 20 20 50 10 30, item = 40  
2nd cycle, 20 20 50 40 30, item = 10  
3rd cycle, 10 20 50 40 30, item = 20  
20 is already in the correct position, therefore move to the next element => item = 50  
4th cycle, 10 20 50 40 50, item = 30  
5th cycle, 10 20 30 40 50, item = 40  
40 is already in the correct position, therefore move to the next element => item = 50  
50 is already in the correct position, and there are no more elements in the array.

Cycle sort algorithm implementation considering the array does not contain duplicate elements.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 20, 40, 50, 10, 30 };
        cycleSortDistinct(arr);
        System.out.println(Arrays.toString(arr)); 
    }

    private static void cycleSortDistinct(int[] arr) {
        int n = arr.length;
        for (int cs = 0; cs < n - 1; cs++) {
            int item = arr[cs];
            int pos = cs;

            // Find the position where we should put the element
            for (int i = cs + 1; i < n; i++) {
                if (arr[i] < item) {
                    pos++;
                }
            }

            // If the item is already in the correct position
            if (pos == cs) {
                continue;
            }

            // Otherwise, put the item to its correct position
            while (item == arr[pos]) {
                pos++;
            }
            if (pos != cs) {
                int temp = item;
                item = arr[pos];
                arr[pos] = temp;
            }

            // Rotate rest of the cycle
            while (pos != cs) {
                pos = cs;
                for (int i = cs + 1; i < n; i++) {
                    if (arr[i] < item) {
                        pos++;
                    }
                }
                while (item == arr[pos]) {
                    pos++;
                }
                if (pos != cs) {
                    int temp = item;
                    item = arr[pos];
                    arr[pos] = temp;
                }
            }
        }
    }
}
```

Cycle sort algorithm implementation considering array contains duplicate elements.

When dealing with duplicates, Cycle Sort requires some tweaks to handle repeated elements correctly:

  * **Detection of Duplicates** : When placing an element in its correct position, skip over duplicate elements to avoid unnecessary swaps and cycles.
  * **Handling Cycles** : Instead of cycling through positions blindly, check if the position is already correct before swapping, and ensure duplicates don’t cause infinite loops.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 10, 5, 10, 30, 40, 20, 5, 30 };
        System.out.println("Minimum swap required: " + cycleSort(arr));
        System.out.println(Arrays.toString(arr));
    }

    public static int cycleSort(int[] arr) {
        int n = arr.length, swapCount = 0;

        for (int cs = 0; cs < n - 1; cs++) {
            int item = arr[cs];
            int pos = findPosition(arr, cs, n, item);

            // Already in the right place — no cycle to process
            if (pos == cs) continue;

            // Walk the cycle: place `item`, pick up whatever was there, repeat
            do {
                while (item == arr[pos]) pos++; // skip duplicates
                int temp = arr[pos];
                arr[pos] = item;
                item = temp;
                swapCount++;
                pos = findPosition(arr, cs, n, item);
            } while (pos != cs);
        }
        return swapCount;
    }

    // Position of `item` relative to cs = count of elements after cs that are smaller
    private static int findPosition(int[] arr, int cs, int n, int item) {
        int pos = cs;
        for (int i = cs + 1; i < n; i++) {
            if (arr[i] < item) pos++;
        }
        return pos;
    }
}
```

Output:-

Minimum swap required: 6  
[5, 5, 10, 10, 20, 30, 30, 40]

---

<a id="23-heap-sort-algorithm"></a>
## 23. Heap Sort Algorithm ⚡

The basic idea of heap sort is based on the selection sort algorithm where we first the maximum element and swap it with the last element. In the selection sort, we do a linear search to find the maximum element therefore the ⚡**Time Complexity:** of the selection sort becomes O(n²). Heap sort uses max heap data structure to find the maximum element therefore its ⚡**Time Complexity:** becomes O(n log n).

In heap sort, we restructure the array, so that the array can form a max heap. Building a max heap from a random array takes O(n) time. After forming the max heap, we swap the last element with the root of the max heap, and then we Heapfiy the root.

If we want to sort the array in increasing order then we use max heap, and if we want to sort the array in decreasing order then we use min heap.

Here’s a step-by-step explanation of how Heap Sort works:

  1. Build a Max Heap: Convert the array into a Max Heap, where the largest element is at the root. This process ensures that the parent node is always greater than or equal to its child nodes.
  2. Extract Elements:

  * Swap the root (largest element) with the last element of the heap.
  * Reduce the heap size by one and heapify the root element to maintain the Max Heap property.
  * Repeat this process until all elements are extracted and the heap size is reduced to one.

Algorithm Steps:-

  1. Build a Max Heap from the input data.
  2. Repeat the following until the heap size is greater than 1:

  * Swap the root of the heap with the last element.
  * Reduce the size of the heap by one.
  * Heapify the root element.

<img src="img/heap_sort_build_extract.png" alt="Heap Sort — Build Max-Heap phase and Extract phase with sorted region growing" width="700">

```java
public class HeapSort {
    public void sort(int arr[]) {
        int n = arr.length;

        // Build max heap
        for (int i = n / 2 - 1; i >= 0; i--) {
            heapify(arr, n, i);
        }

        // One by one extract an element from heap
        for (int i = n - 1; i > 0; i--) {
            // Move current root to end
            int temp = arr[0];
            arr[0] = arr[i];
            arr[i] = temp;

            // Call max heapify on the reduced heap
            heapify(arr, i, 0);
        }
    }

    void heapify(int arr[], int n, int i) {
        int largest = i;
        int left = 2 * i + 1;
        int right = 2 * i + 2;

        // If left child is larger than root
        if (left < n && arr[left] > arr[largest]) {
            largest = left;
        }

        // If right child is larger than largest so far
        if (right < n && arr[right] > arr[largest]) {
            largest = right;
        }

        // If largest is not root
        if (largest != i) {
            int swap = arr[i];
            arr[i] = arr[largest];
            arr[largest] = swap;

            // Recursively heapify the affected sub-tree
            heapify(arr, n, largest);
        }
    }

    public static void main(String[] args) {
        int arr[] = {12, 11, 13, 5, 6, 7};
        HeapSort heapSort = new HeapSort();
        heapSort.sort(arr);

        System.out.println("Sorted array is:");
        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + " ");
        }
    }
}
```

**Advantages** :

  * Efficiency: Heap Sort has a ⚡**Time Complexity:** of O(n log n) for all cases (best, average, and worst).
  * In-place Sorting: It does not require additional memory for sorting (except for the input array).

**Disadvantages:**

- **Not Stable:** Heap Sort is not a stable sort, meaning that the relative order of equal elements is not preserved.

**💡 Key Points:**

- Heap Sort is particularly useful when dealing with large datasets where memory usage needs to be minimized.
- Heap Sort can be mainly seen as an improvement of the selection sort. It uses heap data structure and the concept of selection sort. ⚡**Time Complexity:** O(n log n).
- Merge sort takes O(n log n) in worst case, quick sort takes O(n log n) on average case, heap sort takes O(n log n) in all cases.
- When we compare Heap sort with merge sort and quick sort, the constant hidden in heap sort is higher than merge sort and quick sort. In practice, merge sort and quick sort takes less time compared to heap sort. Merge sort and Quick sort are used more in practice.
- However, there are hybrid algorithms like **Intro Sort** which are based on quick sort but also use heap sort. Quick sort may go beyond O(n log n) in certain cases and recursion depth becomes more than O(n log n). Intro sort switches to heap sort when the recursion depth goes beyond O(n log n). Intro sort is used in the C++ standard library. In libraries, heap sort alone is not used, however, it is used as a hybrid algorithm.

---

<a id="24-counting-sort-algorithm"></a>
## 24. Counting Sort Algorithm 🔥

It is a linear time algorithm for the cases when our input is in the small range. For example we have N elements and elements are from 0 to k-1 then it will take O(N + K) times to sort them. It never compares items with each other.

Example:-  
Array = {1, 4, 4, 1, 0, 1}  
K = 5  
Sorted Array = {0, 1, 1, 1, 4, 4}

Array = {2, 1, 8, 9, 4}  
K = 10  
Sorted Array = {1, 2, 4, 8, 9}

**🔄 Visualization:**

```mermaid
flowchart TD
    A["Array: [1, 4, 4, 1, 0, 1]<br/>K = 5"] --> B["Count array:<br/>[1, 3, 0, 0, 2]"]
    B --> C["Index: 0 appears 1 time<br/>Index: 1 appears 3 times<br/>Index: 4 appears 2 times"]
    C --> D["Build output:<br/>Place 0 once<br/>Place 1 three times<br/>Place 4 twice"]
    D --> E["Sorted: [0, 1, 1, 1, 4, 4]"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class A secondary
    class B,D warning
    class C neutral
    class E success
```

<img src="img/counting_sort_cumulative_placement.png" alt="Counting Sort — cumulative count array and right-to-left placement for stability" width="700">

Naive Solution:-

  * Create an empty array (count) of size k.
  * Count the elements and assign them to count[i].
  * Use this count array to replace the original array elements.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int arr[] = { 1, 4, 4, 1, 0, 1 };
        int k = 5;
        countingSort(arr, k);
        System.out.println(Arrays.toString(arr));
        // [0, 1, 1, 1, 4, 4]
    }

    private static void countingSort(int[] arr, int k) {
        int[] count = new int[k];
        for (int a : arr) {
            count[a]++;
        }

        int index = 0;
        for (int i = 0; i < k; i++) {
            for (int j = 0; j < count[i]; j++) {
                arr[index] = i;
                index++;
            }
        }
    }
}
```

Overall ⚡**Time Complexity:** O(n + k)

**Problem with this approach** : It can’t be used as a general-purpose algorithm for sorting objects with multiple members, like sorting an array of students by marks.

General Purpose Implementation

  * **Find the Range** : Determine the range of the input data (i.e., find the maximum and minimum values).
  * **Create Count Array** : Create a count array to store the frequency of each unique element in the input array.
  * **Cumulative Count** : Modify the count array by adding the count of the previous element to the current element. This step ensures that each position in the count array contains the actual position of the element in the sorted array.
  * **Build the Output Array** : Traverse the input array from right to left and place each element in its correct position in the output array using the count array.
  * **Copy the Output Array** : Copy the sorted elements from the output array back to the original array.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int arr[] = { 5, 6, 5, 2 };
        int k = 7;
        countingSort(arr, k);
        System.out.println(Arrays.toString(arr));
        // [2, 5, 5, 6]
    }

    private static void countingSort(int[] arr, int k) {
        int n = arr.length;
        // Create count array with size (k + 1)
        int[] count = new int[k + 1];

        // Store the count of each element
        for (int a : arr) {
            count[a]++;
        }

        // Store the cumulative count
        for (int i = 1; i <= k; i++) {
            count[i] += count[i - 1];
        }

        // find the index of each element and place it in the output array
        int[] output = new int[n];
        for (int i = n - 1; i >= 0; i--) {
            output[count[arr[i]] - 1] = arr[i];
            count[arr[i]]--;
        }

        // copy the sorted elements back to the original array
        for (int i = 0; i < n; i++) {
            arr[i] = output[i];
        }
    }
}
```

While placing the elements we have used `i = n - 1` which will make the resultant array as stable.

**💡 Important Points about Counting Sort:**

- Not a comparison-based algorithm.
- ⚡**Time Complexity:** O(n + k)
- **💾  Auxiliary Space:** O(n + k)
- Stable
- Used as a subroutine in Radix Sort.

**Disadvantages:**

- **Limited Range:** Counting Sort is only efficient when the range of the input data (i.e., the difference between the maximum and minimum values) is not significantly larger than the number of elements.
- **💾  Auxiliary Space:** It requires additional memory for the count array, which can be problematic for large ranges.

**Extend the given implementation to work for an arbitrary range of size K**

For that, we have to determine the minimum and maximum values in the input array to calculate the range and calculate an offset to handle negative numbers.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 4, 2, -2, 8, 3, -3, 1 };
        countingSort(arr);
        System.out.println(Arrays.toString(arr));
        // [-3, -2, 1, 2, 3, 4, 8]
    }

    private static void countingSort(int[] arr) {
        int n = arr.length;

        // Find minimum and maximum elements
        int max = arr[0], min = arr[0];
        for (int k : arr) {
            max = Math.max(max, k);
            min = Math.min(min, k);
        }

        // Calculate the range and offset
        int range = max - min + 1;
        int offset = -min;

        // Create count array with size = range
        int[] count = new int[range];

        // Store the count of each element
        for (int a : arr) {
            count[a + offset]++;
        }

        // Store the cumulative count
        for (int i = 1; i < range; i++) {
            count[i] += count[i - 1];
        }

        // find the index of each element and place it in the output array
        int[] output = new int[n];
        for (int i = n - 1; i >= 0; i--) {
            output[count[arr[i] + offset] - 1] = arr[i];
            count[arr[i] + offset]--;
        }

        // copy the sorted elements back to the original array
        for (int i = 0; i < n; i++) {
            arr[i] = output[i];
        }
    }
}
```

---

<a id="25-radix-sort-algorithm"></a>
## 25. Radix Sort Algorithm ⚡

Like counting sort, radix sort is also a linear time algorithm that can be used if the data is within a limited range. The question arises: If counting sort is already there, why do we need Radix sort? Counting sort takes O(n + k). If k = n2, it will take O(n2), which is worse than standard comparison-based algorithms like Merge sort and Heap sort. Radix Sort supports linear time O(n) even for a larger range. 🔢

It uses counting sort as a subroutine. It is also a non-comparison-based sorting algorithm. Steps:-

  * Determine the Maximum Number of Digits: Find the maximum number in the array to determine the number of digits in the largest number.
  * Sort by Each Digit: Starting from the least significant digit, sort the array based on each digit using a stable sorting algorithm (typically Counting Sort).
  * Repeat for Each Digit: Repeat the sorting process for each digit until all digits have been processed.

**📊 Example:**

- **Array** = {319, 212, 6, 8, 100, 50}
- Make the same number of digits by re-writing numbers with leading zeros: {319, 212, 006, 008, 100, 050}
- **Stable sort by last digit (LSD):** {100, 050, 212, 006, 008, 319}
- **Stable sort by middle digit:** {100, 006, 008, 212, 319, 050}
- **Stable sort by first digit:** {006, 008, 050, 100, 212, 319}

**🔄 Visualization:**

```mermaid
flowchart TD
    A["Array: [319, 212, 6, 8, 100, 50]"] --> B["Pad with zeros:<br/>[319, 212, 006, 008, 100, 050]"]
    B --> C["Sort by LSD (ones):<br/>[100, 050, 212, 006, 008, 319]"]
    C --> D["Sort by middle digit:<br/>[100, 006, 008, 212, 319, 050]"]
    D --> E["Sort by MSD (hundreds):<br/>[006, 008, 050, 100, 212, 319]"]
    E --> F["Final: [6, 8, 50, 100, 212, 319]"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class A secondary
    class B warning
    class C,D,E neutral
    class F success
```

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 319, 212, 6, 8, 100, 50 };
        radixSort(arr);
        System.out.println(Arrays.toString(arr));
        // [6, 8, 50, 100, 212, 319]
    }

    private static void radixSort(int[] arr) {
        int max = arr[0];
        for (int k : arr) {
            max = Math.max(max, k);
        }
        for (int exp = 1; max / exp > 0; exp = exp * 10) {
            countingSort(arr, arr.length, exp);
        }
    }

    private static void countingSort(int[] arr, int n, int exp) {
        int[] count = new int[10];
        for (int a : arr) {
            count[(a / exp) % 10]++;
        }

        for (int i = 1; i < 10; i++) {
            count[i] += count[i - 1];
        }

        int[] output = new int[n];
        for (int i = n - 1; i >= 0; i--) {
            output[count[(arr[i] / exp) % 10] - 1] = arr[i];
            count[(arr[i] / exp) % 10]--;
        }

        for (int i = 0; i < n; i++) {
            arr[i] = output[i];
        }
    }
}
```

**Advantages:**

- **Efficiency:** Radix Sort has a ⚡**Time Complexity:** of O(nk), where n is the number of elements and k is the number of digits in the largest number.
- **Stability:** Radix Sort is stable, meaning it maintains the relative order of equal elements.

**Disadvantages:**

- **💾  Auxiliary Space:** Requires additional memory for counting arrays and output arrays.
- **Applicability:** Best suited for sorting numbers or fixed-length strings.

Radix Sort is particularly effective when dealing with large datasets of fixed-size keys (like integers).

---

<a id="26-bucket-sort-algorithm"></a>
## 26. Bucket Sort Algorithm ⚡

- Consider a situation where we have numbers uniformly distributed in the range from 1 to 10^8. Then how do we sort them efficiently? 🪣
- Consider another situation where we have floating point numbers uniformly distributed in the range from 0.0 (inclusive) to 1.0 (exclusive).

**Meaning of Uniformly Distributed**

What is the meaning of uniformly distributed here? When numbers are uniformly distributed, it means that each number within the specified range has an equal probability of occurring. In other words, the numbers are spread evenly across the entire range.

Imagine you have 10 numbers in the range from 1 to 100. If these numbers are uniformly distributed, you might get a list like this: 10, 20, 30, 40, 50, 60, 70, 80, 90, 100. In this list, each number is evenly spaced by 10 units apart, covering the entire range from 1 to 100.

For floating point numbers uniformly distributed in the range from 0.0 to 1.0, you might get: 0.05, 0.15, 0.25, 0.35, 0.45, 0.55, 0.65, 0.75, 0.85, 0.95. Here, each number is evenly spaced by 0.1 units, covering the entire range from 0.0 to 1.0.

This property makes Bucket Sort particularly effective, as it ensures that elements are evenly distributed into the buckets, leading to balanced and efficient sorting.

**Bucket Sort**

Bucket Sort is an efficient algorithm for sorting numbers that are uniformly distributed across a range. It works by dividing the data into several buckets, then individually sorting each bucket, and finally merging the sorted buckets back together. 🪣

**🔄 Visualization:**

```mermaid
flowchart TD
    A["Array: [20, 88, 70, 85, 75, 95, 18, 82, 60]<br/>Range: 0-99"] --> B["Create buckets:<br/>0-19, 20-39, 40-59, 60-79, 80-99"]
    B --> C["Distribute:<br/>Bucket 0: [18]<br/>Bucket 1: [20]<br/>Bucket 2: []<br/>Bucket 3: [60, 70, 75]<br/>Bucket 4: [82, 85, 88, 95]"]
    C --> D["Sort each bucket:<br/>Bucket 0: [18]<br/>Bucket 1: [20]<br/>Bucket 3: [60, 70, 75]<br/>Bucket 4: [82, 85, 88, 95]"]
    D --> E["Concatenate:<br/>[18, 20, 60, 70, 75, 82, 85, 88, 95]"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class A secondary
    class B,D warning
    class C neutral
    class E success
```

**🔄 Steps of Bucket Sort:**

1. **Create Buckets:** Divide the input data into a number of buckets. The number of buckets can be chosen based on the data or a fixed size.
2. **Distribute Elements:** Place each element in the corresponding bucket based on a hashing function or the value range.
3. **Sort Each Bucket:** Sort the elements in each bucket. You can use another sorting algorithm like Insertion Sort, which is efficient for small datasets.
4. **Concatenate Buckets:** Merge all the sorted buckets to form the final sorted array.

**📊 Example:**

- **Input Array:** 20, 88, 70, 85, 75, 95, 18, 82, 60
- **Range:** 0 to 99
- **Buckets:** 0-19, 20-39, 40-59, 60-79, 80-99
- Put array elements in their appropriate bucket & sort each bucket:
  - Bucket 0: 18
  - Bucket 1: 20
  - Bucket 2: (empty)
  - Bucket 3: 60, 70, 75
  - Bucket 4: 82, 85, 88, 95
- **Result:** 18, 20, 60, 70, 75, 82, 85, 88, 95

To sort each bucket we can use any standard algorithm. If we ensure that each bucket will have less number of elements then we can use insertion sort.

If the data is uniformly distributed then the only thing to do is:- put elements in the appropriate bucket, every bucket will have only 1 element, so sorting is not required, just collect them. With this, it will have O(n) time.

This algorithm might work really bad when data is not uniformly distributed. In that case, multiple buckets will have multiple elements and each bucket is going to call some standard sorting algorithm.

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 38, 27, 43, 3, 9, 82, 10 };
        bucketSort(arr, 5);
        System.out.println(Arrays.toString(arr));
        // [3, 9, 10, 27, 38, 43, 82]
    }

    private static void bucketSort(int[] arr, int bucketCount) {
        if (arr.length == 0) {
            return;
        }

        // Create buckets
        ArrayList<Integer>[] buckets = new ArrayList[bucketCount];
        for (int i = 0; i < bucketCount; i++) {
            buckets[i] = new ArrayList<>();
        }

        // Determine the range
        int max = arr[0], min = arr[0];
        for (int i : arr) {
            max = Math.max(max, i);
            min = Math.min(min, i);
        }
        int range = max - min + 1;

        // Distribute elements into buckets
        for (int i : arr) {
            int bucketIndex = (i - min) / (range / bucketCount);
            buckets[bucketIndex].add(i);
        }

        // Sort each bucket and concatenate results
        int idx = 0;
        for (ArrayList<Integer> bucket : buckets) {
            if (bucket.size() > 1) {
                Collections.sort(bucket);
            }
            for (int i : bucket) {
                arr[idx++] = i;
            }
        }

    }
}
```

Example Code for Floating-Point Numbers:-

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;

public class Test {
    public static void main(String[] args) {
        float[] arr = { 0.42f, 0.32f, 0.23f, 0.52f, 0.25f, 0.47f, 0.51f };
        bucketSort(arr, 10);
        System.out.println(Arrays.toString(arr));
        // [0.23, 0.25, 0.32, 0.42, 0.47, 0.51, 0.52]
    }

    private static void bucketSort(float[] arr, int bucketCount) {
        if (arr.length == 0) {
            return;
        }

        // Create buckets
        ArrayList<Float>[] buckets = new ArrayList[bucketCount];
        for (int i = 0; i < bucketCount; i++) {
            buckets[i] = new ArrayList<>();
        }

        // Distribute elements into buckets
        for (float i : arr) {
            int bucketIndex = (int) (i * bucketCount);
            buckets[bucketIndex].add(i);
        }

        // Sort each bucket and concatenate results
        int idx = 0;
        for (ArrayList<Float> bucket : buckets) {
            if (bucket.size() > 1) {
                Collections.sort(bucket);
            }
            for (float i : bucket) {
                arr[idx++] = i;
            }
        }

    }
}
```

⚡**Time Complexity:**

- **Best Case:** O(n + k), where k is the number of buckets. This occurs when the input data is uniformly distributed, leading to evenly filled buckets.
- **Average Case:** O(n + k * (log(k))), when the distribution of elements across the buckets is fairly even.
- **Worst Case:** O(n²), if all elements end up in a single bucket, making Bucket Sort equivalent to performing a single sorting algorithm on the entire array. If we use insertion sort to sort individual buckets then O(n²). If we use O(n * log n) algorithm to sort the individual buckets, then O(n * log n).

---

<a id="27-overview-of-the-sorting-algorithm"></a>
## 27. Overview of the Sorting Algorithm 🔥

**In which special case, which sorting algorithm should be used:**

1. **Binary Array:** **Partition of Quick Sort** (Lomuto, Hoare, Naive)
2. **Array with three values:** **Partition of Quick Sort** (Lomuto, Hoare, Naive)
3. **Array with size N and small ranged values:** **Counting Sort**
4. **Array with size N and range is of size N² or N³ or closer:** **Radix Sort**
5. **An array of uniformly distributed data over a range:** **Bucket Sort**
6. **When memory writes are costly:** **Selection Sort** or **Cycle Sort**
7. **When only adjacent swaps are allowed:** **Bubble Sort**. The Bubble Sort’s advanced & better version is **Cocktail Sort**.
8. **When array size is small:** **Insertion Sort**
9. **When available extra memory is less (on embedded systems or small devices):** **Shell Sort**. It takes O(n × (log n)²).

**General Purpose Sorting Algorithms** (when we don’t know anything about the input data):

1. **Merge Sort**
2. **Heap Sort**
3. **Quick Sort**

It is mathematically proven that when we don’t know anything about the input data then it will **take at least O(n * log n) time to sort the data**.

Merge and Quick Sort are divide-and-conquer algorithms. Merge sort is stable but Heap and Quick sort are not stable.

**Hybrid Algorithms** (Used in libraries):

1. **TimSort** in Python (Insertion Sort & Merge Sort). It uses Merge sort for general purposes, and when input becomes small in a recursive call then it uses Insertion sort.
2. **IntroSort** in C++ library (Quick Sort, Heap Sort, and Insertion Sort). In general, it uses Quick Sort, when the Quick Sort is doing many unfair partitioning (the number of recursion calls is going beyond log n) then it switches to Heap Sort. When the array size becomes small then it uses insertion sort.

C++ also has a **stable_sort()** function which is internally implemented using merge sort because merge sort is a stable sorting algorithm.

<img src="img/sorting_complexity_comparison_chart.png" alt="Sorting Algorithm Complexity Comparison — time/space/stable/in-place for all 8 algorithms" width="700">

---

<a id="28-quick-reference--all-practice-problems"></a>
## 28. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode**, **GeeksforGeeks**, and **Naukri** problem referenced in this document, organized by topic.

### 🟢 Fundamentals (Sorting Algorithms)

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [Bubble Sort](https://www.geeksforgeeks.org/problems/bubble-sort/1) | GFG | 🟢 Easy | [§4 Bubble Sort](#4-bubble-sort-algorithm) | Low 🔵 |
| 2 | [Selection Sort](https://www.geeksforgeeks.org/problems/selection-sort/1) | GFG | 🟢 Easy | [§5 Selection Sort](#5-selection-sort-algorithm) | Low 🔵 |
| 3 | [Insertion Sort](https://www.geeksforgeeks.org/problems/insertion-sort/1) | GFG | 🟢 Easy | [§6 Insertion Sort](#6-insertion-sort-algorithm) | Medium 💡 |
| 4 | [Quick Sort](https://www.geeksforgeeks.org/problems/quick-sort/1) | GFG | 🟡 Medium | [§14 Quick Sort](#14-quick-sort-algorithm) | High 🔥 |

### 🟡 Basic Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 5 | [905 — Sort Array By Parity](https://leetcode.com/problems/sort-array-by-parity/description/) | LC | 🟢 Easy | [§3 Sorting in Java](#3-sorting-in-java) | Medium 💡 |
| 6 | [Merge two sorted arrays](https://www.geeksforgeeks.org/problems/merge-two-sorted-arrays-1587115620/1) | GFG | 🟡 Medium | [§7c Merge Without Extra Space](#c-gfg---merge-without-extra-space) | Medium 💡 |
| 7 | [88 — Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/description/) | LC | 🟢 Easy | [§7b Merge Sorted Array](#b-leetcode-88---merge-sorted-array) | High 🔥 |
| 8 | [912 — Sort an Array](https://leetcode.com/problems/sort-an-array/description/) | LC | 🟡 Medium | [§8b Merge Sort Algorithm](#b-merge-sort-algorithm) | High 🔥 |
| 9 | [Intersection of Two Sorted Arrays](https://www.geeksforgeeks.org/problems/intersection-of-two-sorted-array-1587115620/1) | GFG | 🟢 Easy | [§9 Intersection](#9-intersection-of-two-sorted-arrays) | High 🔥 |
| 10 | [Common in Three Sorted Arrays](https://www.naukri.com/code360/problems/common-elements-in-three-sorted-arrays_1113130) | Naukri | 🟢 Easy | [§10 Common in 3 Arrays](#10-common-in-3-sorted-arrays) | Low 🔵 |
| 11 | [Union of Two Sorted Arrays](https://www.geeksforgeeks.org/problems/union-of-two-sorted-arrays-1587115621/1) | GFG | 🟡 Medium | [§11 Union of 2 Arrays](#11-union-of-two-sorted-arrays) | High 🔥 |
| 12 | [Chocolate Distribution Problem](https://www.geeksforgeeks.org/problems/chocolate-distribution-problem3825/1) | GFG | 🟢 Easy | [§16 Chocolate Distribution](#16-chocolate-distribution-problem) | Medium 💡 |
| 13 | [Segregate Even and Odd numbers](https://www.geeksforgeeks.org/problems/segregate-even-and-odd-numbers4629/1) | GFG | 🟢 Easy | [§17 Sort Array Two Types](#17-sort-an-array-with-two-types) | High 🔥 |
| 14 | [1200 — Minimum Absolute Diff](https://leetcode.com/problems/minimum-absolute-difference/description/) | LC | 🟢 Easy | [§19 Minimum Difference](#19-minimum-difference-in-an-array) | Medium 💡 |

### 🔴 Advanced Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 15 | [Inversion of Array](https://www.geeksforgeeks.org/problems/inversion-of-array-1587115620/1) | GFG | 🟡 Medium | [§12 Count Inversions](#12-count-inversions-in-an-array) | Very High 🔥 |
| 16 | [2161 — Partition Array (Pivot)](https://leetcode.com/problems/partition-array-according-to-given-pivot/description/) | LC | 🟡 Medium | [§13 Partition](#13-partition-of-a-given-array) | High 🔥 |
| 17 | [Kth Smallest](https://www.geeksforgeeks.org/problems/kth-smallest-element5635/1) / [Kth Largest (LC 215)](https://leetcode.com/problems/kth-largest-element-in-an-array/) | GFG/LC | 🟡 Medium | [§15 Quick Select](#15-quick-select-algorithm-kth-smallest-in-the-array) | High 🔥 |
| 18 | [75 — Sort Colors (0s, 1s, 2s)](https://leetcode.com/problems/sort-colors/description/) | LC | 🟡 Medium | [§18 Dutch National Flag](#18-dutch-national-flag-algorithm-sort-an-array-with-three-types) | Very High 🔥 |
| 19 | [56 — Merge Intervals](https://leetcode.com/problems/merge-intervals/) | LC | 🟡 Medium | [§20 Overlapping Intervals](#20-merge-overlapping-intervals) | Very High 🔥 |
| 20 | [1353 — Meeting Maximum Guests](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended/) | LC | 🟡 Medium | [§21 Meeting Max Guests](#21-meeting-maximum-guests) | High 🔥 |
| 21 | [493 — Reverse Pairs](https://leetcode.com/problems/reverse-pairs/) | LC | 🔴 Hard | [§12 Count Inversions](#12-count-inversions-in-an-array) | 🔥🔥 |
| 22 | [315 — Count Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) | LC | 🔴 Hard | [§12 Count Inversions](#12-count-inversions-in-an-array) | 🔥🔥 |

<a id="-todo-list"></a>
### 📊 Difficulty Distribution

```text
🟢 Easy / Basic  : 10 problems  ███████████░░░░░░░░░░░░░░  (45%)
🟡 Medium        : 10 problems  ███████████░░░░░░░░░░░░░░  (45%)
🔴 Hard          :  2 problems  ██░░░░░░░░░░░░░░░░░░░░░░░  (9%)
─────────────────────────────
📌 Total         : 22 problems
🔗 LeetCode      : 10 problems
🔗 GeeksforGeeks : 11 problems
🔗 Naukri        :  1 problem
```

> 💡 **Tip:** Start with 🟢 Easy problems to build fundamentals, then progress to 🟡 Medium. The 🔴 Hard problems are frequently asked in **FAANG** interviews.

---

<a id="29-section-coverage-tracker"></a>