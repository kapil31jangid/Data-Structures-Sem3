# Practical 7 - Singly Linked List Deletion

**Course:** CEM2003C Data Structures · **Practical:** 7

## Aim

Implement a singly linked list with deletion at the beginning, end, and a specified position.

## Theory

Deleting a node from a singly linked list changes a link so the list no longer includes that node. The removed node's memory is then released.

For deletion at the beginning, the head pointer moves to the second node and the original first node is freed. For deletion at the end, the list is traversed to its second-last node, its link is set to NULL, and the last node is freed. For deletion at a specified position, the preceding node is linked to the node after the target, and the target is freed. Beginning deletion takes O(1) time; end or specified-position deletion takes O(n) time when traversal is required.

In the supplied program, positions are counted from 1. It checks for an empty list and positions beyond the end, but does not validate positions less than 1; enter a positive position.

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
        printf("%d deleted from beginning\n", temp->data);
        free(temp);
    }
}

void deleteEnd()
{
    struct Node *temp, *prev;
    if(head == NULL)
    {
        printf("List is empty\n");
    }
    else if(head->next == NULL)
    {
        printf("%d deleted from end\n", head->data);
        free(head);
        head = NULL;
    }
    else
    {
        temp = head;
        while(temp->next != NULL)
        {
            prev = temp;
            temp = temp->next;
        }
        prev->next = NULL;
        printf("%d deleted from end\n", temp->data);
        free(temp);
    }
}

void deleteAtPosition(int pos)
{
    struct Node *temp, *prev;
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
        prev = temp;
        temp = temp->next;
    }

    if(temp == NULL)
    {
        printf("Invalid Position!\n");
    }
    else
    {
        prev->next = temp->next;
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

    insertEnd(10);
    insertEnd(20);
    insertEnd(30);
    insertEnd(40);
    insertEnd(50);

    do
    {
        printf("\n----- Singly Linked List Deletion -----\n");
        printf("1. Delete from Beginning\n");
        printf("2. Delete from End\n");
        printf("3. Delete from Specified Position\n");
        printf("4. Display\n");
        printf("5. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch(choice)
        {
            case 1:
                deleteBeginning();
                break;

            case 2:
                deleteEnd();
                break;

            case 3:
                printf("Enter position to delete: ");
                scanf("%d", &pos);
                deleteAtPosition(pos);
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

The sample transcript abbreviates the repeated menu after its first appearance.

```text
----- Singly Linked List Deletion -----
1. Delete from Beginning
2. Delete from End
3. Delete from Specified Position
4. Display
5. Exit
Enter your choice: 4
Linked List: 10 -> 20 -> 30 -> 40 -> 50 -> NULL

----- Singly Linked List Deletion -----
Enter your choice: 1
10 deleted from beginning

----- Singly Linked List Deletion -----
Enter your choice: 2
50 deleted from end

----- Singly Linked List Deletion -----
Enter your choice: 3
Enter position to delete: 2
30 deleted from position 2

----- Singly Linked List Deletion -----
Enter your choice: 4
Linked List: 20 -> 40 -> NULL

----- Singly Linked List Deletion -----
Enter your choice: 5
Exiting program...
```

## MCQ answers (page 30)

### 1. Which pointer is updated during deletion at the beginning of a singly linked list?

a) Tail pointer  
b) Head pointer  
c) Previous pointer  
d) Last pointer

**Answer: b)** Head pointer.

### 2. To delete the last node in a singly linked list, you must traverse up to:

a) The first node  
b) The middle node  
c) The second-last node  
d) The last node only

**Answer: c)** The second-last node.

### 3. What should be done after deleting a node from a singly linked list?

a) Increase the node count only  
b) Free the memory occupied by the deleted node  
c) Set the head to NULL always  
d) Create a new node immediately

**Answer: b)** Free the memory occupied by the deleted node.

### 4. What is the time complexity of deleting the last node in a singly linked list (without a tail pointer)?

a) O(1)  
b) O(log n)  
c) O(n)  
d) O(n²)

**Answer: c)** O(n).

## Conclusion/Outcome

Thus, we studied and implemented deletion operations on a singly linked list at the beginning, end, and a specified position. We learned how pointers are re-linked to bypass the deleted node and how the freed memory is properly released.
