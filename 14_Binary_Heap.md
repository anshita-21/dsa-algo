# 🌲 Binary Heap

> 🎯 **Binary Heap** is an essential data structure used in algorithms such as **HeapSort** and the **implementation of Priority Queues**.

There are two primary types:

  * **Min Heap** : In this type, the item with the lowest value is given the highest priority. Consequently, the smallest element is always positioned at the top of the heap. When an element is removed, it is always the one with the lowest value.
  * **Max Heap** : In this type, the item with the highest value is given the highest priority. Thus, the largest element is always positioned at the top of the heap. When an element is removed, it is always the one with the highest value.

**① The two flavours — which end of the ordering sits at the root:**

```mermaid
graph TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef detailNode fill:#7C3AED,stroke:#7c3aed,stroke-width:2px,color:#fff,font-family:Inter;
    classDef noteNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;

    A[Binary Heap]:::startNode --> B[Min Heap]:::processNode
    A --> C[Max Heap]:::processNode

    B --> B1[Smallest at root]:::detailNode
    B --> B2[Parent <= Children]:::detailNode

    C --> C1[Largest at root]:::detailNode
    C --> C2[Parent >= Children]:::detailNode
```

**② Why no pointers are needed — a complete binary tree maps onto a plain array by index arithmetic:**

```mermaid
graph TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef detailNode fill:#7C3AED,stroke:#7c3aed,stroke-width:2px,color:#fff,font-family:Inter;
    classDef noteNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;

    D[Complete Binary Tree]:::startNode --> E[Array Representation]:::noteNode
    E --> F[left i = 2*i + 1]:::detailNode
    E --> G[right i = 2*i + 2]:::detailNode
    E --> H[parent i = i-1 / 2]:::detailNode
```

> ① is the *ordering* property (min vs max) and ② is the *shape* property (completeness). A binary heap needs both: completeness is what makes ②'s index formulas valid, and the ordering is what makes the root the answer in O(1).

✅ Each type ensures that the highest priority item is efficiently accessible at all times.

---

