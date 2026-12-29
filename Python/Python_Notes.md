# Python — Complete Memory, Data Structures & Advanced Notes

> **Category:** `Python`  
> **Scope:** Python Memory Model (vs. C++), Reference Counting & GC, Mutability, Complete Data Structures & Commands Cheat Sheet, Python vs. C++ Comparison, Special `collections`/`heapq`/`bisect` Structures, Advanced Python (Generators, Decorators, OOP, GIL/Asyncio), and CP/Production Best Practices.

---

## 1. Quick Overview (What & Why)
* **What it is:** Python is a high-level, dynamically typed, interpreted language where **everything is an object** stored on a managed heap.
* **Why it matters:**
  * **Production:** Dominant in backend APIs (FastAPI/Django), automation, data engineering, and AI/ML.
  * **Interviews & CP:** Lets you write complex algorithms in half the lines of C++, with built-in arbitrary-precision integers (no overflow!) and rich standard library tools (`collections`, `heapq`, `bisect`, `itertools`).

---

## 2. How Memory Works in Python (Very Different from C++!)

In **C++**, a variable `int x = 10;` is a **memory box** on the Stack that directly holds the bits for `10`.  
In **Python**, a variable is **NOT a box** — it is a **name tag (reference)** pointing to an **Object** living on Python's **Private Heap**.

```mermaid
flowchart LR
    subgraph Stack["Stack Frame (Names / References)"]
        A["a"]
        B["b"]
        L1["list1"]
        L2["list2"]
    end

    subgraph Heap["Private Heap (PyObject: refcount + type + value)"]
        OBJ1["int Object: 10<br/>(refcount = 2)"]
        OBJ2["list Object: [1, 2, 3]<br/>(refcount = 2)"]
    end

    A --> OBJ1
    B --> OBJ1
    L1 --> OBJ2
    L2 --> OBJ2
```

### 2.1 Mutable vs. Immutable Objects
| Category | Types | What Happens When You "Change" It |
| :--- | :--- | :--- |
| **Immutable** | `int`, `float`, `bool`, `str`, `tuple`, `frozenset`, `bytes` | Cannot be modified in place. `x = x + 1` creates a **brand-new object** and moves the label `x` to it. |
| **Mutable** | `list`, `dict`, `set`, `bytearray`, custom classes | Modified **in place** at the same memory address (`id(obj)` stays the same). |

```python
# Immutable example
a = 10
b = a        # Both 'a' and 'b' point to the same int(10)
a = a + 1    # 'a' now points to a NEW int(11); 'b' still points to int(10)

# Mutable example
l1 = [1, 2]
l2 = l1      # Both 'l1' and 'l2' point to the SAME list!
l1.append(3)
print(l2)    # [1, 2, 3]  <-- l2 changed too!
```

### 2.2 Shallow Copy vs. Deep Copy
* **Assignment (`l2 = l1`):** Copies the **reference** only (both point to the exact same object).
* **Shallow Copy (`l2 = l1.copy()` or `l1[:]` or `copy.copy(l1)`):** Creates a new outer list, but **inner nested objects are still shared**!
* **Deep Copy (`copy.deepcopy(l1)`):** Recursively clones everything (outer + all nested objects). Completely independent.

### 2.3 Function Arguments: "Pass-by-Object-Reference"
Python is neither pure pass-by-value nor pure C++ pass-by-reference — it passes **object references by value**:
* If you **mutate** a mutable argument (`lst.append(99)`), the caller sees the change.
* If you **reassign** the parameter (`lst = [1, 2]`), it only rebinds the local label; the caller's list is untouched.

### 2.4 How Python Frees Memory (Reference Counting + GC)
1. **Reference Counting (Primary):** Every `PyObject` stores a `refcount`. When `refcount` hits `0`, Python frees it immediately (`sys.getrefcount(x)`).
2. **Generational Garbage Collector (`gc`):** Handles **reference cycles** (e.g., `a.next = b; b.next = a`) where `refcount` never hits `0` on its own.
3. **CPython Memory Optimizations:**
   * **Small Integer Caching:** Integers from `-5` to `256` are pre-allocated once at startup.
   * **String Interning:** Short/identifier strings may share the same object in memory.
   * **`is` vs `==`:** `==` checks **value equality**; `is` checks **memory identity** (`id(a) == id(b)`). Always use `is` only for `None` (`if x is None:`), never for numbers or strings!
   * **`__slots__`:** Defining `__slots__ = ('x', 'y')` in a class removes the per-instance `__dict__`, cutting memory usage by ~40–60% for millions of objects.

