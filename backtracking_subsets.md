# Backtracking Explained with String Subsets

Backtracking is a powerful algorithm for finding all possible solutions to a problem. It works by building a solution step-by-step. If a step leads to a dead end, it goes back (backtracks) and tries a different step.

A classic example is finding all subsets of a string.

## The Problem: Subsets of "abc"

Given the string "abc", we want to find all possible combinations of its characters (including the empty string).

The subsets are: `""`, `"a"`, `"b"`, `"c"`, `"ab"`, `"ac"`, `"bc"`, `"abc"`.

## The Backtracking Process (as a Decision Tree)

We can visualize the backtracking process as a decision tree. At each level, we decide whether to include the next character of the string in our current subset.

Here is an ASCII diagram representing the decision tree for "abc":

```
                                          (initial call)
                                                ""
                                                 |
                                 +---------------+---------------+
                                 |                               |
                           (a included)                    (a excluded)
                                "a"                             ""
                                 |                               |
                 +---------------+---------------+ +---------------+---------------+
                 |               |               |               |               |
           (b included)    (b excluded)    (b included)    (b excluded)
               "ab"            "a"             "b"             ""
                 |               |               |               |
           +-----+-----+     +-----+-----+     +-----+-----+     +-----+-----+
           |           |     |           |     |           |     |           |
     (c incl)    (c excl) (c incl)  (c excl) (c incl)  (c excl) (c incl)  (c excl)
       "abc"       "ab"     "ac"      "a"      "bc"      "b"      "c"       ""
```

### How to Read the Diagram:

1.  **Start at the top:** We begin with an empty subset.
2.  **Branch for each character:** For each character in "abc", we create two branches:
    *   **Left Branch:** We *include* the character in our subset.
    *   **Right Branch:** We *do not include* the character.
3.  **Follow the paths:** Each path from the root to a leaf node represents a complete decision process and gives us one of the final subsets.

This tree structure perfectly illustrates the backtracking process:

*   **Exploring:** Moving down the tree is like exploring a potential solution.
*   **Backtracking:** When we reach a leaf, we have a complete subset. To find the next subset, we "backtrack" up the tree to the last decision point and take the other branch.

## Pseudocode for Subset Generation

Here is a generic pseudocode for the backtracking algorithm to find all subsets of a given set (or characters of a string).

```
function find_subsets(input_set, current_index, current_subset):

  // Base case: when we have considered all elements
  if current_index == length(input_set):
    print(current_subset)
    return

  // Decision 1: Exclude the element at current_index
  find_subsets(input_set, current_index + 1, current_subset)

  // Decision 2: Include the element at current_index
  find_subsets(input_set, current_index + 1, current_subset + input_set[current_index])

// Initial call
find_subsets(input_set, 0, "")
```

### Explanation of the Pseudocode:

*   `input_set`: The original set of items (e.g., the characters of "abc").
*   `current_index`: The index of the element we are currently considering.
*   `current_subset`: The subset we have built so far.

1.  **Base Case:** The recursion stops when `current_index` goes past the last element. At this point, `current_subset` is a complete subset, and we print it.

2.  **Recursive Step (The Two Decisions):**
    *   **Exclude:** We first make a recursive call *without* adding the current element to our subset. This corresponds to the right branches in our decision tree.
    *   **Include:** Then, we make another recursive call, this time *adding* the current element. This corresponds to the left branches.

This "include/exclude" pattern is the core of the backtracking logic for subset problems. By exploring both possibilities at each step, we guarantee that we will generate every single possible subset.