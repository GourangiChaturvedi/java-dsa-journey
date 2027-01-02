Problem: Find the Index of the First Occurrence in a String
LeetCode: #28

Approach 1 — Brute Force (your submitted approach)
- Basic idea: Check each possible starting position in haystack. If the first character matches, compare the substring with needle.
- How it works: Iterate from index 0 to haystack.length() - needle.length(). Return the first matching index; otherwise return -1.
- Time Complexity: \(O(n \times m)\) worst case.
- Space Complexity: \(O(m)\) for the temporary substring in your implementation.

Approach 2 — Direct Character Comparison
- Basic idea: Compare characters directly instead of creating a substring.
- How it works: For every possible starting index, use a second pointer to compare characters until a mismatch or a complete match.
- Time Complexity: \(O(n \times m)\).
- Auxiliary Space: \(O(1)\).

Important Observation
The last valid starting position is haystack.length() - needle.length(). Checking beyond it would cause an out-of-bounds access.

When can I use this approach again?
- Naive pattern matching
- Finding a substring in a string
- Comparing a pattern at every possible starting position

Mistakes / Things to Remember
- Avoid unnecessary substring creation when direct comparison is sufficient.
- Remember the empty-pattern edge case in a general implementation.
- KMP improves worst-case matching time to \(O(n+m)\).
