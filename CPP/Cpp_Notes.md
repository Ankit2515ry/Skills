# C++ — Complete Basic to Advanced & Competitive Programming Notes

> **Category:** `Cpp`  
> **Scope:** Memory Model, Primitive Types, Complete STL Data Structures & Commands Cheat Sheet, Algorithm Optimization Techniques, Modern C++ (C++11–20), OOP, Templates, and Competitive Programming Reference.

---

## 1. Quick Overview (What & Why)
* **What it is:** C++ is a high-performance, compiled language that combines low-level memory control (from C) with high-level abstractions (OOP, Generic Templates, and the Standard Template Library — STL).
* **Why it matters:**
  * **Production:** Powers game engines, browsers, databases, OS kernels, and high-frequency trading systems where every microsecond and byte counts.
  * **Competitive Programming (CP):** The #1 language for CP thanks to blazing-fast execution, built-in STL containers (`vector`, `set`, `map`, `priority_queue`, `bitset`), and `<algorithm>` utilities.

---

## 2. How Memory Works in C++ (Stack, Heap & Memory Layout)

When a C++ program runs, the OS gives it a virtual memory space divided into **4 main segments**:

```mermaid
flowchart TD
    HIGH["High Address"] --> STACK["STACK — grows downward<br/>Local variables, function frames, parameters (~1–8 MB, Fast LIFO)"]
    STACK -. "Free Virtual Memory" .-> HEAP["HEAP — grows upward<br/>Dynamic memory: new/delete, vector & string buffers (GBs, RAII)"]
    HEAP --> BSS["BSS / DATA Segment<br/>Global & static variables (Data = initialized, BSS = 0-initialized)"]
    BSS --> TEXT["TEXT (Code) Segment<br/>Compiled machine instructions (Read-only) — Low Address"]
```

### 2.1 Stack vs. Heap (Simple Mental Model)
| Feature | Stack | Heap |
| :--- | :--- | :--- |
| **Managed by** | Compiler (automatic when scope `{}` ends) | Programmer (`new`/`delete`) or **RAII** (`vector`, `unique_ptr`) |
| **Speed** | Extremely fast (just moves a CPU register) | Slower (OS allocator searches for free block) |
| **Size Limit** | Small (~1 MB – 8 MB). Too much recursion = **Stack Overflow** | Large (limited by system RAM) |
| **Example** | `int x = 10; int arr[100];` | `int* p = new int(10); vector<int> v(1e6);` |

> **CP Tip:** Never declare a huge static array like `int arr[1000000];` *inside* `main()` (it goes on the Stack and may crash with Stack Overflow). Declare huge arrays **globally** (goes in BSS) or use `std::vector<int> arr(1000000);` (buffer goes on the Heap).

### 2.2 Pointers vs. References
* **Pointer (`int* p = &x;`):** A variable storing a memory address. Can be `nullptr`, can be reassigned to point elsewhere, requires `*p` to dereference.
* **Reference (`int& r = x;`):** An **alias** (another name) for an existing variable. Must be initialized immediately, cannot be `nullptr`, cannot be rebound to another variable.
* **In functions:** Always pass large objects (`vector`, `string`, `map`) by **`const T&`** (read-only reference) to avoid copying millions of elements!

---

## 3. Primitive Data Types & Limits

| Type | Typical Size | Approximate Range | Notes & CP Usage |
| :--- | :--- | :--- | :--- |
| `bool` | 1 byte | `true` (`1`) or `false` (`0`) | Logical flags |
| `char` | 1 byte | `-128` to `127` (signed) | ASCII characters (`'0'` = 48, `'A'` = 65, `'a'` = 97) |
| `int` | 4 bytes | $-2.14 \times 10^9$ to $+2.14 \times 10^9$ | Safe up to $\approx 2 \times 10^9$ |
| `unsigned int` | 4 bytes | $0$ to $4.29 \times 10^9$ | Bitmasks |
| `long long` | 8 bytes | $-9.22 \times 10^{18}$ to $+9.22 \times 10^{18}$ | **Default choice in CP** when values exceed $10^9$ |
| `__int128_t` | 16 bytes | $\approx \pm 1.7 \times 10^{38}$ | GCC/Clang 64-bit extension (no direct `cin`/`cout`) |
| `float` | 4 bytes | ~6–7 decimal digits | Avoid in CP (too imprecise) |
| `double` | 8 bytes | ~15–16 decimal digits | Standard floating-point |
| `long double` | 12–16 bytes | ~18–19 decimal digits | High-precision geometry / math |

