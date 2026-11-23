# 🕸️ Graph — Data Structures & Algorithms

> 🎯 **Graph Data Structure** — A graph is a data structure made of nodes (or vertices) and edges. Each edge connects a pair of nodes. Graphs show relationships between things. This makes them a good fit for networks, such as social networks, transport systems, and the Internet. Graphs come in several kinds: directed, undirected, weighted, and unweighted. Each kind suits different problems.

### ⚡ Time Complexity at a Glance

| Algorithm | Time | Space | Notes |
|:---|:---:|:---:|:---|
| 🔍 **BFS / DFS Traversal** | `O(V + E)` | `O(V)` | V = vertices, E = edges |
| 🗺️ **Dijkstra's (Min Heap)** | `O((V + E) log V)` | `O(V)` | Non-negative weights only |
| ❌️ **Bellman-Ford** | `O(V · E)` | `O(V)` | Handles negative weights |
| 📊 **Topological Sort** | `O(V + E)` | `O(V)` | Only on DAGs |
| 🌲 **Prim's MST (Min Heap)** | `O((V + E) log V)` | `O(V + E)` | Greedy; heap version works well for sparse graphs |
| 🌲 **Kruskal's MST** | `O(E log E)` | `O(V)` | Uses Union-Find |
| 🔁 **Kosaraju's SCC** | `O(V + E)` | `O(V)` | Two DFS passes |

---

> ### ⚡ Formula Quick-Reference
>
> *These are facts to remember, not problems. Look at them daily until you know them without thinking.*
>
> | # | Fact | Value | Trap |  
> |:---:|:---|:---:|:---|  
> | 1 | Adjacency **list** space | `O(V + E)` | not `O(V·E)` |  
> | 2 | Adjacency **matrix** space | `O(V²)` | full grid, does not depend on edge count |  
> | 3 | **BFS / DFS** time (adj list) | `O(V + E)` | it is a **sum**, never `V·E` |  
> | 4 | BFS / DFS time (adj **matrix**) | `O(V²)` | scan a length-V row per vertex |  
> | 5 | **Undirected** max edges | `V(V−1)/2` | = `C(V,2)`; ÷2 because the pair is unordered |  
> | 6 | **Directed** max edges | `V(V−1)` | ordered pair → no ÷2 |  
> | 7 | Degree sums | `Σ in-deg = Σ out-deg = E` | each sum equals E on its own |
>
> **Hooks:** *list = V+E, matrix = V²* (covers cards 1–4). *Undirected = choose-2 = V(V−1)/2; directed = ×2.* Sparse graph (E ≪ V²) → use the **list**.

---

```mermaid
graph TD
    I[Applications] --> J[Social Networks]
    I --> K[Transportation]
    I --> L[Internet Routing]
    I --> M[Recommendation Systems]
    
    classDef root fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef node fill:#0891B2,stroke:#0891B2,color:#fff

    class I root
    class J,K,L,M node
```

Graph (G) = (V, E)  
Vertices (V) = { v₁, v₂, v₃, v₄, v₅ }  
Edges (E) = { (v₁, v₂), (v₁, v₃), (v₂, v₄), (v₃, v₄), (v₃, v₅), (v₄, v₅) }

**Visual Representation:**
```text
      v1 ──────── v3
      │           │ ╲
      │           │  ╲
      │           │   v5
      │           │  ╱
      │           │ ╱
      v2 ──────── v4
```

---

