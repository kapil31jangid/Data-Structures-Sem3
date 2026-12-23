# Practical 5 - Queue Using an Array

**Course:** CEM2003C Data Structures · **Practical:** 5

## Aim

Implement a queue using an array with the operations INSERT (enqueue), DELETE (dequeue), and DISPLAY.

## Theory

A queue is a linear data structure that follows the FIFO (First In First Out) principle. The element inserted first is removed first. In a queue, insertion takes place at the rear and deletion takes place at the front.

The main queue operations are:

| Operation        | Description                                  |
| ---------------- | -------------------------------------------- |
| Enqueue / Insert | Adds an item at the rear of the queue.       |
| Dequeue / Delete | Removes an item from the front of the queue. |
| Front            | Refers to the first item in the queue.       |
| Rear             | Refers to the last item in the queue.        |

When an insertion is attempted on a full queue, queue overflow occurs. When a deletion is attempted on an empty queue, queue underflow occurs. Queues are used in CPU scheduling, disk scheduling, breadth-first traversal, I/O buffers, pipes, file I/O, and limited-resource allocation.

## C program

```c
#include <stdio.h>
#include <conio.h>
#define MAX 5

int queue[MAX];
int front = -1, rear = -1;

void enqueue(int x)
{
    if(rear == MAX - 1)
    {
        printf("Queue Overflow\n");
    }
    else
    {
        if(front == -1)
            front = 0;
        rear++;
        queue[rear] = x;
        printf("%d inserted into queue\n", x);
    }
}

void dequeue()
{
    if(front == -1 || front > rear)
    {
        printf("Queue Underflow\n");
    }
    else
    {
        printf("%d deleted from queue\n", queue[front]);
        front++;
    }
}

void display()
{
    int i;
    if(front == -1 || front > rear)
    {
        printf("Queue is empty\n");
    }
    else
    {
        printf("Queue elements: ");
        for(i = front; i <= rear; i++)
        {
            printf("%d ", queue[i]);
        }
        printf("\n");
    }
}

void main()
{
    int choice, val;
    clrscr();

    do
    {
        printf("\n----- Queue Operations -----\n");
        printf("1. Insert (Enqueue)\n");
        printf("2. Delete (Dequeue)\n");
        printf("3. Display\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch(choice)
        {
            case 1:
                printf("Enter value to insert: ");
                scanf("%d", &val);
                enqueue(val);
                break;

            case 2:
                dequeue();
                break;

            case 3:
                display();
                break;

            case 4:
                printf("Exiting program...\n");
                break;

            default:
                printf("Invalid choice! Please try again.\n");
        }

    } while(choice != 4);
    getch();
}
```

## Output

```text
----- Queue Operations -----
1. Insert (Enqueue)
2. Delete (Dequeue)
3. Display
4. Exit
Enter your choice: 1
Enter value to insert: 10
10 inserted into queue

----- Queue Operations -----
Enter your choice: 1
Enter value to insert: 20
20 inserted into queue

----- Queue Operations -----
Enter your choice: 3
Queue elements: 10 20 

----- Queue Operations -----
Enter your choice: 2
10 deleted from queue

----- Queue Operations -----
Enter your choice: 4
Exiting program...
```

## MCQ answers

### 1. A linear list of elements in which deletion can be done from one end (front) and insertion can take place only at the other end (rear) is known as

a) Queue
b) Stack
c) Tree
d) Linked list

**Answer: a)** Queue.

### 2. The data structure required for Breadth First Traversal on a graph is

a) Stack
b) Array
c) Queue
d) Tree

**Answer: c)** Queue.

### 3. A queue follows

a) FIFO (First In First Out) principle
b) LIFO (Last In First Out) principle
c) Ordered array
d) Linear tree

**Answer: a)** FIFO (First In First Out) principle.

### 4. Data structure in which elements can be inserted or deleted at/from both ends but not in the middle is

a) Queue
b) Circular queue
c) Dequeue
d) Priority queue

**Answer: c)** Dequeue.

### 5. Queues serve a major role in

a) Simulation of recursion
b) Simulation of arbitrary linked list
c) Simulation of limited resource allocation
d) Simulation of heap sort

**Answer: c)** Simulation of limited resource allocation.

## Conclusion / outcome

A queue was studied and implemented using an array. The INSERT (enqueue), DELETE (dequeue), and DISPLAY operations were performed according to the FIFO principle. The front and rear positions were used to track the queue state, including overflow and underflow conditions.
