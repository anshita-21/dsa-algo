# Tree Patterns 🔥🔥

> **Source:** [LeetCode Discuss — Tree Question Pattern 2021 Placement](https://leetcode.com/discuss/study-guide/1337373/tree-question-pattern-2021-placement)  
> **Priority:** 🔥🔥 VH — every Tier-1 interview loop has at least one tree problem  
> **Cross-ref:** `dsa-algo/13_Tree.md`, `dsa-algo/15_Binary_Search_Tree.md`

---

## Table of Contents

1. [The Tree Thinking Framework](#1-the-tree-thinking-framework)
2. [Pattern 1 — Tree Traversals](#2-pattern-1--tree-traversals)
3. [Pattern 2 — Path Problems](#3-pattern-2--path-problems)
4. [Pattern 3 — Tree Construction](#4-pattern-3--tree-construction)
5. [Pattern 4 — Lowest Common Ancestor (LCA)](#5-pattern-4--lowest-common-ancestor-lca)
6. [Pattern 5 — BST Operations](#6-pattern-5--bst-operations)
7. [Pattern 6 — Tree DP / Diameter / Height](#7-pattern-6--tree-dp--diameter--height)
8. [Pattern 7 — Level Order / BFS on Tree](#8-pattern-7--level-order--bfs-on-tree)
9. [Quick Identification Guide](#9-quick-identification-guide)
10. [Problem List](#10-problem-list)

---

## 1. The Tree Thinking Framework

**Two questions to ask for every tree problem:**

```
Q1: Does the answer come from a single path root→leaf?
    → Use top-down DFS (pass current value down)

Q2: Does the answer need info from BOTH left and right subtrees?
    → Use bottom-up DFS (return value up)
    → Trick: compute answer at each node; update global max/result
```

```java
// Bottom-up skeleton (most powerful pattern)
int result = Integer.MIN_VALUE;
int dfs(TreeNode node) {
    if (node == null) return 0;           // base case
    int left  = dfs(node.left);           // recurse left
    int right = dfs(node.right);          // recurse right
    // combine: compute local answer and update global
    result = Math.max(result, left + right + node.val);
    return Math.max(left, right) + node.val;  // return to parent
}
```

**Top-down DFS with accumulated state** — pass values downward as parameters:

<details>
<summary><b>💡 Java Solution — Count Good Nodes in Binary Tree (LC 1448)</b></summary>

```java
// LC 1448 — Count Good Nodes in Binary Tree
// Top-down: pass maxSoFar down, count nodes >= maxSoFar
int goodNodes(TreeNode root) {
    return dfs(root, Integer.MIN_VALUE);
}
private int dfs(TreeNode node, int maxSoFar) {
    if (node == null) return 0;
    int count = node.val >= maxSoFar ? 1 : 0;
    int newMax = Math.max(maxSoFar, node.val);
    return count + dfs(node.left, newMax) + dfs(node.right, newMax);
}
```

---

</details>
<br/>

---

## 2. Pattern 1 — Tree Traversals

**Inorder (left → root → right):** BST in sorted order.
**Preorder (root → left → right):** Serialize tree, copy tree.
**Postorder (left → right → root):** Delete tree, evaluate expressions.
**Level Order (BFS):** Find level-based answers.

```java
// Iterative Inorder (interview-critical)
Stack<TreeNode> stack = new Stack<>();
TreeNode curr = root;
List<Integer> result = new ArrayList<>();
while (curr != null || !stack.isEmpty()) {
    while (curr != null) { stack.push(curr); curr = curr.left; }
    curr = stack.pop();
    result.add(curr.val);
    curr = curr.right;
}

// Morris Inorder (O(1) space — advanced)
while (curr != null) {
    if (curr.left == null) { visit(curr); curr = curr.right; }
    else {
        TreeNode prev = curr.left;
        while (prev.right != null && prev.right != curr) prev = prev.right;
        if (prev.right == null) { prev.right = curr; curr = curr.left; }
        else { prev.right = null; visit(curr); curr = curr.right; }
    }
}
```

**Iterative Preorder** (push right before left):

<details>
<summary><b>💡 Java Solution — Iterative Preorder Traversal</b></summary>

```java
// Iterative Preorder — root, left, right
void preorderIterative(TreeNode root) {
    if (root == null) return;
    Deque<TreeNode> stack = new ArrayDeque<>();
    stack.push(root);
    while (!stack.isEmpty()) {
        TreeNode node = stack.pop();
        visit(node); // process node
        if (node.right != null) stack.push(node.right); // push right first
        if (node.left  != null) stack.push(node.left);  // left processed first
    }
}
```

---

</details>
<br/>

**Iterative Postorder** (two-stack trick — reverse of modified preorder):

<details>
<summary><b>💡 Java Solution — Iterative Postorder Traversal</b></summary>

```java
// Iterative Postorder — left, right, root
void postorderIterative(TreeNode root) {
    if (root == null) return;
    Deque<TreeNode> s1 = new ArrayDeque<>(), s2 = new ArrayDeque<>();
    s1.push(root);
    while (!s1.isEmpty()) {
        TreeNode node = s1.pop();
        s2.push(node);
        if (node.left  != null) s1.push(node.left);
        if (node.right != null) s1.push(node.right);
    }
    while (!s2.isEmpty()) visit(s2.pop()); // reversed order = postorder
}
```

---

</details>
<br/>

**Canonical problems:**
| # | Problem | Traversal |
|---|---------|----------|
| [LC 94](https://leetcode.com/problems/binary-tree-inorder-traversal/) | Binary Tree Inorder Traversal ⚡ | Inorder |
| [LC 144](https://leetcode.com/problems/binary-tree-preorder-traversal/) | Binary Tree Preorder Traversal ⚡ | Preorder |
| [LC 145](https://leetcode.com/problems/binary-tree-postorder-traversal/) | Binary Tree Postorder Traversal ⚡ | Postorder |
| [LC 102](https://leetcode.com/problems/binary-tree-level-order-traversal/) | Binary Tree Level Order Traversal 🔥🔥 | BFS |
| [LC 103](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) | Zigzag Level Order Traversal 🔥🔥 | BFS + direction flag |

---

## 3. Pattern 2 — Path Problems

**Key insight:** Path can go through any node (not just root→leaf). Use bottom-up DFS with global max.

```java
// Max Path Sum — LC 124 (hard but canonical)
int maxSum = Integer.MIN_VALUE;
int maxGain(TreeNode node) {
    if (node == null) return 0;
    int left  = Math.max(maxGain(node.left), 0);   // prune negatives
    int right = Math.max(maxGain(node.right), 0);
    maxSum = Math.max(maxSum, left + right + node.val);  // path through node
    return Math.max(left, right) + node.val;             // return single arm
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|---------|
| [LC 112](https://leetcode.com/problems/path-sum/) | Path Sum ⚡ | root→leaf; pass remaining sum down |
| [LC 113](https://leetcode.com/problems/path-sum-ii/) | Path Sum II ⚡ | root→leaf; backtrack collecting paths |
| [LC 437](https://leetcode.com/problems/path-sum-iii/) | Path Sum III 🔥 | Any path; prefix sum map |
| [LC 124](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | Binary Tree Maximum Path Sum 🔥🔥 | Any path; bottom-up with global max |
| [LC 543](https://leetcode.com/problems/diameter-of-binary-tree/) | Diameter of Binary Tree 🔥🔥 | `left + right` at each node |
| [LC 257](https://leetcode.com/problems/binary-tree-paths/) | Binary Tree Paths ⚡ | root→leaf; backtracking |

---

## 4. Pattern 3 — Tree Construction

**Inorder + Preorder:** Root is `preorder[0]`; find it in inorder to split left/right.
**Inorder + Postorder:** Root is `postorder[last]`; same split logic.

```java
// Construct from Preorder + Inorder — LC 105
Map<Integer, Integer> inorderIndex = new HashMap<>();
// preorder: [root, ...left..., ...right...]
// inorder:  [...left..., root, ...right...]
TreeNode build(int[] pre, int preL, int preR, int inL) {
    if (preL > preR) return null;
    int rootVal = pre[preL];
    TreeNode root = new TreeNode(rootVal);
    int inIdx = inorderIndex.get(rootVal);
    int leftSize = inIdx - inL;
    root.left  = build(pre, preL + 1, preL + leftSize, inL);
    root.right = build(pre, preL + leftSize + 1, preR, inIdx + 1);
    return root;
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|---------|
| [LC 105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | Construct from Preorder + Inorder 🔥🔥 | Root = pre[0] |
| [LC 106](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal/) | Construct from Postorder + Inorder 🔥 | Root = post[last] |
| [LC 108](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/) | Convert Sorted Array to BST ⚡ | Mid = root |
| [LC 297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) | Serialize and Deserialize Binary Tree 🔥🔥 | Preorder + null markers |

---

## 5. Pattern 4 — Lowest Common Ancestor (LCA)

```java
// LCA of Binary Tree — LC 236
TreeNode lca(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    TreeNode left  = lca(root.left, p, q);
    TreeNode right = lca(root.right, p, q);
    if (left != null && right != null) return root;  // split point
    return left != null ? left : right;
}

// LCA of BST — LC 235 (simpler — use BST property)
TreeNode lca(TreeNode root, TreeNode p, TreeNode q) {
    if (p.val < root.val && q.val < root.val) return lca(root.left, p, q);
    if (p.val > root.val && q.val > root.val) return lca(root.right, p, q);
    return root;  // split point or one of them is root
}
```

**Canonical problems:**
| # | Problem |
|---|---------|
| [LC 236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | Lowest Common Ancestor of Binary Tree 🔥🔥 |
| [LC 235](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) | Lowest Common Ancestor of BST 🔥🔥 |
| [LC 1650](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree-iii/) | LCA of Binary Tree III (with parent pointer) ⚡ |

---

## 6. Pattern 5 — BST Operations

**BST property:** `left < root < right` → enables O(log n) search.

```java
// Validate BST — LC 98
boolean isValid(TreeNode node, long min, long max) {
    if (node == null) return true;
    if (node.val <= min || node.val >= max) return false;
    return isValid(node.left, min, node.val) &&
           isValid(node.right, node.val, max);
}
isValid(root, Long.MIN_VALUE, Long.MAX_VALUE);

// Kth Smallest in BST — LC 230
// Inorder traversal gives sorted order → pick kth element
int count = 0, result = -1;
void inorder(TreeNode node, int k) {
    if (node == null) return;
    inorder(node.left, k);
    if (++count == k) { result = node.val; return; }
    inorder(node.right, k);
}
```

**BST Iterator (LC 173)** — Lazily traverse BST in sorted order using an explicit stack. Mimics controlled inorder traversal.

<details>
<summary><b>💡 Java Solution — Binary Search Tree Iterator (LC 173)</b></summary>

```java
// LC 173 — Binary Search Tree Iterator
// next() and hasNext() in O(log n) average time, O(h) space
class BSTIterator {
    private Deque<TreeNode> stack = new ArrayDeque<>();
    
    public BSTIterator(TreeNode root) {
        pushLeft(root);
    }
    
    public int next() {
        TreeNode node = stack.pop();
        pushLeft(node.right);  // push left spine of right subtree
        return node.val;
    }
    
    public boolean hasNext() {
        return !stack.isEmpty();
    }
    
    private void pushLeft(TreeNode node) {
        while (node != null) {
            stack.push(node);
            node = node.left;
        }
    }
}
```

---

</details>
<br/>

<details>
<summary><b>💡 Java Solution — Delete Node in BST (LC 450)</b></summary>

```java
// LC 450 — Delete Node in BST (3 cases)
TreeNode deleteNode(TreeNode root, int key) {
    if (root == null) return null;
    if (key < root.val) {
        root.left = deleteNode(root.left, key);
    } else if (key > root.val) {
        root.right = deleteNode(root.right, key);
    } else {
        // Case 1 & 2: leaf or one child
        if (root.left == null) return root.right;
        if (root.right == null) return root.left;
        // Case 3: two children — replace with inorder successor
        TreeNode successor = root.right;
        while (successor.left != null) successor = successor.left;
        root.val = successor.val;
        root.right = deleteNode(root.right, successor.val);
    }
    return root;
}
```

---

</details>
<br/>

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|---------|
| [LC 98](https://leetcode.com/problems/validate-binary-search-tree/) | Validate Binary Search Tree 🔥🔥 | Pass min/max bounds |
| [LC 230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | Kth Smallest Element in BST 🔥🔥 | Inorder traversal |
| [LC 700](https://leetcode.com/problems/search-in-a-binary-search-tree/) | Search in BST ⚡ | BST property navigation |
| [LC 701](https://leetcode.com/problems/insert-into-a-binary-search-tree/) | Insert into BST ⚡ | Recurse left/right |
| [LC 450](https://leetcode.com/problems/delete-node-in-a-bst/) | Delete Node in BST 🔥 | 3 cases: leaf, 1 child, 2 children |
| [LC 669](https://leetcode.com/problems/trim-a-binary-search-tree/) | Trim BST ⚡ | Prune using bounds |
| [LC 173](https://leetcode.com/problems/binary-search-tree-iterator/) | Binary Search Tree Iterator 🔥🔥 | Stack-based lazy inorder traversal |

---

## 7. Pattern 6 — Tree DP / Diameter / Height

**Key insight:** Many "compute X for tree" problems = postorder traversal + DP.

```java
// Height of tree (used as building block everywhere)
int height(TreeNode node) {
    if (node == null) return 0;
    return 1 + Math.max(height(node.left), height(node.right));
}

// Diameter — LC 543 (path through any node = left height + right height)
int diameter = 0;
int height(TreeNode node) {
    if (node == null) return 0;
    int left = height(node.left), right = height(node.right);
    diameter = Math.max(diameter, left + right);
    return 1 + Math.max(left, right);
}

// Balanced tree check — LC 110
int checkHeight(TreeNode node) {
    if (node == null) return 0;
    int left = checkHeight(node.left);
    int right = checkHeight(node.right);
    if (left == -1 || right == -1 || Math.abs(left - right) > 1) return -1;
    return 1 + Math.max(left, right);
}
```

**Two-value return pattern** — when the node must communicate two conflicting choices upward (e.g., "take this node" vs "skip this node"), return an `int[]` pair instead of a single value.

<details>
<summary><b>💡 Java Solution — House Robber III (LC 337)</b></summary>

```java
// LC 337 — House Robber III
// Each node returns int[]{rob_this, skip_this}
public int rob(TreeNode root) {
    int[] result = dfs(root);
    return Math.max(result[0], result[1]);
}
private int[] dfs(TreeNode node) {
    if (node == null) return new int[]{0, 0};
    int[] left  = dfs(node.left);
    int[] right = dfs(node.right);
    // rob this node: can't rob children
    int rob  = node.val + left[1] + right[1];
    // skip this node: children can be robbed or not
    int skip = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);
    return new int[]{rob, skip};
}
```

---

</details>
<br/>

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|---------|
| [LC 543](https://leetcode.com/problems/diameter-of-binary-tree/) | Diameter of Binary Tree 🔥🔥 | left + right at each node |
| [LC 110](https://leetcode.com/problems/balanced-binary-tree/) | Balanced Binary Tree 🔥 | Return -1 for unbalanced |
| [LC 104](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | Maximum Depth 🔥🔥 | `1 + max(left, right)` |
| [LC 111](https://leetcode.com/problems/minimum-depth-of-binary-tree/) | Minimum Depth ⚡ | Handle leaf vs internal node |
| [LC 337](https://leetcode.com/problems/house-robber-iii/) | House Robber III 🔥 | DP on tree: rob/skip state |

---

## 8. Pattern 7 — Level Order / BFS on Tree

```java
// Level order template — LC 102
Queue<TreeNode> queue = new LinkedList<>();
queue.offer(root);
List<List<Integer>> result = new ArrayList<>();
while (!queue.isEmpty()) {
    int size = queue.size();           // snapshot current level size
    List<Integer> level = new ArrayList<>();
    for (int i = 0; i < size; i++) {
        TreeNode node = queue.poll();
        level.add(node.val);
        if (node.left != null) queue.offer(node.left);
        if (node.right != null) queue.offer(node.right);
    }
    result.add(level);
}
```

**Canonical problems:**
| # | Problem | Trick |
|---|---------|-------|
| [LC 102](https://leetcode.com/problems/binary-tree-level-order-traversal/) | Level Order Traversal 🔥🔥 | Base template |
| [LC 103](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) | Zigzag Level Order 🔥🔥 | Add direction flag |
| [LC 107](https://leetcode.com/problems/binary-tree-level-order-traversal-ii/) | Level Order Traversal II ⚡ | Reverse result list |
| [LC 199](https://leetcode.com/problems/binary-tree-right-side-view/) | Right Side View 🔥🔥 | Take last element of each level |
| [LC 637](https://leetcode.com/problems/average-of-levels-in-binary-tree/) | Average of Levels ⚡ | Sum / size per level |
| [LC 116](https://leetcode.com/problems/populating-next-right-pointers-in-each-node/) | Populating Next Right Pointers ⚡ | Process level, link nexts |

---

## 9. Quick Identification Guide

```
"root to leaf path"                                    → Top-down DFS, pass cumulative value
"any path / max path sum"                              → Bottom-up DFS, global result var
"level by level / row by row"                          → BFS level order
"BST + sorted order"                                   → Inorder traversal
"construct tree from traversals"                       → Pre/In/Post + split logic
"two nodes, find meeting point"                        → LCA
"balanced / height check"                              → Bottom-up, return -1 for invalid
"serialize/deserialize"                                → Preorder with null markers
"tree problem, need to return two values from DFS"     → Two-value return DP pattern (rob/skip)
"find max/min value in root-to-leaf path"              → Top-down DFS, pass maxSoFar as param
"BST, iterate in sorted order or find kth lazily"      → Stack-based BST Iterator (LC 173)
```

---

## 10. Problem List

### LinkedIn Core 4 — Starter Checklist
| # | Problem | Difficulty | Key Idea |
|---|---------|-----------|----------|
| [LC 104](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | Maximum Depth of Binary Tree 🔥🔥 | Easy | Bottom-up height recursion |
| [LC 236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | Lowest Common Ancestor 🔥🔥 | Medium | Bottom-up LCA — return node when found |
| [LC 543](https://leetcode.com/problems/diameter-of-binary-tree/) | Diameter of Binary Tree 🔥🔥 | Easy | Bottom-up: left height + right height at each node |
| [LC 124](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | Binary Tree Maximum Path Sum 🔥🔥 | Hard | Bottom-up + global max through each node |

---

### NeetCode 150 — Trees Set

**Same Tree and Subtree of Another Tree:**

<details>
<summary><b>💡 Java Solution — Same Tree & Subtree of Another Tree (LC 100 / LC 572)</b></summary>

```java
// LC 100 — Same Tree
boolean isSameTree(TreeNode p, TreeNode q) {
    if (p == null && q == null) return true;
    if (p == null || q == null) return false;
    return p.val == q.val && isSameTree(p.left, q.left) && isSameTree(p.right, q.right);
}

// LC 572 — Subtree of Another Tree
// Check isSameTree at every node of root
boolean isSubtree(TreeNode root, TreeNode subRoot) {
    if (root == null) return false;
    if (isSameTree(root, subRoot)) return true;
    return isSubtree(root.left, subRoot) || isSubtree(root.right, subRoot);
}
```

---

</details>
<br/>

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 226](https://leetcode.com/problems/invert-binary-tree/) | Invert Binary Tree 🔥🔥 | Easy | Preorder DFS |
| [LC 104](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | Maximum Depth of Binary Tree 🔥🔥 | Easy | Bottom-up height |
| [LC 543](https://leetcode.com/problems/diameter-of-binary-tree/) | Diameter of Binary Tree 🔥🔥 | Easy | Bottom-up DP |
| [LC 110](https://leetcode.com/problems/balanced-binary-tree/) | Balanced Binary Tree 🔥 | Easy | Bottom-up height |
| [LC 100](https://leetcode.com/problems/same-tree/) | Same Tree 🔥🔥 | Easy | Preorder DFS |
| [LC 572](https://leetcode.com/problems/subtree-of-another-tree/) | Subtree of Another Tree 🔥🔥 | Easy | Same tree check |
| [LC 235](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) | LCA of BST 🔥🔥 | Medium | BST property |
| [LC 102](https://leetcode.com/problems/binary-tree-level-order-traversal/) | Level Order Traversal 🔥🔥 | Medium | BFS |
| [LC 199](https://leetcode.com/problems/binary-tree-right-side-view/) | Right Side View 🔥🔥 | Medium | BFS last element |
| [LC 1448](https://leetcode.com/problems/count-good-nodes-in-binary-tree/) | Count Good Nodes in Tree 🔥 | Medium | Top-down DFS |
| [LC 98](https://leetcode.com/problems/validate-binary-search-tree/) | Validate BST 🔥🔥 | Medium | Bounds propagation |
| [LC 230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | Kth Smallest in BST 🔥🔥 | Medium | Inorder |
| [LC 105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | Construct from Pre + Inorder 🔥🔥 | Medium | Construction |
| [LC 236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | Lowest Common Ancestor of Binary Tree 🔥🔥 | Medium | LCA bottom-up |
| [LC 173](https://leetcode.com/problems/binary-search-tree-iterator/) | BST Iterator 🔥🔥 | Medium | Stack-based inorder |
| [LC 337](https://leetcode.com/problems/house-robber-iii/) | House Robber III 🔥 | Medium | Two-value Tree DP |
| [LC 437](https://leetcode.com/problems/path-sum-iii/) | Path Sum III 🔥 | Medium | Prefix sum map |
| [LC 124](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | Max Path Sum 🔥🔥 | Hard | Bottom-up + global |
| [LC 297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) | Serialize/Deserialize 🔥🔥 | Hard | Preorder |
