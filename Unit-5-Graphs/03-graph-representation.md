# 03 - Graph Representation

**Unit 5 · CEM2003C Data Structures** · [← Terminology](02-graph-terminology-and-types.md) · [Next: Operations →](04-graph-operations.md)

Use this undirected graph throughout the examples: `AB, AC, BD, CD, DE`.

```mermaid
graph LR
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- D
    D --- E((E))
```

## 1. Adjacency matrix

`matrix[i][j]` is 1 when an edge exists and 0 otherwise. A weighted matrix stores the weight instead of 1; use a large value such as `INF` when no edge exists.

|   | A | B | C | D | E |
|---|---:|---:|---:|---:|---:|
| A | 0 | 1 | 1 | 0 | 0 |
| B | 1 | 0 | 0 | 1 | 0 |
| C | 1 | 0 | 0 | 1 | 0 |
| D | 0 | 1 | 1 | 0 | 1 |
| E | 0 | 0 | 0 | 1 | 0 |

For an undirected graph the matrix is symmetric. A directed graph need not be symmetric.

## 2. Adjacency list

Store only the neighbours of each vertex:

```text
A: B -> C
B: A -> D
C: A -> D
D: B -> C -> E
E: D
```

An array of linked lists is flexible; an array of arrays is simpler for small practical programs.

## 3. Incidence matrix

Rows represent vertices and columns represent edges. For an undirected graph, put 1 at both endpoints. For a directed graph, a common convention is `-1` at the origin and `+1` at the destination; state the convention in an answer.

For `e1=AB, e2=AC, e3=BD, e4=CD, e5=DE`:

|   | e1 | e2 | e3 | e4 | e5 |
|---|---:|---:|---:|---:|---:|
| A | 1 | 1 | 0 | 0 | 0 |
| B | 1 | 0 | 1 | 0 | 0 |
| C | 0 | 1 | 0 | 1 | 0 |
| D | 0 | 0 | 1 | 1 | 1 |
| E | 0 | 0 | 0 | 0 | 1 |

## Comparison

| Representation | Space | Test edge | Visit neighbours | Best use |
|---|---:|---:|---:|---|
| Adjacency matrix | `O(V²)` | `O(1)` | `O(V)` | Dense graphs, direct edge tests |
| Adjacency list | `O(V+E)` | `O(degree)` | `O(degree)` | Sparse graphs, traversals |
| Incidence matrix | `O(VE)` | `O(E)` | `O(E)` | Mathematical edge-oriented work |

**Previous:** [Terminology](02-graph-terminology-and-types.md) · **Next:** [Operations](04-graph-operations.md) · **Unit index:** [README](README.md)
