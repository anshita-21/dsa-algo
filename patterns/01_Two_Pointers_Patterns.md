# Two Pointers Patterns 🔥🔥

> **Source:** [LeetCode Discuss — Solved all two-pointers problems in 100 days](https://leetcode.com/discuss/study-guide/1688903/Solved-all-two-pointers-problems-in-100-days)  
> **Priority:** 🔥🔥 VH — appears in almost every Tier-1 screening round  
> **Cross-ref:** `dsa-algo/04_Arrays.md`, `dsa-algo/10_Linked_List.md`

---

## Table of Contents

1. [Pattern 1 — Opposite Direction (Left/Right)](#1-pattern-1--opposite-direction-leftright)
2. [Pattern 2 — Same Direction (Slow/Fast)](#2-pattern-2--same-direction-slowfast)
3. [Pattern 3 — Partition / Dutch Flag](#3-pattern-3--partition--dutch-flag)
4. [Pattern 4 — Three Pointers](#4-pattern-4--three-pointers)
5. [Pattern 5 — Two Arrays / Merge Style](#5-pattern-5--two-arrays--merge-style)
6. [Quick Identification Guide](#6-quick-identification-guide)
7. [Problem List](#7-problem-list)

---

## 1. Pattern 1 — Opposite Direction (Left/Right)

**When to use:** Sorted array, find a pair/triplet with a target sum, container problems.

**Key insight:** Start from both ends and move inward based on comparison with target.

```java
int left = 0, right = arr.length - 1;
while (left < right) {
    int sum = arr[left] + arr[right];
    if (sum == target) {
        // found
        left++; right--;
    } else if (sum < target) {
        left++;
    } else {
        right--;
    }
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | Two Sum II — Input Array Is Sorted 🔥🔥 | Classic left/right |
| [LC 15](https://leetcode.com/problems/3sum/) | 3Sum 🔥🔥 | Fix one, two-pointer the rest; skip duplicates |
| [LC 16](https://leetcode.com/problems/3sum-closest/) | 3Sum Closest 🔥 | Track min diff while moving pointers |
| [LC 18](https://leetcode.com/problems/4sum/) | 4Sum 🔥 | Two nested loops + two-pointer |
| [LC 11](https://leetcode.com/problems/container-with-most-water/) | Container With Most Water 🔥🔥 | Move the shorter side inward |
| [LC 42](https://leetcode.com/problems/trapping-rain-water/) | Trapping Rain Water 🔥🔥 | Track leftMax, rightMax |
| [LC 125](https://leetcode.com/problems/valid-palindrome/) | Valid Palindrome 🔥🔥 | Compare chars from both ends |
| [LC 977](https://leetcode.com/problems/squares-of-a-sorted-array/) | Squares of Sorted Array 🔥 | Merge from outside-in |
| [LC 680](https://leetcode.com/problems/valid-palindrome-ii/) | Valid Palindrome II 🔥🔥 | Skip one mismatch; try both sides with helper |
| [LC 287](https://leetcode.com/problems/find-the-duplicate-number/) | Find the Duplicate Number 🔥🔥 | Floyd's cycle on array (nums[i] as next pointer) |

<details>
<summary><b>💡 Java Solution — 3Sum</b></summary>

```java
Arrays.sort(nums);
List<List<Integer>> res = new ArrayList<>();
for (int i = 0; i < nums.length - 2; i++) {
    if (i > 0 && nums[i] == nums[i - 1]) continue; // skip outer duplicate
    int left = i + 1, right = nums.length - 1;
    while (left < right) {
        int sum = nums[i] + nums[left] + nums[right];
        if (sum == 0) {
            res.add(Arrays.asList(nums[i], nums[left], nums[right]));
            while (left < right && nums[left] == nums[left + 1]) left++;   // skip inner dup
            while (left < right && nums[right] == nums[right - 1]) right--;
            left++; right--;
        } else if (sum < 0) left++;
        else right--;
    }
}
return res;
```

---

</details>
<br/>

<details>
<summary><b>💡 Java Solution — Trapping Rain Water</b></summary>

```java
// O(1) space — two-pointer approach (preferred over prefix arrays approach)
int left = 0, right = n - 1, leftMax = 0, rightMax = 0, water = 0;
while (left < right) {
    if (nums[left] <= nums[right]) {
        leftMax = Math.max(leftMax, nums[left]);
        water += leftMax - nums[left++];
    } else {
        rightMax = Math.max(rightMax, nums[right]);
        water += rightMax - nums[right--];
    }
}
return water;
```

---

</details>
<br/>

<details>
<summary><b>💡 Java Solution — Valid Palindrome II</b></summary>

```java
// LC 680 — Valid Palindrome II
public boolean validPalindrome(String s) {
    int l = 0, r = s.length() - 1;
    while (l < r) {
        if (s.charAt(l) != s.charAt(r))
            return isPalin(s, l + 1, r) || isPalin(s, l, r - 1);
        l++; r--;
    }
    return true;
}
private boolean isPalin(String s, int l, int r) {
    while (l < r) { if (s.charAt(l++) != s.charAt(r--)) return false; }
    return true;
}
```

---

</details>
<br/>

<details>
<summary><b>💡 Java Solution — Find the Duplicate Number</b></summary>

```java
// LC 287 — Find the Duplicate Number (Floyd's on array)
// Treat array as linked list: node i points to nums[i]
// Duplicate exists ↔ cycle exists
public int findDuplicate(int[] nums) {
    int slow = nums[0], fast = nums[0];
    do {
        slow = nums[slow];
        fast = nums[nums[fast]];
    } while (slow != fast);
    // find entry point
    slow = nums[0];
    while (slow != fast) {
        slow = nums[slow];
        fast = nums[fast];
    }
    return slow;
}
```

---

</details>
<br/>

---

## 2. Pattern 2 — Same Direction (Slow/Fast)

**When to use:** Linked list cycle detection, remove duplicates in-place, partition by condition.

**Key insight:** Slow pointer builds the result; fast pointer scans forward.

```java
// Remove duplicates in sorted array
int slow = 0;
for (int fast = 1; fast < nums.length; fast++) {
    if (nums[fast] != nums[slow]) {
        slow++;
        nums[slow] = nums[fast];
    }
}
return slow + 1;
```

```java
// Linked list — Floyd's cycle detection
ListNode slow = head, fast = head;
while (fast != null && fast.next != null) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow == fast) return true; // cycle exists
}
return false;
```

**LC 142 follow-up — finding cycle entry point:** After slow and fast meet, reset `slow` to `head`. Move both one step at a time — they meet at the cycle entry. Invariant: distance from head → entry = distance from meeting point → entry.

<details>
<summary><b>💡 Java Solution — Linked List Cycle II (Entry Point)</b></summary>

```java
// Phase 1: detect cycle
ListNode slow = head, fast = head;
while (fast != null && fast.next != null) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow == fast) break;
}
if (fast == null || fast.next == null) return null; // no cycle

// Phase 2: find entry point
slow = head;
while (slow != fast) {
    slow = slow.next;
    fast = fast.next;
}
return slow; // cycle entry node
```

---

</details>
<br/>

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | Remove Duplicates from Sorted Array 🔥🔥 | slow writes, fast reads |
| [LC 27](https://leetcode.com/problems/remove-element/) | Remove Element 🔥 | slow = valid boundary |
| [LC 80](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/) | Remove Duplicates II (allow 2) 🔥 | `nums[fast] != nums[slow-2]` |
| [LC 283](https://leetcode.com/problems/move-zeroes/) | Move Zeroes 🔥🔥 | slow = next zero slot |
| [LC 141](https://leetcode.com/problems/linked-list-cycle/) | Linked List Cycle 🔥🔥 | Floyd's slow/fast |
| [LC 142](https://leetcode.com/problems/linked-list-cycle-ii/) | Linked List Cycle II 🔥🔥 | Meet point → find entry |
| [LC 876](https://leetcode.com/problems/middle-of-the-linked-list/) | Middle of Linked List 🔥 | fast moves 2x |
| [LC 19](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | Remove Nth Node From End 🔥🔥 | fast leads by N steps |

---

## 3. Pattern 3 — Partition / Dutch Flag

**When to use:** Partition array around a pivot, sort colors (0/1/2), separate elements by condition.

**Key insight:** Three-region invariant — `[0..lo-1]`, `[lo..mid-1]`, `[mid..hi]`.

```java
// Dutch National Flag — sort 0s, 1s, 2s
int lo = 0, mid = 0, hi = nums.length - 1;
while (mid <= hi) {
    if (nums[mid] == 0) {
        swap(nums, lo++, mid++);
    } else if (nums[mid] == 1) {
        mid++;
    } else {
        swap(nums, mid, hi--);
        // don't increment mid — swapped element unchecked
    }
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 75](https://leetcode.com/problems/sort-colors/) | Sort Colors 🔥🔥 | Dutch National Flag |
| [LC 905](https://leetcode.com/problems/sort-array-by-parity/) | Sort Array By Parity 🔥 | Even left, odd right |
| [LC 922](https://leetcode.com/problems/sort-array-by-parity-ii/) | Sort Array By Parity II ⚡ | Even index = even value |
| [LC 86](https://leetcode.com/problems/partition-list/) | Partition List (LL) ⚡ | Two dummy heads — smaller/greater |

---

## 4. Pattern 4 — Three Pointers

**When to use:** Merge two sorted arrays in-place, 3Sum variants.

```java
// Merge two sorted arrays into nums1 (has extra space)
int i = m - 1, j = n - 1, k = m + n - 1;
while (i >= 0 && j >= 0) {
    if (nums1[i] > nums2[j]) nums1[k--] = nums1[i--];
    else nums1[k--] = nums2[j--];
}
while (j >= 0) nums1[k--] = nums2[j--];
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 88](https://leetcode.com/problems/merge-sorted-array/) | Merge Sorted Array 🔥🔥 | Fill from back |
| [LC 15](https://leetcode.com/problems/3sum/) | 3Sum 🔥🔥 | Fix i, two-pointer j/k |
| [LC 259](https://leetcode.com/problems/3sum-smaller/) | 3Sum Smaller (premium) ⚡ | Count pairs |

---

## 5. Pattern 5 — Two Arrays / Merge Style

**When to use:** Intersection, union, comparing two sequences.

```java
// Intersection of two sorted arrays
int i = 0, j = 0;
List<Integer> res = new ArrayList<>();
while (i < a.length && j < b.length) {
    if (a[i] == b[j]) { res.add(a[i]); i++; j++; }
    else if (a[i] < b[j]) i++;
    else j++;
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 349](https://leetcode.com/problems/intersection-of-two-arrays/) | Intersection of Two Arrays 🔥 | Sort both, two pointers |
| [LC 350](https://leetcode.com/problems/intersection-of-two-arrays-ii/) | Intersection of Two Arrays II 🔥 | Count occurrences |
| [LC 844](https://leetcode.com/problems/backspace-string-compare/) | Backspace String Compare 🔥 | Reverse scan with pointer |
| [LC 392](https://leetcode.com/problems/is-subsequence/) | Is Subsequence 🔥 | Two-array slow/fast scan |

---

## 6. Quick Identification Guide

```
Is array sorted (or can be sorted)?          → Opposite direction (Pattern 1)
Remove/find duplicates in-place?             → Same direction slow/fast (Pattern 2)
Linked list cycle or middle?                 → Floyd's slow/fast (Pattern 2)
Sort by 3 categories?                        → Dutch Flag (Pattern 3)
Merge two sorted arrays?                     → Three pointers (Pattern 4)
"Find pair with sum X"?                      → Pattern 1 (sort first if needed)
"Minimum window / longest subarray"?         → Use Sliding Window instead
"Palindrome check with one skip allowed?"    → Pattern 1 + helper (LC 680)
"Find duplicate, O(1) space, no modify?"     → Floyd's cycle on array index (LC 287)
"Is string B a subsequence of A?"            → Two-array slow/fast (LC 392, Pattern 5)
```

---

## 7. Problem List

### LinkedIn Core 4 — Starter Checklist
| # | Problem | Difficulty | Key Idea |
|---|---------|-----------|----------|
| [LC 11](https://leetcode.com/problems/container-with-most-water/) | Container With Most Water 🔥🔥 | Medium | Move shorter side inward |
| [LC 15](https://leetcode.com/problems/3sum/) | 3Sum 🔥🔥 | Medium | Fix one + opposite two-pointer; skip dupes |
| [LC 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | Two Sum II 🔥🔥 | Medium | Classic left/right opposite |
| [LC 42](https://leetcode.com/problems/trapping-rain-water/) | Trapping Rain Water 🔥🔥 | Hard | Track leftMax / rightMax |

---

### NeetCode 150 — Two Pointers Set
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 125](https://leetcode.com/problems/valid-palindrome/) | Valid Palindrome 🔥🔥 | Easy | Opposite direction |
| [LC 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | Two Sum II 🔥🔥 | Medium | Opposite direction |
| [LC 15](https://leetcode.com/problems/3sum/) | 3Sum 🔥🔥 | Medium | Fix + opposite |
| [LC 11](https://leetcode.com/problems/container-with-most-water/) | Container With Most Water 🔥🔥 | Medium | Opposite direction |
| [LC 42](https://leetcode.com/problems/trapping-rain-water/) | Trapping Rain Water 🔥🔥 | Hard | Opposite direction |

### Additional Must-Solve

| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | Remove Duplicates from Sorted Array | Easy | Slow/fast |
| [LC 283](https://leetcode.com/problems/move-zeroes/) | Move Zeroes | Easy | Slow/fast |
| [LC 75](https://leetcode.com/problems/sort-colors/) | Sort Colors | Medium | Dutch Flag |
| [LC 141](https://leetcode.com/problems/linked-list-cycle/) | Linked List Cycle | Easy | Floyd's |
| [LC 142](https://leetcode.com/problems/linked-list-cycle-ii/) | Linked List Cycle II | Medium | Floyd's |
| [LC 876](https://leetcode.com/problems/middle-of-the-linked-list/) | Middle of Linked List | Easy | Floyd's |
| [LC 88](https://leetcode.com/problems/merge-sorted-array/) | Merge Sorted Array | Easy | Three pointers |
| [LC 19](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | Remove Nth Node From End | Medium | Fast leads by N |
| [LC 680](https://leetcode.com/problems/valid-palindrome-ii/) | Valid Palindrome II 🔥🔥 | Easy | Pattern 1 + helper |
| [LC 287](https://leetcode.com/problems/find-the-duplicate-number/) | Find the Duplicate Number 🔥🔥 | Medium | Floyd's on array |
| [LC 392](https://leetcode.com/problems/is-subsequence/) | Is Subsequence 🔥 | Easy | Pattern 5 (Two Arrays) |