> ### 🎯 Interview Relevance Guide — Theory Sections
>
> #### 🔥🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**Graph Representation**](#5-graph-representation) | Must know the pros and cons of adjacency list vs matrix |  
> | [**BFS**](#7-breadth-first-search-bfs) | Core traversal — used in shortest path, level order, connected components |  
> | [**DFS**](#11-depth-first-search-dfs) | Core traversal — base of cycle detection, topological sort, SCCs |  
> | [**Grid Patterns**](#13-grid-graph-patterns) | Flood fill, multi-source BFS, boundary BFS — the graph problems asked most often |  
> | [**Shortest Path in Unweighted Graph**](#17-shortest-path-in-an-unweighted-graph) | BFS distance — the base of Word Ladder, Rotting Oranges, LC 1091 |  
> | [**Cycle Detection (Undirected)**](#19-detect-cycle-in-undirected-graph) | Classic problem — tracking the parent node is the key idea |  
> | [**Cycle Detection (Directed)**](#20-detect-cycle-in-a-directed-graph-dfs-based) | Recursion-stack approach — asked often |  
> | [**Topological Sorting (Kahn's BFS)**](#21-topological-sorting-kahns-bfs-based-algorithm) and [**Kahn's cycle check**](#23-detect-cycle-in-a-directed-graph-kahns-bfs-based) | Dependency order — LC 207 / 210 Course Schedule |  
> | [**Dijkstra's Algorithm**](#26-dijkstras-shortest-path-algorithm) | Single-source shortest path with weights — very common |
>
> #### 🔥 Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**Application of BFS**](#10-application-of-bfs) | Know the list of uses — no code to write |  
> | [**Topological Sort (DFS Based)**](#24-topological-sorting-dfs-based-algorithm) | Another approach — know the stack-based idea |  
> | [**MST**](#30-minimum-spanning-tree), [**Prim's**](#31-prims-algorithm), [**Kruskal's**](#32-kruskals-algorithm--minimum-spanning-tree) | Know the greedy cut property — LC 1584 uses it |  
> | [**Bellman-Ford Algorithm**](#28-bellman-ford-algorithm) | Handles negative weights — LC 787 builds on it |
>
> #### ⚡ Occasional (Know the Idea)
>
> | Section | Why |  
> |:---|:---|  
> | [**Shortest Path in DAG**](#25-shortest-path-in-dag) | Topological sort + relaxation — rarely asked alone |  
> | [**Kosaraju's Algorithm**](#33-kosarajus-algorithm--strongly-connected-components) | SCCs are rare in interviews — know the 3 steps |  
> | [**Bridges in Graph**](#35-bridges-in-graph) | LC 1192 Critical Connections is a known Hard problem — know the `low[v] > disc[u]` rule |
>
> #### 💤 Safe to Skip (Low Interview Value)
>
> | Section | Why |  
> |:---|:---|  
> | **Prim's/Dijkstra's naive O(V²) implementations** | Just know the heap-based O(E log V) version |  
> | [**Applications of DFS**](#12-applications-of-dfs) | Just know DFS is used for cycle detection, topological sort, path finding |  
> | [**Articulation Points**](#34-articulation-points) | Rare — learn Bridges first; the rule is almost the same |  
> | [**Tarjan's Algorithm**](#36-tarjans-algorithm--strongly-connected-components) | A one-pass version of Kosaraju — very rarely asked |
>
> 💡 **About 60% of the theory is interview-relevant.** Focus on **BFS/DFS**, **grid patterns**, **cycle detection**, **topological sorting** and **Dijkstra**. Skip the O(V²) versions, Articulation Points and Tarjan. Use the time you save on **graph problem practice**.

---

## 1. 📑 Table of Contents 💤

#### 📚 Fundamentals
- [2. Directed vs Undirected Graph 🔥🔥](#2-directed-vs-undirected-graph)
- [3. Graph Terms 🔥🔥](#3-graph-terms)
- [4. Weighted and Unweighted Graphs 🔥🔥](#4-weighted-and-unweighted-graphs)
- [5. Graph Representation 🔥🔥](#5-graph-representation)
  - [Adjacency Matrix](#1-adjacency-matrix)
  - [Adjacency List](#2-adjacency-list)
- [6. Adjacency List Implementation in Java 🔥🔥](#6-adjacency-list-implementation-in-java)

#### 🟢 Core Traversal
- [7. Breadth First Search (BFS) 🔥🔥](#7-breadth-first-search-bfs)
- [8. LC 133 — Clone Graph 🔥🔥](#lc-133-clone-graph)
- [9. Counting Connected Components in an Undirected Graph 🔥🔥](#9-counting-connected-components-in-an-undirected-graph)
  - [↳ 9.a LC 2685 — Count the Number of Complete Components 🔥](#lc-2685-count-complete-components)
- [10. Application of BFS 🔥](#10-application-of-bfs)
- [11. Depth First Search (DFS) 🔥🔥](#11-depth-first-search-dfs)
- [12. Applications of DFS 💤](#12-applications-of-dfs)
- [13. Grid Graph Patterns — Intro: A Grid is a Graph 🔥🔥](#13-grid-graph-patterns)
- [14. Grid Pattern 1 — Flood Fill 🔥🔥](#14-grid-pattern-1-flood-fill)
  - [↳ 14.a LC 200 — Number of Islands 🔥🔥](#lc-200-number-of-islands)
  - [↳ 14.b LC 695 — Max Area of Island 🔥](#lc-695-max-area-of-island)
  - [↳ 14.c — Related Flood Fill Problems (Practice Set) 🔥](#14c-related-flood-fill-problems)
- [15. Grid Pattern 2 — Multi-Source BFS 🔥🔥](#15-grid-pattern-2-multi-source-bfs)
  - [↳ 15.a LC 994 — Rotting Oranges 🔥🔥](#lc-994-rotting-oranges)
  - [↳ 15.b — Related Multi-Source BFS Problems (Practice Set) 🔥](#15b-related-multi-source-bfs-problems)
- [16. Grid Pattern 3 — Boundary BFS 🔥](#16-grid-pattern-3-boundary-bfs)
  - [↳ 16.a LC 130 — Surrounded Regions 🔥](#lc-130-surrounded-regions)
  - [↳ 16.b LC 417 — Pacific Atlantic Water Flow 🔥🔥](#lc-417-pacific-atlantic)
  - [↳ 16.c — Related Boundary BFS Problems (Practice Set) 🔥](#16c-related-boundary-bfs-problems)

#### 🔵 Paths & Cycle Detection
- [17. Shortest Path in an Unweighted Graph 🔥🔥](#17-shortest-path-in-an-unweighted-graph)
- [18. LC 127 — Word Ladder 🔥🔥](#lc-127-word-ladder)
- [19. Detect Cycle in Undirected Graph 🔥🔥](#19-detect-cycle-in-undirected-graph)
- [20. Detect Cycle in a Directed Graph (DFS Based) 🔥🔥](#20-detect-cycle-in-a-directed-graph-dfs-based)

#### 🟡 Topological Sort & DAG
- [21. Topological Sorting (Kahn's BFS Based Algorithm) 🔥🔥](#21-topological-sorting-kahns-bfs-based-algorithm)
- [22. LC 269 — Alien Dictionary 🔥](#lc-269-alien-dictionary)
- [23. Detect Cycle in a Directed Graph (Kahn's BFS Based) 🔥🔥](#23-detect-cycle-in-a-directed-graph-kahns-bfs-based)
  - [↳ 23.a LC 802 — Find Eventual Safe States 🔥](#lc-802-eventual-safe-states)
- [24. Topological Sorting (DFS Based Algorithm) 🔥](#24-topological-sorting-dfs-based-algorithm)
- [25. Shortest Path in DAG ⚡](#25-shortest-path-in-dag)
  - [↳ 25.a LC 1462 — Course Schedule IV ⚡](#lc-1462-course-schedule-iv)
  - [↳ 25.b LC 2115 — Find All Possible Recipes ⚡](#lc-2115-find-all-possible-recipes)

#### 🔴 Advanced Algorithms
- [26. Dijkstra's Shortest Path Algorithm 🔥🔥](#26-dijkstras-shortest-path-algorithm)
- [27. LC 743 — Network Delay Time 🔥](#lc-743-network-delay-time)
- [28. Bellman-Ford Algorithm 🔥](#28-bellman-ford-algorithm)
- [29. LC 787 — Cheapest Flights Within K Stops 🔥](#lc-787-cheapest-flights)
- [30. Minimum Spanning Tree (MST) 🔥](#30-minimum-spanning-tree)
- [31. Prim's Algorithm 🔥](#31-prims-algorithm)
- [32. Kruskal's Algorithm — Minimum Spanning Tree 🔥](#32-kruskals-algorithm--minimum-spanning-tree)
- [33. Kosaraju's Algorithm — Strongly Connected Components ⚡](#33-kosarajus-algorithm--strongly-connected-components)
- [34. Articulation Points 💤](#34-articulation-points)
- [35. Bridges in Graph ⚡](#35-bridges-in-graph)
  - [↳ 35.a LC 1192 — Critical Connections in a Network ⚡](#lc-1192-critical-connections)
- [36. Tarjan's Algorithm — Strongly Connected Components 💤](#36-tarjans-algorithm--strongly-connected-components)

#### 🅖 Optional — Google-Tier Only
- [37. Google-Tier Extras — Skip Unless You're Targeting Google 💤](#37-google-tier-extras)
  - [↳ 37.a LC 1203 — Sort Items by Groups 💤](#lc-1203-sort-items-by-groups)

#### 📊 Reference

---

<a id="2-directed-vs-undirected-graph"></a>
## 2. Directed vs Undirected Graph 🔥🔥

```mermaid
graph TD
    A[Graph Types] --> B[Directed Graph]
    A --> C[Undirected Graph]
    A --> D[Weighted Graph]
    A --> E[Unweighted Graph]
    
    classDef root fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef directed fill:#DC2626,stroke:#DC2626,color:#fff
    classDef undirected fill:#059669,stroke:#059669,color:#fff
    classDef weighted fill:#D97706,stroke:#D97706,color:#fff
    classDef unweighted fill:#0891B2,stroke:#0891B2,color:#fff

    class A root
    class B directed
    class C undirected
    class D weighted
    class E unweighted
```

### Directed Graph (Digraph)

1. **Definition**: A graph where edges have a direction, shown by arrows.
2. **Edges**: Written as ordered pairs (u, v). The pair means a direction from vertex u to vertex v.
3. **Representation**:
   - **Adjacency List**: Each vertex points to a list of its outgoing edges.
   - **Adjacency Matrix**: A matrix where `A[i][j] = 1` means a directed edge from vertex i to vertex j.
4. **Applications**:
   - Modelling one-way streets in a city.
   - Representing dependencies in task scheduling.
   - Showing state changes in finite state machines.

**Visual Representation:**
```text
         v1 ───────▶ v2
          │          │
          │          │
          ▼          ▼
         v4 ◀─────── v3
```

### Undirected Graph

1. **Definition**: A graph where edges have no direction.
2. **Edges**: Written as unordered pairs {u, v}. The pair means a connection between u and v in both directions.
3. **Representation**:
   - **Adjacency List**: Each vertex points to a list of all its neighbouring vertices.
   - **Adjacency Matrix**: A symmetric matrix where `A[i][j] = 1` means an edge between vertex i and vertex j.
4. **Applications**:
   - Modelling two-way streets in a city.
   - Representing social networks where connections are mutual.
   - Showing electrical circuits with undirected connections.

**Visual Representation:**
```text
         v1 ──────── v2
         │          ╱
         │        ╱
         │      ╱
         v4 ──────── v3
```

📊 **Key Differences**

- **Edge Direction**: Directed graphs have edges with directions. Undirected graphs have edges without directions.
- **Traversal**: In directed graphs, you can only follow an edge in its direction. In undirected graphs, you can follow an edge in both directions.
- **Representation**: Directed graphs must store the direction in their data structure. Undirected graphs only store the connection.

💡 **Practical Example**

- **Directed Graph**: Use a digraph for course prerequisites. Each arrow points from a prerequisite to the course that depends on it.
- **Undirected Graph**: Use an undirected graph for a friendship network. Each edge means a mutual friendship.

### Degree of Vertices in Directed and Undirected Graphs

#### Undirected Graph

📐 The degree of a vertex is the number of edges connected to it. Each edge adds 1 to the degree of both vertices it connects.

**Visual Representation:**
```text
         v1 ──────── v2
         │          ╱
         │        ╱
         │      ╱
         v3 ──────── v4
```

**Degrees:**
- v1: 2 (connected to v2 and v3)
- v2: 2 (connected to v1 and v3)
- v3: 3 (connected to v1, v2, and v4)
- v4: 1 (connected to v3)

**Formulas:**
- Sum of degrees = 2 × |E|
- Maximum number of edges = (|V| × (|V| – 1)) / 2

#### Directed Graph

📐 - **In-Degree**: The number of edges coming into a vertex.
- **Out-Degree**: The number of edges going out from a vertex.

**Visual Representation:**
```text
         v1 ───────▶ v2
          │          │
          │          │
          ▼          ▼
         v4 ◀─────── v3
```

**In-Degree and Out-Degree:**
- v1: In-Degree = 0, Out-Degree = 2 (edges to v2 and v4)
- v2: In-Degree = 1, Out-Degree = 1 (edge from v1, edge to v3)
- v3: In-Degree = 1, Out-Degree = 1 (edge from v2, edge to v4)
- v4: In-Degree = 2, Out-Degree = 0 (edges from v1 and v3)

**Formulas:**
- Sum of indegrees = |E|
- Sum of outdegrees = |E|
- Maximum number of edges = |V| × (|V| – 1)

<img src="img/graph_directed_vs_undirected.png" alt="Directed vs undirected graph — degree and edge direction comparison" width="550">

---

<a id="3-graph-terms"></a>
## 3. Graph Terms 🔥🔥

- **Walk**: A sequence of vertices and edges. Each edge joins the vertex before it and the vertex after it in the sequence (the edges are connected). Example: v1 → v2 → v4 → v2. The sequence v1 → v5 is not a walk, because there is no direct edge between v1 and v5.
- **Path**: A walk with no repeated vertices or edges. Example: in the graph below, a path could be v1 → v2 → v4.
- **Cyclic Graph**: A graph that has at least one cycle. A cycle is a closed path with no repeated edges or vertices, except the start/end vertex. Example: in the graph below, v1 → v2 → v4 → v3 → v1 is a cycle.
- **Acyclic Graph**: A graph with no cycles. Example: remove an edge from the cyclic graph so that no cycle is left.

**Visual Representation:**
```text
      v1 ──────── v3
      │           │ ╲
      │           │  ╲
      │           │   v5
      │           │  ╱
      │           │ ╱
      v2 ──────── v4
```

**Examples in the Graph:**
- **Walk**: 
  - `v1 → v2 → v4 → v3 → v1` (Closed walk, starts and ends at the same vertex)
  - `v1 → v3 → v5 → v4 → v2` (Open walk)
  - `v1 → v2 → v1 → v3` (Vertices and edges can be repeated)
- **Path**: 
  - `v1 → v2 → v4` 
  - `v1 → v3 → v5 → v4`
  - `v2 → v4 → v3` (No repeated vertices or edges)
- **Cyclic Graph**: v1 → v2 → v4 → v3 → v1
- **Acyclic path**: v1 → v2 → v4 → v3 — this path has no cycle. The graph itself is still cyclic. An acyclic graph has no cycle anywhere (see the examples below).

More examples of cyclic and acyclic graphs follow.

1. **Cyclic Graph**: A graph that has a walk that begins and ends at the same vertex.

**Cyclic Undirected Graph:**
```text
   v1
  ╱  ╲
v2 ── v3
```

**Cyclic Directed Graph:**
```text
v1 ───────▶ v2
 ▲         ╱
  ╲       ╱
   ╲     ▼
      v3
```

2. **Acyclic Graph**: A graph with no cycles.

**Undirected Acyclic Graph:**
```text
   v1
  ╱  ╲
v2    v3
```

**Directed Acyclic Graph (DAG):**
```text
v1 ───────▶ v2
 │          │
 │          │
 ▼          ▼
v3 ───────▶ v4
```

<img src="img/graph_terminology_reference.png" alt="Graph terminology reference — vertex, edge, path, cycle, degree" width="550">

---

<a id="4-weighted-and-unweighted-graphs"></a>
## 4. Weighted and Unweighted Graphs 🔥🔥

### Weighted Graphs

⚖️ Each edge has a number, called a weight. Purpose: the weight shows the cost, distance, or capacity between vertices.

**Visual Representation:**
```text
           10
        v1 ─── v2
        │      │ ╲ 5
     20 │      │  ╲
        │   50 │   v5
        │      │  ╱
        v4 ─── v3 ╱ 60
           40
```

The numbers on the edges are the weights. 📋 Applications: Shortest path algorithms (e.g., Dijkstra's), network routing, and resource allocation.

### Unweighted Graphs

🔗 Edges have no weights. They only show the connection between vertices. Purpose: show relationships that have no cost or distance.

**Visual Representation:**
```text
        v1 ─── v2
        │      │ ╲
        │      │  ╲
        │      │   v5
        │      │  ╱
        v4 ─── v3 ╱
```

All edges are treated equally. 📋 Applications: Social networks, basic connectivity, and simple relationship maps.

<img src="img/graph_weighted_vs_unweighted.png" alt="Weighted vs unweighted graph — shortest v4→v5 by Dijkstra (cost 35) vs BFS (2 edges)" width="550">

---

<a id="5-graph-representation"></a>
## 5. Graph Representation 🔥🔥

💻 You can store a graph in several ways. The best way depends on the use case and on speed and memory needs. These are the most common methods:

<img src="img/adj_matrix_list.png" alt="Adjacency Matrix vs Adjacency List" width="550">

1. Adjacency Matrix
2. Adjacency List

```mermaid
graph TD
    F[Graph Representation] --> G[Adjacency Matrix]
    F --> H[Adjacency List]
    
    classDef root fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef node fill:#0891B2,stroke:#0891B2,color:#fff

    class F root
    class G,H node
```

<a id="1-adjacency-matrix"></a>
### 1. Adjacency Matrix

📊 Adjacency Matrix: A 2D array. The cell at row (i) and column (j) shows whether an edge exists between vertices (i) and (j). It may also hold the weight.

**Structure:**
- **Undirected Graph**: Symmetric matrix.
- **Directed Graph**: Asymmetric matrix.

**Undirected Graph Example:**

**Visual Representation:**
```text
       0
      │ ╲
      │  2 ── 3
      │ ╱
       1
```

**Adjacency Matrix:**

|     | 0 | 1 | 2 | 3 |
|-----|---|---|---|---|
| **0** | 0 | 1 | 1 | 0 |
| **1** | 1 | 0 | 1 | 0 |
| **2** | 1 | 1 | 0 | 1 |
| **3** | 0 | 0 | 1 | 0 |

**How to handle vertices with any kind of name?**

**Visual Representation:**
```text
     ABC
      │ ╲
      │  CDE ────── EFG
      │ ╱
     BCD
```

For an efficient version, you also need one hash table h for the reverse mapping:
- h{ABC} = 0
- h{BCD} = 1
- h{CDE} = 2
- h{EFG} = 3

**Adjacency Matrix:**

|     | 0 | 1 | 2 | 3 |
|-----|---|---|---|---|
| **0** | 0 | 1 | 1 | 0 |
| **1** | 1 | 0 | 1 | 0 |
| **2** | 1 | 1 | 0 | 1 |
| **3** | 0 | 0 | 1 | 0 |

Note: this is a symmetric matrix. For an undirected graph, the lower triangle (without the diagonal) is always the mirror image of the upper triangle (without the diagonal).

**Directed Graph Example:**

**Visual Representation:**

<img src="img/directed_graph.png" alt="Directed Graph Example" width="350">

**Adjacency Matrix:**

|     | 0 | 1 | 2 | 3 |
|-----|---|---|---|---|
| **0** | 0 | 1 | 1 | 0 |
| **1** | 0 | 0 | 1 | 0 |
| **2** | 0 | 0 | 0 | 1 |
| **3** | 0 | 0 | 0 | 0 |

Note: this is not a symmetric matrix. For a directed graph, the lower triangle (without the diagonal) might or might not be the mirror image of the upper triangle (without the diagonal).

📋 **Properties of Adjacency Matrix Representation**

- **Space Required**: Θ(v × v)
- **Operations**:

| Operation | Time Complexity | Description |
| :--- | :--- | :--- |
| Check if `u` and `v` are adjacent | Θ(1) | Check `matrix[u][v] == 1` |
| Find all vertices adjacent to `u` | Θ(V) | Go through the row and find the columns where the value is `1` |
| Find the degree of `u` | Θ(V) | Go through the row and count the `1`s |
| Add/Remove an Edge | Θ(1) | Just add or remove the entry in the matrix |
| Add/Remove a Vertex | Θ(V²) | Because a whole new matrix must be created |

**Example:**

**Visual Representation:**
```text
       0
      ╱ ╲
     1 ── 2
         ╱
       3
```

**Adjacency Matrix:**

|     | 0 | 1 | 2 | 3 |
|-----|---|---|---|---|
| **0** | 0 | 1 | 1 | 0 |
| **1** | 1 | 0 | 1 | 0 |
| **2** | 1 | 1 | 0 | 1 |
| **3** | 0 | 0 | 1 | 0 |

💡 The adjacency matrix stores both 0 (not connected) and 1 (connected). This costs extra space. Instead, the adjacency list stores only the connected vertices.

<a id="2-adjacency-list"></a>
### 2. Adjacency List

📋 An array of lists. The array index is a vertex. Each element in its list is a vertex it connects to.

**Structure:**
- **Undirected Graph**: Each edge is represented twice.
- **Directed Graph**: Each edge is represented once.

**Undirected Graph Example:**

**Visual Representation:**
```text
       0
      ╱ ╲
     1 ── 2
         ╱
       3
```

**Adjacency List:**
- 0: [1, 2]
- 1: [0, 2]
- 2: [0, 1, 3]
- 3: [2]

An array of lists. The lists are most often stored as:
- Dynamic Sized Arrays
- Linked Lists

**Directed Graph Example:**

**Visual Representation:**
```text
        0 ───────▶ 1
        │          │
        │          │
        ▼          ▼
        2 ◀─────── 3
```

📋 **Adjacency List**: For directed graphs, an adjacency list usually stores the outgoing edges (the edges that point from the vertex to others).
- 0: [1, 2]
- 1: [3]
- 2: [ ]
- 3: [2]

**Space**: Θ(V + E)
- Space for **Undirected**: V + 2×E (2×E because every edge uses 2 cells in the adjacency list).
- Space for **Directed**: V + E

**Operations:**

| Operation | Time Complexity | Description |
| :--- | :--- | :--- |
| Check if there is an edge from `u` to `v` | O(V) | Go through `u`'s list and check |
| Find all adjacent of `u` | Θ(degree(u)) | Go through `u`'s list |
| Find the degree of `u` | Θ(1) | Return the size of `u`'s list |
| Add an edge | Θ(1) | Just append the item to the list |
| Remove an edge | O(V) | Search for the item and remove it from all adjacent lists |

---

<a id="6-adjacency-list-implementation-in-java"></a>
## 6. Adjacency List Implementation in Java 🔥🔥

**Visual Representation:**
```text
       0
      ╱ ╲
     1   2
      ╲ ╱
       3
```

**Adjacency List:**
- 0: [1, 2]
- 1: [0, 3]
- 2: [0, 3]
- 3: [1, 2]

```java
import java.util.ArrayList;

public class Test {
    public static void main(String[] args) {
        int vertices = 4; // optional
        ArrayList<ArrayList<Integer>> adj = new ArrayList<ArrayList<Integer>>(vertices);

        for (int i = 0; i < vertices; i++) {
            adj.add(new ArrayList<>());
        }

        addEdge(adj, 0, 1);
        addEdge(adj, 0, 2);
        addEdge(adj, 1, 3);
        addEdge(adj, 2, 3);

        printGraph(adj);
    }

    private static void printGraph(ArrayList<ArrayList<Integer>> adj) {
        for (int i = 0; i < adj.size(); i++) {
            System.out.print(i + " -> ");
            for (int j = 0; j < adj.get(i).size(); j++) {
                System.out.print(adj.get(i).get(j) + " ");
            }
            System.out.println();
        }
    }

    private static void addEdge(ArrayList<ArrayList<Integer>> adj, int u, int v) {
        adj.get(u).add(v);
        adj.get(v).add(u);  // since the graph is undirected
    }
}
```

Note: For an adjacency list, you can use an ArrayList of ArrayList or an ArrayList of LinkedList.

📊 **Comparison of Adjacency List and Adjacency Matrix**

| **Property** | **Adjacency List** | **Adjacency Matrix** |
| :--- | :--- | :--- |
| **Memory** | Θ(V + E) | Θ(V × V) |
| **Check if there is an edge from u to v** | O(V) | Θ(1) |
| **Find all adjacent of u** | Θ(degree(u)) | Θ(V) |
| **Add an Edge** | Θ(1) | Θ(1) |
| **Remove an Edge** | O(V) | Θ(1) |
| **Max Edge Count** (same for both) | undirected: E ≤ V * (V – 1) / 2 · directed: E ≤ V * (V – 1) | undirected: E ≤ V * (V – 1) / 2 · directed: E ≤ V * (V – 1) |

Sparse Graph: a graph with fewer edges.   
Dense Graph: a graph with more edges.

<img src="img/sparse_dense.png" alt="Sparse vs Dense Graph" width="550">

Most real-world problems use sparse graphs. Examples are social networks, web pages and city road networks.

- In road networks, only a few roads connect each city to other cities.
- In social networks, there are billions of people. Each person has only about 500-1000 connections, like friends and family.

Because of this, the adjacency list uses less space than the adjacency matrix.

---

<a id="7-breadth-first-search-bfs"></a>
## 7. Breadth First Search (BFS) 🔥🔥

> 🔗 **Practice:** [BFS of Graph](https://www.geeksforgeeks.org/problems/bfs-traversal-of-graph/1) — GFG | Easy 🔥

🔍 **Problem Statement:** Given an undirected graph and a source vertex 's', print BFS from the given source.

**Input:**
```text
     0
   ╱   ╲
  1     2
 ╱ ╲   ╱ ╲
3   4 5   6
```

s = 0  
**Output:** 0 1 2 3 4 5 6

Imagine you are at 0. Vertices 1 and 2 are your friends. Vertices 3 and 4 are friends of 1, and so on. First, print your friends (in any order). Then print your friends' friends, then their friends, and so on.

**Input:**
```text
    0
  ╱ │ ╲
 1  │  2
  ╲ │ ╱
    3
```

s = 0  
**Output:** 0 1 2 3

**Input:**
```text
    0
  ╱ │ ╲
 1  │  2
 │  │  │
 3  │  4
  ╲ │ ╱
    5
```

s = 0  
**Output:** 0 1 2 5 3 4  
0 has friends 1, 2, and 5. 1 has 3, and 2 has 4.

Steps for BFS:

1. **Initialize Structures** :
    * Create a queue to keep track of vertices to visit.
    * Create an array/set/list to keep track of visited vertices.
2. **Start with the Source Vertex** :
    * Add the source vertex `s` to the queue.
    * Mark the source vertex `s` as visited.
3. **Process the Queue** :
    * While the queue is not empty, repeat the following:
        1. **Dequeue** a vertex `v` from the front of the queue.
        2. Print or store the dequeued vertex `v`.
        3. For each adjacent vertex `u` of `v`:
            * If `u` has not been visited, mark it as visited and enqueue it.

> 💡 **Interview Tip:** When implementing a `Queue` in Java, **`ArrayDeque` is strongly preferred over `LinkedList`**. `ArrayDeque` uses a resizable array inside. So it has much better cache locality. It also avoids the memory cost of one Node object per element, which `LinkedList` has.

```java
private static void BFS(ArrayList<ArrayList<Integer>> adj, int vertices, int source) {
    boolean[] visited = new boolean[vertices + 1];
    Queue<Integer> q = new ArrayDeque<>();

    q.offer(source);
    visited[source] = true;

    while (!q.isEmpty()) {
        int u = q.poll();
        System.out.print(u + " ");

        for (int v : adj.get(u)) {
            if (!visited[v]) {
                q.offer(v);
                visited[v] = true;
            }
        }
    }
}
```

In main():-
```java
int source = 0;
BFS(adj, vertices, source);
```

🔄 **Second Version: No source is given and the graph may be disconnected.** Example of disconnected graph (This is one graph with 2 components - disconnected):-

```text
  0         4
 ╱ ╲       ╱ ╲
1   2     5 ── 6
 ╲ ╱
  3
```

```java
import java.util.ArrayList;

public class Graph {

    private int vertices;
    ArrayList<ArrayList<Integer>> adjList;

    public Graph(int vertices) {
        this.vertices = vertices;
        adjList = new ArrayList<>(vertices);
        for (int i = 0; i < vertices; i++) {
            adjList.add(new ArrayList<>());
        }
    }

    public void addEdge(int u, int v) {
        adjList.get(u).add(v);
        adjList.get(v).add(u);
    }
}
```

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Queue;

public class Main {
    public static void main(String[] args) {
        int vertices = 7; // 7 vertices, from 0 to 6
        Graph graph = new Graph(vertices);

        // Adding edges to the graph
        graph.addEdge(0, 1);
        graph.addEdge(0, 2);
        graph.addEdge(1, 3);
        graph.addEdge(2, 3);
        graph.addEdge(4, 5);
        graph.addEdge(4, 6);
        graph.addEdge(5, 6);

        // Perform BFS for the entire graph, even if disconnected
        bfsDisconnected(graph.adjList, vertices);
    }

    private static void bfsDisconnected(ArrayList<ArrayList<Integer>> adjList, int vertices) {
        boolean[] visited = new boolean[vertices];
        for (int i = 0; i < vertices; i++) {
            if (!visited[i]) {
                bfs(adjList, i, i, visited);
            }
        }

    }

    private static void bfs(ArrayList<ArrayList<Integer>> adj, int vertices, 
                 int source, boolean[] visited) {
        Queue<Integer> q = new ArrayDeque<>();

        visited[source] = true;
        q.offer(source);

        while (!q.isEmpty()) {
            int u = q.poll();
            System.out.print(u + " ");

            for (int v : adj.get(u)) {
                if (!visited[v]) {
                    visited[v] = true;
                    q.offer(v);
                }
            }
        }
    }
}
```

**⚡ Time Complexity:** O(V + E) — each vertex is enqueued once and each edge is checked once (twice for undirected)  
**💾 Auxiliary Space:** O(V) — `visited[]` plus the queue, which can hold up to V vertices

<img src="img/graph_bfs_dry_run.png" alt="BFS dry run on the disconnected 7-vertex graph — queue and visited at each pop" width="550">

---

<a id="lc-133-clone-graph"></a>
## 8. LC 133 — Clone Graph 🔥🔥

> 🔗 **LeetCode:** [LC 133 — Clone Graph](https://leetcode.com/problems/clone-graph/) | Medium 🔥🔥

**Problem:** Given a reference to a node in a connected undirected graph, return a deep copy (clone) of the graph. Each node has a value and a list of neighbors.

**Approach (BFS + HashMap):**
- Use a `HashMap<Node, Node>` mapping original → clone
- BFS from the start node. For each neighbor, create its clone if you have not seen it yet. Then link it as a neighbor of the current clone.

**⚡ Time Complexity:** O(V + E) — each node and edge visited once  
**💾 Space Complexity:** O(V) — for the hashmap + queue

```java
class Solution {
    public Node cloneGraph(Node node) {
        if (node == null) return null;

        Map<Node, Node> visited = new HashMap<>();
        Queue<Node> q = new ArrayDeque<>();

        visited.put(node, new Node(node.val));
        q.offer(node);

        while (!q.isEmpty()) {
            Node curr = q.poll();
            for (Node neighbor : curr.neighbors) {
                if (!visited.containsKey(neighbor)) {
                    visited.put(neighbor, new Node(neighbor.val));
                    q.offer(neighbor);
                }
                // Link clone of curr to clone of neighbor
                visited.get(curr).neighbors.add(visited.get(neighbor));
            }
        }
        return visited.get(node);
    }
}
```

> 🔑 **Key Insight:** The HashMap has two jobs. It is the "visited" set (it stops you from visiting a node twice). It is also the mapping from original → clone node. Check `visited.containsKey(neighbor)` to decide whether to create a new clone.

**Approach (DFS + HashMap) — preferred in interviews:**

The recursion *is* the traversal. The `HashMap<Node, Node>` (original → clone) has two jobs. It is the visited-set **and** the original→clone lookup.

One rule makes it work: **put the clone into the map as soon as you create it, before you recurse into neighbors.** This order stops the infinite loop on a cycle.

**Steps:**
1. **Null guard** — if `node == null`, return `null`.
2. **Already cloned?** — if `visited.containsKey(node)`, return `visited.get(node)`. This is the base case *and* the cycle-breaker. A neighbor we have already started cloning returns here instead of looping forever.
3. **Create the clone** — `new Node(node.val)` (value only, empty neighbor list for now).
4. **Register it immediately** — `visited.put(node, clone)` **before** recursing. Do this *before* step 5, never after. If you do it after, a cycle back to `node` will not find it in the map and will recurse forever.
5. **Recurse on neighbors** — for each `neighbor`, call `cloneGraph(neighbor)` and add the returned clone to `clone.neighbors`. The recursion creates missing clones. It also returns clones that already exist (via step 2).
6. **Return** the clone.

> 💡 The classic bug is doing step 4 *after* step 5, or forgetting it. The order is: **create → put in map → recurse**. Memorize these three steps. They are the whole problem.

```java
class Solution {
    private Map<Node, Node> visited = new HashMap<>();

    public Node cloneGraph(Node node) {
        if (node == null) return null;
        if (visited.containsKey(node)) return visited.get(node);

        Node clone = new Node(node.val);
        visited.put(node, clone);

        for (Node neighbor : node.neighbors) {
            clone.neighbors.add(cloneGraph(neighbor));
        }
        return clone;
    }
}
```

**⚡ Time Complexity:** O(V + E) — each node is created once (V). Every neighbor list is fully iterated, so the sum of degrees = 2E for an undirected graph (E)  
**💾 Space Complexity:** O(V) — HashMap holds V entries, **plus** O(V) recursion-stack depth in the worst case (deep/path-like graph)

<details>
<summary><b>💡 Insight: Which approach to present in an interview</b></summary>

**Lead with DFS.** The recursion *is* the traversal. The HashMap is both the visited-set and the original→clone map. There is less boilerplate and fewer places to make mistakes under pressure.

- The `if (visited.containsKey(node)) return visited.get(node)` guard is what stops infinite recursion on a **cyclic** graph. Say this line aloud in the interview. Interviewers look for this key idea on Clone Graph.
- Both approaches are **O(V + E)**. Name the one reason to prefer BFS without being asked. This shows you *chose* DFS and did not just pick it by habit:

  > "I'd use DFS here; both are O(V+E). The only reason to prefer BFS is if the graph could be deep enough to overflow the recursion stack — not a problem at LC's ≤100-node constraint, but in production I'd switch to iterative BFS."

---

</details>
<br/>

---

<a id="9-counting-connected-components-in-an-undirected-graph"></a>
## 9. Counting Connected Components in an Undirected Graph 🔥🔥

> 🔗 **Practice:** [Number of Connected Components](https://www.geeksforgeeks.org/problems/number-of-provinces/1) — GFG | Medium 🔥🔥

🔢 **Problem Statement:** Count the number of connected components in an undirected graph. People also ask this question as **the number of islands in a graph.**

**① Setup — one visited array, one counter, then loop the vertices:**

```mermaid
flowchart TD
    A[Start: graph] --> B[Initialize visited array]
    B --> C[count = 0]
    C --> D[For each vertex i]

    classDef start fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A start
    class B,C,D neutral
```

**② Per-vertex body — an unvisited vertex means a brand-new component:**

```mermaid
flowchart TD
    D[For each vertex i] --> E{visited i == false?}
    E -->|Yes| F[count++]
    F --> G[BFS from vertex i]
    G --> H{More vertices?}
    E -->|No| H
    H -->|Yes| D
    H -->|No| I[Return count]

    classDef result fill:#059669,stroke:#059669,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class I result
    class D,E,F,G,H neutral
```

> `D` is the shared loop head. The key idea is in ②. The BFS from `i` marks every vertex reachable from `i` as visited. So the outer loop adds 1 to `count` only once per component.
```text
          0         3            5
         ╱ ╲        │           ╱ ╲
        1 ── 2      4          6   7
                                   │
                                   8
```

<img src="img/connected_components.png" alt="Connected Components Visually" width="550">

```java
public class Main {
    public static void main(String[] args) {
        int vertices = 9;
        Graph graph = new Graph(vertices);

        // Adding edges to the graph
        graph.addEdge(0, 1);
        graph.addEdge(0, 2);
        graph.addEdge(1, 2);
        graph.addEdge(3, 4);
        graph.addEdge(5, 6);
        graph.addEdge(5, 7);
        graph.addEdge(7, 8);

        // Perform BFS for the entire graph, even if disconnected
        System.out.println(countConnectedComponents(graph.adjList, vertices));
    }

    private static int countConnectedComponents(ArrayList<ArrayList<Integer>> adjList, 
                int vertices) {
        boolean[] visited = new boolean[vertices];
        int count = 0;
        for (int i = 0; i < vertices; i++) {
            if (!visited[i]) {
                count++;
                bfs(adjList, i, i, visited);
            }
        }
        return count;
    }

    // bfs()
}
```

**⚡ Time Complexity:** O(V + E) — the outer loop starts BFS only on unvisited vertices, so every vertex and edge is processed once in total  
**💾 Auxiliary Space:** O(V) — `visited[]` plus the BFS queue

<details>
<summary><b>💡 Insight: the GFG input is an edge list — build the adjacency list first</b></summary>

The code above builds its own adjacency list with `addEdge`, so `adj.get(u)` returns vertex `u`'s neighbors. The linked GFG problem **does not** give you that. It gives you an **edge list**: `ArrayList<ArrayList<Integer>> edges`. Each `edges.get(i)` is a single `[u, v]` pair.

Say you loop over it as if it were an adjacency list (`for (int v : edges.get(u))`). This reads *"the u-th edge"*, not *"u's neighbors"*. It throws `IndexOutOfBoundsException` as soon as a vertex id is larger than the number of edges.

**The component-counting skeleton never changes. Only the way you read neighbors changes. Match it to the input format:**

| Input format | `structure.get(u)` returns | What to do |
|---|---|---|
| Adjacency **list** | neighbors of `u` | iterate directly: `for (int v : adj.get(u))` |
| Adjacency **matrix** | row of 0/1 flags | scan columns, test `adj.get(u).get(v) == 1` |
| **Edge list** (GFG here) | the `u`-th *edge* `[a,b]` | **build the adjacency list first**, then traverse |

**GFG-ready solution (edge list → adjacency list → count):**

```java
class Solution {
    int countConnected(int V, ArrayList<ArrayList<Integer>> edges) {
        // 1. build adjacency list from the edge list
        ArrayList<ArrayList<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < V; i++) adj.add(new ArrayList<>());
        for (ArrayList<Integer> e : edges) {
            int u = e.get(0), v = e.get(1);
            adj.get(u).add(v);
            adj.get(v).add(u);          // undirected → both directions
        }

        // 2. count components (same skeleton as above)
        boolean[] visited = new boolean[V];
        int count = 0;
        for (int i = 0; i < V; i++) {
            if (!visited[i]) { count++; bfs(adj, i, visited); }
        }
        return count;
    }

    void bfs(ArrayList<ArrayList<Integer>> adj, int source, boolean[] visited) {
        Deque<Integer> queue = new ArrayDeque<>();
        queue.offer(source);
        visited[source] = true;
        while (!queue.isEmpty()) {
            int u = queue.poll();
            for (int v : adj.get(u)) {           // adj.get(u) = real neighbors
                if (!visited[v]) { visited[v] = true; queue.offer(v); }
            }
        }
    }
}
```

> ⚠️ **Two traps:** (1) Mark `visited` on **enqueue**, not on dequeue, so each node enters the queue once. (2) Use `new boolean[V]`. A `[V+1]` array only hides a logic error if a stray vertex id ≥ V appears.

**⚡ Time Complexity:** O(V + E) — O(E) to build the adjacency list, then one BFS pass  
**💾 Auxiliary Space:** O(V + E) — the adjacency list, plus `visited[]` and the queue

---

</details>
<br/>

---

<a id="lc-2685-count-complete-components"></a>
### 9.a — LC 2685: Count the Number of Complete Components 🔥

> 🔗 **LeetCode:** [LC 2685 — Count the Number of Complete Components](https://leetcode.com/problems/count-the-number-of-complete-components/) | Medium 🟡 — 🔥🔥

🔢 **Problem Statement:** Given `n` vertices (`0…n-1`) and an undirected edge list, return the number of **complete** connected components. A component is *complete* if **every pair** of its vertices is directly connected by an edge. In other words, it is a clique.

📐 **Why this is the natural next step after §9:** the outer loop is *identical*.

- Scan the vertices.
- Start a traversal on each unvisited vertex.
- One traversal = one component.

The only new work is this. The traversal must **measure** the component it just walked, not only count it. That measurement is the idea you can reuse:

| Per-component invariant | What the component is |
|---|---|
| `E == V - 1` (and connected) | a **tree** → LC 261 Graph Valid Tree |
| `E == V * (V-1) / 2` | **complete** (a clique) → **LC 2685, here** |
| *(no invariant — just count)* | plain component count → §9 |

```text
   complete (V=3, E=3)      NOT complete (V=3, E=2)
        0                          3
       ╱ ╲                        ╱ ╲
      1 ─ 2                      4   5      ← 4–5 edge missing
    3 == 3·2/2 ✅              2 != 3·2/2 ❌️
```

```java
class Solution {
    public int countCompleteComponents(int n, int[][] edges) {
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
        for (int[] e : edges) {
            adj.get(e[0]).add(e[1]);
            adj.get(e[1]).add(e[0]);          // undirected → both directions
        }

        boolean[] visited = new boolean[n];
        int count = 0;
        for (int i = 0; i < n; i++) {
            if (!visited[i]) count += bfs(adj, visited, i);   // 1 if complete, else 0
        }
        return count;
    }

    private int bfs(List<List<Integer>> adj, boolean[] visited, int source) {
        Deque<Integer> queue = new ArrayDeque<>();
        queue.offer(source);
        visited[source] = true;
        int nodes = 1, degreeSum = 0;

        while (!queue.isEmpty()) {
            int u = queue.poll();
            for (int v : adj.get(u)) {
                if (!visited[v]) { visited[v] = true; queue.offer(v); nodes++; }
                degreeSum++;                  // count EVERY neighbour, visited or not
            }
        }
        int edges = degreeSum / 2;            // handshake lemma: Σ deg(v) = 2E

        return edges == nodes * (nodes - 1) / 2 ? 1 : 0;
    }
}
```

> ⚠️ **The one trap — where to put `degreeSum++`.** It must sit **outside** the `if (!visited[v])` block.
> - Each node is dequeued exactly once. Then it walks its *full* adjacency list.
> - So the counter adds up to `Σ deg(v) = 2E` (handshake lemma). This is why the code uses `/2`.
> - Put it *inside* the `if`, and you count only the tree edges that found new nodes. That gives `nodes - 1` every time.
> - Then every component looks like a tree, and only components of size 1 pass the completeness test.

⏱️ **Complexity:** **O(V + E)** time, **O(V + E)** space. This is optimal, because you must read all `E` edges at least once. Union-Find (track `size` and `edgeCount` per root, then apply the same invariant) is the usual editorial alternative. It is *not* asymptotically faster: O(E · α(V)).

<details>
<summary><b>💡 Insight: the edge-free alternative — <code>degree == size - 1</code></b></summary>

You can skip edge counting completely. In a complete component of size `k`, **every** vertex is adjacent to the other `k-1` vertices. So:

> A component is complete **iff every vertex in it has `degree == size - 1`.**

Collect the component's vertices first, then verify:

```java
private boolean isComplete(List<List<Integer>> adj, boolean[] visited, int source) {
    List<Integer> component = new ArrayList<>();
    Deque<Integer> queue = new ArrayDeque<>();
    queue.offer(source);
    visited[source] = true;

    while (!queue.isEmpty()) {
        int u = queue.poll();
        component.add(u);
        for (int v : adj.get(u)) {
            if (!visited[v]) { visited[v] = true; queue.offer(v); }
        }
    }

    int size = component.size();
    for (int u : component) {
        if (adj.get(u).size() != size - 1) return false;   // degree check — no edge counting
    }
    return true;
}
```

The time is the same, O(V + E). But you need no handshake-lemma reasoning and no `k(k-1)/2` formula to forget. These are the two places where the edge-counting version goes wrong. Keep this method ready: the degree check works for any *"is this set clique-like?"* question.

---

</details>
<br/>

---

<a id="10-application-of-bfs"></a>
## 10. Application of BFS 🔥

**1.** 📐 **Shortest Path in an Unweighted Graph**
BFS finds the shortest path between two vertices in an unweighted graph. It explores all nodes at the current depth level first. Only then does it move to the next depth level.
> 🗺️ **Use Case:** Finding the shortest path in road networks or mazes.

**2.** 🌐 **Crawler in Search Engines**
Search engines like Google use BFS to crawl web pages. The crawler starts from a set of seed URLs. It visits each URL and extracts the links. It then continues in a breadth-first way.
> 🔎 **Use Case:** Indexing web pages for search engines.

**3.** 🔗 **Peer-to-Peer Networks**
In peer-to-peer (P2P) networks, BFS is used to search for resources. A node sends a query message to its nearest nodes. Those nodes send it to their nearest nodes, and so on.
> 📁 **Use Case:** Flooding search in older file-sharing networks like Gnutella.

**4.** 👥 **Social Networking Search**
BFS is used to find the shortest path or connections between users in a social network. One example is finding degrees of separation.
> 🤝 **Use Case:** Friend suggestions or finding mutual friends.

**5.** 🗑️ **Garbage Collection (Cheney's Algorithm)**
BFS is used in garbage collection to trace live objects. It starts from root nodes and marks all reachable nodes. This makes sure all live data is kept.
> ☕ **Use Case:** Memory management in programming languages like Java and C\#.

**6.** 🔁 **Cycle Detection**
BFS can detect cycles in an undirected graph. It checks if a vertex is visited again during the traversal.
> 🔒 **Use Case:** Checking that a network has no loops (for example, that it is a valid tree).

**7.** 🌊 **Ford-Fulkerson Algorithm**
BFS is used in the Ford-Fulkerson method to find maximum flow in a flow network. It helps to find augmenting paths.
> 🚦 **Use Case:** Network flow optimization, such as in transportation and telecommunication networks.

**8.** 📡 **Broadcasting**
BFS is used to broadcast a message to all nodes in a network. It makes sure the message reaches every node efficiently.
> ⚡ **Use Case:** Spreading information quickly in a network, such as updates in distributed systems.

**① BFS applications — the standard graph-algorithm uses:**

```mermaid
graph LR
    A["🔍 BFS<br/>Applications"]

    subgraph G1["Graph Problems"]
        B["📐 Shortest Path"]
        C["🔁 Cycle Detection"]
        D["🌊 Network Flow"]
    end

    A --> G1

    classDef root fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef node fill:#0891B2,stroke:#0891B2,color:#fff

    class A root
    class B,C,D node
```

**② BFS applications — real-world systems and other uses:**

```mermaid
graph LR
    A["🔍 BFS<br/>Applications"]

    subgraph G2["Real-World Systems"]
        E["🌐 Web Crawling"]
        F["🔗 P2P Networks"]
        G["📡 Broadcasting"]
    end

    subgraph G3["Other Uses"]
        H["👥 Social Networks"]
        I["🗑️ Garbage Collection"]
    end

    A --> G2
    A --> G3

    classDef root fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef node fill:#0891B2,stroke:#0891B2,color:#fff

    class A root
    class E,F,G,H,I node
```

> Same root in both diagrams. ① is what an interviewer asks you to *implement*. ② is what they ask you to *recognise* in a system-design question.

---

<a id="11-depth-first-search-dfs"></a>
## 11. Depth First Search (DFS) 🔥🔥

> 🔗 **Practice:** [DFS of Graph](https://www.geeksforgeeks.org/problems/depth-first-traversal-for-a-graph/1) — GFG | Easy 🔥

📖 **DFS** is a graph traversal algorithm. It explores as far as possible along each branch before backtracking. It is recursive in nature:
- You begin at a source vertex and print it.
- You pick an adjacent vertex and call DFS on it recursively.
- When all vertices reachable from it are processed, you move to the next unvisited adjacent vertex.

> 🔑 **Key Difference from BFS:** BFS explores level by level using a queue. DFS goes deep into one branch first, using recursion (or an explicit stack). DFS is like pre-order traversal of a tree (i.e. root -> left -> right). But it needs a `visited` array to handle cycles and undirected edges.

> 📝 **Note:** A graph can have many valid DFS traversals. The order depends on which adjacent vertex you pick first. By convention, we usually pick the lowest-numbered vertex first.

In tree traversal with DFS, the order is always fixed (for example root -> left -> right). In a graph, a vertex has many adjacent vertices, so the order doesn't matter.

### DFS — Connected Graph with Source

**Algorithm:**
1. Create a visited array and call the recursive DFS helper from the source vertex
2. In the helper, mark the current vertex as visited and print it
3. For each unvisited adjacent vertex, recursively call DFS to explore that branch fully before backtracking

**Example:**
```text
Graph (source = 0, undirected with cycles):

  0 ── 1 ── 3
  |    |   |
  2 ── 4 ──╯

Edges: 0-1, 0-2, 1-3, 1-4, 2-4, 3-4
```

**Adjacency List:**
```
0 → [1, 2]
1 → [0, 3, 4]
2 → [0, 4]
3 → [1, 4]
4 → [1, 2, 3]
```

**DFS Traversal (source = 0):**

| Step | Current | Action | Visited |
|:----:|:-------:|:-------|:--------|
| 1 | 0 | Visit 0, go to neighbor 1 | {0} |
| 2 | 1 | Visit 1, go to neighbor 3 | {0,1} |
| 3 | 3 | Visit 3, go to neighbor 4 (1 already visited) | {0,1,3} |
| 4 | 4 | Visit 4, go to neighbor 2 (1,3 already visited) | {0,1,3,4} |
| 5 | 2 | Visit 2, no unvisited neighbors (0,4 visited) → backtrack | {0,1,2,3,4} |
| 6 | — | All vertices visited → done | {0,1,2,3,4} |

> **Output:** `0 1 3 4 2`

> 💡 **Note:** Vertex 4 was reachable via `1→3→4` and also via `1→4` directly — DFS takes the first deep path. It skips already-visited nodes through the `visited[]` check.

```java
private static void DFS(ArrayList<ArrayList<Integer>> adj, int vertices, int source) {
    boolean[] visited = new boolean[vertices];
    DFSRecursive(adj, source, visited);
}

private static void DFSRecursive(ArrayList<ArrayList<Integer>> adj, int source, boolean[] visited) {
    visited[source] = true;
    System.out.print(source + " ");

    for (int v : adj.get(source)) {
        if (!visited[v]) {
            DFSRecursive(adj, v, visited);
        }
    }
}
```

**⚡ Time Complexity:** O(V + E)
**💾 Auxiliary Space:** O(V) — for visited array + recursion call stack

### DFS — Disconnected Graph

To handle disconnected graphs, call `DFSRecursive` for every unvisited vertex:

```text
  0         4
 ╱ ╲       ╱ ╲
1   2     5 ── 6
 ╲ ╱
  3
```

```java
private static void DFSDisconnected(ArrayList<ArrayList<Integer>> adj, int vertices) {
    boolean[] visited = new boolean[vertices];
    for (int i = 0; i < vertices; i++) {
        if (!visited[i]) {
            DFSRecursive(adj, i, visited);
        }
    }
}
```

**⚡ Time Complexity:** O(V + E) — every vertex is visited once across all the DFS calls  
**💾 Auxiliary Space:** O(V) — `visited[]` plus the recursion stack

### Counting Connected Components using DFS

```java
private static int countConnectedComponents(ArrayList<ArrayList<Integer>> adj, int vertices) {
    boolean[] visited = new boolean[vertices];
    int count = 0;
    for (int i = 0; i < vertices; i++) {
        if (!visited[i]) {
            count++;
            DFSRecursive(adj, i, visited);
        }
    }
    return count;
}
```

> 💡 **Tip:** This problem is also asked as **"Number of Islands"** in a graph. It can be solved using BFS as well. The approach is identical. Just replace the DFS call with BFS.

**⚡ Time Complexity:** O(V + E) — same as DFS traversal  
**💾 Auxiliary Space:** O(V) — `visited[]` plus the recursion stack

<img src="img/graph_dfs_dry_run.png" alt="DFS dry run — call stack depth at each recursive step" width="550">

---

<a id="12-applications-of-dfs"></a>
## 12. Applications of DFS 💤

> 🔁 **Quick Recap of DFS:** Go to an adjacent vertex and call DFS on it recursively. This visits all vertices reachable through it. Then move to the next adjacent vertex. BFS uses a queue and visits all adjacent vertices first. DFS is recursive and goes deep before wide. You can also write DFS iteratively with an explicit stack.

```mermaid
graph LR
    A["🔍 DFS<br/>Applications"]

    subgraph G1["Graph Structure"]
        B["🔁 Cycle Detection"]
        C["🏗️ Topological Sort"]
        D["🔗 Strongly Connected<br/>Components"]
    end

    subgraph G2["Problem Solving"]
        E["🧩 Maze / Puzzle Solving"]
        F["🗺️ Pathfinding"]
        G["↩️ Backtracking"]
    end

    A --> G1
    A --> G2

    classDef root fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef node fill:#0891B2,stroke:#0891B2,color:#fff

    class A root
    class B,C,D,E,F,G node
```

**1.** 🔁 **Cycle Detection**
If there is a **back edge** in a DFS traversal, we can conclude at once that there is a cycle. This is especially natural for directed graphs. The recursion stack tracks the current active path. If you reach a node on that path again, there is a cycle.
> 🔒 **Use Case:** Detecting deadlocks in resource allocation graphs.

**2.** 🏗️ **Topological Sorting**
Topological sorting is useful for **dependency graphs**. These are graphs where jobs have dependencies and must be scheduled in order. A real-world example is the `make` utility in software development. It takes file compilation dependencies and runs topological sort internally. Then it compiles files in the correct order, so every file is compiled after its dependencies.
> ⚙️ **Use Case:** Build systems (Makefile), task scheduling, package dependency resolution.

**3.** 🔗 **Strongly Connected Components (SCC)**
Two popular SCC algorithms — **Kosaraju's** and **Tarjan's** — are both DFS-based:
- **Kosaraju's** does **two DFS traversals** (original + transposed graph)
- **Tarjan's** is an optimized version that finds SCCs in just **one DFS traversal**
> 🌐 **Use Case:** Finding clusters in social networks, compiler optimization.

**4.** 🧩 **Maze / Puzzle Solving**
DFS is preferred over BFS for problems with an initial state, intermediate states, and one or more solution states.

- **BFS approach:** Visits all states level by level — traverses all `N-1` levels before reaching the solution level. Even if the solution is at one end, BFS first explores the whole breadth.
- **DFS approach:** Goes straight down one branch. If the solution is on that branch, you find it after traversing just the height of the tree. This is much less work.

```text
State Space Tree:

         [Start]
        /        \
     [S1]        [S2]
    /    \       /   \
 [S3]  [S4] [S5]  [✅ Solution]

BFS: visits Start → S1, S2 → S3, S4, S5 → Solution  (explores everything)
DFS: goes Start → S2 → Solution  (if lucky, finds it immediately)
```

> 🎮 **Use Case:** Solving mazes, 8-puzzle, game state exploration.

**5.** ↩️ **Backtracking Algorithms**
All backtracking algorithms (N-Queens, Sudoku, Word Search) follow the DFS approach. Go deep. If no solution is found, backtrack and try the next branch. The recursive call stack naturally models the "undo" step when backtracking.
> 🧠 **Use Case:** N-Queens, Sudoku solver, permutation generation.

**6.** 🗺️ **Pathfinding**
You can find a path with both BFS and DFS. But **DFS is more natural for printing the path**. When DFS reaches the destination, the recursion call stack already holds all vertices on the path from source to destination. Just print the stack.

With BFS, the queue may hold unrelated vertices when it reaches the destination. You need a separate `parent[]` array to rebuild the path.

```text
DFS from 0 to 4:
  Call stack at destination: [0 → 1 → 3 → 4]  ← this IS the path
```

> 🗺️ **Use Case:** Printing paths in graphs, dependency chains, call graphs.

---

<a id="13-grid-graph-patterns"></a>
## 13. Grid Graph Patterns — Intro: A Grid *is* a Graph 🔥🔥

<details>
<summary><b>🤔 Doubt: Grid basics — indexing, bounds, and why every graph algorithm still works</b></summary>

A **grid** is a 2D array, `int[][] grid` (or `char[][]`). Each cell is `grid[r][c]`.

| Term | Meaning |
|---|---|
| **Dimensions** | `rows = grid.length`, `cols = grid[0].length` |
| **Indexing** | **row first, then column** — `grid[r][c]`. Rows go top → bottom, columns go left → right. Both start at 0. |
| **Bounds** | a cell is valid when `0 ≤ r < rows` and `0 ≤ c < cols`. Outside that you get `ArrayIndexOutOfBoundsException`. |
| **Neighbours** | usually the **4** cells up / down / left / right. Some problems also count the 4 diagonals (8 in total). |

**Why it is a graph:** each cell is a vertex, and each pair of touching cells is an edge. Nobody gives you an edge list, because the edges follow a fixed rule. You **compute** the neighbours with `dr[]/dc[]` (the Key Template below). You do not read `adj.get(node)`.

So every graph algorithm you know also runs on a grid, unchanged:

| Graph algorithm | On a grid it becomes |
|---|---|
| BFS / DFS traversal | walking connected cells |
| Connected components | counting islands (Flood Fill) |
| Shortest path (BFS) | fewest steps between two cells |
| Multi-source BFS | spread time from many start cells (Rotting Oranges) |

Only **the condition for a valid neighbour** changes per problem: is it land? the same colour? not a wall?

---

</details>
<br/>

> 🎯 **The key idea: a grid *is* a graph.** You almost never build an adjacency list for 2D-grid problems. The grid itself already holds the graph, so BFS/DFS run directly on it.

📖 Match the grid to graph words, and every traversal you already know works on it unchanged:

| Graph concept | In a grid |
| :--- | :--- |
| **Vertex** | a cell `(r, c)` |
| **Edge** | the link to an adjacent cell — usually the **4** straight neighbours (up/down/left/right); sometimes **8** if diagonals count |
| **Neighbour lookup** | computed by arithmetic (`r±1`, `c±1`) instead of read from an adjacency list |
| **`visited[]`** | a boolean grid, or an in-place sentinel written into the cell itself |

> 🔑 **Why this matters:** the graph is implicit, so grid problems are just BFS/DFS with grid arithmetic as the *neighbour function*. Learn the traversal once. Only the *condition* (what counts as a valid neighbour) changes per problem.

The next three sections cover the **three patterns** that appear most in grid interviews: **Flood Fill** (§14, single source), **Multi-Source BFS** (§15, parallel waves), and **Boundary BFS** (§16, inversion from the edges). Two habits apply to all of them:

1. **🧭 Direction arrays over if-else** — write the moves as `dr[]/dc[]` and loop. Never write four separate branches (see the template below).
2. **🏷️ Mark visited as early as possible** — ideally in place by changing the cell. Do it when you *enter/enqueue* the cell, not when you leave it.

### Key Template: 4-Directional Grid Traversal

```java
int[] dr = {-1, 1, 0, 0};  // row offsets: up, down, left, right
int[] dc = {0, 0, -1, 1};  // col offsets

boolean isValid(int r, int c, int rows, int cols) {
    return r >= 0 && r < rows && c >= 0 && c < cols;
}
```

> 💡 **Interview Tip:** Always use an integer direction array (`dr[]`, `dc[]`) rather than if-else chains. It is cleaner, has fewer errors, and shows you know grid problems.

---

### 🧭 Cheat sheet — pattern recognition

| Question cue | Pattern | Standard problem |
|---|---|---|
| "count / size of regions" | Flood fill (single source) | Number of Islands, Max Area |
| "min time/distance, spreads from many points" | Multi-source BFS | Rotting Oranges |
| "fully enclosed / not touching border" | Boundary flood fill (inversion) | Surrounded Regions |

---

<a id="14-grid-pattern-1-flood-fill"></a>
## 14. Grid Pattern 1 — Flood Fill (DFS/BFS from a single source) 🔥🔥

**What it is:** Pick a starting cell. Spread outward to every cell that is *connected* to it and matches a condition (same colour, all land, etc.). Mark each cell as visited, so you never process it twice. The set of cells reached from one start is **one connected component**. This is the same as "Counting Connected Components" (§9). The only difference is how you find neighbours. Here you compute them with grid arithmetic. In §9 you read them from an adjacency list.

**🔎 Recognise it when the prompt says:** *"count the number of regions / islands / groups"*, *"find the size/area of a region"*, *"how many distinct blobs of X"*. Any time you must split a grid into connected blobs, it is flood fill.

**How it works — the two-loop structure:**
1. **Outer scan:** iterate every cell `(r, c)` in the grid.
2. **Trigger:** when you hit an *unvisited target* cell, you have found a brand-new component. Do your bookkeeping (`count++`, or start an area counter).
3. **Inner fill:** flood-fill (DFS/BFS) from that cell. It marks the *entire* component as visited, so the outer scan never enters it again.

> 🔑 **Why the count is correct:** the inner fill marks all cells of a component as soon as you first touch the component. So the outer loop can *trigger* only once per component. The trigger count equals the component count. Double counting is not possible.

> ⚖️ **DFS or BFS?** Both are O(R×C) and equally correct here. **DFS** has fewer lines (just 4 recursive calls). Use it by default in interviews. **BFS** avoids deep recursion. Prefer BFS (or an explicit stack) when the grid can be huge and "all land" would overflow the call stack (~10⁴+ cells deep).

> 🐛 **Common pitfall:** mark a cell visited *the moment you enqueue/enter it*, not when you dequeue/leave it. If you mark late, the same cell can be added many times. This gives duplicate work, or wrong answers in counting problems.

**Template (DFS):**
```java
private void dfs(char[][] grid, int r, int c) {
    int rows = grid.length, cols = grid[0].length;
    if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] != '1') return;

    grid[r][c] = '0';  // mark visited by mutating grid (avoid separate visited array)

    dfs(grid, r - 1, c);
    dfs(grid, r + 1, c);
    dfs(grid, r, c - 1);
    dfs(grid, r, c + 1);
}
```

> ⚠️ **In-place marking trick:** Change the grid cell to a visited marker (e.g., `'0'` or `'#'`) instead of using a separate `visited[][]` array. This saves O(rows × cols) space. Do this only if the problem allows you to change the grid.

<details>
<summary><b>💡 Insight: Reading the guard line <code>if (r &lt; 0 || r &gt;= rows || c &lt; 0 || c &gt;= cols || grid[r][c] != '1') return;</code></b></summary>

This is the **base case / guard** at the top of the flood-fill DFS. Before it does any work on a cell, it asks: *"Should I process this cell? If not, stop now."* If any condition is true, `return` exits at once. There is no marking and no recursion.

It is a single `if` with **five conditions** joined by `||` (OR). Remember how `||` works: **if any one is true, the whole thing is true**, so the code runs `return`. Java also **short-circuits**. It checks from left to right and stops at the first true one. The order matters here (more below).

Let us take the conditions one at a time. Say `rows = 4`, `cols = 5` (so valid rows are 0–3, valid cols are 0–4).

| Condition | Catches | Example |
|---|---|---|
| `r < 0` | row went **above** the top edge | came from row 0, moved up → `r = -1` |
| `r >= rows` | row went **below** the bottom edge | came from row 3, moved down → `r = 4` (invalid, max is 3) |
| `c < 0` | col went **past the left** edge | came from col 0, moved left → `c = -1` |
| `c >= cols` | col went **past the right** edge | came from col 4, moved right → `c = 5` (invalid, max is 4) |
| `grid[r][c] != '1'` | cell is **water** (`'0'`) or **already visited** (we mark visited cells `'0'`) | a `'0'` cell, or land we already flooded |

So in plain English:

> **"If I have stepped off the grid, OR this cell is not unvisited land, then do nothing and go back."**

### Why the order is not optional

The four bounds checks **must come before** `grid[r][c] != '1'`. Here is why:

```java
if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] != '1') return;
//  └─────────── bounds first ──────────────┘  └─ array access last ─┘
```

If `r = -1` and you tried `grid[-1][c]` first, Java throws `ArrayIndexOutOfBoundsException` and the program crashes. But `||` short-circuits. When `r < 0` is true, Java **never evaluates** `grid[r][c]`. The bounds checks protect the array access. When the code reaches it, `r` and `c` are always in range, so the lookup is safe.

> 🐛 This is the classic grid bug: the value check comes before the bounds check, or one bound is missing. Always put bounds first and the value check last.

### How it makes the recursion terminate

Right after this guard, the DFS does:

```java
grid[r][c] = '0';           // mark visited (this land is no longer '1')
dfs(grid, r-1, c, ...);     // up
dfs(grid, r+1, c, ...);     // down
dfs(grid, r, c-1, ...);     // left
dfs(grid, r, c+1, ...);     // right
```

Every visited land cell is changed to `'0'`. Later, a neighbouring call may come *back* to that cell. Then the `grid[r][c] != '1'` condition is true, so it returns at once. This stops **endless back-and-forth** between two adjacent land cells. It is also why no separate `visited[][]` array is needed. The guard does two jobs: it rejects off-grid and water cells, **and** it stops re-visits.

So this one line does three jobs: **stay in bounds**, **flood only land**, and **never revisit**. Together they are the complete stopping condition for the whole flood fill.

---

</details>
<br/>

---

<a id="lc-200-number-of-islands"></a>
### 14.a LC 200 — Number of Islands 🔥🔥

> 🔗 **LeetCode:** [LC 200 — Number of Islands](https://leetcode.com/problems/number-of-islands/) | Medium 🟡 — 🔥🔥

**Problem:** Given a 2D grid of `'1'` (land) and `'0'` (water), count the number of islands. An island is a group of connected `'1'`s (connected horizontally or vertically).

**Example:**
```text
Input:
  1 1 0 0 0
  1 1 0 0 0
  0 0 1 0 0
  0 0 0 1 1

Output: 3
```

**Approach:** Go through each cell. When you find an unvisited `'1'`, add 1 to the count. Then flood-fill (DFS/BFS) to mark the entire island as visited.

**⚡ Time Complexity:** O(rows × cols) — each cell visited at most once  
**💾 Space Complexity:** O(rows × cols) — recursion stack in worst case (all land)

```java
class Solution {
    public int numIslands(char[][] grid) {
        int rows = grid.length, cols = grid[0].length;
        int islands = 0;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == '1') {
                    islands++;
                    dfs(grid, r, c, rows, cols);
                }
            }
        }
        return islands;
    }

    private void dfs(char[][] grid, int r, int c, int rows, int cols) {
        if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] != '1') return;
        grid[r][c] = '0';  // mark visited
        dfs(grid, r - 1, c, rows, cols);
        dfs(grid, r + 1, c, rows, cols);
        dfs(grid, r, c - 1, rows, cols);
        dfs(grid, r, c + 1, rows, cols);
    }
}
```

#### 🔍 Dry Run

```text
Grid (after each island DFS):

Island 1 found at (0,0) — flood-fill marks: (0,0),(0,1),(1,0),(1,1) → '0'
Island 2 found at (2,2) — flood-fill marks: (2,2) → '0'
Island 3 found at (3,3) — flood-fill marks: (3,3),(3,4) → '0'

Result: 3
```

<details>
<summary><b>💡 Insight: BFS variant for Number of Islands</b></summary>

The DFS variant is simpler to code. The BFS variant avoids the risk of stack overflow on very large grids (deep recursion). It is preferred in production:

```java
private void bfs(char[][] grid, int r, int c, int rows, int cols) {
    Queue<int[]> q = new ArrayDeque<>();
    q.offer(new int[]{r, c});
    grid[r][c] = '0';

    int[] dr = {-1, 1, 0, 0};
    int[] dc = {0, 0, -1, 1};

    while (!q.isEmpty()) {
        int[] curr = q.poll();
        for (int d = 0; d < 4; d++) {
            int nr = curr[0] + dr[d], nc = curr[1] + dc[d];
            if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] == '1') {
                grid[nr][nc] = '0';
                q.offer(new int[]{nr, nc});
            }
        }
    }
}
```

---

</details>
<br/>

---

<a id="lc-695-max-area-of-island"></a>
### 14.b LC 695 — Max Area of Island 🔥

> 🔗 **LeetCode:** [LC 695 — Max Area of Island](https://leetcode.com/problems/max-area-of-island/) | Medium 🔥

**Problem:** Given a binary grid, return the area (number of cells) of the largest island. It uses the same flood-fill skeleton as Number of Islands. The only change is that the DFS **returns a count** instead of `void`.

**⚡ Time Complexity:** O(rows × cols) — each cell visited once  
**💾 Space Complexity:** O(rows × cols) — recursion stack worst case

```java
class Solution {
    public int maxAreaOfIsland(int[][] grid) {
        int rows = grid.length, cols = grid[0].length;
        int best = 0;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 1) {
                    best = Math.max(best, dfs(grid, r, c, rows, cols));
                }
            }
        }
        return best;
    }

    private int dfs(int[][] grid, int r, int c, int rows, int cols) {
        if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] != 1) return 0;
        grid[r][c] = 0;  // mark visited
        return 1 + dfs(grid, r - 1, c, rows, cols)
                 + dfs(grid, r + 1, c, rows, cols)
                 + dfs(grid, r, c - 1, rows, cols)
                 + dfs(grid, r, c + 1, rows, cols);
    }
}
```

> 💡 **Pattern takeaway:** Number of Islands counts *components*. Max Area of Island measures *component size*. Both use the same flood fill. Number of Islands uses a `void` DFS. Max Area uses a DFS that returns a count. If you see this, you do not need to work out the second problem again.

<a id="14c-related-flood-fill-problems"></a>
### 14.c — Related Flood Fill Problems (Practice Set) 🔥

The two worked examples above (Number of Islands, Max Area of Island) are the core. The problems below are in two groups. The first group really uses the flood-fill skeleton. The second group only *looks* like it. Learn to spot these, so you do not use DFS by reflex.

> 🔑 **Recognition reflex:** when a **grid** problem says *"count / size / fill a connected region,"* use the flood-fill skeleton. Only the per-cell **condition** and **what you add up** change. Before you do, ask two questions: *Is it really a grid?* (LC 547 is not — it is an adjacency matrix.) *Do I need to know which cells are connected?* (LC 463 does not. A single scan counts the answer.) Border-seeded variants like Closed Islands and Enclaves live under Pattern 3 → [§16.c](#16c-related-boundary-bfs-problems).

**Group A — Real flood fill: same skeleton, one change each.** Sorted by relevance:

| Problem | What variation it teaches | Relevance |
| :--- | :--- | :---: |
| [LC 695 — Max Area of Island](https://leetcode.com/problems/max-area-of-island/) | *(worked above, §14.b)* — count-returning DFS | 🔥 |
| [LC 733 — Flood Fill](https://leetcode.com/problems/flood-fill/) | The problem with the same name as the pattern. Plain flood fill, a good warm-up — see the 🤔 block below | 🔥 |
| [LC 694 — Number of Distinct Islands](https://leetcode.com/problems/number-of-distinct-islands/) 🔒 · free: [GFG](https://www.geeksforgeeks.org/problems/number-of-distinct-islands/1) · 🎥 [video](https://www.youtube.com/watch?v=7zmgQSJghpo) | Flood fill that **records the island's shape**. Then a `HashSet` removes duplicate shapes — see the 💡 block below | 🔥 |

<details>
<summary><b>🤔 Doubt: LC 733 Flood Fill — why does it crash with <code>StackOverflowError</code> when <code>color</code> equals the start colour?</b></summary>

**Short answer:** the code paints a cell to mark it visited. If the new colour is the same as the old colour, painting changes nothing. The cell still passes the check. So the DFS visits it again and again.

**Trace** — `image = [[0,0],[0,0]]`, `sr = 0`, `sc = 0`, `color = 0`:

| Step | Call | `image[r][c]` after painting | Passes `== previousColor`? |
| :---: | :--- | :---: | :---: |
| 1 | `dfs(0,0)` | 0 | ✅ → recurse to `(1,0)` |
| 2 | `dfs(1,0)` | 0 | ✅ → recurse to `(0,0)` |
| 3 | `dfs(0,0)` again | 0 | ✅ → same as step 1, forever |

**Fix:** add one guard before the DFS starts:

```java
public int[][] floodFill(int[][] image, int sr, int sc, int color) {
    if (image[sr][sc] == color) {
        return image;          // nothing to change; also stops the endless recursion
    }
    dfs(sr, sc, image.length, image[0].length, image, color, image[sr][sc]);
    return image;
}
```

🔑 **General rule:** when you mark "visited" by changing the data itself, ask: *"After this write, does the cell always fail the check?"*

- **LC 200 Number of Islands:** `'1'` → `'0'`. Always yes. Safe.
- **LC 733 Flood Fill:** `old` → `color`. No, when `old == color`. It needs the guard.
- **Not sure?** Use a separate `boolean[][] visited`.

**⚡ Time Complexity:** O(m × n) — each cell is recoloured at most once  
**💾 Auxiliary Space:** O(m × n) — the recursion stack in the worst case (one long snake-like path of the start colour)

---

</details>
<br/>

<details>
<summary><b>💡 Insight: LC 694 Number of Distinct Islands — flood fill + a shape key in a HashSet</b></summary>

> 🎥 **Video:** [G-16. Number of Distinct Islands — take U forward (Striver)](https://www.youtube.com/watch?v=7zmgQSJghpo)

🔢 **Problem Statement:** Given a binary grid, count the **distinct** islands. Two islands are the same when you can **move** one (shift it up, down, left or right) to match the other. Rotation and mirror images do **not** count as the same.

**Examples:**
- `[[1,1,0,0,0],[1,1,0,0,0],[0,0,0,1,1],[0,0,0,1,1]]` → **1** (two 2×2 squares, same shape)
- `[[1,1,0,1,1],[1,0,0,0,0],[0,0,0,0,1],[1,1,0,1,1]]` → **3**

📐 **The idea:** this is §14.a plus one step. During the flood fill, write down **the position of each cell compared to the island's first cell** (`r - r0, c - c0`). That list of offsets is the island's **shape key**. Two islands in different places give the same key when they have the same shape. Put every key in a `HashSet`. The answer is the set size.

Why the first cell works as the origin: the outer loop scans row by row. So it always reaches an island at the same cell of its shape (the top-most, then left-most cell). Then the DFS visits the cells in the same order for the same shape.

```java
class Solution {
    private static final int[] DR = {-1, 1, 0, 0};
    private static final int[] DC = {0, 0, -1, 1};

    public int numDistinctIslands(int[][] grid) {
        int rows = grid.length, cols = grid[0].length;
        Set<String> shapes = new HashSet<>();

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 1) {
                    StringBuilder shape = new StringBuilder();
                    dfs(grid, r, c, r, c, shape);   // (r, c) is this island's origin
                    shapes.add(shape.toString());
                }
            }
        }
        return shapes.size();
    }

    private void dfs(int[][] grid, int r, int c, int r0, int c0, StringBuilder shape) {
        if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] != 1) return;
        grid[r][c] = 0;                                        // mark visited
        shape.append(r - r0).append(',').append(c - c0).append(';'); // offset from origin
        for (int d = 0; d < 4; d++) {
            dfs(grid, r + DR[d], c + DC[d], r0, c0, shape);
        }
    }
}
```

> ⚠️ **Keep the separators `,` and `;` in the key.** Without them, offsets `(1, 12)` and `(11, 2)` both become `"112"`. Then two different shapes look the same. The same mistake appears in [LC 2352 — Equal Row and Column Pairs](https://leetcode.com/problems/equal-row-and-column-pairs/) (each row as a string key) and in the Group Anagrams frequency key ([Hashing §13](07_Hashing.md#13-group-anagrams)).

> 🔁 **Another key you may see:** the **path signature**. Record the direction of each DFS step (`U`, `D`, `L`, `R`). Also record a "back" mark when the DFS returns. The "back" mark is required. Without it, two different shapes can give the same path. The offset key above is easier to get right.

⏱️ **Complexity:** **O(rows · cols)** time and space — each cell is visited once and written into one key.

> 💤 **Follow-up you can skip:** [LC 711 — Number of Distinct Islands II](https://leetcode.com/problems/number-of-distinct-islands-ii/) (Hard, 🔒) also treats rotations and mirror images as the same. It needs 8 changed keys per island. It is rare in interviews.

---

</details>
<br/>

**Group B — Looks like flood fill, but isn't.** Sorted by relevance:

| Problem | Why it is *not* a flood fill | Relevance |
| :--- | :--- | :---: |
| [LC 547 — Number of Provinces](https://leetcode.com/problems/number-of-provinces/) | **Not a grid.** It is a traversal, but over the vertices of a graph given as an **adjacency matrix**. It belongs to [§9 Connected Components](#9-counting-connected-components-in-an-undirected-graph) (or the [Disjoint Set note](22_Disjoint_Set.md)) — see the 🐛 block below | 🔥🔥 |
| [LC 463 — Island Perimeter](https://leetcode.com/problems/island-perimeter/) | **Not a traversal.** The best answer is plain counting: +4 per land cell, −2 per shared edge. See the 💡 block below | 🔥 |

<details>
<summary><b>🐛 Bug: LC 547 Number of Provinces — an adjacency matrix is <i>not</i> a grid</b></summary>

🔢 **Problem Statement:** Given `isConnected[i][j] == 1`, which means city `i` and city `j` are **directly** connected, return the number of **provinces**. A province is a group of cities connected directly or indirectly. The input is an `n × n` **adjacency matrix** (symmetric, with `isConnected[i][i] == 1`).

⚠️ **The trap:** it *looks* like a grid problem. It is a 2D `int[][]` full of 0s and 1s, and it sits in a section about flood fill. The first idea is to use §14.a's skeleton and flood-fill the matrix cell by cell. That is wrong. Fixing the bounds checks does not help:

| | In a **grid** | In an **adjacency matrix** |
|---|---|---|
| A **vertex** is | a cell `(r, c)` | a **row index** `i` (one city) |
| A **cell** is | a vertex | an **edge** (`i—j` exists or not) |
| A **`0`** means | a wall, so traversal stops | *these two cities are not **directly** connected*, but they may still share a province **transitively** |
| Neighbours of `x` | `(r±1, c)`, `(r, c±1)` | scan row `x`: every `j` where `adj[x][j] == 1` |

A `0` is **not** a wall here. A grid flood fill cannot jump over it. So the flood fill breaks one province into pieces when its city numbers are not next to each other.

**❌️ The broken approach (flood fill over cells):**

```java
for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++)
        if (i <= j && isConnected[i][j] == 1) { count++; dfs(isConnected, i, j); }
// dfs() spreads to (i±1, j) and (i, j±1) — grid neighbours, meaningless here
```

**Counterexample — `[[1,0,1],[0,1,0],[1,0,1]]`** (cities 0 and 2 connected, city 1 alone → answer **2**):

| visit | cell | outcome | running count |
|---|---|---|---|
| i=0, j=0 | `1` | every grid neighbour is `0` → marks itself only | 1 |
| i=0, j=2 | `1` | isolated again → counted as a new province | 2 |
| i=1, j=1 | `1` | the diagonal self-loop, isolated → new province | 3 |
| i=2, j=2 | `1` | isolated → new province | **4** ❌️ |

It returns **4** instead of **2**. It counts *cells*. Since `isConnected[i][i]` is always `1`, every isolated diagonal entry adds to the total by itself. It passes tests where each province happens to take a **contiguous index block** (e.g. `[[1,1,0],[1,1,0],[0,0,1]]` → 2 ✅). This is why the bug survives casual testing.

**✅ The fix: vertices are cities, and neighbours come from a row scan:**

```java
class Solution {
    public int findCircleNum(int[][] isConnected) {
        int n = isConnected.length, count = 0;
        boolean[] visited = new boolean[n];          // one flag per CITY, not per cell
        for (int i = 0; i < n; i++) {
            if (!visited[i]) { count++; dfs(isConnected, visited, i); }
        }
        return count;
    }

    private void dfs(int[][] adj, boolean[] visited, int u) {
        visited[u] = true;
        for (int v = 0; v < adj.length; v++) {       // scan u's ROW = u's neighbours
            if (adj[u][v] == 1 && !visited[v]) dfs(adj, visited, v);
        }
    }
}
```

Note the structure. It is the [§9 component-counting skeleton](#9-counting-connected-components-in-an-undirected-graph) unchanged: an outer loop over unvisited vertices, `count++`, then traverse. **Only the neighbour lookup differs** from the adjacency-list version: `for (int v : adj.get(u))` becomes `for (v = 0..n-1) if (adj[u][v] == 1)`. This is the same table as §9's input-format insight: adjacency list → loop over it directly · adjacency **matrix** → **scan columns** · edge list → build the list first.

⏱️ **Complexity:** **O(n²)** time — each city's full row is scanned once. You cannot avoid this, because you must read the matrix. **O(n)** space (`visited` + recursion stack).

> 🔑 **The habit to build:** before you write any traversal, answer **"what is a vertex here?"** — grid → a cell · adjacency matrix → a **row index** · edge list → build the adjacency list first. If you get that wrong, every later detail (bounds checks, sentinels, direction arrays) does not matter.

> 🔗 **The other standard solution is Union-Find.** Union every pair with `adj[i][j] == 1` (`j > i` only, because the matrix is symmetric). Then the answer is the number of distinct roots, or equivalently `n - (number of successful unions)`. It is worked in full in the [Disjoint Set note → §6](22_Disjoint_Set.md#6-number-of-provinces-). When an interviewer gives you an adjacency matrix, they are often looking for the DSU answer, so know both.

---

</details>
<br/>

<details>
<summary><b>💡 Insight: LC 463 Island Perimeter — no traversal needed, just count cells and shared edges</b></summary>

🔢 **Problem Statement:** Given a grid where `1` = land and `0` = water, return the **perimeter** of the island. The constraints guarantee **exactly one island** and **no lakes** (no water enclosed inside the land).

📐 **The idea:** you do not need a flood fill here.

- Every land cell starts with **4** sides.
- Two land cells side by side share one edge. That edge removes **2** from the total — one side from each cell.
- Check only **up** and **left**. Then each shared edge is counted exactly once.

```java
class Solution {
    public int islandPerimeter(int[][] grid) {
        int rows = grid.length, cols = grid[0].length;
        int peri = 0;
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 1) {
                    peri += 4;
                    if (r > 0 && grid[r - 1][c] == 1) peri -= 2;   // shared with cell above
                    if (c > 0 && grid[r][c - 1] == 1) peri -= 2;   // shared with cell to the left
                }
            }
        }
        return peri;
    }
}
```

**Dry run** — `[[1,1]]` (1×2): cell `(0,0)` → +4 = 4. Cell `(0,1)` → +4, left is land → −2 = **6**. ✅

⏱️ **Complexity:** **O(rows · cols)** time, **O(1)** space. There is no queue and no recursion, and the input grid is not changed.

🔑 **Why not DFS/BFS?** A flood fill also works in O(rows · cols) time. But it needs O(rows · cols) extra space (stack or queue). It changes the grid to mark visited cells. A deep recursion can also overflow the stack. Use a flood fill only for the follow-up *"return the perimeter of **each** island separately"*. Then you must know which island each edge belongs to.

---

</details>
<br/>

---

<a id="15-grid-pattern-2-multi-source-bfs"></a>
## 15. Grid Pattern 2 — Multi-Source BFS (parallel wave from many starting points) 🔥🔥

**What it is:** Ordinary BFS spreads like one wave from one start cell. **Multi-source BFS** starts *many* waves at once.
- You put **all** source cells into the queue *before* the loop begins.
- Every source starts spreading at "time 0", and all waves grow at the same speed.
- The first wave to reach a cell comes from the *nearest* source.
- So you get the **minimum distance from the closest source to every cell in one pass**.

**🔎 Recognise it when the prompt says:** *"minimum time/steps for something to spread"*, *"distance from the nearest X"*, *"everything happens simultaneously each minute/step"*, or there are **many equal starting points** (rotten oranges, gates, fire cells, 0-cells in "distance to nearest 0").

**Why single-source BFS fails here:** running BFS from each source separately and taking the min would be O(sources × R×C). Worse, you would have to combine the overlapping waves by hand. If you pre-load all sources, one BFS sets every cell's nearest-source distance correctly. This works because the queue still processes cells in non-decreasing distance order.

> 🔑 **The "time 0" insight:** all sources sit in the queue before the loop. So BFS processes *every* source's distance-1 neighbours before *any* distance-2 cell. This global level order is what guarantees minimum distances.

> ⏱️ **Counting rounds (the level trick):** save `int size = q.size()` at the top of each `while` iteration. Then take out exactly that many cells. This processes **one full level (= one time step) at a time**. Increase your `minutes/steps` counter once per level. Without this saved size, levels mix together and you lose the idea of time. (Alternative: store `{r, c, dist}` in the queue.)

> 🐛 **Common pitfalls:** (1) forgetting the early exit for *no fresh / no targets*, which gives an off-by-one on time; (2) not tracking how many targets remain, so you cannot tell "all reached" from "some unreachable" (e.g. return `-1`); (3) marking visited on dequeue instead of enqueue, which lets two waves both take the same cell.

**Template:**
```java
Queue<int[]> q = new ArrayDeque<>();

// Enqueue all sources first
for (int r = 0; r < rows; r++) {
    for (int c = 0; c < cols; c++) {
        if (isSource(grid[r][c])) {
            q.offer(new int[]{r, c});
            visited[r][c] = true;
        }
    }
}

// Standard BFS from all sources simultaneously
while (!q.isEmpty()) {
    int[] curr = q.poll();
    for (each neighbor) {
        if (not visited) { ... }
    }
}
```

> 🔑 **Key Insight:** Pre-loading all sources into the queue makes BFS treat them as if they all started at "time 0". The queue processes distance-1 neighbors of ALL sources before distance-2. This ensures global minimum distances.

---

<a id="lc-994-rotting-oranges"></a>
### 15.a LC 994 — Rotting Oranges 🔥🔥

> 🔗 **LeetCode:** [LC 994 — Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | Medium 🔥🔥

**Problem:** A grid has `0` (empty), `1` (fresh orange), `2` (rotten orange). Every minute, rotten oranges spread rot to adjacent fresh oranges. Return the minimum minutes to rot all oranges, or -1 if impossible.

**Example:**
```text
Minute 0:    Minute 1:    Minute 2:    Minute 3:    Minute 4:
2 1 1        2 2 1        2 2 2        2 2 2        2 2 2
1 1 0   →    2 1 0   →    2 2 0   →    2 2 0   →    2 2 0
0 1 1        0 1 1        0 1 1        0 2 1        0 2 2

Output: 4
```

**Approach:** Multi-source BFS. Enqueue all initially rotten oranges (sources), then BFS outward. Time = number of BFS levels. After BFS, check if any fresh oranges remain.

**⚡ Time Complexity:** O(rows × cols) — each cell visited once  
**💾 Space Complexity:** O(rows × cols) — queue size

```java
class Solution {
    public int orangesRotting(int[][] grid) {
        int rows = grid.length, cols = grid[0].length;
        Queue<int[]> q = new ArrayDeque<>();
        int fresh = 0;

        // Enqueue all initially rotten, count fresh
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 2) q.offer(new int[]{r, c});
                else if (grid[r][c] == 1) fresh++;
            }
        }

        if (fresh == 0) return 0;  // no fresh oranges to rot

        int[] dr = {-1, 1, 0, 0};
        int[] dc = {0, 0, -1, 1};
        int minutes = 0;

        while (!q.isEmpty() && fresh > 0) {
            minutes++;
            int size = q.size();  // process one BFS level (one minute) at a time
            for (int i = 0; i < size; i++) {
                int[] curr = q.poll();
                for (int d = 0; d < 4; d++) {
                    int nr = curr[0] + dr[d], nc = curr[1] + dc[d];
                    if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] == 1) {
                        grid[nr][nc] = 2;
                        fresh--;
                        q.offer(new int[]{nr, nc});
                    }
                }
            }
        }

        return fresh == 0 ? minutes : -1;
    }
}
```

#### 🔍 Dry Run

```text
Grid:  2 1 1     Sources: (0,0) rotten,  fresh = 6
       1 1 0
       0 1 1

Init  : queue=[(0,0)], fresh=6
Min 1 : (0,0) rots (1,0),(0,1)          → fresh=4, queue=[(1,0),(0,1)]
Min 2 : (1,0) rots (1,1); (0,1) rots (0,2)  → fresh=2, queue=[(1,1),(0,2)]
Min 3 : (1,1) rots (2,1); (0,2) rots none   → fresh=1, queue=[(2,1)]
Min 4 : (2,1) rots (2,2)                 → fresh=0, queue=[(2,2)]

All fresh rotted → return 4
```

<details>
<summary><b>💡 Insight: Why BFS level-by-level matters</b></summary>

The `size = q.size()` trick at each BFS iteration makes level-by-level processing possible. It is the same as tracking time in BFS. Without it, you would process all cells in one pass and lose the idea of "minutes".

Alternative: Store `{r, c, time}` in the queue and track max time seen.

---

</details>
<br/>

---

<a id="15b-related-multi-source-bfs-problems"></a>
### 15.b — Related Multi-Source BFS Problems (Practice Set) 🔥

Rotting Oranges (§15.a) is the template. These problems reuse the **enqueue-all-sources-then-BFS-level-by-level** skeleton. Each adds one new twist worth practising. Sorted by relevance:

| Problem | What variation it teaches | Relevance |
| :--- | :--- | :---: |
| [LC 542 — 01 Matrix](https://leetcode.com/problems/01-matrix/) · 🎥 [video](https://www.youtube.com/watch?v=edXdVwkYHF8) | The standard multi-source distance map: distance from every cell to the nearest `0` | 🔥🔥 |
| [LC 286 — Walls and Gates](https://leetcode.com/problems/walls-and-gates/) · 🎥 [video](https://www.youtube.com/watch?v=e69C6xhiSQE) | Multi-source BFS from every gate, filling each room's nearest-gate distance in one sweep | 🔥🔥 |
| [LC 1091 — Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix/) · 🎥 [video](https://www.youtube.com/watch?v=CABaqOkWbgQ) | Single-source grid BFS shortest path with **8 directions**. This is the BFS-shortest-path baseline | 🔥🔥 |
| [LC 934 — Shortest Bridge](https://leetcode.com/problems/shortest-bridge/) · 🎥 [video](https://www.youtube.com/watch?v=_ojs-TlVM_g) | **Pattern 1 + Pattern 2 combo** — DFS to seed one island, then multi-source BFS outward until it reaches the other | 🔥 |
| [LC 1162 — As Far from Land as Possible](https://leetcode.com/problems/as-far-from-land-as-possible/) · 🎥 [video](https://www.youtube.com/watch?v=fjxb1hQfrZk) | Multi-source from all land; the answer is the *last* (max) BFS level reached | 🔥 |
| [LC 1293 — Shortest Path in a Grid with Obstacles Elimination](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/) · 🎥 [video](https://www.youtube.com/watch?v=fOxOqNQwXOg) | BFS where the **state carries an extra dimension** (remaining eliminations) beyond `(r, c)` | ⚡ |

> 🔑 **Recognition reflex:** *"minimum steps/time,"* *"distance to the nearest X,"* or *"spread from many points at once"* → enqueue every source first, then BFS level-by-level. LC 1091/1293 are single-source shortest-path (one start). They are listed here because they use the same grid-BFS code. LC 934 deliberately combines flood fill (Pattern 1) with multi-source BFS.

---

<a id="16-grid-pattern-3-boundary-bfs"></a>
## 16. Grid Pattern 3 — Boundary BFS (reverse flood fill from the borders) 🔥

**What it is:** A flood fill that starts from the **edges of the grid**, not the interior. The key idea is an **inversion**. Testing "is this region fully enclosed?" directly is hard, because you must prove that something never happens (no cell escapes). So flip the question. Flood-fill inward from every border cell. Mark everything connected to the outside as **safe**. Whatever the border wave never reaches must be enclosed.

**🔎 Recognise it when the prompt says:** *"regions fully surrounded / not touching the border"*, *"capture enclosed areas"*, *"cells that can(not) reach the edge"* (e.g. Surrounded Regions, Pacific-Atlantic water flow, Number of Enclaves, Closed Islands). The sign is a property defined relative to the **boundary**.

**Why invert?** Enclosure depends on the whole region. A region is trapped only if *every* cell fails to reach an edge. Checking that for each region is slow and hard to code. But "reachable from the border" is one simple flood-fill sweep. So we compute the easy opposite (the safe cells). Everything left over is the answer.

**How it works — three phases:**
1. **Seed from the border:** start a flood fill from every border cell that matches the target value. Mark all reached cells with a *temporary* sentinel (e.g. `'#'`).
2. **Sweep the interior:** a target cell that is still unmarked was unreachable from the edge. So it is enclosed. Apply the change (flip `'O' → 'X'`).
3. **Restore:** turn the temporary `'#'` markers back into the original value `'O'`.

> 🔑 **Mental hook:** *don't search for the trapped cells. Mark the free cells. Whatever is left is trapped.*

> 🐛 **Common pitfalls:**
> 1. Forgetting Phase 3. Leaving `'#'` in the grid gives wrong output.
> 2. Seeding from interior cells by mistake.
> 3. Using a sentinel that is the same as a real grid value. Pick a marker that cannot appear in the input.

**Template:**
```java
// Start BFS/DFS from all border cells matching condition
for (int r = 0; r < rows; r++) {
    if (grid[r][0] == 'O') dfs(grid, r, 0);       // left border
    if (grid[r][cols-1] == 'O') dfs(grid, r, cols-1); // right border
}
for (int c = 0; c < cols; c++) {
    if (grid[0][c] == 'O') dfs(grid, 0, c);       // top border
    if (grid[rows-1][c] == 'O') dfs(grid, rows-1, c); // bottom border
}
// All remaining 'O' cells are enclosed → flip them
```

---

<a id="lc-130-surrounded-regions"></a>
### 16.a LC 130 — Surrounded Regions 🔥

> 🔗 **LeetCode:** [LC 130 — Surrounded Regions](https://leetcode.com/problems/surrounded-regions/) | Medium 🔥  
> 🎥 **Video:** [G-14. Surrounded Regions — take U forward (Striver)](https://www.youtube.com/watch?v=BtdgAys4yMk)

**Problem:** Capture all regions of `'O'` that are **fully surrounded** by `'X'`. A region is captured only if no cell in it touches the border.

**Approach (the inversion trick):** Do not look for surrounded regions directly. That is hard. Instead, flood-fill from the border. Any `'O'` reachable from an edge is **safe**. Mark those `'O'`s with a temporary marker `'#'`. After the sweep, every remaining `'O'` must be enclosed, so flip it to `'X'`. Then restore the `'#'`s back to `'O'`.

**⚡ Time Complexity:** O(rows × cols) — each cell visited at most once  
**💾 Space Complexity:** O(rows × cols) — recursion stack worst case

```java
class Solution {
    public void solve(char[][] board) {
        int rows = board.length, cols = board[0].length;

        // 1. Flood-fill from all border 'O's → mark safe as '#'
        for (int r = 0; r < rows; r++) {
            dfs(board, r, 0, rows, cols);
            dfs(board, r, cols - 1, rows, cols);
        }
        for (int c = 0; c < cols; c++) {
            dfs(board, 0, c, rows, cols);
            dfs(board, rows - 1, c, rows, cols);
        }

        // 2. Enclosed 'O' → 'X', restore safe '#' → 'O'
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (board[r][c] == 'O') board[r][c] = 'X';
                else if (board[r][c] == '#') board[r][c] = 'O';
            }
        }
    }

    private void dfs(char[][] b, int r, int c, int rows, int cols) {
        if (r < 0 || r >= rows || c < 0 || c >= cols || b[r][c] != 'O') return;
        b[r][c] = '#';  // mark border-connected as safe
        dfs(b, r - 1, c, rows, cols);
        dfs(b, r + 1, c, rows, cols);
        dfs(b, r, c - 1, rows, cols);
        dfs(b, r, c + 1, rows, cols);
    }
}
```

<details>
<summary><b>🔍 Dry Run — step by step (shows DFS descending into interior rows)</b></summary>

We seed DFS **from every border cell**. DFS only moves through `'O'` cells (the guard returns on `'X'`, `'#'`, or out-of-bounds). Every `'O'` it reaches is marked `'#'` (= "safe"). This **includes interior ones that connect back to the border**.

**Input (5×5)** — one border `O` at `(3,0)`, plus an enclosed `O` at `(3,3)`:

```text
      c0 c1 c2 c3 c4
 r0    X  X  X  X  X
 r1    X  O  O  X  X
 r2    X  O  X  X  X
 r3    O  O  X  O  X
 r4    X  X  X  X  X
```

**Phase 1 — scan the border for `'O'` seeds:**
- Left/right columns (c0, c4), every row → only `(3,0)` is `'O'`.
- Top/bottom rows (r0, r4), every col → all `'X'`.
- → single seed: `(3,0)`.

**DFS from `(3,0)` — recursion moves inward through connected `'O'`s** (each `O→#` = marked safe):

```text
dfs(3,0)  O→#                  ← border cell (left edge)
  └─ right → dfs(3,1)  O→#
       └─ up → dfs(2,1)  O→#        ← INTERIOR (row 2)
            └─ up → dfs(1,1)  O→#       ← INTERIOR (row 1)
                 └─ right → dfs(1,2)  O→#   ← INTERIOR (row 1)
                      └─ up/down/left/right → X or # → return
       (every other neighbour along the way is X, #, or out-of-bounds → return)
```

Marked safe: `(3,0) (3,1) (2,1) (1,1) (1,2)`. **3 of these are interior cells.** DFS reached them *only* because they form an unbroken `O`-chain back to the border seed.

**Grid after Phase 1** (border-connected `O`s are now `#`; the enclosed `O` is untouched):

```text
 r0    X  X  X  X  X
 r1    X  #  #  X  X
 r2    X  #  X  X  X
 r3    #  #  X  O  X      ← (3,3) was never reached by any DFS
 r4    X  X  X  X  X
```

**Phase 2 — single sweep over every cell:** `'O' → 'X'` (enclosed), `'#' → 'O'` (restore safe):
- `(3,3)` `'O' → 'X'`  — it had no path to the border, so it is captured.
- all `'#' → 'O'`  — the border-connected region is restored.

**Result:**

```text
 r0    X  X  X  X  X
 r1    X  O  O  X  X
 r2    X  O  X  X  X
 r3    O  O  X  X  X      ← only (3,3) flipped to X
 r4    X  X  X  X  X
```

✅ The border-connected region (including its interior cells) survives. The single enclosed `O` at `(3,3)` is captured. The DFS **did** go down into interior rows 1 and 2. This is how an interior `O` that is chained to the border stays safe.

---

</details>
<br/>

> 🔑 **Key Insight:** Solving the *complement* (mark what survives) is much easier than detecting enclosure directly. This "border-connected = safe" inversion is the whole point of Boundary BFS.

---

<a id="lc-417-pacific-atlantic"></a>
### 16.b LC 417 — Pacific Atlantic Water Flow 🔥🔥

> 🔗 **LeetCode:** [LC 417 — Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow/) | Medium 🔥🔥  
> 🎥 **Video:** [Pacific Atlantic Water Flow — walkthrough](https://www.youtube.com/watch?v=s-VkcjHqkGI)

**Problem:** Water flows from a cell to a neighbor of **equal or lower** height. The Pacific touches the top + left edges. The Atlantic touches the bottom + right edges. Return all cells from which water can reach **both** oceans.

**Approach (reverse the flow):** Do not ask "can this cell reach the ocean?" (an expensive search for each cell). Instead, flood **inward from each ocean's border**, climbing to cells of **equal or greater** height. A cell reached in both the Pacific sweep and the Atlantic sweep is an answer. Use two boolean grids and two multi-border DFS passes. Then intersect them.

**⚡ Time Complexity:** O(rows × cols) — two passes, each cell visited O(1) times  
**💾 Space Complexity:** O(rows × cols) — two reachability grids + recursion

```java
class Solution {
    public List<List<Integer>> pacificAtlantic(int[][] h) {
        int rows = h.length, cols = h[0].length;
        boolean[][] pac = new boolean[rows][cols];
        boolean[][] atl = new boolean[rows][cols];

        // Pacific borders: top row + left col.  Atlantic borders: bottom row + right col.
        for (int r = 0; r < rows; r++) {
            dfs(h, r, 0, pac, rows, cols);          // left  → Pacific
            dfs(h, r, cols - 1, atl, rows, cols);   // right → Atlantic
        }
        for (int c = 0; c < cols; c++) {
            dfs(h, 0, c, pac, rows, cols);          // top    → Pacific
            dfs(h, rows - 1, c, atl, rows, cols);   // bottom → Atlantic
        }

        List<List<Integer>> res = new ArrayList<>();
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++)
                if (pac[r][c] && atl[r][c]) res.add(List.of(r, c));
        return res;
    }

    private void dfs(int[][] h, int r, int c, boolean[][] ocean, int rows, int cols) {
        ocean[r][c] = true;
        int[] dr = {-1, 1, 0, 0}, dc = {0, 0, -1, 1};
        for (int d = 0; d < 4; d++) {
            int nr = r + dr[d], nc = c + dc[d];
            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols) continue;
            // climbing inward: only move to a cell at equal-or-higher height
            if (ocean[nr][nc] || h[nr][nc] < h[r][c]) continue;
            dfs(h, nr, nc, ocean, rows, cols);
        }
    }
}
```

> 🔑 **Key Insight:** Searching from every cell to the ocean is O((rc)²). Reversing the search (flood from the ocean inward, climbing uphill) makes it O(rc). "Reverse the direction of the search" is a repeating boundary-BFS idea.

---

<a id="16c-related-boundary-bfs-problems"></a>
### 16.c — Related Boundary BFS Problems (Practice Set) 🔥

Surrounded Regions (§16.a) and Pacific Atlantic (§16.b) are the templates. The shared idea: **start the flood fill from the border, then decide each interior cell by whether the wave reaches it**. Never test enclosure directly. Sorted by relevance:

| Problem | What variation it teaches | Relevance |
| :--- | :--- | :---: |
| [LC 417 — Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow/) *(worked §16.b)* | Two reverse floods from opposite borders + intersection | 🔥🔥 |
| [LC 130 — Surrounded Regions](https://leetcode.com/problems/surrounded-regions/) *(worked §16.a)* | The standard inversion: mark border-safe `'O'`s, flip whatever is left | 🔥 |
| [LC 1254 — Number of Closed Islands](https://leetcode.com/problems/number-of-closed-islands/) | Count islands that never touch the edge (border-seeded disqualification) | 🔥 |
| [LC 1020 — Number of Enclaves](https://leetcode.com/problems/number-of-enclaves/) | Flood from the border to remove edge-connected land; count what remains | 🔥 |
| [LC 1905 — Count Sub Islands](https://leetcode.com/problems/count-sub-islands/) | Disqualification flood fill: a grid2 island counts only if *every* cell is also land in grid1 | ⚡ |

> 🔑 **Recognition reflex:** if the prompt says *"enclosed / not touching the border / can(not) reach the edge,"* **do not** test enclosure directly. Flood-fill *from* the border to mark the reachable (safe) cells. Whatever is left is the answer. The inversion turns a hard global check into one linear sweep.

---

<a id="17-shortest-path-in-an-unweighted-graph"></a>
## 17. Shortest Path in an Unweighted Graph 🔥🔥

> 🔗 **Practice:** [Shortest Path in Undirected Graph](https://www.geeksforgeeks.org/problems/shortest-path-in-undirected-graph-having-unit-distance/1) — GFG | Medium 🔥🔥

🔍 **Problem Statement:** Given an unweighted graph and a source vertex, find the shortest distance (minimum number of edges) from the source to every other vertex.

**Input:**
```text
    0
  ╱ │ ╲
 1  │  2
 │  │  │
 3  │  4
  ╲ │ ╱
    5
```

s = 0
**Output:** `dist[] = {0, 1, 1, 2, 2, 1}`

> 🔑 **Key Insight:** BFS visits vertices in shortest-path order. It visits vertices at distance 1 first, then distance 2, and so on. We only keep a `dist[]` array next to the standard BFS.

**Algorithm:**
1. Set the `dist[]` array to infinity for all vertices, except the source (set to 0)
2. Run standard BFS from the source. When you visit an unvisited neighbor `v` of vertex `u`, set `dist[v] = dist[u] + 1`
3. When BFS ends, `dist[v]` holds the minimum number of edges from the source to each vertex `v`

```java
private static int[] shortestPath(ArrayList<ArrayList<Integer>> adj, int vertices, int source) {
    int[] dist = new int[vertices];
    Arrays.fill(dist, Integer.MAX_VALUE); // NOT 0 — in a disconnected graph, unreachable vertices must show ∞, not 0 (which would be confused with the source)
    dist[source] = 0;

    boolean[] visited = new boolean[vertices];
    Queue<Integer> q = new ArrayDeque<>();

    visited[source] = true;
    q.offer(source);

    while (!q.isEmpty()) {
        int u = q.poll();

        for (int v : adj.get(u)) {
            if (!visited[v]) {
                visited[v] = true;
                dist[v] = dist[u] + 1;
                q.offer(v);
            }
        }
    }
    return dist;
}
```

**⚡ Time Complexity:** O(V + E) — same as BFS  
**💾 Auxiliary Space:** O(V)

#### 🔍 Dry Run

```text
  0 ── 1
  |\  /|
  | \/ |
  | /\ |
  |/  \|
  2    3

Edges: 0─1, 0─2, 0─3, 1─2, 1─3
```

| Step | Dequeue | Queue After | dist[] Update |
|:---:|:---:|:---|:---|
| Init | — | [0] | dist[0] = 0 |
| 1 | 0 | [1, 2, 3] | dist[1]=1, dist[2]=1, dist[3]=1 |
| 2 | 1 | [2, 3] | (2,3 already visited) |
| 3 | 2 | [3] | (neighbors visited) |
| 4 | 3 | [] | (neighbors visited) |

---

<a id="lc-127-word-ladder"></a>
## 18. LC 127 — Word Ladder 🔥🔥

> 🔗 **LeetCode:** [LC 127 — Word Ladder](https://leetcode.com/problems/word-ladder/) | Hard 🔥🔥  
> 🎥 **Video:** [G-29. Word Ladder - I — take U forward (Striver)](https://www.youtube.com/watch?v=tRPda0rcf8E)

**Problem:** Change `beginWord` into `endWord` by changing **one letter at a time**. Every intermediate word must exist in `wordList`. Return the number of words in the shortest transformation sequence (or `0` if it is impossible).

**Approach (BFS on an *implicit* graph):** Each word is a node. Two words are neighbors if they differ by exactly one letter. You never build an adjacency list. You **generate neighbors when you need them**, by trying every letter `a–z` at every position. BFS gives the shortest sequence because it expands level by level. Use the dictionary set itself to track visited words. `dict.remove(next)` is an O(1) "visit and mark."

**⚡ Time Complexity:** O(N × L² × 26) — N words, L word length; each of the N × L × 26 new words costs O(L) to build  
**💾 Space Complexity:** O(N × L) — set + queue

```java
class Solution {
    public int ladderLength(String beginWord, String endWord, List<String> wordList) {
        Set<String> dict = new HashSet<>(wordList);
        if (!dict.contains(endWord)) return 0;

        Queue<String> q = new ArrayDeque<>();
        q.offer(beginWord);
        int level = 1;  // sequence length counts words, beginWord included

        while (!q.isEmpty()) {
            int size = q.size();          // process one BFS level at a time
            for (int i = 0; i < size; i++) {
                String word = q.poll();
                if (word.equals(endWord)) return level;

                char[] arr = word.toCharArray();
                for (int j = 0; j < arr.length; j++) {
                    char original = arr[j];
                    for (char ch = 'a'; ch <= 'z'; ch++) {
                        if (ch == original) continue;
                        arr[j] = ch;
                        String next = new String(arr);
                        if (dict.remove(next)) q.offer(next);  // remove = mark visited
                    }
                    arr[j] = original;  // restore before next position
                }
            }
            level++;
        }
        return 0;  // endWord unreachable
    }
}
```

> 🔑 **Key Insight:** The graph is never built in memory. The main idea is to generate neighbors by changing one character at a time. Use `dict.remove()` as the visited check. Then you do not need a separate `Set<String> visited`, and no word is added to the queue twice.

<details>
<summary><b>💡 Insight: Why check <code>endWord</code> at dequeue? Can we return at enqueue?</b></summary>

**Yes, you can return at enqueue time.** It is correct and a bit faster. But you must return `level + 1`, not `level`.

**Why it is correct in BFS:** BFS creates words level by level. Every word created while processing level `L` belongs to level `L + 1`. So the first time `endWord` is created, no shorter path to it can exist.

```java
if (dict.remove(next)) {
    if (next.equals(endWord)) {
        return level + 1;  // next is one step further than word
    }
    q.offer(next);
}
```

**What the early check saves:** With the dequeue check, the code first finishes the rest of level `L`. Then it works through level `L + 1` until it reaches `endWord`. Each processed word costs `L × 26` new strings. The early check skips this work. Big-O stays the same; only the real running time drops.

**Why most solutions still check at dequeue:**
1. **It is the general pattern.** In Dijkstra (§26), the enqueue check is **wrong**. A node can be added with a large distance and improved later. Its distance is final only when it is removed from the queue. The dequeue check works for both BFS and Dijkstra.
2. **It is harder to get wrong.** At dequeue you return `level`. At enqueue you must return `level + 1`. Returning `level` at enqueue is a common off-by-one bug.

| Algorithm | Check target at enqueue? | Check target at dequeue? |
|---|---|---|
| BFS (every edge costs the same) | ✅ return `level + 1` (faster) | ✅ return `level` |
| Dijkstra (weighted edges) | ❌️ distance may still drop | ✅ only correct place |

> 🎤 **In an interview:** both are fine for LC 127. If you use the early check, say why it is safe: in BFS, the first time you create a word, you have found its shortest path.

---

</details>
<br/>

<details>
<summary><b>💡 Insight: Remove <code>beginWord</code> from the set (optional cleanup)</b></summary>

`beginWord` may or may not be in `wordList`. If it *is* in the list, it stays in the set after you build it. A neighbor can then create it again and enqueue it at a deeper level.

The answer stays correct, because a deeper copy can never give a shorter path. But it is wasted work. Remove it once, right after building the set:

```java
Set<String> words = new HashSet<>(wordList);
words.remove(beginWord);   // never revisit the start word
```

---

</details>
<br/>

> 🅖 💤 **Google-tier follow-up:** [LC 126 — Word Ladder II](https://leetcode.com/problems/word-ladder-ii/) · 🎥 [G-30. Word Ladder - 2 — take U forward (Striver)](https://www.youtube.com/watch?v=DREutrv2XD0) — returns *all* shortest sequences, not just the length (BFS + parent map + DFS backtrack). **Google-tier only** — skip unless you target Google.

---

<a id="19-detect-cycle-in-undirected-graph"></a>
## 19. Detect Cycle in Undirected Graph 🔥🔥

> 🔗 **Practice:** [Detect Cycle in Undirected Graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1) — GFG | Medium 🔥🔥

🔍 **Problem Statement:** Given an undirected graph, check if it contains a cycle. Return `true` if cycle exists, `false` otherwise.

> ⚠️ **Corner Case:** In an undirected graph, if vertex `u` has adjacent `v`, then `v` also has `u` as adjacent. Checking only "is adjacent visited?" would wrongly detect a cycle between any two connected vertices. The fix: **track the parent**. The parent is the vertex we came from to reach the current vertex. If an adjacent is visited and is NOT the parent, there is a cycle.

**Algorithm:**
1. For each unvisited vertex, run DFS passing a `parent` parameter (initially -1)
2. Mark the current vertex as visited, then iterate over its adjacents
3. If an adjacent is unvisited, recurse with the current vertex as its parent
4. If an adjacent is already visited and is NOT the parent, a cycle is detected

<img src="img/cycle_undirected.png" alt="Undirected graph 0-1-2 triangle with tail 1-3-4. DFS goes 0, 1, 2; at 2 the neighbour 0 is visited and is not the parent, so a cycle is found" width="550">

> 🖼️ *Edges have no arrows. At 1, neighbour 0 is the parent, so it is skipped. At 2, neighbour 0 is visited and is not the parent (1), so a cycle is found.* Source: drawn for this note.

```mermaid
flowchart TD
    A["🔍 Start DFS from vertex"] --> B{"Adjacent v visited?"}
    B -->|No| C["⬇️ Recurse DFS(v, parent=u)"]
    B -->|Yes| D{"v == parent?"}
    D -->|Yes| E["⏭️ Skip — came from here"]
    D -->|No| F["✅ Cycle Found!"]
    C --> G{"Recursive call returned true?"}
    G -->|Yes| F
    G -->|No| B

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff

    class A purple
    class B,D orange
    class C,E cyan
    class F green
    class G red
```

```java
private static boolean hasCycle(ArrayList<ArrayList<Integer>> adj, int vertices) {
    boolean[] visited = new boolean[vertices];
    for (int i = 0; i < vertices; i++) {
        if (!visited[i]) {
            if (hasCycleUtil(adj, i, -1, visited)) {
                return true;
            }
        }
    }
    return false;
}

private static boolean hasCycleUtil(ArrayList<ArrayList<Integer>> adj, int source,
                                     int parent, boolean[] visited) {
    visited[source] = true;

    for (int v : adj.get(source)) {
        if (!visited[v]) {
            if (hasCycleUtil(adj, v, source, visited)) {
                return true;
            }
        } else if (v != parent) {
            return true;  // visited and not parent → cycle
        }
    }
    return false;
}
```

**⚡ Time Complexity:** O(V + E) — plain DFS with an extra parent parameter  
**💾 Auxiliary Space:** O(V)

> 📝 **Note:** You can also solve this with BFS by keeping a parent array. If you find an adjacent that is already visited and is not the parent, a cycle exists. BFS and DFS have the same time complexity.

<details>
<summary><b>💡 Insight: Should you learn the BFS variant?</b></summary>

**No — skip the BFS variant for undirected cycle detection.** It is a mechanical translation of the same parent-tracking logic. It adds no new idea. Interviewers never ask it separately.

Spend that time on cycle detection patterns that *do* differ a lot:

| Pattern | Algorithm | Why it matters |
|:---|:---|:---|
| **Undirected cycle** | DFS + parent tracking | ✅ Know this — it is the standard answer |
| **Directed cycle** | DFS + recursion stack (`recStack[]`) | A completely different algorithm — often asked in FAANG |
| **Directed cycle via Kahn's BFS** | Topological sort — if not all nodes are processed, a cycle exists | Worth knowing — it is also topological sort (Course Schedule I/II on LC) |

**Simple rule:** For undirected, use DFS. For directed, use DFS (recursion stack) and Kahn's BFS. That covers all interview cases.

---

</details>
<br/>

---

<a id="20-detect-cycle-in-a-directed-graph-dfs-based"></a>
## 20. Detect Cycle in a Directed Graph (DFS Based) 🔥🔥

> 🔗 **Practice:** [Detect Cycle in Directed Graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1) — GFG | Medium 🔥🔥

🔍 **Problem Statement:** Given a directed graph, check if it contains a cycle.

<img src="img/directed_cycle_examples.png" alt="Directed Graph Cycle Detection Examples" width="550">

> ⚠️ **Warning:** The undirected cycle detection solution does **NOT** work for directed graphs. Take `0 → 1 ← 2`. You run DFS from 0 (visit 0, 1). Then you run DFS from 2 and see that 1 is visited. You would wrongly report a cycle. But there is no cycle. There are just two edges that point to the same vertex.

> 🔑 **Key Insight:** In a directed graph, a cycle exists if and only if there is a **back edge** in the DFS tree. A back edge goes from a descendant to an ancestor that is currently in the recursion call stack.

**Algorithm:**
1. Keep two boolean arrays: `visited[]` (all visited vertices) and `recStack[]` (vertices in the current recursion path)
2. For each unvisited vertex, run DFS and mark it in both `visited` and `recStack`
3. For each adjacent: if unvisited, recurse. If already visited AND in `recStack`, a cycle exists (back edge found)
4. When unwinding from a vertex, remove it from `recStack` (it is no longer on the current path)

We keep two arrays:
- `visited[]` — all visited vertices (never reset)
- `recStack[]` — vertices currently in the recursion call stack (reset when recursion unwinds)

<img src="img/cycle_directed.png" alt="Cycle Detection in Directed Graph — Recursion Stack" width="550">

```java
private static boolean hasCycleDirected(ArrayList<ArrayList<Integer>> adj, int vertices) {
    boolean[] visited = new boolean[vertices];
    boolean[] recStack = new boolean[vertices];

    for (int i = 0; i < vertices; i++) {
        if (!visited[i]) {
            if (hasCycleDirectedUtil(adj, i, visited, recStack)) {
                return true;
            }
        }
    }
    return false;
}

private static boolean hasCycleDirectedUtil(ArrayList<ArrayList<Integer>> adj, int source,
                                             boolean[] visited, boolean[] recStack) {
    visited[source] = true;
    recStack[source] = true;

    for (int v : adj.get(source)) {
        if (!visited[v] && hasCycleDirectedUtil(adj, v, visited, recStack)) {
            return true;
        } else if (recStack[v]) {
            return true;  // visited AND in recursion stack → back edge → cycle
        }
    }

    recStack[source] = false;  // remove from recursion stack when unwinding
    return false;
}
```

**⚡ Time Complexity:** O(V + E) — same as DFS  
**💾 Auxiliary Space:** O(V) — for the visited and recStack arrays + recursion stack

#### 🔍 Dry Run

| Step | Vertex | visited[] | recStack[] | Action |
|:---:|:---:|:---|:---|:---|
| 1 | 0 | {0} | {0} | Visit 0, recurse to adj 1 |
| 2 | 1 | {0,1} | {0,1} | No adjacents, unwind → recStack[1]=false |
| 3 | 0 | {0,1} | {0} | No more adjacents, unwind → recStack[0]=false |
| 4 | 2 | {0,1,2} | {2} | Visit 2 (i=2 in outer loop). Adj 1 is visited but recStack[1]=false → skip. Recurse to adj 3 |
| 5 | 3 | {0,1,2,3} | {2,3} | Recurse to adj 4 |
| 6 | 4 | {0,1,2,3,4} | {2,3,4} | Recurse to adj 5 |
| 7 | 5 | {0,1,2,3,4,5} | {2,3,4,5} | Adj 3 is visited AND recStack[3]=true → **back edge → Cycle!** |

---

<a id="21-topological-sorting-kahns-bfs-based-algorithm"></a>
## 21. Topological Sorting (Kahn's BFS Based Algorithm) 🔥🔥

> 🔗 **Practice:** [Topological Sort](https://www.geeksforgeeks.org/problems/topological-sort/1) — GFG | Medium 🔥🔥

📖 **Topological Sorting** is a linear ordering of vertices in a **Directed Acyclic Graph (DAG)**. For every directed edge `u → v`, vertex `u` appears before `v` in the order. It is used to schedule jobs that have dependencies.

> 🧠 **In Simple Words:** If job `u` must finish before job `v`, then `u` appears before `v` in the topological order. More than one valid order may exist.

<img src="img/topological_sort_examples.png" alt="Topological Sorting — Examples" width="550">

**Example 1:** Edges: `0→1, 0→2`. Vertex 0 has no incoming edges (in-degree 0), so it must come first. After 0, both 1 and 2 have no remaining dependencies, so either order works. **Output:** `0, 1, 2` (also valid: `0, 2, 1`)

**Example 2:** Edges: `0→2, 0→3, 1→3`. Vertices 0, 1, and 4 all have in-degree 0. They can appear in any order among themselves, but must come before their dependents. Vertex 3 depends on both 0 and 1, so it must come after both. Vertex 4 is isolated (no edges), so it can go anywhere. **Output:** `0, 1, 2, 3, 4` (also valid: `1, 0, 4, 2, 3`)

**Example 3:** Edges: `0→2, 0→3, 1→3, 2→3, 3→4, 3→5, 4→5`. Vertices 0 and 1 have in-degree 0. Vertex 3 depends on 0, 1, and 2, so all three must appear before it. Vertices 4 and 5 depend on 3. Vertex 5 also depends on 4, so 4 must come before 5. **Output:** `0, 1, 2, 3, 4, 5` (also valid: `1, 0, 2, 3, 4, 5`)

**Problem Statement: For a given directed graph, find a topological sorting of the vertices.**

### Kahn's Algorithm (BFS Based)

The idea:
1. Compute the in-degree of every vertex
2. Enqueue all vertices with in-degree 0
3. While the queue is not empty: dequeue vertex `u` and print it. Reduce the in-degree of all its adjacents by 1. If an adjacent's in-degree becomes 0, enqueue it.

<img src="img/topological_sort.png" alt="Kahn's Topological Sorting — Step by step" width="550">

```java
private static void topologicalSortBFS(ArrayList<ArrayList<Integer>> adj, int vertices) {
    int[] inDegree = new int[vertices];

    // Compute in-degrees
    for (int u = 0; u < vertices; u++) {
        for (int v : adj.get(u)) {
            inDegree[v]++;
        }
    }

    Queue<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < vertices; i++) {
        if (inDegree[i] == 0) {
            q.offer(i);
        }
    }

    while (!q.isEmpty()) {
        int u = q.poll();
        System.out.print(u + " ");

        for (int v : adj.get(u)) {
            inDegree[v]--;
            if (inDegree[v] == 0) {
                q.offer(v);
            }
        }
    }
}
```

**⚡ Time Complexity:** O(V + E)  
**💾 Auxiliary Space:** O(V) — for in-degree array and queue

#### 🔍 Dry Run

```text
  0 ──▶ 2
  │      │
  ▼      ▼
  1 ──▶ 3 ──▶ 4
```

In-degrees: 0→0, 1→1, 2→1, 3→2, 4→1

| Step | Queue | Dequeue | In-degree Updates | Output |
|:---:|:---|:---:|:---|:---|
| Init | [0] | — | — | — |
| 1 | [1, 2] | 0 | inDeg[1]=0, inDeg[2]=0 | 0 |
| 2 | [2] | 1 | inDeg[3]=1 | 0 1 |
| 3 | [3] | 2 | inDeg[3]=0 | 0 1 2 |
| 4 | [4] | 3 | inDeg[4]=0 | 0 1 2 3 |
| 5 | [] | 4 | — | 0 1 2 3 4 |

> 💡 **Tip:** This algorithm is called **Kahn's Algorithm**. It is the easiest approach for topological sorting. Interviews often test it (e.g., LeetCode Course Schedule).

---

<a id="lc-269-alien-dictionary"></a>
## 22. LC 269 — Alien Dictionary 🔥

> **LC 269** — [Alien Dictionary](https://leetcode.com/problems/alien-dictionary/) 🔒 Premium | Hard  
> **GFG** — [Alien Dictionary](https://www.geeksforgeeks.org/problems/alien-dictionary/1) — free | Hard 🔥  
> ⚖️ **Same spec** — both give a sorted `words[]` and want any valid letter order, or `""` when none exists (a cycle, or the prefix trap). Solve the free GFG one. Its driver prints `true` when your order is valid.  
> 🎥 **Video:** [G-26. Alien Dictionary - Topological Sort — take U forward (Striver)](https://www.youtube.com/watch?v=U3N_je7tWAs)

**Problem:** Given a list of words sorted by the rules of an unknown alphabet, find any valid character order. Return `""` if no valid order exists. This is the classic "build the graph from the input, then topological sort" problem. The hard part is *building* the edges, not the sort.

**Two non-obvious rules when building edges:**
1. Compare each pair of **adjacent** words. The **first differing character** gives one edge `c1 → c2`. Stop after the first difference. Later characters tell you nothing about order.
2. **Prefix trap:** if word `a` is longer than `b` and `a` starts with `b` (e.g. `"abc"` before `"ab"`), the input is invalid. Return `""`.

**⚡ Time Complexity:** O(C) — C = total characters across all words  
**💾 Space Complexity:** O(U + E) — U = unique letters (≤ 26)

```java
class Solution {
    public String alienOrder(String[] words) {
        Map<Character, Set<Character>> adj = new HashMap<>();
        Map<Character, Integer> inDeg = new HashMap<>();
        for (String w : words)
            for (char ch : w.toCharArray()) {
                adj.putIfAbsent(ch, new HashSet<>());
                inDeg.putIfAbsent(ch, 0);
            }

        // Build edges from adjacent word pairs
        for (int i = 0; i < words.length - 1; i++) {
            String a = words[i], b = words[i + 1];
            // prefix trap: longer word cannot precede its own prefix
            if (a.length() > b.length() && a.startsWith(b)) return "";
            int min = Math.min(a.length(), b.length());
            for (int j = 0; j < min; j++) {
                char c1 = a.charAt(j), c2 = b.charAt(j);
                if (c1 != c2) {
                    if (adj.get(c1).add(c2)) inDeg.merge(c2, 1, Integer::sum);
                    break;  // only the FIRST differing char yields an ordering
                }
            }
        }

        // Example: words = ["baa", "abcd", "abca", "cab", "cad"]
        //   baa  vs abcd → first difference at index 0 → edge b → a
        //   abcd vs abca → first difference at index 3 → edge d → a
        //   abca vs cab  → first difference at index 0 → edge a → c
        //   cab  vs cad  → first difference at index 2 → edge b → d
        // So after the loops above:
        //   adj   = { a=[c], b=[a, d], c=[], d=[a] }
        //   inDeg = { a=2, b=0, c=1, d=1 }   → only b has in-degree 0, so the queue starts with b

        // Kahn's topological sort over the derived graph
        Queue<Character> q = new ArrayDeque<>();
        for (char c : inDeg.keySet()) if (inDeg.get(c) == 0) q.offer(c);

        StringBuilder sb = new StringBuilder();
        while (!q.isEmpty()) {
            char c = q.poll();
            sb.append(c);
            for (char nxt : adj.get(c))
                if (inDeg.merge(nxt, -1, Integer::sum) == 0) q.offer(nxt);
        }

        return sb.length() == inDeg.size() ? sb.toString() : "";  // leftover chars ⇒ cycle ⇒ ""
    }
}
```

> 🔑 **Key Insight:** This is a graph-*construction* problem that looks like a topological-sort problem. Once the edges are built correctly, the Kahn's loop is the same as in Course Schedule II. A leftover (unprocessed) character means a cycle in the alphabet, so there is no valid order.

<details>
<summary><b>🤔 Doubt: The Striver video (G-26) has a shorter solution — which one should I use?</b></summary>

Use the solution above. The video solves the **old GFG version**: `findOrder(String[] dict, int N, int K)`. That version promised two things:

1. The input is always valid. A valid order always exists.
2. The alphabet is exactly the first `K` letters.

So the video's code skips checks that LC 269 and the **current** GFG version (`words[]` only) need:

| Check | Video (old spec) | This note | What goes wrong without it |
|---|---|---|---|
| **Prefix trap** (`"abc"` before `"ab"`) | ❌️ none | ✅ `return ""` | Invalid input gets a wrong order instead of `""` |
| **Cycle check** (output size < number of letters) | ❌️ none | ✅ `sb.length() == inDeg.size()` | A cyclic input returns a partial string instead of `""` |
| **Which letters** | all `K` letters `0..K-1` | only letters that appear in `words` | Unused letters get into the answer. The new spec gives no `K` |
| **Duplicate edges** | kept in a `List` | `Set` — each edge counts once | No bug. In-degree counts the duplicates too, so it stays correct |

**What to take from the video:** the core idea is the same — compare adjacent words, take the first differing character as an edge, then run Kahn's. The video also uses an `int[]` in-degree and `List<List<Integer>>`. This is faster than `HashMap<Character, …>`, and many interviewers like it. Here is the note's logic in that array style, with both checks kept:

```java
public String findOrder(String[] words) {
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < 26; i++) {
        adj.add(new ArrayList<>());
    }
    int[] inDeg = new int[26];
    boolean[] present = new boolean[26];
    for (String w : words) {
        for (char ch : w.toCharArray()) {
            present[ch - 'a'] = true;
        }
    }

    for (int i = 0; i < words.length - 1; i++) {
        String a = words[i], b = words[i + 1];
        if (a.length() > b.length() && a.startsWith(b)) {
            return "";                                   // prefix trap
        }
        int len = Math.min(a.length(), b.length());
        for (int j = 0; j < len; j++) {
            if (a.charAt(j) != b.charAt(j)) {
                adj.get(a.charAt(j) - 'a').add(b.charAt(j) - 'a');
                inDeg[b.charAt(j) - 'a']++;
                break;                                   // only the FIRST difference
            }
        }
    }

    Queue<Integer> q = new ArrayDeque<>();
    int letters = 0;
    for (int c = 0; c < 26; c++) {
        if (present[c]) {
            letters++;
            if (inDeg[c] == 0) {
                q.offer(c);
            }
        }
    }

    StringBuilder sb = new StringBuilder();
    while (!q.isEmpty()) {
        int c = q.poll();
        sb.append((char) ('a' + c));
        for (int nxt : adj.get(c)) {
            if (--inDeg[nxt] == 0) {
                q.offer(nxt);
            }
        }
    }
    return sb.length() == letters ? sb.toString() : "";  // cycle check
}
```

> 🗣️ **In the interview:** say both edge cases out loud — the **prefix trap** and the **cycle**. This problem tests them, and the video never mentions them.

---

</details>
<br/>

---

<a id="23-detect-cycle-in-a-directed-graph-kahns-bfs-based"></a>
## 23. Detect Cycle in a Directed Graph (Kahn's BFS Based) 🔥🔥

> 🔗 **Practice:** [LC 207 — Course Schedule](https://leetcode.com/problems/course-schedule/) — LeetCode | Medium 🔥🔥

🔍 **Problem Statement:** Detect whether a directed graph contains a cycle using Kahn's Algorithm.

> 🔑 **Key Insight:** If a directed graph has a cycle, Kahn's algorithm gets stuck at some point. No vertex has in-degree 0, but unprocessed vertices remain. We count how many vertices are dequeued. If `count < V`, there is a cycle.

**Algorithm:**
1. Compute in-degrees and enqueue all vertices with in-degree 0
2. Process the queue (Kahn's algorithm), counting each dequeued vertex
3. For each dequeued vertex, decrement the in-degrees of its adjacent vertices. Enqueue any that reach 0
4. If the total count of processed vertices is less than V, the graph has a cycle

```java
private static boolean hasCycleKahns(ArrayList<ArrayList<Integer>> adj, int vertices) {
    int[] inDegree = new int[vertices];

    for (int u = 0; u < vertices; u++) {
        for (int v : adj.get(u)) {
            inDegree[v]++;
        }
    }

    Queue<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < vertices; i++) {
        if (inDegree[i] == 0) {
            q.offer(i);
        }
    }

    int count = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        count++;

        for (int v : adj.get(u)) {
            inDegree[v]--;
            if (inDegree[v] == 0) {
                q.offer(v);
            }
        }
    }

    return count != vertices;  // if count < V, cycle exists
}
```

**⚡ Time Complexity:** O(V + E) — same as Kahn's algorithm / BFS  
**💾 Auxiliary Space:** O(V)

> 📝 **Note:** When there is a cycle, the vertices in the cycle never reach in-degree 0. Each one depends on another one in the cycle. So `count` stays less than `V`.

<details>
<summary><b>🤔 Doubt: Can count ever be greater than V?</b></summary>

**No — `count` can never exceed `V`.** Here is why:

A vertex is enqueued **only when its in-degree drops to exactly 0**. In-degrees only go **down**, never up. So once a vertex is enqueued and dequeued, it can never enter the queue again.

**Each vertex is processed at most once → `count ≤ V` always.**

The only two possible outcomes:

| Result | Meaning |
|:---|:---|
| `count == V` | Every vertex was processed — no cycle |
| `count < V` | Some vertices were stuck. Their in-degree never reached 0, because cycle edges kept it above 0. A cycle exists |

**Why stuck vertices stay stuck:** Take a cycle like `A → B → C → A`. Each node has at least one incoming edge from inside the cycle. Even after all non-cycle nodes are processed, `A`, `B`, `C` still have in-degree ≥ 1. So none of them is ever enqueued.

**Concrete example:** Graph: `0→1, 1→2, 2→3, 3→1` (V = 4)

In-degrees: `0→0, 1→2, 2→1, 3→1`

| Step | Queue | Dequeue | In-degree Update | count |
|:---:|:---|:---:|:---|:---:|
| Init | [0] | — | — | 0 |
| 1 | [] | 0 | inDeg[1]: 2→1 (not 0, skip) | 1 |
| — | [] | queue empty, stop | — | 1 |

`count = 1`, `vertices = 4` → `1 < 4` → **cycle detected**

Nodes 1, 2, 3 form the cycle `1→2→3→1`. Their in-degrees never reach 0, so they are never enqueued. Only node 0 (the only entry point) gets processed.

---

</details>
<br/>

<details>
<summary><b>🤔 Doubt: LC 207 (Course Schedule) code looks different from the §23 code — why?</b></summary>

The algorithm is the same. Only the **input** and the **question** change. §23 gets a ready adjacency list and asks "is there a cycle?". LC 207 gives an **edge list** and asks "can you finish?" — the opposite yes/no.

| | §23 — `hasCycleKahns` | LC 207 — `canFinish` |
|---|---|---|
| Input | `adj` — `adj.get(u)` = the neighbours of `u` | `prerequisites[][]` — one **edge** per row |
| Edge direction | `u → v` for each `v` in `adj.get(u)` | `[a, b]` means **b → a** (take `b` before `a`) |
| Build step | none — `adj` is given | build `adj` and `indeg` from the rows first |
| Return | `count != V` → cycle **exists** | `count == V` → **can** finish (no cycle) |

**Three bugs I made** when I copied the §23 idea onto the LC 207 input:

| Wrong code | Why it is wrong | Fix |
|---|---|---|
| `for (int v : prerequisites[i]) indeg[v]++;` | Adds 1 to **both** `a` and `b`. Only `a` has an incoming edge | `indeg[p[0]]++` |
| `for (int v : prerequisites[u])` | `prerequisites[u]` is the `u`-th **edge**, not the neighbours of course `u`. It can also throw `ArrayIndexOutOfBoundsException` when `u ≥ prerequisites.length` | build `adj` first, then loop over `adj.get(u)` |
| `return numCourses != count;` | That is §23's "cycle exists" answer. LC 207 asks the opposite | `return count == numCourses;` |

**LC 207 — correct version:**

```java
class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < numCourses; i++) {
            adj.add(new ArrayList<>());
        }
        int[] indeg = new int[numCourses];
        for (int[] p : prerequisites) {
            adj.get(p[1]).add(p[0]);   // edge b → a : take b before a
            indeg[p[0]]++;
        }

        Queue<Integer> q = new ArrayDeque<>();
        for (int i = 0; i < numCourses; i++) {
            if (indeg[i] == 0) {
                q.offer(i);
            }
        }

        int count = 0;
        while (!q.isEmpty()) {
            int u = q.poll();
            count++;
            for (int v : adj.get(u)) {
                if (--indeg[v] == 0) {
                    q.offer(v);
                }
            }
        }
        return count == numCourses;   // every course processed → no cycle → can finish
    }
}
```

> 🗣️ **Rule for any LeetCode graph input:** before you write code, say two things out loud — (1) is it an **edge list** or an **adjacency list**? (2) which way does each pair **point**? For Course Schedule, `[a, b]` means `b → a`.

---

</details>
<br/>

---

<a id="lc-802-eventual-safe-states"></a>
### 23.a — LC 802: Find Eventual Safe States 🔥

> 🔗 **LeetCode:** [LC 802 — Find Eventual Safe States](https://leetcode.com/problems/find-eventual-safe-states/) | Medium

🔢 **Problem Statement:** A node is **terminal** if it has no outgoing edges. A node is **safe** if *every* path starting from it reaches a terminal node in a finite number of steps. Return all safe nodes in ascending order.

📐 **Why this is the natural next step after §23:** §23 asks a yes/no question: *does the graph contain a cycle?* This problem asks a finer question: *which nodes are unaffected by every cycle?* It uses the same Kahn's steps, with two swaps:

| | §23 — Detect Cycle | §23.a — LC 802 |
|---|---|---|
| Graph walked | as given | **reversed** (flip every edge) |
| Counter used | in-degree | **out-degree** |
| Answer read from | `count < V` ⇒ cycle | nodes that **were** dequeued ⇒ safe |

> 🔑 **Key Insight:** "Safe" means *cannot reach a cycle*. Terminal nodes (out-degree 0) are safe by definition. A node becomes safe once **all** of its exits lead to safe nodes. That is the same as "out-degree drops to 0" if we remove safe nodes one at a time. To work backwards from terminal nodes, we must walk *into* a node, so we build the reverse graph. A node that is never dequeued is either in a cycle or leads into one.

**Worked example** — `graph = [[1,2],[2,3],[5],[0],[5],[],[]]` → answer `[2, 4, 5, 6]`:

```text
   ┌──────────────┐
   ▼              │
   0 ──▶ 1 ──▶ 3 ─┘        0 → 1 → 3 → 0  is a cycle
   │     │
   └──▶  2 ──▶ 5 ◀── 4
                    6      5 and 6 have no outgoing edges
```

| Node | Verdict | Why |
|:---:|:---:|:---|
| 5, 6 | ✅ safe | terminal — out-degree 0 |
| 2, 4 | ✅ safe | single exit, and it lands on 5 |
| 0, 1, 3 | ❌️ unsafe | sit **on** the cycle `0 → 1 → 3 → 0` |

Note that `1 → 2` and `0 → 2` are edges into safe nodes, so they do not matter. Safety needs **every** path to end at a terminal node. One bad exit makes the node unsafe.

```java
class Solution {
    public List<Integer> eventualSafeNodes(int[][] graph) {
        int n = graph.length;
        List<List<Integer>> rev = new ArrayList<>();
        for (int i = 0; i < n; i++) rev.add(new ArrayList<>());

        int[] outDeg = new int[n];
        for (int u = 0; u < n; u++) {
            outDeg[u] = graph[u].length;
            for (int v : graph[u]) {
                rev.get(v).add(u);              // flip u → v into v → u
            }
        }

        Queue<Integer> q = new ArrayDeque<>();
        for (int i = 0; i < n; i++) {
            if (outDeg[i] == 0) q.offer(i);     // terminal ⇒ trivially safe
        }

        boolean[] safe = new boolean[n];
        while (!q.isEmpty()) {
            int u = q.poll();
            safe[u] = true;
            for (int w : rev.get(u)) {          // w → u in the ORIGINAL graph
                if (--outDeg[w] == 0) {
                    q.offer(w);                 // every exit of w is now known safe
                }
            }
        }

        List<Integer> ans = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            if (safe[i]) ans.add(i);
        }
        return ans;                             // ascending for free — we scanned i upward
    }
}
```

**⚡ Time Complexity:** O(V + E) — one reverse-graph build + one Kahn's pass
**💾 Auxiliary Space:** O(V + E) — the reversed adjacency list takes most of the space

> 📝 **Note:** No sort is needed at the end. The ascending `for i` loop over the `safe[]` flags already gives ascending order. Many submitted solutions call `Collections.sort()` for no reason.

<details>
<summary><b>💡 Insight: The DFS 3-colour alternative (ties back to §20)</b></summary>

§20 detects a directed cycle with DFS. It colours nodes **white** (unvisited), **grey** (on the current recursion stack) or **black** (fully explored, no cycle below). LC 802 needs no new idea. The answer *is* the black set:

```java
class Solution {
    public List<Integer> eventualSafeNodes(int[][] graph) {
        int[] colour = new int[graph.length];       // 0 white, 1 grey, 2 black
        List<Integer> ans = new ArrayList<>();
        for (int i = 0; i < graph.length; i++) {
            if (dfs(graph, colour, i)) ans.add(i);
        }
        return ans;
    }

    private boolean dfs(int[][] graph, int[] colour, int u) {
        if (colour[u] > 0) return colour[u] == 2;   // grey ⇒ cycle ⇒ unsafe; black ⇒ safe
        colour[u] = 1;                              // enter the recursion stack
        for (int v : graph[u]) {
            if (!dfs(graph, colour, v)) return false;
        }
        colour[u] = 2;                              // all exits safe ⇒ safe
        return true;
    }
}
```

**Which to choose:**
- Choose the Kahn's version if the interviewer just asked you §23. It reuses the code you already wrote.
- Choose the 3-colour version if recursion depth is safe and you want fewer lines.
- Both are O(V + E).

---

</details>
<br/>

---

<a id="24-topological-sorting-dfs-based-algorithm"></a>
## 24. Topological Sorting (DFS Based Algorithm) 🔥

> 🔗 **Practice:** [LC 210 — Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) — LeetCode | Medium

📖 Another way to do topological sorting, using DFS and a stack.

> 🔑 **Key Idea:** Do a normal DFS traversal. After all descendants of a vertex are pushed to the stack, push the vertex itself. At the end, pop all items from the stack. This gives the topological order.

The invariant: a vertex is pushed to the stack only after all its dependents (reachable vertices) have been pushed.

**① The input DAG:**

```mermaid
flowchart TD
    subgraph Graph ["Graph"]
        direction LR
        N0(("0")) --> N1(("1"))
        N1 --> N3(("3"))
        N3 --> N4(("4"))
        N2(("2")) --> N3
        N2 --> N4
    end

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff,stroke-width:2px;

    class N0,N1,N2,N3,N4 purple;
```

**② `DFS(0)` — the call chain, and the pushes it makes on the way back up:**

```mermaid
flowchart TD
    subgraph DFS ["DFS Call Tree — from vertex 0"]
        direction TB
        D0["DFS(0)"] --> D1["DFS(1)"]
        D1 --> D3["DFS(3)"]
        D3 --> D4["DFS(4)"]

        D4 -.-> P4[/"st.push(4)"/]
        D3 -.-> P3[/"st.push(3)"/]
        D1 -.-> P1[/"st.push(1)"/]
        D0 -.-> P0[/"st.push(0)"/]
    end

    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff,stroke-width:2px;
    classDef green fill:#059669,stroke:#059669,color:#fff,stroke-width:2px;

    class D0,D1,D3,D4 cyan;
    class P0,P1,P3,P4 green;
```

**③ `DFS(2)` — the last unvisited root — and the final stack:**

```mermaid
flowchart TD
    subgraph DFS2 ["DFS Call Tree — from vertex 2"]
        direction TB
        D2["DFS(2)"] -.-> P2[/"st.push(2)"/]
    end

    subgraph Stack ["Stack"]
        direction TB
        S2["2 (Top)"] --- S0["0"] --- S1["1"] --- S3["3"] --- S4["4 (Bottom)"]
    end

    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff,stroke-width:2px;
    classDef green fill:#059669,stroke:#059669,color:#fff,stroke-width:2px;
    classDef orange fill:#D97706,stroke:#D97706,color:#fff,stroke-width:2px;

    class D2 cyan;
    class P2 green;
    class S0,S1,S2,S3,S4 orange;
```

> Read ② then ③ in order. The first DFS root pushes `4, 3, 1, 0`. The second root pushes `2`. So the stack ends up `2, 0, 1, 3, 4` from top to bottom. Popping it gives the topological order `2 0 1 3 4`. `DFS(2)` never visits `3` or `4` again, because they are already marked visited.

**Algorithm:**
1. Create a visited array and an empty stack
2. For each unvisited vertex, run DFS. First visit all its unvisited adjacent vertices, using recursion
3. After all descendants of a vertex are fully processed, push the vertex onto the stack
4. Pop and print all elements from the stack. This is the topological order

```java
private static void topologicalSortDFS(ArrayList<ArrayList<Integer>> adj, int vertices) {
    boolean[] visited = new boolean[vertices];
    Deque<Integer> stack = new ArrayDeque<>();

    for (int i = 0; i < vertices; i++) {
        if (!visited[i]) {
            topSortDFSUtil(adj, i, visited, stack);
        }
    }

    while (!stack.isEmpty()) {
        System.out.print(stack.pop() + " ");
    }
}

private static void topSortDFSUtil(ArrayList<ArrayList<Integer>> adj, int source,
                                    boolean[] visited, Deque<Integer> stack) {
    visited[source] = true;

    for (int v : adj.get(source)) {
        if (!visited[v]) {
            topSortDFSUtil(adj, v, visited, stack);
        }
    }

    stack.push(source);  // push AFTER all descendants are processed
}
```

**⚡ Time Complexity:** O(V + E) — same as DFS  
**💾 Auxiliary Space:** O(V) — for stack and visited array

#### 🔍 Dry Run

| DFS Call | Action | Stack (bottom → top) |
|:---|:---|:---|
| DFS(0) → DFS(1) → DFS(3) → DFS(4) | 4 has no unvisited adjacent | [4] |
| Backtrack to 3 | 3 done | [4, 3] |
| Backtrack to 1 | 1 done | [4, 3, 1] |
| Backtrack to 0 | 0 done | [4, 3, 1, 0] |
| Outer loop `i=2` → DFS(2) | 2's adjacents (3, 4) already visited | [4, 3, 1, 0, 2] |

**Pop order (topological sort):** 2, 0, 1, 3, 4

---

<a id="25-shortest-path-in-dag"></a>
## 25. Shortest Path in DAG ⚡

> 🔗 **Practice:** [Shortest Path in DAG](https://www.geeksforgeeks.org/problems/shortest-path-in-undirected-graph/1) — GFG | Medium

🔍 **Problem Statement:** Given a weighted Directed Acyclic Graph (DAG) and a source vertex, find the shortest distance from the source to every other vertex.

> 🔑 **Key Insight:** Since the graph is a DAG, we first find the topological order. Then we process vertices in that order. For each vertex, relax all its adjacent edges. This takes O(V + E). That is faster than Dijkstra's O((V+E) log V) and Bellman-Ford's O(VE).

<img src="img/shortest_path_in_dag.png" alt="Shortest path in a DAG — graph, dist[] trace in topological order, two examples" width="600">

In example-2, the shortest path from 1 to 0 is infinite. There is no path from 1 to 0. There is only a path from 0 to 1.

**Algorithm:**
1. Set all distances to ∞, and the distance of the source to 0
2. Find the topological sort of the DAG
3. Process vertices in topological order. For each vertex `u`, relax all adjacent edges `(u, v)`

**Relax Operation:** If `dist[v] > dist[u] + weight(u, v)`, update `dist[v] = dist[u] + weight(u, v)`

Now see it with the Example-1 diagram:

Source = 0, Topological Sort: 0, 1, 4, 2, 5, 3

| Process Vertex | dist[] After |
|:---:|:---|
| 0 | [0, 2, ∞, ∞, 1, ∞] |
| 1 | [0, 2, 5, ∞, 1, ∞] |
| 4 | [0, 2, 3, ∞, 1, 5] |
| 2 | [0, 2, 3, 9, 1, 5] |
| 5 | [0, 2, 3, 6, 1, 5] |
| 3 | Final distances |

```java
private static void shortestPathDAG(ArrayList<ArrayList<int[]>> adj, int vertices, int source) {
    // Step 1: Topological sort using Kahn's BFS
    int[] inDegree = new int[vertices];
    for (int u = 0; u < vertices; u++) {
        for (int[] edge : adj.get(u)) {
            inDegree[edge[0]]++;
        }
    }

    Queue<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < vertices; i++) {
        if (inDegree[i] == 0) q.offer(i);
    }

    int[] topoOrder = new int[vertices];
    int idx = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        topoOrder[idx++] = u;
        for (int[] edge : adj.get(u)) {
            if (--inDegree[edge[0]] == 0) q.offer(edge[0]);
        }
    }

    // Step 2: Relax edges in topological order
    int[] dist = new int[vertices];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[source] = 0;

    for (int u : topoOrder) {
        if (dist[u] == Integer.MAX_VALUE) continue; // unreachable, skip
        for (int[] edge : adj.get(u)) {
            int v = edge[0], weight = edge[1];
            if (dist[u] + weight < dist[v]) {
                dist[v] = dist[u] + weight;
            }
        }
    }

    // Print result
    for (int i = 0; i < vertices; i++) {
        System.out.println("dist[" + i + "] = " + (dist[i] == Integer.MAX_VALUE ? "∞" : dist[i]));
    }
}
```

> 📝 **Note:** `adj` stores pairs `int[] {neighbor, weight}`. The skip for `dist[u] == MAX_VALUE` avoids integer overflow. Without it, we would add a weight to an unreachable vertex.

**⚡ Time Complexity:** O(V + E) — topological sort O(V+E) + relaxation O(V+E)
**💾 Auxiliary Space:** O(V)

> ⚖️ **Why not Dijkstra or Bellman-Ford?** For a DAG, this topological sort approach is optimal at O(V+E). Dijkstra takes O((V+E) log V) and Bellman-Ford takes O(VE). A DAG has no cycles. So processing in topological order visits each vertex exactly once, in the correct dependency order.

---

<a id="lc-1462-course-schedule-iv"></a>
### 25.a — LC 1462: Course Schedule IV ⚡

> 🔗 **LeetCode:** [LC 1462 — Course Schedule IV](https://leetcode.com/problems/course-schedule-iv/) | Medium

🔢 **Problem Statement:** Given `n` courses and a list of direct prerequisite pairs `[a, b]` (a must be taken before b), answer a batch of queries `[u, v]`: *is `u` a prerequisite of `v`* — **directly or transitively**?

📐 **Why this closes out the DAG block:** §21–§25 all *use* a topological order to produce one answer (an ordering, a cycle verdict, a distance array). This problem asks for **reachability between any pair**, answered many times. So the cost model changes. You compute the full **transitive closure** once. Then every query is an O(1) lookup.

> 🔑 **Key Insight:** Reachability is shortest-path with boolean weights. Swap `min(dist)` for `OR` and `+` for `AND`. Then the Dijkstra-style method becomes a closure computation. With `n ≤ 100`, the simple O(n³) triple loop is fine. It is also the right choice.

#### Approach 1 — Floyd-Warshall transitive closure

Floyd-Warshall's invariant: after the outer loop finishes iteration `k`, `reach[i][j]` is true iff a path from `i` to `j` exists **using only nodes `0…k` as intermediates**. Run `k` up to `n-1`, and every node has been allowed as an intermediate.

> ⚠️ **The loop order cannot be changed.** `k` **must** be the outermost loop. Putting `i` or `j` outside is the most common Floyd-Warshall bug. It computes paths through the wrong set of intermediates. It gives wrong answers on some graphs, with no error.

```java
class Solution {
    public List<Boolean> checkIfPrerequisite(int n, int[][] prerequisites, int[][] queries) {
        boolean[][] reach = new boolean[n][n];
        for (int[] p : prerequisites) {
            reach[p[0]][p[1]] = true;                   // seed with the direct edges
        }

        for (int k = 0; k < n; k++) {                   // k = allowed intermediate — MUST be outermost
            for (int i = 0; i < n; i++) {
                if (!reach[i][k]) continue;             // no i → k, so k opens nothing for i
                for (int j = 0; j < n; j++) {
                    if (reach[k][j]) reach[i][j] = true; // i → k → j
                }
            }
        }

        List<Boolean> ans = new ArrayList<>();
        for (int[] q : queries) {
            ans.add(reach[q[0]][q[1]]);
        }
        return ans;
    }
}
```

**⚡ Time Complexity:** O(V³ + Q) — 10⁶ for `n = 100`, plus O(1) per query
**💾 Auxiliary Space:** O(V²) — the closure matrix

> 📝 **Note:** Write the `if (!reach[i][k]) continue;` guard, even though it does not change the complexity class. On sparse graphs it skips the whole inner loop for most `(i, k)` pairs. It usually makes the real running time 3–5× faster.

<details>
<summary><b>💡 Insight: Approach 2 — Kahn's + inherited BitSets (better on sparse graphs)</b></summary>

Floyd-Warshall does not use the fact that the input is a **DAG**. If the input is a DAG, one topological pass computes the same closure. Process nodes in topological order. Each node inherits the full predecessor set of every node that points at it. This is correct because of the topological order. When `u` is dequeued, every predecessor of `u` has already pushed its set into `pre[u]`. So `pre[u]` is final.

```java
class Solution {
    public List<Boolean> checkIfPrerequisite(int n, int[][] prerequisites, int[][] queries) {
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < n; i++) adj.add(new ArrayList<>());

        int[] inDeg = new int[n];
        for (int[] p : prerequisites) {
            adj.get(p[0]).add(p[1]);
            inDeg[p[1]]++;
        }

        BitSet[] pre = new BitSet[n];                   // pre[v] = every course that must precede v
        for (int i = 0; i < n; i++) pre[i] = new BitSet(n);

        Queue<Integer> q = new ArrayDeque<>();
        for (int i = 0; i < n; i++) {
            if (inDeg[i] == 0) q.offer(i);
        }

        while (!q.isEmpty()) {
            int u = q.poll();
            for (int v : adj.get(u)) {
                pre[v].or(pre[u]);                      // v inherits everything before u…
                pre[v].set(u);                          // …and u itself
                if (--inDeg[v] == 0) q.offer(v);
            }
        }

        List<Boolean> ans = new ArrayList<>();
        for (int[] query : queries) {
            ans.add(pre[query[1]].get(query[0]));       // note the flip: is query[0] inside pre-set of query[1]
        }
        return ans;
    }
}
```

**⚡ Time:** O(V·E / 64) — each edge merges one V-bit set, 64 bits at a time
**💾 Space:** O(V² / 64) — `n` BitSets of `n` bits

**When it wins:** large sparse DAGs, where `E ≪ V²`. At `n = 100` it is not worth the extra code. But it is the answer to *"what if n were 10⁵?"*, which is the most likely follow-up.

**⚠️ Requires a DAG.** With a cycle, Kahn's gets stuck. The nodes in the cycle keep empty or partial sets. The answer is wrong, with no error. Floyd-Warshall has no such need, and it handles cyclic graphs with no change. LC 1462 guarantees acyclic input. A variant might not.

---

</details>
<br/>

> ⚖️ **Floyd-Warshall vs Dijkstra vs Bellman-Ford (§26 / §28):** all three answer shortest-path. They differ in *how many sources* and *which weights*. Floyd-Warshall is the all-pairs one. It is O(V³) and handles negative edges (not negative cycles). Its boolean form is this transitive closure. Use it when `V` is small (≲ 400) and you need every pair.

<a id="lc-2115-find-all-possible-recipes"></a>
### 25.b — LC 2115: Find All Possible Recipes from Given Supplies ⚡

> 🔗 **LeetCode:** [LC 2115 — Find All Possible Recipes from Given Supplies](https://leetcode.com/problems/find-all-possible-recipes-from-given-supplies/) | Medium  
> 🎯 **Optional extra rep.** It is the same Kahn's algorithm as LC 210, with string names instead of numbers. If you want one more practice problem, do it last, after the rest of the topological-sort block.

🔢 **Problem Statement:** You have `recipes[i]`, each needing every ingredient in `ingredients.get(i)`, plus an unlimited stock of `supplies`. An ingredient can itself be a recipe. Return every recipe you can make in the end.

> 🔑 **Key Insight:** This is §21's Kahn's algorithm with different words. `inDegree[recipe] = number of ingredients it still needs`. The **supplies are the in-degree-0 start set**. There is one difference from the textbook Kahn's. When a recipe's counter hits zero, it is *both* an answer **and** a new available ingredient. So it goes back on the queue.

| Kahn's (§21) | LC 2115 |
|---|---|
| vertex | recipe **or** ingredient (strings, so use maps not arrays) |
| edge `u → v` | "ingredient `u` is needed by recipe `v`" |
| in-degree 0 seed | the `supplies` array |
| dequeue order | the answer set (order is unconstrained here) |

```java
class Solution {
    public List<String> findAllRecipes(String[] recipes, List<List<String>> ingredients, String[] supplies) {
        Map<String, List<String>> adj = new HashMap<>();   // ingredient → recipes that need it
        Map<String, Integer> need = new HashMap<>();       // recipe → ingredients still missing

        for (int i = 0; i < recipes.length; i++) {
            need.put(recipes[i], ingredients.get(i).size());
            for (String ing : ingredients.get(i)) {
                adj.computeIfAbsent(ing, k -> new ArrayList<>()).add(recipes[i]);
            }
        }

        Queue<String> q = new ArrayDeque<>(Arrays.asList(supplies));   // the in-degree-0 frontier

        List<String> made = new ArrayList<>();
        while (!q.isEmpty()) {
            String item = q.poll();
            for (String r : adj.getOrDefault(item, List.of())) {
                if (need.merge(r, -1, Integer::sum) == 0) {
                    made.add(r);
                    q.offer(r);            // a finished recipe is itself an ingredient
                }
            }
        }
        return made;
    }
}
```

**⚡ Time Complexity:** O(N + Σ|ingredients|) — every ingredient edge relaxed once
**💾 Auxiliary Space:** O(N + Σ|ingredients|) — the two maps

> ⚠️ **The trap:** a recipe whose ingredients form a cycle (`A` needs `B`, `B` needs `A`) never reaches count 0. It is correctly left out. This is Kahn's cycle behaviour, and it works with no extra code. But suppose the input allowed a **duplicate** ingredient inside one recipe. Then `need` would start too high, while only one edge lowers it. The recipe would be wrongly left out. LC guarantees distinct ingredients. A changed version of the problem might not. If unsure, remove duplicates with a `Set` first.

---

<a id="26-dijkstras-shortest-path-algorithm"></a>
## 26. Dijkstra's Shortest Path Algorithm 🔥🔥

> 🔗 **Practice:** [Dijkstra's Algorithm](https://www.geeksforgeeks.org/problems/implementing-dijkstra-set-1-adjacency-matrix/1) — GFG | Medium

📖 **Dijkstra's Algorithm** finds the shortest distance from a source vertex to every other vertex. The graph must have **non-negative** edge weights.

<img src="img/dijkstras_intro_graph.png" alt="Dijkstra's Algorithm Graph and Output Table" width="700">

### Algorithm

1. Initialize `dist[source] = 0`, all others `dist[v] = ∞`
2. Keep a set of finalized vertices (empty at the start)
3. Repeat V times:
   - Pick the unfinalized vertex `u` with minimum `dist[u]`
   - Finalize `u`
   - **Relax** all adjacent `v` of `u`: if `dist[v] > dist[u] + weight(u,v)`, update `dist[v]`

> 🔑 **Relax Operation:** `if (dist[v] > dist[u] + weight(u,v)) then dist[v] = dist[u] + weight(u,v)`

<img src="img/dijkstras_complex_graph.png" alt="Dijkstra's Algorithm Complex Dry Run Graph" width="700">

#### 🔍 Dry Run

Source = A

| Step | Finalize | dist[A] | dist[B] | dist[C] | dist[D] | dist[E] | dist[F] | dist[G] | dist[H] | dist[I] |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Init | — | 0 | ∞ | ∞ | ∞ | ∞ | ∞ | ∞ | ∞ | ∞ |
| 1 | A | **0** | 4 | 8 | ∞ | ∞ | ∞ | ∞ | ∞ | ∞ |
| 2 | B (4) | 0 | **4** | 8 | 12 | ∞ | ∞ | ∞ | ∞ | ∞ |
| 3 | C (8) | 0 | 4 | **8** | 12 | 15 | 9 | ∞ | ∞ | ∞ |
| 4 | F (9) | 0 | 4 | 8 | 12 | 15 | **9** | ∞ | 11 | ∞ |
| 5 | H (11)| 0 | 4 | 8 | 12 | 15 | 9 | 25 | **11**| 21 |
| 6 | D (12)| 0 | 4 | 8 | **12**| 14 | 9 | 19 | 11 | 21 |
| 7 | E (14)| 0 | 4 | 8 | 12 | **14**| 9 | 19 | 11 | 21 |
| 8 | G (19)| 0 | 4 | 8 | 12 | 14 | 9 | **19**| 11 | 21 |
| 9 | I (21)| 0 | 4 | 8 | 12 | 14 | 9 | 19 | 11 | **21**|

### Simple Implementation (Adjacency Matrix)

```java
private static int[] dijkstra(int[][] graph, int V, int source) {
    int[] dist = new int[V];
    boolean[] finalized = new boolean[V];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[source] = 0;

    for (int count = 0; count < V - 1; count++) {
        // Pick minimum distance unfinalized vertex
        int u = -1;
        for (int i = 0; i < V; i++) {
            if (!finalized[i] && (u == -1 || dist[i] < dist[u])) {
                u = i;
            }
        }

        finalized[u] = true;

        // Relax adjacent vertices
        for (int v = 0; v < V; v++) {
            if (graph[u][v] != 0 && !finalized[v]
                    && dist[u] != Integer.MAX_VALUE
                    && dist[u] + graph[u][v] < dist[v]) {
                dist[v] = dist[u] + graph[u][v];
            }
        }
    }
    return dist;
}
```

**⚡ Time Complexity:** Θ(V²)  
**💾 Auxiliary Space:** O(V)

### Optimized with Min Heap

With adjacency list + min heap (priority queue):

| Implementation | Time Complexity |
|:---|:---:|
| Adjacency Matrix + Array | Θ(V²) |
| Adjacency List + Min Heap | O((V + E) log V) |

> 📝 **Note:** Java's `PriorityQueue` and C++ `priority_queue` do not support decrease-key. Workaround: insert the new (distance, vertex) pair and leave the old one in the queue. When you extract a vertex that is already finalized, skip it.

```java
// adj.get(u) holds int[]{neighbor, weight}
private static int[] dijkstra(List<List<int[]>> adj, int V, int source) {
    int[] dist = new int[V];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[source] = 0;

    // min-heap ordered by distance: int[]{vertex, dist}
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
    pq.offer(new int[]{source, 0});

    while (!pq.isEmpty()) {
        int[] top = pq.poll();
        int u = top[0], d = top[1];

        if (d > dist[u]) continue;  // stale entry — a shorter path was already finalized

        for (int[] edge : adj.get(u)) {
            int v = edge[0], w = edge[1];
            if (dist[u] + w < dist[v]) {     // relax
                dist[v] = dist[u] + w;
                pq.offer(new int[]{v, dist[v]});
            }
        }
    }
    return dist;
}
```

> 🐛 **The one bug everyone makes:** forgetting the `if (d > dist[u]) continue;` skip. Without it, you process old heap entries again. The code then gets slower than O((V+E) log V), with no error. This skip replaces decrease-key (lazy deletion). Always write it first.

### Why Dijkstra Fails with Negative Weights

```text
        2
  A ───────▶ B
   ╲         ▲
  5 ╲        │ -10
     ▼       │
       C ────┘
```

Source A. Dijkstra pops B first (dist 2) and finalizes it. Then it pops C (dist 5) and finds A→C→B = 5 + (−10) = −5, which is shorter than 2. But B is already finalized. Classic Dijkstra (with a `visited` / finalized set) never fixes it and returns 2. That answer is wrong.

> 📝 **Note:** the lazy heap version above (§26, "Optimized with Min Heap") has no `visited` set. It would push B again and fix it in this small case. But with negative edges it can process vertices many times, so the O((V + E) log V) bound no longer holds. Use Bellman-Ford instead.

### Interesting Facts

- ❌️ Adding a constant to all edge weights does **NOT** preserve shortest paths (different paths have a different number of edges)
- ✅ Multiplying all edge weights by a **positive** constant **does** preserve shortest paths (the same factor applies to every edge). A negative or zero factor does not.

> ⚠️ **Warning:** Dijkstra's does **NOT** work with negative weight edges. Use Bellman-Ford for graphs with negative weights.

<img src="img/negative_weights.png" alt="Why Dijkstra fails with negative weights" width="550">

---

<a id="lc-743-network-delay-time"></a>
## 27. LC 743 — Network Delay Time 🔥

> 🔗 **LeetCode:** [LC 743 — Network Delay Time](https://leetcode.com/problems/network-delay-time/) | Medium

**Problem:** A signal starts at node `k` and travels along directed edges `times[i] = (u, v, w)` taking `w` time. Return the time for **all** `n` nodes to receive it, or `-1` if some node is unreachable. This is single-source Dijkstra. The answer is the **maximum** of all shortest distances.

**⚡ Time Complexity:** O((V + E) log V)  
**💾 Space Complexity:** O(V + E)

```java
class Solution {
    public int networkDelayTime(int[][] times, int n, int k) {
        List<List<int[]>> adj = new ArrayList<>();
        for (int i = 0; i <= n; i++) adj.add(new ArrayList<>());
        for (int[] t : times) adj.get(t[0]).add(new int[]{t[1], t[2]});

        int[] dist = new int[n + 1];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[k] = 0;

        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
        pq.offer(new int[]{k, 0});

        while (!pq.isEmpty()) {
            int[] top = pq.poll();
            int u = top[0], d = top[1];
            if (d > dist[u]) continue;
            for (int[] e : adj.get(u)) {
                if (dist[u] + e[1] < dist[e[0]]) {
                    dist[e[0]] = dist[u] + e[1];
                    pq.offer(new int[]{e[0], dist[e[0]]});
                }
            }
        }

        int ans = 0;
        for (int i = 1; i <= n; i++) {
            if (dist[i] == Integer.MAX_VALUE) return -1;  // unreachable node
            ans = Math.max(ans, dist[i]);
        }
        return ans;
    }
}
```

> 💡 **Why max, not sum:** the signal travels in parallel. So "all nodes received it" happens when the slowest (farthest) node gets it. That is why the answer is the maximum of the shortest-path distances.

---

<a id="28-bellman-ford-algorithm"></a>
## 28. Bellman-Ford Algorithm 🔥

> 🔗 **Practice:** [Bellman-Ford](https://www.geeksforgeeks.org/problems/distance-from-the-source-bellman-ford-algorithm/1) — GFG | Medium

📖 **Bellman-Ford** finds shortest paths from a source to all vertices, even when the graph has **negative weight edges**. It can also detect **negative weight cycles**.

| Algorithm | Negative Weights | Negative Cycles | Time |
|:---|:---:|:---:|:---:|
| BFS | N/A (unweighted) | N/A | O(V+E) |
| DAG Shortest Path | ✅ | N/A (no cycles in DAG) | O(V+E) |
| Dijkstra | ❌️ | ❌️ | O((V+E) log V) |
| **Bellman-Ford** | **✅** | **Detects** | **O(VE)** |

### Algorithm

1. Initialize `dist[source] = 0`, all others `dist[v] = ∞`
2. Repeat **V-1** times: relax **all** edges
3. Do one more pass to detect negative cycles. If any edge can still be relaxed, a negative cycle exists

> 🔑 **Why V-1 iterations?** The longest simple path in a graph with V vertices has at most V-1 edges. In iteration `i`, we find the shortest paths that use at most `i` edges.

<img src="img/bellman_ford.png" alt="Bellman-Ford Algorithm — Iterative Edge Relaxation" width="550">

```java
private static int[] bellmanFord(int[][] edges, int V, int E, int source) {
    int[] dist = new int[V];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[source] = 0;

    // Relax all edges V-1 times
    for (int count = 0; count < V - 1; count++) {
        for (int i = 0; i < E; i++) {
            int u = edges[i][0], v = edges[i][1], w = edges[i][2];
            if (dist[u] != Integer.MAX_VALUE && dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
            }
        }
    }

    // Detect negative weight cycle
    for (int i = 0; i < E; i++) {
        int u = edges[i][0], v = edges[i][1], w = edges[i][2];
        if (dist[u] != Integer.MAX_VALUE && dist[u] + w < dist[v]) {
            System.out.println("Graph contains negative weight cycle");
            return null;
        }
    }

    return dist;
}
```

**⚡ Time Complexity:** O(V × E)  
**💾 Auxiliary Space:** O(V)

#### 🔍 Dry Run

```text
      1       -3
  A ──── B ──── C
          ╲      │
         4 ╲     │ 3
            ╲   ▼
              D
```

Source = A. Edges are processed in this order: B→C, B→D, C→D, A→B, A→C

| Iteration | dist[A] | dist[B] | dist[C] | dist[D] |
|:---:|:---:|:---:|:---:|:---:|
| Init | 0 | ∞ | ∞ | ∞ |
| 1 | 0 | 1 | 4 | ∞ |
| 2 | 0 | 1 | -2 | 1 |
| 3 | 0 | 1 | -2 | 1 |

> 📝 **Note:** After iteration 1, we have the shortest paths with at most 1 edge. After iteration 2, we have the shortest paths with at most 2 edges. The same pattern continues.

---

<a id="lc-787-cheapest-flights"></a>
## 29. LC 787 — Cheapest Flights Within K Stops 🔥

> 🔗 **LeetCode:** [LC 787 — Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | Medium

**Problem:** Find the cheapest price from `src` to `dst` using **at most `k` stops** (= at most `k + 1` edges), or `-1` if none exists. Dijkstra alone is wrong here. The *cheapest* path may use *more* edges than allowed. The limit on the number of edges is why Bellman-Ford fits this problem.

**Approach:** Run exactly `k + 1` Bellman-Ford relaxation rounds. The **key detail**: each round must relax using a **snapshot** of the previous round's distances (`tmp = dist.clone()`). Without the snapshot, you could use two edges in one round and go over the stop limit.

**⚡ Time Complexity:** O(k × E)  
**💾 Space Complexity:** O(V)

```java
class Solution {
    public int findCheapestPrice(int n, int[][] flights, int src, int dst, int k) {
        int[] dist = new int[n];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[src] = 0;

        // at most k stops ⇒ at most k+1 edges ⇒ k+1 relaxation rounds
        for (int i = 0; i <= k; i++) {
            int[] tmp = dist.clone();  // snapshot: relax using ONLY last round's values
            for (int[] f : flights) {
                int u = f[0], v = f[1], w = f[2];
                if (dist[u] != Integer.MAX_VALUE && dist[u] + w < tmp[v]) {
                    tmp[v] = dist[u] + w;
                }
            }
            dist = tmp;
        }
        return dist[dst] == Integer.MAX_VALUE ? -1 : dist[dst];
    }
}
```

> 🐛 **The trap:** if you relax in place (no `clone()`), one round can add many hops. This silently allows paths with more than `k` stops. The snapshot makes sure "exactly one edge is added per round."

---

<a id="30-minimum-spanning-tree"></a>
## 30. Minimum Spanning Tree (MST) 🔥

> 🔗 **Practice:** [Minimum Spanning Tree](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1) — GFG | Medium

📖 **Minimum Spanning Tree (MST)** of a connected, weighted, undirected graph is a spanning tree with the minimum total edge weight. A spanning tree connects all `V` vertices with exactly `V-1` edges and has no cycles.

### 🏠 Real-World Analogy: Connecting Computers at Home

Here is a simple example of the MST problem. Imagine you have four computers at home, at different positions `A`, `B`, `C`, and `D`. You want to connect them with wires so that they are all on the same network.

You are given the wire length needed to connect each pair:
- **A to D:** 5 meters
- **D to C:** 7 meters
- **C to B:** 8 meters
- **A to B:** 9 meters
- **A to C:** 10 meters

**Your goal:** Connect all computers with the **smallest total wire length**. They do not all need a direct wire to each other. They can connect through other computers.

<img src="img/mst_computers_network.png" alt="MST Connecting Computers at Home" width="550">

You pick the edges `A-D (5)`, `D-C (7)`, and `C-B (8)`. Now all four computers are connected. 
- Total wire needed = 5 + 7 + 8 = **20 meters**. 
- Any other layout that connects all four computers needs more wire. 
- This best layout is a **Minimum Spanning Tree (MST)**.

**💡 Other Short Real-World Analogies:**
- 🛣️ **Road Networks:** Connecting many cities with highways at the lowest building cost.
- 🚰 **Water Supply:** Laying water pipes to reach every house in a neighborhood at the lowest total material cost.
- ⚡ **Power Grids:** Linking power stations to electrical substations with the shortest total length of high-voltage cable.

### 🐢 The Naive Approach (Brute Force)

Without a special algorithm, the naive approach is:
1. **Generate all possible spanning trees** for the given graph.
2. **Calculate the total weight** of every spanning tree.
3. **Compare all weights** and pick the tree with the smallest total.

**⚠️ Why is this inefficient?** Generating all spanning trees takes a huge amount of time. A complete graph with `V` vertices has exactly $V^{V-2}$ possible spanning trees (Cayley's formula). A graph with just 10 vertices has $10^8$ (100 million) trees to check. The time complexity is exponential, $O(V^{V-2})$. This is not practical.

So we use efficient **Greedy Algorithms** to find the MST in polynomial time.

```mermaid
flowchart TD
    A["🏗️ MST Algorithms"] --> B["Prim's Algorithm"]
    A --> C["Kruskal's Algorithm"]
    B --> B1["Greedy — grow MST vertex by vertex"]
    C --> C1["Greedy — sort edges, use Union-Find"]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff

    class A purple
    class B,C cyan
    class B1,C1 green
```

> 📖 **New to Greedy?** Learn the fundamentals — greedy choice property, when it works vs fails, and classic problems — in [`17_Greedy.md`](17_Greedy.md).

---

<a id="31-prims-algorithm"></a>
## 31. Prim's Algorithm 🔥

### Idea

Prim's algorithm keeps two sets:
1. **MST set** — vertices already included in the MST
2. **Remaining set** — vertices not yet included

At each step, find the **minimum weight edge** that connects a vertex in the MST set to a vertex in the remaining set. Add this edge and its endpoint to the MST.

<img src="img/prims_dry_run_graph.png" alt="Prim's Algorithm Dry Run Graph" width="450">

| Step | In MST | Not in MST | Available Cut Edges | Pick Edge (Min) | Total Weight |
|:---:|:---|:---|:---|:---|:---:|
| 1 | {A} | {B, C, D} | A-B (5), A-C (8) | **A-B (5)** | 5 |
| 2 | {A, B} | {C, D} | A-C (8), B-C (10), B-D (15) | **A-C (8)** | 5 + 8 = 13 |
| 3 | {A, B, C} | {D} | B-D (15), C-D (20) | **B-D (15)** | 13 + 15 = 28 |
| 4 | {A, B, C, D} | {} | — | — | **28** |

### Implementation — Simple (Adjacency Matrix)

<img src="img/prims_adjacency_matrix_examples.png" alt="Prim's with an adjacency matrix — A-B-C-D graph, matrix and key[] trace (MST 28)" width="650">

It uses two arrays: `mstSet[]` (boolean) and `key[]` (integer). The `key[i]` stores the minimum weight edge that connects vertex `i` to the current MST.

**Algorithm:**
1. Set all keys to infinity except vertex 0 (set to 0). Mark all vertices as not in MST
2. Repeat V times: pick the vertex `u` that is not yet in the MST and has the smallest key
3. Add `u` to the MST set and add its key value to the result
4. For each adjacent vertex `v` of `u` that is not in the MST, update `key[v]` if the edge weight `(u,v)` is smaller than the current `key[v]`

```java
private static int primMST(int[][] graph, int V) {
    int[] key = new int[V];
    boolean[] mstSet = new boolean[V];
    Arrays.fill(key, Integer.MAX_VALUE);
    key[0] = 0;

    int result = 0;

    for (int count = 0; count < V; count++) {
        // Pick minimum key vertex not in MST
        int u = -1;
        for (int i = 0; i < V; i++) {
            if (!mstSet[i] && (u == -1 || key[i] < key[u])) {
                u = i;
            }
        }

        mstSet[u] = true;
        result += key[u];

        // Update keys of adjacent vertices
        for (int v = 0; v < V; v++) {
            if (graph[u][v] != 0 && !mstSet[v] && graph[u][v] < key[v]) {
                key[v] = graph[u][v];
            }
        }
    }
    return result;
}
```

**⚡ Time Complexity:** Θ(V²) — two nested loops, each of size V  
**💾 Auxiliary Space:** O(V)

### Optimized Implementation

With **adjacency list** + **min heap (priority queue)**:
- Extract minimum: O(log V) instead of O(V)
- Decrease key: O(log V) instead of O(1)
- Overall: **O(E log V)** instead of O(V²)

| Implementation | Time Complexity | Best For |
|:---|:---:|:---|
| Adjacency Matrix + Array | Θ(V²) | Dense graphs |
| Adjacency List + Min Heap | O(E log V) | Sparse graphs |

> 💡 **Tip:** For connected graphs, `V = O(E)` since `E ≥ V-1`. So the optimized complexity becomes **O(E log V)**.

```java
private static int primMSTOptimized(List<List<int[]>> graph, int V) {
    // int[] = {vertex, weight}
    PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[1]));
    boolean[] inMST = new boolean[V];

    pq.offer(new int[]{0, 0}); // {vertex, weight}
    int result = 0;

    while (!pq.isEmpty()) {
        int[] curr = pq.poll();
        int u = curr[0], weight = curr[1];

        if (inMST[u]) continue;
        inMST[u] = true;
        result += weight;

        for (int[] neighbor : graph.get(u)) {
            int v = neighbor[0], w = neighbor[1];
            if (!inMST[v]) {
                pq.offer(new int[]{v, w});
            }
        }
    }
    return result;
}
```

**⚡ Time Complexity:** O(E log V) — each edge is processed once; heap operations are O(log V)  
**💾 Auxiliary Space:** O(V + E)

---

<a id="32-kruskals-algorithm--minimum-spanning-tree"></a>
## 32. Kruskal's Algorithm — Minimum Spanning Tree 🔥

> 🔗 **Practice:** [Minimum Spanning Tree (Kruskal's)](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1) — GFG | Medium

📖 **Kruskal's Algorithm** is a greedy algorithm to find the MST. It processes edges in increasing order of weight. It uses **Union-Find** (Disjoint Set) to detect cycles.

### Algorithm

1. Sort all edges in increasing order of weight
2. Initialize MST as empty, result = 0
3. For each edge `(u, v, w)` in sorted order:
   - If `u` and `v` are in different sets (no cycle): add edge to MST, union the sets, `result += w`
   - If same set: skip (would create cycle)
4. Stop when MST has V-1 edges

```mermaid
flowchart TD
    A["📊 Sort edges by weight"] --> B["Pick next edge (u,v)"]
    B --> C{"find(u) == find(v)?"}
    C -->|Yes| D["⏭️ Skip — cycle"]
    C -->|No| E["✅ Add to MST, union(u,v)"]
    D --> F{"MST size == V-1?"}
    E --> F
    F -->|No| B
    F -->|Yes| G["🏁 Done — return result"]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff

    class A purple
    class B cyan
    class C,F orange
    class D red
    class E,G green
```

### Implementation

```java
class Edge implements Comparable<Edge> {
    int src, dest, weight;

    Edge(int src, int dest, int weight) {
        this.src = src;
        this.dest = dest;
        this.weight = weight;
    }

    public int compareTo(Edge other) {
        return this.weight - other.weight;
    }
}

private static int kruskal(Edge[] edges, int V, int E) {
    Arrays.sort(edges);

    int[] parent = new int[V];
    int[] rank = new int[V];
    for (int i = 0; i < V; i++) parent[i] = i;

    int result = 0, edgesInMST = 0;

    for (int i = 0; i < E && edgesInMST < V - 1; i++) {
        int srcRoot = find(parent, edges[i].src);
        int destRoot = find(parent, edges[i].dest);

        if (srcRoot != destRoot) {
            result += edges[i].weight;
            union(parent, rank, srcRoot, destRoot);
            edgesInMST++;
        }
    }
    return result;
}

private static int find(int[] parent, int x) {
    if (parent[x] != x) {
        parent[x] = find(parent, parent[x]);  // path compression
    }
    return parent[x];
}

private static void union(int[] parent, int[] rank, int x, int y) {
    if (rank[x] < rank[y]) {
        parent[x] = y;
    } else if (rank[x] > rank[y]) {
        parent[y] = x;
    } else {
        parent[y] = x;
        rank[x]++;
    }
}
```

**⚡ Time Complexity:** O(E log E) — sorting takes most of the time; Union-Find operations are nearly O(1) with path compression + union by rank  
**💾 Auxiliary Space:** O(V + E)

> 📝 **Note:** `O(E log E)` = `O(E log V)` because `E ≤ V(V-1)/2`, so `log E ≤ 2 log V = O(log V)`.

#### 🔍 Dry Run

```text
Edges (u-v : weight):
  1-3 : 3     2-3 : 4     1-2 : 5
  0-2 : 8     0-1 : 9     2-4 : 12
```

Vertices: 0,1,2,3,4. Sorted edges:

| Edge | Weight | Action | MST Weight |
|:---:|:---:|:---|:---:|
| 1-3 | 3 | find(1)≠find(3) → add, union | 3 |
| 2-3 | 4 | find(2)≠find(3) → add, union | 7 |
| 1-2 | 5 | find(1)==find(2) → skip (cycle) | 7 |
| 0-2 | 8 | find(0)≠find(2) → add, union | 15 |
| 0-1 | 9 | find(0)==find(1) → skip (cycle) | 15 |
| 2-4 | 12 | find(2)≠find(4) → add, union | 27 |

MST has 4 edges (V-1 = 5-1 = 4). **Result: 27**

### Prim's vs Kruskal's

<img src="img/prims_kruskals.png" alt="Prim's vs Kruskal's on the same graph — both give MST 27" width="550">

| Property | Prim's | Kruskal's |
|:---|:---|:---|
| **Approach** | Grow MST vertex by vertex | Sort edges, add greedily |
| **Data Structure** | Min Heap + Adjacency List | Union-Find + Edge List |
| **Best Time** | O(E log V) | O(E log E) = O(E log V) |
| **Better For** | Dense graphs | Sparse graphs |
| **Graph Representation** | Adjacency list/matrix | Edge list |

---

<a id="33-kosarajus-algorithm--strongly-connected-components"></a>
## 33. Kosaraju's Algorithm — Strongly Connected Components ⚡

> 🔗 **Practice:** [Strongly Connected Components](https://www.geeksforgeeks.org/problems/strongly-connected-components-kosarajus-algo/1) — GFG | Hard

📖 A **Strongly Connected Component (SCC)** in a directed graph is a maximal set of vertices. Every vertex in the set is reachable from every other vertex in the set.

```text
  0 ──▶ 1            SCC 1: {0, 1, 2}
  ▲    ╱              SCC 2: {3, 4}
  │   ▼
  2 ──▶ 3 ──▶ 4
         ◀────┘
```

### Kosaraju's Algorithm — 3 Steps

| Step | Action | Purpose |
|:---:|:---|:---|
| 1 | DFS on original graph — record vertices in decreasing finish time (use a stack) | Order vertices from "source" SCCs to "sink" SCCs |
| 2 | Transpose the graph (reverse all edges) | Make sure the DFS in step 3 stays inside one SCC |
| 3 | DFS on transposed graph in the order from step 1 | Each DFS tree = one SCC |

> 🔑 **Why transpose?** Reversing edges keeps the SCCs the same (if A↔B in the original, A↔B in the transpose). But it stops the DFS from leaving its SCC when it goes in finish-time order.

<img src="img/kosarajus_algorithm.png" alt="Kosaraju's 3 steps on the 5-node example — SCCs {0,1,2} and {3,4}" width="550">

### Step 1 — Finish Time Ordering (Topological Sort Logic)

```java
private static void fillOrder(ArrayList<ArrayList<Integer>> adj, int v,
                               boolean[] visited, Stack<Integer> stack) {
    visited[v] = true;
    for (int u : adj.get(v)) {
        if (!visited[u]) {
            fillOrder(adj, u, visited, stack);
        }
    }
    stack.push(v);  // push after all descendants processed
}
```

### Step 2 — Transpose Graph

```java
private static ArrayList<ArrayList<Integer>> transpose(ArrayList<ArrayList<Integer>> adj, int V) {
    ArrayList<ArrayList<Integer>> trans = new ArrayList<>();
    for (int i = 0; i < V; i++) trans.add(new ArrayList<>());

    for (int u = 0; u < V; u++) {
        for (int v : adj.get(u)) {
            trans.get(v).add(u);  // reverse edge direction
        }
    }
    return trans;
}
```

### Step 3 — DFS on Transpose in Stack Order

```java
private static void printSCCs(ArrayList<ArrayList<Integer>> adj, int V) {
    Stack<Integer> stack = new Stack<>();
    boolean[] visited = new boolean[V];

    // Step 1: Fill stack with finish order
    for (int i = 0; i < V; i++) {
        if (!visited[i]) {
            fillOrder(adj, i, visited, stack);
        }
    }

    // Step 2: Transpose
    ArrayList<ArrayList<Integer>> trans = transpose(adj, V);

    // Step 3: DFS on transpose in stack order
    Arrays.fill(visited, false);
    while (!stack.isEmpty()) {
        int v = stack.pop();
        if (!visited[v]) {
            DFSRecursive(trans, v, visited);  // prints one SCC
            System.out.println();
        }
    }
}
```

**⚡ Time Complexity:** O(V + E) — three O(V+E) passes (DFS + transpose + DFS)  
**💾 Auxiliary Space:** O(V + E) — for transpose graph

---

<a id="34-articulation-points"></a>
## 34. Articulation Points 💤

> 🔗 **Practice:** [Articulation Point](https://www.geeksforgeeks.org/problems/articulation-point2616/1) — GFG | Hard

📖 An **articulation point** (or cut vertex) in a connected, undirected graph is a vertex whose removal disconnects the graph. The removal also removes its edges. The number of connected components goes up.

**Applications:** Finding weak points in networks. If an articulation point fails, the network becomes disconnected. To fix this, add extra edges around articulation points.

```text
  0 ── 1 ── 2 ── 3 ── 4
            │
            5
```

Articulation points: **1** (removal cuts off {0}), **2** (removal splits the graph into {0,1}, {3,4} and {5}) and **3** (removal cuts off {4})

### DFS-Based Algorithm

Uses two main ideas:
- **Discovery Time** `disc[u]`: the order in which vertex `u` is visited during DFS
- **Low Value** `low[u]`: the lowest discovery time you can reach from the subtree rooted at `u` (using tree edges and back edges)

**Two Rules for Articulation Points:**

| Rule | Condition | Why |
|:---|:---|:---|
| **Root rule** | Root of DFS tree has ≥ 2 children | If the root has 2+ children, removing it disconnects the children |
| **Non-root rule** | For edge `u→v` (tree edge), `low[v] ≥ disc[u]` | `v`'s subtree cannot reach any ancestor of `u`. Removing `u` disconnects `v`'s subtree |

The DFS tree below is for a **second graph**: a triangle 0-1-2 with a tail 2-3-4 (edges 0-2, 2-1, 1-0, 2-3, 3-4).

```text
DFS Tree (root = 0):

  0 (disc=1, low=1)
  │
  2 (disc=2, low=1)
 ╱ ╲
1   3 (disc=4, low=4)
(disc=3, low=1)   │
  ┊          4 (disc=5, low=5)
  ┊
  back edge to 0
```

- Vertex 2: child 3 has `low[3]=4 ≥ disc[2]=2` → **articulation point**
- Vertex 3: child 4 has `low[4]=5 ≥ disc[3]=4` → **articulation point**

<img src="img/articulation_point.png" alt="Articulation points of triangle 0-1-2 with tail 2-3-4 — disc/low values, APs 2 and 3" width="550">

**⚡ Time Complexity:** O(V + E) — single DFS traversal  
**💾 Auxiliary Space:** O(V) — for disc[], low[], parent[] arrays

> 🔗 **Also see:** [Bridges in Graph](#35-bridges-in-graph) — a similar idea, for edges instead of vertices

---

<a id="35-bridges-in-graph"></a>
## 35. Bridges in Graph ⚡

> 🔗 **Practice:** [Bridge Edge in Graph](https://www.geeksforgeeks.org/problems/bridge-edge-in-graph/1) — GFG | Hard

📖 A **bridge** in a connected, undirected graph is an edge. Removing it disconnects the graph.

### Rule

An edge `(u, v)` is a bridge if: **`low[v] > disc[u]`**

> 🔑 **Key Difference from Articulation Points:** For articulation points, the condition is `low[v] ≥ disc[u]` (greater than or equal). For bridges, it is `low[v] > disc[u]` (strictly greater).

The idea: suppose `v`'s subtree cannot reach vertex `u` or any of its ancestors without using edge u-v. Then removing edge `(u, v)` disconnects `v`'s subtree.

```text
  A ── B ── D ── E
       │
       C
       ┊
  back edge to A
```

DFS Tree:

| Vertex | disc | low |
|:---:|:---:|:---:|
| A | 1 | 1 |
| B | 2 | 1 |
| D | 3 | 3 |
| E | 4 | 4 |
| C | 5 | 1 |

Bridges:
- Edge B-D: `low[D]=3 > disc[B]=2` → **Bridge**
- Edge D-E: `low[E]=4 > disc[D]=3` → **Bridge**
- Edge A-B: `low[B]=1 > disc[A]=1`? No → Not a bridge
- Edge B-C: `low[C]=1 > disc[B]=2`? No → Not a bridge

**⚡ Time Complexity:** O(V + E) — single DFS traversal  
**💾 Auxiliary Space:** O(V)

> 📝 **Note:** Back edges in an undirected graph are never bridges. They connect a vertex to an ancestor, so removing them does not disconnect anything. Only tree edges can be bridges.

<img src="img/graph_bridges.png" alt="Graph bridges — critical edges whose removal disconnects components" width="550">

<a id="lc-1192-critical-connections"></a>
### 35.a — LC 1192: Critical Connections in a Network ⚡

> 🔗 **LeetCode:** [LC 1192 — Critical Connections in a Network](https://leetcode.com/problems/critical-connections-in-a-network/) | Hard

🔍 **Problem Statement:** `n` servers are joined by undirected `connections`. A connection is *critical* if removing it cuts some servers off from the others. Return all critical connections.

> 🔑 **Key Insight:** "Critical connection" is another name for **bridge**. Run one DFS. Track `disc[u]` (when `u` was visited) and `low[u]` (the earliest `disc` that `u`'s subtree can reach without using the edge it came in on). A tree edge `u → v` is a bridge when `low[v] > disc[u]`.

🐢 **Naive approach:** remove each edge in turn. Then check with BFS if the graph is still connected. That is O(E × (V + E)), too slow for `n` up to 10⁵.

```java
class Solution {
    private int timer = 0;

    public List<List<Integer>> criticalConnections(int n, List<List<Integer>> connections) {
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }
        for (List<Integer> e : connections) {
            adj.get(e.get(0)).add(e.get(1));
            adj.get(e.get(1)).add(e.get(0));
        }

        int[] disc = new int[n];
        int[] low = new int[n];
        Arrays.fill(disc, -1);                  // -1 = not visited yet
        List<List<Integer>> bridges = new ArrayList<>();

        for (int i = 0; i < n; i++) {
            if (disc[i] == -1) {
                dfs(i, -1, adj, disc, low, bridges);
            }
        }
        return bridges;
    }

    private void dfs(int u, int parent, List<List<Integer>> adj,
                     int[] disc, int[] low, List<List<Integer>> bridges) {
        disc[u] = low[u] = timer++;
        for (int v : adj.get(u)) {
            if (v == parent) {
                continue;                       // do not go back along the edge we came in on
            }
            if (disc[v] == -1) {                // tree edge
                dfs(v, u, adj, disc, low, bridges);
                low[u] = Math.min(low[u], low[v]);
                if (low[v] > disc[u]) {         // v's subtree cannot reach u or above
                    bridges.add(List.of(u, v));
                }
            } else {                            // back edge
                low[u] = Math.min(low[u], disc[v]);
            }
        }
    }
}
```

**⚡ Time Complexity:** O(V + E) — one DFS  
**💾 Auxiliary Space:** O(V + E) — adjacency list, plus `disc[]`, `low[]` and the recursion stack

> ⚠️ **Two traps:**
> 1. **Skipping the parent by vertex** (`v == parent`) is safe here because LC 1192 has no repeated edges. If the input can have two edges between the same pair, skip by **edge id** instead. If you skip by vertex, a doubled edge is wrongly reported as a bridge.
> 2. **Deep recursion:** a path of 10⁵ servers means a recursion depth of 10⁵. This usually passes on LeetCode. In your own code, use an iterative DFS, or run it in a thread with a bigger stack.

> 💡 **Articulation points use the same DFS.** Change only the test. `low[v] >= disc[u]` (plus the root rule). See [§34](#34-articulation-points).

---

<a id="36-tarjans-algorithm--strongly-connected-components"></a>
## 36. Tarjan's Algorithm — Strongly Connected Components 💤

📖 **Tarjan's Algorithm** finds all Strongly Connected Components (SCCs) in a directed graph using a **single DFS traversal**. This is better than Kosaraju's algorithm, which needs two.

| Algorithm | DFS Passes | Extra Space |
|:---|:---:|:---|
| Kosaraju | 2 | Transpose graph O(V+E) |
| **Tarjan** | **1** | Auxiliary stack O(V) |

### Key Concepts

- **Discovery Time** `disc[u]` — order of DFS visit
- **Low Value** `low[u]` — lowest discovery time you can reach from `u` using tree edges, plus edges to vertices that are **still on the stack**
- **Auxiliary Stack** — push vertices when entering DFS; pop them when an SCC is found

> 🔑 **Key Insight:** Process all children of vertex `u`. Then, if `low[u] == disc[u]`, `u` is the root of an SCC. Pop vertices from the auxiliary stack until `u` is popped. They form one SCC.

> ⚠️ **The on-stack rule:** for an edge `u → v` where `v` is already visited, update `low[u] = min(low[u], disc[v])` **only if `v` is still on the stack**. This holds for back edges, and also for some cross edges. If `v` is not on the stack, its SCC is already finished and popped. Ignore the edge then. A rule like "use back edges, ignore cross edges" gives wrong SCCs on some graphs.

### Algorithm Walkthrough

```text
  A ──▶ B ──▶ C
  ▲           │
  │           ▼
  └────────── D ──▶ E
```

| Step | Vertex | disc | low | Stack | Action |
|:---:|:---:|:---:|:---:|:---|:---|
| 1 | A | 1 | 1 | [A] | Push A |
| 2 | B | 2 | 2 | [A,B] | Push B |
| 3 | C | 3 | 3 | [A,B,C] | Push C |
| 4 | D | 4 | 1 | [A,B,C,D] | Push D, back edge to A → low[D]=1 |
| 5 | E | 5 | 5 | [A,B,C,D,E] | Push E |
| — | E | 5 | 5 | [A,B,C,D] | low==disc → Pop E → SCC: {E} |
| — | D | 4 | 1 | [A,B,C,D] | low≠disc, backtrack |
| — | C | 3 | 1 | [A,B,C] | Update low[C]=min(3,1)=1, backtrack |
| — | B | 2 | 1 | [A,B] | Update low[B]=min(2,1)=1, backtrack |
| — | A | 1 | 1 | [] | low==disc → Pop D,C,B,A → SCC: {A,B,C,D} |

**⚡ Time Complexity:** O(V + E) — single DFS  
**💾 Auxiliary Space:** O(V) — for disc[], low[], stack, and onStack[] arrays

<img src="img/graph_tarjans_scc.png" alt="Tarjan's SCC — low-link values and stack-based component detection" width="550">

---

<a id="37-google-tier-extras"></a>
## 37. 🅖 Google-Tier Extras — Skip Unless You're Targeting Google 💤

---

<a id="lc-1203-sort-items-by-groups"></a>
### 37.a — LC 1203: Sort Items by Groups Respecting Dependencies 💤

> 🔗 **LeetCode:** [LC 1203 — Sort Items by Groups Respecting Dependencies](https://leetcode.com/problems/sort-items-by-groups-respecting-dependencies/) | **Hard**

🔢 **Problem Statement:** `n` items, each belonging to one of `m` groups or to none (`group[i] == -1`). `beforeItems[i]` lists items that must come before item `i`. Return an ordering where all dependencies hold **and items of the same group are contiguous**. Return `[]` if impossible.

> 🔑 **Key Insight:** The contiguity rule makes this Hard. The trick is to not solve it in one pass. **Topologically sort twice**: once over groups, once over items. Then join the results. The two orders are independent. A valid group order plus a valid item order *within* each group is always a valid global order.

**Three moves, in order:**

1. **Give every ungrouped item its own private group** (`m++` per `-1`). This removes the special case. After this step every item has a real group, and the rest of the code needs no branch for `-1`.
2. **Build two edge sets from the same `beforeItems` scan.** Every dependency is an item-level edge; a dependency that *crosses* groups is **also** a group-level edge.
3. **Bucket the item order by group, then emit groups in group order.**

```java
class Solution {
    public int[] sortItems(int n, int m, int[] group, int[][] beforeItems) {
        for (int i = 0; i < n; i++) {
            if (group[i] == -1) group[i] = m++;        // ① private group per ungrouped item
        }

        List<List<Integer>> itemAdj = new ArrayList<>(), groupAdj = new ArrayList<>();
        for (int i = 0; i < n; i++) itemAdj.add(new ArrayList<>());
        for (int i = 0; i < m; i++) groupAdj.add(new ArrayList<>());
        int[] itemIn = new int[n], groupIn = new int[m];

        for (int v = 0; v < n; v++) {                  // ② one scan, two levels of edges
            for (int u : beforeItems[v]) {
                itemAdj.get(u).add(v);
                itemIn[v]++;
                if (group[u] != group[v]) {            // cross-group ⇒ ALSO a group edge
                    groupAdj.get(group[u]).add(group[v]);
                    groupIn[group[v]]++;
                }
            }
        }

        List<Integer> itemOrder = topo(itemAdj, itemIn, n);
        List<Integer> groupOrder = topo(groupAdj, groupIn, m);
        if (itemOrder.isEmpty() || groupOrder.isEmpty()) {
            return new int[0];                         // a cycle at EITHER level ⇒ impossible
        }

        Map<Integer, List<Integer>> byGroup = new HashMap<>();   // ③ bucket, preserving item order
        for (int item : itemOrder) {
            byGroup.computeIfAbsent(group[item], k -> new ArrayList<>()).add(item);
        }

        int[] ans = new int[n];
        int idx = 0;
        for (int g : groupOrder) {
            for (int item : byGroup.getOrDefault(g, List.of())) {
                ans[idx++] = item;
            }
        }
        return ans;
    }

    private List<Integer> topo(List<List<Integer>> adj, int[] inDeg, int size) {
        Queue<Integer> q = new ArrayDeque<>();
        for (int i = 0; i < size; i++) {
            if (inDeg[i] == 0) q.offer(i);
        }

        List<Integer> order = new ArrayList<>();
        while (!q.isEmpty()) {
            int u = q.poll();
            order.add(u);
            for (int v : adj.get(u)) {
                if (--inDeg[v] == 0) q.offer(v);
            }
        }
        return order.size() == size ? order : List.of();   // short ⇒ cycle (§23's count < V test)
    }
}
```

**⚡ Time Complexity:** O(V + E) — two Kahn's passes over disjoint edge sets, `V = n + m`
**💾 Auxiliary Space:** O(V + E)

> ⚠️ **Three traps, in the order people hit them:**
> 1. **Skipping step ①.** If you leave `-1` in place, every ungrouped item looks like it shares one giant group. Then the contiguity rule forces a wrong ordering. This bug makes the problem feel unsolvable.
> 2. **Adding a group edge for same-group dependencies.** `group[u] == group[v]` would create a self-loop `g → g`. That is a cycle, so every valid input would return `[]`.
> 3. **Testing for a cycle at only one level.** Check both `topo` calls. The item graph can have no cycle while the group graph built from it has one.

> 📝 **Note:** `topo()` returns an empty list to mean "cycle". It also returns an empty list for `size == 0`. This is harmless here (`n ≥ 1` is guaranteed, and `m` only grows in step ①), but if you copy this helper into another problem, return `null` for the cycle case instead.

---

<a id="38-quick-reference--all-practice-problems"></a>
## 38. Quick Reference — All Practice Problems 💤

> 🗂️ One list of every graph algorithm and problem in this document, grouped by category.

### 🟢 Graph Traversals

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [BFS of Graph](https://www.geeksforgeeks.org/problems/bfs-traversal-of-graph/1) | GFG 🟢 | 🟢 Easy | [§ BFS](#7-breadth-first-search-bfs) | 🔥🔥 Very High |
| 2 | [DFS of Graph](https://www.geeksforgeeks.org/problems/depth-first-traversal-for-a-graph/1) | GFG 🟢 | 🟢 Easy | [§ DFS](#11-depth-first-search-dfs) | 🔥🔥 Very High |
| 3 | [Number of Connected Components](https://www.geeksforgeeks.org/problems/number-of-provinces/1) | GFG 🟢 | 🟡 Medium | [§ Connected Components](#9-counting-connected-components-in-an-undirected-graph) | 🔥🔥 Very High |
| 4 | [Count the Number of Complete Components](https://leetcode.com/problems/count-the-number-of-complete-components/) | LeetCode 🟠 | 🟡 Medium | [§9.a](#lc-2685-count-complete-components) | 🔥 High |

### 🟡 Cycle Detection

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 5 | [Detect Cycle in Undirected Graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1) | GFG 🟢 | 🟡 Medium | [§ Cycle — Undirected](#19-detect-cycle-in-undirected-graph) | 🔥🔥 Very High |
| 6 | [Detect Cycle in Directed Graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1) | GFG 🟢 | 🟡 Medium | [§ Cycle — Directed (DFS)](#20-detect-cycle-in-a-directed-graph-dfs-based) | 🔥🔥 Very High |

### 🟡 Topological Sort & DAG

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 7 | [Topological Sort](https://www.geeksforgeeks.org/problems/topological-sort/1) | GFG 🟢 | 🟡 Medium | [§ Topological Sort (Kahn's)](#21-topological-sorting-kahns-bfs-based-algorithm) | 🔥🔥 Very High |
| 8 | [Course Schedule](https://leetcode.com/problems/course-schedule/) | LeetCode 🟠 | 🟡 Medium | [§ Cycle — Directed (Kahn's)](#23-detect-cycle-in-a-directed-graph-kahns-bfs-based) | 🔥🔥 Very High |
| 9 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) | LeetCode 🟠 | 🟡 Medium | [§ Topological Sort (Kahn's)](#21-topological-sorting-kahns-bfs-based-algorithm) | 🔥🔥 Very High |
| 10 | [Alien Dictionary 🔒](https://leetcode.com/problems/alien-dictionary/) · [GFG](https://www.geeksforgeeks.org/problems/alien-dictionary/1) | LeetCode 🟠 | 🔴 Hard | [§ Alien Dictionary](#lc-269-alien-dictionary) | 🔥 High |
| 11 | [Find Eventual Safe States](https://leetcode.com/problems/find-eventual-safe-states/) | LeetCode 🟠 | 🟡 Medium | [§23.a](#lc-802-eventual-safe-states) | 🔥 High |
| 12 | [Course Schedule IV](https://leetcode.com/problems/course-schedule-iv/) | LeetCode 🟠 | 🟡 Medium | [§25.a](#lc-1462-course-schedule-iv) | ⚡ Medium |
| 13 | [Find All Possible Recipes from Given Supplies](https://leetcode.com/problems/find-all-possible-recipes-from-given-supplies/) | LeetCode 🟠 | 🟡 Medium | [§25.b](#lc-2115-find-all-possible-recipes) | ⚡ Medium |

### 🟡 Shortest Path

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 14 | [Shortest Path in Undirected Graph](https://www.geeksforgeeks.org/problems/shortest-path-in-undirected-graph-having-unit-distance/1) | GFG 🟢 | 🟡 Medium | [§ Shortest Path Unweighted](#17-shortest-path-in-an-unweighted-graph) | 🔥🔥 Very High |
| 15 | [Dijkstra's Algorithm](https://www.geeksforgeeks.org/problems/implementing-dijkstra-set-1-adjacency-matrix/1) | GFG 🟢 | 🟡 Medium | [§ Dijkstra](#26-dijkstras-shortest-path-algorithm) | 🔥🔥 Very High |
| 16 | [Word Ladder](https://leetcode.com/problems/word-ladder/) | LeetCode 🟠 | 🔴 Hard | [§ Word Ladder](#lc-127-word-ladder) | 🔥🔥 Very High |
| 17 | [Bellman-Ford](https://www.geeksforgeeks.org/problems/distance-from-the-source-bellman-ford-algorithm/1) | GFG 🟢 | 🟡 Medium | [§ Bellman-Ford](#28-bellman-ford-algorithm) | 🔥 High |
| 18 | [Network Delay Time](https://leetcode.com/problems/network-delay-time/) | LeetCode 🟠 | 🟡 Medium | [§ Network Delay Time](#lc-743-network-delay-time) | 🔥 High |
| 19 | [Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | LeetCode 🟠 | 🟡 Medium | [§ Cheapest Flights](#lc-787-cheapest-flights) | 🔥 High |
| 20 | [Shortest Path in DAG](https://www.geeksforgeeks.org/problems/shortest-path-in-undirected-graph/1) | GFG 🟢 | 🟡 Medium | [§ Shortest Path in DAG](#25-shortest-path-in-dag) | ⚡ Medium |

### 🔴 MST & Advanced

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 21 | [Minimum Spanning Tree](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1) | GFG 🟢 | 🟡 Medium | [§ Prim's](#31-prims-algorithm) | 🔥 High |
| 22 | [Strongly Connected Components](https://www.geeksforgeeks.org/problems/strongly-connected-components-kosarajus-algo/1) | GFG 🟢 | 🔴 Hard | [§ Kosaraju](#33-kosarajus-algorithm--strongly-connected-components) | ⚡ Medium |
| 23 | [Bridge Edge in Graph](https://www.geeksforgeeks.org/problems/bridge-edge-in-graph/1) | GFG 🟢 | 🔴 Hard | [§ Bridges](#35-bridges-in-graph) | ⚡ Medium |
| 24 | [Critical Connections in a Network](https://leetcode.com/problems/critical-connections-in-a-network/) | LeetCode 🟠 | 🔴 Hard | [§35.a](#lc-1192-critical-connections) | ⚡ Medium |
| 25 | [Articulation Point](https://www.geeksforgeeks.org/problems/articulation-point2616/1) | GFG 🟢 | 🔴 Hard | [§ Articulation Points](#34-articulation-points) | 💤 Low |

### 🔥 Grid Pattern 1 — Flood Fill (§14)

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 26 | [Number of Islands](https://leetcode.com/problems/number-of-islands/) | LeetCode 🟠 | 🟡 Medium | [§14.a](#lc-200-number-of-islands) | 🔥🔥 Very High |
| 27 | [Number of Provinces](https://leetcode.com/problems/number-of-provinces/) | LeetCode 🟠 | 🟡 Medium | [§14.c Set](#14c-related-flood-fill-problems) | 🔥🔥 Very High |
| 28 | [Max Area of Island](https://leetcode.com/problems/max-area-of-island/) | LeetCode 🟠 | 🟡 Medium | [§14.b](#lc-695-max-area-of-island) | 🔥 High |
| 29 | [Flood Fill](https://leetcode.com/problems/flood-fill/) | LeetCode 🟠 | 🟢 Easy | [§14.c Set](#14c-related-flood-fill-problems) | 🔥 High |
| 30 | [Island Perimeter](https://leetcode.com/problems/island-perimeter/) | LeetCode 🟠 | 🟢 Easy | [§14.c Set](#14c-related-flood-fill-problems) | 🔥 High |
| 31 | [Number of Distinct Islands 🔒](https://leetcode.com/problems/number-of-distinct-islands/) · [GFG](https://www.geeksforgeeks.org/problems/number-of-distinct-islands/1) | LeetCode 🟠 | 🟡 Medium | [§14.c Set](#14c-related-flood-fill-problems) | 🔥 High |

### 🔥 Grid Pattern 2 — Multi-Source BFS (§15)

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 32 | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | LeetCode 🟠 | 🟡 Medium | [§15.a](#lc-994-rotting-oranges) | 🔥🔥 Very High |
| 33 | [01 Matrix](https://leetcode.com/problems/01-matrix/) | LeetCode 🟠 | 🟡 Medium | [§15.b Set](#15b-related-multi-source-bfs-problems) | 🔥🔥 Very High |
| 34 | [Walls and Gates](https://leetcode.com/problems/walls-and-gates/) | LeetCode 🟠 | 🟡 Medium | [§15.b Set](#15b-related-multi-source-bfs-problems) | 🔥🔥 Very High |
| 35 | [Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix/) | LeetCode 🟠 | 🟡 Medium | [§15.b Set](#15b-related-multi-source-bfs-problems) | 🔥🔥 Very High |
| 36 | [As Far from Land as Possible](https://leetcode.com/problems/as-far-from-land-as-possible/) | LeetCode 🟠 | 🟡 Medium | [§15.b Set](#15b-related-multi-source-bfs-problems) | 🔥 High |
| 37 | [Shortest Bridge](https://leetcode.com/problems/shortest-bridge/) | LeetCode 🟠 | 🟡 Medium | [§15.b Set](#15b-related-multi-source-bfs-problems) | 🔥 High |
| 38 | [Shortest Path in a Grid with Obstacles Elimination](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/) | LeetCode 🟠 | 🔴 Hard | [§15.b Set](#15b-related-multi-source-bfs-problems) | ⚡ Medium |

### 🔥 Grid Pattern 3 — Boundary BFS (§16)

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 39 | [Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow/) | LeetCode 🟠 | 🟡 Medium | [§16.b](#lc-417-pacific-atlantic) | 🔥🔥 Very High |
| 40 | [Surrounded Regions](https://leetcode.com/problems/surrounded-regions/) | LeetCode 🟠 | 🟡 Medium | [§16.a](#lc-130-surrounded-regions) | 🔥 High |
| 41 | [Number of Closed Islands](https://leetcode.com/problems/number-of-closed-islands/) | LeetCode 🟠 | 🟡 Medium | [§16.c Set](#16c-related-boundary-bfs-problems) | 🔥 High |
| 42 | [Number of Enclaves](https://leetcode.com/problems/number-of-enclaves/) | LeetCode 🟠 | 🟡 Medium | [§16.c Set](#16c-related-boundary-bfs-problems) | 🔥 High |
| 43 | [Count Sub Islands](https://leetcode.com/problems/count-sub-islands/) | LeetCode 🟠 | 🟡 Medium | [§16.c Set](#16c-related-boundary-bfs-problems) | ⚡ Medium |

### 🔵 Other Graph Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 44 | [Clone Graph](https://leetcode.com/problems/clone-graph/) | LeetCode 🟠 | 🟡 Medium | [§ Clone Graph](#lc-133-clone-graph) | 🔥🔥 Very High |

### 🅖 Google-Tier Extras (§37) — Optional

> ⛔ Excluded from the study path — see the [§37 banner](#37-google-tier-extras). Listed here only so this table stays the full list of problems.

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 45 | [Sort Items by Groups Respecting Dependencies](https://leetcode.com/problems/sort-items-by-groups-respecting-dependencies/) | LeetCode 🟠 | 🔴 Hard | [§37.a](#lc-1203-sort-items-by-groups) | 💤 Low |

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  :  4 problems  ██░░░░░░░░░░░░░░░░░░░░░░░  ( 9%)
🟡 Medium        : 33 problems  ██████████████████░░░░░░░  (73%)
🔴 Hard          :  8 problems  █████░░░░░░░░░░░░░░░░░░░░  (18%)
─────────────────────────────
📌 Total         : 45 problems
🔗 LeetCode      : 31 problems
🔗 GeeksforGeeks : 14 problems

  of which 🅖 Google-tier optional (§37) : 1 problem — excluded from the study path
```

> 💡 **Tip:** Start with 🟢 Easy traversal problems (BFS, DFS) to build the basics. Then move to 🟡 Medium problems (cycle detection, topological sort, Dijkstra). Interviewers rarely ask most 🔴 Hard problems here (SCCs, articulation points, LC 1203). See their ⚡ / 💤 labels. Word Ladder and Alien Dictionary are the Hard ones worth doing.

### 🔗 Related Graph Problems — Covered in `22_Disjoint_Set.md`

> ⚠️ **Don't forget these — they're "graph" problems on NeetCode 150 / Blind 75 but are solved with Union-Find, so they live in the companion [Disjoint Set note](22_Disjoint_Set.md), not here.** Cover them from there.

| LC | Problem | Why it's in Disjoint Set |
|:---:|:---|:---|
| 261 | [Graph Valid Tree](https://leetcode.com/problems/graph-valid-tree/) | Tree ⇔ connected + no cycle → Union-Find detects both in one pass |
| 323 | [Number of Connected Components](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) | Count components = `V − successful unions` |
| 684 | [Redundant Connection](https://leetcode.com/problems/redundant-connection/) | The edge that joins two already-connected nodes is the cycle edge |
| 1584 | [Min Cost to Connect All Points](https://leetcode.com/problems/min-cost-to-connect-all-points/) | Kruskal's MST = sort edges + Union-Find |

> 📝 Also note: **LC 128 Longest Consecutive Sequence** is tagged under graphs in Blind 75 but is really an arrays/hashing problem — it lives in `07_Hashing.md` / `04_Arrays.md`.

---

<a id="39-section-coverage-tracker"></a>