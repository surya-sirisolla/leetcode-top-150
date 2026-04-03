# Merge k Sorted Lists

| Field | Value |
|-------|-------|
| **LeetCode** | [#23. Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) |
| **Difficulty** | Hard |
| **Topic** | Divide & Conquer |

## Intuition

Instead of merging all k lists one by one (which is slow), we use divide and conquer: pair up the lists and merge each pair, then repeat until only one list remains. This is exactly like merge sort but applied to a collection of sorted lists. Each round halves the number of lists, and each round does O(n) total merge work.

## Approach

1. If the list of lists is empty, return null.
2. Repeatedly merge lists in pairs: merge list[0] with list[1], list[2] with list[3], etc.
3. After each round, the number of lists is halved.
4. Continue until only one merged list remains.
5. Use the standard two-list merge as the building block.

## Pseudocode

```
function mergeKLists(lists):
    if lists is empty:
        return null

    while lists.length > 1:
        merged = []
        for i from 0 to lists.length - 1, step 2:
            l1 = lists[i]
            l2 = lists[i + 1] if i + 1 < lists.length else null
            merged.append(mergeTwoLists(l1, l2))
        lists = merged

    return lists[0]

function mergeTwoLists(l1, l2):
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
| **Time** | O(n log k) | log k rounds of merging, each round processes all n nodes total |
| **Space** | O(1) | Merging is done in-place with pointer manipulation (O(log k) if using recursion) |

## Key Pattern Takeaway

> Merging k sorted sequences efficiently uses divide and conquer (or a min-heap) to reduce the problem from O(nk) to O(n log k).

## Edge Cases

- Empty input list: return null
- List contains empty lists (null entries): merge should handle nulls gracefully
- k = 1: return the single list as-is
- All lists have only one element: degenerates to sorting k elements
