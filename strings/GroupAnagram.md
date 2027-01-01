Problem: Group Anagrams
LeetCode Number: 49
1: Sorting-Based Grouping (Discussed)
- Basic idea: Anagrams produce identical strings after sorting their characters.
- How it works:
  1. Convert each string into a character array.
  2. Sort the array.
  3. Convert it into a String to use as the HashMap key.
  4. Group original strings having the same key.
- Time Complexity: \(O(nm\log m)\)
- Space Complexity: \(O(nm)\) for stored strings and keys.

Approach 2: Frequency Counting + HashMap (Implemented by you)
- Basic idea: Anagrams have identical character frequencies.
- How it works:
  1. Traverse each string.
  2. Create a frequency array of size 26.
  3. Count the occurrences of each character.
  4. Convert the frequency array into a unique String key.
  5. Use the key in a HashMap.
  6. Add the original string to the corresponding list.
  7. Return all grouped lists.
- Time Complexity: \(O(nm)\) expected.
- Space Complexity: \(O(nm)\), including the stored strings and frequency-based keys.
Here, n is the number of strings and m is the maximum string length.

Important Observation
Anagrams contain exactly the same characters with identical frequencies, irrespective of their order.
Therefore, a frequency-based representation can serve as a common key.

The most important optimisation:
Instead of comparing every string with every other string, generate a key and let the HashMap locate its group.
When can I use this approach again?
- #242 – Valid Anagram
- #438 – Find All Anagrams in a String
- #567 – Permutation in String
- #1002 – Find Common Characters

Mistakes / Things to Remember
- Avoid unnecessary nested loops when a HashMap can perform direct lookup.
- Generate a consistent key for equivalent elements.
- Use freq[j] + "." to avoid ambiguous frequency representations.
- Don't reset a newly created frequency array unnecessarily.
- Modifying a list retrieved from a HashMap automatically modifies the stored list.
- HashMap operations are expected O(1), not guaranteed O(1).
