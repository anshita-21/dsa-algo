# 🔄 Recursion

<a id="1-table-of-contents"></a>
## 1. Table of Contents 💤

**🟢 Basic Recursion**
- [2. Print N to 1 Using Recursion 💤](#2-print-n-to-1-using-recursion)
- [3. Print 1 to N Using Recursion 💤](#3-print-1-to-n-using-recursion)
- [4. Tail Recursion ⚡](#4-tail-recursion)
- [5. Sum of Natural Numbers Using Recursion ⚡](#5-sum-of-natural-numbers-using-recursion)
- [6. Factorial 🔥🔥](#6-factorial)
- [7. Fibonacci Number 🔥🔥](#7-fibonacci-number)
- [8. Palindrome Check 🔥](#8-palindrome-check)
- [9. Sum of Digits Using Recursion ⚡](#9-sum-of-digits-using-recursion)

**🟡 Classic Recursion**

- [10. Tower of Hanoi 🔥🔥](#10-tower-of-hanoi)
- [11. Generate Subsets 🔥🔥](#11-generate-subsets)
- [12. Josephus Problem ⚡](#12-josephus-problem)

**🔴 Advanced Recursion**

- [13. Print All Permutations 🔥🔥](#13-print-all-permutations-of-a-string)
- [14. Reverse a Stack 🔥](#14-reverse-a-stack)
- [15. Sort a Stack 🔥](#15-sort-a-stack)
- [16. Count Good Numbers ⚡](#16-count-good-numbers)
- [17. Generate Parentheses 🔥🔥](#17-generate-parentheses)

**Others**

---

A function that calls itself directly or indirectly is called a recursive method/function. 📝 **Example:**

```java
// direct
void fun1() {
   // code
   fun1();
}

// indirect
void fun1() {
   // code
   fun2();
}
void fun2() {
   // code
   fun1();
}
```

Indirect recursion is not very common. We will mainly focus on direct recursion. 

⚠️ **Important:** Recursive method should contain a base case else JVM will throw StackOverflowError due to infinite stack.

```java
class Test {
    static void fun1(int n) {
        // base case
        if (n == 0) {
            return;
        }
        System.out.println("Hi");
        fun1(n - 1);
    }

    public static void main(String[] args) {
        fun1(5);
    }
}
```

<img src="img/recursion_call_stack.png" alt="Recursion Call Stack — fun1(5)" width="520"/>

**📚 Applications of Recursion:**

- Many algorithm techniques are based on recursion like: Dynamic programming, Backtracking, Divide and conquer (Binary search, Quick sort, and merge sort)
- Many problems are inherently recursive like Tower of Hanoi, and DFS-based traversals (DFS of graph and in-order/pre-order/post-order traversal of tree).
- Searching for a file in the computer.

<img src="img/recursion_vs_iteration.png" alt="Recursion vs Iteration — call stack vs loop for printing Hi 3 times" width="600"/>

### A Few More Examples

These three short functions show recurring recursion habits — *where* you place the work relative to the recursive call, and how the call depth itself can encode an answer.

**1. Print the binary representation of a number.** The recursive call comes **before** the print: `binaryEquivalent(n / 2)` runs first, so the most-significant bit is reached deepest in the stack and printed first. Doing the work *after* the call returns emits the digits in correct MSB-first order.

```java
public class Test {
    public static void main(String[] args) {
        binaryEquivalent(10); // 1010
    }

    private static void binaryEquivalent(int n) {
        if (n == 0) {
            return;
        }
        binaryEquivalent(n / 2);
        System.out.print(n % 2);
    }
}
```

> **⚡ Time:** O(log n) · **💾 Space:** O(log n) — one stack frame per halving

**2. Compute ⌊log₂ n⌋ by counting halvings.** Here the *depth* of the recursion is the answer — each call halves `n` and adds `1` until `n` reaches the base case `1`.

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(log2N(10)); // 3
    }

    private static int log2N(int n) {
        if (n == 1) {
            return 0;
        }
        return 1 + log2N(n / 2);
    }
}
```

> **⚡ Time:** O(log n) · **💾 Space:** O(log n)

**3. Compute ⌊log₃ n⌋ — the same idea with division by 3.** The base case is `n < 3` rather than `n == 1`, because repeated division by 3 will not always land exactly on 1.

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(log3N(10)); // 2
    }

    private static int log3N(int n) {
        if (n < 3) {
            return 0;
        }
        return 1 + log3N(n / 3);
    }
}
```

> **⚡ Time:** O(log n) · **💾 Space:** O(log n)

---

<a id="2-print-n-to-1-using-recursion"></a>
## 2. Print N to 1 Using Recursion 💤

**📊 Examples:**
- N = 5 => 5 4 3 2 1  
- N = 2 => 2 1

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(printNto1(9)); 
        // 9 8 7 6 5 4 3 2 1
    }

    private static int printNto1(int n) {
        if (n == 1) {
            return 1;
        }
        System.out.print(n + " ");
        return printNto1(n - 1);
    }
}
```

---

<a id="3-print-1-to-n-using-recursion"></a>
## 3. Print 1 to N Using Recursion 💤

**📊 Example:** N = 9 => 1 2 3 4 5 6 7 8 9

```java
public class Test {
    public static void main(String[] args) {
        print1toN(9); // 1 2 3 4 5 6 7 8 9 
    }

    private static void print1toN(int n) {
        if (n == 0) {
            return;
        }
        print1toN(n - 1);
        System.out.print(n + " ");
    }
}
```

---

<a id="4-tail-recursion"></a>
## 4. Tail Recursion ⚡

**💡 Definition:** Tail recursion is a type of recursion where the recursive call is the last operation in the function. This means that there's nothing left to do after the function calls itself. Because of this, the compiler or interpreter can optimize the recursive calls to avoid using up too much memory. It's like handing off a task and immediately being done with it—no extra steps!

**⚡ Performance:** Assume for a given problem we have 2 solutions:- one with tail recursive and another one without tail recursive. Then we prefer the tail recursive because it will give better performance.

<img src="img/tail_vs_nontail_recursion.png" alt="Tail vs Non-Tail Recursion Stack Comparison" width="600"/>

The previous print1toN() method is not a tail recursive. Can we make it tail-recursive? Here is the equivalent tail recursive method call.

```java
public class Test {
    public static void main(String[] args) {
        print1toN(9, 1); // 1 2 3 4 5 6 7 8 9
    }

    // initially pass k=1
    private static void print1toN(int n, int k) {
        if (n == 0) {
            return;
        }
        System.out.print(k + " ");
        print1toN(n - 1, k + 1);
    }
}
```

Can we convert every non-tail recursive method to a tail recursive method? No, we can’t. For example merge sort and quick sort. Quick sort is tail recursive and Merge sort is non-tail recursive. This is one of the reasons why quick sort is faster than merge sort.

In tree, pre-order traversal, and in-order traversal are tail-recursive whereas post-order traversal is non-tail recursive. Therefore pre-order traversal and in-order traversal are preferred over post-order traversal.

Whether the below-given program is tail-recursive or not?

```java
private static long factorial(int n) {
    if (n == 0 || n == 1) {
        return 1;
    }
    return n * factorial(n - 1);
}
```

No. It is not a tail recursive because a recursive call is not the last thing. Here method has to multiply the results of all call stacks.

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(factorial(5, 1));
    }

    // initially pass k=1
    private static long factorial(int n, long k) {
        if (n == 0 || n == 1) {
            return k;
        }
        return factorial(n - 1, k * n);
    }
}
```

---

<a id="5-sum-of-natural-numbers-using-recursion"></a>
## 5. Sum of Natural Numbers Using Recursion ⚡

Find the sum of the first N natural numbers using recursion.

**📊 Examples:**
- N = 2; O/P: 3  
- N = 4; O/P: 10  
- N = 5; O/P: 15

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(sumOfNaturalNums(5, 1)); // 15
    }

    private static long sumOfNaturalNums(int n, long k) {
        if (n == 1) {
            return k;
        }
        return sumOfNaturalNums(n - 1, k + n);
    }
}
```

**⚡ Time Complexity:** O(n)      
**💾 Space Complexity:** O(n)

---

<a id="6-factorial"></a>
## 6. Factorial 🔥🔥

**🎯 Problem:** [GFG — Factorial](https://www.geeksforgeeks.org/problems/factorial5739/1) 🔥🔥

Find the factorial of a number N where n >= 0.

**📊 Example:** 5! = 5 × 4 × 3 × 2 × 1 = 120

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(factorial(5, 1)); // 120
    }

    private static long factorial(int n, long k) {
        if (n == 0 || n == 1) {
            return k;
        }
        return factorial(n - 1, k * n);
    }
}
```

**⚡ Time:** O(n) · **💾 Space:** O(n) — one stack frame per call (the JVM does not apply tail-call optimization)

---

<a id="7-fibonacci-number"></a>
## 7. Fibonacci Number 🔥🔥

**🎯 Problem:** [509 — Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) 🔥🔥 · **Related:** [1137 — N-th Tribonacci Number](https://leetcode.com/problems/n-th-tribonacci-number/) ⚡

Find nth Fibonacci number where n >= 0.

**📊 Example:** fib(4) = 3 (Fibonacci sequence: 0, 1, 1, 2, 3, 5, 8, ...)

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(fib(4)); // 3
    }

    private static long fib(int n) {
        if (n == 0) {
            return 0;
        }
        if (n == 1) {
            return 1;
        }
        return fib(n - 1) + fib(n - 2);
    }
}
```

**🔄 Recursive Call Tree for fib(4):**

**① Left subtree — `fib(4)` → `fib(3)` and everything below it:**

```mermaid
flowchart TD
    A["fib(4)"] --> B["fib(3)"]
    B --> D["fib(2)"]
    B --> E["fib(1) = 1"]
    D --> H["fib(1) = 1"]
    D --> I["fib(0) = 0"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,D secondary
    class E,H,I success
```

**② Right subtree — `fib(4)` → `fib(2)`, which is the *same* subproblem `D` already solved:**

```mermaid
flowchart TD
    A["fib(4)"] --> C["fib(2)"]
    C --> F["fib(1) = 1"]
    C --> G["fib(0) = 0"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class A primary
    class C secondary
    class F,G success
```

> Put ① and ② side by side and the **overlapping subproblem** is obvious: `fib(2)` is computed twice (node `D` in ①, node `C` in ②). That duplication is what makes naive recursion O(2ⁿ) and what memoisation removes.

**⚡ Time Complexity:** The time complexity of the Fibonacci function provided is exponential, specifically **O(2^n)**. This is because each call to `fib(n)` results in two recursive calls: `fib(n - 1)` and `fib(n - 2)`. As `n` increases, the number of calls grows exponentially, leading to the exponential time complexity.

Iterative approach has O(n) time complexity and O(1) space complexity.

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(fib(4)); // 3
    }

    private static long fib(int n) {
        if (n <= 1) {
            return n;
        }
        long prev2 = 0, prev1 = 1;
        for (int i = 2; i <= n; i++) {
            long curr = prev1 + prev2;
            prev2 = prev1;
            prev1 = curr;
        }
        return prev1;
    }
}
```

> **⚡ Time:** O(n) · **💾 Space:** O(1) — only two variables instead of a call stack

Efficient algorithms like dynamic programming or matrix exponentiation can solve the Fibonacci sequence in O(n) or even O(log n) time. See More:- [Fibonacci Number Using Matrix Exponentiation](08_Matrix.md#fibonacci-number-using-matrix-exponentiation)

---

<a id="8-palindrome-check"></a>
## 8. Palindrome Check 🔥

**🎯 Problem:** [125 — Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) 🔥🔥 · **Related:** [9 — Palindrome Number](https://leetcode.com/problems/palindrome-number/) · [GFG — Palindrome String](https://www.geeksforgeeks.org/problems/palindrome-string0817/1) ⚡

For a given string, check whether it is a palindrome string or not.

**📊 Example:** "abbcbba" → ✅ true (palindrome)

**Algorithm:**
1. Compare the characters at `start` and `end` positions.
2. If they match, recurse on the inner substring (`start + 1`, `end - 1`).
3. Base case: if `start >= end`, all pairs matched -- return true.

**Java:**
```java
public class Test {
    public static void main(String[] args) {
        String string = "abbcbba";
        System.out.println(isPalindrome(string, 0, string.length() - 1)); // true
    }

    private static boolean isPalindrome(String str, int start, int end) {
        if (start >= end) {
            return true;
        }
        return (str.charAt(start) == str.charAt(end)) && 
                isPalindrome(str, start + 1, end - 1);
    }
}
```

**C++:**
```cpp
#include <iostream>
#include <string>

bool isPalindrome(const std::string& str, int start, int end) {
    if (start >= end) {
        return true;
    }
    return str[start] == str[end] && isPalindrome(str, start + 1, end - 1);
}

int main() {
    std::string str = "abbcbba";
    std::cout << std::boolalpha
              << isPalindrome(str, 0, static_cast<int>(str.length()) - 1) << '\n';
}
```

**⚡ Time Complexity:** O(n)      
**💾 Space Complexity:** O(n)

### Iterative Approach — Two Pointers

The same check without recursion: two pointers move inward from both ends. For a plain palindrome check this is the **preferred interview answer** — `O(1)` space, no call stack.

**Algorithm:**
1. Place `begin` at index 0 and `end` at the last index.
2. Compare the characters at `begin` and `end`; if they differ, return `false`.
3. Move both pointers inward; repeat until they cross.

**Java:**
```java
private static boolean isPalindrome(String s) {
    for (int begin = 0, end = s.length() - 1; begin < end; begin++, end--) {
        if (s.charAt(begin) != s.charAt(end)) {
            return false;
        }
    }
    return true;
}
```

**C++:**
```cpp
bool isPalindrome(const std::string& s) {
    for (int begin = 0, end = static_cast<int>(s.length()) - 1;
         begin < end; ++begin, --end) {
        if (s[begin] != s[end]) {
            return false;
        }
    }
    return true;
}
```

**⚡ Time:** O(n) · **💾 Space:** O(1) — no recursion stack

<details><summary>Why `if(start >= end)` and not `if(start == end)`?</summary>
Use `if (start >= end)` because **even-length palindromes never reach `start == end`**.

### Example

String: `"abba"`

Call sequence:

```
(0,3) → (1,2) → (2,1)
```

Here:

* `start == end` ❌️ never happens
* `start > end` ✅ means indices crossed → palindrome confirmed

So:

* `start == end` → works only for **odd length** (`"abcba"`)
* `start >= end` → works for **both odd and even lengths**

👉 That’s why `start >= end` is correct.

---

</details>

<details>
<summary>Why should we avoid the substring approach in palindrome recursion?</summary>

Because `substring()` creates a new string on every recursive call, which increases time and memory usage. Using index-based recursion avoids extra string creation, making it more efficient and scalable.

Substring approach (inefficient):

**Java:**
```java
boolean isPalindrome(String s) {
    if (s.length() <= 1) return true;
    return s.charAt(0) == s.charAt(s.length() - 1)
           && isPalindrome(s.substring(1, s.length() - 1));
}
```

**C++:**
```cpp
bool isPalindrome(const std::string& s) {
    if (s.length() <= 1) return true;
    return s.front() == s.back()
           && isPalindrome(s.substr(1, s.length() - 2));
}
```

Index-based approach (recommended):

**Java:**
```java
boolean isPalindrome(String s, int start, int end) {
    if (start >= end) return true;
    return s.charAt(start) == s.charAt(end)
           && isPalindrome(s, start + 1, end - 1);
}
```

**C++:**
```cpp
bool isPalindrome(const std::string& s, int start, int end) {
    if (start >= end) return true;
    return s[start] == s[end]
           && isPalindrome(s, start + 1, end - 1);
}
```

---

</details>

<details>
<summary>💻 LeetCode 125 — Valid Palindrome (Iterative, O(1) space)</summary>

**Java:**
```java
class Solution {
    public boolean isPalindrome(String s) {
        int i = 0, j = s.length() - 1;
        while (i < j) {
            while (i < j && !Character.isLetterOrDigit(s.charAt(i))) i++;
            while (i < j && !Character.isLetterOrDigit(s.charAt(j))) j--;
            if (Character.toLowerCase(s.charAt(i)) != Character.toLowerCase(s.charAt(j))) return false;
            i++;
            j--;
        }
        return true;
    }
}
```

**C++:**
```cpp
#include <cctype>
#include <string>

class Solution {
public:
    bool isPalindrome(std::string s) {
        int i = 0, j = static_cast<int>(s.length()) - 1;
        while (i < j) {
            while (i < j && !std::isalnum(static_cast<unsigned char>(s[i]))) ++i;
            while (i < j && !std::isalnum(static_cast<unsigned char>(s[j]))) --j;
            if (std::tolower(static_cast<unsigned char>(s[i])) !=
                std::tolower(static_cast<unsigned char>(s[j]))) {
                return false;
            }
            ++i;
            --j;
        }
        return true;
    }
};
```

---

</details>
<br/>

---

<a id="9-sum-of-digits-using-recursion"></a>
## 9. Sum of Digits Using Recursion ⚡

**🎯 Problem:** [GFG — Sum of Digits](https://www.geeksforgeeks.org/problems/sum-of-digits1742/1) ⚡ · **Related:** [258 — Add Digits](https://leetcode.com/problems/add-digits/) ⚡

**📊 Examples:**
- N = 253; O/P: 10  
- N = 9987; O/P: 33  
- N = 10; O/P: 1

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(sumOfDigits(251, 0)); // 8
    }

    private static int sumOfDigits(int n, int sum) {
        if (n == 0) {
            return sum;
        }
        return sumOfDigits(n / 10, sum + (n % 10));
    }
}
```

### Simple Explanation

Think of `sum` as a running total. Each call takes the last digit from `n`, adds it to `sum`, then removes that digit from `n`.

For `sumOfDigits(251, 0)`:

| Call | Digit added | Next call |
|---|---:|---|
| `sumOfDigits(251, 0)` | 1 | `sumOfDigits(25, 1)` |
| `sumOfDigits(25, 1)` | 5 | `sumOfDigits(2, 6)` |
| `sumOfDigits(2, 6)` | 2 | `sumOfDigits(0, 8)` |
| `sumOfDigits(0, 8)` | Stop | Return `8` |

`n % 10` gets the last digit, while `n / 10` removes it. When `n` becomes `0`, every digit has been added, so the function returns `sum`.

**⚡ Time Complexity:** O(d)    
**💾 Auxiliary Space:** O(d)

---

<a id="10-tower-of-hanoi"></a>
## 10. Tower of Hanoi 🔥🔥

**🎯 Problem:** [GFG — Tower of Hanoi](https://www.geeksforgeeks.org/problems/tower-of-hanoi-1587115621/1) 🔥🔥

There are 3 points A, B, and C. Point A has N discs. We have to move all disc from A to C with following rules:-

  1. Only one disc moves at a time.
  2. Larger disc can not be placed above smaller disc.
  3. Only the top disc of a tower can be moved (Working as a Stack).

**📊 Examples:**
- **Example-1:** n=1 then move disc 1 from A to C.
- **Example-2:** N=2 Then  
  Move disc 1 from A to B  
  Move disc 2 from A to C  
  Move disc 1 from B to C

<img src="img/tower_of_hanoi_states.png" alt="Tower of Hanoi — all 8 states for n=3 (7 moves)" width="600"/>

**Algorithm — `TOH(n, A, B, C)`:**

Read `TOH(n, A, B, C)` as *move `n` discs from source `A` to destination `C`, using `B` as the spare peg.* It unfolds into exactly three moves:

```text
TOH(n, A, B, C)            move n discs from A → C   (B = spare)
   │
   ├─→  TOH(n-1, A, C, B)   step 1 :  A → B   (C = spare)
   ├─→  move disc n         step 2 :  A → C
   └─→  TOH(n-1, B, A, C)   step 3 :  B → C   (A = spare)

   base case ─ n == 1 :  move the single disc directly  A → C
```

> 💡 The spare peg **swaps** between the two recursive calls — in step 1 the destination `C` is free, in step 3 the source `A` is free.

**🔄 Algorithm Flow for n=3:**

**① The top level — the classic three steps: move n-1 aside, move the big disc, move n-1 back:**

```mermaid
flowchart TD
    A["toh(3, A, B, C)"] --> B["toh(2, A, C, B)"]
    A --> H["Move disc 3: A → C"]
    A --> I["toh(2, B, A, C)"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,I secondary
    class H success
```

**② Expanding `toh(2, A, C, B)` — the first subtree (spare peg is `C`):**

```mermaid
flowchart TD
    B["toh(2, A, C, B)"] --> C["toh(1, A, B, C)"]
    C --> D["Move disc 1: A → C"]
    B --> E["Move disc 2: A → B"]
    B --> F["toh(1, C, A, B)"]
    F --> G["Move disc 1: C → B"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning   fill:#D97706,stroke:#D97706,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class B secondary
    class C,F warning
    class D,E,G success
```

**③ Expanding `toh(2, B, A, C)` — the second subtree (spare peg is now `A`):**

```mermaid
flowchart TD
    I["toh(2, B, A, C)"] --> J["toh(1, B, C, A)"]
    J --> K["Move disc 1: B → A"]
    I --> L["Move disc 2: B → C"]
    I --> M["toh(1, A, B, C)"]
    M --> N["Move disc 1: A → C"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning   fill:#D97706,stroke:#D97706,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class I secondary
    class J,M warning
    class K,L,N success
```

> Read the leaves left-to-right across ② → ①'s `H` → ③ and you get the 7 moves in execution order. ② and ③ are structurally identical — only the peg roles rotate, which is the swap noted above.

```java
public class Test {
    public static void main(String[] args) {
        toh(3, 'A', 'B', 'C');
    }

    // n, a=initial, b=intermediate, c=destination
    private static void toh(int n, char a, char b, char c) {
        if (n == 1) {
            System.out.println("Move 1 from " + a + " to " + c);
            return;
        }
        toh(n - 1, a, c, b);
        System.out.println("Move " + n + " from " + a + " to " + c);
        toh(n - 1, b, a, c);
    }
}
```

**📊 Number of movements for a given N:**
- T(1) = 1
- T(n) = 2T(n-1) + 1 = 1 + 2 + 4 + … + 2^(n-1) = (2^n - 1) / (2-1) = 2^n - 1

**⚡ Time:** O(2ⁿ) — the recursion makes 2ⁿ−1 moves · **💾 Space:** O(n) — recursion depth equals the number of discs

If we also want to count the number of moves, then it can be done as:

```java
class Hanoi {
    // Function to print the moves and return the total number of moves
    public long toh(int n, int from, int to, int aux) {
        if (n == 0) {
            return 0;
        }
        long moves = 0;

        // Move n-1 disks from source to auxiliary, so they are out of the way
        moves += toh(n - 1, from, aux, to);

        // Move the nth disk from source to destination
        System.out.println("move disk " + n + " from rod " + from + " to rod " + to);
        moves++;

        // Move the n-1 disks that we left on auxiliary to destination
        moves += toh(n - 1, aux, to, from);

        return moves;
    }

    public static void main(String[] args) {
        Hanoi hanoi = new Hanoi();
        int n = 3; // Number of disks
        long totalMoves = hanoi.toh(n, 1, 3, 2); 
        // 1: Source rod, 3: Destination rod, 2: Auxiliary rod
        System.out.println("Total moves: " + totalMoves);
    }
}
```

---

<a id="11-generate-subsets"></a>
## 11. Generate Subsets 🔥🔥

**🎯 Problem:** [78 — Subsets](https://leetcode.com/problems/subsets/) · **Extended:** [90 — Subsets II](https://leetcode.com/problems/subsets-ii/) · **Related:** [GFG — Subsequences of String](https://www.geeksforgeeks.org/problems/subsequences-of-string/0)

A string of length N is given, the task is to generate all subsets of the string. All the characters in the input string are distinct. This problem also can be seen as generating a sub-sequence of the string.

**📊 Examples:**
- **I/P:** s = "AB"  
  **O/P:** "", "A", "B", "AB"
- **I/P:** s = "ABC"  
  **O/P:** "", "A", "B", "C", "AB", "AC", "BC", "ABC"

**💡 Key Insight:** For a string of length N, there are going to be 2^n subsets.

<img src="img/subset_include_exclude_tree.png" alt="Subset Generation — Include/Exclude Decision Tree for 'AB'" width="560"/>

**🔄 Recursive Tree for "ABC":**

**① The "exclude A" branch — everything reachable when the first character is dropped:**

```mermaid
flowchart TD
    A["subset('ABC', '', 0)"] --> B["subset('ABC', '', 1)<br/>(exclude A)"]
    B --> D["subset('ABC', '', 2)<br/>(exclude B)"]
    B --> E["subset('ABC', 'B', 2)<br/>(include B)"]
    D --> H["Print: ''"]
    E --> I["Print: 'B'"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B,D,E secondary
    class H,I success
```

**② The "include A" branch — the mirror image, with `'A'` already in the accumulator:**

```mermaid
flowchart TD
    A["subset('ABC', '', 0)"] --> C["subset('ABC', 'A', 1)<br/>(include A)"]
    C --> F["subset('ABC', 'A', 2)<br/>(exclude B)"]
    C --> G["subset('ABC', 'AB', 2)<br/>(include B)"]
    F --> J["Print: 'A'"]
    G --> K["Print: 'AB'"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class A primary
    class C,F,G secondary
    class J,K success
```

> Both halves hang off the same root `A`. Every level doubles the node count — one *include* child and one *exclude* child per character — which is exactly why the output has 2ⁿ subsets.

We can generate all subsets for length N string using subsets for length N-1 string. We can solve this problem either using Bitwise (link) or recursion.

**Algorithm:**
1. Base case: when the index reaches the string length, print the accumulated `current` subset.
2. Recurse without including the current character (exclude branch).
3. Recurse with the current character appended to `current` (include branch).

```java
public class Test {
    public static void main(String[] args) {
        subset("ABC", "", 0);
    }

    private static void subset(String string, String current, int i) {
        if (i == string.length()) {
            System.out.print(current + " ");
            return;
        }
        subset(string, current, i + 1);
        subset(string, current + string.charAt(i), i + 1);
    }
}
```

**⚡ Time Complexity:** O(n * 2^n)      
**💾 Space Complexity:** O(n)

The [iterative approach](02_Bit_Operations.md#generating-power-set-using-bitwise-operator) is more memory-efficient because it avoids the overhead associated with function calls and the additional stack space required for recursion. The iterative approach has time complexity is O(n * 2^n) and Space Complexity: as O(1).

---

<a id="12-josephus-problem"></a>
## 12. Josephus Problem ⚡

**🎯 Problem:** [1823 — Find the Winner of the Circular Game](https://leetcode.com/problems/find-the-winner-of-the-circular-game/) · **Related:** [GFG — Josephus Problem](https://www.geeksforgeeks.org/problems/josephus-problem/1)

The Josephus Problem is a classic theoretical problem in mathematics and computer science, named after Flavius Josephus, a Jewish historian. The problem can be defined as follows:

**📋 Problem Statement:**
- N people are standing in a circle, numbered from 1 to n.
- Starting from a given position, you count k people around the circle and remove the kth person.
- The counting begins again from the next person, and you keep going around the circle, removing every kth person.
- The process continues until only one person remains.
- The task is to determine the position of the last person remaining.

**📊 Example:**
- **I/P:** n=7, k=3  
  **O/P:** 4

**🔄 Step-by-step process:**
- Starting with: 1, 2, 3, 4, 5, 6, 7
- Remove the 3rd person (3): 1, 2, 4, 5, 6, 7
- Starting from the next person (4), remove the 3rd person (6): 1, 2, 4, 5, 7
- Starting from the next person (7), remove the 3rd person (2): 1, 4, 5, 7
- Starting from the next person (4), remove the 3rd person (7): 1, 4, 5
- Starting from the next person (1), remove the 3rd person (5): 1, 4
- Starting from the next person (1), remove the 3rd person (1): 4
- The final remaining person is at position 4.

**🔄 Recursive Formula Visualization:**

```mermaid
flowchart TD
    A["josephus(n, k)"] --> B{"n == 1?"}
    B -->|✅ Yes| C["Return 0<br/>(base case)"]
    B -->|❌️ No| D["josephus(n-1, k)"]
    D --> E["(result + k) % n"]
    E --> F["Return adjusted position"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff
    classDef warning   fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral   fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B warning
    class C,F success
    class D secondary
    class E neutral
```

```java
public class Test {
    public static void main(String[] args) {
        int n = 7;
        int k = 3;
        int result = josephus(n, k);
        // Adjust result for 1-based indexing
        System.out.println("The position of the " + 
                    "last person standing is: " + (result + 1));
    }

    private static int josephus(int n, int k) {
        // base case: only one person remains
        if (n == 1) {
            return 0;
        }
        // recursive case: find the position in smaller circle
        // and adjust the result
        return (josephus(n - 1, k) + k) % n;
    }
}
```

**⚡ Time:** O(n) — one recursive call per person · **💾 Space:** O(n) — recursion stack depth

### Variation: Josephus with Start Position

If the counting starts from a specific position `p` (0-based index) instead of index `0`, the formula changes slightly. The standard Josephus solution assumes we start counting from index `0`. If we shift the starting position to `p`, the survivor's position is simply shifted by `p`.

**Formula:** `(josephus(n, k) + p) % n`

**💻 Code Implementation:**

```java
public class Test {
    public static void main(String[] args) {
        int n = 7;
        int k = 3;
        int p = 2; // Start counting from index 2
        
        // standardResult gives the 0-based index of survivor if we started at 0
        int standardResult = josephus(n, k);
        
        // Adjust the result for the new start position p
        int resultWithP = (standardResult + p) % n;
        
        System.out.println("The position of the last person standing is: " + (resultWithP + 1));
    }

    private static int josephus(int n, int k) {
        if (n == 1) {
            return 0;
        }
        return (josephus(n - 1, k) + k) % n;
    }
}
```

---

<a id="13-print-all-permutations-of-a-string"></a>
## 13. Print All Permutations of a String 🔥🔥

**🎯 Problems:** [46 — Permutations](https://leetcode.com/problems/permutations/) (LC Medium) · [47 — Permutations II](https://leetcode.com/problems/permutations-ii/) (LC Medium) · [GFG — Permutations of a String](https://www.geeksforgeeks.org/problems/permutations-of-a-given-string2041/1)

### A. Problem Statement

Given an array `[1, 2, 3]`, generate all possible orderings (permutations):

```
[1,2,3]  [1,3,2]  [2,1,3]  [2,3,1]  [3,1,2]  [3,2,1]
```

For N distinct elements, there are **N!** permutations. For `[1,2,3]`: 3! = 6 permutations.

### B. Approach 1 — Swap-based (In-place, No Extra Space)

**Algorithm:**
1. At each recursion level, fix one element by swapping `arr[start]` with each `arr[i]` where `i >= start`.
2. Recurse on the subarray starting at `start + 1`.
3. After the recursive call, **swap back** to restore the original order (backtrack).
4. Base case: when `start == arr.length - 1`, all elements are fixed — add the current arrangement.

```java
import java.util.ArrayList;
import java.util.List;

public class Permutations {

    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        permute(nums, 0, result);
        return result;
    }

    private void permute(int[] nums, int start, List<List<Integer>> result) {
        if (start == nums.length - 1) {
            List<Integer> perm = new ArrayList<>();
            for (int n : nums) perm.add(n);
            result.add(perm);
            return;
        }
        for (int i = start; i < nums.length; i++) {
            swap(nums, start, i);
            permute(nums, start + 1, result);
            swap(nums, start, i);  // backtrack
        }
    }

    private void swap(int[] nums, int i, int j) {
        int tmp = nums[i];
        nums[i] = nums[j];
        nums[j] = tmp;
    }
}
```

### C. Recursion Tree for `[1, 2, 3]`

**① Level 1 — three choices for what sits at index 0 (each is one swap):**

```mermaid
flowchart TD
    R["[1,2,3]<br/>start=0"] --> A["fix 1<br/>start=1"]
    R --> B["fix 2<br/>start=1"]
    R --> C["fix 3 (swap 0↔2)<br/>start=1"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class R primary
    class A,B,C secondary
```

**② Level 2 — each fixed prefix expands into its own permutations of the remaining two elements:**

```mermaid
flowchart TD
    A["fix 1<br/>start=1"] --> A1["[1,2,3] ✓"]
    A --> A2["[1,3,2] ✓"]

    B["fix 2<br/>start=1"] --> B1["[2,1,3] ✓"]
    B --> B2["[2,3,1] ✓"]

    C["fix 3 (swap 0↔2)<br/>start=1"] --> C1["[3,...] ✓<br/>(2 more)"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A,B,C secondary
    class A1,A2,B1,B2,C1 success
```

> `A`, `B`, `C` are the same three nodes in both diagrams. 3 choices at level 1 × 2 at level 2 × 1 at level 3 = 3! = 6 leaves — the n! branching factor made visible.

### D. Complexity — Approach 1

| | Complexity | Notes |
|:---|:---:|:---|
| **Time** | O(n × n!) | n! permutations, O(n) to copy each into result |
| **Space** | O(n) | Recursion stack depth only — in-place swaps |

### E. Approach 2 — LC 47: Permutations II (with Duplicates)

**Problem:** Input may have duplicate values (e.g., `[1, 1, 2]`) — return only **unique** permutations.

**Technique:**
1. **Sort** the array so duplicates are adjacent.
2. Use a `boolean[] used` array to track which elements are currently in the path.
3. Skip `nums[i]` when `i > 0 && nums[i] == nums[i-1] && !used[i-1]` — this prunes duplicate branches at the same recursion level.

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class PermutationsII {

    public List<List<Integer>> permuteUnique(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, new boolean[nums.length], new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int[] nums, boolean[] used, List<Integer> current,
                           List<List<Integer>> result) {
        if (current.size() == nums.length) {
            result.add(new ArrayList<>(current));
            return;
        }
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            // skip duplicate: same value as previous, and previous is not used at this level
            if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;

            used[i] = true;
            current.add(nums[i]);
            backtrack(nums, used, current, result);
            current.remove(current.size() - 1);
            used[i] = false;
        }
    }
}
```

### F. Key Interview Tips

> **Swap-based vs visited[] — when to use which:**
>
> - **Swap-based (Approach 1)** is preferred when the input has no duplicates and in-place modification is acceptable — O(1) extra space beyond the recursion stack. It is the most common approach shown in interviews for distinct elements.
>
> - **`visited[]` / `used[]` (Approach 2)** is cleaner for LC-style "return a list" problems, and handles duplicates elegantly via the sort + prune pattern. Use this whenever the input may contain duplicates.
>
> - Both approaches share the same time complexity: **O(n × n!)**.
>
> - The duplicate-skip condition `nums[i] == nums[i-1] && !used[i-1]` is the most commonly forgotten piece — know it cold before interviews.

---

<a id="14-reverse-a-stack"></a>
## 14. Reverse a Stack 🔥

You are given a stack. You have to reverse the stack using recursion.

**🎯 Problem:** [GFG — Reverse a Stack](https://www.geeksforgeeks.org/problems/reverse-a-stack/1)

**🔄 Algorithm Flow:**

**① Descent, part 1 — pop the top and recurse on what's left:**

```mermaid
flowchart TD
    A["Stack: [10, 20, 30, 40]"] --> B["reverse(stack)"]
    B --> C["Pop: 40"]
    C --> D["reverse([10,20,30])"]
    D --> E["Pop: 30"]
    E --> F["reverse([10,20])"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef neutral   fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,D,F secondary
    class C,E neutral
```

**② Descent, part 2 — down to the empty-stack base case (each popped value is held in a stack frame):**

```mermaid
flowchart TD
    F["reverse([10,20])"] --> G["Pop: 20"]
    G --> H["reverse([10])"]
    H --> I["Pop: 10"]
    I --> J["reverse([])"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning   fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral   fill:#3B82F6,stroke:#3B82F6,color:#fff

    class H secondary
    class F secondary
    class J warning
    class G,I neutral
```

**③ Unwind — as each frame returns, its held value is pushed to the *bottom*, which reverses the order:**

```mermaid
flowchart TD
    J["reverse([])"] --> K["Insert 10 at bottom"]
    K --> L["Insert 20 at bottom"]
    L --> M["Insert 30 at bottom"]
    M --> N["Insert 40 at bottom"]
    N --> O["Result: [40, 30, 20, 10]"]

    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class J warning
    class K,L,M,N neutral
    class O success
```

> `F` joins ①→②, `J` joins ②→③. Nothing is reversed on the way *down* — the whole reversal happens in ③, because the value popped **last** (10) is inserted at the bottom **first**.

```java
import java.util.Stack;

public class Test {
    public static void main(String[] args) {
        Stack<Integer> stack = new Stack<>();
        stack.add(10);
        stack.add(20);
        stack.add(30);
        stack.add(40);
        reverse(stack);
        System.out.println(stack);
    }

    static void reverse(Stack<Integer> s) {
        if (s.isEmpty()) {
            return;
        }
        int temp = s.pop();
        reverse(s);
        insertAtBottom(s, temp);
    }

    private static void insertAtBottom(Stack<Integer> s, int x) {
        if (s.isEmpty()) {
            s.push(x);
            return;
        }
        int temp = s.pop();
        insertAtBottom(s, x);
        s.push(temp);
    }
}
```

**⚡ Time Complexity:** O(n²) — `reverse()` pops n elements; for each, `insertAtBottom()` scans up to n elements
**💾 Space Complexity:** O(n) — recursion stack depth of both `reverse` and `insertAtBottom` combined

---

<a id="15-sort-a-stack"></a>
## 15. Sort a Stack 🔥

Given a stack, the task is to sort it such that the top of the stack has the greatest element.

**🎯 Problem:** [GFG — Sort a Stack](https://www.geeksforgeeks.org/problems/sort-a-stack/1)

**📊 Example:** Stack: [10, 30, 40, 20] → Sorted: [40, 30, 20, 10] (top to bottom)

**Algorithm:**
1. Recursively pop all elements until the stack is empty.
2. On each return, use `insertInDescendingOrder` to place the popped element into its correct sorted position.
3. `insertInDescendingOrder` pops elements that are smaller than the current value, inserts the value, then pushes the popped elements back.

```java
import java.util.Stack;

public class Test {
    public static void main(String[] args) {
        Stack<Integer> stack = new Stack<>();
        stack.add(10);
        stack.add(30);
        stack.add(40);
        stack.add(20);
        sort(stack);
        System.out.println(stack);
    }

    public static Stack<Integer> sort(Stack<Integer> s) {
        if (s.isEmpty()) {
            return s;
        }
        int temp = s.pop();
        sort(s);
        insertInDescendingOrder(s, temp);
        return s;
    }

    private static void insertInDescendingOrder(Stack<Integer> s, int element) {
        if (s.isEmpty() || s.peek() >= element) {
            s.push(element);
        } else {
            int temp = s.pop();
            insertInDescendingOrder(s, element);
            s.push(temp);
        }
    }
}
```

**⚡ Time Complexity:** O(n²) — `sort()` pops n elements; for each, `insertInDescendingOrder()` scans up to n elements
**💾 Space Complexity:** O(n) — recursion stack depth proportional to stack size

---

<a id="16-count-good-numbers"></a>
## 16. Count Good Numbers ⚡

**🎯 Problem:** [1922 — Count Good Numbers](https://leetcode.com/problems/count-good-numbers/) | [Solution](https://www.youtube.com/watch?v=QaY7bg1AtnI)

**📊 Key Facts:**
- Total even numbers from 0 to 9 are [0, 2, 4, 6, 8] = 5
- Total prime numbers from 0 to 9 are [2, 3, 5, 7] = 4

**Algorithm:**
1. Even-indexed positions have 5 choices (even digits), odd-indexed positions have 4 choices (prime digits).
2. Compute `5^(even positions)` and `4^(odd positions)` using modular fast exponentiation.
3. Multiply the two results modulo 10^9+7.

```java
public class Test {
    private static long MOD = 1_000_000_007;

    public static void main(String[] args) {
        int n = 4;
        System.out.println(countGoodNumbers(n));
    }

    private static int countGoodNumbers(int n) {
        long even = (n + 1) / 2;
        long odd = n / 2;
        long first = power(5, even) % MOD; // [0, 2, 4, 6, 8] = 5
        long second = power(4, odd) % MOD; // [2, 3, 5, 7] = 4
        return (int) ((first * second) % MOD);
    }

    private static long power(long x, long n) {
        if (n == 0) {
            return 1;
        }
        long half = power(x, n / 2);
        return n % 2 == 0 ? (half * half) % MOD : (half * half * x) % MOD;
    }
}
```

**⚡ Time:** O(log n) — fast exponentiation halves the exponent each call · **💾 Space:** O(log n) — recursion depth

### Variation: LC 50 — Pow(x, n)

The `power()` helper above is the modular **integer** version. The standalone interview problem [50 — Pow(x, n)](https://leetcode.com/problems/powx-n/) asks for `x^n` where `x` is a `double` and `n` may be **negative** — the same binary-exponentiation skeleton, with two extra concerns: negative exponents and integer overflow when negating `n`.

**Algorithm:**
1. Recurse on `half = fastPow(x, n / 2)` and square it.
2. If `n` is odd, multiply one more `x`.
3. For negative `n`, raise `1 / x` to `-n` — widen `n` to `long` first, so negating `Integer.MIN_VALUE` does not overflow.

```java
public double myPow(double x, int n) {
    long exp = n;            // widen first — avoids overflow when n == Integer.MIN_VALUE
    if (exp < 0) {
        x = 1 / x;
        exp = -exp;
    }
    return fastPow(x, exp);
}

private double fastPow(double x, long n) {
    if (n == 0) {
        return 1.0;
    }
    double half = fastPow(x, n / 2);
    return n % 2 == 0 ? half * half : half * half * x;
}
```

> **⚡ Time:** O(log n) — the exponent halves on each call · **💾 Space:** O(log n) — recursion depth

---

<a id="17-generate-parentheses"></a>
## 17. Generate Parentheses 🔥🔥

**🎯 Problem:** [22 — Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | [Solution](https://www.youtube.com/watch?v=5X-c0ZzL9CI)

**🔄 Algorithm:**

1. Develop a recursive function with parameters (`String curr`, `int open`, `int closed`, `int total`, `List<String> ans`).
2. If the length of `curr` is equal to `2 * total`, then add `curr` to `ans` and return.
3. Check if `open < total`, add `'('` to `curr` and call this function with updated values of `curr` and `open` (`open + 1`).
4. Check if `closed < open`, add `')'` to `curr` and call this function with updated values of `curr` and `closed` (`closed + 1`).

<img src="img/generate_parentheses_flowchart.png" alt="Generate Parentheses — the checks in one call, and the output for n=2 and n=3" width="560"/>

**🔄 Recursive Tree for n=2:**

**① Root and the `'(('` branch — open budget spent first, then forced closes:**

```mermaid
flowchart TD
    A["solve('', 0, 0, 2)"] --> B["solve('(', 1, 0, 2)"]
    A --> C["closed >= open<br/>Skip"]
    B --> D["solve('((', 2, 0, 2)"]
    D --> F["solve('(()', 2, 1, 2)"]
    D --> G["closed >= open<br/>Skip"]
    F --> J["Add: '(())'"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff
    classDef danger    fill:#DC2626,stroke:#DC2626,color:#fff

    class A primary
    class B,D,F secondary
    class J success
    class C,G danger
```

**② The `'()'` branch — close early, then the second pair:**

```mermaid
flowchart TD
    B["solve('(', 1, 0, 2)"] --> E["solve('()', 1, 1, 2)"]
    E --> H["solve('()(', 2, 1, 2)"]
    E --> I["solve('())', 1, 2, 2)"]
    H --> K["Add: '()()'"]
    I --> L["closed >= open<br/>Skip"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff
    classDef danger    fill:#DC2626,stroke:#DC2626,color:#fff

    class B,E,H,I secondary
    class K success
    class L danger
```

> `B` is the shared node between the halves. Every red *Skip* is the same single pruning rule — never place `)` when `closed >= open` — and it is what keeps the tree at Catalan(n) valid leaves (2 for n=2) instead of 2²ⁿ raw strings.

```java
import java.util.ArrayList;
import java.util.List;

public class Test {

    public static void main(String[] args) {
        int n = 3;
        Test test = new Test();
        System.out.println(test.generateParenthesis(n));
    }

    public List<String> generateParenthesis(int n) {
        List<String> ans = new ArrayList<>();
        solve("", 0, 0, n, ans);
        return ans;
    }

    private void solve(String curr, int open, int closed, int total, List<String> ans) {
        if (curr.length() == 2 * total) {
            ans.add(curr);
            return;
        }
        if (open < total) {
            solve(curr + "(", open + 1, closed, total, ans);
        }
        if (closed < open) {
            solve(curr + ")", open, closed + 1, total, ans);
        }
    }
}
```

**⚡ Time:** O(4ⁿ / √n) — the count of valid sequences is the nth Catalan number, each of length 2n · **💾 Space:** O(n) — recursion depth and the length of `curr`

---

<a id="18-recursion-interview-patterns"></a>
## 18. Recursion Interview Patterns 🔥🔥

A consolidated cheat-sheet of the cross-cutting patterns used throughout this document — skim this right before an interview.

### A. The Universal Recursion Template

Every recursive solution has three parts. Name them **before** writing any code:

```java
returnType solve(params) {
    if (baseCase) return baseValue;          // 1. base case — stops the recursion
    returnType sub = solve(smallerParams);   // 2. recursive case — shrink the input
    return combine(current, sub);            // 3. combine — build answer from sub-result
}
```

**🎯 The 3 questions to ask:**

1. **Base case** — what is the smallest input I can answer without recursing?
2. **Recursive case** — how do I shrink the input *toward* that base case?
3. **Combine** — how do I build my answer from the sub-answer(s)?

### B. Two Recurring Shapes

| Shape | Idea | Branching | Examples |
|---|---|---|---|
| **Include / Exclude** | At each index, decide to take the element or skip it | 2 choices per index → 2ⁿ leaves | Generate Subsets (§11), Subset Sum |
| **Fix-a-Position** | At each slot, try every remaining element | n, then n−1, … → n! leaves | Permutations (§13) |

> Asked for **subsets / subsequences** → include-exclude.  
> Asked for **orderings / arrangements** → fix-a-position (swap or `used[]`).

### C. Where the Work Happens — Head vs Tail

The position of the recursive call relative to the work decides the output order:

| Pattern | Work happens | Effect |
|---|---|---|
| `process(); recurse();` | **before** the call (head) | top-down — e.g. print N→1 (§2) |
| `recurse(); process();` | **after** the call returns | bottom-up — e.g. print 1→N (§3) |

**Tail recursion** = the recursive call is the *last* statement, with nothing pending after it. Convert head → tail by passing an **accumulator** parameter (see §4). Note: the JVM does not perform tail-call optimization, so stack usage is still O(depth).

### D. Reading Complexity off the Recursion Tree

```
nodes  ≈  branching_factor ^ depth
Time   =  nodes × work_done_per_node
Space  =  depth of the tree   (max recursion-stack size)
```

| Problem | Branching | Depth | Time |
|---|:---:|:---:|:---:|
| Fibonacci (naive) | 2 | n | O(2ⁿ) |
| Generate Subsets | 2 | n | O(n·2ⁿ) |
| Permutations | n…1 | n | O(n·n!) |
| Tower of Hanoi | 2 | n | O(2ⁿ) |
| Fast Power | 1 | log n | O(log n) |

### E. Recursion → Iteration

| Recursion type | Convert with |
|---|---|
| Tail recursion | A plain loop + accumulator variable(s) |
| Linear, non-tail (one call) | A loop — e.g. iterative Fibonacci (§7) |
| Tree / multi-branch | An explicit `Deque` stack, or memoization → DP table |

### F. Common Bugs Checklist

- ❌️ **Missing or unreachable base case** → infinite recursion → `StackOverflowError`.
- ❌️ Recursive call that does not move *toward* the base case (input unchanged).
- ❌️ Forgetting to **backtrack** — un-swap or remove the last element — in subset/permutation code.
- ❌️ Using `start == end` instead of `start >= end` — silently breaks even-length inputs (see §8).
- ❌️ Rebuilding strings/arrays per call (`substring`, `+`) instead of passing indices — turns O(n) into O(n²).

---

<a id="19-quick-reference--all-practice-problems"></a>
## 19. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode**, **GeeksforGeeks**, and **Code360** problem referenced in this document, organized by topic with difficulty and relevance.

The table contains **22 problems** organized into **3 category sections** matching the document structure:

| Category | Problems | Topics Covered |
|:---|:---:|:---|
| 🟢 **Basic Recursion** | 8 | Factorial, Fibonacci, Palindrome, Digits |
| 🟡 **Classic Recursion** | 6 | Tower of Hanoi, Subsets, Josephus |
| 🔴 **Advanced Recursion** | 8 | Permutations, Reverse/Sort Stack, Count Good Numbers, Parentheses, Pow |

### 🟢 Basic Recursion

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [Factorial](https://www.geeksforgeeks.org/problems/factorial5739/1) | GFG | 🟢 Basic | [§6 Factorial](#6-factorial) | 🔵 Low — Basic warmup |
| 2 | [509 — Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) | LC | 🟢 Easy | [§7 Fibonacci Number](#7-fibonacci-number) | ⭐ High — Classic recursion/DP foundation |
| 3 | [1137 — N-th Tribonacci Number](https://leetcode.com/problems/n-th-tribonacci-number/) | LC | 🟢 Easy | [§7 Fibonacci Number](#7-fibonacci-number) | 🟡 Medium — Good Fibonacci extension |
| 4 | [125 — Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) | LC | 🟢 Easy | [§8 Palindrome Check](#8-palindrome-check) | ⭐ High — Frequently asked |
| 5 | [9 — Palindrome Number](https://leetcode.com/problems/palindrome-number/) | LC | 🟢 Easy | [§8 Palindrome Check](#8-palindrome-check) | 🟡 Medium — Common warmup |
| 6 | [Palindrome String](https://www.geeksforgeeks.org/problems/palindrome-string0817/1) | GFG | 🟢 Basic | [§8 Palindrome Check](#8-palindrome-check) | 🔵 Low — Basic practice |
| 7 | [Sum of Digits](https://www.geeksforgeeks.org/problems/sum-of-digits1742/1) | GFG | 🟢 Basic | [§9 Sum of Digits](#9-sum-of-digits-using-recursion) | 🔵 Low — Basic warmup |
| 8 | [258 — Add Digits](https://leetcode.com/problems/add-digits/) | LC | 🟢 Easy | [§9 Sum of Digits](#9-sum-of-digits-using-recursion) | 🟡 Medium — Digital root trick |

### 🟡 Classic Recursion

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 9 | [Tower of Hanoi](https://www.geeksforgeeks.org/problems/tower-of-hanoi-1587115621/1) | GFG | 🟡 Medium | [§10 Tower of Hanoi](#10-tower-of-hanoi) | ⭐ High — Must-know recursion classic |
| 10 | [78 — Subsets](https://leetcode.com/problems/subsets/) | LC | 🟡 Medium | [§11 Generate Subsets](#11-generate-subsets) | 🔥 Very High — Core backtracking pattern |
| 11 | [90 — Subsets II](https://leetcode.com/problems/subsets-ii/) | LC | 🟡 Medium | [§11 Generate Subsets](#11-generate-subsets) | ⭐ High — Duplicate handling skill |
| 12 | [Subsequences of String](https://www.geeksforgeeks.org/problems/subsequences-of-string/0) | GFG | 🟡 Medium | [§11 Generate Subsets](#11-generate-subsets) | 🟡 Medium — Good for practice |
| 13 | [1823 — Find the Winner of the Circular Game](https://leetcode.com/problems/find-the-winner-of-the-circular-game/) | LC | 🟡 Medium | [§12 Josephus Problem](#12-josephus-problem) | ⭐ High — Classic math + recursion |
| 14 | [Josephus Problem](https://www.geeksforgeeks.org/problems/josephus-problem/1) | GFG | 🟡 Medium | [§12 Josephus Problem](#12-josephus-problem) | ⭐ High — Famous recursive formula |

### 🔴 Advanced Recursion

| # | Problem | Platform | Difficulty | Section | Relevance | Revision |
|:---:|:---|:---:|:---:|:---|:---:|:---:|
| 15 | [46 — Permutations](https://leetcode.com/problems/permutations/) | LC | 🟡 Medium | [§13 Print All Permutations](#13-print-all-permutations-of-a-string) | 🔥 Very High — Must-know backtracking |  |
| 16 | [47 — Permutations II](https://leetcode.com/problems/permutations-ii/) | LC | 🟡 Medium | [§13 Print All Permutations](#13-print-all-permutations-of-a-string) | ⭐ High — Duplicate handling variant |  |
| 17 | [Permutations of a String](https://www.geeksforgeeks.org/problems/permutations-of-a-given-string2041/1) | GFG | 🟡 Medium | [§13 Print All Permutations](#13-print-all-permutations-of-a-string) | 🟡 Medium — GFG practice |  |
| 18 | [GFG — Reverse a Stack](https://www.geeksforgeeks.org/problems/reverse-a-stack/1) | GFG | 🟡 Medium | [§14 Reverse a Stack](#14-reverse-a-stack) | ⭐ High — Teaches insert-at-bottom pattern |  |
| 19 | [GFG — Sort a Stack](https://www.geeksforgeeks.org/problems/sort-a-stack/1) | GFG | 🟡 Medium | [§15 Sort a Stack](#15-sort-a-stack) | ⭐ High — Recursive thinking exercise |  |
| 20 | [1922 — Count Good Numbers](https://leetcode.com/problems/count-good-numbers/) | LC | 🟡 Medium | [§16 Count Good Numbers](#16-count-good-numbers) | ⭐ High — Modular exponentiation |  |
| 21 | [22 — Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | LC | 🟡 Medium | [§17 Generate Parentheses](#17-generate-parentheses) | 🔥 Very High — Top interview classic |  |
| 22 | [50 — Pow(x, n)](https://leetcode.com/problems/powx-n/) | LC | 🟡 Medium | [§16 Count Good Numbers](#16-count-good-numbers) | 🔥 Very High — Divide & conquer recursion |  |

> 🔗 **Maximize Cut Segments** — the "maximum pieces of length a/b/c from a rope" problem is a recursion → DP problem, now covered in **[Dynamic Programming §10 — Maximum Cuts in a Rod](19_Dynamic_Programming.md#10-maximum-cuts-in-a-rod-rod-cutting-problem)**, not in this file.

> 🔗 **Subset Sum family** — *Perfect Sum*, *Partition Equal Subset Sum (LC 416)*, *Target Sum (LC 494)*, and *Subset Sum (Code360 / GFG)* are recursion → DP problems covered in **[Dynamic Programming §11 — Subset Sum](19_Dynamic_Programming.md#11-subset-sum-problem--count-subsets-with-given-sum)**, not in this file.

---

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  :  8 problems  █████████░░░░░░░░░░░░░░░░  (36%)
🟡 Medium        : 14 problems  ████████████████░░░░░░░░░  (64%)
─────────────────────────────
📌 Total         : 22 unique problems
🔗 LeetCode      : 13 problems
🔗 GeeksforGeeks :  9 problems
```

> 💡 **Tip:** Most recursion problems are 🟡 Medium because they require understanding recursive thinking patterns. Start with **Fibonacci**, **Factorial**, and **Palindrome** to build intuition, then progress to **Subsets**, **Permutations**, and **Josephus**.

---

<a id="20-section-coverage-tracker"></a>