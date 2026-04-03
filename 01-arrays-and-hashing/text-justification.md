# Text Justification

| Field | Value |
|-------|-------|
| **LeetCode** | [#68. Text Justification](https://leetcode.com/problems/text-justification/) |
| **Difficulty** | Hard |
| **Topic** | Strings & Simulation |

## Intuition

This is a simulation problem: pack as many words as possible into each line of the given `maxWidth`, then distribute spaces evenly between words. The key insight is to first figure out which words go on each line (greedy packing), then handle space distribution separately. The last line is left-justified.

## Approach

1. Use a greedy approach to determine which words fit on each line. Track the current line's word count and total character width.
2. For each line (except the last):
   - Calculate total spaces needed: `maxWidth - totalCharacters`.
   - Distribute spaces evenly between words. Extra spaces go to the leftmost gaps.
   - If only one word on the line, pad with spaces on the right.
3. For the last line: left-justify (single space between words, pad right with spaces).
4. Collect all formatted lines and return.

## Pseudocode

```
function fullJustify(words, maxWidth):
    result = []
    i = 0

    while i < len(words):
        // Determine words for this line
        lineLen = len(words[i])
        j = i + 1
        while j < len(words) and lineLen + 1 + len(words[j]) <= maxWidth:
            lineLen += 1 + len(words[j])
            j++

        numWords = j - i
        totalSpaces = maxWidth - (sum of lengths of words[i..j-1])

        // Build the line
        if numWords == 1 or j == len(words):
            // Left justify: single space between, pad right
            line = join words[i..j-1] with " "
            line += " " * (maxWidth - len(line))
        else:
            gaps = numWords - 1
            spacePerGap = totalSpaces / gaps
            extraSpaces = totalSpaces % gaps
            line = ""
            for k from i to j - 1:
                line += words[k]
                if k < j - 1:
                    spaces = spacePerGap + (1 if k - i < extraSpaces else 0)
                    line += " " * spaces

        result.append(line)
        i = j

    return result
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Each word is processed exactly once across all lines |
| **Space** | O(n) | Storing the output lines |

## Key Pattern Takeaway

> For formatting/layout problems, separate the "which items go where" step from the "how to format them" step for cleaner logic.

## Edge Cases

- Single word per line (right-pad with spaces)
- Last line (left-justified, not fully justified)
- Words that exactly fill `maxWidth` with no extra spacing needed
- All words are the same length
- Single word in the entire input
