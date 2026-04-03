# Remove Nth Node From End of List

| Field | Value |
|-------|-------|
| **LeetCode** | [#19. Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) |
| **Difficulty** | Medium |
| **Topic** | Linked List |

## Intuition

To find the nth node from the end in one pass, use two pointers separated by exactly n nodes. When the fast pointer reaches the end, the slow pointer will be right before the node to remove. The gap between the two pointers acts like a ruler of length n sliding along the list.

## Approach

1. Create a dummy node pointing to head (handles removing the head itself).
2. Set both `fast` and `slow` to the dummy node.
3. Advance `fast` by n + 1 steps so there is a gap of n nodes between fast and slow.
4. Move both pointers one step at a time until `fast` reaches null.
5. `slow.next` is now the node to remove. Set `slow.next = slow.next.next`.
6. Return `dummy.next`.

## Pseudocode

```
function removeNthFromEnd(head, n):
    dummy = new ListNode(0)
    dummy.next = head
    fast = dummy
    slow = dummy

    // Advance fast by n + 1 steps
    for i from 0 to n:
        fast = fast.next

    // Move both until fast reaches end
    while fast != null:
        fast = fast.next
        slow = slow.next

    // Remove the target node
    slow.next = slow.next.next

    return dummy.next
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the list |
| **Space** | O(1) | Only two extra pointers |

## Key Pattern Takeaway

> Two pointers with a fixed gap of n nodes lets you find the nth-from-end position in a single pass without knowing the list length.

## Edge Cases

- Removing the head node (n equals list length)
- Removing the last node (n equals 1)
- List has only one node and n equals 1
- n equals the exact length of the list
