# DSA Interview Preparation

LeetCode Top 150 Interview Questions — structured notes for revision and interviews.

## Purpose

This repo is a **personal knowledge base** for DSA interview prep. Each problem has a clean markdown note covering intuition, approach, complexity, and the key pattern — designed for quick revision, not just code dumps.

## Structure

Problems are grouped by **pattern/topic**, not difficulty:

| # | Topic | Folder | Count |
|---|-------|--------|-------|
| 01 | Arrays & Hashing | [`01-arrays-and-hashing/`](01-arrays-and-hashing/) | 32 |
| 02 | Two Pointers | [`02-two-pointers/`](02-two-pointers/) | 5 |
| 03 | Sliding Window | [`03-sliding-window/`](03-sliding-window/) | 5 |
| 04 | Stack | [`04-stack/`](04-stack/) | 5 |
| 05 | Binary Search | [`05-binary-search/`](05-binary-search/) | 7 |
| 06 | Linked List | [`06-linked-list/`](06-linked-list/) | 11 |
| 07 | Trees | [`07-trees/`](07-trees/) | 21 |
| 08 | Tries | [`08-tries/`](08-tries/) | 3 |
| 09 | Backtracking | [`09-backtracking/`](09-backtracking/) | 7 |
| 10 | Heap / Priority Queue | [`10-heap-priority-queue/`](10-heap-priority-queue/) | 4 |
| 11 | Graphs | [`11-graphs/`](11-graphs/) | 9 |
| 12 | Dynamic Programming | [`12-dynamic-programming/`](12-dynamic-programming/) | 16 |
| 14 | Intervals | [`14-intervals/`](14-intervals/) | 4 |
| 15 | Math & Bit Manipulation | [`15-math-and-bit-manipulation/`](15-math-and-bit-manipulation/) | 12 |
| 16 | Matrix | [`16-matrix/`](16-matrix/) | 5 |
| 17 | Divide & Conquer | [`17-divide-and-conquer/`](17-divide-and-conquer/) | 4 |
| | | **Total** | **150** |

Each problem is a standalone `.md` file inside its topic folder.

## How to Use

1. **Learning** — Work through topics in order. Read the intuition before attempting the problem.
2. **Revision** — Skim the "Key Pattern Takeaway" section of each note before interviews.
3. **Practice** — Hide the approach, try solving from just the intuition, then compare.

## Template

See [`template.md`](template.md) for the format used across all problems.

---

## Full Problem Index

### 01 — Arrays & Hashing (32 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 88 | [Merge Sorted Array](01-arrays-and-hashing/merge-sorted-array.md) | Easy | Three-pointer from end |
| 27 | [Remove Element](01-arrays-and-hashing/remove-element.md) | Easy | Two-pointer swap |
| 26 | [Remove Duplicates from Sorted Array](01-arrays-and-hashing/remove-duplicates-from-sorted-array.md) | Easy | Slow/fast pointer |
| 80 | [Remove Duplicates from Sorted Array II](01-arrays-and-hashing/remove-duplicates-from-sorted-array-ii.md) | Medium | Allow at most 2 |
| 169 | [Majority Element](01-arrays-and-hashing/majority-element.md) | Easy | Boyer-Moore voting |
| 189 | [Rotate Array](01-arrays-and-hashing/rotate-array.md) | Medium | Triple reverse |
| 122 | [Best Time to Buy and Sell Stock II](01-arrays-and-hashing/best-time-to-buy-and-sell-stock-ii.md) | Medium | Collect all upswings |
| 55 | [Jump Game](01-arrays-and-hashing/jump-game.md) | Medium | Greedy max reach |
| 45 | [Jump Game II](01-arrays-and-hashing/jump-game-ii.md) | Medium | BFS-style greedy |
| 274 | [H-Index](01-arrays-and-hashing/h-index.md) | Medium | Counting sort |
| 380 | [Insert Delete GetRandom O(1)](01-arrays-and-hashing/insert-delete-getrandom-o1.md) | Medium | HashMap + array swap |
| 238 | [Product of Array Except Self](01-arrays-and-hashing/product-of-array-except-self.md) | Medium | Prefix × suffix |
| 134 | [Gas Station](01-arrays-and-hashing/gas-station.md) | Medium | Greedy reset |
| 135 | [Candy](01-arrays-and-hashing/candy.md) | Hard | Two-pass greedy |
| 42 | [Trapping Rain Water](01-arrays-and-hashing/trapping-rain-water.md) | Hard | Two-pointer squeeze |
| 13 | [Roman to Integer](01-arrays-and-hashing/roman-to-integer.md) | Easy | Lookahead subtraction |
| 12 | [Integer to Roman](01-arrays-and-hashing/integer-to-roman.md) | Medium | Greedy value table |
| 58 | [Length of Last Word](01-arrays-and-hashing/length-of-last-word.md) | Easy | Reverse scan |
| 14 | [Longest Common Prefix](01-arrays-and-hashing/longest-common-prefix.md) | Easy | Vertical scanning |
| 151 | [Reverse Words in a String](01-arrays-and-hashing/reverse-words-in-a-string.md) | Medium | Split-reverse-join |
| 6 | [Zigzag Conversion](01-arrays-and-hashing/zigzag-conversion.md) | Medium | Row simulation |
| 28 | [Find the Index of First Occurrence](01-arrays-and-hashing/find-the-index-of-first-occurrence.md) | Easy | Substring matching |
| 68 | [Text Justification](01-arrays-and-hashing/text-justification.md) | Hard | Greedy line packing |
| 383 | [Ransom Note](01-arrays-and-hashing/ransom-note.md) | Easy | Character frequency count |
| 205 | [Isomorphic Strings](01-arrays-and-hashing/isomorphic-strings.md) | Easy | Dual hash map |
| 290 | [Word Pattern](01-arrays-and-hashing/word-pattern.md) | Easy | Bijection check |
| 242 | [Valid Anagram](01-arrays-and-hashing/valid-anagram.md) | Easy | Frequency counter |
| 49 | [Group Anagrams](01-arrays-and-hashing/group-anagrams.md) | Medium | Sorted key grouping |
| 1 | [Two Sum](01-arrays-and-hashing/two-sum.md) | Easy | Complement hash map |
| 202 | [Happy Number](01-arrays-and-hashing/happy-number.md) | Easy | Cycle detection |
| 219 | [Contains Duplicate II](01-arrays-and-hashing/contains-duplicate-ii.md) | Easy | Sliding window set |
| 128 | [Longest Consecutive Sequence](01-arrays-and-hashing/longest-consecutive-sequence.md) | Medium | Hash set + sequence start |

