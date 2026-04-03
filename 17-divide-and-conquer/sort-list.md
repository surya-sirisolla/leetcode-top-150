# Sort List

| Field | Value |
|-------|-------|
| **LeetCode** | [#148. Sort List](https://leetcode.com/problems/sort-list/) |
| **Difficulty** | Medium |
| **Topic** | Divide & Conquer |

## Intuition

Merge sort is the ideal sorting algorithm for linked lists because it doesn't need random access (unlike quicksort) and can achieve O(1) extra space. We split the list into two halves using the slow/fast pointer technique, recursively sort each half, then merge the two sorted halves back together.

## Approach

1. **Base case**: If the list is empty or has one node, it's already sorted.
2. **Split**: Use slow and fast pointers to find the middle of the list. Cut the list into two halves.
3. **Recurse**: Recursively sort the left half and the right half.
4. **Merge**: Merge the two sorted halves using a standard merge procedure with a dummy head.

## Pseudocode

```
function sortList(head):
    if head is null or head.next is null:
        return head

    // Find middle and split
    slow = head, fast = head.next
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    mid = slow.next
    slow.next = null  // cut the list

    left = sortList(head)
    right = sortList(mid)

    return merge(left, right)

function merge(l1, l2):
    dummy = new ListNode(0)
    curr = dummy
    while l1 and l2:
        if l1.val <= l2.val:
            curr.next = l1
            l1 = l1.next
        else:
            curr.next = l2
            l2 = l2.next
        curr = curr.next
    curr.next = l1 or l2
    return dummy.next
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n log n) | Standard merge sort: log n levels of recursion, O(n) merge work per level |
| **Space** | O(log n) | Recursion stack depth (O(1) extra space if done bottom-up iteratively) |

## Key Pattern Takeaway

> Merge sort on linked lists leverages the slow/fast pointer split and pointer-based merging, making it the go-to O(n log n) sort for lists.

## Edge Cases

- Empty list or single node: return as-is
- Already sorted list: merge still works correctly in O(n log n)
- All duplicate values: merge handles equal elements with stable ordering
- Two-node list: split into two singles, merge back
