# 📚 Stack Data Structure

> 🎯 **A comprehensive guide** to the Stack data structure — covering LIFO operations, implementations (Array, ArrayList, LinkedList), and essential interview problems from monotonic stacks to expression evaluation.

The Stack follows the **LIFO** (Last In First Out) order. The insertion is called **PUSH**, and the deletion is called **POP**. Elements are added and removed from the top. Stack Operations:-

**① The five operations — all O(1):**

```mermaid
graph LR
    A["Stack Operations"] --> B["push: Add to top"]
    A --> C["pop: Remove from top"]
    A --> D["peek: View top element"]
    A --> E["isEmpty: Check if empty"]
    A --> F["size: Get count"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class A primary
    class B,C success
    class D,E,F secondary
```

**② The principle those operations enforce:**

```mermaid
graph LR
    G["LIFO Principle"] --> H["Last In First Out"]
    G --> I["Like a stack of plates"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef info fill:#3B82F6,stroke:#3B82F6,color:#fff

    class G secondary
    class H,I info
```

> Green in ① marks the two **mutating** operations (`push`/`pop`) — the only ones that can overflow or underflow. Everything else is a read.

- isEmpty(): Returns true if stack is empty, else false.
- push(x): Inserts an item to the top of the stack.
- pop(): Removes an item from the top.
- peek(): Returns the top item.
- size(): Returns the size of stack.

