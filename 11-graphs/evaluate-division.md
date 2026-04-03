# Evaluate Division

| Field | Value |
|-------|-------|
| **LeetCode** | [#399. Evaluate Division](https://leetcode.com/problems/evaluate-division/) |
| **Difficulty** | Medium |
| **Topic** | Graphs |

## Intuition

If a / b = 2.0, that's an edge from a to b with weight 2.0 and from b to a with weight 0.5. To evaluate a / c, we need to find a path from a to c in this weighted graph and multiply all the edge weights along the way. If no path exists, the answer is -1.0.

## Approach

1. Build a weighted directed graph: for each equation a / b = val, add edge a->b with weight val and b->a with weight 1/val.
2. For each query (src, dst):
   - If either variable doesn't exist in the graph, return -1.0.
   - Run BFS/DFS from src to dst, multiplying edge weights along the path.
   - If dst is reached, return the accumulated product; otherwise return -1.0.

## Pseudocode

```
function calcEquation(equations, values, queries):
    graph = defaultdict(dict)
    for (a, b), val in zip(equations, values):
        graph[a][b] = val
        graph[b][a] = 1.0 / val

    results = []
    for src, dst in queries:
        if src not in graph or dst not in graph:
            results.append(-1.0)
        else:
            results.append(bfs(graph, src, dst))
    return results

function bfs(graph, src, dst):
    queue = [(src, 1.0)]
    visited = {src}
    while queue not empty:
        node, product = queue.pop()
        if node == dst: return product
        for neighbor, weight in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, product * weight))
    return -1.0
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(Q * (V + E)) | Each query does a BFS over the graph |
| **Space** | O(V + E) | Storing the adjacency list and visited set |

## Key Pattern Takeaway

> Model division relationships as a weighted directed graph and use graph traversal to compute transitive ratios.

## Edge Cases

- Query variable not present in any equation
- Querying a variable divided by itself (answer is 1.0)
- Disconnected components -- no path between variables
- Chains of divisions: a/b, b/c, query a/c
