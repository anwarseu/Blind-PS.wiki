**1. Single Number:**

**Problem:** Given a non-empty array of integers nums, every element appears twice except for one. Find that single one.

**Example**

```kotlin
fun singleNumber(nums: IntArray): Int {
    var result = 0
    for (num in nums) {
        result = result xor num
    }
    return result
}

```

**2. Counting Bits:**

**Problem:** Given a non-negative integer num, for every number i in the range 0 ≤ i ≤ num, calculate the number of 1's in their binary representation and return them as an array.

**Example**

```kotlin
fun countBits(num: Int): IntArray {
    val result = IntArray(num + 1)
    for (i in 0..num) {
        result[i] = Integer.bitCount(i)
    }
    return result
}

```

**3. Bitwise AND of Numbers Range:**

**Problem:** Given two integers left and right that represent the range [left, right], return the bitwise AND of all numbers in this range, inclusive.

**Example**

```kotlin
fun rangeBitwiseAnd(left: Int, right: Int): Int {
    var shift = 0
    var n = left
    while (n < right) {
        n = n ushr 1
        right = right ushr 1
        shift++
    }
    return n shl shift
}

```

**4. Bitwise ORs of Subarrays:**

**Problem:** Given an array of integers arr, you have to find the bitwise OR of every subarray of arr. Return the sum of all bitwise ORs.

**Example**

```kotlin
fun subarrayBitwiseORs(arr: IntArray): Int {
    val result = mutableSetOf<Int>()
    var cur = mutableSetOf<Int>()
    var prev = mutableSetOf<Int>()
    for (num in arr) {
        cur = mutableSetOf(num)
        for (p in prev) {
            cur.add(p or num)
        }
        prev = cur.toMutableSet()
        result.addAll(cur)
    }
    return result.size
}

```

**5. Maximum XOR of Two Numbers in an Array:**

**Problem:** Given an integer array nums, return the maximum result of nums[i] XOR nums[j], where 0 ≤ i ≤ j < n.

**Example**

```kotlin
fun findMaximumXOR(nums: IntArray): Int {
    var maxXor = 0
    var mask = 0
    for (i in 31 downTo 0) {
        mask = mask or (1 shl i)
        val set = mutableSetOf<Int>()
        for (num in nums) {
            set.add(num and mask)
        }
        val candidateXor = maxXor or (1 shl i)
        for (prefix in set) {
            if (set.contains(prefix xor candidateXor)) {
                maxXor = candidateXor
                break
            }
        }
    }
    return maxXor
}

```

**6. Reverse Bits:**

**Problem:** Reverse bits of a given 32 bits unsigned integer.

**Example**

```kotlin
fun reverseBits(n: Int): Int {
    var result = 0
    var num = n
    for (i in 0 until 32) {
        result = result shl 1
        result = result or (num and 1)
        num = num ushr 1
    }
    return result
}

```

**7. Hamming Distance:**

**Problem:** The Hamming distance between two integers is the number of positions at which the corresponding bits are different. Given two integers x and y, calculate the Hamming distance.

**Example**

```kotlin
fun hammingDistance(x: Int, y: Int): Int {
    var xor = x xor y
    var count = 0
    while (xor != 0) {
        count++
        xor = xor and (xor - 1)
    }
    return count
}

```

**8. Number of 1 Bits:**

**Problem:** Write a function that takes an unsigned integer and returns the number of '1' bits it has (also known as the Hamming weight).

**Example**

```kotlin
fun hammingWeight(n: Int): Int {
    var count = 0
    var num = n
    while (num != 0) {
        count += num and 1
        num = num ushr 1
    }
    return count
}

```

**9. Single Number II:**

**Problem:** Given an integer array nums where every element appears three times except for one, which appears exactly once. Find the single element and return it.

**Example**

```kotlin
fun singleNumber(nums: IntArray): Int {
    var ones = 0
    var twos = 0
    for (num in nums) {
        ones = ones xor num and twos.inv()
        twos = twos xor num and ones.inv()
    }
    return ones
}

```

**10. Minimum XOR Sum of Two Arrays:**

**Problem:** You are given two integer arrays nums1 and nums2 of length n. You want to create n pairs of numbers, where the ith pair is (nums1[i], nums2[j]) and 0 <= i, j < n. The score of the ith pair is nums1[i] xor nums2[j]. Return the minimum score of all pairs.

**Example**

```kotlin
fun minimumXORSum(nums1: IntArray, nums2: IntArray): Int {
    val n = nums1.size
    val dp = IntArray(1 shl n) { Int.MAX_VALUE }
    dp[0] = 0
    for (mask in dp.indices) {
        val cnt = Integer.bitCount(mask)
        for (i in 0 until n) {
            if (mask and (1 shl i) == 0) {
                dp[mask or (1 shl i)] = minOf(dp[mask or (1 shl i)], dp[mask] + (nums1[cnt] xor nums2[i]))
            }
        }
    }
    return dp.last()
}

```

**11. Maximum Product of Word Lengths:**

**Problem:** Given a string array words, find the maximum value of length(word[i]) * length(word[j]) where the two words do not share common letters. You may assume that each word will contain only lowercase letters. If no such two words exist, return 0.

**Example**

```kotlin
fun maxProduct(words: Array<String>): Int {
    val n = words.size
    val masks = IntArray(n)
    for (i in words.indices) {
        var mask = 0
        for (ch in words[i]) {
            mask = mask or (1 shl (ch - 'a'))
        }
        masks[i] = mask
    }
    var maxProd = 0
    for (i in words.indices) {
        for (j in i + 1 until n) {
            if (masks[i] and masks[j] == 0) {
                maxProd = maxOf(maxProd, words[i].length * words[j].length)
            }
        }
    }
    return maxProd
}

```

**12. Total Hamming Distance:**

**Problem:** The Hamming distance between two integers is the number of positions at which the corresponding bits are different. Given an integer array nums, return the sum of Hamming distances between all pairs of the integers in nums.

**Example**

```kotlin
fun totalHammingDistance(nums: IntArray): Int {
    var total = 0
    val n = nums.size
    for (i in 0 until 32) {
        var bitCount = 0
        for (num in nums) {
            bitCount += num ushr i and 1
        }
        total += bitCount * (n - bitCount)
    }
    return total
}
```