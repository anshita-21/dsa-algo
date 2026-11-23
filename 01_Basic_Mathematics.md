# 🔢 Basic Mathematics Data Structures and Algorithms

<a id="1-table-of-contents"></a>
## 1. Table of Contents 💤

---

<a id="2-basic-mathematics"></a>
## 2. Basic Mathematics ⚡

---

### a. Arithmetic and Geometric Progressions

**📊 Arithmetic Progression:**  
2, 4, 6, 8, 10, …  
Common difference = 2. So the nth term is `a + (n-1) × d` where `a` is the starting number and `d` is the common difference.

**📐 The sum of terms:**
- Average = sum / n
- Sum = average × n
- The average for evenly spaced numbers is given by (first term + last term) / 2
- So, sum = (a + a + (n-1) × d) × n/2 = **(2 × a + (n-1) × d) × n/2**

**📊 Geometric Progression:**  
2, 4, 8, 16, 32, …  
The ratio of two consecutive terms (r) = 2

So, considering the first term as `a`:
- 2nd term = a × r
- 3rd term = a × r²
- Hence nth term = a × (rⁿ⁻¹)
- Sum = **(a × (rⁿ - 1)) / (r - 1)**

> **📚 Practice Problems**
> 
> **Sequence & Series Problems:**  
> 1. **[Sum of First N Terms](https://www.geeksforgeeks.org/problems/sum-of-first-n-terms5843/1)** - Sum of cubes (1³ + 2³ + … + n³)  
> 2. **[Nth Digit](https://leetcode.com/problems/nth-digit/)** - Find nth digit in infinite sequence

#### 💡 [Sum of First N Terms]

**🎯 Problem:** Given n, find 1³ + 2³ + 3³ + … + n³. 

Link: [Sum of first n terms](https://www.geeksforgeeks.org/problems/sum-of-first-n-terms5843/1)

**📊 Examples:**
- n = 5 → 1 + 8 + 27 + 64 + 125 = **225**
- n = 7 → 1 + 8 + 27 + 64 + 125 + 216 + 343 = **784**

> ⚠️ **Common Mistake:** This series (1, 8, 27, 64, 125…) is **NOT a GP**. The ratio between consecutive terms is not constant (8/1=8, 27/8=3.375). So the GP sum formula does not apply here.

**📐 Formula:** The sum of cubes of first n natural numbers has a beautiful closed-form:

**1³ + 2³ + 3³ + … + n³ = [n(n+1)/2]²**

Notice that `n(n+1)/2` is itself the sum of the AP (1 + 2 + 3 + … + n). So the **sum of cubes = (sum of natural numbers)²**.

```java
class Solution {
    int sumOfSeries(int n) {
        int sum = n * (n + 1) / 2;
        return sum * sum;
    }
}
```

**🔍 Dry Run (n = 5):**
- sum = 5 × 6 / 2 = **15**
- result = 15 × 15 = **225** ✅

**⚡ Time Complexity:** O(1)  
**💾 Auxiliary Space Complexity:** O(1)

#### 💡 [Nth Digit](https://leetcode.com/problems/nth-digit/)

**🎯 Problem:** Given an integer `n`, return the nᵗʰ digit of the infinite integer sequence `1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, ...`

**📊 Examples:**
- n = 3 → The sequence is `1 2 3 4 5…`, 3rd digit = **3**
- n = 11 → The sequence is `1 2 3 4 5 6 7 8 9 1 0 1 1…`, 11th digit = **0** (from number 10)
- n = 15 → `…8 9 1 0 1 1 1 2 1 3…`, 15th digit = **2** (from number 12)

> ⚠️ **Brute Force Pitfall:** Building the string `"123456789101112..."` with a `StringBuilder` until length ≥ n is logically correct, but with n up to **2 × 10⁹**, it causes **TLE + MLE**. You must use math to skip directly.

**🧠 Key Observation — Digit Count Table:**

Numbers naturally group by digit-length, and each group has a predictable size (**9 × 10^(k-1)** numbers, each **k** digits long):

**📐 Algorithm — "Skip, Locate, Extract":**
1. **Skip** — Subtract group sizes from `n` until it falls within a group
2. **Locate** — Find the exact number: `start + (n-1) / digits`
3. **Extract** — Find the exact digit: `(n-1) % digits`

```java
class Solution {
    public int findNthDigit(int n) {
        int digits = 1;       // current digit length (1, 2, 3, …)
        long count = 9;       // numbers in this range (9, 90, 900, …)
        long start = 1;       // first number in this range (1, 10, 100, …)

        // Step 1: Skip — find which digit-length range n falls into
        while (n > digits * count) {
            n -= digits * count;
            digits++;
            count *= 10;
            start *= 10;
        }

        // Step 2: Locate — find the exact number
        long num = start + (n - 1) / digits;

        // Step 3: Extract — find the exact digit within that number
        int digitIndex = (n - 1) % digits;
        return String.valueOf(num).charAt(digitIndex) - '0';
    }
}
```

**🔍 Dry Run (n = 15):**

| Step | Action | Values |
|:-----|:-------|:-------|
| **Skip** | 1-digit range: 1 × 9 = 9 ≤ 15 → subtract | n = 15 - 9 = **6**, digits=2, start=10 |
| **Skip** | 2-digit range: 2 × 90 = 180 > 6 → stop here | n stays **6** |
| **Locate** | num = 10 + (6-1)/2 = 10 + 2 = **12** | |
| **Extract** | digitIndex = (6-1) % 2 = **1** | `"12".charAt(1)` = **'2'** ✅ |

**⚡ Time Complexity:** O(log n) — at most 10 iterations (for n up to 2 × 10⁹)  
**💾 Auxiliary Space Complexity:** O(1)

---

### b. Quadratic Equations

ax² + bx + c = 0  
D = b² – 4ac  
x = **(-b ± √(b² - 4ac)) / 2a**

**📊 Discriminant Analysis:**

```mermaid
flowchart TD
    A["Quadratic: ax² + bx + c = 0"] --> B["Calculate D = b² - 4ac"]
    B --> C{"D < 0?"}
    C -->|Yes| D["❌️ Imaginary Roots<br/>No real solutions"]
    C -->|No| E{"D = 0?"}
    E -->|Yes| F["✅ Two Equal Roots<br/>One real solution"]
    E -->|No| G["✅ Two Distinct Roots<br/>Two real solutions"]
    
    classDef input fill:#0891B2,stroke:#0891B2,color:#fff
    classDef process fill:#D97706,stroke:#D97706,color:#fff
    classDef decision fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A input
    class B process
    class C,E decision
    class D danger
    class F,G success
```

- ❌️ If D < 0, then imaginary roots
- ✅ If D = 0, two equal roots
- ✅ If D > 0, two distinct roots

---

### c. Mean and Median

**📊 Mean:** The mean is found by adding up all of the given data and dividing by the number of data entries.  
**📝 Example:** Mean of 4, 1, and 7 = (4 + 1 + 7) / 3 = 12/3 = 4

**📊 Median:** The middle number, found by ordering all data points and picking out the one in the middle (or if there are two middle numbers, taking the mean of those two numbers).  
**📝 Example:** Median of 4, 1, and 7 is 4 because when the numbers are put in order (1, 4, 7) then the number 4 is in the middle.

---

### d. Factors

**🔢 Factors:** All the numbers that divide a number completely i.e. without leaving any remainder, are called factors of that number.  
**📝 Example:** 24 is completely divided by 1, 2, 3, 4, 6, 8, 12, 24. Each of these numbers is called a factor of 24 and 24 is called a multiple of each of these numbers.

> **📚 Practice Problems**
> 
> **Factor & Divisor Problems:**  
> 1. **[Count Primes](https://leetcode.com/problems/count-primes/)** - Count prime numbers using Sieve of Eratosthenes 🔥 *High priority — Sieve is a must-know pattern, frequently asked.*  
> 2. **[Perfect Number](https://leetcode.com/problems/perfect-number/)** - Check if sum of divisors equals number ⚠️ *Low priority — good for divisor logic practice, rarely asked in interviews.*  
> 3. **[Self Dividing Numbers](https://leetcode.com/problems/self-dividing-numbers/)** - Numbers divisible by all their digits ⚠️ *Low priority — easy warmup only, not an interview problem.*  
> 4. **[Ugly Number](https://leetcode.com/problems/ugly-number/)** - Check if number has only prime factors 2, 3, 5 🟡 *Medium priority — good for prime factor thinking, occasionally asked.*

---

### e. Permutation & Combination

🔄 Permutation and Combination are fundamental concepts in combinatorics used to count arrangements and selections. The key difference is whether the **order matters** or not.

Watch the following videos to learn more about Permutation and Combination:
- [Formulae for Permutation & Combination - YouTube](https://www.youtube.com/watch?v=W7jYJTCjuko) 
- [Permutations and Combinations - Formulae - YouTube](https://www.youtube.com/watch?v=J2IWwbSbN4M)

#### Permutation

**Definition:** An arrangement of r things that can be done out of a total of n things, where the order matters.

**Formula:** **ⁿPᵣ = n! / (n-r)!**

```mermaid
graph TD
    A["ⁿPᵣ = n! / (n-r)!"] --> B["Total Items: n"]
    A --> C["Items to Arrange: r"]
    B --> D["n! = n × (n-1) × (n-2) × ... × 1"]
    C --> E["(n-r)! = (n-r) × (n-r-1) × ... × 1"]
    D --> F["Result: Number of ways to arrange r items from n items"]
    E --> F
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class F success
```

**Where:**
- n = Total number of items
- r = Number of items to arrange

**Examples:**

**Example 1:** How many ways can you arrange 3 letters from a set of 5 letters (A, B, C, D, E)?  
⁵P₃ = 5! / (5 – 3)! = 5! / 2! = (5 × 4 × 3 × 2 × 1) / (2 × 1) = 5 × 4 × 3 = 60

**Example 2:** How many ways can you arrange 4 people in a line from a group of 7?  
⁷P₄ = 7! / (7 – 4)! = 7! / 3! = (7 × 6 × 5 × 4 × 3 × 2 × 1) / (3 × 2 × 1) = 7 × 6 × 5 × 4 = 840

**Example 3:** How many 3-digit codes can be formed using digits 1, 2, 3, 4, 5 without repetition?  
⁵P₃ = 5! / (5 – 3)! = 5 × 4 × 3 = 60

**Example 4:** How many ways can you award 1st, 2nd, and 3rd place medals to 8 participants?  
⁸P₃ = 8! / (8 – 3)! = 8! / 5! = 8 × 7 × 6 = 336

```java
public class PermutationExample {
    public static void main(String[] args) {
        int n = 8, r = 3;
        long result = permutation(n, r);
        System.out.println("Number of ways to award medals: " + result); // Output: 336
    }
    
    private static long permutation(int n, int r) {
        long numerator = 1;
        for (int i = 0; i < r; i++) {
            numerator *= (n - i);
        }
        return numerator;
    }
}
```

**Program Explanation:**

**How it works:**
- The formula ⁿPᵣ = n! / (n-r)! can be simplified to: n × (n-1) × (n-2) × ... × (n-r+1)
- For ⁸P₃: We need 8 × 7 × 6 (multiplying 3 consecutive decreasing numbers starting from 8)
- The loop runs `r` times (3 times), multiplying: (8-0) × (8-1) × (8-2) = 8 × 7 × 6 = 336

**Step-by-step execution for n=8, r=3:**
- Iteration 1 (i=0): numerator = 1 × (8-0) = 1 × 8 = 8
- Iteration 2 (i=1): numerator = 8 × (8-1) = 8 × 7 = 56
- Iteration 3 (i=2): numerator = 56 × (8-2) = 56 × 6 = 336
- Returns: 336

**Why this approach:**
- **Efficient**: Avoids calculating full factorials (8! and 5!), which can cause overflow for large numbers
- **Direct calculation**: Only multiplies the necessary terms
- **Time Complexity:** O(r) - only r multiplications needed
- **Space Complexity:** O(1) - uses constant extra space

---

#### Combination

**Definition:** A selection of r things that can be done out of total n things, where the order does not matter.

**Formula:** **ⁿCᵣ = n! / (r! × (n-r)!)**

```mermaid
graph TD
    A["ⁿCᵣ = n! / (r! × (n-r)!)"] --> B["Total Items: n"]
    A --> C["Items to Select: r"]
    B --> D["n! = n × (n-1) × (n-2) × ... × 1"]
    C --> E["r! = r × (r-1) × ... × 1"]
    C --> F["(n-r)! = (n-r) × (n-r-1) × ... × 1"]
    D --> G["Result: Number of ways to select r items from n items"]
    E --> G
    F --> G
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A primary
    class G success
```

**Where:**
- n = Total number of items
- r = Number of items to select

**Examples:**

**Example 1:** How many ways can you choose 3 students from a group of 5?  
⁵C₃ = 5! / [3! × (5 – 3)!] = 5! / (3! × 2!) = (5 × 4 × 3 × 2 × 1) / [(3 × 2 × 1) × (2 × 1)] = (5 × 4) / (2 × 1) = 10

**Example 2:** How many ways can you select 2 fruits from a basket of 6 different fruits?  
⁶C₂ = 6! / [2! × (6 – 2)!] = 6! / (2! × 4!) = (6 × 5) / (2 × 1) = 15

**Example 3:** How many ways can you choose 4 cards from a standard deck of 52 cards?  
⁵²C₄ = 52! / [4! × (52 – 4)!] = 52! / (4! × 48!) = (52 × 51 × 50 × 49) / (4 × 3 × 2 × 1) = 270,725

**Example 4:** A committee of 5 people needs to be formed from 10 candidates. How many different committees are possible?  
¹⁰C₅ = 10! / [5! × (10 – 5)!] = 10! / (5! × 5!) = (10 × 9 × 8 × 7 × 6) / (5 × 4 × 3 × 2 × 1) = 252

```java
public class CombinationExample {
    public static void main(String[] args) {
        int n = 10, r = 5;
        long result = combination(n, r);
        System.out.println("Number of different committees: " + result); // Output: 252
    }
    
    private static long combination(int n, int r) {
        // Optimize: use smaller of r and (n-r)
        if (r > n - r) {
            r = n - r;
        }
        
        long result = 1;
        for (int i = 0; i < r; i++) {
            result = result * (n - i) / (i + 1);
        }
        return result;
    }
}
```

**Program Explanation:**

**How it works:**
- The formula ⁿCᵣ = n! / (r! × (n-r)!) can be computed as: (n × (n-1) × ... × (n-r+1)) / (r × (r-1) × ... × 1)
- For ¹⁰C₅: We compute (10 × 9 × 8 × 7 × 6) / (5 × 4 × 3 × 2 × 1) = 252

**Optimization (r vs n-r):**
- Uses the property: C(n, r) = C(n, n-r)
- If r > n-r, we use n-r instead to minimize calculations
- For ¹⁰C₅: Since 5 = 10-5, we keep r=5 (no change needed)
- Example: ¹⁰C₇ = ¹⁰C₃ (choosing 7 is same as excluding 3)

**Step-by-step execution for n=10, r=5:**
- Iteration 1 (i=0): result = 1 × (10-0) / (0+1) = 10 / 1 = 10
- Iteration 2 (i=1): result = 10 × (10-1) / (1+1) = 10 × 9 / 2 = 90 / 2 = 45
- Iteration 3 (i=2): result = 45 × (10-2) / (2+1) = 45 × 8 / 3 = 360 / 3 = 120
- Iteration 4 (i=3): result = 120 × (10-3) / (3+1) = 120 × 7 / 4 = 840 / 4 = 210
- Iteration 5 (i=4): result = 210 × (10-4) / (4+1) = 210 × 6 / 5 = 1260 / 5 = 252
- Returns: 252

**Why divide in each iteration:**
- Dividing immediately prevents intermediate values from becoming too large
- Ensures integer division works correctly (result stays divisible at each step)
- More efficient than calculating numerator and denominator separately

**Why this approach:**
- **Efficient**: Avoids calculating large factorials (10!, 5!, 5!) which can overflow
- **Optimized**: Uses C(n,r) = C(n,n-r) to minimize loop iterations
- **Safe**: Divides incrementally to prevent overflow
- **Time Complexity:** O(min(r, n-r)) - optimized to use smaller value
- **Space Complexity:** O(1) - uses constant extra space

---

#### Comparison Table

| Aspect | Permutation (ⁿPᵣ) | Combination (ⁿCᵣ) |
|--------|-------------------|-------------------|
| **Definition** | Arrangement of r items from n items | Selection of r items from n items |
| **Order Matters?** | ✅ Yes | ❌️ No |
| **Formula** | n! / (n-r)! | n! / (r! × (n-r)!) |
| **Notation** | ⁿPᵣ or P(n,r) | ⁿCᵣ or C(n,r) |
| **When to Use** | When arrangement/ordering is important | When only selection matters |
| **Example** | Arranging 3 people in a line, forming passwords | Choosing 3 people for a team, selecting fruits |
| **Relation** | ⁿPᵣ = ⁿCᵣ × r! | ⁿCᵣ = ⁿPᵣ / r! |

**Key Insight:** Permutation counts more arrangements than Combination because it considers different orders as distinct. For example, ABC and BAC are different permutations but the same combination.

<img src="img/permutation_vs_combination.png" alt="Permutation vs Combination — side-by-side visual for choosing 2 from {A,B,C}" width="700">

**Difference between ⁿPᵣ and ⁿCᵣ:**
- **ⁿPᵣ:** Used when the order of arrangement matters (e.g., ranking 3 students out of 10).
- **ⁿCᵣ:** Used when the order does not matter (e.g., choosing 3 students from 10 for a team).

Note: **ⁿCᵣ * r ! = ⁿPᵣ** 

> *(Practice problems for this section moved to `18_Backtracking.md`)*

---

### f. Modular Arithmetic

- The remainder obtained after the division operation on two operands is known as the modulo operation.
- The operator for doing modulus operation is '%'. Example: 7 % 2 = 1, 17 % 3 = 2
- In competitive programming, results are often required **modulo a large prime** (commonly `10⁹ + 7`). Taking the modulo at every step prevents `int` / `long` overflow while keeping the final answer correct.

**📐 Distributive Properties** — modulo distributes over `+`, `−`, and `×`:

| Operation | Rule |
|---|---|
| Addition | `(a + b) % m = ((a % m) + (b % m)) % m` |
| Subtraction | `(a − b) % m = ((a % m) − (b % m) + m) % m` |
| Multiplication | `(a × b) % m = ((a % m) × (b % m)) % m` |

> ⚠️ **Subtraction needs `+ m`:** `(a % m) − (b % m)` can be negative in Java (e.g. `2 − 5 = −3`). Adding `m` before the final `%` forces a non-negative result.

> ⚠️ **Division does NOT distribute:** `(a / b) % m ≠ ((a % m) / (b % m)) % m`. Modular division needs the **modular multiplicative inverse** — multiply by `b⁻¹ mod m`, found via Fermat's Little Theorem (`b^(m−2) % m`, valid when `m` is prime) or the Extended Euclidean Algorithm.

**Why `10⁹ + 7`?** It is a prime just under `2³⁰`, so the sum of two reduced values stays within `int` range and their product stays within `long` range — and primality is what makes the modular inverse (hence modular division) well-defined.

---

<a id="3-count-digits-in-a-number"></a>
## 3. Count Digits in a Number ⚡

#### Iterative Approach

**Algorithm:**
1. Initialize a counter to 0.
2. Repeatedly divide the number by 10 and increment the counter until the number becomes 0.
3. The counter holds the digit count.

```java
public class Test {
    public static void main(String[] args) {
        int num = 12345;
        System.out.println(countDigits(num)); // 5
    }

    private static int countDigits(int num) {
        int digits = 0;
        while (num > 0) {
            digits++;
            num /= 10;
        }
        return digits;
    }
}
```

**⚡ Time Complexity:** O(d), where d is the number of digits in the input number.    
**💾 Auxiliary Space Complexity:** O(1).

#### Recursive Approach

```java
private static int countDigits(int num) {
    if (num == 0) {
        return 0;
    }
    return 1 + countDigits(num / 10);
}
```

**⚡ Time Complexity:** O(d), where d is the number of digits in the input number.    
**💾 Auxiliary Space Complexity:** O(d), since each recursive call adds a new stack frame.

#### Using Logarithm

The `Math.log10(number)` gives the logarithm base 10 of the number, which essentially counts the number of digits minus one. It returns double therefore cast the result to int to discard the decimal part. Adding one gives the total count of digits.

```java
private static int countDigits(int num) {
    return (int) Math.log10(num) + 1;
}
```

**🎯 Practice Problem:** [Count the Digits That Divide a Number](https://leetcode.com/problems/count-the-digits-that-divide-a-number/)

---

<a id="4-palindrome-number-check"></a>
## 4. Palindrome Number Check ⚡

If the reverse of the number is the same as the original number then it is a palindrome number. **📝 Example:** 78987. A single-digit number is always a palindrome number.

**🎯 Problem:** [Palindrome Number](https://leetcode.com/problems/palindrome-number/description/)

**🔄 Algorithm Flow:**

**① Guard and reverse — peel digits off `num` and rebuild them into `rev`:**

```mermaid
flowchart LR
    A["Input: num"] --> B{"num < 0?"}
    B -->|Yes| C["Return false"]
    B -->|No| D["original = num<br/>rev = 0"]
    D --> E{"num > 0?"}
    E -->|Yes| F["rev = rev × 10 + num % 10<br/>num = num / 10"]
    F --> E

    classDef input fill:#0891B2,stroke:#0891B2,color:#fff
    classDef decision fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef process fill:#D97706,stroke:#D97706,color:#fff

    class A input
    class B,E decision
    class C danger
    class D,F process
```

**② Compare — the reversed number against the saved original:**

```mermaid
flowchart LR
    E{"num > 0?"} -->|No| G{"original == rev?"}
    G -->|Yes| H["✅ Palindrome"]
    G -->|No| I["❌️ Not Palindrome"]

    classDef decision fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff

    class E,G decision
    class H success
    class I danger
```

> The `num > 0?` decision is the hinge and appears in both diagrams — the loop exits into the comparison. Saving `original` **before** the loop is the whole trick, since the loop destroys `num`.

```java
public class Test {
    public static void main(String[] args) {
        int num = 78987;
        System.out.println(palindromeCheck(num));
    }

    private static boolean palindromeCheck(int num) {
        if (num < 0) {
            return false;
        }
        int original = num, rev = 0;
        while (num > 0) {
            rev = rev * 10 + (num % 10);
            num /= 10;
        }
        return original == rev;
    }
}
```

**⚡ Time Complexity:** O(d). The while loop runs O(d) times, where d is the number of digits in the number.    
**💾 Auxiliary Space Complexity:** O(1). We use only a few integer variables, so the space complexity is O(1).

---

<a id="5-prime-number"></a>
## 5. Prime Number 🔥

  * 🔢 A number that can be divisible by only 1 and itself is called a prime number. **📝 Example:** 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, etc.
  * ✅ 2 and 3 are only two consecutive natural numbers which are prime too.
  * 💡 Every prime number can be represented in the form of `6n+1` or `6n-1` except 2 and 3, where n is the natural number. But its vice versa is not correct. Not all numbers of the form 6n + 1 or 6n – 1 are prime. **📝 Example:** 25 = 6\*4 + 1 and 35 = 6\*6 – 1

Divisors always appear in pairs. Example:-  
30: (1, 3), (2, 15), (3, 10)  
65: (1, 65), (5, 13)  
25: (1, 25), (5, 5)

If (x, y) is a pair as x*y=n  
And if x <= y  
then x*x <= n  
x <= sqrt(n)

💡 Therefore consider the fact that the number N can't have a divisor where the number is greater than the square root of N. Hence **iterate from 2 to `sqrt(n)`**.

**🔄 Prime Check Algorithm:**

**① Guard and loop bound — the `sqrt(num)` limit is the whole optimisation:**

```mermaid
flowchart LR
    A["Input: num"] --> B{"num <= 1?"}
    B -->|Yes| C["Return false"]
    B -->|No| D["i = 2"]
    D --> E{"i <= sqrt(num)?"}
    E -->|No| I["Return true<br/>✅ Prime"]

    classDef input fill:#0891B2,stroke:#0891B2,color:#fff
    classDef decision fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef process fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A input
    class B,E decision
    class C danger
    class D process
    class I success
```

**② Trial division — one early exit, otherwise advance and retry:**

```mermaid
flowchart LR
    E{"i <= sqrt(num)?"} -->|Yes| F{"num % i == 0?"}
    F -->|Yes| G["Return false<br/>❌️ Not Prime"]
    F -->|No| H["i++"]
    H --> E

    classDef decision fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef process fill:#D97706,stroke:#D97706,color:#fff

    class E,F decision
    class G danger
    class H process
```

> The `i <= sqrt(num)?` decision is shared by both diagrams. ① shows the two ways the loop *ends* (bound exhausted → prime), ② shows the one way it exits *early* (a divisor found). Why `sqrt` suffices: if `num = a × b` then one of `a`, `b` must be ≤ √num, so a factor above the root would already have been caught by its partner below it.

#### 🐌 Basic Approach

```java
public class Test {
    public static void main(String[] args) {
        int num = 21;
        System.out.println(isPrime(num));
    }

    private static boolean isPrime(int num) {
        if (num <= 1) return false;
        for (int i = 2; i <= Math.sqrt(num); i++) {
            if (num % i == 0) {
                return false;
            }
        }
        return true;
    }
}
```

**⚡ Time Complexity:** O(√n)    
**💾 Auxiliary Space Complexity:** O(1)

#### Optimized Approach

💡 More efficient solution: We can reduce the number of iterations by adding extra checks.

**💡 Key Ideas:**
- By checking `n % 2 == 0` and `n % 3 == 0` we can save many iterations for large n.
- Start from `i = 5` and increase by 6 in each iteration so that it can check for 11, 17, 23, etc.
- In each iteration check for both `i` and `i + 2`. The `i + 2` will handle the case for 7, 13, etc.

```java
public class Test {
    public static void main(String[] args) {
        int num = 21;
        System.out.println(isPrime(num));
    }

    private static boolean isPrime(int n) {
        if (n <= 1) {
            return false;
        }
        if (n == 2 || n == 3) {
            return true;
        }
        if (n % 2 == 0 || n % 3 == 0) {
            return false;
        }
        for (int i = 5; i * i <= n; i = i + 6) {
            if (n % i == 0 || n % (i + 2) == 0) {
                return false;
            }
        }
        return true;
    }
}
```

**⚡ Time Complexity:** O(√n)    
**💾 Auxiliary Space Complexity:** O(1)

---

<a id="6-prime-factors-of-a-given-number"></a>
## 6. Prime Factors of a Given Number 🔥

Prime factors are those prime numbers that divide the given number.

**📊 Examples:**
- N = 12; Prime factors = 2, 2, 3
- N = 13; Prime factors = 13
- N = 315; Prime factors = 3, 3, 5, 7

<img src="img/prime_factorization_tree.png" alt="Prime Factorization Tree for 315 = 3² × 5 × 7" width="700">

**💡 Points to consider:**
1. Divisors always appear in pairs. Example: 30 = (1, 30), (2, 15), (3, 10), (5, 6). So a pair can't have **both** numbers greater than `sqrt(n)`. So, we have to check for the prime factor from 2 to `sqrt(n)`.
2. A number N can be written as multiplications of power of prime factors. 12 = 2² × 3¹; 450 = 2¹ × 3² × 5²; 13 = 13¹. Therefore check only for whether the number is divisible by a prime number or not.

#### 🐌 Basic Approach

**Algorithm:**
1. For each i from 2 to sqrt(n), divide out all occurrences of i from n, printing i each time.
2. After the loop, if n > 1, the remaining n is itself a prime factor -- print it.

```java
public class Test {
    public static void main(String[] args) {
        int num = 21;
        printPrimeFactor(num);
    }

    private static void printPrimeFactor(int n) {
        if (n <= 1) {
            return;
        }
        for (int i = 2; i * i <= n; i++) {
            while (n % i == 0) {
                System.out.print(i + " ");
                n = n / i;
            }
        }
        if (n > 1) {
            System.out.println(n); // prime number
        }
    }
}
```

**⚡ Time Complexity:** O(√n)    
**💾 Auxiliary Space Complexity:** O(1)

#### Optimized Approach

💡 We can further optimize it like we have done while finding the prime number.

**Algorithm:**
1. Divide out all factors of 2 and 3 first (handling the smallest primes separately).
2. Starting from i = 5, check i and i+2 in steps of 6 (skipping even and multiples-of-3), dividing out each factor fully.
3. If n > 3 after the loop, the remaining n is a prime factor.

```java
public class Test {
    public static void main(String[] args) {
        int num = 21;
        printPrimeFactor(num);
    }

    private static void printPrimeFactor(int n) {
        if (n <= 1) {
            return;
        }
        while (n % 2 == 0) {
            System.out.print(2 + " ");
            n /= 2;
        }
        while (n % 3 == 0) {
            System.out.print(3 + " ");
            n /= 3;
        }
        for (int i = 5; i * i <= n; i = i + 6) {
            while (n % i == 0) {
                System.out.print(i + " ");
                n = n / i;
            }
            while (n % (i + 2) == 0) {
                System.out.print((i + 2) + " ");
                n = n / (i + 2);
            }
        }
        if (n > 3) {
            System.out.println(n); // prime number
        }
    }
}
```

**⚡ Time Complexity:** O(√n)    
**💾 Auxiliary Space Complexity:** O(1)

---

<a id="7-sieve-of-eratosthenes"></a>
## 7. Sieve of Eratosthenes 🔥🔥

For a given number N, display all the prime numbers smaller than or equal to N.

**🎯 Problem:** [Count Primes](https://leetcode.com/problems/count-primes/description)

**📊 Examples:**
- **Input:** n = 10  
  **Output:** 2 3 5 7
- **Input:** n = 23  
  **Output:** 2 3 5 7 11 13 17 19 23

🐌 A naive solution can be to iterate from 2 to N and check if `i` is a prime number or not. The time complexity of this approach will be O(n × √n).

🔍 Sieve of Eratosthenes is a classic algorithm for finding all primes up to a specified number. Here's how it works:

![Sieve of Eratosthenes — N = 30, crossing multiples of 2, 3, 5](img/sieve_eratosthenes_grid.png)

**🔄 Algorithm Steps:**
1. Make a Boolean array of length N+1. Initialize them with `true`. Don't care about first 2 indexes (0, and 1).
2. Start with the 3rd index in the array. 2 is a prime number. Leave `array[2]` to remain as `true`.
3. Mark all multiples of 2 from the array as `false` (except `array[2]`).
4. Move to the next index in the array (3). It's also prime. Leave `array[3]` to remain as `true`.
5. Mark all multiples of 3 from the array as `false` (except `array[3]`).
6. Repeat the process with the next index, and so on, until you've processed all indexes up to n's square root.
7. At the end, array indexes with value `true` are the prime numbers.

#### Basic Implementation

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int num = 23;
        sieve(num); // Output: 2 3 5 7 11 13 17 19 23
    }

    private static void sieve(int n) {
        boolean[] isPrime = new boolean[n + 1];

        // mark every index as true
        Arrays.fill(isPrime, true);

        // skip 0 & 1 index
        for (int i = 2; i * i <= n; i++) {
            if (isPrime[i]) {
                // start from j = 2 * i, in each iteration move to j = j + i
                for (int j = 2 * i; j <= n; j = j + i) {
                    isPrime[j] = false;
                }
            }
        }

        // display indexes with value = true
        for (int i = 2; i < isPrime.length; i++) {
            if (isPrime[i]) {
                System.out.print(i + " ");
            }
        }
    }
}
```

#### Optimized Version

💡 In the second for loop, instead of starting from `j = 2 * i`, let us start from `j = i * i`. The reason the second for loop starts at `j = i * i` instead of `j = 2 * i` is efficiency. When we're eliminating multiples of a prime `i`, we start at `i * i` because any smaller multiple of `i` (like `2 * i`, `3 * i`, etc.) would already have been marked as non-prime by smaller primes. This helps us avoid redundant operations and speeds up the algorithm.

**📝 Example:** For prime 5, we used to traverse 10, 15, 20, 25, 30, etc. But now `j = i * i` will traverse from 25, 30, 35, etc. So it will skip 10, 15, 20. As we can notice they were already marked as `false` by numbers < 5 because they are factors of 2 or 3.

```java
for (int i = 2; i * i <= n; i++) {
    if (isPrime[i]) {
        // start from i * i
        for (int j = i * i; j <= n; j += i) {
            isPrime[j] = false;
        }
    }
}
```

**⚡ Time Complexity:** O(n log(log(n)))    
**💾 Auxiliary Space Complexity:** O(n)

---

<a id="8-factorial-of-a-number"></a>
## 8. Factorial of a Number ⚡

Factorial of a positive integer n, denoted by n! is the product of all positive integers less than or equal to n. **📝 Example:** 5! = 5 × 4 × 3 × 2 × 1 = 120. Note that 0! = 1.

#### Iterative Approach

```java
public class Test {
    public static void main(String[] args) {
        int num = 5;
        System.out.println(factorial(num));
    }

    private static long factorial(int num) {
        long res = 1;
        for (int i = 1; i <= num; i++) {
            res *= i;
        }
        return res;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space Complexity:** O(1)

#### Recursive Approach

```java
private static long factorial(int num) {
    if (num == 1) {
        return 1;
    }
    return num * factorial(num - 1);
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space Complexity:** O(n)

---

<a id="9-trailing-zeros-in-factorial"></a>
## 9. Trailing Zeros in Factorial 🔥🔥

Count the trailing zeros in the factorial of a given number.

**📊 Examples:**
- 5! = 120 => Trailing zero = 1
- 10! = 3628800 => Trailing zero = 2

**🎯 Problem:** [Factorial Trailing Zeroes](https://leetcode.com/problems/factorial-trailing-zeroes/description/) 🔥🔥

🐌 In the naive method, first, we find the factorial of the given number and we calculate the number of trailing zeros in the result. It will have time complexity O(n) and auxiliary space O(1). The issue with this problem is that it will cause overflow for a slightly large number because we are calculating the factorial. For example, the factorial of 20 is 2432902008176640000. If we go for a higher number then it causes the overflow.

**💡 Key Insight:** The trailing zero in a factorial completely depends upon 2 and 5. Therefore we should count the pair of (2, 5). However, the number of 5's will be always less than the number of 2's (because of 2, 4, 8, 12, ..). Therefore we just have to **count the number of 5's**. Also note that some numbers will have more than one five like 25, 50, 75 which contains two 5's. Hence:

Trailing zero count = `floor(n/5) + floor(n/25) + floor(n/125) + …….`

<img src="img/trailing_zeros_factorial.png" alt="Trailing Zeros in 100! — factor-of-5 counting breakdown" width="700">

**Algorithm:**
1. Initialize a counter to 0 and start with i = 5.
2. In each iteration, add `num / i` to the count (counting multiples of i that contribute a factor of 5).
3. Multiply i by 5 and repeat until i exceeds num.

```java
public class Test {
    public static void main(String[] args) {
        int num = 251;
        System.out.println(countTrailingZeroInFactorial(num)); // 62
    }

    private static int countTrailingZeroInFactorial(int num) {
        int count = 0;
        for (int i = 5; i <= num; i = i * 5) {
            count += num / i;
        }
        return count;
    }
}
```

**⚡ Time Complexity:** O(log n)    
**💾 Auxiliary Space Complexity:** O(1)

<details>
<summary>Explanation & Example</summary>

The algorithm **does check 10, 15, etc.** Here's how it works:

### The Key Insight

Trailing zeros come from pairs of (2, 5). We need to count the number of 5's. However, some numbers contribute **multiple 5's**:
- **5, 10, 15, 20** → one 5 each
- **25, 50, 75, 100** → two 5's each (25 = 5²)
- **125, 250, 375** → three 5's each (125 = 5³)
- And so on...

### How the Loop Works

The loop iterates through **powers of 5**: 5, 25, 125, 625, ...

- **Iteration 1:** `i = 5` → counts all numbers divisible by 5 (5, 10, 15, 20, 25, 30, ...)
- **Iteration 2:** `i = 25` → counts all numbers divisible by 25 (25, 50, 75, 100, ...) - these contribute an **extra** 5
- **Iteration 3:** `i = 125` → counts all numbers divisible by 125 (125, 250, ...) - these contribute yet another 5
- **Iteration 4:** `i = 625` → counts all numbers divisible by 625, etc.

### Example: `num = 100`

Let's trace through `countTrailingZeroInFactorial(100)`:

**Iteration 1:** `i = 5`
- `count += 100 / 5 = 20`
- This counts: 5, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55, 60, 65, 70, 75, 80, 85, 90, 95, 100
- Count so far: **20**

**Iteration 2:** `i = 25`
- `count += 100 / 25 = 4`
- This counts: 25, 50, 75, 100 (each has an **extra** 5)
- Count so far: **20 + 4 = 24**

**Iteration 3:** `i = 125`
- `125 > 100`, so loop stops

**Final count: 24**

### Why This Works

- Numbers like **10, 15, 20** are counted **once** in the first iteration (they have one 5)
- Numbers like **25, 50, 75, 100** are counted **twice**:
  - Once in iteration 1 (divisible by 5)
  - Once in iteration 2 (divisible by 25) for the **extra** 5
- Numbers like **125** would be counted **three times** (if ≤ num)

### Verification

100! contains:
- **20 multiples of 5**: 5, 10, 15, ..., 100
- **4 multiples of 25**: 25, 50, 75, 100 (each contributes an extra 5)
- **Total 5's: 20 + 4 = 24**

So yes, the algorithm **does check 10, 15, etc.** in the first iteration (`i = 5`), and then checks higher powers of 5 to account for numbers with multiple factors of 5.

---

</details>

---

<a id="10-first-digit-in-factorial"></a>
## 10. First Digit in Factorial 💤

💡 Instead of multiplying, we can sum the logarithms of these integers: log₁₀(1 × 2 × 3 × … × n) = log₁₀(1) + log₁₀(2) + log₁₀(3) + … + log₁₀(n)

💡 The total logarithm sum can be split into an integer part and a fractional part. The **integer part represents the number of digits**, while the **fractional part helps determine the significant digit**. By raising 10 to the power of the fractional part, we get a number between 1 and 10. The integer part of this number is the first digit.

**🔄 Algorithm Flow:**

**① Accumulate — sum the logs instead of multiplying the factorial:**

```mermaid
flowchart LR
    A["Input: n"] --> B{"n == 0?"}
    B -->|Yes| C["Return 1"]
    B -->|No| D["factLog = 0"]
    D --> E["i = 1"]
    E --> F{"i <= n?"}
    F -->|Yes| G["factLog += log₁₀(i)<br/>i++"]
    G --> F

    classDef input fill:#0891B2,stroke:#0891B2,color:#fff
    classDef decision fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef process fill:#D97706,stroke:#D97706,color:#fff

    class A input
    class B,F decision
    class C success
    class D,E,G process
```

**② Extract — the fractional part of the log carries the leading digit:**

```mermaid
flowchart LR
    F{"i <= n?"} -->|No| H["fractionalPart = factLog - floor(factLog)"]
    H --> I["result = 10^fractionalPart"]
    I --> J["Return (int) result"]

    classDef decision fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef process fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class F decision
    class H,I process
    class J success
```

> The loop-condition node is the hinge. Why logs at all: `n!` overflows any primitive almost immediately, but `log₁₀(n!) = Σ log₁₀(i)` stays tiny. The **integer part** of that sum gives the digit count and the **fractional part** gives the leading digits — so `10^frac` recovers the first digit without ever forming `n!`.

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(factorialFirstDigit(5));
    }

    private static int factorialFirstDigit(int n) {
        if (n == 0) {
            return 1;
        }

        double factLog = 0;
        for (int i = 1; i <= n; i++) {
            factLog += Math.log10(i);
        }

        double fractionalPart = factLog - Math.floor(factLog);
        return (int) Math.pow(10, fractionalPart);
    }
}
```

**⚡ Time Complexity:** O(n) — one `Math.log10` call per integer from 1 to n  
**💾 Auxiliary Space Complexity:** O(1)

<details>
<summary>Explanation & Example</summary>

### Understanding the Logarithm Approach

**Yes, the integer part provides the total number of digits (minus 1).** Here's how it works:

#### Mathematical Foundation

For any number `N`, we can write it in scientific notation as:
- `N = m × 10^k` where `1 ≤ m < 10` and `k` is an integer

Taking log₁₀ of both sides:
- `log₁₀(N) = log₁₀(m) + k`
- The **integer part** `k` tells us the **order of magnitude** (number of digits - 1)
- The **fractional part** `log₁₀(m)` tells us the **mantissa** (the significant digits)

#### Why We Use `Math.pow(10, fractionalPart)`

The fractional part is `log₁₀(m)` where `m` is between 1 and 10. To recover `m` (which contains the first digit), we need to **reverse the logarithm**:

- `fractionalPart = log₁₀(m)`
- To get `m`: `m = 10^(fractionalPart)`
- Since `1 ≤ m < 10`, taking `(int) m` gives us the **first digit**

#### Example: `n = 5` (5! = 120)

**Step 1:** Calculate `log₁₀(5!)`
```
factLog = log₁₀(1) + log₁₀(2) + log₁₀(3) + log₁₀(4) + log₁₀(5)
        = 0 + 0.3010 + 0.4771 + 0.6021 + 0.6990
        = 2.0792
```

**Step 2:** Split into integer and fractional parts
```
Integer part: floor(2.0792) = 2
Fractional part: 2.0792 - 2 = 0.0792
```

**Step 3:** Verify the integer part
- Integer part = 2 means the number has **2 + 1 = 3 digits** ✓ (120 has 3 digits)

**Step 4:** Use `Math.pow` to get the first digit
```
m = 10^(0.0792) = 1.20...
First digit = (int) 1.20 = 1
```

**Verification:** 5! = 120, first digit is **1** ✓

#### Example: `n = 10` (10! = 3,628,800)

**Step 1:** Calculate `log₁₀(10!)`
```
factLog ≈ 6.5598
```

**Step 2:** Split into parts
```
Integer part: 6 → number has 6 + 1 = 7 digits ✓
Fractional part: 0.5598
```

**Step 3:** Get first digit
```
m = 10^(0.5598) ≈ 3.628
First digit = (int) 3.628 = 3
```

**Verification:** 10! = 3,628,800, first digit is **3** ✓

### Summary

- **Integer part of log₁₀(n!)** = number of digits - 1
- **Fractional part of log₁₀(n!)** = log₁₀(first_digit_and_mantissa)
- **`Math.pow(10, fractionalPart)`** reverses the logarithm to get the mantissa (number between 1 and 10)
- **`(int)` cast** extracts the first digit from the mantissa

---

</details>

**Related Problems:**
> **Note:** There isn't a direct LeetCode problem for "First Digit in Factorial" or "Count Digits in Factorial". However, the following problems use similar mathematical techniques (logarithms, digit manipulation):
> 
> - **[Nth Digit](https://leetcode.com/problems/nth-digit/)** - Find nth digit in infinite sequence (uses logarithmic approach to determine digit position)

---

<a id="11-all-divisors-of-a-number"></a>
## 11. All Divisors of a Number 🔥

Display all the divisors of a given number in ascending order.

**📊 Examples:**
- **Input:** n = 15  
  **Output:** 1 3 5 15
- **Input:** n = 100  
  **Output:** 1 2 4 5 10 20 25 50 100
- **Input:** n = 7  
  **Output:** 1 7

#### 🐌 Naive Solution

**Algorithm:**
1. Iterate from 1 to n.
2. If n is divisible by i, print i as a divisor.

```java
public class Test {
    public static void main(String[] args) {
        int num = 21;
        printDivisors(num);
    }

    private static void printDivisors(int n) {
        for (int i = 1; i <= n; i++) {
            if (n % i == 0) {
                System.out.print(i + " ");
                // Output: 1 3 7 21
            }
        }
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space Complexity:** O(1)

💡 Let us see how can we solve it in time complexity O(√n).

**💡 Key Points:**
1. Divisors always appear in pairs. Example: 30 = (1, 30), (2, 15), (3, 10), (5, 6). So a pair can't have **both** numbers greater than `sqrt(n)`.
2. One of the divisors in every pair is smaller than or equal to `sqrt(n)`.

<img src="img/divisor_pairs_sqrt.png" alt="Divisor Pairs of 36 — symmetry around sqrt(n) optimization" width="700">

#### Optimized Solution (Not in Order)

💡 The below program will give all the divisors but it won't be in ascending order. For 21 it will display 1 21 3 7.

```java
private static void printDivisors(int n) {
    for (int i = 1; i * i <= n; i++) {
        if (n % i == 0) {
            System.out.print(i + " ");
            if (i != n / i) {
                System.out.print(n / i + " ");
            }
        }
    }
}
```

**🔄 Optimized Algorithm Flow:**

**① Loop skeleton — walk `i` only up to √n:**

```mermaid
flowchart LR
    A["Input: n"] --> B["i = 1"]
    B --> C{"i × i <= n?"}
    C -->|Yes| CHECK["Test i as a divisor<br/>(see ②)"]
    CHECK --> H["i++"]
    H --> C
    C -->|No| I["Done"]

    classDef input fill:#0891B2,stroke:#0891B2,color:#fff
    classDef decision fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef process fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A input
    class C decision
    class B,H process
    class CHECK process
    class I success
```

**② Divisor test — every hit yields a *pair* of divisors, `i` and `n/i`:**

```mermaid
flowchart LR
    D{"n % i == 0?"} -->|Yes| E["Print i"]
    E --> F{"i != n/i?"}
    F -->|Yes| G["Print n/i"]
    F -->|No| SKIP["Perfect square —<br/>print once only"]
    D -->|No| SKIP

    classDef decision fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef process fill:#D97706,stroke:#D97706,color:#fff

    class D,F decision
    class E,G,SKIP process
```

> ② is the amber **Test i as a divisor** node of ① expanded; every path in ② falls back to `i++`. The `i != n/i?` guard is the one that catches you in an interview: for a **perfect square** (`n = 36`, `i = 6`) both divisors are the same number, so printing the pair would emit `6` twice.

#### Optimized Solution (In Ascending Order)

To display it in ascending order, we can do this:

```java
private static void printDivisors(int n) {
    int i;
    // print all divisors from 1 [inclusive] to sqrt(n) [exclusive]
    for (i = 1; i * i <= n; i++) {
        if (n % i == 0) {
            System.out.print(i + " ");
        }
    }

    i--;

    // print all divisors from sqrt(n) [inclusive] to n [inclusive]
    for (; i >= 1; i--) {
        if (n % i == 0) {
            System.out.print(n / i + " ");
        }
    }
}
```

**⚡ Time Complexity:** O(√n)    
**💾 Auxiliary Space Complexity:** O(1)

---

<a id="12-greatest-common-divisor-gcd-or-highest-common-factor-hcf"></a>
## 12. Greatest Common Divisor (GCD) or Highest Common Factor (HCF) 🔥🔥

HCF of two or more given numbers is the highest number which exactly divides all the numbers.

**📝 Example:** HCF of 12 and 16?
- Factors of 12: 1, 2, 3, 4, 6, 12
- Factors of 16: 1, 2, 4, 8, 16
- Common factors = 1, 2, 4
- Hence HCF = 4

**📊 Examples:**
- **Input:** a = 4, b = 6  
  **Output:** 2
- **Input:** a = 100, b = 200  
  **Output:** 100
- **Input:** a = 7, b = 13  
  **Output:** 1

#### 🐌 Naive Solution

**Algorithm:**
1. Start from the minimum of a and b.
2. Decrement until a value is found that divides both a and b evenly.
3. Return that value as the GCD.

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(hcf(4, 6));
    }

    private static int hcf(int a, int b) {
        int res = Math.min(a, b);
        while (res > 0) {
            if (a % res == 0 && b % res == 0) {
                return res;
            }
            res--;
        }
        return res;
    }
}
```

**⚡ Time Complexity:** O(min(a, b))    
**💾 Auxiliary Space Complexity:** O(1)

---

### Euclidean Algorithm

**💡 Basic idea:** Let b be smaller than a. gcd(a, b) = gcd(a - b, b). Why?

![Euclidean Algorithm — GCD Steps](img/euclidean_gcd_steps.png)

Let g be the GCD of a and b.  
a = gx, b = gy and GCD(x, y) = 1  
Then (a - b) = g(x - y)

**🔄 Euclidean Algorithm Flow:**

**① The algorithm — Euclid's recurrence, two lines of it:**

```mermaid
flowchart LR
    A["Input: a, b"] --> B{"b == 0?"}
    B -->|Yes| C["Return a<br/>✅ GCD found"]
    B -->|No| D["Return gcd(b, a % b)"]
    D --> B

    classDef input fill:#0891B2,stroke:#0891B2,color:#fff
    classDef decision fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef process fill:#D97706,stroke:#D97706,color:#fff

    class A input
    class B decision
    class C success
    class D process
```

**② Worked trace — `gcd(12, 15)` reaches the base case in four calls:**

```mermaid
flowchart LR
    E["Example: gcd(12, 15)"] --> F["gcd(15, 12)"]
    F --> G["gcd(12, 3)"]
    G --> H["gcd(3, 0)"]
    H --> I["Return 3"]

    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef process fill:#D97706,stroke:#D97706,color:#fff

    class E,F,G,H process
    class I success
```

> Note the first step in ②: `gcd(12, 15) → gcd(15, 12)` because `12 % 15 = 12`. The arguments self-order on the first call, so you never need to sort them yourself. The base case `b == 0` is what makes the recursion terminate — and it terminates fast, in **O(log min(a, b))** steps.

#### Repeated Subtraction Approach

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(hcf(12, 15));
    }

    private static int hcf(int a, int b) {
        while (a != b) {
            if (a > b) {
                a = a - b;
            } else {
                b = b - a;
            }
        }
        return a;
    }
}
```

**📝 Trace for a = 12, b = 15:**
- a = 12, b = 3
- a = 9, b = 3
- a = 6, b = 3
- a = 3, b = 3
- Return 3

#### Optimized Version (Modular Division)

Instead of doing repeated subtraction, we can do modular division. Optimized version of Euclidean algorithm:

```java
private static int hcf(int a, int b) {
    if (b == 0) {
        return a;
    }
    return hcf(b, a % b);
}
```

**📝 Trace for hcf(12, 15):**
- hcf(12, 15)
- hcf(15, 12)
- hcf(12, 3)
- hcf(3, 0)
- => 3

**📝 Trace for hcf(10, 15):**
- hcf(10, 15)
- hcf(15, 10)
- hcf(10, 5)
- hcf(5, 0)
- => 5

**⚡ Time Complexity:** O(log(min(a, b))) because with each recursive call, the size of the numbers involved is effectively halved (or reduced significantly), leading to a logarithmic number of operations.

**🎯 Practice Problem:** [1071 — Greatest Common Divisor of Strings](https://leetcode.com/problems/greatest-common-divisor-of-strings/) — the largest common divisor string has length `gcd(len(str1), len(str2))`; a direct Euclidean-algorithm application.

---

<a id="13-lcm-least-common-multiple-of-two-numbers"></a>
## 13. LCM (Least Common Multiple) of two numbers 🔥

LCM (Least Common Multiple): The LCM of two or more numbers is the smallest number other than zero which is a multiple of each number.

**📝 Example:** LCM of 4 and 6
- Multiple of 4: 4, 8, 12, 16, 20, ...
- Multiple of 6: 6, 12, 18, 24, ...
- Common multiples: 12, 24
- Hence LCM = 12

💡 If both numbers are prime numbers then LCM = multiplication of both numbers.

#### 🐌 Naive Solution

**Algorithm:**
1. Start from the maximum of a and b (the smallest possible LCM).
2. Increment until a value is found that is divisible by both a and b.
3. Return that value as the LCM.

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(lcm(12, 15));
    }

    private static int lcm(int a, int b) {
        int res = Math.max(a, b);
        while (true) {
            if (res % a == 0 && res % b == 0) {
                return res;
            }
            res++;
        }
    }
}
```

**⚡ Time Complexity:** O(a × b – max(a, b))    
**💾 Auxiliary Space Complexity:** O(1)

#### Efficient Solution Using GCD

💡 We can have an efficient solution by using GCD or HCF. As we know, **a × b = gcd(a, b) × lcm(a, b)**.

**🔄 LCM Calculation Flow:**

```mermaid
flowchart TD
    A["Input: a, b"] --> B["Calculate gcd(a, b)"]
    B --> C["lcm = (a × b) / gcd(a, b)"]
    C --> D["Return lcm"]
    
    E["Example: lcm(12, 15)"] --> F["gcd(12, 15) = 3"]
    F --> G["lcm = (12 × 15) / 3 = 60"]
    G --> H["Return 60"]
    
    classDef input fill:#0891B2,stroke:#0891B2,color:#fff
    classDef process fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A input
    class B,C,E process
    class D,H success
```

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(lcm(12, 15));
    }

    private static int lcm(int a, int b) {
        return (a / gcd(a, b)) * b;
    }

    private static int gcd(int a, int b) {
        return b == 0 ? a : gcd(b, a % b);
    }
}
```

**⚡ Time Complexity:** O(log(min(a, b)))    
**💾 Auxiliary Space Complexity:** O(1)

> ⚠️ **Overflow gotcha:** Use `(a / gcd) * b`, **not** `(a * b) / gcd` — the product `a * b` can overflow `int` even when the LCM itself fits. Dividing first keeps the intermediate value small; for very large inputs use `long`.

---

<a id="14-computing-powx-n"></a>
## 14. Computing Pow(x, n) 🔥🔥

For given two numbers x and n, find xⁿ.

**📊 Examples:**
- **Input:** x = 2, n = 3  
  **Output:** 8
- **Input:** x = 3, n = 4  
  **Output:** 81
- **Input:** x = 5, n = 0  
  **Output:** 1
- **Input:** x = 5, n = 1  
  **Output:** 5

**🎯 Problem:** [Pow(x, n)](https://leetcode.com/problems/powx-n/)

🐌 The naive solution is to initialize the result as 1, iterate from 1 to n, and in each iteration `result = result * x`. Time complexity O(n). Let us see how it can be done in O(log n).

**💡 Key Insight:** Assume we want to calculate x⁴⁰ and the result for x²⁰ is known to us then:
- x⁴⁰ can be calculated as x²⁰ × x²⁰
- And x⁴¹ can be calculated as x × x⁴⁰ => x × x²⁰ × x²⁰

Hence pow(x, n) can be calculated as:
- **if `n % 2 == 0`:** `power(x, n/2) × power(x, n/2)`
- **else:** `power(x, n-1) × x` which can be written as `x × power(x, n/2) × power(x, n/2)`

**🔄 Recursive Power Algorithm:**

**① Base cases — the two exponents that need no recursion:**

```mermaid
flowchart LR
    A["Input: x, n"] --> B{"n == 0?"}
    B -->|Yes| C["Return 1"]
    B -->|No| D{"n == 1?"}
    D -->|Yes| E["Return x"]
    D -->|No| REC["Recurse (see ②)"]

    classDef input fill:#0891B2,stroke:#0891B2,color:#fff
    classDef decision fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef process fill:#D97706,stroke:#D97706,color:#fff

    class A input
    class B,D decision
    class C,E success
    class REC process
```

**② Divide and conquer — halve the exponent once, then fix up for odd `n`:**

```mermaid
flowchart LR
    F["half = power(x, n/2)"] --> G["squareOfHalf = half × half"]
    G --> H{"n % 2 == 0?"}
    H -->|Yes| I["Return squareOfHalf"]
    H -->|No| J["Return x × squareOfHalf"]

    classDef decision fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef process fill:#D97706,stroke:#D97706,color:#fff

    class F,G process
    class H decision
    class I,J success
```

> The reason this is **O(log n)** and not O(n) lives in ②: `power(x, n/2)` is called **once** and its result reused via `half × half`. Writing `power(x, n/2) * power(x, n/2)` instead looks equivalent and silently degrades to O(n). The odd branch multiplies one extra `x` back in, since integer division dropped it.

#### Recursive Approach

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(power(3, 5));
    }

    private static long power(int x, int n) {
        if (n == 0) {
            return 1;
        }
        if (n == 1) {
            return x;
        }

        long half = power(x, n / 2);
        long squareOfHalf = half * half;

        return n % 2 == 0 ? squareOfHalf : x * squareOfHalf;
    }
}
```

**⚡ Time Complexity:** O(log n)      
**💾 Space Complexity:** O(log n)

**🎯 Practice Problem:** [326 — Power of Three](https://leetcode.com/problems/power-of-three/) — repeatedly divide by 3; it is a power of three if the result reduces exactly to 1.

---

<a id="15-iterative-power-binary-exponentiation"></a>
## 15. Iterative Power (Binary Exponentiation) 🔥🔥

💡 Let us see the iterative approach to compute the power of a number. It is different from a recursive solution. It will have time complexity O(log n), and space complexity O(1).

**💡 Key Facts:**
- Every number can be written as the sum of powers of 2 (set bits in binary representation). Example: 3¹⁰ = 3⁸ × 3² as 10 = "1010" in binary. Similarly, 3¹⁹ = 3¹⁶ × 3² × 3¹ as 19 = "10011" in binary.
- We can traverse through all bits of a number (from LSB to MSB) in O(log n) time.

![Binary Exponentiation — Bit-by-Bit](img/binary_exponentiation_bits.png)

**To get the bits of number from LSB to MSB:**

```java
while (n > 0) {
    if (n % 2 != 0) {
        // bit is 1
    } else {
        // bit is 0
    }
    n /= 2;
}
```

💡 Every time we find a 1 bit then consider it as a multiplier of the corresponding power of x.

**🔄 Binary Exponentiation Flow:**

**① The algorithm — walk the bits of `n`, squaring `x` at every step:**

```mermaid
flowchart LR
    A["Input: x, n"] --> B["res = 1"]
    B --> C{"n > 0?"}
    C -->|Yes| D{"n % 2 != 0?"}
    D -->|Yes| E["res = res × x"]
    D -->|No| F["x = x × x"]
    E --> F
    F --> G["n = n / 2"]
    G --> C
    C -->|No| H["Return res"]

    classDef input fill:#0891B2,stroke:#0891B2,color:#fff
    classDef process fill:#D97706,stroke:#D97706,color:#fff
    classDef decision fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A input
    class B,E,F,G process
    class C,D decision
    class H success
```

**② Worked trace — `3^5`, where `5 = 101₂` so only two bits contribute:**

```mermaid
flowchart LR
    I["Example: 3^5"] --> J["n=5 (101)"]
    J --> K["bit 0=1: res=1×3=3"]
    K --> L["x=9, n=2"]
    L --> M["bit 1=0: skip"]
    M --> N["x=81, n=1"]
    N --> O["bit 2=1: res=3×81=243"]
    O --> P["Return 243"]

    classDef process fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class I,J,K,L,M,N,O process
    class P success
```

> ② is one pass through ①'s loop per bit of `n`. Read it as `3^5 = 3^(4+1) = 3^4 × 3^1` — the set bits of `101₂` pick which squarings get folded into `res`. `x` is squared on **every** iteration regardless; only the `res × x` multiply is conditional. That is why the cost is the **bit length** of `n`, i.e. O(log n).

#### Basic Implementation

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(power(3, 5));
    }

    private static long power(int x, int n) {
        long res = 1;
        while (n > 0) {
            if (n % 2 != 0) {
                res = res * x;
            }
            x = x * x;
            n /= 2;
        }
        return res;
    }
}
```

**⚡ Time Complexity:** O(log n)      
**💾 Space Complexity:** O(1)

<details>
<summary>Explanation & Example</summary>

### How Binary Exponentiation Works

This algorithm efficiently computes `x^n` by using the **binary representation** of `n`. Instead of multiplying `x` by itself `n` times (O(n)), we break down `n` into powers of 2 and combine them (O(log n)).

#### Key Insight

Any number can be expressed as a sum of powers of 2:
- `5 = 4 + 1 = 2² + 2⁰` → binary: `101`
- `10 = 8 + 2 = 2³ + 2¹` → binary: `1010`
- `19 = 16 + 2 + 1 = 2⁴ + 2¹ + 2⁰` → binary: `10011`

Therefore: `x^n = x^(sum of powers of 2) = product of x^(each power of 2)`

#### Algorithm Steps

1. **Initialize:** `res = 1` (identity for multiplication)
2. **While `n > 0`:**
   - If the **current bit is 1** (LSB): multiply `res` by current `x`
   - **Square `x`** (prepares for next bit position: x¹ → x² → x⁴ → x⁸ → ...)
   - **Right-shift `n`** (move to next bit: `n /= 2`)

#### Example: Calculate `3^5`

**Step 1:** Convert 5 to binary
```
5 in binary = 101 (from right to left: 1, 0, 1)
              ↑   ↑   ↑
            bit0 bit1 bit2
```

**Step 2:** Trace through the algorithm

| Iteration | n (binary) | n % 2 | Bit | Action | x | res |
|-----------|------------|-------|-----|--------|---|-----|
| Initial   | 5 (101)    | -     | -   | -      | 3 | 1   |
| 1         | 5 (101)    | 1     | 1   | res *= x | 3 | 1 × 3 = 3 |
|           |            |       |     | x = x² | 9 | 3 |
|           |            |       |     | n /= 2 | 9 | 3 |
| 2         | 2 (10)     | 0     | 0   | (skip) | 9 | 3 |
|           |            |       |     | x = x² | 81 | 3 |
|           |            |       |     | n /= 2 | 81 | 3 |
| 3         | 1 (1)      | 1     | 1   | res *= x | 81 | 3 × 81 = 243 |
|           |            |       |     | x = x² | 6561 | 243 |
|           |            |       |     | n /= 2 | 6561 | 243 |
| **Result** | **0**     | -     | -   | -      | - | **243** |

**Step 3:** Verify the calculation
```
3^5 = 3^(4+1) = 3^4 × 3^1 = 81 × 3 = 243 ✓
```

**Mathematical breakdown:**
- Binary `101` means: bit 0 = 1, bit 1 = 0, bit 2 = 1
- We use: 3^(2⁰) × 3^(2²) = 3¹ × 3⁴ = 3 × 81 = 243

**Why does `x` change? (Line 1334)**

The `x = x * x` operation **squares `x`** in every iteration. This is crucial because:

1. **Each bit position represents a different power of 2:**
   - Bit 0 (LSB) → 2⁰ = 1 → we need x¹
   - Bit 1 → 2¹ = 2 → we need x²
   - Bit 2 → 2² = 4 → we need x⁴
   - Bit 3 → 2³ = 8 → we need x⁸

2. **By squaring `x` each iteration, we prepare it for the next bit:**
   - Initially: `x = 3` (represents 3¹ for bit 0)
   - After 1st iteration: `x = 9` (represents 3² for bit 1)
   - After 2nd iteration: `x = 81` (represents 3⁴ for bit 2)
   - After 3rd iteration: `x = 6561` (represents 3⁸ for bit 3)

3. **This is why `x` changes from 3 → 9 → 81 → 6561:**
   - We're building up the powers: x¹, x², x⁴, x⁸, x¹⁶, ...
   - When we encounter a bit that's 1, we multiply `res` by the current `x` value
   - Then we square `x` to prepare for the next bit position

**Note:** The `n /= 2` operation (line 1335) only changes `n`, not `x`. After `x = x²`, `x` remains 9 until the next iteration where it gets squared again.

#### Example: Calculate `2^10`

**Step 1:** Convert 10 to binary
```
10 in binary = 1010 (from right to left: 0, 1, 0, 1)
               ↑   ↑   ↑   ↑
            bit0 bit1 bit2 bit3
```

**Step 2:** Trace through the algorithm

| Iteration | n (binary) | n % 2 | Bit | Action | x | res |
|-----------|------------|-------|-----|--------|---|-----|
| Initial   | 10 (1010)  | -     | -   | -      | 2 | 1   |
| 1         | 10 (1010)  | 0     | 0   | (skip) | 2 | 1   |
|           |            |       |     | x = x² | 4 | 1 |
|           |            |       |     | n /= 2 | 4 | 1 |
| 2         | 5 (101)    | 1     | 1   | res *= x | 4 | 1 × 4 = 4 |
|           |            |       |     | x = x² | 16 | 4 |
|           |            |       |     | n /= 2 | 16 | 4 |
| 3         | 2 (10)     | 0     | 0   | (skip) | 16 | 4 |
|           |            |       |     | x = x² | 256 | 4 |
|           |            |       |     | n /= 2 | 256 | 4 |
| 4         | 1 (1)      | 1     | 1   | res *= x | 256 | 4 × 256 = 1024 |
|           |            |       |     | x = x² | 65536 | 1024 |
|           |            |       |     | n /= 2 | 0 | 1024 |
| **Result** | **0**     | -     | -   | -      | - | **1024** |

**Verification:**
```
2^10 = 2^(8+2) = 2^8 × 2^2 = 256 × 4 = 1024 ✓
```

### Why This Works

- **`n % 2 != 0`** checks if the **least significant bit (LSB)** is 1
- **`x = x * x`** squares `x`, preparing it for the next bit position (x → x² → x⁴ → x⁸ → ...)
- **`n /= 2`** right-shifts `n`, moving to the next bit
- Each iteration processes one bit, so we only need **O(log n)** iterations

### Efficiency Comparison

- **Naive approach:** `x * x * x * ... * x` (n times) → **O(n)** multiplications
- **Binary exponentiation:** Process bits of n → **O(log n)** multiplications

For `3^1000`:
- Naive: 1000 multiplications
- Binary: ~10 multiplications (log₂(1000) ≈ 10)

---

</details>

#### With Modular Arithmetic

💡 If the result needs to be modular (e.g., 10⁷) then we can do as follows:

```java
public class Test {
    private static final int MOD = 10000000;
    
    public static void main(String[] args) {
        System.out.println(power(3, 5));
    }

    private static long power(int x, int n) {
        long res = 1;
        while (n > 0) {
            if (n % 2 != 0) {
                res = (res * x) % MOD;
            }
            x = (x * x) % MOD;
            n /= 2;
        }
        return res;
    }
}
```

**🎯 Practice Problem:** [Super Pow](https://leetcode.com/problems/super-pow/) — modular exponentiation where the exponent is a huge number given as a digit array. ⚠️ *Low priority — niche; skip for Tier-1 product companies, focus on LC 50 Pow(x, n).*

#### ➖ Handling Negative Exponents

💡 To handle the case when N can be negative:

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(power(3, 5)); // Expected output: 243
        System.out.println(power(3, -2));
        // Expected output: 0.1111111111111111 (which is 1/9)
    }

    private static double power(int x, int n) {
        double res = 1.0;
        if (x == 1.0) {
            return x;
        }
        if (x == -1.0) {
            return n % 2 == 0 ? -x : x;
        }
        if (n == Integer.MIN_VALUE) {
            return 0.00000;
        }
        int absN = Math.abs(n); // absolute value of n
        while (absN > 0) {
            if (absN % 2 != 0) {
                res *= x;
            }
            x = x * x;
            absN /= 2;
        }
        return n < 0 ? 1 / res : res;
    }
}
```

**Also see:**
- [Binary Exponentiation of Matrix](08_Matrix.md#binary-exponentiation-of-matrix)
- [Fibonacci Number Using Matrix Exponentiation](08_Matrix.md#fibonacci-number-using-matrix-exponentiation)

---

<a id="16-quick-reference--all-practice-problems"></a>
## 16. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode** and **GeeksforGeeks** problem referenced in this document, organized by topic with difficulty and relevance.

The table contains **13 problems** organized into **4 category sections** matching the document structure:

| Category | Problems | Topics Covered |
|:---|:---:|:---|
| 🟢 **Fundamentals** | 2 | AP/GP, Digit Math |
| 🔵 **Number Theory** | 4 | Primes, Sieve, Divisors, Factors |
| 🔴 **Factorial & Digits** | 3 | Count Digits, Palindrome, Trailing Zeros |
| 🟣 **Arithmetic (GCD / LCM / Power)** | 4 | GCD, Pow(x,n), Powers, Modular Exp |

### 🟢 Fundamentals

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [Sum of First N Terms](https://www.geeksforgeeks.org/problems/sum-of-first-n-terms5843/1) | GFG | 🟢 Basic | [§2a AP & GP](#a-arithmetic-and-geometric-progressions) | 🔵 Low — Basic AP application |
| 2 | [Nth Digit](https://leetcode.com/problems/nth-digit/) | LC | 🟡 Medium | [§2a AP & GP](#a-arithmetic-and-geometric-progressions) | 🟡 Medium — Digit math |

### 🔵 Number Theory

| # | Problem | Platform | Difficulty | Section | Relevance | Revision |
|:---:|:---|:---:|:---:|:---|:---:|:---:|
| 3 | [Count Primes](https://leetcode.com/problems/count-primes/) | LC | 🟡 Medium | [§7 Sieve of Eratosthenes](#7-sieve-of-eratosthenes) | 🔥 Very High — Sieve is must-know |  |
| 4 | [Perfect Number](https://leetcode.com/problems/perfect-number/) | LC | 🟢 Easy | [§2d Factors](#d-factors) | 🔵 Low — Divisor-sum check, rarely asked |  |
| 5 | [Self Dividing Numbers](https://leetcode.com/problems/self-dividing-numbers/) | LC | 🟢 Easy | [§2d Factors](#d-factors) | 🔵 Low — Easy warmup only |  |
| 6 | [Ugly Number](https://leetcode.com/problems/ugly-number/) | LC | 🟢 Easy | [§2d Factors](#d-factors) | 🟡 Medium — Prime factor check |  |

### 🔴 Factorial & Digits

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 7 | [Count the Digits That Divide a Number](https://leetcode.com/problems/count-the-digits-that-divide-a-number/) | LC | 🟢 Easy | [§3 Count Digits](#3-count-digits-in-a-number) | 🔵 Low — Basic warmup |
| 8 | [Palindrome Number](https://leetcode.com/problems/palindrome-number/) | LC | 🟢 Easy | [§4 Palindrome Check](#4-palindrome-number-check) | 🟡 Medium — Common warmup |
| 9 | [Factorial Trailing Zeroes](https://leetcode.com/problems/factorial-trailing-zeroes/) | LC | 🟡 Medium | [§9 Trailing Zeros](#9-trailing-zeros-in-factorial) | ⭐ High — Tricky math |

### 🟣 Arithmetic (GCD / LCM / Power)

| # | Problem | Platform | Difficulty | Section | Relevance | Revision |
|:---:|:---|:---:|:---:|:---|:---:|:---:|
| 10 | [GCD of Strings](https://leetcode.com/problems/greatest-common-divisor-of-strings/) | LC | 🟢 Easy | [§12 GCD](#12-greatest-common-divisor-gcd-or-highest-common-factor-hcf) | ⭐ High — Euclidean GCD applied |  |
| 11 | [Pow(x, n)](https://leetcode.com/problems/powx-n/) | LC | 🟡 Medium | [§14 Computing Pow(x, n)](#14-computing-powx-n) | 🔥🔥 Very High — Classic binary exponentiation | |
| 12 | [Power of Three](https://leetcode.com/problems/power-of-three/) | LC | 🟢 Easy | [§14 Computing Pow(x, n)](#14-computing-powx-n) | 🟡 Medium — Power-of-k check |  |
| 13 | [Super Pow](https://leetcode.com/problems/super-pow/) | LC | 🟡 Medium | [§15 Binary Exponentiation](#15-iterative-power-binary-exponentiation) | 🔵 Low — Niche; skip for Tier-1 |  |

---

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  :  8 problems  ████████████████░░░░░░░░░  (62%)
🟡 Medium        :  5 problems  ██████████░░░░░░░░░░░░░░░  (38%)
─────────────────────────────
📌 Total         : 13 problems
🔗 LeetCode      : 12 problems
🔗 GeeksforGeeks :  1 problem
```

> 💡 **Tip:** Start with **Palindrome Number** and **Count Digits** to build foundations. Then progress to **Count Primes** (Sieve), **Binary Exponentiation** (§15), and **Factorial Trailing Zeroes** for interview readiness.

---

<a id="17-section-coverage-tracker"></a>