---

## 3. Python vs. C++ Data Structures Comparison

| Concept | Python | C++ Equivalent | Key Difference |
| :--- | :--- | :--- | :--- |
| **Integer** | `int` | `int` / `long long` / `__int128` | Python `int` has **arbitrary precision** (never overflows!). |
| **Decimal** | `float` | `double` (64-bit IEEE 754) | Python `float` is actually a C `double` (64-bit). |
| **Dynamic Array** | `list` | `std::vector` | Python `list` stores pointers to objects (can hold mixed types). |
| **Fixed/Immutable Seq** | `tuple` | `std::tuple` / `const array` | Python `tuple` is immutable and **hashable** (can be a `dict` key!). |
| **String** | `str` | `std::string` | Python `str` is **immutable**; C++ `std::string` is mutable. |
| **Hash Map** | `dict` | `std::unordered_map` | Python `dict` preserves **insertion order** (3.7+) and has built-in anti-hash-collision randomization. |
| **Sorted Map** | *(None in stdlib)* | `std::map` | Use `sortedcontainers.SortedDict` (3rd-party) or `bisect` in CP. |
| **Hash Set** | `set` | `std::unordered_set` | Both $O(1)$ average lookup. |
| **Sorted Set** | *(None in stdlib)* | `std::set` / `multiset` | Use `bisect` or `heapq` + lazy deletion in standard Python. |
| **Double-Ended Queue** | `collections.deque` | `std::deque` | Both $O(1)$ push/pop at both ends. |
| **Heap / Priority Queue** | `heapq` | `std::priority_queue` | Python `heapq` is a **Min-Heap** by default; C++ is a **Max-Heap**. |
| **Bit Array** | `int` (bitmask) | `std::bitset<N>` | Python `int` has infinite bits (`x.bit_count()` in 3.10+). |

---

## 4. Built-in Data Structures & All Commands (with Big-O)

### 4.1 `list` (Dynamic Array)
```python
nums = [3, 1, 4]
```
| Command | Meaning | Time Complexity |
| :--- | :--- | :--- |
| `nums.append(x)` | Add `x` to end | $O(1)$ amortized |
| `nums.extend(iter)` | Append all elements from another iterable | $O(K)$ |
| `nums.insert(i, x)` | Insert `x` at index `i` | $O(N)$ |
| `nums.pop()` / `nums.pop(i)` | Remove & return last item / item at index `i` | $O(1)$ / $O(N)$ |
| `nums.remove(x)` | Remove **first** occurrence of `x` (raises `ValueError` if missing) | $O(N)$ |
| `nums.clear()` | Remove all elements | $O(N)$ |
| `nums.index(x)` / `nums.count(x)` | First index of `x` / Count occurrences | $O(N)$ |
| `nums.sort(key=..., reverse=False)` | Sort **in place** (Timsort, stable) | $O(N \log N)$ |
| `sorted(nums)` | Returns a **new** sorted list | $O(N \log N)$ |
| `nums.reverse()` | Reverse **in place** | $O(N)$ |
| `nums[l:r:step]` | Slicing (creates a shallow copy of `[l, r)`) | $O(K)$ |

* **2D List Trap:** Never write `grid = [[0] * cols] * rows` (all rows share the **same** list reference!). Always write:
  ```python
  grid = [[0] * cols for _ in range(rows)]
  ```

---

### 4.2 `tuple` (Immutable Sequence)
```python
t = (1, 2, 3)
a, *rest = t        # Unpacking: a = 1, rest = [2, 3]
single = (5,)       # Trailing comma required for 1-element tuple!
```
* Methods: `t.count(x)`, `t.index(x)`.
* Because tuples are immutable, they are **hashable** and can be used as `dict` keys or inside a `set` (e.g., `visited.add((r, c))`).

---

### 4.3 `str` (Immutable Text Sequence)
| Command | Meaning | Time Complexity |
| :--- | :--- | :--- |
| `s.split(sep)` | Split string into a `list` of substrings | $O(N)$ |
| `"".join(list_of_strs)` | Join list of strings into one string (**fast!**) | $O(N)$ |
| `s.strip()` / `lstrip()` / `rstrip()` | Remove leading/trailing whitespace | $O(N)$ |
| `s.find("sub")` | First index of `"sub"`, or `-1` if not found | $O(N \cdot M)$ |
| `s.replace("old", "new")` | Returns new string with replacements | $O(N)$ |
| `s.startswith(p)` / `s.endswith(p)` | Prefix / suffix check | $O(M)$ |
| `s.lower()` / `s.upper()` | Case conversion | $O(N)$ |
| `s.isdigit()` / `s.isalpha()` / `s.isalnum()` | Character checks | $O(N)$ |
| `ord('a')` / `chr(97)` | Char ↔ ASCII/Unicode integer | $O(1)$ |

