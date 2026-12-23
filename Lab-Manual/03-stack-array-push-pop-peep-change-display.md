# Practical 3 - Stack Using an Array

**Course:** CEM2003C Data Structures · **Practical:** 3

## Aim

Implement a stack using an array with the operations **PUSH, POP, PEEP, CHANGE and DISPLAY**.

## Theory

A stack is an abstract data type that permits insertion and deletion at one end only, called the **top**. It follows **LIFO**—Last In, First Out—like a pile of plates.

| Operation   | Meaning                                                                |
| ----------- | ---------------------------------------------------------------------- |
| `push`    | Insert an element at the top                                           |
| `pop`     | Remove and return the top element                                      |
| `peep`    | Read an element at a 1-based position from the top without removing it |
| `change`  | Replace the element at a 1-based position from the top                 |
| `display` | Print elements from top to bottom                                      |

When the stack is full, a `push` causes **overflow**. When an element is removed from an empty stack, `pop` causes **underflow**. Each operation takes `O(1)` time except `display`, which takes `O(n)`.

## C program

```c
#include <stdio.h>
#include <conio.h>
#define MAX 100

int s[MAX];
int top = -1;
int size;

void push(int x)
{
    if(top == size - 1)
    {
        printf("Stack overflow\n");
    }
    else
    {
        top++;
        s[top] = x;
        printf("%d pushed into stack\n", x);
    }
}

int pop()
{
    if(top == -1)
    {
        printf("Stack underflow\n");
        return -1;
    }
    else
    {
        int popped_val = s[top];
        top--;
        return popped_val;
    }
}

int peep(int pos)
{
    if(top - pos + 1 < 0)
    {
        printf("No such value available at given position\n");
        return -1;
    }
    else
    {
        return s[top - pos + 1];
    }
}

void change(int pos, int x)
{
    if(top - pos + 1 < 0)
    {
        printf("No such value available at given position\n");
    }
    else
    {
        s[top - pos + 1] = x;
        printf("Position %d updated to %d\n", pos, x);
    }
}

void display()
{
    int i;
    if(top == -1)
    {
        printf("Stack is empty\n");
    }
    else
    {
        printf("Stack elements (top to bottom): ");
        for(i = top; i >= 0; i--)
        {
            printf("%d ", s[i]);
        }
        printf("\n");
    }
}

void main()
{
    int choice, val, pos;
    clrscr();
    printf("Enter size of stack (max %d): ", MAX);
    scanf("%d", &size);

    do
    {
        printf("\n----- Stack Operations -----\n");
        printf("1. Push\n");
        printf("2. Pop\n");
        printf("3. Peep\n");
        printf("4. Change\n");
        printf("5. Display\n");
        printf("6. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch(choice)
        {
            case 1:
                printf("Enter value to push: ");
                scanf("%d", &val);
                push(val);
                break;

            case 2:
                val = pop();
                if(val != -1)
                {
                    printf("Popped value: %d\n", val);
                }
                break;

            case 3:
                printf("Enter position from top (1-based index): ");
                scanf("%d", &pos);
                val = peep(pos);
                if(val != -1)
                {
                    printf("Value at position %d from top: %d\n", pos, val);
                }
                break;

            case 4:
                printf("Enter position from top (1-based index): ");
                scanf("%d", &pos);
                printf("Enter new value: ");
                scanf("%d", &val);
                change(pos, val);
                break;

            case 5:
                display();
                break;

            case 6:
                printf("Exiting program...\n");
                break;

            default:
                printf("Invalid choice! Please try again.\n");
        }

    } while(choice != 6);
    getch();
}
```

> **Implementation note:** The program uses `-1` as an error sentinel, so it cannot distinguish an error from a legitimate stored value of `-1`. For a fully general implementation, return a success flag and write the result through an output parameter.

## Sample output

```text
Enter size of stack (max 100): 5

----- Stack Operations -----
1. Push
2. Pop
3. Peep
4. Change
5. Display
6. Exit
Enter your choice: 1
Enter value to push: 10
10 pushed into stack

----- Stack Operations -----
Enter your choice: 1
Enter value to push: 20
20 pushed into stack

----- Stack Operations -----
Enter your choice: 3
Enter position from top (1-based index): 1
Value at position 1 from top: 20

----- Stack Operations -----
Enter your choice: 5
Stack elements (top to bottom): 20 10 

----- Stack Operations -----
Enter your choice: 6
Exiting program...
```

## MCQ answers

### 1. The process of inserting an element in a stack is called:

a) Create
b) Push
c) Evaluation
d) Pop

**Answer: b)** Push.

### 2. The process of removing an element from a stack is called:

a) Create
b) Push
c) Evaluation
d) Pop

**Answer: d)** Pop.

### 3. In a stack, if a user tries to remove an element from an empty stack, it is called:

a) Underflow
b) Empty collection
c) Overflow
d) Garbage collection

**Answer: a)** Underflow.

### 4. Pushing an element into a stack already having five elements and stack size 5 makes the stack:

a) Overflow
b) Crash
c) Underflow
d) User flow

**Answer: a)** Overflow.

### 5. Which of the following is not an application of a stack?

a) A parentheses-balancing program
b) Tracking local variables at run time
c) Compiler syntax analyser
d) Data transfer between two asynchronous processes

**Answer: d)** Data transfer between two asynchronous processes.

## Conclusion / outcome

A stack data structure was implemented in C using an array and the LIFO principle. The program handled overflow and underflow and supported interactive `push`, `pop`, `peep`, `change` and `display` operations.
