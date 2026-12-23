# Important Questions - Unit 5 Graphs

**Unit 5 · CEM2003C Data Structures** · [← Unit Index](README.md)

These are practice questions prepared from the supplied graph material and the stated syllabus. They are not claims about previous-year or guaranteed questions.

## Short-answer questions

1. Define `G = (V, E)`.
2. Differentiate directed, undirected, weighted and mixed graphs.
3. Define degree, indegree and outdegree.
4. What are adjacent vertices and incident edges?
5. Define path, cycle, self-loop and parallel edges.
6. State two differences between an adjacency matrix and an adjacency list.
7. Why does BFS use a queue and DFS use a stack/recursion?
8. State the properties of a spanning tree.
9. Why does every spanning tree with `n` vertices have `n-1` edges?
10. Differentiate an MST from a shortest path.

## Descriptive and diagram questions

1. Draw the adjacency matrix, adjacency list and incidence matrix for `V={A,B,C,D}` and `E={AB, AC, BD, CD}`.
2. Explain BFS and show the queue after each step for the graph in the BFS note.
3. Explain DFS with a recursion stack and show the backtracking points.
4. Explain Prim's and Kruskal's algorithms with a weighted graph.
5. Compare Prim and Kruskal by data structure, edge selection and complexity.

## Numerical practice

1. For edges `AB(1), AC(3), BC(2), BD(4), CD(5)`, find an MST using Prim from A and calculate its cost.
2. Solve the same MST using Kruskal. Identify the rejected cycle-forming edge.
3. For `AB(4), AC(1), CB(2), BD(1), CD(5)`, find shortest A-to-D using Dijkstra.
4. Give BFS and DFS order from A for the unweighted graph `AB, AC, BD, CE, DF`, scanning neighbours alphabetically.
5. Add an isolated vertex and explain how a complete BFS/DFS traversal changes.

## Answer-writing framework

1. Define the concept in one precise sentence.
2. Draw a labelled graph or table.
3. State the data structure used (queue, stack, array, DSU).
4. Show each selection/update, not just the final answer.
5. State assumptions, complexity and the final result.

**Next:** [Viva Questions](viva-questions.md) · **Unit index:** [README](README.md)
