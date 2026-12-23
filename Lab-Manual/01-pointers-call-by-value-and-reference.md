# Practical 1 - Pointers, Call by Value and Call by Reference

**Course:** CEM2003C Data Structures · **Practical:** 1

## Aim

Write a C program to declare pointers and demonstrate call by value and call by reference.

## Theory

A pointer is a variable that stores the memory address of another variable. The address-of operator (`&`) obtains an address, and the dereference operator (`*`) accesses the value stored at that address.

Strictly speaking, C passes every function argument by value. What is commonly called **call by reference in C** is achieved by passing the address of a variable as a pointer. The called function receives a copy of that address, but dereferencing it allows the function to modify the original variable.

| Call by value                           | Pointer-based “call by reference”               |
| --------------------------------------- | ------------------------------------------------- |
| A copy of the value is passed           | The address is passed as a pointer value          |
| Changes affect only the local parameter | Dereferencing the pointer can change the original |
| Original variable remains unchanged     | Original variable can be updated                  |

## C program

```c
#include <stdio.h>
#include <conio.h>

void callByValue(int x)
{
    x = x + 10;
    printf("Inside callByValue: x = %d\n", x);
}

void callByReference(int *x)
{
    *x = *x + 10;
    printf("Inside callByReference: *x = %d\n", *x);
}

void main()
{
    int a = 10;
    int *ptr;
    clrscr();

    ptr = &a;

    printf("Value of a = %d\n", a);
    printf("Address of a = %u\n", &a);
    printf("Value of ptr (address of a) = %u\n", ptr);
    printf("Value pointed by ptr = %d\n", *ptr);

    printf("\n--- Call by Value ---\n");
    printf("Before call: a = %d\n", a);
    callByValue(a);
    printf("After call: a = %d (unchanged)\n", a);

    printf("\n--- Call by Reference ---\n");
    printf("Before call: a = %d\n", a);
    callByReference(&a);
    printf("After call: a = %d (changed)\n", a);

    getch();
}
```

## Sample output

```text
Value of a = 10
Address of a = 65524
Value of ptr (address of a) = 65524
Value pointed by ptr = 10

--- Call by Value ---
Before call: a = 10
Inside callByValue: x = 20
After call: a = 10 (unchanged)

--- Call by Reference ---
Before call: a = 10
Inside callByReference: *x = 20
After call: a = 20 (changed)
```

The printed address is system-dependent and may change on every execution.

## MCQ answers

### 1. A pointer is a:

a) Variable that stores the address of an instruction
b) Variable that stores the address of another variable
c) Keyword used to create variables
d) None of these

**Answer: b)** Variable that stores the address of another variable.

### 2. The default parameter-passing mechanism is:

a) Call by value
b) Call by reference
c) Call by value result
d) None of these

**Answer: a)** Call by value.

### 3. Point out the correct statement about call by reference.

a) Pass by value copies the variable value into one more memory location.
b) Pass by value does not use pointers.
c) Pass by value protects the source/original variables from changes in outside or called functions.
d) All of the above

**Answer: c)** Pass by value protects the original variable from changes made to the local copy.

### 4. The use of pointers to refer to elements of a data structure in which elements are logically adjacent is called:

a) Pointers
b) Linked allocation
c) Stack
d) Queue

**Answer: b)** Linked allocation

## Conclusion / outcome

Pointers, addresses and dereferencing were studied and a C program was implemented to compare call by value with pointer-based call by reference. Call by value passes a copy, so the original variable remains unchanged. Passing an address allows the called function to modify the original variable through dereferencing.
