# Lemonade Change (LeetCode 860)

## Problem Description
At a lemonade stand, each lemonade costs `$5`. Customers are standing in a queue to buy from you and order one at a time (in the order specified by `bills`). Each customer will only buy one lemonade and pay with either a `$5`, `$10`, or `$20` bill.

You must provide the correct change to each customer so that the net transaction is that the customer pays `$5`.

Note that you begin with **no change in hand**.

Return `true` if you can provide every customer with the correct change, or `false` otherwise.

**Example 1:**
- **Input:** `bills = [5, 5, 5, 10, 20]`
- **Output:** `true`
- **Explanation:**
  - 1st customer: pays `$5`, no change needed. We have: three `$5` bills.
  - 4th customer: pays `$10`, change is `$5`. We give one `$5` bill.
  - 5th customer: pays `$20`, change is `$15`. We give one `$10` and one `$5` bill.
  - All customers got change. Return `true`.

**Example 2:**
- **Input:** `bills = [5, 5, 10, 10, 20]`
- **Output:** `false`
- **Explanation:**
  - For the first two customers, we collect two `$5` bills.
  - For the next two customers, we collect two `$10` bills and give out two `$5` bills (leaving us with zero `$5` bills and two `$10` bills).
  - For the last customer (pays `$20`), change needed is `$15`.
  - We have two `$10` bills in hand, but we cannot make `$15` without a `$5` bill!
  - Return `false`.

---

## 1. Analysis of Your Code & The Critical Flaw

### Your Code:
```cpp
int changeAvailable = 0; // Total dollar amount tracker
for (int i = 0; i < bills.size(); i++) {
    int changeback = bills[i] - 5;
    ...
    if (changeback <= changeAvailable) {
        changeAvailable -= changeback;
        changeAvailable += bills[i];
    } else {
        return false;
    }
}
```

### ❌ The Core Flaw: Tracking Total Money vs. Tracking Specific Denominations
You tracked total money (`changeAvailable += 5`, etc.) as a single scalar amount. 
**Real cash registers cannot break a `$10` bill into two `$5` bills out of thin air!**

#### Counterexample where your code fails:
`bills = [5, 5, 10, 10, 20]`
1. `bills[0] = 5`: `changeAvailable = 5`
2. `bills[1] = 5`: `changeAvailable = 10`
3. `bills[2] = 10`: change needed = 5. `10 >= 5` $\implies$ `changeAvailable = 10 - 5 + 10 = 15`.
   *(In reality, our drawer has zero `$5` bills and one `$10` bill!)*
4. `bills[3] = 10`: change needed = 5. `15 >= 5` $\implies$ `changeAvailable = 15 - 5 + 10 = 20`.
   *(In reality, our drawer has zero `$5` bills and two `$10` bills!)*
5. `bills[4] = 20`: change needed = 15.
   - Your code checks: `15 <= changeAvailable (20)` $\implies$ **Returns `true`!**
   - **Ground Truth:** You have NO `$5` bills left, only two `$10` bills ($10 + 10 = 20$). You **cannot** give `$15` in change!
   - Your code outputs `true`, but the correct answer is **`false`**!

---

## 2. The Correct Greedy Approach: Individual Denomination Tracking

We only need to track the count of **`$5`** and **`$10`** bills (we never give `$20` bills as change):

1. **Customer gives `$5`:**
   - No change needed.
   - Increment `five++`.

2. **Customer gives `$10`:**
   - Change needed: `$5`.
   - If `five > 0`: `five--`, `ten++`.
   - Else: cannot give change $\implies$ return `false`.

3. **Customer gives `$20`:**
   - Change needed: `$15`.
   - **Greedy Choice:** Prefer giving **one `$10` and one `$5`** over **three `$5` bills**!
     - Why? `$5` bills are much more versatile (they can be used for both `$10` and `$20` change, whereas `$10` bills can only be used for `$20` change). Always save `$5` bills whenever possible!
   - If `ten > 0 && five > 0`:
     - `ten--`, `five--`.
   - Else if `five >= 3`:
     - `five -= 3`.
   - Else:
     - Cannot give change $\implies$ return `false`.

---

## 3. Complexity Comparison

| Metric | Your Approach (Total Cash Pool) | Greedy Denomination Counters ⭐ |
| :--- | :--- | :--- |
| **Correctness** | ❌ Fails on `[5, 5, 10, 10, 20]` | ✅ **100% Correct on all test cases** |
| **Time Complexity** | $\mathcal{O}(N)$ | $\mathcal{O}(N)$ |
| **Space Complexity** | $\mathcal{O}(1)$ | $\mathcal{O}(1)$ (two integer variables) |

---

## 4. Code

```cpp
#include <iostream>
#include <vector>

using namespace std;

class Solution {
public:
    // =========================================================================
    // Optimal Greedy Strategy: Denomination Tracking (O(N) Time, O(1) Space)
    // =========================================================================
    bool lemonadeChange(vector<int>& bills) {
        int five = 0;
        int ten = 0;

        for (int bill : bills) {
            if (bill == 5) {
                five++;
            } 
            else if (bill == 10) {
                if (five == 0) {
                    return false; // Cannot provide $5 change
                }
                five--;
                ten++;
            } 
            else { // bill == 20 (Change needed = $15)
                // Greedy choice: Give $10 + $5 first, preserving flexible $5 bills
                if (ten > 0 && five > 0) {
                    ten--;
                    five--;
                } 
                else if (five >= 3) {
                    five -= 3;
                } 
                else {
                    return false; // Cannot provide $15 change
                }
            }
        }

        return true;
    }
};

int main() {
    Solution sol;

    // Test Case 1: [5, 5, 5, 10, 20] -> Expected: true
    vector<int> bills1 = {5, 5, 5, 10, 20};
    cout << "Test 1: " << (sol.lemonadeChange(bills1) ? "true" : "false") << " (Expected: true)\n";

    // Test Case 2: [5, 5, 10, 10, 20] -> Expected: false (Your previous code failed this!)
    vector<int> bills2 = {5, 5, 10, 10, 20};
    cout << "Test 2: " << (sol.lemonadeChange(bills2) ? "true" : "false") << " (Expected: false)\n";

    // Test Case 3: [10, 10] -> Expected: false
    vector<int> bills3 = {10, 10};
    cout << "Test 3: " << (sol.lemonadeChange(bills3) ? "true" : "false") << " (Expected: false)\n";

    return 0;
}
```
