# Data Structures Question Bank: Questions and Solutions

Course: CEM2003C · Semester 3 · Questions from the supplied 2026–27 question bank PDF; answers cross-checked against this repository's unit notes.

The source repeats serial number **5** at the start of Unit 2. Questions below retain the printed numbers within each unit. The source omits the weighted graph for Unit 5, Q24 and the table size for Unit 6, Q35; those limits are called out in their solutions.

The source links under each unit show the notes used for its answers. Four requested topics are not fully covered in the unit notes: row/column-major address formulas (Unit 2, Q5), BST deletion (Unit 4, Q16), heaps (Unit 4, Q18), and symbol tables (Unit 6, Q33). Their answers use standard data-structure definitions and are marked below.

## Unit 1: Introduction to Data Structures

**Repository notes:** [data structures](Unit-1-Introduction/01-data-and-data-structures.md), [classification](Unit-1-Introduction/02-classification-of-data-structures.md), [operations](Unit-1-Introduction/03-operations-on-data-structures.md), and [algorithm analysis](Unit-1-Introduction/04-algorithm-analysis.md).

### Q1. Define Data Structure with one suitable example.

A data structure is a way to organize and store data so operations such as access, insertion, deletion, and searching can be performed. An **array**, for example, stores elements of the same type in contiguous memory and permits direct access by index.

### Q2. List the types of data structures with examples.

- **Primitive:** integer, character, floating-point value, pointer.
- **Non-primitive linear:** array, linked list, stack, queue.
- **Non-primitive non-linear:** tree, graph.
- Structures can also be **static** (fixed-size array) or **dynamic** (linked list).

### Q3. Differentiate between linear and non-linear data structures.

| Aspect | Linear | Non-linear |
|---|---|---|
Arrangement | Elements form a sequence | Elements form a hierarchy or network |
Relationships | Usually one predecessor and one successor, except at ends | A node may connect to several others |
Traversal | Follows a sequence | May take multiple paths |
Examples | Array, stack, queue, linked list | Tree, graph |

### Q4. What is Best Case, Worst Case and Average Case time complexity analysis?

- **Best case:** minimum work for any input of size n. Linear search takes Θ(1) if the first element matches.
- **Worst case:** maximum work for any input of size n. Linear search takes Θ(n) if the item is last or absent.
- **Average case:** expected work over an assumed distribution of inputs. With a uniformly located successful match, linear search examines (n + 1)/2 elements, so it is Θ(n).

### Q5. Explain the primitive operations of linear data structures with suitable examples.

- **Create:** reserve space for a new array or list.
- **Destroy:** release a list and its nodes.
- **Selection:** access a particular element, such as A[2].
- **Updation:** change A[2] to a new value.
- **Searching:** find a key by linear search.
- **Sorting:** arrange array values in ascending order.
- **Merging:** combine two sorted lists into one sorted list.
- **Splitting:** partition a list into two lists.
- **Traversal:** visit and print each array element.

Insertion and deletion are also common linear-structure operations: inserting or deleting an array element may require shifting later elements.

## Unit 2: Linear Data Structures—Array and Stack

**Repository notes:** [arrays](Unit-2-Array-and-Stack/01-array-fundamentals.md), [stack operations](Unit-2-Array-and-Stack/05-stack-operations.md), [sparse matrices](Unit-2-Array-and-Stack/03-sparse-matrix.md), [infix to postfix](Unit-2-Array-and-Stack/08-infix-to-postfix.md), [recursion](Unit-2-Array-and-Stack/10-recursion.md), and [Tower of Hanoi](Unit-2-Array-and-Stack/11-tower-of-hanoi.md). The two-dimensional storage formulas below extend the array note.

### Q5. Explain the representation of arrays in memory. Illustrate row-major and column-major order with a suitable example.

An array stores equal-sized elements in contiguous locations. For a one-dimensional array with base address B, element size w, and lower bound L, the address of A[i] is **B + (i − L)w**.

For a two-dimensional array A with R rows, C columns, zero-based indices, base B, and element size w:

- **Row-major:** address(A[i][j]) = B + (iC + j)w.
- **Column-major:** address(A[i][j]) = B + (jR + i)w.

