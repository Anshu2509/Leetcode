# Resulting String After Adjacent Removals

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

You are given a string `s` consisting of lowercase English letters.

You  **must**  repeatedly perform the following operation while the string `s` has  **at least**  two  **consecutive** characters:

- Remove the leftmost pair of adjacent characters in the string that are consecutive in the alphabet, in either order (e.g., 'a' and 'b', or 'b' and 'a').
- Shift the remaining characters to the left to fill the gap.

Return the resulting string after no more operations can be performed.

 **Note:**  Consider the alphabet as circular, thus `'a'` and `'z'` are consecutive.

 

Original
C++
 **Example 1:** 

 **Input:**  s = "abc"

 **Output:**  "c"

 **Explanation:** 

- Remove "ab" from the string, leaving "c" as the remaining string.
- No further operations are possible. Thus, the resulting string after all possible removals is "c".

 **Example 2:** 

 **Input:**  s = "adcb"

 **Output:**  ""

 **Explanation:** 

- Remove "dc" from the string, leaving "ab" as the remaining string.
- Remove "ab" from the string, leaving "" as the remaining string.
- No further operations are possible. Thus, the resulting string after all possible removals is "".

 **Example 3:** 

 **Input:**  s = "zadb"

 **Output:**  "db"

 **Explanation:** 

- Remove "za" from the string, leaving "db" as the remaining string.
- No further operations are possible. Thus, the resulting string after all possible removals is "db".

 

 **Constraints:** 

- 1 <= s.length <= 105
- s consists only of lowercase English letters.

## Solution

**Language:** C++  
**Runtime:** 61 ms (beats 73.71%)  
**Memory:** 55.3 MB (beats 71.13%)  
**Submitted:** 2026-12-05T13:18:25.657Z  

```cpp
class Solution {
public:
    string resultingString(string s) {
        string stk;
        for (char c : s) {
            if (stk.size() && (abs(stk.back() - c) == 1 || abs(stk.back() - c) == 25)) {
                stk.pop_back();
            } else {
                stk.push_back(c);
            }
        }
        return stk;
    }
};
```

---

[View on LeetCode](https://leetcode.com/problems/resulting-string-after-adjacent-removals/)