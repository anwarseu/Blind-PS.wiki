**1. Implement Queue using Stacks:**

**Problem:** Implement a first in first out (FIFO) queue using only two stacks. The implemented queue should support all the functions of a normal queue (push, pop, peek, empty).

**Example**

```kotlin
class MyQueue() {
    private val stack1 = Stack<Int>()
    private val stack2 = Stack<Int>()

    fun push(x: Int) {
        stack1.push(x)
    }

    fun pop(): Int {
        if (stack2.isEmpty()) {
            while (stack1.isNotEmpty()) {
                stack2.push(stack1.pop())
            }
        }
        return stack2.pop()
    }

    fun peek(): Int {
        if (stack2.isEmpty()) {
            while (stack1.isNotEmpty()) {
                stack2.push(stack1.pop())
            }
        }
        return stack2.peek()
    }

    fun empty(): Boolean {
        return stack1.isEmpty() && stack2.isEmpty()
    }
}
```

**2. Sliding Window Maximum:**

**Problem:** You are given an array of integers nums, there is a sliding window of size k which is moving from the very left of the array to the very right. You can only see the k numbers in the window. Return the maximum element in each window.

**Example**

```kotlin
fun maxSlidingWindow(nums: IntArray, k: Int): IntArray {
    val result = mutableListOf<Int>()
    val deque = ArrayDeque<Int>()
    for (i in nums.indices) {
        while (deque.isNotEmpty() && nums[deque.last] <= nums[i]) {
            deque.removeLast()
        }
        deque.addLast(i)
        if (deque.first == i - k) {
            deque.removeFirst()
        }
        if (i >= k - 1) {
            result.add(nums[deque.first])
        }
    }
    return result.toIntArray()
}

```

**3. Number of Recent Calls:**

**Problem:** You have a RecentCounter class which counts the number of recent requests within a certain time frame. Implement the RecentCounter class:
RecentCounter() Initializes the counter with zero recent requests.
int ping(int t) Adds a new request at time t, where t represents some time in milliseconds, and returns the number of requests that have happened in the past 3000 milliseconds (including the new request). Specifically, return the number of requests that have happened in the inclusive range [t - 3000, t].

**Example**

```kotlin
class RecentCounter() {
    private val queue = LinkedList<Int>()

    fun ping(t: Int): Int {
        queue.add(t)
        while (queue.peek() < t - 3000) {
            queue.poll()
        }
        return queue.size
    }
}

```

**4. Rotting Oranges:**

**Problem:** You are given an m x n grid where each cell can have one of three values:
0 representing an empty cell,
1 representing a fresh orange, or
2 representing a rotten orange.
Every minute, any fresh orange that is 4-directionally adjacent to a rotten orange becomes rotten. Return the minimum number of minutes that must elapse until no cell has a fresh orange. If this is impossible, return -1.

**Example**

```kotlin
fun orangesRotting(grid: Array<IntArray>): Int {
    val directions = arrayOf(intArrayOf(-1, 0), intArrayOf(1, 0), intArrayOf(0, -1), intArrayOf(0, 1))
    val rows = grid.size
    val cols = grid[0].size
    val queue = LinkedList<Pair<Int, Int>>()
    var freshCount = 0
    for (i in 0 until rows) {
        for (j in 0 until cols) {
            if (grid[i][j] == 1) freshCount++
            if (grid[i][j] == 2) queue.offer(Pair(i, j))
        }
    }
    var minutes = 0
    while (queue.isNotEmpty() && freshCount > 0) {
        val size = queue.size
        repeat(size) {
            val (x, y) = queue.poll()
            for (dir in directions) {
                val newX = x + dir[0]
                val newY = y + dir[1]
                if (newX in 0 until rows && newY in 0 until cols && grid[newX][newY] == 1) {
                    grid[newX][newY] = 2
                    queue.offer(Pair(newX, newY))
                    freshCount--
                }
            }
        }
        minutes++
    }
    return if (freshCount == 0) minutes else -1
}

```

**5. Implement Stack using Queues:**

**Problem:** Implement a last in first out (LIFO) stack using only two queues. The implemented stack should support all the functions of a normal stack (push, top, pop, and empty).

**Example**

