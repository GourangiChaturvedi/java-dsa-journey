Problem: Longest Common Prefix

LeetCode Number: 14

Approach 1: Horizontal Scanning (your approach)
- Basic idea: Gradually reduce the common prefix by comparing consecutive strings.
- How it works: Take the first string as the initial prefix, compare it with each subsequent string, and retain only matching characters.
- Time Complexity: \(O(nm^2)\) in your original implementation because of repeated String concatenation.
- Space Complexity: \(O(m)\).
  
Approach 2: Vertical Scanning
- Basic idea: Compare characters at the same index across all strings.
- How it works: Use the first string as a reference. Stop at the first mismatch or when a string ends.
- Time Complexity: \(O(S)\).
- Space Complexity: \(O(1)\) auxiliary space, excluding the returned substring.
  
Important Observation:
The longest common prefix cannot be longer than the shortest string. Once a mismatch occurs, no subsequent character can extend the common prefix.

When can I use this approach again?
- #14 Longest Common Prefix
- longest common prefix variations
- String comparison and prefix-matching problems.
  
Mistakes / Things to Remember:
- Avoid repeated String concatenation inside loops.
- Use StringBuilder when constructing strings repeatedly.
- Handle empty strings.
- Stop at the first mismatch.