> ### 🎯 Interview Relevance Guide — Theory Sections
>
> #### 🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**2. Binary Heap Data Structure**](#2-binary-heap-data-structure) | Essential fundamentals and tree vs array representation |  
> | [**3. Binary Heap Implementation**](#3-binary-heap-implementation) | Foundation for understanding how heaps work backed by arrays |  
> | [**4. Heap Insert Operation**](#4-heap-insert-operation) | Core operation maintaining min/max property |  
> | [**6. Binary Heap – Extract Min**](#6-binary-heap--extract-min) | Core operation for priority queues and sorting |  
> | [**9. Build Heap**](#9-build-heap) | Critical O(N) array-to-heap algorithm |  
> | [**10. Heap Sort**](#10-heap-sort) | Essential sorting algorithm O(N log N) |  
> | [**11. PriorityQueue Class in Java**](#11-priorityqueue-class-in-java) | Practical usage of heap in interviews |
>
> #### ⭐ Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**5. Binary Heap Heapify**](#5-binary-heap-heapify) | Internal recursive/iterative fixing mechanism |  
> | [**7. Decrease Key**](#7-decrease-key) | Important for Dijkstra's Algorithm |  
> | [**8. Delete Key**](#8-delete-key) | Operation combining decrease key and extract min |
>
> 💡 **~40% of the theory is interview-relevant.** Focus on [arrays underlying heaps, insertions, and extract min]. Your time is better spent on the **problem sections**.

---

## 1. 📑 Table of Contents 💤

#### 📚 Theory
- [2. Binary Heap Data Structure](#2-binary-heap-data-structure) 🔥
- [3. Binary Heap Implementation](#3-binary-heap-implementation) 🔥
- [4. Heap Insert Operation](#4-heap-insert-operation) 🔥
- [5. Binary Heap Heapify](#5-binary-heap-heapify) ⚡
  - [a. Convert Min Heap to Max Heap](#a-convert-min-heap-to-max-heap) 💤
- [6. Binary Heap – Extract Min](#6-binary-heap--extract-min) 🔥
- [7. Decrease Key](#7-decrease-key) ⚡
- [8. Delete Key](#8-delete-key) ⚡
- [9. Build Heap](#9-build-heap) 🔥
- [10. Heap Sort](#10-heap-sort) 🔥
- [11. PriorityQueue Class in Java](#11-priorityqueue-class-in-java) 🔥🔥

#### 🟡 Basic & Medium Problems
- [12. Sort a K-Sorted Array](#12-sort-a-k-sorted-array) 🔥
- [13. Buy Maximum Items with the Given Sum](#13-buy-maximum-items-with-the-given-sum) ⚡
- [14. K Largest Elements](#14-k-largest-elements) 🔥🔥
- [15. K Closest Elements](#15-k-closest-elements) 🔥
- [16. K Closest Points to Origin — LC 973](#16-k-closest-points-to-origin-lc-973) 🔥🔥
- [17. Task Scheduler — LC 621](#17-task-scheduler-lc-621) 🔥
- [18. Merge K-Sorted Arrays](#18-merge-k-sorted-arrays) 🔥🔥

#### 🔴 Advanced Problems
- [19. The median of a Stream](#19-the-median-of-a-stream) 🔥🔥
- [20. Last Stone Weight — LC 1046](#20-last-stone-weight-lc-1046) ⚡
- [21. Kth Largest Element in a Stream — LC 703](#21-kth-largest-element-in-a-stream-lc-703) 🔥
- [22. Design Twitter — LC 355](#22-design-twitter-lc-355) 🔥

---

<a id="2-binary-heap-data-structure"></a>
## 2. Binary Heap Data Structure 🔥

🌳 Binary Heap is a complete Binary Tree (sorted as an array). What is a complete binary tree? A complete binary tree is a type of binary tree where every level, except possibly the last, is completely filled, and all nodes are as far left as possible. In simpler terms, it's a binary tree in which all levels are fully populated with nodes, except for the last level, where the nodes are filled from left to right.

```mermaid
graph TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef detailNode fill:#7C3AED,stroke:#7c3aed,stroke-width:2px,color:#fff,font-family:Inter;
    classDef noteNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;

    A[Complete Binary Tree]:::startNode --> B[All levels filled except last]:::detailNode
    A --> C[Nodes filled left to right]:::detailNode
    A --> D[Array Representation]:::noteNode
    
    E[Index Formulas]:::startNode --> F[left i = 2*i + 1]:::detailNode
    E --> G[right i = 2*i + 2]:::detailNode
    E --> H[parent i = floor i-1 / 2]:::detailNode
```

![Example-of-a-binary-heap-implemented-with-an-array-data-structure-If-A-is-assumed-to-be](img/Example-of-a-binary-heap-implemented-with-an-array-data-structure-If-A-is-assumed-to-be.png)

Indexes are calculated as follows:

| Node | Formula | Example |
| :--- | :--- | :--- |
| **Left Child** | `left(i) = 2 * i + 1` | `left(1) = 3` |
| **Right Child** | `right(i) = 2 * i + 2` | `right(1) = 4` |
| **Parent** | `parent(i) = floor((i - 1) / 2)` | `parent(5) = 2` |

![Complete & Not Complete Binary Tree](img/Complete-and-Not-Complete-Binary-Tree.png)

<img src="img/heap_min_vs_max.png" alt="Min-heap vs max-heap — root and ordering comparison" width="700">

📉 **Min Heap**

  * It is a complete Binary Tree.
  * Every node has a value smaller than its descendants (subtree).
  * Each parent node is less than or equal to its children.
  * The root node contains the minimum value.

**① A concrete min heap — note the root is the minimum, but siblings are *not* ordered (3 sits left of 2):**

```mermaid
graph TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef detailNode fill:#7C3AED,stroke:#7c3aed,stroke-width:2px,color:#fff,font-family:Inter;

    A[1: Root Min]:::startNode --> B[3]:::processNode
    A --> C[2]:::processNode
    B --> D[5]:::detailNode
    B --> E[4]:::detailNode
```

**② The three invariants that tree satisfies:**

```mermaid
graph TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef detailNode fill:#7C3AED,stroke:#7c3aed,stroke-width:2px,color:#fff,font-family:Inter;

    F[Min Heap Properties]:::startNode --> G[Parent <= Children]:::detailNode
    F --> H[Root = Minimum]:::detailNode
    F --> I[Complete Binary Tree]:::detailNode
```

> A heap is only **partially** ordered — that is the whole reason insert/extract cost O(log n) instead of O(n), and also why you cannot read a sorted sequence off the array directly.

    
    
           1
          / \
         3   2
        / \
       5   4

Array Representation: [1, 3, 2, 5, 4]
    
    
            10
           /  \
          15   20
         / \   / \
        30  40 50 60

Array Representation: [10, 15, 20, 30, 40, 50, 60]
    
    
           7
          / \
         12  15
        / \  / \
       20 18 30 25

Array Representation: [7, 12, 15, 20, 18, 30, 25]

### ❓ Question: Which of these is/are Min Heap(s)?

**(a)**
```text
      10
     /  \
    20   30
        /
       40
```

**(b)**
```text
      30
     /  \
    40   50
   /
  15
```

**(c)**
```text
      30
     /  \
    40   50
   /  \
  44  100
```

<details>
<summary><b>✅ View Answer</b></summary>
<br>

**Only (c) is a Min Heap.**
* **(a)** is **not** a Min Heap because it is not a Complete Binary Tree. The left child of `30` is filled before the children of `20` are completely filled.
* **(b)** is **not** a Min Heap because it violates the Min Heap property. The parent node (`40`) is greater than its child (`15`).
* **(c)** is a Min Heap because it is a Complete Binary Tree and all parent nodes are smaller than or equal to their children.

---

</details>

---

<a id="3-binary-heap-implementation"></a>
## 3. Binary Heap Implementation 🔥

Problem - [Operations on Binary Min Heap](https://practice.geeksforgeeks.org/problems/operations-on-binary-min-heap/1)

```java
public class MinHeap {
    int arr[];
    int size;
    int capacity;

    public MinHeap(int c) {
        arr = new int[c];
        size = 0;
        capacity = c;
    }

    private int left(int i) {
        return 2 * i + 1;
    }

    private int right(int i) {
        return 2 * i + 2;
    }

    private int parent(int i) {
        return (i - 1) / 2;
    }

    // helper
    private void swap(int[] a, int i, int j) {
        int temp = a[i];
        a[i] = a[j];
        a[j] = temp;
    }
}
```

<img src="img/heap_array_tree_mapping.png" alt="Heap array-to-tree mapping — index formulas for parent/child" width="700">

---

<a id="4-heap-insert-operation"></a>
## 4. Heap Insert Operation 🔥

➕ The insertion operation ensures that the min-heap property is maintained after adding a new element. Steps for Min Heap Insertion:-

1. **Add the Element at the End** : Insert the new element at the end of the heap (i.e., the next available position in the array representation).
2. **Heapify-Up** :
   * Compare the added element with its parent (at index floor((i-1)/2)).
   * If the added element is smaller than its parent, swap them.
   * Repeat this process until the new element is in a position where it is no longer smaller than its parent (i.e., the min-heap property is restored).

Example: Let’s insert the element `2` into the following min heap:

           1
          / \
         3   5
        / \
       7   8

**Array Representation** : `[1, 3, 5, 7, 8]`

**Insert`2`**:

  1. Add `2` at the end:

    
    
              1
             / \
            3   5
           / \  /
          7   8 2

**Array Representation** : `[1, 3, 5, 7, 8, 2]`

  2. Heapify-Up:

  * Compare `2` (at index=5) with its parent at index floor((5-1)/2) = arr[2] = `5`. Since `2 < 5`, swap them.
  * After the swap:

    
    
              1
             / \
            3   2
           / \  /
          7   8 5

**Array Representation** : `[1, 3, 2, 7, 8, 5]`

  * Compare `2` (now at index 2) with its new parent `1` (index 0). Since `2 > 1`, no swap is needed, and the heapify-up process stops.

```java
public void insert(int k) {
    // Check if the heap is full
    if (size == capacity) {
        // Typically, libraries use dynamic arrays to handle this
        return;
    }

    // Increase the size of the heap
    size++;

    // Insert the new element at the end of the array
    arr[size - 1] = k;

    // Heapify-up to maintain the min heap property
    for (int i = size - 1; i != 0 && arr[parent(i)] > arr[i]; i = parent(i)) {
        // Swap the current element with its parent
        swap(arr, i, parent(i));
    }
}
```

Test:-
```java
public class MinHeapTest {
    public static void main(String[] args) {
        // Create a MinHeap with capacity of 10
        MinHeap heap = new MinHeap(10);

        // Test insert operation
        heap.insert(3);
        heap.insert(2);
        heap.insert(1);
        heap.insert(15);
        heap.insert(5);
        heap.insert(4);
        heap.insert(45);

        // Print the heap array after insertions
        printHeapArray(heap);
    }

    // Helper method to print heap array
    private static void printHeapArray(MinHeap heap) {
        for (int i = 0; i < heap.size; i++) {
            System.out.print(heap.arr[i] + " ");
        }
        System.out.println();
    }
}
```

**Output:**  
```text
1 3 2 15 5 4 45
```

Which represents the following Min Heap:
```text
       1
      / \
     3   2
    / \ / \
  15  5 4 45
```

<img src="img/heap_insert_bubble_up.png" alt="Min-heap insert 2 — add at the end, swap with parent 5, stop below parent 1" width="700">

---

<a id="5-binary-heap-heapify"></a>
## 5. Binary Heap Heapify ⚡
🔧 **Min Heapfiy: Given a Binary Heap with one possible violation, fix the Heap.** Similar [Problem](https://www.geeksforgeeks.org/problems/does-array-represent-heap4345/1) ⚡

**Example:**
```text
           40
          /   \
         20    30
        /  \   / \
       35  25 80 32
      / \  /
    100 70 60
```

Array Representation: [40, 20, 30, 35, 25, 80, 32, 100, 70, 60]. The violation is at the root level itself.  

**Steps to Fix the Min Heap:**

1. **Identify the Violation** : Find the node that violates the min-heap property. Compare the parent with its child, the child value is supposed to be greater than parent. The violation is at the root node 40.
2. **Swap the nodes** :
```text    
           20
          /   \
         40    30
        /  \   / \
       35  25 80 32
      / \  /
    100 70 60
```
Array Representation: [20, 40, 30, 35, 25, 80, 32, 100, 70, 60]

3. Recursively call heapify for child subtree.  

Now, 40 (index 1) is compared with its new children 35 (left) and 25 (right).  
Swap 40 with 25 because 25 < 35.
```text 
           20
          /   \
         25    30
        /  \   / \
       35  40 80 32
      / \  /
    100 70 60
```
Array Representation: [20, 25, 30, 35, 40, 80, 32, 100, 70, 60]

<img src="img/heap_heapify_percolate_down.png" alt="Heapify — percolate-down swaps restoring heap property" width="700">

Code implementation:-
```java
// Considering the ith node violates the Heap property
public void minHeapify(int i) {
    // Find whether left or right child violates the heap property
    int lt = left(i), rt = right(i);
    int smallest = i;

    // Check if left child is smaller than the current node
    if (lt < size && arr[lt] < arr[smallest]) {
        smallest = lt;
    }

    // Check if right child is smaller than the smallest found so far
    if (rt < size && arr[rt] < arr[smallest]) {
        smallest = rt;
    }

    // If the smallest is not the current node, swap and continue heapifying
    if (smallest != i) {
        // Swap the current node with the smallest child
        swap(arr, i, smallest);

        // Recursive call to heapify the affected subtree
        minHeapify(smallest);
    }
}
```

**⚡ Time Complexity:** O(log n). O(1) in the best case, O(h) in the worst case. (h for min heap is log n).    
**💾 Auxiliary Space:** O(h). However, it can be easily converted into an iterative solution where auxiliary space will be O(1).

<details>
<summary><b>💡 Insight: Why one heapify is O(log n) but Build Heap is O(n) — path vs sum-of-heights</b></summary>

Two complexity facts that look contradictory but aren't — and the *why* of each is a classic interview trap:

**1. A single `minHeapify(i)` is O(log n) — the *path* argument.**
It is **not** "we discard half the elements" (that's binary search). At each step heapify compares `arr[i]` with both children (O(1) work), swaps with at most **one** of them, and recurses into **only that child's subtree** — the other subtree is untouched *and never needs touching*: its root didn't change, and by the precondition it was already a valid heap. So heapify walks a single root-to-leaf **path**, constant work per level, and a complete binary tree has height ⌊log₂ n⌋.

**2. Build Heap (≈ n/2 heapify calls) is O(n), not O(n log n) — the *sum-of-heights* argument.**
The naive bound "n/2 calls × log n each" bills every node at the root's rate. But sift-down cost is proportional to the node's **height**, and a complete binary tree is bottom-heavy:

Total: `Σ h · n/2^(h+1) = O(n)` — the expensive nodes near the root are exponentially rare; almost nobody pays the log n price.

| Operation | Cost | Why |
|---|---|---|
| One `minHeapify(i)` | O(log n) worst case | one downward path, height of tree |
| Build Heap | O(n) | sum of heights, bottom-heavy tree |

---

</details>
<br/>

---

<a id="a-convert-min-heap-to-max-heap"></a>
### a. Convert Min Heap to Max Heap 💤

**🎯 Problem:** You are given an array arr of N integers representing a min Heap. The task is to convert it to max Heap. Problem:- Convert Min Heap to Max Heap *(GFG judge retired — theory only, no link)* 💤

A max-heap is a complete binary tree in which the value in each internal node is greater than or equal to the values in the children of that node.

**Input:** N = 4, arr = [1, 2, 3, 4]
**Output:** [4, 2, 3, 1]

**Algorithm:**
1. Start from the last non-leaf node (index `(N-2)/2`) and iterate down to the root.
2. For each node, perform max-heapify: compare with left and right children, swap with the largest, and recursively fix the affected subtree.
3. After processing all non-leaf nodes, the array satisfies the max-heap property.

```java
class Solution {
    static void convertMinToMaxHeap(int N, int arr[]) {
        // Start from the last non-leaf node and heapify each node
        for (int i = (N - 2) / 2; i >= 0; i--) {
            heapify(arr, N, i);
        }
    }

    // Function to heapify a subtree rooted at index i
    static void heapify(int arr[], int N, int i) {
        int largest = i; // Initialize largest as root
        int left = 2 * i + 1; // left = 2*i + 1
        int right = 2 * i + 2; // right = 2*i + 2

        // If left child is larger than root
        if (left < N && arr[left] > arr[largest])
            largest = left;

        // If right child is larger than the current largest
        if (right < N && arr[right] > arr[largest])
            largest = right;

        // If largest is not root
        if (largest != i) {
            int swap = arr[i];
            arr[i] = arr[largest];
            arr[largest] = swap;

            // Recursively heapify the affected subtree
            heapify(arr, N, largest);
        }
    }
}
```

---

<a id="6-binary-heap--extract-min"></a>
## 6. Binary Heap – Extract Min 🔥
➖ The root contains the minimum element so fetching/getting minimum element has time complexity O(1) as it does not require any array modification. In for extracting the minimum we have to remove the minimum element and maintain the properties of Binary Heap.

    
           20
          /   \
         25    30
        /  \   / \
       35  40 80 32
      / \  /
    100 70 60

After extracting min (20):-
    
    
           25
          /   \
         35    30
        /  \   / \
       60  40 80 32
      / \  
    100 70 

<img src="img/heap_extract_min.png" alt="Extract min 20 — move last (60) to root, sift down past 25 and 35" width="700">

Steps for Extracting Min from a Min Heap:

1. **Check if the Heap is Empty** : If the heap is empty, return an appropriate message or value indicating that extraction cannot be performed.
2. **Swap root and last element**
3. **Reduce the Size of the Heap** : Decrease the size of the heap by one to remove the last element from consideration.
4. **Heapify-Down from the Root** : Call the `minHeapify` function starting from the root to restore the min-heap property. This function ensures that the heap remains a valid min heap by comparing the root with its children and performing necessary swaps.

```java
public int extractMin() {
    // Check if the heap is empty
    if (size == 0) {
        return Integer.MAX_VALUE;
    }

    // If there's only one element in the heap
    if (size == 1) {
        size--;
        return arr[0];
    }

    // Store the minimum value, and replace the root with the last element
    int min = arr[0];
    arr[0] = arr[size - 1];

    // Decrease the size of the heap
    size--;

    // Restore the heap property by heapifying from the root
    minHeapify(0);

    return min;
}
```

**Test:**
```java
printHeapArray(heap);
System.out.println("Extracted min element: " + heap.extractMin());
System.out.println("Heap array after extractMin:");
printHeapArray(heap);
```

**Output:**  
```text
1 3 2 15 5 4 45  
Extracted min element: 1  
Heap array after extractMin:  
2 3 4 15 5 45
```

Both time complexity and auxiliary space is same as `minHeapify()` because all other operations are doing constant work.

<details>
<summary><b>🤔 Doubt: Why swap the root with the LAST element, instead of promoting the smaller child upward into the hole?</b></summary>

The "obvious" alternative — delete the root and repeatedly promote the smaller child up into the hole — also produces a valid *ordering*, and it touches the same O(log n) nodes. The amount of work is **not** the problem.

The problem is **where the hole ends up**:

- **Promote-child-up:** the hole migrates down some arbitrary path and lands at an *arbitrary leaf* — not necessarily the last array slot. That leaves a gap in the middle of the array, breaking the **complete binary tree** property (§2: *all levels filled except the last, which is filled left to right*). Once the array has a gap, the index formulas `left(i) = 2i+1`, `right(i) = 2i+2` are no longer valid.
- **Swap with last:** the removal is forced to happen at index `size - 1`, so the array stays contiguous and the tree stays complete. Then one `minHeapify(0)` restores the ordering.

**Invariant hierarchy:** shape first, then order. Every heap operation preserves completeness *structurally* (insert at end, remove from end) and fixes the ordering *afterwards* (heapify up/down).

---

</details>
<br/>

---

<a id="7-decrease-key"></a>
## 7. Decrease Key ⚡

⬇️ We have a binary heap, an index of an element, and its new value. Update the new value and preserve the Binary Heap property.
    
            10
          /    \
         20     40
        /  \    /
       80  100  70

i=3, x=5. So, replace 80 with 5, and maintain Binary Heap property.  
Output:-
    
    
            5
          /    \
         10     40
        /  \    /
       20  100  70

Steps for Decrease Key in a Min Heap:

1. **Identify the Index** : Determine the index of the element whose key needs to be decreased.
2. **Decrease the Key** : Update the value of the key at the identified index to the new, lower value.
3. **Heapify-Up** :
   * Compare the updated key with its parent.
   * If the updated key is smaller than its parent, swap them.
   * Continue this process until the heap property is restored (i.e., the updated key is not smaller than its parent).

Example: Initial Min Heap:
    
    
           10
          /  \
         20   15
        / \   / \
       35 25 30 40

**Array Representation** : `[10, 20, 15, 35, 25, 30, 40]`

Decrease the Key at Index 3 (from 35 to 5):

1. **Identify the Index** : The index of the key to be decreased is `3`.
2. **Decrease the Key** : Update the value at the index `3` from `35` to `5`. **Array Representation** : `[10, 20, 15, 5, 25, 30, 40]`
3. **Heapify-Up** :
   * Compare `5` (index `3`) with its parent `20` (index `1`). Since `5 < 20`, swap them.

    
    
               10
              /  \
             5    15
            / \   / \
           20  25 30 40
    
    
    Array Representation: [10, 5, 15, 20, 25, 30, 40]

  * Now, compare `5` (index `1`) with its parent `10` (index `0`). Since `5 < 10`, swap them.
    
               5
              /  \
             10   15
            / \   / \
           20  25 30 40
    
    
    Array Representation: [5, 10, 15, 20, 25, 30, 40]

  * Now, `5` is at the root, and no further swaps are needed.

<img src="img/heap_decrease_key.png" alt="Decrease key at index 3 from 35 to 5 — bubble up to the root" width="700">

```java
public void decreaseKey(int i, int x) {
    // Set the element at index i to the new value x
    arr[i] = x;

    // Heapify-up to restore the min heap property
    while (i != 0 && arr[parent(i)] > arr[i]) {
        // Swap the element with its parent if it's smaller
        swap(arr, i, parent(i));

        // Move to the parent index
        i = parent(i);
    }
}
```

**Test:**
```java
printHeapArray(heap);
heap.decreaseKey(3, 3);
System.out.println("Heap array after decreaseKey:");
printHeapArray(heap);
```

**Output:**  
```text
1 3 2 15 5 4 45  
Heap array after decreaseKey:  
1 3 2 3 5 4 45
```

---

<a id="8-delete-key"></a>
## 8. Delete Key ⚡
🗑️ We have a binary heap, an index of an element. Delete the index value and preserve the Binary Min Heap property:-

  * Parent node must always be less than or equal to its child nodes.
  * The tree must remain a complete binary tree, where every level is fully filled except possibly the last, which is filled from left to right.

Steps to Delete an Element by Replacing with `Integer.MIN_VALUE`:

1. **Replace with`Integer.MIN_VALUE`**: Replace the element at the specified index with `Integer.MIN_VALUE`.
2. **Heapify-Up to Move to Root** : Perform the heapify-up operation to move `Integer.MIN_VALUE` to the root.
3. **Extract Min** : Perform the `extractMin` operation to remove the root (which is now `Integer.MIN_VALUE`).

```java
public void delete(int i) {
    // Replace the element at index i with Integer.MIN_VALUE
    decreaseKey(i, Integer.MIN_VALUE);

    // Extract the minimum element (which is now at the root)
    extractMin();
}
```

**Test:**
```java
printHeapArray(heap);
heap.delete(2);
System.out.println("Heap array after delete:");
printHeapArray(heap);
```

**Output:**  
```text
1 3 2 15 5 4 45  
Heap array after delete:  
1 3 4 15 5 45
```

**⚡ Time Complexity:** O(log n)

---

<a id="9-build-heap"></a>
## 9. Build Heap 🔥

🏗️ Given a random array, rearrange its elements to form a min Heap.  
Input array: {10, 5, 20, 2, 4, 8}
    
           10
          /  \
         5    20
        / \   /
       2   4  8 

Output array: {2, 4, 8, 5, 10, 20}
    
    
           2
          /  \
         4    8
        / \   /
       5  10 20 

Input array: {30, 20, 10}
    
    
      30
     /  \
    20  10

Output array: {10, 20, 30}
    
    
      10
     /  \
    20  30

<img src="img/heap_build_bottom_up.png" alt="Build min heap for {10,5,20,2,4,8} — heapify i=2,1,0" width="700">

To transform a random array into a min heap, you can use the “Build Heap” algorithm, which constructs a heap in O(n) time. Steps to Build a Min Heap:

1. **Start from the Last Non-Leaf Node** : In a complete binary tree, the last non-leaf node is at index `n/2 - 1`, where `n` is the number of elements in the array. Start heapifying from this index and move upwards to the root.
2. **Heapify Subtrees** : For each node, perform the `minHeapify` operation to ensure the subtree rooted at that node satisfies the min-heap property. This involves comparing the node with its children and swapping if necessary, then recursively heapifying the affected subtree.

```java
public void buildHeap() {
    // Start heapifying from the last non-leaf node and move upwards to the root
    for (int i = size / 2 - 1; i >= 0; i--) {
        minHeapify(i);
    }
}
```

**⚡ Time Complexity:** O(n)

Test:-
```java
public class MinHeapTest {

    public static void main(String[] args) {
        // Create a MinHeap with capacity of 10
        MinHeap heap = new MinHeap(10);

        // Given random array
        int[] randomArray = {40, 20, 30, 35, 25, 80, 32, 100, 70, 60};

        // Assign the elements to the heap and set the size
        System.arraycopy(randomArray, 0, heap.arr, 0, randomArray.length);
        heap.size = randomArray.length;
        printHeapArray(heap);

        // Build the heap from the random array
        heap.buildHeap();

        // Print the heap array after building the heap
        System.out.println("Heap array after building the heap:");
        printHeapArray(heap);
    }

    // Helper method to print heap array
    private static void printHeapArray(MinHeap heap) {
        for (int i = 0; i < heap.size; i++) {
            System.out.print(heap.arr[i] + " ");
        }
        System.out.println();
    }
}
```

---

<a id="10-heap-sort"></a>
## 10. Heap Sort 🔥

🔄 Heap sort is an efficient comparison-based sorting algorithm that uses a binary heap data structure. It sorts an array by leveraging the properties of max heaps (or min heaps). If we want to sort the array in increasing order then we use max heap, else we use min heap. [Problem](https://practice.geeksforgeeks.org/problems/heap-sort/1) 🔥 | [912](https://leetcode.com/problems/sort-an-array/) 🔥

![Selection Sort](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*5WXRN62ddiM_Gcf4GDdCZg.gif)

It is based on selection sort which works by repeatedly finding the maximum element from the unsorted part of the array and swapping it with the last unsorted element, thus growing the sorted portion of the array one element at a time. We used to do a linear search to find the maximum elements therefore it takes O(n^2) times. In Heap sort, instead of linear search, we will use the heap data structure to find the maximum element.

**① The algorithm — build once, then repeatedly swap the root to the end and re-heapify the shrinking prefix:**

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;
    classDef detailNode fill:#7C3AED,stroke:#7c3aed,stroke-width:2px,color:#fff,font-family:Inter;

    A[Heap Sort Algorithm]:::startNode --> B[Step 1: Build Max Heap]:::processNode
    B --> C[Step 2: For i = size-1 to 1]:::processNode
    C --> D[Swap arr 0, arr i]:::processNode
    D --> E[size--]:::processNode
    E --> F[maxHeapify 0]:::processNode
    F --> G{More elements?}:::decisionNode
    G -->|Yes| C
    G -->|No| H[Sorted Array]:::resultNode
```

**② Complexity — identical in all three cases, which is heap sort's selling point:**

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;
    classDef detailNode fill:#7C3AED,stroke:#7c3aed,stroke-width:2px,color:#fff,font-family:Inter;

    I[Time Complexity]:::startNode --> J["O(n log n) worst case"]:::detailNode
    I --> K["O(n log n) best case"]:::detailNode
    I --> L["O(n log n) average"]:::detailNode
```

> ② follows directly from ①: `n-1` iterations, each doing one O(log n) `maxHeapify`, with no input-dependent branching — so unlike quicksort there is no O(n²) worst case, and unlike merge sort it needs only O(1) extra space.

Steps for Heap Sort:

1. **Build a Max Heap** : Convert the input array into a max heap. A max heap is a complete binary tree where the value of each node is greater than or equal to the values of its children. This can be done by calling the `buildHeap` function on the input array.
2. **Extract Elements from the Heap** : Repeatedly extract the maximum element from the heap (the root of the heap), and move it to the end of the array. After removing the maximum element, reduce the size of the heap and call `heapify` to restore the heap property.
3. **Repeat the Process** : Continue the process of extracting the maximum element and heapifying the reduced heap until all elements are sorted.

Example: Let’s go through an example to sort the array `[40, 20, 30, 35, 25, 80, 32, 100, 70, 60]` using heap sort.

1. **Build a Max Heap** : Transform the array into a max heap.

**Array after building the heap** : `[100, 70, 80, 40, 60, 30, 32, 35, 20, 25]`

    
    
              100
             /    \
            70     80
           /  \   /  \
          40  60 30  32
         /  \  /
        35  20 25

2. **Extract Maximum Element** : Swap the root `100` with the last element `25` and reduce the heap size. Heapify the reduced heap to maintain the max heap property.

    
    
               80
             /    \
            70     32
           /  \   /  \
          40  60 30  25
         /  \
        35  20

**Array after the first extraction** : `[80, 70, 32, 40, 60, 30, 25, 35, 20, 100]`

3. **Repeat the Process** : Continue extracting the maximum element and heapifying the reduced heap. Swap `80` with `20`, then heapify the first 8 elements.

    
    
               70
             /    \
            60     32
           /  \   /  \
          40  20 30  25
         /
        35

**Array after the second extraction** : `[70, 60, 32, 40, 20, 30, 25, 35, 80, 100]`

Swap `70` with `35`, then heapify the first 7 elements.
    
    
               60
             /    \
            40     32
           /  \   /  \
          35  20 30  25

**Array after the third extraction** : `[60, 40, 32, 35, 20, 30, 25, 70, 80, 100]`

4. **Final Sorted Array** : After completing all extractions, the sorted array is: [20, 25, 30, 32, 35, 40, 60, 70, 80, 100]

<img src="img/heap_sort_two_phases.png" alt="Heap sort on [40,20,30,35,25,80,32,100,70,60] — build max heap, then first 3 extractions" width="700">

```java
class Solution {
    // Sorts arr[] in ascending order using Heap Sort (in-place).
    public void heapSort(int arr[]) {
        int n = arr.length;

        // 1. Build a max heap from the input array — O(n)
        buildMaxHeap(arr, n);

        // 2. Repeatedly move the current max (root) to the end,
        //    then restore the heap on the shrunk range [0, i)
        for (int i = n - 1; i > 0; i--) {
            swap(arr, 0, i);         // largest goes to its final position
            maxHeapify(arr, 0, i);   // heapify the reduced heap of size i
        }
    }

    private void buildMaxHeap(int[] arr, int size) {
        // Start at the last non-leaf node and sift each one down
        for (int i = size / 2 - 1; i >= 0; i--) {
            maxHeapify(arr, i, size);
        }
    }

    // Sift arr[i] down within the logical heap of length `size`.
    // `size` (not arr.length) is what lets the sorted tail stay untouched.
    private void maxHeapify(int[] arr, int i, int size) {
        int largest = i, lt = left(i), rt = right(i);
        if (lt < size && arr[lt] > arr[largest]) largest = lt;
        if (rt < size && arr[rt] > arr[largest]) largest = rt;
        if (largest != i) {
            swap(arr, i, largest);
            maxHeapify(arr, largest, size);
        }
    }

    private int left(int i) {
        return 2 * i + 1;
    }
    private int right(int i) {
        return 2 * i + 2;
    }

    private void swap(int[] arr, int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }
}
```

```java
import java.util.Arrays;

public class HeapSortTest {
    public static void main(String[] args) {
        int[] arr = { 40, 20, 30, 35, 25, 80, 32, 100, 70, 60 };
        new Solution().heapSort(arr);
        System.out.println(Arrays.toString(arr));
        // [20, 25, 30, 32, 35, 40, 60, 70, 80, 100]
    }
}
```

Output:-

[20, 25, 30, 32, 35, 40, 60, 70, 80, 100]

💡 Heap sort can be seen as the improvement of the selection sort. The worst time complexity of the selection sort is O(n^2) whereas the worst time complexity for the heap sort is O(n log n) in all cases which is the best time complexity for any comparison-based sorting. However, the constants hidden in heap sort are higher than merger sort and quick sort. In practice, merge sort and quick sort takes less time compared to heap sort.

---

<a id="11-priorityqueue-class-in-java"></a>
## 11. PriorityQueue Class in Java 🔥🔥
☕ PriorityQueue mainly implements a heap data structure and by default, it implements the **min-heap** data structure.

```mermaid
graph TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef detailNode fill:#7C3AED,stroke:#7c3aed,stroke-width:2px,color:#fff,font-family:Inter;

    A[PriorityQueue in Java]:::startNode --> B[Default: Min Heap]:::processNode
    A --> C[Max Heap: Collections.reverseOrder]:::processNode
    
    D[Operations]:::startNode --> E[add/offer: O log n]:::detailNode
    D --> F[poll: O log n]:::detailNode
    D --> G[peek: O 1]:::detailNode
```

```java
import java.util.PriorityQueue;

public class Test {
    public static void main(String[] args) {
        PriorityQueue<Integer> pq = new PriorityQueue<>();
        pq.add(10);
        pq.add(20);
        pq.add(15);
        System.out.println(pq); // [10, 20, 15]

        System.out.println(pq.peek()); // 10
        // poll() will extract min and heapify
        System.out.println(pq.poll()); // 10

        System.out.println(pq); // [15, 20]
        System.out.println(pq.peek()); // 15 
    }
}
```

💡 The default implementation is min heap, but if we want to use max heap then we can use Collections.reverseOrder() method.

```java
import java.util.Collections;
import java.util.PriorityQueue;

public class Test {
    public static void main(String[] args) {
        PriorityQueue<Integer> pq = new PriorityQueue<>(Collections.reverseOrder());
        pq.add(10);
        pq.add(20);
        pq.add(15);
        System.out.println(pq); // [20, 10, 15]

        System.out.println(pq.peek()); // 20
        // poll() will extract max and heapify
        System.out.println(pq.poll()); // 20

        System.out.println(pq); // [15, 10]
        System.out.println(pq.peek()); // 15
    }
}
```

---

<details>
<summary><b>💡 Insight: When to choose Max Heap vs Min Heap</b></summary>

| Goal | Heap Type | Pattern |
|---|---|---|
| Find K largest elements | Min Heap of size K | Eject smallest when size > K; root = Kth largest |
| Find K smallest elements | Max Heap of size K | Eject largest when size > K; root = Kth smallest |
| Running median | Max Heap + Min Heap | Balanced two-heap split; max-heap holds lower half |
| K closest to a point/value | Max Heap of size K | Eject farthest when size > K |
| Merge K sorted lists | Min Heap of size K | Always extract global minimum across all lists |

**Memory trick:** To keep the K **largest**, use a **Min** Heap as the bouncer — it ejects the smallest intruder, always keeping the K biggest inside.

---

</details>
<br/>

<a id="12-sort-a-k-sorted-array"></a>
## 12. Sort a K-Sorted Array 🔥

**🎯 Problem:** A **k-sorted array** is an array where each element is at most `k` positions away from its target position in the sorted array. In other words, an element that is supposed to be at index `i` in the sorted array can be found anywhere in the range from `i-k` to `i+k` in the given array. [Problem](https://www.geeksforgeeks.org/problems/nearly-sorted-1587115620/1) 🔥

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;

    A[Start: array, k]:::startNode --> B[Create Min Heap size k+1]:::processNode
    B --> C[Insert first k+1 elements]:::processNode
    C --> D[For remaining elements]:::processNode
    D --> E[Extract min to result]:::processNode
    E --> F[Insert next element]:::processNode
    F --> G{More elements?}:::decisionNode
    G -->|Yes| D
    G -->|No| H[Extract remaining from heap]:::processNode
    H --> I[Sorted Array]:::resultNode
```

The task is to sort this k-sorted array efficiently. The key insight is that since each element is at most `k` positions away from its correct position, we can use a min heap to achieve this.

**Input:** array = {9, 8, 7, 18, 19, 17}, K = 2  
**Output:** {7, 8, 9, 17, 18, 19}

**Input:** array = {10, 9, 7, 8, 4, 70, 50, 60}, K = 4  
**Output:** {4, 7, 8, 9, 10, 50, 60, 70}

💡 The naive solution is to use any sorting algorithm that can have the best O(n log n) time complexity. However, it can be done using a min heap in O(n log k) time.

Steps to Sort a K-Sorted Array:

1. **Create a Min Heap** : Create a min heap of size `k+1`. This is because at any given point, the minimum element of the unsorted part of the array will be within the first `k+1` elements.
2. **Insert First`k+1` Elements into the Min Heap**: Insert the first `k+1` elements of the array into the min heap.
3. **Extract Min and Insert New Element** : For the remaining elements in the array, do the following:
   * Extract the minimum element from the min heap (this is the next element in the sorted array).
   * Insert the next element from the array into the min heap.
4. **Extract Remaining Elements from the Heap** : After processing all elements of the array, extract the remaining elements from the min heap and place them in the sorted order.

```java
import java.util.Arrays;
import java.util.PriorityQueue;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 10, 9, 7, 8, 4, 70, 50, 60 };
        int k = 4;
        sortKSortedArray(arr, k);
        System.out.println(Arrays.toString(arr));
        // [4, 7, 8, 9, 10, 50, 60, 70]
    }

    private static void sortKSortedArray(int[] arr, int k) {
        PriorityQueue<Integer> pq = new PriorityQueue<>();
        int index = 0;

        // Process elements in a single loop
        for (int i = 0; i < arr.length; i++) {
            pq.add(arr[i]);
            
            // Once we have k+1 elements in the heap, extract the min element
            if (i >= k) {
                arr[index++] = pq.poll();
            }
        }

        // Extract any remaining elements
        while (!pq.isEmpty()) {
            arr[index++] = pq.poll();
        }
    }
}
```

**⚡ Time Complexity:** O(k+1 log k+1) for inserting first k+1 elements + O(n-k-1 log k) for inserting remaining elements to the heap + O(k log k) for polling remaining elements. So overall it takes O(n log k).

---

<a id="13-buy-maximum-items-with-the-given-sum"></a>
## 13. Buy Maximum Items with the Given Sum ⚡

**🎯 Problem:** Given an array of prices of n items and a sum S, the goal is to determine the maximum number of items you can buy without exceeding the sum S. [🤔 Maximize Toys](https://www.geeksforgeeks.org/problems/maximize-toys0331/1) ⚡

**① Method 1 — sort ascending, then walk left to right while the budget lasts (O(n log n)):**

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#7C3AED,stroke:#7c3aed,stroke-width:2px,color:#fff,font-family:Inter;

    A[Start: prices, sum S]:::startNode --> B[Method 1: Sort array]:::processNode
    B --> C[Traverse and buy cheapest]:::processNode
    C --> D[Return count]:::resultNode
```

**② Method 2 — a min heap, extracting the cheapest remaining item until the budget is exhausted:**

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#7C3AED,stroke:#7c3aed,stroke-width:2px,color:#fff,font-family:Inter;

    E[Method 2: Min Heap]:::startNode --> F[Build heap from prices]:::processNode
    F --> G{Heap not empty AND sum >= 0?}:::decisionNode
    G -->|Yes| H[Extract min price]:::processNode
    H --> I[sum -= price]:::processNode
    I --> J{sum >= 0?}:::decisionNode
    J -->|Yes| K[count++]:::processNode
    J -->|No| G
    K --> G
    G -->|No| L[Return count]:::resultNode
```

> Both are the same greedy strategy — always take the cheapest item next. ① is simpler and usually preferred; ② wins only when prices arrive as a stream or you must stop early, since building the heap is O(n) and you pay O(log n) only per item actually bought.

**Input:** array: {1, 12, 5, 111, 200}, Sum = 10  
**Output:** 2 (for 1 & 5)

**Input:** array: {20, 10, 5, 30, 100}, Sum = 35  
**Output:** 3 (for 20, 10 & 5)

💡 **Method-1: Using Sorting**

Sort all cost array, traverse through the array, and check whether you can pick it or not.

**Algorithm:**
1. Sort the prices array in ascending order.
2. Traverse from the cheapest item, subtracting each price from the remaining sum.
3. Count each item bought while the sum stays non-negative.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 1, 12, 5, 111, 200 };
        int sum = 10;
        System.out.println(maxItem(arr, sum));
    }

    private static int maxItem(int[] arr, int sum) {
        Arrays.sort(arr);
        int res = 0;
        for (int i = 0; i < arr.length && sum > 0; i++) {
            sum -= arr[i];
            if (sum >= 0) {
                res++;
            }
        }
        return res;
    }
}
```

**⚡ Time Complexity:** O(n log n).

⚡ **Method-2: Using Heap**

Steps to Solve Using a Min Heap:

1. **Create a Min Heap** : Create a min heap (PriorityQueue) and insert all elements of the input array into the heap.
2. **Initialize Variables** :
   * Initialize a counter `count` to keep track of the number of items bought.
   * The variable `sum` already holds the maximum sum allowed.

3. **Extract the Minimum and Check Sum** : While the heap is not empty and the sum is non-negative, do the following:
   * Extract the minimum element from the min heap using `pq.poll()`.
   * Subtract this element’s value from `sum`.
   * Check if the new `sum` is still non-negative. If yes, increment the `count`.

```java
import java.util.PriorityQueue;

class Solution {
    static int toyCount(int arr[], int k) {
        PriorityQueue<Integer> pq = new PriorityQueue<>();   // min-heap of prices
        for (int a : arr) pq.add(a);

        int count = 0;
        // Min-heap pops the cheapest first, so the moment the cheapest
        // remaining item is unaffordable, every remaining item is too →
        // the peek guard exits early without polling it.
        while (!pq.isEmpty() && k > 0 && pq.peek() <= k) {
            k -= pq.poll();
            count++;
        }
        return count;
    }

    public static void main(String[] args) {
        int[] arr = { 1, 12, 5, 111, 200 };
        System.out.println(toyCount(arr, 10)); // 2
    }
}
```

**⚡ Time Complexity:** Building the Min Heap: O(n log n), Polling Elements: O(n log n). Therefore, the overall time complexity of the program is: O(n log n)

---

<a id="14-k-largest-elements"></a>
## 14. K Largest Elements 🔥🔥

**🎯 Problem:** For a given array print k largest elements in the array. [Problem](https://practice.geeksforgeeks.org/problems/k-largest-elements4206/1) 🔥 | [215](https://leetcode.com/problems/kth-largest-element-in-an-array/) 🔥🔥

> 🔗 **Related — frequency variant:** For **LC 347 Top K Frequent Elements** (and LC 451 / 692), the canonical home is [`07_Hashing.md` §11 — Top K by Frequency Pattern](07_Hashing.md#11-top-k-by-frequency-pattern--lc-347--451--692). There the optimal is **bucket sort O(n)**, which beats the size-`k` min-heap O(n log k) used here — so that problem lives with hashing, not heaps. Use this section's min-heap pattern when you need the *k largest values*; use the bucket-sort pattern when you need the *k most frequent*.

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;

    A[Start: array, k]:::startNode --> B[Build Min Heap of first k elements]:::processNode
    B --> C[For remaining elements]:::processNode
    C --> D{arr i >= heap top?}:::decisionNode
    D -->|Yes| E[Remove top<br/>Add arr i]:::processNode
    D -->|No| F[Ignore]:::processNode
    E --> G{More elements?}:::decisionNode
    F --> G
    G -->|Yes| C
    G -->|No| H[Print heap contents]:::resultNode

```

**Input:** array = {5, 15, 10, 20, 8}, K = 2  
**Output:** 15 20

**Input:** array = {8, 6, 4, 10, 9}, K = 3  
**Output:** 8 9 10

Steps to Find the K Largest Elements using Min Heap of k size:

1. **Build a Min Heap of the first K items**. O(k)
2. **Traverse from the (K+1)th element** : O((n-k) * log k)
   * Compare the current element with the top of the heap. If it is smaller than the top, ignore it.
   * If it is larger, remove the top element and insert the current element into the Min Heap.
3. **Print the contents of the Min Heap**. O(k)

```java
import java.util.Arrays;
import java.util.PriorityQueue;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 8, 6, 4, 10, 9 };
        int k = 3;
        kLargest(arr, k); // 8, 9, 10
    }

    private static void kLargest(int[] arr, int k) {
        PriorityQueue<Integer> minHeap = new PriorityQueue<>();
        for(int i=0; i<k; i++) {
            minHeap.add(arr[i]);
        }
        for (int i=k; i<arr.length; i++) {
            if(!minHeap.isEmpty() && minHeap.peek() < arr[i]) {
                minHeap.poll();
                minHeap.add(arr[i]);
            }
        }
        while (!minHeap.isEmpty()) {
            System.out.println(minHeap.poll());
        }
    }
}
```

**⚡ Time Complexity:** O(k + (n-k) * log k)

<a id="gfg-variant-print-elements-in-decreasing-order"></a>
### GFG Variant: Print Elements in Decreasing Order 💤

The GeeksforGeeks version might require you to print the largest elements in **decreasing order** (e.g., `10 9 8` instead of `8 9 10`). Since the Min Heap pops elements in ascending order, we can use a **Stack** or a reverse loop to flip the order before printing.

```java
import java.util.PriorityQueue;
import java.util.Stack;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 8, 6, 4, 10, 9 };
        int k = 3;
        kLargest(arr, k); // 10 9 8
    }

    private static void kLargest(int[] arr, int k) {
        PriorityQueue<Integer> minHeap = new PriorityQueue<>();
        for(int i=0; i<k; i++) {
            minHeap.add(arr[i]);
        }
        for (int i=k; i<arr.length; i++) {
            if(!minHeap.isEmpty() && minHeap.peek() < arr[i]) {
                minHeap.poll();
                minHeap.add(arr[i]);
            }
        }
        
        // Use a Stack to print in decreasing order (largest to smallest)
        Stack<Integer> stack = new Stack<>();
        while (!minHeap.isEmpty()) {
            stack.push(minHeap.poll());
        }
        while (!stack.isEmpty()) {
            System.out.print(stack.pop() + " ");
        }
        System.out.println();
    }
}
```

<a id="leetcode-variant-kth-largest-element"></a>
### LeetCode Variant: Kth Largest Element 🔥

**🎯 Practice Problem:** [🤔 LeetCode 215 — Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/description/) 🔥🔥

The LeetCode version asks for just the **kth largest** element, rather than all `K` largest elements. We can use the exact same logic — maintaining a Min Heap of size `k`. After iterating through the entire array, the top (root) of the Min Heap will naturally hold the `K`th largest element. All elements that are larger than it are below it in the heap. We just return `pq.peek()`!

#### 🧠 Step-by-Step Example
**Find `K = 3`rd largest element** in array `[3, 2, 1, 5, 6, 4]`.

1. **Initial K items** (`3, 2, 1`):
   Insert them blindly into the Min Heap.
   `PQ = [1, 2, 3]` (size 3, root/minimum is 1)

2. **Next element** (`5`):
   Is `5 > pq.peek() (1)`? Yes! 
   Pop `1`, Push `5`.
   `PQ = [2, 3, 5]` (root is now 2)

3. **Next element** (`6`):
   Is `6 > pq.peek() (2)`? Yes!
   Pop `2`, Push `6`.
   `PQ = [3, 5, 6]` (root is now 3)

4. **Next element** (`4`):
   Is `4 > pq.peek() (3)`? Yes!
   Pop `3`, Push `4`. 
   `PQ = [4, 5, 6]` (root is now 4)

🏁 **End of array.** The `PQ` contains exactly the `K` (3) largest elements in the array: 4, 5, and 6. 
Because it is a **Min Heap**, the smallest of these elements is sitting at the root (`pq.peek()`).
The smallest of the 3 largest elements is mathematically the **3rd largest element overall.**
Answer: `4`

```java
class Solution {
    public int findKthLargest(int[] arr, int k) {
        PriorityQueue<Integer> pq = new PriorityQueue<>();
        
        // Build a Min Heap of the first K items
        for (int i = 0; i < k; i++) {
            pq.add(arr[i]);
        }
        
        // Traverse the remaining elements
        for (int i = k; i < arr.length; i++) {
            if (arr[i] > pq.peek()) {
                pq.poll();
                pq.add(arr[i]);
            }
        }
        
        // The root is the Kth largest element
        return pq.peek();
    }
}
```

**⚡ Time Complexity:** O(N log k) overall    
**💾 Auxiliary Space:** O(k) for the Priority Queue

<a id="quickselect-kth-largest"></a>
#### ⚡ QuickSelect — O(N) Average for Kth Largest *(must-know for Tier-1)*

> 🎯 **Tier-1 / FAANG: QuickSelect is mandatory here, not optional.** The heap (O(N log k)) is a fine *baseline* and passes most Tier-2 loops, but LC 215 is *the* canonical problem interviewers use to probe partition logic — the standard follow-up is "can you do better than O(N log k)?" and they expect QuickSelect (random pivot, recurse only into the side holding index `n-k`). Going blank there costs you at a strong bar. The same partition skill transfers to [§16 K Closest Points](#16-k-closest-points-to-origin-lc-973), Quick Sort, and median-of-medians.

> 🔗 **Prerequisite — learn the partition first:** the Lomuto/Hoare partition mechanics that QuickSelect is built on live in [Sorting → §16 Quick Select Algorithm](05_Sorting.md#16-quick-select-algorithm-kth-smallest-in-the-array). That section teaches the algorithm; this one is its heap-problem application (Kth Largest / K Closest).

When the interviewer asks "can you do better than O(N log k)?", they want **QuickSelect** (partition-based, O(N) average).

**Idea:** Like QuickSort but only recurse into one side. After partitioning around pivot, if `pivotIndex == target` (where target = N−k for Kth largest), we're done — no need to sort both halves.

```java
import java.util.concurrent.ThreadLocalRandom;

class Solution {
    public int findKthLargest(int[] nums, int k) {
        int target = nums.length - k;   // kth largest = (n-k)th smallest by index
        int lo = 0, hi = nums.length - 1;
        while (lo < hi) {
            int p = lomutoPartition(nums, lo, hi);
            if (p < target) lo = p + 1;
            else if (p > target) hi = p - 1;
            else return nums[p];
        }
        return nums[lo];
    }

    private int lomutoPartition(int[] arr, int low, int high) {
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

    private void swap(int[] arr, int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }
}
```

**Why the random pivot?** A fixed `hi` pivot is O(N²) on already-sorted (or reverse-sorted) input — the exact adversarial case interviewers reach for. Randomizing the pivot makes that worst case astronomically unlikely, keeping it **O(N) expected on any input**. (Same partition as [Sorting → §16 Quick Select](05_Sorting.md#16-quick-select-algorithm-kth-smallest-in-the-array).)

| Approach | Time (avg) | Time (worst) | Space |
|---|---|---|---|
| Heap | O(N log k) | O(N log k) | O(k) |
| QuickSelect | O(N) | O(N²)* | O(1) |

*\*Worst case is O(N²) only on a pathological pivot sequence — with the random pivot above, expected time is O(N) regardless of input order.*

Use **Heap** when data streams in or you need top-K elements. Use **QuickSelect** when full array is available and O(N) average is acceptable.

---

<a id="15-k-closest-elements"></a>
## 15. K Closest Elements 🔥

**🎯 Problem:** Given an integer array arr and two integers k and x, return the k closest integers to x in the array. The results should also be sorted in ascending order. If there is a tie, the smaller elements are always preferred. [Problem](https://practice.geeksforgeeks.org/problems/k-closest-elements3619/1) | [658](https://leetcode.com/problems/find-k-closest-elements/) 🔥

**① Seed the heap — a max heap keyed on `|value - x|`, holding the first k candidates:**

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;

    A[Start: array, k, x]:::startNode --> B[Create Max Heap with comparator]:::processNode
    B --> C[Insert first k elements with diff]:::processNode
```

**② Stream the rest — the heap top is the current *worst* candidate, so it is the one to evict:**

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;

    C[Insert first k elements with diff]:::processNode --> D[For remaining elements]:::processNode
    D --> E{Current diff < heap top diff?}:::decisionNode
    E -->|Yes| F[Remove top<br/>Add current]:::processNode
    E -->|No| G[Ignore]:::processNode
    F --> H{More elements?}:::decisionNode
    G --> H
    H -->|Yes| D
    H -->|No| I[Extract all from heap]:::processNode
    I --> J[Sort result]:::processNode
    J --> K[Return k closest]:::resultNode
```

> `C` is the hand-off between the halves. The counter-intuitive bit is using a **max** heap to find the k *smallest* differences: the size-k heap's root is the weakest survivor, so one comparison decides whether a new element belongs in the answer set.

**Input:** array = {10, 15, 7, 3, 4}, X = 8, K = 2  
**Output:** 7 10

**Input:** array = {100, 80, 10, 5, 70}, X = 2, K = 3  
**Output:** 5 10 70

**Input:** array = {20, 40, 5, 100, 150}, X = 100, K = 3  
**Output:** 100 150 40

If the X itself present in the array, then it will be the part of the closest elements.

💡 **Method-1: Naive Solution**

For `k` times, we iterate through the array and find the closest element that hasn't been visited yet. After finding the closest element in a pass, we mark it as visited.

**Algorithm:**
1. Create a `visited` boolean array of size `n` initially set to `false`.
2. Loop `k` times: in each pass, scan the entire array to find the unvisited element with the smallest absolute difference from x.
3. Print the found element and mark it as visited.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 10, 30, 5, 40, 38, 80, 70 };
        int n = arr.length;
        int x = 35;
        int k = 3;
        printKClosest(arr, n, k, x); // 38 40 30
    }

    private static void printKClosest(int[] arr, int n, int k, int x) {
        boolean[] visited = new boolean[n]; // initially all false
        for (int i = 0; i < k; i++) {
            int min_diff = Integer.MAX_VALUE;
            int min_diff_idx = -1;
            
            for (int j = 0; j < n; j++) {
                if (!visited[j] && Math.abs(arr[j] - x) <= min_diff) {
                    min_diff = Math.abs(arr[j] - x);
                    min_diff_idx = j;
                }
            }
            System.out.print(arr[min_diff_idx] + " ");
            visited[min_diff_idx] = true;
        }
        System.out.println();
    }
}
```

**⚡ Time Complexity:** O(n * k) - Because for each of the `k` closest elements, we iterate through the array of size `n`.    
**💾 Auxiliary Space:** O(n) - We use a `visited` array of size `n`.

⚡ **Method-2: Using Max Heap**

1. **Initialize a Max Heap** : Use a `PriorityQueue` to create a max heap with a custom comparator that prioritizes elements based on their absolute difference from `x`.
2. **Insert the First K Elements** : Add the first `k` elements of the array into the heap along with their absolute differences from `x`. O(k log k)
3. **Iterate Over the Remaining Elements** : For each remaining element in the array, calculate its absolute difference from `x`. If this element’s difference is smaller than the largest difference in the heap (heap’s root), remove the root and add the current element along with its difference to the heap. O((n-k) log k)
4. **Collect Results from the Heap** : After processing all elements, the heap will contain the `k` closest elements. Extract all elements from the heap.
5. **Sort the Result** : Sort the extracted elements in ascending order to get the final sorted list of the k closest elements. O(k log k).

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.PriorityQueue;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 8, 6, 4, 10, 9 };
        int k = 3;
        int x = 7;
        List<Integer> closestElements = findClosestElements(arr, k, x);
        System.out.println(closestElements); // [6, 8, 9]
    }

    private static List<Integer> findClosestElements(int[] arr, int k, int x) {
        PriorityQueue<int[]> maxHeap = new PriorityQueue<>((a, b) -> (b[1] - a[1]));

        // Insert first k elements
        for (int i = 0; i < k; i++) {
            maxHeap.add(new int[] { arr[i], Math.abs(arr[i] - x) });
        }

        // Process remaining elements
        for (int i = k; i < arr.length; i++) {
            int diff = Math.abs(arr[i] - x);
            if (maxHeap.peek()[1] > diff) {
                maxHeap.poll();
                maxHeap.add(new int[] { arr[i], diff });
            }
        }

        // Collect results
        List<Integer> result = new ArrayList<>();
        while (!maxHeap.isEmpty()) {
            result.add(maxHeap.poll()[0]);
        }

        Collections.sort(result);
        return result;
    }
}
```

⚡ **Method-3: Binary Search on the window — O(log(N−k) + k)** *(LC 658 optimal — sorted input)* 🔥

Because LC 658's array is **sorted**, the k closest elements are a **contiguous window**. Binary-search its left index over `[0, N−k]`: at each step compare the element about to *leave* the window (`arr[mid]`) against the one about to *enter* (`arr[mid+k]`) — if `x` is farther from `arr[mid]`, the window must slide right.

It uses the one template from [06_Searching.md](06_Searching.md#binary-search-template-selector). Window start `mid` is a **candidate** when `x` is *not* farther from `arr[mid]` than from `arr[mid+k]`. We want the **smallest** such start, so save it and look left.

- Search `0 … N−k−1` so `arr[mid + k]` always exists. Seed `ans = N − k` (the last possible window) for when no earlier start qualifies.

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<Integer> findClosestElements(int[] arr, int k, int x) {
        int low = 0, high = arr.length - k - 1;     // high = N-k-1 → arr[mid + k] always exists
        int ans = arr.length - k;                   // no earlier start qualifies → last window
        while (low <= high) {
            int mid = low + (high - low) / 2;       // mid = left index of a size-k window
            if (x - arr[mid] <= arr[mid + k] - x) { // tie → keep left (smaller values)
                ans = mid;
                high = mid - 1;                     // look for an earlier start
            } else {
                low = mid + 1;                      // slide window right
            }
        }
        List<Integer> res = new ArrayList<>();
        for (int i = ans; i < ans + k; i++) {
            res.add(arr[i]);
        }
        return res;
    }
}
```

> 🎯 **This is the expected answer for LC 658.** It beats both the heap (O(N log k)) and QuickSelect (O(N)) by exploiting the sorted order, and the `<=` candidate check naturally keeps the smaller-valued window on a tie — exactly LC 658's tie-break. Use the heap/QuickSelect only when the input is **not** sorted (the GFG variant).

**⚡ Time:** O(log(N−k) + k) — binary search + building the result  
**💾 Auxiliary Space:** O(1) (excluding the output list)

<details>
<summary><b>💤 Method-4: QuickSelect — O(N) average (low priority — unsorted variant only)</b></summary>

> ⚠️ **Low priority — skim once.** This is the same one-sided QuickSelect pattern already taught (more canonically) in [§14 QuickSelect — Kth Largest](#quickselect-kth-largest) and [§16 K Closest Points](#16-k-closest-points-to-origin-lc-973) — if you know those, you already have this. It applies only to the **unsorted / GFG variant** (return *any* k closest, then sort). For **LC 658 the array is sorted**, so Method-3's binary search is strictly better: QuickSelect throws away the sorted order, and its `<`-by-distance partition doesn't honor the "smaller value wins on a tie" rule.

Partition by `|arr[i] - x|` so the k smallest-distance elements land in `arr[0..k-1]`, then sort that window for output.

```java
import java.util.*;
import java.util.concurrent.ThreadLocalRandom;

class Solution {
    public List<Integer> findClosestElements(int[] arr, int k, int x) {
        quickSelect(arr, 0, arr.length - 1, k, x);
        int[] window = Arrays.copyOfRange(arr, 0, k); // first k = the closest
        Arrays.sort(window);                          // output must be ascending
        List<Integer> res = new ArrayList<>();
        for (int v : window) res.add(v);
        return res;
    }

    // Select so arr[0..k-1] hold the k smallest by |value - x|
    private void quickSelect(int[] a, int lo, int hi, int k, int x) {
        if (lo >= hi) return;
        int p = partition(a, lo, hi, x);
        if (p < k) quickSelect(a, p + 1, hi, k, x);
        else if (p > k) quickSelect(a, lo, p - 1, k, x);
        // p == k → arr[0..k-1] are the k closest
    }

    private int partition(int[] a, int low, int high, int x) {
        int pivotIndex = low + ThreadLocalRandom.current().nextInt(high - low + 1);
        swap(a, pivotIndex, high);
        int pivotDist = Math.abs(a[high] - x);
        int i = low;                          // i = next slot for a closer-than-pivot element
        for (int j = low; j < high; j++) {
            if (Math.abs(a[j] - x) < pivotDist) {
                swap(a, i, j);
                i++;
            }
        }
        swap(a, i, high);
        return i;
    }

    private void swap(int[] a, int i, int j) {
        int t = a[i]; a[i] = a[j]; a[j] = t;
    }
}
```

**⚡ Time:** O(N) average, O(N²) worst (random pivot makes worst case astronomically unlikely)  
**💾 Auxiliary Space:** O(k) for the output window

---

</details>
<br/>

---

<a id="16-k-closest-points-to-origin-lc-973"></a>
## 16. K Closest Points to Origin 🔥🔥

**🎯 Problem:** Given an array of points `points[i] = [xi, yi]` and integer `k`, return the `k` closest points to the origin `(0, 0)`. Distance is Euclidean: `√(x² + y²)`. You may return the answer in any order. [LeetCode 973](https://leetcode.com/problems/k-closest-points-to-origin/)

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;

    A["Start: points[], k"]:::startNode --> B["Build Max Heap of size k<br/>ordered by distance² desc"]:::processNode
    B --> C["For each point"]:::processNode
    C --> D{"heap.size() > k?"}:::decisionNode
    D -- Yes --> E["Poll root<br/>(evict farthest)"]:::processNode
    D -- No --> F{"More points?"}:::decisionNode
    E --> F
    F -- Yes --> C
    F -- No --> G["Return heap contents"]:::resultNode
```

**Input:** points = [[1,3],[-2,2]], k = 1 → **Output:** [[-2,2]]  
*(√10 vs √8 — [-2,2] is closer)*

**Input:** points = [[3,3],[5,-1],[-2,4]], k = 2 → **Output:** [[3,3],[-2,4]]

💡 **Key insight:** Identical to K Largest Elements (§14) but with Euclidean distance as the key. Use a **Max Heap** of size k — keep the k *closest*, evict the *farthest* intruder. Compare `x²+y²` directly (no `√` needed — square root is monotone).

### Method 1: Max Heap — O(N log k)

```java
import java.util.PriorityQueue;

class Solution {
    public int[][] kClosest(int[][] points, int k) {
        // Max Heap: farthest point at root → easy eviction
        PriorityQueue<int[]> maxHeap = new PriorityQueue<>(
            (a, b) -> (b[0]*b[0] + b[1]*b[1]) - (a[0]*a[0] + a[1]*a[1])
        );

        for (int[] point : points) {
            maxHeap.offer(point);
            if (maxHeap.size() > k) {
                maxHeap.poll(); // evict farthest
            }
        }

        int[][] result = new int[k][2];
        for (int i = 0; i < k; i++) {
            result[i] = maxHeap.poll();
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(N log k) — each of N points does at most one offer + one poll  
**💾 Auxiliary Space:** O(k) — heap never exceeds k+1 elements

### Method 2: QuickSelect — O(N) average

```java
import java.util.Arrays;

class Solution {
    public int[][] kClosest(int[][] points, int k) {
        quickSelect(points, 0, points.length - 1, k);
        return Arrays.copyOfRange(points, 0, k);
    }

    private void quickSelect(int[][] pts, int lo, int hi, int k) {
        if (lo >= hi) return;
        int mid = partition(pts, lo, hi);
        if (mid < k) quickSelect(pts, mid + 1, hi, k);
        else if (mid > k) quickSelect(pts, lo, mid - 1, k);
    }

    private int partition(int[][] pts, int lo, int hi) {
        long pivotDist = dist(pts[hi]);
        int i = lo;
        for (int j = lo; j < hi; j++) {
            if (dist(pts[j]) <= pivotDist) {
                int[] t = pts[i]; pts[i++] = pts[j]; pts[j] = t;
            }
        }
        int[] t = pts[i]; pts[i] = pts[hi]; pts[hi] = t;
        return i;
    }

    private long dist(int[] p) {
        return (long)p[0]*p[0] + (long)p[1]*p[1];
    }
}
```

**⚡ Time Complexity:** O(N) average, O(N²) worst case  
**💾 Auxiliary Space:** O(log N) recursion stack

> 🎯 **Tier-1 / FAANG: QuickSelect is a must-know here, not optional.** The max-heap (O(N log k)) is the baseline that clears most Tier-2 loops, but at a strong bar the expected follow-up is the O(N)-average partition. Same `n-k` / one-sided-recursion skill as [§14 Kth Largest](#14-k-largest-elements) — learn it once, reuse it on both.

<details>
<summary><b>💡 Insight: Why Max Heap for K Closest (not Min Heap)?</b></summary>

Counter-intuitive! We want the K **closest**, yet we use a **Max** heap.

**Reason:** We need to evict the **farthest** point when heap exceeds size k. A Max Heap puts the farthest at the root, making eviction O(log k). If we used a Min Heap, finding the farthest requires scanning all k elements — O(k) per step.

**Rule:** To keep K items you want → guard with the **opposite** heap.
- Keep K closest → **Max** Heap (largest dist at root, first to go)
- Keep K largest values → **Min** Heap (smallest value at root, first to go)

---

</details>
<br/>

---

<a id="17-task-scheduler-lc-621"></a>
## 17. Task Scheduler 🔥

**🎯 Problem:** Given a list of CPU tasks (characters A–Z) and a non-negative integer `n` (cooldown), return the minimum number of intervals needed to finish all tasks. The same task must wait at least `n` intervals before running again; the CPU may idle during the wait. [LeetCode 621](https://leetcode.com/problems/task-scheduler/)

**① Each tick begins by releasing anything whose cooldown has expired back into the heap:**

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;
    classDef idleNode fill:#7C3AED,stroke:#7c3aed,stroke-width:2px,color:#fff,font-family:Inter;

    A["tasks[], n (cooldown)"]:::startNode --> B["Count frequencies<br/>Push to Max Heap"]:::processNode
    B --> C{"Heap or queue<br/>not empty?"}:::decisionNode
    C -- Yes --> D{"Cooldown queue<br/>head ready?"}:::decisionNode
    D -- Yes --> E["Return task<br/>to Max Heap"]:::processNode
    E --> F{"Max Heap<br/>empty?"}:::decisionNode
    D -- No --> F
    C -- No --> L["Return time"]:::resultNode
```

**② Then the tick either runs the most-frequent available task or idles — and re-queues it if copies remain:**

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;
    classDef idleNode fill:#7C3AED,stroke:#7c3aed,stroke-width:2px,color:#fff,font-family:Inter;

    F{"Max Heap<br/>empty?"}:::decisionNode -- No --> G["Poll most-frequent<br/>count--"]:::processNode
    F -- Yes --> H["CPU idles<br/>time++"]:::idleNode
    G --> I{"count > 0?"}:::decisionNode
    I -- Yes --> J["Push to cooldown<br/>[count, time+n+1]"]:::processNode
    I -- No --> K["time++"]:::processNode
    J --> K
    H --> C{"Heap or queue<br/>not empty?"}:::decisionNode
    K --> C
```

> `C` and `F` appear in both halves — they are the loop head and the hand-off. The greedy invariant lives in ②: always run the task with the **highest remaining count**, because that is the one most likely to force idle time later.

**Input:** tasks = ["A","A","A","B","B","B"], n = 2 → **Output:** 8  
*A → B → idle → A → B → idle → A → B*

**Input:** tasks = ["A","A","A","B","B","B"], n = 0 → **Output:** 6  
*No cooldown: AAABBB*

💡 **Key insight:** Greedily run the most frequent task first in each cooldown window (size n+1). This minimizes idle time. Use a **Max Heap** of task frequencies + a cooldown queue to track when tasks become available again.

### Method 1: Max Heap + Cooldown Queue — O(N)

```java
import java.util.*;

class Solution {
    public int leastInterval(char[] tasks, int n) {
        int[] freq = new int[26];
        for (char t : tasks) freq[t - 'A']++;

        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
        for (int f : freq) if (f > 0) maxHeap.offer(f);

        // [remainingCount, timeWhenAvailable]
        Queue<int[]> cooldown = new LinkedList<>();
        int time = 0;

        while (!maxHeap.isEmpty() || !cooldown.isEmpty()) {
            // Release tasks whose cooldown has expired
            if (!cooldown.isEmpty() && cooldown.peek()[1] <= time) {
                maxHeap.offer(cooldown.poll()[0]);
            }

            if (!maxHeap.isEmpty()) {
                int count = maxHeap.poll() - 1;
                if (count > 0) cooldown.offer(new int[]{count, time + n + 1});
            }
            // else CPU idles this interval
            time++;
        }
        return time;
    }
}
```

**⚡ Time Complexity:** O(N log 26) = O(N) — heap bounded by 26 task types  
**💾 Auxiliary Space:** O(26) = O(1)

### Method 2: Greedy Formula — O(N)

```java
import java.util.Arrays;

class Solution {
    public int leastInterval(char[] tasks, int n) {
        int[] freq = new int[26];
        for (char t : tasks) freq[t - 'A']++;
        Arrays.sort(freq);

        int maxFreq = freq[25];
        int idleSlots = (maxFreq - 1) * n;

        for (int i = 24; i >= 0 && idleSlots > 0; i--) {
            idleSlots -= Math.min(freq[i], maxFreq - 1);
        }

        return tasks.length + Math.max(0, idleSlots);
    }
}
```

**⚡ Time Complexity:** O(N + 26 log 26) = O(N)  
**💾 Auxiliary Space:** O(1)

<details>
<summary><b>💡 Insight: Formula intuition — why (maxFreq - 1) × n?</b></summary>

Imagine A appears 3 times with cooldown n = 2:

```
| A _ _ | A _ _ | A |
  block1   block2  last A
```

- `maxFreq - 1 = 2` full blocks, each with `n = 2` idle slots → total idle budget = `(maxFreq - 1) × n = 4`.
- Fill slots with other tasks (B, C, …). Each task with same maxFreq fills `maxFreq-1` slots (one per block, not the final position).
- If all idle slots are filled → answer = `tasks.length`.
- If idle slots remain → answer = `tasks.length + remaining idle`.

**Edge case n=0:** idleSlots = 0, formula returns `tasks.length` directly. ✅

---

</details>
<br/>

---

<a id="18-merge-k-sorted-arrays"></a>
## 18. Merge K-Sorted Arrays 🔥🔥

**🎯 Problem:** Given K-sorted arrays, merge them into a single sorted array. [Problem](https://www.geeksforgeeks.org/problems/merge-k-sorted-arrays/1) | [23](https://leetcode.com/problems/merge-k-sorted-lists/)

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;

    A[Start: K sorted arrays]:::startNode --> B[Create Min Heap]:::processNode
    B --> C[Insert first element of each array]:::processNode
    C --> D{Heap not empty?}:::decisionNode
    D -->|Yes| E[Extract min]:::processNode
    E --> F[Add to result]:::processNode
    F --> G{More elements in same array?}:::decisionNode
    G -->|Yes| H[Insert next element]:::processNode
    G -->|No| D
    H --> D
    D -->|No| I[Merged Sorted Array]:::resultNode
```

**Input:** `arr[][] = {{10, 20, 30}, {5, 15}, {1, 9, 11, 18}}`  
**Output:** `{1, 5, 9, 10, 11, 15, 18, 20, 30}`

**Input:** `arr[][] = {{5, 20, 30}, {1, 2, 3}}`  
**Output:** `{1, 2, 5, 20, 30}`

💡 The super naive solution is to create an array, put all elements in this array, and then sort the resultant array. Time complexity will be O(nk log nk) where k is the number of input arrays, and n is the maximum number of elements in an array.

💡 The naive solution is to copy the first array to a new array `res[]`. Do the following for the remaining arrays starting from the second array:- merge the current array into `res[]` (Merge process of the merge sort algorithm). Time complexity = O(n + 2n + 3n + … + kn) = O(n k^2)

⚡ Efficient approach using Min Heap data structure in O(n*k log k):-

1. **Define the`HeapNode` Class**: Create a class `HeapNode` to store the value, array index, and element index.
2. **Initialize the Min Heap** : Use a `PriorityQueue` to create a min heap that orders elements based on their value.
3. **Insert the First Element of Each Array** : Add the first element from each array to the min heap along with the array index and element index. Calculate the total size of the result array.
4. **Process the Heap** :
   * Extract the smallest element from the heap.
   * Add the extracted value to the result array.
   * Insert the next element from the same array into the heap if available.
5. **Collect and Return Results** :
   * Continue until the heap is empty.
   * Return the result array which contains the merged elements in sorted order.

```java
import java.util.Arrays;
import java.util.Comparator;
import java.util.PriorityQueue;

public class Test {

    static class HeapNode {
        int value;
        int arrayIndex; // position of array
        int elementIndex; // position of element in array

        public HeapNode(int value, int arrayIndex, int elementIndex) {
            this.value = value;
            this.arrayIndex = arrayIndex;
            this.elementIndex = elementIndex;
        }
    }

    public static void main(String[] args) {
        int[][] arr = { { 10, 20, 30 }, { 5, 15 }, { 1, 9, 11, 18 } };
        int[] result = mergeKSortedArrays(arr);
        System.out.println(Arrays.toString(result));
        // [1, 5, 9, 10, 11, 15, 18, 20, 30]
    }

    private static int[] mergeKSortedArrays(int[][] arr) {
        PriorityQueue<HeapNode> minHeap = new PriorityQueue<>((a, b) -> a.value - b.value);
        int totalSize = 0;

        // Insert the first element of each array into the heap
        for (int i = 0; i < arr.length; i++) {
            if (arr.length > 0) {
                minHeap.add(new HeapNode(arr[i][0], i, 0));
                totalSize += arr[i].length;
            }
        }

        int[] result = new int[totalSize];
        int index = 0;

        // Process the heap
        while (!minHeap.isEmpty()) {
            HeapNode current = minHeap.poll();
            result[index++] = current.value;
            int arrayIndex = current.arrayIndex;
            int elementIndex = current.elementIndex;

            // Insert the next element of the same array into the heap
            if (elementIndex + 1 < arr[arrayIndex].length) {
                minHeap.add(new HeapNode(arr[arrayIndex][elementIndex + 1], 
                   arrayIndex, elementIndex + 1));
            }
        }

        return result;
    }
}
```

---

<a id="19-the-median-of-a-stream"></a>
## 19. The median of a Stream 🔥🔥

**🎯 Problem:** 
📊 Array[ ] = {25, 7, 10, 15, 20}  
Output: 25 16 10 12.5 15  
[Problem](https://practice.geeksforgeeks.org/problems/find-median-in-a-stream-1587115620/1) | [295](https://leetcode.com/problems/find-median-from-data-stream/)

**① Setup — two heaps facing each other, and the size comparison that routes every new element:**

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;

    A[Start: Stream of numbers]:::startNode --> B[Initialize: smallerHalf MaxHeap, greaterHalf MinHeap]:::processNode
    B --> C[Add first element to smallerHalf]:::processNode
    C --> D[Print as median]:::processNode
    D --> E[For each new element]:::processNode
    E --> F{smallerHalf.size > greaterHalf.size?}:::decisionNode
```

**② Case A — `smallerHalf` is already one bigger, so this element must end up on the right, giving an even count:**

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;

    F{smallerHalf.size > greaterHalf.size?}:::decisionNode -->|Yes| G{New < smallerHalf.peek?}:::decisionNode
    G -->|Yes| H[Move max to greaterHalf<br/>Add new to smallerHalf]:::processNode
    G -->|No| I[Add new to greaterHalf]:::processNode
    H --> J[Median = avg of both roots]:::resultNode
    I --> J
```

**③ Case B — sizes are equal, so `smallerHalf` grows by one and its root *is* the median (odd count):**

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;

    F{smallerHalf.size > greaterHalf.size?}:::decisionNode -->|No| K{New <= smallerHalf.peek?}:::decisionNode
    K -->|Yes| L[Add to smallerHalf]:::processNode
    K -->|No| M[Add to greaterHalf<br/>Move min to smallerHalf]:::processNode
    L --> N[Median = smallerHalf.peek]:::resultNode
    M --> N
```

**④ Loop control — after either case, report and take the next element:**

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;

    J[Median = avg of both roots]:::resultNode --> O{More elements?}:::decisionNode
    N[Median = smallerHalf.peek]:::resultNode --> O
    O -->|Yes| E[For each new element]:::processNode
    O -->|No| P[End]:::resultNode
```

> `F` is the branch point shared by ②/③; `J` and `N` feed ④. The whole invariant is two lines: keep `smallerHalf.size` equal to or exactly one more than `greaterHalf.size`, and keep every element in `smallerHalf` ≤ every element in `greaterHalf`. The cross-heap "move the root over" steps in ②/③ exist purely to restore the second half of that invariant.

| Sequence | Median |
| :--- | :--- |
| {25} | 25 |
| {25, 7} | (25+7)/2 = 16 |
| {25, 7, 10} | 10 |
| {25, 7, 10, 15} | (10+15)/2 = 12.5 |
| {25, 7, 10, 15, 20} | 15 |
  
arr[ ] = {20, 10, 30, 7}  
Output: 20 15 20 15

| Sequence | Median |
| :--- | :--- |
| {20} | 20 |
| {20, 10} | 15 |
| {20, 10, 30} | 20 |
| {20, 10, 30, 7} | 15 |
  
💡 The naive solution is to maintain a temporary sorted array and find the median with this logic:-

```java
if (size % 2 != 0) return temp[size/2];
else return (temp[size/2] + temp[(size-1)/2]);
```
  
**Array state tracking internally:**

| Array `temp[]` | Size | Median |
| :--- | :--- | :--- |
| `[ 25 ]` | 1 | 25 |
| `[ 7, 25 ]` | 2 | (7+25)/2 = 16 |
| `[ 7, 10, 25 ]` | 3 | 10 |
| `[ 7, 10, 15, 25 ]` | 4 | (10+15)/2 = 12.5 |
| `[ 7, 10, 15, 20, 25 ]` | 5 | 15 |

**Limitation:** For each element, we have to insert and sort by shifting elements to the right, and it requires O(n) time complexity for each element, so total time complexity is O(n^2).

⚡ **Efficient Solution using Heap**

We will use 2 containers first container will keep smaller half elements (max heap), and the second container will contain greater half elements (min heap). If there are even elements then we will divide half-half elements, else we will put 1 extra in the first container.

How do we choose min or max heap? In the smaller half, we need the maximum element therefore we will use the max heap, and in the greater half we need the minimum element therefore we will use the min heap.  
**⚡ Time Complexity:** O(n log n)

Steps:

1. **Initialize Heaps** :
   * **Max Heap (`smallerHalf`)**: Keeps track of the smaller half of numbers.
   * **Min Heap (`greaterHalf`)**: Keeps track of the larger half of numbers.

2. **Add the First Element** :
   * Add the first element to the `smallerHalf` and print it as the median.

3. **Process Each Element** : For each new element:
   * Add it to the appropriate heap.
   * Balance the heaps if necessary.
   * Print the median:
     * If heaps are equal in size, the median is the average of the roots.
     * Otherwise, the median is the root of the larger heap.

#### 🧠 Dry Run for `[25, 7, 10, 15, 20]`

`S` = **Max Heap** (`smallerHalf`), `G` = **Min Heap** (`greaterHalf`)

| Step (Element) | Action & Balancing Logic | `smallerHalf` | `greaterHalf` | Median |
| :--- | :--- | :--- | :--- | :--- |
| **1 (25)** | Heaps empty, push to `S` | `[25]` | `[]` | **25** |
| **2 (7)** | `S > G`. Since 7 < 25, move 25 to `G`, push 7 to `S` | `[7]` | `[25]` | `(7+25)/2` = **16.0** |
| **3 (10)** | Heaps equal size. Since 10 > 7, push 10 to `G`, then move `G`'s min (10) to `S` | `[10, 7]` | `[25]` | `S.peek()` = **10** |
| **4 (15)** | `S > G`. Since 15 > 10, simply push 15 to `G` | `[10, 7]` | `[15, 25]` | `(10+15)/2` = **12.5** |
| **5 (20)** | Heaps equal size. Since 20 > 10, push 20 to `G`, then move `G`'s min (15) to `S` | `[15, 10, 7]` | `[20, 25]` | `S.peek()` = **15** |

```java
import java.util.Collections;
import java.util.PriorityQueue;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 25, 7, 10, 15, 20 };
        medians(arr); // Output: 25 16.0 10 12.5 15 
    }

    private static void medians(int[] arr) {
        PriorityQueue<Integer> smallerHalf = new PriorityQueue<>(Collections.reverseOrder());
        PriorityQueue<Integer> greaterHalf = new PriorityQueue<>();

        smallerHalf.add(arr[0]);
        System.out.print(arr[0] + " ");

        for (int i = 1; i < arr.length; i++) {
            int x = arr[i];

            if (smallerHalf.size() > greaterHalf.size()) {
                // If the current element is smaller than the max of the smaller half
                if (x < smallerHalf.peek()) {
                    greaterHalf.add(smallerHalf.poll());
                    smallerHalf.add(x);
                } else {
                    greaterHalf.add(x);
                }
                System.out.print(((double) (smallerHalf.peek() + greaterHalf.peek()) / 2) + " ");
            } else {
                // If the current element is less than or equal to the max of the smaller half
                if (x <= smallerHalf.peek()) {
                    smallerHalf.add(x);
                } else {
                    greaterHalf.add(x);
                    smallerHalf.add(greaterHalf.poll());
                }
                System.out.print(smallerHalf.peek() + " ");
            }
        }
    }
}
```

---

<a id="20-last-stone-weight-lc-1046"></a>
## 20. Last Stone Weight — LC 1046 ⚡

**🎯 Problem:** [1046 — Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) — You are given an array `stones`. On each turn, take the **two heaviest** stones and smash them: if equal, both are destroyed; otherwise the lighter is destroyed and the heavier is reduced by the lighter's weight. Return the weight of the last remaining stone, or `0` if none remain.

**Input:** `stones = [2,7,4,1,8,1]` → **Output:** `1`

> 7,8 → 1 left; `[2,4,1,1,1]` → 2,4 → 2 left; `[2,1,1,1]` → 2,2 → 0 left; `[1,1]` → 0 left; `[1]` → **1**.

📌 **Pattern:** repeatedly needing the *two largest* live values = a **max-heap**. Each turn polls twice and (maybe) pushes the difference back.

```java
import java.util.PriorityQueue;
import java.util.Collections;

class Solution {
    public int lastStoneWeight(int[] stones) {
        // max-heap: largest at root
        PriorityQueue<Integer> heap = new PriorityQueue<>(Collections.reverseOrder());
        for (int s : stones) heap.offer(s);

        while (heap.size() > 1) {
            int a = heap.poll();        // heaviest
            int b = heap.poll();        // second heaviest
            if (a != b) heap.offer(a - b);   // push the remainder
        }
        return heap.isEmpty() ? 0 : heap.peek();
    }
}
```

**Time Complexity:** O(n log n) — up to `n` smashes, each with O(log n) heap ops.  
**Space Complexity:** O(n) — the heap.

> 💡 **Why a heap, not sorting once?** The two largest *change* after every smash (a new difference is inserted). A one-time sort goes stale; the heap keeps the "two largest" query O(log n) as the multiset mutates. This "repeatedly pull the extreme, push a derived value" shape is the warm-up for harder heap-simulation problems.

---

<a id="21-kth-largest-element-in-a-stream-lc-703"></a>
## 21. Kth Largest Element in a Stream — LC 703 🔥

**🎯 Problem:** [703 — Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) — Design a class that, given `k` and an initial array, returns the **kth largest** element each time a new value is added (kth largest in sorted order, **not** the kth distinct).

```
KthLargest(3, [4,5,8,2])
add(3) → 4      // [2,3,4,5,8], 3rd largest = 4
add(5) → 5      // [2,3,4,5,5,8] → 5
add(10) → 5
add(9) → 8
add(4) → 8
```

📌 **Key insight — min-heap of size `k`.** Keep exactly the `k` largest seen so far in a **min-heap**. The **root (the minimum of those k)** *is* the kth largest overall. On each `add`: offer, and if the heap exceeds `k`, poll the smallest. Return the root.

> Counter-intuitive but correct: to track the kth *largest*, you hold the top-k in a **min**-heap so the weakest survivor — the kth largest — sits at the root for O(1) reads and cheap eviction. (Same size-k min-heap trick as Top-K by frequency.)

```java
import java.util.PriorityQueue;

class KthLargest {
    private final PriorityQueue<Integer> minHeap = new PriorityQueue<>();
    private final int k;

    public KthLargest(int k, int[] nums) {
        this.k = k;
        for (int n : nums) add(n);   // reuse add() to build the size-k heap
    }

    public int add(int val) {
        minHeap.offer(val);
        if (minHeap.size() > k) minHeap.poll();   // drop the smallest
        return minHeap.peek();                     // root = kth largest
    }
}
```

**Time Complexity:** `add` is O(log k); constructor O(n log k).  
**Space Complexity:** O(k) — the heap never exceeds `k` elements.

> 💡 **Why size-k min-heap beats a size-k max-heap of all elements.** A max-heap of everything answers "kth largest" only by polling k times (O(k log n)) *and* mutates the structure. The size-k min-heap caps memory at O(k) and answers in O(1) via `peek()` — the ideal streaming structure when `k ≪ n`.

---

<a id="22-design-twitter-lc-355"></a>
## 22. Design Twitter — LC 355 🔥

**🎯 Problem:** [355 — Design Twitter](https://leetcode.com/problems/design-twitter/) — Design a simplified Twitter supporting four operations: `postTweet(userId, tweetId)`, `getNewsFeed(userId)` (the **10 most recent** tweet IDs in the user's feed — their own tweets plus those of everyone they follow, newest first), `follow(followerId, followeeId)`, and `unfollow(followerId, followeeId)`.

> 🧩 **Why it's a heap problem:** `getNewsFeed` must merge several time-ordered tweet lists and surface the **10 most recent** across all of them — that's a **k-way merge by timestamp**, the exact max-heap pattern from [§18 Merge K-Sorted Arrays](#18-merge-k-sorted-arrays). Each followee's tweet list is already sorted by time (append-only), so we never sort — we just merge.

```mermaid
flowchart TD
    %% Premium Dark Mode Styling
    classDef default fill:#1E1E2E,stroke:#444,stroke-width:2px,color:#fff,font-family:Inter;
    classDef startNode fill:#3b82f6,stroke:#3B82F6,stroke-width:2px,color:#fff,font-family:Inter;
    classDef processNode fill:#059669,stroke:#059669,stroke-width:2px,color:#fff,font-family:Inter;
    classDef decisionNode fill:#D97706,stroke:#d97706,stroke-width:2px,color:#fff,font-family:Inter;
    classDef resultNode fill:#DC2626,stroke:#dc2626,stroke-width:2px,color:#fff,font-family:Inter;

    A[getNewsFeed userId]:::startNode --> B[Authors = self + followees]:::processNode
    B --> C[Seed max-heap with<br/>each author's latest tweet]:::processNode
    C --> D{Heap empty OR feed size = 10?}:::decisionNode
    D -->|No| E[Poll most-recent tweet<br/>add id to feed]:::processNode
    E --> F[Push that author's<br/>previous tweet to heap]:::processNode
    F --> D
    D -->|Yes| G[Return feed - up to 10 ids]:::resultNode
```

### 🧠 Data Model

| Structure | Type | Purpose |
| :--- | :--- | :--- |
| `timestamp` | global `int` counter | Monotonic clock — increments on every tweet so newer tweets compare greater. |
| `tweets` | `Map<Integer, List<int[]>>` | `userId → list of [time, tweetId]`, append-only, so each list is already time-sorted. |
| `following` | `Map<Integer, Set<Integer>>` | `userId → set of followee ids`. |

### ⚡ Efficient Solution — k-way merge with a max-heap

Instead of dumping *all* tweets from *all* followees into the heap, we **seed the heap with only the latest tweet from each author**, then lazily pull the next-most-recent tweet from whichever author we just popped. The heap therefore holds at most one entry per author, and we pop at most 10 times.

```java
class Twitter {
    private int timestamp = 0;
    private final Map<Integer, List<int[]>> tweets = new HashMap<>();    // userId -> [time, tweetId]
    private final Map<Integer, Set<Integer>> following = new HashMap<>(); // userId -> followeeIds

    public void postTweet(int userId, int tweetId) {
        tweets.computeIfAbsent(userId, k -> new ArrayList<>())
              .add(new int[]{timestamp++, tweetId});
    }

    public List<Integer> getNewsFeed(int userId) {
        // Max-heap ordered by timestamp (most recent first)
        PriorityQueue<int[]> maxHeap = new PriorityQueue<>((a, b) -> b[0] - a[0]);

        // Candidate authors = the user + everyone they follow
        Set<Integer> authors = new HashSet<>(following.getOrDefault(userId, Set.of()));
        authors.add(userId);

        // Seed: each author's most recent tweet → entry = [time, tweetId, author, index]
        for (int author : authors) {
            List<int[]> list = tweets.get(author);
            if (list != null && !list.isEmpty()) {
                int last = list.size() - 1;
                maxHeap.offer(new int[]{list.get(last)[0], list.get(last)[1], author, last});
            }
        }

        List<Integer> feed = new ArrayList<>();
        while (!maxHeap.isEmpty() && feed.size() < 10) {
            int[] top = maxHeap.poll();
            feed.add(top[1]);                       // tweetId
            int author = top[2], idx = top[3];
            if (idx > 0) {                          // pull this author's previous tweet
                int[] prev = tweets.get(author).get(idx - 1);
                maxHeap.offer(new int[]{prev[0], prev[1], author, idx - 1});
            }
        }
        return feed;
    }

    public void follow(int followerId, int followeeId) {
        if (followerId == followeeId) return;       // can't follow yourself
        following.computeIfAbsent(followerId, k -> new HashSet<>()).add(followeeId);
    }

    public void unfollow(int followerId, int followeeId) {
        Set<Integer> set = following.get(followerId);
        if (set != null) set.remove(followeeId);
    }
}
```

<details>
<summary><b>💡 Insight: why seed only the latest tweet per author?</b></summary>

The naive version pushes **every** tweet of every followee into the heap — O(T) space and O(T log T) time, where `T` is the total tweet count. But `getNewsFeed` only ever needs 10 results. By seeding one entry per author and lazily pushing the previous tweet after each pop, the heap stays at **O(f)** (f = number of followees) and we do at most **10 pops**. This is the same lazy k-way-merge trick used for [§18 Merge K Sorted Lists](#18-merge-k-sorted-arrays) — never materialize more of each list than you've consumed.

---

</details>
<br/>

**⚡ Complexity**

| Operation | Time | Space |
| :--- | :--- | :--- |
| `postTweet` | O(1) amortized | O(1) per tweet |
| `getNewsFeed` | O(f log f) — seed f authors, pop ≤ 10, each heap op O(log f) | O(f) heap |
| `follow` / `unfollow` | O(1) | O(1) |

> 💡 **Interview tip:** The interviewer's follow-up is almost always *"how does this scale to millions of followers?"* — pivot to the **fan-out-on-write vs fan-out-on-read** trade-off (precompute each user's feed on post vs merge-on-read like above). Celebrities with millions of followers break fan-out-on-write, so real systems use a hybrid. That connects this LLD answer to the **Design Twitter / News Feed HLD** discussion.

---

<a id="quick-reference--all-practice-problems"></a>
## 23. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode**, **GeeksforGeeks**, and **Naukri** problem referenced in this document, organized by topic.

### 📚 Theory & Concept Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [Operations on Binary Min Heap](https://practice.geeksforgeeks.org/problems/operations-on-binary-min-heap/1) | GFG | 🟡 Medium | [§3 Binary Heap Implementation](#3-binary-heap-implementation) | 🔥 High |
| 2 | [Does array represent Heap](https://www.geeksforgeeks.org/problems/does-array-represent-heap4345/1) | GFG | 🟢 Basic | [§5 Binary Heap Heapify](#5-binary-heap-heapify) | 💡 Medium |
| 3 | [Heap Sort](https://practice.geeksforgeeks.org/problems/heap-sort/1) | GFG | 🟡 Medium | [§10 Heap Sort](#10-heap-sort) | 🔥 High |
| 4 | [Sort an Array](https://leetcode.com/problems/sort-an-array/) | LC 912 | 🟡 Medium | [§10 Heap Sort](#10-heap-sort) | 🔥 High |

### 💻 Practice Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 5 | [Sort a K-Sorted Array](https://practice.geeksforgeeks.org/problems/nearly-sorted-1587115620/1) | GFG | 🟡 Medium | [§12 Sort a K-Sorted Array](#12-sort-a-k-sorted-array) | 🔥 High |
| 6 | [Maximize Toys](https://www.geeksforgeeks.org/problems/maximize-toys0331/1) | GFG | 🟢 Easy | [§13 Buy Maximum Items with the Given Sum](#13-buy-maximum-items-with-the-given-sum) | 💡 Medium |
| 7 | [Maximum Ice Cream Bars](https://leetcode.com/problems/maximum-ice-cream-bars/) | LC 1833 | 🟡 Medium | [§13 Buy Maximum Items with the Given Sum](#13-buy-maximum-items-with-the-given-sum) | 💡 Medium |
| 8 | [K Largest Elements](https://practice.geeksforgeeks.org/problems/k-largest-elements4206/1) | GFG | 🟡 Medium | [§14 K Largest Elements](#14-k-largest-elements) | 🔥 High |
| 9 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/description/) | LC 215 | 🟡 Medium | [§14 K Largest Elements](#14-k-largest-elements) | 🔥 High |
| 10 | [K Closest Elements](https://practice.geeksforgeeks.org/problems/k-closest-elements3619/1) | GFG | 🟡 Medium | [§15 K Closest Elements](#15-k-closest-elements) | 🔥 High |
| 11 | [Find K Closest Elements](https://leetcode.com/problems/find-k-closest-elements/) | LC 658 | 🟡 Medium | [§15 K Closest Elements](#15-k-closest-elements) | 🔥 High |
| 12 | [Merge K-Sorted Arrays](https://practice.geeksforgeeks.org/problems/merge-k-sorted-arrays/1) | GFG | 🟡 Medium | [§18 Merge K-Sorted Arrays](#18-merge-k-sorted-arrays) | 🔥 Very High |
| 13 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | LC 23 | 🔴 Hard | [§18 Merge K-Sorted Arrays](#18-merge-k-sorted-arrays) | 🔥 Very High |
| 14 | [Find Median in a Stream](https://practice.geeksforgeeks.org/problems/find-median-in-a-stream-1587115620/1) | GFG | 🔴 Hard | [§19 The median of a Stream](#19-the-median-of-a-stream) | 🔥 Very High |
| 15 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) | LC 295 | 🔴 Hard | [§19 The median of a Stream](#19-the-median-of-a-stream) | 🔥 Very High |
| 16 | [Sliding Window Median](https://leetcode.com/problems/sliding-window-median/) | LC 480 | 🔴 Hard | [§19 The median of a Stream](#19-the-median-of-a-stream) | 🔥 High |
| 17 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) | LC 973 | 🟡 Medium | [§16 K Closest Points to Origin](#16-k-closest-points-to-origin-lc-973) | 🔥🔥 Very High |
| 18 | [Task Scheduler](https://leetcode.com/problems/task-scheduler/) | LC 621 | 🟡 Medium | [§17 Task Scheduler](#17-task-scheduler-lc-621) | 🔥 High |
| 19 | [Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) | LC 1046 | 🟢 Easy | [§20 Last Stone Weight](#20-last-stone-weight-lc-1046) | 💡 Medium |
| 20 | [Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) | LC 703 | 🟢 Easy | [§21 Kth Largest Element in a Stream](#21-kth-largest-element-in-a-stream-lc-703) | 🔥 High |
| 21 | [Design Twitter](https://leetcode.com/problems/design-twitter/) | LC 355 | 🟡 Medium | [§22 Design Twitter](#22-design-twitter-lc-355) | 🔥 High |

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  :  4 problems  █████░░░░░░░░░░░░░░░░░░░░░  (19%)
🟡 Medium        : 13 problems  ████████████████░░░░░░░░░  (62%)
🔴 Hard          :  4 problems  █████░░░░░░░░░░░░░░░░░░░░░  (19%)
─────────────────────────────
📌 Total         : 21 problems
🔗 LeetCode      : 12 problems
🔗 GeeksforGeeks :  9 problems
```

> 💡 **Tip:** Master **Min/Max Heaps** logic first before moving on to K-sorted variants and Medians. The 🔴 Hard median problem is frequently asked in **FAANG** interviews.

---

<a id="24-section-coverage-tracker"></a>