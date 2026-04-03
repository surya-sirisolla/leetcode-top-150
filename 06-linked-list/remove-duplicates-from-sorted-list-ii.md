# Remove Duplicates from Sorted List II

| Field | Value |
|-------|-------|
| **LeetCode** | [#82. Remove Duplicates from Sorted List II](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/) |
| **Difficulty** | Medium |
| **Topic** | Linked List |

## Intuition

Since the list is sorted, duplicates are always adjacent. We maintain a pointer `prev` that always points to the last confirmed unique node. When we detect a group of duplicates (current value equals next value), we skip the entire group. If a node is unique, we attach it to `prev` and advance.

## Approach

1. Create a dummy node pointing to head (the head itself might be a duplicate).
2. Set `prev` to dummy.
3. Set `cur` to head.
4. While `cur` is not null:
   - If `cur.next` exists and `cur.val == cur.next.val`, skip all nodes with this value by advancing `cur`. Then set `prev.next = cur.next` to remove the entire duplicate group.
   - Otherwise, `cur` is unique, so advance `prev` to `cur`.
5. Advance `cur` to `cur.next`.
6. Return `dummy.next`.

## Pseudocode

```
function deleteDuplicates(head):
    dummy = new ListNode(0)
    dummy.next = head
    prev = dummy
    cur = head

    while cur != null:
        // Skip all nodes with duplicate values
        if cur.next != null and cur.val == cur.next.val:
            while cur.next != null and cur.val == cur.next.val:
                cur = cur.next
            prev.next = cur.next  // Remove entire duplicate group
        else:
            prev = prev.next     // cur is unique, advance prev

        cur = cur.next

    return dummy.next
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each node is visited at most twice |
| **Space** | O(1) | Only constant extra pointers |

## Key Pattern Takeaway

> Use a dummy node and a `prev` pointer to safely skip entire groups of duplicates in a sorted list by detecting when adjacent values match.

## Edge Cases

- All nodes have the same value (entire list removed)
- No duplicates exist
- Duplicates at the head of the list
- Duplicates at the tail of the list
- Empty list or single node
