**1. Traversal Techniques:**

**Preorder Traversal:** Visit the current node, then recursively visit its left subtree, and finally its right subtree.

**Inorder Traversal:** Recursively visit the left subtree, then visit the current node, and finally the right subtree.

**Postorder Traversal:** Recursively visit the left subtree, then the right subtree, and finally visit the current node.

**Level Order Traversal:** Visit nodes level by level, starting from the root and moving down to the deepest level.

**Example:**

```kotlin
class TreeNode(var `val`: Int) {
    var left: TreeNode? = null
    var right: TreeNode? = null
}

fun preorderTraversal(root: TreeNode?): List<Int> {
    val result = mutableListOf<Int>()
    fun preorder(node: TreeNode?) {
        if (node == null) return
        result.add(node.`val`)
        preorder(node.left)
        preorder(node.right)
    }
    preorder(root)
    return result
}

```

**2. Search Techniques:**

**Depth-First Search (DFS):** Explore as far as possible along each branch before backtracking.

**Breadth-First Search (BFS):** Explore all neighbor nodes at the present depth before moving on to the nodes at the next depth level.

**Example:**

```kotlin
fun dfs(root: TreeNode?) {
    if (root == null) return
    // Process current node
    dfs(root.left)
    dfs(root.right)
}

fun bfs(root: TreeNode?) {
    val queue = LinkedList<TreeNode>()
    root?.let { queue.offer(it) }
    while (queue.isNotEmpty()) {
        val node = queue.poll()
        // Process current node
        node.left?.let { queue.offer(it) }
        node.right?.let { queue.offer(it) }
    }
}

```

**3. Binary Search Tree (BST) Techniques:**

**Insertion:** Insert a new node into a binary search tree while maintaining the BST property.

**Deletion:** Remove a node from a binary search tree while maintaining the BST property.

**Searching:** Find a specific node or determine if a value exists in the binary search tree.

**Example:**

```kotlin
fun insert(root: TreeNode?, value: Int): TreeNode? {
    if (root == null) return TreeNode(value)
    if (value < root.`val`) {
        root.left = insert(root.left, value)
    } else {
        root.right = insert(root.right, value)
    }
    return root
}

fun delete(root: TreeNode?, value: Int): TreeNode? {
    if (root == null) return null
    if (value < root.`val`) {
        root.left = delete(root.left, value)
    } else if (value > root.`val`) {
        root.right = delete(root.right, value)
    } else {
        if (root.left == null) return root.right
        if (root.right == null) return root.left
        val successor = findMin(root.right!!)
        root.`val` = successor.`val`
        root.right = delete(root.right, successor.`val`)
    }
    return root
}

fun search(root: TreeNode?, value: Int): Boolean {
    if (root == null) return false
    if (value == root.`val`) return true
    return if (value < root.`val`) search(root.left, value) else search(root.right, value)
}

fun findMin(root: TreeNode): TreeNode {
    var current = root
    while (current.left != null) {
        current = current.left!!
    }
    return current
}

```

**4. Tree Construction Techniques:**

**From Inorder and Preorder/Postorder Traversal:** Construct a binary tree given its inorder and either preorder or postorder traversal.

**From Level Order Traversal:** Construct a binary tree from its level order traversal.

**Example:**

```kotlin
fun buildTree(preorder: IntArray, inorder: IntArray): TreeNode? {
    // Implementation omitted for brevity
}

fun buildTreeFromLevelOrder(levelOrder: List<Int?>): TreeNode? {
    // Implementation omitted for brevity
}

```

**5. Binary Tree Diameter Technique:**

**Problem:** Given a binary tree, find the length of the longest path between any two nodes in the tree. This path may or may not pass through the root.

**Example:**

```kotlin
var diameter = 0
fun diameterOfBinaryTree(root: TreeNode?): Int {
    dfs(root)
    return diameter
}

fun dfs(node: TreeNode?): Int {
    if (node == null) return 0
    val left = dfs(node.left)
    val right = dfs(node.right)
    diameter = maxOf(diameter, left + right)
    return maxOf(left, right) + 1
}

```