### Overflow & Precision Rules
* **Integer Overflow Trap:** `int a = 1e5, b = 1e5; long long c = a * b;` → **OVERFLOWS!** Because `a * b` is computed as `int` first. Fix: `1LL * a * b`.
* **Floating-Point Equality:** Never compare `a == b` for `double`. Use an epsilon: `abs(a - b) < 1e-9`.

---

## 4. Complete STL Data Structures & All Commands

### 4.1 `std::array` & C-Style Arrays (Fixed Size)
* Stored contiguously on Stack (or BSS if global).
```cpp
#include <array>
array<int, 5> a = {1, 2, 3, 4, 5};
a.fill(0);          // Sets all elements to 0          O(N)
a.size();           // Returns 5                        O(1)
a.front(); a.back();// First / Last element             O(1)
```

---

### 4.2 `std::vector` (Dynamic Array — Most Used!)
Grows automatically by ~2x on the Heap when capacity is full.

| Command | Meaning & Behavior | Time Complexity |
| :--- | :--- | :--- |
| `vector<int> v(n, val)` | Create size `n` filled with `val` | $O(N)$ |
| `v.push_back(x)` / `v.emplace_back(x)` | Add `x` to end (`emplace_back` constructs in-place) | $O(1)$ amortized |
| `v.pop_back()` | Remove last element (undefined if empty!) | $O(1)$ |
| `v.size()` / `v.empty()` | Number of elements / `true` if size is 0 | $O(1)$ |
| `v.front()` / `v.back()` | Access first / last element | $O(1)$ |
| `v[i]` / `v.at(i)` | Access index `i` (`at()` throws on out-of-bounds) | $O(1)$ |
| `v.insert(v.begin() + i, x)` | Insert `x` at index `i` (shifts elements right) | $O(N)$ |
| `v.erase(v.begin() + i)` | Delete element at index `i` | $O(N)$ |
| `v.erase(v.begin() + l, v.begin() + r)` | Delete range `[l, r)` | $O(N)$ |
| `v.clear()` | Remove all elements (capacity stays) | $O(N)$ |
| `v.resize(n, val)` | Resize to `n` (new slots filled with `val`) | $O(N)$ |
| `v.reserve(n)` | Pre-allocate capacity for `n` elements (no size change) | $O(N)$ |
| `v.assign(n, val)` | Replace contents with `n` copies of `val` | $O(N)$ |

* **2D Vector:** `vector<vector<int>> grid(rows, vector<int>(cols, 0));`
* **Erase-Remove Idiom (delete all `x` in $O(N)$):**
  ```cpp
  v.erase(remove(v.begin(), v.end(), x), v.end());
  ```

---

### 4.3 `std::string` (Mutable Character Sequence)
| Command | Meaning & Behavior | Time Complexity |
| :--- | :--- | :--- |
| `s.push_back('a')` / `s += "bc"` | Append char / string | $O(1)$ amortized |
| `s.pop_back()` | Remove last character | $O(1)$ |
| `s.substr(pos, len)` | Substring starting at `pos` of length `len` | $O(\text{len})$ |
| `s.find("sub")` | First index of `"sub"`, or `string::npos` if not found | $O(N \cdot M)$ |
| `s.rfind("sub")` | Last index of `"sub"` | $O(N \cdot M)$ |
| `s.erase(pos, len)` | Remove `len` chars starting at `pos` | $O(N)$ |
| `s.replace(pos, len, "new")` | Replace `len` chars at `pos` with `"new"` | $O(N)$ |
| `stoi(s)` / `stoll(s)` / `to_string(x)` | Convert `string` ↔ `int` / `long long` | $O(N)$ |

> **Performance Trap:** `s = s + "a"` creates a **new copy** of `s` every time ($O(N)$ in a loop → $O(N^2)$!). Always use `s += "a"` or `s.push_back('a')` ($O(1)$ amortized).

---

### 4.4 `std::pair` & `std::tuple`
```cpp
pair<int, string> p = {1, "Ankit"}; // or make_pair(1, "Ankit")
// Access: p.first, p.second
// Comparison: compares .first first, then .second (lexicographical)

tuple<int, int, int> t = {1, 2, 3};
auto [x, y, z] = t; // C++17 Structured Binding (works on pair, struct, array too!)
```

---

