Problem: Reverse String

LeetCode Number: 344
Approach 1: Two Pointers / In-place Swapping
- Basic idea: Swap the first and last characters, progressively moving towards the middle.
- How it works:
  1. Start from index 0.
  2. Swap with index s.length - 1 - i.
  3. Continue until the middle is reached.
- Time Complexity: O(n)
- Space Complexity: O(1)
  
Approach 2 (if applicable)
No separate approach discussed in this session.

Important Observation
Reversing an array does not require shifting elements. Each pair of opposite elements can simply exchange positions.

When can I use this approach again?
- #189 Rotate Array
- #125 Valid Palindrome
- #151 Reverse Words in a String
  
Mistakes / Things to Remember
- Stop after s.length / 2 iterations.
- Don't swap an element twice.
- The middle element of an odd-length array stays unchanged.
- Modify the original array rather than creating another array.
