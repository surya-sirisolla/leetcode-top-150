# Rotate List

| Field | Value |
|-------|-------|
| **LeetCode** | [#61. Rotate List](https://leetcode.com/problems/rotate-list/) |
| **Difficulty** | Medium |
| **Topic** | Linked List |

## Intuition

Rotating a list right by k places means taking the last k nodes and moving them to the front. We can achieve this by connecting the tail to the head (making it circular), then breaking the circle at the right position. Since k can be larger than the list length, we use k % length to find the effective rotation.

## Approach

1. If head is null or k is 0, return head.
2. Find the length of the list and get a reference to the tail node.
3. Compute effective rotation: `k = k % length`. If k is 0, return head (no rotation needed).
4. Connect tail to head to form a circular list.
5. Move to the node at position `length - k` from the head (the new tail).
6. The next node becomes the new head. Break the circle.
7. Return new head.

## Pseudocode

```
function rotateRight(head, k):
    if head == null or head.next == null or k == 0:
        return head

    // Find length and tail
    length = 1
    tail = head
    while tail.next != null:
        tail = tail.next
        length += 1

    k = k % length
    if k == 0:
        return head

    // Make circular
    tail.next = head

    // Find new tail (length - k steps from head)
    newTail = head
    for i from 1 to length - k - 1:
        newTail = newTail.next

    newHead = newTail.next
    newTail.next = null

    return newHead
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | One pass to find length, another partial pass to find the split point |
| **Space** | O(1) | Only a few pointers used |

## Key Pattern Takeaway

> To rotate a linked list, make it circular, then break the circle at the correct position determined by `length - k % length`.

## Edge Cases

- k is 0 or a multiple of the list length (no rotation)
- k is greater than the list length
- Single node list
- Empty list
