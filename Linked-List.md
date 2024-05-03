**1. Traversal Technique:**

**Problem:** Given a linked list, traverse through its elements and perform some operation on each node.

**Example:**
```kotlin
class ListNode(var `val`: Int) {
    var next: ListNode? = null
}

fun traverseLinkedList(head: ListNode?) {
    var current = head
    while (current != null) {
        // Perform some operation on current node
        println(current.`val`)
        current = current.next
    }
}
```
**2. Insertion Technique:**

**Problems:** Given a linked list and a value, insert the value into the linked list at a specific.

**Example:**

```kotlin
fun insertNode(head: ListNode?, value: Int, position: Int): ListNode? {
    val newNode = ListNode(value)
    if (position == 0) {
        newNode.next = head
        return newNode
    }
    var prev: ListNode? = null
    var current = head
    var currentPosition = 0
    while (currentPosition < position && current != null) {
        prev = current
        current = current.next
        currentPosition++
    }
    prev?.next = newNode
    newNode.next = current
    return head
}

```

**3. Deletion Technique:**

**Problem:** Given a linked list and a value, delete the first occurrence of the value from the linked list.

**Example:**

```kotlin
fun deleteNode(head: ListNode?, value: Int): ListNode? {
    if (head == null) return null
    if (head.`val` == value) return head.next
    var prev: ListNode? = null
    var current = head
    while (current != null && current.`val` != value) {
        prev = current
        current = current.next
    }
    if (current != null) {
        prev?.next = current.next
    }
    return head
}

```

**4. Reversal Technique:**

**Problem:** Given a linked list, reverse it.

**Example:**

```kotlin
fun reverseList(head: ListNode?): ListNode? {
    var prev: ListNode? = null
    var current = head
    while (current != null) {
        val next = current.next
        current.next = prev
        prev = current
        current = next
    }
    return prev
}
```

**5. Cycle Detection Technique:**

**Problem:** Given a linked list, determine if it contains a cycle.

**Example:**

```kotlin
fun hasCycle(head: ListNode?): Boolean {
    var slow = head
    var fast = head
    while (fast?.next != null && fast.next?.next != null) {
        slow = slow?.next
        fast = fast.next?.next
        if (slow == fast) {
            return true
        }
    }
    return false
}

```

**6. Merge Technique:**

**Problem:** Given two sorted linked lists, merge them into a single sorted linked list

**Example:**

```kotlin
fun mergeTwoLists(l1: ListNode?, l2: ListNode?): ListNode? {
    if (l1 == null) return l2
    if (l2 == null) return l1
    return if (l1.`val` < l2.`val`) {
        l1.next = mergeTwoLists(l1.next, l2)
        l1
    } else {
        l2.next = mergeTwoLists(l1, l2.next)
        l2
    }
}

```

**7. Intersection Technique:**

**Problem:** Given two linked lists, determine if they intersect and return the intersection node. Note that the intersection is defined based on reference, not value.

**Example:**

```kotlin
fun getIntersectionNode(headA: ListNode?, headB: ListNode?): ListNode? {
    var pA = headA
    var pB = headB
    while (pA != pB) {
        pA = if (pA == null) headB else pA.next
        pB = if (pB == null) headA else pB.next
    }
    return pA
}

```

**8. Middle of the Linked List Technique:**

**Problem:** Given a non-empty linked list, return the middle node of the linked list. If there are two middle nodes, return the second middle node.

**Example:**

```kotlin
fun middleNode(head: ListNode?): ListNode? {
    var slow = head
    var fast = head
    while (fast?.next != null) {
        slow = slow?.next
        fast = fast.next?.next
    }
    return slow
}

```

**9. Palindrome Technique:**

**Problem:** Given a singly linked list, determine if it is a palindrome.

**Example:**

```kotlin
fun isPalindrome(head: ListNode?): Boolean {
    var slow = head
    var fast = head
    while (fast?.next != null) {
        slow = slow?.next
        fast = fast.next?.next
    }
    var prev: ListNode? = null
    var current = slow
    while (current != null) {
        val next = current.next
        current.next = prev
        prev = current
        current = next
    }
    var p1 = head
    var p2 = prev
    while (p2 != null) {
        if (p1?.`val` != p2.`val`) {
            return false
        }
        p1 = p1.next
        p2 = p2.next
    }
    return true
}

```

**10. Intersection Point Detection Technique:**

**Problem:** Given two singly linked lists, determine if they intersect at some point and return the intersection node if they do.

**Example:**

```kotlin
fun getIntersectionNode(headA: ListNode?, headB: ListNode?): ListNode? {
    var pA = headA
    var pB = headB
    while (pA != pB) {
        pA = if (pA == null) headB else pA.next
        pB = if (pB == null) headA else pB.next
    }
    return pA
}

```

**11. Flattening a Multilevel Doubly Linked List Technique:**

**Problem:** Given a doubly linked list with child pointers, flatten it into a single-level linked list.

**Example:**

