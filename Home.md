# ngraph-lib

The ngraph-lib is my effort to create an easy-to-use graph algorithm library in Java. At work, I've encountered a variety of scenarios where I needed to implement Depth-First Search (DFS) on very large datasets. Beyond computational challenges, I found that memory usage can grow significantly. Therefore, this library aims to return a stream of data whenever possible, rather than a static list, array, or map.

## Feature Matrix
| Feature   | Single Thread  | Multi-Thread | Streamed | Stable |
|-----------|:--------------:|:------------:|:--------:|:-------:|
| DFS       |  ✅ Supported     |  ✅ Supported   |  😀 Yes    |  😞 No    |
| BFS       |  ❌ Unsupported   |  ❌ Unsupported   |  😞 No    |  😞 No    |

