**1. Memoization:**

**Problem:** Compute the nth Fibonacci number using memoization.

**Example**

```kotlin
fun fib(n: Int, memo: IntArray = IntArray(n + 1)): Int {
    if (n <= 1) return n
    if (memo[n] == 0) {
        memo[n] = fib(n - 1, memo) + fib(n - 2, memo)
    }
    return memo[n]
}
```

**2. Tabulation:**

**Problem:** Compute the nth Fibonacci number using tabulation.

**Example**

```kotlin
fun fib(n: Int): Int {
    if (n <= 1) return n
    val dp = IntArray(n + 1)
    dp[1] = 1
    for (i in 2..n) {
        dp[i] = dp[i - 1] + dp[i - 2]
    }
    return dp[n]
}

```
**3. Knapsack Problem:**

**Problem**: Given weights and values of n items, put these items in a knapsack of capacity W to get the maximum total value in the knapsack.

**Example**

```kotlin
fun knapsack(weights: IntArray, values: IntArray, capacity: Int): Int {
    val n = weights.size
    val dp = Array(n + 1) { IntArray(capacity + 1) }

    for (i in 0..n) {
        for (w in 0..capacity) {
            if (i == 0 || w == 0) {
                dp[i][w] = 0
            } else if (weights[i - 1] <= w) {
                dp[i][w] = maxOf(values[i - 1] + dp[i - 1][w - weights[i - 1]], dp[i - 1][w])
            } else {
                dp[i][w] = dp[i - 1][w]
            }
        }
    }
    return dp[n][capacity]
}

fun main() {
    val weights = intArrayOf(10, 20, 30)
    val values = intArrayOf(60, 100, 120)
    val capacity = 50
    val maxValue = knapsack(weights, values, capacity)
    println("Maximum value that can be put in knapsack: $maxValue")
}
```

**4. Longest Common Subsequence (LCS):**

**Problem:** Given two strings s1 and s2, find the length of their longest common subsequence.

**Example**

```kotlin
fun longestCommonSubsequence(s1: String, s2: String): Int {
    val m = s1.length
    val n = s2.length
    val dp = Array(m + 1) { IntArray(n + 1) }
    for (i in 0..m) {
        for (j in 0..n) {
            if (i == 0 || j == 0) {
                dp[i][j] = 0
            } else if (s1[i - 1] == s2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1] + 1
            } else {
                dp[i][j] = maxOf(dp[i - 1][j], dp[i][j - 1])
            }
        }
    }
    return dp[m][n]
}

```

**5. Coin Change Problem:**

**Problem:** Given an array of coin denominations and a target amount, determine the minimum number of coins required to make up that amount. You can assume an infinite supply of each coin denomination.

**Example**

```kotlin
fun coinChange(coins: IntArray, amount: Int): Int {
    val dp = IntArray(amount + 1) { amount + 1 }
    dp[0] = 0
    for (i in 1..amount) {
        for (coin in coins) {
            if (coin <= i) {
                dp[i] = minOf(dp[i], 1 + dp[i - coin])
            }
        }
    }
    return if (dp[amount] > amount) -1 else dp[amount]
}

```

**6. Longest Increasing Subsequence (LIS):**

**Problem: ** Given an unsorted array of integers, find the length of the longest increasing subsequence.

**Example**

```kotlin
fun lengthOfLIS(nums: IntArray): Int {
    val dp = IntArray(nums.size) { 1 }
    for (i in nums.indices) {
        for (j in 0 until i) {
            if (nums[i] > nums[j]) {
                dp[i] = maxOf(dp[i], dp[j] + 1)
            }
        }
    }
    return dp.maxOrNull() ?: 0
}

```

**7. Maximum Subarray Sum:**

**Problem:** Given an integer array nums, find the contiguous subarray (containing at least one number) that has the largest sum and return its sum.

**Example**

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

**8. Longest Palindromic Subsequence (LPS):**

**Problem:** Given a string s, find the length of the longest palindromic subsequence in s.

**Example**

```kotlin
fun longestPalindromeSubseq(s: String): Int {
    val n = s.length
    val dp = Array(n) { IntArray(n) }
    for (i in 0 until n) {
        dp[i][i] = 1
    }
    for (len in 2..n) {
        for (i in 0 until n - len + 1) {
            val j = i + len - 1
            if (s[i] == s[j]) {
                dp[i][j] = 2 + dp[i + 1][j - 1]
            } else {
                dp[i][j] = maxOf(dp[i + 1][j], dp[i][j - 1])
            }
        }
    }
    return dp[0][n - 1]
}

```

**9. Unique Paths in a Grid:**

**Problem:** Given a grid of size m x n, find the number of unique paths from the top-left corner to the bottom-right corner. You can only move down or right at any point in time.

**Example**

```kotlin
fun uniquePaths(m: Int, n: Int): Int {
    val dp = Array(m) { IntArray(n) }
    for (i in 0 until m) {
        dp[i][0] = 1
    }
    for (j in 0 until n) {
        dp[0][j] = 1
    }
    for (i in 1 until m) {
        for (j in 1 until n) {
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1]
        }
    }
    return dp[m - 1][n - 1]
}

```

