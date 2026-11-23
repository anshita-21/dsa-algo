# Graph Patterns 🔥🔥

> **Source:** [LeetCode Discuss — Graph For Beginners: Problems, Patterns, Sample Solutions](https://leetcode.com/discuss/study-guide/655708/Graph-For-Beginners-Problems-or-Pattern-or-Sample-Solutions)  
> **Priority:** 🔥🔥 VH — backend SDE II interviews love graph problems (BFS/DFS variants)  
> **Cross-ref:** `dsa-algo/16_Graph.md`, `dsa-algo/22_Disjoint_Set.md`  
> **Cross-ref:** `patterns/09_Heap_Patterns.md` — Dijkstra uses a min-heap (PriorityQueue)  
> **Cross-ref:** `patterns/04_Tree_Patterns.md` — trees are graphs with no cycles

---

## Table of Contents

1. [Graph Representations](#1-graph-representations)
2. [Pattern 1 — DFS (Depth-First Search)](#2-pattern-1--dfs-depth-first-search)
3. [Pattern 2 — BFS (Breadth-First Search)](#3-pattern-2--bfs-breadth-first-search)
4. [Pattern 3 — Union Find (Disjoint Set Union)](#4-pattern-3--union-find-disjoint-set-union)
5. [Pattern 4 — Topological Sort](#5-pattern-4--topological-sort)
6. [Pattern 5 — Shortest Path (Dijkstra)](#6-pattern-5--shortest-path-dijkstra)
7. [Pattern 6 — Cycle Detection](#7-pattern-6--cycle-detection)
8. [Pattern 7 — Multi-source BFS / 0-1 BFS](#8-pattern-7--multi-source-bfs--0-1-bfs)
9. [Pattern 8 — Bipartite Graph Detection](#9-pattern-8--bipartite-graph-detection)
10. [Quick Identification Guide](#10-quick-identification-guide)
11. [Problem List](#11-problem-list)

---

## 1. Graph Representations

```java
// Adjacency List (most common in interviews)
List<List<Integer>> adj = new ArrayList<>();
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
adj.get(u).add(v); // directed
adj.get(v).add(u); // undirected: add both

// Grid as graph — 4-directional neighbors
int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
for (int[] d : dirs) {
    int nr = r + d[0], nc = c + d[1];
    if (nr >= 0 && nr < rows && nc >= 0 && nc < cols) {
        // valid neighbor (nr, nc)
    }
}
```

**Building adjacency list from edge array** (the format used in 90% of LC problems):
```java
// Unweighted graph from int[][] edges
List<List<Integer>> adj = new ArrayList<>();
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
for (int[] edge : edges) {
    adj.get(edge[0]).add(edge[1]);
    adj.get(edge[1]).add(edge[0]); // remove for directed graph
}

// Weighted graph from int[][] edges = {u, v, weight}
List<int[]>[] adjW = new ArrayList[n];
for (int i = 0; i < n; i++) adjW[i] = new ArrayList<>();
for (int[] e : edges) {
    adjW[e[0]].add(new int[]{e[1], e[2]}); // {neighbor, weight}
    adjW[e[1]].add(new int[]{e[0], e[2]}); // remove for directed
}
```

---

## 2. Pattern 1 — DFS (Depth-First Search)

**When to use:** Connected components, island counting, cycle detection, path existence, flood fill.
**Complexity:** Time O(V + E), Space O(V)

```java
// DFS on adjacency list
boolean[] visited = new boolean[n];
void dfs(List<List<Integer>> adj, int node) {
    visited[node] = true;
    for (int neighbor : adj.get(node)) {
        if (!visited[neighbor]) dfs(adj, neighbor);
    }
}

// DFS on grid (island counting)
void dfs(char[][] grid, int r, int c) {
    if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length
            || grid[r][c] != '1') return;
    grid[r][c] = '0';                 // mark visited by mutating
    dfs(grid, r+1, c); dfs(grid, r-1, c);
    dfs(grid, r, c+1); dfs(grid, r, c-1);
}
int numIslands(char[][] grid) {
    int count = 0;
    for (int r = 0; r < grid.length; r++)
        for (int c = 0; c < grid[0].length; c++)
            if (grid[r][c] == '1') { dfs(grid, r, c); count++; }
    return count;
}
```

**Iterative DFS** (avoids recursion stack overflow on large graphs):
```java
void dfsIterative(int start, boolean[] visited, List<List<Integer>> adj) {
    Deque<Integer> stack = new ArrayDeque<>();
    stack.push(start);
    while (!stack.isEmpty()) {
        int node = stack.pop();
        if (visited[node]) continue;
        visited[node] = true;
        for (int nb : adj.get(node))
            if (!visited[nb]) stack.push(nb);
    }
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|---------|
| [LC 200](https://leetcode.com/problems/number-of-islands/) | Number of Islands 🔥🔥 | Grid DFS, count components |
| [LC 695](https://leetcode.com/problems/max-area-of-island/) | Max Area of Island 🔥🔥 | Return area from DFS |
| [LC 733](https://leetcode.com/problems/flood-fill/) | Flood Fill 🔥🔥 | Grid DFS with color replace |
| [LC 130](https://leetcode.com/problems/surrounded-regions/) | Surrounded Regions 🔥 | DFS from border 'O's |
| [LC 417](https://leetcode.com/problems/pacific-atlantic-water-flow/) | Pacific Atlantic Water Flow 🔥🔥 | DFS from both oceans |
| [LC 133](https://leetcode.com/problems/clone-graph/) | Clone Graph 🔥🔥 | DFS + HashMap for clones |

---

## 3. Pattern 2 — BFS (Breadth-First Search)

**When to use:** Shortest path in **unweighted** graph, level-by-level traversal, minimum steps.
**Complexity:** Time O(V + E), Space O(V)

```java
// BFS shortest path template
int bfs(int start, int end, List<List<Integer>> adj) {
    Queue<Integer> queue = new LinkedList<>();
    boolean[] visited = new boolean[n];
    queue.offer(start);
    visited[start] = true;
    int steps = 0;
    while (!queue.isEmpty()) {
        int size = queue.size();
        for (int i = 0; i < size; i++) {
            int node = queue.poll();
            if (node == end) return steps;
            for (int neighbor : adj.get(node)) {
                if (!visited[neighbor]) {
                    visited[neighbor] = true;
                    queue.offer(neighbor);
                }
            }
        }
        steps++;
    }
    return -1;
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|---------|
| [LC 994](https://leetcode.com/problems/rotting-oranges/) | Rotting Oranges 🔥🔥 | Multi-source BFS |
| [LC 127](https://leetcode.com/problems/word-ladder/) | Word Ladder 🔥🔥 | BFS on word graph |
| [LC 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix/) | Shortest Path in Binary Matrix ⚡ | BFS on grid |
| [LC 207](https://leetcode.com/problems/course-schedule/) | Course Schedule 🔥🔥 | BFS topological sort |
| [LC 286](https://leetcode.com/problems/walls-and-gates/) | Walls and Gates (premium) ⚡ | Multi-source BFS |
| [LC 310](https://leetcode.com/problems/minimum-height-trees/) | Minimum Height Trees ⚡ | Trim leaves BFS |

---

## 4. Pattern 3 — Union Find (Disjoint Set Union)

**When to use:** Connected components, cycle detection in undirected graphs, dynamic connectivity.
**Complexity:** Time O(α(n)) per operation, Space O(V)

```java
// Union Find with path compression + union by rank
class UnionFind {
    int[] parent, rank;
    int components;

    UnionFind(int n) {
        parent = new int[n]; rank = new int[n]; components = n;
        for (int i = 0; i < n; i++) parent[i] = i;
    }
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);  // path compression
        return parent[x];
    }
    boolean union(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false;                         // already connected
        if (rank[px] < rank[py]) { int t = px; px = py; py = t; }
        parent[py] = px;
        if (rank[px] == rank[py]) rank[px]++;
        components--;
        return true;
    }
    boolean connected(int x, int y) { return find(x) == find(y); }
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|---------|
| [LC 547](https://leetcode.com/problems/number-of-provinces/) | Number of Provinces 🔥🔥 | Count components |
| [LC 684](https://leetcode.com/problems/redundant-connection/) | Redundant Connection 🔥 | Cycle = edge that connects already-connected nodes |
| [LC 261](https://leetcode.com/problems/graph-valid-tree/) | Graph Valid Tree 🔥 | n-1 edges + no cycle |
| [LC 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/) | Min Cost to Connect All Points 🔥 | Kruskal's (sort edges + UF) |
| [LC 721](https://leetcode.com/problems/accounts-merge/) | Accounts Merge ⚡ | Union emails, group by root |
| [LC 990](https://leetcode.com/problems/satisfiability-of-equality-equations/) | Satisfiability of Equality Equations ⚡ | Union equals, check not-equals |
| [LC 128](https://leetcode.com/problems/longest-consecutive-sequence/) | Longest Consecutive Sequence ⚡ | UF or HashSet trick |

---

## 5. Pattern 4 — Topological Sort

**When to use:** Dependency ordering, course scheduling, build order. Only for **DAGs** (directed acyclic graphs).
**Complexity:** Time O(V + E), Space O(V)

```java
// Kahn's Algorithm (BFS-based) — preferred in interviews
int[] inDegree = new int[n];
for (int[] edge : edges) inDegree[edge[1]]++;

Queue<Integer> queue = new LinkedList<>();
for (int i = 0; i < n; i++) if (inDegree[i] == 0) queue.offer(i);

List<Integer> order = new ArrayList<>();
while (!queue.isEmpty()) {
    int node = queue.poll();
    order.add(node);
    for (int neighbor : adj.get(node)) {
        if (--inDegree[neighbor] == 0) queue.offer(neighbor);
    }
}
// If order.size() != n → cycle exists

// DFS-based topological sort
int[] state = new int[n]; // 0=unvisited, 1=visiting, 2=done
Stack<Integer> stack = new Stack<>();
boolean dfs(int node) {
    state[node] = 1;
    for (int nb : adj.get(node)) {
        if (state[nb] == 1) return false; // cycle!
        if (state[nb] == 0 && !dfs(nb)) return false;
    }
    state[node] = 2;
    stack.push(node);
    return true;
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|---------|
| [LC 207](https://leetcode.com/problems/course-schedule/) | Course Schedule 🔥🔥 | Detect cycle in DAG |
| [LC 210](https://leetcode.com/problems/course-schedule-ii/) | Course Schedule II 🔥🔥 | Return topological order |
| [LC 802](https://leetcode.com/problems/find-eventual-safe-states/) | Find Eventual Safe States 🔥 | Kahn's on the **reversed** graph, out-degree as counter — worked in [`16_Graph.md` §23.a](../16_Graph.md#lc-802-eventual-safe-states) |
| [LC 1462](https://leetcode.com/problems/course-schedule-iv/) | Course Schedule IV ⚡ | Transitive closure (Floyd-Warshall) — worked in [`16_Graph.md` §25.a](../16_Graph.md#lc-1462-course-schedule-iv) |
| [LC 269](https://leetcode.com/problems/alien-dictionary/) | Alien Dictionary (premium) ⚡ | Build DAG from word ordering |
| [LC 1857](https://leetcode.com/problems/largest-color-value-in-a-directed-graph/) | Largest Color Value in DAG ⚡ | DP on topo order |
| [LC 444](https://leetcode.com/problems/sequence-reconstruction/) | Sequence Reconstruction ⚡ | Unique topo order check |

---

## 6. Pattern 5 — Shortest Path (Dijkstra)

**When to use:** Shortest path in **weighted** graph with non-negative edges.
**Complexity:** Time O((V + E) log V), Space O(V)

```java
// Dijkstra with min-heap
int[] dist = new int[n];
Arrays.fill(dist, Integer.MAX_VALUE);
dist[src] = 0;

// PriorityQueue: [dist, node]
PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[0]));
pq.offer(new int[]{0, src});

while (!pq.isEmpty()) {
    int[] curr = pq.poll();
    int d = curr[0], u = curr[1];
    if (d > dist[u]) continue;     // stale entry
    for (int[] edge : adj.get(u)) {
        int v = edge[0], w = edge[1];
        if (dist[u] + w < dist[v]) {
            dist[v] = dist[u] + w;
            pq.offer(new int[]{dist[v], v});
        }
    }
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|---------|
| [LC 743](https://leetcode.com/problems/network-delay-time/) | Network Delay Time 🔥 | Classic Dijkstra |
| [LC 1631](https://leetcode.com/problems/path-with-minimum-effort/) | Path With Minimum Effort 🔥 | Dijkstra on grid |
| [LC 778](https://leetcode.com/problems/swim-in-rising-water/) | Swim in Rising Water 🔥 | Dijkstra / binary search |
| [LC 787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | Cheapest Flights Within K Stops 🔥 | Bellman-Ford (K-limited) |
| [LC 1514](https://leetcode.com/problems/path-with-maximum-probability/) | Path with Maximum Probability ⚡ | Dijkstra (max variant) |

---

### Bellman-Ford — for negative edges / K-step constraint

**When to use:** Negative edge weights, or when you need shortest path with **exactly K relaxation rounds** (K-stop problems).
**Complexity:** Time O(V · E) or O(K · E) for K stops, Space O(V)

**Key insight:** Run exactly K iterations. Use a copy of distances each iteration to prevent chaining updates in one round.

```java
// Bellman-Ford — K relaxations for "at most K stops"
// Used for LC 787 (Cheapest Flights Within K Stops)
int[] dist = Arrays.copyOf(prices, n); // prices = source row of adjacency
Arrays.fill(dist, Integer.MAX_VALUE); dist[src] = 0;
for (int i = 0; i < k + 1; i++) {
    int[] temp = Arrays.copyOf(dist, n); // snapshot to prevent chaining
    for (int[] flight : flights) {
        int u = flight[0], v = flight[1], w = flight[2];
        if (dist[u] != Integer.MAX_VALUE && dist[u] + w < temp[v])
            temp[v] = dist[u] + w;
    }
    dist = temp;
}
return dist[dst] == Integer.MAX_VALUE ? -1 : dist[dst];
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | Cheapest Flights Within K Stops 🔥 | Bellman-Ford with K rounds |
| [LC 743](https://leetcode.com/problems/network-delay-time/) | Network Delay Time 🔥 | Dijkstra (no negatives) or Bellman-Ford |

---

### Floyd-Warshall — All pairs shortest path

**Floyd-Warshall** — All pairs shortest path, O(V³). Use when you need distances between ALL pairs of nodes.

```java
// Floyd-Warshall — all pairs shortest path
// Initialize dist[i][j] = edge weight, INF if no edge, 0 if i==j
for (int k = 0; k < n; k++)
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            if (dist[i][k] != INF && dist[k][j] != INF)
                dist[i][j] = Math.min(dist[i][j], dist[i][k] + dist[k][j]);
```

Canonical problem: LC 1334 (Find City With Smallest Number of Neighbors) ⚡

---

## 7. Pattern 6 — Cycle Detection

```java
// Undirected graph — DFS with parent tracking
boolean hasCycle(int node, int parent, boolean[] visited) {
    visited[node] = true;
    for (int nb : adj.get(node)) {
        if (!visited[nb]) { if (hasCycle(nb, node, visited)) return true; }
        else if (nb != parent) return true;  // back edge (not parent) = cycle
    }
    return false;
}

// Directed graph — DFS with 3-color (white/grey/black)
// 0=unvisited, 1=in-stack (grey), 2=done (black)
boolean hasCycle(int node, int[] state) {
    state[node] = 1;
    for (int nb : adj.get(node)) {
        if (state[nb] == 1) return true;           // back edge
        if (state[nb] == 0 && hasCycle(nb, state)) return true;
    }
    state[node] = 2;
    return false;
}
```

---

## 8. Pattern 7 — Multi-source BFS / 0-1 BFS

```java
// Multi-source BFS — start BFS from multiple nodes simultaneously
Queue<int[]> queue = new LinkedList<>();
for (int r = 0; r < rows; r++)
    for (int c = 0; c < cols; c++)
        if (grid[r][c] == 2) { queue.offer(new int[]{r, c}); visited[r][c] = true; }
// Then standard BFS — all sources expand in parallel

// 0-1 BFS (edge weight 0 or 1) — use Deque instead of PriorityQueue
Deque<int[]> deque = new ArrayDeque<>();
deque.offerFirst(new int[]{0, src});
while (!deque.isEmpty()) {
    int[] curr = deque.pollFirst();
    for (int[] edge : adj.get(curr[1])) {
        int newDist = curr[0] + edge[1];
        if (newDist < dist[edge[0]]) {
            dist[edge[0]] = newDist;
            if (edge[1] == 0) deque.offerFirst(new int[]{newDist, edge[0]});
            else deque.offerLast(new int[]{newDist, edge[0]});
        }
    }
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|---------|
| [LC 994](https://leetcode.com/problems/rotting-oranges/) | Rotting Oranges 🔥🔥 | Multi-source BFS |
| [LC 1765](https://leetcode.com/problems/map-of-highest-peak/) | Map of Highest Peak ⚡ | Multi-source BFS |
| [LC 1368](https://leetcode.com/problems/minimum-cost-to-make-at-least-one-valid-path-in-a-grid/) | Minimum Cost to Make at Least One Valid Path ⚡ | 0-1 BFS |

---

## 9. Pattern 8 — Bipartite Graph Detection

**When to use:** Check if graph nodes can be divided into 2 groups where no two nodes in the same group are connected.
**Complexity:** Time O(V + E), Space O(V)

**Key insight:** BFS 2-coloring — assign alternating colors to neighbors. If a neighbor has the same color as current node → not bipartite.

```java
// BFS 2-coloring to detect bipartite
boolean isBipartite(int[][] graph) {
    int n = graph.length;
    int[] color = new int[n]; // 0 = uncolored, 1 = red, -1 = blue
    for (int i = 0; i < n; i++) {
        if (color[i] != 0) continue;
        Queue<Integer> q = new LinkedList<>();
        q.offer(i); color[i] = 1;
        while (!q.isEmpty()) {
            int node = q.poll();
            for (int nb : graph[node]) {
                if (color[nb] == 0) { color[nb] = -color[node]; q.offer(nb); }
                else if (color[nb] == color[node]) return false; // conflict
            }
        }
    }
    return true;
}
```

**Canonical problems:**
| # | Problem | Key Idea |
|---|---------|----------|
| [LC 785](https://leetcode.com/problems/is-graph-bipartite/) | Is Graph Bipartite? 🔥🔥 | BFS 2-coloring |
| [LC 886](https://leetcode.com/problems/possible-bipartition/) | Possible Bipartition 🔥 | Build graph, check bipartite |

---

## 10. Quick Identification Guide

```
"connected components / island count"                      → DFS or Union Find
"shortest path, unweighted"                                → BFS
"shortest path, weighted (non-negative)"                   → Dijkstra
"shortest path, weighted (K steps limit)"                  → Bellman-Ford with K rounds
"shortest path with negative edges"                        → Bellman-Ford
"dependency order / task scheduling"                       → Topological Sort (Kahn's)
"cycle in undirected graph"                                → DFS with parent OR Union Find
"cycle in directed graph"                                  → DFS 3-color
"dynamic connectivity (union queries)"                     → Union Find
"flood fill / paint regions"                               → DFS on grid
"minimum spanning tree"                                    → Kruskal (UF) or Prim
"all pairs shortest path"                                  → Floyd-Warshall
"check if graph can be 2-colored / divided into 2 groups"  → Bipartite detection (BFS 2-coloring)
"check if undirected graph is a tree"                      → Union Find: n-1 edges + no cycle
"find if path exists between two nodes"                    → BFS or Union Find
```

---

## 11. Problem List

### LinkedIn Core 4 — Starter Checklist (BFS/DFS)
| # | Problem | Difficulty | Key Idea |
|---|---------|-----------|----------|
| [LC 200](https://leetcode.com/problems/number-of-islands/) | Number of Islands 🔥🔥 | Medium | Grid DFS / BFS flood fill |
| [LC 994](https://leetcode.com/problems/rotting-oranges/) | Rotting Oranges 🔥🔥 | Medium | Multi-source BFS from all rotten cells |
| [LC 102](https://leetcode.com/problems/binary-tree-level-order-traversal/) | Binary Tree Level Order Traversal 🔥🔥 | Medium | BFS level-by-level (see Trees patterns) |
| [LC 133](https://leetcode.com/problems/clone-graph/) | Clone Graph 🔥🔥 | Medium | DFS + HashMap for visited clones |

---

### NeetCode 150 — Graphs Set
| # | Problem | Difficulty | Pattern |
|---|---------|-----------|---------|
| [LC 200](https://leetcode.com/problems/number-of-islands/) | Number of Islands 🔥🔥 | Medium | Grid DFS |
| [LC 133](https://leetcode.com/problems/clone-graph/) | Clone Graph 🔥🔥 | Medium | DFS + HashMap |
| [LC 695](https://leetcode.com/problems/max-area-of-island/) | Max Area of Island 🔥🔥 | Medium | Grid DFS |
| [LC 417](https://leetcode.com/problems/pacific-atlantic-water-flow/) | Pacific Atlantic Water Flow 🔥🔥 | Medium | Multi-source DFS |
| [LC 130](https://leetcode.com/problems/surrounded-regions/) | Surrounded Regions 🔥 | Medium | DFS from border |
| [LC 994](https://leetcode.com/problems/rotting-oranges/) | Rotting Oranges 🔥🔥 | Medium | Multi-source BFS |
| [LC 207](https://leetcode.com/problems/course-schedule/) | Course Schedule 🔥🔥 | Medium | Topo sort / cycle |
| [LC 210](https://leetcode.com/problems/course-schedule-ii/) | Course Schedule II 🔥🔥 | Medium | Topo sort |
| [LC 684](https://leetcode.com/problems/redundant-connection/) | Redundant Connection 🔥 | Medium | Union Find |
| [LC 127](https://leetcode.com/problems/word-ladder/) | Word Ladder 🔥🔥 | Hard | BFS |
| [LC 743](https://leetcode.com/problems/network-delay-time/) | Network Delay Time 🔥 | Medium | Dijkstra |
| [LC 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/) | Min Cost Connect Points 🔥 | Medium | Kruskal / Prim |
| [LC 787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | Cheapest Flights K Stops 🔥 | Medium | Bellman-Ford |
| [LC 323](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) | Number of Connected Components 🔥🔥 | Medium | Union Find or BFS/DFS |
| [LC 785](https://leetcode.com/problems/is-graph-bipartite/) | Is Graph Bipartite? 🔥🔥 | Medium | BFS 2-coloring |
| [LC 1971](https://leetcode.com/problems/find-if-path-exists-in-graph/) | Find if Path Exists in Graph 🔥 | Easy | BFS/DFS/Union Find |
| [LC 332](https://leetcode.com/problems/reconstruct-itinerary/) | Reconstruct Itinerary 🔥 | Hard | Eulerian path (Hierholzer's) |
