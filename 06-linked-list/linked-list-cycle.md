# Linked List Cycle

| Field | Value |
|-------|-------|
| **LeetCode** | [#141. Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) |
| **Difficulty** | Easy |
| **Topic** | Linked List |

## Intuition

Use two pointers moving at different speeds (slow moves 1 step, fast moves 2 steps). If there is a cycle, the fast pointer will eventually catch up to the slow pointer inside the cycle, just like a faster runner lapping a slower runner on a circular track. If there is no cycle, the fast pointer will reach the end of the list.

## Approach

1. Initialize two pointers, `slow` and `fast`, both starting at the head.
2. Move `slow` one step and `fast` two steps in each iteration.
3. If `fast` or `fast.next` becomes null, there is no cycle -- return false.
4. If `slow` and `fast` meet (point to the same node), a cycle exists -- return true.

## Pseudocode

```
function hasCycle(head):
    slow = head
    fast = head

    while fast != null and fast.next != null:
        slow = slow.next
        fast = fast.next.next

        if slow == fast:
            return true

    return false
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each node is visited at most twice before the pointers meet |
| **Space** | O(1) | Only two pointers used regardless of list size |

## Key Pattern Takeaway

> Floyd's Tortoise and Hare algorithm detects cycles in O(1) space by using two pointers moving at different speeds.

## Edge Cases

- Empty list (head is null) -- return false
- Single node with no cycle -- return false
- Single node pointing to itself -- return true
- Cycle starting at the head node