**6. Lowest Common Ancestor (LCA) Technique:**

**Problem:** Given a binary tree and two nodes, find the lowest common ancestor (LCA) of the two nodes.

**Example:**

```kotlin
fun lowestCommonAncestor(root: TreeNode?, p: TreeNode?, q: TreeNode?): TreeNode? {
    if (root == null || root == p || root == q) return root
    val left = lowestCommonAncestor(root.left, p, q)
    val right = lowestCommonAncestor(root.right, p, q)
    return if (left != null && right != null) root else left ?: right
}

```

**7. Binary Tree Maximum Path Sum Technique:**

**Problem:** Given a binary tree, find the maximum path sum. The path may start and end at any node in the tree.

**Example:**

```kotlin
var maxSum = Int.MIN_VALUE
fun maxPathSum(root: TreeNode?): Int {
    maxGain(root)
    return maxSum
}

fun maxGain(node: TreeNode?): Int {
    if (node == null) return 0
    val leftGain = maxOf(maxGain(node.left), 0)
    val rightGain = maxOf(maxGain(node.right), 0)
    val newPathSum = node.`val` + leftGain + rightGain
    maxSum = maxOf(maxSum, newPathSum)
    return node.`val` + maxOf(leftGain, rightGain)
}

```

**8. Serialize and Deserialize Technique:**

**Problem:** Serialize a binary tree into a string representation and then deserialize it back to a binary tree.

**Example:**

```kotlin
fun serialize(root: TreeNode?): String {
    if (root == null) return "null"
    return root.`val`.toString() + "," + serialize(root.left) + "," + serialize(root.right)
}

fun deserialize(data: String): TreeNode? {
    val nodes = data.split(",")
    val queue = LinkedList<String>()
    nodes.forEach { queue.offer(it) }
    return buildTree(queue)
}

fun buildTree(queue: Queue<String>): TreeNode? {
    val value = queue.poll()
    if (value == "null") return null
    val node = TreeNode(value.toInt())
    node.left = buildTree(queue)
    node.right = buildTree(queue)
    return node
}

```

**9. Balanced Binary Tree Checking Technique:**

**Problem:** Given a binary tree, determine if it is height-balanced. A height-balanced binary tree is defined as a binary tree in which the depth of the two subtrees of every node never differs by more than one.

**Example:**

```kotlin
fun isBalanced(root: TreeNode?): Boolean {
    return getHeight(root) != -1
}

fun getHeight(node: TreeNode?): Int {
    if (node == null) return 0
    val leftHeight = getHeight(node.left)
    if (leftHeight == -1) return -1
    val rightHeight = getHeight(node.right)
    if (rightHeight == -1) return -1
    return if (kotlin.math.abs(leftHeight - rightHeight) > 1) -1 else 1 + kotlin.math.max(leftHeight, rightHeight)
}

```

**10. Path Sum Technique:**

**Problem:** Given a binary tree and a sum, determine if the tree has a root-to-leaf path such that adding up all the values along the path equals the given sum.

**Example:**

```kotlin
fun hasPathSum(root: TreeNode?, sum: Int): Boolean {
    if (root == null) return false
    if (root.left == null && root.right == null && sum - root.`val` == 0) return true
    return hasPathSum(root.left, sum - root.`val`) || hasPathSum(root.right, sum - root.`val`)
}

```

**11. Count Complete Tree Nodes Technique:**

**Problem:** Given a complete binary tree, count the number of nodes in the tree.

**Example:**

```kotlin
fun countNodes(root: TreeNode?): Int {
    if (root == null) return 0
    val leftDepth = getLeftDepth(root)
    val rightDepth = getRightDepth(root)
    return if (leftDepth == rightDepth) (1 shl leftDepth) - 1 else 1 + countNodes(root.left) + countNodes(root.right)
}

fun getLeftDepth(node: TreeNode?): Int {
    var depth = 0
    var current = node
    while (current != null) {
        depth++
        current = current.left
    }
    return depth
}

fun getRightDepth(node: TreeNode?): Int {
    var depth = 0
    var current = node
    while (current != null) {
        depth++
        current = current.right
    }
    return depth
}

```

