# C Language — Complete Revision & Production Notes

> **Category:** `C`  
> **Scope:** Complete 11-chapter C programming guide — Variables, Operators, Conditionals, Loops, Functions & Recursion, Pointers, Arrays, Strings, Structures, File I/O, and Dynamic Memory Allocation.

---

## 1. Quick Overview (What & Why)
* **What it is:** C is a fast, procedural programming language that gives you direct control over memory and hardware.
* **Why it matters:** Operating systems (Linux, Windows kernels), embedded systems, databases, and compilers are built in C. Learning C builds a rock-solid mental model of **how memory, pointers, arrays, and strings actually work** under the hood in every other language.

---

## 2. Chapter 1 — Variables, Data Types, Constants, Keywords & I/O

### 2.1 Variables & Naming Rules
A **variable** is simply a named box in memory (RAM) that stores a value.

**Rules for naming variables:**
1. **Case-sensitive:** `age` and `Age` are two different variables.
2. **First character:** Must start with a letter (`a-z`, `A-Z`) or an underscore (`_`).
3. **No spaces or commas:** `my age` or `my,age` is invalid.
4. **No special symbols:** Only `_` is allowed (no `@`, `#`, `$`, `-`).
5. **Use meaningful names:** Write `totalPrice` instead of `x` so anyone reading your code understands it immediately.

### 2.2 Data Types & Memory Sizes
| Data Type | Classic 16-bit Size (Bytes) | Modern 32/64-bit Size (Bytes) | Format Specifier | What It Stores |
| :--- | :--- | :--- | :--- | :--- |
| `char` / `signed char` | 1 | 1 | `%c` | Single character (`'A'`, `'#'`) |
| `unsigned char` | 1 | 1 | `%c` | Unsigned character (`0` to `255`) |
| `int` / `signed int` | 2 | **4** | `%d` | Whole numbers (`-10`, `0`, `42`) |
| `unsigned int` | 2 | **4** | `%u` | Non-negative whole numbers |
| `short int` / `unsigned short int` | 2 | 2 | `%hd` / `%hu` | Small whole numbers |
| `long int` / `unsigned long int` | 4 | 4 or 8 | `%ld` / `%lu` | Large whole numbers |
| `float` | 4 | 4 | `%f` | Decimal numbers (~6 digits precision) |
| `double` | 8 | 8 | `%lf` | High-precision decimals (~15 digits) |
| `long double` | 10 | 12 or 16 | `%Lf` | Extended-precision decimals |

> **Important Note:** Older textbooks (Turbo C) list `int` as 2 bytes, while modern compilers (GCC/Clang on 64-bit OS) use **4 bytes**. Never hardcode sizes — always use `sizeof(int)` in real code.  
> **What C does NOT have natively:** `boolean` (use `<stdbool.h>` in C99+ for `bool`), `string` (C uses `char` arrays ending in `'\0'`), and `class`/`object` (C is procedural, not OOP).

### 2.3 Constants & Keywords
* **Constants:** Fixed values that do not change during execution.
  * **Integer constants:** `1`, `2`, `0`, `-1`, `-2`
  * **Real (floating) constants:** `1.0`, `3.14`, `-2.4`
  * **Character constants:** `'a'`, `'A'`, `'#'`, `'&'` (always in single quotes)
  * *Tip:* Use `const int MAX = 100;` or `#define PI 3.14` to create named constants.
* **Keywords:** Reserved words that have special meaning to the compiler. Standard ANSI C has **32 keywords** (e.g., `int`, `return`, `if`, `else`, `for`, `while`, `struct`, `typedef`, `void`, `const`). You **cannot** use keywords as variable names.

### 2.4 Program Structure, Comments, Output & Input
```c
#include <stdio.h>   // Preprocessor directive: includes standard input/output functions

int main() {         // Program execution always starts from main()
    // Single-line comment (ignored by compiler)
    /* Multi-line
       comment */

    int age;
    float pi = 3.14;
    char star = '*';

    printf("Enter your age: ");
    scanf("%d", &age);                 // &age passes the memory address of age

    printf("Age is %d\n", age);        // \n moves cursor to the next line
    printf("Value of pi is %f\n", pi);
    printf("Star looks like %c\n", star);

    return 0;        // 0 = program finished with no errors; non-zero = error
}
```
* Every statement ends with `;` (statement terminator).
* **Compilation:** A compiler translates C code (`hello.c`) into machine code:
  ```bash
  gcc hello.c          # Compiles to a.exe (Windows) or a.out (Linux/macOS)
  ./a.out              # Runs on Linux/macOS (or ./a.exe on Windows)
  ```

