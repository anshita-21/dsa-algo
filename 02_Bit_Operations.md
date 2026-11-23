# 🔐 Bit Operations DSA

<a id="1-table-of-contents"></a>
## 1. Table of Contents 💤

---

<a id="java-pre-defined-methods-for-number-to-binary-conversion-and-vice-versa"></a>
## 2. Java Pre-defined Methods for Number to Binary Conversion and Vice-versa 💤

#### Decimal to Binary

```java
int decimal = 8;
String binaryString = Integer.toBinaryString(decimal);
System.out.println(binaryString); // Output: 1000
```

#### Binary to Decimal

```java
String binaryString = "1000";
int decimal = Integer.parseInt(binaryString, 2);
System.out.println(decimal); // Output: 8
```

---

<img src="img/bit_ops_truth_tables.png" alt="Bitwise AND / OR / XOR Truth Tables" width="680"/>

<a id="left--and-right--shift-operator"></a>
## 3. Left (<<) and Right (>>) Shift Operator 🔥🔥

---

### Left Shift (`<<`)

- **Operation:** Shifts the bits of a number to the left by a specified number of positions.
- **Effect:** Each left shift effectively multiplies the number by 2.

**📊 Example:**

```java
int a = 5; // Binary: 0000 0101
int result = a << 1; // Shifts bits to the left by 1 position, result: 0000 1010 (10)
```

**🎨 Visual Representation:**

```mermaid
flowchart LR
    A["5 = 0000 0101<br/>(Binary)"] --> B["<< 1"]
    B --> C["0000 1010 = 10<br/>(Bits moved LEFT)"]
    
    D["10 = 0000 1010<br/>(Binary)"] --> E[">> 1"]
    E --> F["0000 0101 = 5<br/>(Bits moved RIGHT)"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff

    class B secondary
    class E primary
```

---

### Right Shift (`>>`)

