# 10 - Prim's Algorithm

**Unit 5 · CEM2003C Data Structures** · [← MST](09-minimum-spanning-trees.md) · [Next: Kruskal's Algorithm →](11-kruskals-algorithm.md)

Prim's algorithm starts with one vertex and repeatedly adds the cheapest edge that connects the current tree to a new vertex.

## Steps

1. Choose any start vertex.
2. Mark it inside the growing tree.
3. Among edges crossing from inside to outside, choose the smallest weight.
4. Add that edge and its new vertex.
5. Repeat until `V-1` edges are selected.

For the graph in the MST note, start at A:

| Step | Candidate choice | Selected edge | Tree vertices | Cost |
|---:|---|---|---|---:|
| 0 | — | — | A | 0 |
| 1 | AB(1), AC(3) | AB(1) | A, B | 1 |
| 2 | AC(3), BC(2), BD(4) | BC(2) | A, B, C | 3 |
| 3 | BD(4), CD(5) | BD(4) | A, B, C, D | 7 |

## Simple C implementation (adjacency matrix)

```c
#include <stdio.h>
#define MAX 50
#define INF 1000000000

int main(void) {
    int n, graph[MAX][MAX], used[MAX] = {0}, key[MAX], parent[MAX];
    if (scanf("%d", &n) != 1 || n < 1 || n > MAX) return 1;
    for (int i = 0; i < n; i++) for (int j = 0; j < n; j++) {
        if (scanf("%d", &graph[i][j]) != 1) return 1;
        if (i != j && graph[i][j] == 0) graph[i][j] = INF;
    }
    for (int i = 0; i < n; i++) key[i] = INF, parent[i] = -1;
    key[0] = 0;
    int total = 0;
    for (int count = 0; count < n; count++) {
        int u = -1;
        for (int v = 0; v < n; v++)
            if (!used[v] && (u == -1 || key[v] < key[u])) u = v;
        if (u == -1 || key[u] == INF) { puts("Graph is disconnected"); return 0; }
        used[u] = 1;
        if (parent[u] != -1) { printf("%d - %d : %d\n", parent[u], u, key[u]); total += key[u]; }
        for (int v = 0; v < n; v++)
            if (!used[v] && graph[u][v] < key[v]) parent[v] = u, key[v] = graph[u][v];
    }
    printf("MST cost = %d\n", total);
    return 0;
}
```

Complexity is `O(V²)` for the matrix implementation and `O((V+E) log V)` with an adjacency list and min-heap. Prim grows one connected tree; it must be restarted for each component if a forest is desired.

**Previous:** [MST](09-minimum-spanning-trees.md) · **Next:** [Kruskal's Algorithm](11-kruskals-algorithm.md) · **Unit index:** [README](README.md)
