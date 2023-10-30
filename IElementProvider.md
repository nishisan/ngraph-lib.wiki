# IElementProvider Interface
The `IElementProvider` interface offers methods that allow a graph to add or retrieve edges and vertices. The key concept behind the `ElementProvider` is to store data in a persistence layer, rather than loading all edges and vertices into memory. This enables the graph to dynamically fetch data from the provider as needed. You're free to implement your own `IElementProvider` using any database you prefer, such as MongoDB, ArangoDB, MariaDB, and so on.

