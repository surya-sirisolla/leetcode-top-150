# Integer to Roman

| Field | Value |
|-------|-------|
| **LeetCode** | [#12. Integer to Roman](https://leetcode.com/problems/integer-to-roman/) |
| **Difficulty** | Medium |
| **Topic** | Strings & Greedy |

## Intuition

Roman numerals are built greedily from the largest value to the smallest. We define all possible symbols including the subtractive combinations (like CM=900, CD=400, XC=90, etc.) in descending order, then repeatedly subtract the largest fitting value and append its symbol.

## Approach

1. Create a list of value-symbol pairs in descending order: (1000,"M"), (900,"CM"), (500,"D"), (400,"CD"), (100,"C"), (90,"XC"), (50,"L"), (40,"XL"), (10,"X"), (9,"IX"), (5,"V"), (4,"IV"), (1,"I").
2. Initialize an empty result string.
3. For each (value, symbol) pair, while `num >= value`, subtract value from num and append the symbol.
4. Return the result string.

## Pseudocode

```
function intToRoman(num):
    pairs = [(1000,"M"), (900,"CM"), (500,"D"), (400,"CD"),
             (100,"C"), (90,"XC"), (50,"L"), (40,"XL"),
             (10,"X"), (9,"IX"), (5,"V"), (4,"IV"), (1,"I")]
    result = ""

    for (value, symbol) in pairs:
        while num >= value:
            result += symbol
            num -= value

    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(1) | The number of symbols is bounded (max ~15 characters for 3999) |
| **Space** | O(1) | Output string is bounded in length |

## Key Pattern Takeaway

> Greedy subtraction with a pre-built descending table of values handles numeral/currency conversion problems elegantly.

## Edge Cases

- num = 1 (simplest case, returns "I")
- num = 3999 (maximum valid input, "MMMCMXCIX")
- Numbers requiring subtractive notation like 4, 9, 40, 90, 400, 900