```kotlin
class Node(var `val`: Int) {
    var prev: Node? = null
    var next: Node? = null
    var child: Node? = null
}

fun flatten(head: Node?): Node? {
    var current = head
    while (current != null) {
        if (current.child != null) {
            val next = current.next
            val childTail = getTail(current.child!!)
            current.next = current.child
            current.child!!.prev = current
            childTail.next = next
            if (next != null) next.prev = childTail
            current.child = null
        }
        current = current.next
    }
    return head
}

fun getTail(node: Node): Node {
    var current = node
    while (current.next != null) {
        current = current.next!!
    }
    return current
}

```

**12. Reorder Linked List Technique:**

**Problem:** Given a singly linked list, reorder it such that nodes from the second half are inserted alternately into the first half.

**Example:**

```kotlin
fun reorderList(head: ListNode?) {
    val middle = findMiddle(head)
    val secondHalf = reverseList(middle?.next)
    middle?.next = null
    mergeLists(head, secondHalf)
}

fun findMiddle(head: ListNode?): ListNode? {
    var slow = head
    var fast = head
    while (fast?.next != null && fast.next?.next != null) {
        slow = slow?.next
        fast = fast.next?.next
    }
    return slow
}

fun reverseList(head: ListNode?): ListNode? {
    var prev: ListNode? = null
    var current = head
    while (current != null) {
        val next = current.next
        current.next = prev
        prev = current
        current = next
    }
    return prev
}

fun mergeLists(l1: ListNode?, l2: ListNode?) {
    var p1 = l1
    var p2 = l2
    while (p2 != null) {
        val next1 = p1?.next
        val next2 = p2.next
        p1?.next = p2
        p2.next = next1
        p1 = next1
        p2 = next2
    }
}

```

**13. Clone Linked List with Random Pointer Technique:**

**Problem:** Given a linked list where each node has a next pointer and a random pointer, clone the linked list.

**Example:**

```kotlin
class Node(var `val`: Int) {
    var next: Node? = null
    var random: Node? = null
}

fun copyRandomList(head: Node?): Node? {
    val map = mutableMapOf<Node, Node>()
    var current = head
    while (current != null) {
        map[current] = Node(current.`val`)
        current = current.next
    }
    current = head
    while (current != null) {
        map[current]?.next = map[current?.next]
        map[current]?.random = map[current?.random]
        current = current.next
    }
    return map[head]
}

```

**14. Detecting Cycle and Finding Start of Cycle Technique:**

**Problem:** Given a linked list, detect if it contains a cycle. If it does, find the start of the cycle.

**Example:**

```kotlin
fun detectCycle(head: ListNode?): ListNode? {
    var slow = head
    var fast = head
    var hasCycle = false
    while (fast?.next != null && fast.next?.next != null) {
        slow = slow?.next
        fast = fast.next?.next
        if (slow == fast) {
            hasCycle = true
            break
        }
    }
    if (!hasCycle) return null
    slow = head
    while (slow != fast) {
        slow = slow?.next
        fast = fast?.next
    }
    return slow
}

```

**15. Swapping Nodes in Pairs Technique:**

**Problem:** Given a linked list, swap every two adjacent nodes and return its head.

**Example:**

```kotlin
fun swapPairs(head: ListNode?): ListNode? {
    val dummy = ListNode(0)
    dummy.next = head
    var prev = dummy
    while (prev.next != null && prev.next?.next != null) {
        val first = prev.next
        val second = prev.next?.next
        first?.next = second?.next
        second?.next = first
        prev.next = second
        prev = first!!
    }
    return dummy.next
}

```

**16. Removing N-th Node from End Technique:**

**Problem:** Given a linked list, remove the n-th node from the end of the list and return its head.

**Example:**

```kotlin
fun removeNthFromEnd(head: ListNode?, n: Int): ListNode? {
    val dummy = ListNode(0)
    dummy.next = head
    var first: ListNode? = dummy
    var second: ListNode? = dummy
    for (i in 1..n + 1) {
        first = first?.next
    }
    while (first != null) {
        first = first.next
        second = second?.next
    }
    second?.next = second?.next?.next
    return dummy.next
}

```

**17. Partitioning a Linked List Technique:**

Problem: Given a linked list and a value x, partition it such that all nodes less than x come before nodes greater than or equal to x.

**Example:**

```kotlin
fun partition(head: ListNode?, x: Int): ListNode? {
    val beforeHead = ListNode(0)
    val afterHead = ListNode(0)
    var before = beforeHead
    var after = afterHead
    var current = head
    while (current != null) {
        if (current.`val` < x) {
            before.next = current
            before = before.next!!
        } else {
            after.next = current
            after = after.next!!
        }
        current = current.next
    }
    after.next = null
    before.next = afterHead.next
    return beforeHead.next
}

```

**18. Rotating a Linked List Technique:**

**Problem:** Given a linked list, rotate the list to the right by k places, where k is non-negative.

**Example:**

```kotlin
fun rotateRight(head: ListNode?, k: Int): ListNode? {
    if (head == null || head.next == null || k == 0) return head
    var len = 1
    var tail = head
    while (tail?.next != null) {
        tail = tail.next
        len++
    }
    val steps = k % len
    if (steps == 0) return head
    var newTail = head
    repeat(len - steps - 1) {
        newTail = newTail?.next
    }
    val newHead = newTail?.next
    newTail?.next = null
    tail?.next = head
    return newHead
}

```