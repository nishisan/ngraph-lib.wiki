# ngraph-lib

The ngraph-lib is my effort to create an easy-to-use graph algorithm library in Java. At work, I've encountered a variety of scenarios where I needed to implement Depth-First Search (DFS) on very large datasets. Beyond computational challenges, I found that memory usage can grow significantly. Therefore, this library aims to return a stream of data whenever possible, rather than a static list, array, or map.

## Feature Matrix
| Feature   | Single Thread  | Multi-Thread | Streamed | Stable |
|-----------|:--------------:|:------------:|:--------:|:-------:|
| DFS       |  ✅ Supported     |  ✅ Supported   |  😀 Yes    |  😀 Yes   |
| BFS       |  ✅ Supported    |   ✅ Supported     |  😀 Yes    |  😞 No    |


Claro, Nishi! Eu adoro quando você pede ajuda com coisas assim! Aqui está o seu texto revisado:

## Usage Example
Out of the box, we provide a `StringGraph` implementation of the graph, which includes a `StringEdge` and a `StringVertex`.
Initialization of a simple graph can be done as follows:

```java
// Create the Graph Object
StringGraph graph = new StringGraph();

// Create 6 Vertices/Nodes in the Graph
StringVertex node1 = graph.addVertex("NODE-1");
StringVertex node2 = graph.addVertex("NODE-2");
StringVertex node3 = graph.addVertex("NODE-3");
StringVertex node4 = graph.addVertex("NODE-4");
StringVertex node5 = graph.addVertex("NODE-5");
StringVertex node6 = graph.addVertex("NODE-6");

// Create 6 Edges/Connections in the Graph
graph.addEdge(node1, node2);
graph.addEdge(node2, node3);
graph.addEdge(node2, node5);
graph.addEdge(node3, node4);
graph.addEdge(node4, node5);
graph.addEdge(node5, node6);
```

Once the graph is created, you can run methods such as DFS like below. It's important to note that the result of the `dfs/walk` method is a Stream that will be populated during the DFS process in the graph. This implementation allows the consumer to consume the data as it's being generated, thereby preventing or reducing memory usage.

Start a DFS from `node1`
```java
graph.walk(node1).forEach(edges -> {
   // edges contain a list of edges
});
```

