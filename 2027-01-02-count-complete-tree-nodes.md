# Count Complete Tree Nodes (LeetCode 222)

## Problem Description
Given the `root` of a **complete binary tree**, return the number of nodes in the tree.

Design an algorithm that runs in **less than $\mathcal{O}(N)$** time complexity.

**Example 1:**
```text
          1
        /   \
       2     3
      / \   /
     4   5 6
```
- **Input:** `root = [1, 2, 3, 4, 5, 6]`
- **Output:** `6`

**Example 2:**
- **Input:** `root = []`
- **Output:** `0`

**Example 3:**
- **Input:** `root = [1]`
- **Output:** `1`

---

## 1. Why Standard DFS Fails the Time Constraint

A standard DFS traversal visits every node ($\Theta(N)$) and ignores the **Complete Binary Tree** guarantee (every level is completely filled except possibly the last, which is filled from left to right).

---

## 2. Optimal Intuition: `leftHeight == rightHeight` Perfect Subtree Shortcut

At any node `root`, measure two extreme spines:
- **`lh = leftHeight(root)`:** Walk **only `->left`** until `nullptr`.
- **`rh = rightHeight(root)`:** Walk **only `->right`** until `nullptr`.

1. **If `lh == rh`:** Because the tree is *complete*, equal leftmost and rightmost spine lengths prove the entire subtree is a **Perfect Binary Tree**—return `(1 << lh) - 1` ($2^{lh} - 1$) in $\mathcal{O}(1)$ with **no** further recursion!
2. **If `lh != rh`:** Recurse on `1 + countNodes(root->left) + countNodes(root->right)`.
   - Crucially, in a complete binary tree, **at least one** of `left` or `right` is guaranteed to be a perfect binary tree (`lh == rh`) and terminate immediately!
   - Thus recursion only continues down **one** branch per depth level.

### Trace Comparison:
- **`[1, 2, 3, 4, 5, 6, 7]` (Perfect + Complete):**
  - At root `1`: `lh = 3` (`1 -> 2 -> 4`), `rh = 3` (`1 -> 3 -> 7`).
  - `lh == rh` $\rightarrow$ returns `(1 << 3) - 1 = 7` immediately at the root!
- **`[1, 2, 3, 4, 5, 6]` (Complete, NOT Perfect):**
  - At root `1`: `lh = 3` (`1 -> 2 -> 4`), `rh = 2` (`1 -> 3 -> nullptr` because `6` is `3->left`, and `3->right` is missing!).
  - `lh != rh` $\rightarrow$ recurses:
    - Left subtree `[2, 4, 5]`: `lh == rh == 2` $\rightarrow$ returns `3` immediately.
    - Right subtree `[3, 6]`: `lh = 2 != rh = 1` $\rightarrow$ `1 + 1 + 0 = 2`.
  - Total: `1 + 3 + 2 = 6` ✅.

---

## 3. Complexity Analysis

- **Time Complexity:** $\mathcal{O}((\log N)^2)$ — At most $\mathcal{O}(\log N)$ recursive levels, each performing $\mathcal{O}(\log N)$ spine-height walks.
- **Space Complexity:** $\mathcal{O}(\log N)$ auxiliary call-stack space (a complete binary tree is always balanced).

---

## 4. Code

```cpp
#include <iostream>

using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode() : val(0), left(nullptr), right(nullptr) {}
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
    TreeNode(int x, TreeNode* left, TreeNode* right) : val(x), left(left), right(right) {}
};

class Solution {
    int rightHeight(TreeNode* root) {
        int h = 0;
        while (root) {
            h++;
            root = root->right;
        }
        return h;
    }

    int leftHeight(TreeNode* root) {
        int h = 0;
        while (root) {
            h++;
            root = root->left;
        }
        return h;
    }

public:
    // =========================================================================
    // Perfect-Subtree Binary Recursion (O((log N)^2) Time, O(log N) Space)
    // =========================================================================
    int countNodes(TreeNode* root) {
        if (!root) {
            return 0;
        }

        int lh = leftHeight(root);
        int rh = rightHeight(root);

        if (lh == rh) {
            return (1 << lh) - 1;
        }

        return 1 + countNodes(root->left) + countNodes(root->right);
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

    // [1, 2, 3, 4, 5, 6] -> 6
    TreeNode* t1 = new TreeNode(
        1,
        new TreeNode(2, new TreeNode(4), new TreeNode(5)),
        new TreeNode(3, new TreeNode(6), nullptr)
    );
    cout << "Test 1: " << sol.countNodes(t1) << " (Expected: 6)\n";

    // [1, 2, 3, 4, 5, 6, 7] -> 7
    TreeNode* t2 = new TreeNode(
        1,
        new TreeNode(2, new TreeNode(4), new TreeNode(5)),
        new TreeNode(3, new TreeNode(6), new TreeNode(7))
    );
    cout << "Test 2: " << sol.countNodes(t2) << " (Expected: 7)\n";

    cout << "Test 3 (empty): " << sol.countNodes(nullptr) << " (Expected: 0)\n";

    deleteTree(t1);
    deleteTree(t2);
    return 0;
}
```