### 02 — Two Pointers (5 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 125 | [Valid Palindrome](02-two-pointers/valid-palindrome.md) | Easy | Skip non-alphanumeric |
| 392 | [Is Subsequence](02-two-pointers/is-subsequence.md) | Easy | Greedy match pointer |
| 167 | [Two Sum II](02-two-pointers/two-sum-ii.md) | Medium | Sorted two-pointer |
| 11 | [Container With Most Water](02-two-pointers/container-with-most-water.md) | Medium | Shrink shorter side |
| 15 | [3Sum](02-two-pointers/3sum.md) | Medium | Sort + fix + two-pointer |

### 03 — Sliding Window (5 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 121 | [Best Time to Buy and Sell Stock](03-sliding-window/best-time-to-buy-and-sell-stock.md) | Easy | Track running min |
| 209 | [Minimum Size Subarray Sum](03-sliding-window/minimum-size-subarray-sum.md) | Medium | Shrinkable window |
| 3 | [Longest Substring Without Repeating Characters](03-sliding-window/longest-substring-without-repeating-characters.md) | Medium | Expand/shrink with set |
| 30 | [Substring with Concatenation of All Words](03-sliding-window/substring-with-concatenation-of-all-words.md) | Hard | Fixed-size word window |
| 76 | [Minimum Window Substring](03-sliding-window/minimum-window-substring.md) | Hard | Frequency + valid count |

### 04 — Stack (5 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 20 | [Valid Parentheses](04-stack/valid-parentheses.md) | Easy | Match-and-pop |
| 71 | [Simplify Path](04-stack/simplify-path.md) | Medium | Stack with split |
| 155 | [Min Stack](04-stack/min-stack.md) | Medium | Auxiliary min tracking |
| 150 | [Evaluate Reverse Polish Notation](04-stack/evaluate-reverse-polish-notation.md) | Medium | Operand stack |
| 224 | [Basic Calculator](04-stack/basic-calculator.md) | Hard | Stack for sign context |

### 05 — Binary Search (7 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 35 | [Search Insert Position](05-binary-search/search-insert-position.md) | Easy | Left-bound binary search |
| 74 | [Search a 2D Matrix](05-binary-search/search-a-2d-matrix.md) | Medium | Flatten to 1D binary search |
| 162 | [Find Peak Element](05-binary-search/find-peak-element.md) | Medium | Move toward higher neighbor |
| 33 | [Search in Rotated Sorted Array](05-binary-search/search-in-rotated-sorted-array.md) | Medium | Identify sorted half |
| 34 | [Find First and Last Position](05-binary-search/find-first-and-last-position.md) | Medium | Two binary searches |
| 153 | [Find Minimum in Rotated Sorted Array](05-binary-search/find-minimum-in-rotated-sorted-array.md) | Medium | Compare mid with right |
| 4 | [Median of Two Sorted Arrays](05-binary-search/median-of-two-sorted-arrays.md) | Hard | Partition shorter array |

