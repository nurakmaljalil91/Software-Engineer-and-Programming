---
title: Stack vs Heap in C++
category: programming-language
tags:
  - cplusplus
  - c
  - memory
created: 2026-11-26
updated: 2026-11-26
status: active
---

## Overview

The **stack** and **heap** are common ways a program uses memory. Think of the stack as a stack of temporary workspaces for function calls; the heap is a pool from which a program can request storage that can outlive a function call.

The language rules describe **storage duration** and object lifetime, not a required physical stack or heap. Compilers may use registers or arrange memory differently. The stack/heap model is useful for understanding common implementations.

| | Stack (typical) | Heap / dynamic storage (typical) |
|---|---|---|
| Used for | Function call information and many local variables | Objects requested dynamically |
| Lifetime | Automatic local objects normally end when their scope ends | Until explicitly released, or an owner releases them |
| Management | Automatic on scope exit | In C++, prefer an owner such as `std::vector` or `std::unique_ptr` |
| Size and cost | Often limited per thread; allocation is usually inexpensive | Often supports larger requests; allocation may cost more and can fail |

Neither is always faster in every situation. Measure performance when it matters. A heap allocation is unrelated to the **heap data structure**, which is a way to arrange values by priority.

## Architecture / Visual Diagram

```mermaid
graph LR
    A["Function call"] --> B["Local value: 42"]
    A --> C["Local owner: unique_ptr"]
    C --> D["Dynamic value: 99"]
    E["Scope ends"] --> F["Local value and owner are destroyed"]
    F --> G["Owner releases dynamic value"]
```

The pointer and the object it points to are separate: the local owner commonly lives in the function's stack frame, while its dynamically allocated `int` is elsewhere.

## Code Example

```cpp
#include <iostream>
#include <memory>
#include <vector>

int main() {
    int local = 42;                         // Automatic storage duration.
    auto owned = std::make_unique<int>(99); // Dynamic object, owned by owned.
    std::vector<int> numbers{1, 2, 3};      // Vector owns its element storage.

    std::cout << local << ' ' << *owned << ' ' << numbers[0] << '\n';
} // numbers and owned release their resources; local's lifetime ends.
```

Compile and run with `g++ -std=c++17 main.cpp -o main` followed by `./main` (or `main.exe` on Windows). Output: `42 99 1`.

`numbers` is a local object; its elements are typically stored in dynamically allocated memory. A pointer or owner going out of scope releases the pointed-to object only if it actually owns and manages that object. A plain raw pointer does not automatically delete its target.

### The equivalent idea in C

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int local = 42;
    int *dynamic = malloc(sizeof *dynamic);
    if (dynamic == NULL) {
        return 1; // Allocation failed.
    }
    *dynamic = 99;
    printf("%d %d\n", local, *dynamic);
    free(dynamic); // Release exactly once, after the last use.
    return 0;
}
```

Compile with `gcc -std=c11 main.c -o main`. Unlike C++, C has no `std::unique_ptr`; the programmer must arrange for each successful allocation to be freed. In C++, prefer standard containers and smart pointers over manual allocation. If using `new`, pair it with `delete`; pair `new[]` with `delete[]`; pair `malloc` with `free`.

## Key Considerations & Best Practices

- **Avoid dangling pointers:** never return a pointer or reference to an automatic local object; its lifetime ends when the function returns. Returning a value or an owning smart pointer is safe.
- **Avoid leaks and double frees:** release dynamic allocations exactly once. C++ RAII owners do this automatically, including when exceptions occur.
- **Use sensible sizes:** huge local arrays or deep recursion can exhaust the stack. Dynamic allocation can also fail; available capacity is not unlimited.
- **Scope is not the whole story:** `static` locals have static storage duration and persist until program termination; a local variable is not necessarily on the stack.
- **Concurrency still needs care:** each thread typically has its own stack, but pointers can share objects between threads. Coordinate access to shared mutable data to avoid data races.

## Related Notes

- [[Pointers in C++ or C]]
- [[Pass By Reference VS Pass By Value]]
- [[Thread in C++]]
- [[C++]]
