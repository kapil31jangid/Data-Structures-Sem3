# 06 - Depth-First Search (DFS)

**Unit 5 · CEM2003C Data Structures** · [← BFS](05-breadth-first-search.md) · [Next: Spanning Trees →](07-spanning-trees.md)

DFS follows one branch as far as possible, then backtracks. It uses recursion (the call stack) or an explicit **stack** (LIFO).

With the BFS graph and alphabetical neighbour order, recursive DFS from A is:

`A → B → D → F → C → E`

| Event | Action | Stack/call path | Output |
|---:|---|---|---|
| 1 | Visit A | A | A |
| 2 | Visit B | A-B | A B |
| 3 | Visit D | A-B-D | A B D |
| 4 | Visit F | A-B-D-F | A B D F |
| 5 | Backtrack to D, B, A | — | unchanged |
| 6 | Visit C | A-C | A B D F C |
| 7 | Visit E | A-C-E | A B D F C E |

## Recursive algorithm

```text
DFS(u)
    mark u visited
    process u
    for every neighbour v of u:
        if v is not visited:
            parent[v] = u
            DFS(v)
```

## Complete C implementation

```c
#include <stdio.h>

#define MAX 50
int graph[MAX][MAX], visited[MAX], n;

void dfs(int u) {
    visited[u] = 1;
    printf("%d ", u);
    for (int v = 0; v < n; v++)
        if (graph[u][v] && !visited[v]) dfs(v);
}

int main(void) {
    int m, start;
    if (scanf("%d %d", &n, &m) != 2 || n < 1 || n > MAX || m < 0) return 1;
    for (int i = 0; i < m; i++) {
        int u, v;
        if (scanf("%d %d", &u, &v) != 2 || u < 0 || u >= n || v < 0 || v >= n) return 1;
        graph[u][v] = graph[v][u] = 1;
    }
    if (scanf("%d", &start) != 1 || start < 0 || start >= n) return 1;
    printf("DFS: ");
    dfs(start);
    putchar('\n');
    return 0;
}
```

Complexity is `O(V²)` with a matrix and `O(V+E)` with a list; space is `O(V)` for visited data plus recursion/stack. DFS is useful for connected components, cycle detection, topological sorting and maze/state-space search. It does **not** guarantee a shortest path in an unweighted graph.

For a disconnected graph, call `dfs(v)` from each unvisited vertex. This produces a DFS forest, not one tree.

## BFS versus DFS

| BFS | DFS |
|---|---|
| Queue, FIFO | Stack/recursion, LIFO |
| Level by level | Branch by branch |
| Shortest unweighted path | Not generally shortest |
| Often more frontier memory | Often less frontier memory |

**Previous:** [BFS](05-breadth-first-search.md) · **Next:** [Spanning Trees](07-spanning-trees.md) · **Unit index:** [README](README.md)