---

## 3. Chapter 2 — Instructions & Operators

### 3.1 Types of Instructions
1. **Type Declaration Instructions:** Declare a variable before using it (`int a = 5;`).
2. **Arithmetic Instructions:** Combine operands and operators.
   * **Rule:** Only a **single variable** is allowed on the left-hand side (`a = b + c;` is valid; `b + c = a;` is invalid).
   * **Power:** Use `pow(x, y)` from `#include <math.h>`. Do **not** use `x ^ y` — in C, `^` is the bitwise XOR operator!
   * **Modulo (`%`):** Returns the remainder for **integers only** (the sign of the result follows the numerator).
3. **Control Instructions:** Control the flow of execution:
   * **Sequence Control:** Line-by-line execution.
   * **Decision Control:** `if-else`.
   * **Loop Control:** `for`, `while`, `do-while`.
   * **Case Control:** `switch`.

### 3.2 Type Conversion (Implicit vs Explicit)
When mixing types in an operation, C promotes to the larger type:
* `int op int` → `int` (e.g., `5 / 2` gives `2`, **not** `2.5`!)
* `int op float` → `float` (e.g., `5 / 2.0` gives `2.5`)
* `float op float` → `float`

* **Implicit Conversion:** Done automatically by the compiler.
* **Explicit Conversion (Type Casting):** Forced manually by the programmer:
  ```c
  int a = (int) 1.999999; // Result: 1 (decimal part is truncated, not rounded)
  ```

### 3.3 Operators & Precedence
| Category | Operators | Notes |
| :--- | :--- | :--- |
| **Arithmetic** | `+`, `-`, `*`, `/`, `%` | `%` works only on integers |
| **Relational** | `==`, `>`, `>=`, `<`, `<=`, `!=` | Returns `1` (True) or `0` (False) |
| **Logical** | `&&` (AND), `\|\|` (OR), `!` (NOT) | Used to combine conditions |
| **Bitwise** | `&`, `\|`, `^` | Operates on individual bits |
| **Assignment** | `=`, `+=`, `-=`, `*=`, `/=`, `%=` | `a += b` is shorthand for `a = a + b` |
| **Ternary** | `cond ? true_expr : false_expr` | Single-line `if-else` |

**Precedence Order (Highest → Lowest):**
1. `!` (Logical NOT)
2. `*`, `/`, `%` (Arithmetic — Left to Right associativity)
3. `+`, `-` (Arithmetic — Left to Right associativity)
4. `<`, `<=`, `>`, `>=` → `==`, `!=` (Relational)
5. `&&` → `||` (Logical)
6. `=` (Assignment)

```c
// Example: Check if x is a 2-digit positive number
if (x > 9 && x < 100) {
    printf("2-digit number\n");
}
```

---

## 4. Chapter 3 — Conditional Statements

### 4.1 `if`, `else if`, `else`
* `else` is optional.
* In an `if / else if / else` ladder, conditions are checked top-to-bottom. As soon as **one** condition is true, the rest are skipped.

```c
int marks = 75;
if (marks >= 90) {
    printf("Grade A\n");
} else if (marks >= 60) {
    printf("Grade B\n");
} else {
    printf("Grade C\n");
}
```

### 4.2 `switch` Statement
* Cleaner than long `else-if` chains when checking exact integer/character matches.
* **Always use `break;`:** Without `break`, execution "falls through" and runs every case below the matched one.
* Cases can appear in any order, and nested `switch` statements are allowed.

```c
int day = 2;
switch (day) {
    case 1: printf("Monday\n"); break;
    case 2: printf("Tuesday\n"); break;
    default: printf("Other day\n");
}
```

### 4.3 Ternary Operator & Character Comparisons
```c
// Ternary operator
marks <= 30 ? printf("FAIL\n") : printf("PASS\n");

// Characters can be compared directly using ASCII values
char ch = 'b';
if (ch >= 'a' && ch <= 'z') {   // Same as (ch >= 97 && ch <= 122)
    printf("Lowercase letter\n");
}
```

