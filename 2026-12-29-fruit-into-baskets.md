# Fruit Into Baskets (LeetCode 904)

## Problem Description
You are visiting a farm that has a single row of fruit trees arranged from left to right. The trees are represented by an integer array `fruits` where `fruits[i]` is the **type** of fruit the $i$-th tree produces.

You want to collect as much fruit as possible, subject to:
- You only have **two baskets**, and each basket can only hold a **single type** of fruit (unlimited quantity per basket).
- Starting from any tree of your choice, you must pick **exactly one fruit from every tree** (moving to the right) until you cannot pick any more (i.e., you encounter a third fruit type).

Return the **maximum** number of fruits you can pick.

**Example 1:**
- **Input:** `fruits = [1, 2, 1]`
- **Output:** `3`

**Example 2:**
- **Input:** `fruits = [0, 1, 2, 2]`
- **Output:** `3`
- **Explanation:** Pick from trees `[1, 2, 2]`.

**Example 3:**
- **Input:** `fruits = [1, 2, 3, 2, 2]`
- **Output:** `4`
- **Explanation:** Pick from trees `[2, 3, 2, 2]`.

---

## 1. Intuition: Longest Subarray with At Most 2 Distinct Types

Because you must pick consecutively from left to right without skipping trees, the problem reduces directly to:
> **"Find the length of the longest contiguous subarray `[l, r]` containing at most 2 distinct values."**

### Variable Sliding Window with Frequency Map:
1. Expand `r` from `0` to `n - 1` and increment `mp[fruits[r]]++`.
2. While `mp.size() > 2` (more than 2 distinct fruit types in the window):
   - Decrement `mp[fruits[l]]--`.
   - **Crucial step:** If `mp[fruits[l]] == 0`, call `mp.erase(fruits[l])` so `mp.size()` accurately reflects the number of active distinct types in `[l, r]`.
   - Advance `l++`.
3. Update `res = max(res, r - l + 1)`.

### Small Polish Notes:
- Remove unused variables (`int type = 0;`).
- `std::unordered_map<int, int>` (or tracking at most 2 types with plain counters) avoids red-black tree overhead, though `std::map` only ever holds at most `3` keys here so both run in $\mathcal{O}(N)$ time and $\mathcal{O}(1)$ space.
- Store `int n = fruits.size();` to avoid signed/unsigned comparison warnings.

---

## 2. Step-by-Step Trace: `fruits = [1, 2, 3, 2, 2]`

| `r` | `fruits[r]` | `mp` after insert | `mp.size() > 2`? | Window `[l, r]` | `res` |
| :---: | :---: | :--- | :---: | :--- | :---: |
| `0` | `1` | `{1:1}` | No | `[1]` | `1` |
| `1` | `2` | `{1:1, 2:1}` | No | `[1, 2]` | `2` |
| `2` | `3` | `{1:1, 2:1, 3:1}` | Yes $\rightarrow$ drop `1`, `l = 1` | `[2, 3]` | `2` |
| `3` | `2` | `{2:2, 3:1}` | No | `[2, 3, 2]` | `3` |
| `4` | `2` | `{2:3, 3:1}` | No | `[2, 3, 2, 2]` | **`4`** |

---

## 3. Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N)$ — `r` and `l` each traverse the array at most once, and `mp` holds at most `3` entries ($\mathcal{O}(\log 3) = \mathcal{O}(1)$ per map operation).
- **Space Complexity:** $\mathcal{O}(1)$ — The map never stores more than `3` distinct keys at any point.

---

## 4. Code

```cpp
#include <algorithm>
#include <iostream>
#include <unordered_map>
#include <vector>

using namespace std;

class Solution {
public:
    // =========================================================================
    // Variable Sliding Window: At Most 2 Distinct Types (O(N) Time, O(1) Space)
    // =========================================================================
    int totalFruit(vector<int>& fruits) {
        int l = 0;
        int res = 0;
        int n = fruits.size();
        unordered_map<int, int> mp;

        for (int r = 0; r < n; r++) {
            mp[fruits[r]]++;

            while (mp.size() > 2) {
                mp[fruits[l]]--;
                if (mp[fruits[l]] == 0) {
                    mp.erase(fruits[l]); // Keep mp.size() equal to active distinct types
                }
                l++;
            }

            res = max(res, r - l + 1);
        }

        return res;
    }
};

int main() {
    Solution sol;

    vector<int> f1 = {1, 2, 1};
    cout << "Test 1: " << sol.totalFruit(f1) << " (Expected: 3)\n";

    vector<int> f2 = {0, 1, 2, 2};
    cout << "Test 2: " << sol.totalFruit(f2) << " (Expected: 3)\n";

    vector<int> f3 = {1, 2, 3, 2, 2};
    cout << "Test 3: " << sol.totalFruit(f3) << " (Expected: 4)\n";

    return 0;
}
```
