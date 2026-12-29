# Number of Substrings Containing All Three Characters (LeetCode 1358)

## Problem Description
Given a string `s` consisting only of characters `'a'`, `'b'`, and `'c'`, return the **number of substrings** containing **at least one occurrence** of all three characters `'a'`, `'b'`, and `'c'`.

**Example 1:**
- **Input:** `s = "abcabc"`
- **Output:** `10`
- **Explanation:** The substrings containing at least one `'a'`, `'b'`, and `'c'` are `"abc"`, `"abca"`, `"abcab"`, `"abcabc"`, `"bca"`, `"bcab"`, `"bcabc"`, `"cab"`, `"cabc"`, and `"abc"`.

**Example 2:**
- **Input:** `s = "aaacb"`
- **Output:** `3`
- **Explanation:** `"aaacb"`, `"aacb"`, `"acb"`.

**Example 3:**
- **Input:** `s = "abc"`
- **Output:** `1`

---

## 1. Intuition: Counting All Valid Extensions (`count += n - right`)

Once a window `[left, right]` contains at least one `'a'`, `'b'`, and `'c'`, adding more characters to the right **can never break** the condition:
- Every substring starting at `left` and ending at `right, right + 1, ..., n - 1` is automatically valid!
- That immediately contributes **`n - right`** valid substrings for the current `left`.

### Sliding Window Algorithm:
1. Maintain `int freqs[3] = {};` for `'a'`, `'b'`, `'c'` inside `[left, right]`.
2. Expand `right` from `0` to `n - 1` and increment `freqs[s[right] - 'a']++`.
3. **While** all three characters are present (`freqs[0] > 0 && freqs[1] > 0 && freqs[2] > 0`):
   - Add `n - right` to `count`.
   - Shrink from the left (`freqs[s[left] - 'a']--; left++;`) to count for the next starting index `left`.

*(Alternative equivalent view: Track the last seen index `last[3] = {-1, -1, -1}` of `'a'`, `'b'`, `'c'`; ending at `right`, every start index in `0 .. min({last[0], last[1], last[2]})` is valid, contributing `1 + min({last[0], last[1], last[2]})` substrings.)*

---

## 2. Step-by-Step Trace: `s = "abcabc"` (`n = 6`)

| `right` | `s[right]` | Window `[left, right]` | `while` valid? | Substrings Added (`n - right`) | `left` after | Total `count` |
| :---: | :---: | :--- | :---: | :--- | :---: | :---: |
| `0` | `'a'` | `"a"` | No | `0` | `0` | `0` |
| `1` | `'b'` | `"ab"` | No | `0` | `0` | `0` |
| `2` | `'c'` | `"abc"` | Yes (`left = 0`) | `6 - 2 = 4` (`"abc"`, `"abca"`, `"abcab"`, `"abcabc"`) | `1` | `4` |
| `3` | `'a'` | `"bca"` | Yes (`left = 1`) | `6 - 3 = 3` (`"bca"`, `"bcab"`, `"bcabc"`) | `2` | `7` |
| `4` | `'b'` | `"cab"` | Yes (`left = 2`) | `6 - 4 = 2` (`"cab"`, `"cabc"`) | `3` | `9` |
| `5` | `'c'` | `"abc"` | Yes (`left = 3`) | `6 - 5 = 1` (`"abc"`) | `4` | **`10`** |

---

## 3. Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N)$ — Both `right` and `left` advance at most $N$ times across `s`.
- **Space Complexity:** $\mathcal{O}(1)$ — Fixed size-3 frequency array.

*(Note: For LeetCode's constraint $n \le 5 \times 10^4$, max substrings is $\approx 1.25 \times 10^9 < \text{INT\_MAX}$, so `int` suffices; for $n \ge 65{,}536$, accumulate in `long long`.)*

---

## 4. Code

```cpp
#include <iostream>
#include <string>

using namespace std;

class Solution {
public:
    // =========================================================================
    // Monotonic Sliding Window: Count Valid Extensions (O(N) Time, O(1) Space)
    // =========================================================================
    int numberOfSubstrings(string s) {
        int n = s.size();
        int left = 0;
        int count = 0;
        int freqs[3] = {};

        for (int right = 0; right < n; right++) {
            freqs[s[right] - 'a']++;

            while (freqs[0] > 0 && freqs[1] > 0 && freqs[2] > 0) {
                count += n - right; // Every extension [left .. right..n-1] is valid
                freqs[s[left] - 'a']--;
                left++;
            }
        }

        return count;
    }
};

int main() {
    Solution sol;

    cout << "Test 1 (\"abcabc\"): " << sol.numberOfSubstrings("abcabc") << " (Expected: 10)\n";
    cout << "Test 2 (\"aaacb\"): " << sol.numberOfSubstrings("aaacb") << " (Expected: 3)\n";
    cout << "Test 3 (\"abc\"): " << sol.numberOfSubstrings("abc") << " (Expected: 1)\n";

    return 0;
}
```
