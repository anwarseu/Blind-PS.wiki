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
**3. Prefix Sum Technique:**

**Problem:** Given an array of integers nums and an integer k, return the total number of continuous subarrays whose sum equals k.

**Example:**
```kotlin
fun subarraySum(nums: IntArray, k: Int): Int {
    var count = 0
    var currentSum = 0
    val prefixSumMap = mutableMapOf(0 to 1)
    
    for (num in nums) {
        currentSum += num
        count += prefixSumMap.getOrDefault(currentSum - k, 0)
        prefixSumMap[currentSum] = prefixSumMap.getOrDefault(currentSum, 0) + 1
    }
    return count
}

```

**4. Binary Search Technique:**

**Problem:** Given a sorted array of integers nums and a target value target, return the index of the target value in the array or -1 if it is not present.

**Example:**
```kotlin
fun binarySearch(nums: IntArray, target: Int): Int {
    var left = 0
    var right = nums.size - 1
    
    while (left <= right) {
        val mid = left + (right - left) / 2
        when {
            nums[mid] == target -> return mid
            nums[mid] < target -> left = mid + 1
            else -> right = mid - 1
        }
    }
    return -1 // Not found
}
```
**5. Dynamic Programming Technique:**

**Problem:** Given an array of integers nums, find the maximum sum of a contiguous subarray (subarray with at least one element).

**Example:**
```kotlin
fun maxSubArray(nums: IntArray): Int {
    var maxSum = nums[0]
    var currentSum = nums[0]
    
    for (i in 1 until nums.size) {
        currentSum = maxOf(nums[i], currentSum + nums[i])
        maxSum = maxOf(maxSum, currentSum)
    }
    return maxSum
}

```
**6. Greedy Technique:**

**Problem:** Given an array of non-negative integers nums, you are initially positioned at the first index of the array. Each element in the array represents your maximum jump length at that position. Determine if you can reach the last index.

**Example:**
```kotlin
fun canJump(nums: IntArray): Boolean {
    var maxReach = 0
    for (i in nums.indices) {
        if (i > maxReach) return false
        maxReach = maxOf(maxReach, i + nums[i])
    }
    return true
}

```
**7. Backtracking Technique:**

**Problem:** Given an array of distinct integers nums, return all possible permutations of its elements.

**Example:**

```kotlin
fun permute(nums: IntArray): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    backtrack(nums, mutableListOf(), BooleanArray(nums.size), result)
    return result
}

fun backtrack(nums: IntArray, path: MutableList<Int>, used: BooleanArray, result: MutableList<List<Int>>) {
    if (path.size == nums.size) {
        result.add(path.toList())
        return
    }
    for (i in nums.indices) {
        if (!used[i]) {
            path.add(nums[i])
            used[i] = true
            backtrack(nums, path, used, result)
            path.removeAt(path.size - 1)
            used[i] = false
        }
    }
}

```
**8. Counting Technique:**

**Problem:** Given an array of integers nums, return the majority element (element that appears more than ⌊n / 2⌋ times). You may assume that the majority element always exists in the array.

**Example:**
```kotlin
fun majorityElement(nums: IntArray): Int {
    var candidate = nums[0]
    var count = 1
    
    for (i in 1 until nums.size) {
        if (nums[i] == candidate) {
            count++
        } else {
            count--
            if (count == 0) {
                candidate = nums[i]
                count = 1
            }
        }
    }
    return candidate
}

```
**9. Bit Manipulation Technique:**

**Problem:** Given an array of integers nums, every element appears twice except for one. Find that single one.

**Example:**
```kotlin
fun singleNumber(nums: IntArray): Int {
    var result = 0
    for (num in nums) {
        result = result xor num
    }
    return result
}

```
**10. Divide and Conquer Technique:**

**Problem:** Given an array of integers nums, find the maximum sum of any contiguous subarray within the array.

**Example:**
```kotlin
fun maxSubArray(nums: IntArray): Int {
    if (nums.isEmpty()) return 0
    return maxSubArrayHelper(nums, 0, nums.size - 1)
}

fun maxSubArrayHelper(nums: IntArray, left: Int, right: Int): Int {
    if (left == right) return nums[left]
    val mid = left + (right - left) / 2
    val leftMax = maxSubArrayHelper(nums, left, mid)
    val rightMax = maxSubArrayHelper(nums, mid + 1, right)
    val crossMax = maxCrossingSubArray(nums, left, mid, right)
    return maxOf(leftMax, rightMax, crossMax)
}

fun maxCrossingSubArray(nums: IntArray, left: Int, mid: Int, right: Int): Int {
    var leftSum = Int.MIN_VALUE
    var sum = 0
    for (i in mid downTo left) {
        sum += nums[i]
        leftSum = maxOf(leftSum, sum)
    }
    var rightSum = Int.MIN_VALUE
    sum = 0
    for (i in mid + 1..right) {
        sum += nums[i]
        rightSum = maxOf(rightSum, sum)
    }
    return leftSum + rightSum
}

```
**11. Hashing Technique:**

