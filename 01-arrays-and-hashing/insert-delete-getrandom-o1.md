# Insert Delete GetRandom O(1)

| Field | Value |
|-------|-------|
| **LeetCode** | [#380. Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) |
| **Difficulty** | Medium |
| **Topic** | Arrays & Hashing |

## Intuition

We need O(1) insert, remove, and getRandom. A hash map gives O(1) lookup but not random access. A dynamic array gives O(1) random access but not O(1) removal by value. Combine both: store values in an array and map each value to its index. To delete, swap the target with the last element, then pop the last element.

## Approach

1. Maintain a list `vals` and a hash map `idxMap` mapping value to its index in `vals`.
2. **Insert**: If value exists, return false. Otherwise, append to `vals` and record index in `idxMap`.
3. **Remove**: If value does not exist, return false. Swap it with the last element in `vals`, update the swapped element's index in `idxMap`, pop the last element, and delete the removed value from `idxMap`.
4. **GetRandom**: Return `vals[random index]`.

## Pseudocode

```
class RandomizedSet:
    vals = []
    idxMap = {}

    function insert(val):
        if val in idxMap: return false
        idxMap[val] = len(vals)
        vals.append(val)
        return true

    function remove(val):
        if val not in idxMap: return false
        idx = idxMap[val]
        lastVal = vals[-1]
        vals[idx] = lastVal
        idxMap[lastVal] = idx
        vals.pop()
        delete idxMap[val]
        return true

    function getRandom():
        return vals[randomInt(0, len(vals) - 1)]
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(1) | Each operation is constant time |
| **Space** | O(n) | Storing n elements in array + map |

## Key Pattern Takeaway

> Combine a hash map (for O(1) lookup) with a dynamic array (for O(1) random access), using swap-with-last for O(1) deletion.

## Edge Cases

- Inserting a duplicate value
- Removing a value that does not exist
- GetRandom when only one element exists
- Remove then insert the same value