### 06 — Linked List (11 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 141 | [Linked List Cycle](06-linked-list/linked-list-cycle.md) | Easy | Floyd's tortoise and hare |
| 2 | [Add Two Numbers](06-linked-list/add-two-numbers.md) | Medium | Digit-by-digit with carry |
| 21 | [Merge Two Sorted Lists](06-linked-list/merge-two-sorted-lists.md) | Easy | Dummy head merge |
| 138 | [Copy List with Random Pointer](06-linked-list/copy-list-with-random-pointer.md) | Medium | Hash map clone |
| 92 | [Reverse Linked List II](06-linked-list/reverse-linked-list-ii.md) | Medium | In-place sublist reversal |
| 25 | [Reverse Nodes in k-Group](06-linked-list/reverse-nodes-in-k-group.md) | Hard | Count + reverse chunks |
| 19 | [Remove Nth Node From End](06-linked-list/remove-nth-node-from-end.md) | Medium | Two-pointer gap |
| 82 | [Remove Duplicates from Sorted List II](06-linked-list/remove-duplicates-from-sorted-list-ii.md) | Medium | Dummy + skip duplicates |
| 61 | [Rotate List](06-linked-list/rotate-list.md) | Medium | Make circular, break |
| 86 | [Partition List](06-linked-list/partition-list.md) | Medium | Two dummy lists |
| 146 | [LRU Cache](06-linked-list/lru-cache.md) | Medium | HashMap + doubly linked list |

### 07 — Trees (21 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 104 | [Maximum Depth of Binary Tree](07-trees/maximum-depth-of-binary-tree.md) | Easy | Recursive max(left, right) + 1 |
| 100 | [Same Tree](07-trees/same-tree.md) | Easy | Parallel recursion |
| 226 | [Invert Binary Tree](07-trees/invert-binary-tree.md) | Easy | Swap children recursively |
| 101 | [Symmetric Tree](07-trees/symmetric-tree.md) | Easy | Mirror comparison |
| 105 | [Construct from Preorder & Inorder](07-trees/construct-binary-tree-from-preorder-and-inorder.md) | Medium | Root from preorder, split inorder |
| 106 | [Construct from Inorder & Postorder](07-trees/construct-binary-tree-from-inorder-and-postorder.md) | Medium | Root from postorder end |
| 117 | [Populating Next Right Pointers II](07-trees/populating-next-right-pointers-ii.md) | Medium | Level-order with next pointer |
| 114 | [Flatten Binary Tree to Linked List](07-trees/flatten-binary-tree-to-linked-list.md) | Medium | Reverse preorder with prev |
| 112 | [Path Sum](07-trees/path-sum.md) | Easy | Subtract and check at leaf |
| 129 | [Sum Root to Leaf Numbers](07-trees/sum-root-to-leaf-numbers.md) | Medium | Pass accumulated number down |
| 124 | [Binary Tree Maximum Path Sum](07-trees/binary-tree-maximum-path-sum.md) | Hard | Global max vs single branch |
| 173 | [Binary Search Tree Iterator](07-trees/binary-search-tree-iterator.md) | Medium | Controlled inorder with stack |
| 222 | [Count Complete Tree Nodes](07-trees/count-complete-tree-nodes.md) | Easy | O(log²n) with height check |
| 236 | [Lowest Common Ancestor](07-trees/lowest-common-ancestor.md) | Medium | Bottom-up propagation |
| 199 | [Binary Tree Right Side View](07-trees/binary-tree-right-side-view.md) | Medium | BFS last node per level |
| 637 | [Average of Levels](07-trees/average-of-levels-in-binary-tree.md) | Easy | BFS with sum/count |
| 102 | [Binary Tree Level Order Traversal](07-trees/binary-tree-level-order-traversal.md) | Medium | BFS with level grouping |
| 103 | [Zigzag Level Order Traversal](07-trees/binary-tree-zigzag-level-order-traversal.md) | Medium | BFS with alternating direction |
| 530 | [Minimum Absolute Difference in BST](07-trees/minimum-absolute-difference-in-bst.md) | Easy | Inorder + prev comparison |
| 230 | [Kth Smallest Element in BST](07-trees/kth-smallest-element-in-bst.md) | Medium | Inorder with early stop |
| 98 | [Validate Binary Search Tree](07-trees/validate-binary-search-tree.md) | Medium | Range bounds recursion |