**Problem:** Given an array of integers nums and an integer k, return the maximum length of a subarray that contains the same number of 0's and 1's.

**Example:**
```kotlin
fun findMaxLength(nums: IntArray): Int {
    val map = mutableMapOf<Int, Int>()
    map[0] = -1
    var maxLength = 0
    var count = 0
    for (i in nums.indices) {
        count += if (nums[i] == 0) -1 else 1
        if (map.containsKey(count)) {
            maxLength = maxOf(maxLength, i - map[count]!!)
        } else {
            map[count] = i
        }
    }
    return maxLength
}

fun main() {
    val nums = intArrayOf(0, 1, 0, 1, 1, 0, 0)
    val maxLength = findMaxLength(nums)
    println("Maximum length of contiguous subarray with equal number of 0s and 1s: $maxLength") // Output: 4
}

```
**12. Sorting Technique:**

**Problem:** Given an array of non-negative integers nums, form the largest number by concatenating all elements of the array.

**Example:**
```kotlin
fun largestNumber(nums: IntArray): String {
    val strNums = nums.map { it.toString() }
    val largest = strNums.sortedWith(Comparator { a, b -> (b + a).compareTo(a + b) }).joinToString("")
    return if (largest[0] == '0') "0" else largest
}

```
**13. Recursion Technique:**

**Problem:** Given an array candidates of distinct integers and a target integer target, return a list of all unique combinations of candidates where the chosen numbers sum to target.

**Example:**
```kotlin
fun combinationSum(candidates: IntArray, target: Int): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    backtrack(candidates.sorted(), target, 0, mutableListOf(), result)
    return result
}

fun backtrack(candidates: List<Int>, target: Int, start: Int, path: MutableList<Int>, result: MutableList<List<Int>>) {
    if (target == 0) {
        result.add(path.toList())
        return
    }
    for (i in start until candidates.size) {
        if (candidates[i] <= target) {
            path.add(candidates[i])
            backtrack(candidates, target - candidates[i], i, path, result)
            path.removeAt(path.size - 1)
        }
    }
}

```

**14. Cycle Detection Technique:**

**Problem:** Given an array nums of n integers where nums[i] is in the range [1, n], return an array containing all the duplicates that appear in nums, sorted in ascending order.

**Example:**
```kotlin
fun findDuplicates(nums: IntArray): List<Int> {
    val result = mutableListOf<Int>()
    for (num in nums) {
        val index = Math.abs(num) - 1
        if (nums[index] < 0) {
            result.add(index + 1)
        } else {
            nums[index] = -nums[index]
        }
    }
    return result
}

```
**15. Randomization Technique:**

**Problem:** Given an array nums of distinct integers, return a random shuffling of the array.

**Example:**
```kotlin
class Solution(nums: IntArray) {
    private val original: IntArray = nums.clone()
    private val shuffled: IntArray = nums.clone()
    private val random = Random()

    /** Resets the array to its original configuration and return it. */
    fun reset(): IntArray {
        return original.clone()
    }

    /** Returns a random shuffling of the array. */
    fun shuffle(): IntArray {
        for (i in shuffled.indices.reversed()) {
            val j = random.nextInt(i + 1)
            val temp = shuffled[i]
            shuffled[i] = shuffled[j]
            shuffled[j] = temp
        }
        return shuffled
    }
}

```
**16. Greedy Technique (Interval Scheduling):**

**Problem:** Given an array intervals where intervals[i] = [start_i, end_i], merge all overlapping intervals, and return an array of the non-overlapping intervals that cover all the intervals in the input.

**Example:**
```kotlin
fun merge(intervals: Array<IntArray>): Array<IntArray> {
    intervals.sortBy { it[0] }
    val result = mutableListOf<IntArray>()
    var current = intervals[0]
    for (i in 1 until intervals.size) {
        if (intervals[i][0] <= current[1]) {
            current[1] = maxOf(current[1], intervals[i][1])
        } else {
            result.add(current)
            current = intervals[i]
        }
    }
    result.add(current)
    return result.toTypedArray()
}
```