# Longest Substring with K Uniques (GFG / LeetCode 340 Variant)

## Problem Description
Given a string `s` and an integer `k`, find the length of the **longest substring** that contains **exactly `k` unique (distinct) characters**. If no such substring exists, return `-1`.

**Example 1:**
- **Input:** `s = "aabacbebebe"`, `k = 3`
- **Output:** `7`
- **Explanation:** The longest substring with exactly `3` distinct characters is `"cbebebe"` (characters `'c'`, `'b'`, `'e'`).

**Example 2:**
- **Input:** `s = "aaaa"`, `k = 2`
- **Output:** `-1`
- **Explanation:** There is only `1` unique character in `s`, so no substring has `2` unique characters.

**Example 3:**
- **Input:** `s = "aabaaab"`, `k = 2`
- **Output:** `7`
- **Explanation:** The entire string `"aabaaab"` has `2` unique characters (`'a'`, `'b'`).

---

## 1. Intuition: "At Most `k`" vs. "Exactly `k`" Distinct Characters

This follows the exact same variable sliding window + frequency map pattern as **Fruit Into Baskets**, with **two critical differences** because we need **exact** `k` distinct characters (not *at most* `k`):

1. **Initialize `res = -1` (and early exit `if (k > n) return -1;`):**
   - If the entire string has fewer than `k` unique characters (e.g., `"aaaa"`, `k = 2`), there is no valid answer, so we must return `-1`.
2. **Only update `res` when `mp.size() == k`:**
   - While shrinking (`while (mp.size() > k)`), we keep at most `k` distinct characters.
   - Before enough unique characters enter the window, `mp.size() < k` — those windows are **not** valid answers yet, so guard with `if (static_cast<int>(mp.size()) == k)`.
3. **Erase zero-count keys (`if (mp[s[left]] == 0) mp.erase(s[left]);`):**
   - Keeps `mp.size()` equal to the true number of distinct characters inside `[left, right]`.

### Small C++ Polish:
- Use `right < n` (you already computed `int n = s.size();`) to avoid signed/unsigned warnings.
- `unordered_map<char, int>` (or a fixed `int freq[128] = {}` + `distinct` counter) avoids `std::map`'s $\mathcal{O}(\log K)$ tree overhead and heap allocations.

---

## 2. Step-by-Step Trace: `s = "aabacbebebe"`, `k = 3`

| `right` | `s[right]` | Window `[left, right]` | Distinct (`mp.size()`) | Action / `res` |
| :---: | :---: | :--- | :---: | :--- |
| `0..2` | `'a','a','b'` | `"aab"` | `2` (`< 3`) | `res = -1` |
| `3` | `'a'` | `"aaba"` | `2` (`< 3`) | `res = -1` |
| `4` | `'c'` | `"aabac"` | `3` (`== 3`) | `res = 5` |
| `5` | `'b'` | `"aabacb"` | `3` (`== 3`) | `res = 6` |
| `6` | `'e'` | `"aabacbe"` $\rightarrow$ shrink to `"cbe"` (`left = 4`) | `4 > 3` $\rightarrow$ `3` | `res = max(6, 3) = 6` |
| `7..10` | `'b','e','b','e'` | `"cbebebe"` (`left = 4`, `right = 10`) | `3` (`== 3`) | `res = max(6, 7) =` **`7`** |

---

## 3. Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N \log K)$ with `std::map` (or $\mathcal{O}(N)$ with `unordered_map` / fixed `freq[26]` array) — both `left` and `right` advance at most $N$ times.
- **Space Complexity:** $\mathcal{O}(K)$ — at most $k + 1$ distinct keys in the map (bounded by alphabet size $\mathcal{O}(1)$).

---

## 4. Code

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <unordered_map>

using namespace std;

class Solution {
public:
    // =========================================================================
    // Variable Sliding Window: Exactly K Distinct Characters (O(N) Time)
    // =========================================================================
    int longestKSubstr(string& s, int k) {
        int n = s.size();
        if (k <= 0 || k > n) {
            return -1;
        }

        unordered_map<char, int> mp;
        int left = 0;
        int res = -1;

        for (int right = 0; right < n; right++) {
            mp[s[right]]++;

            while (static_cast<int>(mp.size()) > k) {
                mp[s[left]]--;
                if (mp[s[left]] == 0) {
                    mp.erase(s[left]);
                }
                left++;
            }

            if (static_cast<int>(mp.size()) == k) {
                res = max(res, right - left + 1);
            }
        }

        return res;
    }
};

int main() {
    Solution sol;

    string s1 = "aabacbebebe";
    cout << "Test 1: " << sol.longestKSubstr(s1, 3) << " (Expected: 7)\n";

    string s2 = "aaaa";
    cout << "Test 2: " << sol.longestKSubstr(s2, 2) << " (Expected: -1)\n";

    string s3 = "aabaaab";
    cout << "Test 3: " << sol.longestKSubstr(s3, 2) << " (Expected: 7)\n";

    return 0;
}
```
