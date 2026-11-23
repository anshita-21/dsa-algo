# Intervals Patterns 🔥🔥

> **Priority:** 🔥🔥 VH — dedicated category in NeetCode 150; shows up in scheduling, calendar, and range problems  
> **Cross-ref:** `dsa-algo/17_Greedy.md`, `dsa-algo/patterns/09_Heap_Patterns.md` (Meeting Rooms II)

---

## Table of Contents

1. [Core Idea](#1-core-idea)
2. [Pattern 1 — Merge Overlapping Intervals](#2-pattern-1--merge-overlapping-intervals)
3. [Pattern 2 — Insert Interval into Sorted List](#3-pattern-2--insert-interval-into-sorted-list)
4. [Pattern 3 — Minimum Removals / Non-overlapping](#4-pattern-3--minimum-removals--non-overlapping)
5. [Pattern 4 — Overlap Check / Meeting Rooms](#5-pattern-4--overlap-check--meeting-rooms)
6. [Pattern 5 — Covered / Contained Intervals](#6-pattern-5--covered--contained-intervals)
7. [Quick Identification Guide](#7-quick-identification-guide)
8. [Problem List](#8-problem-list)

---

## 1. Core Idea

**Two intervals `[a, b]` and `[c, d]` overlap if `a <= d && c <= b`.**

Most interval problems share two steps:
1. **Sort by start time** (or sometimes by end time for greedy problems).
2. **Linear scan** — compare current interval with the last merged/processed interval.

---

## 2. Pattern 1 — Merge Overlapping Intervals

**When to use:** Consolidate a list of possibly overlapping intervals into non-overlapping merged intervals.

```java
Arrays.sort(intervals, (a, b) -> a[0] - b[0]);  // sort by start

List<int[]> merged = new ArrayList<>();
merged.add(intervals[0]);

for (int i = 1; i < intervals.length; i++) {
    int[] last = merged.get(merged.size() - 1);
    if (intervals[i][0] <= last[1]) {
        last[1] = Math.max(last[1], intervals[i][1]);  // extend
    } else {
        merged.add(intervals[i]);  // no overlap — add new
    }
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 56](https://leetcode.com/problems/merge-intervals/) | Merge Intervals 🔥🔥 | Sort by start; extend last[1] when overlap |
| [LC 252](https://leetcode.com/problems/meeting-rooms/) | Meeting Rooms 🔥 | Can person attend all? — just check any overlap |

---

## 3. Pattern 2 — Insert Interval into Sorted List

**When to use:** One new interval needs to be merged into an already-sorted non-overlapping list.

```java
List<int[]> result = new ArrayList<>();
int i = 0, n = intervals.length;

// 1. Add all intervals ending before newInterval starts
while (i < n && intervals[i][1] < newInterval[0]) result.add(intervals[i++]);

// 2. Merge all overlapping intervals
while (i < n && intervals[i][0] <= newInterval[1]) {
    newInterval[0] = Math.min(newInterval[0], intervals[i][0]);
    newInterval[1] = Math.max(newInterval[1], intervals[i][1]);
    i++;
}
result.add(newInterval);

// 3. Add remaining
while (i < n) result.add(intervals[i++]);
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 57](https://leetcode.com/problems/insert-interval/) | Insert Interval 🔥🔥 | Three-phase linear scan — before / overlap / after |

---

## 4. Pattern 3 — Minimum Removals / Non-overlapping (Greedy)

**When to use:** Remove fewest intervals so the rest are non-overlapping. Greedy: sort by **end time**, always keep the interval ending earliest.

```java
Arrays.sort(intervals, (a, b) -> a[1] - b[1]);  // sort by END

int count = 0, end = intervals[0][1];
for (int i = 1; i < intervals.length; i++) {
    if (intervals[i][0] < end) {
        count++;   // overlap — remove current (keep the one ending sooner)
    } else {
        end = intervals[i][1];  // no overlap — update end
    }
}
return count;
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 435](https://leetcode.com/problems/non-overlapping-intervals/) | Non-overlapping Intervals 🔥🔥 | Sort by end; greedy keep earliest-ending |
| [LC 452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) | Min Arrows to Burst Balloons 🔥 | Same greedy — count non-overlapping groups |

---

## 5. Pattern 4 — Overlap Check / Meeting Rooms

**When to use:** Can one person attend all meetings? Or how many rooms are needed?

```java
// Meeting Rooms I — can attend all?
Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
for (int i = 1; i < intervals.length; i++) {
    if (intervals[i][0] < intervals[i-1][1]) return false;
}
return true;
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 252](https://leetcode.com/problems/meeting-rooms/) | Meeting Rooms 🔥 | Sort by start; check adjacent overlap |
| [LC 253](https://leetcode.com/problems/meeting-rooms-ii/) | Meeting Rooms II 🔥🔥 | Min-heap tracking end times (see Heap patterns) |

---

## 6. Pattern 5 — Covered / Contained Intervals

**When to use:** Count (or remove) intervals that are **fully contained inside another** interval — `[c, d]` is covered by `[a, b]` when `a <= c && d <= b`. Distinct from Merge/Non-overlapping: partial overlap does **not** count, only full containment.

**The trick is the sort comparator** — sort by start **ascending**, but on a **tie break by end descending**:

```java
Arrays.sort(intervals, (a, b) ->
    a[0] == b[0] ? Integer.compare(b[1], a[1])   // same start → LONGER first
                 : Integer.compare(a[0], b[0]));  // else → smaller start first

int count = 1, pos = 0;                 // first interval is never covered
for (int i = 1; i < intervals.length; i++) {
    int[] curr = intervals[pos];        // widest right-end seen so far
    int[] next = intervals[i];
    if (curr[0] <= next[0] && curr[1] >= next[1]) continue;  // next is covered — skip
    count++;                            // not covered — it survives
    pos = i;                            // advance the "container" reference
}
return count;                           // # of intervals remaining after removing covered ones
```

**Why the tie-break matters:** once sorted by start-ascending, any later interval already has `curr[0] <= next[0]`, so coverage reduces to a single check `curr[1] >= next[1]`. But when two intervals **share a start**, the longer one must come first — otherwise the shorter (covered) one is seen first and wrongly counted as a survivor. Start-ASC / **end-DESC** guarantees the container is always processed before the interval it covers.

- **Complexity:** O(n log n) sort + O(n) scan.
- **Edge:** tracking `pos` (widest-end interval) instead of just `end` is optional here — since start is non-decreasing, `Math.max(end, next[1])` on a plain `int end` works too; the `pos` form just keeps the full interval handy.

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 1288](https://leetcode.com/problems/remove-covered-intervals/) | Remove Covered Intervals 🔥 | Sort start-ASC / end-DESC; count non-covered in one scan |

---

## 7. Quick Identification Guide

| Signal in problem | Pattern |
|---|---|
| "Merge overlapping intervals" / "merge calendar events" | Pattern 1 — Sort + extend |
| "Insert new interval into sorted list" | Pattern 2 — Three-phase scan |
| "Minimum removals to make non-overlapping" | Pattern 3 — Greedy sort by end |
| "Can attend all meetings?" / "How many rooms needed?" | Pattern 4 — Overlap check / heap |
| "Remove intervals covered by another" / "fully contained" | Pattern 5 — Sort start-ASC / end-DESC |

---

## 8. Problem List

### LinkedIn Core 4 — Starter Checklist
| # | Problem | Difficulty | Key Idea |
|---|---------|-----------|----------|
| [LC 56](https://leetcode.com/problems/merge-intervals/) | Merge Intervals 🔥🔥 | Medium | Sort by start; extend end greedily |
| [LC 435](https://leetcode.com/problems/non-overlapping-intervals/) | Non-overlapping Intervals 🔥🔥 | Medium | Sort by end; greedy keep earliest-ending |
| [LC 57](https://leetcode.com/problems/insert-interval/) | Insert Interval 🔥🔥 | Medium | Three-phase scan (before / merge / after) |
| [LC 252](https://leetcode.com/problems/meeting-rooms/) | Meeting Rooms 🔥 | Easy | Sort by start; any overlap → false |

---

### NeetCode 150 — Intervals Set
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 57](https://leetcode.com/problems/insert-interval/) | Insert Interval 🔥🔥 | Medium | Three-phase linear scan |
| [LC 56](https://leetcode.com/problems/merge-intervals/) | Merge Intervals 🔥🔥 | Medium | Sort by start + extend |
| [LC 435](https://leetcode.com/problems/non-overlapping-intervals/) | Non-overlapping Intervals 🔥🔥 | Medium | Greedy sort by end |
| [LC 252](https://leetcode.com/problems/meeting-rooms/) | Meeting Rooms 🔥 | Easy | Overlap check |
| [LC 253](https://leetcode.com/problems/meeting-rooms-ii/) | Meeting Rooms II 🔥🔥 | Medium | Min-heap on end times |

### Additional Must-Solve
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) | Min Arrows to Burst Balloons 🔥 | Medium | Greedy — sort by end |
| [LC 1851](https://leetcode.com/problems/minimum-interval-to-include-each-query/) | Minimum Interval to Include Each Query 🔥 | Hard | Sort + min-heap on interval length |
| [LC 986](https://leetcode.com/problems/interval-list-intersections/) | Interval List Intersections 🔥 | Medium | Two-pointer on two sorted lists |
| [LC 1288](https://leetcode.com/problems/remove-covered-intervals/) | Remove Covered Intervals 🔥 | Medium | Sort start-ASC / end-DESC; count non-covered |
