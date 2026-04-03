# Course Schedule II

| Field | Value |
|-------|-------|
| **LeetCode** | [#210. Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) |
| **Difficulty** | Medium |
| **Topic** | Graphs |

## Intuition

This is the same cycle detection problem as Course Schedule, but now we need to return the actual ordering. We use topological sort (Kahn's algorithm) and record the order in which nodes are processed. If a valid topological order exists (no cycle), we return it; otherwise we return an empty array.

## Approach

1. Build an adjacency list and compute in-degrees for all courses.
2. Initialize a queue with all courses having in-degree 0.
3. Process the queue: dequeue a course, add it to the result order, and decrement in-degrees of its neighbors. Enqueue neighbors that reach in-degree 0.
4. If the result contains all courses, return it; otherwise return an empty array (cycle detected).

## Pseudocode

```
function findOrder(numCourses, prerequisites):
    graph = adjacency list
    inDegree = array of size numCourses, init to 0

    for each (course, prereq) in prerequisites:
        graph[prereq].add(course)
        inDegree[course] += 1

    queue = all courses where inDegree == 0
    order = []

    while queue not empty:
        node = queue.pop()
        order.append(node)
        for neighbor in graph[node]:
            inDegree[neighbor] -= 1
            if inDegree[neighbor] == 0:
                queue.append(neighbor)

    if len(order) == numCourses:
        return order
    return []
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(V + E) | Each node and edge processed once |
| **Space** | O(V + E) | Adjacency list, in-degree array, and result array |

## Key Pattern Takeaway

> Kahn's algorithm (BFS topological sort) naturally produces a valid ordering while simultaneously detecting cycles.

## Edge Cases

- No prerequisites -- return any valid order (0, 1, 2, ...)
- Cycle exists -- return empty array
- Single course with no prerequisites
- Multiple valid orderings exist (any one is acceptable)