```kotlin
class MyStack() {
    private val queue = LinkedList<Int>()

    fun push(x: Int) {
        queue.add(x)
        repeat(queue.size - 1) {
            queue.add(queue.poll())
        }
    }

    fun pop(): Int {
        return queue.poll()
    }

    fun top(): Int {
        return queue.peek()
    }

    fun empty(): Boolean {
        return queue.isEmpty()
    }
}

```

**6. Design Circular Queue:**

**Problem:** Design your implementation of the circular queue. The circular queue is a linear data structure in which the operations are performed based on the FIFO (First In First Out) principle and the last position is connected back to the first position to make a circle. It also supports the following operations:
MyCircularQueue(k): Constructor, set the size of the queue to be k.
enQueue(value): Insert an element into the circular queue. Return true if the operation is successful.
deQueue(): Delete an element from the circular queue. Return true if the operation is successful.
Front(): Get the front item from the queue. If the queue is empty, return -1.
Rear(): Get the last item from the queue. If the queue is empty, return -1.
isEmpty(): Checks whether the circular queue is empty or not.
isFull(): Checks whether the circular queue is full or not.

**Example**

```kotlin
class MyCircularQueue(private val k: Int) {
    private val queue = IntArray(k)
    private var front = 0
    private var rear = 0
    private var size = 0

    fun enQueue(value: Int): Boolean {
        if (isFull()) return false
        queue[rear] = value
        rear = (rear + 1) % k
        size++
        return true
    }

    fun deQueue(): Boolean {
        if (isEmpty()) return false
        front = (front + 1) % k
        size--
        return true
    }

    fun Front(): Int {
        return if (isEmpty()) -1 else queue[front]
    }

    fun Rear(): Int {
        return if (isEmpty()) -1 else queue[(rear - 1 + k) % k]
    }

    fun isEmpty(): Boolean {
        return size == 0
    }

    fun isFull(): Boolean {
        return size == k
    }
}

```

**7. Implement Stack using Single Queue:**

**Problem:** Implement a last in first out (LIFO) stack using only one queue. The implemented stack should support all the functions of a normal stack (push, top, pop, and empty).

**Example**

```kotlin
class MyStack() {
    private val queue = LinkedList<Int>()

    fun push(x: Int) {
        queue.add(x)
        repeat(queue.size - 1) {
            queue.add(queue.poll())
        }
    }

    fun pop(): Int {
        return queue.poll()
    }

    fun top(): Int {
        return queue.peek()
    }

    fun empty(): Boolean {
        return queue.isEmpty()
    }
}

```

**8. Moving Average from Data Stream:**

**Problem:** Given a stream of integers and a window size, calculate the moving average of all integers in the sliding window.

**Example**

```kotlin
class MovingAverage(private val size: Int) {
    private val queue = LinkedList<Int>()
    private var sum = 0.0

    fun next(`val`: Int): Double {
        queue.offer(`val`)
        sum += `val`
        if (queue.size > size) {
            sum -= queue.poll()
        }
        return sum / queue.size
    }
}

```

**9. The Maze:**

**Problem:** Given a 2D array representing the maze, you are initially positioned at the start point and need to reach the destination point. The maze contains walls represented by 1s, and empty spaces represented by 0s. You may assume that the borders of the maze are all walls. Determine whether you can reach the destination.

**Example**

```kotlin
fun hasPath(maze: Array<IntArray>, start: IntArray, destination: IntArray): Boolean {
    val directions = arrayOf(intArrayOf(0, 1), intArrayOf(0, -1), intArrayOf(1, 0), intArrayOf(-1, 0))
    val rows = maze.size
    val cols = maze[0].size
    val visited = Array(rows) { BooleanArray(cols) }
    val queue = LinkedList<IntArray>()
    queue.offer(start)
    visited[start[0]][start[1]] = true
    while (queue.isNotEmpty()) {
        val current = queue.poll()
        if (current.contentEquals(destination)) return true
        for (dir in directions) {
            var x = current[0] + dir[0]
            var y = current[1] + dir[1]
            while (x in 0 until rows && y in 0 until cols && maze[x][y] == 0) {
                x += dir[0]
                y += dir[1]
            }
            x -= dir[0]
            y -= dir[1]
            if (!visited[x][y]) {
                visited[x][y] = true
                queue.offer(intArrayOf(x, y))
            }
        }
    }
    return false
}

```
