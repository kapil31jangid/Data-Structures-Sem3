# 08 - Shortest-Path Algorithms

**Unit 5 · CEM2003C Data Structures** · [← Spanning Trees](07-spanning-trees.md) · [Next: Minimum Spanning Trees →](09-minimum-spanning-trees.md)

The shortest-path problem asks for the least total cost from a source to a destination. “Least” means fewest edges in an unweighted graph or minimum sum of weights in a weighted graph.

## Which algorithm should I use?

| Graph condition | Algorithm | Complexity |
|---|---|---:|
| Unweighted | BFS | `O(V+E)` with a list |
| Non-negative weights | Dijkstra | `O(V²)` simple array; `O((V+E) log V)` with heap |
| Negative edges allowed | Bellman-Ford | `O(VE)` |
| All pairs, small/dense graph | Floyd-Warshall | `O(V³)` |

The last three are supplementary syllabus-aligned material because the PPT does not provide a shortest-path algorithm.

## Dijkstra's algorithm

Use only when all edge weights are non-negative.

```text
distance[source] = 0; all other distances = INF
repeat V times:
    choose the unvisited vertex u with smallest distance
    mark u visited
    for every edge u -> v with weight w:
        if distance[u] + w < distance[v]:
            distance[v] = distance[u] + w
            parent[v] = u
```

### Dry run

Edges: `A-B(4), A-C(1), C-B(2), B-D(1), C-D(5)`; source A.

| Chosen vertex | A | B | C | D |
|---|---:|---:|---:|---:|
| Start | 0 | ∞ | ∞ | ∞ |
| A | 0 | 4 | 1 | ∞ |
| C | 0 | 3 | 1 | 6 |
| B | 0 | 3 | 1 | 4 |
| D | 0 | 3 | 1 | 4 |

Shortest A→D path is `A→C→B→D`, cost `1+2+1 = 4`.

## Bellman-Ford idea

Initialize distances as Dijkstra does, then relax every edge `V-1` times. A final extra pass that still improves a distance proves a reachable negative-weight cycle. This is why Bellman-Ford handles negative edges but is slower.

### Common mistakes

- Using Dijkstra with negative edge weights.
- Forgetting that BFS gives shortest distance by **number of edges**, not by arbitrary weights.
- Mixing shortest-path goals with MST goals: an MST does not necessarily contain the shortest path between two chosen vertices.

**Previous:** [Spanning Trees](07-spanning-trees.md) · **Next:** [Minimum Spanning Trees](09-minimum-spanning-trees.md) · **Unit index:** [README](README.md)
