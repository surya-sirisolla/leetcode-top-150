# Letter Combinations of a Phone Number

| Field | Value |
|-------|-------|
| **LeetCode** | [#17. Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) |
| **Difficulty** | Medium |
| **Topic** | Backtracking |

## Intuition

Each digit maps to a set of letters (like on a phone keypad). For each digit, we pick one letter and move to the next digit. This forms a decision tree where each level corresponds to a digit and each branch is a letter choice. We explore all paths using backtracking to generate every combination.

## Approach

1. Create a mapping of digit to letters (e.g., '2' -> "abc", '3' -> "def").
2. Use backtracking: at each step, pick one letter for the current digit, add it to the current combination, and recurse to the next digit.
3. When the combination length equals the input length, add it to results.
4. Backtrack by removing the last character and trying the next letter.

## Pseudocode

```
function letterCombinations(digits):
    if digits is empty: return []
    phoneMap = {'2': "abc", '3': "def", '4': "ghi", '5': "jkl",
                '6': "mno", '7': "pqrs", '8': "tuv", '9': "wxyz"}
    result = []
    backtrack(digits, 0, [], result, phoneMap)
    return result

function backtrack(digits, index, current, result, phoneMap):
    if index == len(digits):
        result.append("".join(current))
        return

    for letter in phoneMap[digits[index]]:
        current.append(letter)
        backtrack(digits, index + 1, current, result, phoneMap)
        current.pop()
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(4^n) | Each digit maps to at most 4 letters; n = number of digits |
| **Space** | O(n) | Recursion depth equals number of digits |

## Key Pattern Takeaway

> When each position has independent choices from a fixed set, use backtracking to enumerate all combinations.

## Edge Cases

- Empty input string -- return empty list
- Single digit input
- Digits 7 and 9 have 4 letters instead of 3
- Input contains only one unique digit repeated