For A = [[1, 2, 3], [4, 5, 6]], row-major storage is 1, 2, 3, 4, 5, 6; column-major storage is 1, 4, 2, 5, 3, 6. With B = 1000 and w = 4, A[0][1] is at address **1004** in row-major order and **1008** in column-major order.

### Q6. Describe the stack data structure. Explain PUSH, POP, PEEK, and DISPLAY operations with suitable examples.

A stack follows **LIFO**: the last inserted item is the first removed. An array implementation maintains a top index, initially −1.

- **PUSH(x):** if full, report overflow; otherwise increment top and store x.
- **POP():** if empty, report underflow; otherwise return the item at top and decrement top.
- **PEEK():** return the top item without removing it.
- **DISPLAY():** print elements from top down (or state the chosen direction).

Example: PUSH(10), PUSH(20) gives bottom [10, 20] top. PEEK returns 20; POP returns 20; DISPLAY then shows 10. Each of these operations is O(1), except DISPLAY, which is O(n).

### Q7. Explain sparse matrices and discuss any one method of sparse matrix representation with an example.

A sparse matrix has mostly zero entries. **Triplet representation** stores only nonzero entries as (row, column, value), plus a header (rows, columns, nonzero count).

For the 3 × 3 matrix with nonzero entries A[0][2] = 5 and A[2][1] = 7, the triplets are (3, 3, 2), (0, 2, 5), (2, 1, 7). Storage is proportional to the number of nonzero entries instead of all nine cells.

### Q8. Convert the following infix expression into postfix expression using a stack: A + (B * C − (D / E $ F) * G) * H.

Treat $ as exponentiation, with precedence above multiplication and division:

1. B * C → B C *
2. E $ F → E F $
3. D / (E $ F) → D E F $ /
4. (D / E $ F) * G → D E F $ / G *
5. B * C − (D / E $ F) * G → B C * D E F $ / G * −
6. Multiply by H, then add A.

**Postfix:** A B C * D E F $ / G * − H * +

### Q9. Explain recursion with a suitable example. Describe how recursion is applied to solve the Tower of Hanoi problem.

Recursion is a function calling itself on a smaller problem until a base case is reached. For example, factorial(n) = n × factorial(n − 1), with factorial(0) = 1.

To move n disks from source S to destination D using auxiliary A:

1. Move n − 1 disks from S to A using D.
2. Move the largest disk from S to D.
3. Move n − 1 disks from A to D using S.

The base case moves one disk directly. The recurrence is T(n) = 2T(n − 1) + 1, giving **2ⁿ − 1 moves** and O(n) recursion depth.

## Unit 3: Linear Data Structures—Queue and Linked List

**Repository notes:** [queue operations](Unit-3-Queue-and-Linked-List/02-queue-operations.md), [circular queue](Unit-3-Queue-and-Linked-List/03-circular-queue.md), [priority queue](Unit-3-Queue-and-Linked-List/05-priority-queue.md), [deque](Unit-3-Queue-and-Linked-List/04-deque.md), [singly linked list](Unit-3-Queue-and-Linked-List/08-singly-linked-list.md), [doubly linked list](Unit-3-Queue-and-Linked-List/09-doubly-linked-list.md), [circular linked list](Unit-3-Queue-and-Linked-List/10-circular-linked-list.md), and [applications](Unit-3-Queue-and-Linked-List/06-queue-applications.md).

### Q10. Explain the queue data structure. Describe the ENQUEUE and DEQUEUE operations with suitable examples.

A queue follows **FIFO**: insertion occurs at the rear and deletion at the front. ENQUEUE(x) adds x at the rear if space is available; DEQUEUE removes and returns the front item if the queue is not empty. For ENQUEUE(10), ENQUEUE(20), ENQUEUE(30), the queue is front [10, 20, 30] rear. DEQUEUE returns 10 and leaves [20, 30]. In a circular-array or linked implementation, both operations are O(1).

### Q11. Differentiate between Circular Queue, Priority Queue, and Double Ended Queue (Deque) with suitable examples.

