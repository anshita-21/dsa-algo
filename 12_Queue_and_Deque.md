# 📮 Queue and Deque Data Structure

> 🎯 **Queue (FIFO)** and **Deque (Double-Ended Queue)** — fundamental linear data structures for ordered processing, scheduling, and sliding-window problems.

---

> ### 🎯 Interview Relevance Guide — Theory Sections
>
> #### 🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**1. Queue Data Structure**](#1-queue-data-structure) | Know FIFO basics, operations, and applications — every interview assumes this |  
> | [**4. Queue in Java**](#4-queue-in-java) | Must know `ArrayDeque` vs `LinkedList` — interviewers expect you to use `ArrayDeque` |  
> | [**7. Deque Data Structure**](#7-deque-data-structure) | Know double-ended queue operations — foundation for sliding window problems |  
> | [**9. Deque in Java**](#9-deque-in-java) | Know `offerFirst`/`offerLast`/`pollFirst`/`pollLast` — essential for sliding window problems |  
> | [**10. ArrayDeque in Java**](#10-arraydeque-in-java) | Preferred implementation for both Stack and Queue in interviews |
>
> #### ⭐ Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**2. Queue Implementation using Array**](#2-queue-implementation-using-array) | Understand circular array concept — rarely asked to code from scratch |  
> | [**3. LinkedList Implementation of Queue**](#3-linkedlist-implementation-of-queue) | Know the node-based approach — rarely asked directly |  
> | [**8. Array Implementation of Deque**](#8-array-implementation-of-deque) | Understand circular array for deque — academic exercise |  
> | [**5. Implement Stack using Queue**](#5-implement-stack-using-queue) | Classic interview question but asked less frequently now |  
> | [**6. Reverse the Queue**](#6-reverse-the-queue) | Simple stack-based reversal — good warm-up exercise |
>
> 💡 **~30% of the theory is interview-relevant.** Focus on the **Java API** (`ArrayDeque`, `Deque` interface) and the **4 problem sections**. Skip detailed array/linked-list implementations unless specifically asked.

---

## 1. 📑 Table of Contents 💤
- [📋 Quick Reference — All Practice Problems 💤](#-quick-reference--all-practice-problems)

#### 📚 Queue Theory
- [1. Queue Data Structure](#1-queue-data-structure)
- [2. Queue Implementation using Array](#2-queue-implementation-using-array)
- [3. LinkedList Implementation of Queue](#3-linkedlist-implementation-of-queue)
- [4. Queue in Java](#4-queue-in-java)
- [5. Implement Stack using Queue](#5-implement-stack-using-queue)
- [6. Reverse the Queue](#6-reverse-the-queue)

#### 📚 Deque Theory
- [7. Deque Data Structure](#7-deque-data-structure)
- [8. Array Implementation of Deque](#8-array-implementation-of-deque)
- [9. Deque in Java](#9-deque-in-java)
- [10. ArrayDeque in Java](#10-arraydeque-in-java)
- [11. Design a Data Structure with Min and Max Operations](#11-design-a-data-structure-with-min-and-max-operations)

#### 🟡 Problems

---

<a id="1-queue-data-structure"></a>
## 2. Queue Data Structure 🔥

Queue is also known as **FIFO (first in first out)**. The operations are:-

- enqueue(x): Insert element at rear.
- dequeue(): Remove the element at the front.
- getFront()
- getRear()
- size()
- isEmpty()

<img src="img/queue_fifo_operations.png" alt="Queue FIFO — enqueue at rear and dequeue at front with before/after states" width="700"/>

📋 **Applications of Queue**

- Single Resource and Multiple Consumer.
- Synchronization between slow and fast devices.
- In Operating Systems (Semaphore, FCFS Scheduling, Spooling, buffers for devices like Keyboard).
- In Computer Networks (Router/Switches and Mail Queues).
- Variations: Deque, Priority Queue, Doubly Ended Priority Queue.

> 💡 **Interview Tip:** When implementing a `Queue` in Java, **`ArrayDeque` is highly preferred over `LinkedList`**. `ArrayDeque` uses a resizable array under the hood, meaning it has significantly better cache locality and avoids the memory overhead of creating an individual Node object for every element like `LinkedList` does.

For interviews, using `ArrayDeque` is **highly preferred** over `LinkedList` when you need a `Queue` or a `Stack` in Java.

While `LinkedList` works perfectly fine functionally, `ArrayDeque` is built with a resizable array behind the scenes. This gives it two main advantages that interviewers often look for or ask about:
1. **Cache Locality:** Arrays are contiguous in memory. This means your CPU can access and traverse them much faster than it can hop around the heap searching for scattered `LinkedList` nodes. 
2. **Memory Overhead:** A `LinkedList` creates a new wrapper `Node` object for every single element you add to it. This adds continuous memory allocation overhead and leaves more garbage for the Garbage Collector to clean up. `ArrayDeque` avoids this by allocating memory in chunks.

---

<a id="2-queue-implementation-using-array"></a>
## 3. Queue Implementation using Array ⚡

💻 Implement the following operations:- enqueue(), dequeue(), size(), getFront(), getRear(), isFull(), isEmpty().

```mermaid
graph TD
    A[Queue Implementation] --> B[Simple Array: O n dequeue]
    A --> C[Circular Array: O 1 all ops]
    
    B --> D[Shift elements on dequeue]
    C --> E[Use front and rear pointers]
    C --> F[Modulo arithmetic for wrap-around]
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    
    class A primary
    class C success
```

```java
public class Queue {
    int size, cap;
    int[] arr;

    public Queue(int c) {
        cap = c;
        size = 0;
        arr = new int[c];
    }

    boolean isFull() {
        return size == cap;
    }

    boolean isEmpty() {
        return size == 0;
    }

    void enqueue(int x) {
        if (isFull()) {
            return;
        }
        arr[size] = x;
        size++;
    }

    // O(n)
    void dequeue() {
        if (isEmpty()) {
            return;
        }
        for (int i = 0; i < size - 1; i++) {
            arr[i] = arr[i + 1];
        }
        size--;
    }

    int getFront() {
        return isEmpty() ? -1 : arr[0];
    }

    int getRear() {
        return isEmpty() ? -1 : arr[size - 1];
    }

    int size() {
        return size;
    }
}
```

⚠️ The dequeue operations take O(n) time. For an efficient solution where dequeue also takes O(1) time we can use a Circular array. With this implementation, all the operations have O(1) time complexity.

<img src="img/queue_circular_wraparound.png" alt="Circular queue — front/rear wrap-around from index 4 to 0" width="700">

```java
public class Queue {
    int front, size, cap;
    int[] arr;

    public Queue(int c) {
        cap = c;
        size = 0;
        front = 0;
        arr = new int[c];
    }

    boolean isFull() {
        return size == cap;
    }

    boolean isEmpty() {
        return size == 0;
    }

    void enqueue(int x) {
        if (isFull()) {
            return;
        }
        int rear = (front + size - 1) % cap;
        rear = (rear + 1) % cap;
        arr[rear] = x;
        size++;
    }

    void dequeue() {
        if (isEmpty()) {
            return;
        }
        front = (front + 1) % cap;
        size--;
    }

    int getFront() {
        return isEmpty() ? -1 : arr[front];
    }

    int getRear() {
        return isEmpty() ? -1 : arr[(front + size - 1) % cap];
    }

    int size() {
        return size;
    }
}
```

---

<a id="3-linkedlist-implementation-of-queue"></a>
## 4. LinkedList Implementation of Queue ⚡
```java
class Node {
    int data;
    Node next;

    public Node(int data) {
        this.data = data;
    }
}

public class Queue {
    int size;
    Node front, rear;

    public Queue() {
        front = rear = null;
        size = 0;
    }

    boolean isEmpty() {
        return size == 0;
    }

    void enqueue(int x) {
        Node temp = new Node(x);
        if (front == null) {
            front = rear = temp;
        } else {
            rear.next = temp;
            rear = temp;
        }
        size++;
    }

    void dequeue() {
        if (front == null) {
            return;
        }
        front = front.next;
        if (front == null) {
            rear = null;
        }
        size--;
    }

    int getFront() {
        return isEmpty() ? -1 : front.data;
    }

    int getRear() {
        return isEmpty() ? -1 : rear.data;
    }

    int size() {
        return size;
    }

    public static void main(String[] args) {
        Queue q = new Queue();
        q.enqueue(10);
        q.enqueue(20);
        q.enqueue(30);

        System.out.println("Front element: " + q.getFront()); // Output: 10
        System.out.println("Rear element: " + q.getRear());   // Output: 30
        System.out.println("Queue size: " + q.size());        // Output: 3

        q.dequeue();
        System.out.println("Front element after dequeue: " + q.getFront()); 
        // Output: 20
    }
}
```

---

<a id="4-queue-in-java"></a>
## 5. Queue in Java 🔥

In Java, the Queue interface includes several essential operations, though the exact method names differ slightly. Here’s how the operations we listed correspond to the methods provided by the Queue interface:-

- **enqueue**(x): Insert element at rear. In Java, this is done using **add(x)** or **offer(x)**.
- **dequeue**(): Remove element at the front. This is achieved using **remove()** or **poll()**.
- **getFront**(): Retrieve the front element. We can use **peek()** or **element()**.
- **getRear()** : Retrieve the rear element. Java’s Queue interface does not have a direct method to retrieve the rear element. Typically, you would have to use a Deque (double-ended queue) to efficiently access the rear element with **peekLast()**.

| Operation | Methods that Throws Exception | Methods that Returns Special Value | Notes |
|:---|:---:|:---:|:---|
| **enqueue(x)** | `add(x)` | `offer(x)` | Insert at rear. `add` throws `IllegalStateException` if full (only for capacity-restricted queues like `ArrayBlockingQueue`; `LinkedList`/`ArrayDeque` grow dynamically) |
| **dequeue()** | `remove()` | `poll()` | Remove from front. `remove` throws `NoSuchElementException` if empty; `poll` returns `null` |
| **getFront()** | `element()` | `peek()` | Retrieve front. `element` throws `NoSuchElementException` if empty; `peek` returns `null` |
| **getRear()** | — | — | No direct method; use `Deque.peekLast()` |

It also contains size() and isEmpty() methods.

The following classes mainly implement Queue interface:-

  1. **LinkedList**
  2. **ArrayDeque** (Preferred)

```java
import java.util.LinkedList;
import java.util.Queue;

public class Test {
    public static void main(String[] args) {
        Queue<Integer> queue = new LinkedList<>();
        // Queue<Integer> queue = new ArrayDeque<>();

        // enqueue
        queue.offer(10);
        queue.offer(20);

        // dequeue
        System.out.println(queue.poll()); // 10

        // getFront()
        System.out.println(queue.peek()); // 20

        System.out.println(queue.size()); // 1
        System.out.println(queue.isEmpty()); // false
    }
}
```
  
All these operations have O(1) time complexity whether we use the LinkedList class or the ArrayDeque class.

---

<a id="5-implement-stack-using-queue"></a>
## 6. Implement Stack using Queue ⚡

🔄 Consider a situation where we have a library available for Queue and we need a Stack library. How to implement the Stack? Problem: [LeetCode 225 — Implement Stack using Queues](https://leetcode.com/problems/implement-stack-using-queues/) | [GFG](https://www.geeksforgeeks.org/problems/stack-using-two-queues/1) ⚡

The idea is to use two queues to simulate the behavior of a stack, where the push and pop operations are the main focus.

Push Operation: The push method adds an element to q2, then transfers all elements from q1 to q2, effectively reversing the order. After that, q1 and q2 are swapped, making q1 the main queue holding the stack's elements.

```mermaid
flowchart TD
    A[Stack using Queue] --> B[Two Queues: q1, q2]
    B --> C[Push: Add to q2]
    C --> D[Transfer all from q1 to q2]
    D --> E[Swap q1 and q2]
    E --> F[Pop: Remove from q1]
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    
    class A primary
```
```java
import java.util.Queue;
import java.util.LinkedList;

public class Stack {
    Queue<Integer> q1, q2;

    public Stack() {
        q1 = new LinkedList<>();
        q2 = new LinkedList<>();
    }

    public int top() {
        return q1.peek();
    }

    public int size() {
        return q1.size();
    }

    public boolean isEmpty() {
        return q1.isEmpty();
    }

    public void push(int x) {
        q2.add(x);
        // Transfer all elements from q1 to q2
        while (!q1.isEmpty()) {
            q2.add(q1.poll());
        }
        // Swap q1 and q2
        Queue<Integer> temp = q1;
        q1 = q2;
        q2 = temp;
    }

    public void pop() {
        if (q1.isEmpty()) {
            throw new IllegalStateException("Stack is Empty");
        }
        q1.remove();
    }
}
```

```java
public class Test {
    public static void main(String[] args) {
        Stack stack = new Stack();
        stack.push(10);
        stack.push(20);
        stack.push(30);
        System.out.println("Top element: " + stack.top()); // 30
        System.out.println("Stack size: " + stack.size()); // 3
        stack.pop();
        System.out.println("Top element after pop: " + stack.top()); // 20
    }
}
```

---

<a id="6-reverse-the-queue"></a>
## 7. Reverse the Queue ⚡

🔄 Given a queue, we need to reverse it.

Iterative Approach:- Use stack. Traverse through the queue, pull elements and put them into the stack. Then pop elements from the stack and store them back to the queue.

```mermaid
flowchart TD
    A[Start: Queue] --> B[Push all to Stack]
    B --> C[Pop all from Stack]
    C --> D[Add all to Queue]
    D --> E[Reversed Queue]
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    
    class A primary
    class E success
```
```java
import java.util.ArrayDeque;
import java.util.Queue;
import java.util.Stack;

public class Test {
    public static void main(String[] args) {
        Queue<Integer> queue = new ArrayDeque<>();
        queue.add(10);
        queue.add(20);
        queue.add(30);

        reverse(queue);
        System.out.println(queue); // [30, 20, 10]
    }

    private static void reverse(Queue<Integer> queue) {
        Stack<Integer> stack = new Stack<>();
        // store elements to stack
        while (!queue.isEmpty()) {
            stack.push(queue.poll());
        }
        // store elements back to queue
        while (!stack.isEmpty()) {
            queue.add(stack.pop());
        }
    }
}
```

**Recursive Approach**

**Algorithm:**
1. Dequeue the front element and hold it in the recursive call stack.
2. Recursively reverse the remaining queue until it is empty (base case).
3. Enqueue the held element at the back, so the first-dequeued element ends up last.

```java
import java.util.ArrayDeque;
import java.util.Queue;

public class Test {
    public static void main(String[] args) {
        Queue<Integer> queue = new ArrayDeque<>();
        queue.add(10);
        queue.add(20);
        queue.add(30);

        reverse(queue);
        System.out.println(queue); // [30, 20, 10]
    }

    private static void reverse(Queue<Integer> queue) {
        if (queue.isEmpty()) {
            return;
        }
        int temp = queue.poll();
        reverse(queue);
        queue.add(temp);
    }
}
```

Recursion internally uses Stack to trace the method call. Therefore both approaches are using the stack.

---

<a id="7-deque-data-structure"></a>
## 8. Deque Data Structure 🔥

🔄 Deque stands for doubly-ended queue means we can do insertions and deletions at both the front and rear ends. Operations are:- insertFront(), insertRear(), deleteFront(), deleteRear(). Additional operations are:- getFront(), getRear(), isFull(), isEmpty(), size().

<img src="img/deque_double_ended_operations.png" alt="Deque — insert and delete at both front and rear ends" width="700">

**① Front-end operations:**

```mermaid
graph TD
    A[Deque Operations] --> B[Front Operations]

    B --> D[insertFront]
    B --> E[deleteFront]
    B --> F[getFront]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B secondary
    class D,E,F success
```

**② Rear-end operations — the exact mirror of ①:**

```mermaid
graph TD
    A[Deque Operations] --> C[Rear Operations]

    C --> G[insertRear]
    C --> H[deleteRear]
    C --> I[getRear]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class C secondary
    class G,H,I success
```

**③ Backing store — the two ways to implement all six operations in O(1):**

```mermaid
graph TD
    J[Implementation] --> K[Doubly Linked List]
    J --> L[Circular Array]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class J secondary
    class K,L warning
```

> Diagrams ① and ② are symmetric by design — that symmetry *is* the deque. Diagram ③ is the independent choice: either backing store gives O(1) on all six, but the circular array wins on cache locality (which is why `ArrayDeque` beats `LinkedList` in practice).

We can implement Deque through one of these data structures:-

  1. Doubly Linked List
  2. Circular Array

Using these data structures we can perform all operations in O(1).

❓ Why do we use a doubly linked list for Deque implementation but not the singly linked list? If we use singly linked list then for insertion/deletion at the rear/tail end will require traversal throughout the linked list and the operation will have O(n) time complexity.

❓ Why do we use the circular array for Deque implementation but not the simple array? Using a normal array we can't do insertion and deletion from both ends. Therefore we use a circular array with front and rear indexes.

📋 Applications of Deque Data Structure:-

  1. A Deque can be used as both Stack and Queue.
  2. Maintaining a history of action.
  3. A Steal Process Scheduling Algorithm.
  4. Implementing a Priority Queue with two types of priorities.
  5. Maximum/minimum of all subarrays of size k in an array.

---

<a id="8-array-implementation-of-deque"></a>
## 9. Array Implementation of Deque ⚡

💻 Simple implementation
```java
public class Deque {
    int[] arr;
    int size, cap;

    public Deque(int c) {
        size = 0;
        cap = c;
        arr = new int[c];
    }

    boolean isFull() {
        return size == cap;
    }

    boolean isEmpty() {
        return size == 0;
    }

    void insertRear(int x) {
        if (isFull()) {
            return;
        }
        arr[size++] = x;
    }

    void deleteRear() {
        if (isEmpty()) {
            return;
        }
        size--;
    }

    int getRear() {
        if (isEmpty()) {
            return -1;
        }
        return arr[size - 1];
    }

    void insertFront(int x) {
        if (isFull()) {
            return;
        }
        for (int i = size - 1; i > 0; i--) {
            arr[i + 1] = arr[i];
        }
        arr[0] = x;
        size++;
    }

    void deleteFront() {
        if (isEmpty()) {
            return;
        }
        for (int i = 0; i < size - 1; i++) {
            arr[i] = arr[i + 1];
        }
        size--;
    }

    int getFront() {
        if (isEmpty()) {
            return -1;
        }
        return arr[0];
    }

}
```

⚠️ In this simple implementation, insertFront() and deleteFront() operations are O(n) whereas the remaining other operations are O(1). To perform all operations in O(1) we can use a circular array.

**Efficient Implementation Using Circular Array**

The rear is always (front + size -1) % cap.
```java
public class Deque {
    int[] arr;
    int front, size, cap;

    public Deque(int c) {
        size = front = 0;
        cap = c;
        arr = new int[c];
    }

    boolean isFull() {
        return size == cap;
    }

    boolean isEmpty() {
        return size == 0;
    }

    void insertRear(int x) {
        if (isFull()) {
            return;
        }
        int new_rear = (front + size) % cap;
        arr[new_rear] = x;
        size++;
    }

    void deleteRear() {
        if (isEmpty()) {
            return;
        }
        size--;
    }

    int getRear() {
        if (isEmpty()) {
            return -1;
        }
        return arr[(front + size - 1) % cap];
    }

    void insertFront(int x) {
        if (isFull()) {
            return;
        }
        front = (front + cap - 1) % cap;
        arr[front] = x;
        size++;
    }

    void deleteFront() {
        if (isEmpty()) {
            return;
        }
        front = (front + 1) % cap;
        size--;
    }

    int getFront() {
        if (isEmpty()) {
            return -1;
        }
        return arr[front];
    }

}
```

---

<a id="9-deque-in-java"></a>
## 10. Deque in Java 🔥

The Deque interface in Java extends the Queue interface. Therefore it supports both Queue and Deque functionalities. But we are supposed to use specific methods provided for that data structure.

The LinkedList class implements both List and Deque interfaces.
```java
import java.util.Deque;
import java.util.LinkedList;

public class Test {
    public static void main(String[] args) {
        Deque<Integer> d = new LinkedList<>();
        d.offerFirst(10);
        d.offerFirst(20);

        d.offerLast(5);
        d.offerLast(15);

        System.out.println(d.peekFirst()); // 20
        System.out.println(d.peekLast()); // 15

        d.pollFirst();
        d.pollLast();
        System.out.println(d.peekFirst()); // 10
        System.out.println(d.peekLast()); // 5
    }
}
```

Java provides two sets of methods one throws the exception, and another doesn’t. The methods used in the above program won’t throw exceptions. But the methods used in the below program throw an exception.
```java
import java.util.Deque;
import java.util.LinkedList;

public class Test {
    public static void main(String[] args) {
        Deque<Integer> d = new LinkedList<>();
        d.addFirst(10);
        d.addFirst(20);

        d.addLast(5);
        d.addLast(15);

        System.out.println(d.getFirst()); // 20
        System.out.println(d.getLast()); // 15

        d.removeFirst();
        d.removeLast();
        System.out.println(d.getFirst()); // 10
        System.out.println(d.getLast()); // 5
    }
}
```

| Operation | Throws Exception | Returns Special Value | Description |
|:---|:---:|:---:|:---|
| Add Element at Front | `addFirst()` | `offerFirst()` | `addFirst` throws `IllegalStateException` if full (capacity-restricted only); `offerFirst` returns `false` |
| Add Element at Rear | `addLast()` | `offerLast()` | `addLast` throws `IllegalStateException` if full (capacity-restricted only); `offerLast` returns `false` |
| Get Element from Front | `getFirst()` | `peekFirst()` | `getFirst` throws `NoSuchElementException` if empty; `peekFirst` returns `null` |
| Get Element from Rear | `getLast()` | `peekLast()` | `getLast` throws `NoSuchElementException` if empty; `peekLast` returns `null` |
| Delete Element from Front | `removeFirst()` | `pollFirst()` | `removeFirst` throws `NoSuchElementException` if empty; `pollFirst` returns `null` |
| Delete Element from Rear | `removeLast()` | `pollLast()` | `removeLast` throws `NoSuchElementException` if empty; `pollLast` returns `null` |
  
**Traversing a Deque**
```java
import java.util.Deque;
import java.util.Iterator;
import java.util.LinkedList;

public class Test {
    public static void main(String[] args) {
        Deque<Integer> d = new LinkedList<>();
        d.addFirst(10);
        d.addFirst(20);
        d.addLast(5);
        d.addLast(15);

        // iterator (first to last)
        Iterator<Integer> it = d.iterator();
        while (it.hasNext()) {
            System.out.print(it.next() + " ");
        }
        System.out.println();

        // for-each loop (first to last)
        for (int k : d) {
            System.out.print(k + " ");
        }
        System.out.println();

        // iterator (last to first)
        Iterator<Integer> dec = d.descendingIterator();
        while (dec.hasNext()) {
            System.out.print(dec.next() + " ");
        }
        System.out.println();
    }
}
```

---

<a id="10-arraydeque-in-java"></a>
## 11. ArrayDeque in Java 🔥

```mermaid
graph LR
    A["Collection (I)"] --> B["Queue (I)"]
    B --> C["Deque (I)"]
    C --> D["ArrayDeque (C)"]

    classDef iface fill:#0891B2,stroke:#0891B2,color:#fff
    classDef deque fill:#D97706,stroke:#D97706,color:#fff
    classDef concrete fill:#059669,stroke:#059669,color:#fff
    
    class A,B iface
    class C deque
    class D concrete
```

> **(I)** = Interface, **(C)** = Class

ArrayDeque is faster than LinkedList on average, and it can be used as a Stack/Queue/Deque. It contains methods for Stack/Queue/Deque data structures. In fact when we want to use Stack then ArrayDeque is more preferred in a single thread environment because of non-thread-safe (Stack class is thread safe because it is inherited from Vector class).

<img src="img/arraydeque_three_roles.png" alt="ArrayDeque three roles — Stack, Queue, and Deque operation examples" width="700">

```java
import java.util.ArrayDeque;

public class Test {
    public static void main(String[] args) {
        ArrayDeque<Integer> ad = new ArrayDeque<>();
        ad.add(10);
        ad.add(20);
        ad.add(30);
        System.out.println(ad); // 10 20 30
    }
}
```

**ArrayDeque as a Stack**

Stack follows LIFO (Last In First Out). Items are added and removed at the same end. In `ArrayDeque`, that end is the **front**: `push()` is `addFirst()` and `pop()` is `removeFirst()`.
```java
import java.util.ArrayDeque;

public class Test {
    public static void main(String[] args) {
        ArrayDeque<Integer> ad = new ArrayDeque<>();
        ad.push(10);
        ad.push(20);
        System.out.println(ad.peek()); // 20
        System.out.println(ad.pop()); // 20
        System.out.println(ad.peek()); // 10
        ad.push(30);
        System.out.println(ad.peek()); // 30
    }
}
```

**ArrayDeque as a Queue**

Queue follows FIFO (First In First Out) where items are added from the rear/end and removed from the front.

```java
import java.util.ArrayDeque;

public class Test {
    public static void main(String[] args) {
        ArrayDeque<Integer> ad = new ArrayDeque<>();
        ad.offer(10);
        ad.offer(20);
        System.out.println(ad.peek()); // 10
        System.out.println(ad.poll()); // 10
        System.out.println(ad.peek()); // 20
        ad.offer(30);
        System.out.println(ad.peek()); // 20
    }
}
```

| Operation | Throws Exception | Returns Special Value | Description |
|:---|:---:|:---:|:---|
| Retrieve Element | `element()` | `peek()` | `element` throws `NoSuchElementException` if empty; `peek` returns `null` |
| Add Element | `add()` | `offer()` | `add` throws `IllegalStateException` if full (capacity-restricted only); `offer` returns `false` |
| Remove Element | `remove()` | `poll()` | `remove` throws `NoSuchElementException` if empty; `poll` returns `null` |

If we call poll()/peek() on empty queue then it returns null but remove()/element() throws `java.util.NoSuchElementException`. Both add() and offer() methods return true if the element is successfully added. The primary difference is how they handle capacity constraints.

- add(): Throws an IllegalStateException if the capacity limit is reached (although ArrayDeque does not impose a fixed limit, other queue implementations might).
- offer(): Returns false if the capacity limit is reached, instead of throwing an exception.

**ArrayDeque as Deque**

It is a double-ended queue where we can insert/remove from both ends (front and rear).
```java
import java.util.ArrayDeque;

public class Test {
    public static void main(String[] args) {
        ArrayDeque<Integer> ad = new ArrayDeque<>(1);
        ad.offerFirst(10);
        ad.offerLast(20);
        ad.offerFirst(30);
        ad.offerLast(40);
        System.out.println(ad); // 30 10 20 40

        System.out.println(ad.peekFirst()); // 30
        System.out.println(ad.peekLast()); // 40

        System.out.println(ad.pollFirst()); // 30
        System.out.println(ad.peekFirst()); // 10

        System.out.println(ad.pollLast()); // 40
        System.out.println(ad.peekLast()); // 20
    }
}
```

| Operation | Throws Exception | Returns Special Value | Description |
|:---|:---:|:---:|:---|
| Add First | `addFirst()` | `offerFirst()` | `addFirst` throws `IllegalStateException` if full (capacity-restricted only); `offerFirst` returns `false` |
| Add Last | `addLast()` | `offerLast()` | `addLast` throws `IllegalStateException` if full (capacity-restricted only); `offerLast` returns `false` |
| Remove First | `removeFirst()` | `pollFirst()` | `removeFirst` throws `NoSuchElementException` if empty; `pollFirst` returns `null` |
| Remove Last | `removeLast()` | `pollLast()` | `removeLast` throws `NoSuchElementException` if empty; `pollLast` returns `null` |
| Get First | `getFirst()` | `peekFirst()` | `getFirst` throws `NoSuchElementException` if empty; `peekFirst` returns `null` |
| Get Last | `getLast()` | `peekLast()` | `getLast` throws `NoSuchElementException` if empty; `peekLast` returns `null` |

If we call `pollFirst()/pollLast()/peekFirst()/peekLast()` on empty queue then it returns null but `removeFirst()/removeLast()/getFirst()/getLast()` throws `java.util.NoSuchElementException`.

The `offerFirst()/offerLast()/addFirst()/addLast()` methods return true if the element is successfully added. The primary difference is how they handle capacity constraints.

- `addFirst()/addLast()`: Throws an `IllegalStateException` if the capacity limit is reached (although ArrayDeque does not impose a fixed limit, other queue implementations might).
- `offerFirst()/offerLast()`: Returns false if the capacity limit is reached, instead of throwing an exception.

**Redundant Methods (for Queue):**

| Standard Method (throws Exception) | Equivalent Method (doesn't throw) |
|:---:|:---:|
| `add()` | `addLast()` |
| `remove()` | `removeFirst()` |
| `poll()` | `pollFirst()` |
| `offer()` | `offerLast()` |
| `element()` | `getFirst()` |
| `peek()` | `peekFirst()` |

**Redundant Methods (for Stack):**

| Standard Method (throws Exception) | Equivalent Method (doesn't throw) |
|:---:|:---:|
| `push()` | `addFirst()` |
| `pop()` | `removeFirst()` |

The time complexity of all these methods of the ArrayDeque class is amortized O(1) [on average] not the worst case. Amortized analysis considers the average time per operation over a sequence of operations, rather than the worst-case time for a single operation. The O(1) amortized time complexity means that while individual operations might occasionally be more costly, the average time per operation is constant over a series of operations. This makes ArrayDeque an efficient data structure for most practical applications.

---

<a id="11-design-a-data-structure-with-min-and-max-operations"></a>
## 12. Design a Data Structure with Min and Max Operations ⚡

⚡ **Problem Statement:** Design a data structure that supports the following operations in O(1) time complexity.

**① Insert & peek — mapped onto the two ends of a `Deque`:**

```mermaid
graph TD
    A[MinMax Data Structure] --> B[Deque Implementation]
    B --> C[insertMin: offerFirst]
    B --> D[insertMax: offerLast]
    B --> E[getMin: peekFirst]
    B --> F[getMax: peekLast]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B secondary
    class C,D,E,F success
```

**② Extract — and why every operation lands at O(1):**

```mermaid
graph TD
    B[Deque Implementation] --> G[extractMin: pollFirst]
    B --> H[extractMax: pollLast]

    I[All operations O 1] --> J[Using Deque]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class B secondary
    class G,H warning
    class I success
    class J secondary
```

> Same `Deque` in both: **first** = min end, **last** = max end. Every one of the six operations is a single `*First`/`*Last` call, which is why the whole structure is O(1) — no heap, no sorting.

  1. insertMin(x): The element to be inserted is always less than the existing items.
  2. insertMax(x): The element to be inserted is always greater than existing items.
  3. getMin(): Find the current minimum.
  4. getMax(): Find the current maximum.
  5. extractMin(): Remove minimum.
  6. extractMax(): Remove maximum.

**Input:**
- insertMin(5)
- insertMax(10)
- insertMin(3)
- insertMax(15)
- insertMin(2)
- getMin()
- getMax()
- insertMin(1)
- getMin()
- insertMax(20)
- getMax()

**Output:** 2 15 1 20

To solve this we will use Deque data structure.
```java
import java.util.ArrayDeque;
import java.util.Deque;

public class MyDS {
    Deque<Integer> dq;

    public MyDS() {
        dq = new ArrayDeque<>();
    }

    void insertMin(int x) {
        dq.offerFirst(x);
    }

    void insertMax(int x) {
        dq.offerLast(x);
    }

    int getMin() {
        return dq.peekFirst();
    }

    int getMax() {
        return dq.peekLast();
    }

    int extractMin() {
        return dq.pollFirst();
    }

    int extractMax() {
        return dq.pollLast();
    }
}
```

```java
public class Test {
    public static void main(String[] args) {
        MyDS my = new MyDS();
        my.insertMin(5);
        my.insertMax(10);
        my.insertMin(3);
        my.insertMax(15);
        my.insertMin(2);

        System.out.println("Min: " + my.getMin()); // Output: 2
        System.out.println("Max: " + my.getMax()); // Output: 15

        my.insertMin(1);
        System.out.println("Min: " + my.getMin()); // Output: 1

        my.insertMax(20);
        System.out.println("Max: " + my.getMax()); // Output: 20
    }
}
```

---

<a id="1-generate-numbers-with-given-digits"></a>
## 13. Generate Numbers with Given Digits ⚡

### 📚 Problem Statement

Given a number **N**, generate and print the **first N positive integers** (in increasing order) whose digits consist **only** of the digits **5** and **6**. No other digit (0–4, 7–9) is allowed.

Problem: [GFG — Generate Binary Numbers](https://www.geeksforgeeks.org/problems/generate-binary-numbers-1587115620/1) ⚡ (same pattern, different digit set)

### 💡 Examples

**Example 1:**
```text
Input:  N = 10
Output: 5, 6, 55, 56, 65, 66, 555, 556, 565, 566
```
> The sequence starts with single-digit numbers (5, 6), then two-digit numbers formed by appending 5 or 6 to each (55, 56, 65, 66), and so on.

**Example 2:**
```text
Input:  N = 4
Output: 5, 6, 55, 56
```

### 🛑 Constraints & Edge Cases
- N can be very large — the generated numbers grow in digit length quickly, so they **may not fit** in primitive data types like `int`, `long`, or `long long`. We must use **Strings** to represent them.
- For N = 1, only `"5"` is printed. For N = 2, `"5"` and `"6"` are printed.

### 🧠 Intuition & Approach

This is a classic **BFS / Level-Order Generation** problem. Think of it as a binary tree where each node branches into two children by appending `5` or `6`:

```text
        root
       /    \
      5      6
     / \    / \
   55  56  65  66
   ...
```

<img src="img/queue_bfs_number_generation.png" alt="BFS number generation tree — root splits to 5,6 then 55,56,65,66" width="700">

We use a **Queue** (FIFO) to generate numbers level by level in sorted order:

**Key Steps:**
1. **Seed the queue** with the base digits `"5"` and `"6"`.
2. **Loop N times** — in each iteration:
   - **Dequeue** the front element → this is the next number in the sequence.
   - **Print** it.
   - **Enqueue** two new numbers: `current + "5"` and `current + "6"` (children).
3. The queue naturally maintains **increasing order** because shorter strings (fewer digits) are always processed before longer ones.

```java
import java.util.Queue;
import java.util.ArrayDeque;

public class Test {
    public static void main(String[] args) {
        generateNumbers(10);
    }

    private static void generateNumbers(int n) {
        Queue<String> queue = new ArrayDeque<>();
        queue.add("5");
        queue.add("6");
        for (int count = 0; count < n; count++) {
            String curr = queue.poll();
            System.out.println(curr);
            queue.add(curr + "5");
            queue.add(curr + "6");
        }
    }
}
```

**Time Complexity:** O(n)

---

<a id="2-maximum-of-all-subarrays-of-size-k"></a>
<a id="14-maximum-of-all-subarrays-of-size-k"></a>
## 14. Maximum of all Subarrays of Size K — LC 239 🔥🔥

📊 **Problem Statement:** You are given an array of integers `nums`, there is a sliding window of size `k` which is moving from the very left of the array to the very right. You can only see the `k` numbers in the window. Each time the sliding window moves right by one position. Problem: [LeetCode 239 — Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/description/) 🔥🔥 | [GFG](https://www.geeksforgeeks.org/problems/maximum-of-all-subarrays-of-size-k3101/1) 🔥

**Input:** arr[ ] = {20, 5, 3, 8, 6, 15}, k = 4  
**Output:** 20 8 15

**Input:** arr[ ] = {10, 8, 5, 12, 15, 7, 6}, k = 3  
**Output:** 10 12 15 15

**Naive Approach — ⚡ O(n × k) | 💾 O(1)**

For each window of size k, iterate through all k elements to find the maximum. Simple but inefficient for large inputs.

```java
public class Test {
    public static void main(String[] args) {
        int arr[] = { 10, 8, 5, 12, 15, 7, 6 };
        int k = 3;
        for (int i = 0; i <= arr.length - k; i++) {
            int max = arr[i];
            for (int j = 1; j < k; j++) {
                max = Math.max(max, arr[i + j]);
            }
            System.out.print(max + " ");
        }
    }
}
```

**Optimized Approach using Deque — ⚡ O(n) | 💾 O(k)**

We will use a **deque of size k** in such a way that the front of the queue stores the maximum of the current windows. We will store the index of the array in deque rather than array elements.

- Whenever we see an upcoming element is larger than the last element then remove the last element. Keep removing until the deque is empty or the last element is greater.
- Then insert the new element at the end. In this way, elements are always stored in **decreasing order** in the deque (through their indexes).

<img src="img/deque_sliding_window_maximum.png" alt="Sliding Window Maximum — Monotonic Deque" width="700"/>

**Dry Run:** arr = {10, 8, 5, 12, 15, 7, 6}, k = 3

| i | arr[i] | Action | Deque (indexes) | Deque (values) | Output |
|:---:|:---:|:---|:---:|:---:|:---:|
| 0 | 10 | Deque empty, add 0 | [0] | [10] | — |
| 1 | 8 | 8 < 10, add 1 | [0, 1] | [10, 8] | — |
| 2 | 5 | 5 < 8, add 2. Window complete → print front | [0, 1, 2] | [10, 8, 5] | **10** |
| 3 | 12 | Remove 5, 8, 10 (all < 12), add 3. Print front | [3] | [12] | **12** |
| 4 | 15 | Remove 12 (< 15), add 4. Print front | [4] | [15] | **15** |
| 5 | 7 | 7 < 15, add 5. Print front | [4, 5] | [15, 7] | **15** |
| 6 | 6 | 6 < 7, add 6. Print front | [4, 5, 6] | [15, 7, 6] | **15** |

**Output:** 10 12 15 15 ✅

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Test {
    public static void main(String[] args) {
        int arr[] = { 10, 8, 5, 12, 15, 7, 6 };
        int k = 3;
        maxSubArraySizeK(arr, k);
    }

    private static void maxSubArraySizeK(int[] arr, int k) {
        Deque<Integer> dq = new ArrayDeque<>(); 

        // Process the first sub-array of size k
        for (int i = 0; i < k; i++) {
            // Remove elements that are smaller than the current element
            while (!dq.isEmpty() && arr[i] >= arr[dq.peekLast()]) {
                dq.pollLast();
            }
            // Add the current element's index at the end of the deque
            dq.offerLast(i);
        }

        // Process the rest of the array
        for (int i = k; i < arr.length; i++) {
            // Print the maximum element of the previous sub-array
            System.out.print(arr[dq.peekFirst()] + " ");

            // Remove the element from the front if it is out of this window
            while (!dq.isEmpty() && dq.peekFirst() <= i - k) {
                dq.pollFirst();
            }

            // Remove elements from the back of the deque if they are smaller 
            // than the current element
            while (!dq.isEmpty() && arr[i] >= arr[dq.peekLast()]) {
                dq.pollLast();
            }

            // Add the current element's index at the end of the deque
            dq.offerLast(i);
        }
        // Print the maximum element of the last sub-array
        System.out.println(arr[dq.peekFirst()]);
    }
}
```

**Time Complexity:** O(n). All elements from the array will go to the queue exactly once and come out of the queue almost once.

<details>
<summary><b>💡 Insight: Why store indices, not values, in the deque</b></summary>

Storing **array indices** instead of values serves two purposes simultaneously:

1. **Expiry check** — you can tell when the front of the deque falls outside the current window by comparing `dq.peekFirst() <= i - k`. With raw values alone you have no way to know whether the stored max is still inside the window.
2. **Value lookup** — you still read the value as `arr[dq.peekFirst()]`, so no information is lost.

The deque always holds a **monotonically decreasing sequence** of values (front = current window max). When a new element `arr[i]` arrives, every back element with a smaller value is removed — those elements can never become the window max while `arr[i]` is still in scope, so keeping them wastes space and breaks the ordering invariant.

---

</details>
<br/>

---

<a id="lc-1696-jump-game-vi"></a>
### 14.a — LC 1696: Jump Game VI 🔥

> 🔗 **LeetCode:** [LC 1696 — Jump Game VI](https://leetcode.com/problems/jump-game-vi/) | Medium

🔢 **Problem Statement:** Start at index `0` of `nums`. From index `i` you may jump to any index in `[i+1, i+k]`. You must reach the last index. Each index you land on adds `nums[i]` to your score — return the **maximum** score achievable.

📐 **Why this belongs right after §14:** §14 finds the max of every fixed window in a *static* array. This finds the max of every window in an array **you are building as you go** — and that is the entire difficulty. The deque code is unchanged; only what it slides over is different.

> 🔑 **Key Insight:** The DP recurrence is `dp[i] = nums[i] + max(dp[i-k] … dp[i-1])` — the max over a sliding window of the *previous k dp values*. Written naively that is O(n·k) and TLEs. The window max is exactly §14's monotonic deque, so the whole thing collapses to O(n). **`dp` and the deque are built in the same pass** — you never have the full array up front, which is why this feels harder than §14 despite being the same algorithm.

| | §14 — Sliding Window Maximum | §14.a — LC 1696 |
|---|---|---|
| Window slides over | the input array, fully known | `dp[]`, computed as you go |
| Deque holds | indices of `arr` | indices of `dp` |
| Answer | one max per window | `dp[n-1]` |

**Worked example** — `nums = [1, -1, -2, 4, -7, 3]`, `k = 2`:

| i | window `[i-k, i-1]` | max dp in window | `dp[i] = nums[i] + max` |
|:---:|:---|:---:|:---:|
| 0 | — | — | **1** |
| 1 | dp[0]=1 | 1 | -1 + 1 = **0** |
| 2 | dp[0]=1, dp[1]=0 | 1 | -2 + 1 = **-1** |
| 3 | dp[1]=0, dp[2]=-1 | 0 | 4 + 0 = **4** |
| 4 | dp[2]=-1, dp[3]=4 | 4 | -7 + 4 = **-3** |
| 5 | dp[3]=4, dp[4]=-3 | 4 | 3 + 4 = **7** |

**Answer: 7** — the path `1 → -1 → 4 → 3` (indices 0, 1, 3, 5).

```java
public class Test {
    public static void main(String[] args) {
        int nums[] = { 1, -1, -2, 4, -7, 3 };
        System.out.println(maxResult(nums, 2));   // 7
    }

    private static int maxResult(int[] nums, int k) {
        int n = nums.length;
        int[] dp = new int[n];
        dp[0] = nums[0];

        // Deque holds INDICES of dp, values in decreasing order — front is the window max
        Deque<Integer> dq = new ArrayDeque<>();
        dq.offerLast(0);

        for (int i = 1; i < n; i++) {
            // 1. Evict indices that fell out of the window [i-k, i-1]
            while (!dq.isEmpty() && dq.peekFirst() < i - k) {
                dq.pollFirst();
            }

            // 2. Front is now the best reachable dp — extend from it
            dp[i] = nums[i] + dp[dq.peekFirst()];

            // 3. Anything at the back with a smaller dp can never win again
            while (!dq.isEmpty() && dp[dq.peekLast()] <= dp[i]) {
                dq.pollLast();
            }
            dq.offerLast(i);
        }

        return dp[n - 1];
    }
}
```

**⚡ Time Complexity:** O(n) — every index is pushed and popped from the deque at most once
**💾 Auxiliary Space:** O(n) — the `dp` array; the deque itself is O(k)

> ⚠️ **Two traps:**
> 1. **Evict before you read.** Step 1 must run *before* step 2. Read the front first and you may extend from a `dp` value that is already outside the reachable window — the answer comes out too large and only on some inputs.
> 2. **Don't skip negatives.** Unlike Jump Game / Jump Game II, you cannot greedily prefer the largest `nums` value — every index you land on is *forced* to be added, so a big positive behind a wall of negatives can still be the wrong route. That's why this is DP and its siblings are greedy.

<details>
<summary><b>💡 Insight: The same deque, three different problems</b></summary>

Once you see that a monotonic deque is just "the max of the last k things, in O(1) amortized", the family opens up:

| Problem | What the window slides over |
|---|---|
| §14 — LC 239 Sliding Window Maximum | the raw input array |
| §14.a — LC 1696 Jump Game VI | a `dp` array built in the same pass |
| LC 1438 — Longest Subarray with Abs Diff ≤ Limit | **two** deques at once (running max *and* running min) |

LC 1438 is the natural next problem after this one — it is the first time you need a max-deque and a min-deque cooperating, and it is asked more often than 1696.

---

</details>
<br/>

---

<a id="3-minimum-of-all-subarrays-of-size-k"></a>
## 15. Minimum of all Subarrays of Size K 🔥

📉 Similar to maximum problem but maintain increasing order in deque.

**Algorithm:**
1. Maintain a deque storing indices in increasing order of their array values.
2. For each new element, remove indices from the back whose values are greater than or equal (maintaining monotonic increasing order), then add the current index.
3. Before printing, remove indices from the front that are outside the current window of size k. The front of the deque is always the minimum.

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Test {
    public static void main(String[] args) {
        int arr[] = { 10, 8, 5, 12, 15, 7, 6 };
        int k = 3;
        minSubArraySizeK(arr, k);
    }

    private static void minSubArraySizeK(int[] arr, int k) {
        int n = arr.length;
        Deque<Integer> dq = new ArrayDeque<>();

        for (int i = 0; i < k; i++) {
            // Remove larger elements from end
            while (!dq.isEmpty() && arr[i] <= arr[dq.peekLast()]) {
                dq.removeLast();
            }
            dq.addLast(i);
        }

        for (int i = k; i < n; i++) {
            System.out.print(arr[dq.peekFirst()] + " ");

            while (!dq.isEmpty() && dq.peekFirst() <= i - k) {
                dq.removeFirst();
            }

            while (!dq.isEmpty() && arr[i] <= arr[dq.peekLast()]) {
                dq.removeLast();
            }

            dq.addLast(i);
        }

        System.out.println(arr[dq.peekFirst()]);
    }
}
```

---

<a id="4-first-circular-tour"></a>
## 16. First Circular Tour 🔥

⛽ **Problem Statement:** You are given two arrays: petrol[ ] and dist[ ], where petrol[i] represents the amount of petrol available at petrol pump i, and dist[i] represents the distance from petrol pump i to the next petrol pump. Problem: [LeetCode 134 — Gas Station](https://leetcode.com/problems/gas-station/description/) 🔥 | [GFG](https://www.geeksforgeeks.org/problems/circular-tour-1587115620/1) 🔥

Your task is to find the starting petrol pump index from which you can travel around the circular tour and return to the same petrol pump, provided that you have enough storage to store the petrol. Using 1 unit of petrol you can travel 1 unit of distance.

If there are multiple such petrol pumps, then we have to return the first petrol pump. If it's not possible to complete the tour, return -1.

**Example 1:**  
**Input:** petrol[ ] = {4, 8, 7, 4}, dist[ ] = {6, 5, 3, 5}  
**Output:** 2. Starting from index 2, the petrol available and distance are sufficient to complete the circular tour.

**Example 2:**  
**Input:** petrol[ ] = {4, 8}, dist[ ] = {5, 6}  
**Output:** 2

**Example 3:**  
**Input:** petrol[ ] = {8, 9, 4}, dist[ ] = {5, 10, 12}  
**Output:** -1

**① The single scan — accumulate the running tank, and reset `start` whenever it goes negative:**

```mermaid
flowchart TD
    A[Start: petrol, dist arrays] --> B[Initialize: start=0, currPetrol=0, prevPetrol=0]
    B --> C[For each pump i]
    C --> D["currPetrol += petrol[i] - dist[i]"]
    D --> E{currPetrol < 0?}
    E -->|Yes| F[start = i+1<br/>prevPetrol += currPetrol<br/>currPetrol = 0]
    E -->|No| G{More pumps?}
    F --> G
    G -->|Yes| C

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class A primary
    class F warning
```

**② The verdict after the loop — the deficit test that decides feasibility:**

```mermaid
flowchart TD
    G{More pumps?} -->|No| H{currPetrol + prevPetrol >= 0?}
    H -->|Yes| I[Return start+1]
    H -->|No| J[Return -1]

    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff

    class I success
    class J danger
```

> `More pumps?` is the seam: diagram ① loops back through it, diagram ② picks up its `No` branch. The key idea sits in ②: `prevPetrol` carries the **total deficit** of every discarded prefix, so one final comparison proves the candidate `start` can complete the circuit.

💡 **Naive Solution: O(n^2)**

Consider every petrol pump as a starting point. Move from one petrol pump to another petrol pump and observe how much petrol we have now.

**Algorithm:**
1. Try each pump as a starting point and simulate the circular tour.
2. At each stop, add petrol and subtract distance; if the balance goes negative, this starting point fails.
3. If a complete tour is made without going negative, return the starting index.

```java
public class Test {
    public static void main(String[] args) {
        int[] petrol = { 4, 8, 7, 4 }, dist = { 6, 5, 3, 5 };
        System.out.println(circularTour(petrol, dist));
    }

    private static int circularTour(int[] petrol, int[] dist) {
        int n = petrol.length;
        for (int i = 0; i < n; i++) {
            int currentPetrol = 0;
            for (int j = i; j < n + i; j++) {
                int index = j % n;
                currentPetrol += (petrol[index] - dist[index]);
                if (currentPetrol < 0) break;
            }
            if (currentPetrol >= 0) return i + 1;
        }
        return -1;
    }
}
```

**Time Complexity:** O(n^2) in the worst case  
**Space Complexity:** O(1)

⚡ **Better Solution: O(n)**

We can use the Deque data structure. Approach:-

- Keep adding petrol pumps to the end of the deque while currPetrol is greater than equal to 0.
- Keep removing petrol pumps from the front of the deque while currPetrol is negative.

In this solution, we added every element at most once to the deque and removed almost once from the deque. Therefore it requires O(n) auxiliary space and has time complexity O(n).

**Dry Run:** petrol = {50, 10, 60, 100}, dist = {30, 20, 100, 10}

| Step | i | index | petrol-dist | currPetrol | Action | Deque | start |
|:---:|:---:|:---:|:---:|:---:|:---|:---:|:---:|
| 1 | 0 | 0 | 50-30 = 20 | 20 | Add to rear | [0] | 0 |
| 2 | 1 | 1 | 10-20 = -10 | 10 | Still positive, add to rear | [0, 1] | 0 |
| 3 | 2 | 2 | 60-100 = -40 | -30 | Negative! Start removing from front ↓ | [0, 1, 2] | 0 |

> **Step 3 — Removal breakdown** (currPetrol is negative, keep removing from front):
>
> | Removal | Remove | Undo (petrol-dist) | currPetrol | Deque | start |  
> |:---:|:---:|:---:|:---:|:---:|:---:|  
> | 1 | front = 0 | undo +20 → subtract 20 | -30 - (50 - 30) = -50 | [1, 2] | 1 |  
> | 2 | front = 1 | undo -10 → add 10 | -50 - (10 - 20) = -40 | [2] | 2 |  
> | 3 | front = 2 | undo -40 → add 40 | -40 - (60 - 100) = 0 | [] | 3 |
>
> currPetrol = 0 (≥ 0) → stop removing. Deque is empty, start = 3.

| Step | i | index | petrol-dist | currPetrol | Action | Deque | start |
|:---:|:---:|:---:|:---:|:---:|:---|:---:|:---:|
| 4 | 3 | 3 | 100-10 = 90 | 90 | Add to rear | [3] | 3 |
| 5 | 4 | 0 | 50-30 = 20 | 110 | Add to rear | [3, 0] | 3 |
| 6 | 5 | 1 | 10-20 = -10 | 100 | Still positive, add to rear | [3, 0, 1] | 3 |
| 7 | 6 | 2 | 60-100 = -40 | 60 | Still positive, add to rear. Size=4=n ✅ | [3, 0, 1, 2] | 3 |

Window size = 4 (all n pumps covered from start=3) → **return 3+1 = 4** ✅

Actually the deque-based approach needs to handle the circular nature. We iterate from `start` to `start + n`, using modulo. When `currPetrol < 0`, we remove from front and subtract its contribution:

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Test {
    public static void main(String[] args) {
        int[] petrol = { 4, 8, 7, 4 }, dist = { 6, 5, 3, 5 };
        System.out.println(circularTour(petrol, dist));
    }

    private static int circularTour(int[] petrol, int[] dist) {
        int n = petrol.length;
        Deque<Integer> dq = new ArrayDeque<>();
        int currPetrol = 0;
        int start = 0;

        for (int i = 0; i < 2 * n; i++) {
            int index = i % n;
            currPetrol += (petrol[index] - dist[index]);
            dq.offerLast(index);

            // If petrol goes negative, shrink window from front
            while (currPetrol < 0 && !dq.isEmpty()) {
                int front = dq.pollFirst();
                currPetrol -= (petrol[front] - dist[front]);
                start = (front + 1) % n;
            }

            // If we have n pumps in the window, we found the answer
            if (dq.size() == n) {
                return start + 1; // 1-indexed
            }
        }
        return -1;
    }
}
```

**Time Complexity:** O(n) — each element is added and removed from deque at most once  
**Space Complexity:** O(n) — for the deque

<details>
<summary><b>🤔 Doubt: Why iterate 2×n in the deque-based solution?</b></summary>

The tour is circular — a starting pump near the end of the array (e.g., index `n-2`) must continue past index `n-1` back to `0, 1, 2…`. To simulate this without physically duplicating the array, the loop runs `i` from `0` to `2n-1` and uses `i % n` as the real index.

The early-exit condition `dq.size() == n` ensures we stop the moment the sliding window covers exactly `n` consecutive pumps starting from `start` — meaning one full circular tour is possible from that point.

If no such window is found by the time `i` reaches `2n`, no valid start exists and we return -1.

---

</details>
<br/>

⚡ **Efficient Solution**

It has time complexity O(n) and auxiliary space O(1). We can avoid using Deque and will use the original array as a Deque. Here are some facts:-

- If the currentPetrol becomes negative at Pi, then none of the petrol pumps from P0 to Pi can be the solution.

**Algorithm:**
1. Traverse all pumps once, accumulating `petrol[i] - dist[i]` into `currPetrol`.
2. If `currPetrol` goes negative, set the next pump as the new start and accumulate the deficit in `prevPetrol`, then reset `currPetrol`.
3. After the loop, if `currPetrol + prevPetrol >= 0`, the stored start index is valid; otherwise return -1.

```java
public class Test {
    public static void main(String[] args) {
        int petrol[] = { 4, 8, 7, 4 }, dist[] = { 6, 5, 3, 5 };
        System.out.println(circularTour(petrol, dist));
    }

    private static int circularTour(int[] petrol, int[] dist) {
        int start = 0, currPetrol = 0, prevPetrol = 0;

        for (int i = 0; i < petrol.length; i++) {
            // Calculate the net petrol after visiting the current petrol pump
            currPetrol += (petrol[i] - dist[i]);

            // If currPetrol is negative, we cannot complete the tour starting from 'start'
            if (currPetrol < 0) {
                start = i + 1;
                // Store the petrol shortfall
                prevPetrol += currPetrol;
                // Reset the current petrol to 0 as we start afresh from the next pump
                currPetrol = 0;
            }
        }

        // Check if the total petrol (current + previous shortfall) is enough to
        // complete the tour
        // Return the start index if possible, otherwise return -1
        return ((currPetrol + prevPetrol) >= 0) ? start + 1 : -1;
    }
}
```

---

<a id="-quick-reference--all-practice-problems"></a>
<a id="quick-reference--all-practice-problems"></a>
## 17. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode** and **GeeksforGeeks** problem referenced in this document, organized by topic with difficulty and relevance.

### 🟡 Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [225 — Implement Stack using Queues](https://leetcode.com/problems/implement-stack-using-queues/) | LC | 🟢 Easy | [§5 Implement Stack using Queue](#5-implement-stack-using-queue) | Medium 💡 |
| 2 | [Stack using Queue](https://www.geeksforgeeks.org/problems/stack-using-two-queues/1) | GFG | 🟢 Easy | [§5 Implement Stack using Queue](#5-implement-stack-using-queue) | Medium 💡 |
| 3 | [Generate Binary Numbers](https://www.geeksforgeeks.org/problems/generate-binary-numbers-1587115620/1) | GFG | 🟢 Easy | [§1 Generate Numbers with Given Digits](#1-generate-numbers-with-given-digits) | Medium 💡 |
| 4 | [239 — Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/description/) | LC | 🔴 Hard | [§2 Max Subarrays of Size K](#2-maximum-of-all-subarrays-of-size-k) | Very High 🔥 |
| 5 | [K Sized Subarray Maximum](https://www.geeksforgeeks.org/problems/maximum-of-all-subarrays-of-size-k3101/1) | GFG | 🟡 Medium | [§2 Max Subarrays of Size K](#2-maximum-of-all-subarrays-of-size-k) | High 🔥 |
| 6 | [134 — Gas Station](https://leetcode.com/problems/gas-station/description/) | LC | 🟡 Medium | [§4 First Circular Tour](#4-first-circular-tour) | High 🔥 |
| 7 | [Circular Tour](https://www.geeksforgeeks.org/problems/circular-tour-1587115620/1) | GFG | 🟡 Medium | [§4 First Circular Tour](#4-first-circular-tour) | High 🔥 |
| 8 | [1696 — Jump Game VI](https://leetcode.com/problems/jump-game-vi/) | LC | 🟡 Medium | [§14.a Jump Game VI](#lc-1696-jump-game-vi) | High 🔥 |

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  :  3 problems  █████████░░░░░░░░░░░░░░░░░  (38%)
🟡 Medium        :  4 problems  █████████████░░░░░░░░░░░░  (50%)
🔴 Hard          :  1 problem   ███░░░░░░░░░░░░░░░░░░░░░░░  (12%)
─────────────────────────────
📌 Total         :  8 problems
🔗 LeetCode      :  4 problems
🔗 GeeksforGeeks :  4 problems
```

> 💡 **Tip:** §3 (Sliding Window Maximum) is a **FAANG favorite** — make sure to master the deque-based O(n) approach. §5 (Gas Station) tests greedy thinking with circular arrays.

---

<a id="18-section-coverage-tracker"></a>