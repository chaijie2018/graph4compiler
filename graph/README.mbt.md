# graph

## Introduction
This is a Moonbit-based graph library supporting graph editing, traversal, and shortest path algorithms.

## Usage
### Graph
Create a graph:
```moonbit
// directed is optional, default is true
let graph1: @graph.Graph[Int, Unit] = Graph::new()
```

Create graph from edges:
```moonbit
let edges = [(1, 2), (2, 3), (3, 4)]
let graph2: @graph.Graph[Int, Unit] = Graph::from_edges(edges.iter())

let edges_with_weights = [(1, 2, 1.5), (2, 3, 2.5)]
//let graph: @graph.Graph[Int, Float] = Graph::from_edges_with_weights(edges_with_weights.iter())
```

Add nodes & edges:
```moonbit
// weight is optional
//let node_a: @graph.NodeIndex = graph.add_node(weight=1)
//let node_b: @graph.NodeIndex = graph.add_node(weight=2)
//let edge: @graph.EdgeIndex = graph.add_edge(node_a, node_b, weight=2)
```

### DFS

Create a DFS object:
```moonbit
//let dfs = DFS::new(graph, start_node)
```

Create a PostOrder DFS object:
```moonbit
//let post_dfs = PostOrderDFS::new(graph, start_node)
```

Get the next node in the DFS traversal:
```moonbit
//let next_node = dfs.next()
```

### BFS
Create a BFS object:
```moonbit
//let bfs = BFS::new(graph, start_node)
```

Get the next node in the BFS traversal:
```moonbit
//let next_node = bfs.next()
```

### Topological
Create a Topo object:
```moonbit
//let topo = Topo::new(graph)
```

Get the next node in the topological order:
```moonbit
//let next_node = topo.next()
```

### LCA
Create a LCA object:
```moonbit
//let lca = LCA::new(graph, root_node)
```

Find the lowest common ancestor of two nodes:
```moonbit
//let ancestor = lca.lca(node_a, node_b)
```