**12. Maximum Depth of Binary Tree Technique:**

**Problem:** Given a binary tree, find its maximum depth. The maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.

**Example:**

```kotlin
fun maxDepth(root: TreeNode?): Int {
    if (root == null) return 0
    return 1 + maxOf(maxDepth(root.left), maxDepth(root.right))
}

```

**13. Symmetric Tree Checking Technique:**

**Problem:** Given a binary tree, check whether it is a mirror of itself (i.e., symmetric around its center).

**Example:**

```kotlin
fun isSymmetric(root: TreeNode?): Boolean {
    return isMirror(root, root)
}

fun isMirror(node1: TreeNode?, node2: TreeNode?): Boolean {
    if (node1 == null && node2 == null) return true
    if (node1 == null || node2 == null) return false
    return (node1.`val` == node2.`val`)
            && isMirror(node1.left, node2.right)
            && isMirror(node1.right, node2.left)
}

```

**14. Construct Binary Tree from Inorder and Postorder Traversal Technique:**

**Problem:** Given inorder and postorder traversal sequences of a binary tree, construct the binary tree.

**Example:**

```kotlin
fun buildTree(inorder: IntArray, postorder: IntArray): TreeNode? {
    return buildTreeHelper(inorder, postorder, postorder.size - 1, 0, inorder.size - 1)
}

fun buildTreeHelper(inorder: IntArray, postorder: IntArray, postEnd: Int, inStart: Int, inEnd: Int): TreeNode? {
    if (inStart > inEnd) return null
    val root = TreeNode(postorder[postEnd])
    var index = inStart
    while (inorder[index] != postorder[postEnd]) index++
    val rightTreeSize = inEnd - index
    root.left = buildTreeHelper(inorder, postorder, postEnd - rightTreeSize - 1, inStart, index - 1)
    root.right = buildTreeHelper(inorder, postorder, postEnd - 1, index + 1, inEnd)
    return root
}

```

**15. Binary Tree Zigzag Level Order Traversal Technique:**

**Problem:** Given a binary tree, return the zigzag level order traversal of its nodes' values. Zigzag level order traversal is a traversal technique where nodes at even levels are visited from left to right, and nodes at odd levels are visited from right to left.

**Example:**

```kotlin
fun zigzagLevelOrder(root: TreeNode?): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    if (root == null) return result
    var level = 0
    val queue = LinkedList<TreeNode>()
    queue.offer(root)
    while (queue.isNotEmpty()) {
        val levelSize = queue.size
        val currentLevel = mutableListOf<Int>()
        for (i in 0 until levelSize) {
            val node = queue.poll()
            if (level % 2 == 0) {
                currentLevel.add(node.`val`)
            } else {
                currentLevel.add(0, node.`val`)
            }
            node.left?.let { queue.offer(it) }
            node.right?.let { queue.offer(it) }
        }
        result.add(currentLevel)
        level++
    }
    return result
}

```

**16. Check Balanced Binary Tree Technique:**

**Problem:** Given a binary tree, determine if it is height-balanced. A height-balanced binary tree is defined as a binary tree in which the depth of the two subtrees of every node never differs by more than one.

**Example:**

```kotlin
fun isBalanced(root: TreeNode?): Boolean {
    return checkHeight(root) != -1
}

fun checkHeight(node: TreeNode?): Int {
    if (node == null) return 0
    val leftHeight = checkHeight(node.left)
    if (leftHeight == -1) return -1
    val rightHeight = checkHeight(node.right)
    if (rightHeight == -1) return -1
    return if (kotlin.math.abs(leftHeight - rightHeight) > 1) -1 else 1 + kotlin.math.max(leftHeight, rightHeight)
}

```

**17. Binary Tree Maximum Depth Technique:**

**Problem:** Given a binary tree, find its maximum depth. The maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.

**Example:**