---

## 5. Chapter 4 — Loop Control Statements

Loops repeat a block of code until a condition becomes false.

| Loop | Syntax | Key Behavior |
| :--- | :--- | :--- |
| **`for`** | `for (init; condition; update) { ... }` | Best when you know the number of iterations. Counter can be `int`, `float`, or `char`. |
| **`while`** | `while (condition) { ... }` | Checks condition **before** running. Might run 0 times. |
| **`do-while`** | `do { ... } while (condition);` | Checks condition **after** running. Guaranteed to run **at least once** (note the `;` at the end). |

### Increment / Decrement & Loop Control
* `i++` (post-increment): uses `i` first, then adds 1.
* `++i` (pre-increment): adds 1 first, then uses `i`.
* `break;`: exits the loop immediately.
* `continue;`: skips the rest of the current iteration and jumps to the next one.
* **Avoid infinite loops:** A loop whose condition never becomes false (e.g., `while (1)` without a `break`) hangs the program and wastes CPU.

```c
for (int i = 1; i <= 5; i++) {
    if (i == 3) continue; // Skips printing 3
    printf("%d ", i);     // Output: 1 2 4 5
}
```

---

## 6. Chapter 5 — Functions & Recursion

### 6.1 Functions
A **function** is a reusable block of code that performs a specific task. Execution always starts in `main()`, which calls other functions directly or indirectly.

**3 Parts of a Function:**
1. **Prototype (Declaration):** Tells the compiler the function's name, return type, and parameters.
2. **Definition:** Contains the actual code body.
3. **Call:** Executes the function.

```c
#include <stdio.h>

int sum(int a, int b); // 1. Prototype (a, b are formal parameters)

int main() {
    int result = sum(5, 10); // 3. Call (5, 10 are actual arguments)
    printf("Sum = %d\n", result);
    return 0;
}

int sum(int a, int b) {      // 2. Definition
    return a + b;            // A function can return only ONE value at a time
}
```
* **Library vs. User-Defined:** `printf()` and `scanf()` are built-in library functions; `sum()` above is user-defined.
* **Argument vs. Parameter:**
  * **Arguments (Actual Parameters):** Values passed in the function call (`5, 10`).
  * **Parameters (Formal Parameters):** Variables declared in the function definition (`int a, int b`).
* **Pass by Value:** Changing a parameter inside a function does **not** change the caller's variable, because C passes a copy.

### 6.2 Recursion
When a function calls **itself**, it is called **recursion**.
* **Base Case:** The stopping condition. Without it, the function calls itself forever and causes a **Stack Overflow** crash.
* Anything doable with loops (iteration) can be done with recursion and vice-versa. Recursion is often cleaner for tree/divide-and-conquer problems, while loops use less memory.

```c
// Fibonacci sequence: 0, 1, 1, 2, 3, 5, 8...
int fib(int n) {
    if (n == 0) return 0; // Base case 1
    if (n == 1) return 1; // Base case 2
    return fib(n - 1) + fib(n - 2);
}
```

---

## 7. Chapter 6 — Pointers

A **pointer** is a variable that stores the **memory address** of another variable.

### 7.1 Pointer Operators & Syntax
* `&` (**Address-of** operator): Gives the memory address of a variable.
* `*` (**Value-at-address / Dereference** operator): Accesses the value stored at that address.

```c
int age = 22;
int *ptr = &age;     // ptr stores the address of age
int _age = *ptr;     // _age gets the value at ptr (22)

printf("%p\n", (void*)&age); // %p prints memory address in hexadecimal
printf("%p\n", (void*)ptr);  // Same address as &age
printf("%d\n", *ptr);        // Prints 22
printf("%d\n", *(&age));     // Prints 22
```

### 7.2 Pointer to Pointer
A variable that stores the memory address of another pointer:
```c
int x = 10;
int *ptr = &x;
int **pptr = &ptr;   // Pointer to pointer
printf("%d\n", **pptr); // Prints 10
```

### 7.3 Call by Value vs. Call by Reference
| Feature | Call by Value | Call by Reference (via Pointers) |
| :--- | :--- | :--- |
| **What is passed** | A copy of the variable (`swap(a, b)`) | The memory address (`swap(&a, &b)`) |
| **Original variable** | **Unchanged** | **Modified** directly in memory |

