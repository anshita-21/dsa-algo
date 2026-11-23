# Binary Search Tree

**Binary Search Tree (BST)** | A BST is a binary tree where data is organized so that for every node, all values in the left subtree are smaller and all values in the right subtree are greater. This enables search, insert, delete, floor, and ceiling operations in O(H) time, where H is the height of the tree.

> ### 🎯 Interview Relevance Guide — Theory Sections
>
> #### 🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**Why BST**](#why-bst) | Interviewers ask "why BST over array/hashing?" — know the tradeoffs |  
> | [**BST Introduction**](#bst-introduction) | Core BST property, structure, and how order of insertion affects shape |  
> | [**Search in BST**](#search-in-bst) | Foundation for all BST operations — recursive and iterative |  
> | [**Insert in BST**](#insert-in-bst) | Always inserts at leaf — know both recursive and iterative |  
> | [**Deletion in BST**](#deletion-in-bst) | Three cases (leaf, one child, two children) — very frequently asked |  
> | [**Floor and Ceiling in BST**](#floor-in-bst) | Common BST interview questions — search-like O(H) approach |  
> | [**TreeSet in Java**](#treeset-in-java) · [**TreeMap in Java**](#treemap-in-java) | You'll use these in coding rounds — know the API and O(log n) guarantees |  
> | [**Applications of BST**](#applications-of-bst) | When to use BST vs Hashing — sorted data, floor/ceiling, doubly-ended priority queue |
>
> #### ⭐ Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**Self Balancing BST**](#self-balancing-bst) | Know why balancing matters and what rotations do at a high level |  
> | [**AVL Tree**](#avl-tree) | Know balance factor rule and four rotation cases — rarely need to code it |  
> | [**Red Black Tree**](#red-black-tree) | Know properties and why it's preferred in libraries — never asked to implement |
>
> #### 🔵 Safe to Skip (Low Interview Value)
>
> | Section | Why |  
> |:---|:---|  
> | **AVL Tree detailed rotation examples** | Understanding the concept is enough — you won't implement AVL from scratch |  
> | **Red Black Tree coloring rules** | Too deep — just know it exists and is used by TreeMap/TreeSet |  
> | **Height formula for AVL Tree** | Academic — `1.44 * log₂(n)` is trivia, not interview material |
>
> 💡 **~70% of the theory is interview-relevant.** Focus on the **core BST operations** (search, insert, delete, floor, ceiling) and the **Java API** (TreeSet/TreeMap). Skip the **detailed self-balancing implementations**. Your time is better spent on the **9 problem sections** that follow.

---

## 1. 📑 Table of Contents 💤

> **Relevance:** 🔥🔥 Very High · 🔥 High · ⚡ Medium · 💤 Low

#### 📚 Theory
- [2. Why BST](#why-bst) 🔥
- [3. BST Introduction](#bst-introduction) 🔥
- [4. Search in BST](#search-in-bst) 🔥
- [5. Insert in BST](#insert-in-bst) 🔥
- [6. Deletion in BST](#deletion-in-bst) 🔥
- [7. Floor in BST](#floor-in-bst) 🔥
- [8. Ceiling in BST](#ceiling-in-bst) 🔥
- [9. Self Balancing BST](#self-balancing-bst) ⚡
  - [9.a. AVL Tree](#avl-tree) 💤 *(rotation mechanics — out of scope)*
  - [9.b. Red Black Tree](#red-black-tree) 🔥
- [10. Applications of BST](#applications-of-bst) 🔥
- [11. TreeSet in Java](#treeset-in-java) 🔥
  - [11.a. Ceiling / Smaller on Left in an Array](#11a-ceiling-and-smaller-on-left) ⚡
- [12. TreeMap in Java](#treemap-in-java) 🔥

#### 🟢 Basic BST Problems
- [13. Check for BST](#13-check-for-bst) 🔥🔥

#### 🔵 Medium BST Problems
- [14. Find Kth Smallest in BST](#14-find-kth-smallest-in-bst) 🔥🔥
- [15. Binary Search Tree Iterator](#15-bst-iterator) 🔥
- [16. Pair Sum with Given BST](#16-pair-sum-with-given-bst) ⚡
- [17. Fix BST with Two Nodes Swapped](#17-fix-bst-with-two-nodes-swapped) 🔥

#### 🟡 Vertical Line Problems (using BST/TreeMap)
- [18. Vertical Sum in a Binary Tree](#18-vertical-sum-in-a-binary-tree) ⚡
- [19. Vertical Traversal of Binary Tree](#19-vertical-traversal-of-binary-tree) 🔥
- [20. Top View of Binary Tree](#20-top-view-of-binary-tree) 🔥
  - [20.a. Bottom View of Binary Tree](#20a-bottom-view-of-binary-tree) ⚡ *(one-line variant)*

#### 🔴 Advanced Problems
- [21. Lowest Common Ancestor of a BST](#21-lowest-common-ancestor-of-a-bst-) 🔥🔥

Others

---

<a id="why-bst"></a>
## 2. Why BST 🔥

Before introducing BST, consider this problem: you have a set of items and want to perform these operations — **search**, **insert**, **delete**, **find closest value**, and **sorted traversal**.

| Data Structure | Search | Insert | Delete | Closest | Sorted Traversal |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Unsorted Array** | O(n) | O(1) | O(n) | O(n) | O(n log n) |
| **Sorted Array** | O(log n) | O(n) | O(n) | O(log n) | O(n) |
| **Linked List** | O(n) | O(1) | O(n) | O(n) | O(n log n) |
| **Sorted Linked List** | O(n) | O(n) | O(n) | O(n) | O(n) |
| **Hash Table** | **O(1)** | **O(1)** | **O(1)** | O(n) | O(n log n) |
| **Balanced BST** | **O(log n)** | **O(log n)** | **O(log n)** | **O(log n)** | **O(n)** |

> 🔑 **Key Point:** Hash Table beats BST for search/insert/delete. But BST wins when you **also** need closest value, floor, ceiling, or sorted traversal. Use BST when you need ordered operations alongside search/insert/delete.

⚖️ **BST vs Hashing — When to use which:**

| Use Case | Best Choice |
|:---|:---|
| Only search, insert, delete | Hash Table (O(1) average) |
| Search + insert + delete + **floor/ceiling/closest** | Self-Balancing BST |
| Search + insert + delete + **sorted traversal** | Self-Balancing BST |
| Maintaining a **sorted stream** of data | Self-Balancing BST |

> ⚠️ **Warning:** A plain BST does **not** guarantee O(log n). The time complexity is O(H) where H is the height. Height can be O(n) for a skewed tree. Only a **balanced** BST guarantees O(log n).

---

<a id="bst-introduction"></a>
## 3. BST Introduction 🔥

📖 In a BST, data is organized so that searching can skip roughly half the items at each step — the same idea as binary search on arrays, but in a linked data structure.

**BST Property:** For every node:
- 🔗 All values in the **left subtree** are **smaller**
- 🔗 All values in the **right subtree** are **greater**
- 📝 We generally consider **distinct values** only

```
        50
       /  \
     30    70
    / \   / \
  20  40 60  80
```

🌳 In this BST, 50 is the root. Everything left of 50 (30, 20, 40) is smaller. Everything right of 50 (70, 60, 80) is greater. This property holds recursively for every node.

<img src="img/bst_property_inorder.png" alt="BST property — left < root < right with inorder traversal" width="700">

**BST Representation (same as Binary Tree):**

```java
class Node {
    int key;
    Node left, right;

    Node(int item) {
        key = item;
        left = right = null;
    }
}
```

**Insertion order decides the shape of the BST:**

```
  Insert: 10, 12, 14, 16          Insert: 15, 10, 7, 11, 35, 30, 40

        10                                 15
         \                                /  \
          12                            10    35
           \                           / \   / \
            14                        7  11 30  40
             \
              16
     Height = n (skewed)            Height = log n (balanced)
```

> ⚠️ **Warning:** Inserting keys in sorted (increasing/decreasing) order creates a skewed BST with height = n. All operations degrade to O(n).

<img src="img/bst_balanced_vs_skewed.png" alt="Balanced vs skewed BST — O(log n) vs O(n) height" width="700">

**BST in Language Libraries:**
- 🏗️ **C++:** `map`, `set`, `multimap`, `multiset` (all use Red-Black Tree)
- 🏗️ **Java:** `TreeSet`, `TreeMap` (both use Red-Black Tree)

**Advantages and Disadvantages of linked structure:**
- ✅ No resizing needed — insert as long as memory is available
- ❌️ Not cache-friendly — items stored at different memory locations

---

<a id="search-in-bst"></a>
<a id="4-search-in-bst"></a>
## 4. Search in BST — LC 700 🔥

📖 Given the root of a BST and a key, return `true` if the key is present, `false` otherwise.

> 📋 **Practice:** [LC 700 — Search in a Binary Search Tree](https://leetcode.com/problems/search-in-a-binary-search-tree/) ⚡ *(returns the subtree rooted at the match instead of a boolean; same descent)*

**Algorithm:** Start at root. At each node:
1. ✅ **Match:** If key matches the node — **found**, return `true`.
2. ⬅️ **Move Left:** If key < node — go **left** (key can't be on right side).
3. ➡️ **Move Right:** If key > node — go **right** (key can't be on left side).
4. ❌️ **Not Found:** If you hit `null` — **not found**, return `false`.

**① The comparison at each node — hit, or pick a side:**

```mermaid
flowchart TD
    A["🔍 Start at Root"] --> B{"key == root?"}
    B -->|Yes| C["✅ Found!"]
    B -->|No| D{"key < root?"}
    D -->|Yes| E["⬅️ Go Left"]
    D -->|No| F["➡️ Go Right"]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff

    class A purple
    class B,D orange
    class C green
    class E,F cyan
```

**② The descent — a null child is the only failure exit; otherwise recurse on the child:**

```mermaid
flowchart TD
    E["⬅️ Go Left"] --> G{"Left is null?"}
    G -->|Yes| H["❌️ Not Found"]
    G -->|No| A["🔍 Repeat at Child"]
    F["➡️ Go Right"] --> I{"Right is null?"}
    I -->|Yes| H
    I -->|No| A

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff

    class A purple
    class G,I orange
    class H red
    class E,F cyan
```

> The 🔵 `Go Left` / `Go Right` nodes join the two diagrams, and `Repeat at Child` loops straight back to diagram ①. Only **two** terminations exist in the whole search: an equality hit (①) or a null child (②) — which is why the loop runs at most `height` times, i.e. O(h).

<img src="img/bst_search_path.png" alt="BST search for 16 — path 15 → 20 → 18 → 16" width="700">

**🔍 Dry Run — Search for 16:**

```
        15
       /  \
      8    20
          / \
        18   25
       /
     16    ← found!
```

| Step | Current Node | Compare | Action |
|:---:|:---:|:---|:---|
| 1 | 15 | 16 > 15 | Go right |
| 2 | 20 | 16 < 20 | Go left |
| 3 | 18 | 16 < 18 | Go left |
| 4 | 16 | 16 == 16 | **Found! Return true** |

**🔍 Dry Run — Search for 19 (not present):**

| Step | Current Node | Compare | Action |
|:---:|:---:|:---|:---|
| 1 | 15 | 19 > 15 | Go right |
| 2 | 20 | 19 < 20 | Go left |
| 3 | 18 | 19 > 18 | Go right |
| 4 | null | — | **Not found! Return false** |

**Algorithm (Recursive):**
1. 🛑 **Base Case:** If `root` is null, key is not present → return `false`.
2. 🎯 **Path Found:** If `root.key` matches `x` → return `true`.
3. 🔁 **Recurse:** If `x > root.key`, call for `root.right`. Otherwise, call for `root.left`.

**Recursive Implementation:**

```java
public class Test {
    static boolean search(Node root, int x) {
        if (root == null) return false;
        if (root.key == x) return true;
        if (x > root.key) return search(root.right, x);
        return search(root.left, x);
    }
}
```

**Algorithm (Iterative):**
1. 🔄 **Loop:** Traverse while `root` is not null.
2. 🎯 **Match:** If `root.key == x`, return `true`.
3. 🛤️ **Move:** Update `root` to `root.right` or `root.left` based on comparison.
4. 🏁 **End:** If loop ends, key is missing → return `false`.

**Iterative Implementation:**

```java
public class Test {
    static boolean search(Node root, int x) {
        while (root != null) {
            if (root.key == x) return true;
            else if (x > root.key) root = root.right;
            else root = root.left;
        }
        return false;
    }
}
```

**⚡ Time Complexity:** `O(H)` where H is the height of BST    
**💾 Auxiliary Space:** `O(H)` for recursive (call stack), `O(1)` for iterative

> 💡 **Tip:** Iterative is better — no function call overhead and O(1) space. Height can be O(n) for skewed trees and O(log n) for balanced trees.

---

<a id="insert-in-bst"></a>
## 5. Insert in BST 🔥

📖 Given a BST and a value to insert, add the value while maintaining BST property. If the value already exists, do nothing.

> 📋 **Practice:** [LC 701 — Insert into a Binary Search Tree](https://leetcode.com/problems/insert-into-a-binary-search-tree/) ⚡ *(the recursive implementation below is the accepted solution verbatim; the iterative `parent`-tracking version below also passes — LC guarantees the key is absent, so the duplicate guard is optional there)*

> 🔑 **Key Point:** Insertion **always** happens at a leaf position. You search for the key — if it's not found, you reach a `null` position, and that's where you insert.

**🛠️ Example — Insert 20:**

```
        10                       10
       /  \                     /  \
      8    15        →         8    15
            \                       \
             18                      18
                                      \
                                      20  ← new node
```

**Corner Cases:**
- 🧩 **Empty tree:** Create a single node — this becomes the new root
- 🧩 **Key already exists:** Do nothing, return root unchanged

**Algorithm (Recursive):**
1. 🛑 **Base Case:** If `root` is null, create and return a new node.
2. 🔗 **Recurse & Link:** If `x < root.key`, call for `root.left` and **assign it back**.
3. 🔗 **Recurse & Link:** If `x > root.key`, call for `root.right` and **assign it back**.
4. 🏁 **Return:** Return the updated `root`.

**Recursive Implementation:**

```java
public class Test {
    static Node insert(Node root, int x) {
        if (root == null) return new Node(x);

        if (x < root.key)
            root.left = insert(root.left, x);   // assign back!
        else if (x > root.key)
            root.right = insert(root.right, x);  // assign back!

        return root;  // also handles x == root.key (no change)
    }
}
```

> ⚠️ **Warning:** A common mistake is writing `insert(root.left, x)` without assigning the return value back to `root.left`. The assignment is what **connects** the newly created node to its parent.

**🔍 Dry Run — Insert 20 into BST:**

```
       Before:                  After:
        10                       10
       /  \                     /  \
      5    15        →         5    15
          /  \                     /  \
        12    18                 12    18
                                         \
                                          20
```

| Step | Node | Compare 20 with | Action | What happens |
|:---:|:---:|:---:|:---|:---|
| 1 | 10 | 10 | 20 > 10, go right | `root.right = insert(15, 20)` |
| 2 | 15 | 15 | 20 > 15, go right | `root.right = insert(18, 20)` |
| 3 | 18 | 18 | 20 > 18, go right | `root.right = insert(null, 20)` |
| 4 | null | — | Create new Node(20) | Returns new node |
| — | 18 | — | `root.right` = Node(20) | 20 connected to 18 |
| — | 15 | — | `root.right` = 18 (same) | No change |
| — | 10 | — | `root.right` = 15 (same) | No change |

**Algorithm (Iterative):**
1. 🔍 **Find Parent:** Traverse the tree to find where the new node should go, keeping track of the `parent`.
2. 🚫 **Duplicate:** If `x` is found, return the root (BSTs typically don't allow duplicates).
3. 🧩 **Empty Tree:** If `parent` is null, the new node becomes the root.
4. 🔗 **Attach:** Link the new node to the `parent.left` or `parent.right`.

**Iterative Implementation:**

```java
public class Test {
    static Node insert(Node root, int x) {
        Node temp = new Node(x);
        Node parent = null, current = root;

        while (current != null) {
            parent = current;
            if (current.key > x) current = current.left;
            else if (current.key < x) current = current.right;
            else return root;  // key already exists
        }

        if (parent == null) return temp;  // tree was empty

        if (parent.key > x) parent.left = temp;
        else parent.right = temp;

        return root;
    }
}
```

> 📝 **Note:** The iterative approach maintains a `parent` reference. When `current` becomes null, `parent` points to where the new node should be attached.

**⚡ Time Complexity:** `O(H)` — same as search, plus constant work for allocation    
**💾 Auxiliary Space:** `O(H)` recursive, `O(1)` iterative

<img src="img/bst_insert_leaf.png" alt="BST insert — traversal to correct leaf position" width="700">

---

<a id="deletion-in-bst"></a>
<a id="6-deletion-in-bst"></a>
## 6. Deletion in BST — LC 450 🔥

📖 Given a BST and a key to delete, remove the key while maintaining BST property. If the key doesn't exist, do nothing.

**Three cases for deletion:**

```mermaid
flowchart TD
    A["🗑️ Delete a Node"] --> B{"How many children?"}
    B -->|None| C["✅ Leaf Node — Simply remove it"]
    B -->|One| D["🔄 Replace node with its only child"]
    B -->|Two| E["🔍 Find inorder successor<br/>Replace node's key<br/>Delete successor"]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff

    class A purple
    class B orange
    class C green
    class D cyan
    class E cyan
```

**Case 1 — Leaf Node:** Simply remove it.

```
        50               50
       / \               / \
     30   70    →      30   70
    /
   20  ← delete 20
```

**Case 2 — One Child:** Replace the node with its only child.

```
        50               50
       / \               / \
     30   70    →      20   70
    /
   20  ← delete 30
```

**Case 3 — Two Children:** Replace with inorder successor (closest greater value), then delete the successor.

```
        50                    60
       / \                   / \
     30   70       →       30   70
         / \                     \
       60   80                    80

  delete 50: successor = 60
  Replace 50 with 60, delete original 60
```

<img src="img/bst_delete_three_cases.png" alt="BST delete — leaf, one child, and two children cases" width="700">

> 🔑 **Key Point:** The inorder successor is found by going **one step right**, then **all the way left**. This always gives the smallest value in the right subtree.

> 📝 **Note:** You can also use inorder predecessor (closest smaller value) instead of successor. Either works — just be consistent.

**Algorithm:**
1. 🔍 **Search** for the node with key `x` — go left if `x < root.key`, right if `x > root.key`
2. 🎯 **Found the node** — handle based on number of children:
   - **No left child:** return `root.right` (covers both leaf and one-child cases)
   - **No right child:** return `root.left`
   - **Two children:** find inorder successor (go right once, then all the way left), copy its key to current node, then recursively delete the successor from the right subtree
3. 🔗 **Assign back** the return value to maintain parent-child links

**Java Implementation:**

```java
public class Test {
    static Node deleteNode(Node root, int x) {
        if (root == null) return null;

        if (x < root.key)
            root.left = deleteNode(root.left, x);
        else if (x > root.key)
            root.right = deleteNode(root.right, x);
        else {
            // Found the node to delete
            if (root.left == null) return root.right;
            if (root.right == null) return root.left;

            // Two children: find inorder successor
            Node succ = root.right;
            while (succ.left != null)
                succ = succ.left;

            root.key = succ.key;
            root.right = deleteNode(root.right, succ.key);
        }
        return root;
    }
}
```

**🔍 Dry Run — Delete 50 from BST:**

```
  Before:           After:
      50               60
     / \              / \
   30   70    →     30   70
       / \                 \
     60   80                80
```

| Step | Action |
|:---:|:---|
| 1 | root.key == 50, both children exist |
| 2 | Find successor: go right to 70, then left to 60 |
| 3 | Replace root.key with 60 |
| 4 | Delete 60 from right subtree (leaf case) |

> ⚠️ **Warning:** The successor-finding logic used in deletion (go right, then all the way left) only works when the right child is not null. This is **not** a general-purpose successor function.

**⚡ Time Complexity:** `O(H)` — search + constant extra work    
**💾 Auxiliary Space:** `O(H)` for recursive call stack

<details>
<summary><b>💡 Insight: The Two-Children Branch, Line by Line</b></summary>

The four lines that keep going wrong — and why each one is there:

```java
Node succ = root.right;          // ① step right ONCE
while (succ.left != null)        // ② then left as far as possible
    succ = succ.left;
root.key = succ.key;             // ③ copy the VALUE up
root.right = deleteNode(root.right, succ.key);   // ④ delete the duplicate
```

**① + ② — why the successor sits there.** With two children you cannot splice the node
out; you need a *replacement value* that keeps the BST valid. Only two values qualify:
the largest in the left subtree (inorder predecessor) or the smallest in the right
subtree (inorder successor). `root.right` holds everything greater than root — its
**leftmost** node is the smallest of those, i.e. the tightest legal replacement.

**③ — why copying only the key is safe.** The successor is greater than *everything* in
the left subtree (it lives in the right one) and smaller than *everything else* in the
right subtree (it is that subtree's minimum). It slots in without violating either side,
so no pointer surgery is needed.

**④ — the step that makes the recursion terminate.** The value now exists twice, so
delete it from the right subtree. The crucial part: **the successor is the leftmost node
of the right subtree, so it has no left child.** The recursive call therefore hits
`if (root.left == null) return root.right;` immediately and can never re-enter the
two-children branch. Exactly one level of real deletion — no regress.

The `root.right =` assign-back is the same discipline as insert (§5): the subtree's root
may change, so it must be rebound.

> ⚠️ Safe here **only** because reaching this branch guarantees `root.right != null` —
> see the general-purpose-successor warning above.

---

</details>
<br/>

---

<details>
<summary><b>💡 Insight: The One Rule — Why Floor/Ceiling Keeps Slipping</b></summary>

> **Record when the node is on the *valid side* of X, then move *toward* X to tighten.**

That one sentence generates **both** algorithms — and it is the *same* sentence for a sorted array, a BST, or a `TreeMap`.

**Why it slips:** the **answer direction and the travel direction are opposite.** Floor is the value *below* X — but once you have a candidate you travel **right** (to bigger values) hunting a tighter one. Ceiling is the value *above* X, and you travel **left**. Anyone memorising *"floor → go left"* is memorising the wrong half and will flip it under pressure.

| | **Floor(X)** = largest ≤ X | **Ceiling(X)** = smallest ≥ X |
|:---|:---|:---|
| Valid side — **record it** | `node ≤ X` | `node ≥ X` |
| Then move… | **right** — bigger, still ≤ X | **left** — smaller, still ≥ X |
| Invalid side — discard | `node > X` → go left | `node < X` → go right |

**Identical shape on a sorted array** — only the comparison and the moving pointer flip. Both use the one binary search template from [06_Searching.md](06_Searching.md#binary-search-template-selector) (`low <= high`, only `mid ± 1`, save `ans`):

```java
// floor: largest a[i] <= x
static int floor(int[] a, int x) {
    int low = 0, high = a.length - 1, ans = -1;

    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (a[mid] <= x) {
            ans = a[mid];      // valid side — record
            low = mid + 1;     // tighten upward
        } else {
            high = mid - 1;    // too big — discard right half
        }
    }
    return ans;
}

// ceiling: smallest a[i] >= x
static int ceiling(int[] a, int x) {
    int low = 0, high = a.length - 1, ans = -1;

    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (a[mid] >= x) {
            ans = a[mid];      // valid side — record
            high = mid - 1;    // tighten downward
        } else {
            low = mid + 1;     // too small — discard left half
        }
    }
    return ans;
}
```

> 🔗 **Free memory anchor — Java already named these for you** (see §11, §12):  
> `floor(x)` → ≤ x · `ceiling(x)` → ≥ x · `lower(x)` → **strictly** < x · `higher(x)` → **strictly** > x  
> Same intuition as `Math.floor` rounding **down** and `Math.ceil` rounding **up** — the floor is under your feet, the ceiling is over your head. If you can recall the `TreeSet` API, you can rebuild both algorithms from it.

---

</details>
<br/>

---

<a id="floor-in-bst"></a>
## 7. Floor in BST 🔥

📖 Given a BST and a key X, find the **floor** — the largest value that is **smaller than or equal to** X.

- ✅ If X is present in BST, floor = X
- 🔍 If X is not present, floor = largest value smaller than X
- ❌️ If no smaller value exists, return `null`

> 📋 **Practice:** [GFG — Floor in BST](https://www.geeksforgeeks.org/problems/closest-neighbor-in-bst/1) 🔥 *(returns `-1` instead of `null` when no floor exists; also served at the `floor-in-bst` slug. Solved cleanly on the 2nd sitting — the record-then-move-right rule held, but recall was slow)*

**Algorithm (Search-based):**
1. 🏁 **Start** at root, initialize `result = null`.
2. 🎯 **Exact Match:** If `root.key == x` → return root.
3. ⬅️ **Move Left:** If `root.key > x` → floor must be in left subtree, go left.
4. ➡️ **Move Right:** If `root.key < x` → root is a **potential floor**, update result, then go right (looking for closer value).

**🔍 Dry Run — Floor of 58:**

```
        50
       /  \
     30    70
          / \
        55   80
```

| Step | Node | Compare with 58 | Action | Result |
|:---:|:---:|:---|:---|:---:|
| 1 | 50 | 58 > 50 | Update result, go right | 50 |
| 2 | 70 | 58 < 70 | Go left | 50 |
| 3 | 55 | 58 > 55 | Update result, go right | 55 |
| 4 | null | — | Stop | **55** |

**Iterative Implementation (O(1) space):**

```java
public class Test {
    static Node floor(Node root, int x) {
        Node result = null;
        while (root != null) {
            if (root.key == x) return root;
            else if (root.key > x)
                root = root.left;
            else {
                result = root;       // potential floor
                root = root.right;   // look for closer value
            }
        }
        return result;
    }
}
```

**⚡ Time Complexity:** `O(H)` — traverses across the height  
**💾 Auxiliary Space:** `O(1)` — iterative, no recursion

---

<a id="ceiling-in-bst"></a>
## 8. Ceiling in BST 🔥

📖 Given a BST and a key X, find the **ceiling** — the smallest value that is **greater than or equal to** X.

- ✅ If X is present in BST, ceiling = X
- 🔍 If X is not present, ceiling = smallest value greater than X
- ❌️ If no greater value exists, return `null`

> 📋 **Practice:** [GFG — Ceil in BST](https://www.geeksforgeeks.org/problems/implementing-ceil-in-bst/1) 🔥 *(returns `-1` instead of `null` when no ceiling exists. Solved cleanly on the 2nd sitting — the record-then-move-left rule held, but recall was slow)*

**Algorithm:**
1. 🏁 **Start** at root, initialize `result = null`.
2. 🎯 **Exact Match:** If `root.key == x` → return root.
3. ➡️ **Move Right:** If `root.key < x` → ceiling must be in right subtree, go right.
4. ⬅️ **Move Left:** If `root.key > x` → root is a **potential ceiling**, update result, then go left (looking for closer value).

**🔍 Dry Run — Ceiling of 63:**

```
        50
       /  \
     30    70
          / \
        65   80
```

| Step | Node | Compare with 63 | Action | Result |
|:---:|:---:|:---|:---|:---:|
| 1 | 50 | 63 > 50 | Go right | null |
| 2 | 70 | 63 < 70 | Update result, go left | 70 |
| 3 | 65 | 63 < 65 | Update result, go left | 65 |
| 4 | null | — | Stop | **65** |

**Iterative Implementation:**

```java
public class Test {
    static Node ceiling(Node root, int x) {
        Node result = null;
        while (root != null) {
            if (root.key == x) return root;
            else if (root.key < x)
                root = root.right;
            else {
                result = root;      // potential ceiling
                root = root.left;   // look for closer value
            }
        }
        return result;
    }
}
```

**⚡ Time Complexity:** `O(H)` — traverses across the height    
**💾 Auxiliary Space:** `O(1)` — iterative, no recursion

> ⚖️ **Floor vs Ceiling — Side by Side:**
>
> | | Floor | Ceiling |  
> |:---|:---|:---|  
> | **Definition** | Largest value ≤ X | Smallest value ≥ X |  
> | **When root < x** | Root is potential answer, go right | Go right (discard left) |  
> | **When root > x** | Go left (discard right) | Root is potential answer, go left |  
> | **When root == x** | Return root | Return root |

<img src="img/bst_floor_ceiling.png" alt="BST floor and ceiling — closest smaller/larger values" width="700">

---

<a id="self-balancing-bst"></a>
## 9. Self Balancing BST ⚡

📖 A self-balancing BST keeps its height at Θ(log n) by doing extra restructuring work during insertions and deletions. This ensures all operations remain O(log n).

**Why balancing matters:**

```
  Same 7 keys, different insertion orders:

  Insert: 7,10,11,15,30,35,40       Insert: 15,10,7,11,35,30,40

        7                                  15
         \                                /  \
          10                            10    35
           \                           / \   / \
            11                        7  11 30  40
             \
              15                  Height = log n ✅
               \                  All ops O(log n)
                30
                 \
                  35
                   \
                    40

          Height = n ❌️
          All ops O(n)
```

> 🔑 **Key Point:** If you know all keys in advance, you can build a perfectly balanced BST by sorting them and picking the middle element as root recursively. But in practice, users insert keys in arbitrary order — self-balancing BSTs handle this automatically.

> 📋 **Practice:** [LC 108 — Convert Sorted Array to BST](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/) 🔥 *(codes exactly the "sort, then pick the middle as root recursively" idea in the Key Point above — the cheapest way to make that claim concrete)*

**The main tool: Rotation**

Rotations restructure the BST **without violating BST property**. They are O(1) operations — just a few reference changes.

**Right Rotation:**

```
      X                Y
     / \              / \
    Y   T3    →     T1   X
   / \                  / \
  T1  T2              T2   T3
```

**Left Rotation:**

```
    Y                   X
   / \                 / \
  T1   X      →      Y   T3
      / \            / \
    T2   T3        T1   T2
```

> 📝 **Note:** In both rotations, the inorder traversal remains the same: T1, Y, T2, X, T3. BST property is preserved.

**Example — Right Rotation to fix imbalance:**

```
  Before (unbalanced):        After right rotation:
        30                         20
       /                          / \
      20                         5   30
     /
    5
```

<a id="avl-tree"></a>
### AVL Tree 💤

📖 An AVL tree is a self-balancing BST where the **balance factor** (|left height - right height|) of every node is at most 1.

**Balance Factor Examples:**

```
  AVL Tree ✅                    Not AVL ❌️
      30 (bf=0)                    30 (bf=2!)
     /  \                         /
   20    40 (bf=0)              20
  /  \                         /
 10   25 (bf=0)              10
(bf=0) (bf=0)
```

**Four Rotation Cases:**

| Case | Structure | Fix |
|:---|:---|:---|
| **Left-Left** | Unbalanced node's left child's left is heavy | Single right rotation |
| **Right-Right** | Unbalanced node's right child's right is heavy | Single left rotation |
| **Left-Right** | Unbalanced node's left child's right is heavy | Left rotate child, then right rotate node |
| **Right-Left** | Unbalanced node's right child's left is heavy | Right rotate child, then left rotate node |

**🛠️ Example — Insert sequence: 20, 15, 5, 40, 50, 18**

```
  Insert 20:    Insert 15:    Insert 5:         After right rotation:
     20            20            20 (bf=2!)           15
                  /             /                    /  \
                15            15                    5    20
                             /
                            5

  Insert 40:     Insert 50:        After left rotation:
     15             15                   15
    /  \           /  \                 /  \
   5    20        5    20 (bf=2!)      5    40
          \              \                 /  \
          40              40             20    50
                           \
                           50

  Insert 18:            Step 1 — right rotate 40:   Step 2 — left rotate 15:
    15 (bf=-2!)              15 (bf=-2)                    20
   /  \                     /  \                          /  \
  5    40 (bf=1)           5    20                      15    40
      /  \                      /  \                    / \     \
    20    50                  18    40                 5  18     50
   /                                  \
 18                                    50
```

> ⚠️ **Read the balance factors carefully here.** The unbalanced node is **15** (`bf = 1 - 3 = -2`), *not* 40 — node 40's own balance factor is only `2 - 1 = 1`, which is legal. You always rotate around the **lowest ancestor that is actually unbalanced**, and here 15's right child (40) is **left**-heavy, which is what makes this an **RL** case rather than RR.

> 🔑 **Key Point for Insertion:** You only need to fix **one** unbalanced ancestor. Once fixed, the entire tree is balanced. This is NOT the case for deletion — deletion may require fixing multiple ancestors.

**Height of AVL Tree:** Maximum height ≈ `1.44 * log₂(n)` — very close to perfectly balanced.

**⚡ Time Complexity:** All operations (search, insert, delete) are `Θ(log n)`

<img src="img/bst_avl_rotations.png" alt="AVL rotations — LL, RR, LR, RL cases" width="700">

<a id="red-black-tree"></a>
### Red Black Tree 🔥

> 🔥 **This one stays live** — it is the *conceptual* half of §9 and it does get asked.
> The three things to have ready: the **four properties** below, the **AVL vs RBT** table
> (i.e. *why* Java picked RBT — fewer rotations on insert/delete), and that
> **`TreeSet`/`TreeMap` are Red-Black Trees**, which feeds §11 and §12 (both 🔥).
> No rotation mechanics needed for any of it.

📖 A Red-Black Tree is a self-balancing BST with **looser** balancing than AVL, resulting in fewer rotations during insert/delete.

**Four Properties:**
1. 🎨 Every node is either **red** or **black**
2. ⬛ Root is always **black**
3. 🚫 No two consecutive red nodes (red parent cannot have red child)
4. ⚖️ Number of black nodes from any node to all its descendant leaves must be **same** (black height)

> ⚖️ **AVL vs Red-Black Tree:**
>
> | | AVL Tree | Red-Black Tree |  
> |:---|:---|:---|  
> | **Balance strictness** | Height diff ≤ 1 | Path lengths differ by at most 2× |  
> | **Search** | Slightly faster (shorter height) | Slightly slower |  
> | **Insert/Delete** | More rotations | Fewer rotations |  
> | **Best when** | Many searches, few modifications | Mix of all operations |  
> | **Used in** | — | Java TreeSet/TreeMap, C++ map/set |

**Maximum unbalanced RBT — path to farthest leaf is at most 2× path to closest leaf:**

```
  Maximum unbalanced:
       B(black)
      / \
    R     B
   / \
  B   B
 /
R
```

> 📝 **Note:** In practice, Red-Black Trees are used more than AVL trees. Java's `TreeSet`/`TreeMap` and C++'s `map`/`set` all use Red-Black Trees internally.

---

<a id="applications-of-bst"></a>
## 10. Applications of BST 🔥

Self-balancing BSTs provide search, insert, delete, floor, ceiling all in O(log n).

**1. Maintaining a sorted stream of data**
- 🌊 When data arrives continuously and you need sorted order at any moment
- ➕ Insert: O(log n), sorted traversal: O(n) via inorder
- 📝 Can sort an array in O(n log n) but constants are higher than standard sorting algorithms

**2. Doubly-ended priority queue**
- ⚖️ Find both **max** and **min** in O(1) by maintaining pointers
- ➕ Insert and delete in O(log n)
- 🏗️ Useful when you need both highest and lowest priority items (e.g., doctor's queue)

**3. Operations on ordered data**
- 🔢 Count of elements smaller/greater than a value
- 🔍 Floor, ceiling, lower, higher operations
- 📊 Finding rank of elements

> 🧠 **In Simple Words:** Use Hashing when you only need search/insert/delete. Use BST when you also need **ordered operations** (floor, ceiling, sorted traversal, rank queries).

---

<a id="treeset-in-java"></a>
## 11. TreeSet in Java 🔥

📖 `TreeSet` is Java's implementation of a self-balancing BST (Red-Black Tree) for maintaining a **sorted set** of unique elements.

**Core Operations:**

```java
public class Test {
    public static void main(String[] args) {
        TreeSet<Integer> ts = new TreeSet<>();

        // Insert
        ts.add(10);
        ts.add(5);
        ts.add(15);
        ts.add(2);

        // Search
        System.out.println(ts.contains(10));  // true

        // Remove
        ts.remove(5);

        // Traversal (sorted order)
        for (int x : ts)
            System.out.print(x + " ");  // 2 10 15

        // BST-specific operations
        System.out.println(ts.floor(12));    // 10 (largest ≤ 12)
        System.out.println(ts.ceiling(12));  // 15 (smallest ≥ 12)
        System.out.println(ts.lower(10));    // 2  (largest < 10)
        System.out.println(ts.higher(10));   // 15 (smallest > 10)

        System.out.println(ts.first());  // 2  (minimum)
        System.out.println(ts.last());   // 15 (maximum)
    }
}
```

> 📝 **Note:** `floor`/`ceiling` include equal values. `lower`/`higher` are strictly less/greater. All return `null` if no such element exists.

**Time Complexities:**

| Operation | Time |
|:---|:---:|
| `add`, `remove`, `contains` | O(log n) |
| `floor`, `ceiling`, `lower`, `higher` | O(log n) |
| `first`, `last` | O(log n) |
| `size`, `isEmpty` | O(1) |

> ⚠️ **Warning:** `TreeSet` does NOT allow duplicates. `add()` ignores items already present. Must use wrapper classes (Integer, not int).

<a id="11a-ceiling-and-smaller-on-left"></a>
### 11.a Ceiling / Smaller on Left in an Array ⚡

> 📌 **Two mirror problems, one TreeSet lesson.** Both scan left-to-right keeping a running sorted set of everything seen so far, then query it in `O(log n)`. **Only the query method changes** — which is exactly the floor/ceiling direction trap from the 💡 Insight in §6.  
> **Ceiling on Left** — smallest value on the left **≥** current → `ts.ceiling(x)`  
> **Smaller on Left** — greatest value on the left **strictly <** current → `ts.lower(x)`

#### 📗 Variant A — Ceiling on Left (`ceiling()`)

**🎯 Problem:** For every element in an array, find the ceiling (smallest greater or equal element) among all elements to its left.

📖 **Problem Statement:** Given an array, for each element print the smallest element on its left side that is greater than or equal to it. Print -1 if no such element exists.

> 📝 *Course material — no matching practice link. The GFG "Smaller on Left" problem that used to be linked here is the **mirror** (Variant B below), not this one.*

**Examples:**

- **Input:** `[2, 8, 30, 15, 25, 12]`
  **Output:** `[-1, -1, -1, 30, 30, 15]`

- **Input:** `[30, 20, 10]` (decreasing)
  **Output:** `[-1, 30, 20]`

- **Input:** `[6, 18, 4, 5]`
  **Output:** `[-1, -1, 6, 6]`

#### 💡 Approach 1 — Naive (O(n²))

For every element, scan all elements to its left and find the smallest one that is ≥ current element.

**Algorithm:**
1. 🏁 **Start:** Print `-1` for the first element (no left side).
2. 🔄 **Iterate:** For each element `arr[i]` (from $i = 1$ to $n-1$):
   - 🔍 **Scan** all elements `arr[0..i-1]`.
   - 📈 **Track** the minimum difference `arr[j] - arr[i]` among all `arr[j] >= arr[i]`.
   - 🎯 **Output:** If found, print `arr[i] + diff`; otherwise, print `-1`.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = {2, 8, 30, 15, 25, 12};
        int n = arr.length;

        System.out.print(-1 + " ");
        for (int i = 1; i < n; i++) {
            int diff = Integer.MAX_VALUE;
            for (int j = 0; j < i; j++) {
                if (arr[j] >= arr[i])
                    diff = Math.min(diff, arr[j] - arr[i]);
            }
            if (diff == Integer.MAX_VALUE) System.out.print(-1 + " ");
            else System.out.print((arr[i] + diff) + " ");
        }
    }
}
```

**⚡ Time Complexity:** `O(n²)`      
**💾 Space Complexity:** `O(1)`

#### 💡 Approach 2 — Using TreeSet (O(n log n))

> 🔑 **Key Insight:** Use a self-balancing BST (TreeSet) as a running sorted set. For each element, find the ceiling in O(log n), then insert the element in O(log n).

**Algorithm:**
- Process each element from left to right:
    1. Search for its **ceiling** (smallest value ≥ current) in the `TreeSet`.
    2. If found, print the ceiling; otherwise, print `-1`.
    3. **Insert** the current element into the `TreeSet` so it can be a potential ceiling for elements to its right.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = {2, 8, 30, 15, 25, 12};
        int n = arr.length;

        System.out.print(-1 + " ");
        TreeSet<Integer> ts = new TreeSet<>();
        ts.add(arr[0]);

        for (int i = 1; i < n; i++) {
            Integer ceil = ts.ceiling(arr[i]);
            if (ceil == null)
                System.out.print(-1 + " ");
            else
                System.out.print(ceil + " ");
            ts.add(arr[i]);
        }
    }
}
```

#### 🔍 Dry Run: `{2, 8, 30, 15, 25, 12}`

| i | arr[i] | TreeSet (before) | ceiling(arr[i]) | Output |
|:---:|:---:|:---|:---:|:---:|
| 0 | 2 | {} | — | -1 |
| 1 | 8 | {2} | null | -1 |
| 2 | 30 | {2, 8} | null | -1 |
| 3 | 15 | {2, 8, 30} | 30 | 30 |
| 4 | 25 | {2, 8, 15, 30} | 30 | 30 |
| 5 | 12 | {2, 8, 15, 25, 30} | 15 | 15 |

**⚡ Time Complexity:** `O(n log n)` — n elements, each with O(log n) ceiling + O(log n) insert    
**💾 Space Complexity:** `O(n)` — TreeSet stores up to n elements

> 📝 **Note:** Hashing (HashSet) cannot be used here because it doesn't support ceiling operations. TreeSet's BST structure is essential.

#### 📘 Variant B — Smaller on Left (`lower()`)

> 📋 **Practice:** [GFG — Smaller on Left](https://www.geeksforgeeks.org/problems/smaller-on-left20360700/1) ⚡ *(returns `-1` when no smaller element exists)*

📖 **Problem Statement:** For each element, find the **greatest** element on its left that is **strictly smaller** than it. Print `-1` if none exists.

Identical skeleton to Approach 2 above — swap `ceiling` for `lower`, and seed/insert the same way:

```java
public class Test {
    static void smallerOnLeft(int[] arr) {
        TreeSet<Integer> ts = new TreeSet<>();

        for (int x : arr) {
            Integer res = ts.lower(x);   // strictly smaller — NOT floor
            System.out.print((res == null ? -1 : res) + " ");
            ts.add(x);
        }
    }
}
```

> ⚠️ **`lower` not `floor`.** `floor(x)` would return `x` itself the moment a duplicate has already been inserted — the problem asks for *strictly* smaller. Same trap on the ceiling side: `higher` vs `ceiling`.

**⚡ Time Complexity:** `O(n log n)`    
**💾 Space Complexity:** `O(n)`

---

---

<a id="treemap-in-java"></a>
## 12. TreeMap in Java 🔥

📖 `TreeMap` is Java's implementation of a self-balancing BST for **key-value pairs**, sorted by keys.

**Core Operations:**

```java
public class Test {
    public static void main(String[] args) {
        TreeMap<Integer, String> tm = new TreeMap<>();

        // Insert key-value pairs
        tm.put(10, "GFG");
        tm.put(15, "IDE");
        tm.put(5, "Courses");

        // Search
        System.out.println(tm.containsKey(10));  // true
        System.out.println(tm.containsValue("IDE")); // true
        System.out.println(tm.get(10));           // "GFG"

        // Remove
        String removed = tm.remove(10);  // returns "GFG"

        // BST-specific operations (by key)
        System.out.println(tm.higherKey(10));   // 15
        System.out.println(tm.lowerKey(10));    // 5
        System.out.println(tm.floorKey(10));    // 10
        System.out.println(tm.ceilingKey(10));  // 10

        // Key-value pair operations -> returns Entry
        System.out.println(tm.higherEntry(10));  // 15=IDE
        System.out.println(tm.lowerEntry(10));   // 5=Courses
        System.out.println(tm.floorEntry(10));   // 10=GFG
        System.out.println(tm.ceilingEntry(10)); // 10=GFG
        // to get the value
        System.out.println(tm.ceilingEntry(10).getValue()); // 10=GFG

        System.out.println(tm.firstEntry());     // lowest entry
        System.out.println(tm.lastEntry());      // highest entry

        // Traversal (sorted by keys)
        for (Map.Entry<Integer, String> e : tm.entrySet())
            System.out.println(e.getKey() + " " + e.getValue());
    }
}
```

**Time Complexities:** Same as TreeSet — all key-based operations are O(log n), `size`/`isEmpty` are O(1).

> ⚖️ **TreeMap vs HashMap:**
>
> | | HashMap | TreeMap |  
> |:---|:---|:---|  
> | **Implementation** | Hash Table | Red-Black Tree |  
> | **Search/Insert/Delete** | O(1) average | O(log n) |  
> | **Ordered?** | No | Yes (sorted by keys) |  
> | **Floor/Ceiling** | Not available | O(log n) |  
> | **When to use** | Only need search/insert/delete | Need ordered operations |

---

<a id="13-check-for-bst"></a>
## 13. Check for BST — LC 98 🔥🔥

**🎯 Practice Problems:** 🔥🔥

> **LC 98** — [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/)  
> **GFG** — [Check for BST](https://www.geeksforgeeks.org/problems/check-for-bst/1)  
> ⚖️ **Same spec** — both return a boolean for "is this a valid BST". Only difference worth knowing: **LC 98's test suite includes `Integer.MIN_VALUE` as a node value**, which breaks the naive sentinel implementations (see the bug block below); GFG's does not.

📖 **Problem Statement:** Given a binary tree, determine if it is a valid BST.

**Examples:**

```
  Input:        Output:
     10         false (12 > 10
    / \          but in left subtree)
   12   15

  Input:        Output:
     20         false (18 < 20
    / \          but in right subtree)
   8   30
      / \
    18   35
```

> ⚠️ **Warning:** Simply checking if left child < root < right child is **not** sufficient! You must ensure **all** nodes in the left subtree are smaller and **all** nodes in the right subtree are greater.

#### 💡 Approach 1 — Range-based (O(n))

> 🔑 **Key Insight:** For every node, specify a valid range `[min, max]`. Root can be anything. Left child's range is `[min, root.key)`. Right child's range is `(root.key, max]`. If any node falls outside its range, it's not a BST.

**Algorithm:**
1. 📏 **Start** with the root and a full valid range: `(Long.MIN_VALUE, Long.MAX_VALUE)` — **`long`, not `int`** (see the warning below the code).
2. 🔍 **Check** if current node's key is within the range `(min, max)`.
3. ⬅️ **Recursely check** the left subtree with updated range: `(min, root.key)`.
4. ➡️ **Recursively check** the right subtree with updated range: `(root.key, max)`.
5. ✅ **Return true** only if the current node and both subtrees satisfy the property.

```java
public class Test {
    static boolean isBST(Node root) {
        return isBST(root, Long.MIN_VALUE, Long.MAX_VALUE);
    }

    static boolean isBST(Node root, long min, long max) {
        if (root == null) return true;
        return (root.key > min && root.key < max
                && isBST(root.left, min, root.key)
                && isBST(root.right, root.key, max));
    }
}
```

> ⚠️ **Warning — the bounds must be `long`.** With `int` bounds seeded from `Integer.MIN_VALUE`/`Integer.MAX_VALUE`, a single-node tree holding exactly `Integer.MIN_VALUE` fails the strict `root.key > min` check and the method wrongly returns `false`. **LC 98's test suite contains this exact case.** Widening to `long` gives you sentinels that no `int` node value can ever equal.

#### 🔍 Dry Runs — BST Validation

##### Case 1: Not a BST ❌️

```
       20
      / \
     8   30
        / \
      18   35
```

| Node | Range | Check | Result |
|:---:|:---|:---|:---:|
| 20 | (-∞, +∞) | 20 in range ✅ | Continue |
| 8 | (-∞, 20) | 8 in range ✅ | Continue |
| 30 | (20, +∞) | 30 in range ✅ | Continue |
| 18 | (20, 30) | 18 NOT in range ❌️ | **false** |

##### Case 2: Valid BST ✅ (from Image)

```
        80
      /    \
    70      90
   /  \    /  \
  60  75  85  100
```

| Node | Range | Check | Result |
|:---:|:---|:---|:---:|
| 80 | (-∞, +∞) | 80 in range ✅ | Continue |
| 70 | (-∞, 80) | 70 in range ✅ | Continue |
| 60 | (-∞, 70) | 60 in range ✅ | Continue |
| 75 | (70, 80) | 75 in range ✅ | Continue |
| 90 | (80, +∞) | 90 in range ✅ | Continue |
| 85 | (80, 90) | 85 in range ✅ | Continue |
| 100 | (90, +∞) | 100 in range ✅ | **true** |

<img src="img/bst_validation.png" alt="BST validation — min/max range propagation" width="700">

#### 💡 Approach 2 — Inorder Traversal (O(n))

> 🔑 **Key Insight:** A binary tree is a BST if and only if its **inorder traversal is sorted**. Maintain a `prev` variable and check if each node is greater than previous.

**Visualizing Inorder Traversal (from Image):**

```
        Not a BST ❌️                       Valid BST ✅
                                           
          20                                     80
         /  \                                  /    \
        8    30                               70      90
            /  \                             /  \    /
           18   35                          60  75  85
```

- **Example 1 Inorder:** `8, 20, 18, 30, 35` — **❌️ NOT Sorted** (20 > 18)
- **Example 2 Inorder:** `60, 70, 75, 80, 85, 90` — **✅ Sorted**

**Algorithm:**
1. 🏁 **Initialize** `prev = null` (a `TreeNode` reference, **not** an `int` — see the bug block below).
2. 🔄 **Do inorder traversal** (left → root → right).
3. ⚠️ **At each node**, check if `root.key > prev.key` — if not, return `false`.
4. 🆙 **Update** `prev = root` and continue.
5. 🏆 **If entire traversal completes** without violation, return `true`.

```java
class Solution {
    private TreeNode prev;

    public boolean isValidBST(TreeNode root) {
        if (root == null) return true;

        if (!isValidBST(root.left)) return false;
        if (prev != null && root.val <= prev.val) return false;
        prev = root;

        return isValidBST(root.right);
    }
}
```

> ⚠️ **The fragility here is evaluation order.** These three steps must run
> **left → compare → right**, in that order. Shuffle them, or fold them into a single
> `return a && b && c` with the pieces reordered, and the method silently returns wrong answers on
> some trees. Approach 1 has no such dependency — every node is validated against its own bounds,
> independently of when any other node is visited.

**⚡ Time Complexity:** `O(n)` — each node visited once  
**💾 Auxiliary Space:** `O(H)` — recursion call stack

<details>
<summary><b>🐛 Bug: Integer.MIN_VALUE as a valid node value breaks the inorder approach</b></summary>

**Both approaches above are already written to avoid this — here is the trap they are avoiding**, because the naive version is what most people write first and it is a guaranteed LC 98 failure.

**The buggy inorder version** uses an `int` sentinel:

```java
class Solution {
    private int prev = Integer.MIN_VALUE;   // ❌️ sentinel collides with real data

    public boolean isValidBST(TreeNode root) {
        if (root == null) return true;
        if (!isValidBST(root.left)) return false;
        if (root.val <= prev) return false;
        prev = root.val;
        return isValidBST(root.right);
    }
}
```

If the tree contains `Integer.MIN_VALUE` as an actual node value, the very first node evaluates `Integer.MIN_VALUE <= Integer.MIN_VALUE` → `true` → returns `false` for a perfectly valid BST. **Fix:** use a `TreeNode` reference for `prev`, so "no previous node" is `null` — a state no node value can imitate.

The range-based version (Approach 1) has the identical flaw with `int` bounds seeded from `Integer.MIN_VALUE`/`Integer.MAX_VALUE`. **Fix:** widen the bounds to `long`.

> 🧠 **The general lesson:** a sentinel must live *outside* the value domain it guards. `Integer.MIN_VALUE` is inside the domain of `int` node keys, so it can never be a safe sentinel — `null` and `long` both are. LC 98's test suite contains `[Integer.MIN_VALUE]` specifically to catch this.

---

</details>
<br/>

#### 🔍 Dry Run — Case 1 (Not a BST)

```
      20
     /  \
    8    30
        /  \
       18   35
```

| Step | Visit Node | prev (before) | Comparison (`key > prev`) | Action | Result |
|:---:|:---:|:---:|:---:|:---|:---:|
| 1 | 8 | `null` | no prev — skip check ✅ | `prev = 8` | Continue |
| 2 | 20 | 8 | 20 > 8 ✅ | `prev = 20` | Continue |
| 3 | 18 | 20 | 18 > 20 ❌️ | Violation found | **false** |

<details>
<summary><b>🎤 Interview Playbook: what to say, in order</b></summary>

Both approaches are correct `O(n)`/`O(h)`. What's scored is **naming the property, choosing
deliberately, and pre-empting the trap.**

**① Name the property first** *(before writing anything)*

> *"Not `left child < node < right child` — a node deep in the left subtree can still violate the
> root's bound. It's that **every** value in the left subtree is smaller. Two ways: push a
> `(min, max)` range down, or check that the **inorder traversal is strictly increasing**."*

**② Pick range, say why** — *"stateless, so it doesn't depend on traversal order, and it converts
straight to an iterative BFS."*

**③ Pre-empt the sentinel trap unasked** — the highest-value sentence in the whole answer:

> *"Bounds are `long`, not `int` — `Integer.MIN_VALUE` is a legal node value, so an `int` sentinel
> would collide with real data."*

⚖️ **If probed:** *a sentinel must live outside the domain it guards.*

**④ Follow-ups**

| Asked | Answer |
|:---|:---|
| No recursion? | Range → BFS queue of `(node, min, max)`. Inorder → explicit stack. |
| `O(1)` space? | **Morris traversal** — only inorder gets you there. |
| Duplicates allowed? | Relax one bound to `≤`/`≥`. Ask which side — don't assume. |
| Largest BST subtree? | Drop range; bottom-up post-order returning `(min, max, size, isBST)`. |

**⑤ Don't** lead with inorder and hit the `prev` bug mid-code, and don't call inorder "simpler" —
it's shorter, but its correctness depends on left → compare → right ordering.

> 🔗 Still learn inorder cold — it's the shared machinery for §14 Kth Smallest and §17 Fix BST.

---

</details>
<br/>

---

<a id="14-find-kth-smallest-in-bst"></a>
## 14. Find Kth Smallest in BST — LC 230 🔥🔥

**🎯 Problem:** [LeetCode 230 — Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) 🔥

📖 **Problem Statement:** Given the root of a BST and an integer `k`, return the **k-th smallest value** (1-indexed) among all node values in the tree.

> 📝 **Follow-up — and this is exactly what Approach 2 answers:** if the BST is modified often (frequent inserts and deletes) and you must query the k-th smallest repeatedly, how do you optimise? That turns the question into *design a structure supporting search, insert, delete **and** k-th smallest, all in O(H)*.

**Examples:**

- **Input:** BST = [20, 10, 30, 5, 15], k = 3
  **Output:** `15` (sorted: 5, 10, **15**, 20, 30)

#### 💡 Approach 1 — Inorder Traversal (O(H + k))

Do inorder traversal (which visits nodes in sorted order), stop at the kth node.

**Algorithm:**
1. 🔄 **Do inorder traversal** (left → root → right).
2. 🆙 **At each node**, increment `count`.
3. 🎯 **If count == k**, record the node's value and stop descending.
4. ➡️ **Otherwise**, continue traversal to the right subtree.

```java
class Solution {
    private int count;
    private int result = -1;         // stays -1 if k > number of nodes

    public int kthSmallest(TreeNode root, int k) {
        inorder(root, k);
        return result;
    }

    private void inorder(TreeNode root, int k) {
        if (root == null || count >= k) return;   // prune once the answer is fixed

        inorder(root.left, k);

        if (++count == k) {
            result = root.val;
            return;
        }

        inorder(root.right, k);
    }
}
```

> ⚠️ **Warning — the part people get wrong.** A bare `return` after finding the answer only unwinds **one** frame — every ancestor would happily keep traversing its right subtree. The `count >= k` guard at the top is what actually stops the traversal, and it is also what preserves the `O(H + k)` bound.

**⚡ Time Complexity:** `O(H + k)` — go to leftmost (H), then process k nodes  
**💾 Auxiliary Space:** `O(H)` — recursion stack

#### 💡 Approach 2 — Augmented BST (O(H))

> 🟠 **Not submittable on LC 230 — and that is the point.** It needs an extra `lCount` field on every
> node, and LeetCode hands you a fixed `TreeNode` you cannot change. **This is the answer to LC 230's
> own stated follow-up:** *"If the BST is modified often and you need to find the kth smallest
> frequently, how would you optimise?"* You **describe** this design; you don't code it against
> `TreeNode`. Hence the file's own `Node` class below rather than `TreeNode`.  
> ⚖️ **The trade to state out loud:** query drops `O(H + k)` → `O(H)`, but every `insert`/`delete` now
> has to maintain `lCount` along its path — also `O(H)`, so no asymptotic loss on writes, just extra
> bookkeeping that must not be forgotten in either operation.

> 🔑 **Key Insight:** Store `lCount` (count of nodes in left subtree) with every node. Then at each node:  
> - If `lCount + 1 == k` → current node is the answer  
> - If `lCount + 1 > k` → go left (answer is in left subtree)  
> - If `lCount + 1 < k` → go right with `k = k - lCount - 1`

**Augmented Node:**

```java
class Node {
    int key, lCount;
    Node left, right;

    Node(int item) {
        key = item;
        lCount = 0;
        left = right = null;
    }
}
```

```
  Example BST with lCount:

               25 (lCount=3)
              /            \
          20 (1)          40 (2)
         /      \        /      \
      10(0)    22(0)  30(1)    50(0)
                      /
                    27(0)
```

**Algorithm for kth smallest search:**
1. 🔢 **At each node**, compute `count = lCount + 1` (position of current node in sorted order of its subtree).
2. 🎯 **If count == k** → current node is the answer.
3. ⬅️ **If count > k** → answer is in the left subtree, go left.
4. ➡️ **If count < k** → answer is in the right subtree, go right with `k = k - count`.

```java
public class Test {
    static Node kthSmallest(Node root, int k) {
        while (root != null) {
            int count = root.lCount + 1;
            if (count == k) return root;
            else if (count > k) root = root.left;
            else {
                k = k - count;
                root = root.right;
            }
        }
        return null;
    }
}
```

#### 🔍 Dry Run — Find 4th smallest (k=4):

| Step | Node | lCount+1 | k | Action |
|:---:|:---:|:---:|:---:|:---|
| 1 | 25 | 3+1=4 | 4 | 4 == 4, **return 25** |

#### 🔍 Dry Run — Find 7th smallest (k=7):

| Step | Node | lCount+1 | k | Action |
|:---:|:---:|:---:|:---:|:---|
| 1 | 25 | 3+1=4 | 7 | 4 < 7, go right, k = 7-4 = 3 |
| 2 | 40 | 2+1=3 | 3 | 3 == 3, **return 40** |

> 📝 **Note:** Maintaining `lCount` during insert/delete: when inserting into left subtree, increment `lCount` of current node. When deleting from left subtree, decrement it.

**⚡ Time Complexity:** `O(H)` — search-like traversal    
**💾 Space Complexity:** `O(1)` — iterative

<details>
<summary><b>🎤 Interview Playbook: answering the "modified often" follow-up</b></summary>

This is a **design** answer, spoken — not code. Do **not** start whiteboarding the augmented `Node`;
30 seconds of description scores better than three minutes of unasked-for code.

**① Clarify first** — *"Depends on the mix. How often is it modified versus queried?"*

**② Read-mostly / static tree** — *"Inorder with early termination is already `O(H + k)`. I'd leave it."*

**③ Modified often + queried often** — *"Augment each node with `lCount`, the size of its left
subtree. Then kth-smallest is a descent, not a traversal: compare `k` to `lCount + 1` — equal is the
answer, greater goes left, smaller goes right with `k -= lCount + 1`. `O(H)` regardless of k."*

**④ Volunteer the cost — this is what actually scores:**

> *"The price is on writes: insert and delete must maintain `lCount` for every node on their path.
> Also `O(H)`, so no asymptotic loss — but it's easy to update it on insert and forget it on delete,
> which silently corrupts every later query."*

**⑤ Name it** — *"That's an order-statistic tree: a Red-Black tree carrying subtree sizes.
`TreeMap` doesn't expose it, so it'd be a custom structure."*

| Also worth saying | Why |
|:---|:---|
| *"`O(H)` is `O(log n)` only if balanced"* | The whole premise of the optimisation |
| *"If the node type is fixed, augment **outside** the tree"* | A Fenwick/BIT over the value space gives `O(log n)` kth-smallest + `O(log n)` updates — the escape hatch when you can't touch `TreeNode` |

---

</details>
<br/>

---

<a id="15-bst-iterator"></a>
## 15. Binary Search Tree Iterator — LC 173 🔥

**🎯 Practice Problems:** 🔥

> **LC 173** — [Binary Search Tree Iterator](https://leetcode.com/problems/binary-search-tree-iterator/) 🔥

> 📺 **Video:** [Striver — L50. Binary Search Tree Iterator | BST | O(H) Space](https://www.youtube.com/watch?v=D2jMcmxU4bs) *(derives the explicit-stack version from recursive inorder, and justifies why `O(H)` space beats the "flatten to a list in the constructor" `O(n)` approach — the trade-off interviewers push on)*

📖 **Problem Statement:** Implement an iterator over a BST. `next()` returns the next smallest value;
`hasNext()` reports whether one exists. Calls arrive **one at a time from outside** — you cannot run
a traversal to completion and hand back a list.

> 🔑 **Key Insight — this is recursive inorder turned inside out.** A recursive traversal keeps its
> position in the **call stack**; an iterator has no call stack to live in between calls, so you make
> that stack **explicit** and pause it. The stack always holds exactly the chain of ancestors whose
> value has not been emitted yet — its top is always the next smallest.

**Algorithm:**
1. 🧱 **Constructor:** push the root and every left descendant (`pushLefts(root)`). The leftmost node
   lands on top — that is the smallest.
2. 🎯 **`next()`:** pop the top (that's the answer), then `pushLefts(node.right)` — the popped node's
   right subtree is the only region that can hold values before its ancestors.
3. ✅ **`hasNext()`:** the stack is non-empty.

```java
class BSTIterator {
    private final Deque<TreeNode> stack = new ArrayDeque<>();

    public BSTIterator(TreeNode root) {
        pushLefts(root);
    }

    public int next() {
        TreeNode node = stack.pop();
        pushLefts(node.right);
        return node.val;
    }

    public boolean hasNext() {
        return !stack.isEmpty();
    }

    private void pushLefts(TreeNode node) {
        while (node != null) {
            stack.push(node);
            node = node.left;
        }
    }
}
```

**🔍 Dry Run —** `[7, 3, 15, null, null, 9, 20]`

```
        7
       / \
      3   15
          / \
         9   20
```

| Call | Stack (top → bottom) before | Pop | `pushLefts(right)` | Returns |
|:---|:---|:---:|:---|:---:|
| *constructor* | — | — | push 7, 3 | — |
| `next()` | 3, 7 | 3 | 3.right = null | **3** |
| `next()` | 7 | 7 | push 15, 9 | **7** |
| `next()` | 9, 15 | 9 | 9.right = null | **9** |
| `next()` | 15 | 15 | push 20 | **15** |
| `next()` | 20 | 20 | 20.right = null | **20** |
| `hasNext()` | *(empty)* | — | — | **false** |

**⚡ Time Complexity:** `next()` / `hasNext()` — **amortised `O(1)`**    
**💾 Space Complexity:** `O(H)` — the stack holds one ancestor chain, never the whole tree

> ⚠️ **"Amortised" is the word to use, and to justify.** A single `next()` can cost `O(H)` when it
> pushes a long left chain. But **each node is pushed exactly once and popped exactly once** across
> the entire iteration — so `n` calls do `O(n)` total work, i.e. `O(1)` each on average. Saying
> "`O(1)`" flat is wrong; saying "`O(H)`" undersells it.

> 🔗 **Why this is its own section rather than a note under §14.** LC 173's stated follow-up is
> *"could you implement `next()` and `hasNext()` in average `O(1)` time and `O(h)` memory?"* — which
> rules out the obvious answer of precomputing the full inorder into a list (`O(n)` space). The
> lesson here is **controlled, resumable traversal**, not finding one element. Same machinery as
> §14 and §17, different problem shape.

---

<a id="16-pair-sum-with-given-bst"></a>
## 16. Pair Sum with Given BST ⚡

**🎯 Practice Problems:** ⚡

> **GFG** — [Pair Sum in BST](https://www.geeksforgeeks.org/problems/find-a-pair-with-given-target-in-bst/1) ⚡  
> **LC 653** — [Two Sum IV — Input is a BST](https://leetcode.com/problems/two-sum-iv-input-is-a-bst/) ⚡  
> ⚖️ **Same spec** — both return a boolean for "does a pair summing to the target exist". Identical solution.

📖 **Problem Statement:** Given a BST and a target sum, find if there exists a pair of nodes whose values add up to the target.

**Examples:**

- **Input:** BST = [10, 5, 15, 2, 8, 12, 20], sum = 32
  **Output:** `true` (12 + 20 = 32)

- **Input:** BST = [10, 5, 15, 2, 8, 12, 20], sum = 49
  **Output:** `false` (largest possible pair is 15 + 20 = 35)

#### 💡 Approach 1 — Inorder + Two Pointers (Θ(n) time, Θ(n) space)

Store the inorder traversal in an array (sorted), then apply two-pointer technique.

#### 💡 Approach 2 — Hashing (O(n) time, O(n) space)

> 🔑 **Key Insight:** Do inorder traversal with a HashSet. For each node, check if `sum - node.key` exists in the set. If yes, pair found. If no, insert `node.key`.

**Algorithm:**
1. 🏗️ **Initialize** an empty `HashSet`.
2. 🔄 **Do any traversal** (inorder used here) of the BST.
3. 🔍 **At each node**, check if `sum - root.key` exists in the set:
   - ✅ **If yes** → pair found, return `true`.
   - ➕ **If no** → add `root.key` to the set.
4. 🏁 **If traversal completes** without finding a pair, return `false`.

```java
public class Test {
    static boolean findPair(Node root, int sum) {
        return findPair(root, sum, new HashSet<>());
    }

    static boolean findPair(Node root, int sum, HashSet<Integer> set) {
        if (root == null) return false;

        if (findPair(root.left, sum, set)) return true;

        if (set.contains(sum - root.key)) return true;
        set.add(root.key);

        return findPair(root.right, sum, set);
    }
}
```

> 🔑 **Key Point:** The set is **passed down as a parameter**, so its lifetime is exactly one call — the whole method stays a pure function of its arguments and needs no field at all.

#### 🔍 Dry Run — sum = 21:

```
        10
       / \
      5   16
```

| Inorder Visit | Check sum - key | In Set? | Set After |
|:---:|:---:|:---:|:---|
| 5 | 21 - 5 = 16 | No | {5} |
| 10 | 21 - 10 = 11 | No | {5, 10} |
| 16 | 21 - 16 = 5 | **Yes! ✅** | — |

**Result:** `true` (pair 5 + 16 = 21)

> 📝 **Note:** This approach works on any binary tree, not just BSTs — it doesn't rely on sorted order.

**⚡ Time Complexity:** `O(n)` — each node visited once, HashSet ops are O(1)  
**💾 Auxiliary Space:** `O(n)` — HashSet + O(H) recursion stack

---

<a id="17-fix-bst-with-two-nodes-swapped"></a>
## 17. Fix BST with Two Nodes Swapped — LC 99 🔥

**🎯 Problem:** [LeetCode 99 — Recover Binary Search Tree](https://leetcode.com/problems/recover-binary-search-tree/) 🔥

📖 **Problem Statement:** Two nodes of a BST are swapped by mistake. Find and fix them without changing the tree structure.

**Example 1: Non-adjacent Swap (60 & 8)**

```
        Input (Broken):                Correct BST:
             20                             20
           /    \                         /    \
        (60)     80          →          (8)     80
       /   \    /   \                  /   \   /   \
      4    10 (8)   100               4    10 (60)  100
```

**Example 2: Adjacent Swap (60 & 20)**

```
        Input (Broken):                Correct BST:
            (60)                           (20)
           /    \                         /    \
          8      80          →           8      80
        /   \  /   \                   /   \  /   \
       4    10 (20) 100               4    10 (60) 100
```

#### 💡 Approach — Inorder Violation Detection (O(n))

> 🔑 **Key Insight:** Inorder traversal of a correct BST is sorted. The swapped nodes cause violations in this sorted order. Find the violations using a `prev` pointer.

**Two cases:**

```
  Case 1: Non-adjacent swap (60 & 8) — TWO violations

  Inorder:  4, 60, 10, 20, 8, 80, 100
                ↑          ↑
                |          2nd violation (8 < 20)
                1st violation (10 < 60)

  first  = 60  (prev at the 1st violation — set once, never overwritten)
  second = 8   (current at the 2nd violation — overwrote the earlier 10)

  Case 2: Adjacent swap (60 & 20) — ONE violation

  Inorder:  4, 8, 10, 60, 20, 80, 100
                          ↑
                          only violation (20 < 60)

  first  = 60  (prev at the violation)
  second = 20  (current at the violation)
```

**Algorithm:**
1. Do inorder traversal maintaining `prev`
2. When `current < prev` (violation found):
   - If `first` is null: set `first = prev`
   - Always set `second = current`
3. After traversal, swap values of `first` and `second`

```java
class Solution {
    private TreeNode first, second, prev;

    public void recoverTree(TreeNode root) {
        inorder(root);
        // Swap the values
        int temp = first.val;
        first.val = second.val;
        second.val = temp;
    }

    private void inorder(TreeNode root) {
        if (root == null) return;

        inorder(root.left);

        if (prev != null && root.val < prev.val) {
            if (first == null) first = prev;
            second = root;
        }
        prev = root;

        inorder(root.right);
    }
}
```

> 🔑 **Key Point:** `first`/`second`/`prev` carry state across the entire traversal — `first` is set
> once (the earlier of the two swapped nodes), `second` is overwritten on every violation.

#### 🔍 Dry Run — Swapped 60 and 8:

Inorder: 4, **60**, 10, 20, **8**, 80, 100

| Visit | prev | Current | Violation? | first | second |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 4 | null | 4 | No | null | null |
| 60 | 4 | 60 | No | null | null |
| 10 | 60 | 10 | **Yes** (10 < 60) | **60** | **10** |
| 20 | 10 | 20 | No | 60 | 10 |
| 8 | 20 | 8 | **Yes** (8 < 20) | 60 | **8** |
| 80 | 8 | 80 | No | 60 | 8 |
| 100 | 80 | 100 | No | 60 | 8 |

Swap 60 and 8 → BST fixed!

<details>
<summary><b>🤔 Doubt: Why <code>first = prev</code>, but <code>second = root</code>?</b></summary>

Because the two offenders play **different roles** in a violation, and they show up at **different times**.

Inorder of a valid BST is strictly increasing. A swap creates one or two *descents* (`prev.val > root.val`). At any descent, the too-**big** value is on the left (`prev`) and the too-**small** value is on the right (`root`).

**Case A — the swapped nodes are adjacent in inorder order.** Take `1 2 3 4 5 6`, swap 3 and 4 → `1 2 4 3 5 6`. Exactly one descent: `(4, 3)`. Both culprits are in that single pair — `first = prev = 4`, `second = root = 3`. Done in one hit, which is why `second = root` has to execute in the *same* iteration that sets `first`, not in an else-branch.

**Case B — non-adjacent.** Swap 2 and 5 → `1 5 3 4 2 6`. Two descents:

| descent | `prev` | `root` | which one is a culprit? |
|:---:|:---:|:---:|:---|
| `(5, 3)` | **5** ← the misplaced big value | 3 | `prev` |
| `(4, 2)` | 4 | **2** ← the misplaced small value | `root` |

At the *first* descent, `prev` is the offender — `root` (3) is an innocent bystander that just happens to sit after the intruder. At the *last* descent, `root` is the offender and `prev` (4) is innocent.

So the asymmetry in the guards encodes exactly that:

```java
if (first == null) { first = prev; }   // keep the FIRST descent's prev
second = root;                          // keep the LAST descent's root
```

`first` is latched once — you want the earliest `prev`. `second` is overwritten every time — you want the latest `root`. Case A falls out for free: with only one descent, "first" and "last" are the same iteration.

The one-line version to say in an interview: **`first` is the earliest too-big value, `second` is the latest too-small value.**

---

</details>
<br/>

<details>
<summary><b>💡 Insight: Why <code>second = current</code> is always updated, not just on the first violation</b></summary>

The algorithm always updates `second = root` on every violation, not just the first:

```java
if (prev != null && root.val < prev.val) {
    if (first == null) first = prev;  // set once
    second = root;                    // always update
}
```

**Why always update `second`?** Because there are two distinct cases:

**Non-adjacent swap → 2 violations:**
Inorder: `4, [60], 10, 20, [8], 80`
- 1st violation: `first = 60`, `second = 10`
- 2nd violation: `second` updated to `8`
- Final swap: 60 ↔ 8 ✅

If `second` were only set at the first violation, we'd swap 60 ↔ 10 ❌️.

**Adjacent swap → 1 violation:**
Inorder: `4, 8, [60], [20], 80`
- 1 violation only: `first = 60`, `second = 20`
- `second` is set correctly on the first (and only) try ✅

The pattern — set `first` once, always overwrite `second` — handles both cases correctly with a single traversal.

---

</details>
<br/>

**⚡ Time Complexity:** `O(n)` — single inorder traversal  
**💾 Auxiliary Space:** `O(H)` — recursion stack

---

<a id="18-vertical-sum-in-a-binary-tree"></a>
## 18. Vertical Sum in a Binary Tree ⚡

**🎯 Problem:** [GFG — Vertical Sum](https://www.geeksforgeeks.org/problems/vertical-sum/1) ⚡

📖 **Problem Statement:** Given a binary tree, find the sum of nodes on each vertical line, from left to right. Nodes are on the same vertical line if they have the same horizontal distance (HD) from the root.

**HD Definition:**
- 📍 Root has HD = 0
- ⬅️ Left child: HD = parent's HD - 1
- ➡️ Right child: HD = parent's HD + 1

**Examples:**

- **Example 1:**

```
  Input:              HD values:
       10                 0
      /  \              /   \
    20    30          -1     +1
   / \                / \
  5   40           -2    0

  HD -2: sum = 5
  HD -1: sum = 20
  HD  0: sum = 10 + 40 = 50
  HD +1: sum = 30
  Output: 5 20 50 30
```

- **Example 2:**

```
                    10 (0)
                   / \
            (-1) 15   25 (+1)
                / \
          (-2) 35  20 (0)
              /     \
        (-3) 40      75 (+1)
                       \
                       80 (+2)

HD -3: 40
HD -2: 35
HD -1: 15
HD  0: 10 + 20 = 30
HD +1: 25 + 75 = 100
HD +2: 80
Output: 40 35 15 30 100 80
```

#### 💡 Approach — TreeMap + Any Traversal (O(n log HD))

> 🔑 **Key Insight:** Use a `TreeMap<Integer, Integer>` where key = horizontal distance, value = sum. Traverse the tree, updating the sum for each HD. TreeMap keeps keys sorted so output is left-to-right.

**Algorithm:**
1. 🏗️ **Initialize** a `TreeMap<Integer, Integer>` (HD → sum).
2. 🔄 **Do any traversal** (inorder used here), passing HD along:
   - Root starts at HD = 0.
   - ⬅️ Left child: HD - 1, ➡️ Right child: HD + 1.
3. ➕ **At each node**, add `root.key` to the existing sum for that HD in the map.
4. 🏁 **After traversal**, iterate the TreeMap (auto-sorted by HD) and print the sums.

```java
public class Test {
    static void verticalSum(Node root) {
        TreeMap<Integer, Integer> map = new TreeMap<>();
        fillMap(root, 0, map);
        for (int sum : map.values())
            System.out.print(sum + " ");
    }

    static void fillMap(Node root, int hd, TreeMap<Integer, Integer> map) {
        if (root == null) return;

        fillMap(root.left, hd - 1, map);

        map.put(hd, map.getOrDefault(hd, 0) + root.key);

        fillMap(root.right, hd + 1, map);
    }
}
```

**⚡ Time Complexity:** `O(n log HD)` — n nodes, each doing O(log HD) TreeMap operation  
**💾 Auxiliary Space:** `O(HD + H)` — TreeMap entries + recursion stack

---

<a id="19-vertical-traversal-of-binary-tree"></a>
## 19. Vertical Traversal of Binary Tree 🔥

**🎯 Practice Problems:** 🔥

📖 **Problem Statement (GFG):** Print nodes of a binary tree in vertical order. Within the same vertical line, nodes at higher levels appear first. At the same level, the left node appears before the right.

**Examples:**

```
  Input:
       10
      /  \
    20    30
         / \
       40   50

  HD:  -1   0   0   1   2
  Node: 20  10  40  30  50

  Output:
  20
  10 40
  30
  50
```

#### 💡 Approach (GFG) — Level Order + TreeMap (O(n log HD))

> 🔑 **Key Insight:** Use **level order traversal** (BFS) to ensure top-level nodes are processed first. Store nodes in a `TreeMap<Integer, ArrayList<Integer>>` keyed by horizontal distance.

**Algorithm:**
1. 🏗️ **Initialize** a `TreeMap<Integer, ArrayList<Integer>>` (HD → list of node values).
2. 🚶 **Use BFS** with a single queue of **Pair** objects (storing both the Node and its HD).
3. ➕ **For each pair dequeued**, append the node's value to the list at its HD in the map.
4. 🔗 **Enqueue** left child with HD - 1, right child with HD + 1.
5. 🏁 **After BFS**, iterate the TreeMap (sorted by HD) and print each list.

> 💡 **Why Single Queue?** Using a `Pair` class (or `int[]`) in a single queue is better than two parallel queues. It ensures the Node and its HD remain **atomic** and linked, preventing synchronization bugs and making the code cleaner.

```java
public class Test {
    // Custom class to bundle Node and its Horizontal Distance
    static class Pair {
        Node node;
        int hd;
        Pair(Node n, int h) {
            node = n;
            hd = h;
        }
    }

    static void verticalTraversal(Node root) {
        if (root == null) return;

        TreeMap<Integer, ArrayList<Integer>> map = new TreeMap<>();
        Queue<Pair> q = new ArrayDeque<>();

        q.add(new Pair(root, 0));

        while (!q.isEmpty()) {
            Pair curr = q.poll();
            Node node = curr.node;
            int hd = curr.hd;

            map.computeIfAbsent(hd, k -> new ArrayList<>()).add(node.key);

            if (node.left != null) 
                q.add(new Pair(node.left, hd - 1));
            
            if (node.right != null) 
                q.add(new Pair(node.right, hd + 1));
        }

        for (ArrayList<Integer> list : map.values()) {
            for (int val : list)
                System.out.print(val + " ");
            System.out.println();
        }
    }
}
```

> 📝 **Note:** Must use **level order traversal** (not inorder/preorder) because we need top-level nodes to appear first within each vertical line. Level order also naturally processes left children before right at the same level.

#### 💡 Logic Simplified (computeIfAbsent)
The concise line `map.computeIfAbsent(hd, k -> new ArrayList<>()).add(node.key);` is equivalent to:

```java
if (!map.containsKey(hd)) {
    map.put(hd, new ArrayList<>());
}
map.get(hd).add(node.key);
```
It checks if the HD key exists; if not, it creates a new list, puts it in the map, and then adds the element.

**⚡ Time Complexity:** `O(n log HD)` — n nodes, TreeMap operations O(log HD)  
**💾 Auxiliary Space:** `O(n)` — queue + map

#### 💡 LC 987 Variant — Sorting Ties by Value

> 📺 **Video:** [Striver — L21. Vertical Order Traversal of Binary Tree | C++ | Java](https://www.youtube.com/watch?v=q_a6lpbKJdw) *(builds the `TreeMap<col, TreeMap<row, PriorityQueue<val>>>` structure explicitly and spends most of the runtime on the same-cell tie-break — the one rule the GFG version never teaches you)*. Write-up: [takeuforward.org](https://takeuforward.org/data-structure/vertical-order-traversal-of-binary-tree)

> ⚠️ **The BFS code above does not pass LC 987.** LC 987 adds one rule the GFG version doesn't have: when two nodes share the **same row and the same column**, they must be emitted in **ascending value order**. BFS order is not value order, so a tree like `[1,2,3,4,5,6,7]` — where 5 and 6 both land at row 2, column 0 — comes out as `5 6` by luck and `6 5` just as easily on a differently-shaped input.

> 🔑 **Key Insight:** Key the structure by `(col → row → values)` and let the values at each `(row, col)` cell sort themselves. A `TreeMap<col, TreeMap<row, PriorityQueue<value>>>` gives all three orderings for free, so a plain DFS suffices — you no longer need BFS to enforce the row ordering.

```java
public class Solution {
    public List<List<Integer>> verticalTraversal(TreeNode root) {
        // col -> row -> min-heap of values sharing that exact cell
        TreeMap<Integer, TreeMap<Integer, PriorityQueue<Integer>>> map = new TreeMap<>();
        dfs(root, 0, 0, map);

        List<List<Integer>> result = new ArrayList<>();
        for (TreeMap<Integer, PriorityQueue<Integer>> rows : map.values()) {
            List<Integer> column = new ArrayList<>();
            for (PriorityQueue<Integer> cell : rows.values())
                while (!cell.isEmpty())
                    column.add(cell.poll());
            result.add(column);
        }
        return result;
    }

    private void dfs(TreeNode node, int row, int col,
                     TreeMap<Integer, TreeMap<Integer, PriorityQueue<Integer>>> map) {
        if (node == null) return;

        map.computeIfAbsent(col, c -> new TreeMap<>())
           .computeIfAbsent(row, r -> new PriorityQueue<>())
           .add(node.val);

        dfs(node.left,  row + 1, col - 1, map);
        dfs(node.right, row + 1, col + 1, map);
    }
}
```

**🔍 Dry Run — LC 987 Example 3, `root = [1,2,3,4,6,5,7]`:**

The example worth memorising, because the tie-break decides the answer:

```
              1                 col:  -2   -1    0   +1   +2
            /   \
          2       3             row 0:            1
         / \     / \
        4   6   5   7           row 1:       2         3
                                row 2:  4         6          7
                                                  5
```

Coordinates — root is `(0, 0)`, left is `(row+1, col-1)`, right is `(row+1, col+1)`:

| Node | Path from root | (row, col) |
|:---:|:---|:---:|
| 1 | — | (0, 0) |
| 2 | L | (1, −1) |
| 3 | R | (1, +1) |
| 4 | L→L | (2, −2) |
| **6** | **L→R** | **(2, 0)** |
| **5** | **R→L** | **(2, 0)** |
| 7 | R→R | (2, +2) |

**6 and 5 collide** — same row, same column. 6 sits under node 2 (left subtree), 5 under node 3 (right subtree), so *every* traversal reaches 6 first. A `TreeMap<col, List<val>>` filled in visit order therefore produces the wrong column:

```
col 0 → [1, 6, 5]     ❌️ insertion order
col 0 → [1, 5, 6]     ✅ required — 5 < 6, regardless of position in the tree
```

Building the nested structure with the preorder DFS above (visit order `1, 2, 4, 6, 3, 5, 7`):

```
after 1  →  { 0: { 0:[1] } }
after 2  →  { -1: { 1:[2] },  0: { 0:[1] } }
after 4  →  { -2: { 2:[4] }, -1: {…},  0: {…} }
after 6  →  { …, 0: { 0:[1], 2:[6] } }          ← cell (row 2, col 0) created
after 3  →  { …, 1: { 1:[3] } }
after 5  →  { …, 0: { 0:[1], 2:[5,6] } }        ← 5 joins the heap, sorts ahead of 6
after 7  →  { …, 2: { 2:[7] } }
```

Flatten — columns in key order, rows in key order, drain each heap. Column 0 yields row 0 → `1`, then row 2 → `5`, `6`:

**Output:** `[[4], [2], [1, 5, 6], [3], [7]]`

> ⚠️ **The trap:** don't sort a whole column by `(row, value)` as one comparison. That lets a small value from a **lower** row jump ahead of a larger value in a **higher** row. Value breaks ties *only after* row has already been compared — which is exactly what nesting the heap **inside** the row map enforces for you.

> ⚖️ **GFG vs LC 987 — what actually changes:**
>
> | | GFG Vertical Traversal | LC 987 Vertical Order Traversal |  
> |:---|:---|:---|  
> | **Tie-break within a column** | BFS discovery order (row, then left-before-right) | Row, then **ascending value** |  
> | **Traversal required** | Must be BFS — it *is* the row ordering | Any (DFS shown) — the nested `TreeMap` supplies the row ordering |  
> | **Structure** | `TreeMap<col, List<val>>` | `TreeMap<col, TreeMap<row, PriorityQueue<val>>>` |  
> | **Time** | O(n log HD) | O(n log n) — heap work dominates |

**⚡ Time Complexity:** `O(n log n)` — every node is pushed through one heap  
**💾 Auxiliary Space:** `O(n)` — nested maps + heaps + recursion stack

<img src="img/bst_vertical_traversal.png" alt="Vertical order traversal of [1,2,3,4,6,5,7] — 6 and 5 share cell (2,0); output [[4],[2],[1,5,6],[3],[7]]" width="700">

---

<a id="20-top-view-of-binary-tree"></a>
## 20. Top View of Binary Tree 🔥

**🎯 Problem:** [GFG — Top View of Binary Tree](https://www.geeksforgeeks.org/problems/top-view-of-binary-tree/1) 🔥

📖 **Problem Statement:** Print nodes visible from the top of the binary tree. For each vertical line, print only the **topmost** (first encountered in level order) node.

**Examples:**

```
  Input:                    HD values:
         10                     0
        /  \                  /   \
      20    30             -1     +1
     / \      \           /  \      \
   40   50    60       -2    0     +2
              /                    /
            70                   +1

  Top View: 40 20 10 30 60
  (for HD=0, pick 10 over 50 — 10 is shallower, so BFS sees it first)
  (for HD=+1, pick 30 over 70 — same reason)
```

#### 💡 Approach — Level Order + TreeMap (O(n log HD))

> 🔑 **Key Insight:** Variation of vertical traversal. Do BFS and for each horizontal distance, only store the **first** node encountered (which is the topmost since BFS processes level by level).

**Algorithm:**
1. 🏗️ **Initialize** a `TreeMap<Integer, Integer>` (HD → first node value).
2. 🚶 **Use BFS** with a single queue of **Pair** objects (storing both the Node and its HD).
3. ➕ **For each pair dequeued**, insert the node's key into the map **only if** the HD is not already present.
4. 🔗 **Enqueue** left child with HD - 1, right child with HD + 1.
5. 🏁 **After BFS**, iterate the TreeMap and print the values.

```java
public class Test {
    static class Pair {
        Node node;
        int hd;
        Pair(Node n, int h) {
            node = n;
            hd = h;
        }
    }

    static void topView(Node root) {
        if (root == null) return;

        TreeMap<Integer, Integer> map = new TreeMap<>();
        Queue<Pair> q = new ArrayDeque<>();

        q.add(new Pair(root, 0));

        while (!q.isEmpty()) {
            Pair curr = q.poll();
            Node node = curr.node;
            int hd = curr.hd;

            if (!map.containsKey(hd))    // only first node per HD
                map.put(hd, node.key);

            if (node.left != null) 
                q.add(new Pair(node.left, hd - 1));
            
            if (node.right != null) 
                q.add(new Pair(node.right, hd + 1));
        }

        for (int val : map.values())
            System.out.print(val + " ");
    }
}
```

> 🔑 **Key Point:** The only difference from vertical traversal: when a horizontal distance already exists in the map, **skip** (don't add). First encountered = topmost in BFS.

**⚡ Time Complexity:** `O(n log HD)`  
**💾 Auxiliary Space:** `O(n)` — queue + map

<a id="20a-bottom-view-of-binary-tree"></a>
#### 💡 Variant — Bottom View of Binary Tree ⚡

**🎯 Problem:** [GFG — Bottom View of Binary Tree](https://www.geeksforgeeks.org/problems/bottom-view-of-binary-tree/1) ⚡

Same BFS, same `TreeMap<HD, value>`, same enqueue rules, same complexity. **Exactly one line changes** — drop the "first wins" guard so every node overwrites its HD. BFS runs top-to-bottom, so the last write per HD is the bottommost node.

```java
if (!map.containsKey(hd))     // TOP view    → first wins → topmost
    map.put(hd, node.key);

map.put(hd, node.key);        // BOTTOM view → last wins  → bottommost
```

On the tree above: **Top** `40 20 10 30 60` · **Bottom** `40 20 50 70 60`. Only HD 0 and HD +1 flip — to the deeper node each time (50 over 10, 70 over 30).

<img src="img/bst_top_bottom_view.png" alt="Top view vs bottom view — topmost vs bottommost node per horizontal distance" width="700">

---

<a id="21-lowest-common-ancestor-of-a-bst-"></a>
## 21. Lowest Common Ancestor of a BST — LC 235 🔥🔥

**🎯 Problem:** [LeetCode 235 — Lowest Common Ancestor of a Binary Search Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) 🔥🔥

📖 **Problem Statement:** Given a BST and two nodes `p` and `q`, find their Lowest Common Ancestor (LCA). The LCA is the deepest node that is an ancestor of both `p` and `q` (a node is allowed to be an ancestor of itself).

**Examples:**

```
  Input:
         6
        / \
       2   8
      / \ / \
     0  4 7  9
       / \
      3   5

  p = 2, q = 8  →  Output: 6  (root splits them)
  p = 2, q = 4  →  Output: 2  (2 is an ancestor of 4)
```

> 🔑 **Key Insight — Exploit BST ordering:** Unlike a generic binary tree where LCA requires O(n) traversal, in a BST the values themselves tell us which direction to go:  
> - Both `p` and `q` **less than** root → LCA is in the **left subtree**  
> - Both `p` and `q` **greater than** root → LCA is in the **right subtree**  
> - Otherwise (one on each side, or one equals root) → **root IS the LCA**

#### 💡 Approach — BST Property (O(H))

**Algorithm:**
1. 🏁 **Start** at root.
2. ⬅️ **Go left** if both `p.val < root.val` AND `q.val < root.val`.
3. ➡️ **Go right** if both `p.val > root.val` AND `q.val > root.val`.
4. 🎯 **Return root** in all other cases — this is the split point (LCA).

```java
public class Solution {
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        while (root != null) {
            if (p.val < root.val && q.val < root.val)
                root = root.left;
            else if (p.val > root.val && q.val > root.val)
                root = root.right;
            else
                return root;  // split point or one node equals root
        }
        return null;
    }
}
```

**🔍 Dry Run — p = 2, q = 4:**

| Step | Node | p=2 vs root | q=4 vs root | Action |
|:---:|:---:|:---:|:---:|:---|
| 1 | 6 | 2 < 6 | 4 < 6 | Both less → go left |
| 2 | 2 | 2 == 2 | 4 > 2 | Split point → **return 2** |

**🔍 Dry Run — p = 2, q = 8:**

| Step | Node | p=2 vs root | q=8 vs root | Action |
|:---:|:---:|:---:|:---:|:---|
| 1 | 6 | 2 < 6 | 8 > 6 | Split point → **return 6** |

**⚡ Time Complexity:** `O(H)` — at most H comparisons before finding the split point  
**💾 Auxiliary Space:** `O(1)` — iterative, no recursion stack

> ⚖️ **BST LCA (LC 235) vs Generic Binary Tree LCA (LC 236):**
>
> | | BST — LC 235 | Generic BT — LC 236 |  
> |:---|:---|:---|  
> | **Approach** | Value comparisons drive direction | Postorder traversal, propagate non-null returns |  
> | **Time** | O(H) — O(log n) for balanced BST | O(n) — must visit all nodes |  
> | **Space** | O(1) iterative | O(H) recursion stack |  
> | **Key trick** | If both < root → go left; both > root → go right; else root is LCA | Return node if it matches p or q; bubble up the first non-null result from subtrees |

<details>
<summary><b>💡 Insight: The generic LC 236 solution is <i>correct</i> here too — it just costs O(n)</b></summary>

A BST is a binary tree, so the generic postorder LCA works unchanged and **passes LC 235**. It is a perfectly valid answer — just not the intended one:

```java
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || p.val == root.val || q.val == root.val)
        return root;

    TreeNode lca1 = lowestCommonAncestor(root.left, p, q);
    TreeNode lca2 = lowestCommonAncestor(root.right, p, q);

    if (lca1 != null && lca2 != null) {   // p and q split here → this is the LCA
        return root;
    }
    return lca1 == null ? lca2 : lca1;    // both on one side → bubble that side up
}
```

**Why it degrades to O(n).** There is no early exit and no use of the ordering. Every call recurses into **both** children before it can decide anything, so the algorithm visits all `n` nodes even when the answer was determined at the root. Take `p = 2, q = 4` on the tree above: both live in the left subtree, but the recursion still walks 8, 7, and 9 in full before the `lca2 == null` on the right can be returned. The BST version compares `2` and `4` against `6`, moves left once, and is done in two steps.

| | Generic (this code) | BST-aware |
|:---|:---|:---|
| **Time** | `O(n)` — visits every node | `O(H)` — `O(log n)` when balanced |
| **Space** | `O(H)` recursion stack | `O(1)` iterative |
| **Uses BST ordering** | No | Yes — it *is* the algorithm |

**Two things to know about this code:**

- It matches on `p.val == root.val` rather than `root == p`. Fine for LeetCode, where node values are unique — but the generic contract is reference identity, and value-matching breaks on a tree with duplicates. `root == p || root == q` is the safer default.
- It assumes **both** `p` and `q` are present. If only one exists, it returns that one instead of `null`. LC 235/236 guarantee presence, so this is not a bug there — but it is the first thing an interviewer probes if they want a follow-up.

---

</details>
<br/>

---

<a id="22-quick-reference--all-practice-problems"></a>
## 22. Quick Reference — All Practice Problems 💤

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---|:---:|:---|:---:|
| 1 | [Search in a Binary Search Tree](https://leetcode.com/problems/search-in-a-binary-search-tree/) | LeetCode 🟠 | 🟢 Easy | §4 Search in BST | ⚡ Medium |
| 2 | [Insert into a Binary Search Tree](https://leetcode.com/problems/insert-into-a-binary-search-tree/) | LeetCode 🟠 | 🔵 Medium | §5 Insert in BST | ⚡ Medium |
| 3 | [Delete Node in a BST](https://leetcode.com/problems/delete-node-in-a-bst/) | LeetCode 🟠 | 🔵 Medium | §6 Deletion in BST | 🔥 High |
| 4 | [Floor in BST](https://www.geeksforgeeks.org/problems/closest-neighbor-in-bst/1) | GFG | 🟢 Easy | §7 Floor in BST | 🔥 High |
| 5 | [Ceil in BST](https://www.geeksforgeeks.org/problems/implementing-ceil-in-bst/1) | GFG | 🟢 Easy | §8 Ceiling in BST | 🔥 High |
| 6 | [Convert Sorted Array to BST](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/) | LeetCode 🟠 | 🟢 Easy | §9 Self Balancing BST | 🔥 High |
| 7 | [Smaller on Left](https://www.geeksforgeeks.org/problems/smaller-on-left20360700/1) | GFG | 🟢 Easy | §11.a Variant B (`lower()`) | ⚡ Medium |
| 8 | [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | LeetCode 🟠 | 🔵 Medium | §13 Check for BST | 🔥🔥 VH |
| 9 | [Check for BST](https://www.geeksforgeeks.org/problems/check-for-bst/1) | GFG | 🟢 Easy | §13 Check for BST | 🔥 High |
| 10 | [Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | LeetCode 🟠 | 🔵 Medium | §14 Kth Smallest | 🔥 High |
| 11 | [Binary Search Tree Iterator](https://leetcode.com/problems/binary-search-tree-iterator/) | LeetCode 🟠 | 🔵 Medium | §15 BST Iterator | 🔥 High |
| 12 | [Pair Sum in BST](https://www.geeksforgeeks.org/problems/find-a-pair-with-given-target-in-bst/1) | GFG | 🔵 Medium | §16 Pair Sum | ⚡ Medium |
| 13 | [Two Sum IV — Input is a BST](https://leetcode.com/problems/two-sum-iv-input-is-a-bst/) | LeetCode 🟠 | 🟢 Easy | §16 Pair Sum | ⚡ Medium |
| 14 | [Recover Binary Search Tree](https://leetcode.com/problems/recover-binary-search-tree/) | LeetCode 🟠 | 🔵 Medium | §17 Fix BST | 🔥 High |
| 15 | [Vertical Sum](https://www.geeksforgeeks.org/problems/vertical-sum/1) | GFG | 🔵 Medium | §18 Vertical Sum | ⚡ Medium |
| 16 | [Vertical Traversal of Binary Tree](https://www.geeksforgeeks.org/problems/print-a-binary-tree-in-vertical-order/1) | GFG | 🔵 Medium | §19 Vertical Traversal | 🔥 High |
| 17 | [Vertical Order Traversal of a Binary Tree](https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree/) | LeetCode 🟠 | 🔴 Hard | §19 LC 987 Variant | 🔥 High |
| 18 | [Top View of Binary Tree](https://www.geeksforgeeks.org/problems/top-view-of-binary-tree/1) | GFG | 🔵 Medium | §20 Top View | 🔥 High |
| 19 | [Bottom View of Binary Tree](https://www.geeksforgeeks.org/problems/bottom-view-of-binary-tree/1) | GFG | 🔵 Medium | §20.a Bottom View | ⚡ Medium |
| 20 | [Lowest Common Ancestor of a BST](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) | LeetCode 🟠 | 🔵 Medium | §21 LCA of a BST | 🔥🔥 VH |

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  : 7 problems  █████████░░░░░░░░░░░░░░░░  (35%)
🔵 Medium        : 12 problems ███████████████░░░░░░░░░░  (60%)
🔴 Hard          : 1 problem   █░░░░░░░░░░░░░░░░░░░░░░░░  ( 5%)
─────────────────────────────
📌 Total         : 20 problems
🔗 LeetCode      : 11 problems
🔗 GeeksforGeeks : 9 problems
```

> 💡 **Tip:** Start with 🟢 Easy problems to build fundamentals, then progress to 🔵 Medium. The 🔴 Hard problems are frequently asked in **FAANG** interviews.

---

<a id="23-section-coverage-tracker"></a>