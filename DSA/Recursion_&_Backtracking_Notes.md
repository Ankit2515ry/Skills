# Recursion & Backtracking — Complete Detailed Study & Production Notes

> **Category:** `DSA`  
> **Source Reference:** Pepcoding (Sumeet Malik) — Recursion & Backtracking Complete Lecture Notes (53 Topics — enriched with complexity analysis, duplicate handling, O(1) N-Queens optimization, gotchas, and cheat sheet)

---

## 0. Quick Overview (What & Why in Production)
* **What it is:** Recursion solves a problem by breaking it into smaller self-similar subproblems on the call stack; Backtracking adds **choice + undo** to explore all valid configurations without storing every branch at once.
* **Why it matters in production:** Underpins tree/JSON/DOM traversal, filesystem walkers, regex & parser engines, constraint solvers (scheduling, Sudoku/N-Queens), and combinatorial search—while knowing when to switch from recursion to iteration avoids stack-overflow crashes and out-of-memory failures.

---

## Table of Contents

1. [Foundations of Recursion (PMI, HLT & LLT)](#1-foundations-of-recursion-pmi-hlt--llt)
2. [Basic Recursion Problems & Euler Tree](#2-basic-recursion-problems--euler-tree)
3. [Recursion in Arrays](#3-recursion-in-arrays)
4. [Recursion with ArrayLists ("Get" Pattern — Bottom-Up)](#4-recursion-with-arraylists-get-pattern--bottom-up)
5. [Recursion on the Way Up ("Print" Pattern — Top-Down)](#5-recursion-on-the-way-up-print-pattern--top-down)
6. [Recursion Backtracking](#6-recursion-backtracking)
7. [Duplicate Handling, Performance Gotchas & Quick Revision Cheat Sheet](#7-duplicate-handling-performance-gotchas--quick-revision-cheat-sheet)

---

## 1. Foundations of Recursion (PMI, HLT & LLT)

### 1.1 Function & Principle of Mathematical Induction (PMI)
A function maps an input to an output (e.g., $f(x) = x^2 \implies f(2) = 4$). Recursion works on the exact same logic as the **Principle of Mathematical Induction (PMI)**.

#### Proof Example: $\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$
1. **Base Case ($n = 1$):**
   $$\text{LHS} = \sum_{i=1}^{1} i = 1, \quad \text{RHS} = \frac{1(1+1)}{2} = 1 \quad (\text{True})$$
2. **Induction Hypothesis (Faith):** Assume the formula holds true for $n = k$:
   $$\sum_{i=1}^{k} i = \frac{k(k+1)}{2}$$
3. **Inductive Step (Meet Expectation using Faith for $n = k + 1$):**
   $$\sum_{i=1}^{k+1} i = \left(\sum_{i=1}^{k} i\right) + (k + 1) = \frac{k(k+1)}{2} + \frac{2(k+1)}{2} = \frac{(k+1)(k+2)}{2} = \text{RHS}$$

### 1.2 High-Level Thinking (HLT) vs. Low-Level Thinking (LLT)
To write bug-free recursive code without getting confused:

* **High-Level Thinking (HLT) — Writing the Logic:**
  1. **Expectation:** Define what the function `f(n)` is expected to do.
  2. **Faith:** Blindly trust that `f(n - 1)` already knows how to solve the smaller problem.
  3. **Meet Expectation with Faith:** Write the link between `f(n)` and `f(n - 1)`.
* **Low-Level Thinking (LLT) — Dry Run & Base Case:**
  1. Trace the **Call Stack** to see how stack frames grow and shrink.
  2. Identify the exact **Base Case** where recursion must terminate.

### 1.3 Recursion Motion on the Call Stack
> **Golden Rule:**
> * Code written **above** the recursive call executes while going **UP** the call stack (as frames are pushed).
> * Code written **below** the recursive call executes while coming **DOWN** the call stack (as frames are popped).

```mermaid
flowchart TB
    subgraph GoingUp["Going UP the Stack (Pre-Area: Before Call)"]
        direction BT
        U1["PDI(3): print 3"] --> U2["PDI(2): print 2"] --> U3["PDI(1): print 1"] --> Base["PDI(0): Base Case (return)"]
    end
    subgraph GoingDown["Coming DOWN the Stack (Post-Area: After Call)"]
        direction TB
        Base2["Return from PDI(0)"] --> D1["PDI(1): print 1"] --> D2["PDI(2): print 2"] --> D3["PDI(3): print 3"]
    end
    GoingUp --> GoingDown
```

---

## 2. Basic Recursion Problems & Euler Tree

### 2.1 Print Decreasing, Print Increasing & Print Decreasing-Increasing
* **Print Decreasing (`PD(n)`):** Print `n` **before** calling `PD(n - 1)`.
* **Print Increasing (`PI(n)`):** Print `n` **after** calling `PI(n - 1)`.
* **Print Decreasing-Increasing (`PDI(n)`):** Print `n` both **before and after** calling `PDI(n - 1)`.

```java
// Print Decreasing-Increasing: for n = 3 -> 3 2 1 1 2 3
public static void pdi(int n) {
    if (n == 0) return;          // Base Case
    System.out.println(n);       // Runs going UP the stack
    pdi(n - 1);                  // Recursive Call
    System.out.println(n);       // Runs coming DOWN the stack
}
```

### 2.2 Factorial
* **Expectation:** $f(5) = 5 \times 4 \times 3 \times 2 \times 1$
* **Faith:** $f(4) = 4 \times 3 \times 2 \times 1$
* **Link:** $f(n) = n \times f(n - 1)$, Base case: $f(0) = 1$.

```java
public static int factorial(int n) {
    if (n == 0) return 1;
    int fnm1 = factorial(n - 1);
    return n * fnm1;
}
```

### 2.3 Power — Linear vs. Logarithmic

#### Approach 1: Linear Power — $O(n)$
$$P(x, n) = x \cdot P(x, n - 1)$$

```java
public static int powerLinear(int x, int n) {
    if (n == 0) return 1;
    return x * powerLinear(x, n - 1);
}
```

#### Approach 2: Logarithmic Power — $O(\log n)$
$$x^n = \begin{cases} x^{n/2} \cdot x^{n/2} & \text{if } n \text{ is even} \\ x^{n/2} \cdot x^{n/2} \cdot x & \text{if } n \text{ is odd} \end{cases}$$

*Example:* $P(x, 1024) = P(x, 512) \times P(x, 512)$; $P(x, 1023) = P(x, 511) \times P(x, 511) \times x$.

**Time Complexity Proof:** The exponent follows a geometric progression $n, \frac{n}{2}, \frac{n}{4}, \dots, 1$ with $a = n, r = \frac{1}{2}$:
$$a_k = a \cdot r^{k-1} = n \left(\frac{1}{2}\right)^{k-1} = 1 \implies n = 2^{k-1} \implies k - 1 = \log_2 n \implies O(\log n)$$

```java
public static int powerLog(int x, int n) {
    if (n == 0) return 1;
    int xpnb2 = powerLog(x, n / 2); // Call ONCE (calling twice turns O(log n) into O(n)!)
    int xn = xpnb2 * xpnb2;
    if (n % 2 == 1) xn = xn * x;
    return xn;
}
```
> **Trap:** Writing `powerLog(x, n/2) * powerLog(x, n/2)` makes **2 recursive calls** ($T(n) = 2T(n/2) + 1 = \mathbf{O(n)}$), completely destroying the $O(\log n)$ speedup! (In production, also use `long` or modular `% MOD` to avoid integer overflow, and handle negative exponents via `1.0 / pow(x, -n)`.)

### 2.4 Print Zig-Zag (2 Recursive Calls & Euler Tree)
When a function makes **two** recursive calls, execution divides into **three regions**: **Pre** (before left call), **In** (between left and right calls), and **Post** (after right call).

```java
// For n = 2 -> Output: 2 1 1 1 2 1 1 1 2
public static void pzz(int n) {
    if (n == 0) return;
    System.out.print(n + " "); // Pre-area
    pzz(n - 1);                // Left call
    System.out.print(n + " "); // In-area
    pzz(n - 1);                // Right call
    System.out.print(n + " "); // Post-area
}
```

```mermaid
graph TD
    N2["pzz(2)<br/>Pre: 2 | In: 2 | Post: 2"]
    N2 -->|"Left Call"| L1["pzz(1)<br/>Pre: 1 | In: 1 | Post: 1"]
    N2 -->|"Right Call"| R1["pzz(1)<br/>Pre: 1 | In: 1 | Post: 1"]
    L1 --> L0a["pzz(0)"]
    L1 --> L0b["pzz(0)"]
    R1 --> R0a["pzz(0)"]
    R1 --> R0b["pzz(0)"]
```

### 2.5 Tower of Hanoi (TOH)
Move $n$ disks from source tower `t1` to destination tower `t2` using helper tower `t3` (never place a larger disk on a smaller disk).
* **Faith 1:** Move top $n-1$ disks from `t1` $\to$ `t3` using `t2`.
* **In-Order Work:** Print moving disk `n` from `t1` $\to$ `t2`.
* **Faith 2:** Move $n-1$ disks from `t3` $\to$ `t2` using `t1`.
* **Time Complexity:** $O(2^n)$ ($2^n - 1$ moves).

```java
public static void toh(int n, int t1id, int t2id, int t3id) {
    if (n == 0) return;
    toh(n - 1, t1id, t3id, t2id);                          // Left call (n-1: t1 -> t3)
    System.out.println(n + "[" + t1id + " -> " + t2id + "]"); // In-order move of nth disk
    toh(n - 1, t3id, t2id, t1id);                          // Right call (n-1: t3 -> t2)
}
```

---

## 3. Recursion in Arrays

### 3.1 Display Array & Display Array in Reverse
* **Display Forward:** Print `arr[idx]` **before** recursing to `idx + 1`.
* **Display Reverse:** Print `arr[idx]` **after** recursing to `idx + 1`.

```java
public static void displayArr(int[] arr, int idx) {
    if (idx == arr.length) return;
    System.out.println(arr[idx]);   // Forward (going up)
    displayArr(arr, idx + 1);
}

public static void displayArrReverse(int[] arr, int idx) {
    if (idx == arr.length) return;
    displayArrReverse(arr, idx + 1);
    System.out.println(arr[idx]);   // Reverse (coming down)
}
```

### 3.2 Maximum of an Array
* **Faith:** `maxOfArray(arr, idx + 1)` returns the max from `idx + 1` to end.
* **Meet Expectation:** Compare `arr[idx]` with `misa` (max in smaller array).

```java
public static int maxOfArray(int[] arr, int idx) {
    if (idx == arr.length - 1) return arr[idx];
    int misa = maxOfArray(arr, idx + 1);
    return Math.max(arr[idx], misa);
}
```

### 3.3 First Index, Last Index & All Indices of Occurrence

| Problem | Comparison Timing | Base Case Return | Key Idea |
| :--- | :--- | :--- | :--- |
| **First Index** | **Before** recursive call (going up) | `-1` | Return `idx` immediately when `arr[idx] == x` (avoids unnecessary deeper calls) |
| **Last Index** | **After** recursive call (coming down) | `-1` | Recurse to the end first; only check `arr[idx] == x` if deeper call returned `-1` |
| **All Indices** | **Both** ways (count up, fill down) | `new int[fsf]` | Increment `fsf` (found so far) going up; allocate exact-size array at base case; populate indices coming down |

```java
// 1. First Index of Occurrence
public static int firstIndex(int[] arr, int idx, int x) {
    if (idx == arr.length) return -1;
    if (arr[idx] == x) return idx;         // Check on the way UP
    return firstIndex(arr, idx + 1, x);
}

// 2. Last Index of Occurrence
public static int lastIndex(int[] arr, int idx, int x) {
    if (idx == arr.length) return -1;
    int liisa = lastIndex(arr, idx + 1, x); // Recurse first
    if (liisa != -1) return liisa;          // Already found deeper
    return (arr[idx] == x) ? idx : -1;      // Check on the way DOWN
}

// 3. All Indices in Array (fsf = found so far)
public static int[] allIndices(int[] arr, int x, int idx, int fsf) {
    if (idx == arr.length) return new int[fsf]; // Allocate array at peak of stack
    if (arr[idx] == x) {
        int[] iarr = allIndices(arr, x, idx + 1, fsf + 1);
        iarr[fsf] = idx;                        // Fill index on the way DOWN
        return iarr;
    } else {
        return allIndices(arr, x, idx + 1, fsf);
    }
}
```

---

## 4. Recursion with ArrayLists ("Get" Pattern — Bottom-Up)

In the **"Get" Pattern**, recursive calls return an `ArrayList<String>` (C++ `vector<string>`) representing all valid answers for the subproblem, and the current frame builds a larger list from it.

### 4.1 Get Subsequence
* **Subsequence vs. Substring:**
  * For a string of length $n$: **Subsequences** $= 2^n$ (need not be contiguous, preserves order); **Substrings** $= \frac{n(n+1)}{2}$ (must be contiguous).
* **Faith:** `gss("bc")` $\to$ `["", "c", "b", "bc"]`.
* **Meet Expectation:** For each string in `rres`, add `"" + str` (exclude `'a'`) and `"a" + str` (include `'a'`).

```java
public static ArrayList<String> gss(String str) {
    if (str.length() == 0) {
        ArrayList<String> bres = new ArrayList<>();
        bres.add(""); // Empty string has 1 subsequence: ""
        return bres;
    }
    char ch = str.charAt(0);
    String ros = str.substring(1);
    ArrayList<String> rres = gss(ros);

    ArrayList<String> mres = new ArrayList<>();
    for (String rstr : rres) mres.add("" + rstr);
    for (String rstr : rres) mres.add(ch + rstr);
    return mres;
}
```

### 4.2 Get Keypad Combination (KPC)
Given a digit string (e.g., `"678"`), return all possible letter combinations using a classic keypad map (`codes[0..9]`).

```java
static String[] codes = {".;", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tu", "vwx", "yz"};

public static ArrayList<String> getKPC(String str) {
    if (str.length() == 0) {
        ArrayList<String> bres = new ArrayList<>();
        bres.add("");
        return bres;
    }
    char ch = str.charAt(0);
    String ros = str.substring(1);
    ArrayList<String> rres = getKPC(ros);

    ArrayList<String> mres = new ArrayList<>();
    String codeForCh = codes[ch - '0'];
    for (int i = 0; i < codeForCh.length(); i++) {
        char chcode = codeForCh.charAt(i);
        for (String rstr : rres) {
            mres.add(chcode + rstr);
        }
    }
    return mres;
}
```

### 4.3 Get Stairs Path
Stand on stair $n$ and reach stair $0$ taking jumps of size `1`, `2`, or `3`.
$$f(n) = \Big\{ \text{"1"} + f(n-1),\ \text{"2"} + f(n-2),\ \text{"3"} + f(n-3) \Big\}$$
* **Crucial Base Case Distinction:**
  * $n == 0 \implies$ return `[""]` (**1 valid path**: don't move).
  * $n < 0 \implies$ return `[]` (**0 valid paths**: fell underground).

```java
public static ArrayList<String> getStairPaths(int n) {
    if (n == 0) {
        ArrayList<String> bres = new ArrayList<>();
        bres.add("");
        return bres;
    } else if (n < 0) {
        return new ArrayList<>();
    }
    ArrayList<String> paths1 = getStairPaths(n - 1);
    ArrayList<String> paths2 = getStairPaths(n - 2);
    ArrayList<String> paths3 = getStairPaths(n - 3);
    ArrayList<String> paths = new ArrayList<>();

    for (String p : paths1) paths.add("1" + p);
    for (String p : paths2) paths.add("2" + p);
    for (String p : paths3) paths.add("3" + p);
    return paths;
}
```

### 4.4 Get Maze Paths (1-Step Horizontal `h` & Vertical `v`)
Travel from `(sr, sc)` to `(dr, dc)` moving 1 step right (`h`) or 1 step down (`v`).

```java
public static ArrayList<String> getMazePaths(int sr, int sc, int dr, int dc) {
    if (sr == dr && sc == dc) {
        ArrayList<String> bres = new ArrayList<>();
        bres.add("");
        return bres;
    }
    ArrayList<String> hpaths = new ArrayList<>();
    ArrayList<String> vpaths = new ArrayList<>();

    if (sc < dc) hpaths = getMazePaths(sr, sc + 1, dr, dc);
    if (sr < dr) vpaths = getMazePaths(sr + 1, sc, dr, dc);

    ArrayList<String> paths = new ArrayList<>();
    for (String hp : hpaths) paths.add("h" + hp);
    for (String vp : vpaths) paths.add("v" + vp);
    return paths;
}
```

### 4.5 Get Maze Paths with Jumps (Horizontal, Vertical & Diagonal)
Combines Stair Paths + Maze Paths: from `(sr, sc)`, jump `ms` steps horizontally (`h1, h2...`), vertically (`v1, v2...`), or diagonally (`d1, d2...`) while staying within matrix bounds.

```java
public static ArrayList<String> getMazePathsWithJumps(int sr, int sc, int dr, int dc) {
    if (sr == dr && sc == dc) {
        ArrayList<String> bres = new ArrayList<>();
        bres.add("");
        return bres;
    }
    ArrayList<String> paths = new ArrayList<>();

    // Horizontal jumps
    for (int ms = 1; ms <= dc - sc; ms++) {
        for (String hp : getMazePathsWithJumps(sr, sc + ms, dr, dc))
            paths.add("h" + ms + hp);
    }
    // Vertical jumps
    for (int ms = 1; ms <= dr - sr; ms++) {
        for (String vp : getMazePathsWithJumps(sr + ms, sc, dr, dc))
            paths.add("v" + ms + vp);
    }
    // Diagonal jumps
    for (int ms = 1; ms <= dr - sr && ms <= dc - sc; ms++) {
        for (String dp : getMazePathsWithJumps(sr + ms, sc + ms, dr, dc))
            paths.add("d" + ms + dp);
    }
    return paths;
}
```

---

## 5. Recursion on the Way Up ("Print" Pattern — Top-Down)

### 5.1 Why Switch from "Get" to "Print"? (Memory Explosion Math)
For a string of length $n$:
* Total subsequences $= 2^n$, forming $\frac{2^n}{2} = 2^{n-1}$ complementary pairs (each pair sums to length $n$, e.g., `""` + `"abc"`, `"a"` + `"bc"`).
* Total characters stored in `ArrayList`:
  $$\text{Total Characters} = 2^{n-1} \cdot n$$
* For $n = 31$: $2^{30} \times 31 \text{ bytes} \approx \mathbf{31\text{ GB of RAM}}$ (causes `OutOfMemoryError`).
* **Solution ("Print" Pattern — Levels & Options):** Do **not** store all answers in an `ArrayList`. Pass the partial answer (`ans` / `psf`) **down** as a parameter and print at the base case. Only the current root-to-leaf path exists in memory $\implies$ **$O(n)$ Stack Space**.

```mermaid
graph TD
    Root["ques: abc | ans: ''"]
    Root -->|"Include a"| L1["bc | a"]
    Root -->|"Exclude a"| R1["bc | ''"]
    L1 -->|"Include b"| L2["c | ab"]
    L1 -->|"Exclude b"| R2["c | a"]
    R1 -->|"Include b"| L3["c | b"]
    R1 -->|"Exclude b"| R3["c | ''"]
    L2 -->|"c / ''"| P1["Print: abc, ab"]
    R2 -->|"c / ''"| P2["Print: ac, a"]
    L3 -->|"c / ''"| P3["Print: bc, b"]
    R3 -->|"c / ''"| P4["Print: c, ''"]
```

### 5.2 Print Subsequence, KPC, Stair Paths & Maze Paths

```java
// 1. Print Subsequence
public static void printSS(String ques, String ans) {
    if (ques.length() == 0) {
        System.out.println(ans);
        return;
    }
    char ch = ques.charAt(0);
    String roq = ques.substring(1);
    printSS(roq, ans + ch); // Yes
    printSS(roq, ans + ""); // No
}

// 2. Print Keypad Combination
public static void printKPC(String ques, String ans) {
    if (ques.length() == 0) {
        System.out.println(ans);
        return;
    }
    char ch = ques.charAt(0);
    String roq = ques.substring(1);
    String codeForCh = codes[ch - '0'];
    for (int i = 0; i < codeForCh.length(); i++) {
        printKPC(roq, ans + codeForCh.charAt(i));
    }
}

// 3. Print Stair Paths
public static void printStairPaths(int n, String psf) {
    if (n < 0) return;
    if (n == 0) {
        System.out.println(psf);
        return;
    }
    printStairPaths(n - 1, psf + "1");
    printStairPaths(n - 2, psf + "2");
    printStairPaths(n - 3, psf + "3");
}

// 4. Print Maze Paths (1-step h/v)
public static void printMazePaths(int sr, int sc, int dr, int dc, String psf) {
    if (sr > dr || sc > dc) return;
    if (sr == dr && sc == dc) {
        System.out.println(psf);
        return;
    }
    printMazePaths(sr, sc + 1, dr, dc, psf + "h");
    printMazePaths(sr + 1, sc, dr, dc, psf + "v");
}

// 5. Print Maze Paths with Jumps
public static void printMazePathsWithJumps(int sr, int sc, int dr, int dc, String psf) {
    if (sr == dr && sc == dc) {
        System.out.println(psf);
        return;
    }
    for (int ms = 1; ms <= dc - sc; ms++)
        printMazePathsWithJumps(sr, sc + ms, dr, dc, psf + "h" + ms);
    for (int ms = 1; ms <= dr - sr; ms++)
        printMazePathsWithJumps(sr + ms, sc, dr, dc, psf + "v" + ms);
    for (int ms = 1; ms <= dr - sr && ms <= dc - sc; ms++)
        printMazePathsWithJumps(sr + ms, sc + ms, dr, dc, psf + "d" + ms);
}
```

### 5.3 Print Permutations
For a string of $n$ distinct characters, there are $n!$ permutations (e.g., `"abc"` $\to 6$: `abc, acb, bac, bca, cab, cba`).
* At each level, pick every character `ch = ques.charAt(i)` as an option, build `roq = leftPart + rightPart`, and recurse with `asf + ch`.

```mermaid
graph TD
    R["abc | ''"] --> A["bc | a"]
    R --> B["ac | b"]
    R --> C["ab | c"]
    A --> A1["c | ab → abc"]
    A --> A2["b | ac → acb"]
    B --> B1["c | ba → bac"]
    B --> B2["a | bc → bca"]
    C --> C1["b | ca → cab"]
    C --> C2["a | cb → cba"]
```

```java
public static void printPermutations(String ques, String asf) {
    if (ques.length() == 0) {
        System.out.println(asf);
        return;
    }
    for (int i = 0; i < ques.length(); i++) {
        char ch = ques.charAt(i);
        String qlpart = ques.substring(0, i);
        String qrpart = ques.substring(i + 1);
        printPermutations(qlpart + qrpart, asf + ch);
    }
}
```

### 5.4 Print Encodings
Decode a numeric string where `'1' -> 'a', '2' -> 'b', ..., '26' -> 'z'`.
* **Edge Cases:**
  * Leading `'0'` (e.g., `"03"` or `"303"`): **Invalid** — return immediately (no encoding starts with `0`). Note `"103"` still succeeds via the 2-char branch (`"10"` $\to$ `'j'`, leaving `"3"` $\to$ `'c'`, printing `"jc"`), while its 1-char branch (`"1"` $\to$ `'a'`, leaving `"03"`) terminates cleanly at `'0'`.
  * 2-digit choice valid **only** if `Integer.parseInt(ch12) <= 26` (e.g., `"123"` $\to$ `abc`, `aw`, `lc`).

```java
public static void printEncodings(String ques, String asf) {
    if (ques.length() == 0) {
        System.out.println(asf);
        return;
    } else if (ques.length() == 1) {
        char ch = ques.charAt(0);
        if (ch == '0') return;
        int chv = ch - '0';
        char code = (char) ('a' + chv - 1);
        System.out.println(asf + code);
    } else {
        // 1. Single character call
        char ch = ques.charAt(0);
        String roq = ques.substring(1);
        if (ch == '0') return;
        char code1 = (char) ('a' + (ch - '0') - 1);
        printEncodings(roq, asf + code1);

        // 2. Two character call
        String ch12 = ques.substring(0, 2);
        String roq12 = ques.substring(2);
        int ch12v = Integer.parseInt(ch12);
        if (ch12v <= 26) {
            char code2 = (char) ('a' + ch12v - 1);
            printEncodings(roq12, asf + code2);
        }
    }
}
```

---

## 6. Recursion Backtracking

Backtracking explores all valid states by **marking a choice** before recursing and **undoing (unmarking) that choice** after returning from the recursive call so sibling branches see a clean state.

```mermaid
flowchart LR
    M["1. Mark State<br/>(visited[r][c] = true / Place Queen)"] --> E["2. Explore Recursively<br/>(Try all valid next moves)"]
    E --> U["3. Unmark State (Backtrack)<br/>(visited[r][c] = false / Remove Queen)"]
```

### 6.1 Flood Fill (Maze with Obstacles & 4 Directions)
Find all simple paths (no cell visited twice) from `(0, 0)` to `(n-1, m-1)` moving **Top (`t`)**, **Left (`l`)**, **Down (`d`)**, **Right (`r`)**, avoiding obstacle cells (`maze[r][c] == 1`).

> **Critical Rules:**
> 1. **Order of `if` conditions matters!** Always check boundary conditions (`row < 0 || col < 0 || row == maze.length || col == maze[0].length`) **before** indexing `maze[row][col] == 1` or `visited[row][col]` to prevent `ArrayIndexOutOfBoundsException`.
> 2. **Unmark `visited[row][col] = false`** after all 4 recursive calls finish, so the cell can be reused in other distinct paths.

```java
public static void floodFill(int[][] maze, int row, int col, String psf, boolean[][] visited) {
    if (row < 0 || col < 0 || row == maze.length || col == maze[0].length
            || maze[row][col] == 1 || visited[row][col]) {
        return;
    }
    if (row == maze.length - 1 && col == maze[0].length - 1) {
        System.out.println(psf);
        return;
    }
    visited[row][col] = true;                            // Mark visited
    floodFill(maze, row - 1, col, psf + "t", visited);   // Top
    floodFill(maze, row, col - 1, psf + "l", visited);   // Left
    floodFill(maze, row + 1, col, psf + "d", visited);   // Down
    floodFill(maze, row, col + 1, psf + "r", visited);   // Right
    visited[row][col] = false;                           // Backtrack (Unmark)
}
```

### 6.2 Target Sum Subsets
Print all subsets of `arr[]` whose elements sum to `tar`.
* **Levels:** Each array element `arr[idx]`.
* **Options:** Include `arr[idx]` (`sos + arr[idx]`) or Exclude `arr[idx]` (`sos`).
* **Pruning:** If all elements are non-negative, return early if `sos > tar`.

```java
public static void printTargetSumSubsets(int[] arr, int idx, String set, int sos, int tar) {
    if (sos > tar) return; // Pruning (for non-negative arrays)
    if (idx == arr.length) {
        if (sos == tar) System.out.println(set + ".");
        return;
    }
    // Include arr[idx]
    printTargetSumSubsets(arr, idx + 1, set + arr[idx] + ", ", sos + arr[idx], tar);
    // Exclude arr[idx]
    printTargetSumSubsets(arr, idx + 1, set, sos, tar);
}
```

### 6.3 N-Queens Problem
Place $N$ queens on an $N \times N$ chessboard so no two queens attack each other.
* **Levels:** Rows (`row = 0` to `N - 1`, placing exactly 1 queen per row).
* **Options:** Columns (`col = 0` to `N - 1`).
* **Safety Check (`isQueenSafe`):** Because we place queens row-by-row from top to bottom, we only need to check **3 upward directions**:
  1. Vertically Up (`row - 1, col`)
  2. Upper-Left Diagonal (`row - 1, col - 1`)
  3. Upper-Right Diagonal (`row - 1, col + 1`)

```java
public static void printNQueens(int[][] chess, String qsf, int row) {
    if (row == chess.length) {
        System.out.println(qsf + ".");
        return;
    }
    for (int col = 0; col < chess.length; col++) {
        if (isQueenSafe(chess, row, col)) {
            chess[row][col] = 1;                                    // Place Queen
            printNQueens(chess, qsf + row + "-" + col + ", ", row + 1);
            chess[row][col] = 0;                                    // Backtrack
        }
    }
}

public static boolean isQueenSafe(int[][] chess, int row, int col) {
    // 1. Vertical Up
    for (int i = row - 1, j = col; i >= 0; i--)
        if (chess[i][j] == 1) return false;
    // 2. Upper-Left Diagonal
    for (int i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--)
        if (chess[i][j] == 1) return false;
    // 3. Upper-Right Diagonal
    for (int i = row - 1, j = col + 1; i >= 0 && j < chess.length; i--, j++)
        if (chess[i][j] == 1) return false;
    return true;
}
```
> **Branch & Bound $O(1)$ Safety Check (Interview Upgrade):** Instead of scanning 3 loops ($O(N)$ per check), maintain 3 boolean arrays: `cols[col]`, normal diagonal `ndiag[row + col]` (size `2*N - 1`), and reverse diagonal `rdiag[row - col + N - 1]` (size `2*N - 1`) for **$O(1)$ safety checks**!

### 6.4 Knight's Tour
Starting from `(r, c)` on an $N \times N$ chessboard, visit **every cell exactly once** (`N * N` moves) using the 8 L-shaped chess knight moves.

#### The 8 Knight Moves (Clockwise from Top-Right)
| Move # | Row Offset ($\Delta r$) | Col Offset ($\Delta c$) |
| :--- | :---: | :---: |
| **1** | `-2` | `+1` |
| **2** | `-1` | `+2` |
| **3** | `+1` | `+2` |
| **4** | `+2` | `+1` |
| **5** | `+2` | `-1` |
| **6** | `+1` | `-2` |
| **7** | `-1` | `-2` |
| **8** | `-2` | `-1` |

```java
public static void printKnightsTour(int[][] chess, int r, int c, int move) {
    if (r < 0 || c < 0 || r >= chess.length || c >= chess.length || chess[r][c] > 0) {
        return; // Out of bounds or already visited
    } else if (move == chess.length * chess.length) {
        chess[r][c] = move;
        displayBoard(chess);
        chess[r][c] = 0; // Backtrack so other tours can be found
        return;
    }

    chess[r][c] = move;                                // Mark current move
    printKnightsTour(chess, r - 2, c + 1, move + 1);
    printKnightsTour(chess, r - 1, c + 2, move + 1);
    printKnightsTour(chess, r + 1, c + 2, move + 1);
    printKnightsTour(chess, r + 2, c + 1, move + 1);
    printKnightsTour(chess, r + 2, c - 1, move + 1);
    printKnightsTour(chess, r + 1, c - 2, move + 1);
    printKnightsTour(chess, r - 1, c - 2, move + 1);
    printKnightsTour(chess, r - 2, c - 1, move + 1);
    chess[r][c] = 0;                                   // Unmark (Backtrack)
}
```
> **Complexity:** Worst-case $O(8^{N^2})$ (or use **Warnsdorff's Heuristic**—always move to the neighbor with the fewest onward moves—to find a tour in near-$O(N^2)$ time!).

---

## 7. Duplicate Handling, Performance Gotchas & Quick Revision Cheat Sheet

### 7.1 Handling Duplicate Elements (Subsets II & Permutations II)
When the input contains duplicates (e.g., `[1, 2, 2]` or `"aab"`), naive recursion emits duplicate answers:
* **Subsets / Combinations with Duplicates (Sort first!):**
  ```java
  Arrays.sort(nums);
  // Inside loop at recursion index `idx`:
  for (int i = idx; i < nums.length; i++) {
      if (i > idx && nums[i] == nums[i - 1]) continue; // Skip duplicate at the SAME decision level
      curr.add(nums[i]);
      backtrack(nums, i + 1, curr, ans);
      curr.remove(curr.size() - 1);
  }
  ```
* **Permutations with Duplicates (`used[]` array + Sort):**
  ```java
  // Skip if nums[i] == nums[i-1] AND the previous identical element was NOT used in this path
  if (used[i] || (i > 0 && nums[i] == nums[i - 1] && !used[i - 1])) continue;
  ```

### 7.2 Production Performance & Common Mistakes
1. **String Concatenation Overhead (`asf + ch`):** In Java/Python, strings are immutable, so `asf + ch` allocates a new string at every tree node. For performance-critical code, pass a single mutable `StringBuilder` (Java) or `string&` (C++) and `append` / `deleteCharAt` (or `push_back` / `pop_back`) on backtrack.
2. **Call Stack Overflow (`StackOverflowError`):** JVM/OS threads usually limit call stacks to ~5,000–10,000 frames. Never use deep linear recursion for $N > 10^4$ in production—convert to an explicit loop or `ArrayDeque` stack.
3. **"Get" Pattern Memory Explosion:** Returning an `ArrayList` of all combinations requires $O(2^n \cdot n)$ RAM ($n=31 \to 31\text{ GB}$); prefer the **"Print" / Callback Pattern** ($O(n)$ stack space) unless the caller strictly requires all results in memory.
4. **Bounds Check Before Array Access:** Always write `r < 0 || c < 0 || r >= n || c >= m` **before** `maze[r][c] == 1` or `visited[r][c]` (short-circuit evaluation prevents crashes).
5. **Forgetting to Unmark (`visited[r][c] = false`):** Turns backtracking into plain single-visit DFS—blocking alternative valid paths that share intermediate cells!

### 7.3 Quick Revision Cheat Sheet

| Problem / Pattern | Recurrence / Branching | Time Complexity | Aux Space (Stack) |
| :--- | :--- | :---: | :---: |
| **`powerLog(x, n)`** | `T(n) = T(n/2) + O(1)` (single call!) | $O(\log n)$ | $O(\log n)$ |
| **Print Zig-Zag (`pzz`) / TOH** | `T(n) = 2T(n-1) + O(1)` | $O(2^n)$ | $O(n)$ |
| **Subsequences (`gss` vs `printSS`)** | 2 choices per char | $O(2^n \cdot n)$ | $O(2^n \cdot n)$ ("Get") vs $O(n)$ ("Print") |
| **Keypad Combination (`KPC`)** | Up to $4$ choices per digit | $O(4^n \cdot n)$ | $O(n)$ ("Print") |
| **Stair Paths (1, 2, 3 steps)** | 3 choices per step | $O(3^n)$ | $O(n)$ |
| **Permutations (`"abc"`)** | $n \times (n-1) \times \dots \times 1$ | $O(n! \cdot n)$ | $O(n)$ ("Print") |
| **Flood Fill (4 dirs)** | 4 directions with `visited[][]` | $O(4^{N \cdot M})$ worst | $O(N \cdot M)$ |
| **N-Queens** | Place 1 queen per row | $O(N!)$ | $O(N^2)$ board (or $O(N)$ bitmasks) |