# Heap Patterns 🔥

> **Source:** [LeetCode Discuss — Master Heap by Solving 23 Questions in 4 Patterns](https://leetcode.com/discuss/general-discussion/1127238/master-heap-by-solving-23-questions-in-4-patterns-category)  
> **Priority:** 🔥 H — Top K and K-way merge are Tier-1 favourites  
> **Cross-ref:** `dsa-algo/14_Binary_Heap.md`  
> **Cross-ref:** `patterns/05_Graph_Patterns.md` — Dijkstra is essentially a heap-based K-way greedy expansion on a graph

---

## Table of Contents

1. [Heap Basics (Java)](#1-heap-basics-java)
2. [Pattern 1 — Top K Elements](#2-pattern-1--top-k-elements)
3. [Pattern 2 — K-way Merge](#3-pattern-2--k-way-merge)
4. [Pattern 3 — Two Heaps](#4-pattern-3--two-heaps)
5. [Pattern 4 — Scheduling / Greedy with Heap](#5-pattern-4--scheduling--greedy-with-heap)
6. [Quick Identification Guide](#6-quick-identification-guide)
7. [Problem List](#7-problem-list)

---

## 1. Heap Basics (Java)

```java
// Min-heap (default)
PriorityQueue<Integer> minHeap = new PriorityQueue<>();

// Max-heap
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());

// Custom comparator (e.g., sort by second element)
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[1], b[1]));

// Key operations
pq.offer(x);     // insert — O(log n)
pq.poll();       // remove min/max — O(log n)
pq.peek();       // view min/max — O(1)
pq.size();
```

> ⚠️ **Comparator overflow gotcha:** `(a, b) -> a - b` overflows when values include large negatives (e.g., `Integer.MIN_VALUE - 1`). Always use `Integer.compare(a, b)` or `Comparator.comparingInt(...)` instead.

---

## 2. Pattern 1 — Top K Elements

**When to use:** Find K largest/smallest/most-frequent elements.

**Key trick:** Use a min-heap of size K to find K largest elements.
- Min-heap size K → top element is the Kth largest
- When heap exceeds size K → poll (removes smallest, keeping top K)

```java
// Kth Largest Element in Array — LC 215
int findKthLargest(int[] nums, int k) {
    PriorityQueue<Integer> minHeap = new PriorityQueue<>();
    for (int n : nums) {
        minHeap.offer(n);
        if (minHeap.size() > k) minHeap.poll();  // discard smallest
    }
    return minHeap.peek();                        // Kth largest = heap top
}

// Top K Frequent Elements — LC 347
int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);
    // Min-heap by frequency, size K
    PriorityQueue<Map.Entry<Integer, Integer>> pq =
        new PriorityQueue<>(Comparator.comparingInt(Map.Entry::getValue));
    for (var entry : freq.entrySet()) {
        pq.offer(entry);
        if (pq.size() > k) pq.poll();
    }
    return pq.stream().mapToInt(Map.Entry::getKey).toArray();
}
```

**Canonical problems:**
| # | Problem | Difficulty |
|---|---------|-----------|
| [LC 215](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Kth Largest Element in Array 🔥🔥 | Medium |
| [LC 347](https://leetcode.com/problems/top-k-frequent-elements/) | Top K Frequent Elements 🔥🔥 | Medium |
| [LC 692](https://leetcode.com/problems/top-k-frequent-words/) | Top K Frequent Words ⚡ | Medium |
| [LC 973](https://leetcode.com/problems/k-closest-points-to-origin/) | K Closest Points to Origin 🔥🔥 | Medium |
| [LC 703](https://leetcode.com/problems/kth-largest-element-in-a-stream/) | Kth Largest Element in Stream 🔥 | Easy |
| [LC 1985](https://leetcode.com/problems/find-the-kth-largest-integer-in-the-array/) | Find Kth Largest Integer ⚡ | Medium |

---

## 3. Pattern 2 — K-way Merge

**When to use:** Merge K sorted lists/arrays, find smallest range across K lists.

**Key trick:** Min-heap stores one element from each list. Poll min, push next from same list.

```java
// Merge K Sorted Lists — LC 23
ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>(Comparator.comparingInt(n -> n.val));
    for (ListNode node : lists) if (node != null) pq.offer(node);

    ListNode dummy = new ListNode(0), curr = dummy;
    while (!pq.isEmpty()) {
        curr.next = pq.poll();
        curr = curr.next;
        if (curr.next != null) pq.offer(curr.next);
    }
    return dummy.next;
}

// Kth Smallest in Sorted Matrix — LC 378
int kthSmallest(int[][] matrix, int k) {
    int n = matrix.length;
    // [value, row, col]
    PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[0]));
    for (int i = 0; i < n; i++) pq.offer(new int[]{matrix[i][0], i, 0});
    int result = 0;
    while (k-- > 0) {
        int[] curr = pq.poll();
        result = curr[0];
        if (curr[2] + 1 < n) pq.offer(new int[]{matrix[curr[1]][curr[2]+1], curr[1], curr[2]+1});
    }
    return result;
}
```

**Canonical problems:**
| # | Problem | Difficulty |
|---|---------|-----------|
| [LC 23](https://leetcode.com/problems/merge-k-sorted-lists/) | Merge K Sorted Lists 🔥🔥 | Hard |
| [LC 378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) | Kth Smallest in Sorted Matrix 🔥🔥 | Medium |
| [LC 373](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/) | Find K Pairs with Smallest Sums 🔥 | Medium |
| [LC 632](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/) | Smallest Range Covering K Lists 🔥 | Hard |
| [LC 355](https://leetcode.com/problems/design-twitter/) | Design Twitter 🔥🔥 | Medium |

<details>
<summary><b>💡 Java Solution — Design Twitter</b></summary>

```java
// LC 355 — Design Twitter
// getNewsFeed: K-way merge of at most 10 tweets from each followed user
class Twitter {
    private Map<Integer, List<int[]>> tweets = new HashMap<>(); // userId -> [{time, tweetId}]
    private Map<Integer, Set<Integer>> follows = new HashMap<>();
    private int timer = 0;

    public void postTweet(int userId, int tweetId) {
        tweets.computeIfAbsent(userId, k -> new ArrayList<>()).add(new int[]{timer++, tweetId});
    }

    public List<Integer> getNewsFeed(int userId) {
        // Max-heap on timestamp
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> b[0] - a[0]);
        Set<Integer> feed = new HashSet<>(follows.getOrDefault(userId, new HashSet<>()));
        feed.add(userId);
        for (int uid : feed) {
            List<int[]> t = tweets.getOrDefault(uid, List.of());
            if (!t.isEmpty()) {
                int idx = t.size() - 1;
                pq.offer(new int[]{t.get(idx)[0], t.get(idx)[1], uid, idx});
            }
        }
        List<Integer> result = new ArrayList<>();
        while (!pq.isEmpty() && result.size() < 10) {
            int[] top = pq.poll();
            result.add(top[1]);
            if (top[3] > 0) {
                List<int[]> t = tweets.get(top[2]);
                int idx = top[3] - 1;
                pq.offer(new int[]{t.get(idx)[0], t.get(idx)[1], top[2], idx});
            }
        }
        return result;
    }

    public void follow(int followerId, int followeeId) {
        follows.computeIfAbsent(followerId, k -> new HashSet<>()).add(followeeId);
    }

    public void unfollow(int followerId, int followeeId) {
        follows.getOrDefault(followerId, new HashSet<>()).remove(followeeId);
    }
}
```

---

</details>
<br/>

---

## 4. Pattern 3 — Two Heaps

**When to use:** Maintain running median, split stream into two halves.

**Key trick:** Max-heap for lower half + min-heap for upper half. Median = top of one or average of both.

```java
// Find Median from Data Stream — LC 295
class MedianFinder {
    PriorityQueue<Integer> lo = new PriorityQueue<>(Comparator.reverseOrder()); // max-heap
    PriorityQueue<Integer> hi = new PriorityQueue<>();                           // min-heap

    void addNum(int num) {
        lo.offer(num);
        hi.offer(lo.poll());         // balance: lo max goes to hi
        if (lo.size() < hi.size())
            lo.offer(hi.poll());     // keep lo.size() >= hi.size()
    }
    double findMedian() {
        return lo.size() > hi.size()
            ? lo.peek()
            : (lo.peek() + hi.peek()) / 2.0;
    }
}
```

**Canonical problems:**
| # | Problem | Difficulty |
|---|---------|-----------|
| [LC 295](https://leetcode.com/problems/find-median-from-data-stream/) | Find Median from Data Stream 🔥🔥 | Hard |
| [LC 480](https://leetcode.com/problems/sliding-window-median/) | Sliding Window Median 🔥 | Hard |

**LC 480 — Sliding Window Median** extends LC 295 with a sliding window. The key challenge: when an element leaves the window, it might be inside the heap (not at the top). Use **lazy deletion**: mark elements for removal in a `HashMap`, and skip marked elements when polling.

<details>
<summary><b>💡 Java Solution — Sliding Window Median</b></summary>

```java
// LC 480 — Sliding Window Median (lazy deletion approach)
// Two heaps: maxHeap (lower half) + minHeap (upper half)
// toRemove map: marks elements that have left the window but are still in heaps
double[] medianSlidingWindow(int[] nums, int k) {
    PriorityQueue<Integer> lo = new PriorityQueue<>(Comparator.reverseOrder()); // max-heap
    PriorityQueue<Integer> hi = new PriorityQueue<>(); // min-heap
    Map<Integer, Integer> toRemove = new HashMap<>();
    double[] result = new double[nums.length - k + 1];

    // Initialize with first window
    for (int i = 0; i < k; i++) lo.offer(nums[i]);
    for (int i = 0; i < k / 2; i++) hi.offer(lo.poll());

    for (int i = k; i <= nums.length; i++) {
        result[i - k] = k % 2 == 0
            ? ((double) lo.peek() + hi.peek()) / 2.0
            : lo.peek();

        if (i == nums.length) break;

        int outgoing = nums[i - k], incoming = nums[i];
        toRemove.merge(outgoing, 1, Integer::sum);

        // Add incoming
        if (incoming <= lo.peek()) lo.offer(incoming);
        else hi.offer(incoming);

        // Rebalance after lazy removal
        lazyClean(lo, toRemove); lazyClean(hi, toRemove);
        balance(lo, hi);
    }
    return result;
}
private void lazyClean(PriorityQueue<Integer> heap, Map<Integer, Integer> toRemove) {
    while (!heap.isEmpty() && toRemove.getOrDefault(heap.peek(), 0) > 0) {
        toRemove.merge(heap.poll(), -1, Integer::sum);
        toRemove.entrySet().removeIf(e -> e.getValue() == 0);
    }
}
private void balance(PriorityQueue<Integer> lo, PriorityQueue<Integer> hi) {
    while (lo.size() < hi.size()) lo.offer(hi.poll());
    while (lo.size() > hi.size() + 1) hi.offer(lo.poll());
}
```

---

</details>
<br/>

---

## 5. Pattern 4 — Scheduling / Greedy with Heap

**When to use:** Task scheduling, meeting rooms, CPU simulation, interval management.

```java
// Task Scheduler — LC 621
int leastInterval(char[] tasks, int n) {
    int[] freq = new int[26];
    for (char c : tasks) freq[c - 'A']++;
    PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
    for (int f : freq) if (f > 0) maxHeap.offer(f);

    Queue<int[]> cooldown = new LinkedList<>(); // [remaining freq, available time]
    int time = 0;
    while (!maxHeap.isEmpty() || !cooldown.isEmpty()) {
        time++;
        if (!maxHeap.isEmpty()) {
            int f = maxHeap.poll() - 1;
            if (f > 0) cooldown.offer(new int[]{f, time + n});
        }
        if (!cooldown.isEmpty() && cooldown.peek()[1] == time)
            maxHeap.offer(cooldown.poll()[0]);
    }
    return time;
}

// Meeting Rooms II — LC 253 (min-heap of end times)
int minMeetingRooms(int[][] intervals) {
    Arrays.sort(intervals, Comparator.comparingInt(a -> a[0]));
    PriorityQueue<Integer> endTimes = new PriorityQueue<>(); // min-heap
    for (int[] interval : intervals) {
        if (!endTimes.isEmpty() && endTimes.peek() <= interval[0])
            endTimes.poll();         // room freed up
        endTimes.offer(interval[1]);
    }
    return endTimes.size();
}
```

**O(1) math formula** (preferred first answer in interviews): `max(tasks.length, (maxFreq - 1) * (n + 1) + countOfMaxFreq)`

<details>
<summary><b>💡 Java Solution — Task Scheduler (Math Formula)</b></summary>

```java
// LC 621 — Task Scheduler (math formula approach — O(n) time, O(1) space)
int leastInterval(char[] tasks, int n) {
    int[] freq = new int[26];
    for (char c : tasks) freq[c - 'A']++;
    Arrays.sort(freq);
    int maxFreq = freq[25];
    // Count how many tasks share the maximum frequency
    int countOfMaxFreq = 0;
    for (int f : freq) if (f == maxFreq) countOfMaxFreq++;
    // Either we can fit all tasks perfectly, or the idle slots formula applies
    return Math.max(tasks.length, (maxFreq - 1) * (n + 1) + countOfMaxFreq);
}
```

---

</details>
<br/>

**Canonical problems:**
| # | Problem | Difficulty |
|---|---------|-----------|
| [LC 621](https://leetcode.com/problems/task-scheduler/) | Task Scheduler 🔥🔥 | Medium |
| [LC 253](https://leetcode.com/problems/meeting-rooms-ii/) | Meeting Rooms II 🔥🔥 | Medium |
| [LC 502](https://leetcode.com/problems/ipo/) | IPO 🔥🔥 | Hard |
| [LC 767](https://leetcode.com/problems/reorganize-string/) | Reorganize String 🔥 | Medium |
| [LC 1882](https://leetcode.com/problems/process-tasks-using-servers/) | Process Tasks Using Servers ⚡ | Medium |
| [LC 2402](https://leetcode.com/problems/meeting-rooms-iii/) | Meeting Rooms III ⚡ | Hard |
| [LC 1675](https://leetcode.com/problems/minimize-deviation-in-array/) | Minimize Deviation in Array ⚡ | Hard |

<details>
<summary><b>💡 Java Solution — IPO</b></summary>

```java
// LC 502 — IPO (Maximize Capital)
// Greedy: always pick the most profitable project you can currently afford
int findMaximizedCapital(int k, int w, int[] profits, int[] capital) {
    int n = profits.length;
    int[][] projects = new int[n][2];
    for (int i = 0; i < n; i++) projects[i] = new int[]{capital[i], profits[i]};
    Arrays.sort(projects, Comparator.comparingInt(a -> a[0])); // sort by required capital

    PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
    int idx = 0;
    for (int i = 0; i < k; i++) {
        // Unlock all projects we can currently afford
        while (idx < n && projects[idx][0] <= w) maxHeap.offer(projects[idx++][1]);
        if (maxHeap.isEmpty()) break;
        w += maxHeap.poll(); // take the most profitable
    }
    return w;
}
```

---

</details>
<br/>

---

## 6. Quick Identification Guide

```
"K largest / K smallest / Kth element"              → Min-heap of size K (Pattern 1)
"top K frequent"                                     → Min-heap by frequency (Pattern 1)
"merge K sorted lists/arrays"                        → K-way merge with heap (Pattern 2)
"Kth smallest in sorted matrix"                      → K-way merge (Pattern 2)
"running median / median from stream"                → Two heaps (Pattern 3)
"median of sliding window"                           → Two heaps + lazy deletion (LC 480)
"task scheduling / CPU simulation"                   → Scheduling heap (Pattern 4)
"meeting rooms / min rooms needed"                   → Sort + min-heap of end times (Pattern 4)
"maximize profit given capital budget, pick K projects" → Two-heap greedy (LC 502)
"design feed with K-way merge"                       → Heap K-way merge (LC 355)
```

---

## 7. Problem List

### LinkedIn Core 4 — Starter Checklist
| # | Problem | Difficulty | Key Idea |
|---|---------|-----------|----------|
| [LC 215](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Kth Largest Element in an Array 🔥🔥 | Medium | Min-heap of size K |
| [LC 347](https://leetcode.com/problems/top-k-frequent-elements/) | Top K Frequent Elements 🔥🔥 | Medium | Min-heap on frequency |
| [LC 973](https://leetcode.com/problems/k-closest-points-to-origin/) | K Closest Points to Origin 🔥🔥 | Medium | Max-heap on distance (size K) |
| [LC 703](https://leetcode.com/problems/kth-largest-element-in-a-stream/) | Kth Largest in Stream 🔥 | Easy | Min-heap of size K maintained on insert |

---

### NeetCode 150 — Heap Set
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 703](https://leetcode.com/problems/kth-largest-element-in-a-stream/) | Kth Largest in Stream 🔥 | Easy | Top K |
| [LC 1046](https://leetcode.com/problems/last-stone-weight/) | Last Stone Weight ⚡ | Easy | Max-heap |
| [LC 973](https://leetcode.com/problems/k-closest-points-to-origin/) | K Closest Points to Origin 🔥🔥 | Medium | Top K |
| [LC 215](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Kth Largest Element 🔥🔥 | Medium | Top K |
| [LC 621](https://leetcode.com/problems/task-scheduler/) | Task Scheduler 🔥🔥 | Medium | Scheduling |
| [LC 355](https://leetcode.com/problems/design-twitter/) | Design Twitter 🔥🔥 | Medium | K-way merge |
| [LC 295](https://leetcode.com/problems/find-median-from-data-stream/) | Find Median from Data Stream 🔥🔥 | Hard | Two heaps |

### Additional Must-Solve
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 347](https://leetcode.com/problems/top-k-frequent-elements/) | Top K Frequent Elements 🔥🔥 | Medium | Top K |
| [LC 23](https://leetcode.com/problems/merge-k-sorted-lists/) | Merge K Sorted Lists 🔥🔥 | Hard | K-way merge |
| [LC 378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) | Kth Smallest in Sorted Matrix 🔥🔥 | Medium | K-way merge |
| [LC 253](https://leetcode.com/problems/meeting-rooms-ii/) | Meeting Rooms II 🔥🔥 | Medium | Scheduling |
| [LC 502](https://leetcode.com/problems/ipo/) | IPO 🔥🔥 | Hard | Scheduling / Greedy |
| [LC 480](https://leetcode.com/problems/sliding-window-median/) | Sliding Window Median 🔥 | Hard | Two heaps |
| [LC 373](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/) | Find K Pairs with Smallest Sums 🔥 | Medium | K-way merge |
| [LC 632](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/) | Smallest Range Covering K Lists 🔥 | Hard | K-way merge |
