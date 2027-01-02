# Binary Tree Right Side View (LeetCode 199)

## Problem Description
Given the `root` of a binary tree, imagine yourself standing on the **right side** of it; return the values of the nodes you can see ordered from **top to bottom**.

**Example 1:**
```text
        1          (depth 0)
       / \
      2   3        (depth 1)
       \   \
        5   4      (depth 2)
```
- **Input:** `root = [1, 2, 3, null, 5, null, 4]`
- **Output:** `[1, 3, 4]`

**Example 2 (Deeper Left Subtree):**
```text
          1        (depth 0)
         / \
        2   3      (depth 1)
       /
      4            (depth 2)
     /
    5              (depth 3)
```
- **Input:** `root = [1, 2, 3, 4, null, null, null, 5]`
- **Output:** `[1, 3, 4, 5]`

---

## 1. Why Walking Only `right` (with `else left`) Fails

```cpp
// Buggy draft:
if (root->right) {
    righttraversal(root->right, rightView);
} else {
    righttraversal(root->left, rightView);
}
```
- In Example 2 (`[1, 2, 3, 4, null, null, null, 5]`), `1->right` (`3`) exists, so this skips `1->left` (`2`) completely and outputs `[1, 3]` instead of `[1, 3, 4, 5]`.
- Right Side View needs the **rightmost node at every depth**, even when the right branch terminates early and a deeper left branch sticks out below it.

---

## 2. Optimal Fix: Reverse Preorder DFS (`Root -> Right -> Left`) + `depth == rightView.size()`

Always visit **both** `root->right` and `root->left`, exploring **`right` first**:
- `rightView.size()` tracks **how many depths (`0, 1, ..., d - 1`) already have their rightmost node recorded**.
- The **very first time** DFS reaches a new `depth`, `depth == static_cast<int>(rightView.size())` is `true` $\rightarrow$ push `root->val` (now `rightView.size()` increases by `1`).
- Any later node visited at that same `depth` sees `depth < rightView.size()` and is skipped, while DFS still continues down into its children in case deeper levels exist on the left!

*(Alternative: Standard BFS level order traversal taking the last element `i == n - 1` of each level.)*

---

## 3. Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N)$ — Every node is visited once so no deeper left branch is missed.
- **Space Complexity:** $\mathcal{O}(H)$ auxiliary call-stack space ($\mathcal{O}(\log N)$ balanced, $\mathcal{O}(N)$ skewed).

---

## 4. Code

```cpp
#include <iostream>
#include <vector>

using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
    TreeNode(int x, TreeNode* left, TreeNode* right) : val(x), left(left), right(right) {}
};

class Solution {
    // =========================================================================
    // Reverse Preorder DFS: Root -> Right -> Left (O(N) Time, O(H) Space)
    // =========================================================================
    void dfs(TreeNode* root, int depth, vector<int>& rightView) {
        if (!root) {
            return;
        }

        // First node visited at this depth (since right is explored before left)
        if (depth == static_cast<int>(rightView.size())) {
            rightView.push_back(root->val);
        }

        dfs(root->right, depth + 1, rightView);
        dfs(root->left, depth + 1, rightView);
    }

public:
    vector<int> rightSideView(TreeNode* root) {
        vector<int> rightView;
        dfs(root, 0, rightView);
        return rightView;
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

    // Example 1: [1, 2, 3, null, 5, null, 4] -> [1, 3, 4]
    TreeNode* r1 = new TreeNode(
        1,
        new TreeNode(2, nullptr, new TreeNode(5)),
        new TreeNode(3, nullptr, new TreeNode(4))
    );
    vector<int> v1 = sol.rightSideView(r1);
    cout << "Test 1: [";
    for (int i = 0; i < static_cast<int>(v1.size()); i++) {
        cout << v1[i] << (i + 1 < static_cast<int>(v1.size()) ? ", " : "");
    }
    cout << "] (Expected: [1, 3, 4])\n";

    // Example 2: [1, 2, 3, 4, null, null, null, 5] -> [1, 3, 4, 5]
    TreeNode* r2 = new TreeNode(
        1,
        new TreeNode(2, new TreeNode(4, new TreeNode(5), nullptr), nullptr),
        new TreeNode(3)
    );
    vector<int> v2 = sol.rightSideView(r2);
    cout << "Test 2: [";
    for (int i = 0; i < static_cast<int>(v2.size()); i++) {
        cout << v2[i] << (i + 1 < static_cast<int>(v2.size()) ? ", " : "");
    }
    cout << "] (Expected: [1, 3, 4, 5])\n";

    deleteTree(r1);
    deleteTree(r2);
    return 0;
}
```
