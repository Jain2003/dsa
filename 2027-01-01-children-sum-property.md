# Check for Children Sum Property in a Binary Tree (GFG)

## Problem Description
Given a binary tree, return `true` if **every non-leaf node** has a value equal to the **sum of its left and right child values** (treating a missing child as `0`), and `false` otherwise.

Empty trees and **leaf nodes** are considered to satisfy the property by definition.

**Example 1:**
```text
        10
       /  \
      4    6
```
- **Input:** `[10, 4, 6]`
- **Output:** `true` (`4 + 6 = 10`, and leaves `4` and `6` are valid)

**Example 2:**
- **Input:** `[10, 10, null]`
- **Output:** `true` (`10 + 0 = 10`)

**Example 3:**
- **Input:** `[10, 3, 6]`
- **Output:** `false` (`3 + 6 = 9 != 10`)

---

## 1. The Critical Leaf-Node Base Case Bug

### ❌ Initial Draft Bug:
```cpp
if (!root) {
    return true;
}
int sum = 0;
if (root->left) sum += root->left->val;
if (root->right) sum += root->right->val;
if (sum == root->val) ...
```
- At any **leaf node** (e.g., `val = 4`, `left = nullptr`, `right = nullptr`), `!root` is `false`, `sum` stays `0`, and `sum == root->val` checks `0 == 4` $\rightarrow$ **falsely returns `false`!**

### ✅ Fix:
Include leaf nodes in the base case:
```cpp
if (!root || (!root->left && !root->right)) {
    return true;
}
```
Now only nodes with **at least one child** run the `sum == root->val` check before recursing into `left` and `right`.

---

## 2. Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N)$ — Every node is visited at most once.
- **Space Complexity:** $\mathcal{O}(H)$ auxiliary call-stack space ($\mathcal{O}(\log N)$ balanced, $\mathcal{O}(N)$ skewed).

---

## 3. Code

```cpp
#include <iostream>

using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
    TreeNode(int x, TreeNode* left, TreeNode* right) : val(x), left(left), right(right) {}
};

class Solution {
public:
    // =========================================================================
    // Top-Down DFS with Leaf-Node Base Case (O(N) Time, O(H) Space)
    // =========================================================================
    bool checkChildrenSum(TreeNode* root) {
        // Null node or leaf node automatically satisfies the property
        if (!root || (!root->left && !root->right)) {
            return true;
        }

        int sum = 0;
        if (root->left) {
            sum += root->left->val;
        }
        if (root->right) {
            sum += root->right->val;
        }

        if (sum != root->val) {
            return false;
        }

        return checkChildrenSum(root->left) && checkChildrenSum(root->right);
    }
};

void deleteTree(TreeNode* root) {
    if (!root) return;
    deleteTree(root->left);
    deleteTree(root->right);
    delete root;
}

int main() {
    Solution sol;

    TreeNode* t1 = new TreeNode(10, new TreeNode(4), new TreeNode(6));
    cout << "Test 1: " << (sol.checkChildrenSum(t1) ? "true" : "false") << " (Expected: true)\n";

    TreeNode* t2 = new TreeNode(10, new TreeNode(10), nullptr);
    cout << "Test 2: " << (sol.checkChildrenSum(t2) ? "true" : "false") << " (Expected: true)\n";

    TreeNode* t3 = new TreeNode(10, new TreeNode(3), new TreeNode(6));
    cout << "Test 3: " << (sol.checkChildrenSum(t3) ? "true" : "false") << " (Expected: false)\n";

    deleteTree(t1);
    deleteTree(t2);
    deleteTree(t3);
    return 0;
}
```
