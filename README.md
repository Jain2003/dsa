# 🧠 Data Structures & Algorithms (DSA) Practice & Notes

A comprehensive collection of Data Structures and Algorithms problem solutions, detailed intuitions, complexity analyses, and core C++ / DSA learnings.

---

## 📌 Repository Overview

This repository documents my daily problem-solving journey, covering fundamental algorithms, LeetCode / GFG patterns, and interview preparations. Each problem note includes:
- **Problem Statement & Summary**
- **Brute Force $\rightarrow$ Optimized Approaches**
- **Step-by-step Dry Runs & Traces**
- **Time & Space Complexity Proofs**
- **Clean C++ Implementations with Edge Case Handling**

---

## 📚 Central Knowledge Base

- **[General DSA & C++ Learnings](file:///mnt/d/sahaj/dsa/general_learning.md)**: Deep dive into data types, memory limits, integer overflow prevention, hash map pitfalls, bit manipulation tricks, and standard library behaviors.

---

## 🗂️ Problem Directory by Topic

### 🔢 Arrays & Hashing
| Problem / Topic | File | Key Pattern / Concept |
| :--- | :--- | :--- |
| **Two Sum** | [2026-09-21-two_sum.md](file:///mnt/d/sahaj/dsa/2026-09-21-two_sum.md) | Hash Map (`unordered_map`) 1-Pass |
| **Group Anagrams** | [2026-09-21-group_anagrams.md](file:///mnt/d/sahaj/dsa/2026-09-21-group_anagrams.md) | Frequency Count / Sorted String Key |
| **Product of Array Except Self** | [2026-09-21-product_of_array_except_self.md](file:///mnt/d/sahaj/dsa/2026-09-21-product_of_array_except_self.md) | Prefix & Suffix Products |
| **Longest Consecutive Sequence** | [2026-09-21-longest_consecutive_sequence.md](file:///mnt/d/sahaj/dsa/2026-09-21-longest_consecutive_sequence.md) | Hash Set sequence starter checks |
| **Valid Sudoku** | [2026-09-21-valid_sudoku.md](file:///mnt/d/sahaj/dsa/2026-09-21-valid_sudoku.md) | Subgrid hashing & bitsets |
| **Encode and Decode Strings** | [2026-09-21-encode_and_decode_strings.md](file:///mnt/d/sahaj/dsa/2026-09-21-encode_and_decode_strings.md) | Length-prefix encoding delimiter |
| **Second Largest Element** | [2026-09-25-second_largest_element.md](file:///mnt/d/sahaj/dsa/2026-09-25-second_largest_element.md) | Single-pass dual tracker |
| **Remove Duplicates from Sorted Array** | [2026-09-26-remove_duplicates_from_sorted_array.md](file:///mnt/d/sahaj/dsa/2026-09-26-remove_duplicates_from_sorted_array.md) | In-place two pointers |
| **Rotate Array** | [2026-09-25-rotate_array.md](file:///mnt/d/sahaj/dsa/2026-09-25-rotate_array.md) | Reversal algorithm ($k \pmod n$) |
| **Move Zeroes** | [2026-09-26-move_zeroes.md](file:///mnt/d/sahaj/dsa/2026-09-26-move_zeroes.md) | In-place swapping pointer |
| **Max Consecutive Ones** | [2026-09-25-max_consecutive_ones.md](file:///mnt/d/sahaj/dsa/2026-09-25-max_consecutive_ones.md) | State counting |
| **Leaders in an Array** | [2026-09-26-leaders_in_an_array.md](file:///mnt/d/sahaj/dsa/2026-09-26-leaders_in_an_array.md) | Right-to-left suffix max |
| **Rearrange Array Elements by Sign** | [2026-09-26-rearrange_array_elements_by_sign.md](file:///mnt/d/sahaj/dsa/2026-09-26-rearrange_array_elements_by_sign.md) | Even/Odd index pointer placement |
| **Pascal's Triangle** | [2026-09-26-pascals_triangle.md](file:///mnt/d/sahaj/dsa/2026-09-26-pascals_triangle.md) | Dynamic row building |
| **Pascal's Triangle II** | [2026-09-26-pascals_triangle_ii.md](file:///mnt/d/sahaj/dsa/2026-09-26-pascals_triangle_ii.md) | Combinatorics & $O(K)$ space optimization |
| **Maximum Subarray (Kadane's Algorithm)** | [2026-09-27-maximum_subarray.md](file:///mnt/d/sahaj/dsa/2026-09-27-maximum_subarray.md) | Reset negative running sum (1 pass, $O(N)$) |
| **Next Permutation** | [2026-09-28-next_permutation.md](file:///mnt/d/sahaj/dsa/2026-09-28-next_permutation.md) | Find rightmost breakpoint, swap next greater, reverse suffix |
| **Find Missing & Repeating Numbers** | [2026-09-28-missing_and_repeating_numbers.md](file:///mnt/d/sahaj/dsa/2026-09-28-missing_and_repeating_numbers.md) | Math equations ($S$ and $S^2$) / XOR Bit Manipulation |

### 👉 Two Pointers
| Problem / Topic | File | Key Pattern / Concept |
| :--- | :--- | :--- |
| **Valid Palindrome** | [2026-09-21-valid_palindrome.md](file:///mnt/d/sahaj/dsa/2026-09-21-valid_palindrome.md) | Shrinking two pointers with sanitization |
| **Two Sum II (Sorted Array)** | [2026-09-21-two_sum_ii.md](file:///mnt/d/sahaj/dsa/2026-09-21-two_sum_ii.md) | Left/Right pointers |
| **3Sum** | [2026-09-21-three_sum.md](file:///mnt/d/sahaj/dsa/2026-09-21-three_sum.md) | Sorting + Two Pointers + Duplicate skip |
| **4Sum** | [2026-09-27-four_sum.md](file:///mnt/d/sahaj/dsa/2026-09-27-four_sum.md) | Nested Loops + Two Pointers + Duplicate skip |
| **Container With Most Water** | [2026-09-21-container_with_most_water.md](file:///mnt/d/sahaj/dsa/2026-09-21-container_with_most_water.md) | Greedy boundary reduction |
| **Sort Colors (Dutch National Flag)** | [2026-09-27-sort_colors.md](file:///mnt/d/sahaj/dsa/2026-09-27-sort_colors.md) | 3-pointer partition (1 pass, $O(N)$) |

### 🔍 Binary Search
| Problem / Topic | File | Key Pattern / Concept |
| :--- | :--- | :--- |
| **Binary Search** | [2026-09-22-binary_search.md](file:///mnt/d/sahaj/dsa/2026-09-22-binary_search.md) | Search space halving & overflow prevention |
| **Search a 2D Matrix** | [2026-09-22-search_a_2d_matrix.md](file:///mnt/d/sahaj/dsa/2026-09-22-search_a_2d_matrix.md) | Virtual 1D flattening (`row = mid / cols`, `col = mid % cols`) |
| **Single Element in Sorted Array** | [2026-09-25-single_element_in_sorted_array.md](file:///mnt/d/sahaj/dsa/2026-09-25-single_element_in_sorted_array.md) | Even/Odd index parity observation |
| **Logarithmic Time Complexity** | [2026-09-25-logarithmic_time_complexity.md](file:///mnt/d/sahaj/dsa/2026-09-25-logarithmic_time_complexity.md) | Mathematical intuition of $O(\log N)$ |
| **Koko Eating Bananas** | [2026-10-08-koko_eating_bananas.md](file:///mnt/d/sahaj/dsa/2026-10-08-koko_eating_bananas.md) | Binary search on answer space (`1` to `max(piles)`) |
| **Sqrt(x)** | [2026-10-08-sqrtx.md](file:///mnt/d/sahaj/dsa/2026-10-08-sqrtx.md) | Floor square root via binary search space `[1, x]` |
| **Find Smallest Divisor Given Threshold** | [2026-10-08-smallest_divisor_given_a_threshold.md](file:///mnt/d/sahaj/dsa/2026-10-08-smallest_divisor_given_a_threshold.md) | Binary search on divisor range `[1, max(nums)]` |
| **Minimum Days to Make m Bouquets** | [2026-10-08-minimum_number_of_days_to_make_m_bouquets.md](file:///mnt/d/sahaj/dsa/2026-10-08-minimum_number_of_days_to_make_m_bouquets.md) | Binary search on day range `[1, max(bloomDay)]` |
| **Capacity To Ship Packages Within D Days** | [2026-10-08-capacity_to_ship_packages_within_d_days.md](file:///mnt/d/sahaj/dsa/2026-10-08-capacity_to_ship_packages_within_d_days.md) | Binary search on capacity range `[max(w), sum(w)]` |
| **Split Array Largest Sum** | [2026-10-09-split_array_largest_sum.md](file:///mnt/d/sahaj/dsa/2026-10-09-split_array_largest_sum.md) | Binary search on largest sum limit `[max(nums), sum(nums)]` |
| **Search a 2D Matrix II** | [2026-10-09-search_a_2d_matrix_ii.md](file:///mnt/d/sahaj/dsa/2026-10-09-search_a_2d_matrix_ii.md) | Top-right corner staircase search ($O(m + n)$) |
| **Find a Peak Element II** | [2026-10-09-find_a_peak_element_ii.md](file:///mnt/d/sahaj/dsa/2026-10-09-find_a_peak_element_ii.md) | Column max + binary search on columns ($O(m \log n)$) |

### 🥞 Stack
| Problem / Topic | File | Key Pattern / Concept |
| :--- | :--- | :--- |
| **Valid Parentheses** | [2026-09-21-valid_parentheses.md](file:///mnt/d/sahaj/dsa/2026-09-21-valid_parentheses.md) | LIFO bracket matching |
| **Evaluate Reverse Polish Notation** | [2026-09-21-eval_rpn.md](file:///mnt/d/sahaj/dsa/2026-09-21-eval_rpn.md) | Operand stack evaluation |

### 🔁 Recursion & Backtracking
| Problem / Topic | File | Key Pattern / Concept |
| :--- | :--- | :--- |
| **Generate Parentheses** | [2026-10-10-generate_parentheses.md](file:///mnt/d/sahaj/dsa/2026-10-10-generate_parentheses.md) | Backtracking with `open < n` and `close < open` rules |
| **Subsets** | [2026-10-10-subsets.md](file:///mnt/d/sahaj/dsa/2026-10-10-subsets.md) | Pick / Don't Pick recursion ($O(N \cdot 2^N)$) |
| **Check Subsequence Sum K** | [2026-10-13-check-subsequence-sum-k.md](file:///mnt/d/sahaj/dsa/2026-10-13-check-subsequence-sum-k.md) | Pick / Don't Pick with short-circuiting & DP memoization |
| **Count Subsequences with Sum K** | [2026-10-13-count-subsequences-with-target-sum.md](file:///mnt/d/sahaj/dsa/2026-10-13-count-subsequences-with-target-sum.md) | Parameterized vs. Functional recursion & DP counting |
| **Generate Binary Strings Without Consecutive 1s** | [2026-10-13-generate-binary-strings-without-consecutive-1s.md](file:///mnt/d/sahaj/dsa/2026-10-13-generate-binary-strings-without-consecutive-1s.md) | Constrained backtracking (`current.back() == '0'`) |
| **Combination Sum** | [2026-10-14-combination-sum.md](file:///mnt/d/sahaj/dsa/2026-10-14-combination-sum.md) | Unbounded pick/stay & don't pick/move backtracking |
| **Combination Sum II** | [2026-10-14-combination-sum-ii.md](file:///mnt/d/sahaj/dsa/2026-10-14-combination-sum-ii.md) | Sort + loop-based backtracking with duplicate skipping |
| **Subsets II** | [2026-10-14-subsets-ii.md](file:///mnt/d/sahaj/dsa/2026-10-14-subsets-ii.md) | Power set with duplicates via sort + loop skipping |
| **Combination Sum III** | [2026-10-17-combination-sum-iii.md](file:///mnt/d/sahaj/dsa/2026-10-17-combination-sum-iii.md) | Fixed-size $k$ sum combinations using digits $1..9$ |
| **Letter Combinations of a Phone Number** | [2026-10-18-letter-combinations-of-a-phone-number.md](file:///mnt/d/sahaj/dsa/2026-10-18-letter-combinations-of-a-phone-number.md) | Phone keypad cartesian product backtracking |
| **Palindrome Partitioning** | [2026-10-18-palindrome-partitioning.md](file:///mnt/d/sahaj/dsa/2026-10-18-palindrome-partitioning.md) | Substring partitioning via backtracking & palindrome pruning |
| **Generate All Substrings (Recursion)** | [2026-10-19-generate-all-substrings-using-recursion.md](file:///mnt/d/sahaj/dsa/2026-10-19-generate-all-substrings-using-recursion.md) | Dual-index recursion simulating nested loops |
| **Word Search** | [2026-10-19-word-search.md](file:///mnt/d/sahaj/dsa/2026-10-19-word-search.md) | 2D grid DFS backtracking with in-place visited masking |

### 🔄 Sorting Algorithms
| Problem / Topic | File | Key Pattern / Concept |
| :--- | :--- | :--- |
| **Bubble Sort** | [2026-09-21-bubble_sort.md](file:///mnt/d/sahaj/dsa/2026-09-21-bubble_sort.md) | Adjacent swap, early exit flag |
| **Insertion Sort** | [2026-09-21-insertion_sort.md](file:///mnt/d/sahaj/dsa/2026-09-21-insertion_sort.md) | Incremental insertion in sorted prefix |
| **Merge Sort** | [2026-09-29-merge_sort.md](file:///mnt/d/sahaj/dsa/2026-09-29-merge_sort.md) | Divide and Conquer ($O(N \log N)$) |
| **Count Inversions** | [2026-09-29-count_inversions.md](file:///mnt/d/sahaj/dsa/2026-09-29-count_inversions.md) | Modified Merge Sort ($O(N \log N)$) |

### 🐢 Fast & Slow Pointers / Cycle Detection
| Problem / Topic | File | Key Pattern / Concept |
| :--- | :--- | :--- |
| **Find the Duplicate Number** | [2026-09-21-find_duplicate_number.md](file:///mnt/d/sahaj/dsa/2026-09-21-find_duplicate_number.md) | Floyd's Tortoise and Hare cycle detection |

### 🔗 Linked List
| Problem / Topic | File | Key Pattern / Concept |
| :--- | :--- | :--- |
| **Delete Node in a Linked List** | [2026-10-18-delete-node-in-a-linked-list.md](file:///mnt/d/sahaj/dsa/2026-10-18-delete-node-in-a-linked-list.md) | O(1) value overwrite & next-node bypass trick |
| **Delete Tail of Linked List** | [2026-10-18-delete-tail-of-linked-list.md](file:///mnt/d/sahaj/dsa/2026-10-18-delete-tail-of-linked-list.md) | O(N) second-to-last node traversal & memory deallocation |
| **Insert at Head of Linked List** | [2026-10-18-insert-at-head-of-linked-list.md](file:///mnt/d/sahaj/dsa/2026-10-18-insert-at-head-of-linked-list.md) | O(1) single-line allocation & head-reference update |
| **Construct Linked List from Array** | [2026-10-19-construct-linked-list-from-array.md](file:///mnt/d/sahaj/dsa/2026-10-19-construct-linked-list-from-array.md) | Head-tail moving pointer & dummy node construction patterns |
| **Add Two Numbers** | [2026-10-19-add-two-numbers.md](file:///mnt/d/sahaj/dsa/2026-10-19-add-two-numbers.md) | Reverse-order digit addition with carry & dummy node |
| **Odd Even Linked List** | [2026-10-19-odd-even-linked-list.md](file:///mnt/d/sahaj/dsa/2026-10-19-odd-even-linked-list.md) | In-place two-pointer alternating node stitching |
| **Reverse Linked List** | [2026-10-20-reverse-linked-list.md](file:///mnt/d/sahaj/dsa/2026-10-20-reverse-linked-list.md) | Iterative 3-pointer in-place reversal ($O(1)$ space) vs recursive |
| **Remove Nth Node From End of List** | [2026-10-20-remove-nth-node-from-end-of-list.md](file:///mnt/d/sahaj/dsa/2026-10-20-remove-nth-node-from-end-of-list.md) | 1-pass fast & slow two-pointer gap technique with dummy node |
| **Sort a Linked List of 0s, 1s, and 2s** | [2026-10-20-sort-linked-list-of-0s-1s-2s.md](file:///mnt/d/sahaj/dsa/2026-10-20-sort-linked-list-of-0s-1s-2s.md) | 1-pass 3-dummy pointer partitioning & stitching vs value overwrite |
| **Add 1 to a Number Represented as Linked List** | [2026-10-20-add-one-to-linked-list.md](file:///mnt/d/sahaj/dsa/2026-10-20-add-one-to-linked-list.md) | Recursive carry propagation ($O(1)$ reversals) vs in-place reverse |
| **Middle of the Linked List** | [2026-10-24-middle-of-the-linked-list.md](file:///mnt/d/sahaj/dsa/2026-10-24-middle-of-the-linked-list.md) | Tortoise and Hare (fast & slow pointer) 1-pass technique |
| **Delete the Middle Node of a Linked List** | [2026-10-24-delete-the-middle-node-of-a-linked-list.md](file:///mnt/d/sahaj/dsa/2026-10-24-delete-the-middle-node-of-a-linked-list.md) | Dummy-offset fast & slow pointer (zero hardcoded edge cases) |
| **Palindrome Linked List** | [2026-10-24-palindrome-linked-list.md](file:///mnt/d/sahaj/dsa/2026-10-24-palindrome-linked-list.md) | First-half middle finding, 2nd-half reversal, comparison & restoration |
| **Intersection of Two Linked Lists** | [2026-10-25-intersection-of-two-linked-lists.md](file:///mnt/d/sahaj/dsa/2026-10-25-intersection-of-two-linked-lists.md) | Two-pointer switching length equalization ($O(1)$ space) |
| **Linked List Cycle II (Find Cycle Entry)** | [2026-10-27-linked-list-cycle-ii.md](file:///mnt/d/sahaj/dsa/2026-10-27-linked-list-cycle-ii.md) | Floyd's cycle detection Phase 2 mathematical entry derivation ($O(1)$ space) |
| **Find Length of Loop in Linked List** | [2026-10-27-find-length-of-loop-in-linked-list.md](file:///mnt/d/sahaj/dsa/2026-10-27-find-length-of-loop-in-linked-list.md) | Floyd's meeting point traversal & cycle length counting ($O(1)$ space) |








### 🔢 Math & Bit Manipulation
| Problem / Topic | File | Key Pattern / Concept |
| :--- | :--- | :--- |
| **Palindrome Number** | [2026-09-21-palindrome_number.md](file:///mnt/d/sahaj/dsa/2026-09-21-palindrome_number.md) | Reversing half of the number |
| **Reverse Digits** | [2026-09-21-reverse_digits.md](file:///mnt/d/sahaj/dsa/2026-09-21-reverse_digits.md) | Modulo and division digit extraction |
| **Reverse Integer** | [2026-09-21-reverse_integer.md](file:///mnt/d/sahaj/dsa/2026-09-21-reverse_integer.md) | 32-bit signed overflow bounds check |
| **Fibonacci Number** | [2026-09-21-fibonacci_number.md](file:///mnt/d/sahaj/dsa/2026-09-21-fibonacci_number.md) | Iterative space-optimized DP ($O(1)$ space) |
| **Pow(x, n)** | [2026-10-10-powx_n.md](file:///mnt/d/sahaj/dsa/2026-10-10-powx_n.md) | Binary exponentiation ($O(\log n)$) |
| **Count Good Numbers** | [2026-10-10-count-good-numbers.md](file:///mnt/d/sahaj/dsa/2026-10-10-count-good-numbers.md) | Modular binary exponentiation ($O(\log n)$) |
| **Bit Basics and Operators** | [2026-10-28-bit-basics-and-operators.md](file:///mnt/d/sahaj/dsa/2026-10-28-bit-basics-and-operators.md) | Fundamental bitwise operators, masks, two's complement, and Brian Kernighan algorithm |
| **Number of 1 Bits (Hamming Weight)** | [2026-10-31-number-of-1-bits-hamming-weight.md](file:///mnt/d/sahaj/dsa/2026-10-31-number-of-1-bits-hamming-weight.md) | Brian Kernighan's $O(K)$ lowest set bit clearing vs builtin popcount |
| **Set the Rightmost Unset Bit** | [2026-10-31-set-the-rightmost-unset-bit.md](file:///mnt/d/sahaj/dsa/2026-10-31-set-the-rightmost-unset-bit.md) | Bitwise formula $n \mid (n + 1)$ ($O(1)$ time, 0 loops) |
| **Swap Two Numbers** | [2026-10-31-swap-two-numbers.md](file:///mnt/d/sahaj/dsa/2026-10-31-swap-two-numbers.md) | In-place swap using bitwise XOR vs arithmetic (+, -) |

### 💡 Greedy Algorithms
| Problem / Topic | File | Key Pattern / Concept |
| :--- | :--- | :--- |
| **Assign Cookies** | [2026-11-01-assign-cookies.md](file:///mnt/d/sahaj/dsa/2026-11-01-assign-cookies.md) | Sort + Two Pointers greedy allocation ($O(N \log N + M \log M)$) |
| **Lemonade Change** | [2026-11-01-lemonade-change.md](file:///mnt/d/sahaj/dsa/2026-11-01-lemonade-change.md) | Greedy denomination counting & preserving flexible bills ($O(1)$ space) |
| **Jump Game** | [2026-12-28-jump-game.md](file:///mnt/d/sahaj/dsa/2026-12-28-jump-game.md) | Greedy `maxReach` range invariant ($O(N)$ time, $O(1)$ space) |

### 🪟 Sliding Window
| Problem / Topic | File | Key Pattern / Concept |
| :--- | :--- | :--- |
| **Maximum Points You Can Obtain from Cards** | [2026-12-29-maximum-points-you-can-obtain-from-cards.md](file:///mnt/d/sahaj/dsa/2026-12-29-maximum-points-you-can-obtain-from-cards.md) | Fixed-size $n - k$ middle window complement ($O(N)$ time, $O(1)$ space) |
| **Longest Substring Without Repeating Characters** | [2026-12-29-longest-substring-without-repeating-characters.md](file:///mnt/d/sahaj/dsa/2026-12-29-longest-substring-without-repeating-characters.md) | Variable sliding window: `visited` shrink loop vs. `lastIdx` jump ($O(N)$ time, $O(1)$ space) |
| **Max Consecutive Ones III** | [2026-12-29-max-consecutive-ones-iii.md](file:///mnt/d/sahaj/dsa/2026-12-29-max-consecutive-ones-iii.md) | Variable sliding window with at most $k$ zeros ($O(N)$ time, $O(1)$ space) |
| **Fruit Into Baskets** | [2026-12-29-fruit-into-baskets.md](file:///mnt/d/sahaj/dsa/2026-12-29-fruit-into-baskets.md) | Variable sliding window with at most 2 distinct types ($O(N)$ time, $O(1)$ space) |
| **Longest Substring with K Uniques** | [2026-12-29-longest-k-unique-characters-substring.md](file:///mnt/d/sahaj/dsa/2026-12-29-longest-k-unique-characters-substring.md) | Variable sliding window with **exact** $k$ distinct chars (`mp.size() == k`, `res = -1`) |
| **Longest Repeating Character Replacement** | [2026-12-29-longest-repeating-character-replacement.md](file:///mnt/d/sahaj/dsa/2026-12-29-longest-repeating-character-replacement.md) | `windowLen - maxFreq <= k` sliding window & non-decreasing `maxFreq` optimization ($O(N)$) |
| **Number of Substrings Containing All Three Characters** | [2026-12-29-number-of-substrings-containing-all-three-characters.md](file:///mnt/d/sahaj/dsa/2026-12-29-number-of-substrings-containing-all-three-characters.md) | Monotonic sliding window counting `n - right` extensions ($O(N)$ time, $O(1)$ space) |
| **Binary Subarrays With Sum** | [2026-12-30-binary-subarrays-with-sum.md](file:///mnt/d/sahaj/dsa/2026-12-30-binary-subarrays-with-sum.md) | `atMost(goal) - atMost(goal - 1)` vs. single-pass `prefixZeros` window ($O(N)$ time, $O(1)$ space) |

### 🌳 Binary Trees
| Problem / Topic | File | Key Pattern / Concept |
| :--- | :--- | :--- |
| **Preorder, Inorder & Postorder Traversals** | [2026-12-30-binary-tree-traversals-preorder-inorder-postorder.md](file:///mnt/d/sahaj/dsa/2026-12-30-binary-tree-traversals-preorder-inorder-postorder.md) | Recursive DFS (`Root/Left/Right` ordering, $O(N)$ time, $O(H)$ stack space) |
| **Binary Tree Level Order Traversal** | [2026-12-31-binary-tree-level-order-traversal.md](file:///mnt/d/sahaj/dsa/2026-12-31-binary-tree-level-order-traversal.md) | BFS `queue` with `n = q.size()` level snapshot ($O(N)$ time, $O(W)$ space) |
| **Same Tree** | [2026-12-31-same-tree.md](file:///mnt/d/sahaj/dsa/2026-12-31-same-tree.md) | Dual-tree recursive DFS (`if (!p \|\| !q) return p == q;`, $O(\min(N,M))$ time) |
| **Balanced Binary Tree** | [2027-01-01-balanced-binary-tree.md](file:///mnt/d/sahaj/dsa/2027-01-01-balanced-binary-tree.md) | Bottom-up postorder `height(root, bool& balanced)` ($O(N)$ time, $O(H)$ space) |
| **Diameter of Binary Tree** | [2027-01-01-diameter-of-binary-tree.md](file:///mnt/d/sahaj/dsa/2027-01-01-diameter-of-binary-tree.md) | Postorder `height(root, int& maxDia)` (`lh + rh` peak vs. `1 + max(lh, rh)`) |
| **Symmetric Tree** | [2027-01-01-symmetric-tree.md](file:///mnt/d/sahaj/dsa/2027-01-01-symmetric-tree.md) | Mirror DFS (`t1->left` vs. `t2->right`, `t1->right` vs. `t2->left`, $O(N)$ time) |
| **Check for Children Sum Property** | [2027-01-01-children-sum-property.md](file:///mnt/d/sahaj/dsa/2027-01-01-children-sum-property.md) | Recursive sum check with leaf-node base case (`!root->left && !root->right`) |
| **Binary Tree Zigzag Level Order Traversal** | [2027-01-01-binary-tree-zigzag-level-order-traversal.md](file:///mnt/d/sahaj/dsa/2027-01-01-binary-tree-zigzag-level-order-traversal.md) | Standard BFS queue + index placement (`leftToRight ? i : n - 1 - i`) |
| **Boundary Traversal of Binary Tree** | [2027-01-02-boundary-traversal-of-binary-tree.md](file:///mnt/d/sahaj/dsa/2027-01-02-boundary-traversal-of-binary-tree.md) | Anti-clockwise 3-part split (left boundary, leaves, reversed right boundary) |
| **Binary Tree Right Side View** | [2027-01-02-binary-tree-right-side-view.md](file:///mnt/d/sahaj/dsa/2027-01-02-binary-tree-right-side-view.md) | Reverse preorder DFS (`Root -> Right -> Left` with `depth == ans.size()`) |
| **Count Complete Tree Nodes** | [2027-01-02-count-complete-tree-nodes.md](file:///mnt/d/sahaj/dsa/2027-01-02-count-complete-tree-nodes.md) | Perfect-subtree `lh == rh` shortcut (`(1 << lh) - 1`, $O((\log N)^2)$ time) |
| **Flatten Binary Tree to Linked List** | [2027-01-02-flatten-binary-tree-to-linked-list.md](file:///mnt/d/sahaj/dsa/2027-01-02-flatten-binary-tree-to-linked-list.md) | Morris-style in-place predecessor splicing ($O(N)$ time, $O(1)$ space) |

### 🔍 Binary Search Trees (BST)
| Problem / Topic | File | Key Pattern / Concept |
| :--- | :--- | :--- |
| **Search in a Binary Search Tree** | [2027-01-02-search-in-a-binary-search-tree.md](file:///mnt/d/sahaj/dsa/2027-01-02-search-in-a-binary-search-tree.md) | Tail-recursive BST search converted to $O(1)$-space `while` loop ($O(H)$ time) |
| **Floor and Ceil in a BST** | [2027-01-02-floor-and-ceil-in-bst.md](file:///mnt/d/sahaj/dsa/2027-01-02-floor-and-ceil-in-bst.md) | Monotonic candidate updates along single BST path ($O(H)$ time, $O(1)$ iterative space) |


---

## 🛠️ Languages & Tools

- **Language:** C++ (C++17 / C++20)
- **Formatting:** Markdown with LaTeX math notation
