# Reverse Nodes in k-Group

| Field | Value |
|-------|-------|
| **LeetCode** | [#25. Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) |
| **Difficulty** | Hard |
| **Topic** | Linked List |

## Intuition

We process the list in chunks of k nodes. For each chunk, we first check if there are at least k nodes remaining. If yes, we reverse those k nodes in place. If fewer than k nodes remain, we leave them as is. The key is maintaining proper pointers between the end of one reversed group and the start of the next.

## Approach

1. Create a dummy node before head. Let `groupPrev` point to the node before the current group.
2. Check if there are k nodes ahead. If not, we are done.
3. Reverse the next k nodes using standard linked list reversal.
4. Connect the previous group's tail to the new head of the reversed group.
5. Update `groupPrev` to the tail of the just-reversed group (which was the original first node of the group).
6. Repeat until fewer than k nodes remain.

## Pseudocode

```
function reverseKGroup(head, k):
    dummy = new ListNode(0)
    dummy.next = head
    groupPrev = dummy

    while true:
        // Check if k nodes exist
        kth = getKthNode(groupPrev, k)
        if kth == null:
            break

        groupNext = kth.next
        // Reverse the group
        prev = groupNext
        cur = groupPrev.next
        while cur != groupNext:
            temp = cur.next
            cur.next = prev
            prev = cur
            cur = temp

        // Connect with previous part
        temp = groupPrev.next
        groupPrev.next = kth
        groupPrev = temp

    return dummy.next

function getKthNode(node, k):
    while node != null and k > 0:
        node = node.next
        k -= 1
    return node
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each node is visited a constant number of times |
| **Space** | O(1) | Only pointer manipulations, no extra data structures |

## Key Pattern Takeaway

> Break the list into groups of k, reverse each group independently, and carefully reconnect the groups using a dummy node and group boundary tracking.

## Edge Cases

- k equals 1 (no reversal needed)
- k equals the length of the list (reverse entire list)
- k is greater than the list length (return list unchanged)
- List length is not a multiple of k (last partial group stays as is)
- Single node list
