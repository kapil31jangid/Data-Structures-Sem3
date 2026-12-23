# Practical 2 - Array Traversal, Insertion, Deletion and Searching

**Course:** CEM2003C Data Structures · **Practical:** 2

## Aim

Develop a C program to perform insertion, deletion, searching and traversal operations on arrays.

## Introduction

An array is a collection of elements of the same data type stored in contiguous memory locations. Each element is accessed using an index, beginning at index `0` in C. Array operations are commonly used for storing, searching and managing collections of values.

## Operations

### Traversal

Traversal visits and displays every element one by one. Its time complexity is `O(n)`.

### Insertion

Insertion adds a new element at a specified position. Elements from the insertion position to the end must be shifted one position to the right. Its time complexity is `O(n)` in the general case.

### Deletion

Deletion removes an element from a specified position. The remaining elements are shifted one position to the left, and the logical array size is reduced by one. Its time complexity is `O(n)` in the general case.

### Searching

Linear search checks each element sequentially until the required value is found. It works on an unsorted array and has `O(n)` worst-case time complexity.

## C program

```c
#include <stdio.h>
#include <conio.h>
#define MAX 100

void main()
{
    int arr[MAX], n, choice;
    int i, pos, value, found;
    clrscr();
    printf("Enter the number of elements: ");
    scanf("%d", &n);

    printf("Enter %d elements:\n", n);
    for(i = 0; i < n; i++)
    {
        scanf("%d", &arr[i]);
    }

    do
    {
        printf("\n----- Array Operations -----\n");
        printf("1. Traverse\n");
        printf("2. Insert\n");
        printf("3. Delete\n");
        printf("4. Search\n");
        printf("5. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch(choice)
        {
            case 1:
                printf("Array Elements: ");
                for(i = 0; i < n; i++)
                {
                    printf("%d ", arr[i]);
                }
                printf("\n");
                break;

            case 2:
                if(n == MAX)
                {
                    printf("Array is full.\n");
                    break;
                }
                printf("Enter position (1 to %d): ", n + 1);
                scanf("%d", &pos);

                if(pos < 1 || pos > n + 1)
                {
                    printf("Invalid Position!\n");
                }
                else
                {
                    printf("Enter value to insert: ");
                    scanf("%d", &value);

                    for(i = n; i >= pos; i--)
                    {
                        arr[i] = arr[i - 1];
                    }

                    arr[pos - 1] = value;
                    n++;
                    printf("Element inserted successfully.\n");
                }
                break;

            case 3:
                if(n == 0)
                {
                    printf("Array is empty.\n");
                    break;
                }
                printf("Enter position to delete (1 to %d): ", n);
                scanf("%d", &pos);

                if(pos < 1 || pos > n)
                {
                    printf("Invalid Position!\n");
                }
                else
                {
                    for(i = pos - 1; i < n - 1; i++)
                    {
                        arr[i] = arr[i + 1];
                    }
                    n--;
                    printf("Element deleted successfully.\n");
                }
                break;

            case 4:
                printf("Enter element to search: ");
                scanf("%d", &value);
                found = 0;

                for(i = 0; i < n; i++)
                {
                    if(arr[i] == value)
                    {
                        printf("Element found at position %d\n", i + 1);
                        found = 1;
                        break;
                    }
                }

                if(found == 0)
                {
                    printf("Element not found.\n");
                }
                break;

            case 5:
                printf("Exiting program...\n");
                break;

            default:
                printf("Invalid choice! Please try again.\n");
        }

    } while(choice != 5);
    getch();
}
```

> **Note:** This program uses zero-based positions. A production version should also validate that `pos` is within bounds and that the fixed array has spare capacity before insertion.

## Output

```text
Enter the number of elements: 5
Enter 5 elements:
10 20 30 40 50

----- Array Operations -----
1. Traverse
2. Insert
3. Delete
4. Search
5. Exit
Enter your choice: 1
Array Elements: 10 20 30 40 50 

----- Array Operations -----
Enter your choice: 2
Enter position (1 to 6): 3
Enter value to insert: 25
Element inserted successfully.

----- Array Operations -----
Enter your choice: 1
Array Elements: 10 20 25 30 40 50 

----- Array Operations -----
Enter your choice: 3
Enter position to delete (1 to 6): 1
Element deleted successfully.

----- Array Operations -----
Enter your choice: 4
Enter element to search: 40
Element found at position 4

----- Array Operations -----
Enter your choice: 5
Exiting program...
```

## MCQ answers

### 1. Which operation is used to access and display every element of an array?

a) Insertion
b) Deletion
c) Traversal
d) Searching

**Answer: c)** Traversal.

### 2. In an array, what is required before inserting an element at a specific position?

a) Deleting the last element
b) Shifting subsequent elements to the right
c) Sorting the array
d) Reversing the array

**Answer: b)** Shifting subsequent elements to the right.

### 3. Which searching technique checks each element one by one until the required element is found?

a) Binary Search
b) Hash Search
c) Linear Search
d) Tree Search

**Answer: c)** Linear Search.

### 4. What is the time complexity of traversing an array containing `n` elements?

a) `O(1)`
b) `O(log n)`
c) `O(n)`
d) `O(n²)`

**Answer: c)** `O(n)`.

## Conclusion / outcome

Array traversal, insertion, deletion and searching were studied and implemented in C. Insertion shifts elements to the right, deletion shifts elements to the left, and linear search checks elements sequentially to locate a value.
