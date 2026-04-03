# Reverse Linked List II

| Field | Value |
|-------|-------|
| **LeetCode** | [#92. Reverse Linked List II](https://leetcode.com/problems/reverse-linked-list-ii/) |
| **Difficulty** | Medium |
| **Topic** | Linked List |

## Intuition

We need to reverse only the sublist between positions `left` and `right`. The idea is to navigate to the node just before the `left` position, then repeatedly take the node after the current sublist tail and insert it right after the `pre` node. This "pull and insert at front" approach reverses the sublist in place without needing extra space.

## Approach

1. Create a dummy node pointing to head to handle the case where `left = 1`.
2. Move a pointer `pre` to the node just before position `left`.
3. Let `cur` be the node at position `left` (this will become the tail of the reversed sublist).
4. For each position from `left` to `right - 1`, take `cur.next`, remove it, and insert it right after `pre`.
5. Return `dummy.next`.

## Pseudocode

```
function reverseBetween(head, left, right):
    dummy = new ListNode(0)
    dummy.next = head
    pre = dummy

    // Move pre to the node before position left
    for i from 1 to left - 1:
        pre = pre.next

    cur = pre.next

    // Reverse by pulling nodes and inserting after pre
    for i from 0 to (right - left - 1):
        temp = cur.next
        cur.next = temp.next
        temp.next = pre.next
        pre.next = temp

    return dummy.next
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Single pass through the list |
| **Space** | O(1) | Only a constant number of pointers used |

## Key Pattern Takeaway

> To reverse a sublist in place, anchor at the node before the sublist and repeatedly move the next node to the front of the reversed section.

## Edge Cases

- `left == right` (no reversal needed)
- `left == 1` (reversal starts at head)
- Entire list needs reversal (`left = 1, right = n`)
- List has only one node
