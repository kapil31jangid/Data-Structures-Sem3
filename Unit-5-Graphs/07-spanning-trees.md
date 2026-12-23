# 07 - Spanning Trees

**Unit 5 · CEM2003C Data Structures** · [← DFS](06-depth-first-search.md) · [Next: Shortest Paths →](08-shortest-path-algorithms.md)

A **spanning tree** of a connected undirected graph contains every vertex, is connected, and has no cycle. It is a minimally connected and maximally acyclic subgraph.

## Properties

- A graph with `n` vertices has exactly `n - 1` edges in every spanning tree.
- Removing any tree edge disconnects the tree.
- Adding any non-tree edge creates exactly one cycle.
- A connected graph can have more than one spanning tree.
- A disconnected graph has no single spanning tree; it has a spanning forest.

### Example

Original graph edges: `AB, AC, AD, BD, CD, DE`.

One spanning tree is `{AB, AC, BD, DE}`. It has 5 vertices and 4 edges, reaches every vertex and has no cycle. `{AB, AC, AD, DE}` is another valid spanning tree.

## Constructing one by traversal

Run BFS or DFS. Whenever an unvisited vertex is first discovered, record the edge from its parent. The recorded discovery edges form a spanning tree of that connected component.

```text
DFS discovery edges: AB, BD, DE, AC
```

## Counting fact

A complete graph `K_n` has `n^(n-2)` spanning trees (Cayley's formula). This is a supplementary syllabus-aligned fact; it is not needed to construct an MST.

## Applications

Spanning trees remove redundant links while retaining reachability: cable/network planning, broadcast routing, road planning, cluster analysis and maze generation.

> **Do not confuse:** a spanning tree minimizes the number of edges, while a minimum spanning tree minimizes the total weight of edges.

**Previous:** [DFS](06-depth-first-search.md) · **Next:** [Shortest Paths](08-shortest-path-algorithms.md) · **Unit index:** [README](README.md)
