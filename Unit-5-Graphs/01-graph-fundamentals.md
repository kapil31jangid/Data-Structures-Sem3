# 01 - Graph Fundamentals

**Unit 5 · CEM2003C Data Structures** · [← Unit Index](README.md) · [Next: Terminology and Types →](02-graph-terminology-and-types.md)

## What is a graph?

A graph is a non-linear data structure made of a set of **vertices** (nodes) and a set of **edges** (links between nodes). It is written as:

`G = (V, E)`

where `V` is the set of vertices and `E` is the set of edges. Unlike a tree, a graph can contain cycles, multiple routes and disconnected components.

### Real-world analogy

Cities are vertices and roads are edges. If roads have directions, the graph is directed; if roads have distances or costs, it is weighted.

```mermaid
graph LR
    A((A)) --- B((B))
    A --- C((C))
    A --- D((D))
    B --- D
    C --- D
    B --- E((E))
    D --- E
```

For this example, `V = {A, B, C, D, E}` and there are **7** edges. The faculty slide says six in one place and lists seven later; the listed edge set is the consistent value.

## Why graphs are useful

Graphs represent road maps, computer networks, social connections, web links, dependencies, state spaces and relationships in an AI knowledge graph. The operation we need determines the representation and algorithm.

## Basic mathematical facts

- A simple undirected graph with `n` vertices has at most `n(n - 1)/2` edges.
- A simple directed graph with no self-loops has at most `n(n - 1)` directed edges.
- In an undirected graph, the sum of all vertex degrees is `2|E|` (handshaking lemma).
- In a directed graph, the sum of indegrees equals the sum of outdegrees equals `|E|`.

## Graph versus tree

| Feature | Graph | Tree |
|---|---|---|
| Cycles | May exist | Never exists |
| Connectivity | May be disconnected | Connected by definition |
| Edges for `n` vertices | Varies | Exactly `n - 1` |
| Two vertices | May have several paths | Exactly one simple path |

> **Exam point:** Every tree is a graph, but not every graph is a tree.

**Previous:** — · **Next:** [Terminology and Types](02-graph-terminology-and-types.md) · **Unit index:** [README](README.md)
