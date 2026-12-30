# Binary Subarrays With Sum (LeetCode 930)

## Problem Description
Given a binary array `nums` and an integer `goal`, return the number of **non-empty subarrays** with a sum equal to `goal`.

A **subarray** is a contiguous part of the array.

**Example 1:**
- **Input:** `nums = [1, 0, 1, 0, 1]`, `goal = 2`
- **Output:** `4`
- **Explanation:** The `4` subarrays are `[1, 0, 1]` (`0..2`), `[1, 0, 1, 0]` (`0..3`), `[0, 1, 0, 1]` (`1..4`), and `[1, 0, 1]` (`2..4`).

**Example 2:**
- **Input:** `nums = [0, 0, 0, 0, 0]`, `goal = 0`
- **Output:** `15`

---

## 1. Why a Naive Exact-Sum Sliding Window Fails

```cpp
// Buggy draft:
for (int right = 0; right < n; right++) {
    sum += nums[right];
    if (sum == goal) count++;
    while (sum > goal) {
        sum -= nums[left];
        left++;
    }
}
```

Two bugs cause missed subarrays:
1. **Order of `while` vs. `if`:** When `sum` exceeds `goal`, `if (sum == goal)` ran *before* shrinking `left`, so bringing `sum` back to `goal` isn't counted.
2. **Leading `0`s create multiple valid `left` positions for the same `right`:** Even after moving `while` above `if`, `count++` only adds `1` subarray (`[left, right]`), missing shorter valid subarrays formed by skipping leading `0`s (e.g., at `right = 4` in `[1, 0, 1, 0, 1]`, both `[0, 1, 0, 1]` and `[1, 0, 1]` are valid).

---

## 2. Approach 1: Difference of `atMost` Windows (`atMost(goal) - atMost(goal - 1)`)

Because `nums[i] >= 0`, the condition `sum <= k` **is monotonic** under shrinking:
- If `[left, right]` has `sum <= k`, then every subarray `[s, right]` with `s` in `[left .. right]` also has `sum <= k` — adding `right - left + 1` valid subarrays ending at `right`.
- Every subarray with `sum < goal` is counted in **both** `atMost(goal)` and `atMost(goal - 1)`, so subtracting cancels them out completely:
  $$\text{exact}(goal) = \text{atMost}(goal) - \text{atMost}(goal - 1)$$
- Guard `if (k < 0) return 0;` for when `goal == 0` (`goal - 1 == -1`).

---

## 3. Approach 2: Single-Pass Sliding Window with `prefixZeros` ⭐

Trim leading `0`s from the front of `[left, right]` so `left` sits on the first `1` (or at `right` when `goal == 0`), while `prefixZeros` tracks how many contiguous `0`s sit right in front of `left`:

```text
... [ 0, 0, 0 ] [ 1, ..., right ]
      ^^^^^^^^    ^
    prefixZeros  left   (minimal window with sum == goal)
```

- Whenever `nums[left] == 0` (with `left < right`), peel it off and increment `prefixZeros++`.
- Whenever `nums[left] == 1` is dropped (`sum > goal`), reset `prefixZeros = 0` because zeros before that `1` can no longer be prepended.
- Whenever `sum == goal`, add **`1 + prefixZeros`** to `count`.

### Trace on `nums = [1, 0, 1, 0, 1]`, `goal = 2`:

| `r` | `nums[r]` | `while` action | `left` | `prefixZeros` | `sum` | `count` |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| `0` | `1` | `left == right` (skip) | `0` | `0` | `1` | `0` |
| `1` | `0` | `nums[0] == 1`, `sum <= 2` | `0` | `0` | `1` | `0` |
| `2` | `1` | `nums[0] == 1`, `sum <= 2` | `0` | `0` | `2` | `1` (`[1,0,1]`) |
| `3` | `0` | `nums[0] == 1`, `sum <= 2` | `0` | `0` | `2` | `2` (`[1,0,1,0]`) |
| `4` | `1` | Drop `1` (`prefixZeros=0`), drop `0` (`prefixZeros=1`) | `2` | `1` | `2` | `2 + (1 + 1) =` **`4`** |

---

## 4. Complexity Analysis

Both approaches run in:
- **Time Complexity:** $\mathcal{O}(N)$
- **Space Complexity:** $\mathcal{O}(1)$

---

## 5. Code

```cpp
#include <iostream>
#include <vector>

using namespace std;

class Solution {
    int atMost(vector<int>& nums, int k) {
        if (k < 0) {
            return 0;
        }
        int left = 0;
        int sum = 0;
        int count = 0;
        int n = nums.size();

        for (int right = 0; right < n; right++) {
            sum += nums[right];
            while (sum > k) {
                sum -= nums[left];
                left++;
            }
            count += right - left + 1;
        }
        return count;
    }

public:
    // Approach 1: atMost(goal) - atMost(goal - 1) (O(N) Time, O(1) Space)
    int numSubarraysWithSumAtMost(vector<int>& nums, int goal) {
        return atMost(nums, goal) - atMost(nums, goal - 1);
    }

    // Approach 2: Single-Pass Sliding Window with prefixZeros (O(N) Time, O(1) Space)
    int numSubarraysWithSum(vector<int>& nums, int goal) {
        int left = 0;
        int count = 0;
        int sum = 0;
        int prefixZeros = 0;
        int n = nums.size();

        for (int right = 0; right < n; right++) {
            sum += nums[right];

            while (left < right && (nums[left] == 0 || sum > goal)) {
                if (nums[left] == 1) {
                    prefixZeros = 0;
                } else {
                    prefixZeros++;
                }
                sum -= nums[left];
                left++;
            }

            if (sum == goal) {
                count += 1 + prefixZeros;
            }
        }

        return count;
    }
};

int main() {
    Solution sol;

    vector<int> n1 = {1, 0, 1, 0, 1};
    cout << "Test 1: " << sol.numSubarraysWithSum(n1, 2) << " (Expected: 4)\n";

    vector<int> n2 = {0, 0, 0, 0, 0};
    cout << "Test 2: " << sol.numSubarraysWithSum(n2, 0) << " (Expected: 15)\n";

    vector<int> n3 = {1, 0, 0, 0, 0};
    cout << "Test 3: " << sol.numSubarraysWithSum(n3, 2) << " (Expected: 0)\n";

    return 0;
}
```