```c
void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}
// In main(): swap(&x, &y);
```

---

## 8. Chapter 7 — Arrays

An **array** is a collection of elements of the **same data type** stored in **contiguous (side-by-side) memory locations**, using **0-based indexing**.

```c
int marks[3] = {85, 90, 95};   // Size 3: indices 0, 1, 2
int nums[] = {1, 2, 3};        // Compiler infers size 3
```

### 8.1 Pointer Arithmetic & Array-Pointer Relationship
* Incrementing a pointer (`ptr++`) moves it forward by **1 data-type size** (e.g., `+4` bytes for `int`, `+1` byte for `char`).
* Subtracting two pointers of the same type (`ptr2 - ptr1`) gives the number of elements between them.
* **Array name is a pointer to index 0:** `int *ptr = &arr[0];` is identical to `int *ptr = arr;`.

```c
// Traversing an array using a pointer
int aadhar[5] = {10, 20, 30, 40, 50};
int *ptr = aadhar;
for (int i = 0; i < 5; i++) {
    printf("%d ", *(ptr + i));
}
```

### 8.2 Arrays as Function Arguments & 2D Arrays
* Passing an array to a function passes its base address (call by reference), so changes inside the function modify the original array:
  ```c
  void printNumbers(int arr[], int n) { /* or (int *arr, int n) */ }
  ```
* **2D Arrays:** Stored row-by-row in contiguous memory. When passing or initializing a 2D array, you **must specify the second dimension**:
  ```c
  int matrix[2][2] = {{1, 2}, {3, 4}};
  ```

---

## 9. Chapter 8 — Strings

In C, a **string** is a `char` array terminated by the **null character (`'\0'`)**. Without `'\0'`, it is just a regular character array.

```c
char name1[] = {'A', 'N', 'K', 'I', 'T', '\0'}; // Manual null terminator
char name2[] = "ANKIT";                          // Compiler auto-adds '\0'
```

### 9.1 String Input & Output
* `scanf("%s", name);` — Reads a single word (stops at whitespace). Auto-adds `'\0'`.
* `gets(str);` — **NEVER use in production!** Deprecated/removed in C11 because it causes **buffer overflow** security vulnerabilities.
* `fgets(str, sizeof(str), stdin);` — **Safe** way to read multi-word strings (stops at `n - 1` chars or newline).
* `puts(str);` — Prints a string and automatically adds a newline.

### 9.2 String Pointer vs. Character Array
* `char *str = "Hello";` — Pointer to a string literal; `str` **can be reassigned** (`str = "World";`), but modifying characters (`str[0] = 'h'`) is undefined behavior.
* `char str[] = "Hello";` — Mutable character array; characters can be modified, but the array name **cannot** be reassigned (`str = "World";` is invalid).

### 9.3 Standard Library Functions (`#include <string.h>`)
| Function | Purpose | Important Gotcha |
| :--- | :--- | :--- |
| `strlen(str)` | Returns length **excluding** `'\0'` | Returns `size_t` (unsigned) |
| `strcpy(dest, src)` | Copies `src` into `dest` | `dest` must be large enough |
| `strcat(dest, src)` | Appends `src` to `dest` (no space added) | `dest` must have space for both + `'\0'` |
| `strcmp(s1, s2)` | Compares `s1` and `s2` by ASCII | Returns `0` if equal, `>0` if `s1 > s2`, `<0` if `s1 < s2` |

* **Salting Concept:** Securing a password by inserting an extra "salt" string (e.g., `"123"`) into the password before hashing/storing it.

---

## 10. Chapter 9 — Structures

A **structure (`struct`)** groups variables of **different** data types under one name, stored in contiguous memory.

```c
#include <stdio.h>
#include <string.h>

// typedef creates a clean alias 'Student' so you don't have to write 'struct Student' everywhere
typedef struct Student {
    char name[100];
    int roll;
    float cgpa;
} Student;

int main() {
    Student s1 = {"Ankit", 101, 8.5};
    Student s2 = {0};                // Zero-initializes all fields

    // Assigning a string after declaration requires strcpy (s1.name = "..." is an error!)
    strcpy(s2.name, "Rahul");
    s2.roll = 102;

    // Pointer to structure & Arrow operator (->)
    Student *ptr = &s1;
    printf("%d\n", (*ptr).roll);     // Parentheses required (. has higher precedence than *)
    printf("%d\n", ptr->roll);       // Cleaner equivalent using arrow operator (->)
    return 0;
}
```
* **Array of Structures:** `Student classA[60];`
* **Passing to Functions:** Structures are passed **by value** (copied) unless you pass a pointer (`Student *ptr`).