| Structure | Removal rule | Example use |
|---|---|---|
| Circular queue | FIFO; array indices wrap around to reuse slots | Round-robin task scheduling |
| Priority queue | Highest-priority item is removed first; ties may use FIFO | Emergency jobs or shortest-path algorithms |
| Deque | Insert and remove at either end | Sliding-window algorithms |

### Q12. Explain the representation and operations (insertion and deletion) of a Singly Linked List with a suitable example.

Each node contains **data** and a **next** pointer. Head points to the first node; the last node's next is NULL. Example: head → 10 → 20 → 30 → NULL.

To insert 15 after 10, set new.next to the 20 node, then set 10.next to the new node: 10 → 15 → 20 → 30. To delete 20, set 15.next to 20.next, then free the 20 node. Insertion or deletion at the head is O(1); locating a position is O(n).

### Q13. Differentiate between Singly Linked List, Doubly Linked List, and Circular Linked List.

| Feature | Singly | Doubly | Circular |
|---|---|---|---|
| Typical node links | next | prev and next | next (or prev and next) |
| End link | NULL | NULL at both ends | Last node links to first |
| Traversal | Forward | Forward and backward | Repeats around the cycle |
| Extra pointer memory | One link per node | Two links per node | Depends on singly/doubly form |

### Q14. Explain the applications of Queue and Linked List in real-world computing systems.

Queues hold tasks in arrival order, such as print jobs, network packets, and breadth-first search frontiers. Priority queues schedule urgent jobs. Linked lists support dynamic collections where nodes are frequently inserted or removed, such as adjacency lists in graphs, separate chaining in hash tables, and linked implementations of stacks and queues.

## Unit 4: Non-Linear Data Structures—Tree

**Repository notes:** [binary trees](Unit-4-Trees/03-binary-tree.md), [traversals](Unit-4-Trees/05-binary-tree-traversals.md), [BST insertion and search](Unit-4-Trees/07-binary-search-tree.md), and [AVL trees](Unit-4-Trees/10-avl-tree.md). BST deletion and heap details below use standard definitions because the unit notes only mention those topics briefly.

### Q15. Explain the Binary Tree data structure. Describe the preorder, inorder, and postorder traversal techniques with a suitable example.

A binary tree is a hierarchy in which each node has at most two children, left and right. For root A with left child B, right child C, and B's children D and E:

    A
   / \
  B   C
 / \
D   E

- **Preorder (root, left, right):** A B D E C.
- **Inorder (left, root, right):** D B E A C.
- **Postorder (left, right, root):** D E B C A.

Each traversal visits every node once: O(n) time.

### Q16. Explain the Binary Search Tree (BST). Discuss the insertion and deletion operations with a suitable example.

A BST is a binary tree in which every key in a node's left subtree is smaller and every key in its right subtree is greater. To insert, compare the new key with successive nodes and descend left or right until reaching an empty child. The repository's BST note covers insertion and search; the deletion cases here supplement it.

Insert 50, 30, 70, 20, 40: root 50 has children 30 and 70; node 30 has children 20 and 40. To delete **20** (leaf), remove it. To delete **30** (one child after 20 is removed), replace it with 40. To delete **50** (two children in the original tree), copy its inorder successor 70 into the root and remove the original 70 node; alternatively use the inorder predecessor 40. Search, insertion, and deletion take O(h), where h is tree height: O(log n) when balanced and O(n) when skewed.

### Q17. Differentiate between Binary Tree and Binary Search Tree.

| Aspect | Binary tree | BST |
|---|---|---|
| Child limit | At most two | At most two |
| Ordering | No required key order | Left keys < node < right keys |
| Inorder traversal | Generally unsorted | Ascending order for distinct keys |
| Searching | Generally O(n) | O(h), which can be O(log n) when balanced |

### Q18. Explain Heap and discuss its applications.

A heap is a **complete binary tree** satisfying the heap property. In a max-heap, every parent is at least as large as its children; in a min-heap, every parent is at most as large. It is commonly stored in an array. Examples: heap sort, priority queues, scheduling, and repeatedly retrieving the smallest or largest item. Reading the root is O(1); insertion and root removal are O(log n). The unit notes mention heaps as a use of array representation but do not provide a full heap lesson.

