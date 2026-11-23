# 🌳 Tree Data Structure

> 🎯 **Tree** — a non-linear, hierarchical data structure used for efficient searching, sorting, and representation of hierarchical relationships like file systems, expression trees, and decision trees.

```mermaid
graph TD
    A[Tree Data Structure] --> B[Non-linear]
    A --> C[Hierarchical]
    A --> D[Root Node]
    A --> E[Child Nodes]
    A --> F[Leaf Nodes]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class A primary
    class B,C,D,E,F secondary
```

```mermaid
graph TD
    G[Applications] --> H[File Systems]
    G --> I[Organization Charts]
    G --> J[Expression Trees]
    G --> K[Decision Trees]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class G primary
    class H,I,J,K success
```

---

> ### 🎯 Interview Relevance Guide — Theory Sections
>
> #### 🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**Binary Tree**](#binary-tree) | Foundation — every tree problem assumes you know node structure, left/right pointers |  
> | [**Tree Traversal**](#tree-traversal) | Inorder, Preorder, Postorder, Level-order — asked in nearly every tree interview |
>
> #### ⭐ Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**Key Concepts**](#key-concepts) | Terminology (height, depth, degree) — useful for understanding, rarely asked directly |  
> | [**Types of Trees**](#types-of-trees) | Know the taxonomy — deep-dives happen in BST/Heap/Trie-specific sections |  
> | [**Applications**](#applications-of-tree-data-structures) | Awareness only — interviewers rarely ask theory about applications |
>
> 💡 **~30% of the theory is interview-relevant.** Focus on **Binary Tree structure** and **Traversals**. Your time is better spent on the **problem sections** (§1–§19).

---

## 1. 📑 Table of Contents 💤

> **Relevance:** 🔥🔥 Very High · 🔥 High · ⚡ Medium · 💤 Low

#### 📚 Theory
- [Tree Data Structure](#2-tree-data-structure) 💤
- [Binary Tree](#3-binary-tree) 🔥🔥
- [Tree Traversal](#4-tree-traversal) 🔥🔥

#### 🟡 Basic Problems
- [5. Height of Binary Tree](#5-height-of-binary-tree) 🔥🔥
- [6. Print Nodes at Distance K](#6-print-nodes-at-distance-k) ⚡
- [7. Level Order Traversal or Breadth First Search (BFS)](#7-level-order-traversal-or-breadth-first-search-bfs) 🔥🔥
- [8. Level Order Traversal Line by Line](#8-level-order-traversal-line-by-line) 🔥🔥
- [9. Size of a Binary Tree](#9-size-of-a-binary-tree) 💤
- [10. Maximum in Binary Tree](#10-maximum-in-binary-tree) 💤
- [11. Print Left View of Binary Tree](#11-print-left-view-of-binary-tree) 🔥
- [12. Children Sum Property](#12-children-sum-property) 💤
- [13. Check for Balanced Tree](#13-check-for-balanced-tree) 🔥
- [14. Maximum Width of Binary Tree](#14-maximum-width-of-binary-tree) ⚡

#### 🔴 Advanced Problems
> ⚠️ **FAANG / Product-Based Interview Note:** §15 (Binary Tree to DLL), §20.b (Burn a Tree), §22 (Serialize / Deserialize), and §23 (Max Path Sum) are **Hard-level** problems frequently asked in FAANG interviews.
- [15. Convert Binary Tree to Doubly Linked List](#15-convert-binary-tree-to-doubly-linked-list) 🔥
- [16. Construct Binary Tree From Inorder and Preorder](#16-construct-binary-tree-from-inorder-and-preorder) 🔥
- [17. Tree Traversal in Spiral Form](#17-tree-traversal-in-spiral-form) 🔥🔥
- [18. Diameter of a Binary Tree](#18-diameter-of-a-binary-tree) 🔥🔥
- [19. Lowest Common Ancestor (LCA) of Binary Tree](#19-lowest-common-ancestor-lca-of-binary-tree) 🔥🔥
- [20. Tree-as-Graph: Burn & Distance Problems](#20-tree-as-graph-burn-and-distance-problems) 🔥🔥
  - [20.a. All Nodes at Distance K From Target Node](#20a-all-nodes-at-distance-k-from-target) 🔥🔥
  - [20.b. Burn / Infect a Binary Tree](#20b-burn-infect-a-binary-tree) 🔥🔥
- [21. Count Nodes in a Complete Binary Tree](#21-count-nodes-in-a-complete-binary-tree) ⚡
- [22. Serialize and Deserialize a Binary Tree](#22-serialize-and-deserialize-a-binary-tree) 🔥🔥
- [23. Binary Tree Maximum Path Sum](#23-binary-tree-maximum-path-sum) 🔥🔥
- [24. Invert Binary Tree](#24-invert-binary-tree) 🔥🔥
- [25. Iterative Inorder and Preorder Traversal](#25-iterative-inorder-and-preorder-traversal) 🔥
- [26. Same Tree & Subtree of Another Tree](#26-same-tree--subtree-of-another-tree) 🔥
- [27. Count Good Nodes in Binary Tree](#27-count-good-nodes-in-binary-tree) 🔥

Others

---

<a id="2-tree-data-structure"></a>
## 2. Tree Data Structure 💤

<img src="img/tree_terminology.png" alt="Tree Terminology" width="550">

📚 Key Concepts:-

| Term | Definition |
| :--- | :--- |
| **Nodes** | Each element in the tree is called a node. Example:- A, B, C, D, E, F, G, H. |
| **Root** | The top node is called the root. It has no parent. Example:- A. |
| **Edges** | The connections between nodes are called edges. |
| **Parent and Child** | Each node, except the root, has exactly one parent. Nodes that share the same parent are called siblings. Nodes that are directly connected from a node are called children. (e.g., A is the parent of B, C, and D. B, C, and D are siblings). |
| **Leaf** | A node with no children is called a leaf or terminal node. Example: C, E, F, G, H |
| **Subtree** | A subtree is a tree consisting of a node and its descendants. Example: Subtree rooted at B includes B, E, and F. |
| **Descendants** | Descendants of a node are all nodes that are reachable from that node by moving downwards in the tree. Descendants of B are E and F. |
| **Ancestors** | Ancestors of a node are all nodes that are reachable from that node by moving upwards in the tree. Ancestors of F are B and A. |
| **Degree** | The degree of a node is the number of children the node has. The degree of a tree is the maximum degree of any node in the tree. Example: Degree of A is 3 (since it has three children: B, C, and D). The maximum degree in this tree is 3, which is the degree of node A. |
| **Internal Node** | Nodes that are not leaf nodes are called internal nodes. Example: A, B, D. |

```mermaid
graph TD
    A[Root: A] --> B[B]
    A --> C[C: Leaf]
    A --> D[D]
    B --> E[E: Leaf]
    B --> F[F: Leaf]
    D --> G[G: Leaf]
    D --> H[H: Leaf]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef leaf fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,D secondary
    class C,E,F,G,H leaf
```

<a id="key-concepts"></a>
### 📐 Tree Properties

| Property | Definition |
| :--- | :--- |
| **Height** | The height of a node is the number of edges on the longest path from the node to a leaf. The height of a tree is the height of the root node. |
| **Depth** | The depth of a node is the number of edges from the root to the node. The depth of the root node is 0. |
| **Level** | The level of a node is the depth of the node plus one. The root node is at level 1. |
| **Degree** | The degree of a node is the number of children it has. The degree of a tree is the maximum degree of its nodes. |

<img src="img/tree_properties.png" alt="Tree Properties Diagram" width="600">

<a id="types-of-trees"></a>
### 🌳 Types of Trees

| Type | Description |
| :--- | :--- |
| **Binary Tree** | Each node has at most two children, referred to as the left child and the right child. |
| **Binary Search Tree (BST)** | A binary tree where for each node, the left child's value is less than the node's value, and the right child's value is greater. |
| **Balanced Tree** | A tree where the height of the left and right subtrees of any node differ by no more than one. |
| **AVL Tree** | A self-balancing binary search tree where the difference in heights between the left and right subtrees is at most one. |
| **B-Tree** | A self-balancing search tree in which nodes can have more than two children, widely used in databases and file systems. |
| **Trie** | Also known as a prefix tree, used for efficient retrieval of a key in a large dataset of strings. |
| **Heap** | A complete binary tree where the value of each node is either greater than or equal to (max-heap) or less than or equal to (min-heap) the values of its children. |

**① Tree types — the plain binary forms:**

```mermaid
graph TD
    A[Tree Types] --> B[Binary Tree]
    A --> C[BST]

    B --> B1[Max 2 children]
    C --> C1[Ordered values]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef detail fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,C secondary
    class B1,C1 detail
```

**② Tree types — balanced and self-balancing:**

```mermaid
graph TD
    A[Tree Types] --> D[Balanced Tree]
    A --> E[AVL Tree]

    D --> D1[Height balanced]
    E --> E1[Self-balancing BST]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef detail fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class D,E secondary
    class D1,E1 detail
```

**③ Tree types — multi-way and specialized:**

```mermaid
graph TD
    A[Tree Types] --> F[B-Tree]
    A --> G[Trie]
    A --> H[Heap]

    F --> F1[Multiple children]
    G --> G1[String prefix tree]
    H --> H1[Complete binary tree]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef detail fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class F,G,H secondary
    class F1,G1,H1 detail
```

> All three diagrams hang off the same `Tree Types` root — they are one taxonomy split into three readable slices: plain binary → balanced → multi-way/specialized.

### 🔧 Common Operations

- **Insertion** : Adding a node to the tree.
- **Deletion** : Removing a node from the tree.
- **Traversal** : Visiting all the nodes in a specific order. Common traversal methods include:
  - **Preorder** : Visit the root, traverse the left subtree, traverse the right subtree.
  - **Inorder** : Traverse the left subtree, visit the root, and traverse the right subtree.
  - **Postorder** : Traverse the left subtree, traverse the right subtree, and visit the root.
  - **Level-order** : Visit nodes level by level from left to right.

> 💡 **How to memorize:** The name tells you **where the root goes** relative to left and right:
>
> | Traversal | Root position | Order |  
> | :--- | :--- | :--- |  
> | <span style="color:#D97706">**Pre**</span>order | <span style="color:#7C3AED">**Root**</span> <span style="color:#3B82F6">**first**</span> | <span style="color:#7C3AED">**Root**</span> → <span style="color:#0891B2">**Left**</span> → <span style="color:#059669">**Right**</span> |  
> | <span style="color:#D97706">**In**</span>order | <span style="color:#7C3AED">**Root**</span> <span style="color:#3B82F6">**in middle**</span> | <span style="color:#0891B2">**Left**</span> → <span style="color:#7C3AED">**Root**</span> → <span style="color:#059669">**Right**</span> |  
> | <span style="color:#D97706">**Post**</span>order | <span style="color:#7C3AED">**Root**</span> <span style="color:#3B82F6">**last**</span> | <span style="color:#0891B2">**Left**</span> → <span style="color:#059669">**Right**</span> → <span style="color:#7C3AED">**Root**</span> |
>
> **Left always comes before Right** — that never changes across all three.

```mermaid
graph TD
    A[Tree Traversal] --> B[Preorder: Root Left Right]
    A --> C[Inorder: Left Root Right]
    A --> D[Postorder: Left Right Root]
    A --> E[Level-order: BFS]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class A primary
    class B,C,D,E secondary
```

**① The example tree:**

```mermaid
graph TD
    F[Example Tree] --> G[10]
    G --> H[20]
    G --> I[30]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class F primary
    class G,H,I secondary
```

**② What each traversal produces on that tree:**

```mermaid
graph TD
    J[Traversal Results] --> B1[Preorder: 10 20 30]
    J --> C1[Inorder: 20 10 30]
    J --> D1[Postorder: 20 30 10]
    J --> E1[Level-order: 10 20 30]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class J primary
    class B1,C1,D1,E1 success
```

<a id="applications-of-tree-data-structures"></a>
### 📋 Applications of Tree Data Structures

1.  **Hierarchical Data Representation**:
    *   **Organization Structure**: Represents company hierarchies with employees and departments.
    *   **Folder Structure**: Manages directories and files in filesystems.
    *   **XML/HTML Content**: Structures nested tags in documents.
    *   **OOP (Inheritance)**: Represents class hierarchies.
2.  **Binary Search Trees (BSTs)**: Efficiently supports searching, insertion, and deletion operations.
3.  **Binary Heap**: Implements priority queues for process scheduling and algorithms like Dijkstra's.
4.  **B and B+ Trees in DBMS**: Manages large datasets in databases for efficient retrieval and storage.
5.  **Spanning and Shortcut Path Trees in computer networks**: Spanning Trees prevent loops in network topologies. Shortest Path Trees find efficient routes between nodes.
6.  **Parse Tree, Expression Tree in Compilers**: Parse Trees represent syntactic structures of programming languages. Expression Trees facilitate arithmetic expression evaluations and optimizations.

### 🌿 Variations of Tree

1.  **Trie**: A tree used for efficient retrieval of a key in a large dataset of strings, often used in autocomplete and spell-checking.
2.  **Suffix Tree**: A compressed trie containing all suffixes of a given text, used for string matching problems and finding longest repeated substrings.
3.  **Binary Index Tree**: Also known as Fenwick Tree, it provides efficient methods for calculation and manipulation of prefix sums, useful in scenarios requiring dynamic cumulative frequency tables.
4.  **Segment Tree**: A tree used for storing intervals or segments, allowing efficient querying and updating of ranges, commonly used in computational geometry and solving range query problems.

---

<a id="binary-tree"></a>
<a id="3-binary-tree"></a>
## 3. Binary Tree 🔥🔥

🌳 Every node has **at most two children**. Binary trees are fundamental in computer science, often used to implement efficient searching and sorting algorithms.

**An example binary tree — nodes, leaves, and the `null` children:**

```mermaid
graph TD
    A[30: Root] --> B[40: Left Child]
    A --> C[50: Right Child]
    B --> D[70: Leaf]
    C --> E[60: Left Child]
    C --> F[80: Leaf]
    E --> G[null]
    E --> H[null]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef leaf fill:#059669,stroke:#059669,color:#fff
    classDef nullNode fill:#DC2626,stroke:#DC2626,color:#fff

    class A primary
    class B,C,E secondary
    class D,F leaf
    class G,H nullNode
```

**The properties that shape that structure:**

```mermaid
graph TD
    I[Binary Tree Properties] --> J[Max 2 children per node]
    I --> K[Left and Right pointers]
    I --> L[Complete or Incomplete]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef info fill:#3B82F6,stroke:#3B82F6,color:#fff

    class I primary
    class J,K,L info
```
    
    
            30
           / \
          40  50
         /    / \
        70   60  80

Every node contains:- left pointer, right pointer, and data. The left pointer refer to left child, and right pointer refer to the right child. For leaf node the left and right pointers are null.

```mermaid
graph TD
    A[Node Data] --> B[Left Pointer]
    A --> C[Right Pointer]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class A primary
    class B,C secondary
```

Most of the popular and practically used tree data structure are variation of Binary Tree. Therefore we mostly study Binary Tree in academics.
```java
class Node {
    int key;
    Node left;
    Node right;

    Node(int k) {
        key = k;
    }
}

public class Test {
    public static void main(String[] args) {
        Node root = new Node(10);
        root.left = new Node(20);
        root.right = new Node(30);
        root.left.left = new Node(40);
        root.left.right = new Node(50);
    }
}
```

Tree Structure:-
    
    
            10
           /  \
         20   30
         /\
       40  50

---

<a id="tree-traversal"></a>
<a id="4-tree-traversal"></a>
## 4. Tree Traversal 🔥🔥

<img src="img/dfs_traversal.png" alt="DFS preorder on a 7-node tree with the recursion stack at each visit" width="550">

🔄 Types of Tree Traversal:

1. **Breadth-First (Level Order)** : Visits all nodes at the present depth level before moving on to nodes at the next depth level. Example:- 10, 20, 30, 40, 50. Top to bottom and left to right.

2. **Depth-First** :
    - **Preorder** : Visits the root node, then the left subtree, and finally the right subtree. (root, left, right).
    - **Inorder** : Visits the left subtree, the root node, and then the right subtree. (left, root, right).
    - **Postorder** : Visits the left subtree, the right subtree, and then the root node. (left, right, root).

```mermaid
flowchart TD
    A[Tree Traversal] --> B[Breadth-First]
    A --> C[Depth-First]

    B --> D[Level Order: Queue-based]

    C --> E[Preorder: Root Left Right]
    C --> F[Inorder: Left Root Right]
    C --> G[Postorder: Left Right Root]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef detail fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,C secondary
    class D,E,F,G detail
```

<table style="width:100%; text-align:center;">
  <tr>
    <th style="text-align:center;">Traversal Example 1</th>
    <th style="text-align:center;">Traversal Example 2</th>
  </tr>
  <tr>
    <td style="vertical-align:top;">
<pre>
    10
   /  \
  20  30
</pre>
<div style="text-align:left;">
<b>Preorder:</b> 10 20 30<br>
<b>Inorder:</b> 20 10 30<br>
<b>Postorder:</b> 20 30 10
</div>
    </td>
    <td style="vertical-align:top;">
<pre>
        10
       /    \
      20     30
     / \      / 
    40  50   60
    / \
  70   80
</pre>
<div style="text-align:left;">
<b>Preorder:</b> 10 20 40 50 70 80 30 60<br>
<b>Inorder:</b> 40 20 70 50 80 10 30 60<br>
<b>Postorder:</b> 40 70 80 50 20 60 30 10
</div>
    </td>
  </tr>
</table>

Let us implement inorder, preorder, and postorder traversal for the below tree:-
    
    
            10
           /  \
         20   30
              /\
            40  50
```java
public class BinaryTree {
    Node root;

    public static void main(String[] args) {
        BinaryTree bt = new BinaryTree();
        bt.root = new Node(10);
        bt.root.left = new Node(20);
        bt.root.right = new Node(30);
        bt.root.right.left = new Node(40);
        bt.root.right.right = new Node(50);

        // bt.preorder(bt.root);
        System.out.println();

        // bt.inorder(bt.root);
        System.out.println();

        // bt.postorder(bt.root);
    }
}

class Node {
    Node left;
    int key;
    Node right;

    public Node(int key) {
        this.key = key;
    }
}
```

**🔹 Preorder Traversal**
```java
// root => left => right
void preorder(Node node) {
    if (node != null) {
        System.out.print(node.key + " ");
        preorder(node.left);
        preorder(node.right);
    }
}
```

Output:- 10 20 30 40 50

**🔸 Inorder Traversal**
```java
// left => root => right
void inorder(Node node) {
    if (node != null) {
        inorder(node.left);
        System.out.print(node.key + " ");
        inorder(node.right);
    }
}
```

Output:- 20 10 40 30 50

**🔺 Postorder Traversal**
```java
// left => right => root
void postorder(Node node) {
    if (node != null) {
        postorder(node.left);
        postorder(node.right);
        System.out.print(node.key + " ");
    }
}
```

Output:- 20 40 50 30 10

For all these 3 traversals:  
**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(h)

📊 Comparison:-

- Inorder: Best for sorting and BST validation.
- Preorder: Best for tree copying and hierarchical data export.
- Postorder: Best for tree deletion and resource management.

💡 In tree, pre-order traversal, and in-order traversal are [tail-recursive](03_Recursion.md#tail-recursion) whereas post-order traversal is non-tail recursive. Therefore **pre-order traversal and in-order traversal are preferred over post-order traversal**.

---

<a id="5-height-of-binary-tree"></a>
## 5. Height of Binary Tree — LC 104 🔥🔥

📏 **Problem Statement:** For a given Binary Tree, find the height. The height of a binary tree is the maximum number of nodes from the root to the leaf node. Problem: [LeetCode 104 — Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) 🔥🔥

**Input:** 10  
**Output:** 1

**Input:** null  
**Output:** 0

**Input:**
    
    
            10
           /  \
          8   30
              /  \
             40   50
                 /
                70

**Output:** 4

**📋 Algorithm:**
1. If the node is null, return 0 (base case).
2. Recursively compute the height of the left and right subtrees.
3. Return the maximum of the two heights plus one to account for the current node.

```java
private int height(Node node) {
    if (node == null) {
        return 0;
    }
    return Math.max(height(node.left), 
                    height(node.right)) 
           + 1;
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(h)

---

<a id="6-print-nodes-at-distance-k"></a>
## 6. Print Nodes at Distance K ⚡

📍 **Problem Statement:** Print all nodes at distance k from the root. Problem: [GeeksforGeeks — K distance from root](https://www.geeksforgeeks.org/problems/k-distance-from-root/1) ⚡

**Input:**
    
    
            10
           /  \
          20   30
         / \    \
        40  50   70
                  \
                  80

k = 2
**Output:** 40 50 70

**📋 Algorithm:**
1. If the node is null, return (base case).
2. If k equals 0, the current node is at the target distance -- print it and return.
3. Recursively call for left and right children with k decremented by 1.

```java
void printAtKDist(Node node, int k) {
    if (node == null) {
        return;
    }
    if (k == 0) {
        System.out.print(node.key + " ");
        return;
    }
    printAtKDist(node.left, k - 1);
    printAtKDist(node.right, k - 1);
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(h)

---

<a id="7-level-order-traversal-or-breadth-first-search-bfs"></a>
## 7. Level Order Traversal or Breadth First Search (BFS) 🔥🔥

🔄 Traversal order: Left to right and Top to bottom. Problem: [GeeksforGeeks — Level order traversal](https://www.geeksforgeeks.org/problems/level-order-traversal/1) 🔥🔥
    
             10         -- Level 1
           /    \
          20     30     -- Level 2
         / \       \ 
        40  50     60   -- Level 3
            / \
           70  80       -- Level 4

Output: 10 20 30 40 50 60 70 80

<img src="img/bfs_traversal.png" alt="BFS Level-by-Level Traversal Visualization" width="550">

```java
public class BinaryTree {
    Node root;

    public static void main(String[] args) {
        BinaryTree tree = new BinaryTree();
        tree.root = new Node(10);
        tree.root.left = new Node(20);
        tree.root.right = new Node(30);
        tree.root.right.right = new Node(60);
        tree.root.left.left = new Node(40);
        tree.root.left.right = new Node(50);
        tree.root.left.right.left = new Node(70);
        tree.root.left.right.right = new Node(80);

        tree.levelOrder(tree.root);
    }

    private void levelOrder(Node node) {
        // 📋 TO-DO: fill in method body
    }
}
```

💡 One way is to define a method to find the distance of the binary tree and define another method to print elements at distance k. It is not an efficient solution. It will have time complexity O(n*h), but we want to do it in O(n). We can use the queue data structure for this purpose.

**📋 Algorithm:**
1. Return if root is null. Initialize a queue and enqueue the root.
2. While the queue is not empty, dequeue a node and print its value.
3. Enqueue the node's left and right children if they exist, ensuring all nodes are visited level by level.

```java
private void levelOrder(Node node) {
    if (node == null) {
        return;
    }
    
    Queue<Node> q = new ArrayDeque<>();
    q.offer(node);
    
    while (!q.isEmpty()) {
        Node curr = q.poll();
        System.out.print(curr.key + " ");
        
        if (curr.left != null) {
            q.offer(curr.left);
        }
        
        if (curr.right != null) {
            q.offer(curr.right);
        }
    }
}
```

Every node goes to the queue exactly once and comes out of the queue exactly once. Therefore the Time complexity: O(n), Auxiliary Space: O(n). In general, we can say that the auxiliary space required for the level order traversal of the binary tree is Θ(w) where w is the width of the binary tree.

---

<a id="8-level-order-traversal-line-by-line"></a>
## 8. Level Order Traversal Line by Line 🔥🔥

📋 After each level traversal print a line. Problem: [LeetCode 102 — Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) 🔥🔥

    
             10         -- Level 1
           /    \
          20     30     -- Level 2
         / \       \ 
        40  50     60   -- Level 3
            / \
           70  80       -- Level 4

Output:-  
10  
20 30  
40 50 60  
70 80

Idea: When we traverse the last node of the level then put null in the queue. So whenever we see null it means we have reached the level’s end and can push another null.

**📋 Algorithm:**
1. Enqueue the root and a null marker to indicate the end of the first level.
2. While the queue has more than one element, dequeue a node. If null, print a newline and enqueue another null marker.
3. Otherwise, print the node’s value and enqueue its non-null children.

```java
private void levelOrderLByL(Node node) {
    if (node == null) {
        return;
    }

    Queue<Node> q = new ArrayDeque<>();
    q.offer(node);
    q.offer(null); // added null to mark the end of the current level

    while (q.size() > 1) {
        Node curr = q.poll();

        if (curr == null) {
            System.out.println();
            q.offer(null);
            continue;
        }

        System.out.print(curr.key + " ");

        if (curr.left != null) {
            q.offer(curr.left);
        }

        if (curr.right != null) {
            q.offer(curr.right);
        }
    }
}
```

Time complexity: O(n), Auxiliary Space: O(n) or Θ(width).

Method-2:- In the previous approach, we added null after each level traversal, but now we will break down the level order traversal into 2 loops. The inner loop prints 1 level at a time and the outer loop prints a new line. We will use the size of the queue.

**📋 Algorithm:**
1. Enqueue the root. For each iteration, capture the current queue size (number of nodes at this level).
2. Process exactly that many nodes, printing each and enqueuing their children.
3. After each level's inner loop completes, print a newline to separate levels.

```java
private void levelOrderLByL(Node node) {
    if (node == null) {
        return;
    }

    Queue<Node> q = new ArrayDeque<>();
    q.offer(node);

    while (!q.isEmpty()) {
        // Queue size will change
        // therefore take a copy of current size
        int count = q.size();

        for (int i = 0; i < count; i++) {
            Node curr = q.poll();
            System.out.print(curr.key + " ");

            if (curr.left != null) {
                q.offer(curr.left);
            }

            if (curr.right != null) {
                q.offer(curr.right);
            }
        }

        System.out.println();
    }
}
```

Each node will enter into the queue exactly once and come out of the queue exactly once therefore time complexity is O(n). Auxiliary Space: O(n) or Θ(width).

Related Problems:-

- [515. Find the Largest Value in Each Tree Row](https://leetcode.com/problems/find-largest-value-in-each-tree-row/) ⚡
- [637. Average of Levels in Binary Tree](https://leetcode.com/problems/average-of-levels-in-binary-tree/) ⚡
- [107. Binary Tree Level Order Traversal II – Leaf to Root](https://leetcode.com/problems/binary-tree-level-order-traversal-ii/) ⚡
- [103. Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) 🔥🔥

**Hint for 103**: List method has `add(index, value)` method which inserts the specified element at the specified position in this list (optional operation). Shifts the element currently at that position (if any) and any subsequent elements to the right (adds one to their indices). The `list.add(0, value)` method inserts the specified element at the beginning of the list by shifting the existing elements to the right. This operation is O(n) for ArrayList but O(1) for LinkedList. 

<details>
<summary><b>⚠️ TLE Fix: ArrayList vs LinkedList vs ArrayDeque for zigzag prepend</b></summary>

Using `levelResult.add(0, current.val)` on an `ArrayList` is **O(n)** per insert (shifts all elements right). For a level of width `w`, the total cost is `0+1+2+...+(w-1)` = **O(w²)**. On a wide tree this degrades the inner loop significantly.

| Structure | `add(0, val)` | `add(val)` | Implements `List` | Memory |
|---|---|---|---|---|
| `ArrayList` | O(n) — shifts all elements | O(1) amortized | ✅ Yes | Contiguous, cache-friendly |
| `LinkedList` | O(1) — updates head pointer | O(1) | ✅ Yes — add directly to result | Scattered, pointer overhead |
| `ArrayDeque` | O(1) — `addFirst()` | O(1) — `addLast()` | ❌️ No — needs conversion | Contiguous, cache-friendly |

Since the return type is `List<List<Integer>>`, **`LinkedList` is the practical winner** — O(1) prepend and implements `List` directly so no conversion needed. `ArrayDeque` has better cache performance but requires wrapping with `new ArrayList<>(levelResult)` at end of each level.

```java
// LinkedList — O(1) prepend, implements List directly
LinkedList<Integer> levelResult = new LinkedList<>();

if (zigzag) {
    levelResult.addFirst(current.val);  // O(1)
} else {
    levelResult.addLast(current.val);   // O(1)
}

result.add(levelResult); // no conversion needed
```

**Is `new ArrayList<>(levelResult)` a significant overhead?**
No — it's O(w) per level, O(n) total, same order as processing the level itself. Internally it's a fast `System.arraycopy`. But it's extra code an interviewer will ask you to justify.

**When would `ArrayDeque` actually win?**
- If the return type were `List<Collection<Integer>>` or `List<Deque<Integer>>`
- In production systems processing millions of nodes where cache misses matter

**Interview rule of thumb:** `ArrayDeque` > `LinkedList` for general queues/stacks, but when `List` semantics are required, **`LinkedList` is the right call.**

---

</details>
<br/>

---

<a id="9-size-of-a-binary-tree"></a>
## 9. Size of a Binary Tree 💤

📊 Count the total number of nodes in the binary tree. Problem: [GeeksforGeeks — Size of Binary Tree](https://www.geeksforgeeks.org/problems/size-of-binary-tree/1) 💤
    
             10
           /    \
          20     30
         / \       \ 
        40  50     60
            / \
           70  80

We have to count the number of nodes in the binary tree. For example in the above tree size = 8.

**📋 Algorithm:**
1. If the node is null, return 0 (base case).
2. Recursively count the nodes in the left and right subtrees.
3. Return 1 (for the current node) plus the sum of both subtree counts.

```java
// recursive
private int size(Node node) {
    if (node == null) {
        return 0;
    }
    return 1 + size(node.left) + size(node.right);
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(h)

**📋 Algorithm:**
1. Initialize a queue with the root and a counter at 0.
2. Dequeue each node, increment the counter, and enqueue its non-null children.
3. When the queue is empty, return the counter as the total node count.

```java
// iterative
private int size(Node node) {
    if(node == null) return 0;
    int count = 0;
    Queue<Node> queue = new ArrayDeque<>();
    queue.offer(node);
    while(!queue.isEmpty()) {
        Node curr = queue.poll();
        count++;
        if(curr.left != null) queue.offer(curr.left);
        if(curr.right != null) queue.offer(curr.right);
    }
    return count;
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(width)

---

<a id="10-maximum-in-binary-tree"></a>
## 10. Maximum in Binary Tree 💤

🔍 Find the maximum value in Binary Tree. If the root is null then return -Infinity. Problem: [GeeksforGeeks — Max and min element in Binary Tree](https://www.geeksforgeeks.org/problems/max-and-min-element-in-binary-tree/1) 💤

**📋 Algorithm:**
1. If the node is null, return Integer.MIN_VALUE (base case).
2. Recursively find the maximum in the left and right subtrees.
3. Return the maximum of the current node's value and both subtree maximums.

```java
// recrusive
private int getMax(Node node) {
    if (node == null) {
        return Integer.MIN_VALUE;
    }
    return Math.max(node.key, 
       Math.max(getMax(node.left), getMax(node.right)));
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(h)

**📋 Algorithm:**
1. Initialize a queue with the root and track the maximum value.
2. Dequeue each node, update the maximum if its value is larger, and enqueue its children.
3. Return the maximum after all nodes have been processed.

```java
// iterative
private int getMax(Node node) {
    if (node == null) {
        return 0;
    }

    Queue<Node> q = new ArrayDeque<>();
    q.offer(node);
    int max = Integer.MIN_VALUE;

    while (!q.isEmpty()) {
        Node curr = q.poll();
        max = Math.max(max, curr.key);

        if (curr.left != null) {
            q.offer(curr.left);
        }

        if (curr.right != null) {
            q.offer(curr.right);
        }
    }

    return max;
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(width)

---

<a id="11-print-left-view-of-binary-tree"></a>
## 11. Print Left View of Binary Tree 🔥

👁️ The left view of a binary tree includes all the nodes that are visible when the tree is viewed from the left side. At every level print the leftmost node. Problem: [GeeksforGeeks — Left View of Binary Tree](https://www.geeksforgeeks.org/problems/left-view-of-binary-tree/1) 🔥

<table style="width:100%; text-align:center;">
  <tr>
    <th style="text-align:center;">Left View Example 1</th>
    <th style="text-align:center;">Left View Example 2</th>
    <th style="text-align:center;">Left View Example 3</th>
  </tr>
  <tr>
    <td style="vertical-align:top;">
<pre>
     10
    /  \
   20   30
  /  \    \
 40  50   60
</pre>
<div style="text-align:left;">
<b>Left View:</b> 10 20 40
</div>
    </td>
    <td style="vertical-align:top;">
<pre>
 30
   \
   50
  /
 60
  \
   10
</pre>
<div style="text-align:left;">
<b>Left View:</b> 30 50 60 10
</div>
    </td>
    <td style="vertical-align:top;">
<pre>
    10
   /  \
 50    60
      /  \
     70   20
     \
      8
</pre>
<div style="text-align:left;">
<b>Left View:</b> 10 50 70 8
</div>
    </td>
  </tr>
</table>

📋 **Iterative** approach: It is based on the line by line level order traversal. After each line, print only the first item.
```java
private void leftView(Node node) {
    if (node == null) {
        return;
    }

    Queue<Node> q = new ArrayDeque<>();
    q.offer(node);

    while (!q.isEmpty()) {
        int size = q.size();

        for (int i = 0; i < size; i++) {
            Node curr = q.poll();

            if (i == 0) {
                System.out.print(curr.key + " ");
            }

            if (curr.left != null) {
                q.offer(curr.left);
            }

            if (curr.right != null) {
                q.offer(curr.right);
            }
        }
    }
}
```

Time complexity is O(n). Auxiliary Space: O(n) or Θ(width).

🔄 **Recursive** Method:- If we do preorder traversal then we will always travel to the leftmost node before any other node. Do preorder traversal and maintain 2 extra variables:- maxLevel (level which we have already traveled; initialized as 0), level (current level, initialized as 1). At any node, we check level > maxLevel. If level > maxLevel it means it is the leftmost node of its level.
```java
private int maxLevel = 0;

private void leftView(Node node) {
    printLeft(node, 1);
}

private void printLeft(Node node, int level) {
    if (node == null) {
        return;
    }

    if (maxLevel < level) {
        System.out.print(node.key + " ");
        maxLevel = level;
    }

    printLeft(node.left, level + 1);
    printLeft(node.right, level + 1);
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(h)

<details>
<summary><b>🤔 Doubt: After <code>maxLevel = level</code>, how does the next left node still print?</b></summary>

`maxLevel` stores the **deepest level already printed**. The condition `maxLevel < level` only fires the **first time the recursion reaches a brand-new (deeper) level**. Because preorder always descends the **leftmost** path first, that first-arrival node at each new depth *is* the leftmost node — so it prints.

Updating `maxLevel = level` therefore blocks only **siblings on the same level** (their `level` is no longer greater than `maxLevel`). It never blocks deeper levels, because going deeper makes `level` larger than `maxLevel` again.

Dry run on:

```
     10          level 1
    /  \
   20   30       level 2
  /  \    \
 40  50   60     level 3
```

Expected left view: **10 20 40**

| Call (node, level) | maxLevel before | `maxLevel < level`? | Action | maxLevel after |
|---|---|---|---|---|
| (10, 1) | 0 | 0 < 1 ✅ | print **10** | 1 |
| (20, 2) | 1 | 1 < 2 ✅ | print **20** | 2 |
| (40, 3) | 2 | 2 < 3 ✅ | print **40** | 3 |
| (50, 3) | 3 | 3 < 3 ❌️ | skip — sibling, level already claimed by 40 | 3 |
| (30, 2) | 3 | 3 < 2 ❌️ | skip — right subtree, level 2 already printed | 3 |
| (60, 3) | 3 | 3 < 3 ❌️ | skip — level 3 already printed | 3 |

Output: `10 20 40` ✅

💡 **Key invariant:** `maxLevel` is **monotonic — it only ever increases**. Once a level is printed (by its leftmost node, thanks to preorder going left before right), no later node on that level *or above* can reprint.

---

</details>
<br/>

Similar Problem: [199. Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/) 🔥🔥, [GeeksforGeeks — Right View of Binary Tree](https://www.geeksforgeeks.org/problems/right-view-of-binary-tree/1) 🔥

---

<a id="12-children-sum-property"></a>
## 12. Children Sum Property 💤

✅ Check whether the given tree follows the children's sum property or not. Children's sum property means the sum of left and right children should be equal to the root. Problem: [LeetCode 2236 — Root Equals Sum of Children](https://leetcode.com/problems/root-equals-sum-of-children/) 💤. Example of such trees:-

<img src="img/children_sum_property.png" alt="Children Sum Property Examples" width="550">

<table style="width:100%; text-align:center;">
  <tr>
    <td>
<pre>
   10
  /  \
 8    2
</pre>
    </td>
    <td>
<pre>
     20
    /  \
  10   10
  / \   
 4   6  
</pre>
    </td>
    <td>
<pre>
     15
    /  \
  9     6
 / \   / \
4   5 2   4  
</pre>
    </td>
    <td>
<pre>
      18
     /  \
   8    10
  / \     
 4   4   
/ \     
2   2   
</pre>
    </td>
  </tr>
</table>

An empty tree and a tree having only a root element also satisfy these conditions.
Tree = null, Output: true
Tree = 5, Output: true

**📋 Algorithm:**
1. If the node is null or a leaf, return true (base cases satisfy the property).
2. Compute the sum of the left and right child values (treating null children as 0).
3. Return true only if the current node's value equals the children's sum AND both subtrees also satisfy the property recursively.

```java
public class BinaryTree {
    Node root;

    public static void main(String[] args) {
        BinaryTree tree = new BinaryTree();
        tree.root = new Node(20);
        tree.root.left = new Node(8);
        tree.root.right = new Node(12);
        tree.root.left.left = new Node(3);
        tree.root.left.right = new Node(5);

        System.out.println(tree.isChildrenSum(tree.root));
    }

    private boolean isChildrenSum(Node node) {
        if (node == null || (node.left == null && node.right == null)) {
            return true;
        }

        int leftValue = (node.left != null ? node.left.key : 0);
        int rightValue = (node.right != null ? node.right.key : 0);

        return node.key == leftValue + rightValue 
                && isChildrenSum(node.left) 
                && isChildrenSum(node.right);
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(h)

---

<a id="13-check-for-balanced-tree"></a>
## 13. Check for Balanced Tree 🔥

⚖️ **Problem:** Check whether the tree is height-balanced or not. Height balance means the difference between the height of the left subtree and right subtree should not be more than 1. It should be true for every subtree. Problem: [LeetCode 110 - Balanced Binary Tree](https://leetcode.com/problems/balanced-binary-tree/description/) 🔥

<img src="img/balanced_vs_unbalanced.png" alt="Balanced vs Unbalanced Tree Examples" width="600">

<table style="width:100%; text-align:center;">
  <tr>
    <th style="text-align:center;">Examples of Balanced Tree</th>
    <th style="text-align:center;">Examples of Unbalanced Tree</th>
  </tr>
  <tr>
    <td>
<pre>
  18
 /  \
4   20
    / \
   13  70
</pre>
    </td>
    <td>
<pre>
    3
   /
  4
 /
5
</pre>
    </td>
  </tr>
  <tr>
    <td>
<pre>
     30
     /    \
    40    80
   / \    /
  50 70   5
     /\
   20  10
</pre>
    </td>
    <td>
<pre>
     3
     /   \
    4     8
   / \     \
  5   9     7
           /
          6
At node.key = 8, 
left sub tree height = 0
right sub tree height = 2
</pre>
    </td>
  </tr>
</table>

Tree Structure:-
    
    
```java
public class BinaryTree {
    Node root;

    private void createTree() {
        root = new Node(30);
        root.left = new Node(40);
        root.right = new Node(80);
        root.left.left = new Node(50);
        root.left.right = new Node(70);
        root.right.left = new Node(5);
        root.left.right.left = new Node(20);
        root.left.right.right = new Node(10);
    }

    public static void main(String[] args) {
        BinaryTree tree = new BinaryTree();
        tree.createTree();
        System.out.println(tree.isBalanced(tree.root));
    }

    private boolean isBalanced(Node node) {
        // 📋 TO-DO: fill in method body
        return false; // Placeholder
    }
}
```

💡 **Naive Solution (O^2)** :- Find the height of the left subtree, and right subtree, and compare their heights.

**📋 Algorithm:**
1. If the node is null, return true (base case).
2. Compute the height of the left and right subtrees separately.
3. Return true only if the height difference is at most 1 AND both subtrees are themselves balanced.

```java
private boolean isBalanced(Node node) {
    if (node == null) {
        return true;
    }
    int lh = height(node.left);
    int rh = height(node.right);
    return Math.abs(lh - rh) <= 1 && 
           isBalanced(node.left) && 
           isBalanced(node.right);
}

private int height(Node node) {
    if (node == null) {
        return 0;
    }
    return 1 + Math.max(height(node.left), height(node.right));
}
```

**Why is the naive solution O(n²)**: `height()` itself does an O(n) traversal, and `isBalanced()` calls `height()` at every node. So the total cost is O(n) × O(n) = O(n²). The redundancy is that height is recomputed from scratch at each subtree root. Therefore it becomes O(n^2).

⚡ **Efficient Solution O(n)** : Every node returns two things- height and isBalance. The trick is to return -1 if the subtree is unbalanced, and height if it is balanced.

**📋 Algorithm:**
1. Recursively compute the height of the left subtree; if it returns -1, propagate -1 (unbalanced).
2. Recursively compute the height of the right subtree; if it returns -1, propagate -1.
3. If the absolute difference of left and right heights exceeds 1, return -1; otherwise return the actual height.

```java
class Solution {
  public boolean isBalanced(Node root) {
    if(root == null) {
        return true;
    } 
    return checkIsBalanced(root) != -1;
  }
  
  private int checkIsBalanced(Node root) {
    if(root == null) return 0;
    
    int lh = checkIsBalanced(root.left);
    if(lh == -1) return -1;
    
    int rh = checkIsBalanced(root.right);
    if(rh == -1) return -1;

    return Math.abs(lh - rh) > 1 ? -1 : Math.max(lh, rh) + 1;
  }
}
```

---

<a id="14-maximum-width-of-binary-tree"></a>
## 14. Maximum Width of Binary Tree ⚡

📏 **Problem:** Find the maximum width of a binary tree. Problem: [LeetCode 662 - Maximum Width of Binary Tree](https://leetcode.com/problems/maximum-width-of-binary-tree/description/) ⚡

<table style="width:100%; text-align:center;">
  <tr>
    <td>
<pre>
      10
     /  \
    20   30
   / \    \
  40  50   60
 /
80

Output: 3
</pre>
    </td>
    <td>
<pre>
  10
 /
80
 \
  70

Output: 1
</pre>
<pre>
     8
    /     \
   30      20
  / \       / \
 90 100    70  300

Output: 4
</pre>
</table>

**Edge Cases:**
- **Input:** `null` ➔ **Output:** `0`
- **Input:** `5` ➔ **Output:** `1`

**📋 Algorithm:**
1. Use a queue for level-order traversal, tracking the number of nodes at each level.
2. At each level, record the queue size (width) and update the maximum width seen so far.
3. Process all nodes at the current level and enqueue their children for the next level.

```java
private int maxWidth(Node node) {
    if (node == null) {
        return 0;
    }

    Queue<Node> q = new ArrayDeque<>();
    q.add(node);
    int max = 1;

    while (!q.isEmpty()) {
        int count = q.size();
        max = Math.max(max, count);

        for (int i = 0; i < count; i++) {
            Node curr = q.poll();

            if (curr.left != null) {
                q.offer(curr.left);
            }

            if (curr.right != null) {
                q.offer(curr.right);
            }
        }
    }
    return max;
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(width)

### Variant: Considering Null Nodes (LeetCode 662)

💡 If the problem requires us to consider `null` nodes between the leftmost and rightmost non-null nodes (as in LeetCode 662), we can assign an index to each node. If a node has index `i`, its left child will have index `2 * i + 1` and its right child will have index `2 * i + 2`. The width of a level is `last_index - first_index + 1`. We subtract the minimum index of the level from each node's index to prevent integer overflow in deep trees. Video: [https://www.youtube.com/watch?v=ZbybYvcVLks](https://www.youtube.com/watch?v=ZbybYvcVLks)

By subtracting `minIndexAtLevel` (the index of the very first node at the current level), we are "resetting" or "normalizing" the indices to start from 0 at every single level. This ensures that the indices only ever grow as large as the actual mathematical width of the tree at that level (which the problem guarantees will fit within a standard 32-bit int).

**📋 Algorithm:**
1. Use BFS with a queue storing (node, index) pairs. Assign the root index 0.
2. At each level, normalize indices by subtracting the minimum index to prevent overflow, then compute width as `lastIndex - firstIndex + 1`.
3. For each node, enqueue its left child at `2*index+1` and right child at `2*index+2`, tracking the maximum width across all levels.

```java
class Pair {
    Node node;
    int index;
    Pair(Node node, int index) {
        this.node = node;
        this.index = index;
    }
}

public int widthOfBinaryTree(Node root) {
    if (root == null) {
        return 0;
    }

    int maxWidth = 0;
    Queue<Pair> q = new ArrayDeque<>();
    q.offer(new Pair(root, 0));

    while (!q.isEmpty()) {
        int size = q.size();
        int minIndexAtLevel = q.peek().index; // To prevent integer overflow
        int first = 0, last = 0;

        for (int i = 0; i < size; i++) {
            Pair cur = q.poll();
            // Normalize index to avoid overflow for deep trees
            int curIndex = cur.index - minIndexAtLevel; 
            Node node = cur.node;

            if (i == 0) first = curIndex;
            if (i == size - 1) last = curIndex;

            if (node.left != null) {
                q.offer(new Pair(node.left, 2 * curIndex + 1));
            }
            if (node.right != null) {
                q.offer(new Pair(node.right, 2 * curIndex + 2));
            }
        }
        maxWidth = Math.max(maxWidth, last - first + 1);
    }

    return maxWidth;
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(n) // Max width could be O(n) in worst case for perfectly balanced bottom level

<details>
<summary><b>💡 Insight: Simpler alternative — store index in node.val (no Pair class)</b></summary>

**🎯 Interview strategy:** Always lead with the Pair version — it shows clean thinking, no side effects, and handles overflow via normalization. Once accepted, offer this as an optimization: *"We can simplify by storing the index directly in `node.val` to avoid the Pair object overhead."* Jumping straight to the `node.val` trick may raise a red flag about overflow awareness. When suggesting it, always mention the trade-off: *"This modifies the original tree, which is fine here but wouldn't be acceptable if the tree needs to be reused after the call."* That one sentence signals production awareness.

Instead of a `Pair` class, reuse `node.val` to store the BFS index. Tracks `min` and `max` across each level — width is `max - min + 1`.

**Trade-offs vs Pair approach:**
- ✅ Simpler — no extra class, less object allocation
- ⚠️ Modifies original `node.val` (destructive — fine for LC, not for production)
- ⚠️ No overflow normalization (safe within LC constraints, but risky for extremely deep trees)

```java
class Solution {
    public int widthOfBinaryTree(TreeNode root) {
        if (root == null) return 0;

        int maximumWidth = 0;
        Queue<TreeNode> queue = new ArrayDeque<>();
        root.val = 1;
        queue.offer(root);

        while (!queue.isEmpty()) {
            int size = queue.size();
            int min = Integer.MAX_VALUE;
            int max = Integer.MIN_VALUE;

            while (size-- != 0) {
                TreeNode node = queue.poll();
                min = Math.min(min, node.val);
                max = Math.max(max, node.val);

                if (node.left != null) {
                    node.left.val = 2 * node.val + 1;
                    queue.offer(node.left);
                }
                if (node.right != null) {
                    node.right.val = 2 * node.val + 2;
                    queue.offer(node.right);
                }
            }
            maximumWidth = Math.max(maximumWidth, max - min + 1);
        }
        return maximumWidth;
    }
}
```

**⚡ Time Complexity:** O(n) | **💾 Auxiliary Space:** O(n)

---

</details>

### Dry Run Example (with Normalized Indices)

Consider the following tree:

<img src="img/maximum_width_indices.png" alt="Maximum Width With Normalized Indices" width="550">

**Trace of `widthOfBinaryTree` Execution:**

- **Level 0 (Node 1):**
  - Queue `q`: `[(Node: 1, index: 0)]`
  - `minIndexAtLevel` = 0
  - Node 1: `curIndex` = `0 - 0 = 0`. `first` = 0, `last` = 0.
    - Adds Left 3: index `(2*0 + 1) = 1`
    - Adds Right 2: index `(2*0 + 2) = 2`
  - `maxWidth` = `max(0, 0 - 0 + 1)` = **1**

- **Level 1 (Nodes 3, 2):**
  - Queue `q`: `[(Node: 3, index: 1), (Node: 2, index: 2)]`
  - `minIndexAtLevel` = 1
  - Node 3: `curIndex` = `1 - 1 = 0`. `first` = 0.
    - Adds Left 5: index `(2*0 + 1) = 1`
  - Node 2: `curIndex` = `2 - 1 = 1`. `last` = 1.
    - Adds Right 9: index `(2*1 + 2) = 4`
  - `maxWidth` = `max(1, 1 - 0 + 1)` = **2**

- **Level 2 (Nodes 5, 9):**
  - Queue `q`: `[(Node: 5, index: 1), (Node: 9, index: 4)]`
  - `minIndexAtLevel` = 1
  - Node 5: `curIndex` = `1 - 1 = 0`. `first` = 0.
    - Adds Left 6: index `(2*0 + 1) = 1`
  - Node 9: `curIndex` = `4 - 1 = 3`. `last` = 3.
    - Adds Left 7: index `(2*3 + 1) = 7`
  - `maxWidth` = `max(2, 3 - 0 + 1)` = **4**

- **Level 3 (Nodes 6, 7):**
  - Queue `q`: `[(Node: 6, index: 1), (Node: 7, index: 7)]`
  - `minIndexAtLevel` = 1
  - Node 6: `curIndex` = `1 - 1 = 0`. `first` = 0.
  - Node 7: `curIndex` = `7 - 1 = 6`. `last` = 6.
  - `maxWidth` = `max(4, 6 - 0 + 1)` = **7**

**Result:** Maximum width is 7.

---

<a id="15-convert-binary-tree-to-doubly-linked-list"></a>
## 15. Convert Binary Tree to Doubly Linked List 🔥

🔗 **Problem:** Converting a binary tree to a doubly linked list (DLL) is done using an inorder traversal. This means that the nodes will appear in the linked list in the same order as they would in an inorder traversal (left => root => right) of the binary tree. **Make it in-place** means do not use another memory to represent the doubly linked list, instead use the existing memory allocated for the tree node. Problem: [GeeksforGeeks - Binary Tree to DLL](https://www.geeksforgeeks.org/problems/binary-tree-to-dll/1) 🔥

<img src="img/bt_to_dll.png" alt="Binary Tree to DLL Conversions" width="550">

<table style="width:100%; text-align:center;">
  <tr>
    <td>
<pre>
      5
     / \
    8   19
        /
       6
DLL: 8 &lt;-&gt; 5 &lt;-&gt; 6 &lt;-&gt; 19
</pre>
    </td>
    <td>
<pre>
      10
     /
    8
   /
  7
DLL: 7 &lt;-&gt; 8 &lt;-&gt; 10
</pre>
    </td>
  </tr>
</table>
    
```java
public class BinaryTree {
    Node root;

    private void createTree() {
        root = new Node(10);
        root.left = new Node(5);
        root.right = new Node(20);
        root.right.left = new Node(30);
        root.right.right = new Node(35);
    }

    public static void main(String[] args) {
        BinaryTree tree = new BinaryTree();
        tree.createTree();
        Node head = tree.bTToDll(tree.root);
        printDll(head);
    }

    private Node bTToDll(Node rt) {
        // 📋 TO-DO: fill in method body
        return null; // Placeholder
    }

    private static void printDll(Node head) {
        if (head == null) {
            return;
        }
        Node curr = head;
        while (curr != null) {
            System.out.print(curr.key + " ");
            curr = curr.right;
        }
    }
}

class Node {
    Node left;
    int key;
    Node right;

    public Node(int key) {
        this.key = key;
    }
}
```

💡 We can use the left reference of the tree as the previous reference of the doubly linked list and the right reference of the tree as the next reference of the doubly linked list.

**📋 Algorithm:**
1. Recursively process the left subtree first (inorder traversal).
2. For the current node, if `prev` is null this is the leftmost node (head of DLL); otherwise link `prev.right` to current and `current.left` to prev.
3. Update `prev` to the current node, then recursively process the right subtree.

**🔍 Dry Run** (tree from `createTree`):

```
      10
     /  \
    5    20
        /  \
       30   35
```

Inorder: **5 → 10 → 30 → 20 → 35**

| Step | Node visited | prev | Action | DLL state |
|:----:|:---:|:---:|:---|:---|
| 1 | 5 | null | `head = node(5)`, `prev = node(5)` | `5` |
| 2 | 10 | node(5) | `node(10).left = 5`, `node(5).right = 10`, `prev = node(10)` | `5 <-> 10` |
| 3 | 30 | node(10) | `node(30).left = 10`, `node(10).right = 30`, `prev = node(30)` | `5 <-> 10 <-> 30` |
| 4 | 20 | node(30) | `node(20).left = 30`, `node(30).right = 20`, `prev = node(20)` | `5 <-> 10 <-> 30 <-> 20` |
| 5 | 35 | node(20) | `node(35).left = 20`, `node(20).right = 35`, `prev = node(35)` | `5 <-> 10 <-> 30 <-> 20 <-> 35` |

`head` is set once (step 1, leftmost node) and returned up the entire call stack unchanged.

**Note: Watch offline video to understand the code.**

```java
Node prev = null; // instance variable

private Node bTToDll(Node root) {
    if (root == null) {
        return root;
    }

    // left part
    Node head = bTToDll(root.left);

    // process current node
    if (prev == null) {
        head = root; // this line will execute only and only for the left-most node in the tree
    } else {
        root.left = prev;
        prev.right = root;
    }
    prev = root;

    // right part
    bTToDll(root.right);

    return head;
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(h)

---

<a id="16-construct-binary-tree-from-inorder-and-preorder"></a>
## 16. Construct Binary Tree From Inorder and Preorder 🔥

🏗️ We can construct a unique Binary Tree from an Inorder and Preorder combination, or an Inorder and Postorder combination. We **cannot** construct a unique general binary tree from just a preorder and postorder combination. For the construction of a unique binary tree, the inorder traversal must be given. Problem: [LeetCode 105. Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/description/) 🔥

<table style="width:100%; text-align:center;">
  <tr>
    <td>
<code>in[] = {20, 10, 30}</code><br/>
<code>pre[] = {10, 20, 30}</code><br/>
<pre>
    10
   /  \
  20  30
</pre>
    </td>
    <td>
<code>in[] = {40, 20, 50, 10, 30, 80, 70, 90}</code><br/>
<code>pre[] = {10, 20, 40, 50, 30, 70, 80, 90}</code>
<pre>
         10
       /    \
     20      30
    /  \       \
  40   50     70
               /  \
             80   90
</pre>
    </td>
  </tr>
</table>

Inorder: left => root => right  
Preorder = root => left => right

💡 We will construct the tree in preorder faction. We will maintain preindex variable and will construct the node by increasing preindex variable.

```java
public class BinaryTree {

    static class Node {
        Node left;
        int key;
        Node right;

        public Node(int key) {
            this.key = key;
        }
    }

    public static void main(String[] args) {
        int in[] = { 40, 20, 50, 10, 30, 80, 70, 90 };
        int pre[] = { 10, 20, 40, 50, 30, 70, 80, 90 };
        BinaryTree tree = new BinaryTree();
        Node root = tree.cTree(in, pre, 0, in.length - 1);

        // Optional: print the inorder traversal to verify
        tree.printInorder(root);
    }

    int preIndex = 0; // Keeps track of the current index in preorder array

    private Node cTree(int[] in, int[] pre, int iStart, int iEnd) {
        // Base case: if there are no elements to construct the subtree
        if (iStart > iEnd) {
            return null;
        }

        // Pick current node from preorder traversal using preIndex and increment preIndex
        Node root = new Node(pre[preIndex++]);

        // Find the index of this node in inorder traversal array
        int inIndex = findIndex(in, iStart, iEnd, root.key);

        // Recursively build the left and right subtrees
        root.left = cTree(in, pre, iStart, inIndex - 1); // Left subtree
        root.right = cTree(in, pre, inIndex + 1, iEnd);  // Right subtree

        return root;
    }

    private int findIndex(int[] arr, int start, int end, int value) {
        for (int i = start; i <= end; i++) {
            if (arr[i] == value) {
                return i;
            }
        }
        return -1; // This should never happen if input arrays are valid
    }

    // Optional: method to print inorder traversal
    private void printInorder(Node node) {
        if (node == null) {
            return;
        }
        printInorder(node.left);
        System.out.print(node.key + " ");
        printInorder(node.right);
    }
}
```

**⚡ Time Complexity:** O(n^2) in the worst case    
**💾 Auxiliary Space:** O(n) due to the recursion stack

⚡ To improve the time complexity of constructing a binary tree from inorder and preorder traversals, we can use a hash map (or hash table) to store the indices of elements in the inorder array. This allows us to quickly look up the index of any element in constant time, reducing the overall time complexity to O(n).

Here's how we can do it:

- Preprocess the Inorder Array: Create a hash map to store the index of each element in the inorder array.
- Modify the Construction Function: Use the hash map to find the index of the current root in constant time.

```java
import java.util.HashMap;
import java.util.Map;

public class BinaryTree {

    static class Node {
        Node left;
        int key;
        Node right;

        public Node(int key) {
            this.key = key;
        }
    }

    private int preIndex = 0; // Keeps track of the current index in preorder array

    public static void main(String[] args) {
        int in[] = { 40, 20, 50, 10, 30, 80, 70, 90 };
        int pre[] = { 10, 20, 40, 50, 30, 70, 80, 90 };

        BinaryTree tree = new BinaryTree();
        Node root = tree.buildTree(in, pre);

        // Optional: print the inorder traversal to verify
        tree.printInorder(root);
    }

    public Node buildTree(int[] in, int[] pre) {
        Map<Integer, Integer> inMap = new HashMap<>();
        for (int i = 0; i < in.length; i++) {
            inMap.put(in[i], i);
        }
        return constructTree(pre, 0, in.length - 1, inMap);
    }

    private Node constructTree(int[] pre, int inStart, int inEnd, Map<Integer, Integer> inMap) {
        if (inStart > inEnd) {
            return null;
        }

        // Pick current node from preorder traversal using preIndex and increment preIndex
        Node root = new Node(pre[preIndex++]);

        // Find the index of this node in inorder traversal using the map
        int inIndex = inMap.get(root.key);

        // Recursively build the left and right subtrees
        root.left = constructTree(pre, inStart, inIndex - 1, inMap); // Left subtree
        root.right = constructTree(pre, inIndex + 1, inEnd, inMap);  // Right subtree

        return root;
    }

    // Optional: method to print inorder traversal
    private void printInorder(Node node) {
        if (node == null) {
            return;
        }
        printInorder(node.left);
        System.out.print(node.key + " ");
        printInorder(node.right);
    }
}
```

**⚡ Time Complexity:** O(n) in the worst case    
**💾 Auxiliary Space:** O(n) due to the recursion stack

<details>
<summary><b>💡 Insight: Why keep <code>inStart</code>/<code>inEnd</code> if the map gives O(1) lookup?</b></summary>

Common interview probe on the optimized (map) version: *"The HashMap already finds the root's inorder index in O(1) — so why still pass `inStart`/`inEnd`?"*

In the **map version**, the bounds are **no longer used for searching**:
- `inMap.get(root.key)` is a **global** lookup — it ignores the window entirely.
- The `in[]` array itself is **never read** inside `constructTree` — it's only needed in `buildTree` to *build* the map, so it isn't even passed down. The recursion runs purely on `inMap`, `pre`, and the two bounds.

So `inStart`/`inEnd` have exactly **one job left: structural bookkeeping & termination.**

| Role | Linear (`findIndex`) version | Map version |
|---|---|---|
| Bound the search for the root's index | ✅ needed | ❌️ obsolete (map is global O(1)) |
| Base case `inStart > inEnd` → empty subtree → `return null` | ✅ | ✅ **only remaining purpose** |
| Partition window into left `[inStart, inIndex-1]` / right `[inIndex+1, inEnd]` | ✅ | ✅ |

**Why removing them breaks the algorithm:** `preIndex` always marches forward and `inMap.get` always returns *some* valid index — so nothing else can ever signal *"this child is null, stop recursing."* The shrinking window (one element removed per level) plus `inStart > inEnd` is the **only** thing encoding subtree boundaries and guaranteeing termination.

**Mental model:**
- `pre[preIndex++]` → *who is the next root?*
- `inMap.get(root.key)` → *where does it split?*
- `inStart` / `inEnd` → *does this subtree even exist, and where does it end?*

The map optimized away the **search** use of the window — not its **termination/partition** use.

---

</details>
<br/>

**🔗 Related Problem:** [LeetCode 106 — Construct Binary Tree from Inorder and Postorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal/description/) 🔥

Same divide-and-conquer + inorder-map template as LC 105, with exactly **two twists**:

1. The root comes from the **end** of postorder (`post[postIndex--]`) — Postorder = left ⇒ right ⇒ **root**.
2. Consuming postorder back-to-front means the **right subtree must be built before the left** (mirror of LC 105's left-then-right order).

```java
class Solution {
    private int postIndex = 0;

    public TreeNode buildTree(int[] inorder, int[] postorder) {
        Map<Integer, Integer> map = new HashMap<>();
        for (int i = 0; i < inorder.length; i++) {
            map.put(inorder[i], i);
        }
        postIndex = postorder.length - 1;
        return buildTree(postorder, map, 0, inorder.length - 1);
    }

    private TreeNode buildTree(int[] post, Map<Integer, Integer> map, int start, int end) {
        if (end < start) return null;

        TreeNode node = new TreeNode(post[postIndex--]);
        int fidx = map.get(node.val);

        node.right = buildTree(post, map, fidx + 1, end); // right FIRST — postorder is consumed from the end
        node.left  = buildTree(post, map, start, fidx - 1);

        return node;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(n) due to the map + recursion stack

---

<a id="17-tree-traversal-in-spiral-form"></a>
## 17. Tree Traversal in Spiral Form — LC 103 🔥🔥

🌀 **Problem Statement:** Given the `root` of a binary tree, return the zigzag level order traversal of its nodes' values. (i.e., from left to right, then right to left for the next level and alternate between). Problem: [LeetCode 103 — Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/description/) 🔥🔥

Root => Level-1 Right to left => Level-2 Left to Right => Level-3 right to left => Level-4 left to right => and so on.

**Input:**
<img src="img/spiral_traversal.png" alt="Zigzag level order — tree with each level's read direction; output 1 3 2 4 5 6 7 10 9 8" width="550">

**Output:** 1 3 2 4 5 6 7 10 9 8

**Input:**
    
    
            10
           /  \
         20    30
               /  \
             40   50
            /  \    \
          60   70   80

**Output:** 10 30 20 40 50 80 70 60

💡 **Solution: Using a Queue (BFS)**

We can use a single sequence (Queue) and a boolean flag `zigzag`. At each level, we process all nodes. If `zigzag` is true, we insert the nodes' values at the beginning of the level's list (`levelResult.add(0, current.val)`). Otherwise, we append them normally to the end of the list. After each level, we simply flip the `zigzag` flag.

**📋 Algorithm:**
1. Use BFS with a queue and a boolean `zigzag` flag (initially false).
2. For each level, process all nodes: if `zigzag` is true, prepend values to the level list; otherwise append normally. Enqueue children.
3. After each level, flip the `zigzag` flag and add the level list to the result.

```java
class Solution {
    public List<List<Integer>> zigzagLevelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        if (root == null)
            return result;
        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.offer(root);
        boolean zigzag = false;

        while (!queue.isEmpty()) {
            int count = queue.size();
            LinkedList<Integer> levelResult = new LinkedList<>();
            for (int i = 0; i < count; i++) {
                TreeNode current = queue.poll();
                if (zigzag) {
                    levelResult.addFirst(current.val); // O(1) — updates head pointer
                } else {
                    levelResult.addLast(current.val);  // O(1) — updates tail pointer
                }

                if (current.left != null) {
                    queue.offer(current.left);
                }
                if (current.right != null) {
                    queue.offer(current.right);
                }
            }
            zigzag = !zigzag;
            result.add(levelResult); // LinkedList implements List — no conversion needed
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(n) - We visit every node exactly once.    
**💾 Auxiliary Space:** O(n) - For the queue to store nodes at each level.

💡 `LinkedList` is used here (not `ArrayDeque`) because the return type is `List<List<Integer>>` — `LinkedList` implements `List` directly so no conversion is needed. See full trade-off analysis: [ArrayList vs LinkedList vs ArrayDeque](#8-level-order-traversal-line-by-line).

---

<a id="18-diameter-of-a-binary-tree"></a>
## 18. Diameter of a Binary Tree — LC 543 🔥🔥

📏 **Problem Statement:** The diameter of a binary tree is the length of the longest path between any two nodes in the tree. This path may or may not pass through the root. Problem Link: [LeetCode 543 — Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/description/) 🔥🔥

**Input:**

<img src="img/tree_diameter.png" alt="Tree Diameter Example" width="550">

In this example, the diameter is the length of the longest path between any two nodes. The longest path goes through nodes 7, 4, 2, 1, 3, 6, and 8. The diameter would be 6 edges.

**Input:**
    
    
           10
          /  \
         20   30
             /  \
            40  50
            /
           60

**Output:** 4 (path 20, 10, 30, 40, 60 → 5 nodes = 4 edges)

**Input:** null  
**Output:** 0

**Input:** 10  
**Output:** 0 (single node → no edges)
    
    
            10
           /  \
         20    60
        /  \
       30   80
      / \    \
     40  50   90
     /         \
    60          18

Output: 6 (path 60, 40, 30, 20, 80, 90, 18 → 7 nodes = 6 edges)
    
    
```java
public class BinaryTree {
    Node root;

    public static void main(String[] args) {
        BinaryTree tree = new BinaryTree();
        tree.root = new Node(10);
        tree.root.left = new Node(20);
        tree.root.right = new Node(60);
        tree.root.left.left = new Node(30);
        tree.root.left.right = new Node(80);
        tree.root.left.left.left = new Node(40);
        tree.root.left.left.right = new Node(50);
        tree.root.left.left.left.left = new Node(60);
        tree.root.left.right.right = new Node(90);
        tree.root.left.right.right.right = new Node(18);

        System.out.println(tree.diameter(tree.root));
    }

    private int diameter(Node node) {
        // 📋 TO-DO: fill in method body
        return 0; // Placeholder
    }
}

class Node {
    Node left;
    int key;
    Node right;

    public Node(int key) {
        this.key = key;
    }
}
```

💡 Idea: Find the following value for every node and return the maximum:- `max(lh + rh)` where lh is left height, rh is right height (heights measured as node counts, so `lh + rh` is the **number of edges** on the longest path through that node — matching the LeetCode 543 definition).

💡 Naive Solution: O(n^2)

**📋 Algorithm:**
1. For the current node, compute `leftHeight + rightHeight` (edges) as the diameter passing through it.
2. Recursively compute the diameter of the left and right subtrees.
3. Return the maximum of all three values.

```java
private int diameter(Node node) {
    if (node == null) {
        return 0;
    }

    int d1 = height(node.left) + height(node.right); // edges through this node
    int d2 = diameter(node.left);
    int d3 = diameter(node.right);

    return Math.max(d1, Math.max(d2, d3));
}

private int height(Node node) {
    if (node == null) {
        return 0;
    }

    return 1 + Math.max(height(node.left), height(node.right));
}
```

⚡ Better O(n): Precompute the height of every node and store it in a map, then we can get the height in O(1) time. Therefore the time complexity will be O(n) time and Auxiliary space O(n).

⚡ **Efficient Solution O(n)** without Overhead of Map
The height() function returns height but sets the res variable to have diameter.

**📋 Algorithm:**
1. Recursively compute the height of left and right subtrees in a single traversal.
2. At each node, update the global result with `leftHeight + rightHeight` (edges — diameter through this node).
3. Return the height (`1 + max(leftHeight, rightHeight)`) while the result variable tracks the maximum diameter seen.

```java
int res = 0;

private int height(Node node) {
    if (node == null) {
        return 0;
    }

    int lh = height(node.left);
    int rh = height(node.right);

    // calculate diameter (edges through this node)
    res = Math.max(res, rh + lh);

    return 1 + Math.max(lh, rh);
}

private int diameter(Node node) {
    height(node);
    return res;
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(h) from recursion stack.

---

<a id="19-lowest-common-ancestor-lca-of-binary-tree"></a>
## 19. Lowest Common Ancestor (LCA) of Binary Tree 🔥🔥

🔗 **Problem Statement:** Given a binary tree, find the lowest common ancestor (LCA) of two given nodes in the tree. The lowest common ancestor is defined between two nodes p and q as the lowest node in T that has both p and q as descendants (where we allow a node to be a descendant of itself). Problem: [LeetCode 236 — Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/description/) 🔥🔥

**① Base cases, then recurse into both subtrees:**

```mermaid
flowchart TD
    A[Start: root, n1, n2] --> B{root == null?}
    B -->|Yes| C[Return null]
    B -->|No| D{root == n1 OR root == n2?}
    D -->|Yes| E[Return root]
    D -->|No| F[lca1 = lca root.left, n1, n2]
    F --> G[lca2 = lca root.right, n1, n2]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef decision fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,D decision
    class E success
    class C danger
    class F,G neutral
```

**② Combine the two results — the split point is the answer:**

```mermaid
flowchart TD
    G[lca2 = lca root.right, n1, n2] --> H{lca1 != null AND lca2 != null?}
    H -->|Yes| I[Return root]
    H -->|No| J{lca1 != null?}
    J -->|Yes| K[Return lca1]
    J -->|No| L[Return lca2]

    classDef decision fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class H,J decision
    class I,K,L success
```

> `G` is the same node in both diagrams. The insight in ②: if **both** subtrees returned something, `root` is where the two paths diverge, so `root` *is* the LCA. If only one did, pass that result upward unchanged.

**Input:**
    
    
            10
           /  \
         20    30
              /  \
             40   50
            /     / \
           60    70 80

n1 = 60  
n2 = 70  
**Output:** 30

More examples in the same tree:  
LCA(20, 80) = 10  
LCA(80, 30) = 30  
LCA(70, 80) = 50

It is also useful to find the distance between two nodes.
    
    
```java
class TreeNode {
    int val;
    TreeNode left, right;

    TreeNode(int val) {
        this.val = val;
    }
}

public class BinaryTree {
    public static void main(String[] args) {
        TreeNode root = new TreeNode(10);

        root.left = new TreeNode(50);
        root.right = new TreeNode(60);

        root.left.left = new TreeNode(70);
        root.left.right = new TreeNode(20);

        root.left.left.left = new TreeNode(40);

        root.left.right.left = new TreeNode(90);
        root.left.right.right = new TreeNode(80);

        root.left.right.left.left = new TreeNode(30);

        TreeNode lca = lca(root, 30, 80);
        System.out.println(lca != null ? lca.val : "null");
    }

    private static TreeNode lca(TreeNode root, int n1, int n2) {
        // 📋 TO-DO: fill in method body
        return null; // Placeholder
    }
}
```

<img src="img/lowest_common_ancestor.png" alt="Lowest Common Ancestor Example" width="550">

    
           10
          /  \
        50    60
       / \     
      70  20
     /    / \
    40   90 80
         /
        30

💡 **Naive Solution**

Build two path arrays. Path1 array has nodes from root to node1, and Path2 array has nodes from root to node2.

n1 = 30, n2 = 80
path1[ ] = {10, 50, 20, 90, 30}
path2[ ] = {10, 50, 20, 80}
LCA = 20

**📋 Algorithm:**
1. Find the path from root to n1 and root to n2, storing each path in a list.
2. Compare the two paths element by element from the root.
3. The last common node before the paths diverge is the LCA.

```java
private static TreeNode lca(TreeNode root, int n1, int n2) {
    ArrayList<TreeNode> path1 = new ArrayList<>();
    ArrayList<TreeNode> path2 = new ArrayList<>();

    if (!findPath(root, path1, n1) || !findPath(root, path2, n2)) {
        return null;
    }

    // Walk forward while nodes match; LCA is the last common node.
    // (A simple "first divergence" loop fails when one node is an
    //  ancestor of the other — then one path is a prefix of the other
    //  and they never diverge.)
    int i = 0;
    while (i < path1.size() && i < path2.size()
            && path1.get(i) == path2.get(i)) {
        i++;
    }

    return path1.get(i - 1);
}

private static boolean findPath(TreeNode root, ArrayList<TreeNode> path, int n) {
    if (root == null) {
        return false;
    }

    path.add(root);

    if (root.val == n) {
        return true;
    }

    if (findPath(root.left, path, n) || findPath(root.right, path, n)) {
        return true;
    }

    path.remove(path.size() - 1);
    return false;
}
```

**⚡ Time Complexity:** Θ(n) for findPath for path1 + Θ(n) for findPath for path2 + O(n) traversing of list = Θ(n)    
**💾 Auxiliary Space:** O(n)

⚡ **Efficient Solution**

  1. Requires one traversal and Θ(h) extra space for the recursive traversal.
  2. Assumes that both n1 and n2 exist in the tree. It does not give correct result when only one (n1 or n2) exists.

Idea: We do normal recursive traversal. We have the following cases for every node.

  1. If it is same as n1 or n2, return the node.
  2. If one of its subtrees contain n1 and other contains n2.
  3. If one of its subtrees contain both n1 and n2.
  4. If none of its subtrees contain any of n1 and n2.

**📋 Algorithm:**
1. If the current node is null or matches n1/n2, return the current node.
2. Recursively search for n1 and n2 in the left and right subtrees.
3. If both subtrees return non-null, the current node is the LCA; otherwise return whichever subtree gave a non-null result.

```java
private static TreeNode lca(TreeNode root, int n1, int n2) {
    // Base: empty subtree contains neither target.
    if (root == null) {
        return null;
    }

    // Case 1: current node is itself n1 or n2 -> report it upward.
    // (If the other target is in this node's subtree, this node is the LCA;
    //  if not, the ancestor that sees both sides will decide.)
    if (root.val == n1 || root.val == n2) {
        return root;
    }

    TreeNode lca1 = lca(root.left, n1, n2);
    TreeNode lca2 = lca(root.right, n1, n2);

    // Case 2: targets split across the two subtrees -> this node is the LCA.
    if (lca1 != null && lca2 != null) {
        return root;
    }

    // Case 3: both targets sit in one subtree -> that side already returned
    //         their LCA; just bubble it up.
    // Case 4: neither subtree has a target -> both are null, propagate null.
    return lca1 != null ? lca1 : lca2;
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** Θ(n)

---

<a id="20-tree-as-graph-burn-and-distance-problems"></a>
## 20. Tree-as-Graph: Burn & Distance Problems 🔥🔥

A cluster of high-frequency FAANG tree problems share one trick: **a binary tree becomes an undirected graph the moment you can travel to a node's parent.** Fire, infection, and "distance K" all spread in *three* directions from a node — `left`, `right`, **and `parent`** — not just downward.

```mermaid
graph TD
    T["Target node"]
    P["parent"]
    L["left child"]
    R["right child"]
    T -->|"spreads up"| P
    T -->|"spreads down"| L
    T -->|"spreads down"| R

    classDef target fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neigh fill:#7C3AED,stroke:#7C3AED,color:#fff
    class T target
    class P,L,R neigh
```

**Two reusable solution tools for this whole family:**

| Tool | How it works | Reach for it when |
|---|---|---|
| **Parent-map + BFS** | DFS once to record each node's parent, then BFS outward treating the tree as a graph | Default — easy to explain, generalises to every problem below |
| **Single-pass dual-return recursion** | One DFS that returns subtree height *and* sets distance-to-target while unwinding | Interviewer bans extra maps or wants `O(h)` space — same idea as Diameter (§18) |

**Problems in this section:**

| Sub-section | Problem | Asks for | Platform |
|---|---|---|---|
| §20.a | All Nodes at Distance K | the *set* of nodes at *exactly* distance `k` | LC 863 |
| §20.b | Burn / Infect a Binary Tree | min time to burn the *whole* tree from a target | GFG Burning Tree ≡ LC 2385 |

> 💡 Do §20.a (distance-K) first — it builds the **parent-map + BFS engine** this whole family runs on. §20.b (burn) reuses that exact engine and just drops the "stop at level `k`" rule, letting the fire run until the whole tree is consumed (the answer is the farthest distance — a single number).

> 📺 **Video — Striver's Tree Series:** [L30 — Nodes at Distance K](https://www.youtube.com/watch?v=i9ORlEy6EsI) (§20.a) → [L31 — Minimum time to Burn the Tree](https://www.youtube.com/watch?v=2r5wLmQfD6g) (§20.b). Watch in this order — L30 introduces the parent-map BFS, L31 reuses it.

---

<a id="20a-all-nodes-at-distance-k-from-target"></a>
## 20.a. All Nodes at Distance K From Target Node 🔥🔥

🔥 **Problem:** Given the `root` of a binary tree, a `target` node, and an integer `k`, return the values of **all nodes that are at distance `k`** from the target node. The answer can be returned in any order. Problem: [LeetCode 863 — All Nodes Distance K in Binary Tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/) 🔥🔥

> 💡 **This is the base of the family.** The core obstacle: a tree edge only points *downward* (parent → child), but distance spreads in **all** directions. The moment you can also walk **upward** to a parent, the tree becomes an undirected graph and a plain BFS reaches every node in increasing-distance order. The `buildParents` helper introduced here is reused unchanged by **Burn (§20.b)**.

**Key idea — treat the tree as a graph:**
- A tree edge only points parent → child. To travel *upward*, first build a `child → parent` map.
- Then a plain BFS from `target` expands to `left`, `right`, and `parent` — reaching every node in increasing distance order. Stop once `k` levels are processed.

### Approach 1 — Parent-map + BFS · `O(n)` time, `O(n)` space ⭐

> 🎯 **Lead with this in an interview** (the version Striver teaches in L30). It maps directly onto "distance spreads in every direction" = an undirected graph, carries almost no bug risk, and generalises to Burn (§20.b), multi-source spread, and nearest-leaf with tiny tweaks.

**📋 Algorithm:**
1. DFS once to record every node's parent in a `Map<TreeNode, TreeNode>`.
2. BFS from `target`; a `visited` set prevents walking back along an edge already crossed.
3. Expand level by level — after `k` levels, every node still in the queue is exactly distance `k` away.

```java
public List<Integer> distanceK(TreeNode root, TreeNode target, int k) {
    Map<TreeNode, TreeNode> parent = new HashMap<>();
    buildParents(root, null, parent);

    Queue<TreeNode> queue = new ArrayDeque<>();
    Set<TreeNode> visited = new HashSet<>();
    queue.offer(target);
    visited.add(target);

    int dist = 0;
    while (!queue.isEmpty()) {
        if (dist == k) {                       // whole queue is now at distance k
            List<Integer> res = new ArrayList<>();
            for (TreeNode node : queue) res.add(node.val);
            return res;
        }
        int size = queue.size();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            for (TreeNode next : new TreeNode[]{node.left, node.right, parent.get(node)}) {
                if (next != null && visited.add(next)) {   // add() returns false if already seen
                    queue.offer(next);
                }
            }
        }
        dist++;
    }
    return new ArrayList<>();                   // k larger than tree's reach
}

private void buildParents(TreeNode node, TreeNode par, Map<TreeNode, TreeNode> parent) {
    if (node == null) return;
    parent.put(node, par);
    buildParents(node.left, node, parent);
    buildParents(node.right, node, parent);
}
```

**Complexity:** Time `O(n)` — one pass to map parents, one BFS visiting each node at most once. Space `O(n)` for the parent map, visited set, and queue.

> 🧠 **Bottom line:** open with **parent-map + BFS** (Approach 1) — canonical, matches the "spreads outward" wording, hardest to get wrong. Bank the `O(h)` recursion (Approach 2, hidden below) as the space optimisation. The `buildParents` helper carries straight into **Burn (§20.b)**.

<details>
<summary><b>⏭️ Approach 2 — O(h) single-pass recursion + interview strategy (skipped for now — click to expand)</b></summary>

#### Approach 2 — Single recursion, no parent map · `O(n)` time, `O(h)` space

> 💬 **The space-optimal answer** — same trick as Burn's Approach 2 (§20.b) and Diameter (§18): one DFS returns the distance from the current node *down* to the target, and at each ancestor we collect nodes `k` away in the *opposite* direction. No parent map, so space drops to `O(h)`.

**📋 Algorithm:**
1. `dfs(node)` returns the distance from `node` down to `target` if the target is in its subtree, else `−1`.
2. When the target is found, collect nodes exactly `k` below it (`collectDown`).
3. At each **ancestor** at distance `d` from the target: if `d == k` the ancestor itself qualifies; otherwise collect nodes `k − d` levels down the *opposite* subtree.

```java
private List<Integer> res;

public List<Integer> distanceK(TreeNode root, TreeNode target, int k) {
    res = new ArrayList<>();
    dfs(root, target, k);
    return res;
}

// distance from `node` down to target, or -1 if target is not in node's subtree
private int dfs(TreeNode node, TreeNode target, int k) {
    if (node == null) return -1;

    if (node == target) {
        collectDown(node, 0, k);          // nodes k below the target
        return 0;                         // target is distance 0 from itself
    }

    int ld = dfs(node.left, target, k);
    if (ld != -1) {
        int d = ld + 1;                   // distance from THIS node to target
        if (d == k) res.add(node.val);
        else collectDown(node.right, d + 1, k);   // go down the OPPOSITE subtree
        return d;
    }

    int rd = dfs(node.right, target, k);
    if (rd != -1) {
        int d = rd + 1;
        if (d == k) res.add(node.val);
        else collectDown(node.left, d + 1, k);
        return d;
    }

    return -1;
}

// collect nodes whose distance from the original target equals k;
// `dist` = distance already travelled from the target to `node`
private void collectDown(TreeNode node, int dist, int k) {
    if (node == null) return;
    if (dist == k) { res.add(node.val); return; }
    collectDown(node.left,  dist + 1, k);
    collectDown(node.right, dist + 1, k);
}
```

**Complexity:** Time `O(n)` — each node is visited a constant number of times. Space `O(h)` recursion stack (no parent map). Trickier to get right than BFS — mention it as the space optimisation, code it only if the interviewer pushes on `O(n)` space.

#### 🎯 Interview strategy — code Approach 1, *talk* Approach 2

> **Striver's L30 video teaches only Approach 1 (BFS) — and that's deliberate. v1 *is* the interview answer; don't try to look clever by leading with the recursion.**

**Why code v1, not v2:**
- **v1 demonstrates the exact insight being graded** — "a tree becomes an undirected graph once you can walk to the parent." That click is the whole point of LC 863; BFS shows it cleanly.
- **v1 is near-impossible to get wrong** — parent map + level-BFS + visited set, three mechanical pieces.
- **v2 is bug-prone under pressure** — the dual-return DFS (return distance-to-target, collect the *opposite* subtree at each ancestor, off-by-one on `d + 1`) compiles, looks right, and silently fails the ancestor case. Debugging it live is *negative* signal.
- **What v2 optimises (O(n) → O(h) space) is rarely what this problem grades on.** That's why the video skips it.

**The exact play:**
1. **Code Approach 1 fully**, then dry-run it on one example.
2. **Then say one sentence** (do *not* code it):
   > *"This uses O(n) space for the parent map. There's a single-pass recursion that drops it to O(h) — the DFS returns the distance down to the target, and at each ancestor I collect the opposite subtree at the remaining distance. Happy to code it if space is the constraint."*
3. **Only write v2 if the interviewer explicitly pushes** on O(n) space.

That one sentence is the real edge: it banks the optimisation insight (most candidates don't know the O(h) version exists) **without** taking on v2's bug risk. **Know Approach 2 well enough to talk about it; default to shipping Approach 1.**

---

</details>
<br/>

---

<a id="20b-burn-infect-a-binary-tree"></a>
## 20.b. Burn / Infect a Binary Tree 🔥🔥

🔥 **Problem:** A fire starts at a given **target node** of a binary tree. Every second the fire spreads to all adjacent nodes — parent, left child, and right child. Return the time (in seconds) to burn the **entire** tree; return `-1` if the target value is not present. Problem: [GeeksforGeeks — Burning Tree](https://www.geeksforgeeks.org/problems/burning-tree/1) · identical to [LeetCode 2385 — Amount of Time for Binary Tree to Be Infected](https://leetcode.com/problems/amount-of-time-for-binary-tree-to-be-infected/) (LC 2385) 🔥🔥

> 🔁 **GFG "Burning Tree" and LC 2385 are the same problem.** "Burn" vs "infect" is only wording — both ask how long the spread takes to reach every node, and the answer is always the **distance from the target to the farthest node**. (LC 2385's `start` is guaranteed to exist, so its variant never returns `-1`.)

Constraints:

- The tree is a binary tree.
- The fire starts from a given target node (leaf or internal).
- The time to burn an edge is 1 second.

**Input:**

<img src="img/burning_tree.png" alt="Burning Tree Example" width="400">

Leaf = 50  
**Output:** 4

Explanation: The following nodes are burned during:

- Minute 0: Node 50
- Minute 1: Nodes 20
- Minute 2: Node 40 and 10
- Minute 3: Node 30
- Minute 4: Nodes 60  
It takes 4 minutes for the whole tree to be burned so we return 4.

    
    
          10
          /
         20
         /
        30
        / \
      40   50

**Input:**
    
    
          10
          /
         20
         /
        30
        / \
      40   50

leaf = 50  
**Output:** 3

**Input:**
    
    
        10
       /
      20

leaf = 50  
**Output:** -1
    
    
        10
         \
         20
        /  \
       5   30
          /  \
         50   40
               \
               60
                 \
                 70

**Input:**
    
    
        10
         \
         20
        /  \
       5   30
          /  \
         50   40
               \
               60
                 \
                 70

Leaf = 50  
**Output:** 4

💡 - **In this problem, we actually have to find out the farthest node from the given leaf.**
- **The farthest node must be reachable through one of the ancestors (50, 30, 20, and 10)**

Distance through 50 = 0  
Distance through 30 = 4  
Distance through 20 = 3  
Distance through 10 = 3

### Approach 1 — Parent-map + BFS · `O(n)` time, `O(n)` space ⭐

> 🎯 **Lead with this in an interview.** It maps directly onto the problem statement ("spreads to adjacent nodes" = an undirected graph), carries almost no bug risk, and every natural follow-up — distance-K (§20.a), multiple fire sources, nearest leaf — is a small tweak on it.

Treat the tree as a graph: a `child → parent` map supplies the missing upward edges. Then BFS outward from the target and count the levels until the queue drains.

**📋 Algorithm:**
1. One DFS to record each node's parent in a `Map<TreeNode, TreeNode>` — plus a `value → node` map, since the target arrives as a *value*.
2. BFS from the target node; a `visited` set blocks walking back across an edge already crossed.
3. Count completed BFS levels — the last level reached is the burn time. If the target value isn't in the tree, return `-1`.

```java
public int amountOfTime(TreeNode root, int start) {
    Map<TreeNode, TreeNode> parent = new HashMap<>();
    Map<Integer, TreeNode> byValue = new HashMap<>();
    buildParents(root, null, parent);
    indexByValue(root, byValue);

    TreeNode src = byValue.get(start);
    if (src == null) return -1;                // target value not present in the tree

    Queue<TreeNode> queue = new ArrayDeque<>();
    Set<TreeNode> visited = new HashSet<>();
    queue.offer(src);
    visited.add(src);

    int minutes = -1;                          // first level processed is minute 0
    while (!queue.isEmpty()) {
        int size = queue.size();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            for (TreeNode next : new TreeNode[]{node.left, node.right, parent.get(node)}) {
                if (next != null && visited.add(next)) {
                    queue.offer(next);
                }
            }
        }
        minutes++;
    }
    return minutes;
}

private void buildParents(TreeNode node, TreeNode par, Map<TreeNode, TreeNode> parent) {
    if (node == null) return;
    parent.put(node, par);
    buildParents(node.left, node, parent);
    buildParents(node.right, node, parent);
}

private void indexByValue(TreeNode node, Map<Integer, TreeNode> byValue) {
    if (node == null) return;
    byValue.put(node.val, node);
    indexByValue(node.left, byValue);
    indexByValue(node.right, byValue);
}
```

**🔍 Dry run** — Approach 1 traced on the example tree above, with `start = 50`:

```text
        10
         \
         20
        /  \
       5   30
          /  \
         50   40
               \
               60
                 \
                 70
```

`buildParents` walks the tree once to record the `child → parent` map; `indexByValue` locates `src` = the node holding `50`:

| Node | 10 | 20 | 5 | 30 | 50 | 40 | 60 | 70 |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Parent | — | 10 | 20 | 20 | 30 | 30 | 40 | 60 |

BFS from `50` — `minutes` starts at `-1`; each iteration drains one whole level, then `minutes++`:

| Iter | Level dequeued | Newly reached (enqueued) | Queue after | `minutes` |
|:--:|:--|:--|:--|:--:|
| 1 | `50` | `30` (its parent) | `[30]` | `0` |
| 2 | `30` | `40`, `20` — `50` already visited | `[40, 20]` | `1` |
| 3 | `40`, `20` | `60` from `40`; `5`, `10` from `20` | `[60, 5, 10]` | `2` |
| 4 | `60`, `5`, `10` | `70` from `60`; `5` & `10` reach nothing new | `[70]` | `3` |
| 5 | `70` | — (parent `60` already visited) | `[]` | `4` |

Queue empty → loop exits → **return `minutes = 4`** ✓ — matches the expected output.

> 💡 The source burning costs no time, so `minutes` starts at `-1`: processing `50`'s own level lands it at `0`. Each later level is one more second — the fire reaches the farthest node (`70`) at second **4**.

### Approach 2 — Single-pass dual-return recursion · `O(n)` time, `O(h)` space

> 💬 **Don't open with this — but don't hide it either.** Once the BFS solution works, volunteer: *"BFS costs `O(n)` space for the parent map; there's an `O(h)` single-pass recursion if space is tight — happy to code it."* That banks the optimisation insight without burning interview minutes on a trickier, bug-prone solution unless the interviewer wants it. Both approaches are `O(n)` **time** — the only difference is space.

We borrow the idea from [Diameter of a Binary Tree (§18)](#18-diameter-of-a-binary-tree) — a single DFS that returns one value while accumulating another in a shared field. `burnTree()` does two jobs at once:

- **Returns** the height of the current subtree.
- **Sets** `dist` (an out-parameter) to the distance from the current node down to the target — or leaves it `-1` if the target is not in this subtree.

**① `burnTree()` — the two base cases (null node, and the target itself):**

```mermaid
flowchart TD
    A["burnTree(node, target, dist)"] --> B{"node == null?"}
    B -->|Yes| C["return 0"]
    B -->|No| D{"node.val == target?"}
    D -->|Yes| E["dist = 0 · recurse both children<br/>res = max(res, deeper child height)<br/>return subtree height"]
    D -->|No| F["Not the target — go to ②"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef decision fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,D decision
    class E success
    class C danger
    class F neutral
```

**② `burnTree()` — the ancestor case: fire climbs up, then down the opposite subtree:**

```mermaid
flowchart TD
    F["lh = recurse left<br/>rh = recurse right"] --> G{"target found<br/>in a subtree?"}
    G -->|in left| H["dist = ldist + 1<br/>res = max(res, rh + dist)"]
    G -->|in right| I["dist = rdist + 1<br/>res = max(res, lh + dist)"]
    G -->|no| J["return max(lh, rh) + 1"]
    H --> J
    I --> J

    classDef decision fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class G decision
    class H,I success
    class F,J neutral
```

> Both halves are the *same* recursive call: ① is what happens at the null node and at the target node, ② is what happens at every ancestor. Every path ends at `J` — the height returned to the caller.

**📋 Algorithm:**
1. Recurse through the tree. When the **target is found**, also recurse into *its own children* — the fire burns downward through the target's subtree too — and record that depth in `res`.
2. At each **ancestor** of the target, the fire travels up from the target to the ancestor, then down the *opposite* subtree. Update `res` with `distance + opposite-subtree-height`.
3. The maximum `res` across all of these is the burn time. If the target was never found, return `-1`.

```java
class TreeNode {
    int val;
    TreeNode left, right;

    TreeNode(int val) {
        this.val = val;
        this.left = this.right = null;
    }
}

class Distance {
    int val;                    // initialise to -1: "target not found in this subtree"

    Distance(int d) {
        val = d;
    }
}

public class BinaryTree {
    private int res = 0;        // shared across recursive calls

    private int burnTree(TreeNode root, int target, Distance dist) {
        if (root == null) {
            return 0;
        }
        if (root.val == target) {
            dist.val = 0;
            // fire ALSO spreads down through the target's own subtree
            Distance dummy = new Distance(-1);
            int lh = burnTree(root.left, target, dummy);
            int rh = burnTree(root.right, target, dummy);
            res = Math.max(res, Math.max(lh, rh));   // edges down to deepest descendant
            return Math.max(lh, rh) + 1;
        }

        Distance ldist = new Distance(-1);
        Distance rdist = new Distance(-1);
        int lh = burnTree(root.left, target, ldist);
        int rh = burnTree(root.right, target, rdist);

        if (ldist.val != -1) {                       // target is in the left subtree
            dist.val = ldist.val + 1;
            res = Math.max(res, rh + dist.val);
        } else if (rdist.val != -1) {                // target is in the right subtree
            dist.val = rdist.val + 1;
            res = Math.max(res, lh + dist.val);
        }
        return Math.max(lh, rh) + 1;
    }

    private int burnTreeFromTarget(TreeNode root, int target) {
        res = 0;                                     // reset — safe to call repeatedly
        Distance dist = new Distance(-1);
        burnTree(root, target, dist);
        return dist.val == -1 ? -1 : res;            // -1 ⇒ target not in the tree
    }

    public static void main(String[] args) {
        TreeNode root = new TreeNode(10);
        root.right = new TreeNode(20);
        root.right.left = new TreeNode(5);
        root.right.right = new TreeNode(30);
        root.right.right.left = new TreeNode(50);
        root.right.right.right = new TreeNode(40);
        root.right.right.right.right = new TreeNode(60);
        root.right.right.right.right.right = new TreeNode(70);

        BinaryTree tree = new BinaryTree();
        System.out.println(tree.burnTreeFromTarget(root, 50));   // 4
    }
}
```

> 🧠 **Bottom line for interviews:** open with **BFS (Approach 1)** — it's the canonical solution, matches the problem's wording, and reaches *correct* fastest. Name-drop the `O(h)` recursion as the space optimisation; code it only if asked. The `buildParents` helper is the **same one §20.a introduced** — learn it once, reuse it.

---

<a id="21-count-nodes-in-a-complete-binary-tree"></a>
## 21. Count Nodes in a Complete Binary Tree ⚡

📊 **Problem Statement:** Given a complete binary tree, count the number of nodes present in the tree.

A complete binary tree is a type of binary tree in which every level, except possibly the last, is completely filled, and all nodes are as far left as possible. Problem: [LeetCode 222 — Count Complete Tree Nodes](https://leetcode.com/problems/count-complete-tree-nodes/description/) ⚡

```mermaid
flowchart TD
    A[Start: root] --> B{root == null?}
    B -->|Yes| C[Return 0]
    B -->|No| D[Calculate left height]
    D --> E[Calculate right height]
    E --> F{lh == rh?}
    F -->|Yes| G["Perfect tree: Return 2^h - 1"]
    F -->|No| H[Return 1 + countNode left + countNode right]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef decision fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,F decision
    class G,H success
    class C danger
    class D,E neutral
```

**Input:**
    
    
        1
       / \
      2   3
     / \  /
    4  5 6

root = [1,2,3,4,5,6]  
**Output:** 6

**Input:**
    
    
        1
       /  \
      2    3
     / \   / \
    4  5   6  7

root = [1,2,3,4,5,6,7]  
**Output:** 7
    
    
```java
class TreeNode {
    int val;
    TreeNode left, right;

    TreeNode(int val) {
        this.val = val;
    }
}

public class BinaryTree {
    public static void main(String[] args) {
        TreeNode root = new TreeNode(1);

        // Level 1
        root.left = new TreeNode(2);
        root.right = new TreeNode(3);

        // Level 2
        root.left.left = new TreeNode(4);
        root.left.right = new TreeNode(5);
        root.right.left = new TreeNode(6);
        root.right.right = new TreeNode(7);

        BinaryTree tree = new BinaryTree();
        System.out.println(tree.countNode(root));
    }

    private int countNode(TreeNode root) {
        // 📋 TO-DO: fill in method body
        return 0; // Placeholder
    }
}
```

💡 **Naive Solution O(n)**
    
    
```java
private int countNode(TreeNode root) {
    if (root == null) {
        return 0;
    }
    return 1 + countNode(root.left) + countNode(root.right);
}
```

This solution works for every binary tree whether it is a complete Binary Tree or not.  
**⚡ Time Complexity:** Θ(n)    
**💾 Auxiliary Space:** O(n)

⚡ **Efficient Solution O(log n * log n)**

**📋 Algorithm:**
1. Compute the height of the leftmost and rightmost paths from the current node.
2. If both heights are equal, the subtree is a perfect binary tree -- return `2^h - 1` directly.
3. Otherwise, recursively count nodes in the left and right subtrees and return `1 + left + right`.

```java
private int countNode(TreeNode root) {
    int lh = 0, rh = 0;

    // Calculate height of leftmost node
    for (TreeNode curr = root; curr != null; curr = curr.left) {
        lh++;
    }

    // Calculate height of rightmost node
    for (TreeNode curr = root; curr != null; curr = curr.right) {
        rh++;
    }

    if (lh == rh) {
        // The tree is a perfect binary tree
        return (int) (Math.pow(2, lh) - 1);
    }

    // Recursively count nodes in left and right subtrees
    // same as naive solution
    return 1 + countNode(root.left) + countNode(root.right);
}
```

In the worst case, the overall time complexity is 𝑂((log⁡ 𝑛)^2) for a complete binary tree, as the height h of a complete binary tree is log 𝑛.

<details>
<summary><b>🤔 Doubt: Where does <code>2^h − 1</code> come from in <code>if (lh == rh) return 2^lh − 1</code>?</b></summary>

Two parts: **why the formula holds**, and **why `lh == rh` lets you use it**.

**Part 1 — a perfect binary tree with `h` levels has exactly `2^h − 1` nodes.**

Every level of a perfect tree is completely full, and each level has double the nodes of the one above:

```text
Level 0:   1 node    = 2^0
Level 1:   2 nodes   = 2^1
Level 2:   4 nodes   = 2^2
...
Level h−1: 2^(h−1) nodes
```

Total = `2^0 + 2^1 + … + 2^(h−1)` — a geometric series. Closed form:

```text
S     =  1 + 2 + 4 + … + 2^(h−1)
2S    =      2 + 4 + … + 2^(h−1) + 2^h
2S−S  =  2^h − 1        →  S = 2^h − 1
```

Sanity check: 3 full levels = 1 + 2 + 4 = 7 = 2³ − 1. Another way to see it: adding *one more* node would start level `h`, and that node would be node number `2^h` — so everything before it totals `2^h − 1`.

**Part 2 — why `lh == rh` proves the subtree is perfect.**

The code walks two paths counting **nodes** (that's why `h` here is a node count, not edges):

```java
for (TreeNode curr = root; curr != null; curr = curr.left)  lh++;  // leftmost path
for (TreeNode curr = root; curr != null; curr = curr.right) rh++;  // rightmost path
```

In a **complete** tree the last level fills left-to-right, so the leftmost path is always the *longest* possible and the rightmost path the *shortest*:

- `lh == rh` → deepest-left and deepest-right leaves are at the same depth → the last level is completely full → the subtree is **perfect** → count it in O(1) with `2^lh − 1`, no traversal.
- `lh > rh` → last level is partially filled → recurse on both children.

💡 The efficiency insight: the ragged edge of the last level cuts through only **one** child, so the *other* child is always a perfect subtree and terminates in O(1). One O(1) exit at every level of recursion is what collapses Θ(n) down to O((log n)²).

---

</details>
<br/>

---

<a id="22-serialize-and-deserialize-a-binary-tree"></a>
## 22. Serialize and Deserialize a Binary Tree 🔥🔥

💾 Serialization is the process of converting a binary tree into a format that can be easily stored or transmitted, and deserialization is the process of converting this format back into the original binary tree structure. Problem: [LeetCode 297 — Serialize and Deserialize Binary Tree 🔴](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/). [Solution](https://www.youtube.com/watch?v=-YbXySKJsX8).

**① Serialize — tree → string (level-order BFS, `'n'` marks a null child):**

```mermaid
flowchart TD
    B[Use Queue for BFS] --> C[For each node]
    C --> D{node == null?}
    D -->|Yes| E["Append 'n'"]
    D -->|No| F[Append node.val]
    F --> G[Enqueue children]
    E --> G
    G --> H{More nodes?}
    H -->|Yes| C
    H -->|No| I[Return string]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef decision fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class B,C secondary
    class D,H decision
    class I success
    class E,F,G neutral
```

**② Deserialize — string → tree (same BFS order, rebuild parents then children):**

```mermaid
flowchart TD
    K[Split string] --> L[Create root from first value]
    L --> M[Use Queue for BFS]
    M --> N[For each parent]
    N --> O[Create left child]
    O --> P[Create right child]
    P --> Q{More values?}
    Q -->|Yes| N
    Q -->|No| R[Return root]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef decision fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class K,L,M,N,O,P secondary
    class Q decision
    class R success
```

> The two directions are mirror images: both walk the tree in **level order** with a queue, so the string's position order is exactly the order deserialize consumes it in.

Requirements:

- Serialize: Implement a method to serialize a binary tree into a string.
- Deserialize: Implement a method to deserialize the string back into the original binary tree.

    
    
        1
       / \
      2   3
         / \
        4   5

Serialized Output: [1, 2, 3, null, null, 4, 5]

**📤 Serialization Steps**

  1. Initialize:
   - Use an empty string for the serialized output.
   - Use a Queue for level-order traversal.
  2. Process Nodes:
   - Add the root to the queue.
   - While the queue is not empty:
     - Dequeue a node.
     - Add its value to the string (use null for missing nodes).
     - Enqueue its children.

**📥 Deserialization Steps**

  1. Initialize:
   - Use a Queue for level-order construction.
   - Split the serialized string by commas to get node values.
  2. Start with the Root:
   - Create the root node from the first value.
   - Add the root to the queue.
  3. Process Nodes:
   - While the queue is not empty, do the following for each node:
     - Dequeue a node.
     - Use the next values for its left and right children.
     - If a value is not null, create the child node and enqueue it.
     - If a value is null, set the child reference to null.

    
    
```java
import java.util.*;

class TreeNode {
    int val;
    TreeNode left, right;

    TreeNode(int val) {
        this.val = val;
    }
}

public class Codec {

    // Encodes a tree to a single string.
    public String serialize(TreeNode root) {
        // If the root is null, return an empty string.
        if (root == null) {
            return "";
        }

        // Use a queue to perform level-order traversal (BFS).
        Queue<TreeNode> q = new ArrayDeque<>();
        q.offer(root);
        StringBuilder sb = new StringBuilder();

        while (!q.isEmpty()) {
            // Process nodes level by level.
            TreeNode node = q.poll();
            if (node == null) {
                sb.append("n "); // Append "n" for null nodes.
            } else {
                sb.append(node.val).append(" "); // Append node value.
                q.offer(node.left); // Add left child to the queue.
                q.offer(node.right); // Add right child to the queue.
            }
        }
        return sb.toString().trim(); // Remove trailing space.
    }

    // Decodes your encoded data to tree.
    public TreeNode deserialize(String data) {
        // If the data is empty or null, return null.
        if (data.isBlank()) {
            return null;
        }

        // Split the data string into an array of values.
        String[] values = data.split(" ");
        // Create the root node with the first value.
        TreeNode root = new TreeNode(Integer.parseInt(values[0]));
        // Use a queue to help construct the tree.
        Queue<TreeNode> q = new ArrayDeque<>();
        q.add(root);
        int i = 1; // Index for iterating over the values array.

        while (!q.isEmpty()) {
            // Get the current node from the queue.
            TreeNode parent = q.poll();

            // Check if there is a left child.
            if (!values[i].equals("n")) {
                TreeNode left = new TreeNode(Integer.parseInt(values[i]));
                parent.left = left; // Assign left child to parent.
                q.offer(left); // Add left child to the queue.
            }
            i++;

            // Check if there is a right child.
            if (i < values.length && !values[i].equals("n")) {
                TreeNode right = new TreeNode(Integer.parseInt(values[i]));
                parent.right = right; // Assign right child to parent.
                q.offer(right); // Add right child to the queue.
            }
            i++;
        }

        return root;
    }

    public static void main(String[] args) {
        Codec codec = new Codec();

        // Example tree
        TreeNode root = new TreeNode(1);
        root.left = new TreeNode(2);
        root.right = new TreeNode(3);
        root.right.left = new TreeNode(4);
        root.right.right = new TreeNode(5);

        // Serialize the tree
        String serialized = codec.serialize(root);
        System.out.println("Serialized Output: " + serialized);

        // Deserialize the string back to tree
        TreeNode deserializedRoot = codec.deserialize(serialized);
        System.out.println("Deserialized Root Value: " + deserializedRoot.val);

        // Additional test to verify the entire tree
        System.out.println(codec.serialize(deserializedRoot)); // Should match the original serialization
    }
}
```

**⚡ Time Complexity:** O(n) — `serialize` and `deserialize` each visit every node exactly once.    
**💾 Auxiliary Space:** O(n) — the BFS queue holds up to a full level (Θ(w)), and the serialized string grows to O(n).

---

<a id="23-binary-tree-maximum-path-sum"></a>
## 23. Binary Tree Maximum Path Sum 🔥🔥

🔝 **Problem Statement:** Given the root of a binary tree, return the maximum path sum of any non-empty path. A path is a sequence of nodes where each pair of adjacent nodes has an edge; a single node is a valid path. Problem: [LeetCode 124 — Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/)

**Input:**
```
  1
 / \
2   3
```
**Output:** 6 (path: 2 → 1 → 3)

**Input:**
```
    -10
    /  \
   9   20
       / \
      15   7
```
**Output:** 42 (path: 15 → 20 → 7)

**Input:** root = [-3] → **Output:** -3 (single node; negatives allowed)

💡 **Key insight — dual return:** This problem requires separating two values at every node:
- **Local return** (to parent): the max gain this node contributes upward = `node.val + max(0, left, right)`. Discard a subtree if it contributes negatively.
- **Global update**: the best path *through* this node using both children = `node.val + max(0, left) + max(0, right)`. Update the global `maxSum` here.

This dual-return trick (local propagation vs global accumulation) is the same pattern used in Diameter (§18) and Burn Tree (§20).

**📋 Algorithm:**
1. Recursively compute the max gain from left and right subtrees, clamping negatives to 0.
2. At each node, update the global result with `node.val + left_gain + right_gain`.
3. Return to parent `node.val + max(left_gain, right_gain)` — a path can only go one direction upward.

```java
class Solution {
    private int maxSum = Integer.MIN_VALUE;

    public int maxPathSum(TreeNode root) {
        maxGain(root);
        return maxSum;
    }

    private int maxGain(TreeNode node) {
        if (node == null) return 0;

        // Clamp negative subtrees to 0 (don't include them)
        int left = Math.max(0, maxGain(node.left));
        int right = Math.max(0, maxGain(node.right));

        // Global update: path through this node using both subtrees
        maxSum = Math.max(maxSum, node.val + left + right);

        // Return to parent: can only extend one side
        return node.val + Math.max(left, right);
    }
}
```

**⚡ Time Complexity:** O(n) — single post-order traversal
**💾 Auxiliary Space:** O(h) — recursion stack

<details>
<summary><b>💡 Insight: Why clamp negative gains to 0?</b></summary>

A negative subtree gain reduces the path sum, so it is better to start a fresh path at the current node. `Math.max(0, maxGain(child))` means: "If this subtree hurts me, I ignore it."

**Edge case — all-negative tree:**
```
  -1
  / \
-2  -3
```
- `left = max(0, -2) = 0`, `right = max(0, -3) = 0`
- `maxSum = max(INT_MIN, -1 + 0 + 0) = -1` ✅

Without clamping the answer would be -6 ❌️. The single-element path is always valid, which is why we initialize `maxSum = Integer.MIN_VALUE` (not 0).

---

</details>
<br/>

---

<a id="24-invert-binary-tree"></a>
## 24. Invert Binary Tree 🔥🔥

🔄 **Problem Statement:** Given the root of a binary tree, invert the tree and return its root. Problem: [LeetCode 226 — Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/)

**Input:**
```
    4
   / \
  2   7
 / \ / \
1  3 6  9
```
**Output:**
```
    4
   / \
  7   2
 / \ / \
9  6 3  1
```

💡 **Insight:** At every node, swap left and right children recursively. This is a pure post-order traversal — invert left subtree, invert right subtree, then swap.

**📋 Algorithm:**
1. Base case: if node is null, return null.
2. Recursively invert the left subtree.
3. Recursively invert the right subtree.
4. Swap `node.left` and `node.right`.
5. Return node.

```java
class Solution {
    public TreeNode invertTree(TreeNode root) {
        if (root == null) return null;

        TreeNode left = invertTree(root.left);
        TreeNode right = invertTree(root.right);

        root.left = right;
        root.right = left;

        return root;
    }
}
```

**⚡ Time Complexity:** O(n) — every node visited once
**💾 Auxiliary Space:** O(h) — recursion stack depth

💡 **Interview follow-up — iterative BFS version:**

```java
class Solution {
    public TreeNode invertTree(TreeNode root) {
        if (root == null) return null;
        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.offer(root);
        while (!queue.isEmpty()) {
            TreeNode node = queue.poll();
            TreeNode temp = node.left;
            node.left = node.right;
            node.right = temp;
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        return root;
    }
}
```

**⚡ Time Complexity:** O(n) | **💾 Auxiliary Space:** O(w) — max queue width

---

<a id="25-iterative-inorder-and-preorder-traversal"></a>
## 25. Iterative Inorder and Preorder Traversal 🔥

🔄 Inorder Traversal => left, root, right  
Preorder Traversal => root, left, right

> 🔗 **Problems:** [LeetCode 94 — Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/) · [LeetCode 144 — Binary Tree Preorder Traversal](https://leetcode.com/problems/binary-tree-preorder-traversal/) — both have the *"recursive is trivial, now do it iteratively"* follow-up.
>
> 💡 **Why iterative inorder matters most:** it's the engine behind [LC 173 — BST Iterator](https://leetcode.com/problems/binary-search-tree-iterator/) (the walk is *paused* between `next()` calls — impossible with recursion) and the early-exit solution to [LC 230 — Kth Smallest in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) (stop after `k` pops). Iterative *preorder* is a quick skim; iterative *postorder* is rarely asked.

**① Iterative _inorder_ — dive left, then pop:**

```mermaid
graph TD
    A[Iterative Traversal] --> B[Inorder: Stack-based]

    B --> D[Push all left nodes]
    D --> E[Pop and process]
    E --> F[Move to right]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef detail fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B secondary
    class D,E,F detail
```

**② Iterative _preorder_ — process on pop, push right before left:**

```mermaid
graph TD
    A[Iterative Traversal] --> C[Preorder: Stack-based]

    C --> G[Push root]
    G --> H[Pop and process]
    H --> I[Push right, then left]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef detail fill:#059669,stroke:#059669,color:#fff

    class A primary
    class C secondary
    class G,H,I detail
```

> Same stack, two different moments of "process": inorder processes **after** exhausting the left spine, preorder processes **immediately on pop** — which is why preorder must push right first so left comes off next.
    
    
```java
public class BinaryTree {
    TreeNode root;

    public static void main(String[] args) {
        BinaryTree bt = new BinaryTree();
        bt.root = new TreeNode(10);
        bt.root.left = new TreeNode(20);
        bt.root.right = new TreeNode(30);
        bt.root.right.left = new TreeNode(40);
        bt.root.right.right = new TreeNode(50);

        // bt.preorder(bt.root);
        System.out.println();

        // bt.inorder(bt.root);
        System.out.println();
    }
}

class TreeNode {
    TreeNode left;
    int key;
    TreeNode right;

    public TreeNode(int key) {
        this.key = key;
    }
}
```

---

### Iterative Inorder Traversal

📋 To perform an iterative inorder traversal of a binary tree, you can use a stack to simulate the recursive call stack used in a traditional inorder traversal. Here's how you can implement it in your `BinaryTree` class:

  1. **Stack Initialization** : Use a stack to keep track of nodes.
  2. **Traversal** :
   - Push the current node and all its left descendants to the stack.
   - When you reach a node with no left child, pop from the stack, process the node (print its key), and move to its right subtree.
  3. **While Loop** : Continue this process until all nodes are processed (i.e., until both the stack is empty and the current node is `null`).

**① Iterative inorder — setup and the loop guard:**

```mermaid
flowchart TD
    A[Start: root] --> B{root == null?}
    B -->|Yes| C[Return]
    B -->|No| D[Initialize Stack]
    D --> E[curr = root]
    E --> F{"curr != null OR<br/>stack not empty?"}

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef decision fill:#D97706,stroke:#D97706,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,F decision
    class C danger
    class D,E neutral
```

**② Iterative inorder — the loop body: descend left, then pop-and-print:**

```mermaid
flowchart TD
    F{"curr != null OR<br/>stack not empty?"} -->|Yes| G{curr != null?}
    G -->|Yes| H[Push curr to stack]
    H --> I[curr = curr.left]
    I --> F
    G -->|No| J[Pop from stack]
    J --> K[Print curr.key]
    K --> L[curr = curr.right]
    L --> F
    F -->|No| M[End]

    classDef decision fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class F,G decision
    class M success
    class H,I,J,K,L neutral
```

> `F` is the same loop-guard node in both diagrams — ① is what runs once before the loop, ② is what repeats until the stack empties **and** `curr` is null.

This approach ensures that the inorder traversal is performed iteratively, correctly visiting nodes in the left-root-right order without using recursion.
    
    
```java
private void inorder(TreeNode node) {
    if (node == null) {
        return;
    }

    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode curr = node;

    while (curr != null || !stack.isEmpty()) {
        // Reach the leftmost node of the current node
        while (curr != null) {
            stack.push(curr);
            curr = curr.left;
        }

        // Current must be null at this point
        curr = stack.pop();
        System.out.print(curr.key + " ");

        // Visit the right subtree
        curr = curr.right;
    }
}
```

This program push each node to the stack exactly once and pop each node exactly once therefore the time complexity is Θ(n). Axillary space: O(h) where h is the height of the binary tree.

---

### Iterative Preorder Traversal

📋 To perform an iterative preorder traversal of a binary tree, you can use a stack to simulate the recursive call stack used in a traditional preorder traversal. Here's a step-by-step approach to achieving this:

Steps for Iterative Preorder Traversal:-

  1. **Initialize the Stack** :
   - Create a stack and push the root node onto the stack.
  2. **Traverse the Tree** :
   - While the stack is not empty:
     - Pop the node from the top of the stack.
     - Process the node (print its key or store its value).
     - Push the right child of the node onto the stack (if it exists).
     - Push the left child of the node onto the stack (if it exists).

**① Iterative preorder — setup and the loop guard:**

```mermaid
flowchart TD
    A[Start: root] --> B{root == null?}
    B -->|Yes| C[Return]
    B -->|No| D[Initialize Stack]
    D --> E[Push root]
    E --> F{Stack not empty?}

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef decision fill:#D97706,stroke:#D97706,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,F decision
    class C danger
    class D,E neutral
```

**② Iterative preorder — the loop body: pop, print, push right then left:**

```mermaid
flowchart TD
    F{Stack not empty?} -->|Yes| G[Pop node]
    G --> H[Print node.key]
    H --> I{node.right != null?}
    I -->|Yes| J[Push node.right]
    I -->|No| K{node.left != null?}
    J --> K
    K -->|Yes| L[Push node.left]
    K -->|No| F
    L --> F
    F -->|No| M[End]

    classDef decision fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class F,I,K decision
    class M success
    class G,H,J,L neutral
```

> `F` is the same loop-guard node in both diagrams. The right child is pushed **before** the left so the left child is on top of the stack and gets popped next — that's what produces root → left → right order.

Key Points:

- In preorder traversal, the order is: **Root, Left, Right**.
- By pushing the right child first, you ensure that the left child is processed first because of the stack’s LIFO (Last In, First Out) property.

We can notice that it is very similar to level order traversal. In level order traversal we were using Queue and pushing left element first but here we are using Stack and pushing right element first.
    
    
```java
private void preorder(TreeNode node) {
    if (node == null) {
        return;
    }

    Deque<TreeNode> s = new ArrayDeque<>();
    s.push(node);

    while (!s.isEmpty()) {
        TreeNode curr = s.pop();
        System.out.print(curr.key + " ");

        // Push right child first so that left is processed first
        if (curr.right != null) {
            s.push(curr.right);
        }
        if (curr.left != null) {
            s.push(curr.left);
        }
    }
}
```

- Time Complexity ( O( n ) ): Each node is pushed and popped from the stack once, resulting in a linear time complexity relative to the number of nodes.
- Space Complexity ( O( n ) ): The stack space depends on the height of the tree. In the worst-case scenario, this can be ( O( n ) ) if the tree is completely unbalanced. In the best-case scenario for a balanced tree, this would be ( O( log n ) ).

⚡ **Space Optimized Solution**

It will have the same time complexity O(n) but auxiliary space O(h).

  1. **Initialize the Stack** :
   - Create a stack and push the root node onto the stack.
   - Current as root
  2. **Traverse the Tree** :
   - While the stack is not empty:
     - While the current is not null
       - Process the node (print its key or store its value).
       - Push the right child of the node onto the stack (if it exists).
       - Make current = current.left
     - Pop the node from the top of the stack and assign it to the current.

    
    
```java
private void preorder(TreeNode node) {
    if (node == null) {
        return;
    }

    Deque<TreeNode> s = new ArrayDeque<>();
    s.push(node);
    TreeNode curr = node;

    while (!s.isEmpty()) {
        while (curr != null) {
            System.out.print(curr.key + " ");
            if (curr.right != null) {
                s.push(curr.right);
            }
            curr = curr.left;
        }
        curr = s.pop();
    }
}
```

<details>
<summary><b>💡 Insight: Morris Traversal — O(1) space inorder (no stack, no recursion)</b></summary>

Both iterative versions above still need **O(h) auxiliary space** for the stack. **Morris Traversal** does inorder in **O(1) auxiliary space** by temporarily *threading* the tree: it borrows the unused `right` pointer of each subtree's inorder predecessor to remember where to return.

**Idea — at every node with a left child:**
1. Find the **inorder predecessor** = rightmost node of the left subtree.
2. If that predecessor's `right` is `null` → set it to the current node (create a thread) and move left.
3. If it already points back to the current node → the left subtree is done: remove the thread (restore the tree), visit the current node, move right.

```java
private void morrisInorder(TreeNode root) {
    TreeNode curr = root;
    while (curr != null) {
        if (curr.left == null) {
            System.out.print(curr.key + " ");        // visit
            curr = curr.right;
        } else {
            // inorder predecessor: rightmost node of the left subtree
            TreeNode pred = curr.left;
            while (pred.right != null && pred.right != curr) {
                pred = pred.right;
            }
            if (pred.right == null) {
                pred.right = curr;                   // create thread, go left
                curr = curr.left;
            } else {
                pred.right = null;                   // remove thread (restore tree)
                System.out.print(curr.key + " ");    // visit
                curr = curr.right;
            }
        }
    }
}
```

**⚡ Time Complexity:** O(n) — every edge is walked at most 3 times (still linear).    
**💾 Auxiliary Space:** O(1) — no stack, no recursion; only the threads, which are removed before the traversal ends.

**🎯 Interview angle:** This is the answer to *"can you do inorder traversal without recursion **and** without a stack?"* Always state the trade-off: Morris **temporarily mutates the tree** (the threading), so it is not thread-safe and unacceptable if the tree is shared or traversed concurrently — though it fully restores the tree by the time it finishes.

---

</details>
<br/>

---

<a id="26-same-tree--subtree-of-another-tree"></a>
## 26. Same Tree & Subtree of Another Tree 🔥

### 26a. Same Tree (LC 100)

✅ **Problem Statement:** Given the roots of two binary trees `p` and `q`, check if they are the same or not. Two trees are the same if they are structurally identical and all nodes have the same value. Problem: [LeetCode 100 — Same Tree](https://leetcode.com/problems/same-tree/)

**Input:** p = [1,2,3], q = [1,2,3] → **Output:** true
**Input:** p = [1,2], q = [1,null,2] → **Output:** false (structural mismatch)

**📋 Algorithm:**
1. If both nodes are null, return true.
2. If one is null and the other is not, return false (structural mismatch).
3. Return true only if current values match AND both subtrees are identical.

```java
class Solution {
    public boolean isSameTree(TreeNode p, TreeNode q) {
        if (p == null && q == null) return true;
        if (p == null || q == null) return false;
        return p.val == q.val
            && isSameTree(p.left, q.left)
            && isSameTree(p.right, q.right);
    }
}
```

**⚡ Time Complexity:** O(min(m, n)) — stops at first mismatch
**💾 Auxiliary Space:** O(min(h1, h2)) — recursion stack

---

### 26b. Subtree of Another Tree (LC 572)

🌳 **Problem Statement:** Given the roots of two binary trees `root` and `subRoot`, return true if there is a subtree of `root` with the same structure and node values as `subRoot`. Problem: [LeetCode 572 — Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/)

**Input:** root = [3,4,5,1,2], subRoot = [4,1,2] → **Output:** true
**Input:** root = [3,4,5,1,2,null,null,null,null,0], subRoot = [4,1,2] → **Output:** false

💡 **Insight:** LC 572 is LC 100 applied at every node of the main tree. At each node of `root`, check whether the subtree rooted there equals `subRoot` using `isSameTree`.

**📋 Algorithm:**
1. Base case: if `root` is null, `subRoot` cannot match — return false.
2. If `isSameTree(root, subRoot)` is true, return true immediately.
3. Recursively check `root.left` and `root.right`.

```java
class Solution {
    public boolean isSubtree(TreeNode root, TreeNode subRoot) {
        if (root == null) return false;
        if (isSameTree(root, subRoot)) return true;
        return isSubtree(root.left, subRoot)
            || isSubtree(root.right, subRoot);
    }

    private boolean isSameTree(TreeNode p, TreeNode q) {
        if (p == null && q == null) return true;
        if (p == null || q == null) return false;
        return p.val == q.val
            && isSameTree(p.left, q.left)
            && isSameTree(p.right, q.right);
    }
}
```

**⚡ Time Complexity:** O(m × n) — m nodes in root, n nodes in subRoot
**💾 Auxiliary Space:** O(h) — recursion stack depth of root

---

<a id="27-count-good-nodes-in-binary-tree"></a>
## 27. Count Good Nodes in Binary Tree 🔥

✅ **Problem Statement:** Given a binary tree root, a node X is **good** if on the path from root to X there are no nodes with a value greater than X.val. Return the number of good nodes. Problem: [LeetCode 1448 — Count Good Nodes in Binary Tree](https://leetcode.com/problems/count-good-nodes-in-binary-tree/)

**Input:**
```
    3
   / \
  1   4
 /   / \
3   1   5
```
**Output:** 4 (nodes with values 3, 3, 4, 5 are good)

**Input:** root = [3,3,null,4,2] → **Output:** 3

💡 **Pattern — pass state downward:** Pre-order DFS carrying `maxSoFar` (the maximum value seen on the root-to-current path). A node is good if `node.val >= maxSoFar`. Contrast with Diameter/Max Path Sum (§18/§23) which accumulate results upward (post-order).

**📋 Algorithm:**
1. Traverse pre-order, passing the running maximum from root to each node.
2. At each node, if `node.val >= maxSoFar`, increment the count (it is good).
3. Update `maxSoFar` and recurse into both children.

```java
class Solution {
    public int goodNodes(TreeNode root) {
        return dfs(root, Integer.MIN_VALUE);
    }

    private int dfs(TreeNode node, int maxSoFar) {
        if (node == null) return 0;

        int count = node.val >= maxSoFar ? 1 : 0;
        int newMax = Math.max(maxSoFar, node.val);

        count += dfs(node.left, newMax);
        count += dfs(node.right, newMax);

        return count;
    }
}
```

**⚡ Time Complexity:** O(n) — single pre-order traversal
**💾 Auxiliary Space:** O(h) — recursion stack

---

<a id="28-quick-reference--all-practice-problems"></a>
## 28. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode** and **GeeksforGeeks** problem referenced in this document, organized by topic.

### 🟡 Basic Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | LC 104 | 🟢 Easy | [§5 Height of Binary Tree](#5-height-of-binary-tree) | 🔥🔥 Very High |
| 2 | [K distance from root](https://www.geeksforgeeks.org/problems/k-distance-from-root/1) | GFG | 🟢 Easy | [§6 Print Nodes at Distance K](#6-print-nodes-at-distance-k) | ⚡ Medium |
| 3 | [Level order traversal](https://www.geeksforgeeks.org/problems/level-order-traversal/1) | GFG | 🟢 Easy | [§7 Level Order Traversal or BFS](#7-level-order-traversal-or-breadth-first-search-bfs) | 🔥🔥 Very High |
| 4 | [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | LC 102 | 🟡 Medium | [§8 Level Order Traversal Line by Line](#8-level-order-traversal-line-by-line) | 🔥🔥 Very High |
| 5 | [Find Largest Value in Each Tree Row](https://leetcode.com/problems/find-largest-value-in-each-tree-row/) | LC 515 | 🟡 Medium | [§8 Level Order Traversal Line by Line](#8-level-order-traversal-line-by-line) | ⚡ Medium |
| 6 | [Average of Levels in Binary Tree](https://leetcode.com/problems/average-of-levels-in-binary-tree/) | LC 637 | 🟢 Easy | [§8 Level Order Traversal Line by Line](#8-level-order-traversal-line-by-line) | ⚡ Medium |
| 7 | [Binary Tree Level Order Traversal II](https://leetcode.com/problems/binary-tree-level-order-traversal-ii/) | LC 107 | 🟡 Medium | [§8 Level Order Traversal Line by Line](#8-level-order-traversal-line-by-line) | ⚡ Medium |
| 8 | [Size of Binary Tree](https://www.geeksforgeeks.org/problems/size-of-binary-tree/1) | GFG | 🟢 Easy | [§9 Size of a Binary Tree](#9-size-of-a-binary-tree) | 💤 Low |
| 9 | [Max and min element in Binary Tree](https://www.geeksforgeeks.org/problems/max-and-min-element-in-binary-tree/1) | GFG | 🟢 Easy | [§10 Maximum in Binary Tree](#10-maximum-in-binary-tree) | 💤 Low |
| 10 | [Left View of Binary Tree](https://www.geeksforgeeks.org/problems/left-view-of-binary-tree/1) | GFG | 🟢 Easy | [§11 Print Left View of Binary Tree](#11-print-left-view-of-binary-tree) | 🔥 High |
| 11 | [Right View of Binary Tree](https://www.geeksforgeeks.org/problems/right-view-of-binary-tree/1) | GFG | 🟢 Easy | [§11 Print Left View of Binary Tree](#11-print-left-view-of-binary-tree) | 🔥 High |
| 12 | [Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/description/) | LC 199 | 🟡 Medium | [§11 Print Left View of Binary Tree](#11-print-left-view-of-binary-tree) | 🔥🔥 Very High |
| 13 | [Root Equals Sum of Children](https://leetcode.com/problems/root-equals-sum-of-children/) | LC 2236 | 🟢 Easy | [§12 Children Sum Property](#12-children-sum-property) | 💤 Low |
| 14 | [Balanced Binary Tree](https://leetcode.com/problems/balanced-binary-tree/description/) | LC 110 | 🟢 Easy | [§13 Check for Balanced Tree](#13-check-for-balanced-tree) | 🔥 High |
| 15 | [Maximum Width of Binary Tree](https://leetcode.com/problems/maximum-width-of-binary-tree/description/) | LC 662 | 🟡 Medium | [§14 Maximum Width of Binary Tree](#14-maximum-width-of-binary-tree) | ⚡ Medium |

### 🔴 Advanced Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 16 | [Binary Tree to DLL](https://www.geeksforgeeks.org/problems/binary-tree-to-dll/1) | GFG | 🔴 Hard | [§15 Convert Binary Tree to Doubly Linked List](#15-convert-binary-tree-to-doubly-linked-list) | 🔥 High |
| 17 | [Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/description/) | LC 105 | 🟡 Medium | [§16 Construct Binary Tree From Inorder/Preorder](#16-construct-binary-tree-from-inorder-and-preorder) | 🔥 High |
| 17.a | [Construct Binary Tree from Inorder and Postorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal/description/) | LC 106 | 🟡 Medium | [§16 Construct Binary Tree From Inorder/Preorder](#16-construct-binary-tree-from-inorder-and-preorder) | 🔥 High |
| 18 | [Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/description/) | LC 103 | 🟡 Medium | [§17 Tree Traversal in Spiral Form](#17-tree-traversal-in-spiral-form) | 🔥🔥 Very High |
| 19 | [Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/description/) | LC 543 | 🟢 Easy | [§18 Diameter of a Binary Tree](#18-diameter-of-a-binary-tree) | 🔥🔥 Very High |
| 20 | [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/description/) | LC 236 | 🟡 Medium | [§19 Lowest Common Ancestor (LCA) of Binary Tree](#19-lowest-common-ancestor-lca-of-binary-tree) | 🔥🔥 Very High |
| 21 | [Burning Tree](https://www.geeksforgeeks.org/problems/burning-tree/1) | GFG | 🔴 Hard | [§20.b Burn / Infect a Binary Tree](#20b-burn-infect-a-binary-tree) | 🔥🔥 Very High |
| 21.a | [Amount of Time for Binary Tree to Be Infected](https://leetcode.com/problems/amount-of-time-for-binary-tree-to-be-infected/) | LC 2385 | 🟡 Medium | [§20.b Burn / Infect a Binary Tree](#20b-burn-infect-a-binary-tree) | 🔥🔥 Very High |
| 22 | [All Nodes Distance K in Binary Tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/) | LC 863 | 🟡 Medium | [§20.a All Nodes at Distance K From Target Node](#20a-all-nodes-at-distance-k-from-target) | 🔥🔥 Very High |
| 23 | [Count Complete Tree Nodes](https://leetcode.com/problems/count-complete-tree-nodes/description/) | LC 222 | 🟢 Easy | [§21 Count Nodes in a Complete Binary Tree](#21-count-nodes-in-a-complete-binary-tree) | ⚡ Medium |
| 24 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) | LC 297 | 🔴 Hard | [§22 Serialize and Deserialize a Binary Tree](#22-serialize-and-deserialize-a-binary-tree) | 🔥🔥 Very High |
| 25 | [Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/) | LC 94 | 🟢 Easy | [§25 Iterative Inorder and Preorder Traversal](#25-iterative-inorder-and-preorder-traversal) | 🔥 High |
| 26 | [Binary Tree Preorder Traversal](https://leetcode.com/problems/binary-tree-preorder-traversal/) | LC 144 | 🟢 Easy | [§25 Iterative Inorder and Preorder Traversal](#25-iterative-inorder-and-preorder-traversal) | 🔥 High |
| 27 | [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | LC 226 | 🟢 Easy | [§24 Invert Binary Tree](#24-invert-binary-tree) | 🔥🔥 Very High |
| 28 | [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | LC 124 | 🔴 Hard | [§23 Binary Tree Maximum Path Sum](#23-binary-tree-maximum-path-sum) | 🔥🔥 Very High |
| 29 | [Same Tree](https://leetcode.com/problems/same-tree/) | LC 100 | 🟢 Easy | [§26 Same Tree & Subtree of Another Tree](#26-same-tree--subtree-of-another-tree) | 🔥 High |
| 30 | [Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/) | LC 572 | 🟢 Easy | [§26 Same Tree & Subtree of Another Tree](#26-same-tree--subtree-of-another-tree) | 🔥 High |
| 31 | [Count Good Nodes in Binary Tree](https://leetcode.com/problems/count-good-nodes-in-binary-tree/) | LC 1448 | 🟡 Medium | [§27 Count Good Nodes](#27-count-good-nodes-in-binary-tree) | 🔥 High |

### 📊 Difficulty Distribution

```text
🟢 Easy / Basic  : 17 problems  ██████████████░░░░░░░░░░░░░  (52%)
🟡 Medium        : 12 problems  ██████████░░░░░░░░░░░░░░░░░  (36%)
🔴 Hard          :  4 problems  ███░░░░░░░░░░░░░░░░░░░░░░░░  (12%)
─────────────────────────────
📌 Total         : 33 problems
🔗 LeetCode      : 25 problems
🔗 GeeksforGeeks :  8 problems
```

> 💡 **Tip:** Start with 🟢 Easy problems to build fundamentals, then progress to 🟡 Medium. The 🔴 Hard problems are frequently asked in **FAANG** interviews.

---

<a id="29-section-coverage-tracker"></a>