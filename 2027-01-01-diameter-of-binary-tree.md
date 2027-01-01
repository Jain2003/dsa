# Diameter of Binary Tree (LeetCode 543)

## Problem Description
Given the `root` of a binary tree, return the length of the **diameter** of the tree.

The **diameter** of a binary tree is the **length of the longest path between any two nodes** in a tree (measured in **number of edges**). This path may or may not pass through the `root`.

**Example 1:**
```text
        1
       / \
      2   3
     / \
    4   5
```
- **Input:** `root = [1, 2, 3, 4, 5]`
- **Output:** `3`
- **Explanation:** `3` is the length of the path `[4, 2, 1, 3]` or `[5, 2, 1, 3]`.

**Example 2:**
- **Input:** `root = [1, 2]`
- **Output:** `1`

---

## 1. Intuition: "Peak at `root`" vs. "Branch Returned to Parent"

Using the same single-pass postorder `height(root, &tracker)` pattern:
At every node `root`:
1. `lh = height(root->left, maxDia)` gives the longest downward path (in edges) from `root` into its left subtree.
2. `rh = height(root->right, maxDia)` gives the longest downward path (in edges) from `root` into its right subtree.
3. **Path curving *through* `root`:** Joining the left branch and right branch at `root` gives **`lh + rh` edges** (no `+1`, because `lh` and `rh` already equal the edge counts from `root` down into each subtree).
   - `maxDia = max(maxDia, lh + rh);` updates the global best across **all** nodes—even when the longest path lies inside a subtree and never passes through the top `root`.
4. **Value returned to `root`'s parent:** A path extending upward to `root`'s parent can only pick **one** side (`max(lh, rh)`), so return `1 + max(lh, rh)`.

### Trace on `[1, 2, 3, 4, 5]`:
- Leaves `4`, `5`, `3`: `lh = 0, rh = 0` $\rightarrow$ `maxDia = 0`, return `1`
- Node `2`: `lh = 1, rh = 1` $\rightarrow$ `maxDia = max(0, 1 + 1) = 2`, returns `1 + max(1, 1) = 2`
- Root `1`: `lh = 2, rh = 1` $\rightarrow$ `maxDia = max(2, 2 + 1) =` **`3`**, returns `3` ✅

---

## 2. Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N)$ — Every node is visited once in postorder.
- **Space Complexity:** $\mathcal{O}(H)$ auxiliary call-stack space ($\mathcal{O}(\log N)$ balanced, $\mathcal{O}(N)$ skewed).

---

## 3. Code

```cpp
#include <algorithm>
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
    // =========================================================================
    // Single-Pass Postorder DFS: height(root, int& maxDia) (O(N) Time, O(H) Space)
    // =========================================================================
    int height(TreeNode* root, int& maxDia) {
        if (!root) {
            return 0;
        }

        int lh = height(root->left, maxDia);
        int rh = height(root->right, maxDia);

        // Longest path turning at `root` uses both branches
        maxDia = max(maxDia, lh + rh);

        // Return single longest branch up to parent
        return 1 + max(lh, rh);
    }

public:
    int diameterOfBinaryTree(TreeNode* root) {
        int maxDia = 0;
        height(root, maxDia);
        return maxDia;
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

    TreeNode* root1 = new TreeNode(
        1,
        new TreeNode(2, new TreeNode(4), new TreeNode(5)),
        new TreeNode(3)
    );
    cout << "Test 1: " << sol.diameterOfBinaryTree(root1) << " (Expected: 3)\n";

    TreeNode* root2 = new TreeNode(1, new TreeNode(2), nullptr);
    cout << "Test 2: " << sol.diameterOfBinaryTree(root2) << " (Expected: 1)\n";

    deleteTree(root1);
    deleteTree(root2);
    return 0;
}
```
