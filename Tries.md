**1. Implementing Trie (Prefix Tree):**

**Problem:** Implement a trie with insert, search, and startsWith methods.

**Example**

```kotlin
class TrieNode {
    val children = HashMap<Char, TrieNode>()
    var isEndOfWord = false
}

class Trie() {
    private val root = TrieNode()

    fun insert(word: String) {
        var node = root
        for (char in word) {
            node.children.getOrPut(char) { TrieNode() }
            node = node.children[char]!!
        }
        node.isEndOfWord = true
    }

    fun search(word: String): Boolean {
        var node = root
        for (char in word) {
            if (!node.children.containsKey(char)) return false
            node = node.children[char]!!
        }
        return node.isEndOfWord
    }

    fun startsWith(prefix: String): Boolean {
        var node = root
        for (char in prefix) {
            if (!node.children.containsKey(char)) return false
            node = node.children[char]!!
        }
        return true
    }
}

```

**2. Word Search II:**

**Problem:** Given an m x n board of characters and a list of strings words, return all words on the board.

**Example**

```kotlin
fun findWords(board: Array<CharArray>, words: Array<String>): List<String> {
    val result = mutableListOf<String>()
    val trie = buildTrie(words)
    for (i in board.indices) {
        for (j in board[i].indices) {
            backtrack(board, i, j, trie, result)
        }
    }
    return result
}

fun buildTrie(words: Array<String>): Trie {
    val trie = Trie()
    for (word in words) {
        trie.insert(word)
    }
    return trie
}

fun backtrack(board: Array<CharArray>, i: Int, j: Int, trie: Trie, result: MutableList<String>, path: String = "") {
    if (i < 0 || i >= board.size || j < 0 || j >= board[0].size || board[i][j] == '#') return
    val char = board[i][j]
    val node = trie.root.children[char]
    if (node != null) {
        val newPath = path + char
        if (node.isEndOfWord) {
            result.add(newPath)
            trie.remove(newPath) // Optional: remove found word to avoid duplicates
        }
        board[i][j] = '#'
        backtrack(board, i - 1, j, node, result, newPath)
        backtrack(board, i + 1, j, node, result, newPath)
        backtrack(board, i, j - 1, node, result, newPath)
        backtrack(board, i, j + 1, node, result, newPath)
        board[i][j] = char
    }
}

```

**3. Longest Word in Dictionary:**

**Problem:** Given a list of strings words representing an English dictionary, find the longest word in words that can be built one character at a time by other words in words. If there is more than one possible answer, return the longest word with the smallest lexicographical order. If there is no answer, return the empty string.

**Example**

```kotlin
fun longestWord(words: Array<String>): String {
    val trie = Trie()
    for (word in words) {
        trie.insert(word)
    }
    var result = ""
    for (word in words) {
        if (isBuildable(trie, word) && (word.length > result.length || (word.length == result.length && word < result))) {
            result = word
        }
    }
    return result
}

fun isBuildable(trie: Trie, word: String): Boolean {
    var node = trie.root
    for (char in word) {
        node = node.children[char] ?: return false
        if (!node.isEndOfWord) return false
    }
    return true
}

```

**4. Replace Words:**

**Problem:** Given a dictionary of root words rootDict and a sentence, replace all the words in the sentence with the shortest root word from rootDict. If a root word is a prefix of the current word in the sentence, it should be replaced with the root word. If there are multiple valid replacements, replace it with the root word that has the smallest lexicographical order. If there is no valid replacement, leave the word as it is.

**Example**

```kotlin
fun replaceWords(dict: List<String>, sentence: String): String {
    val trie = Trie()
    for (word in dict) {
        trie.insert(word)
    }
    return sentence.split(" ").map { replaceWord(trie, it) }.joinToString(" ")
}

fun replaceWord(trie: Trie, word: String): String {
    var node = trie.root
    val sb = StringBuilder()
    for (char in word) {
        node = node.children[char] ?: return word
        sb.append(char)
        if (node.isEndOfWord) return sb.toString()
    }
    return word
}

```

**5. Count Words That Can Be Formed by Characters:**

**Problem:** You are given an array of strings words and a string chars. A string is good if it can be formed by characters from chars (each character can only be used once). Return the sum of lengths of all good strings in words.

**Example**

```kotlin
fun countCharacters(words: Array<String>, chars: String): Int {
    val charCount = chars.groupingBy { it }.eachCount()
    var totalCount = 0
    for (word in words) {
        val wordCount = word.groupingBy { it }.eachCount()
        if (canFormWord(wordCount, charCount)) {
            totalCount += word.length
        }
    }
    return totalCount
}

fun canFormWord(wordCount: Map<Char, Int>, charCount: Map<Char, Int>): Boolean {
    for ((char, count) in wordCount) {
        if (char !in charCount || count > charCount[char]!!) {
            return false
        }
    }
    return true
}

```

**6. Longest Word in Dictionary Through Deleting:**

**Problem:** Given a string s and a string array dictionary, find the longest string in the dictionary that can be formed by deleting some characters of s. If there are more than one possible results, return the longest word with the smallest lexicographical order. If there is no possible result, return the empty string.

**Example**

```kotlin
fun findLongestWord(s: String, dictionary: List<String>): String {
    var longestWord = ""
    for (word in dictionary) {
        if (isSubsequence(word, s)) {
            if (word.length > longestWord.length || (word.length == longestWord.length && word < longestWord)) {
                longestWord = word
            }
        }
    }
    return longestWord
}

fun isSubsequence(word: String, s: String): Boolean {
    var i = 0
    var j = 0
    while (i < word.length && j < s.length) {
        if (word[i] == s[j]) {
            i++
        }
        j++
    }
    return i == word.length
}

```