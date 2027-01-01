# Symmetric Tree (LeetCode 101)

## Problem Description
Given the `root` of a binary tree, check whether it is a **mirror of itself** (i.e., symmetric around its center).

**Example 1:**
```text
        1
       / \
      2   2
     / \ / \
    3  4 4  3
```
- **Input:** `root = [1, 2, 2, 3, 4, 4, 3]`
- **Output:** `true`

**Example 2:**
- **Input:** `root = [1, 2, 2, null, 3, null, 3]`
- **Output:** `false`

---

## 1. Intuition: `Same Tree` with a Mirror Twist (`isMirror(t1, t2)`)

A tree is symmetric around its center if and only if its **left subtree** and **right subtree** are **mirrors** of each other (`isMirror(root->left, root->right)`).

Compared to **Same Tree (LeetCode 100)**:
- **Same base cases:**
  - `if (!t1 || !t2) return t1 == t2;`
  - `if (t1->val != t2->val) return false;`
- **Mirror recursion:** Instead of `(left, left)` and `(right, right)`, compare the **outer** and **inner** pairs across the center line:
  - `isMirror(t1->left, t2->right)` *(outer pair)* **AND**
  - `isMirror(t1->right, t2->left)` *(inner pair)*

---

## 2. Understanding `if (!p || !q) return p == q;`

Because `if (!p || !q)` **guarantees at least one pointer is `nullptr`**, there are only 3 cases that can enter the `if`:

| `p` | `q` | Enters `if (!p \|\| !q)`? | `p == q` evaluates to | Meaning |
| :---: | :---: | :---: | :---: | :--- |
| `nullptr` | `nullptr` | Yes | **`true`** (`nullptr == nullptr`) | Both branches ended $\rightarrow$ match |
| `nullptr` | non-null | Yes | **`false`** (`nullptr == addr`) | One ended early $\rightarrow$ mismatch |
| non-null | `nullptr` | Yes | **`false`** (`addr == nullptr`) | One ended early $\rightarrow$ mismatch |
| non-null | non-null | **No** | *(skipped)* | Safe to read `p->val` and `q->val` |

---

## 3. Complexity Analysis

- **Time Complexity:** $\mathcal{O}(N)$ — Every mirror pair of nodes is visited at most once.
- **Space Complexity:** $\mathcal{O}(H)$ auxiliary call-stack space ($\mathcal{O}(\log N)$ balanced, $\mathcal{O}(N)$ skewed).

---

## 4. Code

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
    // =========================================================================
    // Mirror DFS Helper: Outer & Inner Pair Check (O(N) Time, O(H) Space)
    // =========================================================================
    bool isMirror(TreeNode* t1, TreeNode* t2) {
        if (!t1 || !t2) {
            return t1 == t2;
        }
        if (t1->val != t2->val) {
            return false;
        }
        return isMirror(t1->left, t2->right) && isMirror(t1->right, t2->left);
    }

public:
    bool isSymmetric(TreeNode* root) {
        if (!root) {
            return true;
        }
        return isMirror(root->left, root->right);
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

    TreeNode* sym = new TreeNode(
        1,
        new TreeNode(2, new TreeNode(3), new TreeNode(4)),
        new TreeNode(2, new TreeNode(4), new TreeNode(3))
    );
    cout << "Test 1: " << (sol.isSymmetric(sym) ? "true" : "false") << " (Expected: true)\n";

    TreeNode* asym = new TreeNode(
        1,
        new TreeNode(2, nullptr, new TreeNode(3)),
        new TreeNode(2, nullptr, new TreeNode(3))
    );
    cout << "Test 2: " << (sol.isSymmetric(asym) ? "true" : "false") << " (Expected: false)\n";

    deleteTree(sym);
    deleteTree(asym);
    return 0;
}
```
