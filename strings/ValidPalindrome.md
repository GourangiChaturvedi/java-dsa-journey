Problem: Valid Palindrome

LeetCode: #125

Approach 1 – Two Pointers (independently implemented by you)
- Start one pointer at the beginning and another at the end.
- Skip characters that are not letters or digits.
- Compare the remaining characters after converting them to lowercase.
- Return false on a mismatch; otherwise, move both pointers inward.
- Time: O(n)
- Auxiliary space: O(1)

Approach 2 – Cleaned String + Reverse

A possible alternative is to create a cleaned, lowercase string using StringBuilder, reverse it, and compare it with the original cleaned string.
- Time: O(n)
- Auxiliary space: O(n)
Important observation

You don't need to clean the entire string first. You can skip irrelevant characters while comparing from both ends.

When can I use this approach again?
- #344 Reverse String
- #167 Two Sum II – Input Array Is Sorted
- #11 Container With Most Water
- #680 Valid Palindrome II
Mistakes / Things to Remember
- Don't forget to skip non-alphanumeric characters.
- Compare characters without changing the original string.
- Move both pointers after a successful comparison.
- Handle empty strings and strings containing only punctuation or spaces.
