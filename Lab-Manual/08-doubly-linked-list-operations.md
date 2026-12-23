# Practical 8 - Doubly Linked List Operations

**Course:** CEM2003C Data Structures · **Practical:** 8

## Aim

Develop a doubly linked list to implement insertion and deletion at the beginning, end, and a specified position.

## Theory

A doubly linked list stores data and two links in each node: prev points to the preceding node and next points to the following node. The first node's prev and the last node's next are NULL. This allows traversal in either direction, although the program below displays the list from head to end.

At the beginning, insertion changes the new node's next and the old head's prev before updating head. At the end, insertion reaches the last node and links it to the new node. At a specified position, insertion updates the links on both sides of the new node. Deletion adjusts neighboring links to bypass the removed node, updates head when required, and frees the removed node.

The supplied program numbers positions from 1. Beginning operations take O(1) time. End and specified-position operations take O(n) time when they must traverse from head. Its position routines do not reject values below 1, so enter a positive position.

## C program

```c
#include <stdio.h>
#include <conio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *prev;
    struct Node *next;
};

struct Node *head = NULL;

void insertBeginning(int value)
{
    struct Node *newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = value;
    newNode->prev = NULL;
    newNode->next = head;

    if(head != NULL)
    {
        head->prev = newNode;
    }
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
        newNode->prev = NULL;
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
        newNode->prev = temp;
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
        newNode->prev = temp;
        if(temp->next != NULL)
        {
            temp->next->prev = newNode;
        }
        temp->next = newNode;
        printf("%d inserted at position %d\n", value, pos);
    }
}

void deleteBeginning()
{
    struct Node *temp;
    if(head == NULL)
    {
        printf("List is empty\n");
    }
    else
    {
        temp = head;
        head = head->next;
        if(head != NULL)
        {
            head->prev = NULL;
        }
        printf("%d deleted from beginning\n", temp->data);
        free(temp);
    }
}

void deleteEnd()
{
    struct Node *temp;
    if(head == NULL)
    {
        printf("List is empty\n");
    }
    else
    {
        temp = head;
        while(temp->next != NULL)
        {
            temp = temp->next;
        }
        if(temp->prev != NULL)
        {
            temp->prev->next = NULL;
        }
        else
        {
            head = NULL;
        }
        printf("%d deleted from end\n", temp->data);
        free(temp);
    }
}

void deleteAtPosition(int pos)
{
    struct Node *temp;
    int i;

    if(head == NULL)
    {
        printf("List is empty\n");
        return;
    }

    if(pos == 1)
    {
        deleteBeginning();
        return;
    }

    temp = head;
    for(i = 1; i < pos && temp != NULL; i++)
    {
        temp = temp->next;
    }

    if(temp == NULL)
    {
        printf("Invalid Position!\n");
    }
    else
    {
        if(temp->prev != NULL)
        {
            temp->prev->next = temp->next;
        }
        if(temp->next != NULL)
        {
            temp->next->prev = temp->prev;
        }
        printf("%d deleted from position %d\n", temp->data, pos);
        free(temp);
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
        printf("Doubly Linked List: NULL <- ");
        while(temp != NULL)
        {
            printf("%d ", temp->data);
            if(temp->next != NULL)
            {
                printf("<-> ");
            }
            temp = temp->next;
        }
        printf("-> NULL\n");
    }
}

void main()
{
    int choice, value, pos;
    clrscr();

    do
    {
        printf("\n----- Doubly Linked List Operations -----\n");
        printf("1. Insert at Beginning\n");
        printf("2. Insert at End\n");
        printf("3. Insert at Specified Position\n");
        printf("4. Delete from Beginning\n");
        printf("5. Delete from End\n");
        printf("6. Delete from Specified Position\n");
        printf("7. Display\n");
        printf("8. Exit\n");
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
                deleteBeginning();
                break;

            case 5:
                deleteEnd();
                break;

            case 6:
                printf("Enter position to delete: ");
                scanf("%d", &pos);
                deleteAtPosition(pos);
                break;

            case 7:
                display();
                break;

            case 8:
                printf("Exiting program...\n");
                break;

            default:
                printf("Invalid choice! Please try again.\n");
        }

    } while(choice != 8);
    getch();
}
```

## Output

The supplied sample transcript abbreviates the repeated menu after its first appearance. It also shows one space before each `<->`; the supplied `display()` function prints two spaces there because the value and arrow are printed separately.

```text
----- Doubly Linked List Operations -----
1. Insert at Beginning
2. Insert at End
3. Insert at Specified Position
4. Delete from Beginning
5. Delete from End
6. Delete from Specified Position
7. Display
8. Exit
Enter your choice: 2
Enter value to insert: 10
10 inserted at end

----- Doubly Linked List Operations -----
Enter your choice: 2
Enter value to insert: 15
15 inserted at end

----- Doubly Linked List Operations -----
Enter your choice: 2
Enter value to insert: 5
5 inserted at end

----- Doubly Linked List Operations -----
Enter your choice: 2
Enter value to insert: 20
20 inserted at end

----- Doubly Linked List Operations -----
Enter your choice: 7
Doubly Linked List: NULL <- 10 <-> 15 <-> 5 <-> 20 -> NULL

----- Doubly Linked List Operations -----
Enter your choice: 3
Enter value to insert: 25
Enter position: 2
25 inserted at position 2

----- Doubly Linked List Operations -----
Enter your choice: 7
Doubly Linked List: NULL <- 10 <-> 25 <-> 15 <-> 5 <-> 20 -> NULL

----- Doubly Linked List Operations -----
Enter your choice: 6
Enter position to delete: 3
15 deleted from position 3

----- Doubly Linked List Operations -----
Enter your choice: 7
Doubly Linked List: NULL <- 10 <-> 25 <-> 5 <-> 20 -> NULL

----- Doubly Linked List Operations -----
Enter your choice: 8
Exiting program...
```

## MCQ answers (page 35)

### 1. Which of the following is false about a doubly linked list?

a) We can navigate in both the directions  
b) It requires more space than a singly linked list  
c) The insertion and deletion of a node take a bit longer  
d) Implementing a doubly linked list is easier than singly linked list

**Answer: d)** Implementing a doubly linked list is easier than singly linked list.

### 2. How do you calculate the pointer difference in a memory efficient double linked list?

a) head xor tail  
b) pointer to previous node xor pointer to next node  
c) pointer to previous node − pointer to next node  
d) pointer to next node − pointer to previous node

**Answer: b)** pointer to previous node xor pointer to next node. The supplied answer list says c), but a memory efficient XOR linked list combines the previous and next addresses with XOR, not subtraction.

### 3. What is the worst case time complexity of inserting a node in a doubly linked list?

a) O(nlogn)  
b) O(logn)  
c) O(n)  
d) O(1)

**Answer: c)** O(n), when finding the insertion position requires traversal.

### 4. What is a memory efficient double linked list?

a) Each node has only one pointer to traverse the list back and forth  
b) The list has breakpoints for faster traversal  
c) An auxiliary singly linked list acts as a helper list to traverse through the doubly linked list

**Answer: a)** Each node has only one pointer to traverse the list back and forth. The supplied answer list says c), but the helper-list description is not a memory efficient doubly linked list. The photographed question shows only three options.

## Conclusion/Outcome

Thus, we studied and implemented a doubly linked list with insertion and deletion operations at the beginning, end, and a specified position. We learned how each node's prev and next pointers are updated together to allow traversal in both directions.
