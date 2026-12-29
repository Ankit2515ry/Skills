# JavaScript — Complete Core to Advanced & Internals Notes

> **Category:** `JavaScript`  
> **Scope:** Memory Model (Stack vs. Heap), Variables & Hoisting, Data Types & Coercion, Strings, Numbers/Math, Dates, Arrays & V8 Internals, Objects/Map/Set/WeakMap, Functions/Closures/`this`/`call-apply-bind`, Execution Context & Event Loop, Promises/`async-await`/`fetch`, DOM & Events, Prototypes/OOP/Descriptors, and Modern ES6+ Patterns.

---

## 1. Quick Overview (What & Why)
* **What it is:** JavaScript (created by Brendan Eich in 1995) is a high-level, single-threaded, dynamically typed, prototype-based language.
* **Engine vs. Runtime:**
  * **JS Engine (e.g., Google V8 in Chrome & Node.js):** Executes core JS (Variables, Functions, Loops, Objects) using a **Call Stack** and **Memory Heap** with JIT compilation.
  * **Runtime Environment (Browser / Node.js / Deno / Bun):** Injects external APIs like `console.log`, `setTimeout`, `fetch`, `document`, and `window` (Browser only).

---

## 2. Variables, Scope, Hoisting & Memory

### 2.1 `var` vs. `let` vs. `const`
| Keyword | Scope | Redeclare | Reassign | Hoisting Behavior | Recommendation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`var`** | Function | Yes | Yes | Hoisted as `undefined` | **Avoid** (leaks out of `{}` blocks) |
| **`let`** | Block `{}` | No | Yes | Hoisted in **TDZ** (ReferenceError if accessed early) | Use when value changes |
| **`const`** | Block `{}` | No | No | Hoisted in **TDZ** | **Default choice** |

* **TDZ (Temporal Dead Zone):** The time between entering a block scope and the `let`/`const` declaration line. Accessing the variable in the TDZ throws a `ReferenceError`.
* **Strict Mode (`"use strict";`):** Prevents accidental global variables (`x = 10` throws `ReferenceError`), disallows duplicate parameters, and sets default `this` inside normal functions to `undefined` instead of `window`.

### 2.2 Memory Model: Stack vs. Heap
```mermaid
flowchart LR
    subgraph Stack["Stack Memory (Call by Value — Fast)"]
        A["a = 10"]
        B["b = 20 (copy of a)"]
        R1["user1 (ref → #H1)"]
        R2["user2 (ref → #H1)"]
    end

    subgraph Heap["Heap Memory (Call by Reference — GC Managed)"]
        H1["#H1: { name: 'Ankit', age: 21 }"]
    end

    R1 --> H1
    R2 --> H1
```
* **Primitives (7 types — Stack, copied by value):** `String`, `Number`, `BigInt` (`123n`), `Boolean`, `Null`, `Undefined`, `Symbol` (`Symbol("id") !== Symbol("id")`).
* **Non-Primitives (Heap, copied by reference):** `Object`, `Array`, `Function`, `Map`, `Set`, `Date`.
* **Garbage Collection:** JS automatically frees Heap objects that have no remaining references.

---

## 3. Type Coercion, Equality & Operators

### 3.1 `typeof` Quirks & Coercion Traps
* `typeof null` → `"object"` *(famous historical JS bug; `null` is primitive)*
* `typeof NaN` → `"number"` *(even though `NaN` means "Not a Number"; check with `Number.isNaN(x)`)*
* `typeof []` → `"object"` *(check arrays with `Array.isArray(arr)`)*
* `typeof function(){}` → `"function"`

| Expression | Result | Why |
| :--- | :--- | :--- |
| `Number("abc")` / `Number(undefined)` | `NaN` | Invalid numeric conversion |
| `Number(null)` | `0` | `null` coerces to `0` in numeric ops |
| `"5" + 2` | `"52"` | `+` with a string triggers concatenation |
| `"5" - 2` | `3` | `-`, `*`, `/` coerce strings to numbers |
| `null > 0` / `null == 0` / `null >= 0` | `false` / `false` / `true` | Comparisons convert `null` to `0`; `==` does not |