### 08 — Tries (3 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 208 | [Implement Trie](08-tries/implement-trie.md) | Medium | Node with children map |
| 211 | [Design Add and Search Words](08-tries/design-add-and-search-words.md) | Medium | Trie + DFS for wildcards |
| 212 | [Word Search II](08-tries/word-search-ii.md) | Hard | Trie + backtracking on grid |

### 09 — Backtracking (7 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 17 | [Letter Combinations of a Phone Number](09-backtracking/letter-combinations-of-a-phone-number.md) | Medium | Digit-to-letters mapping |
| 77 | [Combinations](09-backtracking/combinations.md) | Medium | Choose with start index |
| 46 | [Permutations](09-backtracking/permutations.md) | Medium | Swap or used-array |
| 39 | [Combination Sum](09-backtracking/combination-sum.md) | Medium | Unlimited picks with start |
| 52 | [N-Queens II](09-backtracking/n-queens-ii.md) | Hard | Column + diagonal sets |
| 22 | [Generate Parentheses](09-backtracking/generate-parentheses.md) | Medium | Open/close count tracking |
| 79 | [Word Search](09-backtracking/word-search.md) | Medium | Grid DFS with visited |

### 10 — Heap / Priority Queue (4 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 215 | [Kth Largest Element](10-heap-priority-queue/kth-largest-element.md) | Medium | Min-heap of size k |
| 502 | [IPO](10-heap-priority-queue/ipo.md) | Hard | Two-heap greedy |
| 373 | [Find K Pairs with Smallest Sums](10-heap-priority-queue/find-k-pairs-with-smallest-sums.md) | Medium | Lazy expansion min-heap |
| 295 | [Find Median from Data Stream](10-heap-priority-queue/find-median-from-data-stream.md) | Hard | Two-heap median |

### 11 — Graphs (9 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 200 | [Number of Islands](11-graphs/number-of-islands.md) | Medium | DFS/BFS flood fill |
| 130 | [Surrounded Regions](11-graphs/surrounded-regions.md) | Medium | Border-connected DFS |
| 133 | [Clone Graph](11-graphs/clone-graph.md) | Medium | DFS + visited hash map |
| 399 | [Evaluate Division](11-graphs/evaluate-division.md) | Medium | Weighted graph BFS/DFS |
| 207 | [Course Schedule](11-graphs/course-schedule.md) | Medium | Topological sort cycle check |
| 210 | [Course Schedule II](11-graphs/course-schedule-ii.md) | Medium | Topological ordering |
| 909 | [Snakes and Ladders](11-graphs/snakes-and-ladders.md) | Medium | BFS shortest path |
| 433 | [Minimum Genetic Mutation](11-graphs/minimum-genetic-mutation.md) | Medium | BFS with gene bank |
| 127 | [Word Ladder](11-graphs/word-ladder.md) | Hard | BFS word transformation |

### 12 — Dynamic Programming (16 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 53 | [Maximum Subarray](12-dynamic-programming/maximum-subarray.md) | Medium | Kadane's algorithm |
| 918 | [Maximum Sum Circular Subarray](12-dynamic-programming/maximum-sum-circular-subarray.md) | Medium | Kadane's + total - minSubarray |
| 70 | [Climbing Stairs](12-dynamic-programming/climbing-stairs.md) | Easy | Fibonacci DP |
| 198 | [House Robber](12-dynamic-programming/house-robber.md) | Medium | Rob-or-skip recurrence |
| 139 | [Word Break](12-dynamic-programming/word-break.md) | Medium | Segmentation DP |
| 322 | [Coin Change](12-dynamic-programming/coin-change.md) | Medium | Unbounded knapsack |
| 300 | [Longest Increasing Subsequence](12-dynamic-programming/longest-increasing-subsequence.md) | Medium | Patience sort / binary search |
| 120 | [Triangle](12-dynamic-programming/triangle.md) | Medium | Bottom-up path DP |
| 64 | [Minimum Path Sum](12-dynamic-programming/minimum-path-sum.md) | Medium | Grid accumulation |
| 63 | [Unique Paths II](12-dynamic-programming/unique-paths-ii.md) | Medium | Grid counting with obstacles |
| 5 | [Longest Palindromic Substring](12-dynamic-programming/longest-palindromic-substring.md) | Medium | Expand around center |
| 97 | [Interleaving String](12-dynamic-programming/interleaving-string.md) | Medium | Two-sequence merge DP |
| 72 | [Edit Distance](12-dynamic-programming/edit-distance.md) | Medium | Insert/delete/replace DP |
| 123 | [Best Time to Buy and Sell Stock III](12-dynamic-programming/best-time-to-buy-and-sell-stock-iii.md) | Hard | Four-state tracking |
| 188 | [Best Time to Buy and Sell Stock IV](12-dynamic-programming/best-time-to-buy-and-sell-stock-iv.md) | Hard | Generalized k transactions |
| 221 | [Maximal Square](12-dynamic-programming/maximal-square.md) | Medium | Min-of-three-neighbors |

