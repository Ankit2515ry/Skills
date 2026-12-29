# Dynamic Programming — Complete Detailed Study Notes

> **Source Reference:** Aditya Verma — Dynamic Programming Complete Lecture Notes (50 Topics, 53 Pages)

---

## Table of Contents

1. [Dynamic Programming Foundations & Parent Patterns](#1-dynamic-programming-foundations--parent-patterns)
2. [0/1 Knapsack & Its 6 Variations](#2-01-knapsack--its-6-variations)
3. [Unbounded Knapsack & Its Variations](#3-unbounded-knapsack--its-variations)
4. [Longest Common Subsequence (LCS) & Its Variations](#4-longest-common-subsequence-lcs--its-variations)
5. [Matrix Chain Multiplication (MCM) & Its Variations](#5-matrix-chain-multiplication-mcm--its-variations)
6. [Dynamic Programming on Trees](#6-dynamic-programming-on-trees)

---

## 1. Dynamic Programming Foundations & Parent Patterns

### 1.1 What Is Dynamic Programming?
**Dynamic Programming (DP) = Enhanced Recursion (Recursion + Storage).** It is not merely "filling a table"; every DP solution starts from a recursive choice model and optimizes overlapping subproblems.

### 1.2 How to Identify a DP Problem
A problem is a DP candidate when **both** conditions hold:
1. **Choice (Overlapping Subproblems):** You have decisions to make (leading to **2 or more** recursive calls that repeatedly solve the same subproblems).
2. **Optimal Requested:** The problem asks for **maximum, minimum, largest, smallest, count of ways**, etc.

### 1.3 The 3-Step DP Workflow

```mermaid
flowchart LR
    R["1. Recursive Solution<br/>(Base Case + Choice Diagram)"] --> M["2. Memoization<br/>(Recursion + Table/Cache)<br/>Prevents Re-computation"]
    M --> T["3. Iterative Table (Real DP)<br/>(No Recursion Stack Overflow)"]
```

> **Terminology Note:** In Aditya Verma's playlist, the iterative DP table is called **"Top-Down DP"** (while in standard textbooks, Memoization is called *Top-Down* and Iterative Tabulation is called *Bottom-Up*). Both terms refer to the same two techniques: **Memoization (Recursive + Cache)** vs. **Iterative Table (Loop-based)**.

### 1.4 The 10 Parent DP Problems

| # | Parent Problem | Variations | Covered in These Notes |
| :---: | :--- | :---: | :---: |
| 1 | **0/1 Knapsack** | 6 | Yes |
| 2 | **Unbounded Knapsack** | 5 | Yes |
| 3 | **Fibonacci** | 7 | — |
| 4 | **Longest Common Subsequence (LCS)** | 15 | Yes |
| 5 | **Longest Increasing Subsequence (LIS)** | 10 | — |
| 6 | **Kadane's Algorithm** | 6 | — |
| 7 | **Matrix Chain Multiplication (MCM)** | 7 | Yes |
| 8 | **DP on Trees** | 4 | Yes |
| 9 | **DP on Grids** | 14 | — |
| 10 | **Others** | 5 | — |

---

## 2. 0/1 Knapsack & Its 6 Variations

### 2.1 Types of Knapsack Problems

```mermaid
flowchart TD
    K["Knapsack Problems"] --> FK["Fractional Knapsack<br/>(Greedy — fractions allowed)"]
    K --> ZOK["0/1 Knapsack<br/>(DP — take 0 or 1 time)"]
    K --> UK["Unbounded Knapsack<br/>(DP — unlimited occurrences)"]
    ZOK --> V1["1. Subset Sum"]
    ZOK --> V2["2. Equal Sum Partition"]
    ZOK --> V3["3. Count of Subset Sum"]
    ZOK --> V4["4. Min Subset Sum Difference"]
    ZOK --> V5["5. Count Subsets with Given Diff"]
    ZOK --> V6["6. Target Sum"]
```

### 2.2 0/1 Knapsack — Problem & Choice Diagram
Given `n` items with weights `wt[]`, values `val[]`, and knapsack capacity `W`, maximize total profit without exceeding `W` (each item can be included at most once).
* **Example:** `wt[] = {1, 3, 4, 5}`, `val[] = {1, 4, 5, 7}`, `W = 7`.

```mermaid
flowchart TD
    I["Item wt[n-1] vs Capacity W"]
    I -->|"wt[n-1] <= W"| C1["Two Choices (take max)"]
    I -->|"wt[n-1] > W"| C2["Exclude Item<br/>knapsack(W, n-1)"]
    C1 --> INC["Include:<br/>val[n-1] + knapsack(W - wt[n-1], n-1)"]
    C1 --> EXC["Exclude:<br/>knapsack(W, n-1)"]
```

#### Step 1: Recursive Solution — $O(2^n)$
* **Base Case Rule:** Think of the **smallest valid input** $\implies$ `n == 0` (0 items) or `W == 0` (0 capacity) returns `0`.

```cpp
int knapsack(int wt[], int val[], int W, int n) {
    if (n == 0 || W == 0) return 0;

    if (wt[n - 1] <= W) {
        return max(
            val[n - 1] + knapsack(wt, val, W - wt[n - 1], n - 1),
            knapsack(wt, val, W, n - 1)
        );
    } else {
        return knapsack(wt, val, W, n - 1);
    }
}
```

#### Step 2: Memoization — $O(n \cdot W)$
Build a matrix `t[n+1][W+1]` solely for the **variables that change** in recursive calls (`n` and `W`), initialized to `-1`.

```cpp
static int t[102][1002]; // Initialize via memset(t, -1, sizeof(t));

int knapsackMemo(int wt[], int val[], int W, int n) {
    if (n == 0 || W == 0) return 0;
    if (t[n][W] != -1) return t[n][W];

    if (wt[n - 1] <= W) {
        return t[n][W] = max(
            val[n - 1] + knapsackMemo(wt, val, W - wt[n - 1], n - 1),
            knapsackMemo(wt, val, W, n - 1)
        );
    } else {
        return t[n][W] = knapsackMemo(wt, val, W, n - 1);
    }
}
```

#### Step 3: Iterative DP Table (Eliminates Stack Overflow) — $O(n \cdot W)$
* **Step 3a (Initialization):** Recursive base condition (`n == 0 || W == 0` $\to 0$) becomes row `0` and column `0` initialized to `0`.
* **Step 3b (Iterative Transition):** Replace `n` with `i` and `W` with `j`. Cell `t[i][j]` holds the optimal answer for the first `i` items and capacity `j`.

```cpp
int knapsackDP(int wt[], int val[], int W, int n) {
    int t[n + 1][W + 1];
    // 1. Initialization
    for (int i = 0; i <= n; i++) {
        for (int j = 0; j <= W; j++) {
            if (i == 0 || j == 0) t[i][j] = 0;
        }
    }
    // 2. Choice Diagram -> Nested Loops
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= W; j++) {
            if (wt[i - 1] <= j)
                t[i][j] = max(val[i - 1] + t[i - 1][j - wt[i - 1]], t[i - 1][j]);
            else
                t[i][j] = t[i - 1][j];
        }
    }
    return t[n][W];
}
```

---

### 2.3 Variation 1: Subset Sum Problem
* **Problem:** Given `arr[] = {2, 3, 7, 8, 10}` and `sum = 11`, return `true` if any subset sums to `11` (e.g., `{3, 8}`).
* **Knapsack Mapping:** `arr[]` $\to$ `wt[]`, `sum` $\to$ `W`, `val[]` omitted.
* **Initialization:** `t[0][0..sum] = false`, `t[0..n][0] = true` (empty subset always achieves sum `0`).
* **Code Change:** Replace `max` with `||`.

```cpp
bool subsetSum(int arr[], int n, int sum) {
    bool t[n + 1][sum + 1];
    for (int j = 0; j <= sum; j++) t[0][j] = false;
    for (int i = 0; i <= n; i++)   t[i][0] = true;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= sum; j++) {
            if (arr[i - 1] <= j)
                t[i][j] = t[i - 1][j - arr[i - 1]] || t[i - 1][j];
            else
                t[i][j] = t[i - 1][j];
        }
    }
    return t[n][sum];
}
```

---

### 2.4 Variation 2: Equal Sum Partition Problem
* **Problem:** Can `arr[] = {1, 5, 11, 5}` be split into two subsets of equal sum? (`{1, 5, 5}` and `{11}` $\to$ `true`).
* **Logic:** Total sum must be **even**. If odd, equal partition is impossible (`false`); if even, check `subsetSum(arr, n, totalSum / 2)`.

```cpp
bool equalSumPartition(int arr[], int n) {
    int sum = 0;
    for (int i = 0; i < n; i++) sum += arr[i];
    if (sum % 2 != 0) return false;
    return subsetSum(arr, n, sum / 2);
}
```

---

### 2.5 Variation 3: Count of Subsets with a Given Sum
* **Problem:** `arr[] = {2, 3, 5, 6, 8, 10}`, `sum = 10` $\to$ Output: `3` (`{2,8}`, `{2,3,5}`, `{10}`).
* **Code Change from Subset Sum:** Return type `int`, initialize row 0 to `0` and col 0 to `1`, replace `||` with `+`.

```cpp
int countSubsetSum(int arr[], int n, int sum) {
    int t[n + 1][sum + 1];
    for (int j = 0; j <= sum; j++) t[0][j] = 0;
    for (int i = 0; i <= n; i++)   t[i][0] = 1;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= sum; j++) {
            if (arr[i - 1] <= j)
                t[i][j] = t[i - 1][j - arr[i - 1]] + t[i - 1][j];
            else
                t[i][j] = t[i - 1][j];
        }
    }
    return t[n][sum];
}
```

---

### 2.6 Variation 4: Minimum Subset Sum Difference
* **Problem:** Partition `arr[] = {1, 6, 11, 5}` into two subsets $S_1, S_2$ minimizing $|S_1 - S_2|$ $\to$ Output: `1`.
* **Mathematical Reduction:**
  Let $\text{Range} = \sum \text{arr}$. Since $S_2 = \text{Range} - S_1$, assuming $S_1 \le \lfloor \text{Range}/2 \rfloor$:
  $$\min |S_2 - S_1| = \min (\text{Range} - 2 S_1)$$
* **Algorithm:** Run `subsetSum(arr, n, Range)`. The last row `t[n][0 .. Range/2]` tells us every achievable sum $S_1$ in the first half. Pick the largest achievable $S_1$ (or take `min(Range - 2 * v[i])` over all `true` entries `v`).

```cpp
int minSubsetSumDiff(int arr[], int n) {
    int range = 0;
    for (int i = 0; i < n; i++) range += arr[i];

    bool t[n + 1][range + 1];
    for (int j = 0; j <= range; j++) t[0][j] = false;
    for (int i = 0; i <= n; i++)     t[i][0] = true;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= range; j++) {
            if (arr[i - 1] <= j)
                t[i][j] = t[i - 1][j - arr[i - 1]] || t[i - 1][j];
            else
                t[i][j] = t[i - 1][j];
        }
    }

    int mn = INT_MAX;
    for (int j = 0; j <= range / 2; j++) {
        if (t[n][j]) mn = min(mn, range - 2 * j);
    }
    return mn;
}
```

---

### 2.7 Variation 5: Count Number of Subsets with a Given Difference
* **Problem:** `arr[] = {1, 1, 2, 3}`, `diff = 1` $\to$ Output: `3`.
* **Mathematical Reduction:**
  $$\begin{aligned}
  \text{sum}(S_1) - \text{sum}(S_2) &= \text{diff} \\
  \text{sum}(S_1) + \text{sum}(S_2) &= \text{sum}(\text{arr}) \\
  \implies \text{sum}(S_1) &= \frac{\text{diff} + \text{sum}(\text{arr})}{2}
  \end{aligned}$$
* **Solution:** Return `countSubsetSum(arr, n, (diff + sum) / 2)` (returns `0` if `diff + sum` is odd or `diff > sum`).

### 2.8 Variation 6: Target Sum
* **Problem:** Assign `+` or `-` before every element of `arr[] = {1, 1, 2, 3}` so the expression equals `target = 1` (e.g., `+1 - 1 - 2 + 3 = 1`).
* **Reduction:** Group all `+` elements into $S_1$ and all `-` elements into $S_2$. Then $S_1 - S_2 = \text{target}$.
* **Result:** **Exact same problem** as *Count Number of Subsets with a Given Difference*!

---

## 3. Unbounded Knapsack & Its Variations

### 3.1 Unbounded Knapsack — Core Difference from 0/1 Knapsack
Each item can be picked **any number of times**.
* If an item is **excluded**, it is permanently processed $\to$ `t[i - 1][j]`.
* If an item is **included**, it remains available to be picked again $\to$ **`t[i][j - wt[i - 1]]`** (stays at row `i`, **not** `i - 1`).

```cpp
// Unbounded Knapsack — O(n * W)
for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= W; j++) {
        if (wt[i - 1] <= j)
            t[i][j] = max(val[i - 1] + t[i][j - wt[i - 1]], t[i - 1][j]);
        else
            t[i][j] = t[i - 1][j];
    }
}
```

### 3.2 Rod Cutting Problem
* **Problem:** Rod of length `N = 8`, cut lengths `length[] = {1..8}`, `price[] = {1, 5, 8, 9, 10, 17, 17, 20}`. Maximize revenue (pieces of the same length can repeat).
* **Mapping:** 100% identical to Unbounded Knapsack (`length[]` $\to$ `wt[]`, `price[]` $\to$ `val[]`, `N` $\to$ `W`).

### 3.3 Coin Change I — Maximum Number of Ways
* **Problem:** `coin[] = {1, 2, 3}`, `sum = 5` $\to$ Output: `5` ways (`{2,3}`, `{1,2,2}`, `{1,1,3}`, `{1,1,1,2}`, `{1,1,1,1,1}`).
* **Mapping:** Unbounded version of *Count of Subset Sum*.

```cpp
int coinChangeWays(int coin[], int n, int sum) {
    int t[n + 1][sum + 1];
    for (int j = 0; j <= sum; j++) t[0][j] = 0;
    for (int i = 0; i <= n; i++)   t[i][0] = 1;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= sum; j++) {
            if (coin[i - 1] <= j)
                t[i][j] = t[i][j - coin[i - 1]] + t[i - 1][j];
            else
                t[i][j] = t[i - 1][j];
        }
    }
    return t[n][sum];
}
```

### 3.4 Coin Change II — Minimum Number of Coins
* **Problem:** `coin[] = {1, 2, 3}`, `sum = 5` $\to$ Output: `2` (`2 + 3`).
* **Special 2-Row Initialization:**
  * Use `INT_MAX - 1` (instead of `INT_MAX`) to represent $\infty$ so `1 + INT_MAX - 1` does **not overflow** signed `int`.
  * **Row 0 (`i = 0`):** `t[0][j] = INT_MAX - 1` (infinite coins needed to form any sum with 0 coins).
  * **Col 0 (`j = 0, i >= 1`):** `t[i][0] = 0` (0 coins needed for sum 0).
  * **Row 1 (`i = 1`):** If `j % coin[0] == 0`, `t[1][j] = j / coin[0]`, else `INT_MAX - 1`.

```cpp
int minCoins(int coin[], int n, int sum) {
    int t[n + 1][sum + 1];
    for (int j = 0; j <= sum; j++) t[0][j] = INT_MAX - 1;
    for (int i = 1; i <= n; i++)   t[i][0] = 0;

    // Initialize 2nd row (using only coin[0])
    for (int j = 1; j <= sum; j++) {
        if (j % coin[0] == 0) t[1][j] = j / coin[0];
        else                  t[1][j] = INT_MAX - 1;
    }

    for (int i = 2; i <= n; i++) {
        for (int j = 1; j <= sum; j++) {
            if (coin[i - 1] <= j)
                t[i][j] = min(1 + t[i][j - coin[i - 1]], t[i - 1][j]);
            else
                t[i][j] = t[i - 1][j];
        }
    }
    return t[n][sum];
}
```

---

## 4. Longest Common Subsequence (LCS) & Its Variations

### 4.1 LCS Family Tree (14 Classic Variations)

```mermaid
flowchart TD
    LCS["LCS (Parent Problem)"]
    LCS --> S1["Longest Common Substring<br/>(Reset to 0 on mismatch)"]
    LCS --> S2["Print LCS<br/>(Backtrack DP Table)"]
    LCS --> S3["Shortest Common Supersequence<br/>(m + n - LCS) & Print SCS"]
    LCS --> S4["Min Insert/Delete a → b<br/>(Del: m-LCS, Ins: n-LCS)"]
    LCS --> S5["Longest Repeating Subsequence<br/>(LCS(s, s) with i != j)"]
    LCS --> S6["Sequence Pattern Matching<br/>(LCS(a, b) == |a|)"]
    LCS --> LPS["Longest Palindromic Subsequence<br/>LPS(s) = LCS(s, reverse(s))"]
    LPS --> P1["Min Deletions for Palindrome<br/>|s| - LPS(s)"]
    LPS --> P2["Min Insertions for Palindrome<br/>|s| - LPS(s)"]
```

### 4.2 LCS — Recursive, Memoized & Iterative DP
* **Substring** = contiguous; **Subsequence** = non-contiguous (order preserved).
* **Base Case:** `n == 0 || m == 0` $\implies$ `0`.
* **Choice Diagram:**
  * If `X[n-1] == Y[m-1]`: `1 + LCS(X, Y, n-1, m-1)`.
  * Else: `max(LCS(X, Y, n-1, m), LCS(X, Y, n, m-1))`.

```cpp
// Memoization: static int t[1001][1001]; memset(t, -1, sizeof(t));
int lcsMemo(string &X, string &Y, int n, int m) {
    if (n == 0 || m == 0) return 0;
    if (t[n][m] != -1) return t[n][m];
    if (X[n - 1] == Y[m - 1])
        return t[n][m] = 1 + lcsMemo(X, Y, n - 1, m - 1);
    else
        return t[n][m] = max(lcsMemo(X, Y, n - 1, m), lcsMemo(X, Y, n, m - 1));
}

// Iterative DP Table — Time & Space: O(n * m)
int lcsDP(string X, string Y, int n, int m) {
    int t[n + 1][m + 1];
    for (int i = 0; i <= n; i++) t[i][0] = 0;
    for (int j = 0; j <= m; j++) t[0][j] = 0;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (X[i - 1] == Y[j - 1])
                t[i][j] = 1 + t[i - 1][j - 1];
            else
                t[i][j] = max(t[i - 1][j], t[i][j - 1]);
        }
    }
    return t[n][m];
}
```

### 4.3 Longest Common Substring
Must be **contiguous**. On mismatch, continuity breaks so **reset to `0`**; track the global `maxLen` across the entire table.

```cpp
int lcSubstring(string X, string Y, int n, int m) {
    int t[n + 1][m + 1], maxLen = 0;
    for (int i = 0; i <= n; i++) t[i][0] = 0;
    for (int j = 0; j <= m; j++) t[0][j] = 0;

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (X[i - 1] == Y[j - 1]) {
                t[i][j] = 1 + t[i - 1][j - 1];
                maxLen = max(maxLen, t[i][j]);
            } else {
                t[i][j] = 0; // Reset on mismatch
            }
        }
    }
    return maxLen;
}
```

### 4.4 Printing LCS vs. Printing Shortest Common Supersequence (SCS)

```cpp
// 1. Print LCS (after filling LCS table t[n+1][m+1])
string printLCS(string X, string Y, int n, int m, vector<vector<int>> &t) {
    int i = n, j = m;
    string ans = "";
    while (i > 0 && j > 0) {
        if (X[i - 1] == Y[j - 1]) {
            ans.push_back(X[i - 1]);
            i--; j--;
        } else if (t[i - 1][j] > t[i][j - 1]) {
            i--;
        } else {
            j--;
        }
    }
    reverse(ans.begin(), ans.end());
    return ans;
}

// 2. Print Shortest Common Supersequence (SCS)
string printSCS(string X, string Y, int n, int m, vector<vector<int>> &t) {
    int i = n, j = m;
    string ans = "";
    while (i > 0 && j > 0) {
        if (X[i - 1] == Y[j - 1]) {
            ans.push_back(X[i - 1]); // Common char added ONCE
            i--; j--;
        } else if (t[i - 1][j] > t[i][j -