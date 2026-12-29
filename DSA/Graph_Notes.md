# Graphs — Complete Detailed Study & Production Notes

> **Category:** `DSA`  
> **Source Reference:** Striver (Take U Forward) — Graph Series Complete Lecture Notes (G-1 to G-56 — enriched with missing implementations, production gotchas, and master cheat sheet)

---

## 0. Quick Overview (What & Why in Production)
* **What it is:** A Graph models **entities (nodes)** and **relationships (edges)**—generalizing trees, grids, and networks.
* **Why it matters in production:** Powers GPS navigation & shortest routes (`Dijkstra` / `A*`), dependency resolution in `npm`/`Maven`/Docker (`Topological Sort`), fraud rings & social clusters (`Connected Components` / `DSU`), and single-point-of-failure analysis in cloud networks (`Bridges` & `Articulation Points`).

---

## Table of Contents

1. [Graph Fundamentals & Representations (G-1 to G-4)](#1-graph-fundamentals--representations-g-1-to-g-4)
2. [BFS, DFS & Classic Grid Traversal Problems (G-5 to G-18)](#2-bfs-dfs--classic-grid-traversal-problems-g-5-to-g-18)
3. [Directed Graph Cycles, Topological Sort & Safe States (G-19 to G-26)](#3-directed-graph-cycles-topological-sort--safe-states-g-19-to-g-26)
4. [Shortest Path Algorithms & Variations (G-27 to G-43)](#4-shortest-path-algorithms--variations-g-27-to-g-43)
5. [Minimum Spanning Tree (MST) & Disjoint Set Union (DSU) (G-44 to G-53)](#5-minimum-spanning-tree-mst--disjoint-set-union-dsu-g-44-to-g-53)
6. [Strongly Connected Components, Bridges & Articulation Points (G-54 to G-56)](#6-strongly-connected-components-bridges--articulation-points-g-54-to-g-56)
7. [Production Patterns, Common Gotchas & Quick Revision Cheat Sheet](#7-production-patterns-common-gotchas--quick-revision-cheat-sheet)

---

## 1. Graph Fundamentals & Representations (G-1 to G-4)

### 1.1 Graph Terminology (G-1)
A **Graph** $G = (V, E)$ consists of **Nodes (Vertices)** and **Edges** connecting pairs of nodes.

```mermaid
flowchart TD
    G["Graph Types"] --> UG["Undirected Graph<br/>(Bidirectional Edges)"]
    G --> DG["Directed Graph<br/>(One-way Edges u → v)"]
    UG --> UC["Undirected Cyclic / Acyclic"]
    DG --> DC["Directed Cyclic"]
    DG --> DAG["DAG (Directed Acyclic Graph)<br/>Required for Topo Sort"]
```

* **Path:** A sequence of reachable vertices where **no vertex is repeated**.
* **Degree (Undirected Graph):** Number of edges attached to a node.
  $$\sum_{v \in V} \text{deg}(v) = 2 \times |E|$$
* **Indegree / Outdegree (Directed Graph):** Number of incoming / outgoing edges at a node.
* **Edge Weights:** Costs assigned to edges; if unweighted, assume **unit weight (`1`)**.

### 1.2 Graph Representation in C++ & Java (G-2 & G-3)

| Representation | Space (Undirected) | Space (Directed) | Weighted Storage | Best Used When |
| :--- | :---: | :---: | :--- | :--- |
| **Adjacency Matrix** | $O(N^2)$ | $O(N^2)$ | Store `wt` instead of `1` | Dense graphs / small $N$ |
| **Adjacency List** | $O(2E)$ | $O(E)$ | Store `{neighbor, wt}` pair | Sparse graphs (standard in CP/interviews) |

```cpp
// C++ Representation (G-2) — 1-based indexing
int n = 5, m = 6;

// 1. Adjacency Matrix — O(N^2) space
int adjMat[n + 1][n + 1] = {0};
adjMat[u][v] = 1; // For weighted: adjMat[u][v] = wt;
adjMat[v][u] = 1; // Omit for directed graph

// 2. Adjacency List (Unweighted) — O(2E) space
vector<int> adj[n + 1]; // or vector<vector<int>> adj(n + 1);
adj[u].push_back(v);
adj[v].push_back(u);    // Omit for directed graph

// 3. Adjacency List (Weighted)
vector<pair<int, int>> adjW[n + 1];
adjW[u].push_back({v, wt});
```

```java
// Java Representation (G-3)
ArrayList<ArrayList<Integer>> adj = new ArrayList<>();
for (int i = 0; i <= n; i++) adj.add(new ArrayList<>());
adj.get(u).add(v);
adj.get(v).add(u); // For weighted: ArrayList<ArrayList<Pair>>
```

### 1.3 Connected Components (G-4)
A graph may consist of multiple disconnected subgraphs (**components**). Always run a loop across all vertices `1..N` checking `!vis[i]` so no disconnected component is missed:
```cpp
for (int i = 1; i <= n; i++) {
    if (!vis[i]) {
        traverse(i); // BFS or DFS
    }
}
```

---

## 2. BFS, DFS & Classic Grid Traversal Problems (G-5 to G-18)

### 2.1 Breadth-First Search (BFS) & Depth-First Search (DFS) (G-5 & G-6)

| Feature | BFS (G-5) | DFS (G-6) |
| :--- | :--- | :--- |
| **Order** | Level-wise (equal distance from source) | Depth-first (recursively explores branches) |
| **Data Structure** | `queue<int>` + `vis[]` | Recursion Stack + `vis[]` |
| **Time Complexity** | $O(N) + O(2E)$ (undirected) | $O(N) + O(2E)$ (undirected), $O(N + E)$ (directed) |
| **Space Complexity** | $O(N)$ | $O(N)$ |

```cpp
// G-5: BFS Traversal
vector<int> bfsOfGraph(int V, vector<int> adj[]) {
    vector<int> vis(V, 0), bfs;
    queue<int> q;
    vis[0] = 1;
    q.push(0);
    while (!q.empty()) {
        int node = q.front(); q.pop();
        bfs.push_back(node);
        for (int it : adj[node]) {
            if (!vis[it]) {
                vis[it] = 1;
                q.push(it);
            }
        }
    }
    return bfs;
}

// G-6: DFS Traversal
void dfs(int node, vector<int> adj[], vector<int> &vis, vector<int> &res) {
    vis[node] = 1;
    res.push_back(node);
    for (int it : adj[node]) {
        if (!vis[it]) dfs(it, adj, vis, res);
    }
}
```

### 2.2 Classic BFS/DFS Grid & Component Problems (G-7 to G-16)

**Standard 4-Direction Delta Arrays:**
```cpp
int dRow[] = {-1, 0, +1, 0};
int dCol[] = {0, +1, 0, -1};
// For 8 directions: nested loops for delRow in {-1, 0, 1}, delCol in {-1, 0, 1}
```

| Lecture | Problem | Core Technique & Key Idea | Time / Space |
| :---: | :--- | :--- | :--- |
| **G-7** | **Number of Provinces** | Count connected components by looping `0..V-1` and incrementing `cnt` every time `!vis[i]` triggers DFS/BFS. | $O(V + 2E)$ / $O(V)$ |
| **G-8** | **Number of Islands** | Count connected components of `'1'` cells in a 2D grid (moving in 8 directions or 4 directions per problem spec). | $O(N \times M)$ / $O(N \times M)$ |
| **G-9** | **Flood Fill** | Start DFS/BFS from `(sr, sc)`; recolor all 4-directionally connected cells matching `iniColor` to `newColor`. Guard against `iniColor == newColor`. | $O(N \times M)$ / $O(N \times M)$ |
| **G-10** | **Rotten Oranges** | **Multi-source BFS:** Push all initially rotten (`2`) cells with `time = 0` into queue. Spread to fresh (`1`) neighbors level by level. Verify `cntRotted == cntFresh` at the end, else return `-1`. | $O(N \times M)$ / $O(N \times M)$ |
| **G-13** | **0/1 Matrix (Nearest 1)** | **Multi-source BFS:** Push all `1` cells with `steps = 0` into queue `{{r, c}, steps}` and mark visited; expand outward to fill `dist[r][c]`. | $O(N \times M)$ / $O(N \times M)$ |
| **G-14** | **Surrounded Regions (O $\to$ X)** | Boundary `'O'`s (and any `'O'` connected to them) **cannot** be flipped. Run DFS from all 4 borders to mark safe `'O'`s; flip all unvisited `'O'`s to `'X'`. | $O(N \times M)$ / $O(N \times M)$ |
| **G-15** | **Number of Enclaves** | **Multi-source BFS** from all boundary `1` cells; count remaining unvisited `1` cells that cannot walk off the grid. | $O(N \times M)$ / $O(N \times M)$ |
| **G-16** | **Number of Distinct Islands** | DFS collects relative coordinates `{row - baseRow, col - baseCol}` into a `vector<pair<int,int>>` and inserts it into a `set` to deduplicate identical shapes. | $O(NM \log(NM))$ / $O(NM)$ |

### 2.3 Cycle Detection in Undirected Graphs (G-11 & G-12)
Track the **`parent`** node we arrived from. If we encounter an already **visited** neighbor that is **not our parent**, a cycle exists.

```cpp
// G-11: Cycle Detection using BFS — TC: O(N + 2E), SC: O(N)
bool detectCycleBFS(int src, vector<int> adj[], vector<int> &vis) {
    vis[src] = 1;
    queue<pair<int, int>> q;
    q.push({src, -1}); // {node, parent}
    while (!q.empty()) {
        auto [node, parent] = q.front(); q.pop();
        for (int adjNode : adj[node]) {
            if (!vis[adjNode]) {
                vis[adjNode] = 1;
                q.push({adjNode, node});
            } else if (adjNode != parent) {
                return true; // Cycle found!
            }
        }
    }
    return false;
}

// G-12: Cycle Detection using DFS — TC: O(N + 2E), SC: O(N)
bool detectCycleDFS(int node, int parent, vector<int> adj[], vector<int> &vis) {
    vis[node] = 1;
    for (int adjNode : adj[node]) {
        if (!vis[adjNode]) {
            if (detectCycleDFS(adjNode, node, adj, vis)) return true;
        } else if (adjNode != parent) {
            return true;
        }
    }
    return false;
}
```

### 2.4 Bipartite Graph — BFS & DFS (G-17 & G-18)
A graph is **Bipartite** if it can be colored with **2 colors (`0` and `1`)** such that no two adjacent nodes share the same color.
* **Key Properties:**
  * Every **linear/acyclic graph** is Bipartite.
  * Any graph with an **even-length cycle** is Bipartite.
  * Any graph with an **odd-length cycle** is **NOT Bipartite**.
* **Algorithm:** Initialize `color[] = -1`. Traverse via BFS or DFS assigning `1 - color[node]` to uncolored neighbors. If a neighbor is already colored with `color[node]`, return `false`.
* **Complexity:** TC $O(V + 2E)$, SC $O(V)$.

```cpp
// G-17: Bipartite Check (BFS across all components)
bool isBipartite(int V, const vector<vector<int>> &adj) {
    vector<int> color(V, -1);
    for (int start = 0; start < V; start++) {
        if (color[start] != -1) continue;
        queue<int> q;
        color[start] = 0;
        q.push(start);
        while (!q.empty()) {
            int u = q.front(); q.pop();
            for (int v : adj[u]) {
                if (color[v] == -1) {
                    color[v] = 1 - color[u];
                    q.push(v);
                } else if (color[v] == color[u]) {
                    return false; // Odd-length cycle found!
                }
            }
        }
    }
    return true;
}
```

---

## 3. Directed Graph Cycles, Topological Sort & Safe States (G-19 to G-26)

### 3.1 Cycle Detection in Directed Graph using DFS (G-19)
Undirected cycle detection fails on directed graphs (two paths converging on a node without a back-edge is NOT a cycle). Maintain **two arrays**: `vis[]` and `pathVis[]` (current recursion path).
* **Rule:** A cycle exists iff a neighbor has **`vis[it] == 1 && pathVis[it] == 1`**. Unmark `pathVis[node] = 0` when backtracking!
* *Space Optimization:* Combine into a single array (`0` = unvisited, `1` = visited, `2` = path-visited).

```cpp
// G-19: Directed Cycle Detection (DFS) — TC: O(V + E), SC: O(2V)
bool dfsCheck(int node, vector<int> adj[], vector<int> &vis, vector<int> &pathVis) {
    vis[node] = 1;
    pathVis[node] = 1;
    for (int it : adj[node]) {
        if (!vis[it]) {
            if (dfsCheck(it, adj, vis, pathVis)) return true;
        } else if (pathVis[it]) {
            return true; // Back-edge on current DFS path -> Cycle!
        }
    }
    pathVis[node] = 0; // Backtrack
    return false;
}
```

### 3.2 Find Eventual Safe States — DFS (G-20)
* **Unsafe Node:** Any node that is **part of a cycle** OR **leads into a cycle**.
* **Safe Node:** Every path starting from it reaches a terminal node (outdegree 0).
* **Code Variation from G-19:** Add `check[node] = 0`. If `dfsCheck` finishes all neighbors without hitting a cycle, set `check[node] = 1` before returning `false`. All nodes with `check[i] == 1` are safe!

### 3.3 Topological Sort — DFS (G-21) & Kahn's Algorithm BFS (G-22)
**Definition:** A linear ordering of vertices in a **DAG (Directed Acyclic Graph)** such that for every directed edge $u \to v$, $u$ appears before $v$.

```mermaid
flowchart LR
    subgraph DFS_Topo["G-21: DFS Topo Sort"]
        D1["Run DFS on unvisited nodes"] --> D2["Push node to Stack upon returning"] --> D3["Pop Stack to get Topo Order"]
    end
    subgraph Kahn_BFS["G-22: Kahn's Algorithm (BFS)"]
        K1["Compute indegree[] for all nodes"] --> K2["Push all nodes with indegree == 0 to Queue"] --> K3["Pop u → Add to Topo → Decrement indegree[v] → Push v if 0"]
    end
```

```cpp
// G-21: Topological Sort (DFS) — TC: O(V + E), SC: O(V)
void topoDFS(int node, vector<int> adj[], vector<int> &vis, stack<int> &st) {
    vis[node] = 1;
    for (int it : adj[node]) {
        if (!vis[it]) topoDFS(it, adj, vis, st);
    }
    st.push(node); // Push on backtrack
}

// G-22: Kahn's Algorithm (BFS) — TC: O(V + E), SC: O(V)
vector<int> kahnTopoSort(int V, vector<int> adj[]) {
    vector<int> indegree(V, 0), topo;
    for (int i = 0; i < V; i++)
        for (int it : adj[i]) indegree[it]++;

    queue<int> q;
    for (int i = 0; i < V; i++)
        if (indegree[i] == 0) q.push(i);

    while (!q.empty()) {
        int node = q.front(); q.pop();
        topo.push_back(node);
        for (int it : adj[node]) {
            indegree[it]--;
            if (indegree[it] == 0) q.push(it);
        }
    }
    return topo;
}
```

### 3.4 Applications of Kahn's Algorithm (G-23 to G-26)
* **G-23 (Cycle Detection in Directed Graph via BFS):** Run Kahn's Algorithm. If `topo.size() == V`, it is a DAG (no cycle); if `topo.size() < V`, a **cycle exists**!
* **G-24 (Course Schedule I & II):** Build directed graph `prereq -> course` and run Kahn's. Course Schedule I returns `topo.size() == V`; Course Schedule II returns `topo` (or `{}` if cyclic).
* **G-25 (Eventual Safe States via BFS):** **Reverse all edges** in the graph so terminal nodes become `indegree == 0`. Run Kahn's Algorithm and sort the collected nodes. TC: $O(V \log V + E)$, SC: $O(V + E)$.
* **G-26 (Alien Dictionary):** Compare consecutive words `dict[i]` and `dict[i+1]`. At the first differing character `s1[ptr] != s2[ptr]`, add directed edge `s1[ptr] -> s2[ptr]` and break. Run Topological Sort.
  * **Order Impossible When:**
    1. A longer word appears before its exact prefix (e.g., `"abcd"` before `"abc"`).
    2. A cyclic dependency exists (e.g., `"abc"`, `"bat"`, `"ade"` $\implies a \to b \to a$).

---

## 4. Shortest Path Algorithms & Variations (G-27 to G-43)

### 4.1 Choosing the Right Shortest Path Algorithm

```mermaid
flowchart TD
    SP["Shortest Path Problem"] --> Q1{"Single-Source or All-Pairs?"}
    Q1 -->|"All-Pairs"| FW["Floyd-Warshall (G-42)<br/>O(V³) • Handles Negative Weights"]
    Q1 -->|"Single-Source"| Q2{"Graph Type / Weights?"}
    Q2 -->|"Unweighted / Unit Weight"| BFS["Simple BFS Queue (G-28)<br/>O(V + E)"]
    Q2 -->|"DAG (Any Weights)"| DAG["Topo Sort + Relax (G-27)<br/>O(V + E)"]
    Q2 -->|"Non-Negative Weights"| DIJ["Dijkstra's Algorithm (G-32/33)<br/>O(E log V)"]
    Q2 -->|"Negative Weights / Cycles"| BF["Bellman-Ford (G-41)<br/>O(V × E)"]
```

### 4.2 Shortest Path in DAG (G-27) & Unit-Weight Undirected Graph (G-28)
* **G-27 (Shortest Path in DAG):**
  1. Perform DFS Topological Sort into `stack<int> st`.
  2. Set `dist[src] = 0`, all others `1e9`.
  3. Pop nodes one by one from `st` and relax outgoing edges: `if (dist[u] + wt < dist[v]) dist[v] = dist[u] + wt`.
  4. **Time Complexity:** $O(V + E)$ (faster than Dijkstra because edges are processed in dependency order).
* **G-28 (Undirected Graph with Unit Weights):**
  * Use a standard BFS `queue<int>` (distances increase monotonically by `+1`). Initialize `dist[] = 1e9`, `dist[src] = 0`. Convert remaining `1e9` entries to `-1`. **TC:** $O(V + 2E)$.

### 4.3 Word Ladder I & II (G-29 to G-31)
* **G-29 (Word Ladder I):** BFS with `queue<pair<string, int>>` (`{word, steps}`). Put `wordList` in an `unordered_set`. For each character position `0..L-1`, try `'a'..'z'`; if found in set, erase from set and push `{newWord, steps + 1}`.
  * **TC:** $O(N \times L \times 26)$ | **SC:** $O(N)$.
* **G-30 (Word Ladder II — Interview BFS):** Queue stores full paths `queue<vector<string>>`. Do **not** erase a word from the set immediately—track `usedOnLevel` and erase words only after the **entire BFS level** finishes (so multiple shortest paths can share a word on the same level).
* **G-31 (Word Ladder II — LeetCode Optimized):**
  1. Run Word Ladder I BFS to store `unordered_map<string, int> mpp` mapping each word to its shortest step count.
  2. Run **DFS Backtracking** backward from `endWord` to `beginWord`, only stepping to neighbors with `mpp[neighbor] == steps - 1` (dramatically prunes dead paths).

### 4.4 Dijkstra's Algorithm — PQ, Set & Path Printing (G-32 to G-35)
Finds shortest paths from `src` to all nodes in weighted graphs with **non-negative weights** (**fails / infinite loops on negative edge weights or negative cycles**).
* **Why Priority Queue instead of Queue (G-34)?** A normal queue explores suboptimal longer paths first, causing redundant re-relaxations. A Min-Heap always finalizes the minimum distance node first.
* **Priority Queue vs. `std::set` (G-32 vs. G-33):** `std::set` allows calling `st.erase({dist[adjNode], adjNode})` to discard outdated paths early (slight runtime gain, though `erase` itself is $O(\log V)$).
* **Time Complexity Derivation (G-34):** $O(E \log V)$ (at most $V$ pops, each edge triggers at most one heap push of size $\le V^2 \implies E \log(V^2) = 2E \log V$).

```cpp
// G-32 & G-35: Dijkstra's Algorithm with Shortest Path Reconstruction
vector<int> dijkstraPrintPath(int n, vector<pair<int, int>> adj[], int src, int dest) {
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
    vector<int> dist(n + 1, 1e9), parent(n + 1);
    for (int i = 1; i <= n; i++) parent[i] = i;

    dist[src] = 0;
    pq.push({0, src}); // {dist, node}

    while (!pq.empty()) {
        auto [d, u] = pq.top(); pq.pop();
        if (d > dist[u]) continue;
        for (auto [v, wt] : adj[u]) {
            if (d + wt < dist[v]) {
                dist[v] = d + wt;
                parent[v] = u; // Track where we came from
                pq.push({dist[v], v});
            }
        }
    }
    if (dist[dest] == 1e9) return {-1};

    vector<int> path;
    int node = dest;
    while (parent[node] != node) {
        path.push_back(node);
        node = parent[node];
    }
    path.push_back(src);
    reverse(path.begin(), path.end());
    return path;
}
```

### 4.5 Classic Dijkstra Variations (G-36 to G-40)

| Lecture | Problem | Data Structure & State | Key Twist | Time Complexity |
| :---: | :--- | :--- | :--- | :--- |
| **G-36** | **Shortest Distance in Binary Maze** | Simple `queue<{dist, {r, c}}>` | Unit edge weights $\implies$ Queue replaces PQ (saves $\log$ factor); return immediately on reaching `dest`. | $O(N \times M)$ |
| **G-37** | **Path With Minimum Effort** | Min-Heap `{diff, {r, c}}` | `newEffort = max(abs(h[r][c] - h[nr][nc]), diff)`. Minimize `newEffort`; return when `dest` is popped from PQ. | $O(4NM \log(NM))$ |
| **G-38** | **Cheapest Flights Within K Stops** | Simple `queue<{stops, {node, cost}}>` | Prioritize by **`stops`** (not cost) because a slightly pricier path with fewer stops may reach the destination within `K`. Stop pushing when `stops > K`. | $O(E)$ |
| **G-39** | **Min Multiplications to Reach End** | Simple `queue<{steps, num}}>` | Nodes are integers `0..99999` (`mod = 100000`). Push `(num * arr[i]) % 100000` if `steps + 1 < dist[next]`. | $O(10^5 \times N)$ |
| **G-40** | **Number of Ways to Arrive at Dest** | Min-Heap `{dist, node}` + `ways[]` | If `d + wt < dist[v]`: update `dist[v]` and set `ways[v] = ways[u]`. If `d + wt == dist[v]`: `ways[v] = (ways[v] + ways[u]) % MOD`. | $O(E \log V)$ |

> **Why Priority Queue Fails on G-38 (`Cheapest Flights Within K Stops`):** Standard cost-sorted Dijkstra skips visiting a node again if `newCost > dist[v]`—even if the new path uses **fewer stops** and would stay within the `K` limit! Pushing into a plain queue ordered by `stops` (`stops <= K`) naturally explores all stop counts level by level:
> ```cpp
> while (!q.empty()) {
>     auto [stops, info] = q.front(); q.pop();
>     auto [u, cost] = info;
>     if (stops > K) continue;
>     for (auto [v, w] : adj[u]) {
>         if (cost + w < dist[v]) {
>             dist[v] = cost + w;
>             q.push({stops + 1, {v, dist[v]}});
>         }
>     }
> }
> ```

### 4.6 Bellman-Ford Algorithm (G-41)
* **Purpose:** Single-source shortest path supporting **negative weights** and **negative cycle detection** (works on directed graphs; for undirected, convert each edge into two directed edges).
* **Why $N - 1$ Iterations?** A shortest simple path in an $N$-node graph has at most $N - 1$ edges; relaxing all edges $N - 1$ times guarantees full propagation regardless of edge order.
* **Negative Cycle Check:** Perform an **$N$-th** relaxation pass; if any `dist[v]` still decreases, a **negative-weight cycle** exists.
* **Complexity:** TC $O(V \times E)$, SC $O(V)$.

```cpp
// G-41: Bellman-Ford — edges = {u, v, wt}
vector<int> bellmanFord(int V, vector<vector<int>> &edges, int src) {
    vector<int> dist(V, 1e8);
    dist[src] = 0;
    for (int i = 0; i < V - 1; i++) {
        for (auto &e : edges) {
            int u = e[0], v = e[1], wt = e[2];
            if (dist[u] != 1e8 && dist[u] + wt < dist[v])
                dist[v] = dist[u] + wt;
        }
    }
    // N-th relaxation to detect negative cycle
    for (auto &e : edges) {
        if (dist[e[0]] != 1e8 && dist[e[0]] + e[2] < dist[e[1]])
            return {-1}; // Negative cycle detected
    }
    return dist;
}
```

### 4.7 Floyd-Warshall Algorithm & Threshold City (G-42 & G-43)
* **Multi-Source (All-Pairs) Shortest Path:** Tries every node `via` ($k \in [0..N-1]$) as an intermediate bridge:
  $$\text{cost}[i][j] = \min\big(\text{cost}[i][j],\ \text{cost}[i][k] + \text{cost}[k][j]\big)$$
* **Negative Cycle Check:** After the triple loop, if `cost[i][i] < 0` for any $i$, a **negative cycle** exists.
* **Complexity:** TC $O(V^3)$, SC $O(V^2)$.
* **G-43 (City with Smallest Number of Neighbors at Threshold Distance):** Compute all-pairs shortest distances via Floyd-Warshall (or $V$ calls to Dijkstra). For each city `i`, count neighbors with `dist[i][j] <= threshold`, choosing the smallest count (tie-breaking by largest city index).

---

## 5. Minimum Spanning Tree (MST) & Disjoint Set Union (DSU) (G-44 to G-53)

### 5.1 Spanning Tree & MST Theory (G-44)
A **Spanning Tree** of a connected undirected weighted graph with $N$ nodes is a tree having **$N$ nodes and $N - 1$ edges** such that all nodes are mutually reachable. An **MST** is a spanning tree with the **minimum possible sum of edge weights**.

### 5.2 Prim's Algorithm (G-45)
Greedy algorithm using a Min-Heap storing `{wt, node}` (or `{wt, node, parent}` if printing MST edges) and a `vis[]` array.
* **Complexity:** TC $O(E \log E)$, SC $O(E + V)$.

```cpp
// G-45: Prim's Algorithm — Returns MST Sum
int primMST(int V, vector<pair<int, int>> adj[]) {
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
    vector<int> vis(V, 0);
    pq.push({0, 0}); // {wt, node}
    int sum = 0;

    while (!pq.empty()) {
        auto [wt, node] = pq.top(); pq.pop();
        if (vis[node]) continue;
        vis[node] = 1;
        sum += wt;
        for (auto [adjNode, edW] : adj[node]) {
            if (!vis[adjNode]) pq.push({edW, adjNode});
        }
    }
    return sum;
}
```

### 5.3 Disjoint Set Union (DSU) — Union by Rank, Union by Size & Path Compression (G-46)
Answers connectivity queries (*"Are nodes $u$ and $v$ in the same component?"*) in **dynamic graphs** in **$O(4\alpha) \approx O(1)$** amortized time.
* **Path Compression:** During `findUPar(node)`, re-point every visited node directly to its ultimate parent.
* **Why attach smaller rank/size under larger?** Keeps tree height minimal, preventing long skewed chains.

```mermaid
graph LR
    subgraph Before["Before Path Compression"]
        A["7"] --> B["6"] --> C["4"] --> D["1 (Ultimate Parent)"]
    end
    subgraph After["After findUPar(7)"]
        A2["7"] --> D2["1 (Ultimate Parent)"]
        B2["6"] --> D2
        C2["4"] --> D2
    end
```

```cpp
// G-46: Complete Reusable Disjoint Set Class (0-based or 1-based)
class DisjointSet {
public:
    vector<int> rank, parent, size;
    DisjointSet(int n) {
        rank.resize(n + 1, 0);
        parent.resize(n + 1);
        size.resize(n + 1, 1);
        for (int i = 0; i <= n; i++) parent[i] = i;
    }

    int findUPar(int node) {
        if (node == parent[node]) return node;
        return parent[node] = findUPar(parent[node]); // Path Compression
    }

    void unionByRank(int u, int v) {
        int pu = findUPar(u), pv = findUPar(v);
        if (pu == pv) return;
        if (rank[pu] < rank[pv])      parent[pu] = pv;
        else if (rank[pv] < rank[pu]) parent[pv] = pu;
        else { parent[pv] = pu; rank[pu]++; }
    }

    void unionBySize(int u, int v) {
        int pu = findUPar(u), pv = findUPar(v);
        if (pu == pv) return;
        if (size[pu] < size[pv]) {
            parent[pu] = pv;
            size[pv] += size[pu];
        } else {
            parent[pv] = pu;
            size[pu] += size[pv];
        }
    }
};
```

### 5.4 Kruskal's Algorithm (G-47)
1. Sort all edges in ascending order of weight: `O(E log E)`.
2. Iterate over edges `{wt, {u, v}}`: if `ds.findUPar(u) != ds.findUPar(v)`, add `wt` to `mstWt` and call `ds.unionBySize(u, v)`.
* **Complexity:** TC $O(E \log E + E \cdot 4\alpha)$, SC $O(V + E)$.

### 5.5 Classic DSU Problems (G-48 to G-53)

| Lecture | Problem | Core DSU Strategy |
| :---: | :--- | :--- |
| **G-48** | **Number of Provinces** | Union all edges `(u, v)`. Count nodes where `ds.parent[i] == i` (number of ultimate parents). |
| **G-49** | **Operations to Make Network Connected** | Count `cntExtras` whenever `findUPar(u) == findUPar(v)` (redundant edge). Count components `cntC`. Need `cntC - 1` edges $\implies$ return `(cntExtras >= cntC - 1) ? cntC - 1 : -1`. |
| **G-50** | **Accounts Merge** | Map `email -> accountIndex`. If email already in map, `ds.unionBySize(i, map[email])`. Group all emails under `ds.findUPar(idx)` and sort alphabetically. |
| **G-51** | **Number of Islands II (Online Queries)** | Flatten `(row, col)` $\to$ `nodeNo = row * m + col`. For each query, mark land, `cnt++`, and check 4 neighbors; for each land neighbor in a different component, union them and `cnt--`. |
| **G-52** | **Making a Large Island** | Connect all existing `1`s using `unionBySize`. For every `0` cell, insert `findUPar` of its 4 adjacent `1` cells into an `unordered_set` (prevents double-counting same component), sum `ds.size[p]` + `1`. Handle all-1s edge case! |
| **G-53** | **Most Stones Removed (Same Row/Col)** | Treat each row `r` (`0..maxRow`) and each shifted col `c + maxRow + 1` as DSU nodes. Union `(r, c + maxRow + 1)` for every stone and record active nodes in a map. **Answer = `Total Stones - Active Components`**. |

---

## 6. Strongly Connected Components, Bridges & Articulation Points (G-54 to G-56)

### 6.1 Strongly Connected Components — Kosaraju's Algorithm (G-54)
In a **directed graph**, a **Strongly Connected Component (SCC)** is a maximal subset of vertices where every pair $(u, v)$ is mutually reachable ($u \to v$ and $v \to u$).

```mermaid
flowchart LR
    S1["Step 1: DFS on Original Graph<br/>Sort nodes by Finishing Time (Push to Stack)"] --> S2["Step 2: Reverse All Edges<br/>(Transpose Graph Gᵀ)"]
    S2 --> S3["Step 3: Pop Stack & Run DFS on Gᵀ<br/>Each DFS call discovers exactly 1 SCC"]
```

* **Why Reverse Edges?** Reversing edges cuts inter-SCC bridges while keeping intra-SCC cycles intact, preventing DFS from spilling into adjacent SCCs.
* **Complexity:** TC $O(V + E)$, SC $O(V + E)$.

```cpp
// G-54: Kosaraju's Algorithm — Count SCCs
void dfs1(int node, vector<int> adj[], vector<int> &vis, stack<int> &st) {
    vis[node] = 1;
    for (int it : adj[node])
        if (!vis[it]) dfs1(it, adj, vis, st);
    st.push(node);
}

void dfs2(int node, vector<int> adjT[], vector<int> &vis) {
    vis[node] = 1;
    for (int it : adjT[node])
        if (!vis[it]) dfs2(it, adjT, vis);
}

int kosaraju(int V, vector<int> adj[]) {
    vector<int> vis(V, 0);
    stack<int> st;
    for (int i = 0; i < V; i++)
        if (!vis[i]) dfs1(i, adj, vis, st);

    vector<int> adjT[V];
    for (int i = 0; i < V; i++) {
        vis[i] = 0;
        for (int it : adj[i]) adjT[it].push_back(i); // Reverse edge
    }

    int scc = 0;
    while (!st.empty()) {
        int node = st.top(); st.pop();
        if (!vis[node]) {
            scc++;
            dfs2(node, adjT, vis);
        }
    }
    return scc;
}
```

### 6.2 Bridges in a Graph — Tarjan's Algorithm (G-55)
A **Bridge (Critical Connection)** is an edge whose removal increases the number of connected components.
* **`tin[u]`:** DFS discovery (insertion) time of node `u`.
* **`low[u]`:** Lowest `tin` reachable from `u` (via its DFS subtree or back-edges, **excluding the direct edge to `parent`**).
* **Bridge Condition:** Edge `(u, v)` is a bridge iff:
  $$\text{low}[v] > \text{tin}[u]$$
* **Complexity:** TC $O(V + 2E)$, SC $O(V + 2E)$.

```cpp
// G-55: Tarjan's Bridge-Finding Algorithm
int timer = 1;
void dfsBridge(int node, int parent, vector<int> adj[], vector<int> &vis,
               int tin[], int low[], vector<vector<int>> &bridges) {
    vis[node] = 1;
    tin[node] = low[node] = timer++;
    for (int it : adj[node]) {
        if (it == parent) continue;
        if (!vis[it]) {
            dfsBridge(it, node, adj, vis, tin, low, bridges);
            low[node] = min(low[node], low[it]);
            if (low[it] > tin[node]) {
                bridges.push_back({node, it}); // Bridge found!
            }
        } else {
            low[node] = min(low[node], low[it]);
        }
    }
}
```

### 6.3 Articulation Points in a Graph (G-56)
An **Articulation Point (Cut Vertex)** is a **node** whose removal breaks the graph into multiple components.

#### Subtle Differences: Bridges (G-55) vs. Articulation Points (G-56)

| Aspect | Bridges (G-55) | Articulation Points (G-56) |
| :--- | :--- | :--- |
| **Target** | Critical **Edge** `(u, v)` | Critical **Vertex** `u` |
| **Back-Edge Update** | `low[u] = min(low[u], low[it])` | `low[u] = min(low[u], tin[it])` (strictly `tin[it]`, because `it` could be removed!) |
| **Condition (Non-Root)** | `low[v] > tin[u]` | `low[v] >= tin[u] && parent != -1` |
| **Root Node Rule** | Same rule applies | Root (`parent == -1`) is an articulation point iff **DFS `child > 1`** |

```cpp
// G-56: Articulation Points — TC: O(V + 2E), SC: O(V)
int timerAP = 0;
void dfsAP(int node, int parent, vector<int> adj[], vector<int> &vis,
           int tin[], int low[], vector<int> &mark) {
    vis[node] = 1;
    tin[node] = low[node] = timerAP++;
    int child = 0;
    for (int it : adj[node]) {
        if (it == parent) continue;
        if (!vis[it]) {
            dfsAP(it, node, adj, vis, tin, low, mark);
            low[node] = min(low[node], low[it]);
            if (low[it] >= tin[node] && parent != -1) {
                mark[node] = 1; // Non-root Articulation Point
            }
            child++;
        } else {
            low[node] = min(low[node], tin[it]); // Use tin[it] for visited node
        }
    }
    if (child > 1 && parent == -1) {
        mark[node] = 1; // Root Articulation Point
    }
}
```

---

## 7. Production Patterns, Common Gotchas & Quick Revision Cheat Sheet

### 7.1 Common Mistakes & Production Gotchas
1. **Forgetting Disconnected Components:** Always loop `for (int i = 0; i < V; i++) if (!vis[i])` when running BFS, DFS, Topo Sort, or Bipartite checks (unless guaranteed a single connected component).
2. **Marking Visited Too Late in BFS:** Always set `vis[adjNode] = 1` **when pushing into the queue**, not when popping—otherwise the same node gets pushed by multiple neighbors, causing $O(V^2)$ TLE/MLE.
3. **C++ Variable-Length Arrays (`vector<int> adj[V]` / `int tin[]`):** Non-standard GCC extension that fails to compile on MSVC/strict ISO C++. Prefer `vector<vector<int>> adj(V)` and `vector<int> tin(V)`.
4. **Stale Heap Entries & Negative Edges in Dijkstra:** Always include `if (d > dist[u]) continue;` after `pq.top()`, and never use Dijkstra when edge weights can be negative (switch to **Bellman-Ford** or **DAG Topo Relax**).
5. **Global `timer` State Across Test Cases:** In Tarjan's Bridges/AP (`timer` / `timerAP`), pass `int &timer` by reference or reset it to `0` before each run so stale timestamps don't corrupt subsequent queries.
6. **0-Based vs. 1-Based Indexing in DSU:** `DisjointSet(n)` sizes arrays to `n + 1`, which safely supports both `0..n-1` and `1..n`—just make sure component-counting loops use the exact node range (`0..n-1` vs `1..n`).

### 7.2 Quick Revision Cheat Sheet

| Algorithm / Technique | Problem Solved | Time Complexity | Key Detail / Condition |
| :--- | :--- | :---: | :--- |
| **BFS / Multi-Source BFS** | Shortest unweighted path / Grid spread | $O(V + E)$ | Mark `vis[]` on push; unit edge weights only |
| **DFS (`vis` + `pathVis`)** | Directed cycle detection & Safe states | $O(V + E)$ | Unmark `pathVis[u] = 0` on backtrack |
| **Kahn's Algorithm (BFS)** | DAG Topological Sort & Cycle check | $O(V + E)$ | Cycle exists iff `topo.size() < V` |
| **DAG Shortest Path** | Single-source shortest path on DAG | $O(V + E)$ | Works with negative weights! |
| **Dijkstra (Min-Heap)** | Single-source shortest path ($w \ge 0$) | $O(E \log V)$ | Fails on negative weights/cycles |
| **Bellman-Ford** | Shortest path + negative cycle detection | $O(V \cdot E)$ | $V-1$ passes; $V$-th pass detects cycle |
| **Floyd-Warshall** | All-pairs shortest path | $O(V^3)$ | `dist[i][i] < 0` means negative cycle |
| **Prim's / Kruskal's** | Minimum Spanning Tree (MST) | $O(E \log V)$ / $O(E \log E)$ | Prim = Min-Heap; Kruskal = Sort + DSU |
| **Disjoint Set (DSU)** | Dynamic connectivity / Cycle detection | $O(\alpha(V)) \approx O(1)$ | Use Path Compression + Union by Size/Rank |
| **Kosaraju's Algorithm** | Strongly Connected Components (SCC) | $O(V + E)$ | DFS finish order $\to$ Transpose $G^T$ $\to$ DFS |
| **Tarjan's Bridges / AP** | Critical edges & cut vertices | $O(V + E)$ | Bridge: `low[v] > tin[u]`; AP: `low[v] >= tin[u]` |
```