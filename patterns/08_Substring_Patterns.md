# Substring Problem Patterns 🔥

> **Source:** [LeetCode — Here is a 10-line Template That Can Solve Most Substring Problems](https://leetcode.com/problems/minimum-window-substring/solutions/26808/Here-is-a-10-line-template-that-can-solve-most-substring-problems/)  
> **Priority:** 🔥 H — very common in Tier-1 screening; closely related to Sliding Window  
> **Cross-ref:** `dsa-algo/09_String.md`, `dsa-algo/patterns/02_Sliding_Window_Patterns.md`  
> **Cross-ref:** `patterns/03_Dynamic_Programming_Patterns.md` — subsequence problems (LCS, LIS) use DP not sliding window

---

## Table of Contents

1. [The 10-Line Universal Template](#1-the-10-line-universal-template)
2. [Pattern 1 — Fixed Character Target (Anagram/Permutation)](#2-pattern-1--fixed-character-target-anagrampermutation)
3. [Pattern 2 — Minimum Window Containing All Characters](#3-pattern-2--minimum-window-containing-all-characters)
4. [Pattern 3 — Longest Substring With Constraint](#4-pattern-3--longest-substring-with-constraint)
5. [Pattern 4 — Exactly K Distinct = At Most K − At Most (K-1)](#5-pattern-4--exactly-k-distinct--at-most-k--at-most-k-1)
6. [Pattern 4b — Replacement Budget (maxFreq Trick)](#6-pattern-4b--replacement-budget-maxfreq-trick)
7. [Quick Identification Guide](#7-quick-identification-guide)
8. [Problem List](#8-problem-list)

---

## 1. The 10-Line Universal Template

All substring problems that require finding a window with some character condition can be solved with this template:

```java
// The canonical 10-line substring template (Java adaptation)
String minWindow(String s, String t) {
    int[] map = new int[128];          // character frequency map
    for (char c : t.toCharArray()) map[c]++;

    int left = 0, right = 0;
    int count = t.length();            // characters still needed
    int minLen = Integer.MAX_VALUE, minStart = 0;

    while (right < s.length()) {
        // EXPAND: move right pointer
        if (map[s.charAt(right++)]-- > 0) count--;  // valid char consumed

        // SHRINK: when all chars satisfied, try to minimize window
        while (count == 0) {
            if (right - left < minLen) { minLen = right - left; minStart = left; }
            if (map[s.charAt(left++)]++ == 0) count++;  // char no longer satisfied
        }
    }
    return minLen == Integer.MAX_VALUE ? "" : s.substring(minStart, minStart + minLen);
}
```

**How it works:**
- `map[c] > 0` → character `c` is needed from `t`
- `count` tracks how many characters are still needed
- When `count == 0`, window satisfies condition → try to shrink
- Shrinking: if removing `s[left]` breaks satisfaction, `count++`

---

## 2. Pattern 1 — Fixed Character Target (Anagram/Permutation)

**Goal:** Does a fixed-length pattern exist as substring? Check all windows of size `|t|`.

```java
// Permutation in String — LC 567
boolean checkInclusion(String s1, String s2) {
    int[] count = new int[26];
    for (char c : s1.toCharArray()) count[c - 'a']++;

    int left = 0, matches = 0;
    // Count how many chars are fully satisfied (count == 0)
    for (int c = 0; c < 26; c++) if (count[c] == 0) matches++;

    for (int right = 0; right < s2.length(); right++) {
        int c = s2.charAt(right) - 'a';
        count[c]--;
        if (count[c] == 0) matches++;          // char just satisfied

        if (right >= s1.length()) {
            int l = s2.charAt(left++) - 'a';
            if (count[l] == 0) matches--;      // char about to become unsatisfied
            count[l]++;
        }
        if (matches == 26) return true;
    }
    return false;
}

// Find All Anagrams — LC 438
// Same as above, but collect start indices when matches == 26
```

---

## 3. Pattern 2 — Minimum Window Containing All Characters

Exactly the 10-line template. Key variations:

```java
// Minimum Window Substring — LC 76 (exact template above)

// Minimum Window Subsequence — LC 727 (premium)
// Harder: need characters IN ORDER (subsequence, not just present)
// Use two-pointer scan: find right end first, then minimize from left
String minWindowSubsequence(String s, String t) {
    String result = "";
    int tIdx = 0, start = -1;
    int minLen = Integer.MAX_VALUE;
    for (int i = 0; i < s.length(); i++) {
        if (s.charAt(i) == t.charAt(tIdx)) tIdx++;
        if (tIdx == t.length()) {        // found all of t
            int end = i + 1;
            tIdx--;
            while (tIdx >= 0) {          // shrink from right
                if (s.charAt(i) == t.charAt(tIdx)) tIdx--;
                i--;
            }
            i++; tIdx = 0;
            if (end - i < minLen) { minLen = end - i; result = s.substring(i, end); }
        }
    }
    return result;
}
```

---

## 4. Pattern 3 — Longest Substring With Constraint

**Goal:** Find longest window satisfying some constraint.

```java
// Longest Substring Without Repeating Characters — LC 3
int lengthOfLongestSubstring(String s) {
    int[] map = new int[128];
    int left = 0, result = 0;
    for (int right = 0; right < s.length(); right++) {
        map[s.charAt(right)]++;
        while (map[s.charAt(right)] > 1) {   // duplicate found
            map[s.charAt(left++)]--;
        }
        result = Math.max(result, right - left + 1);
    }
    return result;
}

// Longest Substring with At Most K Distinct — LC 340
int lengthOfLongestSubstringKDistinct(String s, int k) {
    Map<Character, Integer> freq = new HashMap<>();
    int left = 0, result = 0;
    for (int right = 0; right < s.length(); right++) {
        freq.merge(s.charAt(right), 1, Integer::sum);
        while (freq.size() > k) {
            char c = s.charAt(left++);
            freq.merge(c, -1, Integer::sum);
            if (freq.get(c) == 0) freq.remove(c);
        }
        result = Math.max(result, right - left + 1);
    }
    return result;
}
```

---

## 5. Pattern 4 — Exactly K Distinct = At Most K − At Most (K-1)

**The trick:** `count(exactly K) = count(atMost K) - count(atMost K-1)`

This converts "exactly K" (hard to maintain window for) into two "at most K" calls.

```java
// Subarrays with K Different Integers — LC 992
int subarraysWithKDistinct(int[] nums, int k) {
    return atMostK(nums, k) - atMostK(nums, k - 1);
}
int atMostK(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    int left = 0, result = 0;
    for (int right = 0; right < nums.length; right++) {
        freq.merge(nums[right], 1, Integer::sum);
        while (freq.size() > k) {
            int l = nums[left++];
            freq.merge(l, -1, Integer::sum);
            if (freq.get(l) == 0) freq.remove(l);
        }
        result += right - left + 1;   // all subarrays ending at right
    }
    return result;
}
```

**Canonical problems using this trick:**
| # | Problem |
|---|---------|
| [LC 992](https://leetcode.com/problems/subarrays-with-k-different-integers/) | Subarrays with K Different Integers 🔥 |
| [LC 930](https://leetcode.com/problems/binary-subarrays-with-sum/) | Binary Subarrays With Sum 🔥 |
| [LC 1248](https://leetcode.com/problems/count-number-of-nice-subarrays/) | Count Number of Nice Subarrays 🔥 |

---

## 6. Pattern 4b — Replacement Budget (maxFreq Trick)

**When to use:** Longest substring/subarray where you can replace at most K elements to make all the same.

**Key insight:** Window is valid when `windowSize - maxFreq <= k`. `maxFreq` is intentionally never decremented when shrinking (monotonic trick — smaller windows with lower maxFreq are never optimal).

```java
// maxFreq trick template — LC 424 / LC 1004 family
int[] count = new int[26]; // or int[] count = new int[2] for binary
int maxFreq = 0, left = 0, result = 0;
for (int right = 0; right < s.length(); right++) {
    maxFreq = Math.max(maxFreq, ++count[s.charAt(right) - 'A']);
    // Only shrink if window needs more than k replacements
    if (right - left + 1 - maxFreq > k)
        count[s.charAt(left++) - 'A']--;
        // maxFreq NOT decremented — intentional monotonic trick
    result = Math.max(result, right - left + 1);
}
return result;
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 424](https://leetcode.com/problems/longest-repeating-character-replacement/) | Longest Repeating Character Replacement 🔥🔥 | maxFreq trick |
| [LC 1004](https://leetcode.com/problems/max-consecutive-ones-iii/) | Max Consecutive Ones III 🔥🔥 | K-flip budget |
| [LC 2024](https://leetcode.com/problems/maximize-the-confusion-of-an-exam/) | Maximize the Confusion of an Exam 🔥 | Apply trick to T/F |

<details>
<summary><b>💡 Java Solution — Longest Repeating Character Replacement</b></summary>

```java
// LC 424 — Longest Repeating Character Replacement
int characterReplacement(String s, int k) {
    int[] count = new int[26];
    int maxFreq = 0, left = 0, result = 0;
    for (int right = 0; right < s.length(); right++) {
        maxFreq = Math.max(maxFreq, ++count[s.charAt(right) - 'A']);
        if (right - left + 1 - maxFreq > k)
            count[s.charAt(left++) - 'A']--;
        result = Math.max(result, right - left + 1);
    }
    return result;
}
```

---

</details>
<br/>

---

## 7. Quick Identification Guide

```
"substring with all chars of t"                      → 10-line template (min window)
"permutation / anagram of t in s"                    → Fixed window + freq map
"longest substring without X"                        → Dynamic window max
"longest with at most K distinct"                    → Dynamic window max + freq map
"subarrays with EXACTLY K"                           → atMostK(k) - atMostK(k-1)
"at most K replacements to make all characters same" → maxFreq trick (LC 424)
"at most K flips in binary array"                    → K-budget window (LC 1004)
"substring vs subsequence"
  → substring = contiguous = sliding window
  → subsequence = non-contiguous = DP
```

---

## 8. Problem List

### NeetCode 150
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Longest Substring Without Repeating Characters 🔥🔥 | Medium | Dynamic window |
| [LC 567](https://leetcode.com/problems/permutation-in-string/) | Permutation in String 🔥🔥 | Medium | Fixed window + freq |
| [LC 438](https://leetcode.com/problems/find-all-anagrams-in-a-string/) | Find All Anagrams 🔥🔥 | Medium | Fixed window + freq |
| [LC 76](https://leetcode.com/problems/minimum-window-substring/) | Minimum Window Substring 🔥🔥 | Hard | 10-line template |
| [LC 424](https://leetcode.com/problems/longest-repeating-character-replacement/) | Longest Repeating Character Replacement 🔥🔥 | Medium | maxFreq trick |
| [LC 1004](https://leetcode.com/problems/max-consecutive-ones-iii/) | Max Consecutive Ones III 🔥🔥 | Medium | K-budget window |
| [LC 30](https://leetcode.com/problems/substring-with-concatenation-of-all-words/) | Substring with Concatenation of All Words 🔥 | Hard | Sliding window variant |

### Additional
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 340](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/) | Longest Substring At Most K Distinct 🔥 | Medium | Dynamic window |
| [LC 159](https://leetcode.com/problems/longest-substring-with-at-most-two-distinct-characters/) | Longest Substring At Most 2 Distinct 🔥 | Medium | Dynamic window |
| [LC 992](https://leetcode.com/problems/subarrays-with-k-different-integers/) | Subarrays with K Different Integers 🔥 | Hard | atMost trick |
| [LC 930](https://leetcode.com/problems/binary-subarrays-with-sum/) | Binary Subarrays With Sum 🔥 | Medium | atMost trick |
| [LC 1248](https://leetcode.com/problems/count-number-of-nice-subarrays/) | Count Number of Nice Subarrays 🔥 | Medium | atMost trick |
| [LC 2024](https://leetcode.com/problems/maximize-the-confusion-of-an-exam/) | Maximize the Confusion of an Exam 🔥 | Medium | maxFreq trick |
