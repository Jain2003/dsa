# Boundary Traversal of Binary Tree (GFG / LeetCode 545)

## Problem Description
Given a binary tree, return its **anti-clockwise boundary traversal** starting from the root:
1. **Left boundary** (top-down, excluding leaves)
2. **All leaf nodes** (left-to-right)
3. **Right boundary** (bottom-up, excluding leaves)

**Example 1:**
```text
          1
        /   \
       2     3
      / \   / \
     4   5 6   7
        / \
       8   9
```
- **Output:** `[1, 2, 4, 8, 9, 6, 7, 3]`

**Example 2 (Single Node):**
- **Input:** `[1]`
- **Output:** `[1]`

---

## 1. Intuition: 3-Part Split Without Duplicates

To ensure no node is added twice (especially the root when it's a leaf, or boundary leaves):
1. **Root:** Add `root->data` **only if `!isLeaf(root)`** (if `root` is a single-node leaf, `addLeaves` will add it once).
2. **Left Boundary (`addLeftBoundary`):** Start at `root->left`, loop downward preferring `current->left` else `current->right`, pushing **only non-leaf** nodes.
3. **Leaves (`addLeaves`):** Standard DFS (`Left -> Right`), pushing leaf nodes.
4. **Right Boundary (`addRightBoundary`):** Start at `root->right`, loop downward preferring `current->right` else `current->left`, collecting **only non-leaf** nodes into a temporary vector, then append them in reverse order.

---

## 2. Critical Edge Case Fixed (`nullptr` Root Guard)

```cpp
// Bug without guard:
if (!isLeaf(root)) {
    boundary.push_back(root->data); // CRASH if root == nullptr!
}
```
- When `root == nullptr`, `isLeaf(nullptr)` returns `false`, so `!isLeaf(nullptr)` evaluates to **`true`** and dereferences `root->data` (and `root->left` in `addLeftBoundary`).
- **Fix:** Check `if (!root) return boundary;` at the very top of `boundaryTraversal`.

### Other Edge Cases Handled Cleanly:
- **Single-node tree (`[1]`):** Skipped in step 1, added once by `addLeaves` $\rightarrow$ `[1]`.
- **Right-only root (`[1, null, 2, 3, 4]`):** `addLeftBoundary` stops immediately (`root->left == nullptr`), `addLeaves` adds `3, 4`, `addRightBoundary` adds `2` $\rightarrow$ `[1, 3, 4, 2]`.

---

## 3. Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N)$ — Left/right boundary walks take $\mathcal{O}(H)$ each; leaf DFS takes $\mathcal{O}(N)$.
- **Space Complexity:** $\mathcal{O}(H)$ auxiliary space (`addLeaves` recursion stack + `rightBoundary` vector).

---

## 4. Code

```cpp
#include <iostream>
#include <vector>

using namespace std;

class Node {
public:
    int data;
    Node* left;
    Node* right;
    Node(int val) : data(val), left(nullptr), right(nullptr) {}
    Node(int val, Node* l, Node* r) : data(val), left(l), right(r) {}
};

class Solution {
    bool isLeaf(Node* root) {
        return root != nullptr && root->left == nullptr && root->right == nullptr;
    }

    void addLeaves(Node* root, vector<int>& boundary) {
        if (!root) {
            return;
        }
        if (isLeaf(root)) {
            boundary.push_back(root->data);
            return;
        }
        addLeaves(root->left, boundary);
        addLeaves(root->right, boundary);
    }

    void addLeftBoundary(Node* root, vector<int>& boundary) {
        Node* current = root->left;
        while (current) {
            if (!isLeaf(current)) {
                boundary.push_back(current->data);
            }
            if (current->left != nullptr) {
                current = current->left;
            } else {
                current = current->right;
            }
        }
    }

    void addRightBoundary(Node* root, vector<int>& boundary) {
        Node* current = root->right;
        vector<int> rightBoundary;
        while (current) {
            if (!isLeaf(current)) {
                rightBoundary.push_back(current->data);
            }
            if (current->right != nullptr) {
                current = current->right;
            } else {
                current = current->left;
            }
        }
        for (int i = static_cast<int>(rightBoundary.size()) - 1; i >= 0; i--) {
            boundary.push_back(rightBoundary[i]);
        }
    }

public:
    // =========================================================================
    // 3-Step Anti-Clockwise Boundary Traversal (O(N) Time, O(H) Space)
    // =========================================================================
    vector<int> boundaryTraversal(Node* root) {
        vector<int> boundary;
        if (!root) {
            return boundary;
        }

        if (!isLeaf(root)) {
            boundary.push_back(root->data);
        }
        addLeftBoundary(root, boundary);
        addLeaves(root, boundary);
        addRightBoundary(root, boundary);

        return boundary;
    }
};

void deleteTree(Node* root) {
    if (!root) return;
    deleteTree(root->left);
    deleteTree(root->right);
    delete root;
}

int main() {
    Node* root = new Node(
        1,
        new Node(2, new Node(4), new Node(5, new Node(8), new Node(9))),
        new Node(3, new Node(6), new Node(7))
    );

    Solution sol;
    vector<int> res = sol.boundaryTraversal(root);
    cout << "Boundary: [";
    for (int i = 0; i < static_cast<int>(res.size()); i++) {
        cout << res[i] << (i + 1 < static_cast<int>(res.size()) ? ", " : "");
    }
    cout << "]\n"; // [1, 2, 4, 8, 9, 6, 7, 3]

    deleteTree(root);
    return 0;
}
```
