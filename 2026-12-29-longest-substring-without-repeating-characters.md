# Longest Substring Without Repeating Characters (LeetCode 3)

## Problem Description
Given a string `s`, find the length of the **longest substring** without duplicate characters.

**Example 1:**
- **Input:** `s = "abcabcbb"`
- **Output:** `3`
- **Explanation:** The answer is `"abc"`, with length `3`.

**Example 2:**
- **Input:** `s = "bbbbb"`
- **Output:** `1`
- **Explanation:** The answer is `"b"`, with length `1`.

**Example 3:**
- **Input:** `s = "pwwkew"`
- **Output:** `3`
- **Explanation:** The answer is `"wke"`, with length `3`.

---

## 1. Approach 1: Variable Sliding Window with `visited` Array

Maintain a window `[left, right]` that always contains **unique characters**:
1. Expand `right` from `0` to `n - 1`.
2. Before adding `s[right]`, if `visited[s[right]]` is already `true`, shrink from the left (`visited[s[left]] = false; left++;`) until the duplicate is removed.
3. Mark `visited[s[right]] = true` and update `res = max(res, right - left + 1)`.

### C++ Polish Notes:
- **Avoid `std::vector<bool>`:** It is bit-packed; a plain `bool visited[128] = {};` (or `std::array<bool, 128>`) avoids bitmasking overhead.
- **Unsigned `char` indexing:** Casting `static_cast<unsigned char>(s[right])` (with size `256` if non-ASCII bytes are possible) prevents negative array indexing on platforms where `char` is signed.
- **Signed/unsigned comparison:** Store `int n = s.size();` before the loop.

---

## 2. Approach 2: Optimized Single-Pass Jump (`lastIdx`)

Instead of advancing `left` one character at a time in a `while` loop, store the **most recent index** where each character appeared (`lastIdx[c]`, initialized to `-1`):
- If `lastIdx[c] >= left`, the previous occurrence lies **inside** the current window `[left, right - 1]`, so jump directly to:
  $$left = lastIdx[c] + 1$$
- Ignore `lastIdx[c] < left` (stale occurrences from before the current window).
- Update `lastIdx[c] = right` and `res = max(res, right - left + 1)`.

### Trace on `s = "pwwkew"`:

| `right` | `c` | `lastIdx[c]` before | `lastIdx[c] >= left`? | `left` after | Window | `res` |
| :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| `0` | `'p'` | `-1` | No | `0` | `"p"` | `1` |
| `1` | `'w'` | `-1` | No | `0` | `"pw"` | `2` |
| `2` | `'w'` | `1` | Yes (`1 >= 0`) | `1 + 1 = 2` | `"w"` | `2` |
| `3` | `'k'` | `-1` | No | `2` | `"wk"` | `2` |
| `4` | `'e'` | `-1` | No | `2` | `"wke"` | `3` |
| `5` | `'w'` | `2` | Yes (`2 >= 2`) | `2 + 1 = 3` | `"kew"` | `3` |

---

## 3. Complexity Comparison

| Metric | Shrink-Loop (`visited`) | Direct Jump (`lastIdx`) ⭐ |
| :--- | :--- | :--- |
| **Time Complexity** | $\mathcal{O}(N)$ (each char visited $\le 2\times$) | $\mathcal{O}(N)$ (strictly $N$ steps, no inner loop) |
| **Space Complexity** | $\mathcal{O}(1)$ (`128` bools) | $\mathcal{O}(1)$ (`128` ints) |

---

## 4. Code

```cpp
#include <algorithm>
#include <iostream>
#include <iterator>
#include <string>
#include <vector>

using namespace std;

class Solution {
public:
    // Approach 1: Variable Sliding Window with visited array (O(N) Time, O(1) Space)
    int lengthOfLongestSubstringVisited(string s) {
        int left = 0;
        int res = 0;
        int n = s.size();
        bool visited[128] = {};

        for (int right = 0; right < n; right++) {
            unsigned char c = s[right];
            while (visited[c]) {
                visited[static_cast<unsigned char>(s[left])] = false;
                left++;
            }
            visited[c] = true;
            res = max(res, right - left + 1);
        }

        return res;
    }

    // Approach 2: Direct left-pointer jump using last seen index (Strict 1-pass O(N))
    int lengthOfLongestSubstring(string s) {
        int lastIdx[128];
        fill(begin(lastIdx), end(lastIdx), -1);

        int left = 0;
        int res = 0;
        int n = s.size();

        for (int right = 0; right < n; right++) {
            unsigned char c = s[right];
            // Only jump left if the previous occurrence is inside the current window
            if (lastIdx[c] >= left) {
                left = lastIdx[c] + 1;
            }
            lastIdx[c] = right;
            res = max(res, right - left + 1);
        }

        return res;
    }
};

int main() {
    Solution sol;

    cout << "Test 1 (\"abcabcbb\"): " << sol.lengthOfLongestSubstring("abcabcbb") << " (Expected: 3)\n";
    cout << "Test 2 (\"bbbbb\"): " << sol.lengthOfLongestSubstring("bbbbb") << " (Expected: 1)\n";
    cout << "Test 3 (\"pwwkew\"): " << sol.lengthOfLongestSubstring("pwwkew") << " (Expected: 3)\n";
    cout << "Test 4 (\"\"): " << sol.lengthOfLongestSubstring("") << " (Expected: 0)\n";

    return 0;
}
```
