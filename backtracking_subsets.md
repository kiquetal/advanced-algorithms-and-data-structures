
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
