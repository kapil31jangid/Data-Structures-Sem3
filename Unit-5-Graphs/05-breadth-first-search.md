# 05 - Breadth-First Search (BFS)

**Unit 5 · CEM2003C Data Structures** · [← Operations](04-graph-operations.md) · [Next: DFS →](06-depth-first-search.md)

BFS visits a start vertex, then all vertices one edge away, then all vertices two edges away. It uses a **queue** (FIFO), so it finds a minimum-edge path in an unweighted graph.

```mermaid
graph TD
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- E((E))
    D --- F((F))
```

Starting at A and scanning neighbours alphabetically:

| Step | Remove from queue | Newly visited | Queue after step | Order |
|---:|---|---|---|---|
| 0 | — | A | A | A |
| 1 | A | B, C | B, C | A |
| 2 | B | D | C, D | A, B |
| 3 | C | E | D, E | A, B, C |
| 4 | D | F | E, F | A, B, C, D |
| 5 | E | — | F | A, B, C, D, E |
| 6 | F | — | empty | A, B, C, D, E, F |

Traversal: **A → B → C → D → E → F**. The `visited` mark is set when a vertex is enqueued, preventing duplicate entries.

## Algorithm

```text
BFS(start)
    mark start visited and enqueue it
    while queue is not empty:
        u = dequeue()
        process u
        for every neighbour v of u:
            if v is not visited:
                mark v visited
                parent[v] = u
                enqueue(v)
```

## Complete C implementation (adjacency matrix)

```c
#include <stdio.h>

#define MAX 50

int main(void) {
    int n, m, graph[MAX][MAX] = {0};
    int visited[MAX] = {0}, parent[MAX], queue[MAX];
    int start, front = 0, rear = 0;

    if (scanf("%d %d", &n, &m) != 2 || n < 1 || n > MAX || m < 0) return 1;
    for (int i = 0; i < m; i++) {
        int u, v;
        if (scanf("%d %d", &u, &v) != 2 || u < 0 || u >= n || v < 0 || v >= n) return 1;
        graph[u][v] = graph[v][u] = 1;
    }
    if (scanf("%d", &start) != 1 || start < 0 || start >= n) return 1;

    visited[start] = 1;
    parent[start] = -1;
    queue[rear++] = start;
    printf("BFS: ");
    while (front < rear) {
        int u = queue[front++];
        printf("%d ", u);
        for (int v = 0; v < n; v++) {
            if (graph[u][v] && !visited[v]) {
                visited[v] = 1;
                parent[v] = u;
                queue[rear++] = v;
            }
        }
    }
    putchar('\n');
    return 0;
}
```

Input: `6 5` followed by edges `0 1`, `0 2`, `1 3`, `2 4`, `3 5`, then start `0`. Output: `BFS: 0 1 2 3 4 5`.

Complexity is `O(V²)` with a matrix and `O(V+E)` with an adjacency list; extra space is `O(V)`. For a disconnected graph, run BFS again from every unvisited vertex to obtain a complete traversal.

**Previous:** [Operations](04-graph-operations.md) · **Next:** [DFS](06-depth-first-search.md) · **Unit index:** [README](README.md)
