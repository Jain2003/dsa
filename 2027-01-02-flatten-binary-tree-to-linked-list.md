# Flatten Binary Tree to Linked List (LeetCode 114)

## Problem Description
Given the `root` of a binary tree, **flatten** the tree into a "linked list" **in-place** (`O(1)` extra space):
- Use the same `TreeNode` class where `right` points to the next node and `left` is always `nullptr`.
- The flattened list must follow the **pre-order traversal** (`Root -> Left -> Right`).

**Example 1:**
```text
        1
       / \
      2   5        ===>   1 -> 2 -> 3 -> 4 -> 5 -> 6
     / \   \
    3   4   6
```
- **Input:** `root = [1, 2, 3, 4, 5, null, 6]`
- **Output:** `[1, null, 2, null, 3, null, 4, null, 5, null, 6]`

**Example 2:**
- **Input:** `root = []`
- **Output:** `[]`

---

## 1. Intuition: `O(1)` In-Place Morris-Style Pointer Rewiring

In pre-order (`Root -> Left -> Right`), everything inside `current->left` is visited **before** `current->right`.  
Therefore, the **last** node of `current->left`'s pre-order—which is its **rightmost node** (`pred`)—must point directly to `current->right`.

### Algorithm at `current` (starting at `root`):
1. If `current->left != nullptr`:
   - Walk to the **rightmost node** (`pred`) inside `current->left`:
     ```cpp
     TreeNode* pred = current->left;
     while (pred->right) {
         pred = pred->right;
     }
     ```
   - Splice `current->right` onto `pred->right`: `pred->right = current->right;`
   - Move the left subtree to the right: `current->right = current->left;`
   - Clear the left pointer: `current->left = nullptr;`
2. Advance `current = current->right;` and repeat until `current == nullptr`.

```text
     current (1)                   1
       /   \                        \
     (2)   (5)     splice 5          2
     / \     \    onto 4->right     / \
    3  (4)    6   =============>   3   4
      pred                              \
                                         5 -> 6
```
*(Next iterations process `2` by splicing `4 -> 5 -> 6` onto `3->right`, leaving `1 -> 2 -> 3 -> 4 -> 5 -> 6`.)*

*(Alternative recursive in-place option using $\mathcal{O}(H)$ stack space: traverse in reverse pre-order **`Right -> Left -> Root`** while maintaining `TreeNode* prev = nullptr`, setting `root->right = prev; root->left = nullptr; prev = root;`.)*

---

## 2. Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N)$ — Every node is visited by `current` once, and each tree edge is walked at most twice while finding `pred`.
- **Space Complexity:** $\mathcal{O}(1)$ auxiliary space (no recursion stack or extra containers).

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
    // =========================================================================
    // Morris-Style In-Place Flattening (O(N) Time, O(1) Space)
    // =========================================================================
    void flatten(TreeNode* root) {
        TreeNode* current = root;

        while (current) {
            if (current->left) {
                // Find the rightmost node in the left subtree
                TreeNode* pred = current->left;
                while (pred->right) {
                    pred = pred->right;
                }

                // Rewire: left tail -> old right, then move left -> right
                pred->right = current->right;
                current->right = current->left;
                current->left = nullptr;
            }
            current = current->right;
        }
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
        1,
        new TreeNode(2, new TreeNode(3), new TreeNode(4)),
        new TreeNode(5, nullptr, new TreeNode(6))
    );

    Solution sol;
    sol.flatten(root);

    cout << "Flattened: ";
    TreeNode* curr = root;
    while (curr) {
        cout << curr->val << (curr->right ? " -> " : "");
        curr = curr->right;
    }
    cout << "\n"; // 1 -> 2 -> 3 -> 4 -> 5 -> 6

    deleteTree(root);
    return 0;
}
```