- **Operation:** Shifts the bits of a number to the right by a specified number of positions.
- **Effect:** Each right shift effectively divides the number by 2, and retains the sign bit (i.e., it keeps the number's positive or negative sign).

**📊 Example:**

```java
int a = 10; // Binary: 0000 1010
int result = a >> 1; // Shifts bits to the right by 1 position, result: 0000 0101 (5)
```

---

### Unsigned Right Shift (`>>>`)

- **Operation:** Shifts the bits of a number to the right by a specified number of positions, but fills the leftmost bits with zeros, regardless of the sign.

**📊 Example:**

```java
int a = -10; // Binary: 1111 0110 (in 8-bit representation)
int result = a >>> 1; // Shifts bits to the right by 1 position, result: 0111 1011 (Unsigned shift)
```

---

### Mnemonics to Remember

#### 🧠 Golden Memory Rule

**The arrows point in the direction the bits move:**
- `<<` → bits move **LEFT** (arrows point left)
- `>>` → bits move **RIGHT** (arrows point right)

#### 🔥 L-L, R-R Rule (Never Forget)

- **L**eft shift (`<<`) → **L**arger (multiplies by 2^k)
- **R**ight shift (`>>`) → **R**educed (divides by 2^k)

**Quick Recall Formula:**
```
<<  → LEFT → LARGER/BIGGER → MULTIPLY
>>  → RIGHT → REDUCED/SMALLER → DIVIDE
```

#### 🎨 Visual Understanding

- **Left Shift (`<<`)**: Bits move left, 0s come from the right, value increases 📈
- **Right Shift (`>>`)**: Bits move right, rightmost bits discarded, value decreases 📉
- **Unsigned Right Shift (`>>>`)**: Like right shift but fills leftmost bits with zeros (ignores sign)

---

### 💡 Quick Tips

- ✅ For **positive numbers:** `>>` and `>>>` give the same result.
- ⚠️ For **negative numbers:** `>>>` fills the leftmost bits with zeros, which might not be intuitive, so remember it as the "unsigned shift."
- 🚀 **DSA Usage:** Common in fast multiplication/division, binary search optimizations (`mid = (low + high) >> 1`), and bit manipulation problems.

---

<a id="check-if-the-kth-bit-is-set"></a>
## 4. Check If the kth bit is Set 🔥🔥

If N = 5, then convert it to binary form and check kth (from right side) digit is 1 or not. If it is 1 then it is set else not.

**📊 Examples:**
- **Input:** N = 5, k = 1  
  **Output:** ✅ Yes
- **Input:** N = 8, k = 2  
  **Output:** ❌️ No
- **Input:** N = 0, k = 3  
  **Output:** ❌️ No

#### Method 1: Left Shift

```java
public class Test {
    public static void main(String[] args) {
        int n = 5, k = 3;
        if ((n & (1 << (k - 1))) != 0) {
            System.out.println("yes");
        } else {
            System.out.println("no");
        }
    }
}
```

**📝 Explanation:**

First, n = 5 = "101"

```
1 << k-1 = 1 << 3-1 = 1 << 2 = 4 = "100"
   101
& 100 
=====
   100
```

**🎨 Visual Comparison of Both Methods:**

Both methods start from the same input (`n=5`, `k=3`) and reach the same verdict — they differ only in *which operand moves*.

**① Method 1 — shift the mask left, then AND:**

```mermaid
flowchart TD
    A["Input: n=5, k=3"] --> B{Method 1:<br/>Left Shift}
    B --> D["1 << k-1 = 1 << 2 = 4"]
    D --> E["n & 4 = 5 & 4"]
    E --> F["101 & 100 = 100"]
    F --> G["Result ≠ 0?<br/>YES → Bit is SET"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B secondary
    class G success
```

**② Method 2 — shift the number right, then AND with 1:**

```mermaid
flowchart TD
    A["Input: n=5, k=3"] --> C{Method 2:<br/>Right Shift}
    C --> H["n >> k-1 = 5 >> 2 = 1"]
    H --> I["1 & 1 = 1"]
    I --> J["Result = 1?<br/>YES → Bit is SET"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A,C primary
    class J success
```

> 🔑 **The trade-off:** Method 1 leaves `n` untouched and builds a mask, so it reads naturally when you need to test *several* bits of the same number. Method 2 normalizes the bit you care about down to position 0, so the final check is always the same `& 1` — which is why it's the form you see inside loops that walk every bit.

#### Method 2: Right Shift

```java
public class Test {
    public static void main(String[] args) {
        int n = 5, k = 3;
        if (((n >> (k - 1)) & 1) == 1) {
            System.out.println("yes");
        } else {
            System.out.println("no");
        }
    }
}
```

**📝 Explanation:**

n = "101"; n >> (k-1) = "101" >> 2 = "1"

---

<a id="count-set-bits-in-integer-hamming-weight"></a>
<a id="5-count-set-bits-in-integer-hamming-weight"></a>
## 5. Count set bits in Integer (Hamming weight) — LC 191 🔥🔥

Set bits means 1. Count the number of 1's in the binary representation of a given number.

**🎯 Problem:** [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/description/)

**📊 Examples:**
- N = 5; Number of set bits: 2
- N = 7; Number of set bits: 3

#### 🐌 Method 1: Naive Solution

Use a count variable, remove the last bit from a given number, and check whether it is a set bit. If it is then increase the count variable.

```java
public class Test {
    public static void main(String[] args) {
        int n = 13;
        int count = 0;
        while (n > 0) {
            if (n % 2 != 0) {
                count++;
            }
            n = n / 2;
        }
        System.out.println(count);
    }
}
```

Using bits it can be written as:

```java
if ((n & 1) == 1) {
    count++;
}
n >>= 1;
```

Or, simplified as:

```java
count += (n & 1);
n >>= 1;
```

**⚡ Time Complexity:** O(Total bits in N)

---

<img src="img/bit_ops_n_and_n_minus_1.png" alt="n & (n-1) — Unset Rightmost Set Bit visualization for n=12, 40, 8" width="700">

<a id="brian-kerningams-algorithm"></a>
### 🚀 Brian Kerningam's Algorithm

Brian Kernighan's Algorithm is a clever method used to count the number of set bits (1s) in the binary representation of an integer. The algorithm works by iteratively turning off the rightmost set bit of the number until the number becomes zero.

**⚡ Time Complexity:** O(set bit count)

```java
int n = 40;
int count = 0;
while (n > 0) {
    n = (n & (n - 1));
    count++;
}
```

**🔄 Algorithm Flow:**

```mermaid
flowchart TD
    A["n = 40 = 101000<br/>count = 0"] --> B["n & n-1"]
    B --> C["40 & 39 = 32<br/>count = 1"]
    C --> D["n = 32 = 100000"]
    D --> E["n & n-1"]
    E --> F["32 & 31 = 0<br/>count = 2"]
    F --> G["n = 0<br/>STOP"]
    G --> H["Result: 2 set bits"]

    classDef warning   fill:#D97706,stroke:#D97706,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class A warning
    class C secondary
    class F secondary
    class H success
```

**📊 Example for N = 40:**

```
n = 40 = 101000
n-1 = 39 = 100111
===============
100000 => n = 32 (after n & (n-1))

n = 32 = 100000
n-1 = 31 = 011111
===============
000000 => 0 (after n & (n-1))
```

<img src="img/bit_ops_brian_kernighan_trace.png" alt="Brian Kernighan's Algorithm — bit-level trace for n=40" width="620"/>

---

<a id="lookup-table-method-for-32-bit-numbers"></a>
### Lookup Table Method for 32-bit Numbers

**⚡ Time Complexity:** θ(1), however, it requires some pre-processing. The Lookup table method is an efficient way to count the number of set bits (1s) in a 32-bit integer. This method uses a precomputed table to quickly determine the number of set bits in smaller chunks of the integer.

Brian Kernighan's Algorithm is super efficient for counting bits in a single number due to its simplicity and O(number of set bits) complexity. The dynamic programming approach is indeed great for counting bits from 1 to N because it leverages previously computed results for efficiency. The **Lookup Table Method** can be handy for quick lookups but **doesn't necessarily offer a significant advantage** over these other techniques in most scenarios.

---

### Lookup Table Method for 32-bit Numbers

**🔄 Algorithm Steps:**

1. Create a table of size 256, and fill it in such a way that `table[i]` represents the set bits in number `i`.
2. Convert 32 bits into 4 chunks of 8 bits:
   - `n & 0xFF` (first 8 bits)
   - `(n >> 8) & 0xFF` (next 8 bits)
   - `(n >> 16) & 0xFF` (next 8 bits)
   - `(n >> 24) & 0xFF` (last 8 bits)
3. Use the lookup table to get the number of set bits for each 8-bit chunk.
4. Sum these values to get the total number of set bits in the 32-bit integer.

```java
public class Test {
    private static int[] table = new int[256];
    static {
        for (int i = 0; i < table.length; i++) {
            // set bits in i = last bit + set bits in (i / 2)
            table[i] = (i & 1) + table[i / 2];
        }
    }

    public static void main(String[] args) {
        int n = 40;
        int count = table[n & 0xFF];
        n = n >> 8;
        count += table[n & 0xFF];
        n = n >> 8;
        count += table[n & 0xFF];
        n = n >> 8;
        count += table[n & 0xFF];
        System.out.println(count);
    }
}
```

In short, it can be written as:

```java
int n = 40;
int count = table[n & 0xFF] + 
        table[n >> 8 & 0xFF] + 
        table[n >> 16 & 0xFF] + 
        table[n >> 24 & 0xFF];
System.out.println(count);
```

The notation 0xFF represents a hexadecimal (base 16) number. In hexadecimal, the digits range from 0 to 9 and A to F, where A stands for 10, B for 11, C for 12, D for 13, E for 14, and F for 15.

✔️ 0xFF = 255 (decimal) 
```text
0xFF = (15 × 16¹) + (15 × 16⁰)
     = (15 × 16) + (15 × 1)
     = 240 + 15
     = 255
```

<details><summary>Explain: <code>table[i] = (i & 1) + table[i / 2]</code></summary>

* `i & 1` → gives the **last bit** of `i` (0 if even, 1 if odd)
* `i / 2` → removes the last bit (right shift by 1)

So:

```
set bits in i = last bit + set bits in (i / 2)
```

**Example (i = 5 → 101):**

* `5 & 1 = 1`
* `5 / 2 = 2 → 10`
* `table[5] = 1 + table[2] = 1 + 1 = 2`

✔️ This builds the lookup table using previously computed values.

---

</details>

---

<a id="count-set-bit-in-numbers-1-to-n"></a>
## 6. Count Set Bit in Numbers 1 to N 🔥🔥

Given a non-negative integer N, write a function to count the number of set bits (1s) in the binary representation of all numbers from 1 to N. The function should return an array where each element i represents the number of set bits in the binary representation of the integer i.

**📊 Example:**
- **Input:** N = 5  
  **Output:** [0, 1, 1, 2, 1, 2]

**📝 Explanation:**
- 0 in binary is 0 → 0 set bits
- 1 in binary is 1 → 1 set bit
- 2 in binary is 10 → 1 set bit
- 3 in binary is 11 → 2 set bits
- 4 in binary is 100 → 1 set bit
- 5 in binary is 101 → 2 set bits

💡 We can use dynamic programming with Bit Manipulation. See more here: [Solution - Youtube - Counting Bits - Dynamic Programming - Leetcode 338](https://www.youtube.com/watch?v=RyBM56RIWrM)

**Algorithm:**
1. Create a DP array `dp` of size n+1 where `dp[i]` stores the set-bit count of i.
2. Track the most recent power of 2 as `offset`; double it whenever `i` reaches `offset * 2`.
3. For each i, `dp[i] = 1 + dp[i - offset]` -- the extra 1 accounts for the leading bit contributed by `offset`.

```java
import java.util.Arrays;

public class Test {
    public static int[] countBits(int n) {
        int[] dp = new int[n + 1];
        int offset = 1;
        for (int i = 1; i <= n; i++) {
            if (offset * 2 == i) {
                offset = i;
            }
            dp[i] = 1 + dp[i - offset];
        }
        return dp;
    }

    public static void main(String[] args) {
        System.out.println(Arrays.toString(countBits(2)));
    }
}
```

**⚡ Time Complexity:** O(n)      
**💾 Space Complexity:** O(n)

---

<a id="power-of-two"></a>
## 7. Power of Two 🔥🔥

Check whether the number is a power of 2 or not.

**🎯 Problem:** [Power of Two](https://leetcode.com/problems/power-of-two/description/)

**📊 Examples:**
- N = 4; ✅ Yes
- N = 6; ❌️ No
- N = -8; ❌️ No

💡 Unset the only set bits and if the result becomes zero then the number is a power of 2. Negative numbers can not be the power of 2.

**Algorithm:**
1. Return false for any n <= 0 (negatives and zero cannot be powers of 2).
2. Compute `n & (n - 1)` which clears the lowest set bit of n.
3. If the result is 0, n had exactly one set bit and is a power of 2.

```java
private static boolean isPowerOfTwo(int n) {
   if (n <= 0) {
       return false;
   }
   return (n & (n - 1)) == 0;
}
```

**🔄 Algorithm Flow:**

**① The decision flow — two checks, and the `n <= 0` guard is the one candidates forget:**

```mermaid
flowchart TD
    A["Input: n"] --> B{"n <= 0?"}
    B -->|Yes| C["Return false"]
    B -->|No| D["n & n-1"]
    D --> E{"Result == 0?"}
    E -->|Yes| F["Power of 2<br/>✓"]
    E -->|No| G["Not Power of 2<br/>✗"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger  fill:#DC2626,stroke:#DC2626,color:#fff

    class B,E primary
    class F success
    class G danger
```

**② Why `n & (n-1)` works — traced on n = 8:**

```mermaid
flowchart TD
    H["Example: n=8"] --> I["8 = 1000"]
    I --> J["7 = 0111"]
    J --> K["1000 & 0111 = 0"]
    K --> F["Power of 2<br/>✓"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class H,I,J,K secondary
    class F success
```

> Subtracting 1 flips the single set bit off and turns every bit below it on — so a power of 2 and its predecessor share **no** set bits, and the AND is 0. Any other number keeps at least one higher set bit and the AND is non-zero.

It can also be written as: `return (n > 0) && (n & (n - 1)) == 0;`

**📊 Example:** n = 8 => 1000  
n - 1 = 7 => 111  
1000 & 111 = 0

<img src="img/bit_ops_power_of_two_pattern.png" alt="Power of Two — Binary Pattern for numbers 1–8" width="620"/>

---

<a id="find-the-only-odd-occurring-numbers"></a>
<a id="8-find-the-only-odd-occurring-numbers"></a>
## 8. Find the Only odd-occurring Numbers — LC 136 🔥🔥

We have an array. In an array, there is only one element that occurred the odd number of times, remaining other occurred an even number of times. Find that odd occurring number.

**🎯 Problem:** [Single Number](https://leetcode.com/problems/single-number/description/)

**📊 Example:**
- **Input:** Array = {4, 3, 4, 4, 4, 5, 5}  
  **Output:** 3

💡 If we do XOR of a number with itself then it returns 0.  
n = 5; n ^ n = 0;

**📌 XOR Rule:** If both bits are the same → result is 0, if different → result is 1.
- 0 ^ 0 = 0 (same)
- 1 ^ 1 = 0 (same)
- 0 ^ 1 = 1 (different)
- 1 ^ 0 = 1 (different)

**🔢 Binary Operation Example:**
```
Let's XOR 5 (binary: 101) with 3 (binary: 011):

  5 = 1 0 1  (binary)
^ 3 = 0 1 1  (binary)
-----------
  6 = 1 1 0  (binary)

Step-by-step:
  1 ^ 0 = 1  (first bit)
  0 ^ 1 = 1  (second bit)
  1 ^ 1 = 0  (third bit)

Result: 110 (binary) = 6 (decimal)
```

<img src="img/bit_ops_xor_cancellation.png" alt="XOR Cancellation — running XOR trace and pair regrouping for {4,3,4,4,4,5,5}" width="700">

💡 Hence the idea is to iterate the array, XOR each element. Elements that occur even number of times will get canceled (0) with each other.

**Algorithm:**
1. Initialize a variable `oddOcc` to 0.
2. XOR every element in the array with `oddOcc` -- pairs of identical values cancel to 0.
3. The remaining value in `oddOcc` is the single odd-occurring number.

**🎨 Visual Representation:**

```mermaid
flowchart LR
    A["Array:<br/>{4,3,4,4,4,5,5}"] --> B["XOR all elements"]
    B --> C["4^3^4^4^4^5^5"]
    C --> D["Pairs cancel:<br/>4^4=0, 4^4=0, 5^5=0"]
    D --> E["Remaining: 3"]
    E --> F["Result: 3<br/>(odd occurring)"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning   fill:#D97706,stroke:#D97706,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class B secondary
    class D warning
    class F success
```

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 4, 3, 4, 4, 4, 5, 5 };
        int oddOcc = 0;
        for (int n : arr) {
            oddOcc ^= n;
        }
        System.out.println(oddOcc);
    }
}
```

---

<a id="find-missing-number-in-array-1-to-n1"></a>
<a id="9-find-missing-number-in-array-1-to-n1"></a>
## 9. Find Missing Number in Array [1 to n+1] — LC 268 🔥🔥

Given an array of N number that has values in the range [1 .. n]. Every number appears exactly once. Hence one number is missing. Find the missing number.

**🎯 Problem:** [Missing Number](https://leetcode.com/problems/missing-number/description/) 🔥🔥

**📊 Examples:**
- **Input:** Array = {1, 4, 3}  
  **Output:** Missing number: 2
- **Input:** Array = {1, 5, 3, 2}  
  **Output:** Missing number: 4

💡 To solve this, use another array from 1 to n, and XOR these array elements with the given array. Since the existing number will appear two times they will get canceled with each other whereas the missing number will remain as it is. Instead of creating a new array, we can also directly XOR the "i" of the for loop.

---

#### Method 1: Using XOR

**Algorithm:**
1. XOR all elements of the given array into `xor1`.
2. XOR all integers from 1 to n+1 into `xor2`.
3. `xor1 ^ xor2` cancels every number that appears in both, leaving only the missing number.

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 1, 4, 3 };

        int xor1 = 0;
        int xor2 = 0;

        for (int n : arr) {
            xor1 ^= n;
        }

        // 1 to n+1 (both inclusive)
        for (int i = 1; i <= arr.length + 1; i++) {
            xor2 ^= i;
        }

        System.out.println(xor1 ^ xor2);
    }
}
```

**⚡ Time Complexity:** O(n)      
**💾 Space Complexity:** O(1)

---

#### ➕ Method 2: Using Sum

💡 We can solve it in another way by calculating the sum of natural numbers till n = n × (n+1) / 2.

**Algorithm:**
1. Compute the expected sum of 1 to n+1 using the formula `(n+1)(n+2)/2`.
2. Compute the actual sum of the array elements.
3. The difference (expected - actual) is the missing number.

```java
int[] arr = { 1, 4, 3 };
int expectedSum = (arr.length + 1) * (arr.length + 2) / 2;

// sum of all array elements
int actualSum = Arrays.stream(arr).sum();
System.out.println(expectedSum - actualSum);
```

**⚡ Time Complexity:** O(n)      
**💾 Space Complexity:** O(1)

---

<a id="find-two-odd-appearing-numbers"></a>
## 10. Find Two Odd Appearing Numbers 🔥

In a given array there are two numbers which appear odd number of times, and all other elements appear even number of times. Find the numbers which appear odd number of times.

**🎯 Problem:** [Single Number III](https://leetcode.com/problems/single-number-iii/)

**📊 Examples:**
- **Input:** Array = {3, 4, 3, 4, 5, 4, 4, 6, 7, 7}  
  **Output:** 5, 6
- **Input:** Array = {20, 15, 20, 17, 15, 15}  
  **Output:** 15, 17
- **Input:** Array = {3, 4, 3, 4, 8, 4, 4, 32, 7, 7}  
  **Output:** 8, 32

**🔄 Algorithm Steps:**
1. **XOR All Numbers:** Find the XOR of all elements. This will give the XOR of the two numbers appearing an odd number of times (since all others cancel out).
2. **Find Rightmost Set Bit:** Identify the rightmost set bit in the resultant XOR. This bit differs in the two numbers.
3. **Segregate Numbers:** Partition the array into two groups based on whether the rightmost set bit is set or not.
4. **XOR Each Group:** XOR all numbers within each group to find the two odd-occurring numbers.

**🔄 Algorithm Flow:**

**① Steps 1–2 — collapse the array to the XOR of just the two odd numbers, then isolate a bit where they differ:**

```mermaid
flowchart TD
    A["Array with 2 odd-occurring numbers"] --> B["Step 1:<br/>XOR all numbers"]
    B --> C["Result: XOR of two odd numbers"]
    C --> D["Step 2:<br/>Find rightmost set bit"]
    D --> E["sn = xor & -xor"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning   fill:#D97706,stroke:#D97706,color:#fff

    class B,C secondary
    class D,E warning
```

**② Steps 3–4 — that one bit partitions the array, and each half reduces to a single answer:**

```mermaid
flowchart TD
    E["sn = xor & -xor"] --> F["Step 3:<br/>Segregate into 2 groups"]
    F --> G["Group 1:<br/>Bit set at position"]
    F --> H["Group 2:<br/>Bit not set"]
    G --> I["Step 4:<br/>XOR Group 1"]
    H --> J["Step 4:<br/>XOR Group 2"]
    I --> K["Result 1"]
    J --> L["Result 2"]

    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class E warning
    class F primary
    class G,H primary
    class I,J success
    class K,L success
```

> `E` is the hand-off between the halves. The reason ② works: the two odd numbers land in *different* groups (they differ at `sn`), while every even-occurring number puts both of its copies in the *same* group and cancels itself out.

<img src="img/bit_ops_two_odd_numbers_partition.png" alt="Single Number III — rightmost bit partitioning walkthrough for {3,4,3,4,5,4,4,6,7,7}" width="700">

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 3, 4, 3, 4, 5, 4, 4, 6, 7, 7 };
        int[] arr1 = { 20, 15, 20, 17, 15, 15 };
        int[] arr2 = { 3, 4, 3, 4, 8, 4, 4, 32, 7, 7 };
        System.out.println(Arrays.toString(findMissingNumbers(arr)));
    }

    private static int[] findMissingNumbers(int[] arr) {
        int xor = 0, res1 = 0, res2 = 0;
        for (int k : arr) {
            xor ^= k;
        }
        int sn = xor & -xor;
        for (int k : arr) {
            if ((sn & k) != 0) {
                res1 ^= k;
            } else {
                res2 ^= k;
            }
        }
        return new int[] { res1, res2 };
    }
}
```

**💡 Different ways of finding the rightmost set bit:**

```java
int sn = xor & -xor;
int sn = xor & ~(xor - 1);
int sn = Integer.lowestOneBit(xor);
```

For detailed, see:-
<details>
<summary><strong>🔍 Why Rightmost Bit?</strong></summary>

### Why We Find the Rightmost Set Bit and Use It to Create Two Groups

**What "Rightmost Set Bit" Means:**

The **rightmost set bit** is the lowest (least significant) bit position that is `1` in a number's binary representation.

**Example:**
- If `xor = 12` (binary: `1100`), the rightmost set bit is at position 2 (the third bit from right, 0-indexed), which represents the value `4` (binary: `0100`).
- The expression `xor & -xor` isolates this bit.

**Why We Find It:**

After XORing all numbers, `xor` contains the XOR of the two odd-occurring numbers. If the two numbers are `a` and `b`, then `xor = a ^ b`.

- If a bit is `1` in `xor`, it means `a` and `b` differ at that bit position.
- The rightmost set bit is a convenient position where they differ.

**Why We Create Two Groups:**

We use this bit to partition the array into two groups:

1. **Group 1:** Numbers with that bit set (bit = 1)
2. **Group 2:** Numbers with that bit not set (bit = 0)

This ensures:
- `a` and `b` end up in **different groups** (they differ at this bit).
- All other numbers appear in pairs, so they cancel out when XORed within each group.

**Example:**
```
Array: {3, 4, 3, 4, 5, 4, 4, 6, 7, 7}
- XOR all: 5 ^ 6 = 3 (binary: 011)
- Rightmost set bit: 3 & -3 = 1 (binary: 001)
- Group 1 (bit set): 3, 3, 5, 7, 7 → XOR = 5
- Group 2 (bit not set): 4, 4, 4, 4, 6 → XOR = 6
```

Result: `5` and `6`.

The rightmost set bit is a simple way to find a differing bit and split the numbers so each group isolates one of the two odd-occurring numbers.

---

</details>

<details>
<summary><strong>🔧 How Does `xor & -xor` Give the Rightmost Bit?</strong></summary>

This trick relies on **two's complement representation**. To get `-xor`, we invert all bits and add 1.

**Example:** `xor = 12` (binary: `1100`)

```
xor  = 1100
-xor = 0100  (invert: 0011, add 1: 0100)
      ----
      0100  ← Only the rightmost set bit remains!
