# Valid Anagram – JavaScript

Checks whether two strings are anagrams using character frequency counting.

-First, we compare the lengths of the two strings. If they differ, they cannot be anagrams, so we return false immediately.

-Next, we create an object to store the frequency of each character in the first string. We increment the count for each character we encounter.

-Then, we loop through the second string, checking if each character exists in the frequency object and has a positive count. If not, the strings are not anagrams, and we return false. Otherwise, we decrement the count.

-If we finish processing the second string without mismatches, both strings contain the same characters with the same frequency, so we return true.

-This method iterates through each string only once, giving a time complexity of O(n), and uses minimal additional space for the character counts.

## Time Complexity

O(n)

## Space Complexity

O(1)
