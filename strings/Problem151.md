Problem: Reverse Words in a String

LeetCode Number: 151
Approach 1: Right-to-Left Traversal + StringBuilder
- Basic idea: Traverse the input backwards to encounter words in their required output order.
- How it works:
  1. Start from the last character.
  2. Skip unnecessary spaces.
  3. Append characters to a temporary StringBuilder.
  4. Reverse the temporary word when a word boundary is encountered.
  5. Append it to the result.
  6. Clear the temporary StringBuilder.
  7. Remove trailing spaces from the result.
- Time Complexity: O(n)
- Space Complexity: O(n)

Approach 2 (if applicable)
Split the string into words, reverse their order, and join them using a single space.
- Time Complexity: O(n)
- Space Complexity: O(n)
  
Important Observation
Traversing from right to left allows us to reverse word order without reversing the characters inside individual words.

When can I use this approach again?
- #186 – Reverse Words in a String II (related variation)
- #557 – Reverse Words in a String III
- Other problems involving word extraction and StringBuilder.

Mistakes / Things to Remember
- Java Strings are immutable.
- Use StringBuilder for repeated character construction.
- Reverse each extracted word, not the entire result.
- Handle leading, trailing and consecutive spaces.
- Clear the temporary StringBuilder after processing each word.
