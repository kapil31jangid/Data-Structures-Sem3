# 04 - Elementary Graph Operations

**Unit 5 · CEM2003C Data Structures** · [← Representation](03-graph-representation.md) · [Next: BFS →](05-breadth-first-search.md)

## Operations

For an adjacency matrix, let `u` and `v` be valid vertex indices.

1. **Add a vertex:** create a new row and column initialized to zero. In a fixed-size C array, reject the operation when capacity is reached.
2. **Add an edge:** set `matrix[u][v] = 1`; also set `matrix[v][u] = 1` for an undirected graph. For a weighted graph, store the weight.
3. **Remove an edge:** set the corresponding entry/entries to zero or `INF`.
4. **Check adjacency:** test whether the entry is nonzero.
5. **Find neighbours:** scan a row in a matrix or traverse one adjacency list.
6. **Find degree:** count 1s in an undirected row; for directed graphs count incoming and outgoing entries separately.
7. **Display:** print every matrix cell or each list.

### Pseudocode

```text
ADD-UNDIRECTED-EDGE(u, v)
    if u or v is outside 0..V-1: report invalid vertex
    matrix[u][v] = 1
    matrix[v][u] = 1

REMOVE-UNDIRECTED-EDGE(u, v)
    matrix[u][v] = 0
    matrix[v][u] = 0

DEGREE(u)
    count = 0
    for v = 0 to V-1:
        count = count + matrix[u][v]
    return count
```

## Complexity

| Operation | Matrix | Adjacency list |
|---|---:|---:|
| Add/check/remove edge | `O(1)` | `O(degree(u))` (or `O(1)` with extra indexing) |
| List neighbours | `O(V)` | `O(degree(u))` |
| Degree | `O(V)` | `O(degree(u))` |
| Add vertex | `O(V²)` if resized | `O(1)` average |

> **Safety rule for C:** Validate both vertex numbers before indexing an array. Never use a vertex number outside `0` through `V-1`.

**Previous:** [Representation](03-graph-representation.md) · **Next:** [BFS](05-breadth-first-search.md) · **Unit index:** [README](README.md)
