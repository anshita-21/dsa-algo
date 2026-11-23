# Cloning Problems Patterns ⚡

> **Source:** [LeetCode — Generalised Solution for All Clone Related Problems](https://leetcode.com/problems/copy-list-with-random-pointer/solutions/1843061/Generalised-Solution-for-All-Clone-Related-Problems/)  
> **Priority:** ⚡ M — good to know; occasionally asked  
> **Cross-ref:** [dsa-algo/10_Linked_List.md](../10_Linked_List.md), [dsa-algo/16_Graph.md](../16_Graph.md)

---

## Table of Contents

1. [The Universal Clone Pattern](#1-the-universal-clone-pattern)
2. [Pattern 1 — Clone Linked List with Random Pointer](#2-pattern-1--clone-linked-list-with-random-pointer)
3. [Pattern 2 — Clone Graph](#3-pattern-2--clone-graph)
4. [Pattern 3 — Clone N-ary Tree / Binary Tree](#4-pattern-3--clone-n-ary-tree--binary-tree)
5. [Complexity Reference](#5-complexity-reference)
6. [Quick Identification Guide](#6-quick-identification-guide)
7. [Problem List](#7-problem-list)
8. [Connection to Design Patterns](#8-connection-to-design-patterns)

---

## 1. The Universal Clone Pattern

All clone problems share the same structure:

```
Step 1: Create a mapping: original → clone (HashMap)
Step 2: Traverse the original structure
Step 3: For each node, create clone if not exists (check map first)
Step 4: Wire up pointers using the map
```

```java
// Universal skeleton
Map<OriginalNode, CloneNode> map = new HashMap<>();

CloneNode getOrCreate(OriginalNode original) {
    if (original == null) return null;
    if (map.containsKey(original)) return map.get(original);
    CloneNode clone = new CloneNode(original.val);
    map.put(original, clone);     // put BEFORE recursing (handles cycles)
    return clone;
}
```

**Why put in map BEFORE recursing?** — Prevents infinite loops when there are cycles (graphs, random pointers).

---

## 2. Pattern 1 — Clone Linked List with Random Pointer

```java
// LC 138 — Copy List with Random Pointer
// HashMap approach — O(n) time, O(n) space
Node copyRandomList(Node head) {
    Map<Node, Node> map = new HashMap<>();
    Node curr = head;

    // Pass 1: create all clone nodes
    while (curr != null) {
        map.put(curr, new Node(curr.val));
        curr = curr.next;
    }

    // Pass 2: wire next and random pointers
    curr = head;
    while (curr != null) {
        map.get(curr).next   = map.get(curr.next);
        map.get(curr).random = map.get(curr.random);
        curr = curr.next;
    }
    return map.get(head);
}

// O(1) space trick — interleave clone nodes in original list
Node copyRandomList_O1(Node head) {
    if (head == null) return null;

    // Step 1: interleave — 1 → 1' → 2 → 2' → 3 → 3'
    Node curr = head;
    while (curr != null) {
        Node clone = new Node(curr.val);
        clone.next = curr.next;
        curr.next = clone;
        curr = clone.next;
    }

    // Step 2: assign random pointers for clones
    curr = head;
    while (curr != null) {
        if (curr.random != null)
            curr.next.random = curr.random.next;
        curr = curr.next.next;
    }

    // Step 3: separate the two lists
    Node dummy = new Node(0), cloneCurr = dummy;
    curr = head;
    while (curr != null) {
        cloneCurr.next = curr.next;
        curr.next = curr.next.next;
        cloneCurr = cloneCurr.next;
        curr = curr.next;
    }
    return dummy.next;
}
```

> **Trade-off:** Interleave approach achieves O(1) extra space but temporarily mutates the original list. If the original must remain unmodified, use the HashMap approach instead. Also, interleave does not generalize to graphs/trees — use DFS+HashMap there.

---

## 3. Pattern 2 — Clone Graph

```java
// LC 133 — Clone Graph (DFS with HashMap)
Map<Node, Node> map = new HashMap<>();

Node cloneGraph(Node node) {
    if (node == null) return null;
    if (map.containsKey(node)) return map.get(node);

    Node clone = new Node(node.val);
    map.put(node, clone);               // put BEFORE recursing to handle cycles

    for (Node neighbor : node.neighbors) {
        clone.neighbors.add(cloneGraph(neighbor));
    }
    return clone;
}

// BFS approach (same idea, iterative)
Node cloneGraphBFS(Node node) {
    if (node == null) return null;
    Map<Node, Node> map = new HashMap<>();
    Queue<Node> queue = new LinkedList<>();
    map.put(node, new Node(node.val));
    queue.offer(node);
    while (!queue.isEmpty()) {
        Node curr = queue.poll();
        for (Node nb : curr.neighbors) {
            if (!map.containsKey(nb)) {
                map.put(nb, new Node(nb.val));
                queue.offer(nb);
            }
            map.get(curr).neighbors.add(map.get(nb));
        }
    }
    return map.get(node);
}
```

> **Cross-ref:** `patterns/05_Graph_Patterns.md` — cloning a graph uses the same BFS/DFS traversal structure as graph exploration, with a `HashMap<Node, Node>` serving as the visited set AND the clone map simultaneously.

---

## 4. Pattern 3 — Clone N-ary Tree / Binary Tree

```java
// Clone Binary Tree with Random Pointer — LC 1485
Map<Node, NodeCopy> map = new HashMap<>();

NodeCopy copyRandomBinaryTree(Node root) {
    if (root == null) return null;
    if (map.containsKey(root)) return map.get(root);
    NodeCopy copy = new NodeCopy(root.val);
    map.put(root, copy);
    copy.left   = copyRandomBinaryTree(root.left);
    copy.right  = copyRandomBinaryTree(root.right);
    copy.random = copyRandomBinaryTree(root.random);
    return copy;
}
```

---

## 5. Complexity Reference

| Approach | Problem | Time | Space |
|---|---|---|---|
| HashMap (map old → new) | LC 138, LC 133, LC 1485 | O(n) | O(n) |
| Interleave (weave old+new nodes) | LC 138 | O(n) | **O(1)** |
| DFS + HashMap | LC 133 (graph) | O(V + E) | O(V) |

> **When to use interleave:** Only works for linked lists where you can temporarily modify `next` pointers. Does NOT work for graphs or trees.

---

## 6. Quick Identification Guide

```
"deep copy of linked list with extra pointers"  → HashMap (Pass 1 create, Pass 2 wire)
                                                  OR interleave trick (O(1) space)
"deep copy of graph"                             → DFS/BFS + HashMap (put before recurse!)
"deep copy of tree with random pointers"         → DFS + HashMap
"any clone problem"                              → HashMap: original → clone; handle null; handle cycles
```

**The one rule that covers all:** Always check the map before creating a new clone. Always insert into the map before recursing (to handle cycles).

---

## 7. Problem List

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 138](https://leetcode.com/problems/copy-list-with-random-pointer/) | Copy List with Random Pointer 🔥🔥 | Medium | HashMap / interleave |
| [LC 133](https://leetcode.com/problems/clone-graph/) | Clone Graph 🔥🔥 | Medium | DFS + HashMap |
| [LC 1485](https://leetcode.com/problems/clone-binary-tree-with-random-pointer/) | Clone Binary Tree with Random Pointer 🔥 | Medium | DFS + HashMap |
| [LC 1490](https://leetcode.com/problems/clone-n-ary-tree/) | Clone N-ary Tree ⚡ | Medium | DFS + HashMap |

---

## 8. Connection to Design Patterns

Cloning problems are the runtime manifestation of the **Prototype design pattern** — instead of creating a new object from scratch, you clone an existing one. The same "clone by traversal + memo" technique appears in:
- Object copy constructors in production Java code
- Deep copy utilities (e.g., serialization-based cloning)

> **Cross-ref:** `java/1_interview_questions/15_Design_Pattern_Interview_Questions.md` — Prototype pattern section
