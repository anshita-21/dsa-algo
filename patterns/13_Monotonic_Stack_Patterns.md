# Monotonic Stack Patterns 🔥🔥

> **Priority:** 🔥🔥 VH — appears frequently in Tier-1 screening rounds; next/previous greater/smaller element family  
> **Cross-ref:** `dsa-algo/11_Stack.md`

---

## Table of Contents

1. [Core Idea](#1-core-idea)
2. [Pattern 1 — Next Greater Element (Monotonic Decreasing)](#2-pattern-1--next-greater-element-monotonic-decreasing)
3. [Pattern 2 — Previous Greater / Previous Smaller](#3-pattern-2--previous-greater--previous-smaller)
4. [Pattern 3 — Circular Array (Next Greater)](#4-pattern-3--circular-array-next-greater)
5. [Pattern 4 — Histogram / Area Problems](#5-pattern-4--histogram--area-problems)
6. [Quick Identification Guide](#6-quick-identification-guide)
7. [Problem List](#7-problem-list)

---

## 1. Core Idea

A **monotonic stack** maintains elements in monotonically increasing or decreasing order. When the invariant breaks (a new element is larger/smaller than the top), pop all elements that violate it — the popped element found its answer.

**Two flavors:**
- **Monotonic Decreasing stack** → finds next/previous **greater** element
- **Monotonic Increasing stack** → finds next/previous **smaller** element

---

## 2. Pattern 1 — Next Greater Element (Monotonic Decreasing)

**When to use:** "For each element, find the first element to its right that is greater."

```java
int[] result = new int[nums.length];
Arrays.fill(result, -1);
Deque<Integer> stack = new ArrayDeque<>();  // stores indices

for (int i = 0; i < nums.length; i++) {
    while (!stack.isEmpty() && nums[stack.peek()] < nums[i]) {
        result[stack.pop()] = nums[i];  // i is the next greater for stack top
    }
    stack.push(i);
}
// remaining elements in stack have no next greater → stay -1
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 739](https://leetcode.com/problems/daily-temperatures/) | Daily Temperatures 🔥🔥 | Store index; answer = i - stack.pop() |
| [LC 496](https://leetcode.com/problems/next-greater-element-i/) | Next Greater Element I 🔥🔥 | Build NGE map for nums2, look up nums1 |
| [LC 901](https://leetcode.com/problems/online-stock-span/) | Online Stock Span 🔥 | Monotonic decreasing — pop spans |

---

## 3. Pattern 2 — Previous Greater / Previous Smaller

**When to use:** Boundaries for histogram bars or "how many consecutive days previous was smaller."

```java
// Previous Greater Element — iterate forward, stack tracks candidates
Deque<Integer> stack = new ArrayDeque<>();
for (int i = 0; i < nums.length; i++) {
    while (!stack.isEmpty() && stack.peek() <= nums[i]) {
        stack.pop();
    }
    prevGreater[i] = stack.isEmpty() ? -1 : stack.peek();
    stack.push(nums[i]);
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 901](https://leetcode.com/problems/online-stock-span/) | Online Stock Span 🔥 | Pop while stack top ≤ current; span = accumulated pops |
| [LC 84](https://leetcode.com/problems/largest-rectangle-in-histogram/) | Largest Rectangle in Histogram 🔥🔥 | Find previous + next smaller boundary per bar |

---

## 4. Pattern 3 — Circular Array (Next Greater)

**When to use:** Circular array — wrap around using `i % n` with 2× traversal.

```java
int n = nums.length;
int[] result = new int[n];
Arrays.fill(result, -1);
Deque<Integer> stack = new ArrayDeque<>();

for (int i = 0; i < 2 * n; i++) {
    while (!stack.isEmpty() && nums[stack.peek()] < nums[i % n]) {
        result[stack.pop()] = nums[i % n];
    }
    if (i < n) stack.push(i);
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 503](https://leetcode.com/problems/next-greater-element-ii/) | Next Greater Element II 🔥 | Traverse 2× the array with i % n |

---

## 5. Pattern 4 — Histogram / Area Problems

**When to use:** "Largest rectangle" or "trapped water" — need left and right boundaries per element.

```java
// Largest Rectangle in Histogram
int maxArea = 0;
Deque<Integer> stack = new ArrayDeque<>();
int[] heights = Arrays.copyOf(h, h.length + 1);  // sentinel 0

for (int i = 0; i <= heights.length - 1; i++) {
    while (!stack.isEmpty() && heights[stack.peek()] > heights[i]) {
        int height = heights[stack.pop()];
        int width = stack.isEmpty() ? i : i - stack.peek() - 1;
        maxArea = Math.max(maxArea, height * width);
    }
    stack.push(i);
}
return maxArea;
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 84](https://leetcode.com/problems/largest-rectangle-in-histogram/) | Largest Rectangle in Histogram 🔥🔥 | Monotonic increasing stack; pop on smaller bar |
| [LC 85](https://leetcode.com/problems/maximal-rectangle/) | Maximal Rectangle 🔥 | Reduce to histogram per row; apply LC 84 |
| [LC 42](https://leetcode.com/problems/trapping-rain-water/) | Trapping Rain Water 🔥🔥 | Two-pointer or monotonic stack |

---

## 6. Quick Identification Guide

| Signal in problem | Pattern |
|---|---|
| "Next greater / warmer / higher to the right" | Pattern 1 — Monotonic decreasing |
| "Previous greater / span / consecutive smaller" | Pattern 2 — Previous boundary |
| "Circular array + next greater" | Pattern 3 — 2× traversal + i%n |
| "Largest rectangle / maximal area in grid" | Pattern 4 — Histogram + sentinel |

---

## 7. Problem List

### LinkedIn Core 4 — Starter Checklist
| # | Problem | Difficulty | Key Idea |
|---|---------|-----------|----------|
| [LC 739](https://leetcode.com/problems/daily-temperatures/) | Daily Temperatures 🔥🔥 | Medium | Mono decreasing stack — store indices; days = i - popped |
| [LC 503](https://leetcode.com/problems/next-greater-element-ii/) | Next Greater Element II 🔥 | Medium | Circular — traverse 2× with i%n |
| [LC 84](https://leetcode.com/problems/largest-rectangle-in-histogram/) | Largest Rectangle in Histogram 🔥🔥 | Hard | Mono increasing stack — pop on smaller, compute area |
| [LC 901](https://leetcode.com/problems/online-stock-span/) | Online Stock Span 🔥 | Medium | Mono decreasing — pop and accumulate span |

---

### Additional Must-Solve
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 496](https://leetcode.com/problems/next-greater-element-i/) | Next Greater Element I 🔥🔥 | Easy | Build NGE map; look up |
| [LC 85](https://leetcode.com/problems/maximal-rectangle/) | Maximal Rectangle 🔥 | Hard | Histogram per row |
| [LC 42](https://leetcode.com/problems/trapping-rain-water/) | Trapping Rain Water 🔥🔥 | Hard | Two-pointer or stack |
| [LC 907](https://leetcode.com/problems/sum-of-subarray-minimums/) | Sum of Subarray Minimums 🔥 | Medium | Contribution technique + mono stack |
| [LC 1475](https://leetcode.com/problems/final-prices-with-a-special-discount-in-a-shop/) | Final Prices with Special Discount 🔥 | Easy | Next smaller or equal (mono non-decreasing) |
