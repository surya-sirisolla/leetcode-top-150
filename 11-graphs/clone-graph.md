# Clone Graph

| Field | Value |
|-------|-------|
| **LeetCode** | [#133. Clone Graph](https://leetcode.com/problems/clone-graph/) |
| **Difficulty** | Medium |
| **Topic** | Graphs |

## Intuition

To deep-copy a graph, we need to create a new node for every original node and replicate every edge. The challenge is avoiding infinite loops in cyclic graphs. We solve this by keeping a hashmap of {original node -> cloned node}. If we've already cloned a node, we return the existing clone instead of creating a duplicate.

## Approach

1. Start DFS/BFS from the given node.
2. Create a clone of the current node and store it in a hashmap.
3. For each neighbor of the current node:
   - If the neighbor hasn't been cloned yet, recursively clone it.
   - Add the cloned neighbor to the current clone's neighbor list.
4. Return the clone of the starting node.

## Pseudocode

```
function cloneGraph(node):
    if node is null: return null
    visited = {}   // original -> clone mapping
    return dfs(node, visited)

function dfs(node, visited):
    if node in visited:
        return visited[node]

    clone = new Node(node.val)
    visited[node] = clone

    for neighbor in node.neighbors:
        clone.neighbors.append(dfs(neighbor, visited))

    return clone
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(V + E) | Visit every node and edge once |
| **Space** | O(V) | Hashmap stores one entry per node, plus recursion stack |

## Key Pattern Takeaway

> Use a hashmap to map original objects to their clones so you handle cycles and avoid duplicating nodes.

## Edge Cases

- Null input node
- Single node with no neighbors
- Single node with a self-loop
- Fully connected graph (every node connects to every other)
