# Course Schedule

| Field | Value |
|-------|-------|
| **LeetCode** | [#207. Course Schedule](https://leetcode.com/problems/course-schedule/) |
| **Difficulty** | Medium |
| **Topic** | Graphs |

## Intuition

This is a cycle detection problem in a directed graph. Each course is a node, and each prerequisite is a directed edge. If there's a cycle, it's impossible to finish all courses (circular dependency). We can detect cycles using either DFS with coloring or BFS topological sort (Kahn's algorithm).

## Approach

1. Build an adjacency list from prerequisites.
2. Use Kahn's algorithm (BFS-based topological sort):
   - Compute in-degree for every node.
   - Add all nodes with in-degree 0 to a queue.
   - Process the queue: for each node, decrement in-degree of its neighbors. If a neighbor's in-degree becomes 0, add it to the queue.
3. If all nodes are processed (count == numCourses), return true; otherwise a cycle exists.

## Pseudocode

```
function canFinish(numCourses, prerequisites):
    graph = adjacency list from prerequisites
    inDegree = array of size numCourses, initialized to 0

    for each (course, prereq) in prerequisites:
        graph[prereq].add(course)
        inDegree[course] += 1

    queue = all courses where inDegree == 0
    count = 0

    while queue not empty:
        node = queue.pop()
        count += 1
        for neighbor in graph[node]:
            inDegree[neighbor] -= 1
            if inDegree[neighbor] == 0:
                queue.append(neighbor)

    return count == numCourses
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(V + E) | Process each node and edge once |
| **Space** | O(V + E) | Adjacency list and in-degree array |

## Key Pattern Takeaway

> Cycle detection in a directed graph can be solved with topological sort -- if the sort includes all nodes, there is no cycle.

## Edge Cases

- No prerequisites at all (always possible)
- Self-loop: course is its own prerequisite
- Two courses that are prerequisites of each other
- Disconnected components in the graph
