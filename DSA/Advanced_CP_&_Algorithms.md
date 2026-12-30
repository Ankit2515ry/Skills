# Advanced CP & Algorithms — Complete Production & Revision Notes

> **Category:** `DSA`  
> **Scope:** Trie & Bitwise Trie, Fenwick Tree (BIT), Segment Tree & Lazy Propagation, Sparse Table, Binary Lifting (LCA), Monotonic Stack/Deque & Sliding Window, Number Theory & Modular Combinatorics, Bit Manipulation, Meet-in-the-Middle, Mo's Algorithm, Gotchas & Cheat Sheet.

---

## 0. Quick Overview (What & Why in Production)
* **What it is:** Specialized data structures and mathematical algorithms designed for **fast range queries, prefix search, tree ancestor jumps, streaming windows, and large-modulus arithmetic** where standard arrays or $O(n^2)$ loops are too slow.
* **Why it matters in production:**
  * **Tries:** Power autocomplete, URL routers, IP longest-prefix matching, and spellcheckers.
  * **Fenwick / Segment Trees:** Power real-time analytics leaderboards, dynamic order statistics, and time-series range aggregates.
  * **Monotonic Deques & Sliding Windows:** Power API rate limiters (`sliding window counter`), streaming min/max dashboards, and stock/telemetry monitors.
  * **Modular Arithmetic & Bitmasks:** Underpin cryptography (RSA/TLS), Bloom filters, feature flags, and compact state storage.

---

## Table of Contents

