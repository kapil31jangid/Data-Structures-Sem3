# Practical 10: Binary Tree Traversals

## Aim

Implement traversal methods (inorder, preorder, postorder) for a binary tree.

## Theory

Recursion is the process in which a function calls itself directly or indirectly. The function that performs this operation is called a recursive function. A recursive algorithm solves a problem by solving smaller subproblems of the same type. A base case is required to terminate the recursion.

Tree traversal is the process of visiting every node of a tree. Unlike linear data structures, a tree can be traversed in different ways.

### Depth-first traversals

| Traversal | Order | Result for the given tree |
|---|---|---|
| Inorder | Left, Root, Right | 4 2 5 1 3 |
| Preorder | Root, Left, Right | 1 2 4 5 3 |
| Postorder | Left, Right, Root | 4 5 2 3 1 |

Breadth-first or level-order traversal visits nodes level by level. For the given tree, its order is `1 2 3 4 5`.

## Code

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
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = value;
    newNode->left = NULL;
    newNode->right = NULL;
    return newNode;
}

void inorder(struct Node* root)
{
    if(root != NULL)
    {
        inorder(root->left);
        printf("%d ", root->data);
        inorder(root->right);
    }
}

void preorder(struct Node* root)
{
    if(root != NULL)
    {
        printf("%d ", root->data);
        preorder(root->left);
        preorder(root->right);
    }
}

void postorder(struct Node* root)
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
    struct Node* root;
    clrscr();

    root = createNode(1);
    root->left = createNode(2);
    root->right = createNode(3);
    root->left->left = createNode(4);
    root->left->right = createNode(5);

    printf("Inorder Traversal: ");
    inorder(root);
    printf("\n");

    printf("Preorder Traversal: ");
    preorder(root);
    printf("\n");

    printf("Postorder Traversal: ");
    postorder(root);
    printf("\n");

    getch();
}
```

## Output

```text
Inorder Traversal: 4 2 5 1 3 
Preorder Traversal: 1 2 4 5 3 
Postorder Traversal: 4 5 2 3 1
```

## Questionnaire: Questions and Answers

1. **What is a binary tree?**

   A binary tree is a hierarchical, non-linear data structure in which each node has at most two children, referred to as the left child and the right child.

2. **What happens in inorder traversal of a binary search tree (BST)?**

   In inorder traversal of a Binary Search Tree, nodes are visited in the order Left → Root → Right, which results in the elements being retrieved in ascending sorted order.

3. **Which of the following traversal in a binary tree is similar to depth first traversal?**

   a) Level order  
   b) Post order  
   c) Pre order  
   d) In order

   **Answer:** c) Pre order

4. **What will be the result of depth first traversal in the following tree?**

   a) 4 2 5 1 3  
   b) 1 2 4 5 3  
   c) 4 5 2 3 1  
   d) 1 2 3 4 5

   **Answer:** a) 4 2 5 1 3

## Conclusion/Outcome

Thus, we studied and implemented the three depth-first traversal methods—inorder, preorder, and postorder—for a binary tree using recursion. We learned how the order of visiting the root, left, and right subtrees determines the sequence of output in each traversal technique.
