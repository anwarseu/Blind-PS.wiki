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

**Example:**
```kotlin
```

**Example:**
```kotlin
```

**Example:**
```kotlin
```

**Example:**
```kotlin
```

**Example:**
```kotlin
```

**Example:**
```kotlin
```

**Example:**
```kotlin
```

**Example:**
```kotlin
```

**Example:**
```kotlin
```

**Example:**
```kotlin
```

**Example:**
```kotlin
```

**Example:**
```kotlin
```

**Example:**
```kotlin
```