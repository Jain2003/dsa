# Longest Repeating Character Replacement (LeetCode 424)

## Problem Description
You are given a string `s` consisting of uppercase English letters and an integer `k`. You can choose any character of the string and change it to any other uppercase English character at most `k` times.

Return the **length of the longest substring** containing the same letter you can get after performing the above operations.

**Example 1:**
- **Input:** `s = "ABAB"`, `k = 2`
- **Output:** `4`
- **Explanation:** Replace the two `'A'`s with two `'B'`s or vice versa.

**Example 2:**
- **Input:** `s = "AABABBA"`, `k = 1`
- **Output:** `4`
- **Explanation:** Replace the one `'A'` in the middle with `'B'` and form `"AABBBBA"` (substring `"BBBB"` has length `4`).

---

## 1. Intuition: Generalizing `longestOnes` to 26 Letters

In **Max Consecutive Ones III**, the target character was fixed (`1`), so the number of flips needed in `[left, right]` was `windowLength - count(1) = zeros`.

Here, the target letter can be any `'A'..'Z'`. To **minimize replacements** inside any window `[left, right]`, always keep the **most frequent character** (`maxFreq`) and replace every other character:
$$\text{flips needed} = (right - left + 1) - maxFreq$$

The window is valid whenever:
$$(right - left + 1) - maxFreq \le k$$

---

## 2. Why `maxFreq` Does (or Doesn't) Need to Decrease When Shrinking

### Pitfall in Initial Draft:
```cpp
while ((right - left + 1) - maxFreq > k) {
    alpha[s[left] - 'A']--;
    left++;
    maxFreq = max(maxFreq, alpha[s[left] - 'A']); // No-op: max() never lowers maxFreq!
}
```
- `max(maxFreq, ...)` can never decrease `maxFreq`, and you also cannot blindly do `maxFreq--` (because `s[left]` might not be the dominant letter, or another letter may tie at `maxFreq`).

### Two Valid Ways:
1. **Option 1 — Recompute true `maxFreq` (`O(26 * N)` = `O(N)`):**
   - After `alpha[s[left] - 'A']--; left++;`, set `maxFreq = *max_element(alpha.begin(), alpha.end());`.
   - Keeps `maxFreq` 100% exact for the current window `[left, right]`.
2. **Option 2 — Keep historical non-decreasing `maxFreq` (Strict `O(N)`):**
   - Omit updating `maxFreq` while shrinking.
   - **Why it still works:** `res` acts as a high-water mark (`oldMaxFreq + k`). A smaller future `trueMaxFreq` can never produce a valid window longer than `res`, and keeping `maxFreq` at `oldMaxFreq` caps `(right - left + 1) <= oldMaxFreq + k` until a strictly larger frequency arrives!
   - *(Note: This shortcut works **only** when maximizing window length; if counting valid windows or minimizing length, you must recompute `maxFreq`.)*

---

## 3. Complexity Comparison

| Metric | Option 1 (Recompute `maxFreq`) | Option 2 (Historical `maxFreq`) ⭐ |
| :--- | :--- | :--- |
| **Time Complexity** | $\mathcal{O}(26 \cdot N) = \mathcal{O}(N)$ | $\mathcal{O}(N)$ (no 26-letter scan on shrink) |
| **Space Complexity** | $\mathcal{O}(1)$ (`vector<int>(26, 0)`) | $\mathcal{O}(1)$ (`vector<int>(26, 0)`) |

---

## 4. Code

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>

using namespace std;

class Solution {
public:
    // Option 1: Recompute true maxFreq over 26 letters when shrinking (O(26*N) = O(N))
    int characterReplacementExact(string s, int k) {
        int left = 0;
        int res = 0;
        int n = s.size();
        vector<int> alpha(26, 0);
        int maxFreq = 0;

        for (int right = 0; right < n; right++) {
            alpha[s[right] - 'A']++;
            maxFreq = max(maxFreq, alpha[s[right] - 'A']);

            while ((right - left + 1) - maxFreq > k) {
                alpha[s[left] - 'A']--;
                left++;
                maxFreq = *max_element(alpha.begin(), alpha.end());
            }

            res = max(res, right - left + 1);
        }

        return res;
    }

    // Option 2: Historical non-decreasing maxFreq optimization (Strict O(N))
    int characterReplacement(string s, int k) {
        int left = 0;
        int res = 0;
        int n = s.size();
        vector<int> alpha(26, 0);
        int maxFreq = 0;

        for (int right = 0; right < n; right++) {
            alpha[s[right] - 'A']++;
            maxFreq = max(maxFreq, alpha[s[right] - 'A']);

            if ((right - left + 1) - maxFreq > k) {
                alpha[s[left] - 'A']--;
                left++;
            }

            res = max(res, right - left + 1);
        }

        return res;
    }
};

int main() {
    Solution sol;

    cout << "Test 1 (\"ABAB\", k=2): " << sol.characterReplacement("ABAB", 2) << " (Expected: 4)\n";
    cout << "Test 2 (\"AABABBA\", k=1): " << sol.characterReplacement("AABABBA", 1) << " (Expected: 4)\n";
    cout << "Test 3 (\"AAABBC\", k=1): " << sol.characterReplacement("AAABBC", 1) << " (Expected: 4)\n";

    return 0;
}
```
