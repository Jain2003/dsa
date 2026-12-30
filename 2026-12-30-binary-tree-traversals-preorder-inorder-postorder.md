# Binary Tree DFS Traversals: Preorder, Inorder & Postorder (LeetCode 144, 94, 145)

## Problem Summary
Given the `root` of a binary tree, return the traversal of its nodes' values in:
- **Preorder** (LeetCode 144): **Root $\rightarrow$ Left $\rightarrow$ Right**
- **Inorder** (LeetCode 94): **Left $\rightarrow$ Root $\rightarrow$ Right**
- **Postorder** (LeetCode 145): **Left $\rightarrow$ Right $\rightarrow$ Root**

### Example Tree
```text
        1
       / \
      2   3
     / \
    4   5
```
- **Preorder (`Root -> Left -> Right`):** `[1, 2, 4, 5, 3]`
- **Inorder (`Left -> Root -> Right`):** `[4, 2, 5, 1, 3]`
- **Postorder (`Left -> Right -> Root`):** `[4, 5, 2, 3, 1]`

---

## 1. Core Intuition: One Recursive Template, Three Positions of `ans.push_back(root->val)`

All three DFS traversals share the exact same recursive skeleton (`if (!root) return;`, recurse `left`, recurse `right`), differing **only** in when the current node's value is recorded:

| Traversal | Order | When `root->val` is pushed | Common Use Cases |
| :--- | :--- | :--- | :--- |
| **Preorder** | `Root -> Left -> Right` | **Before** both recursive calls | Copying/cloning a tree, tree serialization, prefix expressions |
| **Inorder** | `Left -> Root -> Right` | **Between** `left` and `right` calls | Yields **sorted order** on a Binary Search Tree (BST), infix expressions |
| **Postorder** | `Left -> Right -> Root` | **After** both recursive calls | Deleting/freeing a tree (children first), subtree height/sum aggregation, postfix expressions |

### Key Implementation Details:
- **Pass `vector<int>& ans` by reference:** Avoids copying the vector on every recursive call (keeping time $\mathcal{O}(N)$ instead of $\mathcal{O}(N^2)$).
- **Base case `if (!root) return;`:** Safely handles empty trees (`root == nullptr`) and leaf children.

---

## 2. Complexity Analysis

For all three recursive DFS traversals:
- **Time Complexity:** $\mathcal{O}(N)$ — Every node is visited exactly once with $\mathcal{O}(1)$ work per node.
- **Space Complexity:** $\mathcal{O}(H)$ auxiliary call-stack space (excluding the output `ans` vector of size $N$), where $H$ is the height of the tree:
  - **Balanced tree:** $\mathcal{O}(\log N)$
  - **Skewed tree (worst case):** $\mathcal{O}(N)$

---

## 3. Code

```cpp
#include <iostream>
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
    void preorderDfs(TreeNode* root, vector<int>& ans) {
        if (!root) {
            return;
        }
        ans.push_back(root->val);      // Root
        preorderDfs(root->left, ans);  // Left
        preorderDfs(root->right, ans); // Right
    }

    void inorderDfs(TreeNode* root, vector<int>& ans) {
        if (!root) {
            return;
        }
        inorderDfs(root->left, ans);   // Left
        ans.push_back(root->val);      // Root
        inorderDfs(root->right, ans);  // Right
    }

    void postorderDfs(TreeNode* root, vector<int>& ans) {
        if (!root) {
            return;
        }
        postorderDfs(root->left, ans);  // Left
        postorderDfs(root->right, ans); // Right
        ans.push_back(root->val);       // Root
    }

public:
    // LeetCode 144: Preorder Traversal (Root -> Left -> Right)
    vector<int> preorderTraversal(TreeNode* root) {
        vector<int> ans;
        preorderDfs(root, ans);
        return ans;
    }

    // LeetCode 94: Inorder Traversal (Left -> Root -> Right)
    vector<int> inorderTraversal(TreeNode* root) {
        vector<int> ans;
        inorderDfs(root, ans);
        return ans;
    }

    // LeetCode 145: Postorder Traversal (Left -> Right -> Root)
    vector<int> postorderTraversal(TreeNode* root) {
        vector<int> ans;
        postorderDfs(root, ans);
        return ans;
    }
};

void printVec(const string& label, const vector<int>& v) {
    cout << label << ": [";
    for (int i = 0; i < static_cast<int>(v.size()); i++) {
        cout << v[i] << (i + 1 < static_cast<int>(v.size()) ? ", " : "");
    }
    cout << "]\n";
}

void deleteTree(TreeNode* root) {
    if (!root) return;
    deleteTree(root->left);
    deleteTree(root->right);
    delete root; // Postorder cleanup: free children before parent
}

int main() {
    // Build example tree:
    //       1
    //      / \
    //     2   3
    //    / \
    //   4   5
    TreeNode* root = new TreeNode(
        1,
        new TreeNode(2, new TreeNode(4), new TreeNode(5)),
        new TreeNode(3)
    );

    Solution sol;
    printVec("Preorder ", sol.preorderTraversal(root));   // [1, 2, 4, 5, 3]
    printVec("Inorder  ", sol.inorderTraversal(root));    // [4, 2, 5, 1, 3]
    printVec("Postorder", sol.postorderTraversal(root));  // [4, 5, 2, 3, 1]

    deleteTree(root);
    return 0;
}
```
