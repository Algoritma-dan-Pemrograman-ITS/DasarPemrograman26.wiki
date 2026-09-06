````markdown
## Table of Contents

- [Bitwise Operators](#operator-bitwise)
- [sizeof Operator](#operator-sizeof)
- [Address-of Operator](#operator-address-of-)
- [Dereference Operator](#operator-dereference-)
- [Conditional Operator](#operator-kondisional--)
- [Comma Operator](#operator-koma-)
- [Subscript Operator](#operator-subscript-)
- [Debugging Tips](#Tips-Debugging-Mengenal-Error-dan-Verdict-pada-DOMjudge)

# Bitwise Operators

**Bitwise Operators**, as the name suggests, are used to perform operations on two operands at the binary level (base-2 numbers). Before learning more about how bitwise operations work, you should first understand binary numbers.

There are 6 types of bitwise operators: **AND**, **OR**, **XOR**, **COMPLEMENT**, **SHIFT LEFT**, and **SHIFT RIGHT**. To better understand the differences between each bitwise operator, take a look at the following table.

| Operator                | Symbol | Description                                                                                                                            |
| ----------------------- | :----: | -------------------------------------------------------------------------------------------------------------------------------------- |
| Bitwise AND             | &      | Evaluates the bits of two operands. Produces 1 if both are 1; otherwise, produces 0.                                                   |
| Bitwise OR              | \|     | Evaluates the bits of two operands. Produces 1 if at least one bit is 1. If both are 0, the result is 0.                              |
| Bitwise XOR             | ^      | Evaluates the bits of two operands. Produces 1 if the bits of the two operands are different. If they are the same, the result is 0. |
| Bitwise COMPLEMENT      | ~      | Flips all bit values, changing 1 to 0 and 0 to 1 within the bit length.                                                               |
| Bitwise SHIFT LEFT      | <<     | Shifts bits to the left by n positions, where n is the second operand.                                                                |
| Bitwise SHIFT RIGHT     | >>     | Shifts bits to the right by n positions, where n is the second operand.                                                               |

**Example of using bitwise operators:**

Suppose we have 12 and 5. The binary representations of 12 and 5 are 12 = (1100) and 5 = (0101). The bitwise operations are as follows.

+ **Bitwise AND**

    ```
    12 = (1100)
     5 = (0101)
    ------------ &
     4 = (0100)
    ```

+ **Bitwise OR**

    ```
    12 = (1100)
     5 = (0101)
    ------------ | 
    13 = (1101)
    ```

+ **Bitwise XOR**

    ```
    12 = (1100)
     5 = (0101)
    ------------ ^
     9 = (1001)
    ```

+ **Bitwise COMPLEMENT**

    ```
     12 = (1100)
    ~12 = (0011)
    ```

+ **Bitwise SHIFT LEFT**

    Suppose we want to shift the bits of the number 13 two positions to the left, so we use `13 << 2`.

    ```
         13 = (001101)
    13 << 2 = (110100) 
    ```

    Notice that the rightmost bits are filled with 0 after the shift. Therefore, the result of `13 << 2 = 52`.

+ **Bitwise SHIFT RIGHT**

    Suppose we want to shift the bits of the number 13 two positions to the right, so we use `13 >> 2`.

    ```
         13 = (001101)
    13 >> 2 = (000011)
    ```

    Notice that the leftmost bits are filled with 0 after the shift. Therefore, the result of `13 >> 2 = 3`.

# `sizeof()` Operator

Although it looks like a function, the C language standard considers `sizeof()` an operator. This operator is used to determine the amount of memory allocated for an operand, such as a variable or data type, in bytes.

Example:

```c
sizeof(int);
```

# Address-of Operator (`&`)

This operator returns the memory address of an operand in the form of a variable.

Example:

```c
int var;
printf("%d\n", &var);
```

# Dereference Operator (`*`)

Unlike the address-of operator (`&`), the dereference operator (`*`) returns the value from a pointer variable. Pointers will be explained in the pointer module.

> Although it uses the same symbol as the multiplication operator, the dereference operator has a completely different function from the multiplication operator.

# Conditional Operator (` ? : `)

The conditional operator is the only ternary operator, meaning that it works on three operands, in the C programming language. The conditional operator works similarly to branching using `if - else`, which will be explained in the branching module.

# Comma Operator (`,`)

The comma symbol (`,`) as an operator in C is a binary operator that evaluates the first operand and then discards its result. It then evaluates the second operand and returns its value.

```c
int number = (5, 23);   // number is 23, not 5
```

In addition to being used as an operator, the comma symbol (`,`) is also used as a separator. For example, it can be used when declaring more than one variable.

```c
int var1, var2, var3;   
// Commas are used to separate each variable declaration
```

> Not all statements can be separated using commas.

# Subscript Operator (`[]`)

The most common use of this operator is to access an element of an array, which will be discussed in the array module.

# Debugging Tips (Understanding Errors and Verdicts in DOMjudge)

When solving problems using DOMjudge, a submission does not always receive a `Correct` result. DOMjudge may return several types of verdicts that indicate problems in the program.

Some of the most commonly encountered verdicts are:

| Verdict | Meaning | Main Cause |
|---|---|---|
| `CORRECT` | Accepted | The program runs successfully and produces the correct answer |
| `COMPILER-ERROR` | Compile Error | The program fails to compile |
| `RUN-ERROR` | Runtime Error | The program encounters an error while running |
| `TIMELIMIT` | Time Limit Exceeded | The program takes too long to execute |
| `WRONG-ANSWER` | Wrong Answer | The program runs, but the answer is incorrect |
| `MEMORY-LIMIT` | Memory Limit Exceeded | The program uses too much memory |

---

## 1. Compiler Error (CE)

A Compiler Error occurs when the source code cannot be successfully compiled into an executable program.

Common causes include:

- Syntax errors.
- Missing `;`.
- Incorrect variable names.
- Undeclared variables.
- Incorrect function usage.
- Required libraries are not included.

### Example

```c
#include <stdio.h>

int main() {
    int number = 10
    printf("%d\n", number);

    return 0;
}
```

In the code above, a `;` is missing after:

```c
int number = 10
```

### Fix

```c
#include <stdio.h>

int main() {
    int number = 10;
    printf("%d\n", number);

    return 0;
}
```

Before submitting, compile the program first.

```bash
gcc main.c -o main
```

It is recommended to enable warnings:

```bash
gcc -Wall -Wextra main.c -o main
```

If the compiler still displays errors, fix them before submitting the program.

---

## 2. Runtime Error (RTE)

A Runtime Error occurs when the program compiles successfully but encounters an error while running.

The flow is:

```text
Source Code
    ↓
Successfully Compiled
    ↓
Program Runs
    ↓
Program Crashes
    ↓
RUN-ERROR
```

Some causes of Runtime Error include:

- Division by zero.
- Array out of bounds.
- Segmentation fault.
- Stack overflow.

### Division by Zero

Example:

```c
#include <stdio.h>

int main() {
    int a = 10;
    int b = 0;

    printf("%d\n", a / b);

    return 0;
}
```

The program attempts to perform:

```text
10 / 0
```

Division by zero is not allowed.

### How to Handle It

Make sure the divisor is not `0`.

```c
#include <stdio.h>

int main() {
    int a = 10;
    int b = 0;

    if (b != 0) {
        printf("%d\n", a / b);
    }

    return 0;
}
```

The handling method must still follow the requirements specified in the problem.

---

## 3. Array Out of Bounds

Array out of bounds occurs when a program accesses an array index that does not exist.

Example:

```c
#include <stdio.h>

int main() {
    int arr[5];

    arr[100] = 10;

    printf("%d\n", arr[100]);

    return 0;
}
```

The following array:

```c
int arr[5];
```

only has the following indices:

```text
arr[0]
arr[1]
arr[2]
arr[3]
arr[4]
```

However, the program attempts to access:

```c
arr[100]
```

This may cause a segmentation fault or `RUN-ERROR`.

### Common Mistake

```c
int arr[100];

for (int i = 0; i <= 100; i++) {
    scanf("%d", &arr[i]);
}
```

When:

```text
i = 100
```

the program attempts to access:

```c
arr[100]
```

However, the last valid index is:

```c
arr[99]
```

### Fix

```c
for (int i = 0; i < 100; i++) {
    scanf("%d", &arr[i]);
}
```

This type of mistake is commonly called an **off-by-one error**.

---

## 4. Stack Overflow

Stack overflow may occur when recursion runs too deeply or never stops.

Example:

```c
#include <stdio.h>

void count(int n) {
    printf("%d\n", n);

    count(n + 1);
}

int main() {
    count(1);

    return 0;
}
```

The function will continue to be called:

```text
count(1)
count(2)
count(3)
count(4)
...
```

Each function call requires stack memory.

If this continues:

```text
Stack is Full
    ↓
Stack Overflow
    ↓
Program Crashes
    ↓
RUN-ERROR
```

### How to Handle It

Recursion must have a **base case**.

```c
#include <stdio.h>

void count(int n) {
    if (n > 100) {
        return;
    }

    printf("%d\n", n);

    count(n + 1);
}

int main() {
    count(1);

    return 0;
}
```

---

## 5. Time Limit Exceeded (TLE)

Time Limit Exceeded occurs when a program requires more time than the limit provided by the problem.

Main causes include:

- Infinite loops.
- Algorithms that are too slow.
- Too many iterations.
- Inefficient recursion.

### Infinite Loop

Example:

```c
#include <stdio.h>

int main() {
    while (1) {
    }

    return 0;
}
```

The condition:

```c
while (1)
```

will always evaluate to true, causing the program to never stop.

DOMjudge will terminate the program after it exceeds the given time limit.

The result is:

```text
TIMELIMIT
```

### Incorrect Loop Condition

Example:

```c
#include <stdio.h>

int main() {
    int i = 0;

    while (i < 10) {
        printf("%d\n", i);
    }

    return 0;
}
```

The variable `i` never increases, so the condition:

```c
i < 10
```

will always remain true.

### Fix

```c
#include <stdio.h>

int main() {
    int i = 0;

    while (i < 10) {
        printf("%d\n", i);
        i++;
    }

    return 0;
}
```

---

## 6. TLE Due to an Inefficient Algorithm

A program may also receive TLE even if it does not contain an infinite loop.

Suppose the problem provides:

```text
N <= 100000
```

Then the program uses a nested loop:

```c
for (int i = 0; i < n; i++) {
    for (int j = i + 1; j < n; j++) {
        if (arr[i] == arr[j]) {
            printf("YES\n");
            return 0;
        }
    }
}
```

The algorithm has a time complexity of:

```text
O(N²)
```

If:

```text
N = 100000
```

the number of operations may reach billions.

The program may have correct logic but still require too much time.

```text
Correct Algorithm
      ↓
Too Slow
      ↓
TIMELIMIT
```

### How to Handle It

Look for a more efficient algorithm.

For example:

```text
O(N log N)
```

or:

```text
O(N)
```

depending on the problem.

Things to consider when receiving TLE:

- Is there an infinite loop?
- What is the maximum value of `N`?
- What is the algorithm's time complexity?
- Are there nested loops?
- Are there calculations being performed repeatedly?

---

## 7. Wrong Answer (WA)

Wrong Answer occurs when the program compiles successfully, finishes within the time limit, produces output, but the answer is incorrect.

Example problem:

> Given two numbers `a` and `b`. Print the result of `a + b`.

Input:

```text
3 5
```

Expected output:

```text
8
```

However, the program is:

```c
#include <stdio.h>

int main() {
    int a, b;

    scanf("%d %d", &a, &b);

    printf("%d\n", a - b);

    return 0;
}
```

The program produces:

```text
-2
```

Because the output does not match the expected answer, the result is:

```text
WRONG-ANSWER
```

### Wrong Answer Due to Output Format

The output format must follow the problem statement exactly.

For example, suppose the problem asks for:

```text
8
```

But the program prints:

```c
printf("The answer is: %d\n", result);
```

Output:

```text
The answer is: 8
```

Even though the numerical answer is correct, the output format is different.

The result may be:

```text
WRONG-ANSWER
```

In competitive programming, avoid additional output such as:

```c
printf("Enter a number: ");
```

or:

```c
printf("The result is: ");
```

unless explicitly requested by the problem.

Use:

```c
scanf("%d", &n);
printf("%d\n", result);
```

### Wrong Answer Due to Edge Cases

A program may pass the sample test cases but fail on hidden test cases.

Example of checking whether a number is odd:

```c
if (n % 2 == 1) {
    printf("ODD\n");
}
```

A safer approach:

```c
if (n % 2 != 0) {
    printf("ODD\n");
}
```

When creating a solution, do not only test it using the sample test cases.

Also consider:

- Minimum values.
- Maximum values.
- The value `0`.
- Negative numbers.
- Duplicate data.
- Arrays with one element.
- Other boundary conditions.

---

## 8. Integer Overflow

Integer overflow occurs when the value being stored is greater than the capacity of the data type.

Example:

```c
#include <stdio.h>

int main() {
    int a = 1000000000;
    int b = 1000000000;

    int result = a * b;

    printf("%d\n", result);

    return 0;
}
```

Mathematically:

```text
1,000,000,000 × 1,000,000,000
= 1,000,000,000,000,000,000
```

This value cannot be stored using a 32-bit `int`.

As a result, the program may produce an incorrect value and receive:

```text
WRONG-ANSWER
```

### Fix

Use a larger data type.

```c
#include <stdio.h>

int main() {
    long long a = 1000000000LL;
    long long b = 1000000000LL;

    long long result = a * b;

    printf("%lld\n", result);

    return 0;
}
```

Pay attention to the problem constraints when determining the appropriate data type.

---

## 9. Memory Limit Exceeded (MLE)

Memory Limit Exceeded occurs when a program uses more memory than the allowed limit.

Example:

```c
#include <stdio.h>

int main() {
    int arr[1000000000];

    arr[0] = 10;

    printf("%d\n", arr[0]);

    return 0;
}
```

If one `int` requires approximately:

```text
4 bytes
```

then:

```text
1,000,000,000 × 4 bytes
≈ 4 GB
```

If the problem only provides a memory limit of:

```text
256 MB
```

the program cannot use an array that large.

### How to Handle It

Pay attention to:

- Array size.
- Amount of stored data.
- Dynamic allocation.
- Data structures being used.
- Whether all data really needs to be stored.

---

## 10. Stack Memory and Heap Memory

A very large local array may cause a stack overflow.

Example:

```c
int main() {
    int arr[100000000];

    return 0;
}
```

The array is created on the stack.

For large amounts of data, dynamic allocation can be used:

```c
#include <stdlib.h>

int main() {
    int n = 100000;

    int *arr = malloc(n * sizeof(int));

    if (arr == NULL) {
        return 1;
    }

    free(arr);

    return 0;
}
```

However, memory allocated using `malloc()` is still limited by the memory limit.

Do not forget:

```c
free(arr);
```

after the memory is no longer needed.

---

## 11. Input Reading Errors

A program must read input according to the format provided by the problem.

For example, the input is:

```text
5
1 2 3 4 5
```

This means:

```text
N
A1 A2 A3 ... AN
```

The correct way to read it is:

```c
#include <stdio.h>

int main() {
    int n;
    scanf("%d", &n);

    int arr[n];

    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    return 0;
}
```

Do not read the number of elements arbitrarily.

Incorrect example:

```c
for (int i = 0; i < 10; i++) {
    scanf("%d", &arr[i]);
}
```

Even though the actual number of elements is determined by:

```text
N
```

Always read the **Input Format** section of the problem.

---

## 12. Verdict Flow Summary

In simple terms, the submission process can be understood as follows:

```text
                    SUBMISSION
                        │
                        ▼
                 Can it compile?
                   /         \
                 No           Yes
                 │             │
                 ▼             ▼
                 CE        Can it run?
                            /       \
                          No         Yes
                          │           │
                          ▼           ▼
                         RTE      Finishes within
                                  the time limit?
                                  /       \
                                No         Yes
                                │           │
                                ▼           ▼
                               TLE      Output correct?
                                        /       \
                                      No         Yes
                                      │           │
                                      ▼           ▼
                                      WA       CORRECT
```

Other verdicts such as `MEMORY-LIMIT` may appear depending on the condition of the program.

---

## 13. Debugging Based on Verdict

Use the verdict as an initial clue when debugging.

| Verdict | Things to Check |
|---|---|
| `COMPILER-ERROR` | Syntax, typos, declarations, headers |
| `RUN-ERROR` | Arrays, division by zero, recursion |
| `TIMELIMIT` | Infinite loops, algorithm complexity |
| `WRONG-ANSWER` | Logic, edge cases, data types, output |
| `MEMORY-LIMIT` | Array sizes and data structures |

An easy way to remember:

```text
CE
"Can the program compile?"

RTE
"Does the program crash while running?"

TLE
"Does the program finish fast enough?"

WA
"Is the answer correct?"

MLE
"Does the program use too much memory?"
```

---

## 14. Important Things to Remember

One type of bug does not always produce the same verdict.

For example, array out of bounds:

```c
int arr[5];

arr[100] = 10;
```

is **undefined behavior** in C.

The program may:

```text
Crash
↓
RUN-ERROR
```

but under different conditions, the program may continue running while producing incorrect data:

```text
Program Runs
↓
Incorrect Output
↓
WRONG-ANSWER
```

Therefore, DOMjudge verdicts should be used as an **initial clue for finding problems**, not as a definite diagnosis of a bug in the source code.

---

[[https://usaco.guide/general/debugging-checklist](https://usaco.guide/general/debugging-checklist)](https://usaco.guide/general/debugging-checklist](https://usaco.guide/general/debugging-checklist))

[< Back to Table of Contents](#daftar-isi)
````
