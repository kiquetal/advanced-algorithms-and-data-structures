# Tree Algorithms for Efficient Problem Solving

This guide covers the most essential tree algorithms, ordered to build a strong foundation for tackling a wide range of problems. We'll focus on the "when" and "why," complemented by pseudocode and real-world examples.

---

## 1. Tree Traversal: The Foundation

Traversal algorithms are the building blocks for most other tree operations. Understanding them is non-negotiable.

### a. Depth-First Search (DFS)

DFS explores as far as possible down one branch before backtracking. It's often implemented using recursion or a stack.

*   **When to Use:**
    *   Finding a path between two nodes.
    *   Topological sorting.
    *   Detecting cycles.
    *   When you need to explore all nodes and the path taken is important.

*   **Real-World Scenario:** A file system search. To find a file, you start at a root directory and explore each subdirectory completely before moving to the next sibling directory.

*   **Pseudocode (Recursive):**

    ```
    function DFS(node):
      if node is null:
        return
      visit(node)  // Process the node (e.g., print its value)
      DFS(node.left)
      DFS(node.right)
    ```

    *   **Variations (for Binary Trees):**
        *   **Pre-order:** `visit(node)`, `DFS(node.left)`, `DFS(node.right)` (useful for creating a copy of a tree).
        *   **In-order:** `DFS(node.left)`, `visit(node)`, `DFS(node.right)` (for BSTs, this visits nodes in sorted order).
        *   **Post-order:** `DFS(node.left)`, `DFS(node.right)`, `visit(node)` (useful for deleting nodes in a tree).

### b. Breadth-First Search (BFS)

BFS explores level by level. It's implemented using a queue.

*   **When to Use:**
    *   Finding the shortest path in an unweighted graph or tree.
    *   Level-order traversal.
    *   Web crawlers indexing pages.

*   **Real-World Scenario:** Finding the closest friends of a person in a social network. You first check their direct friends (level 1), then the friends of their friends (level 2), and so on.

*   **Pseudocode:**

    ```
    function BFS(root):
      if root is null:
        return
      queue = new Queue()
      queue.enqueue(root)
      while queue is not empty:
        node = queue.dequeue()
        visit(node)
        if node.left is not null:
          queue.enqueue(node.left)
        if node.right is not null:
          queue.enqueue(node.right)
    ```

---

## 2. Binary Search Tree (BST)

A BST is a binary tree with a special property: for any given node, all values in its left subtree are less than the node's value, and all values in its right subtree are greater.

*   **When to Use:**
    *   When you need to keep a set of items sorted.
    *   Fast search, insertion, and deletion of items (average O(log n)).

*   **Real-World Scenario:** A dictionary or a phone book. You can quickly find a word/name by repeatedly narrowing down the search space. Database indexing also heavily relies on BSTs (and their balanced variants) to quickly locate records.

*   **Pseudocode (Search):**

    ```
    function search(node, value):
      if node is null or node.value == value:
        return node
      if value < node.value:
        return search(node.left, value)
      else:
        return search(node.right, value)
    ```

---

## 3. Balanced Binary Search Trees (e.g., AVL, Red-Black Trees)

These are BSTs that automatically keep their height small (balanced) during insertions and deletions.

*   **When to Use:**
    *   When you need the guarantees of a BST (sorted data, fast operations) but cannot risk the worst-case O(n) time complexity of an unbalanced tree.
    *   Critical for applications that require consistent performance.

*   **Real-World Scenario:** The `std::map` in C++ or `TreeMap` in Java are often implemented using Red-Black Trees. They are used in CPU scheduling, memory management, and database systems where performance guarantees are crucial.

*   **Pseudocode (Conceptual - Rotations are key):**
    The pseudocode for AVL or Red-Black trees is complex due to the balancing logic (rotations). The key idea is:

    ```
    function insert(node, value):
      // 1. Perform a standard BST insertion.
      // 2. Walk back up the tree from the new node to the root.
      // 3. For each node on the path, check if it's unbalanced.
      // 4. If unbalanced, perform the correct rotation (e.g., left-rotate, right-rotate) to restore balance.
    ```

---

## 4. Trie (Prefix Tree)

A Trie is a special tree used to store strings. Each node represents a character, and paths from the root to a node represent a prefix.

*   **When to Use:**
    *   Autocomplete and search suggestions.
    *   Spell checkers.
    *   IP routing tables (finding the longest prefix match).

*   **Real-World Scenario:** The autocomplete feature in a search engine or your phone's keyboard. As you type "cat", the system suggests "caterpillar", "category", etc., by traversing the Trie for the prefix "cat".

*   **Pseudocode (Insertion):**

    ```
    class TrieNode:
      children = map of character to TrieNode
      isEndOfWord = false

    class Trie:
      root = new TrieNode()

      function insert(word):
        node = root
        for each character in word:
          if character not in node.children:
            node.children[character] = new TrieNode()
          node = node.children[character]
        node.isEndOfWord = true
    ```

---

## 5. Heap (Min-Heap / Max-Heap)

A Heap is a complete binary tree where each node is smaller (Min-Heap) or larger (Max-Heap) than its children.

*   **When to Use:**
    *   Implementing Priority Queues (e.g., for scheduling tasks).
    *   Finding the k-th smallest/largest element in a collection.
    *   Graph algorithms like Dijkstra's (to find the next vertex to visit).

*   **Real-World Scenario:** An emergency room's patient queue. Patients are prioritized by the severity of their condition, not by their arrival time. A Min-Heap can efficiently manage this, always providing the patient with the highest priority (lowest severity number).

*   **Pseudocode (Min-Heap Insertion):**

    ```
    function insert(heap, value):
      // 1. Add the value to the end of the heap (maintaining the complete tree property).
      heap.add(value)
      currentIndex = heap.size - 1

      // 2. "Heapify-up": Bubble the new element up as long as it's smaller than its parent.
      while currentIndex > 0 and heap[currentIndex] < heap[parent(currentIndex)]:
        swap(heap[currentIndex], heap[parent(currentIndex)])
        currentIndex = parent(currentIndex)
    ```