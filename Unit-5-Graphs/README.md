# Unit 5 - Graphs

> **CEM2003C | Data Structures | Semester 3**

Graphs model relationships between objects. This unit moves from graph vocabulary and storage to traversal, paths, spanning trees and minimum-cost networks.

## Learning roadmap

```mermaid
flowchart LR
    A[Graph fundamentals] --> B[Terminology and types]
    B --> C[Representations]
    C --> D[BFS and DFS]
    D --> E[Spanning trees]
    E --> F[Shortest paths]
    E --> G[MST]
    G --> H[Prim and Kruskal]
    F --> I[Applications and AI]
```

## Topic-wise notes

| No. | Topic | Notes |
|---:|---|---|
| 1 | [Graph fundamentals](01-graph-fundamentals.md) | Model, notation and examples |
| 2 | [Terminology and types](02-graph-terminology-and-types.md) | Core vocabulary and classifications |
| 3 | [Graph representation](03-graph-representation.md) | Matrix, list and incidence matrix |
| 4 | [Graph operations](04-graph-operations.md) | Add, remove, search and degree operations |
| 5 | [Breadth-First Search](05-breadth-first-search.md) | Queue-based traversal |
| 6 | [Depth-First Search](06-depth-first-search.md) | Recursive and stack-based traversal |
| 7 | [Spanning trees](07-spanning-trees.md) | Properties and construction |
| 8 | [Shortest paths](08-shortest-path-algorithms.md) | BFS, Dijkstra and Bellman-Ford |
| 9 | [Minimum spanning trees](09-minimum-spanning-trees.md) | MST idea and comparisons |
| 10 | [Prim's algorithm](10-prims-algorithm.md) | Grow an MST from a vertex |
| 11 | [Kruskal's algorithm](11-kruskals-algorithm.md) | Sort edges and avoid cycles |
| 12 | [Graph applications and AI](12-graph-applications-and-ai.md) | Networks, search and knowledge graphs |

## Recommended order

1. Learn the vocabulary and representations.
2. Trace BFS and DFS by hand, then compile their C programs.
3. Separate shortest-path problems from minimum-spanning-tree problems.
4. Practise Prim and Kruskal numerical questions.
5. Use the [question bank solutions](../QUESTION-BANK-SOLUTIONS.md#unit-5-nonlinear-data-structuresgraph) for revision.

## Checklist

- [ ] Define `G = (V, E)` and classify common graph types.
- [ ] Construct an adjacency matrix, adjacency list and incidence matrix.
- [ ] Explain BFS's queue and DFS's stack/recursion.
- [ ] Traverse a disconnected graph completely.
- [ ] Prove that a spanning tree with `n` vertices has `n - 1` edges.
- [ ] Distinguish shortest path from minimum spanning tree.
- [ ] Trace Dijkstra, Prim and Kruskal correctly.
- [ ] State the time and space complexity of each representation and algorithm.

**Course index:** [Main repository README](../README.md)
