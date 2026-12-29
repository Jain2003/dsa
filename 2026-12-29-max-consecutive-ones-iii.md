# Max Consecutive Ones III (LeetCode 1004)

## Problem Description
Given a binary array `nums` and an integer `k`, return the maximum number of consecutive `1`'s in the array if you can flip at most `k` `0`'s.

**Example 1:**
- **Input:** `nums = [1, 1, 1, 0, 0, 0, 1, 1, 1, 1, 0]`, `k = 2`
- **Output:** `6`
- **Explanation:** `[1, 1, 1, 0, 0, 1, 1, 1, 1, 1, 1]` (flipping the `0`s at indices `5` and `10` gives a contiguous run of `6` ones).

**Example 2:**
- **Input:** `nums = [0, 0, 1, 1, 0, 0, 1, 1, 1, 0, 1, 1, 0, 0, 0, 1, 1, 1, 1]`, `k = 3`
- **Output:** `10`

---

## 1. Intuition: Reframing as a Variable Sliding Window

Instead of deciding *which* `k` zeros to flip, reframe the problem as:
> **"What is the longest contiguous subarray `[l, r]` that contains at most `k` zeros?"**

If a window `[l, r]` contains $\le k$ zeros, we can flip all of them to `1`s, yielding `r - l + 1` consecutive `1`s.

### Expand-Then-Shrink Pattern:
1. Expand `r` from `0` to `n - 1` (never manually increment `r` inside a `for` loop that already increments `r`).
2. Always include `nums[r]` first: if `nums[r] == 0`, increment `zeros`.
3. While `zeros > k` (invalid window), shrink from the left:
   - Check `if (nums[l] == 0) zeros--;` **before** incrementing `l++`.
4. Once `zeros <= k`, update `res = max(res, r - l + 1)`.

---

## 2. Bugs Avoided from Initial Attempt

1. **Double-incrementing `r`:** Calling `r++` inside a `for (...; r++)` loop skips elements and skews `r - l + 1`.
2. **Checking `zeros <= k` before shrinking:** Allowing `zeros` to reach `k + 1` before updating `res`, or skipping the count of `nums[r]` in the `else` branch.
3. **Missing braces `{}` on `if (nums[l] == 0)`:** Leaving `l++` outside the `if` while intending it inside, or incrementing `l++` *before* checking `nums[l] == 0` (which skips checking the outgoing element).

---

## 3. Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N)$ — Both `r` and `l` advance at most $N$ times across the entire array.
- **Space Complexity:** $\mathcal{O}(1)$ auxiliary space.

---

## 4. Code

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

using namespace std;

class Solution {
public:
    // =========================================================================
    // Variable Sliding Window: At Most k Zeros (O(N) Time, O(1) Space)
    // =========================================================================
    int longestOnes(vector<int>& nums, int k) {
        int zeros = 0;
        int l = 0;
        int res = 0;
        int n = nums.size();

        for (int r = 0; r < n; r++) {
            if (nums[r] == 0) {
                zeros++;
            }

            while (zeros > k) {
                if (nums[l] == 0) {
                    zeros--;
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

    vector<int> nums1 = {1, 1, 1, 0, 0, 0, 1, 1, 1, 1, 0};
    cout << "Test 1: " << sol.longestOnes(nums1, 2) << " (Expected: 6)\n";

    vector<int> nums2 = {0, 0, 1, 1, 0, 0, 1, 1, 1, 0, 1, 1, 0, 0, 0, 1, 1, 1, 1};
    cout << "Test 2: " << sol.longestOnes(nums2, 3) << " (Expected: 10)\n";

    vector<int> nums3 = {0, 0, 0};
    cout << "Test 3 (k=0): " << sol.longestOnes(nums3, 0) << " (Expected: 0)\n";

    return 0;
}
```
