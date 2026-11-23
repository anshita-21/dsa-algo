# Hashing & Prefix Sum Patterns 🔥🔥

> **Priority:** 🔥🔥 VH — appears in almost every Tier-1 screening round  
> **Cross-ref:** `dsa-algo/07_Hashing.md`, `dsa-algo/04_Arrays.md`

---

## Table of Contents

1. [Core Idea — Hashing](#1-core-idea--hashing)
2. [Core Idea — Prefix Sum](#2-core-idea--prefix-sum)
3. [Pattern 1 — Complement / Two Sum Map](#3-pattern-1--complement--two-sum-map)
4. [Pattern 2 — Grouping by Key](#4-pattern-2--grouping-by-key)
5. [Pattern 3 — Prefix Sum + HashMap](#5-pattern-3--prefix-sum--hashmap)
6. [Pattern 4 — Set for O(1) Lookup](#6-pattern-4--set-for-o1-lookup)
7. [Quick Identification Guide](#7-quick-identification-guide)
8. [Problem List](#8-problem-list)

---

## 1. Core Idea — Hashing

A HashMap trades O(n) space for O(1) average-case lookup, turning O(n²) brute-force problems into O(n).

**Trigger:** "Find a pair / group / duplicate / missing element in an unsorted structure."

---

## 2. Core Idea — Prefix Sum

`prefix[i] = nums[0] + nums[1] + ... + nums[i-1]`

Sum of subarray `[l, r]` = `prefix[r+1] - prefix[l]`

**Trigger:** "Sum of subarray", "count subarrays with sum = k", "range sum queries."

---

## 3. Pattern 1 — Complement / Two Sum Map

**When to use:** Find a pair that satisfies a condition (sum, difference) in an array.

```java
Map<Integer, Integer> seen = new HashMap<>();
for (int i = 0; i < nums.length; i++) {
    int complement = target - nums[i];
    if (seen.containsKey(complement)) {
        return new int[]{seen.get(complement), i};
    }
    seen.put(nums[i], i);
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 1](https://leetcode.com/problems/two-sum/) | Two Sum 🔥🔥 | Store index, look up complement |
| [LC 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | Two Sum II 🔥🔥 | Sorted → use two pointers instead |
| [LC 15](https://leetcode.com/problems/3sum/) | 3Sum 🔥🔥 | Fix one, two-pointer the rest |

---

## 4. Pattern 2 — Grouping by Key

**When to use:** Group elements that share a derived property (sorted key, frequency, remainder).

```java
Map<String, List<String>> groups = new HashMap<>();
for (String s : strs) {
    char[] arr = s.toCharArray();
    Arrays.sort(arr);
    String key = new String(arr);
    groups.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 49](https://leetcode.com/problems/group-anagrams/) | Group Anagrams 🔥🔥 | Sort each string as the map key |
| [LC 242](https://leetcode.com/problems/valid-anagram/) | Valid Anagram 🔥🔥 | Frequency count comparison |
| [LC 347](https://leetcode.com/problems/top-k-frequent-elements/) | Top K Frequent Elements 🔥🔥 | Frequency map → heap/bucket |

---

## 5. Pattern 3 — Prefix Sum + HashMap

**When to use:** "Count subarrays with sum = k" or "find subarray with sum = k."

```java
Map<Integer, Integer> prefixCount = new HashMap<>();
prefixCount.put(0, 1);   // empty prefix
int sum = 0, count = 0;
for (int num : nums) {
    sum += num;
    count += prefixCount.getOrDefault(sum - k, 0);
    prefixCount.merge(sum, 1, Integer::sum);
}
return count;
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 560](https://leetcode.com/problems/subarray-sum-equals-k/) | Subarray Sum Equals K 🔥🔥 | prefix[j] - prefix[i] = k → look up prefix[j]-k |
| [LC 974](https://leetcode.com/problems/subarray-sums-divisible-by-k/) | Subarray Sums Divisible by K 🔥 | Remainder map (handle negative mod) |
| [LC 437](https://leetcode.com/problems/path-sum-iii/) | Path Sum III 🔥 | Same prefix technique on tree paths |

---

## 6. Pattern 4 — Set for O(1) Lookup

**When to use:** Sequence detection, existence check without sorting.

```java
Set<Integer> set = new HashSet<>(Arrays.asList(...));
for (int n : nums) {
    if (!set.contains(n - 1)) {  // start of a sequence
        int len = 0, cur = n;
        while (set.contains(cur++)) len++;
        result = Math.max(result, len);
    }
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 128](https://leetcode.com/problems/longest-consecutive-sequence/) | Longest Consecutive Sequence 🔥🔥 | Only start from sequence head; O(n) total |
| [LC 217](https://leetcode.com/problems/contains-duplicate/) | Contains Duplicate 🔥🔥 | Set membership check |
| [LC 36](https://leetcode.com/problems/valid-sudoku/) | Valid Sudoku 🔥 | Three sets per row/col/box |

---

## 7. Quick Identification Guide

| Signal in problem | Pattern |
|---|---|
| "Find pair with sum X" | Pattern 1 — Complement map |
| "Group by property" / "anagram" | Pattern 2 — Grouping by key |
| "Count subarrays with sum = K" | Pattern 3 — Prefix sum map |
| "Longest consecutive" / "find missing" | Pattern 4 — HashSet lookup |

---

## 8. Problem List

### LinkedIn Core 4 — Starter Checklist
| # | Problem | Difficulty | Key Idea |
|---|---------|-----------|----------|
| [LC 1](https://leetcode.com/problems/two-sum/) | Two Sum 🔥🔥 | Easy | Complement map |
| [LC 49](https://leetcode.com/problems/group-anagrams/) | Group Anagrams 🔥🔥 | Medium | Sort key → group map |
| [LC 560](https://leetcode.com/problems/subarray-sum-equals-k/) | Subarray Sum Equals K 🔥🔥 | Medium | Prefix sum + running count map |
| [LC 128](https://leetcode.com/problems/longest-consecutive-sequence/) | Longest Consecutive Sequence 🔥🔥 | Medium | HashSet — only expand from sequence heads |

---

### NeetCode 150 — Hashing Set
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 217](https://leetcode.com/problems/contains-duplicate/) | Contains Duplicate 🔥🔥 | Easy | Set membership |
| [LC 242](https://leetcode.com/problems/valid-anagram/) | Valid Anagram 🔥🔥 | Easy | Frequency count |
| [LC 1](https://leetcode.com/problems/two-sum/) | Two Sum 🔥🔥 | Easy | Complement map |
| [LC 49](https://leetcode.com/problems/group-anagrams/) | Group Anagrams 🔥🔥 | Medium | Sort key map |
| [LC 347](https://leetcode.com/problems/top-k-frequent-elements/) | Top K Frequent Elements 🔥🔥 | Medium | Freq map + heap |
| [LC 238](https://leetcode.com/problems/product-of-array-except-self/) | Product of Array Except Self 🔥🔥 | Medium | Prefix + suffix product (no division) |
| [LC 128](https://leetcode.com/problems/longest-consecutive-sequence/) | Longest Consecutive Sequence 🔥🔥 | Medium | HashSet — sequence head trick |
| [LC 36](https://leetcode.com/problems/valid-sudoku/) | Valid Sudoku 🔥 | Medium | Three HashSets per unit |

### Additional Must-Solve
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 560](https://leetcode.com/problems/subarray-sum-equals-k/) | Subarray Sum Equals K 🔥🔥 | Medium | Prefix sum map |
| [LC 974](https://leetcode.com/problems/subarray-sums-divisible-by-k/) | Subarray Sums Divisible by K 🔥 | Medium | Prefix sum mod map |
| [LC 523](https://leetcode.com/problems/continuous-subarray-sum/) | Continuous Subarray Sum 🔥 | Medium | Prefix sum mod map |
| [LC 437](https://leetcode.com/problems/path-sum-iii/) | Path Sum III 🔥 | Medium | Prefix sum on tree path |
| [LC 525](https://leetcode.com/problems/contiguous-array/) | Contiguous Array 🔥 | Medium | Prefix sum with 0→-1 trick |
