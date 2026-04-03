# Add Two Numbers

| Field | Value |
|-------|-------|
| **LeetCode** | [#2. Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) |
| **Difficulty** | Medium |
| **Topic** | Linked List |

## Intuition

The two numbers are stored in reverse order in linked lists, meaning the head of each list is the ones digit. This is convenient because addition naturally starts from the least significant digit. We traverse both lists simultaneously, adding corresponding digits along with any carry, and build the result list node by node.

## Approach

1. Create a dummy head node to simplify result list construction.
2. Initialize a `carry` variable to 0.
3. Traverse both lists simultaneously. For each position, compute `sum = val1 + val2 + carry`.
4. Create a new node with value `sum % 10` and update `carry = sum / 10`.
5. Move to the next nodes in both lists (treat null nodes as 0).
6. After both lists are exhausted, if carry is still 1, append one more node.
7. Return `dummy.next`.

## Pseudocode

```
function addTwoNumbers(l1, l2):
    dummy = new ListNode(0)
    current = dummy
    carry = 0

    while l1 != null or l2 != null or carry != 0:
        val1 = l1.val if l1 else 0
        val2 = l2.val if l2 else 0
        sum = val1 + val2 + carry
        carry = sum / 10
        current.next = new ListNode(sum % 10)
        current = current.next
        l1 = l1.next if l1 else null
        l2 = l2.next if l2 else null

    return dummy.next
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(max(m, n)) | We traverse both lists once where m and n are their lengths |
| **Space** | O(max(m, n)) | The result list has at most max(m, n) + 1 nodes |

## Key Pattern Takeaway

> Use a dummy head node to simplify linked list construction and handle carry propagation just like elementary school addition.

## Edge Cases

- Lists of different lengths (e.g., 1->2 and 1->2->3)
- Final carry producing an extra digit (e.g., 999 + 1 = 1000)
- One or both lists are empty
- Both lists represent zero (0 + 0 = 0)