1. [Trie (Prefix Tree) & Bitwise Trie](#1-trie-prefix-tree--bitwise-trie)
2. [Range Queries: Prefix Sum, Fenwick Tree (BIT), Segment Tree & Sparse Table](#2-range-queries-prefix-sum-fenwick-tree-bit-segment-tree--sparse-table)
3. [Lowest Common Ancestor (LCA) & Binary Lifting on Trees](#3-lowest-common-ancestor-lca--binary-lifting-on-trees)
4. [Streaming Patterns: Sliding Window, Monotonic Stack & Monotonic Deque](#4-streaming-patterns-sliding-window-monotonic-stack--monotonic-deque)
5. [Number Theory & Modular Combinatorics](#5-number-theory--modular-combinatorics)
6. [Bit Manipulation & Submask Tricks](#6-bit-manipulation--submask-tricks)
7. [Meet-in-the-Middle & Sqrt Decomposition (Mo's Algorithm)](#7-meet-in-the-middle--sqrt-decomposition-mos-algorithm)
8. [Common Mistakes & Production Gotchas](#8-common-mistakes--production-gotchas)
9. [Quick Revision Cheat Sheet](#9-quick-revision-cheat-sheet)

---

## 1. Trie (Prefix Tree) & Bitwise Trie

### 1.1 Standard String Trie
A **Trie** stores strings character by character along tree edges so words sharing a prefix share the same path. Lookup time depends **only on word length $L$** ($O(L)$), independent of how many millions of words are stored!

```mermaid
flowchart TD
    R["Root"] -->|"a"| A["a"]
    A -->|"p"| P1["p"]
    P1 -->|"p"| P2["p (end ✓)"]
    P2 -->|"l"| L["l"] -->|"e"| E["e (end ✓)"]
    A -->|"n"| N["n"] -->|"t"| T["t (end ✓)"]
```

```cpp
struct TrieNode {
    TrieNode* child[26] = {};
    bool isEnd = false;
    int prefixCount = 0; // Tracks how many words share this prefix
};

class Trie {
    TrieNode* root = new TrieNode();
public:
    // Time: O(L), where L = word.size()
    void insert(const string& word) {
        TrieNode* cur = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!cur->child[idx]) cur->child[idx] = new TrieNode();
            cur = cur->child[idx];
            cur->prefixCount++;
        }
        cur->isEnd = true;
    }

    bool search(const string& word) const {
        TrieNode* cur = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!cur->child[idx]) return false;
            cur = cur->child[idx];
        }
        return cur->isEnd;
    }

    bool startsWith(const string& prefix) const {
        TrieNode* cur = root;
        for (char c : prefix) {
            int idx = c - 'a';
            if (!cur->child[idx]) return false;
            cur = cur->child[idx];
        }
        return true;
    }
};
```
* **Space Trade-off:** A `26`-pointer array per node uses significant RAM for huge sparse vocabularies; production systems compress single-child chains (**Radix Tree / Patricia Trie**, used in Go HTTP routers & Linux kernel) or store `unordered_map<char, TrieNode*>`.

### 1.2 Bitwise Trie (Maximum XOR Pair)
Insert 32-bit integers bit by bit from **MSB (`30` down to `0`)** into a 2-branch binary Trie (`0` and `1`).
* **Greedy Query (`maxXor(x)`):** For each bit `b` of `x` from MSB to LSB, try to take the **opposite bit `1 - b`** in the Trie to maximize XOR; if absent, take `b`.
* **Complexity:** $O(32 \cdot N) = O(N)$ instead of $O(N^2)$ brute force.

---

## 2. Range Queries: Prefix Sum, Fenwick Tree (BIT), Segment Tree & Sparse Table

### 2.1 Choosing the Right Range-Query Structure

| Structure | Static vs. Dynamic | Build Time | Point Update | Range Update | Range Query | Aux Space |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Prefix Sum** | Static (immutable) | $O(N)$ | $O(N)$ | $O(N)$ *(Diff Array: $O(1)$)* | $O(1)$ (invertible ops) | $O(N)$ |
| **Sparse Table** | Static (immutable) | $O(N\log N)$ | Not supported | Not supported | **$O(1)$** (idempotent: `min`/`max`/`gcd`) | $O(N\log N)$ |
| **Fenwick Tree (BIT)** | Dynamic | $O(N)$ | **$O(\log N)$** | $O(\log N)$ *(with 2 BITs)* | $O(\log N)$ (invertible: `+`, `^`) | $O(N)$ |
| **Segment Tree (+ Lazy)** | Dynamic | $O(N)$ | **$O(\log N)$** | **$O(\log N)$** (with Lazy) | **$O(\log N)$** (any associative op!) | $O(4N)$ |

### 2.2 Fenwick Tree (Binary Indexed Tree — BIT)
Uses **1-based indexing** and the Lowest Set Bit trick **`i & -i`** to jump between prefix ranges cleanly in ~15 lines of code.
* **Mental Model:** `bit[i]` stores the sum of a range of length `i & -i` ending at index `i` (e.g., `bit[6]` covers `5..6` because `6 & -6 = 2`; `bit[8]` covers `1..8`).
  * **Add at `i`:** Jump forward to parent ranges covering `i`: `i += (i & -i)`.
  * **Prefix Sum `[1..i]`:** Jump backward stripping LSB: `i -= (i & -i)`.

```cpp
// 1-based Fenwick Tree — Time: O(log N) per update/query, Space: O(N)
struct Fenwick {
    int n;
    vector<long long> bit;
    Fenwick(int n) : n(n), bit(n + 1, 0) {}

    void add(int i, long long delta) {
        for (; i <= n; i += i & -i) bit[i] += delta;
    }

    long long prefixSum(int i) const {
        long long sum = 0;
        for (; i > 0; i -= i & -i) sum += bit[i];
        return sum;
    }

    long long rangeSum(int l, int r) const {
        return prefixSum(r) - prefixSum(l - 1);
    }
};
```

### 2.3 Segment Tree with Lazy Propagation
Divides array `[0..n-1]` recursively into halves (`2*idx` left, `2*idx + 1` right), requiring **`4 * n`** nodes to stay safely within bounds.
* **Lazy Propagation:** Instead of pushing a range update all the way down to $O(N)$ leaves immediately, store pending updates in `lazy[node]` and **push down only when a child is actually visited**!

```cpp
struct SegTree {
    int n;
    vector<long long> tree, lazy;

    SegTree(const vector<long long>& a) : n(a.size()), tree(4 * n, 0), lazy(4 * n, 0) {
        build(1, 0, n - 1, a);
    }

    void build(int node, int l, int r, const vector<long long>& a) {
        if (l == r) { tree[node] = a[l]; return; }
        int mid = l + (r - l) / 2;
        build(2 * node, l, mid, a);
        build(2 * node + 1, mid + 1, r, a);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }

    void push(int node, int l, int r) {
        if (lazy[node] != 0) {
            tree[node] += (r - l + 1) * lazy[node];
            if (l != r) {
                lazy[2 * node] += lazy[node];
                lazy[2 * node + 1] += lazy[node];
            }
            lazy[node] = 0;
        }
    }

    // Add `val` to every element in [ql..qr] — O(log N)
    void rangeAdd(int node, int l, int r, int ql, int qr, long long val) {
        push(node, l, r);
        if (qr < l || r < ql) return;             // No overlap
        if (ql <= l && r <= qr) {                 // Complete overlap
            lazy[node] += val;
            push(node, l, r);
            return;
        }
        int mid = l + (r - l) / 2;
        rangeAdd(2 * node, l, mid, ql, qr, val);
        rangeAdd(2 * node + 1, mid + 1, r, ql, qr, val);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }

    // Sum over [ql..qr] — O(log N)
    long long query(int node, int l, int r, int ql, int qr) {
        push(node, l, r);
        if (qr < l || r < ql) return 0;
        if (ql <= l && r <= qr) return tree[node];
        int mid = l + (r - l) / 2;
        return query(2 * node, l, mid, ql, qr)
             + query(2 * node + 1, mid + 1, r, ql, qr);
    }
};
```

### 2.4 Sparse Table (Static Range Minimum Query in $O(1)$)
Precomputes `st[i][k]` = answer over length $2^k$ starting at `i` (`st[i][k] = min(st[i][k-1], st[i + (1 << (k-1))][k-1])`).
* For **idempotent operations** (`min`, `max`, `gcd`, `&`, `|`, where overlapping ranges do not corrupt the result), query `[l, r]` in **$O(1)$** using two overlapping blocks of size $2^k$ where $k = \lfloor \log_2(r - l + 1) \rfloor$:
  $$\text{RMQ}(l, r) = \min\big(\text{st}[l][k],\ \text{st}[r - 2^k + 1][k]\big)$$

---

## 3. Lowest Common Ancestor (LCA) & Binary Lifting on Trees

**Binary Lifting** precomputes `up[u][j]` = the **$2^j$-th ancestor** of node `u` ($0 \le j < \text{LOG}$, typically `LOG = 20` for $N \le 10^6$).
* **Core Recurrence:** A jump of $2^j$ equals two jumps of $2^{j-1}$:
  $$\text{up}[u][j] = \text{up}\big[\text{up}[u][j-1]\big][j-1]$$
* **3-Step LCA Algorithm ($O(\log N)$ per query):**
  1. **Equalize Depths:** If `depth[u] < depth[v]`, swap; lift `u` up by `diff = depth[u] - depth[v]` using binary bits of `diff`.
  2. **Early Return:** If `u == v`, return `u`.
  3. **Simultaneous Jump:** For `j = LOG - 1` down to `0`, if `up[u][j] != up[v][j]`, lift both `u = up[u][j]`, `v = up[v][j]`. Return `up[u][0]`.

```cpp
const int LOG = 20;
// Call dfsLCA(root, root, 0) initially so root's parent points to itself
void dfsLCA(int u, int p, int d, const vector<vector<int>>& adj,
            vector<int>& depth, vector<vector<int>>& up) {
    depth[u] = d;
    up[u][0] = p;
    for (int j = 1; j < LOG; j++) {
        up[u][j] = up[up[u][j - 1]][j - 1];
    }
    for (int v : adj[u]) {
        if (v != p) dfsLCA(v, u, d + 1, adj, depth, up);
    }
}

int getLCA(int u, int v, const vector<int>& depth, const vector<vector<int>>& up) {
    if (depth[u] < depth[v]) swap(u, v);
    int diff = depth[u] - depth[v];
    for (int j = 0; j < LOG; j++) {
        if ((diff >> j) & 1) u = up[u][j];
    }
    if (u == v) return u;
    for (int j = LOG - 1; j >= 0; j--) {
        if (up[u][j] != up[v][j]) {
            u = up[u][j];
            v = up[v][j];
        }
    }
    return up[u][0];
}
```
* **Bonus — Shortest Distance Between Tree Nodes:**
  $$\text{dist}(u, v) = \text{depth}[u] + \text{depth}[v] - 2 \cdot \text{depth}[\text{LCA}(u, v)]$$

---

## 4. Streaming Patterns: Sliding Window, Monotonic Stack & Monotonic Deque

### 4.1 Variable Sliding Window Template — $O(N)$
Maintains a dynamic window `[left..right]`. Each element enters once (`right++`) and exits at most once (`left++`) $\implies$ strictly **$O(N)$**.

```cpp
// Longest subarray/substring satisfying a condition (e.g., sum <= K, at most K distinct)
int left = 0, best = 0;
for (int right = 0; right < n; right++) {
    // 1. Add nums[right] to window state
    while (/* window is invalid */) {
        // 2. Remove nums[left] from window state
        left++;
    }
    best = max(best, right - left + 1);
}
```

### 4.2 Monotonic Stack (Next Greater Element) — $O(N)$
Maintains indices in strictly decreasing value order. Whenever a larger `nums[i]` arrives, it resolves the **Next Greater Element** for all smaller elements sitting on top of the stack.

```cpp
vector<int> nextGreater(const vector<int>& nums) {
    int n = nums.size();
    vector<int> ans(n, -1);
    stack<int> st; // Stores indices whose NGE has not been found yet
    for (int i = 0; i < n; i++) {
        while (!st.empty() && nums[i] > nums[st.top()]) {
            ans[st.top()] = nums[i];
            st.pop();
        }
        st.push(i);
    }
    return ans;
}
```

### 4.3 Monotonic Deque (Sliding Window Maximum) — $O(N)$
Maintains **indices** in decreasing value order inside a `deque<int>`:
1. Pop from **front** if `dq.front() <= i - k` (expired out of window).
2. Pop from **back** while `nums[dq.back()] <= nums[i]` (smaller elements can never be the max again!).
3. Push `i` to back; once `i >= k - 1`, `nums[dq.front()]` is the window maximum.

---

## 5. Number Theory & Modular Combinatorics

### 5.1 Sieve of Eratosthenes ($O(n \log \log n)$)
Marks multiples of each prime starting from `p * p` (`1LL * p * p <= n` to prevent `int` overflow!).
```cpp
vector<bool> sieve(int n) {
    vector<bool> isPrime(n + 1, true);
    if (n >= 0) isPrime[0] = false;
    if (n >= 1) isPrime[1] = false;
    for (long long p = 2; p * p <= n; p++) {
        if (isPrime[p]) {
            for (long long j = p * p; j <= n; j += p) isPrime[j] = false;
        }
    }
    return isPrime;
}
```
* **Smallest Prime Factor (SPF) Sieve:** Store `spf[j] = p` instead of `bool`. Factorizes any number $x \le N$ in **$O(\log x)$** by repeatedly dividing `x /= spf[x]`.

### 5.2 GCD, Extended Euclid & Binary Exponentiation
* **Euclidean GCD ($O(\log \min(a, b))$):** `gcd(a, b) = (b == 0) ? a : gcd(b, a % b)`, and $\text{lcm}(a, b) = (a / \gcd(a, b)) \times b$ *(divide **before** multiplying to avoid overflow!)*.
* **Binary Exponentiation (`(base^exp) % mod` in $O(\log \text{exp})$):**
  ```cpp
  long long binpow(long long base, long long exp, long long mod) {
      long long res = 1;
      base %= mod;
      while (exp > 0) {
          if (exp & 1) res = (res * base) % mod;
          base = (base * base) % mod;
          exp >>= 1;
      }
      return res;
  }
  ```

### 5.3 Modular Inverse & `nCr % MOD`
When `MOD` is **prime** (standard CP prime: $10^9 + 7$ or $998244353$), **Fermat's Little Theorem** gives:
$$a^{-1} \equiv a^{\text{MOD} - 2} \pmod{\text{MOD}}$$
*(Never divide directly inside `% MOD`—multiply by `binpow(denom, MOD - 2, MOD)` instead!)*
* **Precomputed `nCr % MOD` ($O(N)$ precompute, $O(1)$ per query):**
  Precompute `fact[i] = fact[i-1] * i % MOD`, then `invFact[N] = binpow(fact[N], MOD - 2, MOD)`, and walk backwards `invFact[i] = invFact[i+1] * (i + 1) % MOD`. Then:
  $$\binom{n}{r} \bmod \text{MOD} = \text{fact}[n] \cdot \text{invFact}[r] \bmod \text{MOD} \cdot \text{invFact}[n - r] \bmod \text{MOD}$$

---

## 6. Bit Manipulation & Submask Tricks

| Operation | Expression | Plain-English Meaning |
| :--- | :--- | :--- |
| Check $k$-th bit | `(x >> k) & 1` | `1` if bit `k` is set, else `0` |
| Set / Clear / Toggle $k$-th bit | `x \| (1LL << k)` / `x & ~(1LL << k)` / `x ^ (1LL << k)` | Turn on / Turn off / Flip bit `k` |
| Clear lowest set bit | `x & (x - 1)` | Turns off rightmost `1` (**Power of 2 test:** `x > 0 && (x & (x - 1)) == 0`) |
| Isolate lowest set bit (LSB) | `x & -x` | Keeps only rightmost `1` (used in Fenwick Tree!) |
| Count set bits (`popcount`) | `__builtin_popcountll(x)` (C++) / `x.bit_count()` (Python) | Hardware $O(1)$ bit count |
| XOR cancellation | `a ^ a = 0`, `a ^ 0 = a` | Find unique element in paired array in $O(N)$ time, $O(1)$ space |

* **Iterating Over All Submasks of `mask` (Total $O(3^N)$ across all masks, NOT $O(4^N)$!):**
  ```cpp
  for (int sub = mask; sub > 0; sub = (sub - 1) & mask) {
      // Visit non-empty subset `sub` of `mask`
  }
  ```

---

## 7. Meet-in-the-Middle & Sqrt Decomposition (Mo's Algorithm)

* **Meet-in-the-Middle ($N \le 40$):**
  * When $N = 40$, $2^{40} \approx 10^{12}$ is way too slow.
  * **Trick:** Split input into two halves of size $N/2 = 20$. Generate all $2^{20} \approx 10^6$ subset sums for each half, sort the right half, and use **Binary Search (`lower_bound`)** or Two Pointers to combine! Reduces **$O(2^N) \to O(N \cdot 2^{N/2})$**.
* **Square Root Decomposition ($O(\sqrt{N})$ per query):**
  * Split array into $\lceil N / B \rceil$ blocks of size $B \approx \sqrt{N}$ and maintain block aggregates. Any `[l..r]` query touches $\le \sqrt{N}$ whole blocks + $< 2\sqrt{N}$ boundary elements.
* **Mo's Algorithm (Offline Range Queries — $O((N + Q)\sqrt{N})$):**
  * When range queries `[L, R]` have **no updates** (e.g., *"count distinct elements in `[L, R]`"*) and you can extend/shrink `[curL, curR]` by 1 element in $O(1)$:
  * Sort all queries by `(L / BLOCK_SIZE, R)` (using alternating zig-zag `R` order for cache speed) and slide `curL` / `curR` across queries!

---

## 8. Common Mistakes & Production Gotchas

1. **Negative Remainder in Modular Subtraction:** In C++/Java, `(a - b) % MOD` can be **negative**! Always write **`((a - b) % MOD + MOD) % MOD`**.
2. **32-Bit Shift Overflow (`1 << 35`):** In C++/Java, `1` is a 32-bit `int`, so `1 << k` is **undefined behavior** for `k >= 31`! Always write **`1LL << k`** (or `1L << k` in Java).
3. **Bitwise Operator Precedence Bug:** `==` binds tighter than `&`, `^`, `|`! Writing `if (mask & (1 << i) == 0)` evaluates `(1 << i) == 0` first! Always parenthesize: `if ((mask & (1 << i)) == 0)`.
4. **Segment Tree Array Size Too Small:** Allocating `2 * N` crashes on non-power-of-two $N$. Always allocate **`4 * N`** nodes.
5. **Fenwick Tree Index `0` Infinite Loop:** Calling `add(0, delta)` loops forever because `0 + (0 & 0) == 0`! Keep Fenwick Trees **strictly 1-based (`1..N`)**.
6. **Direct Modular Division (`(a / b) % MOD`):** Completely wrong mathematically—always multiply by `modInverse(b, MOD)`.

---

## 9. Quick Revision Cheat Sheet

| Topic / Structure | Core Operation Complexity | Key Rule / Mental Hook |
| :--- | :--- | :--- |
| **Trie / Bitwise Trie** | $O(L)$ / $O(32)$ per query | Share prefixes; Bitwise Trie picks opposite bit `1 - b` from MSB to LSB |
| **Fenwick Tree (BIT)** | $O(\log N)$ update & prefix sum | Strictly **1-based**; `i += i & -i` (update), `i -= i & -i` (query) |
| **Segment Tree + Lazy** | $O(\log N)$ range update & query | Allocate **`4 * N`**; push `lazy[node]` before descending |
| **Sparse Table** | $O(N\log N)$ build, **$O(1)$ query** | Static arrays + idempotent ops (`min`/`max`/`gcd`) only |
| **Binary Lifting (LCA)** | $O(N\log N)$ prep, $O(\log N)$ query | `up[u][j] = up[up[u][j-1]][j-1]`; equalize depths then jump from `LOG-1` |
| **Monotonic Stack / Deque** | **$O(N)$** amortized | Each element pushed & popped **at most once** |
| **Sieve / `binpow` / `nCr`** | $O(N\log\log N)$ / $O(\log E)$ / $O(1)$ query | Start sieve at `p*p` (`long long`); inverse via `a^(MOD-2) % MOD` |
| **Meet-in-the-Middle / Mo's** | $O(N \cdot 2^{N/2})$ / $O((N+Q)\sqrt{N})$ | Split $N \le 40$ into halves; Mo's sorts offline queries by `(L/√N, R)` |   

---  
---
# State Compression (The Log-Trick)

An optimization technique used to reduce $O(N^2)$ subarray problems down to $O(N \log M)$ or $O(N \log^2 M)$ when the subarray operation is **monotonic** and can only change $O(\log M)$ times.

---

## 1. When to Use It
Use this pattern when a problem asks about **all subarrays** and involves operations like:
* **Bitwise AND (`&`)** — monotonically non-increasing (`1` bits only turn to `0`)
* **Bitwise OR (`|`)** — monotonically non-decreasing (`0` bits only turn to `1`)
* **GCD** — monotonically non-increasing (divides by at least `2` on each drop)
* **LCM** — monotonically non-decreasing (multiplies by at least `2` on each jump, useful when capped at a target $K$)

---

## 2. Core Intuition
Instead of checking all $O(N^2)$ subarrays individually:
1. **Fix the right endpoint $R$** and iterate $R$ from $0$ to $N - 1$.
2. Maintain a compressed list `states` of `(value, count)` representing all subarrays ending at $R - 1$.
3. When moving to index $R$ (element `x = nums[R]`):
   * Update every previous state with `x`.
   * Add the new single-element subarray `[x]`.
   * **Compress:** Merge adjacent states that now have the exact same value by summing their `count`.

### Why No Hash Map Is Needed
Because the operations are **monotonic** as $L$ moves leftward from $R$ down to $0$, values can never bounce back up. Therefore, all subarrays producing the same value are guaranteed to be **contiguous** in the list—you only ever need to compare with `next_states.back()`.

---

## 3. Mathematical Proof (Upper Bound on States)

**Claim:** For an array with elements $\le 10^9$, there are at most **60 distinct `(AND, GCD)` pairs** among all subarrays ending at any fixed index $R$.

**Proof:**
Fix $R$ and move $L$ from $R$ down to $0$. Let $P_L = (A_L, G_L)$ be the `(AND, GCD)` of subarray `nums[L..R]`.

1. **Monotonicity (No Repeats):**
   $$A_{L-1} = A_L \ \& \ \text{nums}[L-1] \le A_L$$
   $$G_{L-1} = \gcd(G_L, \text{nums}[L-1]) \le G_L$$
   Since neither value can ever increase, once $P_L$ changes, it can never return to a previous pair:
   $$\text{Distinct pairs} = 1 + (\text{Number of steps where } P_{L-1} \ne P_L)$$

2. **Union Bound:**
   A pair changes only if $A_L$ drops, $G_L$ drops, or both:
   $$\text{Changes in } P_L \le (\text{Changes in } A_L) + (\text{Changes in } G_L)$$

3. **Bound on Bitwise AND Drops:**
   Since $\text{nums}[R] \le 10^9 < 2^{30}$, $A_R$ has at most $30$ set bits. Every strict drop $A_{L-1} < A_L$ turns off at least one `1`-bit. Thus, $A_L$ can drop at most **$30$ times**.

4. **Bound on GCD Drops:**
   Every strict drop $G_{L-1} < G_L$ means $G_{L-1}$ is a proper divisor of $G_L$, so $G_{L-1} \le \frac{G_L}{2}$. After $k$ drops:
   $$1 \le G_{\text{final}} \le \frac{G_R}{2^k} \implies 2^k \le 10^9 \implies k \le \lfloor \log_2(10^9) \rfloor = 29$$
   Thus, $G_L$ can drop at most **$29$ times**.

5. **Conclusion:**
   $$\text{Distinct pairs} \le 1 + 30 + 29 = 60 \quad \blacksquare$$

*(Even if $N = 10^5$, the list size can grow temporarily, but it is mathematically guaranteed to collide and compress before exceeding 60.)*

---

## 4. C++ Implementation (Subarrays with `AND == GCD`)

```cpp
#include <vector>
#include <numeric> // std::gcd

using namespace std;

class Solution {
    struct State {
        int a;       // Bitwise AND
        int g;       // GCD
        long long f; // Frequency (number of subarrays with this state)
    };

public:
    long long countSubarrays(vector<int>& nums) {
        long long res = 0;
        vector<State> states;

        for (int x : nums) {
            vector<State> ns;

            // 1. Extend all previous subarrays with x
            for (const auto& it : states) {
                int na = it.a & x;
                int ng = gcd(it.g, x);

                // Compress adjacent identical states
                if (!ns.empty() && ns.back().a == na && ns.back().g == ng) {
                    ns.back().f += it.f;
                } else {
                    ns.push_back({na, ng, it.f});
                }
            }

            // 2. Add the single-element subarray [x]
            if (!ns.empty() && ns.back().a == x && ns.back().g == x) {
                ns.back().f += 1;
            } else {
                ns.push_back({x, x, 1});
            }

            // 3. Accumulate valid subarrays ending at current index
            for (const auto& it : ns) {
                if (it.a == it.g) {
                    res += it.f;
                }
            }

            // 4. Carry compressed states to the next index
            states = move(ns);
        }

        return res;
    }
};
```

---

## 5. Complexity Analysis
* **Time Complexity:**
  * For **AND / OR** only: $O(N \log M)$
  * Involving **GCD**: $O(N \log^2 M)$ worst-case (at most $O(\log M)$ states per index, and each `gcd` takes $O(\log M)$), where $M = \max(\text{nums})$.
* **Space Complexity:** $O(\log M)$ to store `states` and `ns`.

---

## 6. Common Pitfalls
* **Integer Overflow:** Total subarrays can be $\frac{N(N+1)}{2} \approx 5 \times 10^9$ for $N = 10^5$. Always use `long long` for the result.
* **Forgetting State Update:** Always assign `states = move(ns)` at the end of the outer loop.
* **Wrong Variable in Update:** Make sure to compute `gcd(it.g, x)` and `it.a & x` using their respective fields.