### 14 — Intervals (4 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 228 | [Summary Ranges](14-intervals/summary-ranges.md) | Easy | Track range start/end |
| 56 | [Merge Intervals](14-intervals/merge-intervals.md) | Medium | Sort + merge overlapping |
| 57 | [Insert Interval](14-intervals/insert-interval.md) | Medium | Three-phase scan |
| 452 | [Minimum Number of Arrows](14-intervals/minimum-number-of-arrows.md) | Medium | Greedy by end point |

### 15 — Math & Bit Manipulation (12 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 67 | [Add Binary](15-math-and-bit-manipulation/add-binary.md) | Easy | Right-to-left with carry |
| 190 | [Reverse Bits](15-math-and-bit-manipulation/reverse-bits.md) | Easy | Bit-by-bit shift |
| 191 | [Number of 1 Bits](15-math-and-bit-manipulation/number-of-1-bits.md) | Easy | n & (n-1) trick |
| 136 | [Single Number](15-math-and-bit-manipulation/single-number.md) | Easy | XOR all elements |
| 137 | [Single Number II](15-math-and-bit-manipulation/single-number-ii.md) | Medium | Bit counting mod 3 |
| 201 | [Bitwise AND of Numbers Range](15-math-and-bit-manipulation/bitwise-and-of-numbers-range.md) | Medium | Common prefix |
| 9 | [Palindrome Number](15-math-and-bit-manipulation/palindrome-number.md) | Easy | Reverse half the number |
| 66 | [Plus One](15-math-and-bit-manipulation/plus-one.md) | Easy | Right-to-left carry |
| 172 | [Factorial Trailing Zeroes](15-math-and-bit-manipulation/factorial-trailing-zeroes.md) | Medium | Count factors of 5 |
| 69 | [Sqrt(x)](15-math-and-bit-manipulation/sqrt-x.md) | Easy | Binary search |
| 50 | [Pow(x, n)](15-math-and-bit-manipulation/pow-x-n.md) | Medium | Fast exponentiation |
| 149 | [Max Points on a Line](15-math-and-bit-manipulation/max-points-on-a-line.md) | Hard | Slope hash map |

### 16 — Matrix (5 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 36 | [Valid Sudoku](16-matrix/valid-sudoku.md) | Medium | Hash sets per row/col/box |
| 54 | [Spiral Matrix](16-matrix/spiral-matrix.md) | Medium | Layer-by-layer boundaries |
| 48 | [Rotate Image](16-matrix/rotate-image.md) | Medium | Transpose + reverse rows |
| 73 | [Set Matrix Zeroes](16-matrix/set-matrix-zeroes.md) | Medium | First row/col as markers |
| 289 | [Game of Life](16-matrix/game-of-life.md) | Medium | Encode states in-place |

### 17 — Divide & Conquer (4 problems)

| # | Problem | Difficulty | Notes |
|---|---------|------------|-------|
| 108 | [Convert Sorted Array to BST](17-divide-and-conquer/convert-sorted-array-to-bst.md) | Easy | Mid as root, recurse halves |
| 148 | [Sort List](17-divide-and-conquer/sort-list.md) | Medium | Merge sort on linked list |
| 427 | [Construct Quad Tree](17-divide-and-conquer/construct-quad-tree.md) | Medium | Recursive grid subdivision |
| 23 | [Merge k Sorted Lists](17-divide-and-conquer/merge-k-sorted-lists.md) | Hard | Pairwise merge or min-heap |

---

## Progress

- [ ] Arrays & Hashing (32)
- [ ] Two Pointers (5)
- [ ] Sliding Window (5)
- [ ] Stack (5)
- [ ] Binary Search (7)
- [ ] Linked List (11)
- [ ] Trees (21)
- [ ] Tries (3)
- [ ] Backtracking (7)
- [ ] Heap / Priority Queue (4)
- [ ] Graphs (9)
- [ ] Dynamic Programming (16)
- [ ] Intervals (4)
- [ ] Math & Bit Manipulation (12)
- [ ] Matrix (5)
- [ ] Divide & Conquer (4)