### 4.5 `std::stack`, `std::queue`, `std::deque`
* **`stack<T>` (LIFO):** `push(x)`, `pop()`, `top()`, `size()`, `empty()` — All $O(1)$.
* **`queue<T>` (FIFO):** `push(x)`, `pop()`, `front()`, `back()`, `size()`, `empty()` — All $O(1)$.
* **`deque<T>` (Double-Ended Queue):** Supports random access `dq[i]` AND $O(1)$ insertion/deletion at **both ends**:
  * `push_front(x)`, `push_back(x)`, `pop_front()`, `pop_back()`, `front()`, `back()`, `dq[i]`.

---

### 4.6 `std::priority_queue` (Heap)
By default, C++ `priority_queue` is a **Max-Heap** (largest element at `.top()`).

| Command | Meaning | Time Complexity |
| :--- | :--- | :--- |
| `pq.push(x)` / `pq.emplace(x)` | Insert element | $O(\log N)$ |
| `pq.pop()` | Remove top element | $O(\log N)$ |
| `pq.top()` | View top element | $O(1)$ |
| `pq.size()` / `pq.empty()` | Size / empty check | $O(1)$ |

```cpp
// Max-Heap (default)
priority_queue<int> maxHeap;

// Min-Heap (smallest element at top)
priority_queue<int, vector<int>, greater<int>> minHeap;

// Custom Comparator (e.g., sort pairs by .second ascending)
auto cmp = [](const pair<int,int>& a, const pair<int,int>& b) {
    return a.second > b.second; // '>' creates a min-heap on .second!
};
priority_queue<pair<int,int>, vector<pair<int,int>>, decltype(cmp)> pq(cmp);
```

---

### 4.7 `std::set`, `std::multiset`, `std::unordered_set`
* **`set<T>`:** Sorted, **unique** elements (Red-Black Tree).
* **`multiset<T>`:** Sorted, **allows duplicates** (Red-Black Tree).
* **`unordered_set<T>`:** Unsorted, **unique** elements (Hash Table).

| Command | `set` / `multiset` | `unordered_set` | Notes |
| :--- | :--- | :--- | :--- |
| `s.insert(x)` | $O(\log N)$ | $O(1)$ avg / $O(N)$ worst | Returns `{iterator, bool}` for `set` |
| `s.erase(x)` | $O(\log N)$ | $O(1)$ avg | **Caution:** in `multiset`, `erase(x)` deletes **ALL** copies of `x`! |
| `s.erase(it)` | $O(1)$ amortized | $O(1)$ avg | Deletes **single** element at iterator `it` |
| `s.find(x)` | $O(\log N)$ | $O(1)$ avg | Returns `s.end()` if missing |
| `s.count(x)` | $O(\log N)$ | $O(1)$ avg | `0` or `1` in `set`; frequency in `multiset` |
| `s.lower_bound(x)` | $O(\log N)$ | N/A | First element $\ge x$ |
| `s.upper_bound(x)` | $O(\log N)$ | N/A | First element $> x$ |
| `*s.begin()` / `*s.rbegin()` | $O(1)$ | N/A | Minimum / Maximum element |

> **Critical `multiset` Gotcha:** To delete only **one** copy of `x` from a `multiset`:
> ```cpp
> auto it = ms.find(x);
> if (it != ms.end()) ms.erase(it);
> ```
> **Critical `lower_bound` Gotcha:** Always use `s.lower_bound(x)` ($O(\log N)$), **never** `std::lower_bound(s.begin(), s.end(), x)` ($O(N)$ on sets!).

---

### 4.8 `std::map`, `std::multimap`, `std::unordered_map`
Key-value pairs (`pair<const Key, Value>`).
* **`map<K, V>`:** Keys sorted, $O(\log N)$ per operation.
* **`unordered_map<K, V>`:** Hash table, $O(1)$ average, $O(N)$ worst-case on hash collisions.

| Command | Meaning | Notes |
| :--- | :--- | :--- |
| `mp[key] = val` | Insert or overwrite | **Caution:** Reading `mp[key]` inserts `key` with default `0` if missing! |
| `mp.count(key)` / `mp.contains(key)` | Check existence (`contains` is C++20) | Does **not** insert missing keys |
| `mp.find(key)` | Returns iterator to `{key, val}` or `mp.end()` | Safe read without inserting |
| `mp.erase(key)` | Delete by key | $O(\log N)$ for `map`, $O(1)$ avg for `unordered_map` |
| `mp.lower_bound(key)` | First key $\ge$ `key` (`map` only) | $O(\log N)$ |

---

### 4.9 `std::bitset<N>` (Fixed-Size Bit Array — CP Superpower!)
Stores `N` bits (`N` must be a compile-time constant) using only `N / 8` bytes. Bitwise operations run in **$O(N / 64)$**!