---

## 11. Chapter 10 — File Input / Output

**RAM** is **volatile** (data is lost when the program ends). **Files** on disk are **non-volatile** (data persists).
* **Text files:** `.txt`, `.c` (human-readable)
* **Binary files:** `.exe`, `.jpg`, `.mp3`, `.mp4` (raw bytes)

### 11.1 File Modes & Operations
| Mode | Meaning | If File Doesn't Exist |
| :--- | :--- | :--- |
| `"r"` / `"rb"` | Read (text / binary) | Returns `NULL` |
| `"w"` / `"wb"` | Write (text / binary) — **overwrites** existing | Creates new file |
| `"a"` / `"ab"` | Append (adds to end) | Creates new file |

```c
FILE *fptr = fopen("data.txt", "r");
if (fptr == NULL) {
    printf("File does not exist!\n");
    return 1;
}

char ch;
while ((ch = fgetc(fptr)) != EOF) { // EOF = End Of File marker
    putchar(ch);
}
fclose(fptr); // Always close files to flush buffers and free OS handles
```
* Formatted I/O: `fprintf(fptr, "%d\n", num);` and `fscanf(fptr, "%d", &num);`.
* Character I/O: `fputc('A', fptr);` and `fgetc(fptr);`.

---

## 12. Chapter 11 — Dynamic Memory Allocation (`<stdlib.h>`)

Static arrays have a fixed size decided at **compile-time**. Dynamic Memory Allocation lets you request and resize memory on the **heap** at **runtime**.

| Function | Purpose | Initial Value |
| :--- | :--- | :--- |
| `malloc(bytes)` | Allocates `bytes` of memory, returns `void*` | Garbage (uninitialized) |
| `calloc(n, size)` | Allocates `n` blocks of `size` bytes | **Zero-initialized (`0`)** |
| `realloc(ptr, newBytes)` | Resizes (grows/shrinks) an existing block | Preserves old data |
| `free(ptr)` | Releases dynamically allocated memory | — |

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *ptr = (int *) calloc(5, sizeof(int)); // 5 ints initialized to 0
    if (ptr == NULL) return 1;                 // Always check for allocation failure

    ptr = (int *) realloc(ptr, 8 * sizeof(int)); // Resize to 8 ints

    free(ptr);   // Prevent memory leaks
    ptr = NULL;  // Prevent dangling pointer bugs
    return 0;
}
```

---

## 13. Common Mistakes & Production Gotchas
1. **Using `=` instead of `==` in `if`:** `if (a = 5)` assigns `5` and evaluates to true! Always write `if (a == 5)`.
2. **Integer Division Trap:** `5 / 2` equals `2`, not `2.5`. Cast at least one operand: `(float)5 / 2`.
3. **Missing `&` in `scanf` (or adding `&` for strings):** `scanf("%d", &age)` needs `&`; `scanf("%s", name)` does **not** need `&` because `name` is already a pointer.
4. **Using `gets()`:** Never use `gets()` — it causes buffer overflows. Always use `fgets()`.
5. **Forgetting `free()` or creating dangling pointers:** Always `free(ptr)` and immediately set `ptr = NULL;`.
6. **Missing `break;` in `switch`:** Causes unintended fall-through into the next `case`.

---

## 14. Quick Revision Cheat Sheet

| Concept | 1-Line Rule of Thumb |
| :--- | :--- |
| **Pointer (`*` vs `&`)** | `&x` = address of `x`; `*ptr` = value at address `ptr` |
| **Array Decay** | `arr` is equivalent to `&arr[0]` |
| **String** | `char` array ending with `'\0'`; use `strcpy`/`strcmp`, never `=` or `==` |
| **Struct Access** | Use `.` for a struct variable (`s1.roll`), `->` for a struct pointer (`ptr->roll`) |
| **`malloc` vs `calloc`** | `malloc(totalBytes)` = garbage values; `calloc(count, size)` = zeroed |
| **File Check** | Always check `if (fptr == NULL)` after `fopen()` and call `fclose(fptr)` |