### 3.2 Equality (`===` vs `==`) & Nullish Coalescing (`??`)
* **Always use `===` and `!==`:** Checks both **value and type** with zero coercion (`"5" === 5` is `false`).
* **Falsy Values (only 7 in JS):** `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`. Everything else (`[]`, `{}`, `"0"`, `"false"`) is **truthy**!
* **Nullish Coalescing (`??`):** Falls back **only** on `null` or `undefined` (unlike `||`, which falls back on `0` or `""`):
  ```js
  0 || 10   // 10
  0 ?? 10   // 0
  ```
* **Optional Chaining (`?.`):** Safely reads nested properties without crashing (`user?.profile?.email`).

---

## 4. Core Built-in Types: Strings, Numbers, Math & Dates

### 4.1 Strings (Immutable)
* Prefer **Template Literals**: `` `Hello ${name}` ``.
* **Key Methods:** `.length`, `.toUpperCase()`, `.toLowerCase()`, `.trim()`, `.includes("sub")`, `.indexOf("k")`, `.replace("_", "-")` / `.replaceAll()`, `.split(",", limit)`, `.slice(start, end)` (supports negative indices like `slice(-3)`), `.substring(start, end)` (no negatives).

### 4.2 Numbers & `Math`
* **Formatting:** `num.toFixed(2)` (returns string `"100.00"`), `num.toPrecision(4)`, `num.toLocaleString("en-IN")` (`"10,00,000"`).
* **Math:** `Math.abs()`, `Math.round()`, `Math.ceil()`, `Math.floor()`, `Math.min()`, `Math.max()`.
* **Random Integer in `[min, max]` (inclusive):**
  ```js
  Math.floor(Math.random() * (max - min + 1)) + min;
  ```

### 4.3 `Date` & Timestamps
* `const now = new Date();` — Note: months are **0-indexed** in numeric constructors (`new Date(2024, 0, 15)` = Jan 15), **1-indexed** in ISO strings (`new Date("2024-01-15")`).
* **Timestamps:** `Date.now()` returns milliseconds since Jan 1, 1970 (Unix Epoch). Always compare dates using timestamps (`d1.getTime() < Date.now()`).
* **Formatting:** `now.toISOString()` (APIs) or `now.toLocaleString("en-IN", { weekday: "long", timeZone: "Asia/Kolkata" })`.

---

## 5. Data Structures: Arrays, Objects, `Map`, `Set` & V8 Internals

### 5.1 Arrays & Essential Methods
| Method | Mutates Original? | Purpose & Notes |
| :--- | :--- | :--- |
| `push(x)` / `pop()` | Yes | Add/remove at **end** ($O(1)$) |
| `unshift(x)` / `shift()` | Yes | Add/remove at **start** ($O(N)$ — re-indexes) |
| `slice(start, end)` | **No** | Returns shallow copy of `[start, end)` |
| `splice(start, delCount, ...items)` | **Yes** | Insert/delete in-place; returns deleted items |
| `concat()` / `[...a, ...b]` | **No** | Merge arrays (`...` spread is preferred) |
| `flat(Infinity)` | **No** | Flattens nested arrays |
| `includes(x)` / `indexOf(x)` | **No** | Membership / index (`-1` if missing) |
| `join("-")` | **No** | Array → string |
| `forEach(fn)` | Depends | Side effects only; **always returns `undefined`**, cannot `break` |
| `map(fn)` | **No** | Transforms every element → new array |
| `filter(fn)` | **No** | Keeps elements where `fn` returns truthy → new array |
| `reduce((acc, cur) => ..., init)` | **No** | Reduces array to a single value |
| `find()` / `some()` / `every()` | **No** | First match / any match / all match |
| `sort((a, b) => a - b)` | **Yes** | **Always pass comparator** for numbers (default sorts as strings!) |

* **Shallow vs. Deep Copy:** `[...arr]` is a **shallow** copy (nested objects still share references). For deep copy, use `structuredClone(obj)`.

### 5.2 V8 Array Internals (Optimization Secret!)
V8 tracks an internal **Elements Kind** for every array and **never upgrades back** after a downgrade:
1. `PACKED_SMI_ELEMENTS` (`[1, 2, 3]`) — Small integers, dense, **fastest**.
2. `PACKED_DOUBLE_ELEMENTS` (`[1, 2, 3.5]`) — Doubles, still packed.
3. `PACKED_ELEMENTS` (`[1, "a", {}]`) — Generic mixed types, slower.
4. `HOLEY_ELEMENTS` (`arr[10] = 1` leaving empty slots) — **Slowest**! Forces bounds + prototype-chain `hasOwnProperty` checks and de-optimizes JIT code.
* **Rule:** Keep arrays dense (`push()`), avoid large index jumps, and avoid mixing types.

