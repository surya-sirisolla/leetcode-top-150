# Partition List

| Field | Value |
|-------|-------|
| **LeetCode** | [#86. Partition List](https://leetcode.com/problems/partition-list/) |
| **Difficulty** | Medium |
| **Topic** | Linked List |

## Intuition

We need to rearrange nodes so all nodes with values less than x come before nodes with values greater than or equal to x, while preserving the original relative order. The simplest approach is to split the list into two separate lists -- one for nodes less than x and one for the rest -- then concatenate them.

## Approach

1. Create two dummy nodes: `beforeHead` (for nodes < x) and `afterHead` (for nodes >= x).
2. Use two pointers `before` and `after` to build these two lists.
3. Traverse the original list. For each node, append it to the appropriate list.
4. Connect the tail of the "before" list to the head of the "after" list.
5. Set the tail of the "after" list to null to terminate the merged list.
6. Return `beforeHead.next`.

## Pseudocode

```
function partition(head, x):
    beforeHead = new ListNode(0)
    afterHead = new ListNode(0)
    before = beforeHead
    after = afterHead

    while head != null:
        if head.val < x:
            before.next = head
            before = before.next
        else:
            after.next = head
            after = after.next
        head = head.next

    after.next = null          // Terminate the after list
    before.next = afterHead.next  // Connect before list to after list

    return beforeHead.next
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the list |
| **Space** | O(1) | We reuse existing nodes, only creating two dummy nodes |

## Key Pattern Takeaway

> Split a linked list into two sublists based on a condition using two dummy heads, then concatenate them to maintain relative order.

## Edge Cases

- All nodes are less than x (after list is empty)
- All nodes are greater than or equal to x (before list is empty)
- Empty list
- Single node list
- x is smaller than all values or larger than all values
