# Merge Two Sorted Lists

| Field | Value |
|-------|-------|
| **LeetCode** | [#21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) |
| **Difficulty** | Easy |
| **Topic** | Linked List |

## Intuition

Since both lists are already sorted, we can build a merged list by always picking the smaller of the two current heads. This is exactly the merge step from merge sort. We use a dummy node to avoid special-casing the first element.

## Approach

1. Create a dummy head node and a `current` pointer.
2. While both lists have nodes, compare their values.
3. Attach the smaller node to `current.next` and advance that list's pointer.
4. Advance `current` to the newly attached node.
5. When one list is exhausted, attach the remaining nodes of the other list.
6. Return `dummy.next`.

## Pseudocode

```
function mergeTwoLists(l1, l2):
    dummy = new ListNode(0)
    current = dummy

    while l1 != null and l2 != null:
        if l1.val <= l2.val:
            current.next = l1
            l1 = l1.next
        else:
            current.next = l2
            l2 = l2.next
        current = current.next

    current.next = l1 if l1 != null else l2
    return dummy.next
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(m + n) | Each node from both lists is visited exactly once |
| **Space** | O(1) | We reuse existing nodes, only using a constant number of pointers |

## Key Pattern Takeaway

> The merge step of merge sort applied to linked lists: compare heads, attach the smaller, advance, and append the remainder.

## Edge Cases

- One or both lists are empty
- All elements of one list are smaller than the other
- Lists with duplicate values
- Lists of very different lengths
