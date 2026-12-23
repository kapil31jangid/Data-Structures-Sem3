# 02 - Graph Terminology and Types

**Unit 5 · CEM2003C Data Structures** · [← Fundamentals](01-graph-fundamentals.md) · [Next: Representation →](03-graph-representation.md)

## Important terms

| Term | Meaning |
|---|---|
| Vertex / node | A data element in the graph |
| Edge / arc | A link between two vertices |
| Endpoint | Either vertex touched by an edge |
| Adjacent vertices | Vertices joined by an edge |
| Incident edge | An edge touching a vertex |
| Origin | First vertex of a directed edge |
| Destination | Second vertex of a directed edge |
| Degree | Number of incident edges in an undirected graph |
| Indegree | Number of incoming directed edges |
| Outdegree | Number of outgoing directed edges |
| Path | Sequence of vertices connected by edges |
| Cycle | A path that starts and ends at the same vertex, with no repeated intermediate vertex |
| Self-loop | An edge from a vertex to itself |
| Parallel edges | Multiple edges with the same endpoints/direction |
| Component | A maximal connected part of a graph |

For an undirected edge `(A, B)`, A and B are adjacent and the edge is incident on both. For a directed edge `A → B`, A contributes to outdegree and B contributes to indegree.

## Common graph types

| Type | Description |
|---|---|
| Undirected | Edges have no direction: `A—B` |
| Directed / digraph | Edges have direction: `A→B` |
| Mixed | Contains both directed and undirected edges |
| Weighted | Each edge has a cost, distance or weight |
| Simple | No self-loops or parallel edges |
| Complete | Every pair of distinct vertices is adjacent |
| Connected | Every vertex is reachable from every other vertex |
| Disconnected | Has at least two components |
| Cyclic | Contains a cycle |
| Acyclic | Contains no cycle |
| Bipartite | Vertices can be split into two sets; edges only cross between sets |

### Worked degree example

For the undirected edges `{AB, AC, AD, BD, BE, CD, DE}`:

| Vertex | Incident edges | Degree |
|---|---|---:|
| A | AB, AC, AD | 3 |
| B | AB, BD, BE | 3 |
| C | AC, CD | 2 |
| D | AD, BD, CD, DE | 4 |
| E | BE, DE | 2 |

The degree total is `3 + 3 + 2 + 4 + 2 = 14 = 2 × 7`.

> **Common mistake:** In a directed graph, do not call `indegree + outdegree` simply “indegree”; keep the two counts separate.

**Previous:** [Fundamentals](01-graph-fundamentals.md) · **Next:** [Representation](03-graph-representation.md) · **Unit index:** [README](README.md)
