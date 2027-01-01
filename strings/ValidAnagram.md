Problem: Valid Anagram
LeetCode Number: 242

Approach 1: Sorting
- Basic idea: Anagrams contain the same characters in sorted order.
- How it works: Convert both strings to character arrays, sort them, and compare.
- Time Complexity: \(O(n\log n)\)
- Space Complexity: \(O(n)\)

Approach 2: Frequency Counting
- Basic idea: Anagrams have identical character frequencies.
- How it works: Increment counts for s, decrement counts for t, then verify all counts are zero.
- Time Complexity: \(O(n)\)
- Space Complexity: \(O(1)\), fixed array of 26 elements.
Important Observation: Character order does not matter in an anagram; character frequency does.

When can I use this approach again?
- LeetCode #49 — Group Anagrams
- LeetCode #438 — Find All Anagrams in a String
- LeetCode #567 — Permutation in String

Mistakes / Things to Remember
- character - 'a' maps lowercase letters to indices 0–25.
- Check string lengths early when useful.
- A fixed array works because the problem guarantees lowercase English letters.