```

**Why it works:**
- Bits to the **right** of the rightmost set bit are `0` in `xor`, so they stay `0` after inversion + 1
- The **rightmost set bit** becomes `1` in `-xor` (due to the +1 carry)
- Bits to the **left** are inverted in `-xor`, so they become `0` when ANDed with `xor`

Result: Only the rightmost set bit survives the AND operation.

---

</details>
<br>
To demonstrate we can add the following:

```java
private static int[] findMissingNumbers(int[] arr) {
    int xor = 0, res1 = 0, res2 = 0;

    // Calculate XOR of all elements in the array
    for (int n : arr) {
        xor ^= n;
    }

    List<Integer> group1 = new ArrayList<>();
    List<Integer> group2 = new ArrayList<>();

    // Find rightmost set bit in xor
    int sn = xor & ~(xor - 1);
    System.out.println("Rightmost digit: " + sn);

    // Divide elements into two groups based on the rightmost set bit
    for (int k : arr) {
        if ((k & sn) != 0) {
            res1 ^= k;
            group1.add(k);
        } else {
            group2.add(k);
            res2 ^= k;
        }
    }

    // Print groups for debugging
    System.out.println("Group1: " + group1);
    System.out.println("Group2: " + group2);

    // Return the two numbers that appear odd number of times
    return new int[]{res1, res2};
}
```

**📝 How it works:**

**📊 Example 1:** {3, 4, 3, 4, 5, 4, 4, 6, 7, 7}
- XOR all numbers, and at the end XOR = 5 ^ 6 = 3
- Find the Rightmost Set Bit of 3 (binary: 0011). sn = xor & ~(xor – 1) = 3 & ~(2) = 3 & 1 = 1
- **Segregate Numbers:**
  - Use the rightmost set bit to partition the array into two groups.
  - Group 1 (where the rightmost bit is set): 3, 3, 5, 7, 7 (bits: 0011, 0011, 0101, 0111, 0111).
  - Group 2 (where the rightmost bit is not set): 4, 4, 4, 4, 6 (bits: 0100, 0100, 0100, 0100, 0110).
- **XOR Each Group:**
  - Calculate XOR for each group.
  - Group 1: 3 ^ 3 ^ 5 ^ 7 ^ 7 = 5 (because pairs cancel out).
  - Group 2: 4 ^ 4 ^ 4 ^ 4 ^ 6 = 6 (because pairs cancel out).
  - The two numbers appearing an odd number of times are 5 and 6.

**📊 Example 2:** {2, 4, 2, 6, 6, 8, 8, 8, 8, 8}
- XOR = 2 ^ 4 ^ 2 ^ 6 ^ 6 ^ 8 ^ 8 ^ 8 ^ 8 ^ 8 = 4
- Rightmost set bit = sn = xor & ~(xor – 1) = 4 & ~(3) = 4 & 4 = 4
- Group 1 (where the rightmost bit is set): {4}
- Group 2 (where the rightmost bit is not set): {2, 2, 6, 6, 8, 8, 8, 8, 8}
- Group 1: 4 ^ 4 = 4.
- Group 2: 2 ^ 2 ^ 6 ^ 6 ^ 8 ^ 8 ^ 8 ^ 8 ^ 8 = 8.

---

<a id="generating-power-set-using-bitwise-operator"></a>
## 11. Generating Power set using Bitwise operator 🔥

Given a string that represents a character set, generate all subsets of the given string. **🎯 Problem:** [78](https://leetcode.com/problems/subsets/)

**📊 I/P:** s = "abc"  
**📊 O/P:** "", "a", "b", "c", "ab", "ac", "bc", "abc"

**📊 I/P:** s = "ab"  
**📊 O/P:** "", "a", "b", "ab"

In general, if the string contains n characters then total subsets = 2^n.

**Algorithm:**
1. Calculate `powSize = 2^n` (total number of subsets).
2. For each counter from 0 to powSize-1, treat its binary representation as a bitmask.
3. For each bit position j (0 to n-1), if the jth bit of the counter is set, include `str.charAt(j)` in the current subset.
4. Print each generated subset.

**🎨 Binary Counter to Subset Mapping:**

**① The outer loop — each of the 2ⁿ counter values *is* one subset:**

```mermaid
flowchart TD
    A["String: 'abc'<br/>n = 3, subsets = 2³ = 8"] --> B["Counter: 0 to 7"]
    B --> C["For each counter:<br/>Check bits 0 to n-1"]
    C --> D["Counter = 0 (000)<br/>→ Subset: ''"]
    C --> E["Counter = 1 (001)<br/>→ Subset: 'a'"]
    C --> F["Counter = 3 (011)<br/>→ Subset: 'ab'"]
    C --> G["Counter = 7 (111)<br/>→ Subset: 'abc'"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning   fill:#D97706,stroke:#D97706,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class B secondary
    class C warning
    class D,E,F,G success
```

**② The inner loop — one bit test per character decides membership:**

```mermaid
flowchart TD
    H["Bit Check:<br/>counter & 1<<j"] --> I{"Bit j set?"}
    I -->|Yes| J["Include str.charAt(j)"]
    I -->|No| K["Skip str.charAt(j)"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff
    classDef warning   fill:#D97706,stroke:#D97706,color:#fff

    class H secondary
    class I primary
    class J success
    class K warning
```

> ② runs n times inside every iteration of ① — hence the O(2ⁿ · n) total. The mapping is the whole trick: bit *j* of the counter answers "is character *j* in this subset?".

| Count (Decimal) | Counter (Binary) | Subset |
|---|---|---|
| 0 | 000 | |
| 1 | 001 | a |
| 2 | 010 | b |
| 3 | 011 | a, b |
| 4 | 100 | c |
| 5 | 101 | a, c |
| 6 | 110 | b, c |
| 7 | 111 | a, b, c |

<img src="img/bit_ops_powerset_bitmask.png" alt="Power Set via Bitmask — string 'abc' counter-to-subset mapping" width="580"/>

```java
public class Test {
    public static void main(String[] args) {
        String str = "ab";
        int powSize = (int) Math.pow(2, str.length());
        for (int counter = 0; counter < powSize; counter++) {
            for (int j = 0; j < str.length(); j++) {
                if ((counter & (1 << j)) != 0) {
                    System.out.print(str.charAt(j));
                }
            }
            System.out.println();
        }
    }
}
```

- 💡 Counter & (1 << j) checks whether the jth bit is set (1) or not.
- ⚡ Time Complexity:** O(n * 2^n). ⚠️ **It is not the most efficient approach.**

<details>
<summary><strong>🧠 Memory Tip: Why Left Shift (`1 << j`) Instead of Right Shift?</strong></summary>

**Why Left Shift (`1 << j`) Instead of Right Shift:**

1. **We're Creating a Mask, Not Shifting the Counter:**
   - `1 << j` creates a **mask** with only the jth bit set: `1, 2, 4, 8, 16...`
   - `counter >> j` would shift the counter, which is NOT what we need here.

2. **Visual Pattern:**
   ```
   j=0: 1 << 0 = 1   (binary: 0001) ← Check bit 0 (rightmost)
   j=1: 1 << 1 = 2   (binary: 0010) ← Check bit 1
   j=2: 1 << 2 = 4   (binary: 0100) ← Check bit 2
   j=3: 1 << 3 = 8   (binary: 1000) ← Check bit 3
   ```
   The `1` moves **left** as `j` increases, matching the bit position we want to check.

3. **Mnemonic: "Left Shift to Lift the Bit"**
   - **Left shift** "lifts" the `1` to the jth position from the right
   - Then we AND with the counter to check if that bit is set

4. **Why NOT Right Shift:**
   - `counter >> j` would move bits in the counter itself, not create a mask
   - We need a **mask** to test a specific position, not shift the number

**Quick Check:**
- ✅ **Creating a mask** to test a bit → Use `1 << j` (left shift)
- ✅ **Extracting bits** from a number → Use `counter >> j` (right shift)

In this case, we're **testing bits**, so we use **left shift** to create the mask!

---

</details>
<details>
<summary><strong>📊 Example Flow for String "ab" (length = 2, powSize = 4)</strong></summary>

| Counter | Binary | j=0 (bit 0) | j=1 (bit 1) | Subset Generated |
|---|---|---|---|---|
| 0 | 00 | `0 & 1 = 0` → Skip | `0 & 2 = 0` → Skip | "" |
| 1 | 01 | `1 & 1 = 1` → Print 'a' | `1 & 2 = 0` → Skip | "a" |
| 2 | 10 | `2 & 1 = 0` → Skip | `2 & 2 = 2` → Print 'b' | "b" |
| 3 | 11 | `3 & 1 = 1` → Print 'a' | `3 & 2 = 2` → Print 'b' | "ab" |

**🔍 Step-by-Step Execution:**

**Counter = 0 (binary: 00):**
- j=0: `counter & (1 << 0)` = `0 & 1` = `0` → Skip 'a'
- j=1: `counter & (1 << 1)` = `0 & 2` = `0` → Skip 'b'
- Output: "" (empty subset)

**Counter = 1 (binary: 01):**
- j=0: `counter & (1 << 0)` = `1 & 1` = `1` → Print 'a'
- j=1: `counter & (1 << 1)` = `1 & 2` = `0` → Skip 'b'
- Output: "a"

**Counter = 2 (binary: 10):**
- j=0: `counter & (1 << 0)` = `2 & 1` = `0` → Skip 'a'
- j=1: `counter & (1 << 1)` = `2 & 2` = `2` → Print 'b'
- Output: "b"

**Counter = 3 (binary: 11):**
- j=0: `counter & (1 << 0)` = `3 & 1` = `1` → Print 'a'
- j=1: `counter & (1 << 1)` = `3 & 2` = `2` → Print 'b'
- Output: "ab"

---

</details>

---

<a id="sparse-number"></a>
## 12. Sparse Number 💤

A number is said to be a sparse number if no two or more consecutive bits are set in the binary representation. Write a program to check whether the given number is sparse or not.

💡 To achieve the desired time complexity of O(1) and auxiliary space of O(1), we can use a bitwise operation to check if a number is sparse.

**Algorithm:**
1. Right-shift n by 1 to align each bit with its left neighbor.
2. AND the shifted value with the original n.
3. If the result is 0, no two adjacent bits are both 1 -- the number is sparse.

```java
public class Test {
    public static void main(String[] args) {
        int number = 5; // Example number
        if (isSparse(number)) {
            System.out.println(number + " is a sparse number.");
        } else {
            System.out.println(number + " is not a sparse number.");
        }
    }

    private static boolean isSparse(int n) {
        // Right shift the number by one and then AND with the original number
        // If the result is 0, then it is sparse, otherwise not sparse
        return (n & (n >> 1)) == 0;
    }
}
```

**⚡ Time Complexity:** O(1)  
**💾 Space Complexity:** O(1)

**🔄 Algorithm Flow:**

**① The algorithm — shift, AND, test against zero:**

```mermaid
flowchart TD
    A["Input: n"] --> B["n >> 1<br/>(Right shift by 1)"]
    B --> C["n & n>>1<br/>(AND operation)"]
    C --> D{"Result == 0?"}
    D -->|Yes| E["Sparse Number<br/>✓<br/>No consecutive 1s"]
    D -->|No| F["Not Sparse<br/>✗<br/>Has consecutive 1s"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning   fill:#D97706,stroke:#D97706,color:#fff
    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff
    classDef danger    fill:#DC2626,stroke:#DC2626,color:#fff

    class B secondary
    class C warning
    class D primary
    class E success
    class F danger
```

**② Traced on n = 6 (110) — adjacent 1s survive the AND, so *not* sparse:**

```mermaid
flowchart TD
    G["Example: n=6 (110)"] --> H["n>>1 = 3 (011)"]
    H --> I["110 & 011 = 010"]
    I --> J["Result = 2 ≠ 0"]
    J --> F["Not Sparse<br/>✗<br/>Has consecutive 1s"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef danger    fill:#DC2626,stroke:#DC2626,color:#fff

    class G,H,I,J secondary
    class F danger
```

**③ Traced on n = 5 (101) — no two 1s are adjacent, so the AND is zero:**

```mermaid
flowchart TD
    K["Example: n=5 (101)"] --> L["n>>1 = 2 (010)"]
    L --> M["101 & 010 = 000"]
    M --> N["Result = 0"]
    N --> E["Sparse Number<br/>✓<br/>No consecutive 1s"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class K,L,M,N secondary
    class E success
```

> Shifting right by 1 lines every bit up against its left-hand neighbour, so a surviving 1 in the AND means exactly one thing: two adjacent set bits.

💡 The expression `(n & (n >> 1))` checks if there are any consecutive set bits in the binary representation of n. If there are no consecutive set bits, the result of this expression will be 0, indicating that the number is sparse.

**📝 Understanding `(n & (n >> 1))`:**

- **Right Shift (n >> 1):** This operation shifts all bits of n to the right by one position. For example, if n = 6 (binary: 110), then n >> 1 results in 011 (which is 3).
- **Bitwise AND (n & (n >> 1)):** This operation performs a bitwise AND between n and n shifted right by one position.
- The bitwise AND results in 1 only if both bits are 1; otherwise, it results in 0.

**📊 Example:**
```
n = 110
n >> 1 = 011
n & (n >> 1):
110 (original n)
011 (shifted n)
Result of AND = 010 (which is 2)
```

---

<a id="reverse-bits--lc-190-"></a>
## 13. Reverse Bits — LC 190 🔥

**🎯 Problem:** [Reverse Bits](https://leetcode.com/problems/reverse-bits/)

Reverse all bits of a given 32-bit unsigned integer.

**📊 Examples:**
- **Input:** n = 43261596 (00000010100101000001111010011100₂)  
  **Output:** 964176192 (00111001011110000010100101000000₂)

💡 Extract the LSB of n, push it into the result, then shift result left and n right — repeat exactly 32 times.

**Algorithm:**
1. Initialize `result = 0`.
2. Loop 32 times:
   - Left-shift `result` by 1 (make room for the next bit).
   - OR the LSB of `n` into `result` via `result |= (n & 1)`.
   - Unsigned right-shift `n` by 1 with `n >>>= 1` (fills 0 on left, never a sign bit).
3. Return `result`.

```java
public int reverseBits(int n) {
    int result = 0;
    for (int i = 0; i < 32; i++) {
        result <<= 1;
        result |= (n & 1);
        n >>>= 1;
    }
    return result;
}
```

**⚡ Time Complexity:** O(1) — exactly 32 iterations regardless of input  
**💾 Space Complexity:** O(1)

<details>
<summary><b>💡 Insight: Why `>>>` not `>>`?</b></summary>

Java's `>>` is an *arithmetic* right shift — it copies the sign bit into vacated positions, so a negative int stays negative. `>>>` is a *logical* right shift — it always fills with 0s. Since we're treating n as an unsigned 32-bit pattern, `>>>` ensures no extra 1s appear on the left.

---

</details>
<br/>

**🎨 Visual Representation:**

```mermaid
flowchart LR
    A["n = 32-bit input"] --> B["Extract LSB:<br/>n & 1"]
    B --> C["result <<= 1<br/>result |= bit"]
    C --> D["n >>>= 1<br/>(logical shift)"]
    D --> E{"i < 32?"}
    E -->|Yes| B
    E -->|No| F["Return result<br/>(reversed bits)"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff
    classDef warning   fill:#D97706,stroke:#D97706,color:#fff

    class A secondary
    class B,C,D warning
    class E primary
    class F success
```

---

<a id="sum-of-two-integers--lc-371-"></a>
## 14. Sum of Two Integers — LC 371 🔥

**🎯 Problem:** [Sum of Two Integers](https://leetcode.com/problems/sum-of-two-integers/)

Calculate `a + b` without using the `+` or `-` operators.

**📊 Examples:**
- **Input:** a = 2, b = 3 → **Output:** 5
- **Input:** a = -1, b = 1 → **Output:** 0

**💡 Core Insight:** XOR computes a bit-by-bit sum *without carry*. AND-then-left-shift computes the *carry*. Propagate until carry is zero.

| Bit pair | XOR (sum bit) | AND << 1 (carry) |
|:---:|:---:|:---:|
| 0 + 0 | 0 | 0 |
| 0 + 1 | 1 | 0 |
| 1 + 0 | 1 | 0 |
| 1 + 1 | 0 | 1 (carry to next) |

**Algorithm:**
1. While `b != 0`:
   - Compute `carry = (a & b) << 1`
   - Compute partial sum `a = a ^ b`
   - Set `b = carry`
2. Return `a`.

```java
public int getSum(int a, int b) {
    while (b != 0) {
        int carry = (a & b) << 1;
        a = a ^ b;
        b = carry;
    }
    return a;
}
```

**⚡ Time Complexity:** O(1) — bounded by 32-bit int width; carry propagates at most 32 positions  
**💾 Space Complexity:** O(1)

**📊 Trace — a=2 (010), b=3 (011):**
```
Round 1: carry = (010 & 011)<<1 = 010<<1 = 100  |  a = 010^011 = 001  |  b = 100
Round 2: carry = (001 & 100)<<1 = 000<<1 = 000  |  a = 001^100 = 101  |  b = 000
b = 0 → return a = 101 = 5 ✓
```

**🎨 Visual Representation:**

```mermaid
flowchart TD
    A["Input: a, b"] --> B{"b != 0?"}
    B -->|Yes| C["carry = (a & b) << 1<br/>(shift carry left)"]
    C --> D["a = a ^ b<br/>(sum without carry)"]
    D --> E["b = carry<br/>(propagate)"]
    E --> B
    B -->|No| F["Return a"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff
    classDef warning   fill:#D97706,stroke:#D97706,color:#fff

    class A secondary
    class B primary
    class C,D,E warning
    class F success
```

---

<a id="quick-reference--all-practice-problems"></a>
## 15. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode** problem referenced in this document, organized by topic with difficulty and relevance.

The table contains **10 problems** organized into **4 category sections** matching the document structure:

| Category | Problems | Topics Covered |
|:---|:---:|:---|
| 🟢 **Bit Counting** | 3 | Hamming Weight, Counting Bits, Power of Two |
| 🔵 **XOR Tricks** | 3 | Single Number, Missing Number, Two Odd Numbers |
| 🟡 **Subsets** | 1 | Power Set Generation |
| 🟣 **Bit Reversal & Arithmetic** | 3 | Reverse Bits, Sum without +/-, Reverse Integer |

### 🟢 Bit Counting

| # | Problem | Platform | Difficulty | Section | Relevance | Revision |
|:---:|:---|:---:|:---:|:---|:---:|:---:|
| 1 | [191 — Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/) | LC | 🟢 Easy | [§ Count Set Bits](#count-set-bits-in-integer-hamming-weight) | ⭐ High — Brian Kernighan's is must-know |  |
| 2 | [338 — Counting Bits](https://leetcode.com/problems/counting-bits/) | LC | 🟢 Easy | [§ Count Set Bits 1 to N](#count-set-bit-in-numbers-1-to-n) | ⭐ High — DP + bit manipulation |  |
| 3 | [231 — Power of Two](https://leetcode.com/problems/power-of-two/) | LC | 🟢 Easy | [§ Power of Two](#power-of-two) | 🔥 Very High — Classic bit trick `n & (n-1)` |  |

### 🔵 XOR Tricks

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 4 | [136 — Single Number](https://leetcode.com/problems/single-number/) | LC | 🟢 Easy | [§ Odd-Occurring Number](#find-the-only-odd-occurring-numbers) | 🔥 Very High — Top interview classic |
| 5 | [268 — Missing Number](https://leetcode.com/problems/missing-number/) | LC | 🟢 Easy | [§ Missing Number](#find-missing-number-in-array-1-to-n1) | ⭐ High — XOR trick for missing element |
| 6 | [260 — Single Number III](https://leetcode.com/problems/single-number-iii/) | LC | 🟡 Medium | [§ Two Odd Numbers](#find-two-odd-appearing-numbers) | 🔥 Very High — Rightmost set bit partitioning |

### 🟡 Subsets

| # | Problem | Platform | Difficulty | Section | Relevance | Revision |
|:---:|:---|:---:|:---:|:---|:---:|:---:|
| 7 | [78 — Subsets](https://leetcode.com/problems/subsets/) | LC | 🟡 Medium | [§ Power Set](#generating-power-set-using-bitwise-operator) | 🔥 Very High — Core backtracking / bit pattern |  |

---

### 🟣 Bit Reversal & Arithmetic

| # | Problem | Platform | Difficulty | Section | Relevance | Revision |
|:---:|:---|:---:|:---:|:---|:---:|:---:|
| 8 | [190 — Reverse Bits](https://leetcode.com/problems/reverse-bits/) | LC | 🟢 Easy | [§ Reverse Bits](#reverse-bits--lc-190-) | 🔥 High — uses `>>>`, tests shift operator knowledge |  |
| 9 | [371 — Sum of Two Integers](https://leetcode.com/problems/sum-of-two-integers/) | LC | 🟡 Medium | [§ Sum of Two Integers](#sum-of-two-integers--lc-371-) | 🔥 High — XOR+carry, canonical "no + or -" question |  |
| 10 | [7 — Reverse Integer](https://leetcode.com/problems/reverse-integer/) | LC | 🟡 Medium | — | ⚡ Medium — digit extraction + overflow guard |  |

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  :  6 problems  ██████████████████░░░░░░░░  (60%)
🟡 Medium        :  4 problems  █████████████░░░░░░░░░░░░░  (40%)
🔴 Hard          :  0 problems  ░░░░░░░░░░░░░░░░░░░░░░░░░░  ( 0%)
─────────────────────────────
📌 Total         :  10 unique problems
🔗 LeetCode      :  10 problems
```

> 💡 **Tip:** Bit manipulation problems are primarily 🟢 Easy but **highly frequent** in interviews. Master the three core tricks: **`n & (n-1)`** (unset rightmost bit), **XOR for cancellation** (find unique elements), and **`1 << j`** (create bit masks). These cover 90% of bit manipulation questions.

---

<a id="16-section-coverage-tracker"></a>