```cpp
#include <bitset>
bitset<100> bs;          // All 0s
bitset<8> b2(42);        // Binary of 42: 00101010
bitset<8> b3("10110");   // From binary string
```

| Command | Meaning |
| :--- | :--- |
| `bs[i] = 1` / `bs.test(i)` | Set bit `i` / Check if bit `i` is 1 |
| `bs.set()` / `bs.set(i)` | Set all bits (or bit `i`) to 1 |
| `bs.reset()` / `bs.reset(i)` | Set all bits (or bit `i`) to 0 |
| `bs.flip()` / `bs.flip(i)` | Toggle all bits (or bit `i`) |
| `bs.count()` | Count number of `1` bits ($O(N / 64)$) |
| `bs.any()` / `bs.none()` / `bs.all()` | Any 1? / No 1s? / All 1s? |
| `bs1 & bs2`, `bs1 \| bs2`, `bs1 ^ bs2`, `~bs1` | Bitwise AND, OR, XOR, NOT |
| `bs << k`, `bs >> k` | Bit shift left / right |
| `bs.to_ulong()` / `bs.to_ullong()` / `bs.to_string()` | Convert to integer or string |
| `bs._Find_first()` / `bs._Find_next(i)` | GCC extension: find index of first / next set bit |

---

## 5. Algorithm Optimization Techniques Using C++ & STL

| Problem / Bottleneck | Optimization Technique | Why It Works |
| :--- | :--- | :--- |
| **Slow `cin`/`cout` (TLE on $10^5+$ inputs)** | `ios::sync_with_stdio(false); cin.tie(nullptr);` and use `'\n'` instead of `endl` | `endl` flushes the output buffer every line; `'\n'` does not. |
| **Vector reallocations** | `v.reserve(n)` before pushing `n` items | Prevents repeated $O(N)$ heap copies. |
| **Hash collision hack on `unordered_map`** | Use `struct custom_hash` with `splitmix64` | Prevents $O(N^2)$ worst-case blowup in Codeforces contests. |
| **Subset Sum / Graph Reachability DP** | Use `bitset<MAXN>` instead of `bool[]` | Gives a **64x speedup** ($O(N^2 / 64)$ instead of $O(N^2)$). |
| **Sliding Window Max / Min** | Monotonic `deque<int>` | $O(N)$ total instead of $O(N \log K)$ with `multiset`. |
| **0-1 Shortest Path (weights 0 or 1)** | `deque<int>` (0-1 BFS) | $O(V + E)$ instead of $O(E \log V)$ Dijkstra. |
| **K-th smallest / count smaller elements** | GNU PBDS `ordered_set` | `find_by_order(k)` and `order_of_key(x)` in $O(\log N)$! |

### Anti-Hack Custom Hash for `unordered_map`
```cpp
struct custom_hash {
    static uint64_t splitmix64(uint64_t x) {
        x += 0x9e3779b97f4a7c15;
        x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9;
        x = (x ^ (x >> 27)) * 0x94d049bb133111eb;
        return x ^ (x >> 31);
    }
    size_t operator()(uint64_t x) const {
        static const uint64_t FIXED_RANDOM = chrono::steady_clock::now().time_since_epoch().count();
        return splitmix64(x + FIXED_RANDOM);
    }
};
unordered_map<long long, int, custom_hash> safe_mp;
```

### Policy-Based Data Structure (`ordered_set` in GCC)
```cpp
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
using namespace __gnu_pbds;
template<class T> using ordered_set = tree<T, null_type, less<T>, rb_tree_tag, tree_order_statistics_node_update>;

// os.order_of_key(x)   -> count of elements strictly < x   O(log N)
// *os.find_by_order(k) -> k-th smallest element (0-indexed)  O(log N)
```

---

## 6. Essential STL Algorithms (`<algorithm>` & `<numeric>`)

