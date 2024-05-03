**1. Permutations:**

**Problem:** Generate all possible permutations of a given array of distinct integers.

**Example**

```kotlin
fun permute(nums: IntArray): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    backtrack(nums.toList(), mutableListOf(), result)
    return result
}

fun backtrack(nums: List<Int>, tempList: MutableList<Int>, result: MutableList<List<Int>>) {
    if (tempList.size == nums.size) {
        result.add(tempList.toList())
    } else {
        for (num in nums) {
            if (tempList.contains(num)) continue
            tempList.add(num)
            backtrack(nums, tempList, result)
            tempList.removeAt(tempList.size - 1)
        }
    }
}

```

**2. Combination Sum:**

**Problem:** Given a set of candidate numbers (candidates) and a target number (target), find all unique combinations in candidates where the candidate numbers sum to target.

**Example**

```kotlin
fun combinationSum(candidates: IntArray, target: Int): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    backtrack(candidates.sorted(), target, 0, mutableListOf(), result)
    return result
}

fun backtrack(candidates: List<Int>, target: Int, start: Int, tempList: MutableList<Int>, result: MutableList<List<Int>>) {
    if (target < 0) return
    if (target == 0) {
        result.add(tempList.toList())
    } else {
        for (i in start until candidates.size) {
            tempList.add(candidates[i])
            backtrack(candidates, target - candidates[i], i, tempList, result)
            tempList.removeAt(tempList.size - 1)
        }
    }
}

```

**3. N-Queens Problem:**

**Problem:** Place n queens on an n x n chessboard such that no two queens attack each other.

**Example**

```kotlin
fun solveNQueens(n: Int): List<List<String>> {
    val result = mutableListOf<List<String>>()
    val board = Array(n) { CharArray(n) { '.' } }
    backtrack(board, 0, result)
    return result
}

fun backtrack(board: Array<CharArray>, row: Int, result: MutableList<List<String>>) {
    if (row == board.size) {
        result.add(board.map { it.joinToString("") })
        return
    }
    for (col in board[row].indices) {
        if (isValid(board, row, col)) {
            board[row][col] = 'Q'
            backtrack(board, row + 1, result)
            board[row][col] = '.'
        }
    }
}

fun isValid(board: Array<CharArray>, row: Int, col: Int): Boolean {
    for (i in 0 until row) {
        if (board[i][col] == 'Q') return false
        val diag1 = col - (row - i)
        val diag2 = col + (row - i)
        if (diag1 >= 0 && board[i][diag1] == 'Q') return false
        if (diag2 < board.size && board[i][diag2] == 'Q') return false
    }
    return true
}

```

**4. Word Search:**

**Problem:** Given a 2D board and a word, find if the word exists in the grid. The word can be constructed from letters of sequentially adjacent cells, where "adjacent" cells are horizontally or vertically neighboring. The same letter cell may not be used more than once.

**Example**

```kotlin
fun exist(board: Array<CharArray>, word: String): Boolean {
    val m = board.size
    val n = board[0].size
    for (i in 0 until m) {
        for (j in 0 until n) {
            if (searchWord(board, word, i, j, 0)) {
                return true
            }
        }
    }
    return false
}

fun searchWord(board: Array<CharArray>, word: String, i: Int, j: Int, index: Int): Boolean {
    if (index == word.length) return true
    if (i < 0 || i >= board.size || j < 0 || j >= board[0].size || board[i][j] != word[index]) return false
    val temp = board[i][j]
    board[i][j] = '#'
    val found = (searchWord(board, word, i + 1, j, index + 1) ||
                 searchWord(board, word, i - 1, j, index + 1) ||
                 searchWord(board, word, i, j + 1, index + 1) ||
                 searchWord(board, word, i, j - 1, index + 1))
    board[i][j] = temp
    return found
}

```

**5. Sudoku Solver:**

**Problem:** Write a program to solve a Sudoku puzzle by filling the empty cells. Empty cells are indicated by the character '.'. You may assume that there will be only one unique solution.

**Example**

