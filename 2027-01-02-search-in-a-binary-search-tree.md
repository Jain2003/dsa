# Search in a Binary Search Tree (LeetCode 700)

## Problem Description
You are given the `root` of a **binary search tree (BST)** and an integer `val`.

Find the node in the BST whose value equals `val` and return the **subtree rooted with that node**. If such a node does not exist, return `nullptr`.

**Example 1:**
```text
        4
       / \
      2   7
     / \
    1   3
```
- **Input:** `root = [4, 2, 7, 1, 3]`, `val = 2`
- **Output:** `[2, 1, 3]`

**Example 2:**
- **Input:** `root = [4, 2, 7, 1, 3]`, `val = 5`
- **Output:** `[]` (`nullptr`)

---

## 1. Intuition: Using the BST Ordering Property

At any node `root`:
- If `!root` or `root->val == val`, return `root` (`nullptr` if not found, or the matching subtree root).
- If `val > root->val`, the target can only be in `root->right`.
- If `val < root->val`, the target can only be in `root->left`.

### Recursive Pitfall Avoided: Missing `return`
```cpp
// Buggy: computes result and throws it away (Undefined Behavior / non-void return error)
if (val > root->val) {
    searchBST(root->right, val);
}
```
- Always write `return searchBST(...)` so the found pointer (or `nullptr`) propagates back up!

### Iterative Optimization (`O(1)` Extra Space)
Because BST search follows only **one** branch per step (tail recursion), we can replace recursion with a `while` loop:
```cpp
while (root && root->val != val) {
    root = (val > root->val) ? root->right : root->left;
}
return root;
```

---

## 2. Complexity Comparison

| Metric | Recursive DFS | Iterative Loop ⭐ |
| :--- | :--- | :--- |
| **Time Complexity** | $\mathcal{O}(H)$ ($\mathcal{O}(\log N)$ balanced, $\mathcal{O}(N)$ skewed) | $\mathcal{O}(H)$ ($\mathcal{O}(\log N)$ balanced, $\mathcal{O}(N)$ skewed) |
| **Space Complexity** | $\mathcal{O}(H)$ call-stack space | $\mathcal{O}(1)$ auxiliary space |

---

## 3. Code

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
public:
    // Recursive BST Search (O(H) Time, O(H) Space)
    TreeNode* searchBSTRecursive(TreeNode* root, int val) {
        if (!root || root->val == val) {
            return root;
        }
        if (val > root->val) {
            return searchBSTRecursive(root->right, val);
        }
        return searchBSTRecursive(root->left, val);
    }

    // Iterative BST Search (O(H) Time, O(1) Space)
    TreeNode* searchBST(TreeNode* root, int val) {
        while (root && root->val != val) {
            root = (val > root->val) ? root->right : root->left;
        }
        return root;
    }
};

void deleteTree(TreeNode* root) {
    if (!root) return;
    deleteTree(root->left);
    deleteTree(root->right);
    delete root;
}

int main() {
    TreeNode* root = new TreeNode(
        4,
        new TreeNode(2, new TreeNode(1), new TreeNode(3)),
        new TreeNode(7)
    );

    Solution sol;
    TreeNode* found = sol.searchBST(root, 2);
    cout << "Search 2: " << (found ? to_string(found->val) : "null") << " (Expected: 2)\n";

    TreeNode* missing = sol.searchBST(root, 5);
    cout << "Search 5: " << (missing ? to_string(missing->val) : "null") << " (Expected: null)\n";

    deleteTree(root);
    return 0;
}
```