### 5.3 Objects, Destructuring & Property Descriptors
```js
const user = { name: "Ankit", role: "Dev", [mySym]: "secret" };
const { name, role: job } = user;              // Destructuring + rename
const merged = { ...obj1, ...obj2 };           // Shallow merge
Object.keys(user); Object.values(user); Object.entries(user);
Object.freeze(user);                           // Prevents add/update/delete
```
* **Property Descriptors:** Every property has `{ value, writable, enumerable, configurable }`. Inspect with `Object.getOwnPropertyDescriptor(obj, "key")` and customize with `Object.defineProperty(obj, "key", { writable: false, enumerable: false })`.

### 5.4 `Map`, `Set`, `WeakMap`, `WeakSet`
| Structure | Keys / Values | Iterable with `for...of`? | Key Feature |
| :--- | :--- | :--- | :--- |
| **`Map`** | Any type as key (objects, functions) | Yes (`[k, v]`) | Preserves insertion order, `.set()`, `.get()`, `.has()`, `.delete()`, `.size` |
| **`Set`** | Unique values | Yes | `.add()`, `.has()`, `.delete()`, `.size` ($O(1)$ lookup) |
| **`WeakMap` / `WeakSet`** | Object keys only | **No** | Weakly held — allows GC to collect keys automatically (prevents memory leaks) |

* **Loops:** Use `for...of` for iterables (`Array`, `String`, `Map`, `Set`) and `for...in` for plain `Object` keys.

---

## 6. Functions, Closures, `this` & `call` / `apply` / `bind`

* **First-Class Citizens:** Functions can be stored in variables, passed as arguments, and returned from other functions.
* **Rest Parameter (`...nums`):** Collects remaining arguments into an array (must be the last parameter).
* **Arrow Functions (`() => {}`):**
  * Implicit return without `{}`: `(a, b) => a + b` or `() => ({ name: "Ankit" })`.
  * **No own `this`:** Inherits `this` lexically from the outer scope. Cannot be used as constructors (`new`), and `call`/`apply`/`bind` cannot change their `this`.
* **IIFE (`(function(){ ... })();`):** Runs immediately to avoid polluting global scope (always put `;` before an IIFE).

### 6.1 Lexical Scope & Closures
A **Closure** is a function bundled together with its lexical (outer) environment — it remembers outer variables even after the outer function has returned.
```js
function makeCounter() {
  let count = 0; // Kept in Heap because inner() closes over it
  return () => ++count;
}
```
* **Classic `var` Loop Bug:** `for (var i = 1; i <= 3; i++)` shares one `i` across all callbacks; using `let` gives each iteration its own block-scoped `i`.

### 6.2 Controlling `this`: `call`, `apply`, `bind`
| Method | Executes Immediately? | Arguments Format | Returns |
| :--- | :--- | :--- | :--- |
| **`fn.call(ctx, a, b)`** | Yes | Comma-separated | Function result |
| **`fn.apply(ctx, [a, b])`** | Yes | Array | Function result |
| **`fn.bind(ctx, a, b)`** | **No** | Comma-separated | **New function** with permanently bound `this` |

---

## 7. Execution Context, Call Stack & Async JS (Event Loop)

### 7.1 Execution Context & Call Stack
1. **Global Execution Context (GEC)** is created first (`this` = `window` in browser, `{}` in Node).
2. Each context runs in **2 phases**:
   * **Memory Creation Phase:** Variables → `undefined` (`var`) or TDZ (`let`/`const`); Function declarations → full definition.
   * **Execution Phase:** Code runs line-by-line; values are assigned; each function call pushes a new **Function Execution Context (FEC)** onto the **LIFO Call Stack** and pops it on `return`.

