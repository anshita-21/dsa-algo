# Trie

> 🎯 **A prefix tree** built for dictionary work. Search, insert and delete take O(word length). The cost of prefix search and sorted listing also grows with the size of the output.

> ### 🎯 Interview Relevance Guide — Theory Sections
>
> #### 🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**1. Introduction to Trie Data Structure**](#1-introduction-to-trie-data-structure) | Core idea — what a Trie is and when to use it |  
> | [**3. Trie Representation and Node Structure**](#3-trie-representation-and-node-structure) | TrieNode design is asked in every Trie coding problem |  
> | [**4. Insert Operation**](#4-insert-operation) | Basic operation — you will code this in every Trie problem |  
> | [**5. Search Operation**](#5-search-operation) | Basic operation — builds on insert, always tested |  
> | [**6. Delete Operation**](#6-delete-operation) | Recursive backtracking pattern, often tested |
>
> #### ⭐ Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**2. Trie Operations Comparison (Trie vs Hashing)**](#2-trie-operations-comparison-trie-vs-hashing) | Helps you explain why you picked a Trie, in system design and interviews |  
> | [**7. Application - Count Distinct Rows in Binary Matrix**](#7-application---count-distinct-rows-in-binary-matrix) | Shows a Trie used for a problem that is not about strings |
>
> 💡 **~85% of the theory is interview-relevant.** Focus on sections 1 and 3-6 for the core operations. Spend most of your time on the **problem sections** that follow.

---

> ### 🗂️ Cross-Cutting Trie Interview Tips
>
> | Tip | When to Apply |  
> |:---|:---|  
> | **Sort words before inserting** | Autocomplete / Search Suggestions — if you insert in sorted order, the first 3 suggestions at each prefix node are the lexicographically smallest |  
> | **Prefix pointer + size-3 heap** | Autocomplete ranked by count (LC 642). Keep a pointer to the prefix node between key presses. Collect the end nodes under it into a min-heap of size 3 |  
> | **Use reversed Trie** | Suffix/stream matching (LC 1032), Palindrome Pairs (LC 336) — insert words reversed, so a suffix walk becomes a simple prefix walk |  
> | **Binary Trie (2 children)** | Bit manipulation / XOR problems (LC 421) — one child per bit (0 or 1), walk from MSB → LSB and greedily choose the opposite bit |  
> | **Two counters per node** | Count words and prefixes (LC 1804) — keep `prefixCount` (words passing through) and `endCount` (words ending here) instead of a boolean `isEnd` |  
> | **Sort queries offline** | Queries with a limit (LC 1707) — sort the queries by the limit, and insert items into the Trie only as the limit grows |  
> | **Store word at end node** | Word Search II (LC 212), Longest Word in Dictionary (LC 720) — store the full string so you do not rebuild the path during backtrack |  
> | **Combine Trie + DP** | Word Break (LC 139) — Trie drives DP transitions: for each `dp[i] = true`, walk Trie from `s[i]` to find all reachable `dp[j]` |  
> | **Prune after collecting word** | Word Search II — set `node.word = null` to skip duplicates; remove empty leaf nodes to cut useless DFS branches |  
> | **Wildcard = DFS over children** | Design Add and Search Words (LC 211) — a `'.'` character tries all 26 children; return early as soon as any branch returns `true` |

---

📑 **Table of Contents**

#### 📚 Theory
- [1. Introduction to Trie Data Structure 🔥🔥](#1-introduction-to-trie-data-structure)
- [2. Trie Operations Comparison (Trie vs Hashing) ⚡](#2-trie-operations-comparison-trie-vs-hashing)
- [3. Trie Representation and Node Structure 🔥🔥](#3-trie-representation-and-node-structure)
- [4. Insert Operation 🔥🔥](#4-insert-operation)
- [5. Search Operation 🔥🔥](#5-search-operation)
- [6. Delete Operation 🔥🔥](#6-delete-operation)
- [7. Application - Count Distinct Rows in Binary Matrix ⚡](#7-application---count-distinct-rows-in-binary-matrix)

#### 🟢 Basic Trie Operations
- [8. Implement Trie (Prefix Tree) 🔥🔥](#8-implement-trie-prefix-tree)
- [9. Implement Trie II (Count Words and Prefixes) 🔥](#9-implement-trie-ii-count-words-and-prefixes)
- [10. Longest Common Prefix 🔥](#10-longest-common-prefix)
- [11. Count Distinct Substrings 🔥](#11-count-distinct-substrings)

#### 🔵 Word Search and Dictionary
- [12. Design Add and Search Words Data Structure 🔥🔥](#12-design-add-and-search-words-data-structure)
- [13. Replace Words ⚡](#13-replace-words)
- [14. Map Sum Pairs ⚡](#14-map-sum-pairs)

#### 🟡 Prefix-Based Problems
- [15. Longest Word in Dictionary ⚡](#15-longest-word-in-dictionary)
- [16. Search Suggestions System (Autocomplete) 🔥🔥](#16-search-suggestions-system-autocomplete)
- [17. Design Search Autocomplete System 🔥](#17-design-search-autocomplete-system)
- [18. Maximum XOR of Two Numbers in an Array 🔥](#18-maximum-xor-of-two-numbers-in-an-array)
- [19. Maximum XOR With an Element From Array 🔥](#19-maximum-xor-with-an-element-from-array)
- [20. Word Break 🔥🔥](#20-word-break)
- [21. Shortest Unique Prefix for Every Word ⚡](#21-shortest-unique-prefix-for-every-word)

#### 🔴 Advanced Trie Applications
- [22. Word Search II 🔥🔥](#22-word-search-ii)

#### 💤 Low Priority — Read Last
- [23. Palindrome Pairs 💤](#23-palindrome-pairs)
- [24. Stream of Characters 💤](#24-stream-of-characters)

#### 📚 Reference

---

<a id="1-introduction-to-trie-data-structure"></a>
## 1. Introduction to Trie Data Structure 🔥🔥

A **Trie** (also called a prefix tree or digital tree) is a tree-based data structure. It is a good fit for building **dictionaries**. A dictionary holds a set of words (strings). It supports these operations efficiently:

| # | Operation | Description |
|:---:|:---|:---|
| 1 | **Search** | Check whether a given word exists in the dictionary |
| 2 | **Insert** | Add a new word to the dictionary |
| 3 | **Delete** | Remove a word from the dictionary |
| 4 | **Prefix Search** | Find all words that begin with a given prefix |
| 5 | **Lexicographic Ordering** | Print all words in sorted (dictionary) order |

<img src="img/trie_intro_bear_bell_bid.png" alt="Trie for bear, bell, bid, buy, sell, stop — words with the same start share one path" width="700">

*Words that start the same way (be-, s-) share one path from the root.*

### Prefix Search Example

Given dictionary: `["and", "ant", "dad", "do"]`

| Prefix | Matching Words |
|:---:|:---|
| `"an"` | `and`, `ant` |
| `"d"` | `dad`, `do` |
| `"da"` | `dad` |

<img src="img/trie_prefix_search_da.png" alt="Prefix search 'da' — walk d → a, the prefix exists, so return true" width="500">

*The prefix "da" exists, so the answer is true.*

> 🔑 **Key Point:** Prefix search returns all words that **begin** with the given prefix. This is one of the strongest features of a Trie. Hashing cannot do it efficiently.

### Lexicographic Ordering Example

For the dictionary `["and", "ant", "dad", "do"]`, printing in lexicographic order produces:

```
and -> ant -> dad -> do
```

A Trie keeps keys in sorted order because of how it is built. So listing them in dictionary order is fast.

### Dictionary Operations Walkthrough

Start from an **empty dictionary** and run these operations:

| # | Operation | Result | Explanation |
|:---:|:---|:---:|:---|
| 1 | `insert("and")` | -- | Dictionary: {and} |
| 2 | `insert("ant")` | -- | Dictionary: {and, ant} |
| 3 | `insert("dad")` | -- | Dictionary: {and, ant, dad} |
| 4 | `insert("do")` | -- | Dictionary: {and, ant, dad, do} |
| 5 | `search("dad")` | **Yes** | `"dad"` exists as a complete word |
| 6 | `search("ad")` | **No** | `"ad"` is a substring of `"dad"`, not a whole word in the dictionary |
| 7 | `delete("and")` | -- | Dictionary: {ant, dad, do} |
| 8 | `search("and")` | **No** | `"and"` was deleted |
| 9 | `print()` (sorted) | ant, dad, do | Three words remain, printed in lexicographic order |

> 📝 **Note:** Search always looks for the **exact complete word**. Searching for a substring or prefix of an existing word returns `false`, unless that string was also inserted as a word.

### Applications of Trie

- **Autocomplete / Typeahead** -- suggest words as the user types a prefix
- **Spell checkers** -- quickly check if a word exists in the language dictionary
- **IP routing** (longest prefix matching)
- **Phone directory** -- prefix-based contact search
- **Word games** (Scrabble, Boggle) -- check words and find possible words

### Trie Operations Overview

**① Exact-word operations — all cost O(word length), no matter how many words are stored:**

```mermaid
flowchart TD
    A["Trie Data Structure"] --> B["Search"]
    A --> C["Insert"]
    A --> D["Delete"]

    B --> B1["Check if exact word exists<br/>O(word length)"]
    C --> C1["Add word to dictionary<br/>θ(word length)"]
    D --> D1["Remove word from dictionary<br/>O(word length)"]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff

    class A purple
    class B,C,D cyan
    class B1,C1,D1 green
```

**② Traversal operations. A hash map cannot do these at all. Their cost also depends on the output size:**

```mermaid
flowchart TD
    A["Trie Data Structure"] --> E["Prefix Search"]
    A --> F["Lexicographic Ordering"]

    E --> E1["Find all words with given prefix<br/>O(prefix + output)"]
    F --> F1["Print all words in sorted order<br/>O(total characters)"]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff

    class A purple
    class E,F cyan
    class E1,F1 green
```

> ① is what a `HashSet<String>` also gives you. ② is the reason a Trie exists. The structure gives you prefix walks and sorted output at no extra cost.

---

<a id="2-trie-operations-comparison-trie-vs-hashing"></a>
## 2. Trie Operations Comparison (Trie vs Hashing) ⚡

Both Trie and Hashing give fast dictionary operations. But they differ a lot in what they can do and what they guarantee.

### Comprehensive Comparison Table

Let `n` = length of the word/key, `m` = length of the prefix, `output` = number of characters in the output.

| Operation | Trie | Hashing |
|:---|:---:|:---:|
| **Search** | **O(n)** worst case | O(n) average |
| **Insert** | **θ(n)** worst case | O(n) average |
| **Delete** | **O(n)** worst case | O(n) average |
| **Prefix Search** | **O(m + output)** | Not supported |
| **Lexicographic Ordering** | **O(output)** | Not supported |

> 🔑 **Key Point:** Hashing needs O(n) time just to **compute the hash function** for a string of length `n`. It must read every character. So the cost per operation is the same order as a Trie. But hashing gives **average-case** guarantees, and a Trie gives **worst-case** guarantees.

### Key Differences

| Aspect | Trie | Hashing |
|:---|:---|:---|
| **Time guarantee** | Worst case | Average case only |
| **Collisions** | No collisions possible | Collisions can make it slower than O(n) |
| **Prefix search** | Built in | Not supported -- you would need to scan all keys |
| **Sorted order** | Keys stay in sorted order | Keys are stored in unordered buckets |
| **Lexicographic print** | Efficient O(total characters) | You must pull out all keys and sort them |
| **Space usage** | Can be high (26 pointers per node) | Generally more space-efficient |

> 💡 **Tip:** If you only need search, insert, and delete, **hashing** is simpler and is enough. Choose a **Trie** when you also need prefix search, autocomplete, or lexicographic ordering.

### When to Use What

| Use Case | Recommended |
|:---|:---|
| Simple dictionary lookup (search/insert/delete only) | **Hashing** |
| Autocomplete or prefix-based suggestions | **Trie** |
| Print all words in sorted order | **Trie** |
| Finding all words starting with a prefix | **Trie** |
| Guaranteed worst-case time (no collision risk) | **Trie** |
| Memory-constrained environment | **Hashing** |

> ⚠️ **Warning:** Hashing does **not** keep keys in any order. Hash-based data structures do **not support** prefix search and lexicographic ordering efficiently.

---

<a id="3-trie-representation-and-node-structure"></a>
## 3. Trie Representation and Node Structure 🔥🔥

> 🔗 **Practice:** [LC 208 — Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/)

### TrieNode Internal Structure

Every node in a Trie contains two fields:

1. **`children`** -- an array of size 26 (for lowercase English letters `a` to `z`). Each index maps to one character
2. **`isEnd`** -- a boolean flag. It shows whether this node marks the **end of a complete word**

The character-to-index mapping uses ASCII arithmetic:

```
index = character - 'a'
```

| Character | ASCII Value | Index (`c - 'a'`) |
|:---:|:---:|:---:|
| `'a'` | 97 | 0 |
| `'b'` | 98 | 1 |
| `'c'` | 99 | 2 |
| ... | ... | ... |
| `'z'` | 122 | 25 |

<img src="img/trie_children_array_a_to_z.png" alt="One TrieNode holds an array of 26 slots, one for each letter a to z" width="700">

*Slot 0 is 'a', slot 25 is 'z'.*

> 🔑 **Key Point:** ASCII values for lowercase letters are **continuous** (97, 98, 99, ..., 122). If you subtract `'a'` from any lowercase character, you get the correct array index, from 0 to 25.

### Empty Trie Representation

An empty Trie is **not** `null` (unlike an empty binary tree). It is a **root node** with all 26 children set to `null` and `isEnd` set to `false`.

```
            [ROOT]
         isEnd = false
  ┌──┬──┬──┬──┬─ ... ─┬──┐
  a  b  c  d  e       y  z
  │  │  │  │  │       │  │
 null null null null null null null
```

<img src="img/trie_node_children_array.png" alt="Each node is an array of 26 pointers; root → a → n → d / t" width="600">

*Only the slots in use (green) point to a child node.*

> ⚠️ **Warning:** In a binary tree, an empty tree is `null` (no memory allocated for root). An empty Trie is different: it **always has a root node** allocated in memory. All 26 children of this root are `null` and `isEnd` is `false`.

### Handling Different Character Sets

| Character Set | Array Size / Structure | Use Case |
|:---|:---:|:---|
| Lowercase English (`a`-`z`) | `TrieNode[26]` | Most common in interviews |
| All ASCII characters | `TrieNode[256]` | General ASCII strings |
| Unicode characters | `HashMap<Character, TrieNode>` | Multilingual text, optimized space |

> 💡 **Tip:** Use a `HashMap` instead of a fixed-size array to save space. This helps when the character set is large but each node has only a few children. The cost is slightly slower lookup, because hashing adds extra work.

### Java TrieNode Class

```java
public class Test {
    static final int ALPHABET_SIZE = 26;

    static class TrieNode {
        TrieNode[] children = new TrieNode[ALPHABET_SIZE];
        boolean isEnd = false;
        // In Java, children[] elements default to null
        // and isEnd defaults to false, so no explicit
        // constructor is needed.
    }

    static TrieNode root = new TrieNode();

    public static void main(String[] args) {
        // Empty Trie created with root node
        System.out.println("Empty Trie created.");
        System.out.println("Root isEnd: " + root.isEnd);      // false
        System.out.println("Root children[0] (a): " + root.children[0]); // null
    }
}
```

**Time Complexity:** O(1) -- creating a single node with a fixed-size array
**Auxiliary Space:** O(ALPHABET_SIZE) per node -- 26 references for lowercase English

> 📝 **Note:** In Java, the default constructor sets `isEnd` to `false` and all `children` references to `null` on its own. So you do not need an explicit constructor. In C++, you must set the array elements yourself.

---

<a id="4-insert-operation"></a>
## 4. Insert Operation 🔥🔥

### Algorithm

Insert adds a word to the Trie one character at a time. It creates new nodes when they are needed.

1. Start at the **root** node and the **first character** of the input word
2. For each character in the word:
   - Compute the index: `index = character - 'a'`
   - Check if `children[index]` exists (is not `null`)
     - If **null**: create a new `TrieNode` and assign it to `children[index]`
     - If **not null**: just move to that child
   - Go to the next character
3. After processing the **last character**, mark `isEnd = true` on the current node

```mermaid
flowchart TD
    S["Start at root, i = 0"] --> A{"i < word.length?"}
    A -- Yes --> B["index = word.charAt(i) - 'a'"]
    B --> C{"cur.children[index] == null?"}
    C -- Yes --> D["Create new TrieNode<br/>cur.children[index] = new TrieNode()"]
    C -- No --> E["Move to cur.children[index]"]
    D --> E
    E --> F["i++"]
    F --> A
    A -- No --> G["Set isEnd = true"]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff

    class S purple
    class A,C orange
    class B,F cyan
    class D red
    class E cyan
    class G green
```

### Dry-Run: Inserting "AND", "ANT", "DAD", "DO"

#### Step 1: Insert "AND"

| Char | Index (`c - 'a'`) | Child Exists? | Action | `isEnd` |
|:---:|:---:|:---:|:---|:---:|
| `A` | 0 | No | Create new node, link to `root.children[0]` | false |
| `N` | 13 | No | Create new node, link to A-node's `children[13]` | false |
| `D` | 3 | No | Create new node, link to N-node's `children[3]` | **true** |

Trie after inserting "AND":

```
            [ROOT]
         isEnd = false
              |
              A
         isEnd = false
              |
              N
         isEnd = false
              |
              D
         isEnd = true  ← end of "AND"
```

#### Step 2: Insert "ANT"

| Char | Index (`c - 'a'`) | Child Exists? | Action | `isEnd` |
|:---:|:---:|:---:|:---|:---:|
| `A` | 0 | **Yes** | Move to existing A-node | false |
| `N` | 13 | **Yes** | Move to existing N-node | false |
| `T` | 19 | No | Create new node, link to N-node's `children[19]` | **true** |

Trie after inserting "ANT":

```
            [ROOT]
         isEnd = false
              |
              A
         isEnd = false
              |
              N
         isEnd = false
            /   \
           D     T
     isEnd=true  isEnd=true
     ← "AND"    ← "ANT"
```

<img src="img/trie_insert_and_ant.png" alt="Insert 'and', then 'ant' — the second word reuses the nodes a and n" width="600">

*"ANT" reuses A → N and adds only T.*

#### Step 3: Insert "DAD"

| Char | Index (`c - 'a'`) | Child Exists? | Action | `isEnd` |
|:---:|:---:|:---:|:---|:---:|
| `D` | 3 | No | Create new node, link to `root.children[3]` | false |
| `A` | 0 | No | Create new node, link to D-node's `children[0]` | false |
| `D` | 3 | No | Create new node, link to A-node's `children[3]` | **true** |

Trie after inserting "DAD":

```
              [ROOT]
           isEnd = false
            /        \
           A          D
      isEnd=false   isEnd=false
           |          |
           N          A
      isEnd=false   isEnd=false
          / \         |
         D   T        D
   isEnd=T isEnd=T  isEnd=true ← "DAD"
   "AND"   "ANT"
```

#### Step 4: Insert "DO"

| Char | Index (`c - 'a'`) | Child Exists? | Action | `isEnd` |
|:---:|:---:|:---:|:---|:---:|
| `D` | 3 | **Yes** | Move to existing D-node | false |
| `O` | 14 | No | Create new node, link to D-node's `children[14]` | **true** |

> 🔑 **Key Point:** When we insert "DO", the node `D` already exists from "DAD". Only the last character `O` needs a new node. The D-node now has two children: `A` (for "DAD") and `O` (for "DO").

Final Trie after all insertions:

```
                    [ROOT]
                 isEnd = false
                /             \
               A               D
          isEnd=false      isEnd=false
               |             /     \
               N            A       O
          isEnd=false  isEnd=false  isEnd=true ← "DO"
             /   \          |
            D     T         D
       isEnd=T  isEnd=T  isEnd=true ← "DAD"
       "AND"    "ANT"
```

<img src="img/trie_structure_and_ant_dad_do.png" alt="Full trie for and, ant, dad, do — blue nodes mark the end of a word" width="500">

*Blue nodes have isEnd = true.*

> 📝 **Note:** `isEnd = true` does **not** mean the node is a leaf. Suppose you also insert "AN". Then the N-node gets `isEnd = true` (it marks the end of "AN"). But it still has the children D and T. A node can be the end of one word and also a middle node of another word.

### Complete Java Implementation

```java
public class Test {
    static final int ALPHABET_SIZE = 26;

    static class TrieNode {
        TrieNode[] children = new TrieNode[ALPHABET_SIZE];
        boolean isEnd = false;
    }

    static TrieNode root = new TrieNode();

    static void insert(String key) {
        TrieNode curr = root;
        for (int i = 0; i < key.length(); i++) {
            int index = key.charAt(i) - 'a';
            if (curr.children[index] == null) {
                curr.children[index] = new TrieNode();
            }
            curr = curr.children[index];
        }
        curr.isEnd = true;
    }

    static boolean search(String key) {
        TrieNode curr = root;
        for (int i = 0; i < key.length(); i++) {
            int index = key.charAt(i) - 'a';
            if (curr.children[index] == null) {
                return false;
            }
            curr = curr.children[index];
        }
        return curr.isEnd;
    }

    public static void main(String[] args) {
        // Insert words
        insert("and");
        insert("ant");
        insert("dad");
        insert("do");

        // Search tests
        System.out.println(search("and"));  // true
        System.out.println(search("ant"));  // true
        System.out.println(search("dad"));  // true
        System.out.println(search("do"));   // true
        System.out.println(search("an"));   // false (prefix, not a word)
        System.out.println(search("da"));   // false (prefix, not a word)
        System.out.println(search("dog"));  // false (not in dictionary)
    }
}
```

**Time Complexity:**

| Operation | Time | Explanation |
|:---|:---:|:---|
| **Insert** | **θ(n)** | Must visit all `n` characters of the key. Each step does O(1) work |
| **Search** | **O(n)** | Can stop early if it finds a `null` child. Worst case visits all `n` characters |

**Auxiliary Space:** O(n * ALPHABET_SIZE) in the worst case for insert. Here `n` is the key length. Insert creates at most `n` new nodes, and each node has an array of size 26.

> 🔑 **Key Point:** Insert is **θ(n)** (theta) because it always processes every character of the key. Search is **O(n)** (big-O) because it may return `false` early. For example, if the very first character has no matching child, it returns in O(1).

### Search Operation Dry-Run Examples

Using the Trie built above with words: `["and", "ant", "dad", "do"]`

| Search Key | Traversal Path | Result | Reason |
|:---|:---|:---:|:---|
| `"dad"` | root → D → A → D (`isEnd=true`) | **true** | Reached end of word, `isEnd` is true |
| `"do"` | root → D → O (`isEnd=true`) | **true** | Reached end of word, `isEnd` is true |
| `"an"` | root → A → N (`isEnd=false`) | **false** | Walk is complete, but `isEnd` is false |
| `"cat"` | root → C (null!) | **false** | No child for `'c'` at root; returned early |

---

<a id="5-search-operation"></a>
## 5. Search Operation 🔥🔥

📖 Search in a Trie checks if a given key (word) exists in the dictionary. It walks the Trie one character at a time, starting from the root. At the end, it checks two conditions to decide the result.

**Algorithm:**
1. Start at the `root` node and the first character of the key
2. For each character in the key, compute the child index as `key[i] - 'a'`
3. If the corresponding child is `null`, the key does **not** exist → return `false`
4. Otherwise, move to that child node and go to the next character
5. After processing all characters, check the `isEnd` flag of the current node
6. If `isEnd` is `true` → return `true` (key found); if `false` → return `false` (key not found)

> 🔑 **Key Point:** `isEnd` does NOT mean the same thing as a leaf node. A node can have `isEnd = true` and still have children. For example, if you also insert "AN", the node for `N` gets `isEnd = true`. But it still has the children `D` and `T` for "AND" and "ANT".

<img src="img/trie_search_dad.png" alt="Search 'dad' — walk d → a → d, then check isWordEnd == true" width="550">

**Two Failure Cases:**

| Failure Case | When It Happens | Example |
|:---|:---|:---|
| **Null child found** | A character in the key has no matching child in the Trie | Searching "DOG" — no child for `G` after `O` |
| **`isEnd` is false** | All characters are found, but the last node is not marked as the end of a word | Searching "AN" — reaches `N` node but `isEnd` is `false` |

**ASCII Art — Trie with Search Paths:**

```
                 [root]
                /      \
               A        D
               |       / \
               N      A   O*
              / \     |
             D*  T*   D*

  * = isEnd is true

  Search "DAD":  root → D → A → D* → isEnd=true   ✅ FOUND
  Search "AND":  root → A → N → D* → isEnd=true   ✅ FOUND
  Search "AN":   root → A → N      → isEnd=false  ❌️ NOT FOUND
  Search "DOG":  root → D → O*     → child[G]=null ❌️ NOT FOUND
```

<img src="img/trie_search_failures.png" alt="Search failures — AN stops at a node with isEnd=false; DOG finds child[g]=null after O" width="800">

**🔍 Dry Run — Search for "DAD" (found):**

| Step | Character | Current Node | Child Exists? | Action |
|:---:|:---:|:---:|:---:|:---|
| 1 | `D` | root | Yes | Move to child `D` |
| 2 | `A` | D | Yes | Move to child `A` |
| 3 | `D` | A | Yes | Move to child `D` |
| — | end of key | D | — | Check `isEnd` → `true` → **return true** |

**🔍 Dry Run — Search for "AND" (found):**

| Step | Character | Current Node | Child Exists? | Action |
|:---:|:---:|:---:|:---:|:---|
| 1 | `A` | root | Yes | Move to child `A` |
| 2 | `N` | A | Yes | Move to child `N` |
| 3 | `D` | N | Yes | Move to child `D` |
| — | end of key | D | — | Check `isEnd` → `true` → **return true** |

**🔍 Dry Run — Search for "AN" (not found — `isEnd` false):**

| Step | Character | Current Node | Child Exists? | Action |
|:---:|:---:|:---:|:---:|:---|
| 1 | `A` | root | Yes | Move to child `A` |
| 2 | `N` | A | Yes | Move to child `N` |
| — | end of key | N | — | Check `isEnd` → `false` → **return false** |

**🔍 Dry Run — Search for "DOG" (not found — null child):**

| Step | Character | Current Node | Child Exists? | Action |
|:---:|:---:|:---:|:---:|:---|
| 1 | `D` | root | Yes | Move to child `D` |
| 2 | `O` | D | Yes | Move to child `O` |
| 3 | `G` | O | **No (null)** | **return false** |

> ⚠️ **Warning:** The search stops at once when it finds a null child. There is no need to process the remaining characters.

**Java Implementation:**

```java
public class Test {
    static final int ALPHABET_SIZE = 26;

    static class TrieNode {
        TrieNode[] children = new TrieNode[ALPHABET_SIZE];
        boolean isEnd = false;
    }

    static boolean search(TrieNode root, String key) {
        TrieNode curr = root;
        for (int i = 0; i < key.length(); i++) {
            int index = key.charAt(i) - 'a';
            if (curr.children[index] == null)
                return false;
            curr = curr.children[index];
        }
        return curr.isEnd;
    }

    public static void main(String[] args) {
        TrieNode root = new TrieNode();

        // Insert some keys first
        insert(root, "and");
        insert(root, "ant");
        insert(root, "dad");
        insert(root, "do");

        // Search operations
        System.out.println(search(root, "dad"));  // true
        System.out.println(search(root, "and"));  // true
        System.out.println(search(root, "an"));   // false (isEnd is false)
        System.out.println(search(root, "dog"));  // false (null child)
    }

    static void insert(TrieNode root, String key) {
        TrieNode curr = root;
        for (int i = 0; i < key.length(); i++) {
            int index = key.charAt(i) - 'a';
            if (curr.children[index] == null)
                curr.children[index] = new TrieNode();
            curr = curr.children[index];
        }
        curr.isEnd = true;
    }
}
```

**⚡ Time Complexity:** `O(n)` where `n` is the length of the key being searched  
**💾 Auxiliary Space:** `O(1)`. It uses no extra space, only one pointer that moves down the Trie

> 💡 **Tip:** The search and insert functions have almost the same structure. There are only two differences:
> 1. On a null child, search returns `false`. Insert creates a new node.
> 2. At the end, search returns `isEnd`. Insert sets `isEnd = true`.

| Operation | Time Complexity | When Less Than O(n)? |
|:---|:---:|:---|
| **Insert** | `Θ(n)` | Never — always processes all characters |
| **Search** | `O(n)` | Yes — returns early if it finds a null child |

---

<a id="6-delete-operation"></a>
## 6. Delete Operation 🔥🔥

📖 The delete operation removes a key from the Trie. Insert and search are simple loops. Delete needs a **recursive** approach. The reason: on the way back up (backtracking), the recursion may need to free some nodes, from bottom to top.

**Three Deletion Scenarios:**

All three use the Trie {AN, AND, ANT, DAD, DO, GEEK}. They run in this order.

| Scenario | Condition | Action | Example |
|:---|:---|:---|:---|
| **Complete node deletion** | Key has no common prefix with other keys | Delete all nodes of the key | Delete "GEEK" |
| **Flag-only modification** | Key is a prefix of another key | Only set `isEnd = false` | Delete "AN" (when "AND" exists) |
| **Partial node deletion** | Key has a common prefix with another key | Delete unshared nodes only | Delete "AND" (when "ANT" exists) |

**Scenario 1 — Complete Node Deletion (delete "GEEK"):**

```
  Before:                          After:
            [root]                         [root]
          /    |   \                       /    \
       A       D      G                  A       D
       |      / \     |                  |      / \
       N*    A   O*   E                  N*    A   O*
      / \    |        |                 / \    |
    D*   T*  D*       E               D*   T*  D*
                      |
                      K*

  G, E, E, K — all four nodes deleted
  Root's child[G] set to null
```

<img src="img/trie_delete_complete.png" alt="Delete 'geek' — it shares no prefix, so every node g, e, e, k is removed" width="550">

**Scenario 2 — Flag-Only Modification (delete "AN"):**

```
  Before:                          After:
      A                                A
      |                                |
      N* (isEnd=true)                  N  (isEnd=false)
     / \                              / \
    D*  T*                           D*  T*

  No nodes deleted — only isEnd changed from true to false
```

> 🔑 **Key Point:** Sometimes the key you delete is a prefix of another word. Then you cannot delete any node. Only the `isEnd` flag changes.

<img src="img/trie_delete_flag_only.png" alt="Delete 'an' — it is a prefix of and, ant, so only the end flag on n is cleared" width="550">

**Scenario 3 — Partial Node Deletion (delete "AND"):**

```
  Before:                     After:
      A                           A
      |                           |
      N                           N
     / \                           \
    D*   T*                         T*

  Only the D node is deleted
  N's child[D] set to null
  (N is not the end of a word any more — Scenario 2 removed "AN")
```

<img src="img/trie_delete_partial.png" alt="Delete 'and' — 'an' is shared with 'ant', so only node d is removed" width="550">

**Recursive Delete Algorithm:**

1. 🛑 **Base case:** If `root` is `null`, return `null` (key not present)
2. 📍 **Reached end of key** (`i == key.length()`):
   - Set `isEnd = false` on current node
   - If the node has no children (`isEmpty`) **and it is not the real root** (`i > 0`), delete it and return `null`
   - Otherwise return the node unchanged
3. 🔁 **Recurse:** Get the child for `key[i]`. Call delete on that child with `i + 1`
4. ⬆️ **Backtrack:** Assign the returned value to the child pointer
5. 🧹 **Cleanup:** Delete the current node and return `null` only if all three are true: `i > 0`, the node has no children, and `isEnd` is `false`. Otherwise return the current node

> ⚠️ **The `i > 0` guard keeps the real root alive.** The parameter is named `root`, but in each call it is the *current* node. Only the call with `i == 0` holds the real root. Without the guard, deleting the last word sets the root to `null`. The next `insert` then throws a `NullPointerException`. §3 says an empty Trie is a root with no children, never `null`.

**`isEmpty()` Helper Function:**

The `isEmpty()` function checks if a Trie node has any non-null children. It loops through all 26 child references.
- If all are `null`, it returns `true` (the node is empty).
- If any child exists, it returns `false`.

**① Base cases — the null check, and what happens after the whole key is read:**

```mermaid
flowchart TD
    A["deleteKey(root, key, i)"] --> B{"root == null?"}
    B -->|Yes| C["return null"]
    B -->|No| D{"i == key.length()?"}
    D -->|Yes| E["Set isEnd = false"]
    E --> F{"i > 0 AND<br/>isEmpty(root)?"}
    F -->|Yes| G["Delete node, return null"]
    F -->|No| H["return root"]

    classDef purple fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff

    class A purple
    class B,D,F orange
    class C,G red
    class H green
    class E cyan
```

**② Recursive descent + the check on the way back — this part removes nodes that are no longer needed:**

```mermaid
flowchart TD
    D{"i == key.length()?"} -->|No| I["index = key.charAt(i) - 'a'"]
    I --> J["root.children[index] =<br/>deleteKey(child, key, i+1)"]
    J --> K{"i > 0 AND isEmpty(root)<br/>AND !isEnd?"}
    K -->|Yes| L["Delete node, return null"]
    K -->|No| M["return root"]

    classDef green fill:#059669,stroke:#059669,color:#fff
    classDef red fill:#DC2626,stroke:#DC2626,color:#fff
    classDef orange fill:#D97706,stroke:#D97706,color:#fff
    classDef cyan fill:#0891B2,stroke:#0891B2,color:#fff

    class D,K orange
    class L red
    class M green
    class I,J cyan
```

> `D` is the same decision node in both halves. The hard part is ②'s guard. A node is removed only when two things are true:
> - It has no children left.
> - It is not the end of a shorter word.
>
> Example: in {"car", "cart"}, deleting `"cart"` must keep the R node, because `"car"` ends there.

**🔍 Dry Run — Delete "GEEK" (complete node deletion):**

Trie contains: AN, AND, ANT, DAD, DO, GEEK

| Call # | Node | `i` | `i == len`? | Action | Return Value |
|:---:|:---:|:---:|:---:|:---|:---:|
| 1 | root | 0 | No | Find child for `G`, recurse on G-node with `i=1` | root (has other children) |
| 2 | G-node | 1 | No | Find child for `E`, recurse on first E-node with `i=2` | `null` (empty + !isEnd) |
| 3 | first E-node | 2 | No | Find child for `E`, recurse on second E-node with `i=3` | `null` (empty + !isEnd) |
| 4 | second E-node | 3 | No | Find child for `K`, recurse on K-node with `i=4` | `null` (empty + !isEnd) |
| 5 | K-node (last) | 4 | **Yes** | Set `isEnd = false`, `isEmpty` → `true` | `null` (deleted) |

**Backtracking walkthrough:**

| Return To | Assigns `null` To | Then Checks `isEmpty` | `isEnd`? | Result |
|:---:|:---|:---:|:---:|:---|
| Call 4 (second E-node) | `children['k'-'a']` | `true` (no children left) | `false` | Deletes itself, returns `null` |
| Call 3 (first E-node) | `children['e'-'a']` | `true` (no children left) | `false` | Deletes itself, returns `null` |
| Call 2 (G-node) | `children['e'-'a']` | `true` (no children left) | `false` | Deletes itself, returns `null` |
| Call 1 (root) | `children['g'-'a']` | `false` (has A, D children) | `false` | Returns root as-is |

> 📝 **Note:** During backtracking, each parent checks two things: does it still have children, and is it the end of another word? A node is deleted only if it has no children and is not the end of a word.

**🔍 Dry Run — Delete "AN" from Trie {AN, AND, ANT}:**

```
  Partial Trie:
      [root]
        |
        A
        |
        N*
       / \
      D*  T*

  Delete "AN": mark N's isEnd = false
  N has children D and T → not empty → no deletion
```

| Call # | Node | `i` | `i == len`? | Action | Return Value |
|:---:|:---:|:---:|:---:|:---|:---:|
| 1 | root | 0 | No | Find child for `A`, recurse with `i=1` | root |
| 2 | A-node | 1 | No | Find child for `N`, recurse with `i=2` | A-node |
| 3 | N-node | 2 | **Yes** | Set `isEnd = false`, `isEmpty` → `false` (has children D, T) | N-node (unchanged) |

No nodes are deleted. Only the `isEnd` flag changes. The words "AND" and "ANT" stay in the Trie.

**Java Implementation:**

```java
public class Test {
    static final int ALPHABET_SIZE = 26;

    static class TrieNode {
        TrieNode[] children = new TrieNode[ALPHABET_SIZE];
        boolean isEnd = false;
    }

    static boolean isEmpty(TrieNode node) {
        for (int i = 0; i < ALPHABET_SIZE; i++) {
            if (node.children[i] != null)
                return false;
        }
        return true;
    }

    static TrieNode deleteKey(TrieNode root, String key, int i) {
        if (root == null)
            return null;

        if (i == key.length()) {
            root.isEnd = false;

            // i > 0: never delete the real root (it lives at i == 0)
            if (i > 0 && isEmpty(root))
                root = null;

            return root;
        }

        int index = key.charAt(i) - 'a';
        root.children[index] = deleteKey(root.children[index], key, i + 1);

        if (i > 0 && isEmpty(root) && !root.isEnd)
            root = null;

        return root;
    }

    static void insert(TrieNode root, String key) {
        TrieNode curr = root;
        for (int i = 0; i < key.length(); i++) {
            int index = key.charAt(i) - 'a';
            if (curr.children[index] == null)
                curr.children[index] = new TrieNode();
            curr = curr.children[index];
        }
        curr.isEnd = true;
    }

    static boolean search(TrieNode root, String key) {
        TrieNode curr = root;
        for (int i = 0; i < key.length(); i++) {
            int index = key.charAt(i) - 'a';
            if (curr.children[index] == null)
                return false;
            curr = curr.children[index];
        }
        return curr.isEnd;
    }

    public static void main(String[] args) {
        TrieNode root = new TrieNode();

        // Build Trie
        String[] keys = {"an", "and", "ant", "dad", "do", "geek"};
        for (String key : keys)
            insert(root, key);

        System.out.println(search(root, "geek")); // true

        // Delete "geek" — complete node deletion
        root = deleteKey(root, "geek", 0);
        System.out.println(search(root, "geek")); // false

        // Delete "an" — flag-only modification
        root = deleteKey(root, "an", 0);
        System.out.println(search(root, "an"));   // false
        System.out.println(search(root, "and"));  // true (unaffected)

        // Delete "and" — partial node deletion
        root = deleteKey(root, "and", 0);
        System.out.println(search(root, "and"));  // false
        System.out.println(search(root, "ant"));  // true (unaffected)

        // Delete the only word — the root must survive
        TrieNode single = new TrieNode();
        insert(single, "a");
        single = deleteKey(single, "a", 0);
        System.out.println(single != null);       // true (empty Trie = root with no children)
    }
}
```

**⚡ Time Complexity:** `O(n)` where `n` is the length of the key being deleted  
**💾 Auxiliary Space:** `O(n)` for the recursive call stack (one call per character)

> 💡 **Tip:** `deleteKey` returns a node. This lets each parent set its child pointer to `null` when the child is removed. Because of the `i > 0` guard, the real root is never removed. So `root = deleteKey(root, key, 0)` always gives back the same root.

<details>
<summary><b>🐛 Bug: wrong cleanup condition, and deleting the root</b></summary>

Two common bugs in the recursive delete:

**Bug 1 — Wrong cleanup condition.** The cleanup on the way back up must be `isEmpty(root) && !root.isEnd`. Both parts are needed:
- **Missing `!root.isEnd`** — Trie {AN, AND}, delete "AND". The D node is removed. Now N has no children, so it is removed too. But "AN" ends at N, so "AN" is lost.
- **Missing `isEmpty(root)`** — Trie {AND, ANT}, delete "AND". The D node is removed. N is not the end of a word, so it is removed too. T is removed together with it. "ANT" is lost.

**Bug 2 — Deleting the root.** Without the `i > 0` guard, deleting the last word (or any word from an empty Trie) returns `null` for the root. If you write `root = deleteKey(root, key, 0)`, the next `insert` throws a `NullPointerException`. If you skip that assignment, your `root` field and the real Trie no longer match. The guard prevents both problems. The root at `i == 0` is never removed.

---

</details>
<br/>

---

<a id="7-application---count-distinct-rows-in-binary-matrix"></a>
## 7. Application - Count Distinct Rows in Binary Matrix ⚡

> 🔗 **Practice:** [GFG — Distinct Rows in a Binary Matrix](https://www.geeksforgeeks.org/problems/unique-rows-in-boolean-matrix/1)

📖 Given a binary matrix of size `m x n` (containing only 0s and 1s), count the number of **distinct rows**.

**Problem Examples:**

```
Input:                     Input:
  1 0 0                      1 1 1
  1 1 1                      1 1 1
  1 0 0                      1 1 1
  0 1 0

Output: 3                  Output: 1
(rows {1,0,0}, {1,1,1},    (all rows identical)
 and {0,1,0} are distinct)
```

### Naive Approach — O(m²n)

Compare each row with all previous rows. If no row matches, increase the count by 1.

**Algorithm:**
1. Initialize `result = 0`
2. For each row `i` from `0` to `m-1`:
   - Compare row `i` with all rows `0` to `i-1`
   - If row `i` matches any previous row → skip
   - If row `i` does not match any previous row → increment `result`
3. Return `result`

**🔍 Dry Run — Naive approach on example matrix:**

| Matrix Row | Row Values | Compare With | Match Found? | Result |
|:---:|:---:|:---|:---:|:---:|
| Row 0 | `1 0 0` | (no previous rows) | No | 1 |
| Row 1 | `1 1 1` | Row 0: `1 0 0` | No | 2 |
| Row 2 | `1 0 0` | Row 0: `1 0 0` | **Yes** | 2 |
| Row 3 | `0 1 0` | Row 0, Row 1 | No | 3 |

**Naive Java Implementation:**

```java
public class Test {
    static int countDistinctNaive(int[][] mat) {
        int m = mat.length, n = mat[0].length;
        int result = 0;

        for (int i = 0; i < m; i++) {
            boolean isDuplicate = false;
            for (int j = 0; j < i; j++) {
                boolean match = true;
                for (int k = 0; k < n; k++) {
                    if (mat[i][k] != mat[j][k]) {
                        match = false;
                        break;
                    }
                }
                if (match) {
                    isDuplicate = true;
                    break;
                }
            }
            if (!isDuplicate)
                result++;
        }
        return result;
    }

    public static void main(String[] args) {
        int[][] mat = {
            {1, 0, 0},
            {1, 1, 1},
            {1, 0, 0},
            {0, 1, 0}
        };
        System.out.println(countDistinctNaive(mat)); // 3
    }
}
```

**⚡ Time Complexity:** `O(m²n)` — for each of `m` rows, compare with up to `m` previous rows, each comparison taking `O(n)`  
**💾 Auxiliary Space:** `O(1)` — no extra space used

### Efficient Approach — Trie-Based O(mn)

> 🔑 **Key Insight:** Treat each row as a "word" and each cell value (0 or 1) as a "character". Insert each row into a Trie. If the insert creates at least one new node, the row is distinct.

**Key Details — Binary Alphabet Trie:**
- A standard Trie uses 26 children (a-z). Here, each node needs only **2 children** (for 0 and 1)
- Each row of the matrix becomes a "word" of length `n`
- No `isEnd` field is needed, because all "words" (rows) have the **same length** (the number of columns)

**Algorithm:**
1. Create an empty Trie with binary nodes (2 children each)
2. Initialize `result = 0`
3. For each row in the matrix, call `insert(root, row)`:
   - Go through the cells from left to right
   - If a child for the current cell value does not exist → create it, set `flag = true`
   - Move to the child node
   - Return `flag` (`true` if any new node was created → row is distinct)
4. If `insert` returns `true`, increment `result`
5. Return `result`

**ASCII Art — Binary Trie Built from Example Matrix:**

```
  Matrix:
    Row 0: 1 0 0
    Row 1: 1 1 1
    Row 2: 1 0 0  (duplicate of Row 0)
    Row 3: 0 1 0

  Binary Trie:

            [root]
           /      \
         0         1
         |        / \
         1       0   1
         |       |   |
         0       0   1

    Row 3: 0→1→0     Row 0: 1→0→0
                      Row 1: 1→1→1
                      Row 2: 1→0→0 (already exists, no new nodes)
```

**🔍 Dry Run — Trie-based approach:**

| Row # | Row Values | Trie Traversal | New Nodes Created? | `insert` Returns | Result |
|:---:|:---:|:---|:---:|:---:|:---:|
| 0 | `1 0 0` | root→**1**(new)→**0**(new)→**0**(new) | Yes | `true` | 1 |
| 1 | `1 1 1` | root→1(exists)→**1**(new)→**1**(new) | Yes | `true` | 2 |
| 2 | `1 0 0` | root→1(exists)→0(exists)→0(exists) | No | `false` | 2 |
| 3 | `0 1 0` | root→**0**(new)→**1**(new)→**0**(new) | Yes | `true` | 3 |

> 📝 **Note:** Row 2 (`1 0 0`) follows the same path as Row 0. No new nodes are created, so `insert` returns `false` and the count stays at 2.

**Comparison — Naive vs Trie Approach:**

| Aspect | Naive Approach | Trie Approach |
|:---|:---:|:---:|
| **Time Complexity** | `O(m²n)` | `O(mn)` |
| **Auxiliary Space** | `O(1)` | `O(mn)` |
| **Strategy** | Compare each row with all previous rows | Insert rows as binary words into a Trie |
| **Duplicate Detection** | Explicit element-by-element comparison | Built in — insert returns false if the path exists |
| **Best For** | Small matrices or memory-constrained environments | Large matrices where speed matters |

**Trie-Based Java Implementation:**

```java
public class Test {
    static class TrieNode {
        TrieNode[] children = new TrieNode[2]; // binary: 0 and 1
    }

    static boolean insert(TrieNode root, int[] row) {
        TrieNode curr = root;
        boolean flag = false;

        for (int i = 0; i < row.length; i++) {
            int index = row[i];
            if (curr.children[index] == null) {
                curr.children[index] = new TrieNode();
                flag = true;
            }
            curr = curr.children[index];
        }
        return flag;
    }

    static int countDistinct(int[][] mat) {
        TrieNode root = new TrieNode();
        int result = 0;

        for (int i = 0; i < mat.length; i++) {
            if (insert(root, mat[i]))
                result++;
        }
        return result;
    }

    public static void main(String[] args) {
        int[][] mat = {
            {1, 0, 0},
            {1, 1, 1},
            {1, 0, 0},
            {0, 1, 0}
        };
        System.out.println(countDistinct(mat)); // 3
    }
}
```

**⚡ Time Complexity:** `O(mn)` — one pass through every cell in the matrix  
**💾 Auxiliary Space:** `O(mn)` — in the worst case, every cell becomes a Trie node (when all rows are distinct)

> 💡 **GFG version — print the rows, not the count:** the linked GFG problem asks you to print each distinct row, in the order it first appears. Use the same `insert`. When it returns `true`, the row is new, so add it to the result list instead of doing `result++`.

> 💡 **Tip:** In the binary Trie, each node has at most 2 children. So it uses less space than a 26-child Trie. The `isEnd` field is not needed, because all rows have the same fixed length.

> ⚠️ **Warning:** This approach uses `O(mn)` extra space for the Trie. If memory is limited, you may prefer the naive `O(1)` space approach, even though it is slower.

---

# 🟢 Basic Trie Operations

---

<a id="8-implement-trie-prefix-tree"></a>
## 8. Implement Trie (Prefix Tree) 🔥🔥

**🎯 Problem:** [LeetCode 208 — Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/) · **Related:** [LeetCode 211 — Design Add and Search Words Data Structure](https://leetcode.com/problems/design-add-and-search-words-data-structure/)

> 📺 **Video — Striver's Trie Series:** [L1. Implement TRIE | INSERT | SEARCH | STARTSWITH](https://www.youtube.com/watch?v=dBGUmUQhjaM)

📖 **Problem Statement:** Implement a Trie class with `insert(word)`, `search(word)`, and `startsWith(prefix)` methods. `search` returns `true` only if the exact word was inserted before. `startsWith` returns `true` if any inserted word has the given prefix.

**Examples:**
- **Input:** `insert("apple"), search("apple"), search("app"), startsWith("app"), insert("app"), search("app")`
  **Output:** `null, true, false, true, null, true`

> 🔑 **Key Insight:** `search` and `startsWith` differ by a single boolean check. `search` needs `isEnd == true` at the last node. `startsWith` only needs the path to exist.

**Algorithm:**
1. **Insert:** Walk the Trie one character at a time. Create new nodes when needed. Mark the last node as `isEnd = true`
2. **Search/StartsWith:** Both use one shared `traverse` helper. It walks the Trie along the character path. It returns `null` if any child is missing
3. **Search** returns `true` only if `traverse` succeeds AND the last node has `isEnd == true`. **startsWith** returns `true` if `traverse` succeeds (the path exists)

```java
public class Test {
    static final int ALPHABET_SIZE = 26;

    static class TrieNode {
        TrieNode[] children = new TrieNode[ALPHABET_SIZE];
        boolean isEnd = false;
    }

    static class Trie {
        TrieNode root;

        Trie() {
            root = new TrieNode();
        }

        void insert(String word) {
            TrieNode curr = root;
            for (char c : word.toCharArray()) {
                int idx = c - 'a';
                if (curr.children[idx] == null)
                    curr.children[idx] = new TrieNode();
                curr = curr.children[idx];
            }
            curr.isEnd = true;
        }

        boolean search(String word) {
            TrieNode node = traverse(word);
            return node != null && node.isEnd;
        }

        boolean startsWith(String prefix) {
            return traverse(prefix) != null;
        }

        private TrieNode traverse(String s) {
            TrieNode curr = root;
            for (char c : s.toCharArray()) {
                int idx = c - 'a';
                if (curr.children[idx] == null) return null;
                curr = curr.children[idx];
            }
            return curr;
        }
    }

    public static void main(String[] args) {
        Trie trie = new Trie();
        trie.insert("apple");
        System.out.println(trie.search("apple"));      // true
        System.out.println(trie.search("app"));         // false
        System.out.println(trie.startsWith("app"));     // true
        trie.insert("app");
        System.out.println(trie.search("app"));         // true
    }
}
```

**⚡ Time Complexity:** O(n) per operation, where n = length of the word/prefix    
**💾 Space Complexity:** O(n * ALPHABET_SIZE) worst case for insert (one new node per character)

---

<a id="9-implement-trie-ii-count-words-and-prefixes"></a>
## 9. Implement Trie II (Count Words and Prefixes) 🔥

**🎯 Problem:** [LeetCode 1804 — Implement Trie II (Prefix Tree)](https://leetcode.com/problems/implement-trie-ii-prefix-tree/) 🔒 Premium · **Related:** [Code360 — Implement Trie ll](https://www.naukri.com/code360/problems/implement-trie_1387095) (free, same problem)

> 📺 **Video — Striver's Trie Series:** [L2. Implement Trie-2 | INSERT | countWordsEqualTo() | countWordsStartingWith()](https://www.youtube.com/watch?v=K5pcpkEMCN0)

📖 **Problem Statement:** Build a Trie that can store the **same word more than once**. It has four methods:
- `insert(word)` adds one copy of `word`.
- `countWordsEqualTo(word)` returns how many copies of `word` are stored.
- `countWordsStartingWith(prefix)` returns how many stored words start with `prefix`. Copies count separately.
- `erase(word)` removes one copy of `word`.

**Examples:**
- **Input:** `insert("apple"), insert("apple"), countWordsEqualTo("apple"), countWordsStartingWith("app"), erase("apple"), countWordsEqualTo("apple"), countWordsStartingWith("app"), erase("apple"), countWordsStartingWith("app")`
  **Output:** `null, null, 2, 2, null, 1, 1, null, 0`

> 🐢 **Brute force:** Keep a `HashMap<String, Integer>` of word counts. `countWordsStartingWith` must then scan every key — O(N × L) per call.

> 🔑 **Key Insight:** This is §8 with the `isEnd` flag replaced by **two counters** on each node:
> - `prefixCount` — how many words pass through this node. It answers `countWordsStartingWith`.
> - `endCount` — how many words end at this node. It answers `countWordsEqualTo`.
>
> `insert` adds 1 to `prefixCount` on every node of the path, and 1 to `endCount` on the last node. `erase` subtracts the same amounts.

#### 🔍 Dry Run

Insert `"apple"`, `"apple"`, `"app"`. The counters on the path are:

| Node | `prefixCount` | `endCount` | Meaning |
|:---:|:---:|:---:|:---|
| a | 3 | 0 | 3 words start with "a" |
| p | 3 | 0 | 3 words start with "ap" |
| p | 3 | **1** | 3 words start with "app"; 1 word is exactly "app" |
| l | 2 | 0 | 2 words start with "appl" |
| e | 2 | **2** | 2 copies of "apple" |

- `countWordsEqualTo("apple")` → `endCount` at e → **2**
- `countWordsStartingWith("app")` → `prefixCount` at the second p → **3**
- `erase("apple")` → subtract 1 from `prefixCount` on a, p, p, l, e, and 1 from `endCount` at e. Now `countWordsStartingWith("app")` → **2**

**Algorithm:**
1. **insert:** Walk the word. Create a node when the child is missing. Add 1 to `prefixCount` of each node you move to. At the end, add 1 to `endCount`
2. **countWordsEqualTo:** Walk the word. Return `0` if a child is missing, else `endCount` of the last node
3. **countWordsStartingWith:** Walk the prefix. Return `0` if a child is missing, else `prefixCount` of the last node
4. **erase:** If the word is not stored, do nothing. Otherwise walk the word and subtract 1 from each `prefixCount`, then 1 from the last node's `endCount`

```java
public class Test {
    static final int ALPHABET_SIZE = 26;

    static class TrieNode {
        TrieNode[] children = new TrieNode[ALPHABET_SIZE];
        int prefixCount = 0; // words that pass through this node
        int endCount = 0;    // words that end at this node
    }

    static class Trie {
        TrieNode root = new TrieNode();

        void insert(String word) {
            TrieNode curr = root;
            for (char c : word.toCharArray()) {
                int idx = c - 'a';
                if (curr.children[idx] == null)
                    curr.children[idx] = new TrieNode();
                curr = curr.children[idx];
                curr.prefixCount++;
            }
            curr.endCount++;
        }

        int countWordsEqualTo(String word) {
            TrieNode node = traverse(word);
            return node == null ? 0 : node.endCount;
        }

        int countWordsStartingWith(String prefix) {
            TrieNode node = traverse(prefix);
            return node == null ? 0 : node.prefixCount;
        }

        void erase(String word) {
            if (countWordsEqualTo(word) == 0)
                return; // word not present: changing counts would corrupt them
            TrieNode curr = root;
            for (char c : word.toCharArray()) {
                curr = curr.children[c - 'a'];
                curr.prefixCount--;
            }
            curr.endCount--;
        }

        private TrieNode traverse(String s) {
            TrieNode curr = root;
            for (char c : s.toCharArray()) {
                int idx = c - 'a';
                if (curr.children[idx] == null) return null;
                curr = curr.children[idx];
            }
            return curr;
        }
    }

    public static void main(String[] args) {
        Trie trie = new Trie();
        trie.insert("apple");
        trie.insert("apple");
        trie.insert("app");
        System.out.println(trie.countWordsEqualTo("apple"));    // 2
        System.out.println(trie.countWordsStartingWith("app")); // 3
        trie.erase("apple");
        System.out.println(trie.countWordsEqualTo("apple"));    // 1
        System.out.println(trie.countWordsStartingWith("app")); // 2
        trie.erase("banana");                                   // not present: no change
        System.out.println(trie.countWordsStartingWith("a"));   // 2
        trie.erase("apple");
        System.out.println(trie.countWordsStartingWith("appl")); // 0
        System.out.println(trie.countWordsEqualTo("app"));       // 1
    }
}
```

**⚡ Time Complexity:** O(L) per operation, where L = length of the word or prefix  
**💾 Space Complexity:** O(N × L × 26) worst case for N inserted words

<details>
<summary><b>🐛 Bug: erasing a word that is not stored</b></summary>

LeetCode 1804 promises that `erase` is only called for a word that exists. Code360 and real interviews may not promise this.

Without the guard, `erase("apt")` on a Trie that holds only "apple" goes wrong:
- It subtracts 1 from `prefixCount` on a and p. Then the child for t is `null`, so the next `curr.prefixCount--` throws a `NullPointerException`.
- Even if you add a null check there, the counts on a and p are already wrong. `countWordsStartingWith("a")` now returns 0, but "apple" is still stored.

The guard `if (countWordsEqualTo(word) == 0) return;` checks first and changes nothing. It costs one extra O(L) walk.

---

</details>
<br/>

> 💡 **Tip:** Nodes are not removed when their counters reach 0. That is fine for this problem. If memory matters, set the child pointer to `null` when its `prefixCount` drops to 0. Every word below that node is gone, so the whole subtree can be freed.

---

<a id="10-longest-common-prefix"></a>
## 10. Longest Common Prefix 🔥

**🎯 Problem:** [LeetCode 14 — Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/) · **Related:** [GFG — Longest Common Prefix Using Trie](https://www.geeksforgeeks.org/longest-common-prefix-using-trie/)

📖 **Problem Statement:** Given an array of strings, find the longest common prefix among all strings. If there is no common prefix, return an empty string `""`.

**Examples:**
- **Input:** `["flower", "flow", "flight"]`
  **Output:** `"fl"`
- **Input:** `["dog", "racecar", "car"]`
  **Output:** `""`

> 🐢 **Brute force:** compare the strings column by column. Check character `j` of every string, and stop at the first mismatch. O(S) time, O(1) space. For a single query, this is simpler, and it is the expected answer.

> 🔑 **Key Insight:** Insert all words into a Trie. Then walk down from the root while each node has exactly one child and `isEnd` is false. This path is the longest common prefix. The Trie version is useful when the word set changes and you need the LCP (longest common prefix) many times.

#### 🔍 Dry Run — Trie Approach

Words: `["flower", "flow", "flight"]`

| Node | Children Count | isEnd? | Character | Continue? |
|:---:|:---:|:---:|:---:|:---:|
| root | 1 (`f`) | false | `f` | Yes |
| f-node | 1 (`l`) | false | `l` | Yes |
| l-node | 2 (`o`, `i`) | false | — | **Stop** |

Result: `"fl"`

**Algorithm:**
1. Insert all strings into a Trie. Track `childCount` at each node, to know how many different branches it has
2. Start from the root. Walk down while the current node has exactly one child and is not marked as `isEnd` (a word boundary)
3. Add each character you pass to the result. Stop when the path branches or a word ends. The collected path is the longest common prefix

```java
public class Test {
    static final int ALPHABET_SIZE = 26;

    static class TrieNode {
        TrieNode[] children = new TrieNode[ALPHABET_SIZE];
        boolean isEnd = false;
        int childCount = 0;
    }

    static void insert(TrieNode root, String word) {
        TrieNode curr = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (curr.children[idx] == null) {
                curr.children[idx] = new TrieNode();
                curr.childCount++;
            }
            curr = curr.children[idx];
        }
        curr.isEnd = true;
    }

    static String longestCommonPrefix(String[] strs) {
        if (strs == null || strs.length == 0) return "";
        TrieNode root = new TrieNode(); // new Trie per call — no words left over from a previous call
        for (String s : strs) {
            if (s.isEmpty()) return "";
            insert(root, s);
        }
        StringBuilder sb = new StringBuilder();
        TrieNode curr = root;
        while (curr.childCount == 1 && !curr.isEnd) {
            for (int i = 0; i < ALPHABET_SIZE; i++) {
                if (curr.children[i] != null) {
                    sb.append((char) ('a' + i));
                    curr = curr.children[i];
                    break;
                }
            }
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        String[] strs1 = {"flower", "flow", "flight"};
        System.out.println(longestCommonPrefix(strs1)); // "fl"
        System.out.println(longestCommonPrefix(new String[]{"abc"})); // "abc"
    }
}
```

**⚡ Time Complexity:** O(S) where S = sum of all characters in all strings    
**💾 Space Complexity:** O(S * ALPHABET_SIZE) for the Trie

---

<a id="11-count-distinct-substrings"></a>
## 11. Count Distinct Substrings 🔥

**🎯 Problem:** [GFG — Count Distinct Substrings](https://www.geeksforgeeks.org/problems/count-of-distinct-substrings/1) · **Related:** [LeetCode 1698 — Number of Distinct Substrings in a String](https://leetcode.com/problems/number-of-distinct-substrings-in-a-string/)

> 📺 **Video — Striver's Trie Series:** [L4. Number of Distinct Substrings in a String | Trie](https://www.youtube.com/watch?v=RV0QeTyHZxo)

📖 **Problem Statement:** Given a string `s`, count the number of distinct substrings of `s` (including the empty string).

**Examples:**
- **Input:** `"abab"`
  **Output:** `8` — Distinct substrings: `"", "a", "ab", "aba", "abab", "b", "ba", "bab"`

> 🔗 **Same idea on numbers:** [LC 2261 — K Divisible Elements Subarrays](https://leetcode.com/problems/k-divisible-elements-subarrays/) (Medium). Insert each subarray start into a Trie of integers and count new nodes — stop a branch once it has more than `k` numbers divisible by `p`.

> ⚠️ **The two platforms count differently.** GFG counts the empty string; LC 1698 does not. For LC 1698, return `count`, not `count + 1` (`"abab"` → 7).

> 🔑 **Key Insight:** Insert all suffixes of the string into a Trie. Each new node created during insertion stands for a new distinct substring. Count total nodes + 1 (for the empty string).

#### 🔍 Dry Run

String: `"aba"`, Suffixes: `"aba"`, `"ba"`, `"a"`

| Suffix | Characters Inserted | New Nodes Created |
|:---:|:---|:---:|
| `"aba"` | a → b → a | 3 |
| `"ba"` | b → a | 2 |
| `"a"` | a (exists) | 0 |

Total nodes = 5, Answer = 5 + 1 (empty string) = **6**
Distinct substrings: `"", "a", "ab", "aba", "b", "ba"`

**Algorithm:**
1. For each index `i` in the string, insert the suffix `s[i..n-1]` into a Trie, one character at a time
2. Each time insertion creates a new Trie node, increment a counter. Each new node stands for one new distinct substring
3. Return `count + 1` to include the empty string

```java
public class Test {
    static final int ALPHABET_SIZE = 26;

    static class TrieNode {
        TrieNode[] children = new TrieNode[ALPHABET_SIZE];
    }

    static int countDistinctSubstrings(String s) {
        TrieNode root = new TrieNode();
        int count = 0; // will count total nodes
        int n = s.length();

        for (int i = 0; i < n; i++) {
            TrieNode curr = root;
            for (int j = i; j < n; j++) {
                int idx = s.charAt(j) - 'a';
                if (curr.children[idx] == null) {
                    curr.children[idx] = new TrieNode();
                    count++;
                }
                curr = curr.children[idx];
            }
        }
        return count + 1; // +1 for empty string
    }

    public static void main(String[] args) {
        System.out.println(countDistinctSubstrings("abab")); // 8
        System.out.println(countDistinctSubstrings("aba"));  // 6
        System.out.println(countDistinctSubstrings("abc"));  // 7
    }
}
```

**⚡ Time Complexity:** O(n^2) where n = length of string (inserting all suffixes)    
**💾 Space Complexity:** O(n^2 * ALPHABET_SIZE) worst case for trie nodes

---

# 🔵 Word Search and Dictionary

---

<a id="12-design-add-and-search-words-data-structure"></a>
## 12. Design Add and Search Words Data Structure 🔥🔥

**🎯 Problem:** [LeetCode 211 — Design Add and Search Words Data Structure](https://leetcode.com/problems/design-add-and-search-words-data-structure/) · **Related:** [LeetCode 208 — Implement Trie](https://leetcode.com/problems/implement-trie-prefix-tree/)

📖 **Problem Statement:** Design a data structure that supports `addWord(word)` and `search(word)`. The word passed to `search` can contain the dot character `'.'`. A dot matches any single letter.

**Examples:**
- **Input:** `addWord("bad"), addWord("dad"), addWord("mad"), search(".ad"), search("b.."), search("b.d")`
  **Output:** `null, null, null, true, true, true`

> 🔑 **Key Insight:** Use a standard Trie insert for `addWord`. In `search`, when you meet a `'.'`, recursively try all 26 children. This is a DFS/backtracking extension of basic Trie search.

**Algorithm:**
1. **addWord:** Insert the word into a Trie as usual. Walk or create a node for each character, and mark the end node
2. **search:** Use recursive DFS. For each character: if it is a letter, follow the matching child. If it is `'.'`, try all 26 children recursively
3. Return `true` if any recursive path reaches the end of the word at a node with `isEnd == true`

```java
public class Test {
    static final int ALPHABET_SIZE = 26;

    static class TrieNode {
        TrieNode[] children = new TrieNode[ALPHABET_SIZE];
        boolean isEnd = false;
    }

    static class WordDictionary {
        TrieNode root;

        WordDictionary() {
            root = new TrieNode();
        }

        void addWord(String word) {
            TrieNode curr = root;
            for (char c : word.toCharArray()) {
                int idx = c - 'a';
                if (curr.children[idx] == null)
                    curr.children[idx] = new TrieNode();
                curr = curr.children[idx];
            }
            curr.isEnd = true;
        }

        boolean search(String word) {
            return dfs(word, 0, root);
        }

        private boolean dfs(String word, int i, TrieNode node) {
            if (node == null) return false;
            if (i == word.length()) return node.isEnd;

            char c = word.charAt(i);
            if (c == '.') {
                // Try all 26 children
                for (int j = 0; j < ALPHABET_SIZE; j++) {
                    if (node.children[j] != null && dfs(word, i + 1, node.children[j]))
                        return true;
                }
                return false;
            } else {
                return dfs(word, i + 1, node.children[c - 'a']);
            }
        }
    }

    public static void main(String[] args) {
        WordDictionary dict = new WordDictionary();
        dict.addWord("bad");
        dict.addWord("dad");
        dict.addWord("mad");
        System.out.println(dict.search(".ad"));  // true
        System.out.println(dict.search("b.."));  // true
        System.out.println(dict.search("b.d"));  // true
        System.out.println(dict.search("b.x"));  // false
    }
}
```

**⚡ Time Complexity:** O(n) for addWord; O(26^m * n) worst case for search with dots, where m = number of dots, n = word length    
**💾 Space Complexity:** O(total characters * ALPHABET_SIZE) for the Trie

<details>
<summary><b>⚠️ TLE Fix: '.' wildcard branches into all 26 children per dot</b></summary>

`O(26^m × n)` is a real cost for patterns like `"..."` on a dense Trie with many 3-letter words. The code above has two fixes for this:

1. **Return on the first match.** `if (... && dfs(...)) return true` stops trying other branches as soon as one path succeeds. Never remove this early return.
2. **Skip null children before the call.** `node.children[j] != null && ...` checks the child before recursing. This saves a function call for each of the 20+ empty slots in a node.

Real dictionaries are sparse: most nodes have only 1–3 children. So the worst case is rare. But LeetCode tests use many short words and all-dot queries. On those tests, these two fixes are the difference between Accepted and TLE.

---

</details>
<br/>

---

<a id="13-replace-words"></a>
## 13. Replace Words ⚡

**🎯 Problem:** [LeetCode 648 — Replace Words](https://leetcode.com/problems/replace-words/) · **Related:** [LeetCode 208 — Implement Trie](https://leetcode.com/problems/implement-trie-prefix-tree/)

📖 **Problem Statement:** You get a dictionary of root words and a sentence. A successor is a word in the sentence that starts with a root. Replace each successor with that root. If more than one root can replace a successor, use the root with the shortest length.

**Examples:**
- **Input:** `dictionary = ["cat", "bat", "rat"], sentence = "the cattle was rattled by the battery"`
  **Output:** `"the cat was rat by the bat"`

> 🔑 **Key Insight:** Build a Trie of all roots. For each word in the sentence, walk the Trie one character at a time. Return the first prefix where `isEnd == true`. This directly gives the shortest matching root.

**Algorithm:**
1. Insert all dictionary root words into a Trie
2. Split the sentence into words. For each word, walk the Trie one character at a time
3. If you reach an `isEnd` node during the walk, return the prefix collected so far (the shortest root). If the path breaks, return the original word
4. Join the replaced words back into the result sentence

```java
import java.util.*;

public class Test {
    static final int ALPHABET_SIZE = 26;

    static class TrieNode {
        TrieNode[] children = new TrieNode[ALPHABET_SIZE];
        boolean isEnd = false;
    }

    static void insert(TrieNode root, String word) {
        TrieNode curr = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (curr.children[idx] == null)
                curr.children[idx] = new TrieNode();
            curr = curr.children[idx];
        }
        curr.isEnd = true;
    }

    static String findRoot(TrieNode root, String word) {
        TrieNode curr = root;
        StringBuilder sb = new StringBuilder();
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (curr.children[idx] == null) break;
            sb.append(c);
            curr = curr.children[idx];
            if (curr.isEnd) return sb.toString();
        }
        return word; // no root found, return original
    }

    static String replaceWords(List<String> dictionary, String sentence) {
        TrieNode root = new TrieNode(); // new Trie per call — no roots left over from a previous call
        for (String r : dictionary) insert(root, r);
        String[] words = sentence.split(" ");
        StringBuilder result = new StringBuilder();
        for (int i = 0; i < words.length; i++) {
            if (i > 0) result.append(" ");
            result.append(findRoot(root, words[i]));
        }
        return result.toString();
    }

    public static void main(String[] args) {
        List<String> dict = Arrays.asList("cat", "bat", "rat");
        String sentence = "the cattle was rattled by the battery";
        System.out.println(replaceWords(dict, sentence));
        // Output: "the cat was rat by the bat"
    }
}
```

**⚡ Time Complexity:** O(D + S) where D = total characters in dictionary, S = total characters in sentence    
**💾 Space Complexity:** O(D * ALPHABET_SIZE) for the Trie

---

<a id="14-map-sum-pairs"></a>
## 14. Map Sum Pairs ⚡

**🎯 Problem:** [LeetCode 677 — Map Sum Pairs](https://leetcode.com/problems/map-sum-pairs/) · **Related:** [LeetCode 208 — Implement Trie](https://leetcode.com/problems/implement-trie-prefix-tree/)

📖 **Problem Statement:** Implement a `MapSum` class with `insert(key, val)` and `sum(prefix)`. `insert` maps a string key to a given integer value. If the key already exists, it overwrites the old value. `sum` returns the sum of all values whose key starts with the given prefix.

**Examples:**
- **Input:** `insert("apple", 3), sum("ap"), insert("app", 2), sum("ap")`
  **Output:** `null, 3, null, 5`

> 🔑 **Key Insight:** Add the value delta at each node along the insertion path. When a key is inserted again, compute the difference `newVal - oldVal`. Add that delta along the same path. For `sum`, just return the stored sum at the node where the prefix ends.

**Algorithm:**
1. **insert:** Compute `delta = newVal - oldVal`. Use a HashMap to track the old values. Walk the Trie and add `delta` to `prefixSum` at every node on the key's path
2. **sum:** Walk the Trie along the prefix characters. Return the `prefixSum` stored at the last node (or 0 if the path does not exist)

```java
import java.util.*;

public class Test {
    static class TrieNode {
        TrieNode[] children = new TrieNode[26];
        int prefixSum = 0;
    }

    static class MapSum {
        TrieNode root;
        Map<String, Integer> map; // track previous values for overwrites

        MapSum() {
            root = new TrieNode();
            map = new HashMap<>();
        }

        void insert(String key, int val) {
            int delta = val - map.getOrDefault(key, 0);
            map.put(key, val);
            TrieNode curr = root;
            for (char c : key.toCharArray()) {
                int idx = c - 'a';
                if (curr.children[idx] == null)
                    curr.children[idx] = new TrieNode();
                curr = curr.children[idx];
                curr.prefixSum += delta;
            }
        }

        int sum(String prefix) {
            TrieNode curr = root;
            for (char c : prefix.toCharArray()) {
                int idx = c - 'a';
                if (curr.children[idx] == null) return 0;
                curr = curr.children[idx];
            }
            return curr.prefixSum;
        }
    }

    public static void main(String[] args) {
        MapSum ms = new MapSum();
        ms.insert("apple", 3);
        System.out.println(ms.sum("ap"));    // 3
        ms.insert("app", 2);
        System.out.println(ms.sum("ap"));    // 5
        ms.insert("apple", 2);               // overwrite
        System.out.println(ms.sum("ap"));    // 4
    }
}
```

**⚡ Time Complexity:** O(n) per insert and sum, where n = length of key/prefix    
**💾 Space Complexity:** O(T * 26) where T = total characters across all unique keys

---

# 🟡 Prefix-Based Problems

---

<a id="15-longest-word-in-dictionary"></a>
## 15. Longest Word in Dictionary ⚡

**🎯 Problem:** [LeetCode 720 — Longest Word in Dictionary](https://leetcode.com/problems/longest-word-in-dictionary/) · **Related:** [LeetCode 1048 — Longest String Chain](https://leetcode.com/problems/longest-string-chain/)

> 📺 **Video — Striver's Trie Series:** [L3. Longest Word With All Prefixes | Complete String | Trie](https://www.youtube.com/watch?v=AWnBa91lThI) *(solves the Coding Ninjas "Complete String" version — see the note below for the one difference)*

📖 **Problem Statement:** You get an array of strings `words`. It is a dictionary. Return the longest word that you can build one character at a time, using other words in the dictionary. If more than one answer exists, return the lexicographically smallest one (the first in dictionary order).

> 📝 **Note:** Coding Ninjas calls this problem [**Complete String**](https://www.naukri.com/code360/problems/complete-string_2687860). The rule is the same: every prefix of the answer must be in the list, and ties go to the lexicographically smallest word. The only difference: when no word qualifies, it returns `"None"` instead of `""`.

**Examples:**
- **Input:** `["w", "wo", "wor", "worl", "world"]`
  **Output:** `"world"`
- **Input:** `["a", "banana", "app", "appl", "ap", "apply", "apple"]`
  **Output:** `"apple"` (both "apple" and "apply" are valid, but "apple" is lexicographically smaller)

> 🔑 **Key Insight:** Insert all words into a Trie. Then run DFS/BFS through the Trie. Only follow edges where the child node has `isEnd == true`. This makes sure every prefix of the path is a valid word in the dictionary.

**Algorithm:**
1. Insert all words into a Trie. Store the complete word at each end-of-word node.
2. Run BFS from the root. Only enqueue children where `isEnd == true`. This makes sure every prefix of the path is a valid dictionary word.
3. Track the longest word you see during BFS. You do not need extra code for lexicographic order. BFS visits children in alphabetical order (index 0-25), so it handles this order automatically.

```java
import java.util.*;

public class Test {
    static class TrieNode {
        TrieNode[] children = new TrieNode[26];
        boolean isEnd = false;
        String word = "";
    }

    public static String longestWord(String[] words) {
        TrieNode root = new TrieNode();

        // Insert all words
        for (String w : words) {
            TrieNode curr = root;
            for (char c : w.toCharArray()) {
                int idx = c - 'a';
                if (curr.children[idx] == null)
                    curr.children[idx] = new TrieNode();
                curr = curr.children[idx];
            }
            curr.isEnd = true;
            curr.word = w;
        }

        // BFS — only follow nodes where isEnd is true
        String result = "";
        Queue<TrieNode> queue = new LinkedList<>();
        queue.offer(root);
        while (!queue.isEmpty()) {
            TrieNode node = queue.poll();
            for (int i = 0; i < 26; i++) {
                TrieNode child = node.children[i];
                if (child != null && child.isEnd) {
                    // Update result: longer word wins; ties broken lexicographically
                    if (child.word.length() > result.length())
                        result = child.word;
                    queue.offer(child);
                }
            }
        }
        return result;
    }

    public static void main(String[] args) {
        String[] words1 = {"w", "wo", "wor", "worl", "world"};
        System.out.println(longestWord(words1)); // "world"

        String[] words2 = {"a", "banana", "app", "appl", "ap", "apply", "apple"};
        System.out.println(longestWord(words2)); // "apple"
    }
}
```

**⚡ Time Complexity:** O(S) where S = sum of all characters in all words    
**💾 Space Complexity:** O(S * 26) for the Trie

---

<a id="16-search-suggestions-system-autocomplete"></a>
## 16. Search Suggestions System (Autocomplete) 🔥🔥

**🎯 Problem:** [LeetCode 1268 — Search Suggestions System](https://leetcode.com/problems/search-suggestions-system/) · **Related:** [LeetCode 1233 — Remove Sub-Folders from the Filesystem](https://leetcode.com/problems/remove-sub-folders-from-the-filesystem/) · [LeetCode 642 — Design Search Autocomplete System](https://leetcode.com/problems/design-search-autocomplete-system/) ([§17](#17-design-search-autocomplete-system) — ranked by count)

📖 **Problem Statement:** You get an array of products and a search word. The user types the search word one character at a time. After each character, return a list of at most 3 product suggestions that have the typed prefix. Pick the lexicographically smallest ones (first in dictionary order).

**Examples:**
- **Input:** `products = ["mobile","mouse","moneypot","monitor","mousepad"], searchWord = "mouse"`
  **Output:** `[["mobile","moneypot","monitor"], ["mobile","moneypot","monitor"], ["mouse","mousepad"], ["mouse","mousepad"], ["mouse","mousepad"]]`

> 🔑 **Key Insight:** First, sort the products to get lexicographic order. Build a Trie where each node stores a list of up to 3 suggestions. During insert, add the word to the suggestion list of each node on the path (limit 3). For each typed prefix, just return the stored list at the matching node.

**Algorithm:**
1. Sort the products array lexicographically. Now the first 3 products that reach any node are the smallest.
2. Insert each product into a Trie. At every node on the insertion path, append the product to that node's suggestion list (limit 3).
3. For each character of `searchWord`, follow the Trie path. Collect the suggestion list at the current node. If the path breaks, return empty lists for the remaining characters.

```java
import java.util.*;

public class Test {
    static class TrieNode {
        TrieNode[] children = new TrieNode[26];
        List<String> suggestions = new ArrayList<>();
    }

    public static List<List<String>> suggestedProducts(String[] products, String searchWord) {
        Arrays.sort(products); // lexicographic order
        TrieNode root = new TrieNode();

        // Insert all products, storing top 3 suggestions at each node
        for (String product : products) {
            TrieNode curr = root;
            for (char c : product.toCharArray()) {
                int idx = c - 'a';
                if (curr.children[idx] == null)
                    curr.children[idx] = new TrieNode();
                curr = curr.children[idx];
                if (curr.suggestions.size() < 3)
                    curr.suggestions.add(product);
            }
        }

        // For each prefix of searchWord, collect suggestions
        List<List<String>> result = new ArrayList<>();
        TrieNode curr = root;
        boolean broken = false;
        for (char c : searchWord.toCharArray()) {
            if (!broken && curr.children[c - 'a'] != null) {
                curr = curr.children[c - 'a'];
                result.add(curr.suggestions);
            } else {
                broken = true;
                result.add(new ArrayList<>());
            }
        }
        return result;
    }

    public static void main(String[] args) {
        String[] products = {"mobile", "mouse", "moneypot", "monitor", "mousepad"};
        List<List<String>> res = suggestedProducts(products, "mouse");
        for (List<String> list : res)
            System.out.println(list);
        // [mobile, moneypot, monitor]
        // [mobile, moneypot, monitor]
        // [mouse, mousepad]
        // [mouse, mousepad]
        // [mouse, mousepad]
    }
}
```

**⚡ Time Complexity:** O(n * k * log(n * k) + m) where n = number of products, k = avg product length, m = searchWord length (sorting dominates)    
**💾 Space Complexity:** O(n * k * 26) for the Trie

---

<a id="17-design-search-autocomplete-system"></a>
## 17. Design Search Autocomplete System 🔥

**🎯 Problem:** [LeetCode 642 — Design Search Autocomplete System](https://leetcode.com/problems/design-search-autocomplete-system/) 🔒 Premium · **Related:** [LeetCode 1268 — Search Suggestions System](https://leetcode.com/problems/search-suggestions-system/) ([§16](#16-search-suggestions-system-autocomplete))

📖 **Problem Statement:** Build an autocomplete for a search box.
- The constructor gets past `sentences` and how many `times` each one was typed.
- `input(c)` is called once for each character the user types.
- If `c` is a letter or a space, return the **top 3** past sentences that start with everything typed so far.
- Rank by count, highest first. If two counts are equal, the smaller string in ASCII order comes first.
- If `c` is `'#'`, the sentence is finished. Save it (its count goes up by 1), clear the typed text, and return an empty list.

<img src="img/trie_autocomplete_google.png" alt="Search-box autocomplete — typing 'san f' lists the top past searches" width="450">

*This is the feature LC 642 asks you to build.*

**Examples:**
- **Input:** `sentences = ["i love you", "island", "iroman", "i love leetcode"]`, `times = [5, 3, 2, 2]`
- `input('i')` → `["i love you", "island", "i love leetcode"]`
- `input(' ')` → `["i love you", "i love leetcode"]`
- `input('a')` → `[]`
- `input('#')` → `[]` (saves `"i a"` with count 1)

> 🐢 **Brute force:** keep a `HashMap<String, Integer>`. On every key press, scan all N sentences with `startsWith`, then sort the matches. That is O(N × L) work per character, even when only a few sentences match.

> 🔑 **Key Insight:** This is §16 with two changes. Sentences are **ranked by count**, not by dictionary order, and the user can **add new sentences** with `'#'`. So you cannot pre-sort once. Store every sentence in a Trie with its count at the end node. Keep a pointer to the node for the text typed so far. Each new character moves that pointer one step. Then collect the sentences under that node and keep the best 3 with a size-3 heap.

#### 🔍 Dry Run

Trie built from the 4 sentences. Counts sit at the end nodes: `"i love you"`=5, `"island"`=3, `"iroman"`=2, `"i love leetcode"`=2.

| Typed | Pointer moves to | Sentences under that node (count) | Top 3 returned |
|:---:|:---|:---|:---|
| `i` | node `i` | i love you (5), island (3), iroman (2), i love leetcode (2) | i love you, island, i love leetcode |
| `i␣` | node `i␣` | i love you (5), i love leetcode (2) | i love you, i love leetcode |
| `i␣a` | `null` — no child `a` | — | `[]` |
| `#` | reset to root | saves `"i a"` with count 1 | `[]` |

> 📝 **Note:** `"i love leetcode"` beats `"iroman"` in row 1. Both have count 2, and `' '` (ASCII 32) is smaller than `'r'` (ASCII 114).

**Algorithm:**
1. **Constructor:** insert each sentence into the Trie and add its `times` to the count at its end node. Set the pointer to the root.
2. **`input(c)` with `c != '#'`:**
   - Append `c` to the typed text.
   - Move the pointer to its child for `c`. If the pointer is already `null`, or the child does not exist, the pointer becomes `null` and you return `[]`.
   - Otherwise, DFS the subtree under the pointer. Push every end node into a min-heap of size 3. When the heap grows to 4, remove its worst entry.
   - Empty the heap into a list, best first.
3. **`input('#')`:** insert the typed text with count +1. Clear the typed text. Reset the pointer to the root. Return `[]`.

```java
import java.util.*;

public class Test {
    static class TrieNode {
        Map<Character, TrieNode> children = new HashMap<>(); // letters and ' '
        int count = 0;          // times the sentence ending here was typed
        String sentence = null; // full sentence, stored at its end node
    }

    static class AutocompleteSystem {
        private final TrieNode root = new TrieNode();
        private final StringBuilder typed = new StringBuilder();
        private TrieNode curr; // node for the text typed so far; null = no match

        AutocompleteSystem(String[] sentences, int[] times) {
            for (int i = 0; i < sentences.length; i++) {
                add(sentences[i], times[i]);
            }
            curr = root;
        }

        List<String> input(char c) {
            if (c == '#') {
                add(typed.toString(), 1);
                typed.setLength(0);
                curr = root;
                return new ArrayList<>();
            }
            typed.append(c);
            if (curr != null) {
                curr = curr.children.get(c);
            }
            if (curr == null) {
                return new ArrayList<>(); // no saved sentence starts with this text
            }
            return top3(curr);
        }

        private void add(String s, int times) {
            TrieNode node = root;
            for (char ch : s.toCharArray()) {
                node = node.children.computeIfAbsent(ch, k -> new TrieNode());
            }
            node.sentence = s;
            node.count += times;
        }

        private List<String> top3(TrieNode start) {
            // Min-heap: the worst of the current top 3 is on top.
            // Worse = lower count; for equal counts, the larger string.
            PriorityQueue<TrieNode> heap = new PriorityQueue<>((a, b) -> {
                if (a.count != b.count) {
                    return a.count - b.count;
                }
                return b.sentence.compareTo(a.sentence);
            });
            collect(start, heap);
            LinkedList<String> result = new LinkedList<>();
            while (!heap.isEmpty()) {
                result.addFirst(heap.poll().sentence); // worst comes out first
            }
            return result;
        }

        private void collect(TrieNode node, PriorityQueue<TrieNode> heap) {
            if (node.sentence != null) {
                heap.offer(node);
                if (heap.size() > 3) {
                    heap.poll();
                }
            }
            for (TrieNode child : node.children.values()) {
                collect(child, heap);
            }
        }
    }

    public static void main(String[] args) {
        AutocompleteSystem ac = new AutocompleteSystem(
                new String[]{"i love you", "island", "iroman", "i love leetcode"},
                new int[]{5, 3, 2, 2});
        System.out.println(ac.input('i'));  // [i love you, island, i love leetcode]
        System.out.println(ac.input(' '));  // [i love you, i love leetcode]
        System.out.println(ac.input('a'));  // []
        System.out.println(ac.input('#'));  // []
        System.out.println(ac.input('i'));  // [i love you, island, i love leetcode]
        System.out.println(ac.input(' '));  // [i love you, i love leetcode, i a]
    }
}
```

**⚡ Time Complexity:** Constructor O(T), where T = total characters in all sentences. `input(c)` is O(1) to move the pointer, plus O(P + M log 3) for the top 3, where P = nodes under the prefix node and M = sentences under it. `'#'` is O(L) for a sentence of length L.  
**💾 Space Complexity:** O(T) for the Trie. A `HashMap` child map stores only the children that exist.

> 💡 **Tip:** The last line of `main` shows that `'#'` really saves the sentence. Now three sentences start with `"i "`: `"i love you"` (5), `"i love leetcode"` (2) and the new `"i a"` (1). All three are returned, highest count first.

> ⚠️ **Two common bugs:**
> - **Re-walking from the root on every key press.** It is still correct, but it costs O(length typed) per call. Keep the `curr` pointer instead.
> - **Not keeping the "dead" state.** After `"i a"` finds no node, `curr` stays `null`. Every later character must also return `[]` until `'#'`. If you reset `curr` to the root, `"i ab"` would wrongly match sentences that start with `"b"`.

<details>
<summary><b>💡 Insight: cache the top 3 at every node — the system-design version</b></summary>

The DFS above costs O(P) on every key press. For a short prefix like `"i"`, P can be most of the Trie.

**The fix:** store the current top 3 list **at every node**. `input(c)` then just reads `curr.top3`, which is O(1).

The cost moves to the write path. When `'#'` saves a sentence, walk its path from the root. At each node on the path, update that node's top 3 with the new count. Each update is O(k) for k = 3, so a save is O(L × k).

| | DFS on every key press (code above) | Top 3 cached per node |
|:---|:---|:---|
| `input(c)` | O(1) + O(P + M log 3) | O(1) |
| Save with `'#'` | O(L) | O(L × k) |
| Extra space | none | k sentences per node |
| Use when | interview coding round | read-heavy production systems |

Alex Xu chooses this design for a real search box. He caches the top k at every Trie node and calls the extra space "well worth it". See [Design a Search Autocomplete System — §3 The Trie and Top-k Caching](https://github.com/vikas9dev/system-design/blob/main/01_insider_guide_Alex_Xu/vol_1/ch13_design_search_autocomplete_system.md). In an interview, code the DFS version first. Then describe the cached version as the follow-up.

---

</details>
<br/>

---

<a id="18-maximum-xor-of-two-numbers-in-an-array"></a>
## 18. Maximum XOR of Two Numbers in an Array 🔥

**🎯 Problem:** [LeetCode 421 — Maximum XOR of Two Numbers in an Array](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) · **Related:** [LeetCode 1938 — Maximum Genetic Difference Query](https://leetcode.com/problems/maximum-genetic-difference-query/)

> 📺 **Video — Striver's Trie Series, watch in this order:** [L5. Bit PreRequisites for TRIE Problems](https://www.youtube.com/watch?v=5iyuU4hQFrw) → [L6. Maximum XOR of Two Numbers in an Array](https://www.youtube.com/watch?v=EIhAwfHubE8)

📖 **Problem Statement:** Given an integer array `nums`, return the maximum XOR of any two elements in the array.

**Examples:**
- **Input:** `nums = [3, 10, 5, 25, 2, 8]`
  **Output:** `28` (5 XOR 25 = 28)

> 🐢 **Brute force:** XOR every pair and keep the maximum — O(n²). Too slow for n = 2 × 10⁵.

#### 🧮 Bit Basics (needed for every binary Trie)

| Task | Code | Example |
|:---|:---|:---|
| Read bit `i` of `num` | `(num >> i) & 1` | `5 = 101`, bit 2 → `(5 >> 2) & 1 = 1` |
| Set bit `i` in `ans` | `ans \|= (1 << i)` | `0 \| (1 << 4) = 16` |
| Flip a bit (0 ↔ 1) | `1 - bit` or `bit ^ 1` | `1 - 0 = 1` |
| XOR of two bits | same bits → 0, different bits → 1 | `1 ^ 1 = 0`, `1 ^ 0 = 1` |

- **Why look for the opposite bit:** XOR gives 1 only when the two bits differ. So at each level you try to go to the child with the other bit.
- **Why start from the highest bit:** bit `i` is worth `2^i`. That is more than all lower bits together (`2^i - 1`). So winning a higher bit always beats anything the lower bits can add.
- **Why 32 levels:** an `int` has 32 bits. Every number is stored with the same length, so all paths have the same depth.

> 🔑 **Key Insight:** Build a bitwise Trie. It stores the binary form (32 bits) of each number. For each number, walk the Trie greedily. At each level, choose the opposite bit to maximize XOR. This reduces O(n^2) brute force to O(32n).

#### 🔍 Dry Run

Numbers: `[3, 10, 5, 25]` (binary: `00011, 01010, 00101, 11001`)

For num = 5 (`00101`), finding max XOR partner:

| Bit Position | Bit of 5 | Want | Child for "want" exists? | Go to | XOR Bit |
|:---:|:---:|:---:|:---|:---:|:---:|
| 31…5 | 0 | 1 | No — every number has 0 here | 0 | 0 |
| 4 | 0 | 1 | Yes — only 25 has a 1 here | 1 | **1** |
| 3 | 0 | 1 | Yes (25) | 1 | **1** |
| 2 | 1 | 0 | Yes (25) | 0 | **1** |
| 1 | 0 | 1 | No — only 0 (25) | 0 | 0 |
| 0 | 1 | 0 | No — only 1 (25) | 1 | 0 |

XOR = 5 ^ 25 = 28 = `11100`

> 📝 **Note:** After bit 4, the path holds only 25, so every later step just follows 25's bits. The greedy choice at the highest bit is safe. A 1 at bit 4 (16) is worth more than all lower bits together (8 + 4 + 2 + 1 = 15).

**Algorithm:**
1. Build a binary Trie. Insert the 32-bit form of each number, from MSB (most significant bit) to LSB (least significant bit).
2. For each number, walk the Trie greedily. At each bit position, prefer the opposite bit to maximize XOR. If the opposite child does not exist, follow the same-bit child.
3. Track the maximum XOR value across all numbers.

```java
public class Test {
    static class TrieNode {
        TrieNode[] children = new TrieNode[2]; // 0 and 1
    }

    static TrieNode root;

    static void insert(int num) {
        TrieNode curr = root;
        for (int i = 31; i >= 0; i--) {
            int bit = (num >> i) & 1;
            if (curr.children[bit] == null)
                curr.children[bit] = new TrieNode();
            curr = curr.children[bit];
        }
    }

    static int findMaxXor(int num) {
        TrieNode curr = root;
        int maxXor = 0;
        for (int i = 31; i >= 0; i--) {
            int bit = (num >> i) & 1;
            int oppBit = 1 - bit;
            if (curr.children[oppBit] != null) {
                maxXor |= (1 << i);
                curr = curr.children[oppBit];
            } else {
                curr = curr.children[bit];
            }
        }
        return maxXor;
    }

    public static int findMaximumXOR(int[] nums) {
        root = new TrieNode();
        int max = 0;
        for (int num : nums) insert(num);
        for (int num : nums) max = Math.max(max, findMaxXor(num));
        return max;
    }

    public static void main(String[] args) {
        int[] nums1 = {3, 10, 5, 25, 2, 8};
        System.out.println(findMaximumXOR(nums1)); // 28

        int[] nums2 = {14, 70, 53, 83, 49, 91, 36, 80, 92, 51, 66, 70};
        System.out.println(findMaximumXOR(nums2)); // 127
    }
}
```

**⚡ Time Complexity:** O(32 * n) = O(n) where n = number of elements    
**💾 Space Complexity:** O(32 * n * 2) = O(n) for the binary Trie

---

<a id="19-maximum-xor-with-an-element-from-array"></a>
## 19. Maximum XOR With an Element From Array 🔥

**🎯 Problem:** [LeetCode 1707 — Maximum XOR With an Element From Array](https://leetcode.com/problems/maximum-xor-with-an-element-from-array/) · **Related:** [LeetCode 421 — Maximum XOR of Two Numbers](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) ([§18](#18-maximum-xor-of-two-numbers-in-an-array))

> 📺 **Video — Striver's Trie Series:** [L7. Maximum XOR With an Element From Array | Queries](https://www.youtube.com/watch?v=Q8LhG9Pi5KM)

📖 **Problem Statement:** You get an array `nums` and a list of `queries`. Each query is `[x, m]`. For each query, return the maximum of `x XOR nums[j]`, using only the numbers with `nums[j] <= m`. If no number is `<= m`, return `-1`.

**Examples:**
- **Input:** `nums = [0, 1, 2, 3, 4]`, `queries = [[3, 1], [1, 3], [5, 6]]`
  **Output:** `[3, 3, 7]`
- **Input:** `nums = [5, 2, 4, 6, 6, 3]`, `queries = [[12, 4], [8, 1], [6, 3]]`
  **Output:** `[15, -1, 5]`

> 🐢 **Brute force:** For each query, scan all of `nums` — O(n × q). With n = q = 10⁵ that is 10¹⁰ steps.

> 🔑 **Key Insight:** §18 already finds the best XOR partner in O(32). The new part is the limit `m`: each query may use only the numbers `<= m`. Answer the queries **offline**, which means in a different order than they were given:
> - Sort `nums`, and sort the queries by `m`.
> - Before each query, insert every number that is `<= m` and not yet inserted. The Trie then holds exactly the allowed numbers.
> - Run the §18 greedy walk. Save the answer at the query's **original** index.
>
> `m` only grows in sorted order, so each number is inserted once.

#### 🔍 Dry Run

`nums = [0, 1, 2, 3, 4]` (already sorted), queries sorted by `m`:

| Query (original index) | `m` | Numbers inserted now | Trie holds | Best partner for `x` | Answer |
|:---|:---:|:---|:---|:---|:---:|
| `[3, 1]` (0) | 1 | 0, 1 | {0, 1} | 3 ^ 0 = **3** (3 ^ 1 = 2) | 3 |
| `[1, 3]` (1) | 3 | 2, 3 | {0, 1, 2, 3} | 1 ^ 2 = **3** (1 ^ 3 = 2, 1 ^ 0 = 1) | 3 |
| `[5, 6]` (2) | 6 | 4 | {0, 1, 2, 3, 4} | 5 ^ 2 = **7** (5 ^ 3 = 6, 5 ^ 4 = 1) | 7 |

In the second example, query `[8, 1]` has `m = 1`. The smallest number is 2, so nothing is inserted and the answer is **-1**.

**Algorithm:**
1. Sort `nums` in ascending order
2. Make an array of query indices `0..q-1`. Sort it by each query's `m`
3. Keep a pointer `j` into `nums`. For each query in sorted order, insert `nums[j]` and move `j` forward while `nums[j] <= m`
4. If `j == 0`, no number is allowed → answer `-1`. Otherwise answer `findMaxXor(x)` from §18
5. Write the answer to `ans[originalIndex]`

```java
import java.util.*;

public class Test {
    static class TrieNode {
        TrieNode[] children = new TrieNode[2]; // 0 and 1
    }

    static TrieNode root;

    static void insert(int num) {
        TrieNode curr = root;
        for (int i = 31; i >= 0; i--) {
            int bit = (num >> i) & 1;
            if (curr.children[bit] == null)
                curr.children[bit] = new TrieNode();
            curr = curr.children[bit];
        }
    }

    static int findMaxXor(int num) {
        TrieNode curr = root;
        int maxXor = 0;
        for (int i = 31; i >= 0; i--) {
            int bit = (num >> i) & 1;
            int oppBit = 1 - bit;
            if (curr.children[oppBit] != null) {
                maxXor |= (1 << i);
                curr = curr.children[oppBit];
            } else {
                curr = curr.children[bit];
            }
        }
        return maxXor;
    }

    public static int[] maximizeXor(int[] nums, int[][] queries) {
        root = new TrieNode();
        Arrays.sort(nums);

        // Sort query indices by m, so each answer still goes to its own slot
        Integer[] order = new Integer[queries.length];
        for (int i = 0; i < order.length; i++) order[i] = i;
        Arrays.sort(order, (a, b) -> Integer.compare(queries[a][1], queries[b][1]));

        int[] ans = new int[queries.length];
        int j = 0; // next number in nums to insert
        for (int q : order) {
            int x = queries[q][0], m = queries[q][1];
            while (j < nums.length && nums[j] <= m) {
                insert(nums[j]);
                j++;
            }
            ans[q] = (j == 0) ? -1 : findMaxXor(x); // j == 0: no number is <= m
        }
        return ans;
    }

    public static void main(String[] args) {
        int[] nums1 = {0, 1, 2, 3, 4};
        int[][] q1 = {{3, 1}, {1, 3}, {5, 6}};
        System.out.println(Arrays.toString(maximizeXor(nums1, q1))); // [3, 3, 7]

        int[] nums2 = {5, 2, 4, 6, 6, 3};
        int[][] q2 = {{12, 4}, {8, 1}, {6, 3}};
        System.out.println(Arrays.toString(maximizeXor(nums2, q2))); // [15, -1, 5]
    }
}
```

**⚡ Time Complexity:** O(n log n + q log q + 32 × (n + q)) — the two sorts, then one insert per number and one walk per query  
**💾 Space Complexity:** O(32 × n) for the binary Trie, plus O(q) for the sorted indices

<details>
<summary><b>💡 Insight: answering the queries online (in the given order)</b></summary>

Sometimes the queries must be answered in the order they come. For example, numbers may be added between queries. Then you cannot sort the queries.

Instead, store the **smallest number below each node** (`minVal`). Insert all numbers first. During the greedy walk, take the opposite-bit child only if its `minVal <= m`. If not, take the same-bit child. If that child's `minVal` is also `> m`, the answer is `-1`.

This answers each query in O(32) without sorting. It needs one extra `int` per node.

---

</details>
<br/>

> 💡 **Tip:** "Sort the queries by their limit, then add items as the limit grows" is a general pattern. It also appears with a DSU (Disjoint Set Union) in LC 1697 (Checking Existence of Edge Length Limited Paths) and with a heap in LC 1851 (Minimum Interval to Include Each Query).

---

<a id="20-word-break"></a>
## 20. Word Break 🔥🔥

**🎯 Problem:** [LeetCode 139 — Word Break](https://leetcode.com/problems/word-break/) · **Related:** [LeetCode 140 — Word Break II](https://leetcode.com/problems/word-break-ii/)

📖 **Problem Statement:** You get a string `s` and a dictionary of strings `wordDict`. Return `true` if you can split `s` into a space-separated sequence of one or more dictionary words.

**Examples:**
- **Input:** `s = "leetcode", wordDict = ["leet", "code"]`
  **Output:** `true` (segmented as "leet code")
- **Input:** `s = "catsandog", wordDict = ["cats", "dog", "sand", "and", "cat"]`
  **Output:** `false`

> 🐢 **Brute force:** plain DP with a `HashSet`. For each end `i`, try every start `j < i` and check `s.substring(j, i)` in the set. That is O(n²) checks, and each substring costs O(n), so O(n³). The Trie walk removes the substring cost and stops early when no word continues.

> 🔑 **Key Insight:** Combine a Trie with dynamic programming.
> - Build a Trie from the dictionary.
> - Use a `dp[i]` array. `dp[i] = true` means you can split `s[0..i-1]` into words.
> - For each position `i` where `dp[i]` is true, walk the Trie from `s[i]` to find all matching words. For each match, set `dp[i + word_length] = true`.

#### 🔍 Dry Run

`s = "leetcode"`, `wordDict = ["leet", "code"]`

| i | dp[i] | Trie Match from s[i..] | Set dp[?] |
|:---:|:---:|:---|:---:|
| 0 | true (base) | "leet" matches (length 4) | dp[4] = true |
| 1 | false | — | — |
| 2 | false | — | — |
| 3 | false | — | — |
| 4 | true | "code" matches (length 4) | dp[8] = true |
| 5-7 | false | — | — |
| 8 | **true** | — | Answer: true |

**Algorithm:**
1. Build a Trie from all dictionary words.
2. Create a boolean `dp` array of size `n+1`. `dp[i] = true` means you can split `s[0..i-1]` into words. Set `dp[0] = true` (empty prefix).
3. For each position `i` where `dp[i]` is true, walk the Trie from `s[i]` onwards. When you reach an `isEnd` node at position `j`, set `dp[j+1] = true`.
4. Return `dp[n]`. It tells you whether you can split the whole string.

```java
import java.util.*;

public class Test {
    static class TrieNode {
        TrieNode[] children = new TrieNode[26];
        boolean isEnd = false;
    }

    public static boolean wordBreak(String s, List<String> wordDict) {
        // Build Trie
        TrieNode root = new TrieNode();
        for (String word : wordDict) {
            TrieNode curr = root;
            for (char c : word.toCharArray()) {
                int idx = c - 'a';
                if (curr.children[idx] == null)
                    curr.children[idx] = new TrieNode();
                curr = curr.children[idx];
            }
            curr.isEnd = true;
        }

        // DP
        int n = s.length();
        boolean[] dp = new boolean[n + 1];
        dp[0] = true;

        for (int i = 0; i < n; i++) {
            if (!dp[i]) continue;
            TrieNode curr = root;
            for (int j = i; j < n; j++) {
                int idx = s.charAt(j) - 'a';
                if (curr.children[idx] == null) break;
                curr = curr.children[idx];
                if (curr.isEnd) dp[j + 1] = true;
            }
        }
        return dp[n];
    }

    public static void main(String[] args) {
        System.out.println(wordBreak("leetcode", Arrays.asList("leet", "code")));         // true
        System.out.println(wordBreak("applepenapple", Arrays.asList("apple", "pen")));    // true
        System.out.println(wordBreak("catsandog", Arrays.asList("cats", "dog", "sand", "and", "cat"))); // false
    }
}
```

**⚡ Time Complexity:** O(n^2 + D) where n = length of s, D = total characters in dictionary    
**💾 Space Complexity:** O(n + D * 26) for dp array and Trie

---

<a id="21-shortest-unique-prefix-for-every-word"></a>
## 21. Shortest Unique Prefix for Every Word ⚡

**🎯 Problem:** [GFG — Shortest Unique Prefix](https://www.geeksforgeeks.org/problems/shortest-unique-prefix-for-every-word/1) · **Related:** [LeetCode 14 — Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/)

📖 **Problem Statement:** You get an array of words. For each word, find its shortest unique prefix. A unique prefix belongs to only that word and to no other word in the list.

**Examples:**
- **Input:** `["zebra", "dog", "duck", "dove"]`
  **Output:** `["z", "dog", "du", "dov"]`

> 🔑 **Key Insight:** Build a Trie with a frequency counter at each node. The counter says how many words pass through that node. The shortest unique prefix of a word ends at the first node where the frequency is 1.

#### 🔍 Dry Run

Words: `["zebra", "dog", "duck", "dove"]`

| Node Path | Frequency | Unique for |
|:---:|:---:|:---|
| z | 1 | "zebra" → prefix = "z" |
| d | 3 | — (dog, duck, dove) |
| d → o | 2 | — (dog, dove) |
| d → o → g | 1 | "dog" → prefix = "dog" |
| d → o → v | 1 | "dove" → prefix = "dov" |
| d → u | 1 | "duck" → prefix = "du" |

**Algorithm:**
1. Build a Trie where each node has a `freq` counter. During insertion, add 1 to it each time a word passes through that node.
2. For each word, walk the Trie and collect characters. Stop at the first node with `freq == 1`. Only this word passes through that node, so the prefix is unique.
3. Return the collected prefix for each word.

```java
public class Test {
    static class TrieNode {
        TrieNode[] children = new TrieNode[26];
        int freq = 0;
    }

    static TrieNode root;

    static void insert(String word) {
        TrieNode curr = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (curr.children[idx] == null)
                curr.children[idx] = new TrieNode();
            curr = curr.children[idx];
            curr.freq++;
        }
    }

    static String getShortestUniquePrefix(String word) {
        TrieNode curr = root;
        StringBuilder sb = new StringBuilder();
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            curr = curr.children[idx];
            sb.append(c);
            if (curr.freq == 1) return sb.toString();
        }
        return sb.toString();
    }

    static String[] shortestUniquePrefixes(String[] words) {
        root = new TrieNode();
        for (String w : words) insert(w);
        String[] result = new String[words.length];
        for (int i = 0; i < words.length; i++)
            result[i] = getShortestUniquePrefix(words[i]);
        return result;
    }

    public static void main(String[] args) {
        String[] words = {"zebra", "dog", "duck", "dove"};
        String[] res = shortestUniquePrefixes(words);
        for (String s : res) System.out.print(s + " ");
        // Output: z dog du dov
    }
}
```

**⚡ Time Complexity:** O(S) where S = sum of all characters in all words    
**💾 Space Complexity:** O(S * 26) for the Trie

---

# 🔴 Advanced Trie Applications

---

<a id="22-word-search-ii"></a>
## 22. Word Search II 🔥🔥

**🎯 Problem:** [LeetCode 212 — Word Search II](https://leetcode.com/problems/word-search-ii/) · **Related:** [LeetCode 79 — Word Search](https://leetcode.com/problems/word-search/)

📖 **Problem Statement:** You get an `m x n` board of characters and a list of words. Return all words that you can find on the board. You build each word from letters of cells that are next to each other, one after another (horizontally or vertically). You cannot use the same cell more than once in one word.

**Examples:**
- **Input:** `board = [["o","a","a","n"],["e","t","a","e"],["i","h","k","r"],["i","f","l","v"]], words = ["oath","pea","eat","rain"]`
  **Output:** `["eat", "oath"]`

> 🐢 **Brute force:** run LC 79 Word Search once for each word — O(W × m × n × 4^L). Words that share a prefix repeat the same board walk many times.

> 🔑 **Key Insight:** Build a Trie from all target words. Then run DFS from every cell on the board. At each cell, move one step forward in the Trie. This avoids repeated searching. You do not run a separate DFS for each word. Instead, you search for all words at the same time. Prune branches by removing found words from the Trie, so you do not get duplicates.

**Algorithm:**
1. Build a Trie from all target words. Store the complete word at each end node
2. From every cell on the board, start a DFS that walks the Trie at the same time. Continue only if the current character has a matching Trie child
3. When you reach a Trie node with a stored word, add the word to the result. Then set the word to `null` to avoid duplicates
4. Mark cells as visited during DFS (using `'#'`). Restore them when you backtrack

```java
import java.util.*;

public class Test {
    static class TrieNode {
        TrieNode[] children = new TrieNode[26];
        String word = null; // store complete word at end node
    }

    static int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};

    public static List<String> findWords(char[][] board, String[] words) {
        // Build Trie
        TrieNode root = new TrieNode();
        for (String w : words) {
            TrieNode curr = root;
            for (char c : w.toCharArray()) {
                int idx = c - 'a';
                if (curr.children[idx] == null)
                    curr.children[idx] = new TrieNode();
                curr = curr.children[idx];
            }
            curr.word = w;
        }

        List<String> result = new ArrayList<>();
        int m = board.length, n = board[0].length;

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                int idx = board[i][j] - 'a';
                if (root.children[idx] != null)
                    dfs(board, i, j, root, result);
            }
        }
        return result;
    }

    static void dfs(char[][] board, int r, int c, TrieNode node, List<String> result) {
        char ch = board[r][c];
        if (ch == '#' || node.children[ch - 'a'] == null) return;

        node = node.children[ch - 'a'];

        if (node.word != null) {
            result.add(node.word);
            node.word = null; // avoid duplicates
        }

        board[r][c] = '#'; // mark visited
        for (int[] d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < board.length && nc >= 0 && nc < board[0].length)
                dfs(board, nr, nc, node, result);
        }
        board[r][c] = ch; // restore

        // Optimization: prune empty branches
        // (optional but improves performance significantly)
    }

    public static void main(String[] args) {
        char[][] board = {
            {'o','a','a','n'},
            {'e','t','a','e'},
            {'i','h','k','r'},
            {'i','f','l','v'}
        };
        String[] words = {"oath", "pea", "eat", "rain"};
        System.out.println(findWords(board, words)); // [oath, eat]
    }
}
```

**⚡ Time Complexity:** O(m * n * 4^L + W * L) where m*n = board size, L = max word length, W = number of words    
**💾 Space Complexity:** O(W * L * 26) for the Trie + O(L) recursion stack

<details>
<summary><b>⚠️ TLE Fix: prune empty Trie branches after collecting each word</b></summary>

Setting `node.word = null` stops duplicate results. But DFS runs that start from later board cells still visit that subtree, which is now useless. The key optimization is to also **remove childless Trie nodes** after you find a word. Then future DFS runs stop at that point. They do not go down into a branch that has no words left.

To do this, return the node from `dfs`. Set the parent's reference to null when the child has no words left:

```java
static TrieNode dfs(char[][] board, int r, int c, TrieNode node, List<String> result) {
    char ch = board[r][c];
    if (ch == '#' || node.children[ch - 'a'] == null) return node;

    TrieNode child = node.children[ch - 'a'];
    if (child.word != null) {
        result.add(child.word);
        child.word = null;
    }

    board[r][c] = '#';
    for (int[] d : dirs) {
        int nr = r + d[0], nc = c + d[1];
        if (nr >= 0 && nr < board.length && nc >= 0 && nc < board[0].length)
            dfs(board, nr, nc, child, result);
    }
    board[r][c] = ch;

    // Prune: if child has no more words beneath it, detach from parent
    if (child.word == null) {
        boolean hasChild = false;
        for (TrieNode t : child.children) if (t != null) { hasChild = true; break; }
        if (!hasChild) node.children[ch - 'a'] = null;
    }
    return node;
}
```

On typical inputs, words are found early and branches become empty. On such inputs, this prune moves the real runtime from O(m × n × 4^L) toward O(m × n × L).

---

</details>
<br/>

---

# 💤 Low Priority — Read Last

> These two are rarely asked in interviews. Do them only after every section above is 🟢.

---

<a id="23-palindrome-pairs"></a>
## 23. Palindrome Pairs 💤

**🎯 Problem:** [LeetCode 336 — Palindrome Pairs](https://leetcode.com/problems/palindrome-pairs/) · **Related:** [LeetCode 5 — Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/)

📖 **Problem Statement:** You get a list of unique words. Return all pairs of distinct indices `(i, j)` where `words[i] + words[j]` forms a palindrome.

**Examples:**
- **Input:** `["abcd", "dcba", "lls", "s", "sssll"]`
  **Output:** `[[0,1], [1,0], [3,2], [2,4]]` — "abcddcba", "dcbaabcd", "slls", "llssssll"

> 🔑 **Key Insight:** Build a Trie of reversed words. For each word, traverse the Trie. At each node, check two things:
> 1. We matched a complete reversed word, and the remaining suffix of our word is a palindrome. Then we found a pair.
> 2. We used up our entire word. Then check if any remaining path in the Trie forms a palindrome.
>
> This covers all three cases: equal length, word shorter, word longer.

**Algorithm:**
1. Insert every word **reversed** into a Trie. During insertion, check at each node: is the rest of the reversed word (the part not yet inserted) a palindrome? If yes, record the word index in that node's `palindromeSuffixes` list
2. For each word, traverse the Trie (forward). A reversed word may end in the middle of the traversal. If the remaining suffix of the current word is a palindrome, record the pair
3. After you traverse the whole word, look at the current Trie node's `palindromeSuffixes` list. It holds reversed words whose remaining parts are palindromes. These form valid pairs

```java
import java.util.*;

public class Test {
    static class TrieNode {
        TrieNode[] children = new TrieNode[26];
        int wordIdx = -1; // index of word ending here
        List<Integer> palindromeSuffixes = new ArrayList<>();
    }

    public static List<List<Integer>> palindromePairs(String[] words) {
        TrieNode root = new TrieNode();
        // Insert reversed words
        for (int i = 0; i < words.length; i++) {
            TrieNode curr = root;
            String rev = new StringBuilder(words[i]).reverse().toString();
            for (int j = 0; j < rev.length(); j++) {
                // If remaining suffix of reversed word is palindrome
                if (isPalindrome(rev, j, rev.length() - 1))
                    curr.palindromeSuffixes.add(i);
                int idx = rev.charAt(j) - 'a';
                if (curr.children[idx] == null)
                    curr.children[idx] = new TrieNode();
                curr = curr.children[idx];
            }
            curr.palindromeSuffixes.add(i);
            curr.wordIdx = i;
        }

        List<List<Integer>> result = new ArrayList<>();
        for (int i = 0; i < words.length; i++) {
            TrieNode curr = root;
            String word = words[i];
            for (int j = 0; j < word.length(); j++) {
                // Case: reversed word ends here, remaining suffix of word is palindrome
                if (curr.wordIdx >= 0 && curr.wordIdx != i
                    && isPalindrome(word, j, word.length() - 1)) {
                    result.add(Arrays.asList(i, curr.wordIdx));
                }
                int idx = word.charAt(j) - 'a';
                if (curr.children[idx] == null) { curr = null; break; }
                curr = curr.children[idx];
            }
            if (curr != null) {
                for (int pIdx : curr.palindromeSuffixes) {
                    if (pIdx != i)
                        result.add(Arrays.asList(i, pIdx));
                }
            }
        }
        return result;
    }

    static boolean isPalindrome(String s, int lo, int hi) {
        while (lo < hi) {
            if (s.charAt(lo++) != s.charAt(hi--)) return false;
        }
        return true;
    }

    public static void main(String[] args) {
        String[] words = {"abcd", "dcba", "lls", "s", "sssll"};
        System.out.println(palindromePairs(words));
        // [[0, 1], [1, 0], [2, 4], [3, 2]]  (any order is accepted)
    }
}
```

**⚡ Time Complexity:** O(n * k^2) where n = number of words, k = average word length (palindrome checks per word)    
**💾 Space Complexity:** O(n * k * 26) for the Trie

---

<a id="24-stream-of-characters"></a>
## 24. Stream of Characters 💤

**🎯 Problem:** [LeetCode 1032 — Stream of Characters](https://leetcode.com/problems/stream-of-characters/) · **Related:** [LeetCode 211 — Design Add and Search Words](https://leetcode.com/problems/design-add-and-search-words-data-structure/)

📖 **Problem Statement:** Design a `StreamChecker` class. It gets a list of words. Characters then arrive one by one as queries in a stream. For each query, return `true` if any suffix of the characters queried so far forms a word in the given list.

**Examples:**
- **Input:** `words = ["cd","f","kl"], queries = ['a','b','c','d','e','f','g','h','i','j','k','l']`
  **Output:** `[false,false,false,true,false,true,false,false,false,false,false,true]`

> 🔑 **Key Insight:** Build a Trie of reversed words. Keep a buffer of queried characters. For each new character, traverse the Trie from the end of the buffer, going backwards. If you reach an `isEnd` node, a suffix matches. This way you do not check every possible start position of a suffix.

**Algorithm:**
1. Insert all words **reversed** into a Trie
2. Keep a stream buffer that collects the queried characters
3. For each new character, traverse the Trie. Start from the most recent character and go backwards through the buffer:
   - If you reach an `isEnd` node, a suffix of the stream matches a dictionary word. Return `true`
   - If the path breaks, return `false`

```java
import java.util.*;

public class Test {
    static class TrieNode {
        TrieNode[] children = new TrieNode[26];
        boolean isEnd = false;
    }

    static class StreamChecker {
        TrieNode root;
        StringBuilder stream;

        StreamChecker(String[] words) {
            root = new TrieNode();
            stream = new StringBuilder();

            // Insert reversed words
            for (String word : words) {
                TrieNode curr = root;
                for (int i = word.length() - 1; i >= 0; i--) {
                    int idx = word.charAt(i) - 'a';
                    if (curr.children[idx] == null)
                        curr.children[idx] = new TrieNode();
                    curr = curr.children[idx];
                }
                curr.isEnd = true;
            }
        }

        boolean query(char letter) {
            stream.append(letter);
            TrieNode curr = root;
            // Traverse stream from end to start
            for (int i = stream.length() - 1; i >= 0; i--) {
                int idx = stream.charAt(i) - 'a';
                if (curr.children[idx] == null) return false;
                curr = curr.children[idx];
                if (curr.isEnd) return true;
            }
            return false;
        }
    }

    public static void main(String[] args) {
        StreamChecker sc = new StreamChecker(new String[]{"cd", "f", "kl"});
        char[] queries = {'a','b','c','d','e','f','g','h','i','j','k','l'};
        for (char c : queries) {
            System.out.print(sc.query(c) + " ");
        }
        // false false false true false true false false false false false true
    }
}
```

**⚡ Time Complexity:** O(W * L) to build Trie; O(L) per query where L = max word length    
**💾 Space Complexity:** O(W * L * 26) for the Trie + O(Q) for the stream buffer where Q = total queries

<details>
<summary><b>💡 Insight: when to use reversed Trie vs forward Trie</b></summary>

**Forward Trie** (default): insert words normally. Use it when the query arrives left-to-right and you want prefix matching. The question is: "does any inserted word start with this prefix?"

**Reversed Trie**: insert every word reversed. Use it when the query arrives right-to-left (new characters are added at the end of a stream) and you want suffix matching. The question is: "does any inserted word appear as a suffix of what I've seen so far?"

| Problem Pattern | Trie Direction | Why |
|:---|:---:|:---|
| Autocomplete / `startsWith` | Forward | Query prefix walks left → right, matching the natural insert direction |
| Stream suffix matching (LC 1032) | Reversed | Latest char appended at the right end of the stream; reversed Trie maps it to a root-level lookup |
| Palindrome Pairs (LC 336) | Reversed | Need to match reversed `words[j]` against a forward prefix of `words[i]`; inserting reversed words enables this in one Trie walk |
| XOR maximization (LC 421) | Binary MSB→LSB | Not a character Trie — stores integer bits from most significant to least significant for greedy XOR maximization |

**Decision rule:** if new characters arrive at the right end of a growing sequence, build a reversed Trie. Then the latest character always maps to a root-level lookup. You do not need a walk down to a deep leaf.

---

</details>
<br/>

---

<a id="25-quick-reference--all-practice-problems"></a>
## 25. Quick Reference — All Practice Problems 💤

> 🗂️ One list of every **LeetCode** and **GeeksforGeeks** problem used in this document. It is grouped by topic, with difficulty and relevance.

### 🟢 Basic Trie Operations

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 8 | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/) | LC | 🟡 Medium | [§8 Implement Trie](#8-implement-trie-prefix-tree) | 🔥🔥 |
| 9 | [Implement Trie II (Prefix Tree) 🔒](https://leetcode.com/problems/implement-trie-ii-prefix-tree/) | LC | 🟡 Medium | [§9 Implement Trie II](#9-implement-trie-ii-count-words-and-prefixes) | 🔥 |
| 10 | [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/) | LC | 🟢 Easy | [§10 Longest Common Prefix](#10-longest-common-prefix) | 🔥 |
| 11 | [Count Distinct Substrings](https://www.geeksforgeeks.org/problems/count-of-distinct-substrings/1) | GFG | 🟡 Medium | [§11 Count Distinct Substrings](#11-count-distinct-substrings) | 🔥 |

### 🔵 Word Search and Dictionary

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 12 | [Design Add and Search Words](https://leetcode.com/problems/design-add-and-search-words-data-structure/) | LC | 🟡 Medium | [§12 Add and Search Words](#12-design-add-and-search-words-data-structure) | 🔥🔥 |
| 13 | [Replace Words](https://leetcode.com/problems/replace-words/) | LC | 🟡 Medium | [§13 Replace Words](#13-replace-words) | ⚡ |
| 14 | [Map Sum Pairs](https://leetcode.com/problems/map-sum-pairs/) | LC | 🟡 Medium | [§14 Map Sum Pairs](#14-map-sum-pairs) | ⚡ |

### 🟡 Prefix-Based Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 15 | [Longest Word in Dictionary](https://leetcode.com/problems/longest-word-in-dictionary/) | LC | 🟡 Medium | [§15 Longest Word](#15-longest-word-in-dictionary) | ⚡ |
| 16 | [Search Suggestions System](https://leetcode.com/problems/search-suggestions-system/) | LC | 🟡 Medium | [§16 Search Suggestions](#16-search-suggestions-system-autocomplete) | 🔥🔥 |
| 17 | [Design Search Autocomplete System 🔒](https://leetcode.com/problems/design-search-autocomplete-system/) | LC | 🔴 Hard | [§17 Autocomplete System](#17-design-search-autocomplete-system) | 🔥 |
| 18 | [Maximum XOR of Two Numbers](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) | LC | 🟡 Medium | [§18 Maximum XOR](#18-maximum-xor-of-two-numbers-in-an-array) | 🔥 |
| 19 | [Maximum XOR With an Element From Array](https://leetcode.com/problems/maximum-xor-with-an-element-from-array/) | LC | 🔴 Hard | [§19 Max XOR With Limit](#19-maximum-xor-with-an-element-from-array) | 🔥 |
| 20 | [Word Break](https://leetcode.com/problems/word-break/) | LC | 🟡 Medium | [§20 Word Break](#20-word-break) | 🔥🔥 |
| 21 | [Shortest Unique Prefix](https://www.geeksforgeeks.org/problems/shortest-unique-prefix-for-every-word/1) | GFG | 🟡 Medium | [§21 Shortest Unique Prefix](#21-shortest-unique-prefix-for-every-word) | ⚡ |

### 🔴 Advanced Trie Applications

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 22 | [Word Search II](https://leetcode.com/problems/word-search-ii/) | LC | 🔴 Hard | [§22 Word Search II](#22-word-search-ii) | 🔥🔥 |

### 💤 Low Priority — Read Last

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 23 | [Palindrome Pairs](https://leetcode.com/problems/palindrome-pairs/) | LC | 🔴 Hard | [§23 Palindrome Pairs](#23-palindrome-pairs) | 💤 |
| 24 | [Stream of Characters](https://leetcode.com/problems/stream-of-characters/) | LC | 🔴 Hard | [§24 Stream of Characters](#24-stream-of-characters) | 💤 |

---

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  :  1 problem   ██░░░░░░░░░░░░░░░░░░░░░░░░  ( 6%)
🟡 Medium        : 11 problems  █████████████████░░░░░░░░░  (65%)
🔴 Hard          :  5 problems  ████████░░░░░░░░░░░░░░░░░░  (29%)
─────────────────────────────
📌 Total         : 17 problems
🔗 LeetCode      : 15 problems
🔗 GeeksforGeeks :  2 problems
```

> 💡 **Tip:** Start with 🟢 Easy problems to build the basics. Then move on to 🟡 Medium. The 🔴 Hard problems are often asked in **FAANG** interviews.

---

<a id="26-section-coverage-tracker"></a>