```kotlin
fun solveSudoku(board: Array<CharArray>) {
    solve(board)
}

fun solve(board: Array<CharArray>): Boolean {
    for (i in board.indices) {
        for (j in board[i].indices) {
            if (board[i][j] == '.') {
                for (num in '1'..'9') {
                    if (isValid(board, i, j, num)) {
                        board[i][j] = num
                        if (solve(board)) {
                            return true
                        } else {
                            board[i][j] = '.'
                        }
                    }
                }
                return false
            }
        }
    }
    return true
}

fun isValid(board: Array<CharArray>, row: Int, col: Int, num: Char): Boolean {
    val boxRowStart = (row / 3) * 3
    val boxColStart = (col / 3) * 3
    for (i in 0 until 9) {
        if (board[row][i] == num || board[i][col] == num ||
            board[boxRowStart + i / 3][boxColStart + i % 3] == num) {
            return false
        }
    }
    return true
}

```

**6. Letter Combinations of a Phone Number:**

**Problem:** Given a string containing digits from 2-9 inclusive, return all possible letter combinations that the number could represent. Return the answer in any order.

**Example**

```kotlin
fun letterCombinations(digits: String): List<String> {
    if (digits.isEmpty()) return emptyList()
    val phoneMap = mapOf(
        '2' to listOf("a", "b", "c"),
        '3' to listOf("d", "e", "f"),
        '4' to listOf("g", "h", "i"),
        '5' to listOf("j", "k", "l"),
        '6' to listOf("m", "n", "o"),
        '7' to listOf("p", "q", "r", "s"),
        '8' to listOf("t", "u", "v"),
        '9' to listOf("w", "x", "y", "z")
    )
    val result = mutableListOf<String>()
    backtrack("", digits, 0, phoneMap, result)
    return result
}

fun backtrack(combination: String, digits: String, index: Int, phoneMap: Map<Char, List<String>>, result: MutableList<String>) {
    if (index == digits.length) {
        result.add(combination)
    } else {
        val digit = digits[index]
        val letters = phoneMap[digit] ?: emptyList()
        for (letter in letters) {
            backtrack(combination + letter, digits, index + 1, phoneMap, result)
        }
    }
}

```

**7. Generate Parentheses:**

**Problem:** Given n pairs of parentheses, write a function to generate all combinations of well-formed parentheses.

**Example**

```kotlin
fun generateParenthesis(n: Int): List<String> {
    val result = mutableListOf<String>()
    backtrack("", 0, 0, n, result)
    return result
}

fun backtrack(combination: String, open: Int, close: Int, max: Int, result: MutableList<String>) {
    if (combination.length == max * 2) {
        result.add(combination)
    } else {
        if (open < max) {
            backtrack(combination + "(", open + 1, close, max, result)
        }
        if (close < open) {
            backtrack(combination + ")", open, close + 1, max, result)
        }
    }
}

```

**8. Combination Sum II:**

**Problem:** Given a collection of candidate numbers (candidates) and a target number (target), find all unique combinations in candidates where the candidate numbers sum to target. Each number in candidates may only be used once.

**Example**

```kotlin
fun combinationSum2(candidates: IntArray, target: Int): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    candidates.sort()
    backtrack(candidates, target, 0, mutableListOf(), result)
    return result
}

fun backtrack(candidates: IntArray, target: Int, start: Int, tempList: MutableList<Int>, result: MutableList<List<Int>>) {
    if (target == 0) {
        result.add(tempList.toList())
        return
    }
    for (i in start until candidates.size) {
        if (i > start && candidates[i] == candidates[i - 1]) continue // Skip duplicates
        if (candidates[i] > target) break
        tempList.add(candidates[i])
        backtrack(candidates, target - candidates[i], i + 1, tempList, result)
        tempList.removeAt(tempList.size - 1)
    }
}

```

**9. Word Break II:**

**Problem:** Given a non-empty string s and a dictionary wordDict containing a list of non-empty words, add spaces in s to construct a sentence where each word is a valid dictionary word. Return all such possible sentences.

**Example**

```kotlin
fun wordBreak(s: String, wordDict: List<String>): List<String> {
    val result = mutableListOf<String>()
    val wordSet = wordDict.toSet()
    backtrack(s, wordSet, 0, "", result)
    return result
}

fun backtrack(s: String, wordSet: Set<String>, start: Int, path: String, result: MutableList<String>) {
    if (start == s.length) {
        result.add(path.trim())
        return
    }
    for (end in start + 1..s.length) {
        val word = s.substring(start, end)
        if (word in wordSet) {
            backtrack(s, wordSet, end, "$path $word", result)
        }
    }
}

```