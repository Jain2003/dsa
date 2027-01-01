# Balanced Binary Tree (LeetCode 110)

## Problem Description
Given a binary tree, determine if it is **height-balanced**.

A **height-balanced** binary tree is a binary tree in which the depth of the two subtrees of **every node** never differs by more than `1`.

**Example 1:**
```text
        3
       / \
      9  20
        /  \
       15   7
```
- **Input:** `root = [3, 9, 20, null, null, 15, 7]`
- **Output:** `true`

**Example 2:**
- **Input:** `root = [1, 2, 2, 3, 3, null, null, 4, 4]`
- **Output:** `false`

**Example 3:**
- **Input:** `root = []`
- **Output:** `true`

---

## 1. Intuition: Bottom-Up Postorder DFS (`O(N)` vs. `O(N²)`)

Calling a separate `height()` helper at every node recomputes subtree heights repeatedly ($\mathcal{O}(N^2)$ worst case on skewed trees).

Instead, compute each node's height **and** verify balance in **one bottom-up postorder pass**:
1. Recurse on `left` (`lh`) and `right` (`rh`).
2. Check `abs(lh - rh) > 1` $\rightarrow$ if violated, mark `balanced = false`.
3. Return `1 + max(lh, rh)` up to the parent.
   - `nullptr` returns `0`.
   - Every **leaf node** has `lh = 0, rh = 0` $\rightarrow$ returns height `1` (standard LeetCode node-count height).

### Three Equivalent Implementations of the Same Idea:
1. **`int height(TreeNode* root, bool& balanced)` (Most readable):** Returns the height directly and tracks balance via a `bool&` flag (with optional early exit `if (!root || !balanced) return 0;`).
2. **`int checkHeight(TreeNode* root)` (`-1` sentinel):** Packs unbalanced into `-1` and valid height into `>= 0`.
3. **`bool dfs(TreeNode* root, int& height)` (`true`/`false` return):** Returns `bool` directly and outputs height via `int&`.

---

## 2. Debugging & Pitfall Notes

- **Never log `root->left->val` / `root->right->val` unguarded:** On leaf nodes or single-child nodes, `root->left` or `root->right` is `nullptr`, causing a null pointer dereference crash. Log `root->val` with `lh`, `rh`, or `h` instead.
- **Early-exit `|| !balanced` vs. full-tree logging:** `if (!root || !balanced) return 0;` speeds up unbalanced trees by skipping remaining nodes, so remove `|| !balanced` temporarily if you want to print `node: height` for every node (and remove `cout` before final submission).

---

## 3. Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N)$ — Each node is visited at most once in postorder.
- **Space Complexity:** $\mathcal{O}(H)$ auxiliary call-stack space ($\mathcal{O}(\log N)$ balanced, $\mathcal{O}(N)$ skewed).

---

## 4. Code

```cpp
#include <algorithm>
#include <cstdlib>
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
    // Bottom-Up Postorder DFS with bool& balanced (O(N) Time, O(H) Space)
    // =========================================================================
    int height(TreeNode* root, bool& balanced) {
        if (!root || !balanced) {
            return 0;
        }

        int lh = height(root->left, balanced);
        int rh = height(root->right, balanced);

        if (abs(lh - rh) > 1) {
            balanced = false;
        }

        return 1 + max(lh, rh);
    }

public:
    bool isBalanced(TreeNode* root) {
        bool balanced = true;
        height(root, balanced);
        return balanced;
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

    // Example 1: [3, 9, 20, null, null, 15, 7] -> true
    TreeNode* root1 = new TreeNode(
        3,
        new TreeNode(9),
        new TreeNode(20, new TreeNode(15), new TreeNode(7))
    );
    cout << "Test 1: " << (sol.isBalanced(root1) ? "true" : "false") << " (Expected: true)\n";

    // Example 2: [1, 2, 2, 3, 3, null, null, 4, 4] -> false
    TreeNode* root2 = new TreeNode(
        1,
        new TreeNode(2, new TreeNode(3, new TreeNode(4), new TreeNode(4)), new TreeNode(3)),
        new TreeNode(2)
    );
    cout << "Test 2: " << (sol.isBalanced(root2) ? "true" : "false") << " (Expected: false)\n";

    cout << "Test 3 (empty): " << (sol.isBalanced(nullptr) ? "true" : "false") << " (Expected: true)\n";

    deleteTree(root1);
    deleteTree(root2);
    return 0;
}
```
