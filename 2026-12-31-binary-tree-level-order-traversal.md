# Binary Tree Level Order Traversal (LeetCode 102)

## Problem Description
Given the `root` of a binary tree, return the **level order traversal** of its nodes' values (i.e., from left to right, level by level).

**Example 1:**
```text
        3
       / \
      9  20
        /  \
       15   7
```
- **Input:** `root = [3, 9, 20, null, null, 15, 7]`
- **Output:** `[[3], [9, 20], [15, 7]]`

**Example 2:**
- **Input:** `root = [1]`
- **Output:** `[[1]]`

**Example 3:**
- **Input:** `root = []`
- **Output:** `[]`

---

## 1. Intuition: BFS Queue with Level-Size Snapshot (`int n = q.size()`)

Standard Breadth-First Search (BFS) uses a FIFO `queue<TreeNode*>` to visit nodes depth by depth. To group nodes into separate subarrays per level:

1. **Empty-tree guard:** If `!root`, return `{}` immediately (never push `nullptr` into the queue).
2. **Snapshot the current level's size (`int n = q.size();`):**
   - **Crucial detail:** Capture `n = q.size()` **before** the inner `for` loop!
   - As you process the `n` nodes of the current level, their children are pushed to the back of `q`—freezing `n` ensures those next-level children wait for the next `while` iteration.
3. **Process `n` nodes:** Pop `node = q.front()`, push `node->val` into `level`, and enqueue non-null `node->left` and `node->right`.
4. **Record level:** Append `level` to `ans`.

### Small C++ Polish:
- Remove unused variables (`int itr = 0;`).
- `level.reserve(n);` and `ans.push_back(move(level));` avoid unnecessary reallocations/copies.

---

## 2. Step-by-Step Trace: `[3, 9, 20, null, null, 15, 7]`

| `while` Step | `n = q.size()` | Nodes Popped (`level`) | Children Enqueued | `ans` |
| :---: | :---: | :--- | :--- | :--- |
| **1** | `1` | `[3]` | `9, 20` | `[[3]]` |
| **2** | `2` | `[9, 20]` | `15, 7` | `[[3], [9, 20]]` |
| **3** | `2` | `[15, 7]` | *(none)* | `[[3], [9, 20], [15, 7]]` |

---

## 3. Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N)$ — Every node is pushed and popped from the queue exactly once.
- **Space Complexity:** $\mathcal{O}(W)$ auxiliary queue space, where $W$ is the maximum width of the binary tree ($\mathcal{O}(N)$ worst case for a complete binary tree, whose last level holds $\approx N / 2$ nodes).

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
    // BFS Level Order Traversal: Queue + Level-Size Snapshot (O(N) Time, O(W) Space)
    // =========================================================================
    vector<vector<int>> levelOrder(TreeNode* root) {
        vector<vector<int>> ans;
        if (!root) {
            return ans;
        }

        queue<TreeNode*> q;
        q.push(root);

        while (!q.empty()) {
            int n = q.size(); // Snapshot count of nodes at the current level
            vector<int> level;
            level.reserve(n);

            for (int i = 0; i < n; i++) {
                TreeNode* node = q.front();
                q.pop();

                level.push_back(node->val);
                if (node->left) {
                    q.push(node->left);
                }
                if (node->right) {
                    q.push(node->right);
                }
            }

            ans.push_back(move(level));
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
    // Build [3, 9, 20, null, null, 15, 7]
    TreeNode* root = new TreeNode(
        3,
        new TreeNode(9),
        new TreeNode(20, new TreeNode(15), new TreeNode(7))
    );

    Solution sol;
    vector<vector<int>> res = sol.levelOrder(root);

    cout << "Level Order: [";
    for (int i = 0; i < static_cast<int>(res.size()); i++) {
        cout << "[";
        for (int j = 0; j < static_cast<int>(res[i].size()); j++) {
            cout << res[i][j] << (j + 1 < static_cast<int>(res[i].size()) ? ", " : "");
        }
        cout << "]" << (i + 1 < static_cast<int>(res.size()) ? ", " : "");
    }
    cout << "]\n"; // [[3], [9, 20], [15, 7]]

    deleteTree(root);
    return 0;
}
```
