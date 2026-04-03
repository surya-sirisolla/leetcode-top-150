# Copy List with Random Pointer

| Field | Value |
|-------|-------|
| **LeetCode** | [#138. Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/) |
| **Difficulty** | Medium |
| **Topic** | Linked List |

## Intuition

The tricky part is that random pointers can point to any node in the list, including nodes we haven't created yet. We solve this by using a hash map that maps each original node to its copy. In the first pass we create all copies, and in the second pass we wire up the next and random pointers using the map.

## Approach

1. If the head is null, return null.
2. First pass: iterate through the original list and create a copy of each node. Store the mapping `original -> copy` in a hash map.
3. Second pass: iterate again. For each original node, set `map[node].next = map[node.next]` and `map[node].random = map[node.random]`.
4. Return `map[head]`.

## Pseudocode

```
function copyRandomList(head):
    if head == null:
        return null

    map = {}

    // First pass: create all copied nodes
    current = head
    while current != null:
        map[current] = new Node(current.val)
        current = current.next

    // Second pass: assign next and random pointers
    current = head
    while current != null:
        map[current].next = map.get(current.next, null)
        map[current].random = map.get(current.random, null)
        current = current.next

    return map[head]
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Two passes through the list, each O(n) |
| **Space** | O(n) | Hash map stores a copy for every node |

## Key Pattern Takeaway

> When cloning a graph/list with arbitrary pointers, use a hash map from original to copy so you can resolve any pointer in O(1).

## Edge Cases

- Empty list
- Single node with random pointing to itself
- Single node with random pointing to null
- All random pointers are null
- Random pointer forms a cycle