**10. Minimum Path Sum in a Grid:**

**Problem:** Given a grid filled with non-negative numbers, find a path from the top-left corner to the bottom-right corner that minimizes the sum of all numbers along its path.

**Example**

```kotlin
fun minPathSum(grid: Array<IntArray>): Int {
    val m = grid.size
    val n = grid[0].size
    val dp = Array(m) { IntArray(n) }
    dp[0][0] = grid[0][0]
    for (i in 1 until m) {
        dp[i][0] = dp[i - 1][0] + grid[i][0]
    }
    for (j in 1 until n) {
        dp[0][j] = dp[0][j - 1] + grid[0][j]
    }
    for (i in 1 until m) {
        for (j in 1 until n) {
            dp[i][j] = grid[i][j] + minOf(dp[i - 1][j], dp[i][j - 1])
        }
    }
    return dp[m - 1][n - 1]
}

```

**11. Edit Distance:**

**Problem:** Given two strings s and t, find the minimum number of operations required to convert s into t. Operations include insertion, deletion, or substitution of a character.

**Example**

```kotlin
fun minDistance(word1: String, word2: String): Int {
    val m = word1.length
    val n = word2.length
    val dp = Array(m + 1) { IntArray(n + 1) }
    for (i in 0..m) {
        for (j in 0..n) {
            if (i == 0) {
                dp[i][j] = j
            } else if (j == 0) {
                dp[i][j] = i
            } else if (word1[i - 1] == word2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1]
            } else {
                dp[i][j] = 1 + minOf(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1])
            }
        }
    }
    return dp[m][n]
}

```

**12. Maximum Subarray Product:**

**Problem:** Given an integer array nums, find the contiguous subarray within it that has the largest product of its elements.

**Example**

```kotlin
fun maxProduct(nums: IntArray): Int {
    var maxSoFar = nums[0]
    var minSoFar = nums[0]
    var result = nums[0]
    for (i in 1 until nums.size) {
        val temp = maxSoFar
        maxSoFar = maxOf(nums[i], maxOf(nums[i] * maxSoFar, nums[i] * minSoFar))
        minSoFar = minOf(nums[i], minOf(nums[i] * temp, nums[i] * minSoFar))
        result = maxOf(result, maxSoFar)
    }
    return result
}

```

**13. Maximum Length of Pair Chain:**

**Problem:** You are given pairs of numbers. In each pair, the first number is always smaller than the second number. A pair (c, d) can follow another pair (a, b) if b < c. Chain of pairs can be formed in this fashion. Find the length of the longest chain which can be formed from a given set of pairs.

**Example**

```kotlin
fun findLongestChain(pairs: Array<IntArray>): Int {
    pairs.sortBy { it[1] }
    var currentEnd = Int.MIN_VALUE
    var maxLength = 0
    for (pair in pairs) {
        if (pair[0] > currentEnd) {
            currentEnd = pair[1]
            maxLength++
        }
    }
    return maxLength
}

```

**14. Longest Increasing Subsequence (LIS) with Binary Search:**

**Problem:** Given an unsorted array of integers, find the length of the longest increasing subsequence using binary search.

**Example**

```kotlin
fun lengthOfLIS(nums: IntArray): Int {
    val dp = IntArray(nums.size)
    var len = 0
    for (num in nums) {
        var i = 0
        var j = len
        while (i < j) {
            val mid = i + (j - i) / 2
            if (dp[mid] < num) {
                i = mid + 1
            } else {
                j = mid
            }
        }
        dp[i] = num
        if (i == len) {
            len++
        }
    }
    return len
}

```

**15. Maximum Profit by Buying and Selling Stocks with Cooldown:**

**Problem:** Given an array of stock prices on each day, find the maximum profit you can achieve with the following restrictions: You may complete as many transactions as you like, but you must abide by the following rules: You may not engage in multiple transactions simultaneously (i.e., you must sell the stock before you buy again). After you sell your stock, you cannot buy stock on the next day (i.e., cooldown for one day).

**Example**

```kotlin
fun maxProfit(prices: IntArray): Int {
    var sell = 0
    var prevSell = 0
    var buy = Int.MIN_VALUE
    var prevBuy = 0
    for (price in prices) {
        prevBuy = buy
        buy = maxOf(prevSell - price, prevBuy)
        prevSell = sell
        sell = maxOf(prevBuy + price, prevSell)
    }
    return sell
}

```

**16. Minimum Cost for Tickets:**

**Problem:** You have to travel from city A to city B on a day-by-day basis. You are given the costs of buying a 1-day pass, 7-day pass, and 30-day pass. Find the minimum cost to travel from city A to city B for the given days.

**Example**

```kotlin
fun mincostTickets(days: IntArray, costs: IntArray): Int {
    val dp = IntArray(366)
    var d = 0
    var lastDay = days[days.size - 1]
    for (day in 1..lastDay) {
        if (day == days[d]) {
            dp[day] = minOf(
                dp[day - 1] + costs[0],
                dp[maxOf(day - 7, 0)] + costs[1],
                dp[maxOf(day - 30, 0)] + costs[2]
            )
            d++
        } else {
            dp[day] = dp[day - 1]
        }
    }
    return dp[lastDay]
}

```