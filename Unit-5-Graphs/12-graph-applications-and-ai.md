# 12 - Applications of Graphs in Artificial Intelligence

**Unit 5 · CEM2003C Data Structures** · [← Kruskal](11-kruskals-algorithm.md) · [Unit index →](README.md)

This is supplementary syllabus-aligned material: the PPT mentions network planning, routing and cluster analysis but does not develop AI examples.

## Common applications

| Application | Vertices | Edges | Useful method |
|---|---|---|---|
| Road navigation | Places | Roads with distance/time | Dijkstra, A* |
| Internet routing | Routers | Links with cost/capacity | Shortest path, MST |
| Social network | People/accounts | Follows or friendships | BFS, communities |
| Web search | Pages | Hyperlinks | DFS/BFS, ranking |
| Project planning | Tasks | Dependencies | DAG, topological sort |
| Electrical/civil network | Locations | Cables/roads | MST |
| Knowledge graph | Entities | Semantic relations | Graph search, embeddings |
| Robot navigation | States/positions | Legal moves | BFS, A*, DFS |

## AI connection

An AI search problem can be represented as a graph:

```mermaid
flowchart LR
    S[Initial state] --> A[Possible action]
    A --> B[New state]
    B --> C[Goal test]
    B --> D[Another state]
```

- **BFS** is complete and finds a shallowest solution when each action has equal cost.
- **DFS** uses less frontier memory but can go deep in an unproductive branch.
- **Uniform-cost search** is the weighted analogue of BFS and expands the least-cost frontier.
- **A*** combines path cost `g(n)` and a heuristic estimate `h(n)` using `f(n) = g(n) + h(n)`; with an admissible heuristic it can find an optimal path.
- **Knowledge graphs** store entities and relationships for question answering and recommendation systems.
- **Graph neural networks** learn from node features and neighbouring nodes; this is a modern extension, not required for the basic CEM2003C algorithm list.

> **Exam framing:** First name the vertices and edges, then say whether the graph is directed/weighted, and finally justify the selected algorithm.

**Previous:** [Kruskal](11-kruskals-algorithm.md) · **Question bank:** [Unit 5 solutions](../QUESTION-BANK-SOLUTIONS.md#unit-5-nonlinear-data-structuresgraph) · **Unit index:** [README](README.md)
