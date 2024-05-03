**1. Valid Parentheses:**

**Problem:** Given a string containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.

**Example**

```kotlin
fun isValid(s: String): Boolean {
    val stack = Stack<Char>()
    val map = mapOf(')' to '(', '}' to '{', ']' to '[')
    for (char in s) {
        if (map.containsKey(char)) {
            val top = if (stack.isEmpty()) '#' else stack.pop()
            if (top != map[char]) return false
        } else {
            stack.push(char)
        }
    }
    return stack.isEmpty()
}

```

**2. Evaluate Reverse Polish Notation:**

**Problem:** Evaluate the value of an arithmetic expression in Reverse Polish Notation (postfix notation).

**Example**

```kotlin
fun evalRPN(tokens: Array<String>): Int {
    val stack = Stack<Int>()
    for (token in tokens) {
        when (token) {
            "+" -> stack.push(stack.pop() + stack.pop())
            "-" -> {
                val b = stack.pop()
                val a = stack.pop()
                stack.push(a - b)
            }
            "*" -> stack.push(stack.pop() * stack.pop())
            "/" -> {
                val b = stack.pop()
                val a = stack.pop()
                stack.push(a / b)
            }
            else -> stack.push(token.toInt())
        }
    }
    return stack.pop()
}

```

**3. Next Greater Element I:**

**Problem:** Given two arrays (without duplicates) nums1 and nums2, where nums1 is a subset of nums2, find all the next greater numbers for nums1's elements in the corresponding places of nums2.

**Example**

```kotlin
fun nextGreaterElement(nums1: IntArray, nums2: IntArray): IntArray {
    val map = mutableMapOf<Int, Int>()
    val stack = Stack<Int>()
    for (num in nums2) {
        while (stack.isNotEmpty() && stack.peek() < num) {
            map[stack.pop()] = num
        }
        stack.push(num)
    }
    return nums1.map { map.getOrDefault(it, -1) }.toIntArray()
}

```

**4. Trapping Rain Water:**

**Problem:** Given n non-negative integers representing an elevation map where the width of each bar is 1, compute how much water it can trap after raining.

**Example**

```kotlin
fun trap(height: IntArray): Int {
    val stack = Stack<Int>()
    var ans = 0
    for (i in height.indices) {
        while (stack.isNotEmpty() && height[i] > height[stack.peek()]) {
            val top = stack.pop()
            if (stack.isEmpty()) break
            val distance = i - stack.peek() - 1
            val boundedHeight = minOf(height[i], height[stack.peek()]) - height[top]
            ans += distance * boundedHeight
        }
        stack.push(i)
    }
    return ans
}

```

**5. Min Stack:**

**Problem:** Design a stack that supports push, pop, top, and retrieving the minimum element in constant time.

**Example**

```kotlin
class MinStack() {
    private val stack = Stack<Pair<Int, Int>>()
    fun push(x: Int) {
        val min = if (stack.isEmpty()) x else minOf(x, getMin())
        stack.push(x to min)
    }
    fun pop() {
        stack.pop()
    }
    fun top(): Int {
        return stack.peek().first
    }
    fun getMin(): Int {
        return stack.peek().second
    }
}

```

**6. Remove All Adjacent Duplicates in String:**

**Problem:** Given a string s containing only lowercase English letters, you need to remove all the adjacent duplicates.

**Example**

```kotlin
fun removeDuplicates(s: String): String {
    val stack = Stack<Char>()
    for (char in s) {
        if (stack.isNotEmpty() && stack.peek() == char) {
            stack.pop()
        } else {
            stack.push(char)
        }
    }
    return stack.joinToString("")
}

```

**7. Exclusive Time of Functions:**

**Problem:** Given the logs of n functions, where each log contains a function id, start/end timestamp, and whether the function is starting or ending, return the exclusive time of these functions.

**Example**

```kotlin
fun exclusiveTime(n: Int, logs: List<String>): IntArray {
    val stack = Stack<Int>()
    val result = IntArray(n)
    var prevTime = 0
    for (log in logs) {
        val (id, status, time) = log.split(":")
        val functionId = id.toInt()
        val currentTime = time.toInt()
        if (status == "start") {
            if (stack.isNotEmpty()) {
                result[stack.peek()] += currentTime - prevTime
            }
            stack.push(functionId)
            prevTime = currentTime
        } else {
            result[stack.pop()] += currentTime - prevTime + 1
            prevTime = currentTime + 1
        }
    }
    return result
}

```

**8. Decode String:**

**Problem:** Given an encoded string, return its decoded string. The encoding rule is k[encoded_string], where the encoded_string inside the square brackets is being repeated exactly k times.

**Example**

```kotlin
fun decodeString(s: String): String {
    val stack = Stack<Pair<String, Int>>()
    var currentNum = 0
    var currentStr = StringBuilder()
    for (char in s) {
        when {
            char.isDigit() -> currentNum = currentNum * 10 + (char - '0')
            char == '[' -> {
                stack.push(currentStr.toString() to currentNum)
                currentStr = StringBuilder()
                currentNum = 0
            }
            char == ']' -> {
                val (prevStr, repeatCount) = stack.pop()
                currentStr = StringBuilder(prevStr + currentStr.toString().repeat(repeatCount))
            }
            else -> currentStr.append(char)
        }
    }
    return currentStr.toString()
}

```

**9. Baseball Game:**

**Problem:** You are keeping score for a baseball game with strange rules. The game consists of several rounds, where each round represents a point you score. You are given a list of strings ops, where ops[i] is the ith operation you must apply to the score to get the result of the round.

**Example**

