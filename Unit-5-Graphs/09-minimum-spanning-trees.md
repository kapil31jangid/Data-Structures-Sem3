# 09 - Minimum Spanning Trees (MST)

**Unit 5 · CEM2003C Data Structures** · [← Shortest Paths](08-shortest-path-algorithms.md) · [Next: Prim's Algorithm →](10-prims-algorithm.md)

For a connected, weighted, undirected graph, an MST is a spanning tree with the minimum possible sum of edge weights.

## Example

```mermaid
graph LR
    A((A)) ---|1| B((B))
    A ---|3| C((C))
    B ---|2| C
    B ---|4| D((D))
    C ---|5| D
```

An MST is `AB(1), BC(2), BD(4)`, total cost **7**. The edges use all four vertices and contain no cycle. Choosing `AC(3)` instead of `BC(2)` would cost more.

## MST versus shortest path

| MST | Shortest path |
|---|---|
| Connects all vertices | Connects a chosen source to destinations |
| Has exactly `V-1` edges | May use any number of edges per route |
| Minimizes total tree weight | Minimizes one route's weight/distance |
| Prim and Kruskal | BFS, Dijkstra, Bellman-Ford |

Both Prim and Kruskal are greedy algorithms. Greedy means they make a locally safe choice that can be proven to lead to an optimal MST.

## Conditions and checks

- The graph should be undirected and weighted.
- Negative weights are allowed in MST algorithms, although practical network costs are usually non-negative.
- A disconnected graph yields a **minimum spanning forest**, not one MST.
- Equal weights can produce multiple different MSTs with the same total cost.

**Previous:** [Shortest Paths](08-shortest-path-algorithms.md) · **Next:** [Prim's Algorithm](10-prims-algorithm.md) · **Unit index:** [README](README.md)
