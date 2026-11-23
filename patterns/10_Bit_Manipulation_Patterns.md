# Bit Manipulation Patterns ⚡

> **Source:** [LeetCode Discuss — All About Bit Manipulation](https://leetcode.com/discuss/general-discussion/1073221/All-about-Bit-Manipulation)  
> **Priority:** ⚡ M — occasionally asked; good differentiator for senior roles  
> **Cross-ref:** `dsa-algo/02_Bit_Operations.md`

---

## Table of Contents

1. [Core Bit Tricks Cheatsheet](#1-core-bit-tricks-cheatsheet)
2. [Pattern 1 — XOR Magic](#2-pattern-1--xor-magic)
3. [Pattern 2 — Bit Masking / Subset Enumeration](#3-pattern-2--bit-masking--subset-enumeration)
4. [Pattern 3 — Count / Check Bits](#4-pattern-3--count--check-bits)
5. [Pattern 4 — Bit DP](#5-pattern-4--bit-dp)
6. [Pattern 5 — Bit Tricks for Ranges](#6-pattern-5--bit-tricks-for-ranges)
7. [Quick Identification Guide](#7-quick-identification-guide)
8. [Problem List](#8-problem-list)

---

## 1. Core Bit Tricks Cheatsheet

```java
// ─── Basic operations ───────────────────────────────────────────
x & (x - 1)       // clear lowest set bit       → used to count set bits
x & (-x)          // isolate lowest set bit      → LSB only
x | (x - 1)       // set all bits after LSB
x ^ x             // = 0 (XOR with itself)
x ^ 0             // = x (XOR with 0)
a ^ b ^ a         // = b (XOR cancels duplicates)

// ─── Check / Set / Clear / Toggle ───────────────────────────────
(x >> i) & 1      // check bit i
x | (1 << i)      // set bit i
x & ~(1 << i)     // clear bit i
x ^ (1 << i)      // toggle bit i

// ─── Power of 2 ─────────────────────────────────────────────────
x > 0 && (x & (x-1)) == 0    // is power of 2?
Integer.bitCount(x)           // count set bits (Brian Kernighan built-in)
Integer.highestOneBit(x)      // highest set bit
Integer.numberOfTrailingZeros(x)

// ─── Arithmetic ─────────────────────────────────────────────────
x >> 1            // x / 2 (arithmetic right shift, preserves sign)
x << 1            // x * 2
x >>> 1           // unsigned right shift (fills with 0)
(x + y) >> 1      // average without overflow
```

---

## 2. Pattern 1 — XOR Magic

**Key properties:**
- `a ^ a = 0`
- `a ^ 0 = a`
- XOR is commutative and associative
- All pairs cancel → only the unique element remains

```java
// Single Number — LC 136
// XOR all numbers: pairs cancel, single survives
int singleNumber(int[] nums) {
    int xor = 0;
    for (int n : nums) xor ^= n;
    return xor;
}

// Single Number II — LC 137 (every element appears 3x except one)
// Count bits mod 3: if count%3 == 1, that bit belongs to the single number
int singleNumber(int[] nums) {
    int ones = 0, twos = 0;
    for (int n : nums) {
        ones = (ones ^ n) & ~twos;
        twos = (twos ^ n) & ~ones;
    }
    return ones;
}

// Find Two Non-Repeating — xor all, find differing bit, split into two groups
int[] singleNumbers(int[] nums) {
    int xor = 0;
    for (int n : nums) xor ^= n;    // xor = a ^ b
    int diffBit = xor & (-xor);     // isolate any differing bit
    int a = 0;
    for (int n : nums) if ((n & diffBit) != 0) a ^= n;
    return new int[]{a, xor ^ a};
}
```

**XOR for finding corrupt/missing element:** XOR all array values with all expected values [1..n]. The result is the XOR of the missing and duplicate elements.

<details>
<summary><b>💡 Java Solution — Find Duplicate (Bit Counting, LC 287 variant)</b></summary>

```java
// Find duplicate using XOR + bit counting (alternative to Floyd's)
// For each bit position, count bits in array vs expected [1..n]
// If array count > expected count → duplicate has that bit set
int findDuplicate(int[] nums) {
    int n = nums.length - 1;
    int duplicate = 0;
    for (int bit = 0; bit < 32; bit++) {
        int arrayCount = 0, expectedCount = 0;
        for (int num : nums) if ((num >> bit & 1) == 1) arrayCount++;
        for (int i = 1; i <= n; i++) if ((i >> bit & 1) == 1) expectedCount++;
        if (arrayCount > expectedCount) duplicate |= (1 << bit);
    }
    return duplicate;
}
```

---

</details>
<br/>

**Canonical problems:**
| # | Problem | Difficulty |
|---|---------|-----------|
| [LC 136](https://leetcode.com/problems/single-number/) | Single Number 🔥🔥 | Easy |
| [LC 137](https://leetcode.com/problems/single-number-ii/) | Single Number II 🔥 | Medium |
| [LC 260](https://leetcode.com/problems/single-number-iii/) | Single Number III 🔥 | Medium |
| [LC 268](https://leetcode.com/problems/missing-number/) | Missing Number 🔥🔥 | Easy |
| [LC 371](https://leetcode.com/problems/sum-of-two-integers/) | Sum of Two Integers 🔥🔥 | Medium |
| [LC 1720](https://leetcode.com/problems/decode-xored-array/) | Decode XORed Array ⚡ | Easy |

<details>
<summary><b>💡 Java Solution — Sum of Two Integers (LC 371)</b></summary>

```java
// LC 371 — Sum of Two Integers (no + or - operator)
// carry = AND of bits shifted left; XOR gives sum without carry
// Java note: int is always 32-bit, loop terminates naturally (no mask needed unlike Python)
int getSum(int a, int b) {
    while (b != 0) {
        int carry = (a & b) << 1;  // carry bits
        a = a ^ b;                  // sum without carry
        b = carry;                  // carry to add in next iteration
    }
    return a;
}
// Note: For subtraction: a - b = a + (~b + 1) = getSum(a, getSum(~b, 1))
```

---

</details>
<br/>

---

## 3. Pattern 2 — Bit Masking / Subset Enumeration

**When to use:** Enumerate all subsets of N elements. Each bitmask from `0` to `2^N - 1` represents a subset.

```java
// Enumerate all subsets of array using bitmasks
int n = nums.length;
for (int mask = 0; mask < (1 << n); mask++) {
    List<Integer> subset = new ArrayList<>();
    for (int i = 0; i < n; i++) {
        if ((mask >> i & 1) == 1) subset.add(nums[i]);
    }
    // process subset
}

// Check if subset (mask2) is a subset of (mask1)
boolean isSubset(int mask1, int mask2) {
    return (mask1 & mask2) == mask2;
}

// Enumerate all submasks of mask (important for DP on subsets)
for (int sub = mask; sub > 0; sub = (sub - 1) & mask) {
    // process sub
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 78](https://leetcode.com/problems/subsets/) | Subsets (bitmask approach) 🔥🔥 | Each mask 0..(2^n-1) is a subset |
| [LC 1986](https://leetcode.com/problems/minimum-number-of-work-sessions-to-finish-the-tasks/) | Minimum Work Sessions ⚡ | Bitmask DP on task sets |
| [LC 847](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) | Shortest Path Visiting All Nodes ⚡ | BFS with (node, visitedMask) state |
| [LC 1434](https://leetcode.com/problems/number-of-ways-to-wear-different-hats-to-each-other/) | Ways to Wear Different Hats 💤 | DP over person-bitmask |
| [LC 1239](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/) | Max Length of Concatenated String with Unique Chars 🔥🔥 | Represent each string as 26-bit mask; check overlap with AND |

<details>
<summary><b>💡 Java Solution — Max Length of Concatenated String with Unique Chars (LC 1239)</b></summary>

```java
// LC 1239 — Maximum Length of Concatenated String with Unique Characters
// Key: represent each string as a 26-bit bitmask
// Two strings can concatenate if (mask1 & mask2) == 0 (no shared chars)
int maxLength(List<String> arr) {
    List<Integer> masks = new ArrayList<>();
    masks.add(0); // empty string
    int result = 0;
    for (String s : arr) {
        int mask = 0;
        boolean valid = true;
        for (char c : s.toCharArray()) {
            int bit = 1 << (c - 'a');
            if ((mask & bit) != 0) { valid = false; break; } // duplicate in s itself
            mask |= bit;
        }
        if (!valid) continue;
        // Try combining with all existing masks
        int size = masks.size();
        for (int i = 0; i < size; i++) {
            if ((masks.get(i) & mask) == 0) { // no overlap
                int combined = masks.get(i) | mask;
                masks.add(combined);
                result = Math.max(result, Integer.bitCount(combined));
            }
        }
    }
    return result;
}
```

---

</details>
<br/>

---

## 4. Pattern 3 — Count / Check Bits

```java
// Count set bits (Brian Kernighan's algorithm)
int countBits(int n) {
    int count = 0;
    while (n != 0) { n &= (n - 1); count++; }  // clear lowest set bit
    return count;
}

// Count bits for all numbers 0..n — LC 338
int[] countBits(int n) {
    int[] dp = new int[n + 1];
    for (int i = 1; i <= n; i++)
        dp[i] = dp[i >> 1] + (i & 1);   // dp[i] = dp[i/2] + last bit
    return dp;
}

// Reverse bits — LC 190
int reverseBits(int n) {
    int result = 0;
    for (int i = 0; i < 32; i++) {
        result = (result << 1) | (n & 1);
        n >>= 1;
    }
    return result;
}

// Number of 1 Bits — LC 191
int hammingWeight(int n) {
    int count = 0;
    while (n != 0) { n &= (n - 1); count++; }
    return count;
}
```

**Canonical problems:**
| # | Problem | Difficulty |
|---|---------|-----------|
| [LC 338](https://leetcode.com/problems/counting-bits/) | Counting Bits 🔥🔥 | Easy |
| [LC 191](https://leetcode.com/problems/number-of-1-bits/) | Number of 1 Bits 🔥🔥 | Easy |
| [LC 190](https://leetcode.com/problems/reverse-bits/) | Reverse Bits 🔥🔥 | Easy |
| [LC 231](https://leetcode.com/problems/power-of-two/) | Power of Two 🔥 | Easy |
| [LC 461](https://leetcode.com/problems/hamming-distance/) | Hamming Distance 🔥 | Easy |
| [LC 421](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) | Maximum XOR of Two Numbers ⚡ | Medium |

---

## 5. Pattern 4 — Bit DP

**When to use:** Bitmask DP on small sets (N ≤ 20), where state = which elements have been "used."

```java
// Travelling Salesman / Shortest Path Visiting All Nodes
// dp[mask][i] = min cost to visit all nodes in mask, ending at node i
int n = graph.length;
int[][] dp = new int[1 << n][n];
for (int[] row : dp) Arrays.fill(row, Integer.MAX_VALUE / 2);
for (int i = 0; i < n; i++) dp[1 << i][i] = 0;

for (int mask = 1; mask < (1 << n); mask++) {
    for (int u = 0; u < n; u++) {
        if ((mask >> u & 1) == 0) continue;
        for (int v = 0; v < n; v++) {
            if ((mask >> v & 1) == 1) continue;
            int newMask = mask | (1 << v);
            dp[newMask][v] = Math.min(dp[newMask][v], dp[mask][u] + dist[u][v]);
        }
    }
}
```

**Canonical problems:**
| # | Problem | Difficulty |
|---|---------|-----------|
| [LC 847](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) | Shortest Path Visiting All Nodes ⚡ | Hard |
| [LC 1986](https://leetcode.com/problems/minimum-number-of-work-sessions-to-finish-the-tasks/) | Minimum Work Sessions ⚡ | Medium |
| [LC 2305](https://leetcode.com/problems/fair-distribution-of-cookies/) | Fair Distribution of Cookies ⚡ | Medium |

---

## 6. Pattern 5 — Bit Tricks for Ranges

**When to use:** Problems involving bitwise AND/OR over a range of numbers.

**Key insight for AND of range:** All numbers in [left, right] share only their common bit prefix. Find it by right-shifting both until they're equal.

```java
// Common prefix trick — AND of all numbers in [left, right]
int rangeBitwiseAnd(int left, int right) {
    int shift = 0;
    while (left != right) {
        left >>= 1;
        right >>= 1;
        shift++;
    }
    return left << shift;
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 201](https://leetcode.com/problems/bitwise-and-of-numbers-range/) | Bitwise AND of Numbers Range 🔥 | Find common prefix by right-shifting both until equal |

---

## 7. Quick Identification Guide

```
"find unique element; all others appear twice"      → XOR all (Pattern 1)
"find unique; others appear 3x"                     → XOR with ones/twos (Pattern 1)
"missing number in range"                           → XOR 0..n with array
"power of 2 check"                                  → x & (x-1) == 0
"count set bits"                                    → Brian Kernighan / Integer.bitCount
"enumerate all subsets of ≤20 elements"             → Bitmask iteration (Pattern 2)
"visit all nodes / items exactly once (small N)"    → Bitmask DP (Pattern 4)
"reverse bits / manipulate binary representation"   → Pattern 3
"add two integers without + or - operator"          → XOR for sum, AND<<1 for carry (LC 371)
"max length string concatenation, all unique chars" → 26-bit bitmask per string, check overlap (LC 1239)
"bitwise AND of all numbers in range [L, R]"        → Common prefix trick (LC 201)
"find duplicate in array using bits"                → Bit counting per position (LC 287 variant)
```

---

## 8. Problem List

### NeetCode 150 — Bit Manipulation Set
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 136](https://leetcode.com/problems/single-number/) | Single Number 🔥🔥 | Easy | XOR |
| [LC 191](https://leetcode.com/problems/number-of-1-bits/) | Number of 1 Bits 🔥🔥 | Easy | Count bits |
| [LC 338](https://leetcode.com/problems/counting-bits/) | Counting Bits 🔥🔥 | Easy | Bit DP |
| [LC 190](https://leetcode.com/problems/reverse-bits/) | Reverse Bits 🔥🔥 | Easy | Bit ops |
| [LC 268](https://leetcode.com/problems/missing-number/) | Missing Number 🔥🔥 | Easy | XOR |
| [LC 371](https://leetcode.com/problems/sum-of-two-integers/) | Sum of Two Integers 🔥🔥 | Medium | Bit addition |
| [LC 7](https://leetcode.com/problems/reverse-integer/) | Reverse Integer ⚡ | Easy | Overflow check with `Integer.MAX_VALUE / 10` |
