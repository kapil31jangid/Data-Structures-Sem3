# Practical 6 - Singly Linked List Insertion

**Course:** CEM2003C Data Structures · **Practical:** 6

## Aim

Implement a singly linked list with insertion at the beginning, end, and a specified position.

## Theory

A singly linked list is a dynamic linear data structure in which each node contains data and a pointer to the next node. The last node's pointer is `NULL`. Unlike arrays, linked list nodes do not need contiguous memory locations.

At the beginning, a new node points to the current head and then becomes the new head. At the end, the list is traversed to its last node, whose link is updated to point to the new node. At a specified position, the list is traversed to the preceding node, and the links are adjusted to include the new node. Inserting at the beginning takes O(1) time; insertion at the end or a specified position takes O(n) time when traversal is needed.

## C program

```c
#include <stdio.h>
#include <conio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *head = NULL;

void insertBeginning(int value)
{
    struct Node *newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = value;
    newNode->next = head;
    head = newNode;
    printf("%d inserted at beginning\n", value);
}

void insertEnd(int value)
{
    struct Node *newNode = (struct Node*)malloc(sizeof(struct Node));
    struct Node *temp;
    newNode->data = value;
    newNode->next = NULL;

    if(head == NULL)
    {
        head = newNode;
    }
    else
    {
        temp = head;
        while(temp->next != NULL)
        {
            temp = temp->next;
        }
        temp->next = newNode;
    }
    printf("%d inserted at end\n", value);
}

void insertAtPosition(int value, int pos)
{
    struct Node *newNode, *temp;
    int i;

    if(pos == 1)
    {
        insertBeginning(value);
        return;
    }

    newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = value;

    temp = head;
    for(i = 1; i < pos - 1 && temp != NULL; i++)
    {
        temp = temp->next;
    }

    if(temp == NULL)
    {
        printf("Invalid Position!\n");
        free(newNode);
    }
    else
    {
        newNode->next = temp->next;
        temp->next = newNode;
        printf("%d inserted at position %d\n", value, pos);
    }
}

void display()
{
    struct Node *temp = head;
    if(head == NULL)
    {
        printf("List is empty\n");
    }
    else
    {
        printf("Linked List: ");
        while(temp != NULL)
        {
            printf("%d -> ", temp->data);
            temp = temp->next;
        }
        printf("NULL\n");
    }
}

void main()
{
    int choice, value, pos;
    clrscr();

    do
    {
        printf("\n----- Singly Linked List Operations -----\n");
        printf("1. Insert at Beginning\n");
        printf("2. Insert at End\n");
        printf("3. Insert at Specified Position\n");
        printf("4. Display\n");
        printf("5. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch(choice)
        {
            case 1:
                printf("Enter value to insert: ");
                scanf("%d", &value);
                insertBeginning(value);
                break;

            case 2:
                printf("Enter value to insert: ");
                scanf("%d", &value);
                insertEnd(value);
                break;

            case 3:
                printf("Enter value to insert: ");
                scanf("%d", &value);
                printf("Enter position: ");
                scanf("%d", &pos);
                insertAtPosition(value, pos);
                break;

            case 4:
                display();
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

## Output

The sample transcript below abbreviates the repeated menu after its first appearance.

```text
----- Singly Linked List Operations -----
1. Insert at Beginning
2. Insert at End
3. Insert at Specified Position
4. Display
5. Exit
Enter your choice: 2
Enter value to insert: 10
10 inserted at end

----- Singly Linked List Operations -----
Enter your choice: 2
Enter value to insert: 20
20 inserted at end

----- Singly Linked List Operations -----
Enter your choice: 1
Enter value to insert: 5
5 inserted at beginning

----- Singly Linked List Operations -----
Enter your choice: 3
Enter value to insert: 15
Enter position: 3
15 inserted at position 3

----- Singly Linked List Operations -----
Enter your choice: 4
Linked List: 5 -> 10 -> 15 -> 20 -> NULL

----- Singly Linked List Operations -----
Enter your choice: 5
Exiting program...
```

## MCQ answers (page 25)

### 1. A node in a singly linked list contains:

a) Data only  
b) Data and two pointers  
c) Data and one pointer to the next node  
d) Only a pointer

**Answer: c)** Data and one pointer to the next node.

### 2. Which pointer indicates the end of a singly linked list?

a) Head  
b) Tail  
c) NULL  
d) Last

**Answer: c)** NULL.

### 3. In a singly linked list, traversal is possible in:

a) Forward direction only  
b) Backward direction only  
c) Both forward and backward directions  
d) Circular direction only

**Answer: a)** Forward direction only.

### 4. Which operation is more efficient in a singly linked list than in an array?

a) Random access  
b) Insertion and deletion  
c) Binary search  
d) Indexing

**Answer: b)** Insertion and deletion.

## Conclusion/Outcome

Thus, we studied and implemented a singly linked list with insertion at the beginning, end, and a specified position. We learned how node links are updated dynamically using pointers, without requiring contiguous memory like arrays.
