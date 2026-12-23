# Practical 9 - Binary Search Tree

**Course:** CEM2003C Data Structures · **Practical:** 9

## Aim

Write a program to create a Binary Search Tree (BST), insert and search for values, and display its inorder, preorder, and postorder traversals.

## Theory

A binary search tree is a node-based binary tree. Every value in a node's left subtree is smaller than that node's value, and every value in its right subtree is greater. Both subtrees must also be binary search trees.

Insertion and search compare a value with the current node and continue left or right until they find the appropriate node or an empty link. Inorder traversal visits Left, Root, Right and produces ascending values for this BST. Preorder visits Root, Left, Right; postorder visits Left, Right, Root. Each traversal visits every node once, so it takes O(n) time.

The insert function leaves the tree unchanged when a value already exists. The menu still prints an insertion message for that value. Search and insertion take O(log n) on average, but O(n) in a skewed tree.

## C program

```c
#include <stdio.h>
#include <conio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *left;
    struct Node *right;
};

struct Node* createNode(int value)
{
    struct Node *newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = value;
    newNode->left = NULL;
    newNode->right = NULL;
    return newNode;
}

struct Node* insert(struct Node *root, int value)
{
    if(root == NULL)
    {
        return createNode(value);
    }

    if(value < root->data)
    {
        root->left = insert(root->left, value);
    }
    else if(value > root->data)
    {
        root->right = insert(root->right, value);
    }

    return root;
}

struct Node* search(struct Node *root, int key)
{
    if(root == NULL || root->data == key)
    {
        return root;
    }

    if(key < root->data)
    {
        return search(root->left, key);
    }

    return search(root->right, key);
}

void inorder(struct Node *root)
{
    if(root != NULL)
    {
        inorder(root->left);
        printf("%d ", root->data);
        inorder(root->right);
    }
}

void preorder(struct Node *root)
{
    if(root != NULL)
    {
        printf("%d ", root->data);
        preorder(root->left);
        preorder(root->right);
    }
}

void postorder(struct Node *root)
{
    if(root != NULL)
    {
        postorder(root->left);
        postorder(root->right);
        printf("%d ", root->data);
    }
}

void main()
{
    struct Node *root = NULL;
    struct Node *result;
    int choice, value;
    clrscr();

    do
    {
        printf("\n----- Binary Search Tree Operations -----\n");
        printf("1. Insert\n");
        printf("2. Search\n");
        printf("3. Inorder Traversal\n");
        printf("4. Preorder Traversal\n");
        printf("5. Postorder Traversal\n");
        printf("6. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch(choice)
        {
            case 1:
                printf("Enter value to insert: ");
                scanf("%d", &value);
                root = insert(root, value);
                printf("%d inserted into BST\n", value);
                break;

            case 2:
                printf("Enter value to search: ");
                scanf("%d", &value);
                result = search(root, value);
                if(result != NULL)
                {
                    printf("%d found in BST\n", value);
                }
                else
                {
                    printf("%d not found in BST\n", value);
                }
                break;

            case 3:
                printf("Inorder Traversal: ");
                inorder(root);
                printf("\n");
                break;

            case 4:
                printf("Preorder Traversal: ");
                preorder(root);
                printf("\n");
                break;

            case 5:
                printf("Postorder Traversal: ");
                postorder(root);
                printf("\n");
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

## Output

The supplied sample transcript abbreviates the repeated menu after its first appearance.

```text
----- Binary Search Tree Operations -----
1. Insert
2. Search
3. Inorder Traversal
4. Preorder Traversal
5. Postorder Traversal
6. Exit
Enter your choice: 1
Enter value to insert: 50
50 inserted into BST

----- Binary Search Tree Operations -----
Enter your choice: 1
Enter value to insert: 30
30 inserted into BST

----- Binary Search Tree Operations -----
Enter your choice: 1
Enter value to insert: 70
70 inserted into BST

----- Binary Search Tree Operations -----
Enter your choice: 1
Enter value to insert: 20
20 inserted into BST

----- Binary Search Tree Operations -----
Enter your choice: 1
Enter value to insert: 40
40 inserted into BST

----- Binary Search Tree Operations -----
Enter your choice: 3
Inorder Traversal: 20 30 40 50 70 

----- Binary Search Tree Operations -----
Enter your choice: 2
Enter value to search: 40
40 found in BST

----- Binary Search Tree Operations -----
Enter your choice: 6
Exiting program...
```

## MCQ answers (pages 37–38)

The option letters below follow the printed pages, including their unusual numbering.

### 1. Which of the following is false about a binary search tree?

e) The left child is always lesser than its parent  
f) The right child is always greater than its parent  
g) The left and right sub-trees should also be binary search trees  
h) In order sequence gives decreasing order of elements

**Answer: h)** In order sequence gives decreasing order of elements. Inorder traversal actually gives increasing order.

### 2. What is the speciality about the inorder traversal of a binary search tree?

e) It traverses in a non increasing order  
f) It traverses in an increasing order  
g) It traverses in a random fashion  
h) It traverses based on priority of the node

**Answer: f)** It traverses in an increasing order.

### 3. What are the worst case and average case complexities of a binary search tree?

c) O(n), O(n)  
d) O(logn), O(logn)  
e) O(logn), O(n)  
f) O(n), O(logn)

**Answer: f)** O(n), O(logn).

### 4. What are the conditions for an optimal binary search tree and what is its advantage?

a) The tree should not be modified and you should know how often the keys are accessed; it improves the lookup cost  
b) You should know the frequency of access of the keys; it improves the lookup time  
c) The tree can be modified and you should know the number of elements in the tree beforehand; it improves the deletion time  
d) The tree should be just modified; it improves the lookup time

**Answer: a)** The tree should not be modified and you should know how often the keys are accessed; it improves the lookup cost.

## Conclusion/Outcome

Thus, we studied and implemented a Binary Search Tree with insertion and search operations. We learned how the BST property — left subtree smaller, right subtree greater — allows efficient searching, and how inorder traversal retrieves elements in ascending sorted order.
