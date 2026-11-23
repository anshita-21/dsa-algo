# Linked List Data Structure

**Linked List Data Structure** | 🔗 A Linked List can used in the place of the array. There are some limitations of array data structure:-

  1. Either size is fixed and pre-allocated (in both fixed and variable size arrays like ArrayList/Vector), or the worst-case insertion at the end is Θ(n).
  2. Insertion or deletion in the middle and beginning is costly.
  3. Implementation of data structures like queue and deque is complex with arrays.

```mermaid
graph LR
    A[Array Limitations] --> B[Fixed Size]
    A --> C[Costly Insertion/Deletion]
    A --> D[Complex Queue/Deque]

    E[Linked List Solution] --> F[Dynamic Size]
    E --> G[O 1 Insertion/Deletion]
    E --> H[Easy Queue/Deque]

    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A danger
    class B,C,D warning
    class E success
    class F,G,H neutral
```

---

## 1. Table of Contents 💤

#### Fundamentals
- [1.2 Introduction to Linked List 🔥🔥](#12-introduction-to-linked-list)
- [2. Single Linked List Implementation 🔥🔥](#2-single-linked-list-implementation)
  - [a. Print Elements](#a-print-elements)
  - [b. Insert in Single Linked List](#b-insert-in-single-linked-list)
  - [c. Delete in Single Linked List](#c-delete-in-single-linked-list)
  - [d. Search in Single Linked List](#d-search-in-single-linked-list)
- [3. Doubly Linked List 🔥](#3-doubly-linked-list)
  - [a. Insert in Doubly Linked List](#a-insert-in-doubly-linked-list)
  - [b. Reverse in Doubly Linked List](#b-reverse-in-doubly-linked-list)
  - [c. Delete in Doubly Linked List](#c-delete-in-doubly-linked-list)
- [4. Circular Linked List ⚡](#4-circular-linked-list)
  - [a. Traversal in Circular Linked List](#a-traversal-in-circular-linked-list)
  - [b. Insert in Circular Linked List](#b-insert-in-circular-linked-list)
  - [c. Delete in Circular Linked List](#c-delete-in-circular-linked-list)
- [5. Circular Doubly Linked List ⚡](#5-circular-doubly-linked-list)

#### 🟡 Basic Problems
- [6. Insert in a Sorted Singly Linked List ⚡](#6-insert-in-a-sorted-singly-linked-list)
- [7. Find the Middle of LinkedList 🔥🔥](#7-find-the-middle-of-linkedlist)
- [8. Find n-th Node From End of Linked List 🔥🔥](#8-find-n-th-node-from-end-of-linked-list)
  - [a. Delete n-th Node From End of Linked List](#a-delete-n-th-node-from-end-of-linked-list)
  - [b. Delete the Middle Node of a Linked List](#b-delete-the-middle-node-of-a-linked-list)
- [9. Reverse a Linked List 🔥🔥](#9-reverse-a-linked-list)
  - [a. Reverse Linked List II 🔥🔥](#a-reverse-linked-list-ii)
- [10. Remove Duplicates from a Sorted Linked List 🔥](#10-remove-duplicates-from-a-sorted-linked-list)
  - [a. Remove Duplicates (Sorted) II](#a-remove-duplicates-sorted-ii)
  - [b. Remove Duplicates (Unsorted)](#b-remove-duplicates-unsorted)
- [11. Delete a Node with Only a Pointer Given to It 🔥](#11-delete-a-node-with-only-a-pointer-given-to-it)
- [12. Pairwise Swap Nodes of a Linked List ⚡](#12-pairwise-swap-nodes-of-a-linked-list)
- [12.1 Add Two Numbers (LC 2) 🔥🔥](#add-two-numbers)
- [13. Merge Two Sorted LinkedList 🔥🔥](#13-merge-two-sorted-linkedlist)
  - [a. Merge K Sorted Lists 🔥🔥](#a-merge-k-sorted-lists)
- [14. Palindrome Linked List 🔥](#14-palindrome-linked-list)
  - [a. Reorder List 🔥🔥](#a-reorder-list)

#### 🔴 Advanced Problems
- [15. Reverse a Linked List in Group 🔥🔥](#15-reverse-a-linked-list-in-group)
- [16. Detect Loop in a Linked List 🔥🔥](#16-detect-loop-in-a-linked-list)
  - [a. Detect and Remove Loop in a Linked List](#a-detect-and-remove-loop-in-a-linked-list)
  - [b. Find the Length of Loop](#b-find-the-length-of-loop)
  - [c. Find the First Node of the Loop](#c-find-the-first-node-of-the-loop)
  - [d. Find the Duplicate Number 🔥](#d-find-the-duplicate-number-floyds-on-array)
- [17. Segregate Even and Odd Nodes of a Linked List ⚡](#17-segregate-even-and-odd-nodes-of-a-linked-list)
- [18. Intersection Point of Two Linked Lists 🔥](#18-intersection-point-of-two-linked-lists)
- [19. Clone a Linked List with Random References 🔥](#19-clone-a-linked-list-with-random-references)
- [20. LRU (Least Recently Used) Cache Design 🔥🔥](#20-lru-least-recently-used-cache-design)
- [21. Sort List (LC 148) 🔥](#sort-list)
- [22. Rotate List (LC 61) 🔥](#rotate-list)
- [23. Partition List (LC 86) 🔥](#partition-list)

#### 💡 Patterns & Tips
- [1.1 Patterns & Tips — When to Use a Dummy Node 🔥🔥](#11-patterns-and-tips)

#### 📚 Reference

---

<a id="11-patterns-and-tips"></a>
## 1.1 Patterns & Tips 🔥🔥

### When to Use a Dummy Node

> **Rule:** Use a dummy node when the head itself might be removed or replaced, or when you need a stable `prev` pointer before the first node.

#### Pattern 1 — Head might be deleted
When the first node(s) could be removed, you'd need to update `head` manually — dummy eliminates that special case.

| Problem | Why dummy needed |
|---|---|
| [82 — Remove Duplicates II](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/) | Head itself could be a duplicate — must delete it |
| [19 — Remove Nth Node From End](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | If N == length, head must be removed |

#### Pattern 2 — Building a new list by appending
When constructing a result list node-by-node with a `tail` pointer, dummy gives a stable start point and avoids "pick the initial head" special-case logic.

| Problem | Why dummy needed |
|---|---|
| [21 — Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | Append the smaller node each step — dummy avoids picking initial head |
| [2 — Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) | Build result digit-by-digit |
| [23 — Merge K Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | Append the polled min each step |
| [86 — Partition List](https://leetcode.com/problems/partition-list/) | Build two sub-lists, merge at the end |

#### Pattern 3 — `prev` pointer needed before `head`
When iterative link-swapping needs `prev.next = newHead` even for the very first pair/group.

| Problem | Why dummy needed |
|---|---|
| [24 — Swap Nodes in Pairs](https://leetcode.com/problems/swap-nodes-in-pairs/) (iterative) | `prev` must exist before the first pair |
| [92 — Reverse Linked List II](https://leetcode.com/problems/reverse-linked-list-ii/) | `groupPrev` must exist before the segment — when `left == 1` it *is* the dummy |
| [25 — Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) | Need a node before each group to re-wire |

#### When you DON'T need dummy

| Problem | Reason |
|---|---|
| [206 — Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | Head becomes tail — no deletion |
| [876 — Middle of Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) | Read-only traversal |
| [141 — Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | Read-only traversal |
| [83 — Remove Duplicates I](https://leetcode.com/problems/remove-duplicates-from-sorted-list/) | Head is always kept (first node is always distinct) |

#### Mental checklist (5 seconds at interview)

```
1. Could my logic delete/change head?         → YES → use dummy
2. Am I building a new list by appending?     → YES → use dummy
3. Do I need a 'prev' before the first node?  → YES → use dummy
Otherwise → skip it
```

> When in doubt, use it — cost is just one extra `new ListNode(0)`. Not using it when needed causes a tricky edge-case bug.

---

<a id="12-introduction-to-linked-list"></a>
## 1.2 Introduction to Linked List 🔥🔥

Consider a sequence of items are given. Whenever we see an item x in the sequence, we need to replace it with 5 instance of another item y.  
I/P: d e a x q r x p y  
O/P: d e a y y y y y q r y y y y y p y

💡 Using array, we have to create temporary array multiple times to copy the item and inserting the new item. It will take extra space. Whereas in Linked List we don't need extra space, and because we don't have to copy the array everytime.

💾 In system level programming, where memory is limited, we can't allocated large array. Instead linked list can be used.

⚡ The idea is to drop the continuous memory requirement so that insertion, deletion can efficiently happen at the middle also and no need to pre-allocate the space (no extra nodes).

---

<a id="2-single-linked-list-implementation"></a>
<a id="single-linked-list-implementation"></a>

## 2. Single Linked List Implementation 🔥🔥

> [Introduction to Linked List](https://www.geeksforgeeks.org/problems/introduction-to-linked-list/1) 🔥🔥

🔗 10 => 5 => 20 => 25 => null  

<img src="img/linked_list_node_anatomy.png" alt="Linked list node anatomy — data field and next pointer, chain of 4 nodes" width="700">

Here 10 is head.

```mermaid
graph LR
    A[Head: 10] --> B[5]
    B --> C[20]
    C --> D[25]
    D --> E[null]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B secondary
    class C success
    class D warning
    class E neutral
```

**Simple Linked List Implementation In Java**
```java
public class Test {
    public static void main(String[] args) {
        Node head = new Node(10);
        Node temp1 = new Node(20);
        Node temp2 = new Node(30);
        head.next = temp1;
        temp1.next = temp2;
    }
}

class Node {
    int data;
    Node next;

    Node(int x) {
        data = x;
        next = null; // optional
    }
}
```

In Java, `next = null;` this line inside Node() constructor is optional because the default value for any object is null. 

---

<a id="a-print-elements"></a>
### a. Print Elements

📋 **Traversing a singly Linked List In Java**

```mermaid
flowchart TD
    A[Start: head] --> B{head == null?}
    B -->|Yes| Z[End]
    B -->|No| C[Print head.data]
    C --> D[head = head.next]
    D --> B

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B neutral
    class C,D secondary
    class Z success
```
```java
// using while loop
private static void printList(Node head) {
    Node curr = head;
    while (curr != null) {
        System.out.print(curr.data + " ");
        curr = curr.next;
    }
    System.out.println();
}
```

```java
// using for loop
private static void printList(Node head) {
    for (Node curr = head; curr != null; curr = curr.next) {
        System.out.print(curr.data + " ");
    }
    System.out.println();
}
```

In main() method:- `printList(head);`

Output:-  
10 20 30

Time complexity: O(n), auxiliary space: O(1)

**Recursive Display of Linked List**
```java
private static void recursivePrint(Node head) {
    if (head == null) {
        return;
    }
    System.out.print(head.data + " ");
    recursivePrint(head.next);
}
```

In main method:- `recursivePrint(head);`

Time complexity: O(n), auxiliary space: O(n)  
Problem: [Count Nodes in LinkedList](https://www.geeksforgeeks.org/problems/count-nodes-of-linked-list/0) 🔥

---

<a id="b-insert-in-single-linked-list"></a>
### b. Insert in Single Linked List

> [Linked List Insertion](https://www.geeksforgeeks.org/problems/linked-list-insertion-1587115620/0) 🔥🔥

<img src="img/linked_list_insert_delete_positions.png" alt="Insert at head/end/position 2 and delete first/last — before and after lists" width="700">

➕ **1. Insert at the beginning of Singly Linked List**

```mermaid
flowchart LR
    A[Create new node] --> B[newNode.next = head]
    B --> C[head = newNode]
    C --> D[Return head]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,C secondary
    class D success
```

Initial linked List: 10 => 20 => 30 => null  
Item to insert => 5  
Output: 5 => 10 => 20 => 30 => null

Initial linked List: null  
Item to insert => 5  
Output: 5 => null
```java
public class Test {
    public static void main(String[] args) {
        Node head = new Node(10);
        Node temp1 = new Node(20);
        Node temp2 = new Node(30);
        head.next = temp1;
        temp1.next = temp2;
        printList(head);

        head = insertAtBegining(head, 5);
        printList(head);
    }

    private static Node insertAtBegining(Node head, int k) {
        Node node = new Node(k);
        node.next = head;
        return node;
    }

    // printList()
}
```

**2. Insert at the End of Singly Linked List**

📌 Initial linked List: 10 => 20 => 30 => null  
Item to insert => 5  
Output: 10 => 20 => 30 => 5

```mermaid
flowchart TD
    A[Start: head, item] --> B{head == null?}
    B -->|Yes| C[Return new node]
    B -->|No| D[Traverse to last node]
    D --> E[lastNode.next = newNode]
    E --> F[Return head]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B neutral
    class C,F success
    class D,E secondary
```  

Initial linked List: null  
Item to insert => 5  
Output: 5 => null
```java
private static Node insertEnd(Node head, int item) {
    Node temp = new Node(item);

    // case when list is empty
    if (head == null) {
        return temp;
    }

    // move to the last node
    Node curr = head;
    while (curr.next != null) {
        curr = curr.next;
    }

    // assign
    curr.next = temp;
    return head;
}
```

**3. Insert at Given Position in Singly Linked List**

Initial linked List: 10 => 30 => 50 => 70 => null  
Insert 20 at 2nd position  
Output: 10 => 20 => 30 => 50 => 70 => null

Initial linked List: 10 => 30 => 50 => 70 => null  
Insert 80 at 5th position  
Output: 10 => 30 => 50 => 70 => 80 => null

Initial linked List: 10 => 20 => null  
Insert 30 at 4th position  
Output: 10 => 20 => null  
Position is not valid

We can insert the element in a valid position. If the given position is > list\_size + 1 then we can’t insert the given data.
```java
public class Test {
    public static void main(String[] args) {
        Node head = new Node(10);
        Node temp1 = new Node(20);
        Node temp2 = new Node(30);
        head.next = temp1;
        temp1.next = temp2;
        printList(head);

        head = insert(head, 80, 2);
        printList(head);
    }

    private static Node insert(Node head, int data, int pos) {
        Node temp = new Node(data);
        if (pos == 1) {
            temp.next = head;
            return temp;
        }

        // find previous node
        Node curr = head;
        for (int i = 0; i < pos - 2 && curr != null; i++) {
            curr = curr.next;
        }
        // pos > length of list
        if (curr == null) {
            return head;
        }
        temp.next = curr.next;
        curr.next = temp;
        return head;
    }
}
```

Why are we traversing till `pos-2`? Let us understand it through an example, we want to insert an element at 4th position. Initial we were at 1st position, and we have to reach at the 3rd position so that we can make 3rd\_node.next = new\_node.

- Position 1: If pos is 1, the new node becomes the new head, so no traversal is needed.
- Position pos: For any other position, you need to insert the new node after the pos-1 node.
- Traversal pos-2: This means you need to stop at the node before the insertion point to properly link the new node in the list.

---

<a id="c-delete-in-single-linked-list"></a>
### c. Delete in Single Linked List

➖ **1. Delete the First Node in Singly Linked List**

```mermaid
flowchart TD
    A[Start: head] --> B{head == null?}
    B -->|Yes| C[Return head]
    B -->|No| D[head = head.next]
    D --> E[Return head]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B neutral
    class C,E success
    class D secondary
```

Initial linked List: 10 => 20 => 30 => null  
Delete First Node  
Output: 20 => 30 => null

Initial linked List: 10 => null  
Delete First Node  
Output: null

Initial linked List: null  
Delete First Node  
Output: null

In main method:-
```java
head = deleteFirst(head);
printList(head);
```

Method to delete the first node in Single Linked List
```java
private static Node deleteFirst(Node head) {
    if (head == null) {
        return head;
    }
    return head.next;
}
```

Time complexity: O(1)

**2. Delete the Last Node in Singly Linked List**

If the size of list is 0 or 1 then after deleting the last node, head will be null. In other cases, same head is returned after deleting the last node.
```java
private static Node deleteLast(Node head) {
    if (head == null || head.next == null) {
        return null;
    }

    // move to the second last node
    Node curr = head;
    while (curr.next.next != null) {
        curr = curr.next;
    }
    curr.next = null;
    return head;
}
```

Time complexity: O(n)

---

<a id="d-search-in-single-linked-list"></a>
### d. Search in Single Linked List

🔍 Given a linked list of **n** nodes and a **key** , the task is to check if the key is present in the linked list or not. [Problem](https://www.geeksforgeeks.org/problems/search-in-linked-list-1664434326/1) 🔥

```mermaid
flowchart TD
    A[Start: head, key] --> B{head == null?}
    B -->|Yes| C[Return -1]
    B -->|No| D{head.data == key?}
    D -->|Yes| E[Return index]
    D -->|No| F[Recursive: search head.next]
    F --> G{Found?}
    G -->|Yes| H[Return index + 1]
    G -->|No| C

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,D,G neutral
    class C danger
    class E,H success
    class F secondary
```

Linked List: 10 => 5 => 20 => 15 => null  
Item to Search: 20  
Index: 3

Linked List: 10 => 5 => null  
Item to Search: 10  
Index: 1

Linked List: 10 => 5 => 20 => 15 => null  
Item to Search: 30  
Index: -1

**1. Iterative Approach to Search in a Linked List**
```java
private static int search(Node head, int x) {
    Node curr = head;
    for (int i = 1; curr != null; i++) {
        if (curr.data == x) {
            return i;
        }
        curr = curr.next;
    }
    return -1;
}
```

**2. Recursive Approach to Search in a Linked List**
```java
private static int recursiveSearch(Node head, int x) {
    if (head == null) {
        return -1;
    }
    if (head.data == x) {
        return 1;
    }
    int res = recursiveSearch(head.next, x);
    if (res == -1) {
        return -1;
    }
    return res + 1;
}
```

Time complexity: O(n) in both iterative and recursive approaches. Auxilary space in iterative approach O(1) and auxilary space in recursive approach is O(n).

Linked List does not allow binary search to be implemented in O(log n), because we can’t find the middle node in O(1) time. However there are variations of linked list (skip list) which do some overhead and allow binary search in case of sorted list in O(log n).

---

<a id="3-doubly-linked-list"></a>
<a id="doubly-linked-list"></a>

## 3. Doubly Linked List 🔥

> [Introduction to Doubly Linked List](https://www.geeksforgeeks.org/problems/introduction-to-doubly-linked-list/1) ⚡

<img src="img/linked_list_types_comparison.png" alt="Singly vs Doubly vs Circular linked list — structural comparison" width="700">

```mermaid
graph LR
    A[Node: data, prev, next] --> B[prev: null]
    A --> C[data: value]
    A --> D[next: null]

    E[Doubly Linked List] --> F[Can traverse both directions]
    E --> G[O 1 deletion with reference]
    E --> H[Can insert/delete before node]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,C,D neutral
    class E secondary
    class F,G,H neutral
```
```java
class Node {
    int data;
    Node prev; // null by default
    Node next; // null by default

    public Node(int data) {
        this.data = data;
    }
}

public class Test {
    public static void main(String[] args) {
        Node head = new Node(10);
        Node temp1 = new Node(20);
        Node temp2 = new Node(30);

        // link head & temp1
        head.next = temp1;
        temp1.prev = head;

        // link temp1 & temp2
        temp1.next = temp2;
        temp2.prev = temp1;
    }
}
```

✅ **Advantages of Doubly Linked List over Singly Linked List**

- It can be traversed in both directions.
- A given node can be deleted in O(1) time with a given reference/pointer in it.
- We can insert/delete before a given node.
- We can insert/delete from both ends in O(1) by maintaining the tail.

⚠️ **Disadvantages of Doubly Linked List over Singly Linked List**

- It takes extra space for the previous reference.
- Code becomes more complex.

---

<a id="a-insert-in-doubly-linked-list"></a>
### a. Insert in Doubly Linked List

**1. Insert at the beginning of the Doubly Linked List**
```java
private static Node insertAtBegin(Node head, int x) {
    Node node = new Node(x);
    node.next = head;
    if (head != null) {
        head.prev = node;
    }
    return node;
}
```

**2. Insert at the End of the Doubly Linked List**
```java
private static Node insertAtEnd(Node head, int x) {
    Node node = new Node(x);
    if (head == null) {
        return node;
    }
    Node curr = head;
    while (curr.next != null) {
        curr = curr.next;
    }
    curr.next = node;
    node.prev = curr;
    return head;
}
```

Problem: [Insert at the given position in a Doubly linked list](https://www.geeksforgeeks.org/problems/insert-a-node-in-doubly-linked-list/1) ⚡

```java
// insert AFTER node at 0-based position p
Node insertAtPos(Node head, int p, int x) {
    Node node = new Node(x);
    Node curr = head;
    Node prev = null;

    // traverse p+1 steps — curr lands at the node after position p
    for (int count = 0; curr != null && count <= p; count++, curr = curr.next) {
        prev = curr;
    }

    // use prev directly — curr may be null on append, curr.prev would NPE
    node.next = curr;
    node.prev = prev;
    if (prev != null) prev.next = node;
    if (curr != null) curr.prev = node;

    return head;
}
```

---

<a id="b-reverse-in-doubly-linked-list"></a>
### b. Reverse in Doubly Linked List

🔄 Reverse a Doubly Linked List. [Problem](https://www.geeksforgeeks.org/problems/reverse-a-doubly-linked-list/1) 🔥

```mermaid
flowchart TD
    A[Start: head] --> B{head == null?}
    B -->|Yes| C[Return head]
    B -->|No| D[Swap prev and next for each node]
    D --> E[Move to next node using prev]
    E --> F{More nodes?}
    F -->|Yes| D
    F -->|No| G[Return new head]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,F neutral
    class C,G success
    class D,E secondary
```

Given list: 10 <=> 20 <=> 30 <=> 40  
After Reverse: 40 <=> 30 <=> 20 <=> 10

Given list: 10  
After Reverse: 10

Given list: null  
After Reverse: null

We have to swap the references of the previous and next references.
```java
private static Node reverse(Node head) {
    Node prev = null, curr = head;
    while (curr != null) {
        Node next = curr.next;
        curr.prev = next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```

---

<a id="c-delete-in-doubly-linked-list"></a>
### c. Delete in Doubly Linked List

**1. Delete the Head (First node) of a Doubly Linked List** 🟡

Given list: 10 <=> 20 <=> 30 <=> 40  
After deleting head: 20 <=> 30 <=> 40

Given list: 10  
After deleting head: null

Given list: null  
After deleting head: null
```java
private static Node deleteHead(Node head) {
    if (head == null || head.next == null) {
        return head;
    }
    head = head.next;
    head.prev = null;
    return head;
}
```

**2. Delete the last node of a Doubly Linked List** 
```java
private static Node deleteLast(Node head) {
    if (head == null || head.next == null) {
        return null;
    }

    // Go to the last node
    Node curr = head;
    while (curr.next != null) {
        curr = curr.next;
    }

    // Remove the last node
    curr.prev.next = null;
    return head;
}
```

<details>
<summary><b>🤔 Doubt: Should we also do `curr.prev = null` after unlinking?</b></summary>

After `curr.prev.next = null`, the last node (`curr`) is unlinked from the list — nothing points to it. You might wonder if `curr.prev = null` is also needed to fully sever the link.

**In Java: No — it's unnecessary.** `curr` is a local variable. Once the method returns, it goes out of scope. Since no node in the list holds a reference to `curr` anymore, the GC will collect it automatically — whether or not `curr.prev` is nulled.

`curr.prev = null` would only matter in:
- **C/C++** — where you manage memory manually and need to `delete curr`
- Cases where `curr` is still referenced externally after the method returns

**Interview answer:** *"In Java, nulling `curr.prev` is unnecessary — the node loses all inbound references and GC handles cleanup. In C++, you'd explicitly `delete curr` after unlinking."*

---

</details>
<br/>

Time complexity: O(n). If we maintain the tail node then we don’t have to reach the last node therefore time complexity to delete the last node will be O(1) in that case. 

**2. Delete the node of a Doubly Linked List at a given index** 🟡

Problem: [Delete a given node in Doubly linked list](https://www.geeksforgeeks.org/problems/delete-node-in-doubly-linked-list/1) ⚡

```java
public Node delPos(Node head, int x) {
    if (x == 1) {
        if (head == null || head.next == null) return null;
        head.next.prev = null;
        return head.next;
    }

    Node curr = head;
    for (int count = 1; curr != null && count < x; count++, curr = curr.next) {}

    if (curr != null) {
        if (curr.prev != null) curr.prev.next = curr.next;
        if (curr.next != null) curr.next.prev = curr.prev;
    }
    return head;
}
```

---

<a id="4-circular-linked-list"></a>
## 4. Circular Linked List ⚡

🔄 In a circular linked list, the next of the last node is not null rather it points to the head (first node) of the linked list. A circular linked list can be either singly linked list or a doubly linked list. The structure of a circular linked list is the same as singly/double linked list. We will focus on the singly circular linked list.

```mermaid
graph LR
    A[Head: 10] --> B[20]
    B --> C[30]
    C --> D[15]
    D --> A

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class A primary
    class B secondary
    class C success
    class D warning
```
```java
class Node {
    int data;
    Node next; // null by default

    public Node(int data) {
        this.data = data;
    }
}

public class Test {
    public static void main(String[] args) {
        Node head = new Node(10);
        Node temp1 = new Node(20);
        Node temp2 = new Node(30);
        Node temp3 = new Node(15);
        head.next = temp1;
        temp1.next = temp2;
        temp2.next = temp3;

        // Map last node with head
        temp3.next = head;
        printList(head);
    }

    private static void printList(Node head) {
        if (head == null) {
            return;
        }
        Node curr = head;
        do {
            System.out.print(curr.data + " ");
            curr = curr.next;
        } while (curr != head);
        System.out.println();
    }
}
```

In the circular linked list also, an empty list will have `head = null`;

✅ **Advantages of Circular Linked List**

- We can traverse the whole list from any node.
- Implementation of algorithms like round robin.
- We can insert at the beginning and end by just maintaining one tail reference/pointer.

⚠️ **Disadvantages of Circular Linked List**

- Implementations of operations become complex

---

<a id="a-traversal-in-circular-linked-list"></a>
### a. Traversal in Circular Linked List

We have already traversal using the do-while loop. Let us see using a for loop.
```java
private static void printList(Node head) {
    if (head == null) {
        return;
    }
    System.out.print(head.data + " ");

    // Start from the second node
    for (Node r = head.next; r != head; r = r.next) {
        System.out.print(r.data + " ");
    }
    System.out.println();
}
```

---

<a id="b-insert-in-circular-linked-list"></a>
### b. Insert in Circular Linked List

**Insert at the beginning of the Circular Linked List**

A naive solution is to traverse till the end of the last node and change its head.
```java
private static Node insertAtBegin(Node head, int k) {
    Node node = new Node(k);
    if (head == null) {
        node.next = node;
    } else {
        // Go to last node
        Node curr = head;
        while (curr.next != head) {
            curr = curr.next;
        }
        curr.next = node;
        node.next = head;
    }

    return node;
}
```

Time complexity: O(n)

We can optimize it to O(1). One way to use tail pointer. Another way is to insert at 2nd position and swap 1st and 2nd position elements. Steps:-

- Insert element at 2nd index.
- Swap data from 1st and 2nd index.

```java
private static Node insertAtBegin(Node head, int k) {
    Node temp = new Node(k);
    if (head == null) {
        temp.next = temp;
        return temp;
    }
    // Insert at 2nd position
    temp.next = head.next;
    head.next = temp;

    // Swap 1st and 2nd elements
    int t = head.data;
    head.data = temp.data;
    temp.data = t;

    return head; 
}
```

**Insert at the End of the Circular Linked List**  
A naive solution is to find the last node and insert there.
```java
private static Node insertAtEnd(Node head, int k) {
    Node temp = new Node(k);
    if (head == null) {
        temp.next = temp;
        return temp;
    }
    Node curr = head;
    while (curr.next != head) {
        curr = curr.next;
    }
    curr.next = temp;
    temp.next = head;
    return head;
}
```

Time complexity: O(n). We can optimize it to O(1). One way is to also maintain tail pointer. Another way is to insert at 2nd node, swap 1st and 2nd node elements, and mark 2nd position as head.
```java
private static Node insertAtEnd(Node head, int k) {
    Node temp = new Node(k);
    if (head == null) {
        temp.next = temp;
        return temp;
    }
    // Insert at 2nd node
    temp.next = head.next;
    head.next = temp;

    // Swap 1st & 2nd node elements
    int t = temp.data;
    temp.data = head.data;
    head.data = t;

    // return second node as head
    return temp;
}
```

In main method, we always assign resultant as head:-
```java
head = insertAtEnd(head, 80);
printList(head);
```

---

<a id="c-delete-in-circular-linked-list"></a>
### c. Delete in Circular Linked List

**Delete Head of Circular Linked List**
```java
private static Node deleteAtBegin(Node head) {
    if (head == null || head.next == null) {
        return null;
    }

    // Replace 1st node data with 2nd node data
    head.data = head.next.data;

    // Unlink 2nd node
    head.next = head.next.next;

    return head;
}
```

Time complexity: O(1)

**Delete Kth Node of a Circular Linked List**  
Assumption: Number of nodes >= k

The problem can be divided into 2 parts:- When k = 1 & When k > 1. For k == 1 case, we will use the previous deleteAtBegin() method.
```java
private static Node deleteAtK(Node head, int pos) {
    if (head == null) {
        return null;
    }
    if (pos == 1) {
        return deleteAtBegin(head);
    }
    Node curr = head;
    for (int i = 0; i < pos - 2; i++) {
        curr = curr.next;
    }
    curr.next = curr.next.next;
    return head;
}
```

---

<a id="5-circular-doubly-linked-list"></a>
## 5. Circular Doubly Linked List ⚡

- Every node will have two pointers/references: previous and next.
- The previous of head is linked to last node.
- The next of last node is linked to head.

Advantages of circular doubly linked list

- We get all advantages of circular and doubly linked lists.
- We can access last node in constant time without maintaining extra tail pointer/references.

In insertAtEnd() do everything same as insertAtBegin() but instead of returing temp, return the head.
```java
class Node {
    int data;
    Node next; // null by default
    Node prev; // null by default

    public Node(int data) {
        this.data = data;
    }
}

public class Test {
    public static void main(String[] args) {
        Node head = new Node(10);
        Node temp1 = new Node(20);
        Node temp2 = new Node(30);
        Node temp3 = new Node(15);

        // map head with temp1
        head.next = temp1;
        temp1.prev = temp2;

        // map temp1 with temp2
        temp1.next = temp2;
        temp2.prev = temp1;

        // map temp2 with temp3
        temp2.next = temp3;
        temp3.prev = temp2;

        // make it circular
        head.prev = temp3;
        temp3.next = head;

        printList(head);

        head = insertAtBegin(head, 80);
        printList(head);

        head = insertAtEnd(head, 90);
        printList(head);
    }

    private static Node insertAtEnd(Node head, int k) {
        Node temp = new Node(k);
        if (head == null) {
            temp.next = temp;
            temp.prev = temp;
            return temp;
        }
        temp.prev = head.prev;
        temp.next = head;
        head.prev.next = temp;
        head.prev = temp;

        return head;
    }

    private static Node insertAtBegin(Node head, int k) {
        Node temp = new Node(k);
        if (head == null) {
            temp.next = temp;
            temp.prev = temp;
            return temp;
        }
        temp.prev = head.prev;
        temp.next = head;
        head.prev.next = temp;
        head.prev = temp;

        return temp;
    }

    private static void printList(Node head) {
        if (head == null) {
            return;
        }
        System.out.print(head.data + " ");

        // start from second node
        for (Node r = head.next; r != head; r = r.next) {
            System.out.print(r.data + " ");
        }
        System.out.println();
    }
}
```

---

<a id="6-insert-in-a-sorted-singly-linked-list"></a>
<a id="6-insert-in-a-sorted-singly-linked-list"></a>

## 6. Insert in a Sorted Singly Linked List ⚡

📊 **Problem Statement:** A sorted linked list and an element is given. Insert the given element such that the linked list remains sorted. 

[Problem](https://www.geeksforgeeks.org/problems/insert-in-a-sorted-list/1) ⚡

```mermaid
flowchart TD
    A[Start: head, item] --> B{head == null?}
    B -->|Yes| C[Return new node]
    B -->|No| D{item < head.data?}
    D -->|Yes| E[Insert at beginning]
    D -->|No| F[Traverse to correct position]
    F --> G[Insert node]
    G --> H[Return head]
    E --> H

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,D neutral
    class C,H success
    class E,F,G secondary
```

**Examples:**
- **Input:** `10 => 20 => 30 => 40`, `x = 25`  
  **Output:** `10 => 20 => 25 => 30 => 40`
- **Input:** `10 => 25`, `x = 5`  
  **Output:** `5 => 10 => 25`
- **Input:** `10 => 25`, `x = 30`
  **Output:** `10 => 25 => 30`

**Algorithm:**
1. If the list is empty, return a new node as the head
2. If the item is smaller than the head's data, insert at the beginning
3. Otherwise, traverse until finding a node whose next value is greater than or equal to the item
4. Insert the new node at that position by adjusting the `next` pointers

```java
public class Test {
    public static void main(String[] args) {
        Node head = new Node(10);
        Node node1 = new Node(20);
        Node node2 = new Node(30);
        Node node3 = new Node(40);
        head.next = node1;
        node1.next = node2;
        node2.next = node3;
        printList(head);

        head = sortedInsert(head, 5);
        head = sortedInsert(head, 45);
        head = sortedInsert(head, 25);
        printList(head);

        head = sortedInsert(null, 5);
        printList(head);
    }

    private static Node sortedInsert(Node head, int item) {
        Node node = new Node(item);
        if (head == null) {
            return node;
        } else if (item < head.data) {
            node.next = head;
            return node;
        }
        Node curr = head;
        while (curr.next != null && curr.next.data < item) {
            curr = curr.next;
        }
        node.next = curr.next;
        curr.next = node;
        return head;
    }

    private static void printList(Node head) {
        while (head != null) {
            System.out.print(head.data + " ");
            head = head.next;
        }
        System.out.println();
    }
}

class Node {
    int data;
    Node next;

    public Node(int data) {
        this.data = data;
    }
}
```

---

<a id="7-find-the-middle-of-linkedlist"></a>
<a id="7-find-the-middle-of-linkedlist"></a>

## 7. Find the Middle of LinkedList — LC 876 🔥🔥

🎯 **Problem Statement:** If the length of the list is odd then display the middle node element but if the length of the list is even then there will be two middle nodes so display the second middle node element. Problem: [LC 876 — Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) 🔥🔥

```mermaid
flowchart TD
    A[Start: head] --> B{head == null?}
    B -->|Yes| C[Return null]
    B -->|No| D[slow = head, fast = head]
    D --> E{fast != null && fast.next != null?}
    E -->|Yes| F["slow = slow.next<br/>fast = fast.next.next"]
    F --> E
    E -->|No| G[Return slow]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,E neutral
    class C danger
    class D,F secondary
    class G success
```

**Examples:**
- **Input:** `10 => 5 => 20 => 15 => 25`  
  **Output:** `20`
- **Input:** `10 => 5 => 20 => 15 => 25 => 30`  
  **Output:** `15`
- **Input:** `10`  
  **Output:** `10`
- **Input:** `10 => 20`  
  **Output:** `20`
- **Input:** `null`  
  **Output:** `N/A`

The naive solution is to count the number of nodes and then traverse to the middle of the count to get the middle element. But it requires two traversal. How it can be done in a single traversal?

We can do that using slow and fast references. The slow and fast references will move one & two nodes respectively in each iteration. So when the fast reference reaches the end of the linked list, the slow reference will be in the middle.

**Algorithm:**
1. Initialize two pointers `slow` and `fast`, both pointing to the head
2. Move `slow` one step and `fast` two steps in each iteration
3. When `fast` reaches the end (null or last node), `slow` is at the middle
4. Print the data at the `slow` pointer

```java
public class Test {
    public static void main(String[] args) {
        Node head = new Node(10);
        Node node1 = new Node(20);
        Node node2 = new Node(30);
        Node node3 = new Node(40);
        Node node4 = new Node(50);
        head.next = node1;
        node1.next = node2;
        node2.next = node3;
        node3.next = node4;
        printList(head);

        displayMiddleElement(head);
    }

    private static void displayMiddleElement(Node head) {
        if (head == null) {
            return;
        }
        Node slow = head;
        Node fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        System.out.println(slow.data);
    }
}
```

---

<a id="8-find-n-th-node-from-end-of-linked-list"></a>
<a id="8-find-n-th-node-from-end-of-linked-list"></a>

## 8. Find n-th Node From End of Linked List 🔥🔥

🔍 **Problem Statement:** Find the n-th node from the end of a linked list. [Problem](https://www.geeksforgeeks.org/problems/nth-node-from-end-of-linked-list/1) 🔥🔥

**① Guard phase — build the `n`-wide gap, bailing out on an empty or too-short list:**

```mermaid
flowchart LR
    A["Start: head, n"] --> B{"head == null?"}
    B -->|Yes| C["Return"]
    B -->|No| D["Move first pointer n positions"]
    D --> E{"first == null?"}
    E -->|Yes| F["Return - invalid"]
    E -->|No| G["second = head"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,E neutral
    class C success
    class F danger
    class D,G secondary
```

**② Walk phase — advance both pointers in lockstep until `first` falls off the end:**

```mermaid
flowchart LR
    G["second = head"] --> H{"first != null?"}
    H -->|Yes| I["first = first.next<br/>second = second.next"]
    I --> H
    H -->|No| J["Return second.data"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class G,I secondary
    class H neutral
    class J success
```

> `second = head` is the hinge and appears in both diagrams. The whole trick: ① fixes the **gap** at exactly `n`, ② slides that fixed-width gap to the end — so when `first` hits `null`, `second` is sitting `n` from the tail. One pass, O(1) space.

**Examples:**
- **Input:** `10 => 5 => 20 => 15 => 25`, `N = 2`  
  **Output:** `15`
- **Input:** `10 => 5 => 20`, `N = 3`  
  **Output:** `10`
- **Input:** `10 => 15`, `N = 3`  
  **Output:** `N/A`
- **Input:** `10 => 20 => 30 => 40`, `N = 1`  
  **Output:** `40`

Method-1: Using length of Linked List
We have to display the (len – N + 1)th element.

**Algorithm:**
1. Count the total number of nodes in the linked list
2. If `n > len`, the position is invalid — return
3. Traverse to the `(len - n + 1)`th node and print its data

```java
public class Test {
    public static void main(String[] args) {
        Node head = new Node(10);
        Node node1 = new Node(20);
        Node node2 = new Node(30);
        Node node3 = new Node(40);
        Node node4 = new Node(50);
        head.next = node1;
        node1.next = node2;
        node2.next = node3;
        node3.next = node4;
        printList(head);

        nthNodeFromEnd(head, 2);
    }

    private static void nthNodeFromEnd(Node head, int n) {
        if (head == null) {
            return;
        }
        int len = 0;
        for (Node curr = head; curr != null; curr = curr.next) {
            len++;
        }
        if (n > len) {
            return;
        }
        Node curr = head;
        for (int i = 1; i < len - n + 1; i++) {
            curr = curr.next;
        }
        System.out.println(curr.data);

    }
}
```

Method 2: Using Two Pointer/References

This method does not find the length of the linked list. It uses two references:- first and second.

- Move `first` reference N positions ahead
- Start `second` reference from head
- Now move both `first` and `second` references with same speed. The time when `first` reaches the end, the `second` will at the required position.

```java
int getKthFromLast(Node head, int k) {
    Node fast = head, slow = head;

    // Advance fast k-1 steps to create a gap of k between fast and slow.
    for (int i = 1; i < k && fast != null; i++) {
        fast = fast.next;
    }
    if (fast == null) return -1; // k > length of list

    // Move both until fast lands on the last node.
    // slow is then exactly k nodes from the end.
    while (fast.next != null) {
        slow = slow.next;
        fast = fast.next;
    }

    return slow.data;
}
```

---

<a id="a-delete-n-th-node-from-end-of-linked-list"></a>
### a. Delete n-th Node From End of Linked List — LC 19 🔥🔥

Given the `head` of a linked list, remove the `nth` node from the end of the list and return its head. Problem: [19](https://leetcode.com/problems/remove-nth-node-from-end-of-list/description/) 🔥🔥

**Algorithm:**
1. Create a dummy node pointing to head to handle edge cases (e.g., removing the head itself)
2. Move the `fast` pointer `n + 1` steps ahead from the dummy node
3. Move both `fast` and `slow` one step at a time until `fast` reaches the end
4. `slow.next` is now the node to remove — skip it by setting `slow.next = slow.next.next`

```java
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode dummy = new ListNode(0);
        dummy.next = head;
        ListNode fast = dummy;
        ListNode slow = dummy;

        // Move fast pointer n + 1 steps ahead
        for (int i = 1; i <= n + 1; i++) {
            fast = fast.next;
        }

        // Move both fast and slow pointers until fast reaches the end
        while (fast != null) {
            slow = slow.next;
            fast = fast.next;
        }

        // Remove the nth node from the end
        slow.next = slow.next.next;

        // Return the head of the modified list
        return dummy.next;
    }
}
```

<details>
<summary><b>🤔 Doubt: Why move fast n+1 steps and not n?</b></summary>

We need `slow` to stop **one before** the target (to do `slow.next = slow.next.next`), not AT it.

**Trace — list `dummy→1→2→3→4→5→null`, n=2 (delete node 4):**

After moving `fast` **n+1 = 3** steps from dummy:
```
dummy → 1 → 2 → 3 → 4 → 5 → null
↑slow            ↑fast
```
Gap = 3. Move both until `fast == null`:
```
Step 1:  slow→1,  fast→4
Step 2:  slow→2,  fast→5
Step 3:  slow→3,  fast→null  ← stop
```
`slow` is at node 3 — one before target. ✅

**If we had moved fast only n=2 steps:**
```
dummy → 1 → 2 → 3 → 4 → 5 → null
↑slow        ↑fast
```
Gap = 2. Move both until `fast == null` → `slow` lands ON node 4 (the target itself). No `prev` pointer — can't delete. ✗

**Why dummy helps when n == length (deleting head):**
`slow` needs to reach position 0 (before head). Dummy gives slow that extra room — `slow` stops at dummy, and `dummy.next = dummy.next.next` removes the original head cleanly.

**One-line rule:** want `slow` one before target → advance `fast` one extra step → use `n+1`.

---

</details>
<br/>

<details>
<summary><b>🤔 Doubt: The <code>gap = n</code> sibling variant — never guess the boundaries again</b></summary>

**You want `slow` to stop on the predecessor of the node you delete.** Then `slow.next = slow.next.next` removes it. Everything follows from that one goal.

- The deleted node is the **n-th from the end**.
- The **last node is the 1st from the end**. The predecessor of the target is the **(n+1)-th from the end**.
- Anchor the walk on `fast` reaching the **last node** (`fast.next == null`). At that instant:
  - `fast` is on the **1st-from-end**,
  - you want `slow` on the **(n+1)-th-from-end**,
  - so the gap = (n+1) − 1 = **n**.

**Rule: create a gap of exactly `n`, then lockstep until `fast` sits on the last node.**

```java
// gap = n  →  advance fast n steps from dummy
while (count < n) { fast = fast.next; count++; }   // ✅ boundary is correct
// stop when fast is ON the last node
while (fast.next != null) { fast = fast.next; slow = slow.next; }
```

**Two correct families — pick one, never mix:**

| Variant | Advance fast | Stop condition | `fast` ends |
|---|---|---|---|
| `gap = n` (this one) | `n` steps | `fast.next == null` | **on** the last node |
| `gap = n+1` (block above) | `n+1` steps | `fast == null` | **past** the last node |

Both land `slow` on the predecessor. Mixing them (gap `n` + stop `fast == null`, or gap `n+1` + stop `fast.next == null`) is the classic off-by-one. Lock onto one rule and the guessing disappears.

---

</details>
<br/>

---

<a id="b-delete-the-middle-node-of-a-linked-list"></a>
### b. Delete the Middle Node of a Linked List 🔥

You are given the head of a linked list. Delete the middle node, and return the head of the modified linked list. Problem: [2095](https://leetcode.com/problems/delete-the-middle-node-of-a-linked-list/) 🔥

**Algorithm:**
1. Use a dummy node before head — both slow and fast start at dummy
2. Move fast two steps and slow one step until `fast.next` or `fast.next.next` is null
3. `slow` is now just before the middle — skip it: `slow.next = slow.next.next`
4. No explicit null guard needed — single node case handled naturally by the loop condition

```java
class Solution {
    public ListNode deleteMiddle(ListNode head) {
        ListNode dummy = new ListNode(0);
        dummy.next = head;
        ListNode slow = dummy, fast = dummy;

        // fast moves 2 steps, slow moves 1 step
        // when fast can't move 2 more steps, slow is just before the middle
        while (fast.next != null && fast.next.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }

        // skip the middle node
        slow.next = slow.next.next;
        return dummy.next;
    }
}
```

<details>
<summary><b>🤔 Doubt: Why different loop conditions in §7 and §8b?</b></summary>

The difference comes down to **where slow needs to land** and **where both pointers start**.

| | §7 Find Middle | §8b Delete Middle |
|---|---|---|
| Both start at | `head` | `dummy` |
| Goal for slow | AT middle | ONE BEFORE middle |
| Condition | `fast != null && fast.next != null` | `fast.next != null && fast.next.next != null` |

**Trace n=5 — §7, start from head:**
```
Iter 1: slow→2, fast→3
Iter 2: slow→3, fast→5
Check:  fast(5)≠null, fast.next=null → stop
slow = 3 ✓ (AT middle)
```

**Trace n=5 — §8b, start from dummy:**
```
Iter 1: fast.next(1)≠null, fast.next.next(2)≠null → slow→1, fast→2
Iter 2: fast.next(3)≠null, fast.next.next(4)≠null → slow→2, fast→4
Check:  fast.next(5)≠null, fast.next.next=null → stop
slow = 2 ✓ (ONE BEFORE middle node 3)
```

**What if §8b used §7's condition? (n=5, both start from dummy):**
```
Iter 1: slow→1, fast→2
Iter 2: slow→2, fast→4
Iter 3: fast(4)≠null, fast.next(5)≠null → slow→3, fast→null
Check:  fast=null → stop
slow = 3 = AT middle — can't delete, no prev pointer ✗
```

**Can §8b use §7's condition?** Yes — start `fast` at `head`, `slow` at `dummy`. The 1-step offset compensates:
```java
ListNode slow = dummy, fast = head; // fast one step ahead
while (fast != null && fast.next != null) { ... }
```
Trade-off: familiar condition but asymmetric start (easy to forget under pressure) vs unfamiliar condition but symmetric start (both at dummy). **Prefer original** — symmetric setup is harder to get wrong.

> `fast.next != null && fast.next.next != null` stops **one iteration earlier** — fast can't reach the last node, so slow hasn't advanced as far → lands one before the middle instead of at it.

---

</details>
<br/>

<details>
<summary><b>💡 Insight: Two-pointer gap — where should slow stop?</b></summary>

All three problems (§8, §8a, §8b) use the same two-pointer gap technique. The only variation is driven by one question:

> **Do I need slow AT the target node, or ONE BEFORE it?**

- **At the target** → reading a value → land slow on it
- **One before the target** → deleting → need `slow.next = slow.next.next`

**How the gap works:**

When fast "hits the wall" (last node or null), slow is exactly `gap` positions behind.

`gap = distance between fast's stop and slow's desired stop`

**All three problems mapped:**

| Problem | Slow lands | Start from | Advance fast first | Stop condition |
|---|---|---|---|---|
| §8 Find kth from end | AT kth node | head | `k-1` steps | `fast.next == null` |
| §8a Delete kth from end | ONE BEFORE kth | dummy | `k+1` steps | `fast == null` |
| §8b Delete middle | ONE BEFORE middle | dummy | none (ratio-based) | `fast.next == null && fast.next.next == null` |

**Why dummy for §8a?**

Slow needs to reach position 0 (before head) when `k == length` (deleting head itself). Starting from dummy gives slow that extra one position of room.

**Why `k+1` steps in §8a but `k-1` steps in §8?**

- §8: fast stops at last node (1 step before null). Gap = k-1 → slow is k-1 behind last = kth from end ✓
- §8a: fast stops at null (past end). Gap = k+1 from dummy → slow lands one before kth from end ✓
- Both are equivalent — the dummy + 2 extra steps cancel out to the same result.

**One-line rule:**

> Need one before? → use dummy. The dummy shifts slow back by one automatically.

---

</details>
<br/>

---

<a id="9-reverse-a-linked-list"></a>
<a id="9-reverse-a-linked-list"></a>

## 9. Reverse a Linked List 🔥🔥

🔄 **Problem Statement:** Reverse a linked list. Problem: [206](https://leetcode.com/problems/reverse-linked-list/) 🔥🔥

```mermaid
flowchart TD
    A[Start: head] --> B[prev = null, curr = head]
    B --> C{curr != null?}
    C -->|Yes| D[next = curr.next]
    D --> E[curr.next = prev]
    E --> F[prev = curr]
    F --> G[curr = next]
    G --> C
    C -->|No| H[Return prev]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B neutral
    class C neutral
    class D,E,F,G secondary
    class H success
```

**Examples:**
- **Input:** `10 => 20 => 30 => 40`  
  **Output:** `40 => 30 => 20 => 10`
- **Input:** `10`  
  **Output:** `10`
- **Input:** `null`  
  **Output:** `null`

The naive solution is to copy linked list to an ArrayList and then place elements into the linked list in reverse order.

**Algorithm:**
1. Traverse the linked list and store all node values in an ArrayList
2. Traverse the linked list again, replacing each node's data with the last element of the ArrayList (removing from the end)
3. The list is now reversed by swapping data, not links

```java
import java.util.ArrayList;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        Node head = new Node(10);
        Node node1 = new Node(20);
        Node node2 = new Node(30);
        Node node3 = new Node(40);
        Node node4 = new Node(50);
        head.next = node1;
        node1.next = node2;
        node2.next = node3;
        node3.next = node4;
        printList(head);

        head = reverse(head);
        printList(head);
    }

    private static Node reverse(Node head) {
        List<Integer> arr = new ArrayList<>();
        for (Node curr = head; curr != null; curr = curr.next) {
            arr.add(curr.data);
        }
        for (Node curr = head; curr != null; curr = curr.next) {
            curr.data = arr.remove(arr.size() - 1);
        }
        return head;
    }
}
```

Output:-  
10 20 30 40 50  
50 40 30 20 10

**Time Complexity:** O(n)  
**Space Complexity:** O(n) (requires two traversals)

The efficient solution is to change the link instead of changing the data.

<img src="img/linked_list_reversal_steps.png" alt="Iterative linked list reversal — prev/curr/next pointer steps" width="700">

**Algorithm:**
1. Initialize `prev = null` and `curr = head`
2. For each node, save `curr.next`, then reverse the pointer by setting `curr.next = prev`
3. Move `prev` and `curr` one step forward
4. When `curr` becomes null, `prev` is the new head of the reversed list

```java
private static Node reverse(Node head) {
    Node prev = null;
    Node curr = head;
    while (curr != null) {
        Node next = curr.next;  // Store next node
        curr.next = prev;       // Reverse current node's pointer
        prev = curr;            // Move pointers one position ahead
        curr = next;
    }
    return prev; // prev is the new head of the reversed list
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

**Recursive Approach-1**
```java
private static Node reverse(Node head) {
    if (head == null || head.next == null) {
        return head;
    }
    Node rest_head = reverse(head.next);
    Node rest_tail = head.next;
    rest_tail.next = head;
    head.next = null;
    return rest_head;
}
```

**Recursive Approach-2**
```java
private static Node reverse(Node current, Node prev) {
    if (current == null) {
        return prev;
    }
    Node next = current.next;
    current.next = prev;
    return reverse(next, current);
}
```

---

<a id="a-reverse-linked-list-ii"></a>
### a. Reverse Linked List II 🔥🔥

> [92 — Reverse Linked List II](https://leetcode.com/problems/reverse-linked-list-ii/) 🔥🔥  
> 🎥 [Video walkthrough](https://www.youtube.com/watch?v=oDL8vuu2Q0E)

Given the head of a singly linked list and integers `left` and `right` (`left <= right`), reverse only the nodes from position `left` to `right` (1-indexed) and return the modified list.

**Example:**
- **Input:** `1 → 2 → 3 → 4 → 5`, left = 2, right = 4
- **Output:** `1 → 4 → 3 → 2 → 5`

> 💡 **Key Insight — reverse & reconnect:** Reuse the §9 `prev/curr/next` reversal **verbatim** on the sub-list, then patch the two seams. Capture `segTail` (the first node of the segment) **before** reversing — after reversal it is the segment's *tail*. This is the same skeleton as §15 Reverse Nodes in k-Group, just with one group instead of a loop.

> ⚠️ **Where this actually breaks:** not the reversal loop — that's §9, already muscle memory. It's the seams. Forgetting to capture `segTail` before the loop, or wiring the two final lines in the wrong direction, is the whole failure mode. Drill those two lines, not the reversal.

```mermaid
flowchart LR
    A["dummy→1→2→3→4→5<br/>left=2, right=4"] --> B["groupPrev@1<br/>curr = segTail @2"]
    B --> C["Reverse 3 nodes<br/>prev@4, curr@5<br/>segment: 4→3→2"]
    C --> D["groupPrev.next = prev<br/>segTail.next = curr"]
    D --> E["1→4→3→2→5 ✅"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,C,D secondary
    class E success
```

**Algorithm:**
1. Create `dummy → head`; advance `groupPrev` to the `(left-1)`th node
2. `curr = groupPrev.next`; capture `segTail = curr` — this node becomes the segment's tail
3. Run the standard three-pointer reversal for exactly `right - left + 1` nodes
4. Patch both seams: `groupPrev.next = prev` (new segment head) and `segTail.next = curr` (rest of the list)

```java
class Solution {
    public ListNode reverseBetween(ListNode head, int left, int right) {
        ListNode dummy = new ListNode(0);
        dummy.next = head;

        // 1. walk to the node just before the segment
        ListNode groupPrev = dummy;
        for (int i = 0; i < left - 1; i++) groupPrev = groupPrev.next;

        // 2. first node of the segment — becomes its TAIL after reversal
        ListNode curr = groupPrev.next;
        ListNode segTail = curr;

        // 3. standard §9 reversal, bounded to (right - left + 1) nodes
        ListNode prev = null;
        for (int i = 0; i < right - left + 1; i++) {
            ListNode next = curr.next;
            curr.next = prev;
            prev = curr;
            curr = next;
        }

        // 4. patch the two seams
        groupPrev.next = prev;   // left seam  → new segment head
        segTail.next = curr;     // right seam → rest of the list

        return dummy.next;
    }
}
```

**⚡ Time Complexity:** O(right) — `left-1` steps to position, then `right-left+1` to reverse  
**💾 Auxiliary Space:** O(1) — in-place pointer surgery

> 🧩 **No `left == right` guard needed.** The general path handles it: the loop runs once, reverses a single node into itself, and the two seam writes restore the original links. Adding a guard is dead code.

<details>
<summary><b>💡 Insight: Alternative — head insertion (and why it isn't the default here)</b></summary>

Advance `pre` to the node just before `left`, then `right - left` times: detach `cur.next` and re-insert it directly after `pre`. `cur` never moves — it sinks to become the tail while each iteration prepends the next node in front of it. The list is **never severed**.

```java
class Solution {
    public ListNode reverseBetween(ListNode head, int left, int right) {
        ListNode dummy = new ListNode(0);
        dummy.next = head;
        ListNode pre = dummy;

        for (int i = 0; i < left - 1; i++) pre = pre.next;

        ListNode cur = pre.next;
        for (int i = 0; i < right - left; i++) {
            ListNode next = cur.next;
            cur.next = next.next;   // detach next from chain
            next.next = pre.next;   // next now points to current reversed head
            pre.next = next;        // pre.next → next (new head of reversed portion)
        }
        return dummy.next;
    }
}
```

Same O(right) time, O(1) space, and one fewer iteration — but **not the default**, for two reasons:

| | Reverse & reconnect | Head insertion |
|---|---|---|
| Pointer writes per iteration | 1 | 3 |
| Re-derivable at a whiteboard? | ✅ reverse the chunk, then ask what points in and what points out | ❌️ the 3-line body order must be *recalled*; blank on it and you stall |
| Transfers to §15 (k-Group) | ✅ identical skeleton, looped per group | ❌️ does not generalize cleanly |

An approach you can rebuild from a drawing beats one you have to remember. Head insertion is worth knowing as a follow-up ("can you do it without breaking the list?"), not as the answer you lead with.

---

</details>
<br/>

---

<a id="10-remove-duplicates-from-a-sorted-linked-list"></a>
<a id="10-remove-duplicates-from-a-sorted-linked-list"></a>

## 10. Remove Duplicates from a Sorted Linked List 🔥

🧹 **Problem Statement:** Remove duplicates from a sorted linked list. Problem: [83](https://leetcode.com/problems/remove-duplicates-from-sorted-list/description/) 🔥

```mermaid
flowchart TD
    A[Start: head] --> B[curr = head]
    B --> C{curr != null && curr.next != null?}
    C -->|Yes| D{curr.data == curr.next.data?}
    D -->|Yes| E[curr.next = curr.next.next]
    D -->|No| F[curr = curr.next]
    E --> C
    F --> C
    C -->|No| G[End]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B secondary
    class C,D neutral
    class E,F secondary
    class G success
```

**Input:** `10 => 20 => 20 => 30 => 30 => 30`  
**Output:** `10 => 20 => 30`
```java
class Solution {
    public ListNode deleteDuplicates(ListNode head) {
        ListNode curr = head;
        while (curr != null && curr.next != null) {
            if (curr.val == curr.next.val) {
                curr.next = curr.next.next;
            } else {
                curr = curr.next;
            }
        }
        return head;
    }
}
```

**⚡ Time Complexity:** O(N)    
**💾 Auxiliary Space:** O(1)

---

<a id="a-remove-duplicates-sorted-ii"></a>
### a. Remove Duplicates (Sorted) II 🔥

**🎯 Problem:** [LeetCode 82 — Remove Duplicates from Sorted List II](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/description/) 🔥

> 🧹 Given the `head` of a sorted linked list, delete all nodes that have duplicate numbers, leaving only distinct numbers from the original list. Return the linked list sorted as well.

**📊 Example:**
- **Input:** head = [1,2,3,3,4,4,5]
- **Output:** [1,2,5]

> 💡 **Key Insight:** Unlike the previous problem, we must delete *both* elements if they are duplicates. Because the very first node `head` might be a duplicate and need to be removed, we must use a **Dummy Node** to safely execute this and return `dummy.next` at the end. We use two pointers: `prev` points to the last known distinct node, and `curr` scans ahead to group over duplicates.

```java
class Solution {
    public ListNode deleteDuplicates(ListNode head) {
        ListNode dummy = new ListNode(0, head);
        ListNode prev = dummy;
        ListNode cur = head;

        while (cur != null) {
            // fast-forward cur to the last node of the current duplicate block
            while (cur.next != null && cur.val == cur.next.val) {
                cur = cur.next;
            }
            // prev.next == cur means cur never moved → no duplicates → advance prev
            // prev.next != cur means duplicates found → wire prev around the whole block
            if (prev.next == cur) {
                prev = cur;
            } else {
                prev.next = cur.next;
            }
            cur = cur.next;
        }

        return dummy.next;
    }
}
```

**⚡ Time Complexity:** O(N) where N is the number of nodes. We do a single pass.  
**💾 Auxiliary Space:** O(1) using just a few pointers.

---

<a id="b-remove-duplicates-unsorted"></a>
### b. Remove Duplicates (Unsorted)

**🎯 Problem:** [GFG — Remove duplicates from an unsorted linked list](https://www.geeksforgeeks.org/problems/remove-duplicates-from-an-unsorted-linked-list/1) ⚡

> 🧹 Given an unsorted linked list of N nodes. The task is to remove duplicate elements from this unsorted Linked List. When a value appears in multiple nodes, the node which appeared first should be kept, all other duplicates are to be removed.

**📊 Example:**
- **Input:** head = [5, 2, 2, 4]
- **Output:** [5, 2, 4]

> 💡 **Key Insight:** Since the list is unsorted, we can't efficiently compare adjacent nodes. Instead, we use a **HashSet** to keep track of the values we have already seen. As we traverse, if the *next* node's value is already in the set, we skip over it (`curr.next = curr.next.next`). Otherwise, we add it to the set and step forward.

```java
class Solution {
    public Node removeDuplicates(Node head) {
        // Base case: If the list is empty or has only 1 node, there are no duplicates.
        if (head == null || head.next == null) {
            return head;
        }
        
        HashSet<Integer> seen = new HashSet<>();
        seen.add(head.data);
        
        Node curr = head;
        while (curr.next != null) {
            if (seen.contains(curr.next.data)) {
                // Duplicate found, bypass it
                curr.next = curr.next.next;
            } else {
                // Not seen yet, add to set and advance pointer
                seen.add(curr.next.data);
                curr = curr.next;
            }
        }
        
        return head;
    }
}
```

**⚡ Time Complexity:** O(N) since we traverse the list exactly once, and HashSet operations are O(1) mostly.  
**💾 Auxiliary Space:** O(N) because, in the worst case (all unique elements), we store N items in the HashSet.

---

<a id="11-delete-a-node-with-only-a-pointer-given-to-it"></a>
<a id="11-delete-a-node-with-only-a-pointer-given-to-it"></a>

## 11. Delete a Node with Only a Pointer Given to It 🔥

🗑️ You are given address or reference of a random node of a linked list, you have to delete this node. Problem: [237. Delete a Given Node](https://leetcode.com/problems/delete-node-in-a-linked-list/) 🔥. Points to consider:-

- You will not be given access to the first node of head.
- It is guaranteed that the given node node is not the last node in the linked list.

> ⚠️ **Constraint relied upon:** The problem guarantees the given node is **never the last node** — so `node.next` is always non-null. This solution relies on that constraint. If `node.next` were null, line 1 would throw a `NullPointerException`.

```java
class Solution {
    public void deleteNode(ListNode node) {
        // It is not the last node
        // copy the data of next node
        node.val = node.next.val;
        // unlink the next node
        node.next = node.next.next;
    }
}
```

---

<a id="12-pairwise-swap-nodes-of-a-linked-list"></a>
<a id="12-pairwise-swap-nodes-of-a-linked-list"></a>

## 12. Pairwise Swap Nodes of a Linked List — LC 24 ⚡

> [24 — Swap Nodes in Pairs](https://leetcode.com/problems/swap-nodes-in-pairs/description/) ⚡

🔄 Input: 1=>2=>3=>4=>5=>6  
Output: 2=>1=>4=>3=>6=>5

**⬛ Before Swap**
```mermaid
graph LR
    A["1"] --> B["2"] --> C["3"] --> D["4"] --> E["5"] --> F["6"]

    classDef n1 fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef n2 fill:#0891B2,stroke:#0891B2,color:#fff
    classDef n3 fill:#059669,stroke:#059669,color:#fff
    classDef n4 fill:#D97706,stroke:#D97706,color:#fff
    classDef n5 fill:#DC2626,stroke:#DC2626,color:#fff
    classDef n6 fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A n1
    class B n2
    class C n3
    class D n4
    class E n5
    class F n6
```

**✅ After Pairwise Swap**
```mermaid
graph LR
    G["2"] --> H["1"] --> I["4"] --> J["3"] --> K["6"] --> L["5"]

    classDef n1 fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef n2 fill:#0891B2,stroke:#0891B2,color:#fff
    classDef n3 fill:#059669,stroke:#059669,color:#fff
    classDef n4 fill:#D97706,stroke:#D97706,color:#fff
    classDef n5 fill:#DC2626,stroke:#DC2626,color:#fff
    classDef n6 fill:#3B82F6,stroke:#3B82F6,color:#fff

    class H n1
    class G n2
    class J n3
    class I n4
    class L n5
    class K n6
```

Input: 1=>2=>3=>4=>5  
Output: 2=>1=>4=>3=>5

If there are odd nodes, keep swapping them and leave the last node as it is.
```java
public class Test {
    static class ListNode {
        int data;
        ListNode next;

        public ListNode(int data) {
            this.data = data;
        }
    }

    public static void main(String[] args) {
        ListNode head = new ListNode(10);
        ListNode node1 = new ListNode(20);
        ListNode node2 = new ListNode(30);
        ListNode node3 = new ListNode(40);
        ListNode node4 = new ListNode(50);
        head.next = node1;
        node1.next = node2;
        node2.next = node3;
        node3.next = node4;

        printList(head);
        pairWiseSwap(head);
        printList(head);
    }

    private static void pairWiseSwap(ListNode head) {
        ListNode curr = head;
        while (curr != null && curr.next != null) {
            int t = curr.data;
            curr.data = curr.next.data;
            curr.next.data = t;
            curr = curr.next.next;
        }
    }
}
```

⏱️ **Time:** O(n) — but since this swaps `int` values, it's fine for primitives. If nodes hold large objects, data copying is costly. Use link-swapping approaches below instead.  
💾 **Space:** O(1)

**2. Recursive Approach (Cleanest — preferred in interviews)**

Each call handles one pair and recurses on the rest.

```java
public ListNode swapPairs(ListNode head) {
    if (head == null || head.next == null) return head;
    ListNode second = head.next;
    head.next = swapPairs(second.next); // recurse on remaining pairs
    second.next = head;                 // swap: second points back to first
    return second;                      // second is new head of this pair
}
```

Dry-run: `1 → 2 → 3 → 4 → null`

```
swapPairs(1)
  second = 2
  head.next = swapPairs(3)
                second = 4
                head.next = swapPairs(null) = null
                4.next = 3
                return 4   →  4 → 3 → null
  1.next = 4 → 3 → null
  2.next = 1
  return 2   →  2 → 1 → 4 → 3 → null  ✅
```

⏱️ **Time:** O(n)  
💾 **Space:** O(n) — call stack depth n/2 recursive frames

**3. Iterative — Dummy Node (link swap, preferred)**

Uses a dummy node so every pair is handled uniformly inside the loop — no special-casing for the first pair.

```java
public ListNode swapPairs(ListNode head) {
    ListNode dummy = new ListNode(0);
    dummy.next = head;
    ListNode prev = dummy;

    while (prev.next != null && prev.next.next != null) {
        ListNode first = prev.next;
        ListNode second = prev.next.next;
        first.next = second.next;  // first skips over second
        second.next = first;       // second points back to first
        prev.next = second;        // connect previous pair to new head of this pair
        prev = first;              // advance prev to end of swapped pair
    }
    return dummy.next;
}
```

⏱️ **Time:** O(n)  
💾 **Space:** O(1)

---

<a id="add-two-numbers"></a>
## 12.1 Add Two Numbers (LC 2) 🔥🔥

Problem: [2 — Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) 🔥🔥

You are given two non-empty linked lists representing two non-negative integers stored in **reverse order** (ones digit first). Add the two numbers and return the sum as a linked list in the same format.

**Example:**
- **Input:** `l1 = 2→4→3`, `l2 = 5→6→4` (i.e., 342 + 465)
- **Output:** `7→0→8` (i.e., 807)

> 💡 **Key Insight — Dummy node + carry loop:** Walk both lists in sync, summing digit-by-digit with a `carry`. A dummy head gives a stable anchor for the result list — no special-casing for the first node. The loop continues even after both lists are exhausted as long as `carry > 0` (handles cases like 99 + 1 = 100).

```mermaid
flowchart LR
    A["l1: 2→4→3<br/>l2: 5→6→4"] --> B["2+5=7, carry=0<br/>node(7)"]
    B --> C["4+6=10, carry=1<br/>node(0)"]
    C --> D["3+4+1=8, carry=0<br/>node(8)"]
    D --> E["7→0→8 ✅"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,C,D secondary
    class E success
```

**Algorithm:**
1. Create `dummy` head; set `curr = dummy`, `carry = 0`
2. While `l1 != null || l2 != null || carry != 0`:
   - `sum = carry + (l1 digit if present) + (l2 digit if present)`
   - Append node with `sum % 10`; update `carry = sum / 10`; advance non-null list pointers
3. Return `dummy.next`

```java
class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        int carry = 0;

        while (l1 != null || l2 != null || carry != 0) {
            int sum = carry;
            if (l1 != null) { sum += l1.val; l1 = l1.next; }
            if (l2 != null) { sum += l2.val; l2 = l2.next; }
            carry = sum / 10;
            curr.next = new ListNode(sum % 10);
            curr = curr.next;
        }

        return dummy.next;
    }
}
```

**⚡ Time Complexity:** O(max(m, n)) — single pass through both lists  
**💾 Auxiliary Space:** O(max(m, n)) — result list length

---

<a id="13-merge-two-sorted-linkedlist"></a>
<a id="13-merge-two-sorted-linkedlist"></a>

## 13. Merge Two Sorted LinkedList — LC 21 🔥🔥

🔀 Merge two sorted linked lists and the resultant linked list should be sorted. Problem: [21 — Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/description/) 🔥🔥

<img src="img/linked_list_merge_sorted.png" alt="Merging 10→15→25 with 9→18→20→27 — step-by-step compares and merged list" width="700">

**Algorithm:**
1. Handle edge cases: if either list is null, return the other
2. Compare the heads of both lists; the smaller one becomes the merged list's head
3. Iterate through both lists, always appending the node with the smaller value to the merged list
4. When one list is exhausted, attach the remaining nodes of the other list

**① Base cases — an empty list means the other one is already the answer:**

```mermaid
flowchart LR
    A["Start: head1, head2"] --> B{"head1 == null?"}
    B -->|Yes| C["Return head2"]
    B -->|No| D{"head2 == null?"}
    D -->|Yes| E["Return head1"]
    D -->|No| PICK["Both non-empty<br/>→ pick a head (see ②)"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,D neutral
    class C,E success
    class PICK primary
```

**② Merge — choose the smaller head, then splice the rest in the same way:**

```mermaid
flowchart LR
    F{"head1.data &lt; head2.data?"} -->|Yes| G["head = head1, head1 = head1.next"]
    F -->|No| H["head = head2, head2 = head2.next"]
    G --> I["Merge remaining nodes"]
    H --> I
    I --> J["Return merged head"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class F neutral
    class G,H,I secondary
    class J success
```

> ① is the termination check, ② is the recurrence. `Merge remaining nodes` re-enters at ① — which is why the two base cases must come first, and why the same shape works whether you write this iteratively with a dummy node or recursively.
```java
public class Test {
    static class Node {
        int data;
        Node next;

        public Node(int data) {
            this.data = data;
        }
    }

    public static void main(String[] args) {
        Node head1 = new Node(10);
        Node node1 = new Node(15);
        Node node2 = new Node(25);
        head1.next = node1;
        node1.next = node2;

        Node head2 = new Node(9);
        Node nodeB1 = new Node(18);
        Node nodeB2 = new Node(20);
        Node nodeB3 = new Node(27);
        head2.next = nodeB1;
        nodeB1.next = nodeB2;
        nodeB2.next = nodeB3;

        System.out.println("List 1:");
        printList(head1);
        System.out.println("List 2:");
        printList(head2);

        Node mergedHead = merge(head1, head2);
        System.out.println("Merged List:");
        printList(mergedHead);
    }

    private static Node merge(Node head1, Node head2) {
        // Corner cases
        if (head1 == null) {
            return head2;
        } else if (head2 == null) {
            return head1;
        }

        // Initialize the head of the merged list
        Node head;
        if (head1.data < head2.data) {
            head = head1;
            head1 = head1.next;
        } else {
            head = head2;
            head2 = head2.next;
        }

        Node curr = head;

        // Merge the lists
        while (head1 != null && head2 != null) {
            if (head1.data < head2.data) {
                curr.next = head1;
                head1 = head1.next;
            } else {
                curr.next = head2;
                head2 = head2.next;
            }
            curr = curr.next;
        }

        // Attach the remaining nodes
        if (head1 != null) {
            curr.next = head1;
        } else {
            curr.next = head2;
        }

        return head;
    }

    private static void printList(Node head) {
        for (Node curr = head; curr != null; curr = curr.next) {
            System.out.print(curr.data + " ");
        }
        System.out.println();
    }
}
```

Time complexity O(m + n) where m and n are the length of the lists, auxiliary space O(1).

---

<a id="a-merge-k-sorted-lists"></a>
### a. Merge K Sorted Lists 🔥🔥

> [23 — Merge K Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) 🔥🔥

Given an array of `k` sorted linked lists, merge them all into one sorted linked list.

**Example:**
- **Input:** `[[1→4→5], [1→3→4], [2→6]]`
- **Output:** `1→1→2→3→4→4→5→6`

> 💡 **Key Insight:** A min-heap (PriorityQueue) of size ≤ k always gives the global minimum in O(log k). Seed with each list's head. Each poll → append to result → push `node.next`. Compared to pairwise merge O(kN), this is O(N log k).

```mermaid
flowchart TD
    A["PQ: {1(L1), 1(L2), 2(L3)}"] --> B["Poll 1(L1) → result<br/>Push 4(L1)"]
    B --> C["PQ: {1(L2), 2(L3), 4(L1)}<br/>Poll 1(L2) → result<br/>Push 3(L2)"]
    C --> D["Continue until PQ empty → merged list ✅"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,C secondary
    class D success
```

**Algorithm:**
1. Seed PriorityQueue (min-heap by `val`) with non-null head of each list
2. Poll minimum node → append to result → push `node.next` if non-null
3. Return `dummy.next`

```java
class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        PriorityQueue<ListNode> pq = new PriorityQueue<>((a, b) -> a.val - b.val);
        for (ListNode node : lists) {
            if (node != null) pq.offer(node);
        }
        ListNode dummy = new ListNode(0), cur = dummy;
        while (!pq.isEmpty()) {
            ListNode node = pq.poll();
            cur.next = node;
            cur = cur.next;
            if (node.next != null) pq.offer(node.next);
        }
        return dummy.next;
    }
}
```

**⚡ Time Complexity:** O(N log k) where N = total nodes, k = number of lists  
**💾 Auxiliary Space:** O(k) for the heap

> 🔗 **Cross-reference:** See `14_Binary_Heap.md` for PriorityQueue internals and sift-down O(log k) mechanics.

---

<a id="14-palindrome-linked-list"></a>
<a id="14-palindrome-linked-list"></a>

## 14. Palindrome Linked List 🔥

🔄 Check whether the given linked list is palindrome or not. Problem: [234](https://leetcode.com/problems/palindrome-linked-list/) 🔥

```mermaid
flowchart TD
    A[Start: head] --> B[Find middle using slow/fast]
    B --> C[Reverse second half]
    C --> D[Compare first half with reversed second half]
    D --> E{All match?}
    E -->|Yes| F[Palindrome: Yes]
    E -->|No| G[Palindrome: No]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,C,D secondary
    class E neutral
    class F success
    class G danger
```

Input: R => A => D => A => R  
Output: Yes

Input: P => R => O => G => R => A => M  
Output: No
```java
public class Test {
    static class Node {
        char data;
        Node next;

        public Node(char data) {
            this.data = data;
        }
    }

    public static void main(String[] args) {
        Node list1 = arrayToList("RADAR".toCharArray());
        Node list2 = arrayToList("program".toCharArray());
        printList(list1);
        printList(list2);
        System.out.println(isPalindrome(list1));
        System.out.println(isPalindrome(list2));
    }

    private static boolean isPalindrome(Node list) {
        return false;
    }

    private static Node arrayToList(char[] arr) {
        if (arr == null || arr.length == 0) {
            return null;
        }
        Node node = new Node(arr[0]);
        Node head = node, curr = head;
        for (int i = 1; i < arr.length; i++) {
            curr.next = new Node(arr[i]);
            curr = curr.next;
        }
        return head;
    }

    private static void printList(Node head) {
        for (Node curr = head; curr != null; curr = curr.next) {
            System.out.print(curr.data + " ");
        }
        System.out.println();
    }
}
```

💡 A naive solution is to use the stack data structure. Put all the values from the linked list into the stack. Now remove items from the stack and traverse the linked list from the beginning. Compare both popped items and linked list elements.

**Algorithm:**
1. Push all node values onto a stack (which reverses the order)
2. Traverse the list again from the head, popping from the stack and comparing with each node's data
3. If any mismatch is found, it is not a palindrome; if all match, it is

```java
private static boolean isPalindrome(Node list) {
    Deque<Character> stack = new ArrayDeque<>();

    // Push all nodes data onto the stack
    for (Node curr = list; curr != null; curr = curr.next) {
        stack.push(curr.data);
    }

    // Pop from the stack and compare with nodes data
    for (Node curr = list; curr != null; curr = curr.next) {
        if (stack.pop() != curr.data) {
            return false;
        }
    }

    return true;
}
```

Time complexity and auxiliary space O(n).

⚡ Let us see how it can be done in O(1) auxiliary space. The idea is to reverse the list from mid to end and then compare from beginning and mid elements.

**Algorithm:**
1. Find the middle of the list using the slow/fast pointer technique
2. Reverse the second half of the list starting from the middle node
3. Compare nodes from the beginning and from the reversed second half
4. If all corresponding values match, the list is a palindrome

```java
private static boolean isPalindrome(Node list) {
    Node fast = list, slow = list;

    // Move slow to the middle and fast to the end of the list
    // (same slow/fast pointer technique as §7 Find the Middle of LinkedList)
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }

    // Reverse the second half of the list (iterative — O(1) space)
    Node rev = reverse(slow);
    Node curr = list;

    // Compare the first half with the reversed second half
    while (rev != null) {
        if (curr.data != rev.data) {
            return false;
        }
        rev = rev.next;
        curr = curr.next;
    }

    return true;
}

private static Node reverse(Node head) {
    Node prev = null, curr = head;
    while (curr != null) {
        Node next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```
<a id="a-reorder-list"></a>
### a. Reorder List 🔥🔥

> [143 — Reorder List](https://leetcode.com/problems/reorder-list/) 🔥🔥

Given the head of singly linked list `L0→L1→…→Ln`, reorder it in-place to `L0→Ln→L1→Ln-1→L2→Ln-2→…`

**Example:**
- **Input:** `1→2→3→4→5`
- **Output:** `1→5→2→4→3`

> 💡 **Key Insight — Synthesis problem:** Combines three LL primitives: (1) find middle (§7), (2) reverse second half (§9), (3) merge two lists alternately. Mastering this signals you can compose LL techniques fluently — exactly what interviewers test at Tier-1 companies.

```mermaid
flowchart TD
    A["Input: 1→2→3→4→5"] --> B["Step 1: Find middle<br/>slow=3 (left-biased split)"]
    B --> C["Split: [1→2→3] | [4→5]<br/>Reverse 2nd half → [5→4]"]
    C --> D["Step 3: Merge alternately<br/>1→5→2→4→3 ✅"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,C secondary
    class D success
```

**Algorithm:**
1. Find middle using `fast = head.next` (left-biased — first half ≥ second half length)
2. Disconnect at middle: `slow.next = null` → reverse second half
3. Merge the two halves alternately until `second == null`

```java
class Solution {
    public void reorderList(ListNode head) {
        // Step 1: find middle (left-biased)
        ListNode slow = head, fast = head.next;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }

        // Step 2: reverse second half
        ListNode second = slow.next;
        slow.next = null;
        ListNode prev = null;
        while (second != null) {
            ListNode tmp = second.next;
            second.next = prev;
            prev = second;
            second = tmp;
        }

        // Step 3: merge two halves alternately
        ListNode first = head;
        second = prev;
        while (second != null) {
            ListNode tmp1 = first.next;
            ListNode tmp2 = second.next;
            first.next = second;
            second.next = tmp1;
            first = tmp1;
            second = tmp2;
        }
    }
}
```

**⚡ Time Complexity:** O(n) — three O(n) passes  
**💾 Auxiliary Space:** O(1)

<details>
<summary><b>💡 Insight: Why `fast = head.next` instead of `fast = head`?</b></summary>

For even-length lists, starting `fast = head` (standard §7) places `slow` at the **second** middle node, giving a longer first half. Reorder List needs `slow` at the **first** middle so the split is balanced.

**Trace n=4 (`1→2→3→4`):**

`fast = head.next` (left-biased):
```
Iter 1: slow→2, fast→3   |  Check: fast.next(4)≠null, fast.next.next=null → stop
slow=2  →  split: [1→2] and [3→4]  ✓ equal halves
```

`fast = head` (standard §7):
```
Iter 1: slow→2, fast→3   |  Iter 2: slow→3, fast→null → stop
slow=3  →  split: [1→2→3] and [4]  ✗ merge step leaves node 3 dangling
```

---

</details>
<br/>

---

<a id="15-reverse-a-linked-list-in-group"></a>
<a id="15-reverse-a-linked-list-in-group"></a>

## 15. Reverse a Linked List in Group — LC 25 🔥🔥

🔄 **Problem Statement:** Given the head of a linked list, reverse the nodes of the list k at a time, and return the modified list. Problem: [25](https://leetcode.com/problems/reverse-nodes-in-k-group/description/) 🔥🔥

```mermaid
flowchart TD
    A[Start: head, k] --> B[Reverse k nodes]
    B --> C{More nodes?}
    C -->|Yes| D[Recursively reverse next k nodes]
    D --> E[Connect groups]
    E --> F[Return new head]
    C -->|No| F

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B secondary
    class C neutral
    class D,E secondary
    class F success
```

**Examples:**
- **Input:** `10 => 20 => 30 => 40 => 50 => 60`, `K = 3`  
  **Output:** `30 => 20 => 10 => 60 => 50 => 40`
- **Input:** `10 => 20 => 30 => 40 => 50`, `K = 3`  
  **Output:** `30 => 20 => 10 => 50 => 40`
- **Input:** `10 => 20 => 30`, `K = 4`  
  **Output:** `30 => 20 => 10`

**Recursive Solution**

<details>
<summary><b>🤔 Doubt: Why does `head.next = rest_head` stitch the groups correctly?</b></summary>

The key insight: after the reversal loop, head (the parameter) is no longer the front — it becomes the tail of the reversed group. head.next = rest_head stitches that tail to the recursively reversed remainder.

---

Dry-run: 10→20→30→40→50, k=3

Call 1: reverseKGroup(10, 3)

The loop reverses the first 3 nodes:

```
Before:  10 → 20 → 30 → 40 → 50
          ↑
         head (param)

count=0: next=20, 10.next=null,  prev=10, curr=20
count=1: next=30, 20.next=10,   prev=20, curr=30
count=2: next=40, 30.next=20,   prev=30, curr=40

After loop:
  30 → 20 → 10 → null        (reversed group)
  ↑            ↑
 prev        head (param, now the TAIL)

  next=40, curr=40 (start of remaining list)
```

At this point head = node(10) is the tail of the reversed group.

if (next != null) → true → recurse on remaining:

Call 2: reverseKGroup(40, 3) (only 2 nodes left)

```
count=0: next=50, 40.next=null,  prev=40, curr=50
count=1: next=null, 50.next=40,  prev=50, curr=null

After loop:
  50 → 40 → null
  ↑         ↑
 prev      head (param, now TAIL)
```

next=null → skip if-block
return prev → returns node(50)

Back in Call 1:

```
rest_head = 50   (head of reversed remainder: 50→40→null)

head.next = rest_head
     ↓
node(10).next = node(50)

Before this line:
30 → 20 → 10 → null        50 → 40 → null
                ↑            ↑
              head        rest_head
         (dangling tail)

After this line:
30 → 20 → 10 → 50 → 40 → null
              ↑↑
        head.next = rest_head (gap is closed)
```

return prev → returns node(30), the new head of the whole list.

---

Why head is always the tail after the loop

In the very first loop iteration (count=0):
```
next = curr.next;   // save forward pointer
curr.next = prev;   // curr = head, prev = null → head.next = null
```
head.next gets set to null immediately and never touched again in the loop. So after the loop, head is always the tail of the reversed group — the natural attachment point for the rest of the list.

---

</details>
<br/>

```java
public class Test {
    public static void main(String[] args) {
        Node head = new Node(10);
        Node node1 = new Node(20);
        Node node2 = new Node(30);
        Node node3 = new Node(40);
        Node node4 = new Node(50);
        head.next = node1;
        node1.next = node2;
        node2.next = node3;
        node3.next = node4;
        printList(head);

        head = reverseKGroup(head, 3);
        printList(head);
    }

    private static Node reverseKGroup(Node head, int k) {
        Node curr = head, prev = null, next = null;
        int count = 0;
        while (curr != null && count < k) {
            next = curr.next;
            curr.next = prev;
            prev = curr;
            curr = next;
            count++;
        }
        if (next != null) {
            Node rest_head = reverseKGroup(next, k);
            head.next = rest_head;
        }
        return prev;
    }
}
```

> **Complexity** — Time `O(n)` (each node touched exactly once across the loop + recursive tail) · Space `O(n/k)` recursion stack (one frame per group).

**Iterative Solution**

  1. **Initialize** : Set `curr` to head, `prevFirst` to `null`, and `isFirstPass` to `true`.
  2. **Reverse Groups** :

- For each group of size `k`:
  - Reverse `k` nodes.
  - Connect the previous group to the current group.

  3. **Update** :

- Update `head` on the first pass.
- Set `prevFirst` to the last node of the current group.

  4. **Return** : Return the new head of the list.

```java
private static Node reverseKGroup(Node head, int k) {
    // Initialize current node and previous group's last node
    Node curr = head, prevFirst = null; 
    // To check if we are on the first group of k nodes
    boolean isFirstPass = true; 

    while (curr != null) {
        // `first` is the starting node of the current group, `prev` for reversing
        Node first = curr, prev = null; 
        int count = 0;

        // Reverse k nodes
        while (curr != null && count < k) {
            Node next = curr.next; // Save next node
            curr.next = prev; // Reverse current node's pointer
            prev = curr; // Move `prev` to current node
            curr = next; // Move `curr` to next node
            count++;
        }

        // If it's the first group, update the head of the list
        if (isFirstPass) {
            head = prev;
            isFirstPass = false;
        } else {
            // Connect the previous group's last node to the current group's first node
            prevFirst.next = prev;
        }

        // Update `prevFirst` to the last node of the current group
        prevFirst = first;
    }

    return head; // Return the new head of the list
}
```

> **Complexity** — Time `O(n)` (each node reversed once) · Space `O(1)` (constant pointers, no recursion). Note: this variant *also reverses* the final partial group when nodes are not a multiple of k.

Modified version:- If the number of nodes is not a multiple of k then left-out nodes, in the end, should remain as it is.

Input: head = [1,2,3,4,5], k = 3  
Output: [3,2,1,4,5]
```java
class Solution {
    public ListNode reverseKGroup(ListNode head, int k) {
        ListNode curr = head, prevFirst = null;
        boolean isFirstPass = true;

        while (curr != null) {
            ListNode first = curr, prev = null;
            int count = 0, len = 0;

            // Check if there are enough nodes left to reverse
            for (ListNode i = curr; i != null && len < k; i = i.next) {
                len++;
            }

            // If there are not enough nodes left, don't reverse and return the head
            if (len < k) {
                if (prevFirst != null) {
                    prevFirst.next = curr;
                }
                break;
            }

            // Reverse the nodes in groups of k
            while (curr != null && count < k) {
                ListNode next = curr.next;
                curr.next = prev;
                prev = curr;
                curr = next;
                count++;
            }

            if (isFirstPass) {
                head = prev;
                isFirstPass = false;
            } else {
                prevFirst.next = prev;
            }

            prevFirst = first;
        }

        return head;
    }
}
```

> **Complexity** — Time `O(n)` — each node visited at most **twice** (once by the length-check `for` loop, once by the reversal `while`); the 2 is a constant. Space `O(1)`. This is the **LC 25** behavior: a trailing group with fewer than k nodes is left untouched.

<details>
<summary><b>💡 Insight: Interview order — lead with iterative, not recursive</b></summary>

For linked list problems, interviewers prefer iterative because:
1. O(1) space — no hidden recursion stack
2. If you show recursive first, the follow-up is almost always "can you do it without recursion?" — so you end up doing both anyway
3. Iterative demonstrates you can manage pointers explicitly, which is the skill being tested

Good approach:
- Code iterative → mention "a recursive solution is also possible but uses O(n/k) stack space"
- If they ask for recursive variant, you show it as a bonus

The recursive solution feels cleaner to explain intuitively (which is why it's good for learning), but in an interview the iterative version signals stronger fundamentals.

---

</details>
<br/>

---

<a id="16-detect-loop-in-a-linked-list"></a>
<a id="16-detect-loop-in-a-linked-list"></a>

## 16. Detect Loop in a Linked List — LC 141 🔥🔥

🔍 Problem: [141](https://leetcode.com/problems/linked-list-cycle/) 🔥🔥

```mermaid
flowchart TD
    A[Start: head] --> B[slow = head, fast = head]
    B --> C{fast != null && fast.next != null?}
    C -->|Yes| D["slow = slow.next<br/>fast = fast.next.next"]
    D --> E{slow == fast?}
    E -->|Yes| F[Loop detected: Return true]
    E -->|No| C
    C -->|No| G[No loop: Return false]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B secondary
    class C,E neutral
    class D secondary
    class F success
    class G danger
```

> ⚠️ **Floyd's detection does NOT guarantee that slow and fast meet at the start or end of the loop.** They can meet at **any node inside the loop**, depending on the loop length and how many nodes precede it. Detection only confirms a loop exists — finding where the loop starts requires a separate phase (see §16a).

```java
import java.util.HashSet;
import java.util.Set;

public class Test {
    static class ListNode {
        int data;
        ListNode next;

        public ListNode(int data) {
            this.data = data;
        }
    }

    public static void main(String[] args) {
        ListNode head = new ListNode(10);
        ListNode node1 = new ListNode(20);
        ListNode node2 = new ListNode(40);
        ListNode node3 = new ListNode(70);
        ListNode node4 = new ListNode(80);
        head.next = node1;
        node1.next = node2;
        node2.next = node3;
        node3.next = node4;
        node4.next = node2; // loop

        System.out.println(containsLoop(head));
    }

    private static boolean containsLoop(ListNode head) {
        return false;
    }
}
```

📦 **Method-1: Using Set**

Store each node to HashSet and check whether node already present in the set or not.
```java
private static boolean containsLoop(ListNode head) {
    Set<ListNode> set = new HashSet<>();
    for (ListNode curr = head; curr != null; curr = curr.next) {
        if (set.contains(curr)) {
            return true;
        }
        set.add(curr);
    }
    return false;
}
```

Time complexity O(n), auxiliary space O(n).

⚡ **Method 2: Floyd's Cycle Detection**

<img src="img/linked_list_floyd_cycle_detection.png" alt="Floyd's cycle detection — tortoise and hare meeting point walkthrough" width="700">

  1. Initialize slow and fast variable pointing to the head.
  2. Move slow variable by one node and fast variable by two node. If they meet then there is a loop else fast will end up reaching null.

```java
private static boolean containsLoop(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            return true;
        }
    }
    return false;
}
```

Points to Note:-

- Fast will enter into the loop before (or at the same as slow).
- Let fast be k distance ahead of slow when slow enters the loop where K >= 0.
- This distance keeps on increasing by one in every movement of both pointers.
- When distance becomes length of cycle, they must meet.

Time complexity: O(m + n) where n is length of the loop and m is the length of remaining linked list.

---

<a id="a-detect-and-remove-loop-in-a-linked-list"></a>
### a. Detect and Remove loop in a Linked List

Problem: [Remove loop in Linked List](https://www.geeksforgeeks.org/problems/remove-loop-in-linked-list/1) 🔥🔥

🔓 If the linked list contains the loop then break that loop (unlink them).

To solve this we use Floyd's algorithm in **3 phases**:

- **Phase 1 — Detect:** Run slow (1 step) and fast (2 steps). If they never meet → no loop, return.
- **Phase 2 — Find loop start:** Reset slow to head, keep fast at meeting point. Move both one step until `slow == fast` — they converge at the loop start node.
- **Phase 3 — Find last node & remove:** Move fast one step at a time until `fast.next == slow` (loop start). Set `fast.next = null` to cut the back-edge.

**① Phases 1–2 — detect the cycle, then find where it starts:**

```mermaid
flowchart LR
    A["Phase 1: Floyd Detection"] --> B{"slow == fast?"}
    B -->|No loop| C["Return"]
    B -->|Loop found| D["Phase 2: slow = head<br/>fast = meeting point"]
    D --> E{"slow != fast?"}
    E -->|Yes| F["slow = slow.next<br/>fast = fast.next"]
    F --> E
    E -->|No — loop start found| G["Phase 3: find last node"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A,D,G primary
    class C danger
    class B,E neutral
```

**② Phase 3 — walk to the node pointing *at* the loop start and cut the link:**

```mermaid
flowchart LR
    G["Phase 3: find last node"] --> H{"fast.next != slow?"}
    H -->|Yes| I["fast = fast.next"]
    I --> H
    H -->|No| J["fast.next = null"]
    J --> K["Loop removed ✓"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class G primary
    class H neutral
    class I secondary
    class J secondary
    class K success
```

> The violet **Phase 3** node is the handover between the two diagrams. Three distinct phases, each O(n): *is there a cycle* (Floyd), *where does it begin* (reset one pointer to `head` and advance both one step at a time), *which node closes it* (walk the loop until `next` is the start). Only the third phase mutates the list.

**Dry-run:** `10 → 20 → 40 → 70 → 80 → (back to 40)`

```
List:  10 → 20 → 40 → 70 → 80
                  ↑__________↗
       (loop start = 40, last node = 80)
```

**Phase 1 — Detect**

| Step | slow | fast |
|------|------|------|
| start | 10 | 10 |
| 1 | 20 | 40 |
| 2 | 40 | 80 |
| 3 | 70 | 70 ← meet! |

fast from 80 → 40 → 70, slow from 40 → 70. Meet at 70.

**Phase 2 — Find loop start** (slow = head = 10, fast = 70)

| Step | slow | fast |
|------|------|------|
| 0 | 10 | 70 | ≠ |
| 1 | 20 | 80 | ≠ |
| 2 | **40** | **40** | ✅ loop start = 40 |

**Phase 3 — Find last node** (fast = 40, slow = 40)

| Step | fast | fast.next | slow |
|------|------|-----------|------|
| 0 | 40 | 70 | 40 | ≠ |
| 1 | 70 | 80 | 40 | ≠ |
| 2 | 80 | **40** | **40** | ✅ → fast.next = null |

```
Result: 10 → 20 → 40 → 70 → 80 → null  ✓
```

```java
public class Test {
    static class ListNode {
        int data;
        ListNode next;

        public ListNode(int data) {
            this.data = data;
        }
    }

    public static void main(String[] args) {
        ListNode head = new ListNode(10);
        ListNode node1 = new ListNode(20);
        ListNode node2 = new ListNode(40);
        ListNode node3 = new ListNode(70);
        ListNode node4 = new ListNode(80);
        head.next = node1;
        node1.next = node2;
        node2.next = node3;
        node3.next = node4;
        node4.next = node2; // loop: 80 → 40

        breakLoop(head);
        printList(head);
    }

    private static void breakLoop(ListNode head) {
        ListNode slow = head, fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) break;
        }
        if (slow != fast) return; // no loop

        slow = head;
        while (slow != fast) {      // Phase 2: find loop start
            slow = slow.next;
            fast = fast.next;
        }
        // slow == fast == loop start node
        while (fast.next != slow) { // Phase 3: find last node
            fast = fast.next;
        }
        fast.next = null;           // break the back-edge
    }
}
```

- In case of linked list contains a loop then (m + k) is always a multiple of n.
- If (m + k) is a multiple of n, then the second meeting point is going to be the first node of the loop.

---

<a id="b-find-the-length-of-loop"></a>
### b. Find the Length of Loop

Problem: [Find Length of Loop](https://www.geeksforgeeks.org/problems/find-length-of-loop/1) ⚡

To find the length of the loop, once we find that there is a loop then we keep one pointer fixed and keep moving another pointer by one node and keep incrementing the count variable till both pointer meet.
```java
private static int lengthOfLoop(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            break;
        }
    }
    int count = 0;
    if (slow == fast) {
        do {
            count++;
            slow = slow.next;
        } while (slow != fast);
    }
    return count;
}
```

---

<a id="c-find-the-first-node-of-the-loop"></a>
### c. Find the first node of the loop — LC 142

To remove the loop, we found the first node and then we removed the loop. Problem: [142](https://leetcode.com/problems/linked-list-cycle-ii/) 🔥
```java
public class Test {
    static class ListNode {
        int data;
        ListNode next;

        public ListNode(int data) {
            this.data = data;
        }
    }

    public static void main(String[] args) {
        ListNode head = new ListNode(10);
        ListNode node1 = new ListNode(20);
        ListNode node2 = new ListNode(40);
        ListNode node3 = new ListNode(70);
        ListNode node4 = new ListNode(80);
        head.next = node1;
        node1.next = node2;
        node2.next = node3;
        node3.next = node4;
        node4.next = node2; // Creating a loop

        ListNode ln = firstNode(head);
        if (ln != null) {
            System.out.println(ln.data);
        }
    }

    private static ListNode firstNode(ListNode head) {
        if (head == null || head.next == null) { 
            return null; 
        }

        ListNode slow = head, fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) {
                break;
            }
        }
        if (slow != fast) {
            return null; // No loop
        }
        slow = head;
        while (slow != fast) { 
            slow = slow.next;
            fast = fast.next;
        }
        return slow; // The start of the loop
    }
}
```

---

<a id="d-find-the-duplicate-number-floyds-on-array"></a>
### d. Find the Duplicate Number (Floyd's on Array) 🔥

> [287 — Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/) 🔥

Given an array `nums` of `n + 1` integers where each is in `[1, n]`, find the one duplicate. Must use O(1) extra space and must not modify the array.

**Example:**
- **Input:** `[1, 3, 4, 2, 2]`
- **Output:** `2`

> 💡 **Key Insight — Floyd's on an array:** Treat each index `i` as a node and `nums[i]` as its "next pointer". Since values are in `[1, n]` and there are `n+1` entries, two indices share the same "next" → a cycle exists. The cycle entry point = the duplicate value. This is §16's Floyd's algorithm verbatim, applied to an implicit array graph.

```mermaid
flowchart LR
    A["nums=[1,3,4,2,2]<br/>Index 0→nums[0]=1→nums[1]=3→nums[3]=2→nums[2]=4→nums[4]=2…cycle"] --> B["Phase 1: detect meeting point<br/>slow=nums[slow], fast=nums[nums[fast]]"]
    B --> C["Phase 2: slow=nums[0]<br/>both move 1 step → meet at duplicate ✅"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B secondary
    class C success
```

**Algorithm** (identical structure to §16a remove-loop):
1. **Phase 1 — Detect:** slow = `nums[slow]`; fast = `nums[nums[fast]]`; loop until `slow == fast`
2. **Phase 2 — Find entry:** Reset slow to `nums[0]`; move both 1 step until they meet

<img src="img/floyds_cycle_duplicate_finding.png" alt="Floyd's on nums=[1,3,4,2,2] — index graph, Phase 1 and Phase 2 pointer tables, duplicate 2" width="700">

```java
class Solution {
    public int findDuplicate(int[] nums) {
        // Phase 1: find meeting point inside the cycle
        int slow = nums[0], fast = nums[0];
        do {
            slow = nums[slow];
            fast = nums[nums[fast]];
        } while (slow != fast);

        // Phase 2: find cycle entry = duplicate number
        slow = nums[0];
        while (slow != fast) {
            slow = nums[slow];
            fast = nums[fast];
        }
        return slow;
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1) — no HashSet, no sort, no array modification

**🧪 Dry-run on `nums = [1, 3, 4, 2, 2]`** (walk from index 0: `0→1→3→2→4→2→4→…` — cycle entry = duplicate value `2`)

```
Init: slow = nums[0] = 1,  fast = nums[0] = 1

──────── Phase 1: detect meeting point (do-while) ────────
Iter 1: slow = nums[1]            = 3
        fast = nums[nums[1]]      = nums[3] = 2
        check  3 != 2   → continue
Iter 2: slow = nums[3]            = 2
        fast = nums[nums[2]]      = nums[4] = 2
        check  2 != 2   → EXIT  (meeting point = 2)

──────── Phase 2: walk both at speed 1 from start (while) ────────
Reset: slow = nums[0] = 1,  fast stays at 2

Iter 1: slow = nums[1] = 3        fast = nums[2] = 4
        check  3 != 4   → continue
Iter 2: slow = nums[3] = 2        fast = nums[4] = 2
        check  2 != 2   → EXIT  ✓

return slow = 2   ← the duplicate
```

> 💡 **What the two phases buy you:** Phase 1 confirms a cycle exists and parks `fast` at a point inside it. Phase 2 exploits the identity `dist(head → entry) == dist(meeting → entry)` — that's why resetting one pointer to the start and walking both at speed 1 lands them exactly on the cycle entry, which here equals the duplicate value.

> ⚠️ **Why `do-while` in Phase 1?** Both start at `nums[0]`. A `while` condition check fires first — they'd be equal immediately (both at `nums[0]`) and exit as a false positive. `do-while` guarantees one move before comparing.

**Can you write Phase 1 with a plain `while` instead?** Yes — but only by forcing one move
before the first comparison, which is what `do-while` already does. The honest `while` form is:

```java
class Solution {
    public int findDuplicate(int[] nums) {
        int slow = 0, fast = 0;

        // Phase 1 — the `if/break` is what replaces the do-while's deferred check
        while (true) {
            slow = nums[slow];
            fast = nums[nums[fast]];
            if (slow == fast) {
                break;
            }
        }

        // Phase 2 — reset to the SAME node Phase 1 started from
        slow = 0;
        while (slow != fast) {
            slow = nums[slow];
            fast = nums[fast];
        }
        return slow;
    }
}
```

> 📌 **The rule: whatever node Phase 1 starts from, Phase 2 must reset to that same node.**
> `0`/`0` and `nums[0]`/`nums[0]` are both correct. Mixing them is not.

> 🚨 **The trap — do NOT "fix" the equal-start problem by staggering the pointers.**
> Starting `slow = 0, fast = nums[0]` (one step apart) makes a plain `while (slow != fast)`
> run, and Phase 1 will even find a meeting point — but it **silently breaks Phase 2**.
> With speeds 1 and 2 from a 1-step offset, after `k` iterations slow is at `xₖ` and fast at
> `x₂ₖ₊₁`. They meet when `k + 1 ≡ 0 (mod λ)`, so fast has travelled
> `2k + 1 ≡ -1 (mod λ)`. Phase 2 requires `≡ 0`. The equal start is the *only* thing that
> keeps fast's distance at exactly twice slow's, which is the identity Phase 2 runs on.
>
> On `nums = [3, 1, 3, 4, 2]` (duplicate = `3`, cycle `3 → 4 → 2 → 3`, λ = 3) the staggered
> version meets at `4`, then Phase 2 leaves the two pointers permanently one apart inside a
> 3-cycle — they never become equal. **The failure mode is an infinite loop, not a wrong
> answer**, which is why it survives a casual test on `[1, 3, 4, 2, 2]`.

> ✅ **Sanity check before you return.** Say out loud what the value you are returning *is*.
> After Phase 1 alone it is the **meeting point**, which §16 warns "can be any node inside the
> loop" — returning it skips half the algorithm. Only after Phase 2 is it the cycle entry,
> i.e. the duplicate.

---

<a id="17-segregate-even-and-odd-nodes-of-a-linked-list"></a>
## 17. Segregate Even and Odd Nodes of a Linked List ⚡

Problem: [Segregate Even and Odd Nodes](https://www.geeksforgeeks.org/problems/segregate-even-and-odd-nodes-in-a-linked-list5035/1) ⚡

Similar Problem: [328 — Odd Even Linked List](https://leetcode.com/problems/odd-even-linked-list/) ⚡ *(groups by index position, not value — odd-indexed nodes first, even-indexed nodes second)*

🔀 Rearrange the linked list so all even-**valued** nodes appear before odd-valued nodes, preserving relative order within each group. The key insight: maintain two sub-lists (even tail, odd tail) in a **single traversal** and merge at the end — no extra space needed.

**① Outer skeleton — one pass, then stitch the two lists together:**

```mermaid
flowchart LR
    A["Start: head"] --> B["Initialize: evenHead/evenTail,<br/>oddHead/oddTail = null"]
    B --> C["Traverse list"]
    C --> SPLIT["Route this node<br/>(see ②)"]
    SPLIT --> G{"More nodes?"}
    G -->|Yes| C
    G -->|No| H["Connect even list to odd list"]
    H --> I["Return even list head"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,C,H secondary
    class SPLIT primary
    class G neutral
    class I success
```

**② Per-node routing — parity picks which of the two lists the node is appended to:**

```mermaid
flowchart LR
    D{"node.data % 2 == 0?"} -->|Yes| E["Add to even list"]
    D -->|No| F["Add to odd list"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class D neutral
    class E,F secondary
```

> Appending via a **tail pointer** (not the head) is what makes this stable — the relative order inside each parity group is preserved, which the expected output below depends on. Also note ①'s `Connect even list to odd list` must handle either list being empty, or you return a dangling head.

Input: 17 => 15 => 8 => 12 => 10 => 5 => 4  
Output: 8 => 12 => 10 => 4 => 17 => 15 => 5

Input: 8 => 12 => 10  
Output: 8 => 12 => 10

Input: 1 => 3 => 5  
Output: 1 => 3 => 5

A naive solution is to move one pointer to the end of the linked list, and again traverse from the start through another problem. If there is an odd element, then move them in the end. But it requires 2 traversal. We can do it in a single traversal as follows:-

  1. **Initialize Pointers** : `evenHead`, `evenTail` for the even list, `oddHead`, `oddTail` for the odd list, all to `null`.
  2. **Traverse the List** :

- Iterate through the linked list.
- For each node:
  - If even, add to the even list.
  - If odd, add to the odd list.

  3. **Merge Lists** :

- Connect the even list to the odd list.
- If one list is empty, return the original head.

  4. **Return New Head** : Return the head of the even list.

```java
public class Test {
    static class ListNode {
        int data;
        ListNode next;

        public ListNode(int data) {
            this.data = data;
        }
    }

    public static void main(String[] args) {
        ListNode head = new ListNode(10);
        ListNode node1 = new ListNode(15);
        ListNode node2 = new ListNode(20);
        ListNode node3 = new ListNode(25);
        ListNode node4 = new ListNode(30);
        head.next = node1;
        node1.next = node2;
        node2.next = node3;
        node3.next = node4;

        head = segregate(head);
        printList(head);
    }

    private static ListNode segregate(ListNode head) {
        ListNode evenHead = null, evenTail = null;
        ListNode oddHead = null, oddTail = null;
        ListNode curr = head;
        while (curr != null) {
            if (curr.data % 2 == 0) {
                if (evenHead == null) evenHead = evenTail = curr;
                else { evenTail.next = curr; evenTail = curr; }
            } else {
                if (oddHead == null) oddHead = oddTail = curr;
                else { oddTail.next = curr; oddTail = curr; }
            }
            curr = curr.next;
        }
        if (oddTail != null) oddTail.next = null;   // terminate odd chain (avoids dangling link / cycle)
        if (evenHead == null) return oddHead;       // no even nodes — return odd list
        evenTail.next = oddHead;                     // oddHead may be null (all-even) — that null-terminates even
        return evenHead;
    }
}
```

---

<a id="18-intersection-point-of-two-linked-lists"></a>
## 18. Intersection Point of Two Linked Lists — LC 160 🔥

Problem: [160 — Intersection of Two Linked Lists](https://leetcode.com/problems/intersection-of-two-linked-lists/description/) 🔥

🔗 Finding the intersection point of two linked lists means identifying the node where the two lists converge. In the below example, the intersection point is 40.

```mermaid
graph TD
    A[List 1: 10] --> B[20]
    B --> C[30]
    C --> D[40]
    D --> E[50]

    F[List 2: 5] --> G[15]
    G --> D

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,C,E,G neutral
    class D success
    class F secondary
```
```
List 1: 10 -> 20 -> 30 \
                       -> 40 -> 50
List 2:        5 -> 15 /
```

```java
public class Test {
    static class ListNode {
        int data;
        ListNode next;

        public ListNode(int data) {
            this.data = data;
        }
    }

    public static void main(String[] args) {
        // Creating the first linked list
        ListNode head1 = new ListNode(10);
        ListNode node1 = new ListNode(20);
        ListNode node2 = new ListNode(30);
        ListNode node3 = new ListNode(40);
        ListNode node4 = new ListNode(50);
        head1.next = node1;
        node1.next = node2;
        node2.next = node3;
        node3.next = node4;

        // Creating the second linked list
        ListNode head2 = new ListNode(5);
        ListNode node5 = new ListNode(15);
        head2.next = node5;
        node5.next = node3; // Intersection point

        ListNode intersection = getIntersectionNode(head1, head2);
        if (intersection != null) {
            System.out.println("Intersection point data: " + intersection.data);
        } else {
            System.out.println("No intersection point");
        }
    }

    private static ListNode getIntersectionNode(ListNode head1, ListNode head2) {
        return null;
    }
}
```

📦 **Method-1: Using Set**

  1. Create an empty HashSet.
  2. Traverse the first list and put all of its nodes into the HashSet.
  3. Traverse the second list and look for every node in HashSet. As soon as we find a node in the HashSet, we return the node.

```java
private static ListNode getIntersectionNode(ListNode head1, ListNode head2) {
    Set<ListNode> set = new HashSet<>();
    for (ListNode curr = head1; curr != null; curr = curr.next) {
        set.add(curr);
    }
    for (ListNode curr = head2; curr != null; curr = curr.next) {
        if (set.contains(curr)) {
            return curr;
        }
        set.add(curr);
    }
    return null;
}
```

Time complexity: O(m + n), and auxiliary space: O(m)

**Method-2**

  1. Count nodes in both lists. Let counts be c1 and c2.
  2. Traverse the bigger list abs(c1 – c2) times.
  3. Traverse both lists simultaneously until we see a common node.

```java
private static ListNode getIntersectionNode(ListNode head1, ListNode head2) {
    int c1 = 0, c2 = 0;
    for (ListNode curr = head1; curr != null; curr = curr.next) c1++;
    for (ListNode curr = head2; curr != null; curr = curr.next) c2++;

    ListNode a = head1, b = head2;
    // Only ONE of these loops runs — the other has a non-positive bound.
    // No need to branch on which list is longer.
    for (int i = 0; i < c1 - c2; i++) a = a.next;   // head1 longer → trim its head-excess
    for (int i = 0; i < c2 - c1; i++) b = b.next;   // head2 longer → trim its head-excess

    // Walk together. Compare by NODE REFERENCE, not value.
    // They meet at the shared node, or both hit null together (no intersection).
    while (a != b) {
        a = a.next;
        b = b.next;
    }
    return a; // intersection node, or null if none
}
```

**⚡ Time Complexity:** O(m + n) — two counting passes + one walk together  
**💾 Auxiliary Space:** O(1) — only counters and pointers

**Method-3: Two-Pointer — O(1) space (preferred in interviews)**

> 💡 **Key Insight:** Redirect each pointer to the other list's head when it hits null. Both pointers travel `m + n` total nodes. If an intersection exists they meet there; if not, both become null simultaneously.

```java
private static ListNode getIntersectionNode(ListNode head1, ListNode head2) {
    ListNode a = head1, b = head2;
    while (a != b) {
        a = (a == null) ? head2 : a.next;
        b = (b == null) ? head1 : b.next;
    }
    return a; // intersection node, or null if none
}
```

**⚡ Time Complexity:** O(m + n) — each pointer walks at most `m + n` nodes  
**💾 Auxiliary Space:** O(1) — two pointers only

<details>
<summary><b>💡 Insight: Method-2 vs Method-3 — same Big-O, different constants</b></summary>

Both are `O(m+n)` / `O(1)` — but they're not identical work:

| | Method-2 (count + align) | Method-3 (two-pointer swap) |
|---|---|---|
| **Passes over data** | ~3 (count L1 + count L2 + walk) | ~2 (each pointer traverses `m+n`) |
| **Total node visits** | `m + n + max(m,n)` in worst case | `2(m + n)` exactly |
| **Code length** | ~10 lines | 4 lines |
| **Interview signal** | "I know basic length-balancing" | "I see the pointer-swap symmetry" |

Both are accepted. **Method-3 is preferred** because the code is dramatically shorter and demonstrates the elegant "two pointers, total distance equalized" insight — a recurring trick that also appears in problems like merging sorted lists with offset.

---

</details>
<br/>

<details>
<summary><b>💡 Insight: Dry-run — why both pointers always meet</b></summary>

**Setup:**
```
List 1: 10 → 20 → 30 \
                      → 40 → 50 → null
List 2:        5 → 15 /

m = len(List 1 before intersection) = 3  (10, 20, 30)
n = len(List 2 before intersection) = 2  (5, 15)
c = len(shared tail)                = 2  (40, 50)
```

**Trace — `a` starts at head1, `b` starts at head2:**

> **Convention:** each row = state at the **end of one loop iteration**. A `null → redirect to headX` annotation is placed on the row where the pointer *first becomes* `null`; the redirect itself is consumed by the **next** iteration. Each iteration applies exactly one transition per pointer (either `.next` *or* a redirect — never both).

| Step | a | b |
|:---:|:---|:---|
| 0 (init) | 10 | 5 |
| 1 | 20 | 15 |
| 2 | 30 | 40 *(b at intersection node, but a≠b yet)* |
| 3 | 40 *(a at intersection node, but a≠b yet)* | 50 |
| 4 | 50 | **null** → next iter redirects to `head1` |
| 5 | **null** → next iter redirects to `head2` | **10** *(b just redirected)* |
| 6 | **5** *(a just redirected)* | 20 |
| 7 | 15 | 30 |
| 8 | **40** ✅ | **40** ✅ → **MEET** |

**Path-length accounting (counting transitions, not positions):**

- `a` walks: `head1 → … → null → head2 → … → meeting` = `(m + c)` steps to null + `1` redirect + `n` steps to meeting = **`m + n + c + 1`** transitions
- `b` walks: `head2 → … → null → head1 → … → meeting` = `(n + c)` steps to null + `1` redirect + `m` steps to meeting = **`m + n + c + 1`** transitions

Equal transition counts ⇒ both pointers arrive at the same position at the same iteration ⇒ guaranteed to meet at the intersection node.

**No-intersection case:**

If lists don't share any node, both `a` and `b` become `null` at the same step after traversing `m + n` total nodes. The loop condition `a != b` becomes `null != null` = false → exits, returning `null`. No infinite loop.

---

</details>
<br/>

---

<a id="19-clone-a-linked-list-with-random-references"></a>
## 19. Clone a Linked List with Random References — LC 138 🔥

Problem: [138 — Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/) 🔥

🔗 Cloning a linked list with random references involves creating a deep copy where each node has both next and random pointers.
    
    
        +---+---+       +---+---+       +---+---+
        | 1 | o-+------>| 2 | o-+------>| 3 | o-|
        +---+---+       +---+---+       +---+---+
          |               |               |
          +---------------+               |
          |                               |
          +-------------------------------+

<img src='https://assets.leetcode.com/uploads/2019/12/18/e1.png'>

Cloning a linked list with random references is an interesting problem. It involves creating a deep copy of a linked list where each node has two pointers: one to the next node and another to a random node in the list.
```java
class Node {
    int data;
    Node next, random;

    public Node(int data) {
        this.data = data;
        this.next = null;
        this.random = null;
    }
}

public class Test {
    public static void main(String[] args) {
        Node head = new Node(1);
        Node node2 = new Node(2);
        Node node3 = new Node(3);

        head.next = node2;
        node2.next = node3;

        head.random = node3;
        node2.random = head;
        node3.random = node2;

        Node clonedList = cloneList(head);
        printList(clonedList);
    }

    private static Node cloneList(Node head) {
        return null;
    }

    private static void printList(Node head) {
        Node curr = head;
        while (curr != null) {
            System.out.print("Node data: " + curr.data);
            if (curr.random != null) {
                System.out.print(", Random data: " + curr.random.data);
            }
            System.out.println();
            curr = curr.next;
        }
    }
}
```

#### Approach 1 — Using HashMap · O(n) time, O(n) space

```java
private static Node cloneList(Node head) {
    if (head == null) {
        return null;
    }

    // Step 1: Create a mapping from original nodes to their copies
    Map<Node, Node> map = new HashMap<>();
    for (Node curr = head; curr != null; curr = curr.next) {
        map.put(curr, new Node(curr.data));
    }

    // Step 2: Set the next and random pointers for the copied nodes
    for (Node curr = head; curr != null; curr = curr.next) {
        Node clonedNode = map.get(curr);
        clonedNode.next = map.get(curr.next);
        clonedNode.random = map.get(curr.random);
    }

    // Return the head of the cloned list
    return map.get(head);
}
```

#### Approach 2 — Without HashMap (Interleaving) · O(n) time, O(1) space

**Program steps:**

1. **Interleave the copies.** Walk the original list and insert each node's copy right after it, so `1 → 2 → 3` becomes `1 → 1' → 2 → 2' → 3 → 3'`. The copy of any node `X` is now simply `X.next`, which is what replaces the HashMap.
2. **Set the random pointers.** Walk the original nodes (jump two at a time). For each `curr`, its copy is `curr.next` and the copy of its random target is `curr.random.next`, so set `curr.next.random = curr.random.next`. Skip when `curr.random` is `null`.
3. **Separate the two lists.** Remember `cloneHead = head.next`, then walk both lists together: point each original to the next original (`curr.next = curr.next.next`) and each copy to the next copy (`cloneCurr.next = cloneCurr.next.next`, guarding the last copy whose `next` is `null`). This restores the original list and detaches the clone.
4. **Return `cloneHead`.**

> ⚠️ Step 2 must finish **before** Step 3 starts — once the lists are split, `curr.random.next` no longer points to the copy.

```java
private static Node cloneList(Node head) {
    if (head == null) {
        return null;
    }

    // Step 1: Create copies of each node
    Node curr = head;
    while (curr != null) {
        Node newNode = new Node(curr.data);
        newNode.next = curr.next;
        curr.next = newNode;
        curr = newNode.next;
    }

    // Step 2: Set the random pointers
    curr = head;
    while (curr != null) {
        if (curr.random != null) {
            curr.next.random = curr.random.next;
        }
        curr = curr.next.next;
    }

    // Step 3: Restore the original list and separate the clone
    curr = head;
    Node cloneHead = head.next;
    Node cloneCurr = cloneHead;
    while (curr != null) {
        curr.next = curr.next.next;
        if (cloneCurr.next != null) {
            cloneCurr.next = cloneCurr.next.next;
        }
        curr = curr.next;
        cloneCurr = cloneCurr.next;
    }

    return cloneHead;
}
```

---

<a id="20-lru-least-recently-used-cache-design"></a>
## 20. LRU (Least Recently Used) Cache Design 🔥🔥

Problem: [146 — LRU Cache](https://leetcode.com/problems/lru-cache/) 🔥🔥

🎥 **Video:** [Implement LRU Cache — take U forward (Striver)](https://www.youtube.com/watch?v=xDEuM5qa0zg) — same design as the code below (HashMap + DLL with dummy head/tail, most recently used at the head) · Alt: [NeetCode — LRU Cache, LC 146](https://www.youtube.com/watch?v=7ABFKPK2hD4) (the most concise walkthrough, but it keeps the most recently used node at the tail and codes in Python)

💾 The LRU (Least Recently Used) Cache is a popular and practical caching algorithm used in systems to manage memory efficiently. The LRU Cache evicts the least recently used items first when the cache reaches its capacity. This approach ensures that frequently accessed items remain available while older, less accessed items are replaced.

```mermaid
graph TD
    A[LRU Cache] --> B[HashMap: O 1 lookup]
    A --> C[Doubly Linked List: O 1 insertion/deletion]

    D[Most Recently Used] --> E[Node 1]
    E --> F[Node 2]
    F --> G[Node 3]
    G --> H[Least Recently Used]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,C neutral
    class D success
    class E,F,G secondary
    class H danger
```

Design Requirements:-

  1. **Capacity** : Define a maximum capacity for the cache. Once the cache reaches this capacity, the least recently used item will be removed to make space for new items.
  2. **Operations** :

- **`get(key)`** : Retrieve the value associated with the `key` if it exists in the cache. If the key is not found, return `-1`.
- **`put(key, value)`** : Insert or update the value associated with the `key`. If the cache is at capacity, remove the least recently used item before inserting the new item.

  3. **Performance** : Both `get` and `put` operations should be performed in O(1) time complexity.

If the item is already present in the cache then it is called a hit, else it is called a miss.

The naive solution is to use an array. But the time complexity will be O(n) in both cache hit and cache miss cases because we have to traverse the complete array.

We can notice that we need a data structure that can quickly tell us whether the element is present in the cache or not. Hashtable can do it in O(1). However, hashing is unordered and they don’t preserve the order. To preserve the order we can use a double linked list with hashing.

To achieve O(1) time complexity for both `get` and `put` operations, a combination of a doubly linked list and a hash map can be used:

- **Doubly Linked List** : Maintains the order of the items based on their usage. **The most recently used items are moved to the head of the list, and the least recently used items are at the tail**.
- **Hash Map** : Provides O(1) access to the items in the cache by mapping keys to their corresponding nodes in the doubly linked list.

<img src="img/linked_list_lru_cache_architecture.png" alt="LRU cache — HashMap + DLL structure and capacity-2 get/put trace" width="700">

Implementation algorithm:-
    
    
    lru(x) {
        // look for x in HashTable
    
        // a. If found (Hit), find the reference of the node in DLL.
        //    And move the node to the front of DLL.
    
        // b. If not found (miss)
            // 1. Insert a new node at the front of the DLL
            // 2. Insert an entry into the HashTable
    }

Time complexity:- Hit: O(1), Miss: O(1).

Example Implementation in Java:
```java
import java.util.HashMap;
import java.util.Map;

class LRUCache {
    class Node {
        int key, value;
        Node prev, next;

        public Node(int key, int value) {
            this.key = key;
            this.value = value;
        }
    }

    private final int capacity;
    private final Map<Integer, Node> map;
    private final Node head, tail;

    public LRUCache(int capacity) {
        this.capacity = capacity;
        this.map = new HashMap<>();
        this.head = new Node(0, 0);
        this.tail = new Node(0, 0);
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        if (!map.containsKey(key)) {
            return -1;
        }
        Node node = map.get(key);
        remove(node);
        insert(node);
        return node.value;
    }

    public void put(int key, int value) {
        if (map.containsKey(key)) {
            remove(map.get(key));
        } else if (map.size() == capacity) {
            remove(tail.prev);
        }
        insert(new Node(key, value));
    }

    private void remove(Node node) {
        map.remove(node.key);
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void insert(Node node) {
        map.put(node.key, node);
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }
}
```

Here’s an example class to demonstrate the use of the LRU Cache we’ve implemented. We’ll create an instance of the `LRUCache` and perform some `get` and `put` operations to see how the cache behaves.

Example Usage:
```java
public class TestLRUCache {
    public static void main(String[] args) {
        // Create an LRUCache with capacity 2
        LRUCache cache = new LRUCache(2);

        // Perform some put operations
        cache.put(1, 1); // Cache is {1=1}
        cache.put(2, 2); // Cache is {1=1, 2=2}

        // Perform a get operation
        System.out.println(cache.get(1)); // Returns 1, Cache is {2=2, 1=1}

        // Perform another put operation
        cache.put(3, 3); // LRU key was 2, evicts key 2, Cache is {1=1, 3=3}

        // Try to get a value that was evicted
        System.out.println(cache.get(2)); // Returns -1 (not found)

        // Perform another put operation
        cache.put(4, 4); // LRU key was 1, evicts key 1, Cache is {3=3, 4=4}

        // Check some values
        System.out.println(cache.get(1)); // Returns -1 (not found)
        System.out.println(cache.get(3)); // Returns 3, Cache is {4=4, 3=3}
        System.out.println(cache.get(4)); // Returns 4, Cache is {3=3, 4=4}
    }
}
```

  1. **Create an LRUCache Instance** : Initialize the LRU Cache with a capacity of 2.
  2. **Perform Operations** :

- `put(1, 1)`: Adds (1, 1) to the cache.
- `put(2, 2)`: Adds (2, 2) to the cache.
- `get(1)`: Returns the value associated with key 1 and moves key 1 to the front (most recently used).
- `put(3, 3)`: Adds (3, 3) to the cache, evicts key 2 since it’s the least recently used.
- `get(2)`: Returns -1 since key 2 was evicted.
- `put(4, 4)`: Adds (4, 4) to the cache, evicts key 1.
- `get(1)`: Returns -1 since key 1 was evicted.
- `get(3)`: Returns the value associated with key 3.
- `get(4)`: Returns the value associated with key 4.

By following these steps, you can see how the LRU Cache maintains its capacity while ensuring the most recently used items are retained, and the least recently used items are evicted when necessary.

---

<a id="sort-list"></a>
## 21. Sort List (LC 148) 🔥

> [148 — Sort List](https://leetcode.com/problems/sort-list/) 🔥

Sort a linked list in O(n log n) time. Follow-up: can you do it in O(1) space?

**Example:**
- **Input:** `4→2→1→3`
- **Output:** `1→2→3→4`

> 💡 **Key Insight — Merge Sort on a linked list:** Unlike arrays, linked lists split in O(1) (just set `slow.next = null`). Top-down merge sort runs in O(n log n) / O(log n) stack space. Bottom-up iterative achieves O(1) space — acceptable to mention, not required unless asked.

```mermaid
flowchart TD
    A["4→2→1→3"] --> B["Split: [4→2] | [1→3]"]
    B --> C["Split again: [4]|[2]  [1]|[3]"]
    C --> D["Merge: [2→4] | [1→3]"]
    D --> E["Merge: 1→2→3→4 ✅"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,C,D secondary
    class E success
```

**Algorithm:**
1. Base case: null or single node → return as-is
2. Find middle using `fast = head.next` (left-biased split); disconnect: `slow.next = null`
3. Recursively sort both halves; merge (same helper as §13)

```java
class Solution {
    public ListNode sortList(ListNode head) {
        if (head == null || head.next == null) return head;

        ListNode slow = head, fast = head.next;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        ListNode second = slow.next;
        slow.next = null;

        ListNode left = sortList(head);
        ListNode right = sortList(second);
        return merge(left, right);
    }

    private ListNode merge(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0), cur = dummy;
        while (l1 != null && l2 != null) {
            if (l1.val <= l2.val) { cur.next = l1; l1 = l1.next; }
            else                  { cur.next = l2; l2 = l2.next; }
            cur = cur.next;
        }
        cur.next = (l1 != null) ? l1 : l2;
        return dummy.next;
    }
}
```

**⚡ Time Complexity:** O(n log n)  
**💾 Auxiliary Space:** O(log n) recursion stack; O(1) with bottom-up approach

---

<a id="rotate-list"></a>
## 22. Rotate List (LC 61) 🔥

> [61 — Rotate List](https://leetcode.com/problems/rotate-list/) 🔥

Given the head of a linked list, rotate it to the right by `k` places.

**Examples:**
- **Input:** `1→2→3→4→5`, k=2 → **Output:** `4→5→1→2→3`
- **Input:** `0→1→2`, k=4 → **Output:** `2→0→1`

> 💡 **Key Insight:** Rotate right by k = cut at position `(len - k % len)` from head. Always compute `k % len` first — if 0, no rotation needed. Make circular (tail → head), find new tail at `len - k % len - 1` steps, cut there.

```mermaid
flowchart TD
    A["1→2→3→4→5, k=2"] --> B["len=5, tail=5<br/>Make circular: 5.next=1"]
    B --> C["steps to new tail: 5-2-1=2<br/>new tail = node 3"]
    C --> D["new head = node 4<br/>cut: 3.next = null"]
    D --> E["4→5→1→2→3 ✅"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,C,D secondary
    class E success
```

**Algorithm:**
1. Find `len` and `tail`; make circular: `tail.next = head`
2. `k = k % len`; if `k == 0` return original head
3. New tail is `len - k - 1` steps from head; cut: `newTail.next = null`

```java
class Solution {
    public ListNode rotateRight(ListNode head, int k) {
        if (head == null || head.next == null || k == 0) return head;

        int len = 1;
        ListNode tail = head;
        while (tail.next != null) { tail = tail.next; len++; }

        k = k % len;
        if (k == 0) return head;

        tail.next = head;                   // make circular
        int steps = len - k - 1;
        ListNode newTail = head;
        for (int i = 0; i < steps; i++) newTail = newTail.next;

        ListNode newHead = newTail.next;
        newTail.next = null;                // cut the circle
        return newHead;
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1)

---

<a id="partition-list"></a>
## 23. Partition List (LC 86) 🔥

Problem: [86 — Partition List](https://leetcode.com/problems/partition-list/) 🔥

Given the head of a linked list and a value `x`, partition it so all nodes with values **less than** `x` come before nodes **≥ x**, preserving the original relative order within each partition.

**Example:**
- **Input:** `1→4→3→2→5→2`, `x = 3`
- **Output:** `1→2→2→4→3→5`

> 💡 **Key Insight — Two dummy heads, one pass:** Build two sub-lists simultaneously: `less` (values < x) and `greater` (values ≥ x). Traverse once, appending each node to its sub-list. Finally connect `lessTail → greaterHead` and null-terminate `greaterTail`. The `greater.next = null` step is critical — without it, the last `greater` node may still point into the original list, creating a cycle.

```mermaid
flowchart LR
    A["1→4→3→2→5→2, x=3"] --> B["less: 1→2→2<br/>greater: 4→3→5"]
    B --> C["Connect tails<br/>1→2→2→4→3→5 ✅"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B secondary
    class C success
```

**Algorithm:**
1. Create two dummy nodes: `lessDummy` and `greaterDummy`; set tail pointers to each
2. For each node: if `val < x` append to `less`, else append to `greater`
3. `greater.next = null` — sever any dangling forward link from the old list
4. `less.next = greaterDummy.next`; return `lessDummy.next`

```java
class Solution {
    public ListNode partition(ListNode head, int x) {
        ListNode lessDummy = new ListNode(0);
        ListNode greaterDummy = new ListNode(0);
        ListNode less = lessDummy, greater = greaterDummy;

        while (head != null) {
            if (head.val < x) {
                less.next = head;
                less = less.next;
            } else {
                greater.next = head;
                greater = greater.next;
            }
            head = head.next;
        }

        greater.next = null;
        less.next = greaterDummy.next;
        return lessDummy.next;
    }
}
```

**⚡ Time Complexity:** O(n) — single traversal  
**💾 Auxiliary Space:** O(1) — pointer rewiring only, no new nodes

---

<a id="24-quick-reference--all-practice-problems"></a>
## 24. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode** and **GeeksforGeeks** problem referenced in this document, organized by topic with difficulty and relevance.

### 🟢 Fundamentals

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [Array to Linked List](https://www.geeksforgeeks.org/problems/introduction-to-linked-list/1) | GFG | 🟢 Easy | [§1 Implementation](#single-linked-list-implementation) | VH 🔥🔥 |
| 2 | [Count Nodes of Linked List](https://www.geeksforgeeks.org/problems/count-nodes-of-linked-list/0) | GFG | 🟢 Easy | [§1a Print Elements](#a-print-elements) | High 🔥 |
| 3 | [Linked List Insertion](https://www.geeksforgeeks.org/problems/linked-list-insertion-1587115620/0) | GFG | 🟢 Easy | [§1b Insertion](#b-insert-in-single-linked-list) | High 🔥 |
| 4 | [Search in Linked List](https://www.geeksforgeeks.org/problems/search-in-linked-list-1664434326/1) | GFG | 🟢 Easy | [§1d Search](#d-search-in-single-linked-list) | High 🔥 |
| 5 | [Introduction to DLL](https://www.geeksforgeeks.org/problems/introduction-to-doubly-linked-list/1) | GFG | 🟢 Easy | [§2 Doubly Linked List](#doubly-linked-list) | Medium ⚡ |
| 6 | [Insert in DLL](https://www.geeksforgeeks.org/problems/insert-a-node-in-doubly-linked-list/1) | GFG | 🟢 Easy | [§2a Insert in DLL](#a-insert-in-doubly-linked-list) | Medium ⚡ |
| 7 | [Reverse a DLL](https://www.geeksforgeeks.org/problems/reverse-a-doubly-linked-list/1) | GFG | 🟢 Easy | [§2b Reverse in DLL](#b-reverse-in-doubly-linked-list) | High 🔥 |
| 8 | [Delete in DLL](https://www.geeksforgeeks.org/problems/delete-node-in-doubly-linked-list/1) | GFG | 🟢 Easy | [§2c Delete in DLL](#c-delete-in-doubly-linked-list) | Medium ⚡ |

### 🟡 Basic Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 9 | [Insert in Sorted List](https://www.geeksforgeeks.org/problems/insert-in-a-sorted-list/1) | GFG | 🟢 Easy | [§6 Insert Sorted](#6-insert-in-a-sorted-singly-linked-list) | Medium ⚡ |
| 10 | [876 — Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) | LC | 🟢 Easy | [§7 Middle Element](#7-find-the-middle-of-linkedlist) | VH 🔥🔥 |
| 11 | [Nth node from end](https://www.geeksforgeeks.org/problems/nth-node-from-end-of-linked-list/1) | GFG | 🟢 Easy | [§8 N-th Node](#8-find-n-th-node-from-end-of-linked-list) | VH 🔥🔥 |
| 12 | [19 — Remove Nth Node From End](https://leetcode.com/problems/remove-nth-node-from-end-of-list/description/) | LC | 🟡 Medium | [§3a Delete N-th Node](#a-delete-n-th-node-from-end-of-linked-list) | VH 🔥🔥 |
| 13 | [2095 — Delete the Middle Node](https://leetcode.com/problems/delete-the-middle-node-of-a-linked-list/description/) | LC | 🟡 Medium | [§3b Delete Middle Node](#b-delete-the-middle-node-of-a-linked-list) | High 🔥 |
| 14 | [206 — Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/description/) | LC | 🟢 Easy | [§9 Reverse](#9-reverse-a-linked-list) | VH 🔥🔥 |
| 15 | [83 — Remove Duplicates (Sorted)](https://leetcode.com/problems/remove-duplicates-from-sorted-list/description/) | LC | 🟢 Easy | [§10 Remove Duplicates](#10-remove-duplicates-from-a-sorted-linked-list) | High 🔥 |
| 16 | [82 — Remove Duplicates II](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/description/) | LC | 🟡 Medium | [§5a Remove Duplicates II](#a-remove-duplicates-sorted-ii) | High 🔥 |
| 17 | [Remove Duplicates (Unsorted)](https://www.geeksforgeeks.org/problems/remove-duplicates-from-an-unsorted-linked-list/1) | GFG | 🟢 Easy | [§5b Remove Duplicates (Unsorted)](#b-remove-duplicates-unsorted) | Medium ⚡ |
| 18 | [237 — Delete Node in a Linked List](https://leetcode.com/problems/delete-node-in-a-linked-list/) | LC | 🟡 Medium | [§11 Delete Node](#11-delete-a-node-with-only-a-pointer-given-to-it) | High 🔥 |
| 19 | [24 — Swap Nodes in Pairs](https://leetcode.com/problems/swap-nodes-in-pairs/) | LC | 🟡 Medium | [§12 Pairwise Swap](#12-pairwise-swap-nodes-of-a-linked-list) | Medium ⚡ |
| 20 | [21 — Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | LC | 🟢 Easy | [§13 Merge Sorted](#13-merge-two-sorted-linkedlist) | VH 🔥🔥 |
| 21 | [234 — Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/) | LC | 🟢 Easy | [§14 Palindrome](#14-palindrome-linked-list) | High 🔥 |
| 22 | [2 — Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) | LC | 🟡 Medium | [Add Two Numbers](#add-two-numbers) | VH 🔥🔥 |

### 🔴 Advanced Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 23 | [25 — Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) | LC | 🔴 Hard | [§15 Reverse K-Group](#15-reverse-a-linked-list-in-group) | VH 🔥🔥 |
| 24 | [141 — Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | LC | 🟢 Easy | [§16 Detect Loop](#16-detect-loop-in-a-linked-list) | VH 🔥🔥 |
| 25 | [Remove loop in Linked List](https://www.geeksforgeeks.org/problems/remove-loop-in-linked-list/1) | GFG | 🟡 Medium | [§11a Remove Loop](#a-detect-and-remove-loop-in-a-linked-list) | VH 🔥🔥 |
| 26 | [Find Length of Loop](https://www.geeksforgeeks.org/problems/find-length-of-loop/1) | GFG | 🟡 Medium | [§11b Length of Loop](#b-find-the-length-of-loop) | Medium ⚡ |
| 27 | [142 — Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/) | LC | 🟡 Medium | [§11c First Node Loop](#c-find-the-first-node-of-the-loop) | High 🔥 |
| 28 | [Segregate Even and Odd Nodes](https://www.geeksforgeeks.org/problems/segregate-even-and-odd-nodes-in-a-linked-list5035/1) | GFG | 🟡 Medium | [§12 Segregate](#17-segregate-even-and-odd-nodes-of-a-linked-list) | Medium ⚡ |
| 29 | [328 — Odd Even Linked List](https://leetcode.com/problems/odd-even-linked-list/) | LC | 🟡 Medium | [§12 Segregate](#17-segregate-even-and-odd-nodes-of-a-linked-list) | Medium ⚡ |
| 30 | [160 — Intersection of Two Lists](https://leetcode.com/problems/intersection-of-two-linked-lists/) | LC | 🟢 Easy | [§13 Intersection](#18-intersection-point-of-two-linked-lists) | High 🔥 |
| 31 | [138 — Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/) | LC | 🟡 Medium | [§14 Clone List](#19-clone-a-linked-list-with-random-references) | VH 🔥 |
| 32 | [146 — LRU Cache](https://leetcode.com/problems/lru-cache/) | LC | 🟡 Medium | [§15 LRU Cache](#20-lru-least-recently-used-cache-design) | VH 🔥🔥 |
| 33 | [92 — Reverse Linked List II](https://leetcode.com/problems/reverse-linked-list-ii/) | LC | 🟡 Medium | [§9a Reverse LL II](#a-reverse-linked-list-ii) | VH 🔥🔥 |
| 34 | [23 — Merge K Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | LC | 🔴 Hard | [§13a Merge K Lists](#a-merge-k-sorted-lists) | VH 🔥🔥 |
| 35 | [143 — Reorder List](https://leetcode.com/problems/reorder-list/) | LC | 🟡 Medium | [§14a Reorder List](#a-reorder-list) | VH 🔥🔥 |
| 36 | [287 — Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/) | LC | 🟡 Medium | [§16d Find Duplicate](#d-find-the-duplicate-number-floyds-on-array) | High 🔥 |
| 37 | [148 — Sort List](https://leetcode.com/problems/sort-list/) | LC | 🟡 Medium | [Sort List](#sort-list) | High 🔥 |
| 38 | [61 — Rotate List](https://leetcode.com/problems/rotate-list/) | LC | 🟡 Medium | [Rotate List](#rotate-list) | High 🔥 |
| 39 | [86 — Partition List](https://leetcode.com/problems/partition-list/) | LC | 🟡 Medium | [Partition List](#partition-list) | High 🔥 |

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  : 18 problems  ████████████████░░░░░░░░░░  (46%)
🟡 Medium        : 19 problems  █████████████████░░░░░░░░░  (49%)
🔴 Hard          :  2 problems  █░░░░░░░░░░░░░░░░░░░░░░░░░  ( 5%)
─────────────────────────────
📌 Total         : 39 problems
🔗 LeetCode      : 27 problems
🔗 GeeksforGeeks : 11 problems
```

> 💡 **Tip:** Start with 🟢 Easy problems to build fundamentals, then progress to 🟡 Medium. The 🔴 Hard problem (Reverse Nodes in k-Group) is frequently asked in **FAANG** interviews.

---

<a id="25-section-coverage-tracker"></a>