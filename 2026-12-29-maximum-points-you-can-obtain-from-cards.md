# Maximum Points You Can Obtain from Cards (LeetCode 1423)

## Problem Description
There are several cards arranged in a row, and each card has an associated number of points given in the integer array `cardPoints`.

In one step, you can take **one card from the beginning or from the end** of the row. You have to take **exactly `k` cards**.

Your score is the sum of the points of the cards you have taken. Return the **maximum score** you can obtain.

**Example 1:**
- **Input:** `cardPoints = [1, 2, 3, 4, 5, 6, 1]`, `k = 3`
- **Output:** `12`
- **Explanation:** Take the three cards on the right (`1 + 6 + 5 = 12`).

---

## 1. Intuition: From Peeling Ends to a Contiguous Middle Window

Because you can only peel cards off the very front or very back of whatever cards remain, any valid sequence of `k` picks **always** results in:
- **`L` cards from the left end**, and
- **`R` cards from the right end**, where **`L + R = k`**.

For `cardPoints = [1, 2, 3, 4, 5, 6, 1]`, `k = 3`:
- `3` left + `0` right $\rightarrow$ `(1 + 2 + 3) = 6`
- `2` left + `1` right $\rightarrow$ `(1 + 2) + (1) = 4`
- `1` left + `2` right $\rightarrow$ `(1) + (6 + 1) = 8`
- `0` left + `3` right $\rightarrow$ `(5 + 6 + 1) = 12` ✅

### The Complement Insight (Sliding Window):
Whichever `k` cards you take from the ends, the remaining **`r = n - k` untouched cards** form **one contiguous subarray in the middle**!
$$\text{Max Score} = \text{totalSum} - \min(\text{sum of any contiguous subarray of length } n - k)$$

---

## 2. Debugging the Initial Sliding Window Bug

### ❌ What Went Wrong in the First Attempt:
```cpp
// Initial window summed indices [0 .. r-1]; right starts at r
while (right < cardPoints.size()) {
    left++;   // Bug: incremented BEFORE subtracting cardPoints[left]
    right++;  // Bug: incremented BEFORE adding cardPoints[right]
    if (right < cardPoints.size()) {
        sum = sum - cardPoints[left] + cardPoints[right];
    }
    ...
}
```
- Incrementing `left` and `right` **before** updating `sum` meant:
  1. Index `0` was never removed from the window (index `1` was removed instead).
  2. Index `r` was skipped completely (index `r + 1` was added instead).
- Also, when `k == n` (`r = n - k = 0`), returning `totalSum` directly avoids running an empty-window loop.

### ✅ The Fix:
Update `sum` **first** using the outgoing `left` and incoming `right`, then advance both pointers:
```cpp
while (right < cardPoints.size()) {
    sum = sum - cardPoints[left] + cardPoints[right];
    left++;
    right++;
    minScore = min(minScore, sum);
}
```

---

## 3. Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N)$ — One pass to compute `totalSum` and one sliding-window pass of length $N - k$.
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
    int maxScore(vector<int>& cardPoints, int k) {
        int n = cardPoints.size();
        int totalSum = 0;
        for (int i = 0; i < n; i++) {
            totalSum += cardPoints[i];
        }

        int r = n - k;
        if (r == 0) {
            return totalSum; // Taking all cards
        }

        int left = 0;
        int right = r;
        int sum = 0;
        for (int i = left; i < right; i++) {
            sum += cardPoints[i];
        }

        int minScore = sum;
        while (right < n) {
            sum = sum - cardPoints[left] + cardPoints[right];
            left++;
            right++;
            minScore = min(minScore, sum);
        }

        return totalSum - minScore;
    }
};

int main() {
    Solution sol;

    vector<int> cards1 = {1, 2, 3, 4, 5, 6, 1};
    cout << "Test 1: " << sol.maxScore(cards1, 3) << " (Expected: 12)\n";

    vector<int> cards2 = {2, 2, 2};
    cout << "Test 2: " << sol.maxScore(cards2, 2) << " (Expected: 4)\n";

    vector<int> cards3 = {9, 7, 7, 9, 7, 7, 9};
    cout << "Test 3: " << sol.maxScore(cards3, 7) << " (Expected: 55)\n";

    return 0;
}
```
