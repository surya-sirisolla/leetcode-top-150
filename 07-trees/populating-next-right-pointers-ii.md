# Populating Next Right Pointers in Each Node II

| Field | Value |
|-------|-------|
| **LeetCode** | [#117. Populating Next Right Pointers in Each Node II](https://leetcode.com/problems/populating-next-right-pointers-in-each-node-ii/) |
| **Difficulty** | Medium |
| **Topic** | Trees |

## Intuition

We need to connect each node to its next right neighbor at the same level. Unlike problem 116, this tree may not be perfect, so we cannot rely on structure. We use the already-established next pointers of the current level to traverse and link the children on the next level, using a dummy head node to track the start of each new level.

## Approach

1. Start at the root. Process one level at a time.
2. Use a dummy node to build a linked list of the next level's children.
3. Traverse the current level using next pointers.
4. For each node, if it has a left child, append it to the next-level linked list. Same for right child.
5. Move to the next level (dummy.next) and repeat until no more levels.

## Pseudocode

```
function connect(root):
    current = root
    while current is not null:
        dummy = new Node(0)
        tail = dummy
        while current is not null:
            if current.left:
                tail.next = current.left
                tail = tail.next
            if current.right:
                tail.next = current.right
                tail = tail.next
            current = current.next
        current = dummy.next
    return root
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each node is visited exactly once |
| **Space** | O(1) | Only uses pointers, no queue or recursion stack |

## Key Pattern Takeaway

> Use already-established next pointers on the current level to iterate, and a dummy head to build the next level's linked list in O(1) space.

## Edge Cases

- Empty tree
- Single node (no next pointers to set)
- Unbalanced tree where some nodes have only one child
- Tree where a node's next right neighbor is not a sibling
