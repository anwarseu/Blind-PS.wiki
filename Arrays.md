**1. Two Pointers Technique:**

*** Problem:** Given a sorted array of integers numbers and a target value target, return the indices of the two numbers such that they add up to the target.

*** Example:**
```kotlin
fun twoSum(numbers: IntArray, target: Int): IntArray {
    var left = 0
    var right = numbers.size - 1
    
    while (left < right) {
        val sum = numbers[left] + numbers[right]
        when {
            sum == target -> return intArrayOf(left + 1, right + 1)
            sum < target -> left++
            else -> right--
        }
    }
    return intArrayOf(-1, -1) // Not found
}

```