| Function | Purpose | Complexity |
| :--- | :--- | :--- |
| `sort(v.begin(), v.end())` | Sort ascending (use `greater<int>()` for descending) | $O(N \log N)$ |
| `stable_sort(...)` | Preserves relative order of equal elements | $O(N \log N)$ |
| `reverse(v.begin(), v.end())` | Reverse range in-place | $O(N)$ |
| `binary_search(v.begin(), v.end(), x)` | Returns `true` if `x` exists (must be sorted) | $O(\log N)$ |
| `lower_bound(v.begin(), v.end(), x)` | Iterator to first element $\ge x$ | $O(\log N)$ |
| `upper_bound(v.begin(), v.end(), x)` | Iterator to first element $> x$ | $O(\log N)$ |
| `unique(v.begin(), v.end())` | Moves duplicates to end (sort first, then `v.erase(unique(...), v.end())`) | $O(N)$ |
| `next_permutation(v.begin(), v.end())` | Rearranges to next lexicographical permutation | $O(N)$ |
| `min({a, b, c})` / `max_element(v.begin(), v.end())` | Min of list / Iterator to max element | $O(1)$ / $O(N)$ |
| `accumulate(v.begin(), v.end(), 0LL)` | Sum of elements (use `0LL` to avoid `int` overflow!) | $O(N)$ |
| `iota(v.begin(), v.end(), 1)` | Fills with `1, 2, 3, ...` | $O(N)$ |
| `partial_sum(v.begin(), v.end(), pref.begin())` | Prefix sums | $O(N)$ |
| `gcd(a, b)` / `lcm(a, b)` | Greatest Common Divisor / LCM (C++17 `<numeric>`) | $O(\log(\min(a,b)))$ |

### GCC Built-in Bit Tricks ($O(1)$ Hardware Instructions)
* `__builtin_popcount(x)` / `__builtin_popcountll(x)` — Count set bits (`1`s) in `int` / `long long`.
* `__builtin_clz(x)` / `__builtin_ctz(x)` — Count leading / trailing zeros.

---

## 7. Advanced C++ Concepts (OOP, Templates & Modern C++11–20)

### 7.1 Object-Oriented Programming (OOP)
* **Encapsulation:** Wrapping data (`private`) and methods (`public`) inside a `class`.
* **Constructors / Destructors:** Run automatically on creation / destruction. Use **initializer lists** (`Point(int x, int y) : x(x), y(y) {}`) for efficiency.
* **Polymorphism (Runtime):** Use `virtual` in the base class and `override` in the derived class so a `Base*` pointer calls the `Derived` method. Always make base class destructors **`virtual`**!
* **Rule of 0 / 3 / 5:** If you manage raw resources, define Destructor, Copy Constructor, Copy Assignment, Move Constructor, Move Assignment — or better yet, use **Rule of 0** (let `vector`, `string`, `unique_ptr` manage memory for you).

### 7.2 Templates (Generic Programming)
```cpp
template <typename T>
T add(T a, T b) {
    return a + b;
}
```

### 7.3 Modern C++ Essentials
* **`auto`:** Type deduction (`auto it = mp.begin();`).
* **Lambdas:** Inline anonymous functions:
  ```cpp
  int k = 5;
  auto addK = [k](int x) { return x + k; }; // [=] capture all by value, [&] by reference
  ```
* **Move Semantics (`std::move` & `&&`):** Transfers ownership of heap buffers (e.g., `vector` or `string`) in $O(1)$ instead of deep-copying in $O(N)$.
* **Smart Pointers (`<memory>`):**
  * `unique_ptr<T>`: Sole ownership; auto-freed when out of scope (`auto p = make_unique<int>(10);`). Zero overhead!
  * `shared_ptr<T>`: Reference-counted shared ownership.
  * `weak_ptr<T>`: Non-owning observer to break `shared_ptr` reference cycles.
* **`constexpr`:** Evaluates expressions at **compile-time** (`constexpr int MAXN = 1e5 + 5;`).
* **`std::optional<T>` (C++17):** Represents a value that might or might not exist (cleaner than returning `-1` or `nullptr`).

---

## 8. Competitive Programming Starter Template
```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;

void solve() {
    int n;
    cin >> n;
    vector<ll> a(n);
    for (ll &x : a) cin >> x;
    // Write logic here
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t = 1;
    cin >> t;
    while (t--) solve();
    return 0;
}
```

---

## 9. Common Mistakes & Quick Revision Cheat Sheet

| Mistake | Fix |
| :--- | :--- |
| `int` overflow in `a * b` | Multiply with `1LL * a * b` |
| `accumulate(v.begin(), v.end(), 0)` overflows | Use `0LL` as initial sum |
| `ms.erase(x)` deletes all duplicates in `multiset` | Use `ms.erase(ms.find(x))` |
| `mp[key]` inserts unwanted default keys | Check with `mp.count(key)` or `mp.find(key)` first |
| `std::lower_bound(set.begin(), ...)` is $O(N)$ | Always call `set.lower_bound(x)` ($O(\log N)$) |
| `s = s + ch` in a loop is $O(N^2)$ | Use `s += ch` or `s.push_back(ch)` ($O(1)$) |
| Passing `vector` by value copies $O(N)$ | Pass by `const vector<int>&` |