```kotlin
fun calPoints(ops: Array<String>): Int {
    val stack = Stack<Int>()
    for (op in ops) {
        when (op) {
            "+" -> {
                val top = stack.pop()
                val newTop = top + stack.peek()
                stack.push(top)
                stack.push(newTop)
            }
            "D" -> stack.push(2 * stack.peek())
            "C" -> stack.pop()
            else -> stack.push(op.toInt())
        }
    }
    return stack.sum()
}

```

**10. Minimum Add to Make Parentheses Valid:**

**Problem:** Given a string s of '(' and ')' parentheses, we add the minimum number of parentheses ( '(' or ')', and in any positions ) so that the resulting parentheses string is valid.

**Example**

```kotlin
fun minAddToMakeValid(s: String): Int {
    var openCount = 0
    var invalidCount = 0
    for (char in s) {
        when (char) {
            '(' -> openCount++
            ')' -> {
                if (openCount > 0) {
                    openCount--
                } else {
                    invalidCount++
                }
            }
        }
    }
    return openCount + invalidCount
}

```

**11. Remove Outermost Parentheses:**

**Problem:** A valid parentheses string is either empty (""), "(" + A + ")", or A + B, where A and B are valid parentheses strings, and + represents string concatenation. For example, "", "()", "(())()", and "(()(()))" are all valid parentheses strings. A valid parentheses string s is primitive if it is nonempty, has an odd length, and all its substrings of length 2k + 1 are primitive. Remove the outermost parentheses of every primitive string in the primitive decomposition of s.

**Example**

```kotlin
fun removeOuterParentheses(S: String): String {
    var count = 0
    val result = StringBuilder()
    for (char in S) {
        when (char) {
            '(' -> {
                if (count++ > 0) result.append(char)
            }
            ')' -> {
                if (--count > 0) result.append(char)
            }
        }
    }
    return result.toString()
}

```

**12. Next Greater Element III:**

**Problem:** Given a positive integer n, find the smallest integer which has exactly the same digits existing in the integer n and is greater in value than n. If no such positive integer exists, return -1.

**Example**

```kotlin
fun nextGreaterElement(n: Int): Int {
    val chars = n.toString().toCharArray()
    var i = chars.size - 2
    while (i >= 0 && chars[i] >= chars[i + 1]) {
        i--
    }
    if (i == -1) return -1
    var j = chars.size - 1
    while (chars[j] <= chars[i]) {
        j--
    }
    chars[i] = chars[j].also { chars[j] = chars[i] }
    chars.copyOfRange(i + 1, chars.size).reversedArray().forEachIndexed { index, c ->
        chars[i + 1 + index] = c
    }
    val result = String(chars).toLongOrNull()
    return if (result != null && result <= Int.MAX_VALUE) result.toInt() else -1
}

```

**13. Maximum Frequency Stack:**

**Problem:** Implement FreqStack, a class which simulates the operation of a stack-like data structure. FreqStack has two functions:
push(int x), which pushes an integer x onto the stack.
pop(), which removes and returns the most frequent element in the stack. If there is a tie for the most frequent element, the element closest to the top of the stack is removed and returned.

**Example**

```kotlin
class FreqStack() {
    private val freqMap = mutableMapOf<Int, Int>()
    private val groupMap = mutableMapOf<Int, Stack<Int>>()
    private var maxFreq = 0
    
    fun push(x: Int) {
        val freq = freqMap.getOrDefault(x, 0) + 1
        freqMap[x] = freq
        maxFreq = maxOf(maxFreq, freq)
        groupMap.computeIfAbsent(freq) { Stack() }.push(x)
    }
    
    fun pop(): Int {
        val x = groupMap[maxFreq]!!.pop()
        freqMap[x] = freqMap[x]!! - 1
        if (groupMap[maxFreq]!!.isEmpty()) maxFreq--
        return x
    }
}

```

**14. Simplify Path:**

**Problem:** Given an absolute path for a file (Unix-style), simplify it. Or in other words, convert it to the canonical path.

**Example**

```kotlin
fun simplifyPath(path: String): String {
    val stack = Stack<String>()
    val parts = path.split("/")
    for (part in parts) {
        when (part) {
            "", "." -> continue
            ".." -> if (stack.isNotEmpty()) stack.pop()
            else -> stack.push(part)
        }
    }
    return "/" + stack.joinToString("/")
}

```

**15. Evaluate Division:**

**Problem:** You are given equations in the format A / B = k, where A and B are variables represented as strings, and k is a real number (floating-point number). Given some queries, return the answers. If the answer does not exist, return -1.0.

**Example**

```kotlin
fun calcEquation(equations: List<List<String>>, values: DoubleArray, queries: List<List<String>>): DoubleArray {
    val graph = mutableMapOf<String, MutableMap<String, Double>>()
    for ((i, equation) in equations.withIndex()) {
        val (a, b) = equation
        val value = values[i]
        graph.getOrPut(a) { mutableMapOf() }[b] = value
        graph.getOrPut(b) { mutableMapOf() }[a] = 1 / value
    }
    fun dfs(start: String, end: String, visited: MutableSet<String>): Double? {
        if (start !in graph || end !in graph) return null
        if (start == end) return 1.0
        visited.add(start)
        for ((neighbor, value) in graph[start]!!) {
            if (neighbor in visited) continue
            val result = dfs(neighbor, end, visited)
            if (result != null) return value * result
        }
        return null
    }
    val result = DoubleArray(queries.size)
    for ((i, query) in queries.withIndex()) {
        val (start, end) = query
        result[i] = dfs(start, end, mutableSetOf()) ?: -1.0
    }
    return result
}

```