### 7.2 Event Loop: Microtask Queue vs. Task Queue
```mermaid
flowchart LR
    CS["Call Stack (LIFO)"] -->|Async API| WA["Web APIs / Libuv<br/>(fetch, setTimeout, DOM)"]
    WA -->|Promises / queueMicrotask| MQ["Microtask Queue<br/>(HIGH Priority)"]
    WA -->|setTimeout / setInterval / Events| TQ["Task / Callback Queue<br/>(Normal Priority)"]
    MQ -->|When Call Stack empty| EL["Event Loop"]
    TQ -->|When Microtask Queue empty| EL
    EL --> CS
```
* **Priority Order:** Synchronous Call Stack → **All Microtasks** (`Promise.then`, `await`, `queueMicrotask`) → **One Macrotask** (`setTimeout`, `setInterval`, DOM event) → repeat!

### 7.3 Promises, `async / await` & `fetch()`
* **Promise States:** `pending` → `fulfilled` (`.then`) or `rejected` (`.catch`); `.finally()` runs always.
* **Combinators:** `Promise.all([...])` (fails fast if any rejects), `Promise.allSettled([...])` (waits for all), `Promise.race([...])` (first settled), `Promise.any([...])` (first fulfilled).
* **`fetch()` Trap:** HTTP `404` or `500` responses **do NOT reject** — they resolve into `.then()`! Always check `if (!response.ok) throw new Error(...)`, and always `await response.json()` (it also returns a Promise).

---

## 8. DOM Manipulation & Events (Browser)

* **Selection:** `getElementById()` (fastest), `querySelector()` (first CSS match), `querySelectorAll()` (returns **static `NodeList`** with `.forEach`), `getElementsByClassName()` (returns **live `HTMLCollection`** — convert with `Array.from()`).
* **`textContent` vs `innerText` vs `innerHTML`:**
  * `textContent`: All text (including hidden), fast, **XSS-safe** (preferred).
  * `innerText`: Only visible text (triggers slower layout reflow).
  * `innerHTML`: Parses HTML tags (risk of **XSS** if given untrusted input).
* **Traversing & Editing:** `parentElement`, `children` (elements only) vs `childNodes` (includes text/comments), `firstElementChild`, `nextElementSibling`, `createElement()`, `createTextNode()`, `appendChild()`, `replaceWith()`, `.remove()`.
* **Events & Delegation:**
  * Prefer `el.addEventListener("click", handler, useCapture)` (`false` = **Bubbling** bottom-up [default], `true` = **Capturing** top-down).
  * `e.preventDefault()` stops form reload; `e.stopPropagation()` stops bubbling.
  * **Event Delegation:** Attach **one** listener on a parent container and inspect `e.target` — saves memory on large lists.

---

## 9. Prototypes, Classes, Getters/Setters & Modern JS

* **Prototype Chain:** Every object has `[[Prototype]]` pointing up to `Object.prototype` → `null`. Use `Object.setPrototypeOf(child, parent)` instead of legacy `__proto__`.
* **`new` Keyword (4 steps):** (1) Creates empty `{}` → (2) Links `[[Prototype]]` to `Constructor.prototype` → (3) Calls constructor with `this` bound to new object → (4) Returns object.
* **ES6 Classes:** Syntactic sugar over prototypes. Methods live on `Class.prototype` (shared, memory-efficient). Supports `extends`, `super()`, `static` methods, and `#private` fields.
* **Getters & Setters (`get` / `set`):** Always use a backing property (`this._password`) — writing `this.password = val` inside `set password(val)` causes **infinite recursion (Stack Overflow)**!
* **Production Utilities:**
  * **Debounce:** Wait until user stops typing for $N$ ms (search boxes).
  * **Throttle:** Run at most once every $N$ ms (scroll/resize handlers).

---

## 10. Quick Revision Cheat Sheet

| Topic / Trap | Rule of Thumb |
| :--- | :--- |
| **`==` vs `===`** | Always use `===`; `??` for `null`/`undefined` defaults |
| **`fetch()` errors** | `404`/`500` resolve! Always check `if (!res.ok)` |
| **Event Loop** | Sync → **Microtasks** (Promises) → **Macrotasks** (`setTimeout`) |
| **V8 Arrays** | Keep dense (`push()`); holes (`arr[10] = 1`) kill performance |
| **`bind` vs `call`/`apply`** | `call`/`apply` run immediately; `bind` returns a new function |
| **Getter/Setter** | Use `_prop` backing field to avoid Stack Overflow |
