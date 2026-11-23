# 🚀 LeetCode Daily Challenge - Bit Manipulation

## 1. Table of Contents
| Title | Difficulty | Topic | Link | Relevance |
| :--- | :---: | :---: | :---: | :---: |
| [1. Add Binary](#2-add-binary) | 🟢 Easy | Bit Manipulation | [🔗](https://leetcode.com/problems/add-binary/) | High |
| [2. Plus One](#3-plus-one) | 🟢 Easy | Array / Math | [🔗](https://leetcode.com/problems/plus-one/) | Medium |
| [3. Multiply Strings](#4-multiply-strings) | 🟡 Medium | String / Math | [🔗](https://leetcode.com/problems/multiply-strings/) | High |
| [4. Apply Discount to Prices](#5-apply-discount-to-prices) | 🟡 Medium | String / Math | [🔗](https://leetcode.com/problems/apply-discount-to-prices/) | Medium |

---

## 2. Add Binary

> **Difficulty**: Easy 🟢  
> **Topic**: Bit Manipulation 🏷️  
> **Link**: [LC 67 - Add Binary](https://leetcode.com/problems/add-binary/) 🔗

### 📝 Problem Statement

Given two binary strings `a` and `b`, return *their sum as a binary string*.

### 💡 Examples

**Example 1:**
```text
Input: a = "11", b = "1"
Output: "100"
```

**Example 2:**
```text
Input: a = "1010", b = "1011"
Output: "10101"
```

### 🛑 Constraints
- `1 <= a.length, b.length <= 10^4`
- `a` and `b` consist only of `'0'` or `'1'` characters.
- Each string does not contain leading zeros except for the zero itself.

### 🧠 Intuition & Approach

The problem asks us to add two binary strings. This is similar to standard decimal addition where we align numbers to the right and add digits column by column, carrying over any excess value.

**Key Steps:**
1.  **Two Pointers**: We start from the end of both strings (least significant bit) using two pointers.
2.  **Carry Handling**: We maintain a `carry` variable to store the carry-over from the previous position.
3.  **Iteration**: We loop until we have processed both strings and there is no remaining carry.
4.  **Summation**:
    - At each step, we calculate `currentSum` = `digitA` + `digitB` + `carry`.
    - The new digit to append is `currentSum % 2`.
    - The new carry is `currentSum / 2`.
5.  **Result Construction**: Since we are appending digits from least significant to most significant, the result will be reversed. We need to reverse it back at the end.

This approach simulates the hardware adder logic!

### 💻 Code Implementation

<details><summary><b>🔽 Show Code & Explanation</b></summary>

```java
class Solution {
    /**
     * Adds two binary strings and returns the result as a binary string.
     * 
     * @param a The first binary string.
     * @param b The second binary string.
     * @return The sum of the two binary strings.
     */
    public String addBinary(String a, String b) {
        StringBuilder result = new StringBuilder();
        
        // Initialize pointers to the end of each string
        int pointerA = a.length() - 1;
        int pointerB = b.length() - 1;
        
        // Initialize carry to 0
        int carry = 0;

        // Loop until both strings are processed and no carry remains
        while (pointerA >= 0 || pointerB >= 0 || carry == 1) {
            int currentSum = carry; // Start with the carry from the previous position

            // If pointerA is valid, add the digit from string 'a'
            if (pointerA >= 0) {
                currentSum += a.charAt(pointerA--) - '0'; // Convert char to int
            }

            // If pointerB is valid, add the digit from string 'b'
            if (pointerB >= 0) {
                currentSum += b.charAt(pointerB--) - '0'; // Convert char to int
            }

            // Append the least significant bit of the sum (0 or 1)
            result.append(currentSum % 2);

            // Update the carry for the next position (0 or 1)
            carry = currentSum / 2;
        }

        // The result is currently in reverse order (LSB to MSB), so reverse it
        return result.reverse().toString();
    }
}
```

</details>

### ⏳ Complexity Analysis
- **Time Complexity**: `O(max(N, M))`, where `N` and `M` are the lengths of strings `a` and `b`. We iterate through the strings once.
- **Space Complexity**: `O(max(N, M))`, to store the result in the `StringBuilder`.

### 🎓 Interview Relevance

**Verdict**: High Relevance

1.  **Simulation Pattern 🏗️**: This logic—iterating backwards, tracking a carry, and handling different lengths—is foundational. It appears in:

| Problem | Difficulty | Topic |
| :--- | :---: | :---: |
| [LC 415 - Add Strings](https://leetcode.com/problems/add-strings/) | 🟢 Easy | String/Math |
| [LC 2 - Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) | 🟡 Medium | LinkedList |
| [LC 66 - Plus One](https://leetcode.com/problems/plus-one/) | 🟢 Easy | Array/Math |
| [LC 43 - Multiply Strings](https://leetcode.com/problems/multiply-strings/) | 🟡 Medium | String/Math |

2.  **Clean Code Signal 🧹**: Writing a **single loop** to handle both strings and the carry (instead of 3 separate loops) demonstrates strong coding hygiene and DRY principles.
    - Junior Approach: Writing 3 separate loops (one for both strings, one for the remaining part of a, one for the remaining part of b).
    - Senior/Strong Approach: Writing a single while loop that handles `i >= 0`, `j >= 0`, and `carry` all at once (like in your solution). This demonstrates you can write DRY (Don't Repeat Yourself) code.

3.  **Edge Case Mastery 🧪**: It tests if you remember the "final carry" condition (`carry == 1` in the while loop). Forgetting this is a very common bug.

4.  **Big Integer Arithmetic**: You cannot simply parse these strings to Integers because the length can be $10^4$, causing overflow. This tests your ability to handle arbitrary-precision arithmetic.

---

## 3. Plus One

> **Difficulty**: Easy 🟢  
> **Topic**: Array / Math 🏷️  
> **Link**: [LC 66 - Plus One](https://leetcode.com/problems/plus-one/) 🔗

### 📝 Problem Statement

You are given a **large integer** represented as an integer array `digits`, where each `digits[i]` is the `ith` digit of the integer. The digits are ordered from most significant to least significant in left-to-right order. The large integer does not contain any leading `0`'s.

Increment the large integer by one and return *the resulting array of digits*.

### 💡 Examples

**Example 1:**
```text
Input: digits = [1,2,3]
Output: [1,2,4]
Explanation: The array represents the integer 123. Incrementing by one gives 123 + 1 = 124.
```

**Example 2:**
```text
Input: digits = [9]
Output: [1,0]
Explanation: The array represents the integer 9. Incrementing by one gives 9 + 1 = 10.
```

### 🛑 Constraints
- `1 <= digits.length <= 100`
- `0 <= digits[i] <= 9`
- `digits` does not contain any leading `0`'s.

### 🧠 Intuition & Approach

This is a classic simulation problem related to addition with carry.

**Key Steps:**
1.  **Iterate Backwards**: Start from the last digit (least significant).
2.  **Simple Increment**: If the digit is less than 9, just increment it and return the array immediately. No further carry is needed.
3.  **Carry Handling**: If the digit is 9, it becomes 0, and we continue the loop to the next left digit (effectively carrying over a 1).
4.  **Final Carry**: If we finish the loop and haven't returned, it means all digits were 9s (e.g., `999` -> `000`). We need to resize the array to length `N+1` and set the first digit to `1` (result `1000`).

### 💻 Code Implementation

<details><summary><b>🔽 Show Code & Explanation</b></summary>

```java
class Solution {
    /**
     * Increments the large integer represented by the digits array by one.
     * 
     * @param digits The array of digits.
     * @return The resulting array of digits.
     */
    public int[] plusOne(int[] digits) {
        // Start from the last digit (least significant)
        for (int i = digits.length - 1; i >= 0; i--) {
            // If the current digit is less than 9, just increment and return
            if (digits[i] < 9) {
                digits[i]++;
                return digits;
            }
            // If digit is 9, it becomes 0 (carry propagates to next iteration)
            digits[i] = 0;
        }

        // If we reach here, it means all digits were 9 (e.g., 999 -> 000)
        // We need a new array with one extra size (e.g., 1000)
        int[] ans = new int[digits.length + 1];
        ans[0] = 1; // The rest are initialized to 0 by default
        return ans;
    }
}
```

</details>

### ⏳ Complexity Analysis
- **Time Complexity**: `O(N)`, where `N` is the number of digits. In the worst case (all 9s), we iterate mostly once.
- **Space Complexity**: `O(N)` or `O(1)`. `O(1)` if we ignore the output array, but `O(N)` if resizing is needed for the all-9s case.

### 🎓 Interview Relevance

**Verdict**: Medium Relevance

1.  **Pattern**: This is a simplified version of the **Addition** pattern (like Add Binary/Add Two Numbers) but optimized for the "+1" special case. 
2.  **Edge Case Mastery 🧪**: The "all 9s" case (e.g., `999` -> `1000`) is the primary trap. Most candidates forget to resize the array.

---

## 4. Multiply Strings

> **Difficulty**: Medium 🟡  
> **Topic**: String / Math 🏷️  
> **Link**: [LC 43 - Multiply Strings](https://leetcode.com/problems/multiply-strings/) 🔗

### 📝 Problem Statement

Given two non-negative integers `num1` and `num2` represented as strings, return the product of `num1` and `num2`, also represented as a string.

**Note**: You must not use any built-in BigInteger library or convert the inputs to integer directly.

### 💡 Examples

**Example 1:**
```text
Input: num1 = "2", num2 = "3"
Output: "6"
```

**Example 2:**
```text
Input: num1 = "123", num2 = "456"
Output: "56088"
```

### 🛑 Constraints
- `1 <= num1.length, num2.length <= 200`
- `num1` and `num2` consist of digits only.
- Both `num1` and `num2` do not contain any leading zero, except the number 0 itself.

### 🧠 Intuition & Approach

This problem simulates standard manual multiplication taught in elementary school.

**Why `i + j` and `i + j + 1`?** 🧮
- When we multiply a digit at position `i` (from left) and `j` (from left), we are essentially multiplying `num1[i] * 10^(m-1-i)` and `num2[j] * 10^(n-1-j)`.
- The product involves `10^(m-1-i + n-1-j)`.
- In our result array `pos` of size `m+n`, the indices corresponding to this power of 10 are `i + j` (high digit) and `i + j + 1` (low digit).
- **Example**: `99 * 99`. `m=2, n=2`. Result size 4.
    - Last digits `i=1, j=1` (index 3 in result): `9*9=81`.
    - `1` goes to `pos[3]` (`i+j+1`).
    - `8` (carry) adds to `pos[2]` (`i+j`).

```txt
   12
 x 34
 ----
   48  (2*4 @ pos[3], carry to pos[2])
  24   (1*4 @ pos[2], carry to pos[1])
 ...
```

**Key Steps:**
1.  **Reverse Logic**: It's easier to think about multiplication if we don't reverse strings but map indices correctly. If we multiply a digit at index `i` (from `num1`) and index `j` (from `num2`), the result contributes to indices `i + j` and `i + j + 1` in the result array (which will have size `m + n`).
2.  **Product Array**: Create an integer array of size `m + n`.
    -   **Why `m + n`?** The product of two numbers with lengths `m` and `n` creates a number with length at most `m + n`. For example, `99` (len 2) * `99` (len 2) = `9801` (len 4). This guarantees no overflow.
3.  **Nested Loop**: Iterate through both strings from right to left.
    - Calculate product: `mul = (num1[i] - '0') * (num2[j] - '0')`
    - Add to existing value at `p2` (index `i + j + 1`): `sum = mul + pos[p2]`
    - Add carry to `p1` (index `i + j`): `pos[p1] += sum / 10`.
4.  **Result Construction**: Convert the array to a string, skipping any leading zeros.

### 🔍 Dry Run Example

Let's multiply `num1 = "12"` and `num2 = "34"`.
- `m=2`, `n=2`. Array `pos` size is `4` (`[0, 0, 0, 0]`).

**Iteration 1 (`i=1`, digit '2' from "12"):**
-   **`j=1` (digit '4' from "34")**:
    -   `mul = 2 * 4 = 8`
    -   Indices: `p1=2, p2=3`
    -   `sum = 8 + pos[3] (0) = 8`
    -   `pos[3] = 8 % 10 = 8`
    -   `pos[2] += 8 / 10 = 0`
    -   `pos` -> `[0, 0, 0, 8]`
-   **`j=0` (digit '3' from "34")**:
    -   `mul = 2 * 3 = 6`
    -   Indices: `p1=1, p2=2`
    -   `sum = 6 + pos[2] (0) = 6`
    -   `pos[2] = 6 % 10 = 6`
    -   `pos[1] += 6 / 10 = 0`
    -   `pos` -> `[0, 0, 6, 8]` (This represents 2 * 34 = 68)

**Iteration 2 (`i=0`, digit '1' from "12"):**
-   **`j=1` (digit '4' from "34")**:
    -   `mul = 1 * 4 = 4`
    -   Indices: `p1=1, p2=2`
    -   `sum = 4 + pos[2] (6) = 10`  <-- **Carry happens here**
    -   `pos[2] = 10 % 10 = 0`
    -   `pos[1] += 10 / 10 = 1`
    -   `pos` -> `[0, 1, 0, 8]`
-   **`j=0` (digit '3' from "34")**:
    -   `mul = 1 * 3 = 3`
    -   Indices: `p1=0, p2=1`
    -   `sum = 3 + pos[1] (1) = 4`
    -   `pos[1] = 4 % 10 = 4`
    -   `pos[0] += 4 / 10 = 0`
    -   `pos` -> `[0, 4, 0, 8]`

**Result:**
- Skip leading zero. Return `"408"`.

### 💻 Code Implementation

<details><summary><b>🔽 Show Code & Explanation</b></summary>

```java
class Solution {
    /**
     * Multiplies two large non-negative integers represented as strings.
     * 
     * @param num1 The first number as a string.
     * @param num2 The second number as a string.
     * @return The product as a string.
     */
    public String multiply(String num1, String num2) {
        if ("0".equals(num1) || "0".equals(num2)) {
            return "0";
        }

        int m = num1.length();
        int n = num2.length();
        int[] pos = new int[m + n];

        // Iterate from right to left
        for (int i = m - 1; i >= 0; i--) {
            for (int j = n - 1; j >= 0; j--) {
                int mul = (num1.charAt(i) - '0') * (num2.charAt(j) - '0');
                int p1 = i + j;
                int p2 = i + j + 1;
                
                int sum = mul + pos[p2];

                pos[p2] = sum % 10;  // Update the current position
                pos[p1] += sum / 10; // Add carry to the left position
            }
        }

        StringBuilder sb = new StringBuilder();
        for (int p : pos) {
            // Skip leading zeros
            if (!(sb.length() == 0 && p == 0)) {
                sb.append(p);
            }
        }
        
        return sb.length() == 0 ? "0" : sb.toString();
    }
}
```

</details>

### ⏳ Complexity Analysis
- **Time Complexity**: `O(M * N)`, where `M` and `N` are the lengths of strings `num1` and `num2`.
- **Space Complexity**: `O(M + N)`, for the array used to store the product digits.

### 🎓 Interview Relevance

**Verdict**: High Relevance

1.  **Simulation Pattern 🏗️**: This is the "Final Boss" of elementary math simulation. It tests if you can manage nested loops and index mapping (`i + j`, `i + j + 1`) without getting confused.
2.  **Companies**: Extremely popular at Meta (Facebook) and Microsoft.
3.  **Edge Case Mastery 🧪**: Handling leading zeros in the result array is the main catch.

---

## 5. Apply Discount to Prices

> **Difficulty**: Medium 🟡  
> **Topic**: String / Math 🏷️  
> **Link**: [LC 2288 - Apply Discount to Prices](https://leetcode.com/problems/apply-discount-to-prices/) 🔗

### 📝 Problem Statement

A **sentence** is a string of single-space separated words where each word can contain digits, lowercase letters, and the dollar sign `'$'`. A word represents a **price** if it is a sequence of digits preceded by a dollar sign.
- For example, `"$100"`, `"$23"`, and `"$6"` represent prices while `"100"`, `"$"`, and `"$1e5"` do not.

You are given a string `sentence` and an integer `discount`. For each word that represents a price, apply a discount of `discount%` on the price and **update** that word in the sentence to two decimal places.

Return *the modified sentence*.

### 💡 Examples

**Example 1:**
```text
Input: sentence = "there are $1 $2 and 5$ candies in the shop", discount = 50
Output: "there are $0.50 $1.00 and 5$ candies in the shop"
Explanation: 
- "$1" -> 1 * 0.5 = $0.50
- "$2" -> 2 * 0.5 = $1.00
- "5$" -> Not a price (dollar sign at end)
```

### 🛑 Constraints
- `1 <= sentence.length <= 10^5`
- `0 <= discount <= 100`

### 🧠 Intuition & Approach

This is a string parsing and formatting problem. We need to tokenize the sentence, identify valid prices, and apply the discount math.

**Key Steps:**
1.  **Split**: Break the sentence into words by space.
2.  **Valid Price Check**: A word is a valid price if:
    - It starts with `'$'`.
    - It has length > 1.
    - All characters after `$` are digits (no letters or other symbols).
    - *Note*: We can use `Double.parseDouble()` inside a try-catch, or check manually using `Character.isDigit`.
3.  **Apply Discount**:
    - `newPrice` = `originalPrice * (100 - discount) / 100.0`
    - Use `String.format("%.2f", newPrice)` to get exactly 2 decimal places.
4.  **Rebuild**: Join the words back into a sentence.

### 💻 Code Implementation

<details><summary><b>🔽 Show Code & Explanation</b></summary>

```java
class Solution {
    /**
     * Applies discount to valid price words in the sentence.
     * 
     * @param sentence The sentence containing words and prices.
     * @param discount The discount percentage.
     * @return The modified sentence with discounted prices.
     */
    public String discountPrices(String sentence, int discount) {
        String[] words = sentence.split(" ");
        StringBuilder sb = new StringBuilder();

        for (int i = 0; i < words.length; i++) {
            String word = words[i];
            
            if (isValidPrice(word)) { // Check if it's a valid price format
                // Parse the numeric part (substring after '$')
                long price = Long.parseLong(word.substring(1));
                
                // Calculate discounted price: price * (100 - discount) / 100
                double newPrice = price * (100 - discount) / 100.0;
                
                // Append formatted price
                sb.append(String.format("$%.2f", newPrice));
            } else {
                // Not a price, just append original word
                sb.append(word);
            }
            
            // Append space if it's not the last word
            if (i < words.length - 1) {
                sb.append(" ");
            }
        }
        
        return sb.toString();
    }

    // Helper to check if a word is a valid price "$123"
    private boolean isValidPrice(String word) {
        if (word.length() <= 1 || word.charAt(0) != '$') {
            return false;
        }
        // Check all chars after '$' are digits
        for (int i = 1; i < word.length(); i++) {
            if (!Character.isDigit(word.charAt(i))) {
                return false;
            }
        }
        return true;
    }
}
```

</details>

### ⏳ Complexity Analysis
- **Time Complexity**: `O(N)`, where `N` is the length of the sentence. We iterate through the characters once.
- **Space Complexity**: `O(N)`, for split words and `StringBuilder`.

### 🎓 Interview Relevance

**Verdict**: Medium Relevance

1.  **Practical Parsing**: This mimics real-world tasks like processing logs or text data.
2.  **String Formatting**: Tests knowledge of formatting (e.g., `%.2f`).
3.  **Precision**: Understanding integer vs floating-point math (`/ 100.0`).

---
