# 📐 Analysis of Algorithms

> 🎯 **A complete guide to algorithm analysis.** It covers:  
> asymptotic notations (Big O, Omega, Theta) · order of growth · loop patterns · recurrence relations · the recursion tree method and Master Theorem · space complexity · amortized analysis · the real cost of Java collection calls.

> ### 🎯 Interview Relevance Guide — Theory Sections
>
> #### 🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**Asymptotic Notations**](#3-asymptotic-notations) | Every interview expects you to state and justify Big O / Theta |  
> | [**Big O Notation — Upper Bound**](#33-big-o-notation--upper-bound) | The single most-used notation in coding interviews |  
> | [**Common Loop Patterns**](#41-common-loop-patterns) | Needed to analyze any iterative code on the spot |  
> | [**Dependent Nested Loops**](#410-dependent-nested-loops) | The #1 "what's the complexity?" trap — Θ(n²), Θ(n log n) or Θ(n) depending on the inner bound |  
> | [**Recursion Tree Method**](#55-recursion-tree-method) | Required for analyzing recursive algorithms (Merge Sort, Quick Sort, etc.) |  
> | [**Space Complexity vs Auxiliary Space**](#6-space-complexity-vs-auxiliary-space) | Frequently asked follow-up: "What's the space complexity?" |  
> | [**Amortized Analysis**](#7-amortized-analysis) | Asked for dynamic arrays (`ArrayList.add`) and stack-based problems |  
> | [**Amortized Nested Loops**](#73-amortized-nested-loops--sliding-window-and-monotonic-stack) | Justifying why a sliding window / monotonic stack with an inner `while` is still O(n) |  
> | [**Common Complexities Cheatsheet**](#8-common-complexities-cheatsheet) | Instant recall of O() for every major algorithm and data structure |  
> | [**Java Collections — Real Operation Costs**](#83-java-collections--real-operation-costs) | Hidden O(n) calls inside loops (`list.contains`, `remove(0)`, `String +=`) are what silently make a solution O(n²) |  
> | [**Interview Q&A**](#9-interview-qa) | Rapid-fire questions interviewers actually ask |  
> | [**Trace the Complexity**](#10-trace-the-complexity--practice-set) | Five "what is the complexity of this code?" traps, answers hidden |
>
> #### ⚡ Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**Foundations of Algorithm Analysis**](#2-foundations-of-algorithm-analysis) | Background motivation — interviewers assume you know this |  
> | [**Theta Notation — Exact Bound**](#36-theta-notation--exact-bound) | Useful for precise analysis but Big O dominates interviews |  
> | [**Math Toolkit — Series and Logs**](#411-math-toolkit--series-and-logs) | The five sums every loop/recursion analysis reduces to |  
> | [**Master Theorem**](#511-master-theorem) | A shortcut to check a divide-and-conquer recurrence. Interviews ask for the complexity, not the theorem by name |  
> | [**Upper Bounds for Unbalanced Recursion Trees**](#512-upper-bounds-for-unbalanced-recursion-trees) | Advanced technique for tricky recurrences |
>
> #### 💤 Safe to Skip (Low Interview Value)
>
> | Section | Why |  
> |:---|:---|  
> | **Omega Notation — Lower Bound** | Rarely asked directly; knowing Big O is enough |  
> | **Formal proof examples** (c, n₀ derivation) | Interviewers want intuition, not mathematical proofs |
>
> 💡 **~90% of this file is interview-relevant.** Focus on Big O, loop patterns (mainly dependent nested loops), the recursion tree and the Java collection costs. Use the Q&A section and the §10 practice set for quick revision.

---

<details>
<summary><b>🧠 Memorize This — §2–§5 Cold-Recall Sheet</b></summary>

🎯 **Memorize everything in this box word-for-word.** These are the facts you cannot derive fast enough under interview pressure. Everything else in §2–§5 (limit method, c/n₀ proofs, drawing recursion trees) is *understand, don't memorize* — it regenerates this sheet.

#### ① Growth ladder ([§2.5](#25-complete-order-of-growth-hierarchy))

`1 < log log n < log n < √n < n < n log n < n² < n³ < 2ⁿ < n! < nⁿ`

#### ② Notations ([§3](#3-asymptotic-notations))

- **O = at most · Ω = at least · Θ = exactly.** Θ ⇔ O **and** Ω.
- **Case (best/avg/worst) and bound (O/Ω/Θ) are two independent axes.** ❌️ "O is worst case, Θ is average case" is the red-flag answer.
- Insertion Sort is O(n²) and Ω(n) — **not** Θ(n²) unless you name the case.
- Best case is useless; quote the **worst case**, with the **tightest** bound.

#### ③ Loop patterns ([§4.12](#412-summary-table-all-loop-patterns))

| Update | Iterations |
|:---|:---|
| `i += c` / `i -= c` | **Θ(n)** |
| `i *= c` / `i /= c` | **Θ(log n)** |
| `i = i^c` | **Θ(log log n)** |
| `i * i <= n` | **Θ(√n)** — write `i <= n / i` to avoid overflow |

- Sequential → **add** · Nested, independent → **multiply** · Nested, dependent → **sum, don't multiply** · Two inputs → **Θ(n·m)** / **Θ(n + m)**

#### ④ Dependent nested loops ([§4.10](#410-dependent-nested-loops))

| Case | Inner loop | Result |
|:---:|:---|:---|
| A | `j < i` | **Θ(n²)** |
| B | `j += i` (harmonic) | **Θ(n log n)** |
| **C** | outer `i *= 2`, inner `j < i` | **Θ(n)** — ⚠️ the trap, not n log n |
| D | `j *= 2` up to `i` | **Θ(n log n)** |

#### ⑤ Series ([§4.11](#411-math-toolkit--series-and-logs))

- 1 + 2 + … + n ≈ **n²/2** · 1 + ½ + … + 1/n ≈ **ln n** · log(n!) = **Θ(n log n)**
- Geometric: **r > 1 → last term dominates**, **r < 1 → first term dominates**

#### ⑥ Common recurrences ([§5.10](#510-common-recurrence-solutions))

| Recurrence | Result | Recurrence | Result |
|:---|:---|:---|:---|
| 2T(n/2) + n | **n log n** | T(n−1) + 1 | **n** |
| 2T(n/2) + 1 | **n** | **T(n−1) + n** | **n²** |
| T(n/2) + 1 | **log n** | 2T(n−1) + 1 | **2ⁿ** |
| T(n/2) + n | **n** | T(n−1) + T(n−2) | **Θ(φⁿ) ≈ 1.618ⁿ** |

🔑 **T(n−1) + n = n² vs 2T(n/2) + n = n log n** — same combine work, the split changes the answer.

#### ⑦ Master Theorem ([§5.11](#511-master-theorem)) — T(n) = aT(n/b) + f(n)

- Compare f(n) with leaves **n^(log_b a)** → bigger one wins · equal → **× log n**
- ❌️ Does **not** apply: subtractive T(n−1), unequal splits, a not constant (n·T(n/2))

#### ⑧ Recursion shortcuts ([§5.2](#52-example-1-two-equal-halves), [§5.5](#55-recursion-tree-method))

- **Recursion space = max stack depth**, not total calls: halving → log n, n−1 → n, **+ heap allocations** (Merge Sort buffer → n)
- **Branching bound = branches^depth × work per call**: subsets **n·2ⁿ**, permutations **n·n!**

---

</details>
<br/>

<details>
<summary><b>🧠 Memorize This — §6–§9 Cold-Recall Sheet</b></summary>

🎯 **Memorize everything in this box word-for-word.** Fibonacci dry-runs, the resize table, multipop / binary-counter derivations and the accounting / potential methods are *understand, don't memorize*.

#### ① Space ([§6](#6-space-complexity-vs-auxiliary-space))

- **Space complexity includes the input; auxiliary space doesn't.** Every sort is Θ(n) space — auxiliary space is what differentiates them.
- **Memoized recursion = (distinct states) × (work per state)** — the rule for every top-down DP.

| Fibonacci | Time | Aux space |
|:---|:---|:---|
| Recursive | O(2ⁿ) — tight Θ(φⁿ) | Θ(n) stack |
| Memo / DP array | Θ(n) | Θ(n) |
| Two variables | Θ(n) | **Θ(1)** |

#### ② Sorting ([§6.3](#63-sorting-algorithms-space-comparison))

- **Aux space:** Θ(1) insertion · selection · bubble · heap — Θ(log n) quick — Θ(n) merge
- **Not stable:** selection · heap · quick
- **Traps:** n log n + O(1) space → **Heap** · n log n + stable → **Merge** · Quick worst → **O(n²)** · nearly sorted → **Insertion**
- **Java:** `Arrays.sort(Object[])` / `Collections.sort` = **TimSort** (stable, O(n) aux, O(n) on sorted) · `Arrays.sort(int[])` = **Dual-Pivot Quicksort** (not stable, O(n log n) worst since JDK 14)

#### ③ Amortized ([§7](#7-amortized-analysis))

- **Amortized ≠ average case** — amortized averages a sequence of ops on one structure, no probability.
- **`ArrayList` grows 1.5×**, capacity 10 on first `add`. Any constant factor > 1 → O(1) amortized; growing by **+k** → Θ(n) per insert.
- 🔑 **"The inner pointer only moves forward — ≤ n moves over the whole run → O(n)."** Covers sliding window, monotonic stack / deque, BFS/DFS (V + E).
- Union-Find (path compression + rank) → **O(α(n)) ≈ O(1)**

#### ④ Cheatsheet traps ([§8.1](#81-by-algorithm--data-structure), [§8.2](#82-by-data-structure-operation))

- **Build heap = O(n)**, not n log n
- Dijkstra **O((V + E) log V)** · Bellman-Ford **O(V·E)** · Floyd-Warshall **O(V³)** · Kruskal **O(E log E)**
- Linked-list insert/delete O(1) **only when you already hold the node**
- Tree traversal O(n) time, **O(h)** stack

#### ⑤ Java hidden O(n) ([§8.3](#83-java-collections--real-operation-costs)) — inside a loop = O(n²)

- `list.contains` · `list.remove(0)` · `LinkedList.get(i)` · `String +=` · `substring` (copies) · `pq.contains`
- `new PriorityQueue<>(coll)` **O(n)** vs `pq.addAll(coll)` **O(n log n)**
- `HashMap` worst case **O(log n)** in Java 8+ (bucket treeified past 8 entries)

#### ⑥ Input size → complexity ([§8.5](#85-input-size--expected-complexity-guide)) — budget ~10⁷–10⁸ ops/sec in Java

| n ≤ | 10 | 20 | 500 | 5,000 | 10⁶ | 10⁷ | larger |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Max** | n! | 2ⁿ·n | n³ | n² | n log n | n | log n / √n |

#### ⑦ Q&A-only facts ([§9](#9-interview-qa))

- **Q10:** comparison sort lower bound **Ω(n log n)** — n! orderings, log(n!) ≈ n log n
- **Q18:** O(√n) primality and O(n·W) knapsack are **pseudo-polynomial** — exponential in input *bits*
- **Q19:** O(n) doesn't always beat O(n²) for small n — TimSort uses insertion sort on tiny runs
- **Q20:** `HashMap.get` is O(1) **average** · hashing costs O(L) · `put` is O(1) **amortized** (resize)

---

</details>
<br/>

---

<a id="1-table-of-contents"></a>
## 1. Table of Contents 💤

---

<a id="2-foundations-of-algorithm-analysis"></a>
## 2. Foundations of Algorithm Analysis ⚡

> ⚡ **Skim once** — background motivation; interviewers assume you know this, not tested directly.

---

<a id="21-why-analyze-algorithms"></a>
### 2.1 Why Analyze Algorithms? 💤

Consider this problem: **given a number `n`, return the sum of the first `n` natural numbers.** Three different programmers write three different solutions. Which one is better?

Factors like **programming language**, **hardware speed**, and **system load** all affect raw execution time — making direct runtime comparisons unreliable. We need a **machine-independent, language-independent** method to evaluate algorithms.

> 🔑 **Key Insight:** Asymptotic analysis measures the **order of growth** of an algorithm's time in terms of input size, eliminating dependence on machines, languages, or implementation details.

---

<a id="22-three-approaches-to-sum-of-n-natural-numbers"></a>
### 2.2 Three Approaches to Sum of N Natural Numbers ⚡

#### Approach 1: Mathematical Formula

```java
public class Test {
    public static int fun1(int n) {
        return n * (n + 1) / 2;
    }

    public static void main(String[] args) {
        System.out.println(fun1(5)); // Output: 15
    }
}
```

**⚡ Time Complexity:** O(1)  
**💾 Auxiliary Space:** O(1)

> ⚠️ **Overflow:** `n * (n + 1)` overflows `int` once n > 46,340 — compute in `long` (`(long) n * (n + 1) / 2`) when n can be large. The O(1) formula is only "better" if it is also correct.

#### Approach 2: Single Loop

```java
public class Test {
    public static int fun2(int n) {
        int sum = 0;
        for (int i = 1; i <= n; i++) {
            sum += i;
        }
        return sum;
    }

    public static void main(String[] args) {
        System.out.println(fun2(5)); // Output: 15
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1)

#### Approach 3: Nested Loop

```java
public class Test {
    public static int fun3(int n) {
        int sum = 0;
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= i; j++) {
                sum++;
            }
        }
        return sum;
    }

    public static void main(String[] args) {
        System.out.println(fun3(5)); // Output: 15
    }
}
```

**⚡ Time Complexity:** O(n²)  
**💾 Auxiliary Space:** O(1)

> 💡 **Tip:** In Approach 3, the inner loop runs 1 + 2 + 3 + ... + n = n(n+1)/2 times, which is O(n²).

#### Comparison of the Three Approaches

| Aspect | Formula (fun1) | Loop (fun2) | Nested Loop (fun3) |
|:---|:---|:---|:---|
| **Time Expression** | c₁ | c₂n + c₃ | c₄n² + c₅n + c₆ |
| **Order of Growth** | Constant | Linear | Quadratic |
| **Operations for n=1,000** | 3 | ~1,000 | ~500,000 |
| **Operations for n=10,000** | 3 | ~10,000 | ~50,000,000 |
| **Scalability** | 🏆 Excellent | ✅ Good | ❌️ Poor |

---

<a id="23-asymptotic-analysis-the-core-idea"></a>
### 2.3 Asymptotic Analysis: The Core Idea ⚡

All analysis operates in the **first quadrant** of the 2D coordinate system:
- 📥 Input size **n ≥ 0**
- ⚡ Time taken **f(n) ≥ 0**

Say the constant-time algorithm runs on a slow mobile phone (c₁ = 1000). Say the linear-time algorithm runs on a supercomputer (c₂n + c₃ = n + 1). There is **always** a value of n after which the constant-time algorithm wins.

| Scenario | fun1 Time | fun2 Time | fun2 > fun1 when |
|:---|:---|:---|:---|
| Same machine | 10 | 2n + 5 | n ≥ 3 |
| Slow vs Fast machine | 1000 | n + 1 | n ≥ 1000 |

> ⚠️ **Warning:** Asymptotic analysis considers n tending to infinity. In practice, if your input never exceeds a small threshold, the constants and lower-order terms may matter more than the order of growth.

---

<a id="24-order-of-growth"></a>
### 2.4 Order of Growth ⚡

Order of growth is the **primary criterion** for theoretical algorithm comparison.

📖 **Definition:** f(n) has a higher order of growth than g(n) if:

$$\lim_{n \to \infty} \frac{g(n)}{f(n)} = 0$$

#### The Limit Method

To compare f(n) and g(n), compute the limit of g(n)/f(n) as n approaches infinity by dividing numerator and denominator by the highest-order term.

**Example:** f(n) = n² + n + 6, g(n) = 2n + 5

$$\lim_{n \to \infty} \frac{2n + 5}{n^2 + n + 6} = \lim_{n \to \infty} \frac{\frac{2}{n} + \frac{5}{n^2}}{1 + \frac{1}{n} + \frac{6}{n^2}} = \frac{0 + 0}{1 + 0 + 0} = 0$$

Since the limit equals 0, f(n) grows faster than g(n). An algorithm with time g(n) is **better** than one with time f(n).

#### Direct Method for Order of Growth

1. **Ignore lower-order terms**
2. **Ignore the leading constant** (coefficient of the highest-order term)
3. The remaining term is the order of growth

| Function | Ignore Lower Terms | Ignore Constant | Order of Growth |
|:---|:---|:---|:---|
| 2n² + n + 6 | 2n² | n² | n² |
| 100n + 3 | 100n | n | n |
| c₁ log n + c₂ | c₁ log n | log n | log n |
| c₃n log n + c₄ | c₃n log n | n log n | n log n |

> 📝 **Note:** To compare n² vs n log n, cancel common factors: n² / (n log n) = n / log n. Since n grows faster than log n, n² has higher order of growth.

---

<a id="25-complete-order-of-growth-hierarchy"></a>
### 2.5 Complete Order of Growth Hierarchy 🔥

From slowest to fastest growing (best to worst for algorithms):

```
Constant < log log n < log n < n^(1/3) < n^(1/2) < n < n log n < n² < n³ < 2ⁿ < n! < nⁿ
```

**① Sub-linear to linear — the "fast" half of the ladder (green → cyan):**

```mermaid
graph LR
    A["1<br/>Constant"] --> B["log log n"]
    B --> C["log n"]
    C --> D["n^⅓"]
    D --> E["n^½"]
    E --> F["n"]

    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff

    class A,B,C green
    class D,E,F cyan
```

**② Super-linear to exponential — the "slow" half (amber → red):**

```mermaid
graph LR
    F["n"] --> G["n log n"]
    G --> H["n²"]
    H --> I["n³"]
    I --> J["2ⁿ"]
    J --> L["n!"]
    L --> K["nⁿ"]

    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff

    class F cyan
    class G,H,I orange
    class J,L,K red
```

> The two halves are one chain. **`n`** is the joining point, so it appears in both diagrams (cyan in each).  
> - Everything left of `n` is sub-linear or linear.  
> - Everything right of `n` grows faster than the input. The red three (`2ⁿ`, `n!`, `nⁿ`) are where an algorithm stops being usable.  
> - `n!` sits between 2ⁿ and nⁿ. Its top n/2 factors are each ≥ n/2, so n! ≥ (n/2)^(n/2), which grows faster than 2ⁿ. And every factor is ≤ n, so n! ≤ nⁿ.

**Growth Comparison at Different Input Sizes**

<img src="img/growth_rate_curves.png" alt="Growth Rate Comparison — O(1) to O(2ⁿ), n = 0 to 20" />

| n | 1 | log n | n | n log n | n² | 2ⁿ |
|:---|:---|:---|:---|:---|:---|:---|
| **1** | 1 | 0 | 1 | 0 | 1 | 2 |
| **10** | 1 | ~3.3 | 10 | ~33 | 100 | 1,024 |
| **100** | 1 | ~6.6 | 100 | ~664 | 10,000 | ~1.27 × 10³⁰ |
| **1,000** | 1 | ~10 | 1,000 | ~10,000 | 1,000,000 | ~10³⁰¹ |
| **10,000** | 1 | ~13.3 | 10,000 | ~133,000 | 100,000,000 | Astronomical |

> 🔑 **Key Point:** The difference between polynomial (n, n², n³) and exponential (2ⁿ, nⁿ) growth is huge. An O(2ⁿ) algorithm becomes unusable even for medium-size inputs.

---

<a id="3-asymptotic-notations"></a>
## 3. Asymptotic Notations 🔥🔥

---

<a id="31-best-worst-and-average-case-analysis"></a>
### 3.1 Best, Worst, and Average Case Analysis 🔥🔥

When an algorithm behaves differently depending on the input, we categorize its performance into three cases.

**Example: Sum with a Condition**

```java
public class Test {
    public static int getSum(int[] arr, int n) {
        if (n % 2 != 0) {   // odd: return immediately
            return 0;
        }
        int sum = 0;
        for (int i = 0; i < n; i++) {
            sum += arr[i];
        }
        return sum;
    }

    public static void main(String[] args) {
        int[] arr = {1, 2, 3, 4, 5, 6};
        System.out.println(getSum(arr, 6)); // Output: 21
        System.out.println(getSum(arr, 5)); // Output: 0
    }
}
```

**⚡ Time Complexity:** O(n) worst case, O(1) best case  
**💾 Auxiliary Space:** O(1)

| Case | Condition | Order of Growth |
|:---|:---|:---|
| 🟢 **Best Case** | n is odd | O(1) — constant |
| 🟡 **Average Case** | Even and odd equally likely | O(n) — linear |
| 🔴 **Worst Case** | n is even | O(n) — linear |

> ⚠️ **Warning:** Best case analysis is **not useful** in practice. Telling a customer "my software takes O(1) in the best case but could take hours in the worst case" is useless. **Worst case** is what matters most.

**Algorithms with no case distinction** (same time for all inputs):
- 🔄 Sum of an array — always traverses entire array
- 🔍 Minimum/Maximum of an array — must check every element
- ⚖️ Merge Sort — always O(n log n)

For such algorithms, you can state the order of growth directly without specifying a case.

---

<a id="32-the-three-asymptotic-notations"></a>
### 3.2 The Three Asymptotic Notations 🔥

| Notation | Symbol | Represents | Bound Type |
|:---|:---|:---|:---|
| **Big O** | O | Equal or upper bound | Ceiling on growth |
| **Big Omega** | Ω | Equal or lower bound | Floor on growth |
| **Theta** | Θ | Exact bound | Tight bound (both sides) |

---

<a id="33-big-o-notation--upper-bound"></a>
### 3.3 Big O Notation — Upper Bound 🔥🔥

📖 **Formal Definition:** f(n) = O(g(n)) if and only if there exist positive constants **c** and **n₀** such that:

$$f(n) \leq c \cdot g(n) \quad \text{for all } n \geq n_0$$

**Direct Method:** Ignore lower-order terms, ignore the leading constant. The result is the Big O.

<details>
<summary><b>💤 Skip in interviews — Big O formal proof (f(n) = 3n² + 2n + 100 is O(n²) · f(n) = 2n + 3 is O(n))</b></summary>

Interviewers want intuition, not the c / n₀ derivation. Expand only if you want to see the definition applied step by step.

#### Proof Example: f(n) = 3n² + 2n + 100 is O(n²)

| Step | Action |
|:---|:---|
| **Identify g(n)** | n² (highest-order term after removing constant) |
| **Choose c** | Take leading constant (3) + 1 = **4** |
| **Solve for n₀** | 3n² + 2n + 100 ≤ 4n² → n² - 2n - 100 ≥ 0 → **n₀ = 12** |
| **Verify** | At n=12: 3(144)+24+100 = 556 ≤ 4(144) = 576 ✅ |

#### Proof Example: f(n) = 2n + 3 is O(n)

| Step | Value |
|:---|:---|
| g(n) | n |
| c | 2 + 1 = **3** |
| Solve | 2n + 3 ≤ 3n → 3 ≤ n → **n₀ = 3** |
| Verify | At n=4: 2(4)+3 = 11 ≤ 3(4) = 12 ✅ |

```
          Time
           ▲
           │         ╱ c·g(n) = 3n
           │        ╱
           │       ╱  ╱ f(n) = 2n + 3
           │      ╱  ╱
           │     ╱  ╱
           │    ╱ ╱
           │   ╱╱
           │  ╱╱
           │ ╱╳ ← n₀ = 3
           │╱╱
           ┼──────────────────► n
```

---

</details>
<br/>

> 🔑 **Key Point:** Big O means "grows at this rate **or slower**." O(n) covers all functions with linear, logarithmic, or constant growth. This is why an O bound on the **worst case** is a safe one-line summary of an algorithm — it bounds every other case too. (Big O itself is not "the worst case" — see the 🤔 block in §3.7.)

#### What Functions Does O(n) Cover?

| Covered (order ≤ n) | NOT Covered (order > n) |
|:---|:---|
| n/4, 2n, n/100, n + log n | n², n log n, n³, 2ⁿ |
| log n, log log n, 100 (constant) | n^(1.5), n² + n |

> 💡 **Tip:** While O(n²) is technically correct for a linear function, always use the **tightest** bound. Write O(n) if the algorithm is linear.

---

<a id="34-linear-search-big-o-in-practice"></a>
### 3.4 Linear Search: Big O in Practice 🔥

```java
public class Test {
    public static int linearSearch(int[] arr, int n, int x) {
        for (int i = 0; i < n; i++) {
            if (arr[i] == x) {
                return i;
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 30, 40, 50};
        System.out.println(linearSearch(arr, 5, 30)); // Output: 2
        System.out.println(linearSearch(arr, 5, 99)); // Output: -1
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1)

| Case | When | Time |
|:---|:---|:---|
| **Best** | Element at first position | O(1) |
| **Worst** | Element not present | O(n) |
| **Average** | Random position | O(n) |

📝 Stating **O(n)** covers all three cases. The worst case is linear. Big O means "equal or less", so it also covers the best and average cases.

---

<a id="35-omega-notation--lower-bound"></a>
### 3.5 Omega Notation — Lower Bound 💤

> 💤 **Safe to skip** — rarely asked directly in interviews; knowing Big O is enough.

📖 **Formal Definition:** f(n) = Ω(g(n)) if and only if there exist positive constants **c** and **n₀** such that:

$$c \cdot g(n) \leq f(n) \quad \text{for all } n \geq n_0$$

> 📝 **Note:** Omega is the exact **opposite** of Big O. If f(n) = Ω(g(n)), then g(n) = O(f(n)).

**Direct Method:** Same as Big O — ignore lower-order terms and leading constant.

<details>
<summary><b>💤 Skip in interviews — Omega formal proof (f(n) = 2n + 3 is Ω(n))</b></summary>

Interviewers want intuition, not the c / n₀ derivation. Expand only if you want to see the definition applied step by step.

#### Proof Example: f(n) = 2n + 3 is Ω(n)

| Step | Value |
|:---|:---|
| g(n) | n |
| c | Take value **smaller** than leading constant: c = **1** |
| Solve | 1·n ≤ 2n + 3 → true for all n ≥ 0, so **n₀ = 0** |

```
          Time
           ▲
           │     ╱ f(n) = 2n + 3
           │    ╱
           │   ╱
           │  ╱  ╱ c·g(n) = n
           │ ╱  ╱
           │╱  ╱
           ╱  ╱
           │╱
           ┼──────────────────► n
           n₀ = 0
```

---

</details>
<br/>

#### What Functions Does Ω(n) Cover?

| Covered (order ≥ n) | NOT Covered (order < n) |
|:---|:---|
| n, 2n, n + log n, n/4 | log n, log log n, constants |
| n², n³, n log n, 2ⁿ | √n, n^(1/3) |

#### Practical Use: Lower Bounds

Omega is useful when only a **lower bound** is known. Consider an n-player game that initializes scores for all players (linear work) but then runs with no fixed end:

```java
public class Test {
    public static void nPlayerGame(int n) {
        int[] scores = new int[n];
        for (int i = 0; i < n; i++) {
            scores[i] = 0; // Initialize all player scores
        }
        // Game loop: runs until a player quits
        // Duration is unknown — depends on players
    }

    public static void main(String[] args) {
        nPlayerGame(10);
    }
}
```

**⚡ Time Complexity:** Ω(n) — at least linear, no upper bound known  
**💾 Auxiliary Space:** O(n)

---

<a id="36-theta-notation--exact-bound"></a>
### 3.6 Theta Notation — Exact Bound ⚡

> ⚡ **Skim once** — useful for precise analysis, but Big O dominates interviews; know the concept, skip the proof.

📖 **Formal Definition:** f(n) = Θ(g(n)) if and only if there exist positive constants **c₁**, **c₂**, and **n₀** such that:

$$c_1 \cdot g(n) \leq f(n) \leq c_2 \cdot g(n) \quad \text{for all } n \geq n_0$$

Theta bounds from **both sides** simultaneously, representing the **exact** order of growth.

<details>
<summary><b>💤 Skip in interviews — Theta formal proof (f(n) = 2n + 3 is Θ(n))</b></summary>

Interviewers want intuition, not the c / n₀ derivation. Expand only if you want to see the definition applied step by step.

#### Proof Example: f(n) = 2n + 3 is Θ(n)

| Step | Value |
|:---|:---|
| g(n) | n |
| c₁ | 1 (less than leading constant 2) |
| c₂ | 3 (greater than leading constant 2) |
| Lower bound | 1·n ≤ 2n + 3 → true for all n ≥ 0 |
| Upper bound | 2n + 3 ≤ 3n → n ≥ 3 |
| **n₀** | max(0, 3) = **3** |

```
          Time
           ▲
           │       ╱ c₂·g(n) = 3n
           │      ╱
           │     ╱╱ f(n) = 2n + 3
           │    ╱╱
           │   ╱╱  ╱ c₁·g(n) = n
           │  ╱╱  ╱
           │ ╱╱  ╱
           │╱╱  ╱
           ╱╱  ╱
           ┼──────────────────► n
         n₀ = 3
```

---

</details>
<br/>

> 🔑 **Key Point:** Θ(n²) covers **only** functions whose highest-order term is n². Functions like n²/4, 2n² + 1000n, and 5n² + 3 all belong to Θ(n²). But n³ or n log n do **not**.

#### Practical Use of Theta

Theta is the **most informative** notation — use it whenever the exact bound is known.

| Algorithm | Best Case | Worst Case | One-Line Summary |
|:---|:---|:---|:---|
| Sum of Array | Θ(n) | Θ(n) | Θ(n) — always traverses all elements |
| Min/Max of Array | Θ(n) | Θ(n) | Θ(n) — must check every element |
| Quick Sort | Θ(n log n) | Θ(n²) | O(n²) if one-line summary needed |
| Linear Search | Θ(1) | Θ(n) | O(n) if one-line summary needed |

> 💡 **Tip:** For Quick Sort, the most useful statement is: "**Worst case Θ(n²), best/average case Θ(n log n).**" O(n²) alone is correct, but it hides that the average case is much better.

---

<a id="37-comparison-big-o-vs-omega-vs-theta"></a>
### 3.7 Comparison: Big O vs Omega vs Theta 🔥🔥

| Property | Big O (O) | Big Omega (Ω) | Theta (Θ) |
|:---|:---|:---|:---|
| **Meaning** | Upper bound | Lower bound | Exact bound |
| **English** | "at most" | "at least" | "exactly" |
| **Definition** | f(n) ≤ c·g(n) | c·g(n) ≤ f(n) | c₁·g(n) ≤ f(n) ≤ c₂·g(n) |
| **Constants needed** | c, n₀ | c, n₀ | c₁, c₂, n₀ |
| **Covers growth** | Equal or lower | Equal or higher | Equal only |
| **Common use** | Upper bounds — and, in industry, shorthand for the tight bound | Lower-bound proofs (e.g. comparison sorting is Ω(n log n)) | Exact analysis when upper = lower |
| **Analogy** | ≤ (less than or equal) | ≥ (greater than or equal) | = (equal) |

<img src="img/big_o_omega_theta_bounds.png" alt="Big O vs Omega vs Theta — Asymptotic Bounds" />

> 🔑 **Key Point:** If f(n) = Θ(g(n)), then f(n) = O(g(n)) **and** f(n) = Ω(g(n)). Theta implies both Big O and Omega simultaneously.

#### Relationship Between the Three Notations

```mermaid
graph TD
    THETA["Θ(g(n))<br/>Exact Bound"]
    BIGO["O(g(n))<br/>Upper Bound"]
    OMEGA["Ω(g(n))<br/>Lower Bound"]

    THETA -->|"implies"| BIGO
    THETA -->|"implies"| OMEGA
    BIGO ---|"if BOTH hold"| OMEGA
    BIGO ---|"together imply"| THETA

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff

    class THETA purple
    class BIGO cyan
    class OMEGA green
```

**Equivalence rule:** f(n) = Θ(g(n)) **if and only if** f(n) = O(g(n)) **and** f(n) = Ω(g(n))

**Reverse rule:** If f(n) = Ω(g(n)), then g(n) = O(f(n))

<details>
<summary><b>🤔 Doubt: Isn't Big O the worst case and Θ the average case?</b></summary>

No — this is the most common confusion in the whole topic, and interviewers use it to separate memorisation from understanding. There are **two independent questions**:

1. **Which inputs?** Best / average / worst case — each gives a *different function*: T_best(n), T_avg(n), T_worst(n).
2. **How tightly am I bounding that function?** O (from above), Ω (from below), Θ (both).

Any combination is a valid statement:

| Statement | True? | Why |
|:---|:---:|:---|
| Quick Sort's **worst case** is Θ(n²) | ✅ | Tight bound on T_worst |
| Quick Sort's **best case** is Θ(n log n) | ✅ | Tight bound on T_best |
| Insertion Sort is O(n²) | ✅ | Upper bound that holds for every input |
| Insertion Sort is Ω(n) | ✅ | Lower bound that holds for every input (sorted input is Θ(n)) |
| Insertion Sort is Θ(n²) | ❌️ | Not without naming a case — its best case is Θ(n) |
| Insertion Sort's **worst case** is Θ(n²) | ✅ | Now the case is named |
| Linear Search's **worst case** is Ω(n) | ✅ | A lower bound on the worst case — perfectly meaningful |

**🎯 How to use this in an interview:**
- In normal interview talk, "Big O" is short for *the tight bound of the worst case*. Say "Merge Sort is O(n log n)" — nobody expects Θ.
- If you are asked "what is the difference between O and Θ?", give the two-axis answer above.
- "O is the worst case, Θ is the average case" is the wrong answer that interviewers look for.

---

</details>
<br/>

#### When to Use Each Notation

```mermaid
flowchart TD
    A["Analyzing an Algorithm"] --> B{"Do you know the<br/>exact order of growth?"}
    B -->|"Yes"| C["Use Θ notation<br/>e.g., Θ(n log n) for Merge Sort"]
    B -->|"No"| D{"Do you know<br/>an upper bound?"}
    D -->|"Yes"| E["Use O notation<br/>e.g., O(n²) for Quick Sort overall"]
    D -->|"No, only lower bound"| F["Use Ω notation<br/>e.g., Ω(n) for game with unknown duration"]

    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff

    class A,B,D neutral
    class C purple
    class E cyan
    class F green
```

#### Summary: Direct Method for All Three Notations

For any function f(n):

1. **Identify** the highest-order term
2. **Remove** its leading constant
3. **Result** can be placed in O, Ω, or Θ for the exact order of growth

| Function | Highest Term | O | Ω | Θ |
|:---|:---|:---|:---|:---|
| 3n² + 2n + 100 | n² | O(n²) | Ω(n²) | Θ(n²) |
| 5n log n + 3n + 7 | n log n | O(n log n) | Ω(n log n) | Θ(n log n) |
| 100n + 50 | n | O(n) | Ω(n) | Θ(n) |
| 42 | 1 | O(1) | Ω(1) | Θ(1) |

> 📝 **Note:** A **loose** bound is also allowed. You can write O with a higher-order function (e.g., O(n²) for a linear function). You can write Ω with a lower-order function (e.g., Ω(1) for a linear function). These are correct but tell less. Always prefer **tight bounds**.

---

<a id="4-analysis-of-iterative-algorithms"></a>
## 4. Analysis of Iterative Algorithms 🔥🔥

---

<a id="41-common-loop-patterns"></a>
### 4.1 Common Loop Patterns 🔥🔥

Understanding how loops behave as input size grows is essential for computing overall time complexity. Six fundamental single-loop patterns (§4.2–4.7) appear repeatedly in algorithm analysis, plus three rules for combining loops (§4.8–4.10). The last of those — **dependent nested loops** — is where most "what's the complexity of this code?" questions are set.

---

<a id="42-pattern-1-linear-increment-i--c"></a>
### 4.2 Pattern 1: Linear Increment (i += c) 🔥

The loop variable increases by a constant `c` on every iteration, producing linear growth.

```java
public class Test {
    public static void main(String[] args) {
        int n = 10;
        int c = 2;
        int count = 0;
        for (int i = 0; i < n; i += c) {
            count++; // Θ(1) work per iteration
        }
        System.out.println("Iterations: " + count);
    }
}
```

**⚡ Time Complexity:** Θ(n)  
**💾 Auxiliary Space:** Θ(1)

**Dry-Run Table (n = 10, c = 2):**

| Iteration | i  | Condition (i < 10) |
|:---:|:---:|:---|
| 1 | 0 | true |
| 2 | 2 | true |
| 3 | 4 | true |
| 4 | 6 | true |
| 5 | 8 | true |
| — | 10 | false (stop) |

Total iterations = ⌈n/c⌉ = ⌈10/2⌉ = **5** (for n = 11 it would be ⌈11/2⌉ = 6: i = 0, 2, 4, 6, 8, 10). Ignoring constant `c`, the growth is **Θ(n)**.

---

<a id="43-pattern-2-linear-decrement-i---c"></a>
### 4.3 Pattern 2: Linear Decrement (i -= c) 🔥

The loop variable decreases by a constant `c` each iteration — the mirror of Pattern 1.

```java
public class Test {
    public static void main(String[] args) {
        int n = 11;
        int c = 2;
        int count = 0;
        for (int i = n; i > 0; i -= c) {
            count++; // Θ(1) work per iteration
        }
        System.out.println("Iterations: " + count);
    }
}
```

**⚡ Time Complexity:** Θ(n)  
**💾 Auxiliary Space:** Θ(1)

**Dry-Run Table (n = 11, c = 2):**

| Iteration | i  | Condition (i > 0) |
|:---:|:---:|:---|
| 1 | 11 | true |
| 2 | 9 | true |
| 3 | 7 | true |
| 4 | 5 | true |
| 5 | 3 | true |
| 6 | 1 | true |
| — | -1 | false (stop) |

Total iterations = ⌈n/c⌉ = ⌈11/2⌉ = **6**. Growth is still **Θ(n)**.

---

<a id="44-pattern-3-multiplicative-i--c"></a>
### 4.4 Pattern 3: Multiplicative (i *= c) 🔥🔥

The loop variable is multiplied by a constant `c` each iteration, producing logarithmic growth.

```java
public class Test {
    public static void main(String[] args) {
        int n = 32;
        int c = 2;
        int count = 0;
        for (int i = 1; i < n; i *= c) {
            count++; // Θ(1) work per iteration
        }
        System.out.println("Iterations: " + count);
    }
}
```

**⚡ Time Complexity:** Θ(log n)  
**💾 Auxiliary Space:** Θ(1)

**Dry-Run Table (n = 32, c = 2):**

| Iteration | i  | Condition (i < 32) |
|:---:|:---:|:---|
| 1 | 1 | true |
| 2 | 2 | true |
| 3 | 4 | true |
| 4 | 8 | true |
| 5 | 16 | true |
| — | 32 | false (stop) |

The loop variable follows the series: 1, c, c², c³, ..., c^(k-1). The loop stops when c^k ≥ n, so **k = log_c(n)**. Since the base of logarithm is a constant, we write **Θ(log n)**.

> 🔑 **Key Insight:** The base of the logarithm does not matter in asymptotic analysis. log₂(n), log₁₀(n), and logₑ(n) differ only by a constant factor: log_a(n) = log_b(n) / log_b(a).

---

<a id="45-pattern-4-division-i--c"></a>
### 4.5 Pattern 4: Division (i /= c) 🔥

The loop variable is divided by a constant `c` — the reverse of Pattern 3.

```java
public class Test {
    public static void main(String[] args) {
        int n = 33;
        int c = 2;
        int count = 0;
        for (int i = n; i > 1; i /= c) {
            count++; // Θ(1) work per iteration
        }
        System.out.println("Iterations: " + count);
    }
}
```

**⚡ Time Complexity:** Θ(log n)  
**💾 Auxiliary Space:** Θ(1)

**Dry-Run Table (n = 33, c = 2):**

| Iteration | i  | Condition (i > 1) |
|:---:|:---:|:---|
| 1 | 33 | true |
| 2 | 16 | true |
| 3 | 8 | true |
| 4 | 4 | true |
| 5 | 2 | true |
| — | 1 | false (stop) |

The sequence runs in reverse: c^(k-1), c^(k-2), ..., c, 1. Same count as Pattern 3 — **Θ(log n)**.

---

<a id="46-pattern-5-power--squaring-i--ic"></a>
### 4.6 Pattern 5: Power / Squaring (i = i^c) ⚡

The loop variable is raised to a power each iteration, producing doubly-logarithmic growth.

```java
public class Test {
    public static void main(String[] args) {
        int n = 65536; // 2^16
        int c = 2;
        int count = 0;
        for (long i = 2; i < n; i = (long) Math.pow(i, c)) {
            count++; // Θ(1) work per iteration
        }
        System.out.println("Iterations: " + count);
    }
}
```

**⚡ Time Complexity:** Θ(log log n)  
**💾 Auxiliary Space:** Θ(1)

**Dry-Run Table (n = 65536 = 2¹⁶, c = 2):**

| Iteration | i     | i as power of 2 | Condition (i < 65536) |
|:---:|:---:|:---:|:---|
| 1 | 2 | 2¹ | true |
| 2 | 4 | 2² | true |
| 3 | 16 | 2⁴ | true |
| 4 | 256 | 2⁸ | true |
| — | 65536 | 2¹⁶ | false (stop) |

The series is: 2, 2^c, 2^(c²), 2^(c³), ..., 2^(c^(k-1)). The loop stops when 2^(c^(k-1)) ≥ n. Taking log: c^(k-1) ≥ log₂(n). Taking log again: k-1 ≥ log_c(log₂(n)), so **k = Θ(log log n)**.

---

<a id="47-pattern-6-square-root-i--i--n"></a>
### 4.7 Pattern 6: Square Root (i * i <= n) 🔥

The loop runs while i² ≤ n — i.e. until i reaches √n. This is the shape of trial-division primality checks and divisor enumeration (see [01_Basic_Mathematics.md](01_Basic_Mathematics.md)).

```java
public class Test {
    public static void main(String[] args) {
        int n = 36;
        int count = 0;
        for (int i = 1; i * i <= n; i++) {
            count++; // Θ(1) work per iteration
        }
        System.out.println("Iterations: " + count); // Output: Iterations: 6
    }
}
```

**⚡ Time Complexity:** Θ(√n)  
**💾 Auxiliary Space:** Θ(1)

**Dry-Run Table (n = 36):**

| Iteration | i | i * i | Condition (i * i ≤ 36) |
|:---:|:---:|:---:|:---|
| 1 | 1 | 1 | true |
| 2 | 2 | 4 | true |
| 3 | 3 | 9 | true |
| 4 | 4 | 16 | true |
| 5 | 5 | 25 | true |
| 6 | 6 | 36 | true |
| — | 7 | 49 | false (stop) |

Total iterations = ⌊√36⌋ = **6**.

> 🔑 **Why √n is enough:** divisors come in pairs (d, n/d), and in every pair one of them is ≤ √n. Scanning 1..√n therefore finds every divisor — that's what turns an O(n) primality check into O(√n).

> ⚠️ **Overflow:** `i * i` overflows `int` once i > 46,340. When n can approach `Integer.MAX_VALUE`, write the condition as `i <= n / i` — it is equivalent for positive integers and cannot overflow.

---

<a id="48-sequential-loops-add-complexities"></a>
### 4.8 Sequential Loops (Add Complexities) 🔥🔥

When loops appear one after another (not nested), their complexities are **added**.

```java
public class Test {
    public static void main(String[] args) {
        int n = 1000;

        // Loop 1: Θ(n)
        for (int i = 0; i < n; i++) {
            System.out.print(""); // Θ(1) work
        }

        // Loop 2: Θ(log n)
        for (int i = 1; i < n; i *= 2) {
            System.out.print(""); // Θ(1) work
        }

        // Loop 3: Θ(1) — constant, independent of n
        for (int i = 0; i < 100; i++) {
            System.out.print(""); // Θ(1) work
        }
    }
}
```

**⚡ Time Complexity:** Θ(n) + Θ(log n) + Θ(1) = **Θ(n)**  
**💾 Auxiliary Space:** Θ(1)

> 🔑 **Key Insight:** For sequential (non-nested) loops, add their complexities and keep only the dominant term. Here Θ(n) dominates Θ(log n) and Θ(1).

---

<a id="49-nested-loops-multiply-complexities"></a>
### 4.9 Nested Loops (Multiply Complexities) 🔥🔥

When one loop is inside another **and the inner loop's range does not depend on the outer variable**, their complexities are **multiplied**. (When it does depend on it, see §4.10 — multiplying then gives only an upper bound.)

```java
public class Test {
    public static void main(String[] args) {
        int n = 100;
        int count = 0;

        // Outer: Θ(n), Inner: Θ(log n) → Total: Θ(n log n)
        for (int i = 0; i < n; i++) {
            for (int j = 1; j < n; j *= 2) {
                count++; // Θ(1) work
            }
        }
        System.out.println("Operations: " + count);
    }
}
```

**⚡ Time Complexity:** Θ(n) × Θ(log n) = **Θ(n log n)**  
**💾 Auxiliary Space:** Θ(1)

#### Combined Example: Nested + Sequential

```java
public class Test {
    public static void main(String[] args) {
        int n = 100;

        // Part 1 — Nested: Θ(n log n)
        for (int i = 0; i < n; i++) {
            for (int j = 1; j < n; j *= 2) {
                System.out.print(""); // Θ(1) work
            }
        }

        // Part 2 — Nested: Θ(n²)
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                System.out.print(""); // Θ(1) work
            }
        }
    }
}
```

**⚡ Time Complexity:** Θ(n log n) + Θ(n²) = **Θ(n²)**  
**💾 Auxiliary Space:** Θ(1)

> 📝 **Note:** Part 1 contributes Θ(n log n) and Part 2 contributes Θ(n²). Since they are sequential, we add them: Θ(n log n) + Θ(n²) = Θ(n²). The lower-order term Θ(n log n) is absorbed.

> ⚠️ **Different inputs → different variables.** If the outer loop walks array `a` (size n) and the inner loop walks array `b` (size m), the cost is **Θ(n·m)**, not Θ(n²). Two sequential loops over them cost **Θ(n + m)**. You cannot drop m unless you know m ≤ n. Merging two sizes into one `n` is one of the most common interview mistakes.

---

<a id="410-dependent-nested-loops"></a>
### 4.10 Dependent Nested Loops 🔥🔥

> 🔥🔥 **Must Know** — the inner loop's bound depends on the outer variable, so "outer × inner" no longer works. You must **sum** the inner iterations over every value of the outer variable.

```java
public class Test {
    public static void main(String[] args) {
        int n = 16;

        // A — Triangular: inner runs 0, 1, 2, ..., n-1 times
        int a = 0;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < i; j++) {
                a++;
            }
        }

        // B — Harmonic: inner runs n/1 + n/2 + n/3 + ... + n/n times
        int b = 0;
        for (int i = 1; i <= n; i++) {
            for (int j = 0; j < n; j += i) {
                b++;
            }
        }

        // C — Geometric: outer doubles, inner runs 1 + 2 + 4 + ... times
        int c = 0;
        for (int i = 1; i < n; i *= 2) {
            for (int j = 0; j < i; j++) {
                c++;
            }
        }

        // D — Log-sum: inner doubles up to i, so runs ~log i times
        int d = 0;
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j < i; j *= 2) {
                d++;
            }
        }

        System.out.println(a + " " + b + " " + c + " " + d); // Output: 120 61 15 49
    }
}
```

| Case | Inner iterations summed over the outer loop | Series | Result | Naive "outer × inner" |
|:---:|:---|:---|:---:|:---|
| **A** | 0 + 1 + 2 + … + (n−1) = n(n−1)/2 | Arithmetic | **Θ(n²)** | n × n = Θ(n²) ✅ tight |
| **B** | n/1 + n/2 + … + n/n = n·Hₙ ≈ n ln n | Harmonic | **Θ(n log n)** | n × n = O(n²) ❌️ loose |
| **C** | 1 + 2 + 4 + … + n/2 < n | Geometric | **Θ(n)** | log n × n = O(n log n) ❌️ loose |
| **D** | log 1 + log 2 + … + log n = log(n!) | Log-sum | **Θ(n log n)** | n × log n = Θ(n log n) ✅ tight |

For n = 16 the counts are 120 (= 16·15/2), 61 (≈ 16·H₁₆ ≈ 54, plus ceiling rounding), 15 (= 1+2+4+8), and 49.

> 🔑 **Rule:** when the inner bound depends on the outer variable, **sum, don't multiply**. Multiplying the largest inner count by the outer count always gives a valid *upper* bound. But it is not tight for B and C. When an interviewer asks about C, they check whether you say O(n log n) instead of Θ(n).

> 💡 **Where these show up:** A is every "compare all pairs" / bubble / insertion sort loop. B is the Sieve of Eratosthenes shape (the real sieve only runs the inner loop for primes, giving Θ(n log log n)). C is the dynamic-array doubling argument in §7.1. D is the sorting lower bound in Q10.

---

<a id="411-math-toolkit--series-and-logs"></a>
### 4.11 Math Toolkit — Series and Logs 🔥

Almost every loop or recursion analysis reduces to one of these sums:

| Series | Closed form | Order | Where it shows up |
|:---|:---|:---:|:---|
| 1 + 2 + … + n | n(n+1)/2 | **Θ(n²)** | Triangular loops (§4.10 A), insertion/bubble sort |
| 1² + 2² + … + n² | n(n+1)(2n+1)/6 | **Θ(n³)** | Three levels of dependent loops |
| 1 + r + r² + … + rᵏ, **r > 1** | (rᵏ⁺¹ − 1)/(r − 1) | **Θ(rᵏ)** — last term dominates | Doubling loops (§4.10 C), dynamic array (§7.1), Tower of Hanoi (§5.7) |
| 1 + r + r² + …, **r < 1** | ≤ 1/(1 − r) | **Θ(1)** — first term dominates | Shrinking recursion trees (§5.3, §5.12) |
| 1 + 1/2 + 1/3 + … + 1/n | Hₙ ≈ ln n | **Θ(log n)** | Harmonic loops (§4.10 B), sieve, Quick Sort average case |
| log 1 + log 2 + … + log n | log(n!) | **Θ(n log n)** | §4.10 D, comparison-sort lower bound (Q10) |

**Log rules you'll need:**
- log(ab) = log a + log b  ·  log(nᵏ) = k·log n
- logₐ n = log_b n / log_b a — changing base is a constant factor, which is why "log n" never needs a base
- a^(log_b n) = n^(log_b a) — this is the leaf count of a recursion tree, and the n^(log_b a) term in the Master Theorem (§5.11)

---

<a id="412-summary-table-all-loop-patterns"></a>
### 4.12 Summary Table: All Loop Patterns 🔥🔥

| # | Loop Pattern | Update Rule | Iteration Series | Iterations | Time Complexity |
|:---:|:---|:---|:---|:---|:---|
| 1 | Linear increment | `i += c` | 0, c, 2c, 3c, ... | ⌈n/c⌉ | **Θ(n)** |
| 2 | Linear decrement | `i -= c` | n, n-c, n-2c, ... | ⌈n/c⌉ | **Θ(n)** |
| 3 | Multiplicative | `i *= c` | 1, c, c², c³, ... | log_c(n) | **Θ(log n)** |
| 4 | Division | `i /= c` | n, n/c, n/c², ... | log_c(n) | **Θ(log n)** |
| 5 | Power / Squaring | `i = i^c` | 2, 2^c, 2^(c²), ... | log_c(log n) | **Θ(log log n)** |
| 6 | Square root | `i++` while `i * i <= n` | 1, 2, 3, ..., √n | ⌊√n⌋ | **Θ(√n)** |

| Combination | Rule | Example |
|:---|:---|:---|
| **Sequential** | Add complexities | Θ(n) + Θ(log n) = Θ(n) |
| **Nested (independent)** | Multiply complexities | Θ(n) × Θ(log n) = Θ(n log n) |
| **Nested (dependent)** | Sum the inner count over the outer values | Σ i = Θ(n²) · Σ n/i = Θ(n log n) · Σ 2ᵏ = Θ(n) |
| **Different inputs** | Keep separate variables | Θ(n·m) nested · Θ(n + m) sequential |

<img src="img/loop_pattern_growth_comparison.png" alt="Loop Patterns — Iteration Count (n = 1024)" />

---

<a id="5-analysis-of-recursive-algorithms"></a>
## 5. Analysis of Recursive Algorithms 🔥🔥

---

<a id="51-writing-recurrence-relations"></a>
### 5.1 Writing Recurrence Relations 🔥🔥

To analyze a recursive algorithm, first write its time as a **recurrence relation**. This is an equation that gives T(n) in terms of smaller inputs.

**Steps:**
1. 🔍 Assume the function takes T(n) time for input of size n
2. ➕ Identify each recursive call and its argument — these become T(smaller_input) terms
3. 📐 Identify all non-recursive work — this becomes the additive term
4. 🧩 Write the base case

---

<a id="52-example-1-two-equal-halves"></a>
### 5.2 Example 1: Two Equal Halves 🔥

```java
public class Test {
    static void fun(int n) {
        if (n <= 0) return;        // Base case: Θ(1)
        System.out.println("GFG"); // Θ(1) work
        fun(n / 2);                // T(n/2)
        fun(n / 2);                // T(n/2)
    }

    public static void main(String[] args) {
        fun(16);
    }
}
```

**⚡ Time Complexity:** Θ(n)  
**💾 Auxiliary Space:** Θ(log n)

**Recurrence:**

```
T(n) = 2T(n/2) + Θ(1),    n > 0
T(0) = Θ(1)
```

<details>
<summary><b>💡 Insight: Why Θ(log n) auxiliary space and not Θ(n)?</b></summary>

Auxiliary space = **maximum call stack depth at any point in time** — not the total number of calls.

The recursion tree has Θ(n) nodes total (hence Θ(n) time), but the call stack only holds **one root-to-leaf path** at a time. When a subtree finishes, its stack frames are released before the sibling subtree begins.

**Stack at the deepest point for fun(16):**

```
fun(16)   ← frame 1
  fun(8)  ← frame 2
    fun(4)  ← frame 3
      fun(2)  ← frame 4
        fun(1)  ← frame 5
          fun(0)  ← base case, returns
```

Only **log₂(16) + 2 = 6 frames** on the stack at peak (counting the base-case `fun(0)` frame). Height of tree = log n → Θ(log n) auxiliary space.

After the first `fun(8)` subtree (fun(16)'s left child) completes entirely, its frames are released before the second `fun(8)` call starts — both subtrees reuse the same stack depth.

**Contrast with Example 3 — linear reduction `fun(n-1)`:**
The chain goes n → n-1 → n-2 → ... → 1 without branching, so stack depth = n → Θ(n) auxiliary space.

> **Rule:** Auxiliary space = height of the recursion tree (longest root-to-leaf path) × space per frame — when each frame uses O(1) space.  
> Halving recurrence → Θ(log n). Decrement-by-1 recurrence → Θ(n). (If a frame allocates memory — e.g. Merge Sort's merge buffer — add that too; see §6.1.)

---

</details>
<br/>

---

<a id="53-example-2-unequal-splits"></a>
### 5.3 Example 2: Unequal Splits ⚡

```java
public class Test {
    static void fun(int n) {
        if (n <= 0) return;
        for (int i = 0; i < n; i++) {
            System.out.print(""); // Θ(n) non-recursive work
        }
        fun(n / 2);  // T(n/2)
        fun(n / 3);  // T(n/3)
    }

    public static void main(String[] args) {
        fun(18);
    }
}
```

**⚡ Time Complexity:** Θ(n)  
**💾 Auxiliary Space:** Θ(log n)

**Recurrence:**

```
T(n) = T(n/2) + T(n/3) + Θ(n),    n > 0
T(0) = Θ(1)
```

<details>
<summary><b>💡 Insight: Why Θ(n) — solving the unequal split recurrence</b></summary>

Master Theorem does **not** apply here — subproblems are of unequal size (n/2 and n/3). Use the **geometric series method** instead.

**Work done at each level of the recursion tree:**

| Level | Nodes | Work per node | Total work |
|:---:|:---|:---|:---|
| 0 | 1 | n | n |
| 1 | 2 | n/2, n/3 | n/2 + n/3 = **5n/6** |
| 2 | 4 | n/4, n/6, n/6, n/9 | (5/6)² × n |
| k | — | — | **(5/6)^k × n** |

Each level's work is **5/6** of the previous level's work.

**Total across all levels** (geometric series, ratio r = 5/6 < 1):

```
Total = n × (1 + 5/6 + (5/6)² + ...) = n × 1/(1 − 5/6) = n × 6 = Θ(n)
```

Since r < 1, the series converges and the **root level dominates**. Total work = Θ(n).

> **Key insight:** Whenever the per-level work shrinks by a constant ratio < 1, the root dominates and total work = Θ(work at root) = Θ(n).  
> This is the same principle used in the "Upper Bounds for Unbalanced Recursion Trees" section (§5.12).

**Auxiliary Space = Θ(log n):** The deepest path follows the larger half (n/2), reaching depth log₂n.

---

</details>
<br/>

---

<a id="54-example-3-linear-reduction"></a>
### 5.4 Example 3: Linear Reduction 🔥

```java
public class Test {
    static void fun(int n) {
        if (n == 1) return;        // Base case: Θ(1)
        System.out.println("GFG"); // Θ(1) work
        fun(n - 1);                // T(n-1)
    }

    public static void main(String[] args) {
        fun(10);
    }
}
```

**⚡ Time Complexity:** Θ(n)  
**💾 Auxiliary Space:** Θ(n)

**Recurrence:**

```
T(n) = T(n-1) + Θ(1),    n > 1
T(1) = Θ(1)
```

---

<a id="55-recursion-tree-method"></a>
### 5.5 Recursion Tree Method 🔥🔥

The recursion tree method is a general-purpose technique for solving recurrence relations. Unlike the Master Theorem, it requires **no formula memorization** and works for a wide variety of recurrences.

**Steps:**
1. Write the **non-recursive part** as the root node value
2. Write each **recursive call** as a child node
3. Expand children recursively until a pattern emerges
4. 🔄 Sum the work done at each level
5. 📐 Count the number of levels (tree height)
6. Compute the total sum across all levels

§5.6–5.9 are worked examples. §5.10 collects the results. §5.11 (Master Theorem) is the shortcut, once you see *why* the level sums behave this way.

> 💡 **Shortcut for branching recursion — O(branches^depth × work per call).** When every call makes `b` recursive calls and the depth is `d`, there are at most b^d calls. Recursive Fibonacci: 2 branches, depth n → O(2ⁿ). Subsets: 2 choices per element, depth n, O(n) to copy each result → O(n·2ⁿ). Permutations: n·(n−1)·…·1 = n! leaves, O(n) to copy each → O(n·n!). This is an **upper bound** — when branches are uneven or pruned it isn't tight (recursive Fibonacci is really Θ(φⁿ) ≈ Θ(1.618ⁿ); see §6.2).

---

<a id="56-solved-example-1-tn--2tn2--cn--merge-sort"></a>
### 5.6 Solved Example 1: T(n) = 2T(n/2) + cn — Merge Sort 🔥🔥

**Recurrence:** T(n) = 2T(n/2) + cn, T(1) = c

**Recursion Tree:**

<img src="img/recursion_tree_merge_sort.png" alt="Recursion Tree — Merge Sort" />

```
Level 0:              cn                    → Work = cn
                    /    \
Level 1:        cn/2      cn/2              → Work = cn
                /  \      /  \
Level 2:    cn/4  cn/4  cn/4  cn/4          → Work = cn
              ...       ...
Level k:    c  c  c  c  c  c  ... c  c      → Work = cn
            |_______ n leaves _______|
```

**Level-by-Level Analysis:**

| Level | Nodes | Work per Node | Total Work |
|:---:|:---:|:---:|:---:|
| 0 | 1 | cn | cn |
| 1 | 2 | cn/2 | cn |
| 2 | 4 | cn/4 | cn |
| ... | ... | ... | cn |
| k | n | c | cn |

🔍 **Height:** The tree divides n by 2 at each level. Height = ⌊log₂ n⌋ + 1 = Θ(log n) levels.

**Total Work:** cn × Θ(log n) = **Θ(n log n)**

> 🔑 **Key Insight:** When every level does the **same** amount of work (cn at each level), the total is simply work-per-level × number-of-levels.

---

<a id="57-solved-example-2-tn--2tn-1--c--tower-of-hanoi"></a>
### 5.7 Solved Example 2: T(n) = 2T(n-1) + c — Tower of Hanoi 🔥

**Recurrence:** T(n) = 2T(n-1) + c, T(1) = c

**Recursion Tree:**

```
Level 0:            c                → Work = c
                  /   \
Level 1:        c       c           → Work = 2c
              /   \   /   \
Level 2:    c      c c      c       → Work = 4c
           ...    ...
Level k:   c c c c c c ... c c      → Work = 2^k × c
```

**Level-by-Level Analysis:**

| Level | Nodes | Work per Node | Total Work |
|:---:|:---:|:---:|:---:|
| 0 | 1 | c | c |
| 1 | 2 | c | 2c |
| 2 | 4 | c | 4c |
| ... | ... | ... | ... |
| n-1 | 2^(n-1) | c | 2^(n-1) × c |

**Height:** Each level reduces n by 1, so there are **n** levels.

**Total Work:** c + 2c + 4c + ... + 2^(n-1)c = c × (2^n - 1) = **Θ(2^n)**

This is a geometric series with ratio r = 2:

Sum = c × (2^n - 1) / (2 - 1) = c(2^n - 1) = **Θ(2^n)**

> ⚠️ **Warning:** Exponential time complexity means the algorithm becomes impractical very fast. For n = 30, this executes over **1 billion** operations.

---

<a id="58-solved-example-3-tn--tn2--c--binary-search"></a>
### 5.8 Solved Example 3: T(n) = T(n/2) + c — Binary Search 🔥

**Recurrence:** T(n) = T(n/2) + c, T(1) = c

**Recursion Tree:**

```
Level 0:    c        → Work = c
            |
Level 1:    c        → Work = c
            |
Level 2:    c        → Work = c
            |
           ...
Level k:    c        → Work = c
```

**Level-by-Level Analysis:**

| Level | Nodes | Work per Node | Total Work |
|:---:|:---:|:---:|:---:|
| 0 | 1 | c | c |
| 1 | 1 | c | c |
| ... | 1 | c | c |
| log n | 1 | c | c |

**Height:** Θ(log n) levels (dividing by 2 each time).

**Total Work:** c × Θ(log n) = **Θ(log n)**

---

<a id="59-solved-example-4-tn--2tn2--c"></a>
### 5.9 Solved Example 4: T(n) = 2T(n/2) + c ⚡

**Recurrence:** T(n) = 2T(n/2) + c, T(1) = c

**Recursion Tree:**

```
Level 0:         c                 → Work = c
               /   \
Level 1:     c       c            → Work = 2c
            / \     / \
Level 2:  c    c   c    c         → Work = 4c
         ...      ...
Level k: c c c c c c ... c c      → Work = 2^k × c
```

| Level | Nodes | Work per Node | Total Work |
|:---:|:---:|:---:|:---:|
| 0 | 1 | c | c |
| 1 | 2 | c | 2c |
| 2 | 4 | c | 4c |
| ... | ... | c | ... |
| log n | n | c | nc |

**Height:** Θ(log n) levels.

**Total Work:** Geometric series with ratio 2:

Sum = c(2^(log₂n + 1) - 1) / (2 - 1) = c(2n - 1) = **Θ(n)**

> 💡 **Tip:** Compare this with Example 1. Adding cn (linear work) at each node gives Θ(n log n). Adding just c (constant work) gives Θ(n). The non-recursive work determines whether the "internal" or "leaf" level dominates.

---

<a id="510-common-recurrence-solutions"></a>
### 5.10 Common Recurrence Solutions 🔥🔥

| Recurrence | Algorithm | Recursion Tree Shape | Total Work |
|:---|:---|:---|:---|
| T(n) = 2T(n/2) + cn | Merge Sort, Quick Sort (best/average) | Balanced, cn per level | **Θ(n log n)** |
| T(n) = 2T(n/2) + c | Tree traversal, Example 4 | Balanced, leaf-heavy | **Θ(n)** |
| T(n) = T(n/2) + c | Binary Search | Single chain | **Θ(log n)** |
| T(n) = T(n/2) + cn | Quickselect (balanced pivots) | Single chain, halving work | **Θ(n)** |
| T(n) = T(n-1) + c | Factorial, recursive linear search | Single chain | **Θ(n)** |
| T(n) = T(n-1) + cn | Quick Sort **worst case**, recursive selection/insertion sort | Single chain, work n, n−1, n−2, … | **Θ(n²)** |
| T(n) = 2T(n-1) + c | Tower of Hanoi | Full binary tree | **Θ(2ⁿ)** |
| T(n) = T(n-1) + T(n-2) + c | Naive recursive Fibonacci | Lopsided binary tree | **Θ(φⁿ) ≈ Θ(1.618ⁿ)** — O(2ⁿ) is the loose bound |
| T(n) = 2T(n/2) + cn log n | Divide & conquer with an n log n combine step | Balanced, cn·log(n/2ᵏ) at level k | **Θ(n log² n)** |

> 🔑 **The two you must not mix up:** T(n) = **T(n−1)** + cn is Θ(n²) — each call removes only one element, like Quick Sort with a bad pivot. T(n) = **2T(n/2)** + cn is Θ(n log n) — each call halves the problem. The combine work is the same; only the split changes the answer.

---

<a id="511-master-theorem"></a>
### 5.11 Master Theorem ⚡

> ⚡ **Good to Know** — a shortcut for divide-and-conquer recurrences.  
> - Product-company DSA rounds almost never say *"apply the Master Theorem"*. They ask *"what's the complexity of your recursive solution?"*  
> - **Answer with a recursion tree** ("log n levels, O(n) per level → O(n log n)"). Use the rule below to check your answer.  
> - **Know:** the root-vs-leaves rule, the *does-not-apply* list, and the subtractive rule.  
> - **Skip:** the formal cases in the collapsed block. They are for GATE-style written tests.

> 📺 **Video — Abdul Bari:** [2.4.1 Masters Theorem for Dividing Functions](https://www.youtube.com/watch?v=OynWkEj0S-s) (this section) → [Recurrence Relations Part 2](https://www.youtube.com/watch?v=RK814F8xHXs) (decreasing functions — this matches the subtractive rule at the end of this section). Bari uses a simpler form, `f(n) = Θ(nᵏ logᵖ n)`, and compares `log_b a` with `k`. The layout is different from the CLRS cases below, but the answers are the same.

The Master Theorem solves recurrences of the form:

```
T(n) = aT(n/b) + f(n)
```

Where:
- **a ≥ 1** — number of recursive subproblems
- **b > 1** — factor by which input size shrinks
- **f(n)** — non-recursive work done per call

**The rule — root vs leaves.** Compare f(n), the work at the root, with **n^(log_b a)**, the number of leaves in the recursion tree:

| Which is bigger? | Result | Why |
|:---|:---|:---|
| Leaves — n^(log_b a) grows faster | **Θ(n^(log_b a))** | The work grows level by level, so the last level wins |
| Equal | **Θ(n^(log_b a) · log n)** | Every level does the same work, so multiply by the log n levels |
| Root — f(n) grows faster | **Θ(f(n))** | The work shrinks level by level, so the root wins |

> 💡 **Example:** T(n) = 4T(n/2) + n. Leaves = n^(log₂4) = n². Root = n. The leaves are bigger, so T(n) = **Θ(n²)**.

<details>
<summary><b>💡 Insight: The formal cases, Extended Case 2 and more worked examples (skim only)</b></summary>

The CLRS form of the rule. "Bigger" must mean bigger by a **polynomial** factor nᵋ:

| Case | Condition | Result |
|:---|:---|:---|
| **Case 1** | f(n) = O(n^(log_b a − ε)) for some ε > 0 — f(n) grows **polynomially slower** | T(n) = **Θ(n^(log_b a))** |
| **Case 2** | f(n) = Θ(n^(log_b a)) — f(n) grows at **same rate** | T(n) = **Θ(n^(log_b a) · log n)** |
| **Case 3** | f(n) = Ω(n^(log_b a + ε)) for some ε > 0 — f(n) grows **polynomially faster**, **and** a·f(n/b) ≤ k·f(n) for some k < 1 (regularity) | T(n) = **Θ(f(n))** |

> 📝 **Regularity condition (Case 3):** it says the work really does shrink as you go down the tree. It holds automatically for every polynomial f(n) = nᵈ, so in interviews you only need to mention it, not prove it.

**Extended Case 2 (log factors):** if f(n) = Θ(n^(log_b a) · logᵏ n) for some k ≥ 0, then T(n) = **Θ(n^(log_b a) · logᵏ⁺¹ n)**. This is what handles f(n) = n log n when n^(log_b a) = n.

<img src="img/master_theorem_three_cases.png" alt="Master Theorem — Three Cases" />

**Worked examples** (the four common ones are in the §5.10 table):

| Recurrence | a | b | n^(log_b a) | f(n) | Case | Result |
|:---|:---:|:---:|:---:|:---:|:---:|:---|
| T(n) = 4T(n/2) + n | 4 | 2 | n² | n | 1 | **Θ(n²)** |
| T(n) = 4T(n/2) + n² | 4 | 2 | n² | n² | 2 | **Θ(n² log n)** |
| T(n) = 4T(n/2) + n³ | 4 | 2 | n² | n³ | 3 | **Θ(n³)** |
| T(n) = 3T(n/2) + n | 3 | 2 | n^(log₂3) ≈ n^1.585 | n | 1 | **Θ(n^1.585)** — Karatsuba multiplication |
| T(n) = 2T(n/2) + n log n | 2 | 2 | n | n log n | 2 (ext., k=1) | **Θ(n log² n)** |

---

</details>
<br/>

> ⚠️ **When Master Theorem does NOT apply:**  
> - **Subtractive recurrences** — T(n) = T(n−1) + n, T(n) = 2T(n−1) + c. These are not of the form aT(n/b); use the recursion tree or the rule below.  
> - **Unequal splits** — T(n) = T(n/2) + T(n/3) + cn (solve with a recursion tree / geometric series, §5.3).  
> - **f(n) falls in the gap between cases** — T(n) = 2T(n/2) + n/log n: f(n) is smaller than n, but not by a polynomial factor nᵋ. So Case 1 does not apply. (Recursion tree: level k does n/(log n − k) work → n·H_(log n) = Θ(n log log n).)  
> - **a < 1 or a not a constant** — e.g. T(n) = n·T(n/2).

**Rule for subtractive recurrences — T(n) = a·T(n − b) + Θ(nᵈ):**

| a | Result | Example |
|:---:|:---|:---|
| a = 1 | **Θ(nᵈ⁺¹)** | T(n) = T(n−1) + n → Θ(n²) · T(n) = T(n−1) + 1 → Θ(n) |
| a > 1 | **O(nᵈ · a^(n/b))** (upper bound) | T(n) = 2T(n−1) + 1 → Θ(2ⁿ) |

---

<a id="512-upper-bounds-for-unbalanced-recursion-trees"></a>
### 5.12 Upper Bounds for Unbalanced Recursion Trees ⚡

> ⚡ **Skim once** — advanced technique for tricky recurrences; low probability of direct interview question.

When recursive calls reduce the input at **different rates**, leaves appear at different depths and the tree is unbalanced. Summing each level exactly is messy, so we use an upper bound instead. When the work per level shrinks by a fixed ratio, this bound is also tight.

#### Example: T(n) = T(n/4) + T(n/2) + cn

**Recursion Tree (Unbalanced):**

```
Level 0:           cn                          → Work = cn
                 /      \
Level 1:     cn/4        cn/2                  → Work = 3cn/4
             /  \        /   \
Level 2:  cn/16  cn/8  cn/8   cn/4             → Work = 9cn/16
           ...   ...   ...    ...
```

The left subtree (n/4) runs out of input much faster than the right subtree (n/2):

```
                 n
              /     \
           n/4       n/2
          /   \     /    \
       n/16  n/8  n/8    n/4
        ...              ...
   leftmost path          rightmost path
   hits size 1 after      hits size 1 after
   log₄n levels           log₂n levels  ← deepest leaf
```

Levels below log₄n are only partially filled, so the "full level" work (3/4)ᵏ·cn over-counts them — which is exactly why this gives an upper bound.

**Analysis using GP upper bound:**

| Level | Total Work | As fraction of cn |
|:---:|:---|:---|
| 0 | cn | 1 |
| 1 | 3cn/4 | 3/4 |
| 2 | 9cn/16 | 9/16 = (3/4)² |
| k | cn × (3/4)^k | (3/4)^k |

This is a geometric progression with common ratio **r = 3/4 < 1**.

Since r < 1, we can upper-bound the sum using the **infinite GP formula**:

Sum ≤ cn / (1 - 3/4) = cn / (1/4) = 4cn = **O(n)**

And the root alone already costs cn, so T(n) = Ω(n) too. Upper and lower bounds match: **T(n) = Θ(n)** — the same conclusion §5.3 reached for T(n/2) + T(n/3) + Θ(n).

> 🔑 **Key Insight:** When the GP ratio r < 1, the series converges. The first term dominates, and the total work is proportional to the root's work — Θ(n) in this case. When r > 1 (e.g. Fibonacci's T(n−1) + T(n−2)), the same full-level bound is still valid but no longer tight — O(2ⁿ) versus the true Θ(φⁿ).

---

<a id="6-space-complexity-vs-auxiliary-space"></a>
## 6. Space Complexity vs Auxiliary Space 🔥

These two terms measure different aspects of memory usage:

| Aspect | Space Complexity | Auxiliary Space |
|:---|:---|:---|
| **Definition** | Total memory used (input + extra) | Only the **extra/temporary** memory used |
| **Includes input?** | ✅ Yes | ❌️ No |
| **More useful?** | Less — all array algorithms are Θ(n) | 🏆 Yes — differentiates algorithms |
| **Common usage** | Theoretical analysis | Practical algorithm comparison |

> 📝 **Note:** When comparing sorting algorithms, all of them have Θ(n) space complexity (they all need the input array). Auxiliary space is what distinguishes them — insertion sort uses Θ(1) extra space while merge sort uses Θ(n).

---

<a id="61-auxiliary-space-in-recursion"></a>
### 6.1 Auxiliary Space in Recursion 🔥🔥

If each frame of a recursive function uses O(1) space, the auxiliary space equals the **maximum height of the recursion tree**. That height is the deepest point of the call stack.

In general: **auxiliary space = max stack depth × space per frame + anything allocated on the heap**. Merge Sort shows why the simple rule is not enough. Its stack is only Θ(log n) deep, but its merge buffer makes it Θ(n).

```mermaid
flowchart TD
    A["fun(5)"] --> B["fun(4)"]
    B --> C["fun(3)"]
    C --> D["fun(2)"]
    D --> E["fun(1)"]
    E --> F["fun(0) → returns"]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff

    class A purple
    class B cyan
    class C green
    class D orange
    class E red
    class F red
```

At the deepest call, **all ancestors** remain in the call stack. The stack depth = height of the recursion tree = **maximum root-to-leaf path length**.

> 🔑 **Key Insight:** Auxiliary space for recursion = height of the recursion tree. Not the total number of nodes — only the maximum depth matters, because completed branches release their stack frames before new branches begin.

---

<a id="62-fibonacci-four-approaches-compared"></a>
### 6.2 Fibonacci: Four Approaches Compared 🔥🔥

#### Approach 1: Recursive Fibonacci

```java
public class Test {
    static int fib(int n) {
        if (n <= 1) return n;
        return fib(n - 1) + fib(n - 2);
    }

    public static void main(String[] args) {
        System.out.println(fib(10)); // Output: 55
    }
}
```

**⚡ Time Complexity:** O(2^n) — tight bound Θ(φⁿ) ≈ Θ(1.618ⁿ)  
**💾 Auxiliary Space:** Θ(n)

**Recursion Tree for fib(4):**

```
                    fib(4)
                   /      \
              fib(3)      fib(2)
             /     \      /    \
         fib(2)  fib(1) fib(1) fib(0)
         /    \
     fib(1)  fib(0)

9 calls in total · deepest path = 4 frames → Auxiliary Space = Θ(n)
```

The maximum call stack depth is n frames — the leftmost path fib(4) → fib(3) → fib(2) → fib(1) — so auxiliary space is **Θ(n)**. This is true even though the total number of calls is exponential.

> 📝 **Why Θ(φⁿ), not Θ(2ⁿ)?** The tree is lopsided — the right child is fib(n−2), not fib(n−1) — so it has far fewer than 2ⁿ nodes. The exact call count is 2·F(n+1) − 1 (9 for fib(4), not 2⁴ = 16), and F(n) grows like φⁿ with φ = (1+√5)/2 ≈ 1.618. Saying O(2ⁿ) in an interview is fine; knowing it's loose is the bonus point.

#### Approach 2: Memoization (Top-Down DP)

```java
import java.util.Arrays;

public class Test {
    static long[] memo;

    static long fib(int n) {
        if (n <= 1) {
            return n;
        }
        if (memo[n] != -1) {
            return memo[n];         // each state computed once
        }
        memo[n] = fib(n - 1) + fib(n - 2);
        return memo[n];
    }

    public static void main(String[] args) {
        int n = 10;
        memo = new long[n + 1];
        Arrays.fill(memo, -1);
        System.out.println(fib(n)); // Output: 55
    }
}
```

**⚡ Time Complexity:** Θ(n)  
**💾 Auxiliary Space:** Θ(n) — the memo array plus a Θ(n)-deep call stack

> 🔑 **Memoized recursion rule:** time = **(number of distinct states) × (work per state, excluding the recursive calls)**. Fibonacci has n states and O(1) work each → Θ(n). The same rule gives the complexity of every top-down DP in [19_Dynamic_Programming.md](19_Dynamic_Programming.md) — e.g. a grid DP over m×n cells with O(1) work per cell is Θ(m·n).

#### Approach 3: Dynamic Programming (Array)

```java
public class Test {
    static int fib(int n) {
        if (n <= 1) return n;
        int[] f = new int[n + 1];
        f[0] = 0;
        f[1] = 1;
        for (int i = 2; i <= n; i++) {
            f[i] = f[i - 1] + f[i - 2];
        }
        return f[n];
    }

    public static void main(String[] args) {
        System.out.println(fib(10)); // Output: 55
    }
}
```

**⚡ Time Complexity:** Θ(n)  
**💾 Auxiliary Space:** Θ(n)

**Dry-Run Table (n = 7):**

| Index i | f[i-2] | f[i-1] | f[i] = f[i-1] + f[i-2] |
|:---:|:---:|:---:|:---:|
| 0 | — | — | 0 |
| 1 | — | — | 1 |
| 2 | 0 | 1 | 1 |
| 3 | 1 | 1 | 2 |
| 4 | 1 | 2 | 3 |
| 5 | 2 | 3 | 5 |
| 6 | 3 | 5 | 8 |
| 7 | 5 | 8 | 13 |

#### Approach 4: Space-Optimized Iterative

```java
public class Test {
    static int fib(int n) {
        if (n <= 1) return n;
        int a = 0, b = 1, c;
        for (int i = 2; i <= n; i++) {
            c = a + b;
            a = b;
            b = c;
        }
        return b;
    }

    public static void main(String[] args) {
        System.out.println(fib(10)); // Output: 55
    }
}
```

**⚡ Time Complexity:** Θ(n)  
**💾 Auxiliary Space:** Θ(1)

**Dry-Run Table (n = 7):**

| Iteration (i) | a (prev-prev) | b (prev) | c = a + b | After: a | After: b |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Start | 0 | 1 | — | 0 | 1 |
| 2 | 0 | 1 | 1 | 1 | 1 |
| 3 | 1 | 1 | 2 | 1 | 2 |
| 4 | 1 | 2 | 3 | 2 | 3 |
| 5 | 2 | 3 | 5 | 3 | 5 |
| 6 | 3 | 5 | 8 | 5 | 8 |
| 7 | 5 | 8 | 13 | 8 | 13 |

> 💡 **Tip:** f[i] needs only f[i-1] and f[i-2]. So we replace the whole array with two variables. Auxiliary space drops from Θ(n) to Θ(1), and time stays Θ(n).

#### Fibonacci: All Approaches Comparison

| Approach | Time Complexity | Auxiliary Space | Space Complexity |
|:---|:---|:---|:---|
| Recursive | O(2^n) — tight Θ(φⁿ) | Θ(n) | Θ(n) |
| Memoization (top-down) | Θ(n) | Θ(n) memo + Θ(n) stack | Θ(n) |
| DP (Array, bottom-up) | Θ(n) | Θ(n) | Θ(n) |
| Space-Optimized Iterative | Θ(n) | **Θ(1)** | Θ(1) |

> ⚠️ **Overflow:** F(47) no longer fits in an `int` and F(93) overflows `long`. The `int` versions above are correct only up to n = 46.

---

<a id="63-sorting-algorithms-space-comparison"></a>
### 6.3 Sorting Algorithms: Space Comparison 🔥

| Algorithm | Time (Best) | Time (Average) | Time (Worst) | Auxiliary Space | Stable? |
|:---|:---|:---|:---|:---|:---:|
| Insertion Sort | Θ(n) — already sorted | Θ(n²) | Θ(n²) | **Θ(1)** | ✅ |
| Selection Sort | Θ(n²) | Θ(n²) | Θ(n²) | **Θ(1)** | ❌️ |
| Bubble Sort | Θ(n) — with early-exit flag | Θ(n²) | Θ(n²) | **Θ(1)** | ✅ |
| Heap Sort | Θ(n log n) | Θ(n log n) | Θ(n log n) | **Θ(1)** | ❌️ |
| Merge Sort | Θ(n log n) | Θ(n log n) | Θ(n log n) | **Θ(n)** | ✅ |
| Quick Sort | Θ(n log n) | Θ(n log n) | Θ(n²) | **Θ(log n)** avg · Θ(n) worst ¹ | ❌️ |
| Counting Sort (keys in 0..k) | Θ(n + k) | Θ(n + k) | Θ(n + k) | **Θ(n + k)** | ✅ |
| **Java** `Arrays.sort(Object[])` / `Collections.sort` — TimSort | Θ(n) — already sorted | Θ(n log n) | Θ(n log n) | **O(n)** (≤ n/2 temp) | ✅ |
| **Java** `Arrays.sort(int[])` — Dual-Pivot Quicksort | — | Θ(n log n) | Θ(n log n) on JDK 14+ ² | **O(log n)** stack — may allocate an O(n) buffer when it detects pre-sorted runs to merge | ❌️ (irrelevant for primitives) |

¹ Naive recursion can go n deep on a bad pivot. Recursing into the **smaller** partition first and looping on the larger caps the stack at O(log n) even in the worst case.  
² Since JDK 14 (JDK-8226297) Dual-Pivot Quicksort falls back to heap sort when recursion gets too deep, so its worst case is O(n log n). Older JDKs were O(n²) worst case in theory.

> 📝 **Counting Sort beats n log n** because it doesn't compare elements — the Ω(n log n) lower bound (Q10) applies only to comparison sorts. It pays for it in Θ(k) space and only works on small integer key ranges.

> 📝 **Note:** All sorting algorithms have Θ(n) **space complexity** because they need to store the input array. The differentiating factor is **auxiliary space** — the extra memory beyond the input. This is why auxiliary space is the preferred metric for comparing algorithms.

<details>
<summary><b>💡 Insight: Should I memorize this table?</b></summary>

Don't memorize row by row. Understand the **why** and the table reconstructs itself.

**Group by auxiliary space:**

| Group | Algorithms | Why |
|:---|:---|:---|
| **Θ(1)** | Insertion, Selection, Bubble, Heap Sort | All swap in-place — only a few variables needed |
| **Θ(log n)** | Quick Sort | No extra array, but recursion depth = log n with balanced partitions (n in the naive worst case) |
| **Θ(n)** | Merge Sort | Needs a temporary array to merge — unavoidable |

**Stability — 3 rules:**
- Selection Sort and Heap Sort are **not stable** — they make long-distance swaps that disturb relative order of equal elements
- Quick Sort is **not stable** — pivot swaps can reorder equal elements
- Everything else (Insertion, Bubble, Merge) is **stable**

**The 4 interview traps:**

| Question | Answer |
|:---|:---|
| "O(n log n) time with O(1) space?" | **Heap Sort** |
| "O(n log n) and stable?" | **Merge Sort** |
| "Quick Sort worst case time?" | **O(n²)** — on already-sorted input with bad pivot choice |
| "Best sort for nearly-sorted data?" | **Insertion Sort** — Θ(n + number of inversions); TimSort exploits the same property on a larger scale |

---

</details>
<br/>

---

<a id="7-amortized-analysis"></a>
## 7. Amortized Analysis 🔥

> 🔥 **Must Know** — asked for dynamic arrays and stack-based problems. It shows you think beyond the cost of one operation. **§7.3 is 🔥🔥** — it is how you prove a sliding-window or monotonic-stack solution is O(n).

Some operations are occasionally expensive but cheap on average. **Amortized analysis** gives the average cost per operation over a sequence of operations — not the worst case of a single operation.

> 📝 **Key distinction:** Average case analysis averages over random inputs. Amortized analysis averages over a sequence of operations on the **same data structure** — no probability involved.

---

<a id="71-classic-example-dynamic-array-arraylist"></a>
### 7.1 Classic Example: Dynamic Array (ArrayList) 🔥

A dynamic array doubles its capacity when full. Most `add()` calls are O(1), but every doubling is O(n).

**Sequence of 8 insertions (capacity starts at 1, doubles when full; cost = elements copied + 1 write):**

| Insert # | Size Before | Capacity Before | Resize? | Copies | Total Cost |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 0 | 1 | — | 0 | 1 |
| 2 | 1 | 1 | 1 → 2 | 1 | 2 |
| 3 | 2 | 2 | 2 → 4 | 2 | 3 |
| 4 | 3 | 4 | — | 0 | 1 |
| 5 | 4 | 4 | 4 → 8 | 4 | 5 |
| 6 | 5 | 8 | — | 0 | 1 |
| 7 | 6 | 8 | — | 0 | 1 |
| 8 | 7 | 8 | — | 0 | 1 |

8 insertions cost 15 in total: 8 writes + 7 copies (1 + 2 + 4). In general, the copies for n insertions are 1 + 2 + 4 + … (each term < n), a geometric series that sums to **< 2n = O(n)**. Total work < 3n.

**Amortized cost per insertion = O(n) / n = O(1)**

> 🔑 **Key Insight:** One resize is O(n), but it happens rarely — only when the size doubles. Spread over all inserts, the cost is O(1) each.

> ☕ **Java's `ArrayList` grows by 1.5×, not 2×.**  
> - The formula is `newCapacity = old + (old >> 1)`. The no-arg constructor starts with an empty array and allocates capacity 10 on the first `add`.  
> - The argument above works for **any constant growth factor > 1**. Only the ratio of the geometric series changes, so `add()` is still amortized O(1).  
> - Growing by a **constant amount** (+10 each time) would break it. The resizes then copy 10, 20, 30, … elements. That sums to Θ(n²), which is Θ(n) amortized per insert.  
> - If you know the final size, `new ArrayList<>(expectedSize)` skips the resizes.

> 📝 **Three ways to prove an amortized cost:**  
> - **Aggregate** method — sum the whole sequence and divide. This is what we did above.  
> - **Accounting** method — charge each insert 3 units: 1 for its own write, and 2 saved to pay for copying later.  
> - **Potential** method — the same idea, written as a function of the data structure's state.  
>
> Interviews only expect the aggregate argument.

---

<a id="72-classic-example-stack-with-multipop"></a>
### 7.2 Classic Example: Stack with Multipop ⚡

A stack supports three operations:
- `push(x)` — O(1)
- `pop()` — O(1)
- `multipop(k)` — pops min(k, stack size) elements — O(k) in the worst case

**Worst case per operation** = O(n). But what's the amortized cost?

> Each element can be **pushed at most once** and **popped at most once**. So total work across any sequence of n operations = O(n). Amortized cost per operation = **O(1)**.

---

<a id="73-amortized-nested-loops--sliding-window-and-monotonic-stack"></a>
### 7.3 Amortized Nested Loops — Sliding Window and Monotonic Stack 🔥🔥

> 🔥🔥 **Must Know** — this is where amortized analysis actually shows up in coding rounds. A `while` inside a `for` *looks* like O(n²); you have to be able to explain why it's O(n).

```java
public class Test {
    // Longest subarray with sum <= k (all elements positive)
    static int longestWithSumAtMostK(int[] arr, int k) {
        int left = 0;
        int sum = 0;
        int best = 0;
        for (int right = 0; right < arr.length; right++) {
            sum += arr[right];
            while (sum > k) {       // looks like a nested loop...
                sum -= arr[left];
                left++;             // ...but left only ever moves forward
            }
            best = Math.max(best, right - left + 1);
        }
        return best;
    }

    public static void main(String[] args) {
        int[] arr = {3, 1, 2, 1, 1, 4};
        System.out.println(longestWithSumAtMostK(arr, 5)); // Output: 4  ([1, 2, 1, 1])
    }
}
```

**⚡ Time Complexity:** Θ(n) — amortized O(1) per step of `right`  
**💾 Auxiliary Space:** Θ(1)

**Why it's O(n):** `left` starts at 0, never moves backward, and can't pass n. So over the **whole run**, the inner `while` runs at most n times in total — not n times per outer step. Outer loop n steps + inner loop ≤ n steps = Θ(n). One outer step can still cause a long inner run (here, `right = 5` removes three elements at once). That is the "sometimes expensive, cheap on average" shape.

The same argument covers:

| Technique | What moves only forward / happens at most once | Total |
|:---|:---|:---:|
| Sliding window / two pointers | Each pointer moves ≤ n times | Θ(n) |
| Monotonic stack (Next Greater Element, Daily Temperatures, Largest Rectangle in Histogram) | Each index pushed once, popped at most once | Θ(n) |
| Monotonic deque (Sliding Window Maximum) | Each index added once, removed at most once | Θ(n) |
| BFS / DFS | Each vertex enqueued once, each edge examined once (twice if undirected) | Θ(V + E) |

> 🔑 **How to spot it:** count how many times the inner pointer / stack / queue can move **in total over the whole run**, not per outer iteration. If that total is bounded by n, the whole algorithm is O(n) no matter how the loops are nested.

---

<a id="74-amortized-vs-worst-case--quick-reference"></a>
### 7.4 Amortized vs Worst Case — Quick Reference 🔥

| Data Structure / Operation | Worst Case (single op) | Amortized |
|:---|:---:|:---:|
| Dynamic array `add()` (`ArrayList`, `ArrayDeque`) | O(n) — resize | **O(1)** |
| `HashMap.put` (resizes ×2 at load factor 0.75) | O(n) — rehash | **O(1)** average |
| Stack `multipop(k)` | O(n) | **O(1)** |
| Sliding-window inner `while` / monotonic-stack pops | O(n) | **O(1)** |
| Binary counter increment | O(k) bits flipped for a k-bit counter | **O(1)** |
| Union-Find with path compression + union by rank | O(log n) | **O(α(n))** ≈ O(1) |

> 📝 **Binary counter:** bit 0 flips on every increment, bit 1 on every 2nd, bit i on every 2ⁱ-th. Over n increments the total flips are n·(1 + 1/2 + 1/4 + …) < 2n → O(1) amortized, even though incrementing 0111…1 flips every bit.

---

<a id="8-common-complexities-cheatsheet"></a>
## 8. Common Complexities Cheatsheet 🔥🔥

> 🔥 **Must Know** — memorize this table. Interviewers expect instant recall.

<a id="81-by-algorithm--data-structure"></a>
### 8.1 By Algorithm / Data Structure 🔥🔥

| Algorithm / Operation | Time Complexity | Notes |
|:---|:---|:---|
| **Binary Search** | O(log n) | Array must be sorted |
| **Linear Search** | O(n) | |
| **Bubble / Insertion / Selection Sort** | O(n²) | |
| **Merge Sort** | O(n log n) | Always; Θ(n) aux space |
| **Quick Sort** | O(n log n) avg, O(n²) worst | Worst on sorted input **when the pivot is the first/last element**; a random pivot makes it very unlikely |
| **Heap Sort** | O(n log n) | O(1) aux space |
| **Counting Sort** | O(n + k) | Keys in 0..k — not comparison-based |
| **Two Pointers / Sliding Window** | O(n) | Amortized — see §7.3 |
| **Tree traversal (any order)** | O(n) | O(h) stack — h = log n balanced, n skewed |
| **BFS / DFS** | O(V + E) | Graph with V vertices, E edges |
| **Topological Sort (Kahn / DFS)** | O(V + E) | |
| **Dijkstra (min-heap)** | O((V + E) log V) | Non-negative weights only |
| **Bellman-Ford** | O(V · E) | Handles negative weights |
| **Floyd-Warshall** | O(V³) | All-pairs shortest paths |
| **Kruskal / Prim (heap)** | O(E log E) / O(E log V) | Minimum spanning tree |
| **Union-Find (path compression + rank)** | O(α(n)) per op | Effectively O(1) |
| **Binary search on the answer** | O(log(range) × cost of check) | e.g. Koko Eating Bananas: O(n log max) |
| **Subsets (backtracking)** | O(n · 2ⁿ) | 2ⁿ subsets × O(n) to copy each |
| **Permutations (backtracking)** | O(n · n!) | n! permutations × O(n) to copy each |
| **Recursive Fibonacci** | O(2^n) — tight Θ(φⁿ) | Exponential — avoid |
| **DP Fibonacci** | O(n) | |
| **Building a Heap** | O(n) | Not O(n log n) — common trap |
| **Heapify (single element)** | O(log n) | |

<a id="82-by-data-structure-operation"></a>
### 8.2 By Data Structure Operation 🔥🔥

| Data Structure | Access | Search | Insert | Delete |
|:---|:---:|:---:|:---:|:---:|
| Array (fixed size) | O(1) | O(n) | O(n) ¹ | O(n) ¹ |
| Dynamic Array (`ArrayList`) | O(1) | O(n) | O(1) amortized at end · O(n) elsewhere | O(1) at end · O(n) elsewhere |
| Linked List | O(n) | O(n) | O(1) ² | O(1) ² |
| Stack / Queue | O(n) | O(n) | O(1) | O(1) |
| Hash Table | — | O(1) avg · O(n) worst ³ | O(1) avg | O(1) avg |
| BST (unbalanced) | O(h) | O(h) | O(h) | O(h) |
| BST (balanced — AVL, Red-Black, `TreeMap`) | O(log n) | O(log n) | O(log n) | O(log n) |
| Binary Heap | O(1) peek min/max | O(n) | O(log n) | O(log n) poll · O(n) any element |
| Trie | — | O(L) | O(L) | O(L) |

*L = length of key string · h = tree height (log n if balanced, up to n if keys arrive sorted)*

¹ Shifting the elements after the position.  
² **Only when you already hold the node** (or at the head/tail). Finding position i first is O(n) — so "insert at index i" is O(n) overall.  
³ All keys colliding into one bucket. Java 8+ `HashMap` converts a bucket to a red-black tree once it grows past 8 entries (table capacity ≥ 64), making the worst case **O(log n)** for `Comparable` keys.

<a id="83-java-collections--real-operation-costs"></a>
### 8.3 Java Collections — Real Operation Costs 🔥🔥

> 🔥🔥 **Must Know for Java interviews** — the most common way a "linear" solution is really O(n²) is an O(n) library call inside a loop. Say the cost of every call as you write it.

| Call | Cost | Trap / note |
|:---|:---:|:---|
| `ArrayList.get(i)` / `set(i, x)` | O(1) | |
| `ArrayList.add(x)` | O(1) amortized | Grows 1.5× (§7.1) |
| `ArrayList.add(i, x)` / `remove(i)` | O(n) | Shifts the tail — `list.remove(0)` in a loop is O(n²); use `ArrayDeque` |
| `ArrayList.contains` / `indexOf` / `remove(Object)` | O(n) | `list.contains` inside a loop is O(n²); use a `HashSet` |
| `LinkedList.get(i)` | O(n) | `for (i…) list.get(i)` over a `LinkedList` is O(n²) — iterate instead |
| `ArrayDeque` `offer`/`poll`/`push`/`pop`/`peek` (either end) | O(1) amortized | Preferred over `Stack` and `LinkedList` for stacks and queues |
| `HashMap` / `HashSet` `get` / `put` / `containsKey` | O(1) avg | Plus the cost of `hashCode` + `equals`: O(L) for a String key of length L |
| `TreeMap` / `TreeSet` `get` / `put` / `floorKey` / `ceilingKey` | O(log n) | |
| `PriorityQueue` `offer` / `poll` | O(log n) | `peek` is O(1) |
| `PriorityQueue` `contains` / `remove(Object)` | O(n) | Linear scan — a heap isn't searchable |
| `new PriorityQueue<>(collection)` | O(n) | Heapify (Q5). But `pq.addAll(collection)` inserts one by one → O(n log n) |
| `Collections.sort` / `List.sort` / `Arrays.sort(Object[])` | O(n log n) | TimSort — stable, O(n) on already-sorted input |
| `Arrays.sort(int[])` | O(n log n) | Dual-Pivot Quicksort (§6.3) |
| `String s += x` inside a loop | **O(n²) total** | Each `+=` copies the whole string; `StringBuilder.append` → O(n) total |
| `s.substring(i, j)` | O(j − i) | Copies the characters — **not** O(1) |
| `s.equals(t)` / `s.toCharArray()` / `s.indexOf(t)` | O(L) / O(L) / O(L·M) worst | |
| `s.hashCode()` | O(L) first call, O(1) after | The hash is cached inside the String |
| `size()` / `isEmpty()` / `s.length()` | O(1) | |

> 🔑 **Interview reflex:** "For each element I call `list.contains`, which is O(n), so the whole thing is O(n²) — switching the list to a `HashSet` makes it O(n) overall." Saying this *before* the interviewer asks makes a strong impression.

<a id="84-complexity-hierarchy-best--worst"></a>
### 8.4 Complexity Hierarchy (Best → Worst) 🔥

```
O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)
```

<a id="85-input-size--expected-complexity-guide"></a>
### 8.5 Input Size → Expected Complexity Guide 🔥🔥

**Simple rule:** budget about **10⁷–10⁸ simple operations per second** in Java. Put the largest n from the constraints into your complexity. For example, n = 10⁵ with an O(n²) solution is 10¹⁰ operations — that will TLE.

| Input Size (n) | Largest Feasible Complexity | Typical Algorithm |
|:---|:---|:---|
| n ≤ 10–11 | O(n!) · O(n·n!) | Permutations, brute-force all orderings |
| n ≤ 20 | O(2ⁿ · n) | Subsets, bitmask DP |
| n ≤ 25 | O(2ⁿ) | Subsets without the per-subset copy |
| n ≤ 500 | O(n³) | Floyd-Warshall, interval DP (matrix chain) |
| n ≤ 5,000 (10⁴ borderline) | O(n²) | 2-D DP (LCS, edit distance), all pairs |
| n ≤ 10⁶ | O(n log n) | Sorting, heap operations, binary search per element |
| n ≤ 10⁷ (10⁸ borderline) | O(n) | Single pass, two pointers, BFS/DFS |
| n > 10⁷ (up to 10¹⁸) | O(√n) · O(log n) · O(1) | Math, binary search on the answer, fast exponentiation |

> 🔑 **Key Insight:** In interviews, use this table to sanity-check your solution. If n = 10⁵ and your solution is O(n²), it will TLE — you need to optimize to O(n log n) or better.

> 💡 **Read the constraints as a hint.**  
> - n ≤ 20 almost always means an exponential / backtracking solution is *expected*.  
> - n ≤ 10⁵ means they want O(n log n) or better.  
> - Values up to 10⁹ with a small n usually mean "binary search on the answer" or "don't allocate an array of size max-value".

---

<a id="9-interview-qa"></a>
## 9. Interview Q&A 🔥🔥

> 🔥 **Must Know** — rapid-fire questions interviewers actually ask.

---

**Q1. What is the time complexity of this code? 🔥🔥**

```java
for (int i = 1; i < n; i *= 2) {
    for (int j = 0; j < n; j++) {
        System.out.println(i + j);
    }
}
```

**A:** Outer loop runs **O(log n)** times (i doubles). Inner loop runs **O(n)** times. Total = **O(n log n)**.

---

**Q2. What is the time complexity of this code? 🔥🔥**

```java
for (int i = 0; i < n; i++) {
    for (int j = i; j < n; j++) {
    }
}
```

**A:** Inner loop runs n, n-1, n-2, ..., 1 times. Total = n(n+1)/2 = **O(n²)**.

---

**Q3. What is the difference between O(n) and Θ(n)? 🔥**

**A:** O(g) is an **upper bound** on a function — it grows no faster than g. Θ(g) is a **tight bound** — it grows exactly like g, bounded above *and* below. Both describe a function; **which** function (best, average or worst case) is a separate choice. Example: binary search's worst case is O(n) and O(log n) (both true upper bounds), but only Θ(log n) is tight; its best case is Θ(1). So "O is the worst case, Θ is the average case" is wrong. You can give Θ of the worst case, or O of the best case. In interview speech, "Big O" is usually shorthand for the tight worst-case bound (see the 🤔 block in §3.7).

---

**Q4. What is the time and space complexity of recursive Fibonacci? 🔥🔥**

**A:** Time = **O(2^n)** — each call makes two more calls, so the calls form a binary tree of height n. The tight bound is **Θ(φⁿ) ≈ Θ(1.618ⁿ)**, because the right branch is fib(n−2), which makes the tree lopsided (exactly 2·F(n+1) − 1 calls). Space = **Θ(n)** — at its deepest, the call stack holds n frames (the leftmost path). This is true even though the total number of calls grows exponentially. Memoization brings time down to Θ(n) (§6.2).

---

**Q5. What is the time complexity of building a heap from an array? 🔥**

**A:** **O(n)** — not O(n log n), as many people think. Heapify is called on n/2 nodes, but most of them are near the leaves, where heapify costs O(1). About n/2^(h+1) nodes sit at height h, and each costs O(h). The sum Σ h·n/2^(h+1) is O(n). This is why the `new PriorityQueue<>(collection)` constructor in Java is O(n). Calling `pq.addAll(collection)` instead inserts one element at a time, which is O(n log n).

---

**Q6. What is amortized O(1) for ArrayList.add()? 🔥**

**A:** Each `add()` is O(1) most of the time. When the backing array is full, it grows and copies everything at cost O(n). The copy sizes form a geometric series. So over n inserts, the total copying is O(n). For doubling: 1 + 2 + 4 + … + n/2 < n. Amortized cost per insert = O(n)/n = **O(1)**. Java's `ArrayList` actually grows by **1.5×**, not 2×. Any constant factor > 1 gives the same result; growing by a *constant amount* would not (§7.1).

---

**Q7. What is the time complexity of T(n) = 4T(n/2) + n? ⚡**

**A:** Draw the recursion tree. Each call makes 4 calls on half the input. Level k has 4ᵏ nodes, and each does n/2ᵏ work, so level k does **2ᵏ·n** work. The work doubles at every level, so the last level (the leaves) wins. The tree has log₂n levels, so there are 4^(log₂n) = **n²** leaves. Answer: **Θ(n²)**. Check with the Master Theorem: the leaves n^(log₂4) = n² grow faster than f(n) = n, so the leaves win (§5.11).

---

**Q8. What is the auxiliary space of merge sort vs quick sort? 🔥**

**A:** Merge sort = **Θ(n)** — it needs a temporary array to merge. Quick sort = **Θ(log n)** on average — it uses only the recursion call stack. The stack height is log n for balanced partitions and n in the naive worst case. Recursing into the smaller partition first keeps it at O(log n) even in the worst case.

---

**Q9. Can Big O and Omega both apply to the same function? 💤**

**A:** Yes. If f(n) = 2n + 3, then f(n) = O(n) (upper bound), f(n) = Ω(n) (lower bound), and f(n) = Θ(n) (tight bound). Theta is true when both O and Omega hold for the same g(n).

---

**Q10. Why can't a comparison-based sort beat Ω(n log n)? ⚡**

**A:** Any comparison-based sorting algorithm must distinguish between n! possible orderings of n elements. A binary decision tree needs at least log₂(n!) ≈ n log n comparisons (by Stirling's approximation). So no comparison-based sort can do better than **Ω(n log n)** in the worst case.

---

**Q11. What is the time complexity of this code? 🔥**

```java
for (int i = 1; i <= n; i++) {
    for (int j = 0; j < n; j += i) {
        System.out.println(i + j);
    }
}
```

**A:** The inner loop runs n/i times, so the total is n/1 + n/2 + … + n/n = n·Hₙ ≈ n ln n = **Θ(n log n)** (harmonic series, §4.10 case B). Multiplying outer × inner (n × n) gives O(n²). That bound is true, but not tight.

---

**Q12. What is the time complexity of this code? 🔥**

```java
for (int i = 1; i < n; i *= 2) {
    for (int j = 0; j < i; j++) {
        System.out.println(j);
    }
}
```

**A:** **Θ(n)**, not Θ(n log n). The inner loop runs 1 + 2 + 4 + … + (the largest power of 2 below n) < 2n times. This is a geometric series, and its last term is the largest (§4.10 case C).

---

**Q13. A sliding-window solution has a `while` loop inside a `for` loop. Isn't that O(n²)? 🔥🔥**

**A:** No — it's **O(n)** as long as the window's left pointer only moves forward. Across the whole run, the inner `while` can advance `left` at most n times *in total*, so outer + inner work is ≤ 2n. This is amortized analysis (§7.3). The same argument covers monotonic stacks: each index is pushed once and popped at most once.

---

**Q14. What is the time complexity of building a string like this in Java? 🔥**

```java
String s = "";
for (int i = 0; i < n; i++) {
    s += "a";
}
```

**A:** **O(n²)**. Strings are immutable, so each `+=` creates a new string and copies all the existing characters: 1 + 2 + … + n = Θ(n²). Use a `StringBuilder` — `append` is amortized O(1), so the whole loop is O(n).

---

**Q15. You have two arrays of sizes n and m. What's the complexity of (a) comparing every pair, (b) sorting the first and binary-searching it for each element of the second? 🔥**

**A:** (a) **O(n·m)** — not O(n²); keep both variables. (b) Sorting costs O(n log n) and m binary searches cost O(m log n), so the total is **O((n + m) log n)**. If the interviewer says m ≪ n, that's the hint to sort the *smaller* array instead: O(m log m + n log m).

---

**Q16. What is the complexity of generating all subsets and all permutations of n elements? 🔥🔥**

**A:** Subsets: 2ⁿ of them, O(n) to copy each into the result → **O(n·2ⁿ)**. Permutations: n! of them, O(n) to copy each → **O(n·n!)**. The output is that large, so no algorithm can do better; the recursion-tree shortcut is branches^depth × work per leaf (§5.5).

---

**Q17. How do you find the time complexity of a memoized recursion? 🔥🔥**

**A:** **(number of distinct states) × (work per state, excluding the recursive calls)**. Unique Paths on an m×n grid has m·n states with O(1) work each → O(m·n). Word Break memoized over start index has n states, each trying O(n) end positions with an O(n) substring/lookup → O(n³). The recursion tree is irrelevant once every state is cached.

---

**Q18. Trial-division `isPrime(n)` is O(√n). Is that a polynomial-time algorithm? ⚡**

**A:** Only in the *value* n. Complexity is formally measured in the *input size* — the number of bits b = log₂ n — and √n = 2^(b/2), which is **exponential in b**. The same reasoning is why 0/1 Knapsack's O(n·W) DP is called **pseudo-polynomial**: W is a number, so O(W) is exponential in the bits needed to write it down. Mentioning this is a strong senior-level signal.

---

**Q19. Is an O(n) algorithm always faster than an O(n²) one? ⚡**

**A:** Only for large enough n. Big O hides constant factors and lower-order terms. So for small inputs, the "worse" algorithm often wins — 100n is slower than n² for every n < 100.

- Real libraries use this. Java's `Arrays.sort` and TimSort both switch to insertion sort for tiny subarrays (a few dozen elements). There, insertion sort's Θ(n²) with tiny constants beats the cost of recursion.
- Cache locality matters too. An array scan beats a linked-list walk, even though both are O(n).

---

**Q20. Is `HashMap.get` really O(1)? 🔥🔥**

**A:** **O(1) on average**, if a good hash function spreads the keys evenly. There are three exceptions:

1. The **worst case** is every key in one bucket. That is O(n) for a linked bucket. In Java 8+ it is O(log n) once the bucket becomes a tree (past 8 entries, `Comparable` keys).
2. Computing the key's hash and `equals` is not free — O(L) for a String key of length L.
3. `put` sometimes triggers a resize, which rehashes everything. So `put` is O(1) **amortized**.

---

<a id="10-trace-the-complexity--practice-set"></a>
## 10. Trace the Complexity — Practice Set 🔥🔥

> 🔥🔥 **Must Know** — interviews ask this as "what is the complexity of this code?". Try each one first. Then open the answer.

---

<a id="101-pointer-that-is-never-reset"></a>
### 10.1 Pointer That Is Never Reset 🔥🔥

```java
int j = 0;
for (int i = 0; i < n; i++) {
    while (j < n && arr[j] < arr[i]) {
        j++;
    }
}
```

<details>
<summary><b>🔍 Answer</b></summary>

**Θ(n)**, not Θ(n²).

- `j` is declared **outside** the outer loop, so it is never reset to 0.
- `j` only moves forward, and it stops at n. So the `while` body runs **at most n times over the whole run**.
- Total work = n (outer) + n (inner, in total) = Θ(n).

This is the same argument as §7.3. The trap is the position of `int j = 0`. Move it inside the `for`, and the code becomes Θ(n²).

---

</details>
<br/>

---

<a id="102-inner-bound-is-i-squared"></a>
### 10.2 Inner Bound Is i² 🔥

```java
int count = 0;
for (int i = 0; i < n; i++) {
    for (int j = 0; j < i * i; j++) {
        count++;
    }
}
```

<details>
<summary><b>🔍 Answer</b></summary>

**Θ(n³)**.

- The inner loop runs i² times. The bound depends on `i`, so **sum, don't multiply** (§4.10).
- Total = 0² + 1² + … + (n−1)² = (n−1)·n·(2n−1)/6 = Θ(n³) (§4.11).
- Check: for n = 10, `count` = 285 = 9·10·19/6.

Multiplying "n outer × n² inner" gives the same Θ(n³) here. But you must still show the sum — the interviewer wants the reason.

---

</details>
<br/>

---

<a id="103-outer-loop-halves-inner-runs-i-times"></a>
### 10.3 Outer Loop Halves, Inner Runs i Times 🔥🔥

```java
int count = 0;
for (int i = n; i > 0; i /= 2) {
    for (int j = 0; j < i; j++) {
        count++;
    }
}
```

<details>
<summary><b>🔍 Answer</b></summary>

**Θ(n)**, not Θ(n log n).

- The inner loop runs n, then n/2, then n/4, … times.
- Total = n + n/2 + n/4 + … < 2n. This is a geometric series with r = 1/2, so the **first** term wins.
- Check: for n = 16, `count` = 16 + 8 + 4 + 2 + 1 = 31.

This is case C of §4.10, written in reverse. "log n outer × n inner = n log n" is a true upper bound, but it is not tight.

---

</details>
<br/>

---

<a id="104-exponents-do-constants-still-drop"></a>
### 10.4 Exponents — Do Constants Still Drop? 🔥

Is **O(2ⁿ⁺¹) = O(2ⁿ)**? Is **O(2²ⁿ) = O(2ⁿ)**?

<details>
<summary><b>🔍 Answer</b></summary>

- **O(2ⁿ⁺¹) = O(2ⁿ) — yes.** 2ⁿ⁺¹ = 2 · 2ⁿ. The 2 is a constant factor, so it drops.
- **O(2²ⁿ) = O(2ⁿ) — no.** 2²ⁿ = (2²)ⁿ = 4ⁿ. And 4ⁿ / 2ⁿ = 2ⁿ, which grows without limit. So 4ⁿ grows much faster.

🔑 **Rule:** a constant **added** to the exponent is a constant factor, so it drops. A constant **multiplied** into the exponent changes the base, so it does not drop. Compare with logs: the base of a log does not matter (§4.4), but the base of an exponential does.

---

</details>
<br/>

---

<a id="105-recursive-power--one-call-or-two"></a>
### 10.5 Recursive Power — One Call or Two? 🔥🔥

```java
static long powTwoCalls(long x, int n) {
    if (n == 0) {
        return 1;
    }
    long result = powTwoCalls(x, n / 2) * powTwoCalls(x, n / 2);
    if (n % 2 == 1) {
        result *= x;
    }
    return result;
}

static long powOneCall(long x, int n) {
    if (n == 0) {
        return 1;
    }
    long half = powOneCall(x, n / 2);
    long result = half * half;
    if (n % 2 == 1) {
        result *= x;
    }
    return result;
}
```

<details>
<summary><b>🔍 Answer</b></summary>

| Version | Recurrence | Time | Auxiliary space |
|:---|:---|:---:|:---:|
| `powTwoCalls` | T(n) = 2T(n/2) + c | **Θ(n)** | Θ(log n) |
| `powOneCall` | T(n) = T(n/2) + c | **Θ(log n)** | Θ(log n) |

- Both functions return the same value. The only change: `powOneCall` saves `pow(x, n/2)` in a variable and uses it twice.
- Two calls → the recursion tree has about n nodes (§5.9). One call → a single chain of log n calls (§5.8).
- The stack depth is log n in both, so the space is the same.

This is the §5.8 vs §5.9 contrast in real code. It is also the core of fast exponentiation (LC 50 — Pow(x, n)).

---

</details>
<br/>

---

<a id="11-section-coverage-tracker"></a>