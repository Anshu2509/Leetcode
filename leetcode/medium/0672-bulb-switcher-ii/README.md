# Bulb Switcher II

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

There is a room with `n` bulbs labeled from `1` to `n` that all are turned on initially, and **four buttons** on the wall. Each of the four buttons has a different functionality where:

- **Button 1:** Flips the status of all the bulbs.
- **Button 2:** Flips the status of all the bulbs with even labels (i.e., `2, 4,...`).
- **Button 3:** Flips the status of all the bulbs with odd labels (i.e., `1, 3,...`).
- **Button 4:** Flips the status of all the bulbs with a label `j = 3k + 1` where `k = 0, 1, 2,...` (i.e., `1, 4, 7, 10,...`).

You must make **exactly** `presses` button presses in total. For each press, you may pick **any** of the four buttons to press.

Given the two integers `n` and `presses`, return *the number of **different possible statuses** after performing all* `presses` *button presses*.

 

Original
C++
 **Example 1:** 

```
Input: n = 1, presses = 1
Output: 2
Explanation: Status can be:
- [off] by pressing button 1
- [on] by pressing button 2

```

 **Example 2:** 

```
Input: n = 2, presses = 1
Output: 3
Explanation: Status can be:
- [off, off] by pressing button 1
- [on, off] by pressing button 2
- [off, on] by pressing button 3

```

 **Example 3:** 

```
Input: n = 3, presses = 1
Output: 4
Explanation: Status can be:
- [off, off, off] by pressing button 1
- [on, off, on] by pressing button 2
- [off, on, off] by pressing button 3
- [off, on, on] by pressing button 4

```

 

 **Constraints:** 

- `1 <= n <= 1000`
- `0 <= presses <= 1000`

## Solution

**Language:** C++  
**Runtime:** 1 ms (beats 13.04%)  
**Memory:** 8.1 MB (beats 10.72%)  
**Submitted:** 2026-12-26T15:13:20.507Z  

```cpp
class Solution {
public:
    int flipLights(int n, int presses) {
        n = min(n, 6);
        vector<int> ops = {0b111111, 0b010101, 0b101010, 0b100100};
        unordered_set<int> vis;
        for (int mask = 0; mask < 1 << 4; ++mask) {
            int cnt = __builtin_popcount(mask);
            if (cnt > presses || cnt % 2 != presses % 2) continue;
            int t = 0;
            for (int i = 0; i < 4; ++i) {
                if (mask >> i & 1) {
                    t ^= ops[i];
                }
            }
            t &= (1 << 6) - 1;
            t >>= (6 - n);
            vis.insert(t);
        }
        return vis.size();
    }
};
```

---

[View on LeetCode](https://leetcode.com/problems/bulb-switcher-ii/)