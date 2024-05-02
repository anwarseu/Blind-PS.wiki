**1. Two Pointers Technique:**

**Problem:** Given a sorted array of integers numbers and a target value target, return the indices of the two numbers such that they add up to the target.

**Example:**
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
**2. Sliding Window Technique:**

**Problem:** Given an array of integers nums and an integer target, return the minimum length of a contiguous subarray whose sum is greater than or equal to the target.

**Example:**
```kotlin
fun minSubArrayLen(target: Int, nums: IntArray): Int {
    var left = 0
    var minLength = Int.MAX_VALUE
    var currentSum = 0
    
    for (right in nums.indices) {
        currentSum += nums[right]
        while (currentSum >= target) {
            minLength = minOf(minLength, right - left + 1)
            currentSum -= nums[left]
            left++
        }
    }
    return if (minLength == Int.MAX_VALUE) 0 else minLength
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