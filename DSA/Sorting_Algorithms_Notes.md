# Sorting Algorithms — Complete Detailed Study & Production Notes

> **Category:** `DSA`  
> **Source Reference:** Sorting Algorithms Complete Guide (18 Sections — enriched with edge-case fixes, Timsort/External Sort, and production gotchas)

---

## 0. Quick Overview (What & Why in Production)
* **What it is:** Sorting arranges records by key order—either by comparing elements directly ($\Omega(n\log n)$ lower bound) or by exploiting integer digits/buckets ($O(n + k)$).
* **Why it matters in production:** Enables $O(\log n)$ binary search, accelerates SQL `ORDER BY` / `MERGE JOIN` / `DISTINCT`, deduplicates logs, and powers ranking feeds—while picking the wrong sort (e.g., unstable sort on multi-column tables or unbounded Counting Sort on sparse IDs) causes subtle bugs or OOM crashes.

---

## Table of Contents

1. [Introduction, Classification & Core Terminologies](#1-introduction-classification--core-terminologies)
2. [Basic Comparison Sorts ($O(n^2)$): Bubble, Selection & Insertion](#2-basic-comparison-sorts-on2-bubble-selection--insertion)
3. [Efficient Comparison Sorts ($O(n \log n)$): Merge, Quick & Heap](#3-efficient-comparison-sorts-on-log-n-merge-quick--heap)
4. [Non-Comparison Sorts: Counting, Radix & Bucket](#4-non-comparison-sorts-counting-radix--bucket)
5. [Master Comparison Table & Algorithm Selection Guide](#5-master-comparison-table--algorithm-selection-guide)
6. [Interview Insights, C++ STL Sort & Key Revision Points](#6-interview-insights-c-stl-sort--key-revision-points)
7. [Production Sorts (Timsort & External Sort) & Common Gotchas](#7-production-sorts-timsort--external-sort--common-gotchas)

---

## 1. Introduction, Classification & Core Terminologies

### 1.1 What Is Sorting?
**Sorting** is the process of arranging elements in a defined order:
* **Ascending Order:** `1 2 3 4 5`
* **Descending Order:** `5 4 3 2 1`

**Why Sorting Matters:**
* Makes searching drastically faster (e.g., enables Binary Search in $O(\log n)$).
* Keeps data organized and structured.
* Core building block in databases, operating systems, networking, and file systems.

### 1.2 Types of Sorting Algorithms

```mermaid
flowchart TD
    S["Sorting Algorithms"] --> CS["Comparison-Based Sorts<br/>(Compare elements directly)"]
    S --> NCS["Non-Comparison Sorts<br/>(Use keys, digits, or buckets)"]
    CS --> B["Bubble Sort"]
    CS --> SE["Selection Sort"]
    CS --> I["Insertion Sort"]
    CS --> M["Merge Sort"]
    CS --> Q["Quick Sort"]
    CS --> H["Heap Sort"]
    NCS --> C["Counting Sort"]
    NCS --> R["Radix Sort"]
    NCS --> BK["Bucket Sort"]
```

### 1.3 Important Terminologies

#### Stable Sorting
Equal elements **preserve their original relative order** after sorting.
* **Example:** Input `4a, 2, 4b, 1` $\longrightarrow$ Stable output: `1, 2, 4a, 4b` (`4a` remains before `4b`).
* **Stable Algorithms:** Bubble Sort, Insertion Sort, Merge Sort, Counting Sort, Radix Sort.
* **Unstable Algorithms:** Selection Sort, Quick Sort, Heap Sort.

#### In-Place Sorting
Sorts the array using only **$O(1)$ constant auxiliary memory** (or $O(\log n)$ recursion stack in Quick Sort's case), modifying the input array directly.
* **In-Place:** Bubble Sort, Selection Sort, Insertion Sort, Quick Sort, Heap Sort.
* **Not In-Place:** Merge Sort ($O(n)$ temporary array), Counting Sort ($O(k)$ count array), Radix Sort.

---

## 2. Basic Comparison Sorts ($O(n^2)$): Bubble, Selection & Insertion

### 2.1 Bubble Sort
* **Idea:** Repeatedly compare and swap adjacent elements if they are in the wrong order (`left > right`). After each pass, the **largest unsorted element "bubbles up"** to its final position at the end.
* **Algorithm:**
  1. Compare adjacent elements `arr[j]` and `arr[j + 1]`.
  2. Swap if `arr[j] > arr[j + 1]`.
  3. Repeat for all unsorted elements; after pass `i`, the last `i + 1` elements are fixed.
  4. **Optimization:** Track a `swapped` flag—if no swaps occur in a full pass, the array is already sorted, so `break` early (achieves $O(n)$ Best Case).

* **Dry Run (`[5, 1, 4, 2]`):**
  * **Pass 1:** `[1, 5, 4, 2]` $\to$ `[1, 4, 5, 2]` $\to$ `[1, 4, 2, 5]` (`5` fixed)
  * **Pass 2:** `[1, 4, 2, 5]` $\to$ `[1, 2, 4, 5]` (`4` fixed $\to$ sorted)

```cpp
#include <bits/stdc++.h>
using namespace std;

void bubbleSort(vector<int>& arr) {
    int n = arr.size();
    for (int i = 0; i < n - 1; i++) {
        bool swapped = false;
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                swap(arr[j], arr[j + 1]);
                swapped = true;
            }
        }
        if (!swapped) break; // Early exit for already-sorted array
    }
}

int main() {
    vector<int> arr = {5, 1, 4, 2, 8};
    bubbleSort(arr);
    for (int x : arr) cout << x << " ";
}
```
* **Complexity:** Best $O(n)$ | Average $O(n^2)$ | Worst $O(n^2)$ | Space $O(1)$ | **Stable:** Yes | **In-Place:** Yes.

---

### 2.2 Selection Sort
* **Idea:** Repeatedly find the **minimum element** in the unsorted portion and swap it into the front of the unsorted portion.
* **Algorithm:**
  1. Find the index `mini` of the smallest element in `arr[i..n-1]`.
  2. Swap `arr[i]` with `arr[mini]`.
  3. Repeat for `i = 0` to `n - 2`.

* **Dry Run (`[64, 25, 12, 22, 11]`):**
  * **After Pass 1:** `11, 25, 12, 22, 64` (swapped `64` and `11`)
  * **After Pass 2:** `11, 12, 25, 22, 64` (swapped `25` and `12`)

```cpp
#include <bits/stdc++.h>
using namespace std;

void selectionSort(vector<int>& arr) {
    int n = arr.size();
    for (int i = 0; i < n - 1; i++) {
        int mini = i;
        for (int j = i + 1; j < n; j++) {
            if (arr[j] < arr[mini]) {
                mini = j;
            }
        }
        swap(arr[i], arr[mini]);
    }
}

int main() {
    vector<int> arr = {64, 25, 12, 22, 11};
    selectionSort(arr);
    for (int x : arr) cout << x << " ";
}
```
* **Complexity:** Best $O(n^2)$ | Average $O(n^2)$ | Worst $O(n^2)$ | Space $O(1)$ | **Stable:** No | **In-Place:** Yes.

---

### 2.3 Insertion Sort
* **Idea:** Build the sorted portion **one element at a time**, just like arranging playing cards in your hand.
* **Algorithm:**
  1. Treat the first element `arr[0]` as already sorted.
  2. Pick `key = arr[i]` and shift all elements in `arr[0..i-1]` greater than `key` one position to the right.
  3. Insert `key` into its correct gap (`arr[j + 1] = key`).

* **Dry Run (`[5, 2, 4, 6, 1]`):**
  * **Insert `2`:** `2, 5, 4, 6, 1`
  * **Insert `4`:** `2, 4, 5, 6, 1`

```cpp
#include <bits/stdc++.h>
using namespace std;

void insertionSort(vector<int>& arr) {
    int n = arr.size();
    for (int i = 1; i < n; i++) {
        int key = arr[i];
        int j = i - 1;
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = key;
    }
}

int main() {
    vector<int> arr = {5, 2, 4, 6, 1, 3};
    insertionSort(arr);
    for (int x : arr) cout << x << " ";
}
```
* **Complexity:** Best $O(n)$ (nearly/already sorted) | Average $O(n^2)$ | Worst $O(n^2)$ | Space $O(1)$ | **Stable:** Yes | **In-Place:** Yes.

---

## 3. Efficient Comparison Sorts ($O(n \log n)$): Merge, Quick & Heap

### 3.1 Merge Sort
* **Idea:** **Divide and Conquer** algorithm:
  1. **Divide** the array into two halves at `mid = low + (high - low) / 2`.
  2. **Conquer:** Recursively sort the left half and right half.
  3. **Merge:** Combine the two sorted halves into a single sorted sequence using a temporary buffer.

```mermaid
flowchart TD
    A["[38, 27, 43, 3, 9, 82, 10]"] --> B["[38, 27, 43, 3]"]
    A --> C["[9, 82, 10]"]
    B --> D["[38, 27]"]
    B --> E["[43, 3]"]
    C --> F["[9, 82]"]
    C --> G["[10]"]
    D --> M1["Merge → [27, 38]"]
    E --> M2["Merge → [3, 43]"]
    F --> M3["Merge → [9, 82]"]
    M1 --> M4["Merge → [3, 27, 38, 43]"]
    M2 --> M4
    M3 --> M5["Merge → [9, 10, 82]"]
    G --> M5
    M4 --> RES["Final Merge → [3, 9, 10, 27, 38, 43, 82]"]
    M5 --> RES
```

```cpp
#include <bits/stdc++.h>
using namespace std;

void merge(vector<int>& arr, int low, int mid, int high) {
    vector<int> temp;
    int left = low;
    int right = mid + 1;

    while (left <= mid && right <= high) {
        if (arr[left] <= arr[right]) { // '<=' keeps Merge Sort STABLE
            temp.push_back(arr[left++]);
        } else {
            temp.push_back(arr[right++]);
        }
    }
    while (left <= mid)   temp.push_back(arr[left++]);
    while (right <= high) temp.push_back(arr[right++]);

    for (int i = low; i <= high; i++) {
        arr[i] = temp[i - low];
    }
}

void mergeSort(vector<int>& arr, int low, int high) {
    if (low >= high) return;
    int mid = low + (high - low) / 2;
    mergeSort(arr, low, mid);
    mergeSort(arr, mid + 1, high);
    merge(arr, low, mid, high);
}

int main() {
    vector<int> arr = {38, 27, 43, 3, 9, 82, 10};
    mergeSort(arr, 0, arr.size() - 1);
    for (int x : arr) cout << x << " ";
}
```
* **Complexity:** Best $O(n \log n)$ | Average $O(n \log n)$ | Worst $O(n \log n)$ | Space $O(n)$ | **Stable:** Yes | **In-Place:** No.

---

### 3.2 Quick Sort
* **Idea:** Pick a **pivot** element and **partition** the array so that elements $\le$ pivot move to the left and elements $>$ pivot move to the right, placing the pivot at its final sorted index `pIndex`.
* **Algorithm:**
  1. Choose a pivot (here `arr[low]`).
  2. Partition `arr[low..high]` around the pivot to get `pIndex`.
  3. Recursively sort `arr[low..pIndex - 1]` and `arr[pIndex + 1..high]`.

```mermaid
flowchart LR
    P["Pick Pivot (e.g., arr[low])"] --> PART["Partition:<br/>Left ≤ Pivot | Pivot at pIndex | Right > Pivot"]
    PART --> L["quickSort(low, pIndex - 1)"]
    PART --> R["quickSort(pIndex + 1, high)"]
```

```cpp
#include <bits/stdc++.h>
using namespace std;

int partition(vector<int>& arr, int low, int high) {
    int pivot = arr[low];
    int i = low;
    int j = high;

    while (i < j) {
        while (i <= high - 1 && arr[i] <= pivot) i++; // Bounds check BEFORE indexing!
        while (j >= low + 1  && arr[j] > pivot)  j--;
        if (i < j) swap(arr[i], arr[j]);
    }
    swap(arr[low], arr[j]); // Place pivot in its correct sorted position
    return j;
}

void quickSort(vector<int>& arr, int low, int high) {
    if (low < high) {
        int pIndex = partition(arr, low, high);
        quickSort(arr, low, pIndex - 1);
        quickSort(arr, pIndex + 1, high);
    }
}

int main() {
    vector<int> arr = {4, 6, 2, 5, 7, 9, 1, 3};
    quickSort(arr, 0, arr.size() - 1);
    for (int x : arr) cout << x << " ";
}
```
* **Complexity:** Best $O(n \log n)$ | Average $O(n \log n)$ | Worst $O(n^2)$ (already sorted input with fixed `arr[low]` pivot — **fix:** pick a **random** or **median-of-three** pivot and swap it with `arr[low]` before partitioning!) | Space $O(\log n)$ (recursion stack) | **Stable:** No | **In-Place:** Yes.

---

### 3.3 Heap Sort
* **Idea:** Leverages a **Binary Max Heap** (0-based indexing: left child `2*i + 1`, right child `2*i + 2`):
  1. **Build Max Heap** bottom-up from the last non-leaf node (`i = n/2 - 1` down to `0`) in $O(n)$.
  2. Repeatedly **swap the root** (`arr[0]`, the maximum) with the last unsorted element `arr[i]`.
  3. **Heapify** the reduced heap `arr[0..i-1]` in $O(\log n)$.

```mermaid
flowchart LR
    B["1. Build Max Heap<br/>(i = n/2 - 1 down to 0)<br/>O(n)"] --> SW["2. Swap Root arr[0]<br/>with Last Unsorted arr[i]"]
    SW --> HF["3. Heapify Root (size = i)<br/>O(log n)"]
    HF -->|"Repeat for i = n-1 down to 1"| SW
```

```cpp
#include <bits/stdc++.h>
using namespace std;

void heapify(vector<int>& arr, int n, int i) {
    int largest = i;
    int left = 2 * i + 1;
    int right = 2 * i + 2;

    if (left < n && arr[left] > arr[largest])   largest = left;
    if (right < n && arr[right] > arr[largest]) largest = right;

    if (largest != i) {
        swap(arr[i], arr[largest]);
        heapify(arr, n, largest);
    }
}

void heapSort(vector<int>& arr) {
    int n = arr.size();
    // 1. Build Max Heap
    for (int i = n / 2 - 1; i >= 0; i--) {
        heapify(arr, n, i);
    }
    // 2. Extract elements one by one
    for (int i = n - 1; i > 0; i--) {
        swap(arr[0], arr[i]);
        heapify(arr, i, 0);
    }
}

int main() {
    vector<int> arr = {12, 11, 13, 5, 6, 7};
    heapSort(arr);
    for (int x : arr) cout << x << " ";
}
```
* **Complexity:** Best $O(n \log n)$ | Average $O(n \log n)$ | Worst $O(n \log n)$ | Space $O(1)$ | **Stable:** No | **In-Place:** Yes.

---

## 4. Non-Comparison Sorts: Counting, Radix & Bucket

Non-comparison sorts break the $\Omega(n \log n)$ comparison-sort lower bound by exploiting numeric range or digit structure.

### 4.1 Counting Sort
* **Idea:** Count the frequency of every element in an auxiliary `count[]` array and reconstruct the sorted sequence. Works efficiently only when the value range $k = \text{max} - \text{min} + 1$ is reasonably small ($k = O(n)$).
* **Handling Negative Numbers:** Shift values by `offset = -minVal` so `arr[i] - minVal` maps cleanly to `0 .. (maxVal - minVal)`.

```cpp
#include <bits/stdc++.h>
using namespace std;

// Safe for empty arrays & negative integers; uses prefix-sum placement (Stable!)
void countingSort(vector<int>& arr) {
    if (arr.empty()) return;
    int mini = *min_element(arr.begin(), arr.end());
    int maxi = *max_element(arr.begin(), arr.end());
    int range = maxi - mini + 1;

    vector<int> count(range, 0), output(arr.size());
    for (int x : arr) count[x - mini]++;
    for (int i = 1; i < range; i++) count[i] += count[i - 1]; // Prefix sums preserve stability
    for (int i = (int)arr.size() - 1; i >= 0; i--) {
        output[--count[arr[i] - mini]] = arr[i];
    }
    arr = move(output);
}

int main() {
    vector<int> arr = {4, -2, 2, 8, 3, -2, 1};
    countingSort(arr);
    for (int x : arr) cout << x << " ";
}
```
* **Complexity:** Time $O(n + k)$ | Space $O(n + k)$ | **Stable:** Yes (backwards loop + prefix sums preserves relative order of records) | **In-Place:** No.

---

### 4.2 Radix Sort
* **Idea:** Sort integers **digit by digit** from the Least Significant Digit (LSD: units, tens, hundreds...) to the Most Significant Digit, using a **stable Counting Sort** as the subroutine for each digit place.

```cpp
void countingSortByDigit(vector<int>& arr, int exp) {
    int n = arr.size();
    vector<int> output(n), count(10, 0);

    for (int i = 0; i < n; i++) count[(arr[i] / exp) % 10]++;
    for (int i = 1; i < 10; i++) count[i] += count[i - 1]; // Prefix sums (keeps it stable)
    for (int i = n - 1; i >= 0; i--) {
        int digit = (arr[i] / exp) % 10;
        output[--count[digit]] = arr[i];
    }
    arr = move(output);
}

void radixSort(vector<int>& arr) {
    if (arr.empty()) return; // Note: shift by -min or split negatives if negatives exist
    int maxi = *max_element(arr.begin(), arr.end());
    for (int exp = 1; maxi / exp > 0; exp *= 10) {
        countingSortByDigit(arr, exp);
    }
}
```
* **Complexity:** Time $O(d \times (n + k))$ where $d$ = number of digits and $k$ = digit base/range (e.g., $10$, or $256$ in byte-wise production radix sorts) | **Stable:** Yes | **In-Place:** No.

---

### 4.3 Bucket Sort
* **Idea:**
  1. Distribute elements into $n$ empty **buckets** based on value range.
  2. Sort each bucket individually (typically with Insertion Sort).
  3. Concatenate all buckets in order.
* **Best Use Case:** **Uniformly distributed** floating-point data (e.g., values in $[0, 1)$), achieving **$O(n)$ average time** (degrades to $O(n^2)$ if all elements fall into 1 bucket!).

```cpp
void bucketSort(vector<float>& arr) {
    int n = arr.size();
    if (n <= 1) return;
    vector<vector<float>> buckets(n);

    for (float x : arr) {
        int bi = min(n - 1, max(0, int(n * x))); // Clamp so x == 1.0 never goes out of bounds!
        buckets[bi].push_back(x);
    }
    for (auto& b : buckets) sort(b.begin(), b.end());

    int idx = 0;
    for (auto& b : buckets)
        for (float x : b) arr[idx++] = x;
}
```

---

## 5. Master Comparison Table & Algorithm Selection Guide

### 5.1 Complete Sorting Complexity & Property Matrix

| Algorithm | Best Time | Average Time | Worst Time | Aux Space | Stable | In-Place |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Bubble Sort** | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Yes | Yes |
| **Selection Sort** | $O(n^2)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | No | Yes |
| **Insertion Sort** | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Yes | Yes |
| **Merge Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ | Yes | No |
| **Quick Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ | $O(\log n)$ | No | Yes |
| **Heap Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(1)$ | No | Yes |
| **Counting Sort** | $O(n + k)$ | $O(n + k)$ | $O(n + k)$ | $O(k)$ | Yes | No |
| **Radix Sort** | $O(d(n + k))$ | $O(d(n + k))$ | $O(d(n + k))$ | $O(n + k)$ | Yes | No |

### 5.2 Which Sorting Algorithm to Use?

| Situation | Best Choice |
| :--- | :--- |
| **Small arrays** | Insertion Sort |
| **Nearly sorted arrays** | Insertion Sort |
| **Guaranteed $O(n \log n)$ worst case** | Merge Sort / Heap Sort |
| **Fastest average practical performance** | Quick Sort |
| **Memory is tightly constrained ($O(1)$)** | Heap Sort |
| **Stable sorting required** | Merge Sort |
| **Small bounded integer range** | Counting Sort |

```mermaid
flowchart TD
    Q["Choose a Sorting Algorithm"] --> Q1{"Small or Nearly Sorted?"}
    Q1 -->|"Yes"| A1["Insertion Sort"]
    Q1 -->|"No"| Q2{"Small Integer Range?"}
    Q2 -->|"Yes"| A2["Counting Sort"]
    Q2 -->|"No"| Q3{"Stability Required?"}
    Q3 -->|"Yes"| A3["Merge Sort / std::stable_sort"]
    Q3 -->|"No"| Q4{"Strict O(1) Memory & Worst-Case O(n log n)?"}
    Q4 -->|"Yes"| A4["Heap Sort"]
    Q4 -->|"No (Fastest Avg)"| A5["Quick Sort / std::sort (IntroSort)"]
```

---

## 6. Interview Insights, C++ STL Sort & Key Revision Points

### 6.1 Frequently Asked Interview Questions
* **Why is Quick Sort preferred over Merge Sort / Heap Sort in practice?**
  * **Cache-friendly** (sequential memory access exhibits strong spatial locality).
  * **In-place** (no $O(n)$ heap allocation overhead like Merge Sort).
  * Lower constant factors make it faster practically.
* **Why is Merge Sort preferred for Linked Lists?**
  * Requires **no random access** (unlike Quick Sort or Heap Sort).
  * Splitting via slow/fast pointers and merging two sorted linked lists requires **$O(1)$ extra node space** (just pointer rewiring).
* **Why is Heap Sort not commonly used in practice?**
  * **Poor cache locality** (parent-child jumps like `i` $\to$ `2i + 1` scatter across memory).
  * Slower practically than Quick Sort despite having a guaranteed $O(n \log n)$ worst case.

### 6.2 C++ STL `std::sort()` & `std::stable_sort()`

```mermaid
flowchart LR
    STL["std::sort() — IntroSort<br/>Guaranteed O(n log n)"] --> QS["Quick Sort<br/>(Default fast partitioning)"]
    STL --> HS["Heap Sort<br/>(Fallback if recursion depth exceeds 2·log₂n)"]
    STL --> IS["Insertion Sort<br/>(Used for small subarrays)"]
```

```cpp
// 1. Standard Sort (IntroSort: Quick + Heap + Insertion) — O(n log n), Unstable
sort(arr.begin(), arr.end());                  // Ascending
sort(arr.begin(), arr.end(), greater<int>());  // Descending

// 2. Stable Sort (Uses Merge Sort internally) — O(n log n), Stable
stable_sort(arr.begin(), arr.end());
```

### 6.3 Quick One-Line Revision Points
* **Bubble Sort** $\longrightarrow$ Adjacent swapping
* **Selection Sort** $\longrightarrow$ Select minimum and place at front
* **Insertion Sort** $\longrightarrow$ Insert next element into its correct sorted position
* **Merge Sort** $\longrightarrow$ Divide & Merge
* **Quick Sort** $\longrightarrow$ Pivot partitioning
* **Heap Sort** $\longrightarrow$ Binary Heap extraction
* **Counting Sort** $\longrightarrow$ Frequency counting
* **Radix Sort** $\longrightarrow$ Digit-wise stable sorting
* **Bucket Sort** $\longrightarrow$ Distribute into buckets & sort individually

---

## 7. Production Sorts (Timsort & External Sort) & Common Gotchas

### 7.1 What Production Runtimes Actually Run
* **Timsort (Python `list.sort()` / `sorted()`, Java `Arrays.sort(Object[])`):**
  * **Hybrid Stable Sort:** Scans input for already-sorted runs (ascending or descending), extends short runs to size ~32–64 with **Insertion Sort**, and merges runs using **Merge Sort** with galloping optimizations.
  * **Why it wins in real systems:** Real-world datasets are rarely purely random—they contain partial order (timestamps, logs). Timsort hits **$O(n)$ on nearly sorted data**, **$O(n\log n)$ worst case**, and stays **100% stable**.
* **External Sorting (K-Way Merge for 100+ GB Datasets):**
  * When data exceeds available RAM (databases, Spark, log compaction):
    1. Read RAM-sized chunks (e.g., 512 MB), sort each with QuickSort/Timsort, and write sorted temp files to disk.
    2. Open all $K$ sorted files and perform a **K-Way Merge using a Min-Heap** of size $K$ (writing sorted output sequentially).

### 7.2 Common Mistakes & Gotchas
1. **Unbounded Counting Sort on Sparse Keys:** Running Counting Sort on `[1, 1000000000]` tries to allocate a 4 GB array for just 2 elements! Check `max - min` before choosing Counting Sort.
2. **Breaking Stability in Merge Sort:** Using `arr[left] < arr[right]` instead of `<=` swaps equal elements from the right subarray ahead of the left subarray.
3. **Bucket Sort `x == 1.0` Crash:** Indexing `buckets[int(n * x)]` when `x == 1.0` accesses `buckets[n]` (out of bounds). Always clamp with `min(n - 1, ...)`.
4. **C++ `std::sort` Comparator Strict Weak Ordering Bug:** Never return `true` for equal elements in custom comparators (`return a <= b;` causes **undefined behavior / segfaults**!). Always use strict `<` (`return a < b;`).
5. **Non-Randomized Quick Sort on Sorted Inputs:** Using a fixed `arr[low]` pivot on already-sorted data hits **$O(n^2)$ time and $O(n)$ stack overflow**. Always pick a random or median-of-three pivot.