> **Performance Trap:** `s += ch` inside a loop can be $O(N^2)$ because strings are immutable. Collect characters in a `list` and use `"".join(chars)` at the end ($O(N)$).

---

### 4.4 `dict` (Hash Map — Insertion Ordered)
```python
mp = {"a": 1, "b": 2}
```
| Command | Meaning | Time Complexity |
| :--- | :--- | :--- |
| `mp[k] = v` | Insert or update key `k` | $O(1)$ avg |
| `mp.get(k, default)` | Safe read (returns `default` if `k` missing, no `KeyError`) | $O(1)$ avg |
| `mp.setdefault(k, default)` | Return `mp[k]` if exists, else set `mp[k] = default` | $O(1)$ avg |
| `mp.pop(k, default)` | Remove & return value for `k` | $O(1)$ avg |
| `mp.popitem()` | Remove & return **last** `(key, val)` pair | $O(1)$ |
| `k in mp` | Check if key `k` exists | $O(1)$ avg |
| `mp.keys()` / `mp.values()` / `mp.items()` | Dynamic views of keys, values, `(k, v)` pairs | $O(1)$ |
| `mp1 \| mp2` | Merge two dicts into a new dict (Python 3.9+) | $O(N + M)$ |

---

### 4.5 `set` & `frozenset` (Hash Set)
```python
s = {1, 2, 3}       # Empty set MUST be set(), because {} creates an empty dict!
```
| Command | Meaning | Time Complexity |
| :--- | :--- | :--- |
| `s.add(x)` | Add element `x` | $O(1)$ avg |
| `s.remove(x)` | Remove `x` (raises `KeyError` if missing) | $O(1)$ avg |
| `s.discard(x)` | Remove `x` safely (no error if missing) | $O(1)$ avg |
| `s.pop()` | Remove & return an arbitrary element | $O(1)$ |
| `x in s` | Membership check | $O(1)$ avg |
| `a \| b`, `a & b`, `a - b`, `a ^ b` | Union, Intersection, Difference, Symmetric Difference | $O(N + M)$ / $O(\min)$ |

---

## 5. Special Data Structures & Standard Library Modules

### 5.1 `collections.deque` (Double-Ended Queue)
Use `deque` instead of `list` for BFS queues or sliding windows (`list.pop(0)` is $O(N)$, whereas `deque.popleft()` is $O(1)$!).
```python
from collections import deque
dq = deque([1, 2, 3], maxlen=5) # Optional maxlen auto-evicts opposite end when full
dq.append(4)        # Push right   O(1)
dq.appendleft(0)    # Push left    O(1)
dq.pop()            # Pop right    O(1)
dq.popleft()        # Pop left     O(1)
dq.rotate(1)        # Rotate right by 1 (negative rotates left) O(K)
```

### 5.2 `collections.Counter` (Frequency Map)
```python
from collections import Counter
cnt = Counter("banana")         # Counter({'a': 3, 'n': 2, 'b': 1})
cnt['z']                        # Returns 0 (never raises KeyError!)
cnt.most_common(2)              # [('a', 3), ('n', 2)]
c1 + c2                         # Add counts; c1 - c2 subtracts (drops <= 0)
```

### 5.3 `collections.defaultdict` (Auto-Initialized Dict)
```python
from collections import defaultdict
graph = defaultdict(list)       # Missing keys auto-create []
graph[1].append(2)

freq = defaultdict(int)         # Missing keys auto-create 0
freq['x'] += 1
```

### 5.4 `heapq` (Min-Heap Priority Queue)
`heapq` operates on a regular Python `list` in-place as a **Min-Heap**.
```python
import heapq
h = [5, 1, 3]
heapq.heapify(h)                # Convert list to heap in-place   O(N)
heapq.heappush(h, 2)            # Push element                    O(log N)
smallest = heapq.heappop(h)     # Pop smallest element            O(log N)
top = h[0]                      # Peek smallest                   O(1)
heapq.nlargest(3, h)            # Top 3 largest                   O(N log K)

# Max-Heap trick: negate numbers!
heapq.heappush(h, -val)
max_val = -heapq.heappop(h)
```

