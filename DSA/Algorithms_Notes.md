# Algorithms — Complete Detailed Study & Production Notes

> **Category:** `DSA`  
> **Source Reference:** Abdul Bari — Algorithms Lecture Notes (Complete 100-Page Extraction, enriched with runnable code, dry-run traces, production patterns, and cheat sheets)

---

## 0. Quick Overview (What & Why in Production)
* **What it is:** Algorithms are step-by-step recipes for solving computational problems efficiently; data structures organize data so those recipes run fast and use minimal memory.
* **Why it matters in production:** Choosing an $O(n\log n)$ algorithm over an $O(n^2)$ one turns a 3-hour batch job on 1 million records into a <1-second task. Understanding **when to use Greedy, DP, Graphs, Hashing, or B+ Trees** directly determines database query speed, API latency, memory footprint, and cloud cost.

---

## Table of Contents

1. [Foundations of Algorithms & Complexity Analysis](#1-foundations-of-algorithms--complexity-analysis)
2. [Asymptotic Notations & Case Analysis](#2-asymptotic-notations--case-analysis)
3. [Disjoint Sets (Union-Find)](#3-disjoint-sets-union-find)
4. [Divide and Conquer & Recurrence Relations](#4-divide-and-conquer--recurrence-relations)
5. [Heaps & Priority Queues](#5-heaps--priority-queues)
6. [Greedy Method](#6-greedy-method)
7. [Dynamic Programming](#7-dynamic-programming)
8. [Graph Traversals & Connectivity](#8-graph-traversals--connectivity)
9. [Backtracking](#9-backtracking)
10. [Branch and Bound](#10-branch-and-bound)
11. [NP-Hard & NP-Complete Theory](#11-np-hard--np-complete-theory)
12. [String Matching Algorithms](#12-string-matching-algorithms)
13. [Balanced Search Trees & Disk Indexing (AVL, B-Tree, B+ Tree)](#13-balanced-search-trees--disk-indexing-avl-b-tree-b-tree)
14. [Hashing, Tower of Hanoi & Array Memory Mapping](#14-hashing-tower-of-hanoi--array-memory-mapping)
15. [Essential Problem-Solving Patterns & Paradigm Selector](#15-essential-problem-solving-patterns--paradigm-selector)
16. [Production Best Practices & Common Gotchas](#16-production-best-practices--common-gotchas)
17. [Quick Revision Master Cheat Sheet](#17-quick-revision-master-cheat-sheet)

---

## 1. Foundations of Algorithms & Complexity Analysis

### 1.1 Algorithm vs. Program
An **Algorithm** is a step-by-step procedure for solving a computational problem (design phase). A **Program** is the concrete implementation of that algorithm (construction phase).

| Feature | Algorithm | Program |
| :--- | :--- | :--- |
| **Phase** | Design time | Implementation time |
| **Author** | Domain expert | Programmer |
| **Language** | Any human/pseudo language | Specific programming language |
| **Environment** | Hardware & OS independent | Hardware & OS dependent |
| **Evaluation** | **Priori Analysis** (Theoretical) | **Posteriori Testing** (Empirical) |

### 1.2 Priori Analysis vs. Posteriori Testing

```mermaid
flowchart LR
    P["Problem"] --> A["Algorithm (Design)"]
    A --> PA["Priori Analysis<br/>• Language & H/W Independent<br/>• Yields Time & Space Functions"]
    A --> PR["Program (Implementation)"]
    PR --> PT["Posteriori Testing<br/>• Language & H/W Dependent<br/>• Yields Watch Time & Bytes"]
```

### 1.3 Five Characteristics of an Algorithm
1. **Input:** Takes $0$ or more inputs.
2. **Output:** Produces at least $1$ output.
3. **Definiteness:** Every statement must be unambiguous with a single exact meaning.
4. **Finiteness:** Must terminate after a finite number of steps.
5. **Effectiveness:** Every statement must be basic, feasible, and necessary (no redundant/impossible operations).

### 1.4 Analysis Criteria & Frequency Count Method
Algorithms are analyzed primarily on **Time** and **Space** (and in specialized systems: network data transfer, power consumption, and CPU registers).

#### Example 1: `Swap(a, b)` — Constant Time & Space
```c
void Swap(int a, int b) {
    int temp = a; // 1 unit time
    a = b;        // 1 unit time
    b = temp;     // 1 unit time
}
```
* **Time function:** $f(n) = 3 \implies O(1)$
* **Space function:** Variables `a`, `b`, `temp` $\implies S(n) = 3 \implies O(1)$

#### Example 2: `Sum(A, n)` — Linear Time & Space
```c
int Sum(int A[], int n) {
    int s = 0;                 // 1 time
    for (int i = 0; i < n; i++) { // n + 1 times
        s = s + A[i];          // n times
    }
    return s;                  // 1 time
}
```
* **Time function:** $f(n) = 2n + 3 \implies O(n)$
* **Total Space vs. Auxiliary Space:**
  * **Total Space:** `A` ($n$) + `n` ($1$) + `s` ($1$) + `i` ($1$) $\implies S(n) = n + 3 \implies O(n)$.
  * **Auxiliary Space** *(extra memory created by the algorithm excluding input)*: Only `s` and `i` $\implies O(1)$. *(Interviews and production benchmarks usually mean **Auxiliary Space** when asking for space complexity.)*

#### Example 3: Common Loop Complexity Patterns

| Code Snippet | Derivation | Time Complexity |
| :--- | :--- | :--- |
| `for(i=0; i<n; i++)`<br>`  for(j=0; j<n; j++) stmt;` | $f(n) = 2n^2 + 2n + 1$ | $O(n^2)$ |
| `p = 0;`<br>`for(i=1; p<=n; i++) p = p + i;` | $p = \frac{k(k+1)}{2} > n \implies k^2 > n \implies k > \sqrt{n}$ | $O(\sqrt{n})$ |
| `for(i=1; i<n; i=i*2) stmt;` | $i = 1, 2, 4, \dots, 2^k \ge n \implies k = \lceil\log_2 n\rceil$ | $O(\log n)$ |
| `while (cond) { stmt; }` | Checks condition at least $1$ time even if initially false | Depends on loop variable update |
| `repeat { stmt; } until (cond);` | Body always executes at least $1$ time | Depends on loop variable update |

### 1.5 Classes of Functions & Growth Rate Hierarchy

$$1 < \log n < \sqrt{n} < n < n\log n < n^2 < n^3 < \dots < 2^n < 3^n < \dots < n^n$$

* $O(1)$: Constant
* $O(\log n)$: Logarithmic
* $O(n)$: Linear
* $O(n^2)$: Quadratic
* $O(n^3)$: Cubic
* $O(2^n), O(3^n), O(n^n)$: Exponential

---

## 2. Asymptotic Notations & Case Analysis

### 2.1 Asymptotic Notations ($O, \Omega, \Theta$)

| Notation | Name | Bound Type | Formal Definition | Example ($f(n) = 2n + 3$) |
| :--- | :--- | :--- | :--- | :--- |
| **$O$** | Big-Oh | Upper Bound | $f(n) = O(g(n))$ iff $\exists c > 0, n_0 \ge 1$ s.t. $f(n) \le c \cdot g(n), \forall n \ge n_0$ | $O(n), O(n^2)$ (Tightest: $O(n)$) |
| **$\Omega$** | Big-Omega | Lower Bound | $f(n) = \Omega(g(n))$ iff $\exists c > 0, n_0 \ge 1$ s.t. $f(n) \ge c \cdot g(n), \forall n \ge n_0$ | $\Omega(n), \Omega(\log n)$ (Tightest: $\Omega(n)$) |
| **$\Theta$** | Theta | Tight / Average Bound | $f(n) = \Theta(g(n))$ iff $\exists c_1, c_2 > 0, n_0$ s.t. $c_1 g(n) \le f(n) \le c_2 g(n), \forall n \ge n_0$ | $\Theta(n)$ |

> **Important Notes:**
> * Best-case and worst-case analysis are **independent** of asymptotic notations; any case can be expressed using $O$, $\Omega$, or $\Theta$.
> * For $f(n) = n!$: $1 \le n! \le n^n \implies \Omega(1)$ and $O(n^n)$ (no simple polynomial/exponential tight bound).
> * For $f(n) = \log(n!)$: $1 \le \log(n!) \le \log(n^n) = n\log n \implies \Omega(1)$ and $O(n\log n)$ (in fact $\Theta(n\log n)$ by Stirling's approximation).

### 2.2 Properties of Asymptotic Notations
1. **General (Constant Multiple):** If $f(n) = O(g(n))$, then $a \cdot f(n) = O(g(n))$ (holds for $\Omega, \Theta$).
2. **Reflexive:** $f(n) = O(f(n))$, $\Omega(f(n))$, $\Theta(f(n))$.
3. **Transitive:** If $f(n) = O(g(n))$ and $g(n) = O(h(n))$, then $f(n) = O(h(n))$ (holds for $\Omega, \Theta$).
4. **Symmetric:** $f(n) = \Theta(g(n)) \iff g(n) = \Theta(f(n))$ (only for $\Theta$).
5. **Transpose Symmetric:** $f(n) = O(g(n)) \iff g(n) = \Omega(f(n))$.
6. **Tight Bound Rule:** If $f(n) = O(g(n))$ and $f(n) = \Omega(g(n))$, then $f(n) = \Theta(g(n))$.
7. **Addition Rule:** If $f(n) = O(g(n))$ and $d(n) = O(e(n))$, then $f(n) + d(n) = O(\max(g(n), e(n)))$.
8. **Multiplication Rule:** If $f(n) = O(g(n))$ and $d(n) = O(e(n))$, then $f(n) \cdot d(n) = O(g(n) \cdot e(n))$.

### 2.3 Comparing Functions (Logarithm Tricks & Identities)
Key identities:
* $\log(ab) = \log a + \log b$
* $\log(a/b) = \log a - \log b$
* $\log(a^b) = b \log a$
* $a^{\log_c b} = b^{\log_c a}$
* $a^b = n \iff b = \log_a n$

Common comparisons:
* $(n + k)^m = \Theta(n^m)$
* $2^{n+1} = O(2^n)$ (True, since $2^{n+1} = 2 \cdot 2^n$)
* $2^{2n} = O(2^n)$ (**False**, since $2^{2n} = 4^n \gg 2^n$)
* $n^2 \log n > n(\log n)^{10}$ (Take $\log$ on both sides: $2\log n + \log\log n > \log n + 10\log\log n$)
* $\sqrt{\log n} = O(\log\log n)$ (**False** — let $t = \log n$: $\sqrt{t}$ grows strictly faster than $\log t$ because $\frac{1}{2}\log t > \log\log t$, so $\sqrt{\log n} = \Omega(\log\log n)$)
* Asymptotic comparison depends only on behavior for sufficiently large $n \ge n_0$.

### 2.4 Best, Worst, and Average Case Analysis

#### Linear Search
* **Best Case:** Key found at index 1 $\implies B(n) = 1 = \Theta(1)$.
* **Worst Case:** Key at last index (or absent) $\implies W(n) = n = \Theta(n)$.
* **Average Case:**
  $$A(n) = \frac{1 + 2 + 3 + \dots + n}{n} = \frac{n(n+1)/2}{n} = \frac{n+1}{2} = \Theta(n)$$

#### Binary Search Tree (BST)
* **Best Case:** Key is at the root $\implies B(n) = 1$.
* **Worst Case (Balanced BST):** Key at leaf $\implies W_{\min}(n) = \log n$.
* **Worst Case (Skewed BST):** Tree degenerates into a linked list $\implies W_{\max}(n) = n$.

---

## 3. Disjoint Sets (Union-Find)

Disjoint sets maintain a collection of non-overlapping sets ($S_1 \cap S_2 = \emptyset$) supporting two primary operations: **`Find(x)`** (determine which set $x$ belongs to) and **`Union(x, y)`** (merge the sets containing $x$ and $y$).

> **Mental Model:** Think of each set as a **team with one captain (the root)**. Every member points upward toward their captain. To check if two people are on the same team (`Find(u) == Find(v)`), check if they share the same captain. To merge two teams (`Union(u, v)`), make the smaller team's captain report to the larger team's captain.

### 3.1 Cycle Detection in Undirected Graphs
For each edge $(u, v)$:
1. Perform `Find(u)` and `Find(v)`.
2. If they belong to **different sets**, perform `Union(u, v)`.
3. If they belong to the **same set**, adding edge $(u, v)$ forms a **cycle** (used heavily in **Kruskal's MST Algorithm** and dynamic network connectivity).

**Quick Dry-Run (Edges: `(1,2), (3,4), (2,3), (1,4)`):**
* `(1,2)`: `Find(1)=1, Find(2)=2` (different) $\to$ `Union(1,2)` $\implies \{1,2\}, \{3\}, \{4\}$.
* `(3,4)`: `Find(3)=3, Find(4)=4` (different) $\to$ `Union(3,4)` $\implies \{1,2\}, \{3,4\}$.
* `(2,3)`: `Find(2)=1, Find(3)=3` (different) $\to$ `Union(2,3)` $\implies \{1,2,3,4\}$ (root `1` now has weight `-4`).
* `(1,4)`: `Find(1)=1, Find(4)=1` (**same root!**) $\implies$ **Cycle detected!**

### 3.2 Array Representation, Weighted Union & Collapsing Find
* **Indexing Note:** The textbook convention below uses **1-based node IDs (`1..n`)** so root markers are negative (`< 0`) and valid parent pointers are positive (`> 0`). *(If using 0-based IDs `0..n-1`, change the root loop condition to `parent[r] >= 0` so node `0` is not skipped!)*
* A **root node** stores a **negative value** whose magnitude equals the **weight (number of nodes)** in its tree (initialized to `-1`).
* **Weighted Union (Union by Size / Rank):** Always attach the tree with **fewer nodes** under the root of the tree with **more nodes** to guarantee tree height $\le \lfloor \log_2 n \rfloor$.
* **Collapsing Find (Path Compression):** When finding the root of a node, directly re-point all visited nodes along the path to the root.
* **Combined Complexity:** $m$ operations on $n$ elements run in **$O(m \cdot \alpha(n))$** amortized time, where $\alpha(n)$ is the **Inverse Ackermann function** ($\alpha(n) \le 4$ for every practical $n$ in the universe $\implies$ effectively **$O(1)$ per operation**).

```mermaid
graph TD
    subgraph Before["Before Collapsing Find(4)"]
        R1["1 (Parent: -8)"] --> N2["2"]
        R1 --> N3["3"]
        N3 --> N4["4"]
        R1 --> N5["5"]
        N5 --> N6["6"]
        R1 --> N7["7"]
        N7 --> N8["8"]
    end
    subgraph After["After Collapsing Find(4)"]
        R2["1 (Parent: -8)"] --> M2["2"]
        R2 --> M3["3"]
        R2 --> M4["4 (Directly linked to 1)"]
        R2 --> M5["5"]
    end
```

```c
// 0-based indexing: initialize parent[i] = -1 for i = 0..n-1
int CollapsingFind(int parent[], int i) {
    int r = i;
    while (parent[r] >= 0) r = parent[r]; // Find root (negative value)
    while (i != r) {                     // Path compression: point all nodes directly to root
        int next = parent[i];
        parent[i] = r;
        i = next;
    }
    return r;
}

void WeightedUnion(int parent[], int i, int j) {
    int rootI = CollapsingFind(parent, i);
    int rootJ = CollapsingFind(parent, j);
    if (rootI == rootJ) return; // Already connected (cycle if adding edge)

    int combinedSize = parent[rootI] + parent[rootJ];
    if (parent[rootI] > parent[rootJ]) { // rootJ has more nodes (more negative)
        parent[rootI] = rootJ;
        parent[rootJ] = combinedSize;
    } else {
        parent[rootJ] = rootI;
        parent[rootI] = combinedSize;
    }
}
```

---

## 4. Divide and Conquer & Recurrence Relations

### 4.1 Divide and Conquer Strategy
Break a large problem $P$ into smaller independent subproblems $P_1, P_2, \dots, P_k$, solve them recursively, and **combine** their sub-solutions into the final solution.

```mermaid
flowchart TD
    P["Problem P (size n)"] --> P1["Subproblem P1"]
    P --> P2["Subproblem P2"]
    P --> PK["Subproblem Pk"]
    P1 --> S1["Solution S1"]
    P2 --> S2["Solution S2"]
    PK --> SK["Solution Sk"]
    S1 --> C["Combine Solutions"]
    S2 --> C
    SK --> C
    C --> SOL["Final Solution"]
```

```c
Solution DAC(Problem P) {
    if (Small(P)) {
        return S(P);
    } else {
        // Divide P into P1, P2, ..., Pk
        return Combine(DAC(P1), DAC(P2), ..., DAC(Pk));
    }
}
```
**Classic D&C Algorithms:** Binary Search, Finding Min & Max, Merge Sort, Quick Sort, Strassen's Matrix Multiplication.

---

### 4.2 Recurrence Relations — Decreasing Functions

| Recurrence | Code Pattern | Tree / Substitution Derivation | Complexity |
| :--- | :--- | :--- | :--- |
| $T(n) = T(n-1) + 1$ | Single print + `Test(n-1)` | $T(n) = T(n-k) + k \xrightarrow{k=n} 1 + n$ | $O(n)$ |
| $T(n) = T(n-1) + n$ | `for(0..n)` + `Test(n-1)` | $1 + 2 + \dots + n = \frac{n(n+1)}{2}$ | $O(n^2)$ |
| $T(n) = T(n-1) + \log n$ | `for(i=1; i<n; i*=2)` + `Test(n-1)` | $\sum_{i=1}^{n} \log i = \log(n!)$ | $O(n\log n)$ |
| $T(n) = 2T(n-1) + 1$ | Print + two calls `Test(n-1)` | $1 + 2 + 4 + \dots + 2^n = 2^{n+1} - 1$ | $O(2^n)$ |

#### Master's Theorem for Decreasing Functions
For $T(n) = a T(n - b) + f(n)$ where $a > 0, b > 0,$ and $f(n) = O(n^k)$ ($k \ge 0$):
1. **If $a < 1$:** $T(n) = O(n^k) = O(f(n))$
2. **If $a = 1$:** $T(n) = O(n^{k+1}) = O(n \cdot f(n))$
3. **If $a > 1$:** $T(n) = O(n^k \cdot a^{n/b})$

*Examples:*
* $T(n) = 3T(n-1) + 1 \implies O(3^n)$
* $T(n) = 2T(n-1) + n \implies O(n \cdot 2^n)$
* $T(n) = T(n-2) + 1 \implies O(n)$

---

### 4.3 Recurrence Relations — Dividing & Root Functions

| Recurrence | Substitution / Tree Result | Complexity |
| :--- | :--- | :--- |
| $T(n) = T(n/2) + 1$ | $T(n/2^k) + k$, set $n/2^k = 1 \implies k = \log_2 n$ | $O(\log n)$ |
| $T(n) = T(n/2) + n$ | $n(1 + \frac{1}{2} + \frac{1}{4} + \dots) \le 2n$ | $O(n)$ |
| $T(n) = 2T(n/2) + n$ | $2^k T(n/2^k) + kn \implies n + n\log n$ | $O(n\log n)$ |
| $T(n) = T(\sqrt{n}) + 1$ | Let $n = 2^m \implies T(2^m) = T(2^{m/2}) + 1 \implies \log_2 m$ | $\Theta(\log\log n)$ |

```mermaid
graph TD
    Root["T(n) : work = n"] --> L1["T(n/2) : n/2"]
    Root --> R1["T(n/2) : n/2"]
    L1 --> L2["T(n/4) : n/4"]
    L1 --> L3["T(n/4) : n/4"]
    R1 --> R2["T(n/4) : n/4"]
    R1 --> R3["T(n/4) : n/4"]
    L2 -.->|"height = log₂n levels"| Base["Total = n × log₂n"]
```

#### Master's Theorem for Dividing Functions
For $T(n) = a T\left(\frac{n}{b}\right) + f(n)$ where $a \ge 1, b > 1,$ and $f(n) = \Theta(n^k \log^p n)$:

1. **Case 1 ($\log_b a > k$):**
   $$T(n) = \Theta\left(n^{\log_b a}\right)$$
2. **Case 2 ($\log_b a = k$):**
   * If $p > -1$: $T(n) = \Theta\left(n^k \log^{p+1} n\right)$
   * If $p = -1$: $T(n) = \Theta\left(n^k \log\log n\right)$
   * If $p < -1$: $T(n) = \Theta\left(n^k\right)$
3. **Case 3 ($\log_b a < k$):**
   * If $p \ge 0$: $T(n) = \Theta\left(n^k \log^p n\right)$
   * If $p < 0$: $T(n) = \Theta\left(n^k\right)$

**Worked Examples:**
* $T(n) = 2T(n/2) + 1 \implies \log_2 2 = 1 > 0 \implies \Theta(n)$ (Case 1)
* $T(n) = 4T(n/2) + n \implies \log_2 4 = 2 > 1 \implies \Theta(n^2)$ (Case 1)
* $T(n) = 8T(n/2) + n^2 \implies \log_2 8 = 3 > 2 \implies \Theta(n^3)$ (Case 1)
* $T(n) = 2T(n/2) + n \implies \log_2 2 = 1 = k, p=0 \implies \Theta(n\log n)$ (Case 2)
* $T(n) = 2T(n/2) + n/\log n \implies \log_2 2 = 1 = k, p=-1 \implies \Theta(n\log\log n)$ (Case 2)
* $T(n) = 4T(n/2) + (n\log n)^2 \implies \log_2 4 = 2 = k, p=2 \implies \Theta(n^2\log^3 n)$ (Case 2)
* $T(n) = 2T(n/2) + n^2/\log n \implies \log_2 2 = 1 < 2, p=-1 \implies \Theta(n^2)$ (Case 3)

---

### 4.4 Binary Search (Iterative & Recursive)
Requires a **sorted array** (or any **monotonic** boolean predicate `F, F, F, T, T, T`). Repeatedly halves the search space.
* **Recurrence:** $T(n) = T(n/2) + 1 \implies O(\log n)$
* **Best Case:** $O(1)$ | **Worst & Average Case:** $O(\log n)$ | **Auxiliary Space:** $O(1)$ iterative, $O(\log n)$ recursive.

> **Production Overflow Trap:** Never write `(l + h) / 2` in fixed-width integer languages (`C`/`C++`/`Java`)—if `l + h > INT_MAX`, it overflows to a negative index! Always write **`l + (h - l) / 2`**.

```c
// Production-safe 0-based Iterative Binary Search (returns -1 if not found)
int BinSearch(int A[], int n, int key) {
    int l = 0, h = n - 1;
    while (l <= h) {
        int mid = l + (h - l) / 2; // Prevents signed int overflow
        if (key == A[mid]) return mid;
        else if (key < A[mid]) h = mid - 1;
        else l = mid + 1;
    }
    return -1;
}

// Recursive Binary Search (0-based, handles empty range l > h safely)
int RBinSearch(int A[], int l, int h, int key) {
    if (l > h) return -1;
    int mid = l + (h - l) / 2;
    if (key == A[mid]) return mid;
    if (key < A[mid]) return RBinSearch(A, l, mid - 1, key);
    return RBinSearch(A, mid + 1, h, key);
}
```
* **Interview Superpower — "Binary Search on Answer":** Whenever a problem asks *"find the minimum/maximum feasible value X"* (e.g., minimum ship capacity, painter partition, Koko eating bananas) and feasibility is **monotonic** (if capacity `X` works, `X+1` also works), binary search over the answer range `[low..high]` in $O(\log(\text{range}) \cdot \text{check}())$.

---

### 4.5 Merge Sort
* **2-Way Merging:** Combines two sorted arrays of sizes $m$ and $n$ into a third sorted array in $\Theta(m + n)$ time.
* **Iterative 2-Way Merge Sort:** Merges subarrays of size $1 \to 2 \to 4 \dots$ across $\log_2 n$ passes $\implies O(n\log n)$.
* **Recursive Merge Sort:** Post-order D&C algorithm. Recurrence: $T(n) = 2T(n/2) + n \implies \Theta(n\log n)$ in **all** cases (best, average, worst).

```c
// Merges two sorted halves: A[l..mid] and A[mid+1..h]
void Merge(int A[], int l, int mid, int h) {
    int n1 = mid - l + 1, n2 = h - mid;
    int L[n1], R[n2];
    for (int i = 0; i < n1; i++) L[i] = A[l + i];
    for (int j = 0; j < n2; j++) R[j] = A[mid + 1 + j];

    int i = 0, j = 0, k = l;
    while (i < n1 && j < n2) {
        if (L[i] <= R[j]) A[k++] = L[i++]; // '<=' preserves stability!
        else              A[k++] = R[j++];
    }
    while (i < n1) A[k++] = L[i++];
    while (j < n2) A[k++] = R[j++];
}

void MergeSort(int A[], int l, int h) {
    if (l < h) {
        int mid = l + (h - l) / 2;
        MergeSort(A, l, mid);
        MergeSort(A, mid + 1, h);
        Merge(A, l, mid, h);
    }
}
```

| Pros of Merge Sort | Cons of Merge Sort |
| :--- | :--- |
| Guaranteed $\Theta(n\log n)$ even on adversarial inputs | **Extra space** $O(n)$ for arrays (not in-place) |
| Ideal for **Linked Lists** ($O(1)$ extra space by relinking pointers) | Slower than Insertion Sort for tiny $n$ ($n \le 15$) |
| Supports **External Sorting** (sorting TB files via K-way merge) | Recursion stack overhead $O(\log n)$ |
| **Stable** sort (`L[i] <= R[j]` preserves equal-key order) | Total auxiliary space: $O(n + \log n) = O(n)$ |

---

### 4.6 Quick Sort
Selects a **pivot** element and partitions the array so all elements $\le$ pivot sit on the left and all elements $>$ pivot sit on the right.

```c
// Hoare-style partition with safe bounds check (0-based A[l..h])
int Partition(int A[], int l, int h) {
    int pivot = A[l];
    int i = l, j = h + 1;
    while (1) {
        do { i++; } while (i <= h && A[i] <= pivot); // 'i <= h' avoids out-of-bounds read
        do { j--; } while (A[j] > pivot);
        if (i >= j) break;
        int tmp = A[i]; A[i] = A[j]; A[j] = tmp;
    }
    int tmp = A[l]; A[l] = A[j]; A[j] = tmp;
    return j; // Final sorted position of pivot
}

void QuickSort(int A[], int l, int h) {
    if (l < h) {
        int j = Partition(A, l, h);
        QuickSort(A, l, j - 1);
        QuickSort(A, j + 1, h);
    }
}
```
* **Best / Average Case:** Partition splits array near the middle $\implies T(n) = 2T(n/2) + n \implies O(n\log n)$ with **great CPU cache locality** and $O(\log n)$ in-place stack space (which is why QuickSort beats MergeSort in RAM for primitive arrays!).
* **Worst Case:** Already sorted (or all-equal elements) with naive first-element pivot $\implies T(n) = T(n-1) + n \implies O(n^2)$ and $O(n)$ stack overflow risk.
* **Production Fixes:**
  1. **Randomized / Median-of-Three Pivot** avoids sorted-input worst case.
  2. **3-Way Partition (Dutch National Flag)** splits `< pivot`, `== pivot`, `> pivot` so duplicate-heavy arrays run in $O(n)$.
  3. **Introsort** (C++ `std::sort`): Starts with QuickSort, switches to HeapSort if recursion depth exceeds $2\log_2 n$, and uses InsertionSort for subarrays $< 16$.

---

### 4.7 Strassen's Matrix Multiplication
Multiplying two $n \times n$ matrices directly takes $O(n^3)$ via 3 nested loops: $C_{ij} = \sum_{k=1}^{n} A_{ik} B_{kj}$.
* **Naive Divide & Conquer:** Splits each matrix into four $\frac{n}{2} \times \frac{n}{2}$ submatrices and performs **8 recursive multiplications** + 4 additions:
  $$T(n) = 8T\left(\frac{n}{2}\right) + n^2 \implies \Theta(n^{\log_2 8}) = \Theta(n^3)$$
* **Strassen's Optimization:** Uses **7 products** ($P_1 \dots P_7$) plus 18 additions/subtractions (since matrix addition is $O(n^2)$ while multiplication is $O(n^3)$):
  $$\begin{aligned}
  P_1 &= A_{11}(B_{12} - B_{22}) & P_2 &= (A_{11} + A_{12})B_{22} & P_3 &= (A_{21} + A_{22})B_{11} \\
  P_4 &= A_{22}(B_{21} - B_{11}) & P_5 &= (A_{11} + A_{22})(B_{11} + B_{22}) & P_6 &= (A_{12} - A_{22})(B_{21} + B_{22}) \\
  P_7 &= (A_{11} - A_{21})(B_{11} + B_{12})
  \end{aligned}$$
  $$C_{11} = P_5 + P_4 - P_2 + P_6, \quad C_{12} = P_1 + P_2, \quad C_{21} = P_3 + P_4, \quad C_{22} = P_5 + P_1 - P_3 - P_7$$
  $$T(n) = 7T\left(\frac{n}{2}\right) + n^2 \implies \Theta(n^{\log_2 7}) \approx \Theta(n^{2.81})$$
* **Why rarely used for small $n$:** High constant factor (18 extra matrix add/sub operations), temporary heap allocations, poorer cache locality, and slight floating-point cancellation error. Hybrid BLAS kernels only switch to Strassen for huge matrices ($n \gtrsim 1000+$).

---

## 5. Heaps & Priority Queues

### 5.1 Array Representation of a Binary Tree (1-Based Indexing)
For a node at index $i$:
* **Left Child:** $2i$
* **Right Child:** $2i + 1$
* **Parent:** $\lfloor i / 2 \rfloor$

* **Full Binary Tree (height $h$):** Contains maximum $2^{h+1} - 1$ nodes; no gaps in array representation.
* **Complete Binary Tree:** All levels are completely filled except possibly the last, which is filled strictly from **left to right** (no gaps in the array up to index $n$).

### 5.2 Max Heap & Min Heap
A **Heap** is a **Complete Binary Tree** satisfying the heap-order property:
* **Max Heap:** Every node $\ge$ its descendants (root is maximum).
* **Min Heap:** Every node $\le$ its descendants (root is minimum).

```mermaid
graph TD
    N1["60 (idx 1)"] --> N2["50 (idx 2)"]
    N1 --> N3["20 (idx 3)"]
    N2 --> N4["30 (idx 4)"]
    N2 --> N5["10 (idx 5)"]
    N3 --> N6["8 (idx 6)"]
    N3 --> N7["16 (idx 7)"]
    N4 --> N8["15 (idx 8)"]
```

### 5.3 Operations, Heap Sort & Heapify
* **Insert ($O(\log n)$):** Place new element at the end of the array, then **bubble up** (`siftUp` toward root while child > parent).
* **Delete Root ($O(\log n)$):** Save root, move the last element to root, shrink size `n--`, then **sift down** (`heapify` downward by swapping with the larger child in Max Heap).
* **Heap Sort ($O(n\log n)$ time, $O(1)$ auxiliary space, NOT stable):**
  1. Build a Max Heap via bottom-up `Heapify`: $O(n)$.
  2. Repeatedly swap root (`A[0]`) with the last element (`A[i]`), shrink heap size, and `siftDown(0)`: $O(n\log n)$.
* **Why Bottom-Up Heapify is $O(n)$ (and NOT $O(n\log n)$):**
  * Leaves ($\ge 50\%$ of all nodes!) are already valid heaps and do **0 swaps**.
  * Start from the last non-leaf node ($\lfloor n/2 \rfloor - 1$ in 0-based, $\lfloor n/2 \rfloor$ in 1-based) down to root.
  * Nodes at height $h \approx \frac{n}{2^{h+1}}$; max work per node $= h$:
    $$T(n) = \sum_{h=0}^{\log n} \frac{n}{2^{h+1}} \cdot h \le n \sum_{h=0}^{\infty} \frac{h}{2^{h+1}} = \mathbf{O(n)}$$

```c
// 0-based Max-Heap: left = 2*i + 1, right = 2*i + 2, parent = (i - 1) / 2
void HeapifyDown(int A[], int n, int i) {
    while (1) {
        int largest = i, l = 2 * i + 1, r = 2 * i + 2;
        if (l < n && A[l] > A[largest]) largest = l;
        if (r < n && A[r] > A[largest]) largest = r;
        if (largest == i) break;
        int tmp = A[i]; A[i] = A[largest]; A[largest] = tmp;
        i = largest;
    }
}

void HeapSort(int A[], int n) {
    for (int i = n / 2 - 1; i >= 0; i--) HeapifyDown(A, n, i); // Build Max Heap: O(n)
    for (int i = n - 1; i > 0; i--) {
        int tmp = A[0]; A[0] = A[i]; A[i] = tmp;                 // Move max to end
        HeapifyDown(A, i, 0);                                    // Restore heap: O(log n)
    }
}
```

* **Priority Queue Uses in Production & Interviews:**
  * Smaller number = higher priority $\implies$ **Min Heap**; Larger number = higher priority $\implies$ **Max Heap**.
  * **Top-$K$ Largest Elements** in a stream of $N$: Maintain a **Min Heap of size $K$** ($O(N\log K)$ time, $O(K)$ space).
  * **Running Median:** Pair a **Max Heap** (lower half) + **Min Heap** (upper half) for $O(\log n)$ insert and $O(1)$ median lookup.
  * **OS / Task Schedulers, Event Timers, Dijkstra's Algorithm, K-Way Merge.**

---

## 6. Greedy Method

Used to solve **Optimization Problems** (maximize profit or minimize cost) by making the **locally optimal choice** at each step and never backtracking.
* **Feasible Solution:** Satisfies all problem constraints.
* **Optimal Solution:** A feasible solution that achieves the best (min/max) objective value.
* **When Greedy Fails (Crucial Check!):** Greedy works *only* when the problem has the **Greedy Choice Property**. For example, Coin Change with coins `{1, 3, 4}` for target `6`: Greedy picks `4 + 1 + 1` (3 coins), whereas optimal DP picks `3 + 3` (2 coins)!

```c
Solution Greedy(a[], int n) {
    Solution sol = empty;
    for (int i = 1; i <= n; i++) {
        Item x = Select(a);
        if (Feasible(sol, x)) {
            sol = Union(sol, x);
        }
    }
    return sol;
}
```

### 6.1 Fractional Knapsack Problem
Given $n$ objects with profits $p_i$, weights $w_i$, and knapsack capacity $m$ (**items can be split**):
* **Why Profit-only or Weight-only fails:** Taking the heaviest-profit item might exhaust capacity too early; taking the lightest item might yield low profit.
* **Greedy Criterion:** Sort objects in descending order of **profit-per-unit-weight ($p_i / w_i$)** — maximize value per kg!
* **Dry-Run Example ($m = 15$):**
  * Items `(p, w)`: $A(10, 2) \to 5.0$, $B(5, 3) \to 1.67$, $C(15, 5) \to 3.0$, $D(7, 7) \to 1.0$, $E(6, 1) \to 6.0$, $F(18, 4) \to 4.5$, $G(3, 1) \to 3.0$.
  * Sorted by $p/w$: `E(6.0, w=1) → A(5.0, w=2) → F(4.5, w=4) → C(3.0, w=5) → G(3.0, w=1) → B(1.67, w=3)`.
  * Fill capacity $15$: take full `E(1) + A(2) + F(4) + C(5) + G(1)` = weight $13$, profit $= 6+10+18+15+3 = 52$. Remaining capacity $= 2 \implies$ take $\frac{2}{3}$ of `B`: profit $= \frac{2}{3} \times 5 = 3.33$. Total $= \mathbf{55.33}$.
* **Time Complexity:** $O(n\log n)$ (dominated by sorting). *(Note: **0/1 Knapsack** cannot be split, so Greedy fails there and requires DP!)*

### 6.2 Job Sequencing with Deadlines
Each job $J_i$ has profit $p_i$, deadline $d_i$, and takes **1 unit** of time.
* **Strategy:** Sort jobs in descending order of profit. Assign each job to the **latest available time slot** $\le \min(d_i, \text{maxDeadline})$ so earlier slots stay free for tighter-deadline jobs!
* **Dry-Run Example:** Jobs: `J1(p=35, d=3)`, `J2(p=30, d=4)`, `J3(p=25, d=4)`, `J4(p=20, d=2)`, `J5(p=15, d=3)`, `J6(p=12, d=1)`, `J7(p=5, d=2)`. Max deadline = 4 (`slots[1..4]`).
  * `J1(35, d=3)` $\to$ slot `3`
  * `J2(30, d=4)` $\to$ slot `4`
  * `J3(25, d=4)` $\to$ slot `4` full, takes slot `2`
  * `J4(20, d=2)` $\to$ slots `2` full, takes slot `1`
  * All slots `[J4, J3, J1, J2]` filled $\implies$ Max Profit $= 20 + 25 + 35 + 30 = \mathbf{110}$.
* **Time Complexity:** $O(n^2)$ naive slot scan (or $O(n\log n)$ using Disjoint Sets to jump directly to the nearest free slot).

### 6.3 Optimal Merge Pattern
Merge $n$ sorted files/lists with minimum total record movements.
* **Strategy:** Always pick the **two smallest lists** (using a Min Heap), merge them, and reinsert the combined size.
* **Example:** Lists `[20, 30, 10, 5, 30]`
  * $5 + 10 = 15$
  * $15 + 20 = 35$
  * $30 + 30 = 60$
  * $35 + 60 = 95$
  * **Total cost:** $15 + 35 + 60 + 95 = 205$.

### 6.4 Huffman Coding
Generates optimal **variable-length prefix codes** for lossless data compression using the Optimal Merge Pattern.
* **Why Prefix-Free Matters:** No codeword is a prefix of any other codeword (because all characters sit strictly at **leaf nodes**!). This means a receiver can decode a continuous bit stream like `0001011` unambiguously from left to right with **zero delimiters**.
* **Example Message:** `BCCABBDDAECCBBAEDDCC` (Length = 20 chars)
  * **Standard ASCII (8-bit):** $20 \times 8 = 160\text{ bits}$.
  * **Fixed-length (3-bit for 5 chars):** Message $= 60\text{ bits}$ + Table $(5\times 8 + 5\times 3 = 55\text{ bits}) = 115\text{ bits}$.
  * **Huffman Coding:** Frequencies: `E:2, A:3, D:4, B:5, C:6`. Assign `0` to left edges, `1` to right edges:

```mermaid
graph TD
    R["20"] -->|"0"| N9["9"]
    R -->|"1"| N11["11"]
    N9 -->|"0"| N5["5"]
    N9 -->|"1"| D["D (4) : 01"]
    N5 -->|"0"| E["E (2) : 000"]
    N5 -->|"1"| A["A (3) : 001"]
    N11 -->|"0"| B["B (5) : 10"]
    N11 -->|"1"| C["C (6) : 11"]
```

* **Huffman Bits:** Message $= 3(2) + 3(3) + 2(4) + 2(5) + 2(6) = 45\text{ bits}$ + Table $(5\times 8 + 12 = 52\text{ bits}) = \mathbf{97\text{ bits}}$.

### 6.5 Minimum Cost Spanning Tree (MST): Prim's & Kruskal's
For connected undirected graph $G = (V, E)$, a spanning tree $S = (V, E')$ connects all vertices with $|E'| = |V| - 1$ edges and **no cycles**.
* Number of spanning trees (small graphs): $\binom{\vert{}E\vert{}}{\vert{}V\vert{}-1} - (\text{number of cycle combinations})$.

| Algorithm | Strategy | Handles Disconnected Graphs? | Best For | Time Complexity |
| :--- | :--- | :--- | :--- | :--- |
| **Prim's** | Grow **one connected tree**: start from any vertex and repeatedly pick the cheapest edge connecting a visited vertex to an unvisited vertex (via Min-Heap). | No (needs connected graph) | **Dense graphs** ($|E| \approx |V|^2$) | $O(\vert{}V\vert{}^2)$ or $O(\vert{}E\vert{}\log\vert{}V\vert{})$ with Min-Heap |
| **Kruskal's** | Sort **all edges** by weight; pick the cheapest edge that does **not form a cycle** (`Find(u) != Find(v)` using Disjoint Sets). | Yes (produces spanning forest) | **Sparse graphs** ($|E| \approx |V|$) | $O(|E|\log|E|)$ |

### 6.6 Dijkstra's Algorithm (Single-Source Shortest Path)
Finds shortest paths from a source vertex to all other vertices in weighted directed/undirected graphs with **non-negative** edge weights.

**Relaxation Step:**
```c
if (d[u] + cost[u][v] < d[v]) {
    d[v] = d[u] + cost[u][v];
}
```
1. Initialize `d[source] = 0`, all other `d[v] = ∞`, push `(0, source)` into a **Min-Heap**.
2. Pop `(dist, u)` with minimum `dist` (skip if `dist > d[u]` — stale heap entry!).
3. For each neighbor `v` with weight `w`, if `d[u] + w < d[v]`, update `d[v]` and push `(d[v], v)`.
* **Time Complexity:** $O(\vert{}V\vert{}^2)$ (adjacency matrix) or $O((\vert{}V\vert{} + \vert{}E\vert{})\log\vert{}V\vert{})$ (Min-Heap).
* **Why Dijkstra Fails on Negative Weights (Counterexample):**
  Suppose edges are `A→B (weight 5)`, `A→C (weight 2)`, and `B→C (weight -10)`. Dijkstra pops `C` first (`d[C] = 2`) and marks `C` **finalized**. Later it explores `B` (`d[B] = 5`) and misses that `A→B→C` gives `5 + (-10) = -5`! Use **Bellman-Ford** instead.

#### Shortest Path Algorithm Selector
| Graph Type | Best Algorithm | Time Complexity |
| :--- | :--- | :--- |
| **Unweighted graph** | **BFS** | $O(\vert{}V\vert{} + \vert{}E\vert{})$ |
| **0 / 1 edge weights** | **0-1 BFS (Deque)** | $O(\vert{}V\vert{} + \vert{}E\vert{})$ |
| **Non-negative weights (Single Source)** | **Dijkstra + Min-Heap** | $O((\vert{}V\vert{} + \vert{}E\vert{})\log\vert{}V\vert{})$ |
| **DAG (even with negative weights!)** | **Topological Sort + Relax** | $O(\vert{}V\vert{} + \vert{}E\vert{})$ |
| **Negative weights / Cycle detection** | **Bellman-Ford** | $O(\vert{}V\vert{} \cdot \vert{}E\vert{})$ |
| **All-Pairs Shortest Paths** | **Floyd-Warshall** | $O(\vert{}V\vert{}^3)$ |

---

## 7. Dynamic Programming

Solves optimization or counting problems by breaking them into **overlapping subproblems**, solving each once, and storing results. Follows the **Principle of Optimality** (an optimal sequence of decisions has the property that every sub-sequence of decisions is also optimal).

> **2 Mandatory Requirements for DP:**
> 1. **Overlapping Subproblems:** The same subproblem is solved repeatedly (e.g., `fib(3)` is recomputed multiple times in naive recursion). *(Merge Sort has non-overlapping subproblems $\implies$ Divide & Conquer, not DP.)*
> 2. **Optimal Substructure:** The optimal answer for size $n$ can be built directly from optimal answers to smaller subproblems.
>
> **4-Step Recipe to Crack Any DP Problem:**
> 1. **Define State:** What does `dp[i]` or `dp[i][j]` mean in plain English?
> 2. **Write Transition:** How does `dp[state]` depend on smaller states (choices you can make)?
> 3. **Set Base Cases:** What are the trivial smallest inputs (`i == 0`, `w == 0`)?
> 4. **Optimize Order & Space:** Compute smaller states before larger ones; drop unused dimensions when only the previous row/2 values are needed.

### 7.1 Memoization vs. Tabulation (Fibonacci Example)
| Approach | Direction | Style | Pros / Cons |
| :--- | :--- | :--- | :--- |
| **Memoization (Top-Down)** | Big $\to$ Small (`n` down to `0`) | Recursion + cache (`-1`) | Only computes reachable states; risks call-stack overflow on deep $n$ |
| **Tabulation (Bottom-Up)** | Small $\to$ Big (`0` up to `n`) | Iterative loops + DP table | Zero recursion overhead; easy to space-optimize (`O(n) → O(1)`) |

```c
// Bottom-Up Tabulation: O(n) time, O(n) space
int fib(int n) {
    if (n <= 1) return n;
    int F[n + 1];
    F[0] = 0; F[1] = 1;
    for (int i = 2; i <= n; i++)
        F[i] = F[i - 1] + F[i - 2];
    return F[n];
}

// Space-Optimized DP: O(n) time, O(1) space (only last 2 states matter!)
int fibOpt(int n) {
    if (n <= 1) return n;
    int prev2 = 0, prev1 = 1;
    for (int i = 2; i <= n; i++) {
        int cur = prev1 + prev2;
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}
```

### 7.2 Multistage Graph
A directed weighted graph partitioned into $k$ disjoint stages $V_1, V_2, \dots, V_k$, with edges only from stage $i$ to $i+1$. Find minimum-cost path from source $s \in V_1$ to sink $t \in V_k$.

**Backward Recurrence Formula:**
$$\text{Cost}(i, j) = \min_{\substack{(j, l) \in E \\ l \in V_{i+1}}} \Big\{ c(j, l) + \text{Cost}(i + 1, l) \Big\}$$

```c
// Multistage Graph DP — Time Complexity: O(n^2)
int stages = 4, n = 8;
int cost[9], d[9], path[5];
// c[9][9] is adjacency cost matrix (0 = no edge)
cost[n] = 0;
for (int i = n - 1; i >= 1; i--) {
    int minVal = 32767;
    for (int k = i + 1; k <= n; k++) {
        if (c[i][k] != 0 && c[i][k] + cost[k] < minVal) {
            minVal = c[i][k] + cost[k];
            d[i] = k;
        }
    }
    cost[i] = minVal;
}
path[1] = 1; path[stages] = n;
for (int i = 2; i < stages; i++)
    path[i] = d[path[i - 1]];
```

### 7.3 All-Pairs Shortest Path (Floyd-Warshall)
Computes shortest distances between every pair $(i, j)$ by iteratively allowing intermediate vertices $k \in \{1 \dots n\}$.
$$A^k[i, j] = \min\Big(A^{k-1}[i, j],\ A^{k-1}[i, k] + A^{k-1}[k, j]\Big)$$

```c
// Time Complexity: O(n^3)
for (int k = 1; k <= n; k++) {
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            A[i][j] = min(A[i][j], A[i][k] + A[k][j]);
        }
    }
}
```

### 7.4 Matrix Chain Multiplication (MCM)
Given matrices $A_1, A_2, \dots, A_n$ with dimensions $d_0 \times d_1, d_1 \times d_2, \dots, d_{n-1} \times d_n$, find the parenthesization that minimizes scalar multiplications.
* **Number of ways to parenthesize $n$ matrices (Catalan Number):**
  $$T(n) = \frac{\binom{2(n-1)}{n-1}}{n}$$
* **DP Recurrence:**
  $$m[i, j] = \min_{i \le k < j} \Big\{ m[i, k] + m[k+1, j] + d_{i-1} \cdot d_k \cdot d_j \Big\}$$

```cpp
// Matrix Chain Multiplication — Time: O(n^3), Space: O(n^2)
int n = 5; // 4 matrices: 5x4, 4x6, 6x2, 2x7
int P[] = {5, 4, 6, 2, 7};
int m[5][5] = {0}, s[5][5] = {0};

for (int d = 1; d < n - 1; d++) {
    for (int i = 1; i < n - d; i++) {
        int j = i + d;
        int minVal = 32767;
        for (int k = i; k <= j - 1; k++) {
            int q = m[i][k] + m[k + 1][j] + P[i - 1] * P[k] * P[j];
            if (q < minVal) {
                minVal = q;
                s[i][j] = k;
            }
        }
        m[i][j] = minVal;
    }
}
// Minimum multiplications = m[1][4] = 158; Optimal order = (A1 (A2 A3)) A4
```

### 7.5 Bellman-Ford Algorithm (Single-Source Shortest Path)
Works with **negative edge weights** and detects **negative-weight cycles**.
* **Why $\vert{}V\vert{} - 1$ Passes?** Any shortest simple path between two vertices has **at most $\vert{}V\vert{} - 1$ edges**. Each pass relaxes at least one more edge along every shortest path.
* **Negative Cycle Check:** Run 1 extra ($\vert{}V\vert{}$-th) pass over all edges. If any distance still decreases, a **negative-weight cycle** is reachable (no finite shortest path exists).
* **Time Complexity:** $O(\vert{}V\vert{} \cdot \vert{}E\vert{})$. For a complete graph ($\vert{}E\vert{} = \frac{n(n-1)}{2}$), worst-case is $O(n^3)$.

```cpp
struct Edge { int u, v, w; };

// Returns false if a reachable negative-weight cycle exists
bool bellmanFord(int V, int src, const vector<Edge>& edges, vector<int>& dist) {
    const int INF = 1e9;
    dist.assign(V, INF);
    dist[src] = 0;

    for (int i = 1; i <= V - 1; i++) {
        bool changed = false;
        for (const auto& e : edges) {
            if (dist[e.u] < INF && dist[e.u] + e.w < dist[e.v]) {
                dist[e.v] = dist[e.u] + e.w;
                changed = true;
            }
        }
        if (!changed) break; // Early exit if converged
    }

    for (const auto& e : edges) {
        if (dist[e.u] < INF && dist[e.u] + e.w < dist[e.v])
            return false; // Negative cycle detected!
    }
    return true;
}
```

### 7.6 0/1 Knapsack Problem
Maximize $\sum p_i x_i$ subject to $\sum w_i x_i \le m$ where $x_i \in \{0, 1\}$. (Brute force takes $O(2^n)$).
* **DP Recurrence:**
  $$V[i, w] = \max\Big(V[i-1, w],\ V[i-1, w - wt[i]] + p[i]\Big)$$

```cpp
// 0/1 Knapsack — Time: O(n * m), Space: O(n * m)
int P[] = {0, 1, 2, 5, 6}, wt[] = {0, 2, 3, 4, 5};
int m = 8, n = 4;
int K[5][9];

for (int i = 0; i <= n; i++) {
    for (int w = 0; w <= m; w++) {
        if (i == 0 || w == 0)
            K[i][w] = 0;
        else if (wt[i] <= w)
            K[i][w] = max(P[i] + K[i - 1][w - wt[i]], K[i - 1][w]);
        else
            K[i][w] = K[i - 1][w];
    }
}
// Optimal profit K[4][8] = 8
// Backtrack selected items: walk i = n..1; if K[i][w] != K[i-1][w], item i was picked (w -= wt[i])
```
* **1D Space-Optimized 0/1 Knapsack ($O(m)$ Space):**
  ```cpp
  vector<int> dp(m + 1, 0);
  for (int i = 1; i <= n; i++) {
      for (int w = m; w >= wt[i]; w--) { // BACKWARDS! Guarantees each item used at most once
          dp[w] = max(dp[w], P[i] + dp[w - wt[i]]);
      }
  }
  ```
  > **Key Interview Distinction:** Loop `w` **backwards** (`m → wt[i]`) for **0/1 Knapsack** (1 copy per item); loop `w` **forwards** (`wt[i] → m`) for **Unbounded Knapsack / Coin Change** (unlimited copies per item)! *(See [Dynamic_Programming_Notes.md](./Dynamic_Programming_Notes.md) for all 6 + 5 variations.)*
* **Set Method (Merging & Purging / Dominance Rule):** Maintain sets $S^i$ of `(profit, weight)` pairs. Generate $S_1^i$ by adding `(p_i, w_i)` to every pair in $S^{i-1}$, merge with $S^{i-1}$, and **purge** any dominated pair $(p_a, w_a)$ if another pair $(p_b, w_b)$ has $p_b \ge p_a$ and $w_b \le w_a$ (or if $w > m$).

### 7.7 Optimal Binary Search Tree (OBST)
Given sorted keys $K_1 < K_2 < \dots < K_n$ with successful search probabilities $p_i$ and unsuccessful search probabilities $q_i$, construct a BST that minimizes expected search cost:
$$\text{Cost}[0, n] = \sum_{i=1}^{n} p_i \cdot \text{level}(K_i) + \sum_{i=0}^{n} q_i \cdot (\text{level}(E_i) - 1)$$
* **Number of possible BSTs for $n$ keys:** $\frac{\binom{2n}{n}}{n+1}$.
* **Intuition:** When key $K_k$ becomes the root of keys $(i..j]$, its left and right subtrees are pushed **1 level deeper**—adding 1 extra comparison for every probability inside $(i..j]$, which is exactly $+w[i, j]$!
* **DP Formulas:**
  $$w[i, j] = w[i, j-1] + p_j + q_j$$
  $$c[i, j] = \min_{i < k \le j} \Big\{ c[i, k-1] + c[k, j] \Big\} + w[i, j]$$
* Store the minimizing $k$ in a root table `r[i][j]` to reconstruct the optimal tree. **Complexity:** $O(n^3)$ (reducible to $O(n^2)$ via Knuth's optimization).

### 7.8 Traveling Salesman Problem (TSP — Bitmask DP)
Find the minimum-cost Hamiltonian tour starting and ending at vertex 1.
* **Plain-English State:** $g(i, S)$ = minimum cost to start at city $i$, visit every city in unvisited set $S$ exactly once, and return to city $1$ (in code, $S$ is stored as an integer bitmask `dp[mask][i]`).
$$g(i, S) = \min_{k \in S} \Big\{ c_{ik} + g(k, S - \{k\}) \Big\}, \quad g(i, \emptyset) = c_{i1}$$
* Solve **bottom-up** by increasing subset size $\vert{}S\vert{} = 0, 1, 2, \dots, n-1$.
* **Worked Example (4 cities):** $g(1, \{2, 3, 4\}) = 35$.
* **Time Complexity:** $O(n^2 \cdot 2^n)$ | **Space Complexity:** $O(n \cdot 2^n)$ (feasible up to $n \approx 20$).

### 7.9 Reliability Design
A system consists of $n$ stages connected in series; stage $i$ uses $m_i \ge 1$ identical devices in **parallel** (each with cost $c_i$ and reliability $r_i$), subject to total budget $C$.
* **Stage $i$ reliability:** $\phi_i(m_i) = 1 - (1 - r_i)^{m_i}$.
* **Upper bound on copies of device $i$:**
  $$u_i = \left\lfloor \frac{C - \sum_{j=1}^{n} c_j}{c_i} \right\rfloor + 1$$
* **DP Set Method:** Start with $S^0 = \{(1, 0)\}$. For each stage, generate `(Reliability, Cost)` pairs for $m_i = 1 \dots u_i$, prune pairs exceeding budget or dominated (lower reliability at higher/equal cost).
* **Worked Example ($C = 105$):** $D_1(c=30, r=0.9)$, $D_2(c=15, r=0.8)$, $D_3(c=20, r=0.5) \implies$ Optimal $(R=0.648, \text{Cost}=100)$ with $m_1 = 1, m_2 = 2, m_3 = 2$.

### 7.10 Longest Common Subsequence (LCS) & Classic DP Cousins
Find the longest subsequence (preserving order, not necessarily contiguous) common to strings $A$ (length $m$) and $B$ (length $n$).

```cpp
// Bottom-Up Tabulation + Backtracking — Time & Space: O(m * n)
string longestCommonSubsequence(const string& A, const string& B) {
    int m = A.size(), n = B.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (A[i - 1] == B[j - 1])
                dp[i][j] = 1 + dp[i - 1][j - 1];
            else
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
        }
    }

    // Reconstruct the LCS string by walking backwards from dp[m][n]
    string lcs;
    int i = m, j = n;
    while (i > 0 && j > 0) {
        if (A[i - 1] == B[j - 1]) { lcs.push_back(A[i - 1]); i--; j--; }
        else if (dp[i - 1][j] > dp[i][j - 1]) i--;
        else j--;
    }
    reverse(lcs.begin(), lcs.end());
    return lcs;
}
```
* **Space Optimization:** If you only need the *length* (not the string), keep two 1D rows (`prev` and `cur`) for **$O(\min(m, n))$ space**.

#### Classic DP Patterns Quick Reference
| Pattern | Representative Problems | Typical State & Complexity |
| :--- | :--- | :--- |
| **Linear DP** | Fibonacci, House Robber, Climbing Stairs | `dp[i]` — $O(n)$ time, $O(1)$ space |
| **0/1 & Unbounded Knapsack** | Subset Sum, Partition Equal Sum, Coin Change | `dp[w]` — $O(n \cdot W)$ time, $O(W)$ space |
| **Two-String DP** | LCS, Edit Distance (Levenshtein), Diff tools | `dp[i][j]` — $O(mn)$ time |
| **Subsequence (LIS)** | Longest Increasing Subsequence | $O(n^2)$ DP or $O(n\log n)$ with Patience Sorting (`lower_bound`) |
| **Interval DP** | Matrix Chain Multiplication, Burst Balloons | `dp[i][j]` over lengths $d = 1 \dots n$ — $O(n^3)$ |
| **Bitmask DP** | TSP, Assignment Problem ($n \le 20$) | `dp[mask][last]` — $O(n^2 \cdot 2^n)$ |

---

## 8. Graph Traversals & Connectivity

### 8.1 Breadth-First Search (BFS) vs. Depth-First Search (DFS)
Traversal consists of two steps: **Visiting** a vertex and **Exploring** its adjacent vertices. Mark a vertex **visited when enqueueing/pushing** (not when popping) to prevent duplicate entries in the queue!

| Feature | BFS | DFS |
| :--- | :--- | :--- |
| **Data Structure** | Queue (FIFO) | Stack (LIFO) / Recursion |
| **Tree Analogy** | Level-order traversal | Pre-order / Post-order traversal |
| **Spanning Tree** | BFS Spanning Tree (cross edges) | DFS Spanning Tree (back edges) |
| **Best Use Cases** | **Shortest path in unweighted graphs**, level-order, bipartiteness | **Cycle detection**, topological sort, connected components, path finding |
| **Time Complexity** | $O(\vert{}V\vert{} + \vert{}E\vert{})$ (Adjacency List) / $O(\vert{}V\vert{}^2)$ (Matrix) | $O(\vert{}V\vert{} + \vert{}E\vert{})$ (Adjacency List) / $O(\vert{}V\vert{}^2)$ (Matrix) |

```cpp
// BFS with Unweighted Shortest Path Distances — O(V + E)
vector<int> bfs(int V, int src, const vector<vector<int>>& adj) {
    vector<int> dist(V, -1);
    queue<int> q;
    dist[src] = 0;
    q.push(src);
    while (!q.empty()) {
        int u = q.front(); q.pop();
        for (int v : adj[u]) {
            if (dist[v] == -1) {
                dist[v] = dist[u] + 1;
                q.push(v);
            }
        }
    }
    return dist;
}

// DFS Recursive — O(V + E)
void dfs(int u, const vector<vector<int>>& adj, vector<bool>& vis) {
    vis[u] = true;
    for (int v : adj[u]) {
        if (!vis[v]) dfs(v, adj, vis);
    }
}
```

### 8.2 Topological Sort (DAG Dependency Ordering)
Orders vertices of a **Directed Acyclic Graph (DAG)** so that for every directed edge $u \to v$, $u$ comes **before** $v$. Used in **build systems (`npm`/`Maven`), task schedulers, course prerequisites, and spreadsheet formula evaluation**.
* **Kahn's Algorithm (BFS + In-Degree) — $O(\vert{}V\vert{} + \vert{}E\vert{})$:**
  1. Compute `indegree[v]` for every vertex.
  2. Push all vertices with `indegree == 0` into a queue.
  3. Pop `u`, append to result, decrement `indegree[v]` for each neighbor `v`; if `indegree[v] == 0`, enqueue `v`.
  4. **Cycle Detection Bonus:** If `result.size() < V`, the graph contains a **cycle** (no valid topological order exists!).

### 8.3 Articulation Points, Bridges & Biconnected Components
* **Articulation Point (Cut Vertex):** A vertex whose removal disconnects the graph (critical single point of failure in networks!).
* **Bridge (Cut Edge):** An edge whose removal disconnects the graph.
* **Biconnected Graph:** A connected graph with **no articulation points**.
* **Tarjan DFS Algorithm (Plain-English Intuition):**
  * `disc[u]` = timestamp when `u` is first discovered.
  * `low[u]` = **earliest discovery time** reachable from `u`'s DFS subtree (using tree edges + **at most one back edge** to an ancestor).
  * **Articulation Point condition:** A non-root vertex `u` is an articulation point if it has a child `v` with `low[v] >= disc[u]` (meaning `v`'s subtree has **no back edge** escaping above `u`!). The DFS **root** is an articulation point iff it has $\ge 2$ DFS children.
  * **Bridge condition:** Tree edge `(u, v)` is a bridge iff `low[v] > disc[u]` (strictly greater—`v`'s subtree cannot even reach `u` via a back edge!).

```cpp
// Find Articulation Points & Bridges in O(V + E)
void tarjanDFS(int u, int p, int& timer, const vector<vector<int>>& adj,
               vector<int>& disc, vector<int>& low, vector<bool>& isAP) {
    disc[u] = low[u] = ++timer;
    int children = 0;
    for (int v : adj[u]) {
        if (v == p) continue;
        if (!disc[v]) {
            children++;
            tarjanDFS(v, u, timer, adj, disc, low, isAP);
            low[u] = min(low[u], low[v]);
            if (p != -1 && low[v] >= disc[u]) isAP[u] = true; // Articulation point
            if (low[v] > disc[u]) { /* (u, v) is a Bridge! */ }
        } else {
            low[u] = min(low[u], disc[v]); // Back edge
        }
    }
    if (p == -1 && children > 1) isAP[u] = true;
}
```

---

## 9. Backtracking

A systematic **Brute-Force + DFS** technique that builds solutions incrementally along a **State Space Tree** and prunes infeasible branches early using a **Bounding Function** (constraint check). *(See [Recursion_&_Backtracking_Notes.md](./Recursion_&_Backtracking_Notes.md) for deep-dive recursion patterns & Euler trees.)*

> **Universal Backtracking Template (`Choose → Explore → Unchoose`):**
> ```text
> void backtrack(state) {
>     if (isGoal(state)) { recordSolution(state); return; }
>     for (choice : validChoices(state)) {
>         apply(choice);         // 1. Choose
>         backtrack(state);      // 2. Explore
>         undo(choice);          // 3. Unchoose (Backtrack!)
>     }
> }
> ```

```mermaid
graph TD
    Root["Start (State Space Root)"] --> B1["Choice 1"]
    Root --> B2["Choice 2"]
    B1 --> C1["Valid Sub-branch → Recurse"]
    B1 --> C2["Violates Constraint ✕ (Pruned / Backtrack)"]
    B2 --> C3["Goal State ✓"]
```

### 9.1 N-Queens Problem
Place $N$ queens on an $N \times N$ chessboard so no two queens attack each other (no shared row, column, or diagonal).
* **Constraint:** Queen $i$ at column $x[i]$ conflicts with queen $k$ at column $x[k]$ iff:
  $$x[i] = x[k] \quad \text{or} \quad |x[i] - x[k]| = |i - k|$$
* **4-Queens Solution Vector:** `[2, 4, 1, 3]` (columns for rows 1..4).
* **Time Complexity:** $O(N!)$ worst case (heavily pruned in practice).

```cpp
bool isSafe(int row, int col, const vector<int>& x) {
    for (int prev = 0; prev < row; prev++) {
        if (x[prev] == col || abs(x[prev] - col) == abs(prev - row))
            return false;
    }
    return true;
}

void solveNQueens(int row, int n, vector<int>& x) {
    if (row == n) { /* print/store x[0..n-1] */ return; }
    for (int col = 0; col < n; col++) {
        if (isSafe(row, col, x)) {
            x[row] = col;                 // Choose
            solveNQueens(row + 1, n, x);  // Explore (x[row] overwritten next iteration)
        }
    }
}
```

### 9.2 Sum of Subsets Problem
Given weights $w[1..n]$ and target $m$, find subsets summing to $m$ ($x_i \in \{0, 1\}$, $2^n$ state space).
* **Example:** $w = \{5, 10, 12, 13, 15, 18\}, m = 30 \implies X = \{1, 1, 0, 0, 1, 0\}$ ($5+10+15=30$).
* **Bounding Functions (assuming sorted weights):**
  1. Left child ($x_{k+1} = 1$) viable only if $\sum_{i=1}^{k} w_i x_i + w_{k+1} \le m$.
  2. Current branch viable only if current sum + remaining weights $\ge m$: $\sum_{i=1}^{k} w_i x_i + \sum_{i=k+1}^{n} w_i \ge m$.

### 9.3 Graph Coloring ($m$-Coloring Problem)
* **Decision Problem:** Can graph $G$ be colored with $m$ colors so no two adjacent vertices share a color?
* **Optimization Problem:** Find the minimum $m$ (Chromatic Number).
* **State Space Tree Size:** $1 + m + m^2 + \dots + m^n = \frac{m^{n+1} - 1}{m - 1}$ nodes $\implies O(m^n)$.
* **Real-World Uses:** Register allocation in compilers, exam timetabling, map coloring, frequency assignment.

```cpp
bool canColor(int u, int c, const vector<vector<int>>& adj, const vector<int>& color) {
    for (int v : adj[u]) if (color[v] == c) return false;
    return true;
}

bool graphColor(int u, int n, int m, const vector<vector<int>>& adj, vector<int>& color) {
    if (u == n) return true;
    for (int c = 1; c <= m; c++) {
        if (canColor(u, c, adj, color)) {
            color[u] = c;
            if (graphColor(u + 1, n, m, adj, color)) return true;
            color[u] = 0; // Backtrack
        }
    }
    return false;
}
```

### 9.4 Hamiltonian Cycles
A cycle that visits **every vertex exactly once** and returns to the starting vertex. (Cannot exist if the graph has an articulation point or pendant vertex of degree 1).

```c
// Backtracking Hamiltonian Cycle — Worst Case: O(n!) / O(n^n)
void NextVertex(int k) {
    while (true) {
        x[k] = (x[k] + 1) % (n + 1);
        if (x[k] == 0) return;
        if (G[x[k - 1]][x[k]] != 0) {
            int j;
            for (j = 1; j < k; j++)
                if (x[j] == x[k]) break; // Duplicate check
            if (j == k) {
                if (k < n || (k == n && G[x[n]][x[1]] != 0))
                    return;
            }
        }
    }
}

void Hamiltonian(int k) {
    while (true) {
        NextVertex(k);
        if (x[k] == 0) return;
        if (k == n) print(x[1..n]);
        else        Hamiltonian(k + 1);
    }
}
```

---

## 10. Branch and Bound

Solves **minimization** optimization problems by exploring the state space tree using **BFS / Best-First** search and pruning branches whose lower bound exceeds the best known **upper bound ($u$)**.
* **State Space Formulation:** Fixed-size tuple (`{1, 0, 0, 1}`) or Variable-size subset (`{J1, J4}`).

### Backtracking vs. Branch and Bound
| Feature | Backtracking | Branch and Bound |
| :--- | :--- | :--- |
| **Problem Type** | Feasibility / All solutions (e.g., N-Queens) | **Optimization** (Min/Max, e.g., TSP, 0/1 Knapsack) |
| **Traversal Order** | **DFS** (Stack / Recursion) | **BFS / Best-First (Min-Heap)** |
| **Pruning Mechanism** | Constraint violation (Bounding function) | Cost bound ($\hat{c} > u$ in minimization) |

### 10.1 Search Strategies
1. **FIFO Branch & Bound:** Uses a **Queue** (breadth-first).
2. **LIFO Branch & Bound:** Uses a **Stack** (depth-first).
3. **Least-Cost Branch & Bound (LC-BB):** Always expands the live node with the **minimum estimated cost $\hat{c}$** using a **Min-Heap** (fastest pruning).

### 10.2 Job Sequencing with Deadlines (LC-BB)
Convert maximization of profit into **minimization of penalty** (sum of profits of omitted jobs):
* **Upper Bound ($u$):** Sum of penalties of all jobs **not included** in the current solution.
* **Lower Bound Cost ($\hat{c}$):** Sum of penalties of omitted jobs considered **up to the latest job index**.
* Kill any node with $\hat{c} > u$ or infeasible deadlines.

### 10.3 0/1 Knapsack (LC-BB)
Convert maximization to minimization by **negating profits** ($-p_i$).
* **Lower Bound ($\hat{c}$):** Negative profit **allowing fractions** (Fractional Knapsack bound).
* **Upper Bound ($u$):** Negative profit **without fractions** (valid 0/1 integer solution).
* Update global $u = \min(u, u_{\text{node}})$; prune any node where $\hat{c} > u$.
* **Worked Example ($m = 15, n = 4, p = \{10, 10, 12, 18\}, w = \{2, 4, 6, 9\}$):** Optimal $X = \{1, 1, 0, 1\}$, weight $= 15$, profit $= 38$ ($u = -38$).

### 10.4 Traveling Salesman Problem (LC-BB — Matrix Reduction)
* **Why Matrix Reduction Works:** Every valid tour picks **exactly 1 outgoing edge from each row** and **1 incoming edge into each column**. Subtracting a constant $c$ from a row or column reduces **every** tour by $c$—so the *relative order* of tours stays identical, while the sum of subtracted constants $r$ gives a mathematically guaranteed **lower bound** on every tour!
1. **Initial Reduction:** Subtract row minimums from each row, then column minimums from each column so every row and column contains at least one `0`. Let total reduction cost $= r$.
2. **Moving from vertex $i \to j$:**
   * Set row $i$, column $j$, and entry $(j, 1)$ to $\infty$ (prevents premature subtour back to start).
   * Re-reduce the resulting matrix; let new reduction cost $= \hat{r}$.
   * **Node Cost:** $\text{Cost}(j) = \text{Cost}(i) + M[i][j] + \hat{r}$.
3. Always expand the node with the **smallest cost**. When a leaf (complete tour) is reached, set `upper = leaf_cost` and prune all live nodes with `cost > upper`.
* **Worked Example (5 cities):** Optimal tour `1 → 4 → 2 → 5 → 3 → 1`, minimum cost $= 28$.

---

## 11. NP-Hard & NP-Complete Theory

### 11.1 Deterministic vs. Non-Deterministic Algorithms
* **Deterministic:** Every step has a uniquely defined next operation.
* **Non-Deterministic:** Uses a theoretical `Choice()` oracle that magically guesses the right path, followed by deterministic polynomial verification (`Success()` / `Failure()`).

```c
// Non-deterministic Search: O(1)
void NSearch(int A[], int n, int key) {
    int j = Choice(1, n);
    if (key == A[j]) {
        write(j);
        Success();
    }
    write(0);
    Failure();
}
```

### 11.2 Complexity Classes

```mermaid
flowchart TB
    subgraph NPH["NP-Hard (At least as hard as every problem in NP)"]
        NPC["NP-Complete<br/>(NP ∩ NP-Hard)<br/>e.g., CNF-SAT, Clique, TSP-Decision, 0/1 Knapsack-Decision"]
    end
    subgraph NP["NP (Solvable in Polynomial time by Non-Deterministic TM)"]
        P["P (Solvable in Polynomial time by Deterministic TM)<br/>e.g., Linear Search O(n), Binary Search O(log n), Merge Sort O(n log n)"]
    end
    P -.->|"P ⊆ NP (Open: P = NP?)"| NP
    NPC -.->|"L1 ∝ L2 (Poly-time Reduction)"| NPH
```

* **P:** Deterministic polynomial-time algorithms ($O(n), O(\log n), O(n\log n), O(n^2), O(n^3)$).
* **NP:** Non-deterministic polynomial-time algorithms (verifiable in polynomial time).
* **Polynomial Reduction ($L_1 \propto L_2$):** Problem $L_1$ reduces to $L_2$ if any instance of $L_1$ can be transformed into an instance of $L_2$ in polynomial time.
* **NP-Hard:** A problem $L$ is NP-Hard if **Satisfiability (CNF-SAT) $\propto L$**.
* **NP-Complete:** A problem is NP-Complete iff it is **both in NP and NP-Hard**.
* **Cook's Theorem:** Satisfiability is in $P \iff P = NP$.

### 11.3 Proving a Graph Problem NP-Hard (Clique Decision Problem)
* **Clique:** A complete subgraph of $G$ (for $k$ vertices, $\frac{k(k-1)}{2}$ edges).
* **Clique Decision Problem (CDP):** Does graph $G$ contain a clique of size $\ge k$?
* **Proof Sketch ($\text{CNF-SAT} \propto \text{CDP}$):**
  1. Given CNF formula $F = C_1 \land C_2 \land \dots \land C_k$, create a vertex $\langle x, i \rangle$ for every literal $x$ in clause $C_i$.
  2. Connect $\langle x, i \rangle$ and $\langle y, j \rangle$ with an edge iff $i \neq j$ (different clauses) and $x \neq \bar{y}$ (not logical complements).
  3. $F$ is satisfiable $\iff$ the constructed graph has a **clique of size $k$**. Since the graph is built in polynomial time, **CDP is NP-Hard** (and since it's in NP, it's NP-Complete).

### 11.4 Why NP-Hardness Matters in Production
Recognizing an NP-Complete/NP-Hard problem (e.g., **Vehicle Routing / TSP, Bin Packing, Job Scheduling, Graph Coloring, Knapsack**) prevents wasting weeks trying to find an $O(n\log n)$ exact algorithm that likely does not exist. Instead, production teams choose among 4 proven strategies:
1. **Exact on Small Input ($n \le 20\text{–}30$):** Bitmask DP ($O(n^2 2^n)$), Branch & Bound, or Meet-in-the-Middle ($O(2^{n/2})$).
2. **Pseudo-Polynomial DP:** 0/1 Knapsack runs in $O(n \cdot W)$—fast when capacity $W$ is small (exponential only in the *bit-length* of $W$, hence "weakly NP-complete").
3. **Approximation Algorithms:** Guaranteed near-optimal bounds in polynomial time (e.g., 2-approximation for Metric TSP via MST).
4. **Heuristics / Solvers:** Greedy, Simulated Annealing, Local Search, or industrial **MILP / SAT solvers** (OR-Tools, Z3).

---

## 12. String Matching Algorithms

Match a pattern $P$ (length $m$) inside a text $T$ (length $n$).
* **Naive Algorithm:** Slides pattern one index at a time; worst case $O(mn)$ (e.g., Text `aaaaaaaab`, Pattern `aaab`).

### 12.1 Knuth-Morris-Pratt (KMP) Algorithm
Eliminates redundant comparisons by precomputing an **LPS / $\pi$ table** (**L**ongest **P**roper **P**refix of `P[0..i]` which is also a **S**uffix of `P[0..i]`).
* **Plain-English Intuition:** Suppose we already matched 6 characters `ababc?` against `P = "ababca"`, and the 6th character mismatches. Instead of throwing away all 6 matched characters and restarting from scratch, we know the suffix `"ab"` of what we just matched equals the prefix `"ab"` of `P`. So we jump `j` directly to index `lps[5] = 2` (`"ab..."`) without ever moving text pointer `i` backwards!
* **Example $\pi$ (LPS) tables:**
  * `abcdabeabf` $\implies$ `[0, 0, 0, 0, 1, 2, 0, 1, 2, 0]`
  * `abcdeabfabe` $\implies$ `[0, 0, 0, 0, 0, 1, 2, 0, 1, 2, 3]`
  * `aabcadaabe` $\implies$ `[0, 1, 0, 0, 1, 0, 1, 2, 3, 0]`
  * `aaaabaacd` $\implies$ `[0, 1, 2, 3, 0, 1, 2, 0, 0]`
* **Time Complexity:** $\pi$-table $O(m)$ + Search $O(n) = \mathbf{O(m + n)}$ (guaranteed worst-case linear time, $O(m)$ space).

```cpp
// Build LPS (pi) table in O(m)
vector<int> computeLPS(const string& P) {
    int m = P.size(), len = 0;
    vector<int> lps(m, 0);
    for (int i = 1; i < m; ) {
        if (P[i] == P[len]) {
            lps[i++] = ++len;
        } else if (len > 0) {
            len = lps[len - 1]; // Fall back to shorter prefix-suffix without advancing i
        } else {
            lps[i++] = 0;
        }
    }
    return lps;
}

// KMP Search in O(n + m)
vector<int> KMPSearch(const string& T, const string& P) {
    vector<int> lps = computeLPS(P), matches;
    int n = T.size(), m = P.size(), i = 0, j = 0;
    while (i < n) {
        if (T[i] == P[j]) { i++; j++; }
        if (j == m) {
            matches.push_back(i - j); // Match found at index (i - j)
            j = lps[j - 1];           // Continue searching for overlapping matches
        } else if (i < n && T[i] != P[j]) {
            if (j > 0) j = lps[j - 1];
            else i++;
        }
    }
    return matches;
}
```

### 12.2 Rabin-Karp Algorithm
Uses a **Rolling Hash** to compare the numeric fingerprint of $P$ against each $m$-character window of $T$ in $O(1)$ per slide.
* **Simple sum hash** (e.g., $a=1, b=2, \dots$) suffers from frequent **Spurious Hits** (same hash, different strings like `"abc"` and `"cba"` $\implies O(mn)$).
* **Polynomial Rolling Hash** (base $d$, e.g., $d = 256$ or $31$, modulo large prime $q$):
  $$H(P) = \left(P[0]\cdot d^{m-1} + P[1]\cdot d^{m-2} + \dots + P[m-1]\cdot d^0\right) \bmod q$$
* **Rolling Transition Formula (Window Slide $s \to s + 1$):**
  $$t_{s+1} = \Big(d \cdot \big(t_s - T[s] \cdot d^{m-1}\big) + T[s+m]\Big) \bmod q$$
  *(In C/C++/Java, add `+ q` if `t_{s+1} < 0` because `%` can return negative remainders!)*
* **Why Always Verify on Hash Match?** Different strings can collide modulo $q$ (spurious hit), so only verify character-by-character when `windowHash == patternHash`.
* **Complexity:** Average $O(n + m)$ | Worst Case $O(mn)$ | **Best Use Case:** **Multi-pattern search** and **plagiarism/duplicate-chunk detection** (hash $k$ patterns into a `HashSet` and scan text once!).

---

## 13. Balanced Search Trees & Disk Indexing (AVL, B-Tree, B+ Tree)

### 13.1 AVL Trees (Adelson-Velsky & Landis)
A **height-balanced BST** that prevents BST degeneration into $O(n)$ skewed trees.
* **Balance Factor:** $bf = h_L - h_R \in \{-1, 0, +1\}$ for every node ($\vert{}h_L - h_R\vert{} \le 1$).
* **Height Guarantee:** At most $1.44 \log_2 n \implies$ Search, Insert, Delete are strictly **$O(\log n)$**.

#### AVL Rotations (Applied on the 3 nodes around the lowest imbalanced node)

```mermaid
flowchart LR
    subgraph LL["LL Imbalance → Single Right Rotation"]
        LL1["30 (bf=+2)"] --> LL2["20"] --> LL3["10"]
        LL_RES["20 (Root)"] --> LL_L["10"]
        LL_RES --> LL_R["30"]
    end
    subgraph RR["RR Imbalance → Single Left Rotation"]
        RR1["10 (bf=-2)"] --> RR2["20"] --> RR3["30"]
        RR_RES["20 (Root)"] --> RR_L["10"]
        RR_RES --> RR_R["30"]
    end
    subgraph LR["LR Imbalance → Left(child) then Right(parent)"]
        LR1["30 (bf=+2)"] --> LR2["10 (bf=-1)"] --> LR3["20"]
        LR_RES["20 (Root)"] --> LR_L["10"]
        LR_RES --> LR_R["30"]
    end
```

| Imbalance Type | Insertion Path | Fix (Rotation) |
| :--- | :--- | :--- |
| **LL** | Left of Left | Single **Right** Rotation |
| **RR** | Right of Right | Single **Left** Rotation |
| **LR** | Right of Left | Double: **Left** on child, then **Right** on parent |
| **RL** | Left of Right | Double: **Right** on child, then **Left** on parent |

> **AVL vs. Red-Black Trees (Production Trade-off):** **AVL Trees** are more strictly balanced (faster lookups), while **Red-Black Trees** allow slight height slack ($2\log_2 n$) so insertions/deletions do **at most 2–3 rotations** ($O(1)$ amortized restructuring). That is why C++ `std::map`/`set`, Java `TreeMap`, and the Linux kernel CFS scheduler use **Red-Black Trees** for write-heavy workloads.

### 13.2 Disk Structure, Multilevel Indexing & $m$-Way Search Trees
* **Disk Storage:** Organized into tracks and sectors (blocks/pages, e.g., 4 KB in modern SSDs/DBs or 512 bytes in classic examples). Disk I/O reads/writes an entire block at once—**disk seeks are ~100,000x slower than RAM access**.
* **Multilevel Indexing:** An index of an index speeds up disk retrieval; we need a self-balancing structure to manage multilevel indexes automatically on insert/delete.
* **$m$-Way Search Tree:** Each node has up to $m$ child pointers and $m-1$ keys (matching 1 disk page!). However, uncontrolled insertion can still produce $O(n)$ height.

### 13.3 B-Trees vs. B+ Trees
A **B-Tree** of order $m$ is a self-balancing $m$-way search tree grown **bottom-up**:
1. Every non-root node has at least $\lceil m/2 \rceil$ children (and at most $m$).
2. Root has at least $2$ children (unless it is a leaf).
3. All leaf nodes are at the **exact same level**.
4. When a node overflows ($m$ keys), it **splits** and promotes the middle key upward.

| Feature | B-Tree | B+ Tree |
| :--- | :--- | :--- |
| **Key Storage** | Keys appear once (internal or leaf nodes) | **All keys** are stored at leaf nodes; internal nodes hold routing copies |
| **Record Pointers** | Present in both internal and leaf nodes | Present **only in leaf nodes** |
| **Fan-out per Disk Page** | Smaller (record pointers take space in internal nodes) | **Much higher** (internal nodes fit hundreds of keys per 4–16 KB page!) |
| **Range Queries (`BETWEEN`)** | Requires slow in-order tree traversal | Fast sequential scan along **linked-list leaves** |

> **Why PostgreSQL, MySQL InnoDB & SQLite Use B+ Trees:** Because internal nodes store *no row data/record pointers*, a single 16 KB page can hold ~1,000 keys (order $m \approx 1000$). That means even **1 billion rows** fits in a B+ Tree of height **3–4** ($\log_{1000}(10^9) = 3$)—requiring only 3 disk page reads to find any record!

```mermaid
graph TD
    Root["15 | 30 | 40 | 70 (Internal Routing Keys)"]
    Root --> L1["5, 10"]
    Root --> L2["15, 20"]
    Root --> L3["30, 35"]
    Root --> L4["40, 50, 60"]
    Root --> L5["70, 80"]
    L1 -->|"next"| L2 -->|"next"| L3 -->|"next"| L4 -->|"next"| L5
```

---

## 14. Hashing, Tower of Hanoi & Array Memory Mapping

### 14.1 Hashing Techniques
Achieves **$O(1)$ average** search/insert/delete time (faster than Linear $O(n)$ and Binary Search $O(\log n)$).
* **Ideal Hashing:** $h(x) = x$ (one-to-one mapping, impractical due to huge memory requirement).
* **Modulus Hash Function:** $h(x) = x \bmod \text{size}$ (prefer a **prime** table size not near a power of 2; many-to-one $\implies$ causes **Collisions**).
* **Load Factor ($\alpha = \frac{n}{m}$):** Ratio of stored keys $n$ to table size $m$.
  * For **Chaining**, keep $\alpha \le 1.0$; for **Open Addressing**, keep $\alpha \le 0.7$.
  * **Rehashing:** When $\alpha$ exceeds the threshold, allocate a new table (~2x prime size) and re-insert all existing keys ($O(1)$ amortized per insert).

#### Collision Resolution Methods

```mermaid
flowchart TD
    C["Hash Collision"] --> OH["Open Hashing (Chaining)<br/>Linked list / bucket at each slot"]
    C --> CH["Closed Hashing (Open Addressing)<br/>Probe inside the table (alpha <= 0.7)"]
    CH --> LP["Linear Probing<br/>h'(x) = (h(x) + i) mod size<br/>(Suffers Primary Clustering)"]
    CH --> QP["Quadratic Probing<br/>h'(x) = (h(x) + i²) mod size<br/>(Reduces Primary, has Secondary Clustering)"]
    CH --> DH["Double Hashing<br/>h'(x) = (h1(x) + i * h2(x)) mod size<br/>(Best distribution, no clustering!)"]
```

> **Two Production Hashing Gotchas:**
> 1. **Deletion in Open Addressing (Tombstones):** Never simply clear a deleted slot to `EMPTY`! Doing so breaks the probe chain for keys inserted *after* it—future lookups will stop at `EMPTY` and falsely return "not found". Mark deleted slots with a **`DELETED` (Tombstone)** sentinel.
> 2. **Hash-Flooding DoS Attacks:** If attackers know your fixed hash function (`x % size`), they can send keys that all collide into one bucket, degrading $O(1)$ lookups to **$O(n^2)$** CPU exhaustion. Production runtimes (Python, Rust, Go) use **randomized hash seeds (SipHash)** per process!

### 14.2 Tower of Hanoi
Move $n$ disks from tower **A** (source) to tower **C** (destination) using tower **B** (auxiliary), never placing a larger disk on a smaller disk.
* **Recurrence:** $T(n) = 2T(n-1) + 1 \implies \mathbf{O(2^n)}$ ($2^n - 1$ total moves).

```c
void TOH(int n, char A, char B, char C) {
    if (n > 0) {
        TOH(n - 1, A, C, B);
        printf("Move disk from %c to %c\n", A, C);
        TOH(n - 1, B, A, C);
    }
}
```

### 14.3 Row-Major & Column-Major Array Mapping
Let $L_0$ = base address, $w$ = size of each element (bytes), $m$ = rows, $n$ = columns.
*(C, C++, Java, Python/NumPy use **Row-Major**; Fortran, MATLAB, R use **Column-Major**. Iterating in the wrong order causes constant **CPU cache misses**!)*

| Array Type | Indexing | Formula |
| :--- | :--- | :--- |
| **1D Array** `A[n]` | 0-based | $\text{Addr}(A[i]) = L_0 + i \cdot w$ |
| **1D Array** `A[lb..ub]` | General (`lb` lower bound) | $\text{Addr}(A[i]) = L_0 + (i - lb) \cdot w$ |
| **2D Row-Major** `A[m][n]` | 0-based | $\text{Addr}(A[i][j]) = L_0 + (i \cdot n + j) \cdot w$ |
| **2D Row-Major** `A[1..m][1..n]` | 1-based | $\text{Addr}(A[i][j]) = L_0 + \big((i - 1) \cdot n + (j - 1)\big) \cdot w$ |
| **2D Column-Major** `A[m][n]` | 0-based | $\text{Addr}(A[i][j]) = L_0 + (j \cdot m + i) \cdot w$ |
| **2D Column-Major** `A[1..m][1..n]` | 1-based | $\text{Addr}(A[i][j]) = L_0 + \big((j - 1) \cdot m + (i - 1)\big) \cdot w$ |

---

## 15. Essential Problem-Solving Patterns & Paradigm Selector

When facing an unseen DSA or production performance problem, map the **input constraints ($N$)** and **problem structure** to the right tool immediately:

### 15.1 Input Size ($N$) → Allowed Time Complexity Cheat Rule
*(Assuming ~10⁸ basic operations/second)*
| Input Size $N$ | Target Complexity | Likely Algorithms / Paradigms |
| :--- | :--- | :--- |
| $N \le 12$ | $O(N!)$ | Permutations, Backtracking (N-Queens, Hamiltonian Cycle) |
| $N \le 20$ | $O(2^N)$ / $O(N^2 2^N)$ | Subsets, Backtracking, Bitmask DP (TSP) |
| $N \le 500$ | $O(N^3)$ | Floyd-Warshall, Matrix Chain Multiplication, OBST |
| $N \le 5{,}000$ | $O(N^2)$ | 2D DP (`dp[i][j]`), Bellman-Ford, Naive Graphs |
| $N \le 10^5$ | $O(N\log N)$ / $O(N)$ | Sorting, Heap, Binary Search, Greedy, KMP, Two Pointers, Sliding Window, BFS/DFS, Dijkstra, Union-Find |
| $N \ge 10^7$ | $O(\log N)$ / $O(1)$ | Binary Search, Hashing, Math formulas, Bit manipulation |

### 15.2 Core Linear & Window Patterns (High-Frequency)
| Pattern | When to Use | Core Idea & Complexity |
| :--- | :--- | :--- |
| **Two Pointers** | Sorted array pairs, palindrome checks, partitioning, removing duplicates | Move `left` / `right` inward (or slow/fast pointers) in **$O(n)$ time, $O(1)$ space** |
| **Sliding Window** | Longest/shortest contiguous subarray or substring meeting a condition | Expand `right` to include elements; shrink `left` while invalid (**$O(n)$**) |
| **Prefix Sum + HashMap** | Subarray sum equals $K$, range sum queries in $O(1)$ | `prefix[r] - prefix[l-1] = K`; store seen prefix counts in HashMap (**$O(n)$**) |
| **Monotonic Stack / Deque** | Next Greater Element, Stock Span, Largest Histogram, Sliding Window Max | Maintain strictly increasing/decreasing stack; each element pushed & popped once (**$O(n)$**) |

### 15.3 Paradigm Selector: Divide & Conquer vs. Greedy vs. DP vs. Backtracking
* **Divide & Conquer:** Subproblems are **independent** (no overlap) $\to$ Merge Sort, Quick Sort, Binary Search.
* **Greedy:** Optimal at every local step without reconsidering past choices $\to$ Fractional Knapsack, Huffman, Dijkstra ($w \ge 0$), Prim/Kruskal.
* **Dynamic Programming:** **Overlapping** subproblems + optimal substructure; local greedy choice can be wrong $\to$ 0/1 Knapsack, LCS, Bellman-Ford, MCM.
* **Backtracking / Branch & Bound:** Need **all valid combinations** or exact search over an NP-hard state space with pruning $\to$ N-Queens, Graph Coloring, LC-BB TSP.

---

## 16. Production Best Practices & Common Gotchas

1. **Integer Overflow in Binary Search & Sums:** Always write `mid = l + (h - l) / 2` instead of `(l + h) / 2`, and promote products (`1LL * a * b` or `long long` sums) before overflow occurs.
2. **Recursion Stack Overflow:** Recursive DFS or top-down Memoization on $N = 10^5$ nodes (a skewed graph/tree) can crash with a `StackOverflowError` / segfault. Convert deep DFS/DP to **iterative loops or explicit stacks**.
3. **Mutating Loop / Cache Locality in 2D Arrays:** Traverse `A[i][j]` row-by-row (`i` outer, `j` inner) in row-major languages (`C`/`C++`/`Java`/`Python`). Column-first traversal thrashes CPU caches.
4. **Assuming `O(n log n)` Beats `O(n^2)` for Tiny Inputs:** Insertion Sort beats Merge Sort and QuickSort for small arrays ($n \le 16$) because of zero recursion/allocation overhead—which is why Python's **Timsort** and C++'s **Introsort** hybridize with Insertion Sort.
5. **Forgetting Tombstones in Open-Addressed Hash Tables:** Setting deleted slots to `EMPTY` silently breaks lookups for keys that collided earlier.
6. **Dijkstra with Negative Edges or Missing Stale-Entry Check:** Never run Dijkstra when negative weights exist (use Bellman-Ford), and in lazy min-heap Dijkstra always check `if (dist > d[u]) continue;`.
7. **0/1 Knapsack 1D Loop Direction:** Loop capacity `w` **downwards** (`m` down to `wt[i]`) for 0/1 Knapsack; looping upwards silently turns it into Unbounded Knapsack!

---

## 17. Quick Revision Master Cheat Sheet

| Algorithm / Structure | Time Complexity (Best / Avg / Worst) | Auxiliary Space | Key Condition / Notes |
| :--- | :--- | :--- | :--- |
| **Binary Search** | $O(1)$ / $O(\log n)$ / $O(\log n)$ | $O(1)$ iter. | Input must be sorted or monotonic |
| **Merge Sort** | $\Theta(n\log n)$ / $\Theta(n\log n)$ / $\Theta(n\log n)$ | $O(n)$ | **Stable**; ideal for linked lists & external sort |
| **Quick Sort** | $O(n\log n)$ / $O(n\log n)$ / $O(n^2)$ | $O(\log n)$ avg | In-place, cache-friendly; randomize pivot to avoid $O(n^2)$ |
| **Heap Sort / Build Heap** | $O(n\log n)$ / $O(n\log n)$ / $O(n\log n)$ | $O(1)$ | Not stable; bottom-up `BuildHeap` is **$O(n)$** |
| **Disjoint Set (Union-Find)** | $O(\alpha(n)) \approx O(1)$ amortized | $O(n)$ | Requires **both** Path Compression + Union by Rank/Size |
| **BFS / DFS / Topo Sort** | $O(\vert{}V\vert{} + \vert{}E\vert{})$ (Adjacency List) | $O(\vert{}V\vert{})$ | BFS = shortest unweighted path; Kahn's detects cycles |
| **Prim's / Kruskal's MST** | $O(\vert{}E\vert{}\log\vert{}V\vert{})$ / $O(\vert{}E\vert{}\log\vert{}E\vert{})$ | $O(\vert{}V\vert{})$ | Prim for dense graphs; Kruskal + DSU for sparse graphs |
| **Dijkstra's Shortest Path** | $O((\vert{}V\vert{} + \vert{}E\vert{})\log\vert{}V\vert{})$ (Min-Heap) | $O(\vert{}V\vert{})$ | **Non-negative weights only** |
| **Bellman-Ford** | $O(\vert{}V\vert{} \cdot \vert{}E\vert{})$ | $O(\vert{}V\vert{})$ | Handles negative weights & detects negative cycles |
| **Floyd-Warshall** | $O(\vert{}V\vert{}^3)$ | $O(\vert{}V\vert{}^2)$ | All-pairs shortest paths (no negative cycles) |
| **0/1 Knapsack (DP)** | $O(n \cdot m)$ | $O(m)$ (1D) | Pseudo-polynomial; iterate `w` **backwards** in 1D |
| **LCS / Matrix Chain** | $O(mn)$ / $O(n^3)$ | $O(\min(m,n))$ / $O(n^2)$ | Classic 2-string DP & interval DP |
| **KMP String Match** | $O(m + n)$ worst case | $O(m)$ | Uses LPS ($\pi$) prefix-suffix table; no backtracking in `T` |
| **Rabin-Karp** | $O(m + n)$ avg / $O(mn)$ worst | $O(1)$ | Polynomial rolling hash; great for multi-pattern search |
| **AVL / B+ Tree** | $O(\log n)$ | $O(n)$ | AVL in RAM (`bf ∈ {-1,0,+1}`); B+ Tree for DB disk pages & range scans |
| **Hash Table** | $O(1)$ avg / $O(n)$ worst | $O(n)$ | Keep load factor $\alpha \le 0.7$ (open addressing); use Tombstones on delete |