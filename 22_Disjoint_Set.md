# Disjoint Set (Union-Find)

> 🎯 **A forest-based data structure for managing non-overlapping sets** — supporting near-constant time union and find operations with union by rank and path compression optimizations, plus Kruskal's MST algorithm.

> ### 🎯 Interview Relevance Guide — Theory Sections
>
> #### 🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**1. Introduction to Disjoint Sets**](#1-introduction-to-disjoint-sets-) | Core concept — understand the problem motivation and when to use union-find |  
> | [**2. Find and Union Operations**](#2-find-and-union-operations-) | Fundamental operations you'll code in every union-find problem |  
> | [**3. Union by Rank Optimization**](#3-union-by-rank-optimization-) | Always expected in interviews — naive implementation is not acceptable |  
> | [**4. Path Compression Optimization**](#4-path-compression-optimization-) | One-line optimization that makes union-find amortized O(1) |
>
> #### ⭐ Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**5. Application — Kruskal's MST Algorithm**](#5-application--kruskals-minimum-spanning-tree-algorithm-) | Classic application — shows disjoint set in action for graph problems |
>
> 💡 **~100% of the theory is interview-relevant.** Disjoint Set is a focused topic — all sections matter. Your time is well spent on both theory and the **problem sections** that follow.

---

📑 **Table of Contents**

[Quick Reference — All Practice Problems](#22-quick-reference--all-practice-problems)

#### 📚 Theory
- [1. Introduction to Disjoint Sets 🔥🔥](#1-introduction-to-disjoint-sets-)
- [2. Find and Union Operations 🔥🔥](#2-find-and-union-operations-)
- [3. Union by Rank Optimization 🔥](#3-union-by-rank-optimization-)
- [4. Path Compression Optimization 🔥](#4-path-compression-optimization-)
- [5. Application — Kruskal's MST Algorithm ⚡](#5-application--kruskals-minimum-spanning-tree-algorithm-)

#### 🟢 Basic Union-Find
- [6. Number of Provinces 🔥🔥](#6-number-of-provinces-)
- [7. Find if Path Exists in Graph 🔥](#7-find-if-path-exists-in-graph-)
- [18. Detect Cycle in Undirected Graph (GFG) 🔥](#18-detect-cycle-in-undirected-graph-gfg-)

#### 🔵 Graph Connectivity
- [8. Redundant Connection 🔥🔥](#8-redundant-connection-)
- [9. Accounts Merge 🔥🔥](#9-accounts-merge-)
- [10. Number of Operations to Make Network Connected 🔥](#10-number-of-operations-to-make-network-connected-)
- [11. Graph Valid Tree 🔥](#11-graph-valid-tree-)
- [12. Satisfiability of Equality Equations 🔥](#12-satisfiability-of-equality-equations-)

#### 🟡 MST and Edge Problems
- [13. Min Cost to Connect All Points ⚡](#13-min-cost-to-connect-all-points-)
- [14. Smallest String With Swaps ⚡](#14-smallest-string-with-swaps-)
- [19. Kruskal's MST Algorithm (GFG) ⚡](#19-kruskals-mst-algorithm-gfg-)

#### 🔴 Advanced Union-Find Applications
- [15. Most Stones Removed with Same Row or Column ⚡](#15-most-stones-removed-with-same-row-or-column-)
- [16. Swim in Rising Water ⚡](#16-swim-in-rising-water-)
- [17. Largest Component Size by Common Factor 💤](#17-largest-component-size-by-common-factor-)
- [20. Number of Islands II (GFG / LC Premium) ⚡](#20-number-of-islands-ii-gfg--lc-premium-)

#### 🔗 B75 — Alternate DSU Approach
- [21. Longest Consecutive Sequence (DSU Approach) 🔥](#21-longest-consecutive-sequence-dsu-approach-)
- [22. Quick Reference — All Practice Problems](#22-quick-reference--all-practice-problems)

#### 📚 Reference

---

<a id="1-introduction-to-disjoint-sets-"></a>
## 1. Introduction to Disjoint Sets 🔥🔥

> 🔗 **Practice:** [LC 547 -- Number of Provinces](https://leetcode.com/problems/number-of-provinces/) (from [§6](#6-number-of-provinces-))

A **Disjoint Set** (also called **Union-Find**) data structure manages a universe of elements partitioned into multiple **non-overlapping** (disjoint) subsets. Each element belongs to exactly one subset.

```mermaid
graph TD
    A[Disjoint Set Data Structure] --> B[Find Operation]
    A --> C[Union Operation]
    B --> D[Identify which set an element belongs to]
    C --> E[Merge two sets into one]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff

    class A purple
    class B,C cyan
    class D,E green
```

### Problem Motivation — Social Network Friendship

Consider a social network of `n` people numbered `0` to `n-1`. Initially, nobody is friends with anyone. When two people become friends, they also become friends of each other's friends (transitive relation). The system must support two operations:

1. **`make_friends(x, y)`** — Make person `x` and person `y` friends (and transitively, friends of their friends)
2. **`are_friends(x, y)`** — Check whether person `x` and person `y` belong to the same friend group

### Example 1 — 4 People

**Input:** `n = 4`, operations: `make_friends(0,1)`, `make_friends(1,3)`

```
Initial state:        After make_friends(0,1):    After make_friends(1,3):
 {0} {1} {2} {3}       {0,1} {2} {3}               {0,1,3} {2}
```

| Query | Answer | Reason |
|:---|:---|:---|
| `are_friends(0, 2)` | No | `0` is in group `{0,1,3}`, `2` is in group `{2}` |
| `are_friends(0, 1)` | Yes | Both in group `{0,1,3}` |
| `are_friends(0, 3)` | Yes | Both in group `{0,1,3}` — even though never explicitly made friends |

> 🔑 **Key Point:** Friendship is transitive. `make_friends(0,1)` followed by `make_friends(1,3)` makes `0` and `3` friends automatically.

### Example 2 — 5 People

| Step | Operation | Groups After |
|:---|:---|:---|
| 1 | `make_friends(2, 3)` | `{2,3}`, `{0}`, `{1}`, `{4}` |
| 2 | `make_friends(0, 2)` | `{0,2,3}`, `{1}`, `{4}` |
| 3 | Query: `are_friends(0, 3)` → **Yes** | `0` and `3` in same group |
| 4 | Query: `are_friends(0, 4)` → **No** | `0` in `{0,2,3}`, `4` in `{4}` |
| 5 | `make_friends(3, 4)` | `{0,2,3,4}`, `{1}` |
| 6 | Query: `are_friends(0, 4)` → **Yes** | Both in `{0,2,3,4}` |

<img src="img/dsu_social_network.png" alt="DSU social network — friend groups after each make_friends, with are_friends queries" width="700">

### Forest Representation

🔗 Internally, a disjoint set is represented as a **forest of trees**. Each tree represents one set, and the **root** of each tree serves as the **representative** of that set.

```
Example: Universe = {0, 1, 2, 3, 4, 5, 6, 7}

Set 1: {0, 1, 2, 4}     Set 2: {3, 5}     Set 3: {6, 7}

       0 (rep)              3 (rep)           6 (rep)
      /|\                   |                 |
     1  2  4                5                 7

find(0) = 0              find(3) = 3        find(6) = 6
find(1) = 0              find(5) = 3        find(7) = 6
find(4) = 0
```

<img src="img/dsu_forest_representation.png" alt="DSU forest representation — parent pointers and root nodes" width="700">

> 📝 **Note:** The `find` operation returns the **representative** (root) of the set. All elements in the same set return the same representative.

### Core Operations

| Operation | Purpose | For This Problem |
|:---|:---|:---|
| **`find(x)`** | Returns the representative of the set containing `x` | Used inside `are_friends` |
| **`union(x, y)`** | Merges the sets containing `x` and `y` into one set | Same as `make_friends` |

### Comparison of Approaches

| Approach | `make_friends` Time | `are_friends` Time | Space |
|:---|:---|:---|:---|
| **Adjacency List** | O(n) — must merge lists | O(n) — traverse list | O(n + E) |
| **Adjacency Matrix** | O(n) — update rows | O(1) — direct lookup | O(n²) |
| **Disjoint Set (naive)** | O(n) worst case | O(n) worst case | O(n) |
| **Disjoint Set (optimized)** | **O(1) amortized** | **O(1) amortized** | O(n) |

> 💡 **Tip:** With both **union by rank** and **path compression** optimizations, the amortized time per operation becomes O(α(n)) where α is the inverse Ackermann function — practically O(1) for all reasonable input sizes.

### Applications of Disjoint Sets

- 🌐 **Network connectivity** — Determine if two nodes are connected
- 🔄 **Kruskal's Minimum Spanning Tree** — Detect cycles when adding edges
- 🏗️ **Image processing** — Connected component labeling
- 🔗 **Equivalence classes** — Group equivalent elements together

### When to Use Disjoint Sets

```mermaid
flowchart TD
    A[Problem involves grouping elements?] -->|Yes| B[Groups are non-overlapping?]
    A -->|No| F[Use other data structure]
    B -->|Yes| C[Need to merge groups dynamically?]
    B -->|No| F
    C -->|Yes| D[Need to query which group?]
    C -->|No| F
    D -->|Yes| E["Use Disjoint Set 🎯"]
    D -->|No| F

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff

    class A purple
    class B cyan
    class C orange
    class D green
    class E green
    class F red
```

### DSU Interview Pattern Recognition

> 🎯 **Spot the DSU signal in 3 seconds:**
>
> | Signal phrase in problem | DSU approach |  
> |:---|:---|  
> | "Connected components", "groups", "provinces", "islands" | Classic DSU — count distinct roots |  
> | "Cycle detection" in undirected graph | Union edges; if union fails → cycle found |  
> | "Merge accounts", "equivalence classes", "same person" | Map entities → indices, union shared keys |  
> | "Minimum cost to connect all", "minimum spanning tree" | Kruskal's = sort edges + DSU cycle check |  
> | "After each addition, how many islands?" | Online/streaming DSU — BFS/DFS won't work |  
> | "Swap characters at connected positions, get smallest" | Union swap pairs; sort within each component |
>
> ❌️ **Do NOT use DSU if:** the graph is directed, you need shortest paths (use Dijkstra/BFS), or groups can split (DSU only merges — never separates).

---

<a id="2-find-and-union-operations-"></a>
## 2. Find and Union Operations 🔥🔥

> 🔗 **Practice:** [LC 547 -- Number of Provinces](https://leetcode.com/problems/number-of-provinces/) (from [§6](#6-number-of-provinces-))

### Parent Array Representation

The disjoint set is implemented using a **parent array** of size `n`. The data structure is a **forest** (collection of trees) where:

- Each node stores a reference to its **parent**
- The **root** of each tree is the **representative** of that set
- A root node is identified by: `parent[x] == x`

```
Initial state (5 elements):         parent[] = {0, 1, 2, 3, 4}

  0    1    2    3    4              Each element is its own parent
  ↑    ↑    ↑    ↑    ↑              (5 individual single-node trees)
 self self self self self
```

### Find Operation

1. Check if `parent[x] == x` (root condition)
2. If yes, return `x` — this is the representative
3. If no, recursively call `find(parent[x])`

### Union Operation

1. Find the representative of `x` → `r1`
2. Find the representative of `y` → `r2`
3. If `r1 == r2`, already in same set — return
4. Make `parent[r2] = r1`

### Detailed Dry-Run — 5 Elements

**Step 1: `union(0, 2)`** — `find(0)=0`, `find(2)=2`, set `parent[2]=0`

```
parent[] = {0, 1, 0, 3, 4}       Trees:  0    1    3    4
                                          |
                                          2
```

**Step 2: `union(2, 4)`** — `find(2)=0`, `find(4)=4`, set `parent[4]=0`

```
parent[] = {0, 1, 0, 3, 0}       Trees:  0       1    3
                                         / \
                                        2   4
```

**Step 3: `union(1, 3)`** — `find(1)=1`, `find(3)=3`, set `parent[3]=1`

```
parent[] = {0, 1, 0, 1, 0}       Trees:    0       1
                                           / \      |
                                          2   4     3
```

### Worst Case — Chain Formation

⚠️ The naive implementation can produce a **chain** through specific union sequences:

| Step | Operation | Parent Array | Tree Shape |
|:---|:---|:---|:---|
| 1 | `union(2, 3)` | `{0, 1, 2, 2}` | `2→3` |
| 2 | `union(1, 2)` | `{0, 1, 1, 2}` | `1→2→3` |
| 3 | `union(0, 1)` | `{0, 0, 1, 2}` | `0→1→2→3` chain! |

```
After all unions:     0 → 1 → 2 → 3    (chain — find(3) takes O(n))
```

<img src="img/dsu_chain_problem.png" alt="DSU chain problem — naive union creating O(n) depth chains" width="700">

> ⚠️ **Warning:** In this chain, `find(3)` traverses all 4 nodes. For `n` elements, worst case is O(n).

### Complete Java Implementation

```java
public class Test {
    static int[] parent;

    static void initialize(int n) {
        parent = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
    }

    static int find(int x) {
        if (parent[x] == x) return x;
        return find(parent[x]);
    }

    static void union(int x, int y) {
        int xRep = find(x);
        int yRep = find(y);
        if (xRep == yRep) return;
        parent[yRep] = xRep;
    }

    public static void main(String[] args) {
        initialize(5);
        union(0, 2);
        union(2, 4);
        union(1, 3);
        System.out.println(find(0) == find(4)); // true
        System.out.println(find(0) == find(1)); // false
    }
}
```

**⚡ Time Complexity:** O(n) worst case for both `find` and `union`  
**💾 Auxiliary Space:** O(n) for the `parent` array

---

<a id="3-union-by-rank-optimization-"></a>
## 3. Union by Rank Optimization 🔥

> 🔗 **Practice:** [LC 684 -- Redundant Connection](https://leetcode.com/problems/redundant-connection/) (from [§8](#8-redundant-connection-))

### Problem with Naive Union

Naive `union` blindly attaches one tree under the other → chain formation → O(n) worst case.

### Solution — Always Attach Shorter Tree Under Taller Tree

**Rank** = height of the tree, maintained in a `rank[]` array initialized to `0`.

### Three Cases in Union by Rank

| Case | Condition | Action | Rank Change |
|:---|:---|:---|:---|
| 1 | `rank[r1] < rank[r2]` | `parent[r1] = r2` | No change |
| 2 | `rank[r1] > rank[r2]` | `parent[r2] = r1` | No change |
| 3 | `rank[r1] == rank[r2]` | `parent[r2] = r1`, `rank[r1]++` | Rank increases 🔺 |

<img src="img/dsu_union_rank_cases.png" alt="DSU union rank cases — equal rank, lower rank, higher rank" width="700">

> 🔑 **Key Point:** Rank increases **only** when two trees of equal height are merged.

### Dry-Run — Chain Sequence (Extended to 5 Elements), Now Balanced

**Operations:** `union(3,4)`, `union(2,3)`, `union(1,2)`, `union(0,1)` on 5 elements

This is the chain sequence from §2 with one more step, `union(3,4)`, at the front. With naive union it builds the chain `0→1→2→3→4`.

| Step | Operation | `find` Results | Ranks | Action | Result |
|:---|:---|:---|:---|:---|:---|
| 1 | `union(3,4)` | r1=3, r2=4 | Equal (0,0) | parent[4]=3, rank[3]++ | rank[3]=1 |
| 2 | `union(2,3)` | r1=2, r2=3 | 0 < 1 | parent[2]=3 | No rank change |
| 3 | `union(1,2)` | r1=1, r2=3 | 0 < 1 | parent[1]=3 | No rank change |
| 4 | `union(0,1)` | r1=0, r2=3 | 0 < 1 | parent[0]=3 | No rank change |

### Before/After Comparison

```
NAIVE UNION:                UNION BY RANK:

      0                            3
      |                        / | \ \
      1                       0  1  2  4
      |
      2                    Height = 1
      |                    find(any) = at most 1 step
      3
      |
      4

Height = 4
```

<img src="img/dsu_union_by_rank.png" alt="DSU union by rank — attaching smaller tree under larger" width="700">

> 💡 **Tip:** The chain of height 4 becomes a flat tree of height 1 — from O(n) to O(log n) per operation.

### Complete Java Implementation

```java
public class Test {
    static int[] parent, rank;

    static void initialize(int n) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) { parent[i] = i; rank[i] = 0; }
    }

    static int find(int x) {
        if (parent[x] == x) return x;
        return find(parent[x]);
    }

    static void union(int x, int y) {
        int xRep = find(x), yRep = find(y);
        if (xRep == yRep) return;
        if (rank[xRep] < rank[yRep]) parent[xRep] = yRep;
        else if (rank[xRep] > rank[yRep]) parent[yRep] = xRep;
        else { parent[yRep] = xRep; rank[xRep]++; }
    }

    public static void main(String[] args) {
        initialize(5);
        union(3, 4); union(2, 3); union(1, 2); union(0, 1);
        for (int i = 0; i < 5; i++)
            System.out.println("find(" + i + ") = " + find(i)); // all return 3
    }
}
```

**⚡ Time Complexity:** O(log n) per `find` or `union` operation  
**💾 Auxiliary Space:** O(n) for `parent` and `rank` arrays

---

<a id="4-path-compression-optimization-"></a>
## 4. Path Compression Optimization 🔥

> 🔗 **Practice:** [LC 684 -- Redundant Connection](https://leetcode.com/problems/redundant-connection/) (from [§8](#8-redundant-connection-))

Path compression modifies the **find** operation to make every node on the traversal path a direct child of the root. This flattens the tree during queries.

### Implementation — One-Line Change

```
find(x):
    if x == parent[x]: return x
    parent[x] = find(parent[x])   // path compression — assign return value back!
    return parent[x]
```

> 🔑 **Key Point:** The only change is `parent[x] = find(parent[x])` instead of `return find(parent[x])`. The recursive return value is assigned back to `parent[x]` before returning.

### Example: find(7) on Path 7 → 3 → 1 → 0

**Before path compression:**

```
        0
        |
        1
        |
        3
       / \
      6   7
```

**After `find(7)`:**

```
      0
    / | \
   1  3   7
      |
      6
```

All nodes on the path (7, 3, 1) become direct children of root `0`.

<img src="img/dsu_path_compression.png" alt="DSU path compression — flattening chain to root in find()" width="700">

> 📝 **Note:** Path compression flattens **all** intermediate nodes — not just the queried node.

### Combined Complexity — Union by Rank + Path Compression

| Implementation | Time for `m` operations on `n` elements | Per-Operation |
|:---|:---|:---|
| **Naive** | O(m * n) | O(n) |
| **Union by Rank only** | O(m * log n) | O(log n) |
| **Union by Rank + Path Compression** | O(m * α(n)) | **O(1) amortized** |

<img src="img/dsu_performance_ladder.png" alt="DSU performance — find() steps for n = 1,000,000: naive vs union by rank vs rank + path compression" width="700">

> 🔑 **Key Point:** α(n) is the **inverse Ackermann function** — it is ≤ 4 for all practically representable values. Each operation is effectively **amortized O(1)**.

> ⚠️ **Warning:** This is **amortized** analysis. Individual operations may occasionally be costly, but averaged over `m` operations, each takes constant time.

<details>
<summary><b>🤔 Doubt: What exactly is α(n) — the inverse Ackermann function?</b></summary>

The **Ackermann function** A(m, n) grows astronomically fast — faster than exponential, factorial, or any tower of exponents. Its inverse α(n) answers: "For what value of m does A(m, m) first exceed n?"

| n (input size) | α(n) |
|:---|:---:|
| Up to 3 | 1 |
| Up to 7 | 2 |
| Up to 2047 | 3 |
| Up to 2^(2^(2^65536)) | 4 |

For all practical input sizes (including n = 10^18), **α(n) ≤ 4**. This is why we say operations are effectively O(1) — not constant in theory, but constant for every realistic input you'll ever encounter.

**Interview answer:** "Union-Find with both optimizations runs in O(α(n)) per operation — practically constant time for all input sizes."

---

</details>
<br/>

### Complete Java Implementation

```java
public class Test {
    static int[] parent, rank;

    static void initialize(int n) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) { parent[i] = i; rank[i] = 0; }
    }

    static int find(int x) {
        if (x == parent[x]) return x;
        parent[x] = find(parent[x]); // path compression
        return parent[x];
    }

    static void union(int x, int y) {
        int xRoot = find(x), yRoot = find(y);
        if (xRoot == yRoot) return;
        if (rank[xRoot] < rank[yRoot]) parent[xRoot] = yRoot;
        else if (rank[xRoot] > rank[yRoot]) parent[yRoot] = xRoot;
        else { parent[yRoot] = xRoot; rank[xRoot]++; }
    }

    public static void main(String[] args) {
        initialize(8);
        union(1, 0); union(3, 1); union(6, 3); union(7, 3);

        System.out.println("Rep of 7: " + find(7)); // 0
        // After find(7), nodes 7, 3, 1 are all direct children of 0

        System.out.println("Rep of 6: " + find(6)); // 0
    }
}
```

**⚡ Time Complexity:** O(m * α(n)) for `m` operations — amortized O(1) per operation  
**💾 Auxiliary Space:** O(n) for `parent` and `rank` arrays

---

<a id="5-application--kruskals-minimum-spanning-tree-algorithm-"></a>
## 5. Application — Kruskal's Minimum Spanning Tree Algorithm ⚡

> 🔗 **Practice:** [GFG -- Minimum Spanning Tree (Kruskal's)](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1) (from [§19](#19-kruskals-mst-algorithm-gfg-))

Kruskal's algorithm uses Disjoint Set to efficiently build a **Minimum Spanning Tree (MST)** of a weighted, undirected, connected graph.

### What is a Spanning Tree?

A **spanning tree** of a graph with `V` vertices:
- Connects **all** vertices
- Contains **no cycles**
- Has exactly **V - 1** edges

### What is MST?

The spanning tree with the **minimum total edge weight** among all possible spanning trees.

> 📝 **Note:** MST is defined on **weighted**, **undirected**, **connected** graphs.

### Kruskal's Algorithm — Greedy Approach

1. **Sort** all edges by weight (ascending)
2. **Initialize** disjoint set for all vertices
3. For each edge `(u, v, w)` in sorted order:
   - If `find(u) != find(v)` → add edge to MST, `union(u, v)`, `result += w`
   - If `find(u) == find(v)` → skip (would create cycle)
4. Stop when `V - 1` edges added

> 🔑 **Key Point:** **Cycle detection** = checking if two vertices share the same representative. Disjoint Set makes this near-constant time.

```mermaid
flowchart TD
    A[Sort all edges by weight] --> B[Pick next minimum edge u,v]
    B --> C{"find(u) == find(v)?"}
    C -->|Yes — Same set| D[Skip — would cause cycle]
    C -->|No — Different sets| E["Add to MST<br/>union(u, v)<br/>result += weight"]
    D --> F{MST has V-1 edges?}
    E --> F
    F -->|No| B
    F -->|Yes| G[Return result]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff

    class A purple
    class B cyan
    class C orange
    class D red
    class E green
    class F cyan
    class G green
```

### Detailed Dry-Run: 5-Vertex Graph

**Edges sorted:** `1-3(3)`, `2-3(4)`, `1-2(5)`, `0-2(8)`, `3-4(10)`, `2-4(12)`, `0-1(15)`

| Step | Edge | Weight | find(u) | find(v) | Same? | Action | Result | MST Size |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| 1 | 1→3 | 3 | 1 | 3 | No | Add + Union | 3 | 1 |
| 2 | 2→3 | 4 | 2 | 1 | No | Add + Union | 7 | 2 |
| 3 | 1→2 | 5 | 1 | 1 | **Yes** | Skip (cycle) | 7 | 2 |
| 4 | 0→2 | 8 | 0 | 1 | No | Add + Union | 15 | 3 |
| 5 | 3→4 | 10 | 1 | 4 | No | Add + Union | 25 | 4 ✅ |

**MST weight: 25** (edges: 1→3, 2→3, 0→2, 3→4)

<img src="img/dsu_kruskal_mst.png" alt="Kruskal's MST on the 5-vertex graph — edge-by-edge DSU trace, MST weight 25" width="700">

### Complete Java Implementation

**Algorithm:**
1. Sort all edges by weight in ascending order
2. Initialize Union-Find with each vertex as its own component
3. Process edges greedily: for each edge, if its endpoints are in different components, add it to the MST and union them; otherwise skip (it would form a cycle)
4. Stop when `V-1` edges are added — the MST is complete

```java
import java.util.Arrays;

public class Test {
    static int[] parent, rank;

    static int find(int x) {
        if (x == parent[x]) return x;
        parent[x] = find(parent[x]);
        return parent[x];
    }

    static void union(int x, int y) {
        int xR = find(x), yR = find(y);
        if (xR == yR) return;
        if (rank[xR] < rank[yR]) parent[xR] = yR;
        else if (rank[xR] > rank[yR]) parent[yR] = xR;
        else { parent[yR] = xR; rank[xR]++; }
    }

    static int kruskal(int[][] edges, int V) {
        Arrays.sort(edges, (a, b) -> a[2] - b[2]); // sort by weight
        parent = new int[V];
        rank = new int[V];
        for (int i = 0; i < V; i++) { parent[i] = i; rank[i] = 0; }

        int result = 0, count = 0;
        for (int[] edge : edges) {
            if (count == V - 1) break;
            int srcRoot = find(edge[0]);
            int dstRoot = find(edge[1]);
            if (srcRoot != dstRoot) {
                result += edge[2];
                union(srcRoot, dstRoot);
                count++;
            }
        }
        return result;
    }

    public static void main(String[] args) {
        int V = 5;
        int[][] edges = {
            {0, 2, 8}, {0, 1, 15}, {1, 2, 5},
            {1, 3, 3}, {2, 3, 4}, {2, 4, 12}, {3, 4, 10}
        };
        System.out.println("MST weight: " + kruskal(edges, V)); // 25
    }
}
```

**⚡ Time Complexity:** O(E log E) — dominated by sorting; equivalent to O(E log V) for connected graphs  
**💾 Auxiliary Space:** O(V) for `parent` and `rank` arrays

### Time Complexity Breakdown

| Step | Operation | Time |
|:---|:---|:---|
| Sorting edges | `Arrays.sort()` | O(E log E) |
| Initializing sets | Loop over V vertices | O(V) |
| Processing edges | At most E edges, each with O(α(V)) find/union | O(E * α(V)) |
| **Total** | **Dominated by sorting** | **O(E log E)** |

> 🔑 **Key Point:** For connected graphs, `E ≥ V-1` and `E ≤ V²`, so `log E ≈ log V`. Therefore **O(E log E) = O(E log V)**.

---

<a id="6-number-of-provinces-"></a>
## 6. Number of Provinces 🔥🔥

**Problem:** [LeetCode 547 -- Number of Provinces](https://leetcode.com/problems/number-of-provinces/) . **Related:** [Number of Connected Components (LC 323)](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/)

**Problem Statement:** There are `n` cities. Some of them are connected directly, some are not. If city `a` is connected directly with city `b`, and city `b` is connected directly with city `c`, then city `a` is connected indirectly with city `c`. A province is a group of directly or indirectly connected cities. Given an `n x n` adjacency matrix `isConnected`, return *the total number of provinces*.

**Examples:**
- **Input:** `isConnected = [[1,1,0],[1,1,0],[0,0,1]]`
  **Output:** `2`
- **Input:** `isConnected = [[1,0,0],[0,1,0],[0,0,1]]`
  **Output:** `3`

> **Key Insight:** Each province is a connected component. Use Union-Find: iterate all edges in the adjacency matrix, union connected cities, then count distinct roots. The number of unique parents = number of provinces.

**Algorithm:**
1. Initialize Union-Find with `n` cities, each in its own component
2. Iterate the upper triangle of the adjacency matrix; for each connection `isConnected[i][j] == 1`, union cities `i` and `j`
3. Count distinct roots by calling `find(i)` for all cities and counting unique values — this is the number of provinces

```java
public class Test {
    static int[] parent, rank;

    public static int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]); // path compression
        return parent[x];
    }

    public static boolean union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return false;
        if (rank[rootA] < rank[rootB]) { int t = rootA; rootA = rootB; rootB = t; }
        parent[rootB] = rootA;
        if (rank[rootA] == rank[rootB]) rank[rootA]++;
        return true;
    }

    public static int findCircleNum(int[][] isConnected) {
        int n = isConnected.length;
        parent = new int[n];
        rank = new int[n];
        int provinces = n; // start with each city as its own province
        for (int i = 0; i < n; i++) parent[i] = i;

        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (isConnected[i][j] == 1) {
                    if (union(i, j)) provinces--; // merge reduces count
                }
            }
        }
        return provinces;
    }

    public static void main(String[] args) {
        int[][] isConnected1 = {{1,1,0},{1,1,0},{0,0,1}};
        System.out.println(findCircleNum(isConnected1)); // 2

        int[][] isConnected2 = {{1,0,0},{0,1,0},{0,0,1}};
        System.out.println(findCircleNum(isConnected2)); // 3
    }
}
```

**Time Complexity:** O(n^2 * alpha(n)) -- iterating the matrix, each union/find is nearly O(1) with path compression and union by rank
**Space Complexity:** O(n) -- for parent and rank arrays

---

<a id="7-find-if-path-exists-in-graph-"></a>
## 7. Find if Path Exists in Graph 🔥

**Problem:** [LeetCode 1971 -- Find if Path Exists in Graph](https://leetcode.com/problems/find-if-path-exists-in-graph/) . **Related:** [Number of Provinces (LC 547)](https://leetcode.com/problems/number-of-provinces/)

**Problem Statement:** There is a bi-directional graph with `n` vertices labeled `0` to `n-1`. You are given a 2D array `edges` where `edges[i] = [u, v]` denotes an edge between vertex `u` and vertex `v`. Determine if there is a valid path from vertex `source` to vertex `destination`.

**Examples:**
- **Input:** `n = 3, edges = [[0,1],[1,2],[2,0]], source = 0, destination = 2`
  **Output:** `true`
- **Input:** `n = 6, edges = [[0,1],[0,2],[3,5],[5,4],[4,3]], source = 0, destination = 5`
  **Output:** `false`

> **Key Insight:** Two nodes are connected if and only if they share the same root in Union-Find. Union all edges, then check if `find(source) == find(destination)`.

**Algorithm:**
1. Initialize Union-Find with `n` vertices
2. Process all edges by unioning each pair of connected vertices
3. Check if `find(source) == find(destination)` — if they share the same root, a path exists

```java
public class Test {
    static int[] parent, rank;

    public static int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    public static void union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return;
        if (rank[rootA] < rank[rootB]) { int t = rootA; rootA = rootB; rootB = t; }
        parent[rootB] = rootA;
        if (rank[rootA] == rank[rootB]) rank[rootA]++;
    }

    public static boolean validPath(int n, int[][] edges, int source, int destination) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
        for (int[] e : edges) union(e[0], e[1]);
        return find(source) == find(destination);
    }

    public static void main(String[] args) {
        System.out.println(validPath(3, new int[][]{{0,1},{1,2},{2,0}}, 0, 2));        // true
        System.out.println(validPath(6, new int[][]{{0,1},{0,2},{3,5},{5,4},{4,3}}, 0, 5)); // false
    }
}
```

**Time Complexity:** O(E * alpha(n)) -- processing each edge with near-constant union/find
**Space Complexity:** O(n) -- parent and rank arrays

---

<a id="8-redundant-connection-"></a>
## 8. Redundant Connection 🔥🔥

**Problem:** [LeetCode 684 -- Redundant Connection](https://leetcode.com/problems/redundant-connection/) . **Related:** [Redundant Connection II (LC 685)](https://leetcode.com/problems/redundant-connection-ii/)

**Problem Statement:** You are given a graph that started as a tree with `n` nodes (labeled 1 to n) with one additional edge added. The graph is represented as an array of edges. Return *an edge that can be removed so that the resulting graph is a tree*. If there are multiple answers, return the one that occurs last in the input.

**Examples:**
- **Input:** `edges = [[1,2],[1,3],[2,3]]`
  **Output:** `[2,3]`
- **Input:** `edges = [[1,2],[2,3],[3,4],[1,4],[1,5]]`
  **Output:** `[1,4]`

> **Key Insight:** A tree with `n` nodes has exactly `n-1` edges. The extra edge creates a cycle. Process edges one by one with Union-Find; the first edge whose both endpoints are already in the same component is the redundant edge (it forms the cycle).

**Algorithm:**
1. Initialize Union-Find with `n` nodes (1-indexed)
2. Process each edge in order; attempt to union its two endpoints
3. If a union fails (both endpoints already share the same root), this edge creates a cycle — return it as the redundant connection

**Dry-Run Table for `edges = [[1,2],[1,3],[2,3]]`:**

| Step | Edge  | find(u) | find(v) | Same Root? | Action         | Parent Array        |
|:----:|:-----:|:-------:|:-------:|:----------:|:---------------|:--------------------|
| 1    | [1,2] | 1       | 2       | No         | union(1,2)     | [_,1,1,3]           |
| 2    | [1,3] | 1       | 3       | No         | union(1,3)     | [_,1,1,1]           |
| 3    | [2,3] | 1       | 1       | Yes        | Return [2,3]   | Cycle detected!     |

```java
public class Test {
    static int[] parent, rank;

    public static int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    public static boolean union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return false; // cycle detected
        if (rank[rootA] < rank[rootB]) { int t = rootA; rootA = rootB; rootB = t; }
        parent[rootB] = rootA;
        if (rank[rootA] == rank[rootB]) rank[rootA]++;
        return true;
    }

    public static int[] findRedundantConnection(int[][] edges) {
        int n = edges.length;
        parent = new int[n + 1];
        rank = new int[n + 1];
        for (int i = 0; i <= n; i++) parent[i] = i;

        for (int[] e : edges) {
            if (!union(e[0], e[1])) return e; // this edge forms a cycle
        }
        return new int[0];
    }

    public static void main(String[] args) {
        int[][] edges1 = {{1,2},{1,3},{2,3}};
        int[] res1 = findRedundantConnection(edges1);
        System.out.println("[" + res1[0] + "," + res1[1] + "]"); // [2,3]

        int[][] edges2 = {{1,2},{2,3},{3,4},{1,4},{1,5}};
        int[] res2 = findRedundantConnection(edges2);
        System.out.println("[" + res2[0] + "," + res2[1] + "]"); // [1,4]
    }
}
```

**Time Complexity:** O(n * alpha(n)) -- process each edge with near-constant union/find
**Space Complexity:** O(n) -- parent and rank arrays

---

<a id="9-accounts-merge-"></a>
## 9. Accounts Merge 🔥🔥

**Problem:** [LeetCode 721 -- Accounts Merge](https://leetcode.com/problems/accounts-merge/) . **Related:** [Sentence Similarity II (LC 737)](https://leetcode.com/problems/sentence-similarity-ii/)

**Problem Statement:** Given a list of accounts where each account is a list of strings (first element is name, rest are emails), merge accounts that share at least one common email. Two accounts belong to the same person if they share at least one email. Return the merged accounts with emails sorted.

**Examples:**
- **Input:** `accounts = [["John","john@mail","john_work@mail"],["John","john@mail","john_home@mail"],["Mary","mary@mail"]]`
  **Output:** `[["John","john@mail","john_home@mail","john_work@mail"],["Mary","mary@mail"]]`

> **Key Insight:** Map each email to an account index. When the same email appears in multiple accounts, union those accounts. After all unions, group emails by their root account index, sort, and prepend the name.

**Algorithm:**
1. Build a map from each email to the first account index that contains it; if an email is seen in a later account, union the two account indices
2. After processing all accounts, group all emails by their root account index using `find`
3. Sort emails within each group, prepend the account name, and return the merged accounts

```java
import java.util.*;

public class Test {
    static int[] parent, rank;

    public static int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    public static void union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return;
        if (rank[rootA] < rank[rootB]) { int t = rootA; rootA = rootB; rootB = t; }
        parent[rootB] = rootA;
        if (rank[rootA] == rank[rootB]) rank[rootA]++;
    }

    public static List<List<String>> accountsMerge(List<List<String>> accounts) {
        int n = accounts.size();
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;

        // Map email -> first account index that owns it
        Map<String, Integer> emailToId = new HashMap<>();
        for (int i = 0; i < n; i++) {
            for (int j = 1; j < accounts.get(i).size(); j++) {
                String email = accounts.get(i).get(j);
                if (emailToId.containsKey(email)) {
                    union(i, emailToId.get(email)); // same email, merge accounts
                } else {
                    emailToId.put(email, i);
                }
            }
        }

        // Group emails by root account
        Map<Integer, TreeSet<String>> rootToEmails = new HashMap<>();
        for (Map.Entry<String, Integer> entry : emailToId.entrySet()) {
            int root = find(entry.getValue());
            rootToEmails.computeIfAbsent(root, k -> new TreeSet<>()).add(entry.getKey());
        }

        // Build result
        List<List<String>> result = new ArrayList<>();
        for (Map.Entry<Integer, TreeSet<String>> entry : rootToEmails.entrySet()) {
            List<String> merged = new ArrayList<>();
            merged.add(accounts.get(entry.getKey()).get(0)); // name
            merged.addAll(entry.getValue());
            result.add(merged);
        }
        return result;
    }

    public static void main(String[] args) {
        List<List<String>> accounts = Arrays.asList(
            Arrays.asList("John","john@mail","john_work@mail"),
            Arrays.asList("John","john@mail","john_home@mail"),
            Arrays.asList("Mary","mary@mail")
        );
        List<List<String>> merged = accountsMerge(accounts);
        for (List<String> acc : merged) {
            System.out.println(acc);
        }
        // [John, john@mail, john_home@mail, john_work@mail]
        // [Mary, mary@mail]
    }
}
```

**Time Complexity:** O(n * k * alpha(n) + n * k * log(n*k)) -- union operations + sorting emails, where k is avg emails per account
**Space Complexity:** O(n * k) -- for email-to-id map and grouped results

---

<a id="10-number-of-operations-to-make-network-connected-"></a>
## 10. Number of Operations to Make Network Connected — LC 1319 🔥

**Problem:** [LeetCode 1319 -- Number of Operations to Make Network Connected](https://leetcode.com/problems/number-of-operations-to-make-network-connected/) . **Related:** [Number of Provinces (LC 547)](https://leetcode.com/problems/number-of-provinces/)

**Problem Statement:** There are `n` computers numbered from `0` to `n-1` connected by ethernet cables represented as `connections[i] = [a, b]`. You can remove a cable between two directly connected computers and place it between any pair of disconnected computers. Return *the minimum number of operations needed to make all computers connected*. If it's impossible, return `-1`.

**Examples:**
- **Input:** `n = 4, connections = [[0,1],[0,2],[1,2]]`
  **Output:** `1`
- **Input:** `n = 6, connections = [[0,1],[0,2],[0,3],[1,2],[1,3]]`
  **Output:** `2`
- **Input:** `n = 6, connections = [[0,1],[0,2],[0,3],[1,2]]`
  **Output:** `-1`

> **Key Insight:** You need at least `n-1` cables to connect `n` computers. If you have fewer cables, return -1. Otherwise, count connected components using Union-Find. The answer is `components - 1` because each extra cable (redundant edge within a component) can be repurposed to connect two separate components.

**Algorithm:**
1. If fewer than `n-1` connections exist, return `-1` (impossible to connect all)
2. Initialize Union-Find with `n` components; process each connection by unioning its endpoints, decrementing the component count on successful unions
3. Return `components - 1` — the number of additional connections needed (repurposing redundant cables)

**Dry-Run Table for `n=4, connections=[[0,1],[0,2],[1,2]]`:**

| Step | Edge  | find(u) | find(v) | Same Root? | Action       | Components |
|:----:|:-----:|:-------:|:-------:|:----------:|:-------------|:----------:|
| Init | -     | -       | -       | -          | 4 components | 4          |
| 1    | [0,1] | 0       | 1       | No         | union(0,1)   | 3          |
| 2    | [0,2] | 0       | 2       | No         | union(0,2)   | 2          |
| 3    | [1,2] | 0       | 0       | Yes        | Redundant    | 2          |
| Done | -     | -       | -       | -          | 2-1 = 1      | Answer: 1  |

```java
public class Test {
    static int[] parent, rank;

    public static int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    public static boolean union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return false;
        if (rank[rootA] < rank[rootB]) { int t = rootA; rootA = rootB; rootB = t; }
        parent[rootB] = rootA;
        if (rank[rootA] == rank[rootB]) rank[rootA]++;
        return true;
    }

    public static int makeConnected(int n, int[][] connections) {
        if (connections.length < n - 1) return -1; // not enough cables

        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;

        int components = n;
        for (int[] c : connections) {
            if (union(c[0], c[1])) components--;
        }
        return components - 1; // need (components-1) cables to connect all
    }

    public static void main(String[] args) {
        System.out.println(makeConnected(4, new int[][]{{0,1},{0,2},{1,2}}));           // 1
        System.out.println(makeConnected(6, new int[][]{{0,1},{0,2},{0,3},{1,2},{1,3}})); // 2
        System.out.println(makeConnected(6, new int[][]{{0,1},{0,2},{0,3},{1,2}}));       // -1
    }
}
```

**Time Complexity:** O(E * alpha(n)) -- process each connection with near-constant union/find
**Space Complexity:** O(n) -- parent and rank arrays

---

<a id="11-graph-valid-tree-"></a>
## 11. Graph Valid Tree 🔥

**Problem:** [LeetCode 261 -- Graph Valid Tree](https://leetcode.com/problems/graph-valid-tree/) . **Related:** [Redundant Connection (LC 684)](https://leetcode.com/problems/redundant-connection/)

**Problem Statement:** Given `n` nodes labeled from `0` to `n-1` and a list of undirected edges, write a function to check whether these edges make up a valid tree. A valid tree must be connected (one component) and acyclic (no cycles).

**Examples:**
- **Input:** `n = 5, edges = [[0,1],[0,2],[0,3],[1,4]]`
  **Output:** `true`
- **Input:** `n = 5, edges = [[0,1],[1,2],[2,3],[1,3],[1,4]]`
  **Output:** `false`

> **Key Insight:** A valid tree with `n` nodes has exactly `n-1` edges, is connected, and has no cycles. First check if `edges.length == n-1`. Then use Union-Find to detect cycles -- if any union fails (both nodes already in same set), a cycle exists. If no cycles and `n-1` edges, it is a tree.

**Algorithm:**
1. Check if `edges.length == n-1`; if not, it cannot be a valid tree (too few = disconnected, too many = cycle)
2. Initialize Union-Find with `n` nodes; process each edge by unioning its endpoints
3. If any union fails (both nodes already in the same set), a cycle exists — return `false`; if all unions succeed, the graph is a valid tree

```java
public class Test {
    static int[] parent, rank;

    public static int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    public static boolean union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return false;
        if (rank[rootA] < rank[rootB]) { int t = rootA; rootA = rootB; rootB = t; }
        parent[rootB] = rootA;
        if (rank[rootA] == rank[rootB]) rank[rootA]++;
        return true;
    }

    public static boolean validTree(int n, int[][] edges) {
        if (edges.length != n - 1) return false; // tree must have n-1 edges

        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;

        for (int[] e : edges) {
            if (!union(e[0], e[1])) return false; // cycle detected
        }
        return true; // n-1 edges + no cycle = valid tree
    }

    public static void main(String[] args) {
        System.out.println(validTree(5, new int[][]{{0,1},{0,2},{0,3},{1,4}}));           // true
        System.out.println(validTree(5, new int[][]{{0,1},{1,2},{2,3},{1,3},{1,4}}));      // false
    }
}
```

**Time Complexity:** O(n * alpha(n)) -- since we process exactly n-1 edges for a valid tree
**Space Complexity:** O(n) -- parent and rank arrays

---

<a id="12-satisfiability-of-equality-equations-"></a>
## 12. Satisfiability of Equality Equations 🔥

**Problem:** [LeetCode 990 -- Satisfiability of Equality Equations](https://leetcode.com/problems/satisfiability-of-equality-equations/) . **Related:** [Evaluate Division (LC 399)](https://leetcode.com/problems/evaluate-division/)

**Problem Statement:** You are given an array of strings `equations` representing relationships between variables. Each string `equations[i]` is of length 4 and takes one of two forms: `"xi==xj"` or `"xi!=xj"`. Return `true` if it is possible to assign integers to the variable names so as to satisfy all the given equations, or `false` otherwise.

**Examples:**
- **Input:** `equations = ["a==b","b!=a"]`
  **Output:** `false`
- **Input:** `equations = ["a==b","b==c","a==c"]`
  **Output:** `true`
- **Input:** `equations = ["a==b","b!=c","c==a"]`
  **Output:** `false`

> **Key Insight:** Process in two passes. First pass: union all variables connected by `==`. Second pass: for each `!=`, check if the two variables share the same root -- if they do, there is a contradiction, return false.

**Algorithm:**
1. Initialize Union-Find for 26 variables (a-z)
2. **First pass:** Process all `==` equations by unioning the two variables
3. **Second pass:** Process all `!=` equations; if both variables share the same root, the constraints are contradictory — return `false`; otherwise return `true`

```java
public class Test {
    static int[] parent;

    public static int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    public static void union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA != rootB) parent[rootA] = rootB;
    }

    public static boolean equationsPossible(String[] equations) {
        parent = new int[26]; // 26 lowercase letters
        for (int i = 0; i < 26; i++) parent[i] = i;

        // First pass: process all equalities
        for (String eq : equations) {
            if (eq.charAt(1) == '=') {
                union(eq.charAt(0) - 'a', eq.charAt(3) - 'a');
            }
        }

        // Second pass: check inequalities
        for (String eq : equations) {
            if (eq.charAt(1) == '!') {
                if (find(eq.charAt(0) - 'a') == find(eq.charAt(3) - 'a')) {
                    return false; // contradiction
                }
            }
        }
        return true;
    }

    public static void main(String[] args) {
        System.out.println(equationsPossible(new String[]{"a==b","b!=a"}));             // false
        System.out.println(equationsPossible(new String[]{"a==b","b==c","a==c"}));      // true
        System.out.println(equationsPossible(new String[]{"a==b","b!=c","c==a"}));      // false
    }
}
```

**Time Complexity:** O(n * alpha(26)) = O(n) -- processing each equation with constant-bounded union/find
**Space Complexity:** O(1) -- fixed-size parent array of 26

---

<a id="13-min-cost-to-connect-all-points-"></a>
## 13. Min Cost to Connect All Points ⚡

**Problem:** [LeetCode 1584 -- Min Cost to Connect All Points](https://leetcode.com/problems/min-cost-to-connect-all-points/) . **Related:** [Connecting Cities With Minimum Cost (LC 1135)](https://leetcode.com/problems/connecting-cities-with-minimum-cost/)

**Problem Statement:** You are given an array `points` where `points[i] = [xi, yi]` represents a point on the 2D plane. The cost of connecting two points `[xi, yi]` and `[xj, yj]` is the Manhattan distance: `|xi - xj| + |yi - yj|`. Return *the minimum cost to make all points connected*. All points are connected if there is exactly one simple path between any two points.

**Examples:**
- **Input:** `points = [[0,0],[2,2],[3,10],[5,2],[7,0]]`
  **Output:** `20`
- **Input:** `points = [[3,12],[-2,5],[-4,1]]`
  **Output:** `18`

> **Key Insight:** This is a Minimum Spanning Tree (MST) problem. Use Kruskal's algorithm: generate all edges with Manhattan distance weights, sort by cost, then greedily add edges using Union-Find, skipping edges that would form a cycle. Stop when n-1 edges are added.

**Dry-Run Table (partial) for `points = [[0,0],[2,2],[3,10],[5,2],[7,0]]`:**

| Step | Edge (u,v) | Cost | find(u) | find(v) | Same Root? | Action        | Edges Used |
|:----:|:----------:|:----:|:-------:|:-------:|:----------:|:--------------|:----------:|
| 1    | (0,1)      | 4    | 0       | 1       | No         | union(0,1)    | 1          |
| 2    | (1,3)      | 3    | 0       | 3       | No         | union(0,3)    | 2          |
| 3    | (3,4)      | 4    | 0       | 4       | No         | union(0,4)    | 3          |
| 4    | (0,4)      | 7    | 0       | 0       | Yes        | Skip (cycle)  | 3          |
| ...  | ...        | ...  | ...     | ...     | ...        | ...           | ...        |
| k    | (1,2)      | 9    | 0       | 2       | No         | union(0,2)    | 4 (done)   |

*Total cost = 4 + 3 + 4 + 9 = 20*

**Algorithm:**
1. Generate all `n*(n-1)/2` possible edges with Manhattan distance as weight
2. Sort edges by cost and initialize Union-Find with `n` nodes
3. Greedily add the cheapest edge that connects two different components (Kruskal's); stop after adding `n-1` edges
4. Return the total cost of all edges in the MST

```java
import java.util.*;

public class Test {
    static int[] parent, rank;

    public static int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    public static boolean union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return false;
        if (rank[rootA] < rank[rootB]) { int t = rootA; rootA = rootB; rootB = t; }
        parent[rootB] = rootA;
        if (rank[rootA] == rank[rootB]) rank[rootA]++;
        return true;
    }

    public static int minCostConnectPoints(int[][] points) {
        int n = points.length;
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;

        // Generate all edges with Manhattan distance
        List<int[]> edges = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                int cost = Math.abs(points[i][0] - points[j][0])
                         + Math.abs(points[i][1] - points[j][1]);
                edges.add(new int[]{cost, i, j});
            }
        }

        // Kruskal's: sort by cost, greedily pick edges
        edges.sort((a, b) -> a[0] - b[0]);

        int totalCost = 0, edgesUsed = 0;
        for (int[] edge : edges) {
            if (union(edge[1], edge[2])) {
                totalCost += edge[0];
                edgesUsed++;
                if (edgesUsed == n - 1) break; // MST complete
            }
        }
        return totalCost;
    }

    public static void main(String[] args) {
        int[][] points1 = {{0,0},{2,2},{3,10},{5,2},{7,0}};
        System.out.println(minCostConnectPoints(points1)); // 20

        int[][] points2 = {{3,12},{-2,5},{-4,1}};
        System.out.println(minCostConnectPoints(points2)); // 18
    }
}
```

**Time Complexity:** O(n^2 * log(n^2)) -- generating O(n^2) edges and sorting them
**Space Complexity:** O(n^2) -- storing all edges

---

<a id="14-smallest-string-with-swaps-"></a>
## 14. Smallest String With Swaps ⚡

**Problem:** [LeetCode 1202 -- Smallest String With Swaps](https://leetcode.com/problems/smallest-string-with-swaps/) . **Related:** [Minimize Hamming Distance (LC 1722)](https://leetcode.com/problems/minimize-hamming-distance-after-swap-operations/)

**Problem Statement:** You are given a string `s`, and an array of pairs of indices `pairs` where `pairs[i] = [a, b]` indicates you can swap the characters at index `a` and index `b` any number of times. Return *the lexicographically smallest string* that can be produced after using the swaps.

**Examples:**
- **Input:** `s = "dcab", pairs = [[0,3],[1,2]]`
  **Output:** `"bacd"`
- **Input:** `s = "dcab", pairs = [[0,3],[1,2],[0,2]]`
  **Output:** `"abcd"`

> **Key Insight:** If index `a` can swap with `b`, and `b` can swap with `c`, then all three indices form a connected group where characters can be freely rearranged. Use Union-Find to group connected indices, sort characters within each group, then place them back in sorted order.

**Algorithm:**
1. Initialize Union-Find and union all index pairs from the swap list to form connected groups
2. Group characters by their root index — collect all characters belonging to each connected component
3. Sort characters within each group, then place them back into their positions in sorted order to produce the lexicographically smallest result

```java
import java.util.*;

public class Test {
    static int[] parent, rank;

    public static int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    public static void union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return;
        if (rank[rootA] < rank[rootB]) { int t = rootA; rootA = rootB; rootB = t; }
        parent[rootB] = rootA;
        if (rank[rootA] == rank[rootB]) rank[rootA]++;
    }

    public static String smallestStringWithSwaps(String s, List<List<Integer>> pairs) {
        int n = s.length();
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;

        for (List<Integer> p : pairs) union(p.get(0), p.get(1));

        // Group indices by root, and collect chars for each group
        Map<Integer, List<Integer>> groups = new HashMap<>();
        for (int i = 0; i < n; i++) {
            groups.computeIfAbsent(find(i), k -> new ArrayList<>()).add(i);
        }

        char[] result = new char[n];
        for (List<Integer> indices : groups.values()) {
            // Collect and sort characters in this group
            List<Character> chars = new ArrayList<>();
            for (int idx : indices) chars.add(s.charAt(idx));
            Collections.sort(chars);
            Collections.sort(indices);
            // Place sorted chars at sorted indices
            for (int i = 0; i < indices.size(); i++) {
                result[indices.get(i)] = chars.get(i);
            }
        }
        return new String(result);
    }

    public static void main(String[] args) {
        System.out.println(smallestStringWithSwaps("dcab",
            Arrays.asList(Arrays.asList(0,3), Arrays.asList(1,2)))); // "bacd"
        System.out.println(smallestStringWithSwaps("dcab",
            Arrays.asList(Arrays.asList(0,3), Arrays.asList(1,2), Arrays.asList(0,2)))); // "abcd"
    }
}
```

**Time Complexity:** O(n * log(n) + E * alpha(n)) -- sorting characters within groups dominates
**Space Complexity:** O(n) -- for groups map and result array

---

<a id="15-most-stones-removed-with-same-row-or-column-"></a>
## 15. Most Stones Removed with Same Row or Column ⚡

**Problem:** [LeetCode 947 -- Most Stones Removed with Same Row or Column](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/) . **Related:** [Number of Islands (LC 200)](https://leetcode.com/problems/number-of-islands/)

**Problem Statement:** On a 2D plane, `n` stones are placed at integer coordinate points. A stone can be removed if it shares either the same row or the same column as another stone that has not been removed. Given the array `stones`, return *the largest possible number of stones that can be removed*.

**Examples:**
- **Input:** `stones = [[0,0],[0,1],[1,0],[1,2],[2,1],[2,2]]`
  **Output:** `5`
- **Input:** `stones = [[0,0],[0,2],[1,1],[2,0],[2,2]]`
  **Output:** `3`

> **Key Insight:** Stones sharing a row or column belong to the same connected component. Within each component of size `k`, you can remove `k-1` stones (leaving one). So `answer = totalStones - numberOfComponents`. Use Union-Find to connect stones that share rows/columns.

**Algorithm:**
1. Use Union-Find with a HashMap (coordinates can be large); encode rows and columns as distinct keys (offset columns to avoid collision)
2. For each stone, union its row and column — stones sharing a row or column will transitively become connected
3. Return `totalStones - numberOfComponents`, since each component keeps exactly one stone

```java
import java.util.*;

public class Test {
    static Map<Integer, Integer> parent = new HashMap<>();
    static Map<Integer, Integer> rankMap = new HashMap<>();
    static int components = 0;

    public static int find(int x) {
        if (!parent.containsKey(x)) {
            parent.put(x, x);
            rankMap.put(x, 0);
            components++;
        }
        if (parent.get(x) != x) {
            parent.put(x, find(parent.get(x)));
        }
        return parent.get(x);
    }

    public static void union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return;
        // Union by rank
        if (rankMap.get(rootA) < rankMap.get(rootB)) { int t = rootA; rootA = rootB; rootB = t; }
        parent.put(rootB, rootA);
        if (rankMap.get(rootA).equals(rankMap.get(rootB)))
            rankMap.put(rootA, rankMap.get(rootA) + 1);
        components--;
    }

    public static int removeStones(int[][] stones) {
        parent.clear();
        rankMap.clear();
        components = 0;

        // Union row index with (column index + offset) to avoid collision
        // Use ~col (bitwise NOT) to map columns to negative space
        for (int[] stone : stones) {
            union(stone[0], ~stone[1]); // row and col mapped to different spaces
        }
        return stones.length - components;
    }

    public static void main(String[] args) {
        System.out.println(removeStones(new int[][]{{0,0},{0,1},{1,0},{1,2},{2,1},{2,2}})); // 5
        System.out.println(removeStones(new int[][]{{0,0},{0,2},{1,1},{2,0},{2,2}}));       // 3
    }
}
```

**Time Complexity:** O(n * alpha(n)) -- processing each stone with near-constant union/find
**Space Complexity:** O(n) -- for parent and rank maps

<details>
<summary><b>💡 Insight: Why <code>~col</code> works for coordinate mapping</b></summary>

Stones at `(r, c)` must be connected if they share a row OR column. The problem: row index `2` and column index `2` are different entities but have the same integer value — naively unioning them would cause false merges.

**Solution:** Java's bitwise NOT operator `~` maps column `c` to `~c` which equals `-(c+1)`, placing all column keys in negative integer space:

```
Row 0 → key  0     Col 0 → key ~0 = -1
Row 1 → key  1     Col 1 → key ~1 = -2
Row 2 → key  2     Col 2 → key ~2 = -3
```

`union(stone[0], ~stone[1])` connects the stone's row group with its column group. Any two stones sharing row `r` will both union with key `r`; any two sharing column `c` will both union with key `~c`. Transitively, all stones in the same row or column end up in the same component.

**Why not just add an offset?** `~col` is cleaner than `col + MAX_ROW` because it requires no knowledge of the grid bounds — works for arbitrary coordinates.

---

</details>
<br/>

---

<a id="16-swim-in-rising-water-"></a>
## 16. Swim in Rising Water ⚡

**Problem:** [LeetCode 778 -- Swim in Rising Water](https://leetcode.com/problems/swim-in-rising-water/) . **Related:** [Path With Minimum Effort (LC 1631)](https://leetcode.com/problems/path-with-minimum-effort/)

**Problem Statement:** You are given an `n x n` integer matrix `grid` where each value `grid[i][j]` represents the elevation at that point. Starting at the top-left corner, you want to reach the bottom-right corner. At time `t`, you can swim to any adjacent cell (4-directionally) with elevation `<= t`. You can also wait at your current cell for time to pass. Return *the minimum time when you can reach the bottom-right corner from the top-left*.

**Examples:**
- **Input:** `grid = [[0,2],[1,3]]`
  **Output:** `3`
- **Input:** `grid = [[0,1,2,3,4],[24,23,22,21,5],[12,13,14,15,16],[11,17,18,19,20],[10,9,8,7,6]]`
  **Output:** `16`

> **Key Insight:** At time `t`, all cells with elevation `<= t` are accessible. Sort all cells by elevation. Process cells in increasing elevation order, unioning each cell with its already-processed neighbors. The answer is the elevation at which (0,0) and (n-1,n-1) first become connected.

**Algorithm:**
1. Flatten all grid cells into a list and sort by elevation (ascending)
2. Process cells in order; for each cell, mark it as accessible and union it with any already-accessible 4-directional neighbors
3. After each union step, check if the top-left `(0,0)` and bottom-right `(n-1,n-1)` are in the same component; the current elevation at which they first connect is the answer

```java
import java.util.*;

public class Test {
    static int[] parent, rank;

    public static int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    public static void union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return;
        if (rank[rootA] < rank[rootB]) { int t = rootA; rootA = rootB; rootB = t; }
        parent[rootB] = rootA;
        if (rank[rootA] == rank[rootB]) rank[rootA]++;
    }

    public static int swimInWater(int[][] grid) {
        int n = grid.length;
        parent = new int[n * n];
        rank = new int[n * n];
        for (int i = 0; i < n * n; i++) parent[i] = i;

        // Map elevation -> cell position
        int[][] positions = new int[n * n][2];
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++)
                positions[grid[i][j]] = new int[]{i, j};

        int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
        boolean[][] visited = new boolean[n][n];

        for (int t = 0; t < n * n; t++) {
            int r = positions[t][0], c = positions[t][1];
            visited[r][c] = true;

            for (int[] d : dirs) {
                int nr = r + d[0], nc = c + d[1];
                if (nr >= 0 && nr < n && nc >= 0 && nc < n && visited[nr][nc]) {
                    union(r * n + c, nr * n + nc);
                }
            }

            if (find(0) == find(n * n - 1)) return t;
        }
        return n * n - 1;
    }

    public static void main(String[] args) {
        System.out.println(swimInWater(new int[][]{{0,2},{1,3}})); // 3
        System.out.println(swimInWater(new int[][]{
            {0,1,2,3,4},{24,23,22,21,5},{12,13,14,15,16},
            {11,17,18,19,20},{10,9,8,7,6}
        })); // 16
    }
}
```

**Time Complexity:** O(n^2 * alpha(n^2)) -- processing each cell once with near-constant union/find
**Space Complexity:** O(n^2) -- parent, rank, visited arrays

---

<a id="17-largest-component-size-by-common-factor-"></a>
## 17. Largest Component Size by Common Factor 💤

**Problem:** [LeetCode 952 -- Largest Component Size by Common Factor](https://leetcode.com/problems/largest-component-size-by-common-factor/) . **Related:** [Most Stones Removed (LC 947)](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/)

**Problem Statement:** You are given an integer array of unique positive integers `nums`. Two numbers share a common factor if their GCD is greater than 1. Build a graph where there is an edge between every pair of numbers that share a common factor. Return *the size of the largest connected component* in the graph.

**Examples:**
- **Input:** `nums = [4,6,15,35]`
  **Output:** `4`
- **Input:** `nums = [20,50,9,63]`
  **Output:** `2`

> **Key Insight:** Instead of checking GCD for all pairs (too slow), factorize each number and union the number with its prime factors. Numbers sharing a prime factor end up in the same component. Use a map from prime factor to any number having that factor for efficient unioning.

**Algorithm:**
1. Initialize Union-Find sized to the maximum value in `nums`
2. For each number, find its prime factors; union the number with each of its prime factors — this transitively connects all numbers sharing any prime factor
3. Count how many numbers map to each root component; return the size of the largest component

```java
import java.util.*;

public class Test {
    static int[] parent, rank;

    public static int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    public static void union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return;
        if (rank[rootA] < rank[rootB]) { int t = rootA; rootA = rootB; rootB = t; }
        parent[rootB] = rootA;
        if (rank[rootA] == rank[rootB]) rank[rootA]++;
    }

    public static int largestComponentSize(int[] nums) {
        int maxVal = 0;
        for (int num : nums) maxVal = Math.max(maxVal, num);

        parent = new int[maxVal + 1];
        rank = new int[maxVal + 1];
        for (int i = 0; i <= maxVal; i++) parent[i] = i;

        // Union each number with its prime factors
        for (int num : nums) {
            for (int f = 2; f * f <= num; f++) {
                if (num % f == 0) {
                    union(num, f);
                    union(num, num / f);
                }
            }
        }

        // Count component sizes (only for numbers in nums)
        Map<Integer, Integer> componentSize = new HashMap<>();
        int maxSize = 1;
        for (int num : nums) {
            int root = find(num);
            int size = componentSize.getOrDefault(root, 0) + 1;
            componentSize.put(root, size);
            maxSize = Math.max(maxSize, size);
        }
        return maxSize;
    }

    public static void main(String[] args) {
        System.out.println(largestComponentSize(new int[]{4,6,15,35}));   // 4
        System.out.println(largestComponentSize(new int[]{20,50,9,63}));  // 2
    }
}
```

**Time Complexity:** O(n * sqrt(max) * alpha(max)) -- factorizing each number up to sqrt(max)
**Space Complexity:** O(max) -- parent array sized to maximum value in nums

<details>
<summary><b>⚠️ TLE Fix: Why O(n²) GCD approach fails and prime factorization wins</b></summary>

**Naive approach (TLE):** Check every pair `(nums[i], nums[j])` and union them if `gcd(nums[i], nums[j]) > 1`.

```
Time: O(n² × log(max))
For n = 20,000: ~400 million operations → TLE
```

**Why it TLEs:** You're doing O(n²) pair comparisons, each costing O(log max) for GCD via Euclidean algorithm.

**Optimal approach:** Don't compare pairs at all. Instead, union each number directly with each of its prime factors. Numbers sharing any prime factor will be transitively connected via that factor as an intermediate node in the DSU.

```
nums = [12, 15, 35]

12 → prime factors: 2, 3  → union(12,2), union(12,3)
15 → prime factors: 3, 5  → union(15,3), union(15,5)
35 → prime factors: 5, 7  → union(35,5), union(35,7)

Result: 12 and 15 share root via factor 3 ✅
        15 and 35 share root via factor 5 ✅
        → All three in one component, size = 3
```

**Factorization cost:** O(√max) per number. Total: O(n × √max).
For n = 20,000, max = 100,000: ~20,000 × 316 ≈ 6.3M operations → accepted in time.

**Key trick:** The DSU array is sized to `maxVal`, not `n` — each number and each prime factor gets its own slot. Only numbers from `nums` are counted in the final component sizes.

---

</details>
<br/>

---

<a id="18-detect-cycle-in-undirected-graph-gfg-"></a>
## 18. Detect Cycle in Undirected Graph (GFG) 🔥

**Problem:** [GeeksforGeeks -- Detect Cycle using DSU](https://www.geeksforgeeks.org/problems/detect-cycle-using-dsu/1) . **Related:** [Redundant Connection (LC 684)](https://leetcode.com/problems/redundant-connection/)

**Problem Statement:** Given an undirected graph with `V` vertices and `E` edges, detect whether the graph contains a cycle or not using the Disjoint Set Union (Union-Find) data structure.

**Examples:**
- **Input:** `V = 4, edges = [[0,1],[1,2],[2,3],[3,0]]`
  **Output:** `true`
- **Input:** `V = 3, edges = [[0,1],[1,2]]`
  **Output:** `false`

> **Key Insight:** Process each edge with Union-Find. If both endpoints of an edge already belong to the same component (same root), adding this edge creates a cycle. This is the fundamental cycle detection application of Union-Find.

**Algorithm:**
1. Initialize Union-Find with `V` vertices
2. Process each edge; attempt to union its endpoints
3. If a union fails (both endpoints already share the same root), a cycle is detected — return `true`; if all edges are processed without failure, return `false`

```java
public class Test {
    static int[] parent, rank;

    public static int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    public static boolean union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return false; // cycle!
        if (rank[rootA] < rank[rootB]) { int t = rootA; rootA = rootB; rootB = t; }
        parent[rootB] = rootA;
        if (rank[rootA] == rank[rootB]) rank[rootA]++;
        return true;
    }

    public static boolean detectCycle(int V, int[][] edges) {
        parent = new int[V];
        rank = new int[V];
        for (int i = 0; i < V; i++) parent[i] = i;

        for (int[] e : edges) {
            if (!union(e[0], e[1])) return true; // cycle detected
        }
        return false;
    }

    public static void main(String[] args) {
        System.out.println(detectCycle(4, new int[][]{{0,1},{1,2},{2,3},{3,0}})); // true
        System.out.println(detectCycle(3, new int[][]{{0,1},{1,2}}));             // false
    }
}
```

**Time Complexity:** O(E * alpha(V)) -- processing each edge with near-constant union/find
**Space Complexity:** O(V) -- parent and rank arrays

---

<a id="19-kruskals-mst-algorithm-gfg-"></a>
## 19. Kruskal's MST Algorithm (GFG) ⚡

**Problem:** [GeeksforGeeks -- Minimum Spanning Tree (Kruskal's)](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1) . **Related:** [Min Cost to Connect All Points (LC 1584)](https://leetcode.com/problems/min-cost-to-connect-all-points/)

**Problem Statement:** Given a weighted, undirected, and connected graph of `V` vertices and `E` edges, find the sum of weights of the edges of the Minimum Spanning Tree using Kruskal's algorithm.

**Examples:**
- **Input:** `V = 4, edges = [[0,1,10],[0,2,6],[0,3,5],[1,3,15],[2,3,4]]`
  **Output:** `19` (edges: 2-3 (4), 0-3 (5), 0-1 (10))

> **Key Insight:** Kruskal's algorithm is the classic application of Union-Find for MST. Sort all edges by weight, then greedily add the smallest edge that does not form a cycle. Union-Find efficiently detects whether adding an edge would create a cycle.

**Algorithm:**
1. Sort all edges by weight in ascending order and initialize Union-Find with `V` vertices
2. Greedily process edges: for each edge, if its endpoints are in different components, add it to the MST (accumulate weight) and union them; otherwise skip
3. Stop after `V-1` edges are added; return the total MST weight

**Dry-Run Table for `V=4, edges sorted by weight`:**

| Step | Edge    | Weight | find(u) | find(v) | Same Root? | Action      | MST Cost |
|:----:|:-------:|:------:|:-------:|:-------:|:----------:|:------------|:--------:|
| 1    | (2,3)   | 4      | 2       | 3       | No         | union(2,3)  | 4        |
| 2    | (0,3)   | 5      | 0       | 2       | No         | union(0,2)  | 9        |
| 3    | (0,2)   | 6      | 0       | 0       | Yes        | Skip        | 9        |
| 4    | (0,1)   | 10     | 0       | 1       | No         | union(0,1)  | 19       |
| Done | 3 edges = V-1, MST complete |  |    |         |            |             | **19**   |

```java
import java.util.*;

public class Test {
    static int[] parent, rank;

    public static int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    public static boolean union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return false;
        if (rank[rootA] < rank[rootB]) { int t = rootA; rootA = rootB; rootB = t; }
        parent[rootB] = rootA;
        if (rank[rootA] == rank[rootB]) rank[rootA]++;
        return true;
    }

    public static int kruskalMST(int V, int[][] edges) {
        parent = new int[V];
        rank = new int[V];
        for (int i = 0; i < V; i++) parent[i] = i;

        // Sort edges by weight
        Arrays.sort(edges, (a, b) -> a[2] - b[2]);

        int mstCost = 0, edgesUsed = 0;
        for (int[] edge : edges) {
            if (union(edge[0], edge[1])) {
                mstCost += edge[2];
                edgesUsed++;
                if (edgesUsed == V - 1) break;
            }
        }
        return mstCost;
    }

    public static void main(String[] args) {
        int[][] edges = {{0,1,10},{0,2,6},{0,3,5},{1,3,15},{2,3,4}};
        System.out.println(kruskalMST(4, edges)); // 19
    }
}
```

**Time Complexity:** O(E * log(E) + E * alpha(V)) -- sorting edges dominates
**Space Complexity:** O(V) -- parent and rank arrays

---

<a id="20-number-of-islands-ii-gfg--lc-premium-"></a>
## 20. Number of Islands II (GFG / LC Premium) ⚡

**Problem:** [GeeksforGeeks -- Number of Islands](https://www.geeksforgeeks.org/problems/number-of-islands/1) . **Related:** [Number of Islands (LC 200)](https://leetcode.com/problems/number-of-islands/)

**Problem Statement:** You are given an `m x n` grid initially filled with water (0). You are given a list of positions where land is added one at a time. After each land addition, return the number of islands. An island is a group of connected land cells (4-directionally).

**Examples:**
- **Input:** `m = 3, n = 3, positions = [[0,0],[0,1],[1,2],[2,1]]`
  **Output:** `[1, 1, 2, 3]`
- **Input:** `m = 3, n = 3, positions = [[0,0],[0,1],[1,2],[2,1],[1,1]]`
  **Output:** `[1, 1, 2, 3, 1]`

> **Key Insight:** Unlike static Number of Islands (solvable by DFS/BFS), this online/streaming version requires Union-Find. When adding a new land cell, increment island count, then check 4 neighbors -- if a neighbor is already land and in a different component, union them and decrement the count. This gives O(1) amortized per addition.

**Algorithm:**
1. Initialize Union-Find for the `m x n` grid (all cells start as water with parent = -1)
2. For each position added, mark it as land and increment the island count
3. Check all 4 neighbors; if a neighbor is already land and belongs to a different component, union them and decrement the count
4. Record the current island count after each addition

```java
import java.util.*;

public class Test {
    static int[] parent, rank;
    static int count;

    public static int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);
        return parent[x];
    }

    public static void union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return;
        if (rank[rootA] < rank[rootB]) { int t = rootA; rootA = rootB; rootB = t; }
        parent[rootB] = rootA;
        if (rank[rootA] == rank[rootB]) rank[rootA]++;
        count--; // merging two islands
    }

    public static List<Integer> numIslands2(int m, int n, int[][] positions) {
        parent = new int[m * n];
        rank = new int[m * n];
        Arrays.fill(parent, -1); // -1 means water
        count = 0;
        int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
        List<Integer> result = new ArrayList<>();

        for (int[] pos : positions) {
            int r = pos[0], c = pos[1];
            int idx = r * n + c;

            if (parent[idx] != -1) { // already land (duplicate)
                result.add(count);
                continue;
            }

            parent[idx] = idx; // initialize as its own island
            rank[idx] = 0;
            count++;

            for (int[] d : dirs) {
                int nr = r + d[0], nc = c + d[1];
                int nIdx = nr * n + nc;
                if (nr >= 0 && nr < m && nc >= 0 && nc < n && parent[nIdx] != -1) {
                    union(idx, nIdx);
                }
            }
            result.add(count);
        }
        return result;
    }

    public static void main(String[] args) {
        System.out.println(numIslands2(3, 3,
            new int[][]{{0,0},{0,1},{1,2},{2,1}}));         // [1, 1, 2, 3]
        System.out.println(numIslands2(3, 3,
            new int[][]{{0,0},{0,1},{1,2},{2,1},{1,1}}));   // [1, 1, 2, 3, 1]
    }
}
```

**Time Complexity:** O(k * alpha(m*n)) -- k operations, each with near-constant union/find
**Space Complexity:** O(m * n) -- parent and rank arrays for the entire grid

---

<a id="21-longest-consecutive-sequence-dsu-approach-"></a>
## 21. Longest Consecutive Sequence (DSU Approach) 🔥

**Problem:** [LeetCode 128 — Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) . **Related:** [Number of Connected Components (LC 323)](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/)

**Problem Statement:** Given an unsorted array of integers `nums`, return *the length of the longest consecutive elements sequence*. Must run in O(n) time.

**Examples:**
- **Input:** `nums = [100,4,200,1,3,2]` **Output:** `4` (sequence: `[1,2,3,4]`)
- **Input:** `nums = [0,3,7,2,5,8,1,6,0,4]` **Output:** `9`

> **Note:** The canonical O(n) solution uses HashSet (covered in `07_Hashing.md`). The DSU approach below achieves O(n × α(n)) ≈ O(n) and demonstrates how union-find can model sequence grouping — valuable to know as an alternative for interviewers who ask "solve it a different way."

> **Key Insight (DSU):** Deduplicate numbers and map each to a DSU index. For each number `num`, if `num + 1` also exists, union them — they belong to the same consecutive run. Track component sizes and return the maximum.

**Algorithm:**
1. Deduplicate `nums` and assign each unique number a DSU index via `HashMap<num, idx>`
2. For each unique number, if `num + 1` exists in the map, union their indices
3. Track component sizes in a `size[]` array; after all unions, return the maximum size among all root nodes

```java
import java.util.*;

public class Test {
    static int[] parent, rank, size;

    public static int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }

    public static void union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) return;
        if (rank[rootA] < rank[rootB]) { int t = rootA; rootA = rootB; rootB = t; }
        parent[rootB] = rootA;
        size[rootA] += size[rootB];
        if (rank[rootA] == rank[rootB]) rank[rootA]++;
    }

    public static int longestConsecutive(int[] nums) {
        if (nums.length == 0) return 0;

        Map<Integer, Integer> numToIdx = new HashMap<>();
        int idx = 0;
        for (int num : nums) {
            if (!numToIdx.containsKey(num)) numToIdx.put(num, idx++);
        }

        int n = numToIdx.size();
        parent = new int[n]; rank = new int[n]; size = new int[n];
        for (int i = 0; i < n; i++) { parent[i] = i; size[i] = 1; }

        for (int num : numToIdx.keySet()) {
            if (numToIdx.containsKey(num + 1)) {
                union(numToIdx.get(num), numToIdx.get(num + 1));
            }
        }

        int maxLen = 0;
        for (int i = 0; i < n; i++) {
            if (find(i) == i) maxLen = Math.max(maxLen, size[i]);
        }
        return maxLen;
    }

    public static void main(String[] args) {
        System.out.println(longestConsecutive(new int[]{100,4,200,1,3,2}));        // 4
        System.out.println(longestConsecutive(new int[]{0,3,7,2,5,8,1,6,0,4}));   // 9
    }
}
```

**Time Complexity:** O(n × α(n)) ≈ O(n) — each number processed once, union/find amortized O(1)  
**Space Complexity:** O(n) — for parent, rank, size arrays and the number-to-index map

> 💡 **Interview note:** Prefer the HashSet approach in interviews (simpler, strictly O(n)). Mention DSU if the interviewer asks for an alternative, or if the problem is an online/streaming variant where numbers arrive one at a time.

---

<a id="22-quick-reference--all-practice-problems"></a>
## 22. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode** and **GeeksforGeeks** problem referenced in this document, organized by topic with difficulty and relevance.

### 🟢 Basic Union-Find

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 6 | [Number of Provinces](https://leetcode.com/problems/number-of-provinces/) | LC | 🟡 Medium | [§6](#6-number-of-provinces-) | 🔥 High |
| 7 | [Find if Path Exists in Graph](https://leetcode.com/problems/find-if-path-exists-in-graph/) | LC | 🟢 Easy | [§7](#7-find-if-path-exists-in-graph-) | ⭐ Medium |
| 18 | [Detect Cycle using DSU](https://www.geeksforgeeks.org/problems/detect-cycle-using-dsu/1) | GFG | 🟢 Easy | [§18](#18-detect-cycle-in-undirected-graph-gfg-) | 🔥 High |

### 🔵 Graph Connectivity

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 8 | [Redundant Connection](https://leetcode.com/problems/redundant-connection/) | LC | 🟡 Medium | [§8](#8-redundant-connection-) | 🔥 High |
| 9 | [Accounts Merge](https://leetcode.com/problems/accounts-merge/) | LC | 🟡 Medium | [§9](#9-accounts-merge-) | 🔥 High |
| 10 | [Make Network Connected](https://leetcode.com/problems/number-of-operations-to-make-network-connected/) | LC | 🟡 Medium | [§10](#10-number-of-operations-to-make-network-connected-) | 🔥 High |
| 11 | [Graph Valid Tree](https://leetcode.com/problems/graph-valid-tree/) | LC | 🟡 Medium | [§11](#11-graph-valid-tree-) | 🔥 High |
| 12 | [Equality Equations](https://leetcode.com/problems/satisfiability-of-equality-equations/) | LC | 🟡 Medium | [§12](#12-satisfiability-of-equality-equations-) | ⭐ Medium |

### 🟡 MST and Edge Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 13 | [Min Cost to Connect All Points](https://leetcode.com/problems/min-cost-to-connect-all-points/) | LC | 🟡 Medium | [§13](#13-min-cost-to-connect-all-points-) | 🔥 High |
| 14 | [Smallest String With Swaps](https://leetcode.com/problems/smallest-string-with-swaps/) | LC | 🟡 Medium | [§14](#14-smallest-string-with-swaps-) | ⭐ Medium |
| 19 | [Kruskal's MST](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1) | GFG | 🟡 Medium | [§19](#19-kruskals-mst-algorithm-gfg-) | 🔥 High |

### 🔴 Advanced Union-Find Applications

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 15 | [Most Stones Removed](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/) | LC | 🟡 Medium | [§15](#15-most-stones-removed-with-same-row-or-column-) | 🔥 High |
| 16 | [Swim in Rising Water](https://leetcode.com/problems/swim-in-rising-water/) | LC | 🔴 Hard | [§16](#16-swim-in-rising-water-) | 🔥 High |
| 17 | [Largest Component by Common Factor](https://leetcode.com/problems/largest-component-size-by-common-factor/) | LC | 🔴 Hard | [§17](#17-largest-component-size-by-common-factor-) | ⭐ Medium |
| 20 | [Number of Islands II](https://www.geeksforgeeks.org/problems/number-of-islands/1) | GFG | 🔴 Hard | [§20](#20-number-of-islands-ii-gfg--lc-premium-) | 🔥 High |

### 🔗 B75 — Alternate DSU Approach

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 21 | [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | LC | 🟡 Medium | [§21](#21-longest-consecutive-sequence-dsu-approach-) | 🔥 High |

---

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  :  2 problems  ███░░░░░░░░░░░░░░░░░░░░░░░  (13%)
🟡 Medium        : 11 problems  ██████████████████░░░░░░░░  (69%)
🔴 Hard          :  3 problems  █████░░░░░░░░░░░░░░░░░░░░░  (19%)
─────────────────────────────
📌 Total         : 16 problems
🔗 LeetCode      : 13 problems
🔗 GeeksforGeeks :  3 problems
```

> 💡 **Tip:** Start with 🟢 Easy problems to build fundamentals, then progress to 🟡 Medium. The 🔴 Hard problems are frequently asked in **FAANG** interviews.

---

<a id="23-section-coverage-tracker"></a>