> ### 🎯 Interview Relevance Guide — Theory Sections
>
> #### 🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**Stack Operations overview**](#stack-implementation-in-java) | Know push/pop/peek — O(1) for all, every interview assumes this |  
> | [**Stack in Java**](#stack-in-java) | Must know `ArrayDeque` vs `Stack` — interviewers expect you to use `ArrayDeque` |  
> | [**Applications of Stack**](#stack-implementation-in-java) | "Name 3 applications of stack" is a classic warm-up question |
>
> #### ⭐ Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**Array-based implementation**](#stack-implementation-in-java) | Understand fixed-size stack with overflow/underflow — rarely asked to code |  
> | [**ArrayList-based implementation**](#stack-implementation-in-java) | Know dynamic resizing concept, but you'll always use `ArrayDeque` in practice |  
> | [**LinkedList-based implementation**](#stack-implementation-in-java) | Good to know O(1) worst case vs ArrayList's amortized — rarely asked directly |  
> | [**Two Stacks in an Array**](#implement-two-stacks-in-an-array) | Low–Medium relevance — academic exercise, rarely asked in interviews |  
> | [**K Stacks in an Array**](#implement-k-stacks-in-an-array) | Low–Medium relevance — academic exercise, interesting concept but rarely asked |
>
> 💡 **~30% of the theory is interview-relevant.** Focus on the **conceptual understanding** (LIFO, O(1) operations, when to use stack) and the **Java API** (`ArrayDeque`). Skip the **detailed implementations**. Your time is better spent on the **9 problem sections** that follow.

---

## 1. 📑 Table of Contents 💤

#### 🟢 Fundamentals
- [2. Stack Implementation in Java ⚡](#2-stack-implementation-in-java)
  - Array-based · ArrayList-based · LinkedList-based
  - [Applications of Stack](#2-stack-implementation-in-java)
- [3. Implement Two Stacks in an Array 💤](#3-implement-two-stacks-in-an-array)
- [4. Implement K Stacks in an Array 💤](#4-implement-k-stacks-in-an-array)
- [5. Stack in Java 🔥🔥](#5-stack-in-java)
  - `Stack` vs `ArrayDeque` comparison

#### 🟡 Basic Problems
- [6. Check for Balanced Parenthesis in a String 🔥🔥](#6-check-for-balanced-parenthesis-in-a-string)
- [7. Previous Greater Element 🔥🔥](#7-previous-greater-element)
- [8. Next Greater Element 🔥🔥](#8-next-greater-element)
  - [8.a Daily Temperatures — LC 739 🔥🔥](#8a-daily-temperatures--lc-739)
- [9. Stock Span Problem 🔥](#9-stock-span-problem)
  - [9.b Car Fleet — LC 853 🔥](#9b-car-fleet--lc-853)
- [10. Largest Rectangular Area in a Histogram 🔥🔥](#10-largest-rectangular-area-in-a-histogram)
- [11. Largest Rectangle & Square with All 1's 🔥](#11-largest-rectangle--square-with-all-1s)
  - [11.a Maximal Rectangle (LC 85)](#11a-maximal-rectangle-lc-85)
  - [11.b Maximal Square — LC 221 (histogram variant) 🔴](#11b-maximal-square-lc-221)
- [12. Stack with getMin() in O(1) 🔥🔥](#12-stack-with-getmin-in-o1)
- [13. Generate Parentheses — LC 22 🔥](#13-generate-parentheses--lc-22)
- [14. Evaluate Reverse Polish Notation — LC 150 🔥](#14-evaluate-reverse-polish-notation--lc-150)
- [15. Basic Calculator II — LC 227 🔥🔥](#15-basic-calculator-ii--lc-227)
- [16. Basic Calculator — LC 224 🔥🔥](#16-basic-calculator--lc-224)

#### 🔴 Advanced Problems

> ⚠️ **FAANG / Product-Based Interview Note:** §17 (Infix/Postfix/Prefix Conversion) and §18 (Expression Evaluation) are **low relevance** for FAANG & product-based company interviews. They appear more in academic exams and service-based company rounds. **Skip or skim** these — for the interview-relevant expression problems, study §15 (LC 227) and §16 (LC 224) instead.

- [17. Infix, Prefix, and Postfix Conversion 💤](#17-infix-prefix-and-postfix-conversion)
  - [a. Infix to Postfix and Prefix](#a-infix-to-postfix-and-prefix-conversion)
  - [b. Prefix to Infix](#b-prefix-to-infix-conversion)
- [18. Evaluation of Postfix and Prefix Expressions 💤](#18-evaluation-of-postfix-and-prefix-expressions)
  - [a. Postfix Expression](#a-evaluation-of-postfix-expression)
  - [b. Prefix Expression](#b-evaluation-of-prefix-expression)

#### 📚 Reference

---

```java
import java.util.Stack;

public class StackExample {
    public static void main(String[] args) {
        Stack<Integer> s = new Stack<>();

        // Push elements onto the stack
        s.push(15);
        s.push(20);
        s.push(35);

        // Peek the top element
        System.out.println(s.peek());

        // Pop the top element
        s.pop();
        System.out.println(s.peek());

        // Print the size of the stack
        System.out.println(s.size());

        // Push another element
        s.push(5);
        System.out.println(s.peek());

        // Check if the stack is empty
        System.out.println(s.isEmpty());
    }
}
```

Output:-

35  
20  
2  
5  
false

<img src="img/stack_lifo_operations.png" alt="Stack LIFO — 6 states: push 15, 20, 35, pop, push 5, with peek after each" width="700"/>

⚠️ Corner conditions on Stack:-

**Overflow** : When push() called on a full stack. In Java, the Stack class grows dynamically.  
**Underflow** : when pop() or peek() is called on empty stack. Java throws EmptyStackException.

---

<a id="2-stack-implementation-in-java"></a>
<a id="stack-implementation-in-java"></a>

## 2. Stack Implementation in Java ⚡

<details>
<summary><b>See More</b></summary>

💻 **Array Based Implementation** with handling underflow and overflow conditions:-

**① The three backing stores:**

```mermaid
graph LR
    A["Stack Implementation"] --> B["Array-based"]
    A --> C["ArrayList-based"]
    A --> D["LinkedList-based"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class A primary
    class B,C,D secondary
```

**② Axis 1 — capacity behaviour:**

```mermaid
graph LR
    B["Array-based"] --> B1["Fixed size"]
    C["ArrayList-based"] --> C1["Dynamic resizing"]
    D["LinkedList-based"] --> D1["No resizing overhead"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class B,C,D secondary
    class B1,C1 warning
    class D1 success
```

**③ Axis 2 — cost of `push`/`pop`:**

```mermaid
graph LR
    B["Array-based"] --> B2["O 1 operations"]
    C["ArrayList-based"] --> C2["O 1 average"]
    D["LinkedList-based"] --> D2["O 1 worst case"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class B,C,D secondary
    class C2 warning
    class B2,D2 success
```

> Amber marks the catch on each axis: the array is **capacity-bound** (overflow is a real case you must handle), and the ArrayList's O(1) is only **amortized** because of resizing. The LinkedList is the only one that is O(1) **worst case** with no capacity limit — at the cost of a node object per element.
```java
public class MyStack {
    private int arr[];
    private int cap;
    private int top;

    public MyStack(int size) {
        arr = new int[size];
        cap = size;
        top = -1;
    }

    public boolean isEmpty() {
        return top == -1;
    }

    public boolean isFull() {
        return top == cap - 1;
    }

    public int size() {
        return top + 1;
    }

    public void push(int x) {
        if (isFull()) {
            System.out.println("Stack overflow. Unable to push " + x);
        } else {
            top++;
            arr[top] = x;
        }
    }

    public int pop() {
        if (isEmpty()) {
            System.out.println("Stack underflow. Unable to pop.");
            return -1;
        }
        int res = arr[top];
        top--;
        return res;
    }

    public int peek() {
        if (isEmpty()) {
            System.out.println("Stack is empty. Unable to peek.");
            return -1;
        }
        return arr[top];
    }
}
```

```java
public class Test {
    public static void main(String[] args) {
        MyStack myStack = new MyStack(5);
        myStack.push(10);
        myStack.push(20);
        System.out.println(myStack.pop()); // 20
        System.out.println(myStack.size()); // 1
    }
}
```

**Time Complexity:** O(1) for all operations (worst case)

**ArrayList Based Implementation for Dynamic Resizing**
```java
import java.util.ArrayList;

public class MyStack<T> {
    private ArrayList<T> al;

    public MyStack() {
        al = new ArrayList<>();
    }

    public boolean isEmpty() {
        return al.isEmpty();
    }

    public int size() {
        return al.size();
    }

    public void push(T x) {
        al.add(x);
    }

    public T pop() {
        if (isEmpty()) {
            System.out.println("Stack underflow. Unable to pop.");
            return null;
        }
        T res = al.get(al.size() - 1);
        al.remove(al.size() - 1);
        return res;
    }

    public T peek() {
        if (isEmpty()) {
            System.out.println("Stack is empty. Unable to peek.");
            return null;
        }
        return al.get(al.size() - 1);
    }
}
```

```java
public class Test {
    public static void main(String[] args) {
        MyStack<Integer> myStack = new MyStack<>();
        myStack.push(10);
        myStack.push(20);
        System.out.println(myStack.pop());
        System.out.println(myStack.size());
    }
}
```

**⚡ Time Complexity:** O(1) for all operations (average case)

**LinkedList Based Implementation**

When an ArrayList exceeds its capacity, it needs to resize, which involves creating a new array and copying all elements over, leading to potential performance hits during resizing.

If your primary operations are push and pop (which are at the beginning), and you want constant time performance with less concern for memory overhead, LinkedList is a better choice for Stack implementation. If you have a relatively stable size and want better cache performance with less frequent insertions and deletions, ArrayList might be the way to go.
```java
class Node {
    int data;
    Node next;

    public Node(int data) {
        this.data = data;
    }
}

public class MyStack {
    private Node head;
    private int size;

    public MyStack() {
        head = null;
        size = 0;
    }

    public boolean isEmpty() {
        return head == null;
    }

    public int size() {
        return size;
    }

    public void push(int x) {
        Node temp = new Node(x);
        temp.next = head; // Link the new node to the current head
        head = temp; // Update the head to the new node
        size++;
    }

    public int pop() {
        if (head == null) {
            System.out.println("Stack underflow. Unable to pop.");
            return Integer.MAX_VALUE;
        }
        int res = head.data;
        head = head.next;
        size--;
        return res;
    }

    public int peek() {
        if (head == null) {
            System.out.println("Stack underflow. Unable to pop.");
            return Integer.MAX_VALUE;
        }
        return head.data;
    }
}
```

```java
public class Test {
    public static void main(String[] args) {
        MyStack myStack = new MyStack();
        myStack.push(10);
        myStack.push(20);
        System.out.println(myStack.pop()); // 20
        System.out.println(myStack.size()); // 1
    }
}
```

**Time Complexity:** O(1) for all operations (worst case)

📋 **Applications of Stack**  
Here's a brief overview of some common stack applications:

- **Function Calls** : Manages function call information using the call stack.
- **Balanced Parentheses** : Checks if expressions have balanced brackets.
- **Reversing Items** : Reverses elements in a collection.
- **Infix to Prefix/Postfix** : Converts infix expressions to prefix/postfix.
- **Evaluation of Postfix/Prefix** : Evaluates postfix/prefix expressions.
- **Stock Span Problem** : Solves problems like finding stock spans. [Asked a lot in interviews].
- **Undo/Redo** : Implements undo/redo functionality in applications.
- **Navigation** : Manages back/forward navigation in browsers.

---

</details>

---

<a id="3-implement-two-stacks-in-an-array"></a>
<a id="implement-two-stacks-in-an-array"></a>

## 3. Implement Two Stacks in an Array 💤 

<details>
<summary><b>See More</b></summary>

🔀 We are given an array, we need to implement two stacks in it. Problem: [GFG](https://www.geeksforgeeks.org/problems/implement-two-stacks-in-an-array/1)

Sample:-

```mermaid
graph LR
    A[Array] --> B[Stack 1: Start from left]
    A --> C[Stack 2: Start from right]
    
    B --> D[top1 grows right]
    C --> E[top2 grows left]
    
    F[Condition: top1 < top2 - 1]
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    class A primary
    class F warning
```
```java
class TwoStacks {
    int arr[];

    void push1(int x) { . . . }
    void push2(int x) { . . . }

    int pop1() { . . . }
    int pop2() { . . . }

    int size1() { . . . }
    int size2() { . . . }

    int top1() { . . . }
    int top2() { . . . }
}
```

To implement two stacks within a single array, you can divide the array into two parts. One stack will start from the beginning of the array and grow towards the end, while the other stack will start from the end of the array and grow towards the beginning. This ensures that the two stacks don't overlap unless the array is full.
```java
public class TwoStacks {
    private int[] arr;
    private int size;
    private int top1, top2;

    public TwoStacks(int size) {
        this.size = size;
        arr = new int[size];
        top1 = -1;
        top2 = size;
    }

    public void push1(int x) {
        if (top1 < top2 - 1) {
            arr[++top1] = x;
        } else {
            System.out.println("Stack Overflow in stack 1");
        }
    }

    public void push2(int x) {
        if (top1 < top2 - 1) {
            arr[--top2] = x;
        } else {
            System.out.println("Stack Overflow in stack 2");
        }
    }

    public int pop1() {
        if (top1 >= 0) {
            int x = arr[top1--];
            return x;
        }
        System.out.println("Stack Underflow in stack 1");
        return Integer.MIN_VALUE;
    }

    public int pop2() {
        if (top2 < size) {
            int x = arr[top2++];
            return x;
        }
        System.out.println("Stack Underflow in stack 2");
        return Integer.MIN_VALUE;
    }

    public int size1() {
        return top1 + 1;
    }

    public int size2() {
        return size - top2;
    }

    public int top1() {
        if (top1 >= 0) {
            return arr[top1];
        }
        System.out.println("Stack 1 is empty");
        return Integer.MIN_VALUE;
    }

    public int top2() {
        if (top2 < size) {
            return arr[top2];
        }
        System.out.println("Stack 2 is empty");
        return Integer.MIN_VALUE;
    }
}
```

```java
public class Test {
    public static void main(String[] args) {
        TwoStacks ts = new TwoStacks(10);

        // Operations on stack 1
        ts.push1(10);
        ts.push1(20);
        ts.push1(30);

        System.out.println(ts.pop1()); // 30
        System.out.println(ts.top1()); // 20
        System.out.println(ts.size1()); // 2

        // Operations on stack 2
        ts.push2(100);
        ts.push2(200);
        ts.push2(300);

        System.out.println(ts.pop2()); // 300
        System.out.println(ts.top2()); // 200
        System.out.println(ts.size2()); // 2
    }
}
```

---

</details>

---

<a id="4-implement-k-stacks-in-an-array"></a>
<a id="implement-k-stacks-in-an-array"></a>

## 4. Implement K Stacks in an Array 💤

<details>
<summary><b>See More</b></summary>

🔢 Given an array, how to implement K stacks in it. Problem: [GFG](https://www.geeksforgeeks.org/problems/implement-k-stacks-in-an-array/0)

Sample:-

**① The four pieces of state K Stacks needs:**

```mermaid
graph LR
    A["K Stacks Implementation"] --> B["Single Array: arr"]
    A --> C["Top Array: top[k]"]
    A --> D["Next Array: next[n]"]
    A --> E["Free Index: free"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class A primary
    class B secondary
    class C,D,E warning
```

**② What each piece is responsible for:**

```mermaid
graph LR
    B["Single Array: arr"] --> F["Stores actual elements"]
    C["Top Array: top[k]"] --> G["Top index of each stack"]
    D["Next Array: next[n]"] --> H["Links nodes or free list"]
    E["Free Index: free"] --> I["Points to next free slot"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class B secondary
    class C,D,E warning
    class F,G,H,I success
```

> Cyan is the **data**; amber is the three pieces of **bookkeeping** that let `k` independent stacks share one array. The trick to remember: `next[]` does double duty — inside a stack it is the "link to the element below", and inside the unused region it is the free list.
```java
class KStacks {
    int arr[], cap;

    void push(int x, int sn) { ... }
    int pop(int sn) { ... }
    bool isEmpty(int sn) { ... }
    int size(int sn) { ... }
    int top(int sn) { ... }
}
```

Here sn represents stackNumber. We will pass the stackNumber everywhere in all the function and the value for sn will be from 0 to k-1.

To do this, we'll need a more complex approach that keeps track of multiple stacks using a single array. We'll also maintain auxiliary arrays to help manage the multiple stacks.

- Single Array for All Stacks: Use one array to store elements of all stacks.
- Top of Each Stack: Use an array to store the index of the top element of each stack.
- Next Array: Use an array to store the next free index in the array or to link indices for stacks.
- Free Index: Use an integer to store the beginning of the free list.

```java
class KStacks {
    private int[] arr;    // Array of size 'cap' to store actual content to be stored in stacks
    private int[] top;    // Array of size 'k' to store indexes of top elements of stacks
    private int[] next;   // Array of size 'cap' to store next entry in all stacks
    private int n, k;     // n = size of array, k = number of stacks
    private int free;     // To store the beginning index of the free list

    // Constructor to initialize k stacks in an array of size n
    public KStacks(int k, int n) {
        this.k = k;
        this.n = n;
        arr = new int[n];
        top = new int[k];
        next = new int[n];
        for (int i = 0; i < k; i++) {
            top[i] = -1;
        }
        free = 0;
        for (int i = 0; i < n - 1; i++) {
            next[i] = i + 1;
        }
        next[n - 1] = -1;  // -1 indicates the end of the free list
    }

    // Check if there is space available
    public boolean isFull() {
        return free == -1;
    }

    // Push x to stack number sn
    public void push(int x, int sn) {
        if (isFull()) {
            System.out.println("Stack Overflow");
            return;
        }

        int i = free;  // Store index of free slot
        free = next[i];  // Update the index of free slot to index of the next slot in free list
        next[i] = top[sn];  // Update next of top and then top for stack number 'sn'
        top[sn] = i;
        arr[i] = x;  // Push the element
    }

    // Pop from stack number sn
    public int pop(int sn) {
        if (isEmpty(sn)) {
            System.out.println("Stack Underflow");
            return Integer.MIN_VALUE;
        }

        int i = top[sn];  // Find index of top item in stack number 'sn'
        top[sn] = next[i];  // Change top to store next of previous top
        next[i] = free;  // Attach the previous top to the beginning of the free list
        free = i;
        return arr[i];
    }

    // Check if stack number 'sn' is empty
    public boolean isEmpty(int sn) {
        return top[sn] == -1;
    }

    // Size of stack number 'sn'
    public int size(int sn) {
        int count = 0;
        int i = top[sn];
        while (i != -1) {
            count++;
            i = next[i];
        }
        return count;
    }

    // Top element of stack number 'sn'
    public int top(int sn) {
        if (isEmpty(sn)) {
            System.out.println("Stack is empty");
            return Integer.MIN_VALUE;
        }
        return arr[top[sn]];
    }
}
```

---

</details>

---

<a id="5-stack-in-java"></a>
<a id="stack-in-java"></a>

## 5. Stack in Java 🔥🔥

- Collection (I)
  - List (I)
    - Vector
      - Stack
  - Queue (I)
    - Deque (I)
      - ArrayDeque

In Java Collection Stack is supported using 2 classes:- Stack and ArrayDeque. Stack class is child of Vector class. ArrayDeque class implements Deque interface.

In Java, both `Stack` and `ArrayDeque` can be used to implement stack-like behavior, but there are some key differences that may influence your choice:

**`Stack` Class:**

  1. **Inheritance** : `Stack` is a subclass of `Vector`, which means it inherits the synchronized methods of `Vector`. This makes `Stack` thread-safe by default.
  2. **Legacy Class** : `Stack` is considered a legacy class. It has been part of Java since version 1.0, and newer collections are preferred for stack operations.
  3. **Performance** : Due to its synchronization, `Stack` might have performance overhead in single-threaded contexts.

When to use `Stack`:

- When you need thread-safe operations without additional effort.
- When working with legacy code that already uses `Stack`.

**`ArrayDeque` Class**:

  1. **Interface** : `ArrayDeque` implements the `Deque` interface, making it a versatile double-ended queue. It can be used as both a stack and a queue.
  2. **Performance** : `ArrayDeque` is not thread-safe but offers better performance in single-threaded contexts. It avoids the overhead of synchronization.
  3. **Efficiency** : It provides efficient implementations for stack operations (push, pop, peek), as it is designed for LIFO operations.

When to use `ArrayDeque`:

- For non-thread-safe environments where performance is critical.
- When you need a modern, efficient stack implementation.
- When you require both stack and queue functionalities in your application.

```java
// Using Stack
import java.util.Stack;

Stack<Integer> stack = new Stack<>();
stack.push(1);
stack.push(2);
System.out.println(stack.pop()); // 2
System.out.println(stack.peek()); // 1
```

```java
// Using ArrayDeque
import java.util.ArrayDeque;
import java.util.Deque;

Deque<Integer> dequeStack = new ArrayDeque<>();
dequeStack.push(1);
dequeStack.push(2);
System.out.println(dequeStack.pop()); // 2
System.out.println(dequeStack.peek()); // 1
```

In most modern applications, **`ArrayDeque` is preferred** due to its efficiency and flexibility. However, choose `Stack` if you specifically need its thread-safe properties or if you’re working with legacy code. In single threaded environment `ArrayDeque` is more preferred.

Both implementation internally uses dynamic size array implementation (not LinkedList) therefore all operations have time complexity O(1).

---

<a id="6-check-for-balanced-parenthesis-in-a-string"></a>
## 6. Check for Balanced Parenthesis in a String 🔥🔥

🔍 **Problem Statement:** Given a string of parentheses ({, }, (, ), [, ]), check if this string is balanced or not. Problem: [LeetCode 20](https://leetcode.com/problems/valid-parentheses/description/) 🔥🔥 | [GFG](https://www.geeksforgeeks.org/problems/parenthesis-checker2744/1) 🔥🔥

**① Outer skeleton — one pass, and the final "stack must be empty" check:**

```mermaid
flowchart LR
    A["Start: string"] --> B["Initialize stack"]
    B --> C{"For each character"}
    C --> BODY["Handle the bracket<br/>(see ②)"]
    BODY --> J{"More characters?"}
    J -->|Yes| C
    J -->|No| K{"Stack empty?"}
    K -->|Yes| L["Balanced"]
    K -->|No| G["Not balanced"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff

    class A primary
    class B,C,J,K secondary
    class BODY primary
    class L success
    class G danger
```

**② Per-character handling — the two ways an input can be rejected:**

```mermaid
flowchart LR
    D{"Is opening bracket?"} -->|Yes| E["Push to stack"]
    D -->|No| F{"Stack empty?"}
    F -->|Yes| G["Not balanced"]
    F -->|No| H{"Matches top?"}
    H -->|Yes| I["Pop from stack"]
    H -->|No| G

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff

    class D,F,H secondary
    class E,I success
    class G danger
```

> The red **Not balanced** node is shared by both diagrams — there are exactly **three** failure paths: a closer with an empty stack (`)` before `(`), a closer that mismatches the top (`(]`), and leftover openers at the end (`((`). Missing the third is the classic bug in this problem.

**Examples:**
- **Input:** `S = "{[()]}"`  
  **Output:** `Yes`
- **Input:** `S = "{(})"`  
  **Output:** `No`
- **Input:** `S = "{[]}"`  
  **Output:** `Yes`
- **Input:** `S = "{[()()]}"`  
  **Output:** `Yes`

<img src="img/stack_balanced_parentheses.png" alt="Balanced Parentheses — stack walkthrough for {[()]} with push/pop/match steps" width="700"/>

In the context of parentheses, "balanced" means that each opening parenthesis ((, {, [) has a corresponding closing parenthesis (), }, ]), and the pairs of parentheses are correctly nested. The bracket which was opened recently should be closed first.
```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Test {
    public static void main(String[] args) {
        String str = "{[()]}";
        System.out.println(isBalanced(str)); // true
    }

    private static boolean isBalanced(String str) {
        Deque<Character> deque = new ArrayDeque<>();
        for (int i = 0; i < str.length(); i++) {
            char ch = str.charAt(i);
            if (ch == '(' || ch == '{' || ch == '[') {
                deque.push(ch);
            } else {
                if (deque.isEmpty()) {
                    return false;
                } else if (!matching(deque.peek(), ch)) {
                    return false;
                } else {
                    deque.pop();
                }
            }
        }
        return deque.isEmpty();
    }

    public static boolean matching(char a, char b) {
        return ((a == '(' && b == ')') || 
                (a == '{' && b == '}') || 
                (a == '[' && b == ']'));
    }
}
```

We can also take help of HashMap to store the parenthesis as follows:-
```java
private static boolean isBalanced(String str) {
    // Map for matching parentheses pairs
    Map<Character, Character> map = Map.of('(', ')', '[', ']', '{', '}');
    Deque<Character> deque = new ArrayDeque<>();

    for (int i = 0; i < str.length(); i++) { 
        char ch = str.charAt(i);
        
        // If it's an opening parenthesis, push to stack
        if (map.containsKey(ch)) {
            deque.push(ch);
        } else { // If it's a closing parenthesis
            // Check if stack is empty or doesn't match the top of the stack
            if (deque.isEmpty() || ch != map.get(deque.peek())) {
                return false;
            }
            // Pop the matching opening parenthesis from stack
            deque.pop();
        }
    }

    // Stack should be empty if all parentheses are balanced
    return deque.isEmpty();
}
```

<details>
<summary><b>🤔 Doubt: Should I use HashMap or without HashMap in interview?</b></summary>

Both are valid. Lead with the **HashMap version** — it signals better instincts.

**Without HashMap** — `matching()` helper with 3 OR conditions:
- Simple, no extra space, instantly readable
- Hardcoded — if bracket types change, you update multiple places

**With HashMap** — `Map.of('(', ')', '[', ']', '{', '}')`:
- Cleaner lookup, easily extensible (add `<>` in one line)
- No separate helper method — the map encodes the relationship directly
- Shows Java fluency with `Map.of()`

**What to say in the interview:** *"I'm using a HashMap to map each opening bracket to its closing pair — this keeps the logic clean and makes it trivial to extend."*

That one line shows you're thinking about design, not just solving the problem. The interviewer may ask *"what if we add `<>` brackets?"* — with HashMap you just add one entry.

---

</details>
<br/>

---

<a id="7-previous-greater-element"></a>
## 7. Previous Greater Element 🔥🔥

🔍 **Problem Statement:** Given an array of distinct integers, find the closest (position-wise) greater element on the left of every element. If there is no greater element on the left, then print -1. Problem: [GFG](https://www.geeksforgeeks.org/problems/previous-greater-element/1) 🔥🔥

**Examples:**
- **Input:** `arr[] = [15, 10, 18, 12, 4, 6, 2, 8]`   
  **Output:** `-1 15 -1 18 12 12 6 12`   
- **Input:** `arr[] = [8, 10, 12]`   
  **Output:** `-1 -1 -1`   
- **Input:** `arr[] = [12, 10, 8]`   
  **Output:** `-1 12 10`

📦 **Method-1: Naive Solution**

For each element, scan all elements to its left and return the first one greater than it.

```java
private static int[] previousGreaterEle(int[] arr) {
    int[] result = new int[arr.length];
    for (int i = 0; i < arr.length; i++) {
        result[i] = -1;
        for (int j = i - 1; j >= 0; j--) {
            if (arr[j] > arr[i]) {
                result[i] = arr[j];
                break;
            }
        }
    }
    return result;
}
```

**⚡ Time Complexity:** O(n²)  
**💾 Auxiliary Space:** O(1)

📦 **Method-2: Using Stack**

**Algorithm:**
1. Traverse the array left to right, maintaining a stack of elements in decreasing order.
2. For each element, pop all stack elements that are smaller or equal -- they cannot be the previous greater element.
3. If the stack is non-empty, the top is the closest greater element on the left; otherwise result is -1. Push the current element.

**① Outer skeleton — a single left-to-right pass over the array:**

```mermaid
flowchart LR
    A["Start: array"] --> B["Initialize stack"]
    B --> C["For each element"]
    C --> BODY["Resolve this element<br/>(see ②)"]
    BODY --> J{"More elements?"}
    J -->|Yes| C
    J -->|No| K["Return results"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,C,J secondary
    class BODY primary
    class K success
```

**② Per-element work — the monotonic-stack core: drain, read, push:**

```mermaid
flowchart LR
    D{"Stack not empty &&<br/>stack top &lt;= current?"} -->|Yes| E["Pop from stack"]
    E --> D
    D -->|No| F{"Stack empty?"}
    F -->|Yes| G["Result = -1"]
    F -->|No| H["Result = stack top"]
    G --> I["Push current element"]
    H --> I

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff

    class D,F secondary
    class E warning
    class G danger
    class H success
    class I secondary
```

> ② is the violet **Resolve this element** node of ① expanded. The `E → D` self-loop is the amortising detail: each element is pushed once and popped at most once across the whole run, which is why the nested loop is still **O(n)** overall, not O(n²). An empty stack after draining means nothing to the left is greater — hence `-1`.

```java
import java.util.ArrayDeque;
import java.util.Arrays;
import java.util.Deque;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 15, 10, 18, 12, 4, 6, 2, 8 };
        System.out.println(Arrays.toString(previousGreaterEle(arr)));
        // [-1, 15, -1, 18, 12, 12, 6, 12]
    }

    private static int[] previousGreaterEle(int[] arr) {
        int[] result = new int[arr.length];
        Deque<Integer> s = new ArrayDeque<>();
        for (int i = 0; i < arr.length; i++) {
            while (!s.isEmpty() && s.peek() <= arr[i]) {
                s.pop();
            }
            result[i] = s.isEmpty() ? -1 : s.peek();
            s.push(arr[i]);
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(n)

<details>
<summary><b>💡 Insight: Dry Run — arr[] = [15, 10, 18, 12, 4, 6, 2, 8]</b></summary>

> Stack shown as `[top, ..., bottom]`

| i | arr[i] | Stack before | Action | result[i] | Stack after |
|:---:|:---:|:---|:---|:---:|:---|
| 0 | 15 | `[]` | empty → nothing to pop | -1 | `[15]` |
| 1 | 10 | `[15]` | 15 > 10 → don't pop | 15 | `[10, 15]` |
| 2 | 18 | `[10, 15]` | 10 ≤ 18 → pop; 15 ≤ 18 → pop | -1 | `[18]` |
| 3 | 12 | `[18]` | 18 > 12 → don't pop | 18 | `[12, 18]` |
| 4 | 4 | `[12, 18]` | 12 > 4 → don't pop | 12 | `[4, 12, 18]` |
| 5 | 6 | `[4, 12, 18]` | 4 ≤ 6 → pop; 12 > 6 → stop | 12 | `[6, 12, 18]` |
| 6 | 2 | `[6, 12, 18]` | 6 > 2 → don't pop | 6 | `[2, 6, 12, 18]` |
| 7 | 8 | `[2, 6, 12, 18]` | 2 ≤ 8 → pop; 6 ≤ 8 → pop; 12 > 8 → stop | 12 | `[8, 12, 18]` |

**Output:** `[-1, 15, -1, 18, 12, 12, 6, 12]` ✅

**Key observation:** The stack always stays in **decreasing order** (top → bottom). Every element popped can never be a "previous greater" for any future element — the current element is already larger. This is why it's called a **monotonic decreasing stack**.

---

</details>
<br/>

---

<a id="8-next-greater-element"></a>
## 8. Next Greater Element — LC 496 🔥🔥

🔍 **Problem Statement:** Given an array of integers, find the next greater element (position-wise closest and on the right side) for every array element. Problem: [LeetCode 496](https://leetcode.com/problems/next-greater-element-i/) 🔥 | [GFG](https://www.geeksforgeeks.org/problems/next-larger-element-1587115620/1) 🔥🔥

**① Outer skeleton — identical to the previous problem except the traversal direction:**

```mermaid
flowchart LR
    A["Start: array"] --> B["Initialize stack"]
    B --> C["Traverse from right to left"]
    C --> BODY["Resolve this element<br/>(see ②)"]
    BODY --> J{"More elements?"}
    J -->|Yes| C
    J -->|No| K["Return results"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,C,J secondary
    class BODY primary
    class K success
```

**② Per-element work — unchanged monotonic-stack core: drain, read, push:**

```mermaid
flowchart LR
    D{"Stack not empty &&<br/>stack top &lt;= current?"} -->|Yes| E["Pop from stack"]
    E --> D
    D -->|No| F{"Stack empty?"}
    F -->|Yes| G["Result = -1"]
    F -->|No| H["Result = stack top"]
    G --> I["Push current element"]
    H --> I

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff

    class D,F secondary
    class E warning
    class G danger
    class H success
    class I secondary
```

> 🔑 Compare this pair with the Next-Greater-to-Left diagrams above: **only the ① traversal direction node changed** — ② is byte-identical. That is the whole "next greater/smaller on either side" family: one monotonic-stack body, four problems, differing only in traversal direction and the comparison operator.

**Examples:**
- **Input:** `arr[] = {5, 15, 10, 8, 6, 12, 9, 18}`  
  **Output:** `15, 18, 12, 12, 12, 18, 18, -1`
- **Input:** `arr[] = {10, 15, 20, 25}`  
  **Output:** `15, 20, 25, -1`
- **Input:** `arr[] = {25, 20, 15, 10}`
  **Output:** `-1, -1, -1, -1`

**Algorithm:**
1. Traverse the array right to left, maintaining a stack of elements in decreasing order.
2. For each element, pop all stack elements that are smaller or equal -- they are blocked by the current element.
3. If the stack is non-empty, the top is the next greater element on the right; otherwise result is -1. Push the current element.

<img src="img/stack_nge_monotonic_trace.png" alt="Next Greater Element — right-to-left trace table: popped values, result and stack after each step" width="700">

```java
import java.util.Arrays;
import java.util.Stack;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 5, 15, 10, 8, 6, 12, 9, 18 };
        System.out.println(Arrays.toString(nextGreaterEle(arr)));
        // [15, 18, 12, 12, 12, 18, 18, -1]
    }

    public static int[] nextGreaterEle(int[] arr) {
        int n = arr.length;
        int[] result = new int[n];
        Stack<Integer> stack = new Stack<>();

        for (int i = n - 1; i >= 0; i--) {
            while (!stack.empty() && stack.peek() <= arr[i]) {
                stack.pop();
            }
            result[i] = stack.empty() ? -1 : stack.peek();
            stack.push(arr[i]);
        }

        return result;
    }
}
```

> 🔗 **Related Problems:** [LeetCode 739 — Daily Temperatures](https://leetcode.com/problems/daily-temperatures/description/) 🔥🔥

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(n)

**LeetCode 496 - Next Greater Element I 🔥**

In LC 496, you're given **two arrays** — `nums1` (a subset of `nums2`) — and you need to find the next greater element **in `nums2`** for each element in `nums1`. The trick is to **precompute NGE for all elements of `nums2`** using a `HashMap`, then just look up the answers for `nums1`.

**Algorithm:**
1. Traverse `nums2` right to left using a monotonic stack to compute the next greater element for every element, storing results in a HashMap.
2. For each element in `nums1`, look up its next greater element from the map.
3. Return the result array.

```java
class Solution {
    public int[] nextGreaterElement(int[] nums1, int[] nums2) {
        // Step 1: Build a map of {element → next greater} for all elements in nums2
        Map<Integer, Integer> map = new HashMap<>();
        Deque<Integer> stack = new ArrayDeque<>();

        for (int i = nums2.length - 1; i >= 0; i--) {
            while (!stack.isEmpty() && stack.peek() <= nums2[i]) {
                stack.pop();
            }
            map.put(nums2[i], stack.isEmpty() ? -1 : stack.peek());
            stack.push(nums2[i]);
        }

        // Step 2: For each element in nums1, look up the answer from the map
        int[] result = new int[nums1.length];
        for (int i = 0; i < nums1.length; i++) {
            result[i] = map.get(nums1[i]);
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(n + m) — where n = nums2.length, m = nums1.length    
**💾 Auxiliary Space:** O(n)

---

<a id="8a-daily-temperatures--lc-739"></a>
### 8.a Daily Temperatures — LC 739 🔥🔥

🔍 **Problem Statement:** Given an array of daily temperatures, return an array `answer` where `answer[i]` is the number of days after day `i` until a warmer temperature. If no warmer day exists, `answer[i] = 0`. Problem: [LeetCode 739](https://leetcode.com/problems/daily-temperatures/) 🔥🔥

**Examples:**
- **Input:** `temperatures = [73, 74, 75, 71, 69, 72, 76, 73]`  
  **Output:** `[1, 1, 4, 2, 1, 1, 0, 0]`
- **Input:** `temperatures = [30, 40, 50, 60]`  
  **Output:** `[1, 1, 1, 0]`

**How this differs from Next Greater Element (§8):** NGE asks *what* the next greater value is. Daily Temperatures asks *how many days away* it is — so we store **indices** in the stack (not values), and the answer is `i - index`.

**Algorithm:**
1. Traverse left to right, maintaining a monotonic decreasing stack of **indices**.
2. For each day `i`, pop all indices `j` where `temperatures[j] < temperatures[i]` — day `i` is the first warmer day for those.
3. For each popped index `j`, set `result[j] = i - j`.
4. Push current index `i` onto the stack.

```java
class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int n = temperatures.length;
        int[] result = new int[n];
        Deque<Integer> stack = new ArrayDeque<>(); // stores indices

        for (int i = 0; i < n; i++) {
            while (!stack.isEmpty() && temperatures[stack.peek()] < temperatures[i]) {
                int idx = stack.pop();
                result[idx] = i - idx; // days until warmer
            }
            stack.push(i);
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(n) — each index pushed and popped at most once  
**💾 Auxiliary Space:** O(n)

<details>
<summary><b>💡 Insight: Dry Run — temperatures = [73, 74, 75, 71, 69, 72, 76, 73]</b></summary>

> Stack stores indices. `t[i]` = temperature at index i.

| i | t[i] | Stack before | Action | result updates | Stack after |
|:---:|:---:|:---|:---|:---|:---|
| 0 | 73 | `[]` | push 0 | — | `[0]` |
| 1 | 74 | `[0]` | t[0]=73 < 74 → pop 0; result[0]=1-0=**1** | result[0]=1 | `[1]` |
| 2 | 75 | `[1]` | t[1]=74 < 75 → pop 1; result[1]=2-1=**1** | result[1]=1 | `[2]` |
| 3 | 71 | `[2]` | t[2]=75 ≥ 71 → stop; push 3 | — | `[2,3]` |
| 4 | 69 | `[2,3]` | t[3]=71 ≥ 69 → stop; push 4 | — | `[2,3,4]` |
| 5 | 72 | `[2,3,4]` | t[4]=69 < 72 → pop 4; result[4]=5-4=**1**; t[3]=71 < 72 → pop 3; result[3]=5-3=**2**; t[2]=75 ≥ 72 → stop | result[3]=2, result[4]=1 | `[2,5]` |
| 6 | 76 | `[2,5]` | t[5]=72 < 76 → pop 5; result[5]=6-5=**1**; t[2]=75 < 76 → pop 2; result[2]=6-2=**4** | result[2]=4, result[5]=1 | `[6]` |
| 7 | 73 | `[6]` | t[6]=76 ≥ 73 → stop; push 7 | — | `[6,7]` |

Remaining stack `[6,7]` → result[6]=0, result[7]=0 (default)

**Output:** `[1, 1, 4, 2, 1, 1, 0, 0]` ✅

---

</details>
<br/>

---

<a id="9-stock-span-problem"></a>
## 9. Stock Span Problem — LC 901 🔥

📈 **Problem Statement:** Given a list of daily stock prices, the stock span for a day is the number of consecutive days leading up to that day, including the current day, for which the price of the stock was less than or equal to the price on that day. Problem: [LeetCode 901](https://leetcode.com/problems/online-stock-span/) 🔥 ✅ *leech cleared* | [GFG](https://www.geeksforgeeks.org/problems/stock-span-problem-1587115621/1) 🔥

**Input:** `[100, 80, 60, 70, 60, 75, 85]`  
**Output:** `[1, 1, 1, 2, 1, 4, 6]`

Explanation:

- On day 1, the price is 100. The span is 1 since there are no previous days.
- On day 2, the price is 80. The span is 1 since the previous day (100) is higher.
- On day 3, the price is 60. The span is 1 since the previous days (100, 80) are higher.
- On day 4, the price is 70. The span is 2 since the price of the previous day (60) is less than or equal to the current day’s price.
- On day 5, the price is 60. The span is 1.
- On day 6, the price is 75. The span is 4 (days 3, 4, 5 all have prices less than or equal to 75).
- On day 7, the price is 85. The span is 6 (days 2, 3, 4, 5, 6 all have prices less than or equal to 85).

**Example 2:**

**Input:** `[30, 20, 25, 28, 27, 29]`  
**Output:** `1 1 2 3 1 5`

**Corner Cases:**
- If array is sorted in ascending order then span will be 1 to n
- If the array is sorted in descending order then the span for every day is 1
- The span for 1st day is always 1

**Example 3:**

**Input:** `[10, 20, 30, 40]`  
**Output:** `[1, 2, 3, 4]`

**Example 4:**

**Input:** `[40, 30, 20, 10]`  
**Output:** `[1, 1, 1, 1]`

💡 Naive solution: Consider every element as first element and go to the left to check for the span.

**Algorithm:**
1. For each element, initialize span as 1.
2. Walk leftward from the current element, incrementing span while the previous price is less than or equal to the current price.
3. Stop when a greater price is found or the beginning is reached.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 100, 80, 60, 70, 60, 75, 85 };
        for (int i = 0; i < arr.length; i++) {
            int span = 1;
            for (int j = i - 1; j >= 0 && arr[j] <= arr[i]; j--) {
                span++;
            }
            System.out.print(span + " "); // 1 1 1 2 1 4 6 
        }
    }
}
```

**⚡ Time Complexity:** O(n²) — worst case when array is sorted in ascending order

⚡ A stack can be used to solve the problem efficiently. 

Observation: 

> Span = (Index of current element - Index of closest greater element on the left Side)

Assume we have array:- {60, 10, 20, 40, **35**, 30, 50, 70, 65}
We have found the span till 35, now we have to find the span for its next element. The next element can be either greater or smaller than 35 or equal to 35. What are the things we require from the previous span? 
- If the next element is < 35 then its previous greater element is 35.
- If the next element is > 35:-
    - If the number is between 35 and 40 (inclusive) then the previous greater element is 40.
    - If the number is between 40 and 60 (inclusive) then the previous greater element is 60.
    - If the number is > 60 then there is no greater element and the span will be index of the elememnt + 1.
- Hence we need to store 35, 40, and 60 in the stack.

> - Push index of the element in the stack, not the element.  
> - Remove all items which are smaller than or equal to the current element.  
> - `span = stack.isEmpty() ? i + 1 : i - stack.peek();`  
> - Push the current index onto the stack.

Here's a high-level description of the algorithm:

- Create an empty stack and initialize an array to store spans.
- Iterate through each price in the list.
- While the stack is not empty and the current price is greater than or equal to the price corresponding to the index on top of the stack, pop the stack.
- If the stack becomes empty, the span for the current price is the index + 1.
- Otherwise, the span for the current price is the difference between the current index and the index on top of the stack.
- Push the current index onto the stack.
- Continue the process for all prices.

**① Outer skeleton — one pass over the prices:**

```mermaid
flowchart LR
    A["Start: prices array"] --> B["Initialize stack and result"]
    B --> C["For each price"]
    C --> BODY["Compute this day's span<br/>(see ②)"]
    BODY --> H{"More prices?"}
    H -->|Yes| C
    H -->|No| I["Return spans"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,C,H secondary
    class BODY primary
    class I success
```

**② Per-price work — drain every earlier day this price beats, then the span falls out:**

```mermaid
flowchart LR
    D{"Stack not empty &&<br/>price &gt;= stack top?"} -->|Yes| E["Pop from stack"]
    E --> D
    D -->|No| F["Calculate span"]
    F --> G["Push current index"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class D secondary
    class E warning
    class F success
    class G secondary
```

> Note the stack holds **indices, not prices** — that is what lets `Calculate span` be a subtraction (`i - stack.peek()`) instead of another scan. When the stack empties, every prior day was cheaper, so the span is the whole prefix `i + 1`.

<img src="img/stack_stock_span.png" alt="Stock span — 7-day price bars with span values and per-day stack evolution" width="700">

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 100, 80, 60, 70, 60, 75, 85 };
        printSpan(arr);
    }

    private static void printSpan(int[] arr) {
        Deque<Integer> s = new ArrayDeque<>();
        for (int i = 0; i < arr.length; i++) {
            while (!s.isEmpty() && arr[s.peek()] <= arr[i]) {
                s.pop();
            }
            int span = s.isEmpty() ? i + 1 : i - s.peek();
            System.out.print(span + " ");
            s.push(i);
        }
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(n)

**LeetCode 901 - [LeetCode 901 — Online Stock Span](https://leetcode.com/problems/online-stock-span/description/) 🔥**

**Algorithm:**
1. Maintain a stack of `{price, span}` pairs.
2. For each new price, pop all entries with price less than or equal to the current, accumulating their spans.
3. Push the current price with its accumulated span; return the span.

```java
class StockSpanner {
    Deque<int[]> stack; // {price, span}

    public StockSpanner() {
        stack = new ArrayDeque<>();
    }
    
    public int next(int price) {
        int count = 1;
        while (!stack.isEmpty() && stack.peek()[0] <= price) {
            count += stack.pop()[1]; // accumulate the popped element's span
        }
        stack.push(new int[]{price, count});
        return count;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(n)

<details>
<summary><b>💡 Insight: Dry Run — prices = [100, 80, 60, 70, 60, 75, 85]</b></summary>

> Stack shown as `[top → ... → bottom]` with `{price, span}` pairs.

| Call | price | Stack before | Action | span | Stack after |
|:---:|:---:|:---|:---|:---:|:---|
| next(100) | 100 | `[]` | empty → nothing to pop; count = 1 | **1** | `[{100,1}]` |
| next(80) | 80 | `[{100,1}]` | 100 > 80 → stop; count = 1 | **1** | `[{80,1}, {100,1}]` |
| next(60) | 60 | `[{80,1}, {100,1}]` | 80 > 60 → stop; count = 1 | **1** | `[{60,1}, {80,1}, {100,1}]` |
| next(70) | 70 | `[{60,1}, {80,1}, {100,1}]` | 60 ≤ 70 → pop, count += 1 = 2; 80 > 70 → stop | **2** | `[{70,2}, {80,1}, {100,1}]` |
| next(60) | 60 | `[{70,2}, {80,1}, {100,1}]` | 70 > 60 → stop; count = 1 | **1** | `[{60,1}, {70,2}, {80,1}, {100,1}]` |
| next(75) | 75 | `[{60,1}, {70,2}, {80,1}, {100,1}]` | 60 ≤ 75 → pop, count += 1 = 2; 70 ≤ 75 → pop, count += 2 = 4; 80 > 75 → stop | **4** | `[{75,4}, {80,1}, {100,1}]` |
| next(85) | 85 | `[{75,4}, {80,1}, {100,1}]` | 75 ≤ 85 → pop, count += 4 = 5; 80 ≤ 85 → pop, count += 1 = 6; 100 > 85 → stop | **6** | `[{85,6}, {100,1}]` |

**Output:** `1 1 1 2 1 4 6` ✅

**Key insight:** By storing `{price, span}` pairs instead of just indices, popping a node merges its span into the current count in O(1) — no need to walk back through the array. This makes the online (streaming) variant as efficient as the batch version.

---

</details>
<br/>

---

<a id="9b-car-fleet--lc-853"></a>
### 9.b Car Fleet — LC 853 🔥

🔍 **Problem Statement:** `n` cars travel toward the same destination at `target` miles. `position[i]` is the starting position and `speed[i]` is the speed of car `i`. A car that catches a slower car forms a **fleet** (they travel together at the slower speed). Return the number of fleets that arrive. Problem: [LeetCode 853](https://leetcode.com/problems/car-fleet/) 🔥

**Examples:**
- **Input:** `target = 12, position = [10,8,0,5,3], speed = [2,4,1,1,3]`  
  **Output:** `3`  
  Explanation: Cars at 10 and 8 form one fleet (both arrive at time 1). Car at 0 arrives alone (time 12). Cars at 5 and 3 form a fleet (time 7 and 3 → car at 3 catches car at 5).

**Key Insight — sort + monotonic stack:**
1. Sort cars by **position descending** (closest to target first).
2. Compute **time to reach target** for each car: `time = (target - position) / speed`.
3. Walk through sorted cars. If a car takes **longer** than the car ahead (top of stack), it can never catch up — it forms a **new fleet**. Push its time.
4. If a car takes **less or equal** time, it catches the fleet ahead — do NOT push (it merges).
5. Stack size at the end = number of fleets.

```java
class Solution {
    public int carFleet(int target, int[] position, int[] speed) {
        int n = position.length;
        int[][] cars = new int[n][2];
        for (int i = 0; i < n; i++) {
            cars[i][0] = position[i];
            cars[i][1] = speed[i];
        }
        Arrays.sort(cars, (a, b) -> b[0] - a[0]); // sort by position descending

        Deque<Double> stack = new ArrayDeque<>();
        for (int[] car : cars) {
            double time = (double)(target - car[0]) / car[1];
            if (stack.isEmpty() || time > stack.peek()) {
                stack.push(time); // new fleet
            }
            // else: this car catches the fleet ahead — same fleet, don't push
        }
        return stack.size();
    }
}
```

**⚡ Time Complexity:** O(n log n) — dominated by sorting  
**💾 Auxiliary Space:** O(n)

<details>
<summary><b>💡 Insight: Why sort descending and why time > stack.peek()?</b></summary>

**Why sort descending (closest to target first)?**

A car can only be slowed down by a car *ahead* of it (closer to target). By processing from closest to farthest, when we process car `i`, all cars ahead of it are already in the stack. We can immediately check if car `i` will catch the nearest fleet.

**Why `time > stack.peek()` → new fleet?**

`stack.peek()` holds the time of the fleet immediately ahead. If `time > stack.peek()`, car `i` takes **longer** to arrive — it can never catch up. It becomes its own fleet.

If `time <= stack.peek()`, car `i` arrives at the same time or earlier. It catches the fleet ahead and gets slowed to that fleet's speed — it merges, adding no new fleet.

**Example trace:** `target=12, position=[10,8,0,5,3], speed=[2,4,1,1,3]`

After sort by position desc: `[(10,2), (8,4), (5,1), (3,3), (0,1)]`

Times: `(12-10)/2=1.0, (12-8)/4=1.0, (12-5)/1=7.0, (12-3)/3=3.0, (12-0)/1=12.0`

| Car (pos,spd) | time | stack.peek() | Action | Stack |
|:---:|:---:|:---:|:---:|:---|
| (10,2) | 1.0 | empty | push | `[1.0]` |
| (8,4) | 1.0 | 1.0 | 1.0 ≤ 1.0 → merge | `[1.0]` |
| (5,1) | 7.0 | 1.0 | 7.0 > 1.0 → push | `[7.0, 1.0]` |
| (3,3) | 3.0 | 7.0 | 3.0 ≤ 7.0 → merge | `[7.0, 1.0]` |
| (0,1) | 12.0 | 7.0 | 12.0 > 7.0 → push | `[12.0, 7.0, 1.0]` |

Stack size = **3** fleets ✅

---

</details>
<br/>

---

<a id="10-largest-rectangular-area-in-a-histogram"></a>
<a id="10-largest-rectangular-area-in-a-histogram"></a>

## 10. Largest Rectangular Area in a Histogram — LC 84 🔥🔥

📊 **Problem Statement:** Given an array representing the heights of bars in a histogram, find the largest rectangular area that can be formed in the histogram. Problem: [LeetCode 84](https://leetcode.com/problems/largest-rectangle-in-histogram/description/) 🔥🔥 | [GFG](https://www.geeksforgeeks.org/problems/maximum-rectangular-area-in-a-histogram-1587115620/1) 🔥🔥

**Input:** `heights = [2, 1, 5, 6, 2, 3]`  
**Output:** `10`

<img src="img/stack_histogram_largest_rect.png" alt="Largest rectangle in histogram — best area 5×2=10 (left=1, right=4) and the left/right/area table for every bar" width="700">

In the given example, the largest rectangle has an area of 10. This area is formed by the bars with heights [5, 6]. [Understanding the problem – better](https://www.youtube.com/watch?v=vhUxKxiconE). 

**Naive Solution O(n^2)**

Consider every element as the smallest bar, go to its left, and find the rectangle; the same is true for the right side.

**Algorithm:**
1. For each bar, treat it as the shortest bar in a potential rectangle.
2. Extend left and right as long as neighboring bars are at least as tall, accumulating the area.
3. Track and return the maximum area found across all bars.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 2, 1, 5, 6, 2, 3 };
        System.out.println(getMaxArea(arr)); // 10
    }

    private static int getMaxArea(int[] arr) {
        int res = 0, n = arr.length;
        for (int i = 0; i < n; i++) {
            int curr = arr[i];
            // left side
            for (int j = i - 1; j >= 0; j--) {
                if (arr[j] >= arr[i]) {
                    curr += arr[i];
                } else {
                    break;
                }
            }
            // right side
            for (int j = i + 1; j < n; j++) {
                if (arr[j] >= arr[i]) {
                    curr += arr[i];
                } else {
                    break;
                }
            }
            res = Math.max(res, curr);
        }
        return res;
    }
}
```

<details>
<summary><b>🔍 Dry Run: Naive O(n²) on {2, 1, 5, 6, 2, 3}</b></summary>

Tracking the code's own variables: `curr` starts at `arr[i]`, and **each** neighbor `≥ arr[i]` (scanning left, then right) adds one more `arr[i]` to `curr` — so `curr` directly accumulates the area `= arr[i] × (bars covered)`. There is no separate width/area variable. After both scans, `res = max(res, curr)`:

| i | h=arr[i] | left: bars ≥ h (each +h) | right: bars ≥ h (each +h) | curr | res |
|---|----------|--------------------------|---------------------------|------|-----|
| 0 | 2 | — (edge)              | — (idx1: 1<2 → break)    | 2  | 2  |
| 1 | 1 | idx0 → +1             | idx2,3,4,5 → +1×4        | 6  | 6  |
| 2 | 5 | — (idx1: 1<5 → break) | idx3 → +5                | **10** | 10 |
| 3 | 6 | — (idx2: 5<6 → break) | — (idx4: 2<6 → break)    | 6  | 10 |
| 4 | 2 | idx3,idx2 → +2×2      | idx5 → +2                | 8  | 10 |
| 5 | 3 | — (idx4: 2<3 → break) | — (edge)                 | 3  | 10 |

Answer = `res` = **10** (from bar at index 2, height 5, covering indices 2–3). Each bar re-scans its neighbors → **O(n²)**.

---

</details>
<br/>

**Better Solution O(n)**

**Algorithm:**
1. Use a monotonic stack to compute the previous smaller element index (`left[]`) and next smaller element index (`right[]`) for each bar.
2. For each bar, the rectangle width is `right[i] - left[i] - 1`, and area is `height[i] * width`.
3. Return the maximum area across all bars.

<details>
<summary><b>🤔 Doubt: Why PSE (previous smaller) and NSE (next smaller)? Why not previous/next largest?</b></summary>

**Core idea:** For each bar `i`, we treat it as the **shortest (bottleneck) bar** of the rectangle. The height of the rectangle is fixed at `arr[i]`, and we want to find the widest span where `arr[i]` remains the minimum height.

The rectangle can pass through bars that are **taller or equal** — they don't reduce the height. It is **blocked** only when it hits a bar **shorter** than `arr[i]`, because then `arr[i]` can no longer be the minimum across that span.

**Visual example:** `{2, 1, 5, 6, 2, 3}`, treating bar at index 2 (height = 5) as the bottleneck:

```
            |
        |   |
        |   |
        |   |       |
|       |   |   |   |
|   |   |   |   |   |
0   1   2   3   4   5
        ↑
treating as the shortest bar (height = 5)
```

- Extends **left** → blocked at index 1 (height = 1 < 5) ← **PSE**
- Extends **right** → blocked at index 4 (height = 2 < 5) ← **NSE**
- Width = `4 - 1 - 1 = 2`, Area = `5 × 2 = 10` ✓

**Why NOT previous/next largest?**

A taller bar does not limit the rectangle at all — it can be included at height `arr[i]`. Using the previous largest would find where bars get taller, which is irrelevant. The rectangle is cut short only by a bar that is **smaller**, so PSE/NSE give the correct boundaries.

**One-line rule:** PSE/NSE define the valid span where `arr[i]` remains the minimum — which is exactly the rectangle achievable at height `arr[i]`.

---

</details>
<br/>

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        int[] arr = { 2, 1, 5, 6, 2, 3 };
        System.out.println(getMaxArea(arr)); // 10
    }

    private static int getMaxArea(int[] arr) {
        int n = arr.length;
        int[] left = new int[n]; // Previous smaller element index
        int[] right = new int[n]; // Next smaller element index
        Deque<Integer> stack = new ArrayDeque<>();

        // Fill left array
        for (int i = 0; i < n; i++) {
            while (!stack.isEmpty() && arr[stack.peek()] >= arr[i]) {
                stack.pop();
            }
            left[i] = (stack.isEmpty()) ? -1 : stack.peek();
            stack.push(i);
        }

        stack.clear();

        // Fill right array
        for (int i = n - 1; i >= 0; i--) {
            while (!stack.isEmpty() && arr[stack.peek()] >= arr[i]) {
                stack.pop();
            }
            right[i] = (stack.isEmpty()) ? n : stack.peek(); // notice "n" not -1
            stack.push(i);
        }

        // Calculate max area
        int maxArea = 0;
        for (int i = 0; i < n; i++) {
            int width = right[i] - left[i] - 1;
            int area = arr[i] * width;
            maxArea = Math.max(maxArea, area);
        }

        return maxArea;
    }
}
```

<details>
<summary><b>🔍 Dry Run: Better O(n) (PSE/NSE arrays) on {2, 1, 5, 6, 2, 3}</b></summary>

`lf` = PSE index (−1 if none), `rf` = NSE index (n if none); `width = rf - lf - 1`, `area = h × width`:

| i | h | lf | rf | width | area |
|---|---|----|----|-------|------|
| 0 | 2 | -1 | 1  | 1     | 2    |
| 1 | 1 | -1 | 6  | 6     | 6    |
| 2 | 5 | 1  | 4  | 2     | **10** |
| 3 | 6 | 2  | 4  | 1     | 6    |
| 4 | 2 | 1  | 6  | 4     | 8    |
| 5 | 3 | 4  | 6  | 1     | 3    |

Max area = **10** (bar at index 2, height 5, spanning indices 2–3)

---

</details>
<br/>

**Efficient Solution O(n)**

<details>
<summary><b>🤔 Doubt: How does the single-pass efficient solution work?</b></summary>

The problem: for each bar, find how wide a rectangle it can form at its own height.

To know the width, you need two things:
- How far left can you go before hitting a shorter bar?
- How far right can you go before hitting a shorter bar?

Key observation: use a stack that stays sorted

Maintain a stack of indices where bar heights are strictly increasing from bottom to top. This means every bar in the stack is taller than the one below it.

```
arr = {2, 1, 5, 6, 2, 3}

After pushing 0,1,2,3:
stack (bottom→top) = [1, 2, 3]   heights = [1, 5, 6]
                                              ↑ increasing ✓
```

When you encounter a bar at index i that is shorter than the top of the stack, that shorter bar is the right boundary for the top bar — because it's the first bar to the right that breaks the height.

At that exact moment you know:
- Right boundary = i (current bar, the one that triggered the pop)
- Left boundary = new stack top after popping (the bar below, which is the first bar to the left shorter than the popped bar)
- Height = arr[popped index]

So you compute the area right there, during the pop.

Walk through {2, 1, 5, 6, 2, 3}:

```
i=0, h=2: stack empty → push 0.        stack=[0]
i=1, h=1: arr[0]=2 > 1 → pop 0
            stack empty → width = i = 1
            area = 2×1 = 2              stack=[] → push 1.  stack=[1]
i=2, h=5: arr[1]=1 < 5 → push 2.       stack=[1,2]
i=3, h=6: arr[2]=5 < 6 → push 3.       stack=[1,2,3]
i=4, h=2: arr[3]=6 > 2 → pop 3
            left boundary = stack top = 2
            width = 4 - 2 - 1 = 1
            area = 6×1 = 6
          arr[2]=5 > 2 → pop 2
            left boundary = stack top = 1
            width = 4 - 1 - 1 = 2
            area = 5×2 = 10  ← max so far
          arr[1]=1 < 2 → stop → push 4. stack=[1,4]
i=5, h=3: arr[4]=2 < 3 → push 5.       stack=[1,4,5]
```

After the loop, stack still has [1, 4, 5] — these bars never found a shorter bar to their right. To flush them, append a sentinel bar of height 0 at index n=6:

```
i=6, h=0: pop 5 → left=4, width=6-4-1=1, area=3×1=3
          pop 4 → left=1, width=6-1-1=4, area=2×4=8
          pop 1 → stack empty → width=6,  area=1×6=6
```

Max = 10 ✓

The code maps exactly to this:

```java
for (int i = 0; i <= n; i++) {
    int height = (i == n) ? 0 : arr[i];          // sentinel at i==n
    while (!stack.isEmpty() && arr[stack.peek()] > height) {
        int h = arr[stack.pop()];                 // popped bar = the rectangle's height
        int width = stack.isEmpty() ? i           // no PSE → span from index 0
                                    : i - stack.peek() - 1;  // PSE exists
        maxArea = Math.max(maxArea, h * width);
    }
    stack.push(i);
}
```

The while loop keeps popping as long as the current bar is shorter than the stack top — one arrival can resolve multiple bars at once (as happened at i=4 above).

---

</details>
<br/>

Video: [Efficient Solution](https://www.youtube.com/watch?v=jC_cWLy7jSI)

**Algorithm:**
1. Traverse bars left to right, pushing indices onto a stack while heights are non-decreasing.
2. When a shorter bar is encountered, pop the stack and compute the area using the popped height and the width between the current index and the new stack top.
3. After traversal, process remaining stack entries using a sentinel height of 0 to flush all bars.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        int[] arr = { 2, 1, 5, 6, 2, 3 };
        System.out.println(getMaxArea(arr)); // 10
    }

    private static int getMaxArea(int[] arr) {
        int n = arr.length;
        int maxArea = 0;
        Deque<Integer> stack = new ArrayDeque<>();

        for (int i = 0; i <= n; i++) {
            int height = (i == n) ? 0 : arr[i];
            while (!stack.isEmpty() && arr[stack.peek()] > height) {
                int h = arr[stack.pop()];
                int width = stack.isEmpty() ? i : i - stack.peek() - 1;
                maxArea = Math.max(maxArea, h * width);
            }
            stack.push(i);
        }

        return maxArea;
    }
}
```

<details>
<summary><b>🤔 Doubt: Why <code>>=</code> in naive/better but <code>></code> (strict) in the efficient solution?</b></summary>

Both `>=` and `>` produce the correct max — but they encode different semantics, and `>` is the right idiomatic choice for the single-pass version.

**The semantic difference**

| Code path | Condition | What it means |
|---|---|---|
| **Naive** `arr[j] >= arr[i]` | "Keep extending while neighbor is as tall or taller." | We explicitly walk outward to *include* equal-height bars in the rectangle. |
| **Better (2-pass)** `arr[stack.peek()] >= arr[i]` (pop) | "Pop past equal-heights too." | `left[i]` / `right[i]` end up pointing at the **strictly smaller** boundary — equal bars are skipped past. |
| **Efficient (1-pass)** `arr[stack.peek()] > height` (pop) | "Only pop when a strictly shorter bar arrives." | Equal bars stack together; the entire equal-height group gets flushed at once when a real blocker appears. |

**Why `>` (strict) in the 1-pass version**

Area is computed **inline at pop time**, not in a separate pass. When the popped bar's height *equals* the current bar, the current bar does **not actually block** the rectangle — it can extend right through it. Popping on `>=` would incorrectly terminate the popped bar's rectangle one bar too early.

Walk `arr = [2, 5, 5, 2]` with `>`:

```
i=3, h=2:
  arr[2]=5 > 2 → pop 2 → width = 3-1-1 = 1,  area = 5    (top 5, partial)
  arr[1]=5 > 2 → pop 1 → width = 3-0-1 = 2,  area = 10   ← bottom 5, full width ✓
```

The **bottom-most** equal bar captures the full correct width — max is preserved. With `>=` the popped bar at `i=2` would close at width 1 prematurely; the second equal bar (now alone on the stack) would still recover the full width later, so the answer comes out right, but the semantics are sloppier.

**Why `>=` in the 2-pass version**

There, area is computed in a separate final loop using `left[i]` and `right[i]`. We *want* both arrays to point at the **strictly smaller** neighbor, because the rectangle should span across equal-height bars. Popping equals (`>=`) is exactly how you skip past them to land on the strictly smaller boundary.

**One-line rule**

- **Two-pass:** `>=` → makes the boundary arrays *strictly smaller* indices.
- **One-pass:** `>` → keeps equal-height bars stacked, so the rectangle isn't cut off at an equal bar; the group flushes together when a real blocker arrives.

---

</details>
<br/>

Both approaches we’ve discussed have the same time complexity, (O(n)), where (n) is the number of elements in the array.

- **Better Approach** : This approach uses two passes over the array to compute the `left` and `right` arrays for the next and previous smaller elements. Each element is pushed and popped from the stack at most once, leading to an overall time complexity of (O(n)).
- **Efficient Approach** : This approach combines the calculations into a single loop where each element is pushed and popped from the stack at most once. This also results in a time complexity of (O(n)).

So, both approaches have the same time complexity, but the optimized approach is simpler and more elegant since it avoids the need for additional arrays (`left` and `right`) and directly computes the maximum area in a single pass. This often results in lower constant factors and better practical performance.

---

<a id="11-largest-rectangle--square-with-all-1s"></a>
## 11. Largest Rectangle & Square with All 1's 🔥

📐 Given an m x n binary matrix filled with 0's and 1's, find the largest rectangle containing only 1's and return its area. Prerequisite: [Largest Rectangular Area in a Histogram](#10-largest-rectangular-area-in-a-histogram). Problem: [LeetCode 85](https://leetcode.com/problems/maximal-rectangle/) 🔥🔥 | [LeetCode 221](https://leetcode.com/problems/maximal-square/description/) 🔥 | [GFG](https://www.geeksforgeeks.org/problems/max-rectangle/1) 🔥🔥

![Maximal Square](img/Maximal-Square.webp)

**How to think:**

A rectangle of 1's in a 2D matrix must have a bottom row somewhere. Fix that bottom row — now ask: for each column, how many consecutive 1's stack upward from this row? That gives you a **histogram of heights**.

```
Matrix:           After row 0:      After row 1:
1 0 1 0 0         1 0 1 0 0         2 0 2 1 1
1 0 1 1 1              ↓                 ↓
1 1 1 1 1         histogram at      histogram at
1 0 0 1 0           row 0             row 1

After row 2:      After row 3:
3 1 3 2 2         4 0 0 3 0
     ↓                 ↓
histogram at      histogram at
  row 2             row 3
```

Each histogram height `h` at column `j` means: "if this row is the bottom, column `j` can contribute `h` rows of 1's upward." The largest rectangle with its bottom at row `i` is exactly the **largest rectangle in that histogram**.

So the reduction is:
- For each row, build the histogram — increment if `'1'`, reset to 0 if `'0'`
- Run the histogram algorithm on it
- Track the global max

This turns an O(m×n) 2D problem into m calls of an O(n) histogram algorithm = **O(m×n)** total.

**Key difference — one line changes everything:**

| Problem | Inner loop line | Why |
|---|---|---|
| LC 85 — Maximal Rectangle | `h * width` | any rectangle shape is valid |
| LC 221 — Maximal Square | `Math.min(h, width)` | must be a square → side = min(h, w) |

<details>
<summary><b>🤔 Doubt: For Maximal Square (LC 221), is DP the optimal solution?</b></summary>

Yes — for **LC 221 lead with DP.** On *time*, DP and this histogram-stack approach are **tied at O(m×n)** (you must read every cell), but DP is simpler — no monotonic-stack edge cases (sentinel / flush off-by-one) — and drops trivially to O(n) space. The histogram approach shown in this section is really the **LC 85 Maximal Rectangle** scaffold reused; keep it for LC 85, where DP doesn't generalize to arbitrary rectangles.

➡️ The full DP solution (recurrence, padding trick, dry-run) lives in its canonical home: [`19_Dynamic_Programming.md → §24 Maximal Square`](19_Dynamic_Programming.md#24-maximal-square).

---

</details>
<br/>

---

<a id="11a-maximal-rectangle-lc-85"></a>
### 11.a Maximal Rectangle (LC 85)

**Algorithm:** For each row, build a histogram → run largest-rectangle-in-histogram → track global max.

```java
class Solution {
    public int maximalRectangle(char[][] matrix) {
        if (matrix == null || matrix.length == 0 || matrix[0].length == 0) return 0;

        int m = matrix.length, n = matrix[0].length;
        int[] heights = new int[n];
        int maxArea = 0;

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                heights[j] = (matrix[i][j] == '1') ? heights[j] + 1 : 0;
            }
            maxArea = Math.max(maxArea, largestRectangleInHistogram(heights));
        }

        return maxArea;
    }

    private int largestRectangleInHistogram(int[] heights) {
        Deque<Integer> stack = new ArrayDeque<>();
        int maxArea = 0, n = heights.length;

        for (int i = 0; i <= n; i++) {
            int height = (i == n) ? 0 : heights[i];
            while (!stack.isEmpty() && height < heights[stack.peek()]) {
                int h = heights[stack.pop()];
                int width = stack.isEmpty() ? i : i - stack.peek() - 1;
                maxArea = Math.max(maxArea, h * width);
            }
            stack.push(i);
        }

        return maxArea;
    }
}
```

---

<a id="11b-maximal-square-lc-221"></a>
### 11.b Maximal Square — LC 221 (histogram variant) 🔴

> 📌 **Primary DP solution → [`19_Dynamic_Programming.md → §24 Maximal Square`](19_Dynamic_Programming.md#24-maximal-square).** This section keeps only the histogram variant — it pairs with §11.a (LC 85) to show how the same scaffold solves both rectangle and square; only the inner area line differs.

**Histogram approach** (same structure as 11.a):

```java
class Solution {
    public int maximalSquare(char[][] matrix) {
        if (matrix == null || matrix.length == 0 || matrix[0].length == 0) return 0;

        int m = matrix.length, n = matrix[0].length;
        int[] heights = new int[n];
        int maxSide = 0;

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                heights[j] = (matrix[i][j] == '1') ? heights[j] + 1 : 0;
            }
            maxSide = Math.max(maxSide, maxSquareInHistogram(heights));
        }

        return maxSide * maxSide;
    }

    private int maxSquareInHistogram(int[] heights) {
        Deque<Integer> stack = new ArrayDeque<>();
        int maxSide = 0, n = heights.length;

        for (int i = 0; i <= n; i++) {
            int height = (i == n) ? 0 : heights[i];
            while (!stack.isEmpty() && height < heights[stack.peek()]) {
                int h = heights[stack.pop()];
                int width = stack.isEmpty() ? i : i - stack.peek() - 1;
                maxSide = Math.max(maxSide, Math.min(h, width)); // side = min(h, w)
            }
            stack.push(i);
        }

        return maxSide;
    }
}
```

> ⚠️ This histogram variant is **not optimal** — stack overhead per row drops it to ~10% on LeetCode. Use the DP approach (link above) in interviews.

---

<a id="12-stack-with-getmin-in-o1"></a>
## 12. Stack with getMin() in O(1) 🔥🔥

⚡ **Problem Statement:** Design a stack that supports getMin() in O(1). Problem: [LeetCode 155](https://leetcode.com/problems/min-stack/) 🔥🔥 | [GFG](https://www.geeksforgeeks.org/problems/get-minimum-element-from-stack/1)

**① State — one stack plus a single `min` variable (no auxiliary stack):**

```mermaid
graph LR
    A["MinStack Design"] --> B["Stack: Store elements"]
    A --> C["Variable: min"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class A primary
    class B,C secondary
```

**② Push — encode the old `min` into the pushed value whenever a new minimum arrives:**

```mermaid
graph LR
    D["Push Strategy"] --> E{"New element &lt;= min?"}
    E -->|Yes| F["Push 2*x - min<br/>Update min = x"]
    E -->|No| G["Push x normally"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class D secondary
    class E warning
    class F warning
    class G success
```

**③ Pop — an encoded value is detected by being below `min`, and decodes the previous `min` back:**

```mermaid
graph LR
    H["Pop Strategy"] --> I{"Popped &lt;= min?"}
    I -->|Yes| J["min = 2*min - popped<br/>Return min"]
    I -->|No| K["Return popped"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class H secondary
    class I warning
    class J warning
    class K success
```

> ② and ③ are exact inverses: `2*x - min` is strictly **less than** the new minimum `x`, which is what makes an encoded slot recognisable on the way out — a value can never legitimately be smaller than `min`. Amber marks the encode/decode path, green the ordinary path. ⚠️ The catch worth volunteering in an interview: `2*x - min` can **overflow `int`**, which is exactly why the auxiliary-stack version below is the standard accepted answer.

**Input:** `push(20), push(10), getMin(), push(5), getMin(), pop(), getMin(), pop(), getMin()`  
**Output:** `10 5 10 20`

<img src="img/stack_minstack_encoding.png" alt="MinStack — 2x-min encoding trick showing push/pop with encoded sentinel values" width="700"/>

**Naive Method**

Use an auxiliary stack that mirrors the main stack, but only stores the minimum seen so far at each level.

- On `push(x)`: push `x` to main stack; push `min(x, top of aux stack)` to aux stack.
- On `pop()`: pop from both stacks.
- On `getMin()`: return top of aux stack — always holds the current minimum.

**Trade-off:** Space doubles (O(n) extra), but all operations remain O(1). Works for all integers (positive, negative, zero). This is the standard LeetCode-accepted approach.

```java
class MinStack {
    private Deque<Integer> stack = new ArrayDeque<>();
    private Deque<Integer> minStack = new ArrayDeque<>();

    public void push(int x) {
        stack.push(x);
        if (minStack.isEmpty()) minStack.push(x);
        else minStack.push(Math.min(x, minStack.peek()));
    }

    public void pop() {
        stack.pop();
        minStack.pop();
    }

    public int peek() {
        return stack.peek();
    }

    public int getMin() {
        return minStack.peek();
    }
}
```

**⚡ Time Complexity:** O(1) for all operations  
**📦 Space Complexity:** O(n) extra for the auxiliary stack

<details>
<summary><b>💡 Insight: Space-optimized variant — push to minStack only on new min</b></summary>

Instead of mirroring every push, only push to `minStack` when a new minimum (or equal) is found. Pop from `minStack` only when the element being removed equals the current min.

```java
public void push(int x) {
    stack.push(x);
    if (minStack.isEmpty() || x <= minStack.peek()) minStack.push(x);
}

public void pop() {
    if (stack.peek().equals(minStack.peek())) minStack.pop();
    stack.pop();
}
```

**Why `<=` not `<` on push:** If the same minimum value is pushed twice (e.g., push `1`, then push `1` again), both need a corresponding entry in `minStack`. Without `=`, the first pop would remove `1` from `minStack` while the second `1` is still in the main stack — `getMin()` would return wrong.

**Space saving:** Best case O(1) extra (strictly increasing input — minStack never grows beyond size 1). Worst case still O(n) (strictly decreasing input). Average case significantly better than naive.

**In interview:** Mention this after presenting the naive solution when asked *"can we optimize space?"*

---

</details>
<br/>

---

**Efficient Approach**

First Method: **Assuming all elements are positive.**

The idea is to use a variable for `min`.

**Algorithm:**
1. On push: if the new value is a new minimum, push `(x - oldMin)` as a negative marker and update min to x; otherwise push normally.
2. On pop: if the top is non-positive, the actual value is `min` and restore the previous min as `min - top`; otherwise return the top directly.
3. getMin() simply returns the `min` variable in O(1).

```java
public class MinStack {
    Deque<Integer> stack = new ArrayDeque<>();
    int min;

    public MinStack() {
        min = Integer.MAX_VALUE;
    }

    void push(int x) {
        if (stack.isEmpty()) {
            min = x;
            stack.push(x);
        } else if (x <= min) {
            stack.push(x - min); // store sentinel (non-positive)
            min = x;
        } else {
            stack.push(x);
        }
    }

    int getMin() {
        return min;
    }

    int peek() {
        int t = stack.peek();
        return t <= 0 ? min : t; // sentinel → actual value is current min
    }

    int pop() {
        int t = stack.pop();
        if (t <= 0) {
            int res = min;
            min = min - t; // restore previous min
            return res;
        } else {
            return t;
        }
    }
}
```

```java
public class Test {
    public static void main(String[] args) {
        MinStack minStack = new MinStack();
        minStack.push(5);
        minStack.push(10);
        minStack.push(20);
        System.out.println(minStack.getMin()); // 5

        minStack.push(2);
        System.out.println(minStack.getMin()); // 2

        minStack.push(6);
        minStack.push(4);
        System.out.println(minStack.getMin()); // 2
        minStack.pop();
        minStack.pop();

        minStack.push(2);
        minStack.pop();
        System.out.println(minStack.getMin()); // 2

        minStack.push(1);
        System.out.println(minStack.getMin()); // 1

        minStack.pop();
        minStack.pop();
        System.out.println(minStack.getMin()); // 5
    }
}
```

**⚡ Time Complexity:** O(1) for all operations (`push()`, `pop()`, `peek()`, `getMin()`)    
**💾 Auxiliary Space:** O(1) extra (no auxiliary stack used)

However, this solution won't work for **negative numbers**. For that case, we can push 2*x - min into the stack. The **previous solution extended as**:

**Algorithm:**
1. On push: if x is a new minimum, push `2*x - oldMin` (a sentinel smaller than x) and update min to x.
2. On pop: if the top is less than or equal to min, restore previous min as `2*min - top` and return current min.
3. This encoding works for negative numbers because `2*x - min` is always distinguishable from normal values.

Note:- Now instead of checking `t <= 0` we will use `t <= min`.

```java
    void push(int x) {
        if (stack.isEmpty()) {
            min = x;
            stack.push(x);
        } else if (x <= min) {
            stack.push(2 * x - min); // sentinel always < x (new min)
            min = x;
        } else {
            stack.push(x);
        }
    }

    int peek() {
        int t = stack.peek();
        return t <= min ? min : t; // sentinel → actual value is current min
    }

    int pop() {
        int t = stack.pop();
        if (t <= min) {
            int res = min;
            min = 2 * min - t; // restore previous min
            return res;
        } else {
            return t;
        }
    }
```

How does this work? We push `2*x - min` only when `x <= min` so `2*x - min` is always going to be less than or equal to x, and x is going to be our new min.

> ⚠️ **Interview note — integer overflow risk:** Method 2 computes `2*x - min` and `2*min - t`, both of which can overflow `int` when values are near `Integer.MIN_VALUE`. The naive auxiliary-stack approach has no such risk, which is another point in its favour when discussing trade-offs.

<details>
<summary><b>🔧 LeetCode fix: use <code>long</code> to avoid integer overflow</b></summary>

LeetCode test cases include values like `2147483646` and `-2147483648`. With `int`, `2 * val` overflows before the subtraction, producing a garbage sentinel and wrong answers. Fix: store `Long` in the deque and use `long` for `min`.

```java
class MinStack {
    Deque<Long> stack;
    long min;

    public MinStack() {
        stack = new ArrayDeque<>();
    }

    public void push(int val) {
        if (stack.isEmpty()) {
            min = val;
            stack.push((long) val);
        } else if (val <= min) {
            stack.push(2L * val - min);  // 2L forces long arithmetic — no overflow
            min = val;
        } else {
            stack.push((long) val);
        }
    }

    public void pop() {
        long t = stack.pop();
        if (t <= min) {
            min = 2 * min - t;
        }
    }

    public int top() {
        long t = stack.peek();
        return (int) (t <= min ? min : t);
    }

    public int getMin() {
        return (int) min;
    }
}
```

The only logic change is `2L * val` — the `L` suffix forces multiplication in `long` before subtraction, so values near `Integer.MAX_VALUE` never wrap. Everything else is identical to the `int` version.

---

</details>
<br/>

---

<a id="13-generate-parentheses--lc-22"></a>
## 13. Generate Parentheses — LC 22 🔥

🔍 **Problem Statement:** Given `n` pairs of parentheses, generate all combinations of well-formed parentheses. Problem: [LeetCode 22](https://leetcode.com/problems/generate-parentheses/) 🔥

**Examples:**
- **Input:** `n = 3`  
  **Output:** `["((()))","(()())","(())()","()(())","()()()"]`
- **Input:** `n = 1`  
  **Output:** `["()"]`

**Key Insight:** At each step we can add `(` or `)`. Two constraints govern validity:
- Add `(` only if `open < n` — haven't used all openers yet
- Add `)` only if `close < open` — can't close what hasn't been opened

When `open == n` and `close == n`, the string is complete and valid.

```java
class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> result = new ArrayList<>();
        backtrack(result, new StringBuilder(), 0, 0, n);
        return result;
    }

    private void backtrack(List<String> result, StringBuilder current, int open, int close, int n) {
        if (current.length() == 2 * n) {
            result.add(current.toString());
            return;
        }
        if (open < n) {
            current.append('(');
            backtrack(result, current, open + 1, close, n);
            current.deleteCharAt(current.length() - 1);
        }
        if (close < open) {
            current.append(')');
            backtrack(result, current, open, close + 1, n);
            current.deleteCharAt(current.length() - 1);
        }
    }
}
```

**⚡ Time Complexity:** O(4^n / √n) — nth Catalan number (exactly the count of valid combinations)  
**💾 Space Complexity:** O(n) — recursion depth

<details>
<summary><b>💡 Insight: Why close < open guarantees validity</b></summary>

The constraint `close < open` ensures every `)` added always has a matching `(` before it. Combining both constraints means we **never generate and discard** invalid strings — every path the recursion takes produces a valid result. This makes the algorithm optimal with zero wasted work.

**Contrast with LC 20 (Valid Parentheses):** LC 20 checks a given string; LC 22 *generates* all valid strings. The same LIFO intuition applies — close what was most recently opened — but here it's expressed as a forward constraint rather than a stack check.

---

</details>
<br/>

---

<a id="14-evaluate-reverse-polish-notation--lc-150"></a>
## 14. Evaluate Reverse Polish Notation — LC 150 🔥

🔍 **Problem Statement:** Evaluate an arithmetic expression given in Reverse Polish Notation (postfix). Valid operators: `+`, `-`, `*`, `/`. Division truncates toward zero. Problem: [LeetCode 150](https://leetcode.com/problems/evaluate-reverse-polish-notation/) 🔥

**Examples:**
- **Input:** `tokens = ["2","1","+","3","*"]`  
  **Output:** `9` — `((2 + 1) * 3) = 9`
- **Input:** `tokens = ["4","13","5","/","+"]`  
  **Output:** `6` — `(4 + (13 / 5)) = 6`
- **Input:** `tokens = ["10","6","9","3","+","-11","*","/","*","17","+","5","+"]`  
  **Output:** `22`

**Algorithm:**
1. Traverse tokens left to right.
2. If token is a number, push onto stack.
3. If token is an operator, pop two values (`b` then `a`), apply `a op b`, push result.
4. Final stack top is the answer.

> ⚠️ Pop order matters: `b = stack.pop()` first, then `a = stack.pop()`. For non-commutative ops (`-`, `/`): compute `a op b` (not `b op a`).

```java
class Solution {
    public int evalRPN(String[] tokens) {
        Deque<Integer> stack = new ArrayDeque<>();

        for (String token : tokens) {
            if (token.equals("+") || token.equals("-") || token.equals("*") || token.equals("/")) {
                int b = stack.pop();
                int a = stack.pop();
                switch (token) {
                    case "+": stack.push(a + b); break;
                    case "-": stack.push(a - b); break;
                    case "*": stack.push(a * b); break;
                    case "/": stack.push(a / b); break;
                }
            } else {
                stack.push(Integer.parseInt(token));
            }
        }
        return stack.pop();
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(n)

<details>
<summary><b>💡 Insight: Dry Run — tokens = ["2","1","+","3","*"]</b></summary>

| Token | Action | Stack |
|:---:|:---|:---|
| "2" | push 2 | `[2]` |
| "1" | push 1 | `[2, 1]` |
| "+" | b=pop()=1, a=pop()=2, push(2+1=3) | `[3]` |
| "3" | push 3 | `[3, 3]` |
| "*" | b=pop()=3, a=pop()=3, push(3*3=9) | `[9]` |

Result: **9** ✅

**Why this is distinct from §18 (Evaluate Postfix):** LC 150 tokens can be multi-digit integers and negative numbers (e.g., "-11"). The academic §18 solution only handles single-digit operands using `Character.isDigit()`. Here, `Integer.parseInt(token)` handles all cases correctly.

---

</details>
<br/>

---

<a id="15-basic-calculator-ii--lc-227"></a>
## 15. Basic Calculator II — LC 227 🔥🔥

🔍 **Problem Statement:** Evaluate a string expression containing non-negative integers, `+`, `-`, `*`, `/`, and spaces. No parentheses. Integer division truncates toward zero. Problem: [LeetCode 227](https://leetcode.com/problems/basic-calculator-ii/) 🔥🔥

**Examples:**
- **Input:** `s = "3+2*2"` → **Output:** `7`
- **Input:** `s = " 3/2 "` → **Output:** `1`
- **Input:** `s = " 3+5 / 2 "` → **Output:** `5`

**Key Insight:** Defer the operator until you see the *next* one. Carry a `prevOp` (initially `+`) and a running `num`. When the next operator (or end of string) appears, apply `prevOp` to push or combine `num`:
- `+` → `push(num)`
- `-` → `push(-num)`
- `*` → `push(stack.pop() * num)` (precedence handled inline)
- `/` → `push(stack.pop() / num)`

After scanning, the answer is the **sum of the stack** — every `*`/`/` term is already collapsed; only `+`/`-` terms remain.

```java
class Solution {
    public int calculate(String s) {
        Deque<Integer> stack = new ArrayDeque<>();
        int num = 0;
        char op = '+';
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            if (Character.isDigit(c)) {
                num = num * 10 + (c - '0');
            }
            if ((!Character.isDigit(c) && c != ' ') || i == s.length() - 1) {
                switch (op) {
                    case '+': stack.push(num); break;
                    case '-': stack.push(-num); break;
                    case '*': stack.push(stack.pop() * num); break;
                    case '/': stack.push(stack.pop() / num); break;
                }
                op = c;
                num = 0;
            }
        }
        int result = 0;
        for (int v : stack) result += v;
        return result;
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Space Complexity:** O(n) — stack holds at most one entry per `+`/`-` segment

<details>
<summary><b>💡 Insight: Dry Run — s = "3+5/2"</b></summary>

| i | c | num | op (before) | Action | Stack | op (after) |
|:---:|:---:|:---:|:---:|:---|:---|:---:|
| 0 | '3' | 3 | '+' | digit only | `[]` | '+' |
| 1 | '+' | 3 | '+' | push(3) | `[3]` | '+' |
| 2 | '5' | 5 | '+' | digit only | `[3]` | '+' |
| 3 | '/' | 5 | '+' | push(5) | `[3, 5]` | '/' |
| 4 | '2' | 2 | '/' | push(pop()/num) = 5/2 = 2 | `[3, 2]` | '2' |

Sum: **3 + 2 = 5** ✅

The trick is `op` always lags one operator behind `num` — that's how we get correct precedence without a second pass.

---

</details>
<br/>

<details>
<summary><b>💡 Insight: Why this beats the academic Infix→Postfix→Evaluate approach</b></summary>

The textbook way (covered in §17–§18) is two passes: convert infix to postfix using Shunting Yard, then evaluate postfix. That's **O(n) extra space + 2× scan** and you write twice as much code in an interview.

The single-pass approach above handles precedence by **delaying push** until the next operator is known. `*`/`/` immediately combine with the prior stack top; `+`/`-` defer to the final sum. Same O(n), one pass, ~25 lines.

---

</details>
<br/>

---

<a id="16-basic-calculator--lc-224"></a>
## 16. Basic Calculator — LC 224 🔥🔥

🔍 **Problem Statement:** Evaluate a string expression containing digits, `+`, `-`, `(`, `)`, and spaces. No `*` or `/`. Result fits in a 32-bit integer. Problem: [LeetCode 224](https://leetcode.com/problems/basic-calculator/) 🔥🔥

**Examples:**
- **Input:** `s = "1 + 1"` → **Output:** `2`
- **Input:** `s = " 2-1 + 2 "` → **Output:** `3`
- **Input:** `s = "(1+(4+5+2)-3)+(6+8)"` → **Output:** `23`

**Key Insight:** Track a running `result`, current `sign` (+1 or -1), and `num`. Use the stack only for **parentheses context** — when you see `(`, push the current `result` and `sign`, then reset; when you see `)`, finalize the inner expression and combine it with the saved outer state.

The `+`/`-` operators flush `num` into `result` immediately — no precedence to worry about (no `*`/`/`).

```java
class Solution {
    public int calculate(String s) {
        Deque<Integer> stack = new ArrayDeque<>();
        int result = 0, num = 0, sign = 1;
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            if (Character.isDigit(c)) {
                num = num * 10 + (c - '0');
            } else if (c == '+' || c == '-') {
                result += sign * num;
                num = 0;
                sign = (c == '+') ? 1 : -1;
            } else if (c == '(') {
                stack.push(result);
                stack.push(sign);
                result = 0;
                sign = 1;
            } else if (c == ')') {
                result += sign * num;
                num = 0;
                result *= stack.pop();   // sign that preceded the '('
                result += stack.pop();   // result before the '('
            }
        }
        result += sign * num;
        return result;
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Space Complexity:** O(n) — stack depth = max nesting of parentheses

<details>
<summary><b>💡 Insight: Why we push sign before result</b></summary>

When we hit `)`, we pop `sign` first then `result` — so the push order must be reversed: push `result`, then push `sign`. The `sign` is the operator that appeared **right before** the `(`, e.g., in `5 - (2+3)`, the sign is `-1`. After evaluating the inner `2+3 = 5`, we multiply by `-1` then add the outer `5`, giving `0`. Without saving the sign, we'd lose the subtraction context.

**Generalization:** This pattern — save context on `(`, restore on `)` — extends to LC 772 (Basic Calculator III, adds `*`/`/`) where you combine §15's deferred-operator trick with this paren-context stack.

---

</details>
<br/>

---

<a id="17-infix-prefix-and-postfix-conversion"></a>
## 17. Infix, Prefix, and Postfix Conversion 💤

<details>
<summary><b>See More</b></summary>

🔤 Infix: x+y  
Postfix: xy+  
Prefix: +xy

✅ Advantages of Prefix and Postfix:-

- Do not require parenthesis, precedence rules, and associativity rules.
- Can be evaluated by writing a program that traverses the given expression exactly once.

```mermaid
graph TD
    A[Expression Types] --> B[Infix: Operator between operands]
    A --> C[Postfix: Operator after operands]
    A --> D[Prefix: Operator before operands]
    
    E[Example: a + b * c] --> F[Infix: a + b * c]
    E --> G[Postfix: abc*+]
    E --> H[Prefix: +a*bc]
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    class A primary
    class E secondary
```

**Precedence and Associativity**

In the table below, operators are listed from **lowest** to **highest** precedence:

| Operators | Associativity |
|:---:|:---:|
| `+`, `–` | Left to Right |
| `*`, `/` | Left to Right |
| `^` | Right to Left |

**📊 Examples:**
- **Precedence:** `10 + 20 * 2` => `10 + 40` => `50`
- **Associativity (L to R):** `10 + 2 – 3` => `12 – 3` => `9`
- **Associativity (R to L):** `2 ^ 1 ^ 2` => `2 ^ 1` => `2`

**Notation Comparison:**

| Notation | Infix | Prefix | Postfix |
|:---|:---|:---|:---|
| Example 1 | `x + y * z` | `+ x * y z` | `x y z * +` |
| Example 2 | `(x + y) * z` | `* + x y z` | `x y + z *` |
  
Steps for Infix to Postfix conversion:-

Expression = x + y * z  
=> (x + (y * z))  
=> (x + yz*) => xyz*+

Expression = (x + y) * z  
=> ((x + y) * z)  
=> (xy+ * z)  
=> xy+z*

---

<a id="a-infix-to-postfix-and-prefix-conversion"></a>
### a. Infix to Postfix and Prefix Conversion

🔄 **Conversion Examples:**

| Infix Expression | Prefix Expression | Postfix Expression |
|:---|:---|:---|
| `a + b * c` | `+ a * b c` | `abc*+` |
| `(a + b) * c` | `* + a b c` | `ab+c*` |
| `a ^ b ^ c` | `^ a ^ b c` | `abc^^` |
| `(a + b) * (c + d)` | `* + a b + c d` | `ab+cd+*` |

**① Outer skeleton — one left-to-right pass, then drain whatever is left on the stack:**

```mermaid
flowchart LR
    A["Infix to Postfix"] --> B["Initialize stack"]
    B --> C["For each character"]
    C --> BODY["Classify the character<br/>(see ② and ③)"]
    BODY --> L{"More characters?"}
    L -->|Yes| C
    L -->|No| M["Pop all remaining"]
    M --> N["Return postfix"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,C,L secondary
    class BODY primary
    class M secondary
    class N success
```

**② Operand or operator — the precedence rule lives here:**

```mermaid
flowchart LR
    D{"Is operand?"} -->|Yes| E["Add to output"]
    D -->|No| F{"Is operator?"}
    F -->|Yes| G{"Stack empty or<br/>higher precedence?"}
    G -->|Yes| H["Push to stack"]
    G -->|No| I["Pop and add to output"]
    I --> H

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class D,F,G secondary
    class E,H success
    class I warning
```

**③ Parentheses — the two special cases that bypass precedence entirely:**

```mermaid
flowchart LR
    F{"Is operator?"} -->|"Is '('"| J["Push to stack"]
    F -->|"Is ')'"| K["Pop until '('"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class F secondary
    class J success
    class K warning
```

> ② and ③ are the violet **Classify the character** node of ① expanded — they share the same `Is operator?` decision node. Every leaf (`Add to output`, `Push to stack`, `Pop until '('`) returns to the `More characters?` check in ①. Amber marks the two places you **pop before you push**, which is exactly where the precedence and associativity rules from the table above get applied.

Example of Infix to Postfix conversion

  1. a + b * (c – d)  
= (a + (b * (c – d))  
= (a + (b * (cd-))  
= (a + (bcd-*)  
= abcd-*+

<img src="img/stack_infix_to_postfix.png" alt="Infix to postfix conversion — 10-step table for a+b*(c-d)" width="700">

  2. a + b * c / d + e  
= (a + ((b * c) / d)) + e  
= (a + (bc* / d)) + e  
= (a + (bc*d/)) + e  
= (abc*d/+) + e  
= abc*d/+e+

**Operator Precedence** (lowest to highest):

| Operators | Associativity |
|:---:|:---:|
| `+`, `–` | Left to Right |
| `*`, `/` | Left to Right |
| `^` | Right to Left |

We will first add parenthesis to the expression, then convert the innermost expression to postfix, and then convert the outer expression to postfix.

Infix to Postfix Conversion Algorithm:-

  1. **Initialize** : Create an empty stack, `ST`.
  2. **Iterate** : For each character `X` from the input infix expression (processed left to right):

- **Operand** : If `X` is an operand, add it to the output.
- **Left Parenthesis** : If `X` is a left parenthesis, push it onto `ST`.
- **Right Parenthesis** : If `X` is a right parenthesis:
  - Pop from `ST` and add to the output until a left parenthesis is encountered.
  - Discard the left parenthesis.
- **Operator** : If `X` is an operator:
  - If `ST` is empty, push `X` onto `ST`.
  - Else, compare `X` with the operator on top of `ST`:
  - **Higher precedence** : Push `X` onto `ST`.
  - **Lower or equal precedence** :
    - Pop from `ST` and add to the output until an operator with lower precedence or a left parenthesis is encountered.
    - Push `X` onto `ST`.

  3. **Finalize** : After processing all characters from the input infix expression, pop and add all remaining operators from `ST` to the output.

Note:-

- **Associativity** : If two operators have the same precedence, associativity determines the order of evaluation (usually left-to-right for most operators).
- **Operator Precedence** : Ensure proper handling of operator precedence to maintain the correct order of operations.

**Infix to Postfix and Prefix Conversion**
```java
import java.util.Stack;

public class InfixConversion {
    // Method to return the precedence of an operator
    public static int precedence(char ch) {
        switch (ch) {
            case '+':
            case '-':
                return 1;
            case '*':
            case '/':
                return 2;
            case '^':
                return 3;
        }
        return -1;
    }

    // Method to convert infix to postfix
    public static String infixToPostfix(String exp) {
        StringBuilder result = new StringBuilder();
        Stack<Character> stack = new Stack<>();

        for (int i = 0; i < exp.length(); i++) {
            char c = exp.charAt(i);

            // If the character is an operand, add it to output
            if (Character.isLetterOrDigit(c)) {
                result.append(c);
            }
            // If the character is '(', push it to the stack
            else if (c == '(') {
                stack.push(c);
            }
            // If the character is ')', pop and output from the stack until '(' is found
            else if (c == ')') {
                while (!stack.isEmpty() && stack.peek() != '(') {
                    result.append(stack.pop());
                }
                stack.pop();
            } else { // An operator is encountered
                while (!stack.isEmpty() && precedence(c) <= precedence(stack.peek())) {
                    result.append(stack.pop());
                }
                stack.push(c);
            }
        }

        // Pop all the operators from the stack
        while (!stack.isEmpty()) {
            if (stack.peek() == '(') {
                return "Invalid Expression";
            }
            result.append(stack.pop());
        }

        return result.toString();
    }

    // Method to convert infix to prefix
    public static String infixToPrefix(String exp) {
        // Step 1: Reverse the infix expression
        exp = new StringBuilder(exp).reverse().toString();

        // Step 2: Replace '(' with ')' and vice versa
        exp = exp.replace('(', 'X');
        exp = exp.replace(')', '(');
        exp = exp.replace('X', ')');

        // Step 3: Get the postfix expression
        String postfix = infixToPostfix(exp);

        // Step 4: Reverse the postfix expression to get the prefix expression
        String prefix = new StringBuilder(postfix).reverse().toString();

        return prefix;
    }

    public static void main(String[] args) {
        String exp = "A*(B+C)/D";
        System.out.println("Infix: " + exp);
        System.out.println("Postfix: " + infixToPostfix(exp));
        System.out.println("Prefix: " + infixToPrefix(exp));
    }
}
```

---

<a id="b-prefix-to-infix-conversion"></a>
### b. Prefix to Infix Conversion
```java
import java.util.Stack;

public class PrefixToInfix {
    // Check if the given character is an operator
    private static boolean isOperator(char c) {
        return c == '+' || c == '-' || c == '*' || c == '/' || c == '^';
    }

    // Convert prefix to infix expression
    public static String prefixToInfix(String prefix) {
        Stack<String> stack = new Stack<>();

        // Traverse the prefix expression from right to left
        for (int i = prefix.length() - 1; i >= 0; i--) {
            char c = prefix.charAt(i);

            // If the character is an operator
            if (isOperator(c)) {
                // Pop two operands from the stack
                String operand1 = stack.pop();
                String operand2 = stack.pop();

                // Combine the operands with the operator
                String infix = "(" + operand1 + c + operand2 + ")";

                // Push the resulting expression back to the stack
                stack.push(infix);
            } else {
                // If the character is an operand, push it to the stack
                stack.push(String.valueOf(c));
            }
        }

        // The final element of the stack will be the infix expression
        return stack.pop();
    }

    public static void main(String[] args) {
        String prefix = "*+AB-CD";
        System.out.println("Infix Expression: " + prefixToInfix(prefix));
    }
}
```

---

</details>

---

<a id="18-evaluation-of-postfix-and-prefix-expressions"></a>
## 18. Evaluation of Postfix and Prefix Expressions 💤

<details>
<summary><b>See More</b></summary>

<a id="a-evaluation-of-postfix-expression"></a>
### a. Evaluation of Postfix Expression

🔢  1. **Initialize an empty stack.**
  2. **Iterate through each character in the postfix expression.**
  3. **For each character:**

**① Outer skeleton — left-to-right pass; the answer is whatever is left on the stack:**

```mermaid
flowchart LR
    A["Start: postfix expression"] --> B["Initialize stack"]
    B --> C["For each character"]
    C --> BODY["Handle the token<br/>(see ②)"]
    BODY --> I{"More characters?"}
    I -->|Yes| C
    I -->|No| J["Return stack top"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,C,I secondary
    class BODY primary
    class J success
```

**② Per-token work — operands go on, operators fold two off and push one back:**

```mermaid
flowchart LR
    D{"Is operand?"} -->|Yes| E["Push to stack"]
    D -->|No| F["Pop two operands"]
    F --> G["Apply operator"]
    G --> H["Push result"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class D secondary
    class E success
    class F warning
    class G,H success
```

> ⚠️ The trap in ②: **pop order matters** for non-commutative operators. The first value popped is the *right* operand — `second = pop(); first = pop(); result = first OP second`. Getting that backwards silently breaks `-`, `/`, and `^` while `+` and `*` still pass your test cases.

- If it is an operand, push it onto the stack.
- If it is an operator, pop the required number of operands from the stack, perform the operation, and push the result back onto the stack.

  4. **At the end, the stack will contain the result of the postfix expression.**

```java
import java.util.Stack;

public class PostfixEvaluation {
    // Method to evaluate postfix expression
    public static int evaluatePostfix(String exp) {
        // Create a stack
        Stack<Integer> stack = new Stack<>();

        // Scan all characters one by one
        for (int i = 0; i < exp.length(); i++) {
            char c = exp.charAt(i);

            // If the character is a digit, push it to the stack
            if (Character.isDigit(c)) {
                stack.push(c - '0');
            } 
            // If the character is an operator, pop two elements from the stack, 
            // apply the operator and push the result back
            else {
                int val1 = stack.pop();
                int val2 = stack.pop();

                switch (c) {
                    case '+':
                        stack.push(val2 + val1);
                        break;
                    case '-':
                        stack.push(val2 - val1);
                        break;
                    case '*':
                        stack.push(val2 * val1);
                        break;
                    case '/':
                        stack.push(val2 / val1);
                        break;
                }
            }
        }
        // The result is the only element left in the stack
        return stack.pop();
    }

    public static void main(String[] args) {
        String exp = "231*+9-";
        System.out.println("Postfix Expression: " + exp);
        System.out.println("Evaluation Result: " + evaluatePostfix(exp)); // -4
    }
}
```

---

<a id="b-evaluation-of-prefix-expression"></a>
### b. Evaluation of Prefix Expression

🔢  1. **Read the prefix expression from right to left.**
  2. **Initialize an empty stack.**
  3. **For each character in the expression:**

**① Outer skeleton — same as postfix, but the scan runs right-to-left:**

```mermaid
flowchart LR
    A["Start: prefix expression"] --> B["Initialize stack"]
    B --> C["Read from right to left"]
    C --> BODY["Handle the token<br/>(see ②)"]
    BODY --> I{"More characters?"}
    I -->|Yes| C
    I -->|No| J["Return stack top"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,C,I secondary
    class BODY primary
    class J success
```

**② Per-token work — identical shape to postfix evaluation:**

```mermaid
flowchart LR
    D{"Is operand?"} -->|Yes| E["Push to stack"]
    D -->|No| F["Pop two operands"]
    F --> G["Apply operator"]
    G --> H["Push result"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class D secondary
    class E success
    class F warning
    class G,H success
```

> 🔑 Prefix and postfix evaluation differ in **exactly two places**: the scan direction (① node `C`) and the pop order. Because prefix is read right-to-left, the **first** value popped is the *left* operand — the mirror image of postfix. That single inversion is the whole difference between the two algorithms.

- If it is an operand, push it onto the stack.
- If it is an operator, pop the required number of operands from the stack, apply the operator, and push the result back onto the stack.

  4. **At the end, the stack will contain the result of the prefix expression.**

Java Program for Prefix Evaluation
```java
import java.util.Stack;

public class PrefixEvaluation {
    // Method to evaluate prefix expression
    public static int evaluatePrefix(String exp) {
        Stack<Integer> stack = new Stack<>();

        // Scan the expression from right to left
        for (int i = exp.length() - 1; i >= 0; i--) {
            char c = exp.charAt(i);

            // If the character is an operand, push it to the stack
            if (Character.isDigit(c)) {
                stack.push(c - '0');
            } 
            // If the character is an operator, pop two elements from the stack, 
            // apply the operator and push the result back
            else {
                int val1 = stack.pop();
                int val2 = stack.pop();

                switch (c) {
                    case '+':
                        stack.push(val1 + val2);
                        break;
                    case '-':
                        stack.push(val1 - val2);
                        break;
                    case '*':
                        stack.push(val1 * val2);
                        break;
                    case '/':
                        stack.push(val1 / val2);
                        break;
                }
            }
        }
        // The result is the only element left in the stack
        return stack.pop();
    }

    public static void main(String[] args) {
        String exp = "-+*2319";
        System.out.println("Prefix Expression: " + exp);
        System.out.println("Evaluation Result: " + evaluatePrefix(exp));
    }
}
```

Example Walkthrough: Let’s walk through the evaluation of the prefix expression `-+*2319`:

  1. **Initial Expression** : `-+*2319`
  2. **Reading from right to left** :

- Push `9` onto the stack: Stack = [9]
- Push `1` onto the stack: Stack = [9, 1]
- Push `3` onto the stack: Stack = [9, 1, 3]
- Push `2` onto the stack: Stack = [9, 1, 3, 2]
- Apply `*` to `2` and `3`, push result `6`: Stack = [9, 1, 6]
- Apply `+` to `6` and `1`, push result `7`: Stack = [9, 7]
- Apply `-` to `7` and `9`, push result `-2`: Stack = [-2]

  3. **Final Result** : The stack now contains the final result of the prefix expression: **-2**

---

</details>

---

<a id="19-quick-reference--all-practice-problems"></a>
## 19. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode** and **GeeksforGeeks** problem referenced in this document, organized by topic with difficulty and relevance.

### 🟡 Basic Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [20 — Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | LC | 🟢 Easy | [§6 Balanced Parenthesis](#6-check-for-balanced-parenthesis-in-a-string) | High 🔥 |
| 2 | [Parenthesis Checker](https://www.geeksforgeeks.org/problems/parenthesis-checker2744/1) | GFG | 🟢 Easy | [§6 Balanced Parenthesis](#6-check-for-balanced-parenthesis-in-a-string) | High 🔥 |
| 3 | [Previous Greater Element](https://www.geeksforgeeks.org/problems/previous-greater-element/1) | GFG | 🟡 Medium | [§7 Previous Greater](#7-previous-greater-element) | High 🔥 |
| 4 | [496 — Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/) | LC | 🟢 Easy | [§8 Next Greater](#8-next-greater-element) | High 🔥 |
| 5 | [Next Larger Element](https://www.geeksforgeeks.org/problems/next-larger-element-1587115620/1) | GFG | 🟡 Medium | [§8 Next Greater](#8-next-greater-element) | High 🔥 |
| 6 | [901 — Online Stock Span](https://leetcode.com/problems/online-stock-span/) | LC | 🟡 Medium | [§9 Stock Span](#9-stock-span-problem) | High 🔥 |
| 7 | [Stock Span Problem](https://www.geeksforgeeks.org/problems/stock-span-problem-1587115621/1) | GFG | 🟡 Medium | [§9 Stock Span](#9-stock-span-problem) | High 🔥 |
| 8 | [739 — Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | LC | 🟡 Medium | [§9 Stock Span (Related)](#9-stock-span-problem) | High 🔥 |
| 9 | [155 — Min Stack](https://leetcode.com/problems/min-stack/) | LC | 🟡 Medium | [§12 getMin()](#12-stack-with-getmin-in-o1) | High 🔥🔥 |
| 10 | [Get Min from Stack](https://www.geeksforgeeks.org/problems/get-minimum-element-from-stack/1) | GFG | 🟡 Medium | [§12 getMin()](#12-stack-with-getmin-in-o1) |  |
| 16 | [22 — Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | LC | 🟡 Medium | [§13 Generate Parentheses](#13-generate-parentheses--lc-22) | 🔥 |
| 17 | [739 — Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | LC | 🟡 Medium | [§8.a Daily Temperatures](#8a-daily-temperatures--lc-739) | 🔥🔥 |
| 18 | [853 — Car Fleet](https://leetcode.com/problems/car-fleet/) | LC | 🟡 Medium | [§9.b Car Fleet](#9b-car-fleet--lc-853) | 🔥 |
| 19 | [150 — Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | LC | 🟡 Medium | [§14 Evaluate RPN](#14-evaluate-reverse-polish-notation--lc-150) | 🔥 |
| 20 | [227 — Basic Calculator II](https://leetcode.com/problems/basic-calculator-ii/) | LC | 🟡 Medium | [§15 Basic Calculator II](#15-basic-calculator-ii--lc-227) | 🔥🔥 |
| 21 | [224 — Basic Calculator](https://leetcode.com/problems/basic-calculator/) | LC | 🔴 Hard | [§16 Basic Calculator](#16-basic-calculator--lc-224) | 🔥🔥 |

### 🔴 Advanced Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 11 | [84 — Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) | LC | 🔴 Hard | [§10 Histogram](#10-largest-rectangular-area-in-a-histogram) | 🔥🔥 |
| 12 | [Max Rectangular Area in Histogram](https://www.geeksforgeeks.org/problems/maximum-rectangular-area-in-a-histogram-1587115620/1) | GFG | 🔴 Hard | [§10 Histogram](#10-largest-rectangular-area-in-a-histogram) | 🔥🔥 |
| 13 | [85 — Maximal Rectangle](https://leetcode.com/problems/maximal-rectangle/) | LC | 🔴 Hard | [§11.a Maximal Rectangle](#11a-maximal-rectangle-lc-85) | 🔥🔥 |
| 14 | [221 — Maximal Square](https://leetcode.com/problems/maximal-square/) | LC | 🟡 Medium | [§11.b Maximal Square](#11b-maximal-square-lc-221) | 🔥 |
| 15 | [Max Rectangle (Binary Matrix)](https://www.geeksforgeeks.org/problems/max-rectangle/1) | GFG | 🔴 Hard | [§11.a Maximal Rectangle](#11a-maximal-rectangle-lc-85) | 🔥🔥 |

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  :  3 problems  ████░░░░░░░░░░░░░░░░░░░░░░  (14%)
🟡 Medium        : 13 problems  █████████████████░░░░░░░░░  (62%)
🔴 Hard          :  5 problems  ██████░░░░░░░░░░░░░░░░░░░░  (24%)
─────────────────────────────
📌 Total         : 21 problems
🔗 LeetCode      : 14 problems
🔗 GeeksforGeeks :  7 problems
```

> 💡 **Tip:** Start with 🟢 Easy problems to build fundamentals, then progress to 🟡 Medium. The 🔴 Hard problems (Histogram, Maximal Rectangle) are frequently asked in **FAANG** interviews.

---

<a id="20-section-coverage-tracker"></a>