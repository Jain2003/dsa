# Binary Tree Zigzag Level Order Traversal (LeetCode 103)

## Problem Description
Given the `root` of a binary tree, return the **zigzag level order traversal** of its nodes' values (i.e., from left to right, then right to left for the next level, and alternate between).

**Example 1:**
```text
        3
       / \
      9  20
        /  \
       15   7
```
- **Input:** `root = [3, 9, 20, null, null, 15, 7]`
- **Output:** `[[3], [20, 9], [15, 7]]`

**Example 2:**
- **Input:** `root = [1]`
- **Output:** `[[1]]`

**Example 3:**
- **Input:** `root = []`
- **Output:** `[]`

---

## 1. Why Changing Queue Push Order Fails (and the Clean Index Fix)

### ❌ Pitfall: Reordering `node->left` / `node->right` Pushes in a FIFO `queue`
Attempting to alternate directions by pushing `right` before `left` into a single FIFO `queue` scrambles deeper levels:
- On `[1, 2, 3, 4, 5, 6, 7]`, if Level 1 pops `3` then `2` and pushes `right` then `left`, `3` enqueues `7, 6` and `2` enqueues `5, 4` $\rightarrow$ Level 2 pops `[7, 6, 5, 4]` instead of `[4, 5, 6, 7]`.

### ✅ Clean Fix: Standard BFS Queue + Reverse Index Placement
Keep the BFS `queue` strictly standard (**always push `left` then `right`**) so every level stays in left-to-right order in the queue, and write directly into the pre-sized `vector<int> level(n)` using a `toggle` flag:
- `leftToRight == true` $\rightarrow$ `idx = i`
- `leftToRight == false` $\rightarrow$ `idx = n - 1 - i`
- Flip `toggle = !toggle;` after each level.

---

## 2. Step-by-Step Trace: `[1, 2, 3, 4, 5, 6, 7]`

| Level | `toggle` (`L->R`) | Queue Popped | Index Formula | `level` Result |
| :---: | :---: | :--- | :--- | :--- |
| `0` | `true` | `[1]` | `i` | `[1]` |
| `1` | `false` | `[2, 3]` | `n - 1 - i` | `[3, 2]` |
| `2` | `true` | `[4, 5, 6, 7]` | `i` | `[4, 5, 6, 7]` |

---

## 3. Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N)$ — Every node is pushed and popped once, with $\mathcal{O}(1)$ direct index placement (no extra `reverse()` pass needed).
- **Space Complexity:** $\mathcal{O}(W)$ auxiliary queue space, where $W$ is the maximum width of the binary tree ($\mathcal{O}(N)$ worst case).

---

## 4. Code

```cpp
#include <iostream>
#include <queue>
#include <utility>
#include <vector>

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
    // =========================================================================
    // BFS with Reverse Index Placement (O(N) Time, O(W) Space)
    // =========================================================================
    vector<vector<int>> zigzagLevelOrder(TreeNode* root) {
        vector<vector<int>> ans;
        if (!root) {
            return ans;
        }

        queue<TreeNode*> q;
        q.push(root);
        bool leftToRight = true;

        while (!q.empty()) {
            int n = q.size();
            vector<int> level(n);

            for (int i = 0; i < n; i++) {
                TreeNode* node = q.front();
                q.pop();

                int idx = leftToRight ? i : (n - 1 - i);
                level[idx] = node->val;

                if (node->left) q.push(node->left);
                if (node->right) q.push(node->right);
            }

            ans.push_back(move(level));
            leftToRight = !leftToRight;
        }

        return ans;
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
        3,
        new TreeNode(9),
        new TreeNode(20, new TreeNode(15), new TreeNode(7))
    );

    Solution sol;
    vector<vector<int>> res = sol.zigzagLevelOrder(root);

    cout << "Zigzag: [";
    for (int i = 0; i < static_cast<int>(res.size()); i++) {
        cout << "[";
        for (int j = 0; j < static_cast<int>(res[i].size()); j++) {
            cout << res[i][j] << (j + 1 < static_cast<int>(res[i].size()) ? ", " : "");
        }
        cout << "]" << (i + 1 < static_cast<int>(res.size()) ? ", " : "");
    }
    cout << "]\n"; // [[3], [20, 9], [15, 7]]

    deleteTree(root);
    return 0;
}
```
