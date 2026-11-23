# Sliding Window Patterns 🔥🔥

> **Source:** [LeetCode — C++ Maximum Sliding Window Cheatsheet Template](https://leetcode.com/problems/frequency-of-the-most-frequent-element/solutions/1175088/C++-Maximum-Sliding-Window-Cheatsheet-Template/)  
> **Priority:** 🔥🔥 VH — appears in ~30% of all Tier-1 screening rounds  
> **Cross-ref:** `dsa-algo/04_Arrays.md`, `dsa-algo/09_String.md`, `dsa-algo/patterns/08_Substring_Patterns.md`

---

## Table of Contents

1. [Core Idea](#1-core-idea)
2. [Pattern 1 — Fixed Size Window](#2-pattern-1--fixed-size-window)
3. [Pattern 2 — Dynamic Window (Find Maximum)](#3-pattern-2--dynamic-window-find-maximum)
4. [Pattern 3 — Dynamic Window (Find Minimum)](#4-pattern-3--dynamic-window-find-minimum)
5. [Pattern 4 — Window with Frequency Map](#5-pattern-4--window-with-frequency-map)
6. [Quick Identification Guide](#6-quick-identification-guide)
7. [Problem List](#7-problem-list)

---

## 1. Core Idea

A sliding window maintains a contiguous subarray `[left, right]` and expands/shrinks it based on a condition — avoiding O(n²) brute force.

**The universal template:**
```java
int left = 0, result = 0;
// some window state (sum, map, count...)

for (int right = 0; right < n; right++) {
    // 1. Expand: add nums[right] to window
    
    // 2. Shrink: while window is invalid, remove nums[left] and left++
    while (/* window invalid */) {
        // remove nums[left] from window state
        left++;
    }
    
    // 3. Update result (window is now valid)
    result = Math.max(result, right - left + 1);
}
return result;
```

---

## 2. Pattern 1 — Fixed Size Window

**When to use:** "Find subarray of size K with max/min/average sum."

```java
// Max sum subarray of size k
int sum = 0, maxSum = Integer.MIN_VALUE;
for (int i = 0; i < nums.length; i++) {
    sum += nums[i];
    if (i >= k) sum -= nums[i - k];        // remove element leaving window
    if (i >= k - 1) maxSum = Math.max(maxSum, sum);
}
return maxSum;
```

**Canonical problems:**
| # | Problem | Difficulty |
|---|---------|-----------|
| [LC 643](https://leetcode.com/problems/maximum-average-subarray-i/) | Maximum Average Subarray I ⚡ | Easy |
| [LC 1343](https://leetcode.com/problems/number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold/) | Number of Sub-arrays of Size K and Avg ≥ Threshold ⚡ | Medium |
| [LC 239](https://leetcode.com/problems/sliding-window-maximum/) | Sliding Window Maximum 🔥🔥 | Hard — use Deque |
| [LC 480](https://leetcode.com/problems/sliding-window-median/) | Sliding Window Median 🔥 | Hard — use two heaps |

<details>
<summary><b>💡 Java Solution — Sliding Window Maximum (LC 239)</b></summary>

```java
// LC 239 — Sliding Window Maximum using Monotonic Deque
// Deque stores indices, maintains decreasing value order
int[] slidingWindowMaximum(int[] nums, int k) {
    Deque<Integer> deque = new ArrayDeque<>(); // stores indices
    int[] result = new int[nums.length - k + 1];
    for (int i = 0; i < nums.length; i++) {
        // Remove indices outside current window
        while (!deque.isEmpty() && deque.peekFirst() < i - k + 1)
            deque.pollFirst();
        // Maintain decreasing order — remove smaller elements
        while (!deque.isEmpty() && nums[deque.peekLast()] < nums[i])
            deque.pollLast();
        deque.offerLast(i);
        if (i >= k - 1) result[i - k + 1] = nums[deque.peekFirst()];
    }
    return result;
}
```

---

</details>
<br/>

---

## 3. Pattern 2 — Dynamic Window (Find Maximum / Longest)

**When to use:** "Longest subarray/substring satisfying condition X."

**Rule:** Shrink window only when it becomes invalid. Window always grows by 1 each iteration.

```java
// Longest substring with at most K distinct characters
int left = 0, result = 0;
Map<Character, Integer> freq = new HashMap<>();

for (int right = 0; right < s.length(); right++) {
    freq.merge(s.charAt(right), 1, Integer::sum);   // expand
    
    while (freq.size() > k) {                        // invalid: shrink
        char c = s.charAt(left++);
        freq.merge(c, -1, Integer::sum);
        if (freq.get(c) == 0) freq.remove(c);
    }
    
    result = Math.max(result, right - left + 1);     // update
}
return result;
```

**Canonical problems:**
| # | Problem | Difficulty |
|---|---------|-----------|
| [LC 3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Longest Substring Without Repeating Characters 🔥🔥 | Medium |
| [LC 340](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/) | Longest Substring with At Most K Distinct Characters 🔥 | Medium |
| [LC 424](https://leetcode.com/problems/longest-repeating-character-replacement/) | Longest Repeating Character Replacement 🔥🔥 | Medium |
| [LC 1004](https://leetcode.com/problems/max-consecutive-ones-iii/) | Max Consecutive Ones III 🔥🔥 | Medium |
| [LC 159](https://leetcode.com/problems/longest-substring-with-at-most-two-distinct-characters/) | Longest Substring with At Most Two Distinct Characters 🔥 | Medium |

**LC 424 key insight:** `maxFreq` is never decremented when shrinking — this is intentional. Since smaller windows with lower `maxFreq` are never optimal, we only care when the window can grow.

<details>
<summary><b>💡 Java Solution — Longest Repeating Character Replacement (LC 424)</b></summary>

```java
// LC 424 — Longest Repeating Character Replacement
// Window is valid when: windowSize - maxFreq <= k
int characterReplacement(String s, int k) {
    int[] count = new int[26];
    int maxFreq = 0, left = 0, result = 0;
    for (int right = 0; right < s.length(); right++) {
        maxFreq = Math.max(maxFreq, ++count[s.charAt(right) - 'A']);
        // Shrink only if window needs more than k replacements
        if (right - left + 1 - maxFreq > k)
            count[s.charAt(left++) - 'A']--;
            // NOTE: maxFreq NOT decremented — intentional monotonic trick
        result = Math.max(result, right - left + 1);
    }
    return result;
}
```

---

</details>
<br/>

<details>
<summary><b>💡 Java Solution — Max Consecutive Ones III (LC 1004)</b></summary>

```java
// LC 1004 — Max Consecutive Ones III (at most K flips)
// Same structure as LC 424: budget shrinks window
int longestOnes(int[] nums, int k) {
    int left = 0, zeros = 0, result = 0;
    for (int right = 0; right < nums.length; right++) {
        if (nums[right] == 0) zeros++;
        while (zeros > k)
            if (nums[left++] == 0) zeros--;
        result = Math.max(result, right - left + 1);
    }
    return result;
}
```

---

</details>
<br/>

---

## 4. Pattern 3 — Dynamic Window (Find Minimum / Shortest)

**When to use:** "Minimum window/subarray satisfying condition X."

**Rule:** Shrink window aggressively once condition is met.

```java
// Minimum size subarray with sum >= target
int left = 0, sum = 0, result = Integer.MAX_VALUE;

for (int right = 0; right < nums.length; right++) {
    sum += nums[right];                               // expand
    
    while (sum >= target) {                           // valid: try to shrink
        result = Math.min(result, right - left + 1);
        sum -= nums[left++];
    }
}
return result == Integer.MAX_VALUE ? 0 : result;
```

**Canonical problems:**
| # | Problem | Difficulty |
|---|---------|-----------|
| [LC 209](https://leetcode.com/problems/minimum-size-subarray-sum/) | Minimum Size Subarray Sum 🔥🔥 | Medium |
| [LC 76](https://leetcode.com/problems/minimum-window-substring/) | Minimum Window Substring 🔥🔥 | Hard |
| [LC 632](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/) | Smallest Range Covering Elements from K Lists 🔥 | Hard |

---

## 5. Pattern 4 — Window with Frequency Map

**When to use:** Anagram / permutation checks, character matching problems.

// Key: count = remaining chars needed; valid when count == 0
```java
// LC 567 — Permutation in String (correct implementation)
boolean checkInclusion(String s1, String s2) {
    int[] map = new int[128];
    for (char c : s1.toCharArray()) map[c]++;
    int count = s1.length(), left = 0;
    for (int right = 0; right < s2.length(); right++) {
        if (map[s2.charAt(right)]-- > 0) count--;   // valid char consumed
        if (right - left + 1 > s1.length())
            if (map[s2.charAt(left++)]++ >= 0) count++;  // valid char restored
        if (count == 0) return true;
    }
    return false;
}
```

**Canonical problems:**
| # | Problem | Difficulty |
|---|---------|-----------|
| [LC 567](https://leetcode.com/problems/permutation-in-string/) | Permutation in String 🔥🔥 | Medium |
| [LC 438](https://leetcode.com/problems/find-all-anagrams-in-a-string/) | Find All Anagrams in a String 🔥🔥 | Medium |
| [LC 76](https://leetcode.com/problems/minimum-window-substring/) | Minimum Window Substring 🔥🔥 | Hard |

---

## 6. Quick Identification Guide

```
"subarray/substring of exactly size K"                          → Fixed window (Pattern 1)
"longest subarray/substring with X"                            → Dynamic window max (Pattern 2)
"shortest/minimum subarray with X"                             → Dynamic window min (Pattern 3)
"anagram / permutation exists in string"                       → Frequency map window (Pattern 4)
"contiguous subarray sum"                                      → Sliding window OR prefix sum
"non-contiguous subsequence"                                   → NOT sliding window → DP
"can replace at most K characters to make all same?"           → maxFreq trick, budget-based shrink (LC 424)
"maximum of every window of size k?"                           → Fixed window + Monotonic Deque (LC 239)
"at most K zeros/flips allowed in subarray?"                   → K-budget sliding window (LC 1004)
"minimum window containing target — not subarray sum with negatives" → Note: negatives → Prefix Sum, not sliding window
```

**Key distinction from Two Pointers:**
- Sliding window → contiguous subarrays, one array
- Two Pointers → sorted array pair-finding, or two separate sequences

---

## 7. Problem List

### LinkedIn Core 4 — Starter Checklist
| # | Problem | Difficulty | Key Idea |
|---|---------|-----------|----------|
| [LC 3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Longest Substring Without Repeating Characters 🔥🔥 | Medium | Dynamic max window |
| [LC 76](https://leetcode.com/problems/minimum-window-substring/) | Minimum Window Substring 🔥🔥 | Hard | Dynamic min window + freq map |
| [LC 424](https://leetcode.com/problems/longest-repeating-character-replacement/) | Longest Repeating Char Replacement 🔥🔥 | Medium | maxFreq trick |
| [LC 904](https://leetcode.com/problems/fruit-into-baskets/) | Fruit Into Baskets 🔥 | Medium | At most 2 distinct |

---

### NeetCode 150 — Sliding Window Set
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | Best Time to Buy and Sell Stock 🔥🔥 | Easy | Track min so far |
| [LC 3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Longest Substring Without Repeating Characters 🔥🔥 | Medium | Dynamic max |
| [LC 424](https://leetcode.com/problems/longest-repeating-character-replacement/) | Longest Repeating Char Replacement 🔥🔥 | Medium | Dynamic max |
| [LC 567](https://leetcode.com/problems/permutation-in-string/) | Permutation in String 🔥🔥 | Medium | Frequency map |
| [LC 76](https://leetcode.com/problems/minimum-window-substring/) | Minimum Window Substring 🔥🔥 | Hard | Dynamic min |
| [LC 239](https://leetcode.com/problems/sliding-window-maximum/) | Sliding Window Maximum 🔥🔥 | Hard | Fixed + Deque |

> **Note:** LC 121 is a greedy "track running min" problem, not a true sliding window — grouped here per NeetCode 150 classification.

### Additional Must-Solve

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 904](https://leetcode.com/problems/fruit-into-baskets/) | Fruit Into Baskets 🔥 | Medium | At most 2 distinct (Pattern 2) |
| [LC 1695](https://leetcode.com/problems/maximum-erasure-value/) | Maximum Erasure Value 🔥 | Medium | Dynamic max — sum variant of LC 3 |
| [LC 1423](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/) | Maximum Points from Cards 🔥 | Medium | Fixed window complement |
| [LC 643](https://leetcode.com/problems/maximum-average-subarray-i/) | Maximum Average Subarray I | Easy | Fixed window |
| [LC 209](https://leetcode.com/problems/minimum-size-subarray-sum/) | Minimum Size Subarray Sum | Medium | Dynamic min |
| [LC 1004](https://leetcode.com/problems/max-consecutive-ones-iii/) | Max Consecutive Ones III | Medium | Dynamic max |
| [LC 438](https://leetcode.com/problems/find-all-anagrams-in-a-string/) | Find All Anagrams in a String | Medium | Frequency map |
| [LC 1438](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/) | Longest Continuous Subarray \|diff\| ≤ Limit | Medium | Dynamic + TreeMap |
