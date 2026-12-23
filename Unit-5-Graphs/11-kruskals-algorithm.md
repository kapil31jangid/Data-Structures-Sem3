# 11 - Kruskal's Algorithm

**Unit 5 · CEM2003C Data Structures** · [← Prim](10-prims-algorithm.md) · [Next: Applications and AI →](12-graph-applications-and-ai.md)

Kruskal's algorithm sorts all edges by increasing weight and accepts an edge when it does not create a cycle. A **disjoint-set union (DSU)** structure makes cycle checking efficient.

## Steps and dry run

For edges `AB(1), BC(2), AC(3), BD(4), CD(5)`:

| Order | Edge | Decision | Components after decision |
|---:|---|---|---|
| 1 | AB(1) | Accept | AB, C, D |
| 2 | BC(2) | Accept | ABC, D |
| 3 | AC(3) | Reject: A and C already connected | ABC, D |
| 4 | BD(4) | Accept | ABCD |

Stop after `V-1 = 3` accepted edges. MST cost = `1 + 2 + 4 = 7`.

## Complete C implementation

```c
#include <stdio.h>
#include <stdlib.h>
#define MAXV 50
#define MAXE 200
typedef struct { int u, v, w; } Edge;

int parent[MAXV], rankValue[MAXV];
int findSet(int x) { return parent[x] == x ? x : (parent[x] = findSet(parent[x])); }
void unionSet(int a, int b) {
    a = findSet(a); b = findSet(b);
    if (a == b) return;
    if (rankValue[a] < rankValue[b]) parent[a] = b;
    else if (rankValue[a] > rankValue[b]) parent[b] = a;
    else parent[b] = a, rankValue[a]++;
}
int compare(const void *x, const void *y) {
    return ((const Edge *)x)->w - ((const Edge *)y)->w;
}

int main(void) {
    int n, m, accepted = 0, total = 0; Edge edges[MAXE];
    if (scanf("%d %d", &n, &m) != 2 || n < 1 || n > MAXV || m < 0 || m > MAXE) return 1;
    for (int i = 0; i < m; i++)
        if (scanf("%d %d %d", &edges[i].u, &edges[i].v, &edges[i].w) != 3 ||
            edges[i].u < 0 || edges[i].u >= n || edges[i].v < 0 || edges[i].v >= n) return 1;
    for (int i = 0; i < n; i++) parent[i] = i, rankValue[i] = 0;
    qsort(edges, m, sizeof edges[0], compare);
    for (int i = 0; i < m && accepted < n - 1; i++)
        if (findSet(edges[i].u) != findSet(edges[i].v)) {
            unionSet(edges[i].u, edges[i].v); accepted++; total += edges[i].w;
            printf("%d - %d : %d\n", edges[i].u, edges[i].v, edges[i].w);
        }
    if (accepted != n - 1) puts("Graph is disconnected");
    else printf("MST cost = %d\n", total);
    return 0;
}
```

Complexity is `O(E log E)` for sorting plus near-linear DSU work; space is `O(V)` besides the edge array.

## Prim versus Kruskal

| Prim | Kruskal |
|---|---|
| Grows from a vertex | Processes globally sorted edges |
| Convenient for dense matrix graphs | Convenient for sparse edge lists |
| Maintains one growing component | Uses DSU to prevent cycles |

**Previous:** [Prim](10-prims-algorithm.md) · **Next:** [Applications and AI](12-graph-applications-and-ai.md) · **Unit index:** [README](README.md)
