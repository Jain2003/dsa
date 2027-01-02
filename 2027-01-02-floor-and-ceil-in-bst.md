# Floor and Ceil in a Binary Search Tree (BST)

## Problem Description
Given the `root` of a Binary Search Tree (BST) and an integer `key`, return `[floor, ceil]`:
- **Floor:** The **largest** value in the BST that is $\le$ `key` (or `-1` if no such value exists).
- **Ceil:** The **smallest** value in the BST that is $\ge$ `key` (or `-1` if no such value exists).

**Example 1:**
```text
        8
       / \
      4   12
     / \  / \
    2  6 10 14
```
- **Input:** `key = 5` $\rightarrow$ **Output:** `[4, 6]`
- **Input:** `key = 6` $\rightarrow$ **Output:** `[6, 6]` (exact match)
- **Input:** `key = 1` $\rightarrow$ **Output:** `[-1, 2]` (no floor)
- **Input:** `key = 15` $\rightarrow$ **Output:** `[14, -1]` (no ceil)

---

## 1. Intuition: Monotonic Candidate Updates Along a Single BST Path

Initialize `floor = -1`, `ceil = -1`. As you walk down the BST toward `key`:

1. **`key > root->data` (Current node is too small):**
   - `root->data` is a valid **floor** candidate ($\le$ `key`), so update `floor = root->data`.
   - Move **`root->right`** to look for an even larger value $\le$ `key`.
   - *Why overwriting `floor` without `max()` works:* Every node in `root->right` is strictly greater than `root->data`, so any later floor candidate found in `root->right` is guaranteed to be closer to `key`!
2. **`key < root->data` (Current node is too large):**
   - `root->data` is a valid **ceil** candidate ($\ge$ `key`), so update `ceil = root->data`.
   - Move **`root->left`** to look for an even smaller value $\ge$ `key` (every node in `root->left` is strictly smaller than `root->data`).
3. **`key == root->data` (Exact match):**
   - Both `floor` and `ceil` equal `key` $\rightarrow$ set `floor = key; ceil = key;` and stop immediately.

### Recursive vs. Iterative:
Since only **one** child branch is followed at each step (tail recursion), the recursive `helper` can also be written as a `while (root)` loop to reduce auxiliary space from $\mathcal{O}(H)$ to $\mathcal{O}(1)$.

---

## 2. Step-by-Step Trace: `key = 5` on `[8, 4, 12, 2, 6, 10, 14]`

| Node `root->data` | Comparison | Update | Next Branch | `(floor, ceil)` |
| :---: | :--- | :--- | :--- | :---: |
| `8` | `5 < 8` | `ceil = 8` | `root->left` (`4`) | `(-1, 8)` |
| `4` | `5 > 4` | `floor = 4` | `root->right` (`6`) | `(4, 8)` |
| `6` | `5 < 6` | `ceil = 6` | `root->left` (`nullptr`) | **`(4, 6)`** |

---

## 3. Complexity Comparison

| Metric | Recursive `helper` | Iterative `while` Loop ⭐ |
| :--- | :--- | :--- |
| **Time Complexity** | $\mathcal{O}(H)$ ($\mathcal{O}(\log N)$ balanced, $\mathcal{O}(N)$ skewed) | $\mathcal{O}(H)$ ($\mathcal{O}(\log N)$ balanced, $\mathcal{O}(N)$ skewed) |
| **Space Complexity** | $\mathcal{O}(H)$ recursion stack | $\mathcal{O}(1)$ auxiliary space |

---

## 4. Code

```cpp
#include <iostream>
#include <vector>

using namespace std;

class TreeNode {
public:
    int data;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int val) : data(val), left(nullptr), right(nullptr) {}
    TreeNode(int val, TreeNode* l, TreeNode* r) : data(val), left(l), right(r) {}
};

class Solution {
    void helper(TreeNode* root, int key, int& l, int& g) {
        if (!root) {
            return;
        }
        if (key > root->data) {
            l = root->data;
            helper(root->right, key, l, g);
        } else if (key < root->data) {
            g = root->data;
            helper(root->left, key, l, g);
        } else {
            l = key;
            g = key;
            return;
        }
    }

public:
    // Approach 1: Recursive Single-Path Traversal (O(H) Time, O(H) Space)
    vector<int> floorCeilOfBSTRecursive(TreeNode* root, int key) {
        int l = -1;
        int g = -1;
        helper(root, key, l, g);
        return {l, g};
    }

    // Approach 2: Iterative Single-Path Traversal (O(H) Time, O(1) Space)
    vector<int> floorCeilOfBST(TreeNode* root, int key) {
        int floorVal = -1;
        int ceilVal = -1;

        while (root) {
            if (key > root->data) {
                floorVal = root->data;
                root = root->right;
            } else if (key < root->data) {
                ceilVal = root->data;
                root = root->left;
            } else {
                floorVal = key;
                ceilVal = key;
                break;
            }
        }

        return {floorVal, ceilVal};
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
        8,
        new TreeNode(4, new TreeNode(2), new TreeNode(6)),
        new TreeNode(12, new TreeNode(10), new TreeNode(14))
    );

    Solution sol;
    for (int key : {5, 6, 1, 15}) {
        vector<int> ans = sol.floorCeilOfBST(root, key);
        cout << "Key " << key << " -> [" << ans[0] << ", " << ans[1] << "]\n";
    }

    deleteTree(root);
    return 0;
}
```
