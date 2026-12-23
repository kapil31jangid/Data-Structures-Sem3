# Viva Questions - Unit 5 Graphs

**Unit 5 · CEM2003C Data Structures** · [← Unit Index](README.md)

<details><summary>What is a graph?</summary>A set of vertices and edges, written as G = (V, E).</details>

<details><summary>Can a graph have a cycle?</summary>Yes. A tree cannot have a cycle, but a general graph can.</details>

<details><summary>What is the difference between directed and undirected edges?</summary>A directed edge has an origin and destination; an undirected edge has no direction.</details>

<details><summary>What is a weighted graph?</summary>A graph whose edges store values such as distance, cost or time.</details>

<details><summary>What is degree?</summary>The number of edges incident on an undirected vertex.</details>

<details><summary>What are indegree and outdegree?</summary>Indegree counts incoming edges; outdegree counts outgoing edges.</details>

<details><summary>Why is an undirected adjacency matrix symmetric?</summary>Because edge u-v means both u is adjacent to v and v is adjacent to u.</details>

<details><summary>What is the space complexity of an adjacency matrix?</summary>O(V²).</details>

<details><summary>What is the space complexity of an adjacency list?</summary>O(V+E).</details>

<details><summary>Which structure does BFS use?</summary>A queue (FIFO).</details>

<details><summary>Which structure does DFS use?</summary>A stack, either explicitly or through recursion.</details>

<details><summary>Does BFS find a shortest path?</summary>Yes, by number of edges in an unweighted graph.</details>

<details><summary>Does DFS find a shortest path?</summary>Not in general.</details>

<details><summary>What happens if the graph is disconnected?</summary>One BFS/DFS call visits one component; start again from each unvisited vertex to obtain a forest.</details>

<details><summary>How many edges does a spanning tree have?</summary>Exactly V-1 for V vertices.</details>

<details><summary>What is an MST?</summary>A spanning tree with the minimum total edge weight.</details>

<details><summary>Can a graph have more than one MST?</summary>Yes, when equal-weight choices produce different trees with the same cost.</details>

<details><summary>When is Dijkstra safe?</summary>When every edge weight is non-negative.</details>

<details><summary>How does Kruskal avoid cycles?</summary>It uses a disjoint-set structure and accepts an edge only when its endpoints are in different sets.</details>

<details><summary>How do Prim and Kruskal differ?</summary>Prim grows one tree from a vertex; Kruskal sorts edges globally and joins components.</details>

<details><summary>What is a graph application in AI?</summary>State-space search, navigation, knowledge graphs, recommendation networks and dependency planning are examples.</details>

**Unit index:** [README](README.md)