### Q19. Explain AVL Tree and discuss how it maintains balance in a Binary Search Tree.

An AVL tree is a self-balancing BST. Each node's balance factor, height(left) − height(right), must be −1, 0, or +1. After insertion or deletion, heights are updated on the path to the root. An imbalance is repaired by a single **left or right rotation** (RR or LL case) or a double **left-right or right-left rotation** (LR or RL case). This keeps height O(log n), so search, insertion, and deletion are O(log n).

## Unit 5: Nonlinear Data Structures—Graph

**Repository notes:** [graph fundamentals](Unit-5-Graphs/01-graph-fundamentals.md), [types](Unit-5-Graphs/02-graph-terminology-and-types.md), [representations](Unit-5-Graphs/03-graph-representation.md), [BFS](Unit-5-Graphs/05-breadth-first-search.md), [DFS](Unit-5-Graphs/06-depth-first-search.md), and [Prim's algorithm](Unit-5-Graphs/10-prims-algorithm.md).

### Q20. Explain the graph data structure. Discuss graph representation using adjacency matrix and adjacency list with suitable examples.

A graph G = (V, E) consists of vertices and edges connecting vertices. For undirected V = {A, B, C} and E = {{A, B}, {A, C}}:

| Matrix | A | B | C |
|---|---:|---:|---:|
| A | 0 | 1 | 1 |
| B | 1 | 0 | 0 |
| C | 1 | 0 | 0 |

The adjacency list is A: B, C; B: A; C: A. A matrix uses O(V²) space and checks an edge in O(1). An adjacency list uses O(V + E) space and efficiently iterates over neighbors.

### Q21. Explain Breadth First Search (BFS) and Depth First Search (DFS) graph traversal techniques with suitable examples.

**BFS** visits vertices level by level using a queue. **DFS** follows a path as far as possible before backtracking, using recursion or a stack. For edges A–B, A–C, B–D, B–E, C–F and neighbors considered alphabetically, BFS from A is **A, B, C, D, E, F** and DFS is **A, B, D, E, C, F**. Both take O(V + E) time with adjacency lists and a visited set.

### Q22. Differentiate between directed and undirected graphs with suitable examples.

| Aspect | Directed | Undirected |
|---|---|---|
| Edge | Ordered pair A → B | Unordered pair A—B |
| Reciprocity | A → B need not imply B → A | Both directions are available |
| Vertex degree | In-degree and out-degree | One degree |
| Example | Web-page links or one-way roads | Mutual friendships or two-way roads |

### Q23. Explain Breadth First Search (BFS) traversal with a suitable example. Perform BFS traversal on the following graph starting from vertex A. Show the order of visited vertices and explain the role of the queue.

The printed graph has edges A–B, A–C, B–D, B–E, and C–F. Taking neighbors left to right:

| Step | Visit | Queue after adding unvisited neighbors |
|---|---|---|
| Start | — | A |
| 1 | A | B, C |
| 2 | B | C, D, E |
| 3 | C | D, E, F |
| 4–6 | D, E, F | Empty |

**Order:** A, B, C, D, E, F. The FIFO queue ensures all vertices one edge away are processed before vertices two edges away.

### Q24. Compute the Minimum Spanning Tree (MST) of the given weighted graph using Prim’s algorithm, starting from vertex A. Show the selected edges at each step and calculate the total weight of the MST.

**The supplied PDF does not show a weighted graph or edge weights for this question, so a numeric MST and total weight cannot be determined from it.** Prim's method begins with {A}; at each step, select the lowest-weight edge joining a visited vertex to an unvisited vertex, add that edge and vertex, and stop after V − 1 edges. Sum the selected edge weights for the MST total. If weights tie, more than one MST may be valid.

## Unit 6: Hashing and File Structure

**Repository notes:** [hash tables](Unit-6-Hashing-and-File-Structure/01-hashing-and-hash-table.md), [hash functions](Unit-6-Hashing-and-File-Structure/02-hashing-functions.md), [collision resolution](Unit-6-Hashing-and-File-Structure/03-collision-resolution.md), [blockchain](Unit-6-Hashing-and-File-Structure/04-blockchain-and-hashing.md), and [file organization](Unit-6-Hashing-and-File-Structure/05-file-structure-and-organization.md). The symbol-table example in Q33 supplements these notes.

### Q25. Define the terms Field, Record, and File.

A **field** stores one attribute, such as a student's roll number. A **record** groups related fields for one entity, such as roll number, name, and marks. A **file** is a collection of related records, such as all student records in a class.

### Q26. Define Hashing. State any two applications of hashing.

Hashing maps a key to a table address using a hash function for fast average-case lookup. Two applications are **database hash indexes** and **symbol tables in compilers**.

### Q27. Explain the purpose of a Hash Function.

A hash function converts a key into a valid table index, typically 0 through m − 1 for a table of size m. It should be fast and distribute likely keys across buckets to reduce collisions. For division hashing, h(k) = k mod m.

### Q28. Explain the concept of Direct File Organization using hashing.

In direct (hashed) file organization, a record's key is passed through a hash function to identify its bucket or block address. Search computes the same address and reads the bucket, avoiding a sequential scan in the usual case. Collisions require overflow blocks, chaining, or another resolution method.

### Q29. Describe the relationship between consecutive blocks in a blockchain using hash values.

Each block contains a hash of the previous block, so block i + 1 refers to hash(block i). Changing an earlier block changes its hash and makes the stored previous-hash value in the next block inconsistent. Verifying the chain reveals this mismatch; maintaining agreement after a change requires recomputing later blocks and satisfying the network's validation rules.

### Q30. Compute the hash addresses for the keys 15, 26, 37 using the Division Method with table size 11.

Using h(k) = k mod 11: **h(15) = 4, h(26) = 4, h(37) = 4**. All three keys collide at address 4 and need a collision-resolution method to coexist.

### Q31. Show how Linear Probing resolves collisions for the keys 22, 32 and 42 in a hash table of size 10.

Using h(k) = k mod 10 and inserting in the stated order:

| Key | Initial address | Probes | Final address |
|---|---:|---|---:|
| 22 | 2 | 2 | 2 |
| 32 | 2 | 2, 3 | 3 |
| 42 | 2 | 2, 3, 4 | 4 |

Final occupied slots: 2 → 22, 3 → 32, 4 → 42.

### Q32. Explain the advantages of Hashing over Sequential Searching.

Hashing typically locates a key in **O(1) average time** by computing an address. Sequential searching may examine every record and takes **O(n) average and worst-case time**. Hashing does not require sorted keys. Its worst case can still be O(n) when many keys collide.

### Q33. Define a Symbol Table. Explain its role and applications in hashing.

A symbol table maps identifiers or keys to associated information. A compiler, for example, maps a variable name to its type, scope, and memory location. A hash table is a common implementation because it supports fast average-case insertion, lookup, and update. Other uses include interpreters, caches, and database indexes.

### Q34. Explain the working of Linear Probing, Quadratic Probing, and Separate Chaining for collision resolution.

- **Linear probing:** on collision at h(k), try (h(k) + 1) mod m, then (h(k) + 2) mod m, and so on. It can cause primary clustering.
- **Quadratic probing:** try (h(k) + c₁i + c₂i²) mod m for i = 0, 1, 2, …, using fixed constants. It reduces primary clustering but may not inspect every slot for every table size and parameter choice.
- **Separate chaining:** keep a list or bucket at each table address; colliding keys are inserted into that bucket. The table can hold more than m keys.

### Q35. Construct a hash table for the keys 25, 37, 18, 55, 43 using the Division Method and Separate Chaining.

**The supplied PDF does not specify the table size, so there is no unique set of bucket addresses.** For any chosen size m, compute h(k) = k mod m and append each key to that bucket's chain.

For an **illustration only**, choose m = 10 and insert keys in the given order:

| Bucket | Chain |
|---:|---|
| 3 | 43 |
| 5 | 25 → 55 |
| 7 | 37 |
| 8 | 18 |

All other buckets are empty. A different m gives a different valid table.
