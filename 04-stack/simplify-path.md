# Simplify Path

| Field | Value |
|-------|-------|
| **LeetCode** | [#71. Simplify Path](https://leetcode.com/problems/simplify-path/) |
| **Difficulty** | Medium |
| **Topic** | Stack |

## Intuition

A Unix-style file path can have redundancies like double slashes, `.` (current dir), and `..` (parent dir). We split the path by `/`, then process each component: skip empty parts and `.`, pop the stack for `..`, and push valid directory names. The stack at the end represents the simplified path from root to destination.

## Approach

1. Split the path by `"/"` to get individual components.
2. Initialize an empty stack.
3. For each component:
   - If it's empty or `"."`, skip it (no-op).
   - If it's `".."`, pop the stack if non-empty (go to parent).
   - Otherwise, push the directory name onto the stack.
4. Join the stack elements with `"/"` and prepend `"/"` to form the canonical path.

## Pseudocode

```
function simplifyPath(path):
    parts = path.split("/")
    stack = []

    for part in parts:
        if part == "" or part == ".":
            continue
        else if part == "..":
            if stack is not empty:
                stack.pop()
        else:
            stack.push(part)

    return "/" + "/".join(stack)
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(n) | Splitting and iterating through the path |
| **Space** | O(n) | Stack stores directory names |

## Key Pattern Takeaway

> Use a stack to process path-like sequences where you may need to "undo" previous steps (like navigating to a parent directory with `..`).

## Edge Cases

- Root path `"/"` (stack is empty, return `"/"`)
- Multiple consecutive slashes `"///a///b"` (split produces empty strings, skip them)
- Going above root with `"/../"` (pop on empty stack is a no-op, stay at root)
- Path ending with a slash (no effect on the result)
- Path with only `.` and `..` components
