# Minimum Genetic Mutation

| Field | Value |
|-------|-------|
| **LeetCode** | [#433. Minimum Genetic Mutation](https://leetcode.com/problems/minimum-genetic-mutation/) |
| **Difficulty** | Medium |
| **Topic** | Graphs |

## Intuition

Each gene string is a node, and two genes are connected if they differ by exactly one character. We need the shortest path from startGene to endGene, where each intermediate gene must be in the bank. This is a classic BFS shortest-path problem on an unweighted graph.

## Approach

1. Put all genes from the bank into a set for O(1) lookup.
2. Use BFS starting from startGene.
3. For each gene in the queue, try changing each of its 8 characters to each of the 4 possible bases (A, C, G, T).
4. If the mutated gene is in the bank and hasn't been visited, add it to the queue.
5. If we reach endGene, return the number of mutations (BFS level). If the queue empties, return -1.

## Pseudocode

```
function minMutation(startGene, endGene, bank):
    bankSet = set(bank)
    if endGene not in bankSet: return -1

    queue = [(startGene, 0)]
    visited = {startGene}

    while queue not empty:
        gene, mutations = queue.pop()
        if gene == endGene: return mutations

        for i in 0..7:
            for c in ['A', 'C', 'G', 'T']:
                if c == gene[i]: continue
                mutated = gene[:i] + c + gene[i+1:]
                if mutated in bankSet and mutated not in visited:
                    visited.add(mutated)
                    queue.append((mutated, mutations + 1))

    return -1
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(B * 8 * 4) | B = bank size; for each gene try 32 mutations |
| **Space** | O(B) | Visited set and queue bounded by bank size |

## Key Pattern Takeaway

> BFS finds the minimum number of single-character transformations between strings when all intermediates must belong to a valid set.

## Edge Cases

- endGene not in the bank -- return -1 immediately
- startGene equals endGene -- return 0
- No valid mutation path exists
- Bank contains startGene (doesn't matter, we start from it anyway)