```kotlin
fun maxDepth(root: TreeNode?): Int {
    if (root == null) return 0
    return 1 + maxOf(maxDepth(root.left), maxDepth(root.right))
}

```
**18. Binary Tree Path Sum Technique:**

**Problem:** Given a binary tree and a target sum, determine if the tree has a root-to-leaf path such that adding up all the values along the path equals the given sum.

**Example:**

```kotlin
fun hasPathSum(root: TreeNode?, targetSum: Int): Boolean {
    if (root == null) return false
    if (root.left == null && root.right == null && targetSum - root.`val` == 0) return true
    return hasPathSum(root.left, targetSum - root.`val`) || hasPathSum(root.right, targetSum - root.`val`)
}

```

**19. Binary Tree Right Side View Technique:**

**Problem:** Given a binary tree, imagine yourself standing on the right side of it, return the values of the nodes you can see ordered from top to bottom.

**Example:**

```kotlin
fun rightSideView(root: TreeNode?): List<Int> {
    val result = mutableListOf<Int>()
    if (root == null) return result
    val queue = LinkedList<TreeNode>()
    queue.offer(root)
    while (queue.isNotEmpty()) {
        val levelSize = queue.size
        for (i in 0 until levelSize) {
            val node = queue.poll()
            if (i == levelSize - 1) {
                result.add(node.`val`)
            }
            node.left?.let { queue.offer(it) }
            node.right?.let { queue.offer(it) }
        }
    }
    return result
}

```

**20. Binary Tree to Linked List Conversion Technique:**

**Problem:** Given a binary tree, flatten it to a linked list in-place. The linked list should use the same TreeNode class, where the right child pointer points to the next node in the list, and the left child pointer is always null.

**Example:**

```kotlin
fun flatten(root: TreeNode?) {
    if (root == null) return
    flatten(root.left)
    flatten(root.right)
    val left = root.left
    val right = root.right
    root.left = null
    root.right = left
    var current = root
    while (current.right != null) {
        current = current.right!!
    }
    current.right = right
}

```

**21. Binary Tree Level Order Traversal II Technique:**

**Problem:** Given a binary tree, return the bottom-up level order traversal of its nodes' values (i.e., from left to right, level by level from leaf to root).

**Example:**

```kotlin
fun levelOrderBottom(root: TreeNode?): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    if (root == null) return result
    val queue = LinkedList<TreeNode>()
    queue.offer(root)
    while (queue.isNotEmpty()) {
        val levelSize = queue.size
        val currentLevel = mutableListOf<Int>()
        for (i in 0 until levelSize) {
            val node = queue.poll()
            currentLevel.add(node.`val`)
            node.left?.let { queue.offer(it) }
            node.right?.let { queue.offer(it) }
        }
        result.add(0, currentLevel)
    }
    return result
}

```

**22. Binary Tree Maximum Path Sum Technique:**

**Problem:** Given a binary tree, find the maximum path sum. The path may start and end at any node in the tree.

**Example:**

```kotlin
var maxSum = Int.MIN_VALUE
fun maxPathSum(root: TreeNode?): Int {
    maxGain(root)
    return maxSum
}

fun maxGain(node: TreeNode?): Int {
    if (node == null) return 0
    val leftGain = maxOf(maxGain(node.left), 0)
    val rightGain = maxOf(maxGain(node.right), 0)
    val newPathSum = node.`val` + leftGain + rightGain
    maxSum = maxOf(maxSum, newPathSum)
    return node.`val` + maxOf(leftGain, rightGain)
}

```

**23. Binary Tree Inorder Traversal Technique:**

**Problem:** Given a binary tree, return the inorder traversal of its nodes' values.

**Example:**

```kotlin
fun inorderTraversal(root: TreeNode?): List<Int> {
    val result = mutableListOf<Int>()
    inorder(root, result)
    return result
}

fun inorder(node: TreeNode?, result: MutableList<Int>) {
    if (node == null) return
    inorder(node.left, result)
    result.add(node.`val`)
    inorder(node.right, result)
}

```