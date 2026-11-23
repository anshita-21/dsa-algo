# Greedy Algorithms

> 🎯 **Greedy Algorithms** — A paradigm for solving optimization problems by making the locally optimal choice at each step, aiming for a globally optimal solution.

> ### Interview Relevance Guide — Theory Sections
>
> #### Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**Activity Selection Problem**](#activity-selection-problem) | Classic greedy problem; frequently asked in interviews to test interval scheduling |  
> | [**Fractional Knapsack Problem**](#fractional-knapsack-problem) | Tests value-per-unit optimization; common comparison with 0/1 Knapsack (DP) |  
> | [**Job Sequencing Problem**](#job-sequencing-problem) | Tests deadline-based scheduling; slot assignment is a unique greedy pattern |
>
> #### Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**Greedy Algorithm Fundamentals**](#greedy-algorithm-fundamentals) | Provides the general framework and failure cases; helps identify when greedy applies |
>
> **~90% of the theory is interview-relevant.** All three core problems are FAANG favorites. Focus on understanding **why** the greedy choice works for each problem.

---

🟢 **Greedy Fundamentals**
- [1. Greedy Algorithm Fundamentals ⚡](#1-greedy-algorithm-fundamentals)
- [2. Minimum Number of Coins ⚡](#2-minimum-number-of-coins)
- [3. Minimum Operations to Convert Time ⚡](#3-minimum-operations-to-convert-time)
- [4. Activity Selection Problem 🔥](#4-activity-selection-problem)
- [5. Fractional Knapsack Problem 🔥](#5-fractional-knapsack-problem)
- [6. Job Sequencing Problem 🔥](#6-job-sequencing-problem)

🟢 **Interval & Scheduling**
- [7. N Meetings in One Room 🔥](#7-n-meetings-in-one-room)
- [8. Non-overlapping Intervals 🔥](#8-non-overlapping-intervals)
- [9. Minimum Number of Platforms 🔥](#9-minimum-number-of-platforms)
- [10. Minimum Number of Arrows to Burst Balloons ⚡](#10-minimum-number-of-arrows-to-burst-balloons)

🟢 **Assignment & Distribution**
- [11. Assign Cookies ⚡](#11-assign-cookies)
- [12. Lemonade Change ⚡](#12-lemonade-change)
- [13. Candy 🔥](#13-candy)

🔵 **Jump & Reachability**
- [14. Jump Game 🔥](#14-jump-game)
- [15. Jump Game II 🔥](#15-jump-game-ii)

🔵 **Optimization**
- [16. Gas Station 🔥](#16-gas-station)

🔴 **Advanced Greedy**
- [17. Task Scheduler 🔥](#17-task-scheduler)
- [18. Reorganize String ⚡](#18-reorganize-string)
- [19. Minimum Cost to Hire K Workers ⚡](#19-minimum-cost-to-hire-k-workers)

🔵 **Interval Merging**
- [21. Merge Intervals 🔥🔥](#21-merge-intervals)
- [22. Insert Interval 🔥🔥](#22-insert-interval)

🟢 **Array Greedy**

---

<a id="greedy-algorithm-fundamentals"></a>
<a id="1-greedy-algorithm-fundamentals"></a>
## 1. Greedy Algorithm Fundamentals ⚡

A **greedy algorithm** makes the locally optimal choice at each step, hoping to arrive at the globally optimal solution. Greedy algorithms are primarily used for **optimization problems** — problems that involve maximizing or minimizing a value.

### What Are Optimization Problems

An optimization problem requires finding the **best** solution among many feasible solutions:

| Problem | Objective |
|:---|:---|
| Shortest Path | Minimize distance/weight |
| Longest Path | Maximize distance/weight |
| Minimum Coins | Minimize number of coins used |
| Activity Selection | Maximize number of non-overlapping activities |

<a id="coin-change--a-greedy-walkthrough"></a>
### Coin Change — A Greedy Walkthrough

**Problem:** Given an infinite supply of coins with denominations `{10, 5, 2, 1}`, pay a given amount using the **minimum number of coins**.

**Greedy Strategy:**
1. Sort coins in **decreasing** order of value
2. For the largest coin, take as many as possible without exceeding the remaining amount
3. Subtract the taken value from the amount
4. Repeat with the next coin until the amount reaches zero

#### Dry-Run: Amount = 57

| Step | Coin | Count = floor(remaining / coin) | Coins Taken | Remaining Amount | Total Coins |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 10 | floor(57/10) = 5 | 5 | 57 - 50 = 7 | 5 |
| 2 | 5 | floor(7/5) = 1 | 1 | 7 - 5 = 2 | 6 |
| 3 | 2 | floor(2/2) = 1 | 1 | 2 - 2 = 0 | 7 |
| 4 | 1 | — | — | 0 (done) | **7** |

> 🔑 **Key Insight:** The greedy coin change works correctly for standard currency systems (Indian, US) but **fails for arbitrary denominations**.

<details>
<summary><b>💡 Insight: What "arbitrary denominations" means</b></summary>

**Standard currency systems** (like Indian: 1, 2, 5, 10, 25, 50, 100) are specifically designed so that the greedy approach (always pick the largest coin first) gives the **optimal** (minimum coins) answer.

**Arbitrary denominations** = any random set of coin values that weren't designed with the greedy property in mind, e.g., `{1, 3, 4}`.

**Example with `{1, 3, 4}`, target = 6:**
| Approach | Coins Used | Total Coins |
|:---|:---|:---:|
| Greedy | 4 + 1 + 1 | **3 coins** |
| Optimal (DP) | 3 + 3 | **2 coins** |

Greedy fails here because it grabs `4` first, leaving `2` which can only be made with two `1`s. DP explores all combinations and finds `3 + 3` is better.

**Takeaway:** For arbitrary/custom coin sets, use **Dynamic Programming** to guarantee the minimum number of coins.

---

</details>
<br/>

#### Greedy Coin Change Implementation

```java
import java.util.Arrays;

class CoinChange {
    static int minCoins(int[] coins, int amount) {
        // Sort coins in decreasing order
        Arrays.sort(coins);
        int n = coins.length;
        for (int i = 0; i < n / 2; i++) {
            int temp = coins[i];
            coins[i] = coins[n - 1 - i];
            coins[n - 1 - i] = temp;
        }

        int result = 0;
        for (int i = 0; i < n; i++) {
            if (coins[i] <= amount) {
                int count = amount / coins[i];
                result += count;
                amount -= count * coins[i];
            }
            if (amount == 0) break;
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(n log n) for sorting + O(n) traversal = O(n log n)  
**💾 Auxiliary Space:** O(1) auxiliary space

### General Structure of Greedy Algorithms

Every greedy algorithm follows this template:

```
function optimal(input):
    result = empty / 0
    for each item (selected by greedy criterion):
        if adding item to result is FEASIBLE:
            add item to result
    return result
```

The three core operations in every greedy algorithm:

1. 🎯 **Select** — Pick the next best-looking item (via sorting or priority queue)
2. ✅ **Feasibility Check** — Verify that adding this item doesn't violate constraints
3. 📦 **Include** — Add the item to the solution and update state

```mermaid
flowchart TD
    A["Initialize result = 0"] --> B["Select next item<br>(greedy criterion)"]
    B --> C{"Is it feasible<br>to include?"}
    C -- Yes --> D["Add item to result"]
    C -- No --> E["Ignore item"]
    D --> F{"More items?"}
    E --> F
    F -- Yes --> B
    F -- No --> G["Return result"]

    classDef purple fill:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,color:#fff
    classDef green fill:#059669,color:#fff
    classDef red fill:#DC2626,color:#fff
    classDef orange fill:#D97706,color:#fff

    class A purple
    class B cyan
    class C orange
    class D green
    class E red
    class F cyan
    class G purple
```

> 📝 **Note:** The **Select** step varies across algorithms. In some (Activity Selection, Fractional Knapsack), items are pre-sorted. In others (Dijkstra's, Prim's), a **priority queue** selects the next item dynamically.

### When Greedy Fails

Greedy does **not** guarantee optimal solutions for all problems. It picks the best-looking choice at each step without reconsidering past decisions.

#### Failure Case 1: Coin Change with Arbitrary Denominations

| Coins Available | Amount | Greedy Result | Optimal Result |
|:---|:---:|:---|:---|
| {18, 10, 1} | 20 | 1×18 + 2×1 = **3 coins** | 2×10 = **2 coins** |

![Greedy Failure Case - Arbitrary Coin Denominations](img/greedy_failure_coin_change.png)

> ⚠️ **Warning:** The greedy coin change only works for standard currency systems. For arbitrary denominations, use **Dynamic Programming**.

> 🎯 **Practice:** [LeetCode 322 — Coin Change](https://leetcode.com/problems/coin-change/) — the classic DP version of this problem. Solving it helps you understand exactly where and why greedy breaks down for arbitrary denominations.

#### Failure Case 2: Longest Path

![Greedy Algorithm Failure Case - Longest Path](img/longest_path_graph_corrected.png)

| Approach | Path | Total Weight |
|:---|:---|:---:|
| Greedy (pick largest edge) | S → B → C → D | 10 + 2 + 1 = **13** |
| Optimal | S → E → F → D | 1 + 20 + 5 = **26** |

> 🔑 **Key Point:** Greedy fails for longest path because a locally optimal edge choice (10 > 1) leads to a globally suboptimal path.

### Applications of Greedy Algorithms

#### Problems Where Greedy Gives Optimal Solutions

| Algorithm / Problem | What It Optimizes |
|:---|:---|
| 🔀 Activity Selection | Maximum non-overlapping activities |
| 🎒 Fractional Knapsack | Maximum value with weight limit |
| 📋 Job Sequencing | Maximum profit with deadlines |
| 🌳 Prim's Algorithm | Minimum Spanning Tree |
| 🌳 Kruskal's Algorithm | Minimum Spanning Tree |
| 🛤️ Dijkstra's Algorithm | Shortest Path |
| 🗜️ Huffman Coding | Optimal lossless compression |

#### Problems Where Greedy Gives Approximate Solutions

For **NP-hard problems** (no known polynomial-time exact solution), greedy provides solutions **within bounded approximation ratios**:

| Problem | Guarantee |
|:---|:---|
| Travelling Salesman Problem | Greedy solution is at most **2x** the optimal |

> 💡 **Tip:** When an exponential-time exact solution is impractical for large inputs, a greedy approximation with a known bound is often the pragmatic choice.

![Greedy vs DP — Decision Framework](img/greedy_vs_dp_flowchart.png)

---

<a id="2-minimum-number-of-coins"></a>
## 2. Minimum Number of Coins ⚡

**🎯 Problem:** [GFG — Minimum number of Coins](https://www.geeksforgeeks.org/problems/-minimum-number-of-coins4426/1)

📖 **Problem Statement:** Given a value `V`, find the **minimum number of coins** to make the change using Indian denomination coins `{1, 2, 5, 10, 20, 50, 100, 200, 500, 2000}`. Assume infinite supply of each denomination.

**Examples:**
- **Input:** `V = 43`
  **Output:** `4` (20 + 20 + 2 + 1)
- **Input:** `V = 1000`
  **Output:** `2` (500 + 500)

> 🔑 **Key Insight:** Indian currency denominations form a **canonical coin system** — greedy (always pick the largest coin that fits) is guaranteed to give the optimal answer. This is the direct application of the [Greedy Coin Change theory](#coin-change--a-greedy-walkthrough).

**Algorithm:**
1. Keep denominations sorted in decreasing order
2. For each denomination, take as many coins as possible (amount / coin)
3. Subtract the taken value and move to the next smaller denomination

```java
import java.util.ArrayList;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        int[] coins = {2000, 500, 200, 100, 50, 20, 10, 5, 2, 1};
        int V = 43;

        int count = 0;
        List<Integer> result = new ArrayList<>();
        for (int coin : coins) {
            int take = V / coin;
            count += take;
            for (int j = 0; j < take; j++) result.add(coin);
            V %= coin;
            if (V == 0) break;
        }
        System.out.println(count);  // 4
        System.out.println(result); // [20, 20, 2, 1]
    }
}
```

**⚡ Time Complexity:** O(n) where `n` is the number of denominations (fixed at 10)
**💾 Auxiliary Space:** O(1) ignoring result storage

---

<a id="3-minimum-operations-to-convert-time"></a>
## 3. Minimum Operations to Convert Time ⚡

**🎯 Problem:** [LeetCode 2224 — Minimum Number of Operations to Convert Time](https://leetcode.com/problems/minimum-number-of-operations-to-convert-time/)

📖 **Problem Statement:** Given two 24-hour times `current` and `correct` in `"HH:MM"` format, return the **minimum number of operations** to convert `current` to `correct`. Each operation adds exactly `1`, `5`, `15`, or `60` minutes.

**Examples:**
- **Input:** `current = "02:30"`, `correct = "04:35"`
  **Output:** `3` (+60, +60, +5)
- **Input:** `current = "11:00"`, `correct = "11:01"`
  **Output:** `1` (+1)

> 🔑 **Key Insight:** This is **greedy coin change in disguise**. The "denominations" are `{60, 15, 5, 1}` minutes — a canonical system where greedy works optimally. Convert both times to minutes, find the difference, and apply greedy coin change.

**Algorithm:**
1. Convert both times to total minutes and compute the difference
2. Apply greedy coin change with operations `{60, 15, 5, 1}` — take as many of the largest operation as possible, then move to the next

```java
public class Test {
    public static void main(String[] args) {
        String current = "02:30", correct = "04:35";

        int diff = (Integer.parseInt(correct.substring(0, 2)) * 60 + Integer.parseInt(correct.substring(3, 5)))
                 - (Integer.parseInt(current.substring(0, 2)) * 60 + Integer.parseInt(current.substring(3, 5)));

        int[] ops = {60, 15, 5, 1};
        int count = 0;
        for (int op : ops) {
            count += diff / op;
            diff %= op;
        }
        System.out.println(count); // 3
    }
}
```

**⚡ Time Complexity:** O(1) — fixed 4 operations
**💾 Auxiliary Space:** O(1)

---

<a id="activity-selection-problem"></a>
<a id="4-activity-selection-problem"></a>
## 4. Activity Selection Problem 🔥

> 🎯 **Practice:** [GFG — N Meetings in One Room](https://www.geeksforgeeks.org/problems/n-meetings-in-one-room-1587115620/1) — this is the same problem under its standard platform name.

### Problem Statement

Given a set of activities, each with a **start time** and **finish time**, and a single machine that can execute **only one activity at a time**, find the **maximum number of non-overlapping activities** the machine can perform.

- Two activities **overlap** if one starts before the other finishes
- Activities that share a boundary (one ends at the same time another starts) are **not** overlapping

Input: `{ (2,3), (1,4), (5,8), (6,10) }`  
Output: 2

Input: `{ (1,3), (2,4), (3,8), (10,11) }`  
Output: 3

### Example Walkthrough

**Input Activities:**

| Activity | Start | Finish |
|:---:|:---:|:---:|
| A1 | 1 | 3 |
| A2 | 2 | 4 |
| A3 | 3 | 8 |
| A4 | 10 | 11 |

![Activity Selection Timeline](img/activity_selection_timeline.png)

Possible valid selections:
- {A1, A3, A4} → 3 activities
- {A1, A4} → 2 activities
- {A2, A4} → 2 activities

**Maximum = 3** (picking A1, A3, A4)

### Approach Comparison

| Approach | Time Complexity | Description |
|:---|:---:|:---|
| Brute Force (Recursive) | O(2^n) | Try every subset, check validity |
| Dynamic Programming (LIS variant) | O(n²) | Convert to Longest Increasing Subsequence |
| **Greedy (Finish-Time Sort)** | **O(n log n)** | Sort by finish time, greedily pick |

### The Greedy Solution

#### Algorithm Steps

1. **Sort** all activities by finish time in increasing order
2. **Pick** the first activity (smallest finish time) — it is always part of an optimal solution
3. **Iterate** through remaining activities:
   - If the current activity's start time >= last selected activity's finish time → **select it**
   - Otherwise → **skip it** (overlapping)
4. Return the count of selected activities

```mermaid
flowchart TD
    A["Sort activities by<br>finish time"] --> B["Pick first activity"]
    B --> C["Move to next activity"]
    C --> D{"start_time >=<br>prev finish_time?"}
    D -- Yes --> E["Select this activity<br>Update previous"]
    D -- No --> F["Skip this activity"]
    E --> G{"More activities?"}
    F --> G
    G -- Yes --> C
    G -- No --> H["Return count"]

    classDef purple fill:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,color:#fff
    classDef green fill:#059669,color:#fff
    classDef red fill:#DC2626,color:#fff
    classDef orange fill:#D97706,color:#fff

    class A purple
    class B green
    class C cyan
    class D orange
    class E green
    class F red
    class G cyan
    class H purple
```

#### Dry-Run: Full Example

**Input:** `{(3,8), (2,4), (1,3), (10,11)}`

**Step 1 — Sort by finish time:**

`{(1,3), (2,4), (3,8), (10,11)}`

**Step 2 — Greedy selection:**

| Iteration | Current Activity | Prev Finish | start >= prev_finish? | Action | Result Count |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Init | (1, 3) | — | Always pick first | ✅ Select | 1 |
| 1 | (2, 4) | 3 | 2 >= 3? No | ❌️ Skip | 1 |
| 2 | (3, 8) | 3 | 3 >= 3? Yes | ✅ Select | 2 |
| 3 | (10, 11) | 8 | 10 >= 8? Yes | ✅ Select | 3 |

**Output: 3** activities selected → {(1,3), (3,8), (10,11)}

### Why Pick the Smallest Finish Time First

**Proof by contradiction:**

Suppose there exists a better solution S2 of length n2 > n1 that does **not** include the activity with the smallest finish time. Since the smallest-finish-time activity ends earliest, it can **always replace** the first activity of S2 without causing new overlaps. This yields a solution of the same length n2 that **does** include the smallest finish time — contradicting our assumption.

> 🔑 **Key Insight:** The activity with the smallest finish time is always part of at least one optimal solution. By picking it first, we leave the maximum remaining time for subsequent activities.

### Time Complexity Analysis

| Step | Work |
|:---|:---|
| Sort by finish time | O(n log n) |
| Initialize (pick first) | O(1) |
| Traverse remaining n-1 activities | O(n) |
| Each overlap check | O(1) |
| **Total** | **O(n log n)** |

### Java Implementation

```java
import java.util.Arrays;

class Activity {
    int start, finish;

    Activity(int start, int finish) {
        this.start = start;
        this.finish = finish;
    }
}

class ActivitySelection {

    static int maxActivity(Activity[] activities) {
        // Sort activities by finish time (increasing)
        Arrays.sort(activities, (a, b) -> a.finish - b.finish);

        // First activity (after sorting) is always selected
        int result = 1;
        int prev = 0;

        // Traverse remaining activities
        for (int i = 1; i < activities.length; i++) {
            // If current activity does not overlap with previously selected
            if (activities[i].start >= activities[prev].finish) {
                result++;
                prev = i;
            }
        }

        return result;
    }

    public static void main(String[] args) {
        Activity[] activities = {
            new Activity(12, 25),
            new Activity(10, 20),
            new Activity(20, 30)
        };

        System.out.println("Maximum activities: " + maxActivity(activities));
        // Output: Maximum activities: 2
    }
}
```

**⚡ Time Complexity:** O(n log n) — dominated by the sorting step  
**💾 Auxiliary Space:** O(1) auxiliary if modifying the original array; O(n) if a copy is needed to preserve the original order

> 💡 **Tip:** When activities are given as two separate arrays (start times and finish times) instead of objects, create `Activity` objects from them before calling `maxActivity`. The algorithm remains identical.

> 📝 **Note:** The condition uses `>=` (greater than or equal), meaning an activity can start at the exact time the previous one finishes — they are **not** considered overlapping.

---

<a id="fractional-knapsack-problem"></a>
<a id="5-fractional-knapsack-problem"></a>
## 5. Fractional Knapsack Problem 🔥

> 🎯 **Practice:** [GFG — Fractional Knapsack](https://www.geeksforgeeks.org/problems/fractional-knapsack-1587115620/1)

<details>
<summary><b>🤔 Doubt: What is a "Knapsack"?</b></summary>

A **knapsack** is simply a **bag/backpack** — a container with a fixed weight capacity. In the problem context: you have a bag that can carry at most `W` kg, and a set of items each with a weight and value. The goal is to fill the bag to maximize total value without exceeding the weight limit. Think of it like packing a travel bag — you can't carry everything, so you pick items that give you the most value for the space they take.

---

</details>
<br/>

The **Fractional Knapsack Problem** is a classic greedy optimization problem where we are given a set of items, each with a weight and a value, and a knapsack with a fixed capacity. The goal is to **maximize the total value** collected in the knapsack. Unlike the 0/1 Knapsack, items can be taken **partially** (think of items in powder form — you can scoop a fraction).

### Problem Statement

Given:
- `n` items, each with a **weight** and a **value**
- A knapsack of capacity `W`

**Objective:** Fill the knapsack to collect the **maximum possible value**. Items may be broken into fractions.

> 🔑 **Key Insight:** Because items can be split, a greedy approach based on **value-per-unit-weight** always yields the optimal solution.

Example-1:
| Item | Weight | Value |
|:-----|:------:|:-----:|
| I1   | 50     | 600   |
| I2   | 20     | 500   |
| I3   | 30     | 400   |

**Knapsack Capacity:** 70   
Solution = I1 + I2 + I3 * fraction = 500 + 400 + 600 * (20/50) = 1140

Example-2:
| Item | Weight | Value | 
|:-----|:------:|:-----:|
| I1   | 10     | 215   |
| I2   | 5      | 100   |
| I3   | 20     | 100   |

**Knapsack Capacity:** 15   
Solution = I1 + I2 = 200 + 50 = 250

### Greedy Strategy

```mermaid
flowchart TD
    A["Compute value/weight ratio for each item"] --> B["Sort items in decreasing order of ratio"]
    B --> C["Initialize result = 0, capacity = W"]
    C --> D{"Next item in sorted order?"}
    D -- Yes --> E{"Item weight ≤ remaining capacity?"}
    E -- Yes --> F["Take item completely, update capacity & result"]
    F --> D
    E -- No --> G["Take fraction of item, add partial value to result"]
    G --> H["Return result"]
    D -- No --> H

    classDef purple fill:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,color:#fff
    classDef green fill:#059669,color:#fff
    classDef red fill:#DC2626,color:#fff
    classDef orange fill:#D97706,color:#fff

    class A purple
    class B cyan
    class C green
    class D,E orange
    class F green
    class G red
    class H cyan
```

**Algorithm Steps:**

1. Calculate **value / weight** ratio for every item
2. Sort items in **decreasing order** of this ratio
3. Initialize `result = 0` and `currentCapacity = W`
4. Traverse items in sorted order:
   - If the item's weight ≤ `currentCapacity`: take it **completely**, add its value to `result`, subtract its weight from `currentCapacity`
   - Otherwise: take it **partially** — add `value * (currentCapacity / weight)` to `result` and **stop** (knapsack is full)
5. Return `result`

> 📝 **Note:** When you encounter an item that cannot be taken completely, it is always the **last** item you process. After taking its fraction, the knapsack capacity is exhausted.

### Example 1: Three Items, Capacity 70

| Item | Weight | Value | Value/Weight |
|:-----|:------:|:-----:|:------------:|
| I1   | 50     | 600   | 12.0         |
| I2   | 20     | 500   | 25.0         |
| I3   | 30     | 400   | 13.3         |

**Knapsack Capacity:** 70

**Sorted order (decreasing value/weight):** I2 (25.0) → I3 (13.3) → I1 (12.0)

#### Dry-Run Table

| Step | Item | Weight | Value | Capacity Before | Action         | Value Collected | Capacity After |
|:----:|:----:|:------:|:-----:|:---------------:|:---------------|:---------------:|:--------------:|
| 1    | I2   | 20     | 500   | 70              | Take completely | 500             | 50             |
| 2    | I3   | 30     | 400   | 50              | Take completely | 400             | 20             |
| 3    | I1   | 50     | 600   | 20              | Take 20/50 fraction | 600 × 20/50 = 240 | 0         |

**Total Value = 500 + 400 + 240 = 1140** ✅

![Fractional Knapsack Fill](img/fractional_knapsack_fill.png)

> 💡 **Tip:** Verify by trying other configurations — taking I1 completely (600) + I2 completely (500) = 1100 < 1140. The ratio-based greedy always wins.

<details>
<summary><b>🤔 Doubt: Why does the cross-multiplication in compareTo give decreasing order?</b></summary>

**Goal:** Sort in **decreasing** order of `value/weight` ratio.

Instead of comparing `this.value/this.weight` vs `other.value/other.weight` (floating-point), we cross-multiply:

`return other.value * this.weight - this.value * other.weight`

| Scenario | Expression Result | compareTo Return | Meaning |
|:---|:---|:---|:---|
| `this` has higher ratio | negative | `this` comes first | ✅ Descending |
| `other` has higher ratio | positive | `other` comes first | ✅ Descending |
| Equal ratios | 0 | No swap | ✅ Correct |

**Example:** Item A (value=10, weight=2, ratio=5) vs Item B (value=6, weight=3, ratio=2)

If `this=A`, `other=B`: `6×2 − 10×3 = 12 − 30 = −18` → negative → A comes first. Correct, since A has the higher ratio.

---

</details>
<br/>

### Java Implementation

```java
import java.util.Arrays;

class Item implements Comparable<Item> {
    int weight;
    int value;

    Item(int w, int v) {
        this.weight = w;
        this.value = v;
    }

    // Sort in decreasing order of value/weight ratio
    // Using cross-multiplication to avoid floating-point division
    @Override
    public int compareTo(Item other) {
        return other.value * this.weight - this.value * other.weight;
    }
}

public class FractionalKnapsack {

    static double fractionalKnapsack(Item[] items, int W) {
        // Step 1: Sort items by value/weight ratio (decreasing)
        Arrays.sort(items);

        double result = 0.0;

        // Step 2: Traverse sorted items greedily
        for (int i = 0; i < items.length; i++) {
            if (items[i].weight <= W) {
                // Take item completely
                result += items[i].value;
                W -= items[i].weight;
            } else {
                // Take fraction of item (last item)
                result += (double) items[i].value * W / items[i].weight;
                break; // Knapsack is full
            }
        }

        return result;
    }

    public static void main(String[] args) {
        Item[] items = {
            new Item(10, 60),
            new Item(40, 40),
            new Item(20, 100),
            new Item(30, 120)
        };
        int capacity = 50;

        double maxValue = fractionalKnapsack(items, capacity);
        System.out.println("Maximum value: " + maxValue); // Output: 240.0
    }
}
```

**⚡ Time Complexity:** O(n log n) — dominated by sorting; the traversal is O(n)  
**💾 Auxiliary Space:** O(1) — only a few variables (ignoring sort's internal space)

> ⚠️ **Warning:** When computing the fractional value, cast to `double` before division to avoid integer truncation. The expression `(double) items[i].value * W / items[i].weight` ensures correct results.

> 🔑 **Key Point:** The `compareTo` method uses **cross-multiplication** (`other.value * this.weight - this.value * other.weight`) instead of floating-point division. This avoids precision issues when comparing value/weight ratios.

### Fractional vs 0/1 Knapsack

| Property               | Fractional Knapsack        | 0/1 Knapsack              |
|:------------------------|:---------------------------|:---------------------------|
| Item splitting          | Allowed (fractions)        | Not allowed (all or nothing) |
| Optimal strategy        | Greedy                     | Dynamic Programming         |
| Time complexity         | O(n log n)                 | O(n × W)                   |
| Guarantees optimal?     | ✅ Yes (greedy works)       | ✅ Yes (DP works)           |
| Item form analogy       | Powder (divisible)         | Solid (indivisible)         |

![Fractional vs 0/1 Knapsack](img/fractional_vs_01_knapsack.png)

---

<a id="job-sequencing-problem"></a>
<a id="6-job-sequencing-problem"></a>
## 6. Job Sequencing Problem 🔥

> 🎯 **Practice:** [GFG — Job Sequencing Problem](https://www.geeksforgeeks.org/problems/job-sequencing-problem-1587115620/1)

The **Job Sequencing Problem** asks: given `n` jobs, each with a **deadline** and a **profit**, schedule jobs to **maximize total profit**. Each job takes exactly **one unit of time**, only one job can run at a time, and a job earns its profit only if completed by its deadline.

### Problem Rules

- 🕐 Every job takes **one unit of time**
- 🔒 Only **one job** can be processed at a time
- ⏱️ Time starts at **zero**
- 💰 Profit is earned **only if** the job finishes by its deadline

Example-1:

| Job | Deadline | Profit |
|:----|:--------:|:------:|
| J0  | 4        | 70     |
| J1  | 1        | 80     |
| J2  | 1        | 30     |
| J3  | 1        | 100    |

Result = J3 + J0 = 100 + 70 = 170

### Greedy Algorithm

```mermaid
flowchart TD
    A["Sort all jobs by profit (decreasing)"] --> B["Create time slots: 0 to max_deadline"]
    B --> C["Pick first job, assign to latest available slot before its deadline"]
    C --> D{"More jobs remaining?"}
    D -- Yes --> E{"Can job be assigned to a slot before its deadline?"}
    E -- Yes --> F["Assign to latest available slot"]
    E -- No --> G["Ignore this job"]
    F --> D
    G --> D
    D -- No --> H["Return total profit of assigned jobs"]

    classDef purple fill:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,color:#fff
    classDef green fill:#059669,color:#fff
    classDef red fill:#DC2626,color:#fff
    classDef orange fill:#D97706,color:#fff

    class A purple
    class B cyan
    class C,F green
    class D,E orange
    class G red
    class H cyan
```

**Algorithm Steps:**

1. **Sort** all jobs in **decreasing order of profit**
2. Create a result array of time slots from `0` to `max_deadline`
3. Initialize result with the **first job** (highest profit), assigned to its **latest feasible slot**
4. For each remaining job:
   - Find the **latest available slot** before the job's deadline
   - If a slot is available: **assign** the job
   - If no slot is available: **skip** the job
5. Sum profits of all assigned jobs

> 🔑 **Key Insight:** Always assign a job to its **latest possible slot**. This keeps earlier slots free for jobs with tighter deadlines, maximizing the number of jobs that can be scheduled.

### Example 1: Four Jobs

| Job | Deadline | Profit |
|:----|:--------:|:------:|
| J0  | 4        | 70     |
| J1  | 1        | 80     |
| J2  | 1        | 30     |
| J3  | 1        | 100    |

**After sorting by profit (decreasing):** J3 (100) → J1 (80) → J0 (70) → J2 (30)

**Max deadline = 4**, so slots are: `[0-1]`, `[1-2]`, `[2-3]`, `[3-4]`

Three jobs (J3, J1, J2) share deadline 1 — only **one** of them can use slot `[0-1]`.

#### Dry-Run Table

| Step | Job | Deadline | Profit | Latest Available Slot | Action |
|:----:|:---:|:--------:|:------:|:---------------------:|:-------|
| 1    | J3  | 1        | 100    | [0-1]                 | ✅ Assign |
| 2    | J1  | 1        | 80     | None (slot [0-1] taken) | ❌️ Skip |
| 3    | J0  | 4        | 70     | [3-4]                 | ✅ Assign |
| 4    | J2  | 1        | 30     | None                  | ❌️ Skip |

**Slots:** `[0-1]: J3` | `[1-2]: —` | `[2-3]: —` | `[3-4]: J0`

**Total Profit = 100 + 70 = 170** ✅

![Job Sequencing Slot Assignment](img/job_sequencing_slots.png)

### Example 2: Four Jobs, Deadlines 2-4

| Job | Deadline | Profit |
|:----|:--------:|:------:|
| J0  | 2        | 50     |
| J1  | 2        | 60     |
| J2  | 3        | 20     |
| J3  | 4        | 30     |

**After sorting by profit:** J1 (60) → J0 (50) → J3 (30) → J2 (20)

#### Dry-Run Table

| Step | Job | Deadline | Profit | Latest Available Slot | Action |
|:----:|:---:|:--------:|:------:|:---------------------:|:-------|
| 1    | J1  | 2        | 60     | [1-2]                 | ✅ Assign |
| 2    | J0  | 2        | 50     | [0-1]                 | ✅ Assign |
| 3    | J3  | 4        | 30     | [3-4]                 | ✅ Assign |
| 4    | J2  | 3        | 20     | [2-3]                 | ✅ Assign |

**Total Profit = 60 + 50 + 30 + 20 = 160**

> 📝 **Note:** All four jobs fit because their deadlines are spread out enough. The algorithm still assigns each to its latest feasible slot.

### Example 3: Five Jobs, Max Deadline 3

| Job | Deadline | Profit |
|:----|:--------:|:------:|
| J0  | 2        | 100    |
| J1  | 1        | 50     |
| J2  | 2        | 10     |
| J3  | 1        | 20     |
| J4  | 3        | 30     |

**After sorting by profit:** J0 (100) → J1 (50) → J4 (30) → J3 (20) → J2 (10)

**Max deadline = 3**, slots: `[0-1]`, `[1-2]`, `[2-3]`

#### Dry-Run Table

| Step | Job | Deadline | Profit | Latest Available Slot | Action |
|:----:|:---:|:--------:|:------:|:---------------------:|:-------|
| 1    | J0  | 2        | 100    | [1-2]                 | ✅ Assign |
| 2    | J1  | 1        | 50     | [0-1]                 | ✅ Assign |
| 3    | J4  | 3        | 30     | [2-3]                 | ✅ Assign |
| 4    | J3  | 1        | 20     | None                  | ❌️ Skip |
| 5    | J2  | 2        | 10     | None                  | ❌️ Skip |

**Slots:** `[0-1]: J1` | `[1-2]: J0` | `[2-3]: J4`

**Total Profit = 100 + 50 + 30 = 180** ✅

### Example 4: Five Jobs, Max Deadline 5

| Job | Deadline | Profit |
|:----|:--------:|:------:|
| J0  | 4        | 55     |
| J1  | 1        | 20     |
| J2  | 1        | 10     |
| J3  | 5        | 80     |
| J4  | 5        | 25     |

**After sorting by profit:** J3 (80) → J0 (55) → J4 (25) → J1 (20) → J2 (10)

**Max deadline = 5**, slots: `[0-1]`, `[1-2]`, `[2-3]`, `[3-4]`, `[4-5]`

#### Dry-Run Table

| Step | Job | Deadline | Profit | Latest Available Slot | Action |
|:----:|:---:|:--------:|:------:|:---------------------:|:-------|
| 1    | J3  | 5        | 80     | [4-5]                 | ✅ Assign |
| 2    | J0  | 4        | 55     | [3-4]                 | ✅ Assign |
| 3    | J4  | 5        | 25     | [2-3] (latest free before 5) | ✅ Assign |
| 4    | J1  | 1        | 20     | [0-1]                 | ✅ Assign |
| 5    | J2  | 1        | 10     | None (slot [0-1] taken) | ❌️ Skip |

**Slots:** `[0-1]: J1` | `[1-2]: empty` | `[2-3]: J4` | `[3-4]: J0` | `[4-5]: J3`

> 💡 **Tip:** Not all slots need to be filled. Slot `[1-2]` remains empty because no remaining unscheduled job has a deadline that reaches it.

**Total Profit = 80 + 55 + 25 + 20 = 180**

### Java Implementation

```java
import java.util.Arrays;

class Job {
    int id;
    int deadline;
    int profit;

    Job(int id, int deadline, int profit) {
        this.id = id;
        this.deadline = deadline;
        this.profit = profit;
    }
}

public class JobSequencing {

    static int jobSequencing(Job[] jobs) {
        // Step 1: Sort jobs by profit in decreasing order
        Arrays.sort(jobs, (a, b) -> b.profit - a.profit);

        // Step 2: Find the maximum deadline
        int maxDeadline = 0;
        for (Job job : jobs) {
            maxDeadline = Math.max(maxDeadline, job.deadline);
        }

        // Step 3: Create slots array (-1 means empty)
        int[] slots = new int[maxDeadline];
        Arrays.fill(slots, -1);

        int totalProfit = 0;
        int jobsScheduled = 0;

        // Step 4: Assign each job to its latest available slot
        for (Job job : jobs) {
            // Search for the latest free slot before deadline
            for (int j = job.deadline - 1; j >= 0; j--) {
                if (slots[j] == -1) {
                    slots[j] = job.id;
                    totalProfit += job.profit;
                    jobsScheduled++;
                    break;
                }
            }
        }

        System.out.println("Jobs scheduled: " + jobsScheduled);
        return totalProfit;
    }

    public static void main(String[] args) {
        Job[] jobs = {
            new Job(0, 2, 100),
            new Job(1, 1, 50),
            new Job(2, 2, 10),
            new Job(3, 1, 20),
            new Job(4, 3, 30)
        };

        int maxProfit = jobSequencing(jobs);
        System.out.println("Maximum Profit: " + maxProfit); // Output: 180
    }
}
```

**⚡ Time Complexity:** O(n log n + n × d) where `d` is the maximum deadline — sorting takes O(n log n), and for each of the `n` jobs we may scan up to `d` slots
  
**💾 Auxiliary Space:** O(d) for the slots array, where `d` is the maximum deadline

### Why Greedy Works Here

The greedy choice of always picking the **highest-profit job first** and assigning it to the **latest feasible slot** is optimal because:

- 🎯 Picking the highest-profit job ensures we never miss a more valuable job
- 🕐 Assigning to the latest slot preserves earlier slots for jobs with tighter deadlines
- 📊 Together, these two rules guarantee maximum profit

> 🔑 **Key Point:** The "latest available slot" strategy is critical. If you assign a job to an earlier slot when a later one is available, you may block a future job with a tighter deadline from being scheduled at all.

---

<a id="7-n-meetings-in-one-room"></a>
## 7. N Meetings in One Room 🔥

**🎯 Problem:** [GFG — N Meetings in One Room](https://www.geeksforgeeks.org/problems/n-meetings-in-one-room-1587115620/1)

📖 **Problem Statement:** Given `n` meetings with start and end times, find the **maximum number of meetings** that can be held in a single room.

**Examples:**
- **Input:** `start = [1, 3, 0, 5, 8, 5]`, `end = [2, 4, 6, 7, 9, 9]`
  **Output:** `4`

> 🔑 **Key Insight:** This is the Activity Selection Problem. Sort by finish time, greedily pick non-overlapping meetings.

**Algorithm:**
1. Create an index array and sort it by meeting end times (ascending)
2. Select the first meeting (earliest finish) and track its end time
3. Iterate through remaining meetings — if a meeting's start time is at or after the last selected end time, select it and update the end time

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        int[] start = {1, 3, 0, 5, 8, 5};
        int[] end = {2, 4, 6, 7, 9, 9};
        int n = start.length;

        Integer[] indices = new Integer[n];
        for (int i = 0; i < n; i++) indices[i] = i;
        Arrays.sort(indices, (a, b) -> end[a] - end[b]);

        int count = 1;
        int lastEnd = end[indices[0]];
        for (int i = 1; i < n; i++) {
            if (start[indices[i]] >= lastEnd) {
                count++;
                lastEnd = end[indices[i]];
            }
        }
        System.out.println(count); // 4
    }
}
```

**⚡ Time Complexity:** O(n log n)  
**💾 Auxiliary Space:** O(n)

---

<a id="8-non-overlapping-intervals"></a>
## 8. Non-overlapping Intervals 🔥

**🎯 Problem:** [LeetCode 435 — Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/)

📖 **Problem Statement:** Given an array of intervals, return the **minimum number of intervals to remove** to make the rest non-overlapping.

**Examples:**
- **Input:** `intervals = [[1,2],[2,3],[3,4],[1,3]]`
  **Output:** `1` (remove `[1,3]`)

> 🔑 **Key Insight:** This is the **inverse** of Activity Selection. Maximum non-overlapping intervals = `n - removals`. Sort by end time, count non-overlapping, then `removals = n - count`.

**Algorithm:**
1. Sort intervals by end time in ascending order
2. Greedily count the maximum number of non-overlapping intervals (same as activity selection)
3. The answer is `total intervals - non-overlapping count`, since those are the minimum removals needed

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[][] intervals = {{1,2},{2,3},{3,4},{1,3}};
        Arrays.sort(intervals, (a, b) -> a[1] - b[1]);

        int count = 1; // non-overlapping count
        int end = intervals[0][1];
        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] >= end) {
                count++;
                end = intervals[i][1];
            }
        }
        System.out.println(intervals.length - count); // 1
    }
}
```

**⚡ Time Complexity:** O(n log n)  
**💾 Auxiliary Space:** O(1)

---

<a id="9-minimum-number-of-platforms"></a>
## 9. Minimum Number of Platforms — LC 253 🔥

**🎯 Problem:** [GFG — Minimum Platforms](https://www.geeksforgeeks.org/problems/minimum-platforms-1587115620/1) · **Related:** [LeetCode 253 — Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/)

📖 **Problem Statement:** Given arrival and departure times of trains at a station, find the **minimum number of platforms** required so that no train waits.

**Examples:**
- **Input:** `arr = [900, 940, 950, 1100, 1500, 1800]`, `dep = [910, 1200, 1120, 1130, 1900, 2000]`
  **Output:** `3`

> 🔑 **Key Insight:** Sort arrivals and departures separately. Use a two-pointer merge approach — if the next event is an arrival, increment platforms; if departure, decrement. Track the maximum.

**Algorithm:**
1. Sort arrival and departure arrays independently
2. Use two pointers to merge events chronologically — if the next event is an arrival, increment the platform count; if a departure, decrement it
3. Track and return the maximum platform count seen at any point

![Minimum Platforms — 6 trains on a timeline and the event sweep, peak 3 at 11:00–11:20](img/minimum_platforms_timeline.png)

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = {900, 940, 950, 1100, 1500, 1800};
        int[] dep = {910, 1200, 1120, 1130, 1900, 2000};

        Arrays.sort(arr);
        Arrays.sort(dep);

        int platforms = 0, maxPlatforms = 0;
        int i = 0, j = 0;
        while (i < arr.length) {
            if (arr[i] <= dep[j]) {
                platforms++;
                maxPlatforms = Math.max(maxPlatforms, platforms);
                i++;
            } else {
                platforms--;
                j++;
            }
        }
        System.out.println(maxPlatforms); // 3
    }
}
```

**⚡ Time Complexity:** O(n log n)  
**💾 Auxiliary Space:** O(1)

---

<a id="10-minimum-number-of-arrows-to-burst-balloons"></a>
## 10. Minimum Number of Arrows to Burst Balloons ⚡

**🎯 Problem:** [LeetCode 452 — Minimum Number of Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/)

📖 **Problem Statement:** Given balloons as horizontal diameter intervals `[xstart, xend]`, find the **minimum number of arrows** (shot vertically) to burst all balloons. An arrow at `x` bursts all balloons where `xstart ≤ x ≤ xend`.

**Examples:**
- **Input:** `points = [[10,16],[2,8],[1,6],[7,12]]`
  **Output:** `2`

> 🔑 **Key Insight:** Sort by end coordinate. Greedily shoot at each balloon's end — this bursts the maximum number of overlapping balloons.

**Algorithm:**
1. Sort balloons by their end coordinate (ascending)
2. Shoot the first arrow at the end of the first balloon
3. For each subsequent balloon, if its start is beyond the current arrow position, shoot a new arrow at this balloon's end

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[][] points = {{10,16},{2,8},{1,6},{7,12}};
        Arrays.sort(points, (a, b) -> Integer.compare(a[1], b[1]));

        int arrows = 1;
        int arrowPos = points[0][1];
        for (int i = 1; i < points.length; i++) {
            if (points[i][0] > arrowPos) {
                arrows++;
                arrowPos = points[i][1];
            }
        }
        System.out.println(arrows); // 2
    }
}
```

**⚡ Time Complexity:** O(n log n)  
**💾 Auxiliary Space:** O(1)

---

<a id="11-assign-cookies"></a>
## 11. Assign Cookies ⚡

**🎯 Problem:** [LeetCode 455 — Assign Cookies](https://leetcode.com/problems/assign-cookies/)

📖 **Problem Statement:** Each child `i` has a greed factor `g[i]`. Each cookie `j` has a size `s[j]`. A child is satisfied if `s[j] >= g[i]`. Maximize the number of satisfied children.

**Examples:**
- **Input:** `g = [1,2,3]`, `s = [1,1]`
  **Output:** `1`

**Algorithm:**
1. Sort both the greed factors and cookie sizes in ascending order
2. Use two pointers — one for children, one for cookies
3. If the current cookie satisfies the current child (size >= greed), advance both pointers; otherwise advance only the cookie pointer to try a larger cookie

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] g = {1, 2, 3}, s = {1, 1};
        Arrays.sort(g);
        Arrays.sort(s);

        int child = 0, cookie = 0;
        while (child < g.length && cookie < s.length) {
            if (s[cookie] >= g[child]) {
                child++;
            }
            cookie++;
        }
        System.out.println(child); // 1
    }
}
```

**⚡ Time Complexity:** O(n log n + m log m)  
**💾 Auxiliary Space:** O(1)

---

<a id="12-lemonade-change"></a>
## 12. Lemonade Change ⚡

**🎯 Problem:** [LeetCode 860 — Lemonade Change](https://leetcode.com/problems/lemonade-change/)

📖 **Problem Statement:** Lemonade costs $5. Customers pay with $5, $10, or $20 bills. Return `true` if you can provide correct change to every customer.

**Examples:**
- **Input:** `bills = [5,5,5,10,20]`
  **Output:** `true`

> 🔑 **Key Insight:** Track counts of $5 and $10 bills. For $20, prefer giving one $10 + one $5 (greedy) over three $5 bills.

**Algorithm:**
1. Track counts of $5 and $10 bills on hand
2. For each customer: $5 bill needs no change; $10 bill needs one $5 back; $20 bill needs $15 back
3. For $20 change, greedily prefer giving one $10 + one $5 (preserves more $5 bills) over three $5 bills
4. If change cannot be made at any point, return false

```java
public class Test {
    public static void main(String[] args) {
        int[] bills = {5, 5, 5, 10, 20};
        int fives = 0, tens = 0;
        boolean result = true;

        for (int bill : bills) {
            if (bill == 5) {
                fives++;
            } else if (bill == 10) {
                if (fives == 0) { result = false; break; }
                fives--;
                tens++;
            } else { // bill == 20
                if (tens > 0 && fives > 0) {
                    tens--;
                    fives--;
                } else if (fives >= 3) {
                    fives -= 3;
                } else {
                    result = false;
                    break;
                }
            }
        }
        System.out.println(result); // true
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1)

---

<a id="13-candy"></a>
## 13. Candy 🔥

**🎯 Problem:** [LeetCode 135 — Candy](https://leetcode.com/problems/candy/)

📖 **Problem Statement:** `n` children stand in a line with ratings. Give candies such that: each child gets at least 1, children with higher rating than a neighbor get more candies than that neighbor. Return **minimum total candies**.

**Examples:**
- **Input:** `ratings = [1,0,2]`
  **Output:** `5` (candies: `[2,1,2]`)

> 🔑 **Key Insight:** Two-pass greedy — left-to-right ensures right-neighbor rule, right-to-left ensures left-neighbor rule.

**Algorithm:**
1. Initialize every child with 1 candy
2. Left-to-right pass: if a child has a higher rating than its left neighbor, give it one more candy than the left neighbor
3. Right-to-left pass: if a child has a higher rating than its right neighbor, ensure it has more candies (take the max of current value and right neighbor + 1)
4. Sum all candies for the answer

![Candy Distribution Two-Pass](img/candy_two_pass.png)

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] ratings = {1, 0, 2};
        int n = ratings.length;
        int[] candies = new int[n];
        Arrays.fill(candies, 1);

        // Left to right: if rating[i] > rating[i-1], give more than left
        for (int i = 1; i < n; i++) {
            if (ratings[i] > ratings[i - 1]) {
                candies[i] = candies[i - 1] + 1;
            }
        }
        // Right to left: if rating[i] > rating[i+1], ensure more than right
        for (int i = n - 2; i >= 0; i--) {
            if (ratings[i] > ratings[i + 1]) {
                candies[i] = Math.max(candies[i], candies[i + 1] + 1);
            }
        }

        int total = 0;
        for (int c : candies) total += c;
        System.out.println(total); // 5
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(n)

---

<a id="14-jump-game"></a>
## 14. Jump Game 🔥

**🎯 Problem:** [LeetCode 55 — Jump Game](https://leetcode.com/problems/jump-game/)

📖 **Problem Statement:** Given array `nums` where `nums[i]` is the max jump length from index `i`, determine if you can reach the last index.

**Examples:**
- **Input:** `nums = [2,3,1,1,4]`
  **Output:** `true`
- **Input:** `nums = [3,2,1,0,4]`
  **Output:** `false`

> 🔑 **Key Insight:** Track the farthest reachable index. If at any point `i > farthest`, you're stuck.

**Algorithm:**
1. Maintain a `farthest` variable (initialized to 0) representing the farthest index reachable so far
2. Iterate through the array — at each index `i`, update `farthest = max(farthest, i + nums[i])`
3. If at any index `i > farthest`, the last index is unreachable; otherwise it is reachable

![Jump Game Farthest Reachable](img/jump_game_reachable.png)

```java
public class Test {
    public static void main(String[] args) {
        int[] nums = {2, 3, 1, 1, 4};
        int farthest = 0;
        boolean canReach = true;

        for (int i = 0; i < nums.length; i++) {
            if (i > farthest) { canReach = false; break; }
            farthest = Math.max(farthest, i + nums[i]);
        }
        System.out.println(canReach); // true
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1)

---

<a id="15-jump-game-ii"></a>
## 15. Jump Game II 🔥

**🎯 Problem:** [LeetCode 45 — Jump Game II](https://leetcode.com/problems/jump-game-ii/)

📖 **Problem Statement:** Given array `nums`, return the **minimum number of jumps** to reach the last index. Guaranteed that you can reach it.

**Examples:**
- **Input:** `nums = [2,3,1,1,4]`
  **Output:** `2` (jump 1 step to index 1, then 3 steps to end)

> 🔑 **Key Insight:** BFS-style greedy — track the current jump's range `[start, end]`. At each level, find the farthest reachable index and increment jumps.

**Algorithm:**
1. Track `currentEnd` (the farthest index reachable within the current jump) and `farthest` (the farthest index reachable from any index seen so far)
2. Iterate through the array (except the last element) — update `farthest` at each index
3. When reaching `currentEnd`, a new jump is needed: increment `jumps` and set `currentEnd = farthest`

```java
public class Test {
    public static void main(String[] args) {
        int[] nums = {2, 3, 1, 1, 4};
        int jumps = 0, currentEnd = 0, farthest = 0;

        for (int i = 0; i < nums.length - 1; i++) {
            farthest = Math.max(farthest, i + nums[i]);
            if (i == currentEnd) {
                jumps++;
                currentEnd = farthest;
            }
        }
        System.out.println(jumps); // 2
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1)

---

<a id="16-gas-station"></a>
## 16. Gas Station 🔥

**🎯 Problem:** [LeetCode 134 — Gas Station](https://leetcode.com/problems/gas-station/)

📖 **Problem Statement:** There are `n` gas stations in a circle. `gas[i]` is gas available at station `i`, `cost[i]` is gas needed to travel from station `i` to `i+1`. Find the starting station index to complete the circuit, or `-1` if impossible.

**Examples:**
- **Input:** `gas = [1,2,3,4,5]`, `cost = [3,4,5,1,2]`
  **Output:** `3`

> 🔑 **Key Insight:** If total gas ≥ total cost, a solution exists. Track cumulative surplus — when it goes negative, the answer must be the next station.

**Algorithm:**
1. Track `totalSurplus` (total gas minus total cost) and `currentSurplus` (running surplus from the candidate start)
2. Iterate through stations — add `gas[i] - cost[i]` to both surpluses
3. If `currentSurplus` goes negative, reset it to 0 and set the candidate start to `i + 1`
4. If `totalSurplus >= 0`, the candidate start is the answer; otherwise no solution exists

![Gas Station Circular Route](img/gas_station_route.png)

```java
public class Test {
    public static void main(String[] args) {
        int[] gas = {1, 2, 3, 4, 5};
        int[] cost = {3, 4, 5, 1, 2};

        int totalSurplus = 0, currentSurplus = 0, start = 0;
        for (int i = 0; i < gas.length; i++) {
            totalSurplus += gas[i] - cost[i];
            currentSurplus += gas[i] - cost[i];
            if (currentSurplus < 0) {
                start = i + 1;
                currentSurplus = 0;
            }
        }
        System.out.println(totalSurplus >= 0 ? start : -1); // 3
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1)

---

<a id="17-task-scheduler"></a>
## 17. Task Scheduler 🔥

**🎯 Problem:** [LeetCode 621 — Task Scheduler](https://leetcode.com/problems/task-scheduler/)

📖 **Problem Statement:** Given tasks (characters) and a cooldown `n`, find the **minimum intervals** needed to finish all tasks. Same tasks must be separated by at least `n` intervals.

**Examples:**
- **Input:** `tasks = ['A','A','A','B','B','B']`, `n = 2`
  **Output:** `8` (e.g., A B idle A B idle A B)

> 🔑 **Key Insight:** The task with the highest frequency dominates. Formula: `(maxFreq - 1) * (n + 1) + countOfMaxFreqTasks`. Take the max of this and `tasks.length`.

**Algorithm:**
1. Count the frequency of each task character
2. Find the maximum frequency (`maxFreq`) and how many tasks share that frequency (`maxCount`)
3. Compute the minimum intervals as `(maxFreq - 1) * (n + 1) + maxCount` — this accounts for the required cooldown gaps
4. Return the maximum of this value and `tasks.length` (in case tasks fill all idle slots)

![Task Scheduler Slot Grid](img/task_scheduler_slots.png)

```java
public class Test {
    public static void main(String[] args) {
        char[] tasks = {'A','A','A','B','B','B'};
        int n = 2;

        int[] freq = new int[26];
        for (char t : tasks) freq[t - 'A']++;

        int maxFreq = 0;
        for (int f : freq) maxFreq = Math.max(maxFreq, f);

        int maxCount = 0;
        for (int f : freq) if (f == maxFreq) maxCount++;

        int result = Math.max(tasks.length, (maxFreq - 1) * (n + 1) + maxCount);
        System.out.println(result); // 8
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1) — fixed 26-char array

---

<a id="18-reorganize-string"></a>
## 18. Reorganize String ⚡

**🎯 Problem:** [LeetCode 767 — Reorganize String](https://leetcode.com/problems/reorganize-string/)

📖 **Problem Statement:** Rearrange string `s` so that no two adjacent characters are the same. Return `""` if impossible.

**Examples:**
- **Input:** `s = "aab"`
  **Output:** `"aba"`

> 🔑 **Key Insight:** Greedily place the most frequent character first. If any character's frequency > `(len+1)/2`, it's impossible.

**Algorithm:**
1. Count character frequencies and insert them into a max-heap
2. Repeatedly extract the two most frequent characters, append one of each to the result, and re-insert them with decremented counts
3. If one character remains with frequency > 1, it is impossible; otherwise append it

```java
import java.util.PriorityQueue;

public class Test {
    public static void main(String[] args) {
        String s = "aab";
        int[] freq = new int[26];
        for (char c : s.toCharArray()) freq[c - 'a']++;

        // Max-heap of [frequency, character]
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> b[0] - a[0]);
        for (int i = 0; i < 26; i++) {
            if (freq[i] > 0) pq.offer(new int[]{freq[i], i});
        }

        StringBuilder sb = new StringBuilder();
        while (pq.size() >= 2) {
            int[] first = pq.poll();
            int[] second = pq.poll();
            sb.append((char)(first[1] + 'a'));
            sb.append((char)(second[1] + 'a'));
            if (--first[0] > 0) pq.offer(first);
            if (--second[0] > 0) pq.offer(second);
        }
        if (!pq.isEmpty()) {
            int[] last = pq.poll();
            if (last[0] > 1) { System.out.println(""); return; }
            sb.append((char)(last[1] + 'a'));
        }
        System.out.println(sb.toString()); // aba
    }
}
```

**⚡ Time Complexity:** O(n log 26) = O(n)  
**💾 Auxiliary Space:** O(26) = O(1)

---

<a id="19-minimum-cost-to-hire-k-workers"></a>
## 19. Minimum Cost to Hire K Workers ⚡

**🎯 Problem:** [LeetCode 857 — Minimum Cost to Hire K Workers](https://leetcode.com/problems/minimum-cost-to-hire-k-workers/)

📖 **Problem Statement:** Given `n` workers with `quality[i]` and `wage[i]`, hire exactly `k` workers. Every worker must be paid at least their minimum wage, and pay must be proportional to quality. Minimize total cost.

**Examples:**
- **Input:** `quality = [10,20,5]`, `wage = [70,50,30]`, `k = 2`
  **Output:** `105.0`

> 🔑 **Key Insight:** Sort by wage/quality ratio. For each worker as the "captain" (setting the rate), use a max-heap to keep the `k` smallest qualities.

**Algorithm:**
1. Sort workers by their wage/quality ratio in ascending order
2. Iterate through sorted workers, maintaining a max-heap of qualities and a running quality sum
3. When the heap exceeds size `k`, remove the largest quality to minimize total quality
4. When the heap has exactly `k` workers, compute `qualitySum * currentRate` and track the minimum cost

```java
import java.util.*;

public class Test {
    public static void main(String[] args) {
        int[] quality = {10, 20, 5};
        int[] wage = {70, 50, 30};
        int k = 2;

        int n = quality.length;
        Integer[] indices = new Integer[n];
        for (int i = 0; i < n; i++) indices[i] = i;
        Arrays.sort(indices, (a, b) -> Double.compare(
            (double) wage[a] / quality[a], (double) wage[b] / quality[b]));

        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
        int qualitySum = 0;
        double minCost = Double.MAX_VALUE;

        for (int idx : indices) {
            qualitySum += quality[idx];
            maxHeap.offer(quality[idx]);
            if (maxHeap.size() > k) {
                qualitySum -= maxHeap.poll();
            }
            if (maxHeap.size() == k) {
                double rate = (double) wage[idx] / quality[idx];
                minCost = Math.min(minCost, qualitySum * rate);
            }
        }
        System.out.printf("%.1f%n", minCost); // 105.0
    }
}
```

**⚡ Time Complexity:** O(n log n + n log k)  
**💾 Auxiliary Space:** O(n + k)

---

<a id="20-minimum-operations-to-reduce-n-to-zero"></a>
## 20. Minimum Operations to Reduce N to Zero 🔥

**Example:**
```
21 → 21 - 2^0 = 20 → 20 - 2^2 = 16 → 16 - 2^4 = 0   → 3 ops
7  → 7  + 2^0 = 8  → 8  - 2^3 = 0                    → 2 ops  (smarter than 3 plain subtractions)
```

### Key Insight — You Can ADD Too

Naively you'd subtract set bits one by one. But **adding** a power of 2 can collapse a run of consecutive 1-bits in fewer ops.

`7 = 111₂` — subtracting 3 bits = 3 ops. But `7 + 1 = 8`, `8 - 8 = 0` = **2 ops**.

This is the **Non-Adjacent Form (NAF)** — the provably minimum signed binary representation.

### Greedy Rule (on last 2 bits)

| Last 2 bits (n & 3) | Decision | Why |
|:---:|:---|:---|
| `01` | Subtract 1 | Isolated 1 — just clear it |
| `11` | Add 1 (carry) | Run of 1s — carrying up clears them in fewer ops |
| `0x` | Right shift | No operation needed |

### Java Solution

```java
public static int minOperations(long n) {
    if (n < 0) n = -n;
    int count = 0;
    while (n != 0) {
        if ((n & 1) == 1) {
            if ((n & 3) == 3) {  // ends in "11" → carry up
                n += 1;
            } else {             // ends in "01" → subtract
                n -= 1;
            }
            count++;
        }
        n >>= 1;
    }
    return count;
}
```

**Trace — N = 21 (`10101₂`):**
```
n=21 (01) → n-=1 → 20, count=1
n=10 → >>1 → 5
n=5  (01) → n-=1 →  4, count=2
n=2  → >>1 → 1
n=1  (01) → n-=1 →  0, count=3   ✅ Answer: 3
```

**Trace — N = 7 (`111₂`):**
```
n=7  (11) → n+=1 →  8, count=1
n=4  → >>1 → 2 → >>1 → 1
n=1  (01) → n-=1 →  0, count=2   ✅ Answer: 2
```

**⚡ Time Complexity:** O(log N)
**💾 Auxiliary Space:** O(1)

> **Pattern:** Greedy + Bit Manipulation. Not DP — each step is deterministic, no subproblems overlap. The NAF theorem guarantees this greedy is globally optimal.

---

<a id="21-merge-intervals"></a>
## 21. Merge Intervals 🔥🔥

**🎯 Problem:** [LeetCode 56 — Merge Intervals](https://leetcode.com/problems/merge-intervals/) 🔥🔥

📖 **Problem Statement:** Given an array of intervals `[starti, endi]`, merge all overlapping intervals and return an array of the non-overlapping intervals that cover all the intervals in the input.

**Examples:**
- **Input:** `[[1,3],[2,6],[8,10],[15,18]]`
  **Output:** `[[1,6],[8,10],[15,18]]`
- **Input:** `[[1,4],[4,5]]`
  **Output:** `[[1,5]]`

> 🔑 **Key Insight:** Sort intervals by start time. Then scan once — if the next interval's start is ≤ the current end, they overlap; extend the current end to the max of both ends. Otherwise, finalize the current interval and move on.

### Approach Comparison

| Approach | Time Complexity | Description |
|:---|:---:|:---|
| Brute Force | O(n²) | For each interval, scan all others for overlaps |
| **Greedy (Sort + Merge)** | **O(n log n)** | Sort by start, merge in one pass |

**Algorithm:**
1. Sort intervals by start time
2. Initialize the result list and set the current interval to the first element
3. For each subsequent interval: if its start ≤ current end, merge by extending current end to `max(currentEnd, nextEnd)`
4. Otherwise, add the current interval to the result and advance to the next interval; after the loop, add the last current interval

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        int[][] intervals = {{1, 3}, {2, 6}, {8, 10}, {15, 18}};
        int[][] result = merge(intervals);
        for (int[] r : result) {
            System.out.print(Arrays.toString(r) + " "); // [1,6] [8,10] [15,18]
        }
    }

    public static int[][] merge(int[][] intervals) {
        Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
        List<int[]> result = new ArrayList<>();
        int[] current = intervals[0];
        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] <= current[1]) {
                current[1] = Math.max(current[1], intervals[i][1]);
            } else {
                result.add(current);
                current = intervals[i];
            }
        }
        result.add(current);
        return result.toArray(new int[0][]);
    }
}
```

> ⚠️ **Common Pitfall:** Using `>` instead of `>=` when checking for overlap misses the `[[1,4],[4,5]]` case — boundary-touching intervals DO overlap (start of next == end of current is still a valid merge).

**⚡ Time Complexity:** O(n log n)  
**💾 Auxiliary Space:** O(n)

---

<a id="22-insert-interval"></a>
## 22. Insert Interval 🔥🔥

**🎯 Problem:** [LeetCode 57 — Insert Interval](https://leetcode.com/problems/insert-interval/)

📖 **Problem Statement:** Given a sorted list of non-overlapping intervals and a `newInterval`, insert the new interval and merge any overlaps. Return the resulting list of non-overlapping intervals (still sorted).

**Examples:**
- **Input:** `intervals = [[1,3],[6,9]]`, `newInterval = [2,5]`
  **Output:** `[[1,5],[6,9]]`
- **Input:** `intervals = [[1,2],[3,5],[6,7],[8,10],[12,16]]`, `newInterval = [4,8]`
  **Output:** `[[1,2],[3,10],[12,16]]`

> 🔑 **Key Insight:** The existing list is already sorted and non-overlapping, so a three-phase scan suffices: (1) collect all intervals that end before `newInterval` starts, (2) merge all intervals that overlap with `newInterval` into it, (3) append all remaining intervals unchanged.

**Algorithm:**
1. **Phase 1 — Before:** advance `i` while `intervals[i][1] < newInterval[0]`; add each to result (they end before the new interval starts, no overlap possible)
2. **Phase 2 — Merge:** advance `i` while `intervals[i][0] <= newInterval[1]`; expand `newInterval` to cover each overlapping interval by taking `min` of starts and `max` of ends; then add the merged `newInterval`
3. **Phase 3 — After:** add all remaining intervals (they start after the new interval ends)

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        int[][] intervals = {{1, 2}, {3, 5}, {6, 7}, {8, 10}, {12, 16}};
        int[] newInterval = {4, 8};
        int[][] result = insert(intervals, newInterval);
        for (int[] r : result) {
            System.out.print(Arrays.toString(r) + " "); // [1,2] [3,10] [12,16]
        }
    }

    public static int[][] insert(int[][] intervals, int[] newInterval) {
        List<int[]> result = new ArrayList<>();
        int i = 0, n = intervals.length;

        while (i < n && intervals[i][1] < newInterval[0]) {
            result.add(intervals[i++]);
        }

        while (i < n && intervals[i][0] <= newInterval[1]) {
            newInterval[0] = Math.min(newInterval[0], intervals[i][0]);
            newInterval[1] = Math.max(newInterval[1], intervals[i][1]);
            i++;
        }
        result.add(newInterval);

        while (i < n) {
            result.add(intervals[i++]);
        }

        return result.toArray(new int[0][]);
    }
}
```

> **Connection to Merge Intervals:** Insert Interval is LC 56 with a pre-inserted element — once you've mastered the merge pattern, this reduces to knowing which phase each interval falls into.

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(n)

---

<a id="23-maximum-subarray"></a>
## 23. Maximum Subarray (Kadane's Algorithm) 🔥🔥

**🎯 Problem:** [LeetCode 53 — Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)

📖 **Problem Statement:** Given an integer array `nums`, find the subarray with the largest sum and return the sum.

**Examples:**
- **Input:** `nums = [-2,1,-3,4,-1,2,1,-5,4]`
  **Output:** `6` (subarray `[4,-1,2,1]`)
- **Input:** `nums = [1]`
  **Output:** `1`
- **Input:** `nums = [5,4,-1,7,8]`
  **Output:** `23`

> 🔑 **Key Insight:** If the running sum goes negative, it can only hurt any future subarray — reset it to 0 and start fresh. The maximum seen during this scan is the answer.
>
> **Why greedy works:** A negative prefix is never worth including. Starting fresh from the current element always gives a better (or equal) starting sum, so discarding the negative prefix is always safe.

### Approach Comparison

| Approach | Time Complexity | Space | Description |
|:---|:---:|:---:|:---|
| Brute Force | O(n²) | O(1) | Try all subarrays, track maximum sum |
| Divide & Conquer | O(n log n) | O(log n) | Split at midpoint, find cross-subarray max |
| **Kadane's (Greedy)** | **O(n)** | **O(1)** | Reset running sum when it goes negative |

**Algorithm:**
1. Initialize `maxSum = nums[0]` (not `Integer.MIN_VALUE` — handles all-negative arrays correctly), `currentSum = 0`
2. Iterate through each element: add `nums[i]` to `currentSum`
3. Update `maxSum = max(maxSum, currentSum)`
4. If `currentSum < 0`, reset it to `0` — a negative running total can never help a future subarray

> ⚠️ **Important:** Initialize `maxSum = nums[0]`, not `Integer.MIN_VALUE`. If all elements are negative, the answer is the least-negative element — not `0`.

```java
public class Test {
    public static void main(String[] args) {
        int[] nums1 = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
        System.out.println(maxSubArray(nums1)); // 6

        int[] nums2 = {1};
        System.out.println(maxSubArray(nums2)); // 1

        int[] nums3 = {5, 4, -1, 7, 8};
        System.out.println(maxSubArray(nums3)); // 23
    }

    public static int maxSubArray(int[] nums) {
        int maxSum = nums[0];
        int currentSum = 0;

        for (int num : nums) {
            currentSum += num;
            maxSum = Math.max(maxSum, currentSum);
            if (currentSum < 0) {
                currentSum = 0;
            }
        }
        return maxSum;
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1)

### Dry-Run — `nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]`

| Index | nums[i] | currentSum (after add) | maxSum | Reset? |
|:---:|:---:|:---:|:---:|:---:|
| 0 | -2 | -2 | -2 | ✅ → 0 |
| 1 | 1 | 1 | 1 | — |
| 2 | -3 | -2 | 1 | ✅ → 0 |
| 3 | 4 | 4 | 4 | — |
| 4 | -1 | 3 | 4 | — |
| 5 | 2 | 5 | 5 | — |
| 6 | 1 | 6 | **6** | — |
| 7 | -5 | 1 | 6 | — |
| 8 | 4 | 5 | 6 | — |

**Answer:** `6`

<details>
<summary><b>💡 Insight: Greedy vs DP perspective on Kadane's</b></summary>

From a DP angle, the recurrence is: `dp[i] = max(nums[i], dp[i-1] + nums[i])`

`dp[i]` is the maximum subarray sum ending at index `i` — either extend the previous subarray or start fresh at `i`.

Kadane's is the **space-optimized version of this DP**. The single variable `currentSum` represents `dp[i-1]`. The reset step — `if (currentSum < 0) currentSum = 0` — IS the `max(nums[i], dp[i-1] + nums[i])` operation: when `dp[i-1]` is negative, `nums[i]` alone is larger, so we start fresh.

Both express the same truth: a negative running sum is a liability, not an asset. Kadane's just skips storing the full `dp[]` array.

---

</details>
<br/>

---

<a id="24-partition-labels"></a>
## 24. Partition Labels 🔥

**🎯 Problem:** [LeetCode 763 — Partition Labels](https://leetcode.com/problems/partition-labels/)

📖 **Problem Statement:** Given a string `s`, partition it into as many parts as possible so that each letter appears in at most one part. Return a list of integers representing the size of each partition.

**Examples:**
- **Input:** `s = "ababcbacadefegdehijhklij"`
  **Output:** `[9, 7, 8]` (partitions: `"ababcbaca"`, `"defegde"`, `"hijhklij"`)
- **Input:** `s = "eccbbbbdec"`
  **Output:** `[10]`

> 🔑 **Key Insight:** Track the **last occurrence** of every character. As you scan left to right, the current partition must extend at least to the last occurrence of every character seen so far. When the current index equals the partition boundary, it is safe to cut.

**Algorithm:**
1. Build a `last[]` array of size 26 where `last[c]` = the last index at which character `c` appears in `s`
2. Scan with two pointers: `start = 0`, `end = 0`
3. At each index `i`, update `end = max(end, last[s.charAt(i)])` — the partition must reach at least this far
4. When `i == end`, the partition is complete — append `i - start + 1` to the result and advance `start = i + 1`

```java
import java.util.ArrayList;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        System.out.println(partitionLabels("ababcbacadefegdehijhklij")); // [9, 7, 8]
        System.out.println(partitionLabels("eccbbbbdec"));               // [10]
    }

    public static List<Integer> partitionLabels(String s) {
        int[] last = new int[26];
        for (int i = 0; i < s.length(); i++) {
            last[s.charAt(i) - 'a'] = i;
        }

        List<Integer> result = new ArrayList<>();
        int start = 0, end = 0;
        for (int i = 0; i < s.length(); i++) {
            end = Math.max(end, last[s.charAt(i) - 'a']);
            if (i == end) {
                result.add(i - start + 1);
                start = i + 1;
            }
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1) (the `last[]` array has exactly 26 entries — constant space)

> **Pattern match:** This is the same "extend boundary" pattern as Jump Game II — instead of extending the farthest reachable index, you are extending the partition boundary to cover every character's last occurrence. In both problems, you commit to a cut (or a jump) only when the current index reaches the boundary you have been tracking.

---

<a id="25-longest-chain-of-pairs"></a>
## 25. Longest Chain of Pairs 🔥

> 🎯 **Practice:** [LC 646 — Maximum Length of Pair Chain](https://leetcode.com/problems/maximum-length-of-pair-chain/) | [GFG — Max Length Chain](https://www.geeksforgeeks.org/problems/max-length-chain/1)

Given `n` pairs `(a, b)` with `a < b`, form the **longest chain** such that a pair `(c, d)` can follow `(a, b)` only if `b < c`. Find the maximum chain length.

> 💡 **This is the Activity Selection Problem in disguise** — read each pair `(a, b)` as an interval `[start=a, finish=b]`. "Non-overlapping chain" = "maximum non-overlapping activities." So it's a **greedy** problem at heart, even though the first solution most people reach for is DP.

### Approach 1 — DP (the intuitive first attempt) 🟡

Sort by the **first** value, then run LIS-style DP: `dp[i]` = longest chain ending at pair `i`.

```java
public int findLongestChain(int[][] pairs) {
    Arrays.sort(pairs, (a, b) -> Integer.compare(a[0], b[0]));   // sort by first value
    int n = pairs.length, max = 1;
    int[] dp = new int[n];
    Arrays.fill(dp, 1);
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++)
            if (pairs[j][1] < pairs[i][0])           // pair j can chain before pair i
                dp[i] = Math.max(dp[i], dp[j] + 1);
        max = Math.max(max, dp[i]);
    }
    return max;
}
```

**⚡ Time:** O(n²) &nbsp;|&nbsp; **💾 Space:** O(n). Correct, but the nested loop is wasteful — and unnecessary, because a greedy choice is provably optimal here.

### Approach 2 — Greedy / Activity Selection (optimal) 🟢

Sort by the **second** value (the "finish time") and greedily take every pair that starts after the last chosen pair's end. Picking the earliest-finishing interval at each step leaves the most room for the rest — the classic activity-selection argument.

```java
public int findLongestChain(int[][] pairs) {
    Arrays.sort(pairs, (a, b) -> Integer.compare(a[1], b[1]));   // sort by SECOND value (finish)
    int count = 0, curEnd = Integer.MIN_VALUE;
    for (int[] p : pairs) {
        if (p[0] > curEnd) {        // starts strictly after the last end → extend the chain
            count++;
            curEnd = p[1];
        }
    }
    return count;
}
```

**⚡ Time:** O(n log n) — dominated by the sort &nbsp;|&nbsp; **💾 Space:** O(1).

**Dry-Run:** `pairs = [[1,2], [2,3], [3,4]]`

Sort by second value → `[1,2], [2,3], [3,4]`.

| Pair | `p[0] > curEnd`? | Action | count | curEnd |
|:---:|:---:|:---|:---:|:---:|
| `[1,2]` | `1 > -∞` ✓ | pick | 1 | 2 |
| `[2,3]` | `2 > 2` ✗ | skip | 1 | 2 |
| `[3,4]` | `3 > 2` ✓ | pick | 2 | 4 |

**Result:** longest chain = **2** (`[1,2] → [3,4]`). ✓

> 🔑 **Why sort by finish, not start?** Same reason as Activity Selection (§4) and Non-overlapping Intervals (§8): the interval that frees the resource earliest maximizes what you can still fit afterward. Sorting by start (the DP approach) forces you to compare against all earlier pairs; sorting by finish lets a single greedy pass decide. This is the cousin of **Non-overlapping Intervals (LC 435)** — there you count removals, here you count keeps; `keeps + removals = n`.

---

<a id="lc-406-queue-reconstruction-by-height"></a>
### 25.a — LC 406: Queue Reconstruction by Height 🔥

> 🔗 **LeetCode:** [LC 406 — Queue Reconstruction by Height](https://leetcode.com/problems/queue-reconstruction-by-height/) | Medium

🔢 **Problem Statement:** People are given as `[h, k]` — height `h`, and `k` = how many people **of height ≥ h** stand in front of them. The list is shuffled. Reconstruct the original queue.

📐 **Why it sits with §4 / §8 / §25:** every one of those sorts on the right key and then makes one irreversible pass. This one is the purest example — the *only* difficulty is choosing the sort key. Once sorted correctly the rest is a single insert loop with no decisions in it at all.

> 🔑 **Key Insight:** Sort **height descending, and `k` ascending within equal heights**. Then insert each person at index `k`. This works because of one invariant: when you place a person, everyone already in the list is **taller than or equal to** them — so they are exactly the people that `k` counts. Inserting at index `k` therefore puts exactly `k` qualifying people in front, and every later insertion is shorter, so it can never disturb that count.

**Why the two sort directions are both mandatory:**

| Sort key | What breaks if you get it wrong |
|---|---|
| Height **descending** | Insert a short person first and the list contains people who *don't* count toward their `k`. Index `k` then means nothing. |
| `k` **ascending** within equal height | Equal heights *do* count each other. Placing `[5,2]` before `[5,0]` pushes `[5,0]` to an index that already has a taller-or-equal person in front, breaking its own `k`. |

**Worked example** — `people = [[7,0], [4,4], [7,1], [5,0], [6,1], [5,2]]`:

Sorted (height ↓, k ↑) → `[7,0], [7,1], [6,1], [5,0], [5,2], [4,4]`

| Insert | at index | list after |
|:---:|:---:|:---|
| `[7,0]` | 0 | `[[7,0]]` |
| `[7,1]` | 1 | `[[7,0],[7,1]]` |
| `[6,1]` | 1 | `[[7,0],[6,1],[7,1]]` |
| `[5,0]` | 0 | `[[5,0],[7,0],[6,1],[7,1]]` |
| `[5,2]` | 2 | `[[5,0],[7,0],[5,2],[6,1],[7,1]]` |
| `[4,4]` | 4 | `[[5,0],[7,0],[5,2],[6,1],[4,4],[7,1]]` |

**Answer:** `[[5,0],[7,0],[5,2],[6,1],[4,4],[7,1]]` ✓

```java
public class Test {
    public static void main(String[] args) {
        int[][] people = { { 7, 0 }, { 4, 4 }, { 7, 1 }, { 5, 0 }, { 6, 1 }, { 5, 2 } };
        for (int[] p : reconstructQueue(people)) {
            System.out.print(Arrays.toString(p) + " ");
        }
    }

    private static int[][] reconstructQueue(int[][] people) {
        // Tallest first; among equal heights, smallest k first
        Arrays.sort(people, (a, b) -> a[0] == b[0] ? a[1] - b[1] : b[0] - a[0]);

        List<int[]> queue = new ArrayList<>();
        for (int[] p : people) {
            queue.add(p[1], p);   // everyone already placed is >= this height, so index k is exact
        }

        return queue.toArray(new int[people.length][]);
    }
}
```

**⚡ Time Complexity:** O(n²) — the sort is O(n log n), but each `ArrayList.add(index, …)` shifts up to `n` elements
**💾 Auxiliary Space:** O(n) — the output list

> 📝 **Note on the O(n²):** it is accepted, and it is the answer to give. If pushed for better, the honest response is that you would replace the list with a **Fenwick tree / BIT over free slots** to find the `k`-th empty position in O(log n), giving O(n log n) — but say it as a follow-up, don't lead with it. Reaching for the BIT unprompted on an `n ≤ 2000` constraint is over-engineering, and interviewers read it that way.

> ⚠️ **The trap:** `queue.add(p[1], p)` inserts *at* index `p[1]`, shifting the rest right. Using `queue.set(p[1], p)` or building a fixed-size array and assigning by index both look reasonable and are both wrong — the whole method depends on later insertions *shifting* earlier ones without invalidating their counts.

---

<a id="26-quick-reference--all-practice-problems"></a>
## 26. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode** and **GeeksforGeeks** problem referenced in this document, organized by topic with difficulty and relevance.

### 🟠 Coin Change

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [Minimum number of Coins](https://www.geeksforgeeks.org/problems/-minimum-number-of-coins4426/1) | GFG | 🟢 Easy | [§2 Min Coins](#2-minimum-number-of-coins) | ⭐ Medium |
| 2 | [2224 — Min Operations to Convert Time](https://leetcode.com/problems/minimum-number-of-operations-to-convert-time/) | LC | 🟢 Easy | [§3 Convert Time](#3-minimum-operations-to-convert-time) | ⭐ Medium |

### 🟢 Interval & Scheduling

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 3 | [N Meetings in One Room](https://www.geeksforgeeks.org/problems/n-meetings-in-one-room-1587115620/1) | GFG | 🟢 Easy | [§7 N Meetings](#7-n-meetings-in-one-room) | 🔥 High |
| 4 | [435 — Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) | LC | 🟡 Medium | [§8 Non-overlapping](#8-non-overlapping-intervals) | 🔥 High |
| 5 | [Minimum Platforms](https://www.geeksforgeeks.org/problems/minimum-platforms-1587115620/1) | GFG | 🟡 Medium | [§9 Platforms](#9-minimum-number-of-platforms) | 🔥 High |
| 6 | [452 — Min Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) | LC | 🟡 Medium | [§10 Arrows](#10-minimum-number-of-arrows-to-burst-balloons) | ⭐ Medium |
| 23 | [646 — Maximum Length of Pair Chain](https://leetcode.com/problems/maximum-length-of-pair-chain/) | LC | 🟡 Medium | [§25 Pair Chain](#25-longest-chain-of-pairs) | 🔥 High |
| 24 | [Max Length Chain](https://www.geeksforgeeks.org/problems/max-length-chain/1) | GFG | 🟡 Medium | [§25 Pair Chain](#25-longest-chain-of-pairs) | 🔥 High |

### 🟢 Assignment & Distribution

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 7 | [455 — Assign Cookies](https://leetcode.com/problems/assign-cookies/) | LC | 🟢 Easy | [§11 Cookies](#11-assign-cookies) | ⭐ Medium |
| 8 | [860 — Lemonade Change](https://leetcode.com/problems/lemonade-change/) | LC | 🟢 Easy | [§12 Lemonade](#12-lemonade-change) | ⭐ Medium |
| 9 | [135 — Candy](https://leetcode.com/problems/candy/) | LC | 🔴 Hard | [§13 Candy](#13-candy) | 🔥 High |
| 26 | [406 — Queue Reconstruction by Height](https://leetcode.com/problems/queue-reconstruction-by-height/) | LC | 🟡 Medium | [§25.a Queue Reconstruction](#lc-406-queue-reconstruction-by-height) | 🔥 High |

### 🔵 Jump & Reachability

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 10 | [55 — Jump Game](https://leetcode.com/problems/jump-game/) | LC | 🟡 Medium | [§14 Jump Game](#14-jump-game) | 🔥 High |
| 11 | [45 — Jump Game II](https://leetcode.com/problems/jump-game-ii/) | LC | 🟡 Medium | [§15 Jump Game II](#15-jump-game-ii) | 🔥 High |

### 🔵 Optimization

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 12 | [Fractional Knapsack](https://www.geeksforgeeks.org/problems/fractional-knapsack-1587115620/1) | GFG | 🟡 Medium | [§5 Knapsack](#5-fractional-knapsack-problem) | 🔥 High |
| 13 | [Job Sequencing Problem](https://www.geeksforgeeks.org/problems/job-sequencing-problem-1587115620/1) | GFG | 🟡 Medium | [§6 Job Sequencing](#6-job-sequencing-problem) | 🔥 High |
| 14 | [134 — Gas Station](https://leetcode.com/problems/gas-station/) | LC | 🟡 Medium | [§16 Gas Station](#16-gas-station) | 🔥 High |

### 🔴 Advanced Greedy

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 15 | [621 — Task Scheduler](https://leetcode.com/problems/task-scheduler/) | LC | 🟡 Medium | [§17 Task Scheduler](#17-task-scheduler) | 🔥 High |
| 16 | [767 — Reorganize String](https://leetcode.com/problems/reorganize-string/) | LC | 🟡 Medium | [§18 Reorganize](#18-reorganize-string) | ⭐ Medium |
| 17 | [857 — Min Cost to Hire K Workers](https://leetcode.com/problems/minimum-cost-to-hire-k-workers/) | LC | 🔴 Hard | [§19 Hire Workers](#19-minimum-cost-to-hire-k-workers) | ⭐ Medium |

### 🔵 Bit Manipulation + Greedy

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 18 | Min Operations to Reduce N to Zero | OA (Salesforce) | 🟡 Medium | [§20 Min Ops N→0](#20-minimum-operations-to-reduce-n-to-zero) | 🔥 High |

### 🔵 Interval Merging

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 19 | [56 — Merge Intervals](https://leetcode.com/problems/merge-intervals/) | LC | 🟡 Medium | [§21 Merge Intervals](#21-merge-intervals) | 🔥🔥 Very High |
| 20 | [57 — Insert Interval](https://leetcode.com/problems/insert-interval/) | LC | 🟡 Medium | [§22 Insert Interval](#22-insert-interval) | 🔥🔥 Very High |

### 🟢 Array Greedy

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 21 | [53 — Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | LC | 🟡 Medium | [§23 Max Subarray](#23-maximum-subarray) | 🔥🔥 Very High |
| 22 | [763 — Partition Labels](https://leetcode.com/problems/partition-labels/) | LC | 🟡 Medium | [§24 Partition Labels](#24-partition-labels) | 🔥 High |

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  :  5 problems  ██████░░░░░░░░░░░░░░░░░░░░  (20%)
🟡 Medium        : 18 problems  ██████████████████████░░░░  (72%)
🔴 Hard          :  2 problems  ██░░░░░░░░░░░░░░░░░░░░░░░░  ( 8%)
─────────────────────────────
📌 Total         : 25 problems
🔗 LeetCode      : 18 problems
🔗 GeeksforGeeks :  6 problems
🔗 Online Assess :  1 problem
```

> 💡 **Tip:** Start with 🟢 Easy problems (Assign Cookies, Lemonade Change) to build greedy intuition. Then tackle 🟡 Medium interval scheduling problems (Non-overlapping Intervals, Jump Game) — these form the most common FAANG greedy pattern. The 🔴 Hard problems (Candy, Hire K Workers) require multi-pass or heap-based greedy strategies.

---

<a id="27-section-coverage-tracker"></a>