### 5.5 `bisect` (Binary Search on Sorted Lists)
```python
import bisect
arr = [10, 20, 20, 30]
bisect.bisect_left(arr, 20)     # Index 1 (like C++ lower_bound: first >= 20)
bisect.bisect_right(arr, 20)    # Index 3 (like C++ upper_bound: first > 20)
bisect.insort(arr, 25)          # Inserts 25 keeping arr sorted   O(N)
```

### 5.6 `itertools` & `functools`
```python
from itertools import accumulate, permutations, combinations, product, groupby
from functools import cache, cmp_to_key

list(accumulate([1, 2, 3, 4]))          # Prefix sums: [1, 3, 6, 10]
list(permutations([1, 2, 3], 2))        # All 2-length permutations
list(combinations([1, 2, 3], 2))        # All 2-length combinations

@cache                                  # Instant memoization for DP / recursion!
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)
```

---

## 6. Advanced Python Concepts

### 6.1 Comprehensions & Generators (`yield`)
* **Comprehensions:** Fast, readable creation of lists, dicts, and sets:
  ```python
  squares = [x * x for x in range(10) if x % 2 == 0]
  sq_map  = {x: x * x for x in range(5)}
  ```
* **Generators (`yield` or `(x for x in ...)`):** Compute items **lazily one at a time** — uses **$O(1)$ memory** even for billions of items!
  ```python
  def gen_nums(n):
      for i in range(n):
          yield i
  ```

### 6.2 Decorators & Context Managers
* **Decorator:** A function that wraps another function to add behavior (logging, auth, caching) without changing its code:
  ```python
  from functools import wraps
  def log_call(fn):
      @wraps(fn)
      def wrapper(*args, **kwargs):
          print(f"Calling {fn.__name__}")
          return fn(*args, **kwargs)
      return wrapper
  ```
* **Context Manager (`with`):** Guarantees cleanup (closing files, DB connections, locks) even if an exception occurs:
  ```python
  with open("data.txt", "r") as f:
      content = f.read()
  ```

### 6.3 OOP & Dunder Methods
```python
from dataclasses import dataclass

@dataclass(frozen=True)  # Auto-generates __init__, __repr__, __eq__, and makes it hashable!
class Point:
    x: int
    y: int
```
* **Key Dunder Methods:** `__init__` (constructor), `__repr__` (debug string), `__eq__` (`==`), `__lt__` (`<` for sorting), `__hash__` (for `set`/`dict`), `__len__` (`len()`).

### 6.4 Concurrency & The GIL (Global Interpreter Lock)
In CPython, the **GIL** allows only **one thread** to execute Python bytecode at a time per process.

| Model | Best For | Why |
| :--- | :--- | :--- |
| **`threading`** | **I/O-bound** tasks (network calls, file reads) | Threads release the GIL while waiting on I/O. |
| **`asyncio`** | **High-concurrency I/O** (thousands of connections) | Single-threaded cooperative event loop (`async`/`await`), minimal memory overhead. |
| **`multiprocessing`** | **CPU-bound** tasks (heavy math, image processing) | Spawns separate OS processes, each with its own Python interpreter and GIL. |

---

## 7. Competitive Programming & Production Best Practices
1. **Fast I/O in CP:**
   ```python
   import sys
   input = sys.stdin.readline   # Much faster than built-in input()
   # Note: strip '\n' with input().strip() when reading strings
   ```
2. **Increase Recursion Limit:** Python defaults to `1000` stack frames (easy `RecursionError` on DFS!). Increase it with:
   ```python
   sys.setrecursionlimit(200000)
   ```
3. **Mutable Default Argument Trap:**
   ```python
   # BAD: 'lst' is created ONCE at function definition and shared across calls!
   def add_item(x, lst=[]): ...

   # GOOD:
   def add_item(x, lst=None):
       if lst is None: lst = []
   ```

---

## 8. Quick Revision Cheat Sheet

| Question / Trap | Answer / Rule |
| :--- | :--- |
| `a is b` vs `a == b` | `is` compares memory address; `==` compares value. Use `is` only for `None`. |
| `list.pop(0)` vs `deque.popleft()` | `list.pop(0)` is $O(N)$; `deque.popleft()` is $O(1)$. |
| `heapq` min vs max | `heapq` is a **Min-Heap**; push `-x` for a Max-Heap. |
| Empty set `{}`? | `{}` is an empty **`dict`**; use `set()` for an empty set. |
| 2D grid `[[0]*m]*n`? | **Bug!** Rows share memory. Use `[[0]*m for _ in range(n)]`. |
| Threading vs Multiprocessing | `threading`/`asyncio` for **I/O-bound**; `multiprocessing` for **CPU-bound** (GIL). |
