# 🔤 String

> 🎯 **String manipulations and pattern searching:** character frequency, anagrams, reversing words, naive pattern matching, rolling hash (Rabin-Karp), and prefix-suffix matching (KMP)

---

---

## 1. 📑 Table of Contents 💤

#### 📚 String Theory
- [2. 📚 Methods of String 🔥](#2-methods-of-string)

#### 🟡 Basic Problems
- [3. Frequency of Characters 🔥](#3-frequency-of-characters)
- [4. Check if a string is a subsequence of other 🔥](#4-check-if-a-string-is-a-subsequence-of-other)
  - [↳ Also Solvable as DP — Sequence Pattern Matching](#also-solvable-as-dp-sequence-pattern-matching)
  - [↳ 4.a LC 524 — Longest Word in Dictionary through Deleting ⚡](#4a-lc-524-longest-word-in-dictionary-through-deleting)
- [5. Check for Anagram 🔥🔥](#5-check-for-anagram)
- [6. Leftmost Repeating Character ⚡](#6-leftmost-repeating-character)
- [7. Leftmost Non-repeating element ⚡](#7-leftmost-non-repeating-element)
- [8. Reverse Words in a String 🔥🔥](#8-reverse-words-in-a-string)
  - [↳ 8.a LC 151 — Reverse Words in a String (space-delimited) 🔥🔥](#8a-lc-151-reverse-words-in-a-string)
  - [↳ 8.b GFG — Reverse Words (dot-delimited) ⚡](#8b-gfg-reverse-words-dot-delimited)

#### 🔥 Core Interview Problems
- [9. Check if Strings are Rotations 🔥](#9-check-if-strings-are-rotations)
- [10. Palindromic Substrings 🔥](#10-palindromic-substrings)
- [11. Longest Palindromic Substring — LC 5 🔥🔥](#11-longest-palindromic-substring)
- [12. Encode and Decode Strings 🔥](#12-encode-and-decode-strings)

#### 🔵 Lower Priority — Pattern Matching Algorithms
- [13. Pattern Searching 💤](#13-pattern-searching)
- [14. Rabin Karp Algorithm 💤](#14-rabin-karp-algorithm)
- [15. KMP Algorithm 💤](#15-kmp-algorithm)

#### 📎 Reference

---

📝 String in Java can be represented in the following ways:

1. Character Array/ArrayList

```java
char[] arr = {'k', 'n', 'o', 'w', 'p'};
```

2. String class: It is immutable and thread-safe. Immutable means any modification leads to the creation of a new object.

```java
String str = "program";
String str = new String("program");
```

3. StringBuffer class: It is mutable and thread-safe. Mutable means any modification will be done on the original object only and it won't create a new object.

```java
StringBuffer str = new StringBuffer("know");
```

4. StringBuilder class: It is also mutable but non-thread-safe. Therefore is better suitable for single-threaded applications.

```java
StringBuilder str = new StringBuilder("know");
```

<a id="2-methods-of-string"></a>
## 2. 📚 Methods of String 🔥
```java
public class Test {
    public static void main(String[] args) {
        String str = "knowprogram";
        System.out.println(str.length());
        System.out.println(str.charAt(3));
        System.out.println(str.substring(2)); // 2 to end
        System.out.println(str.substring(2, 5)); // 2 to 4
    }
}
```

Output:-

11  
w  
owprogram  
owp

💡 How does Java handle String literal vs new String object? Java handles string literals by placing them in the string pool, allowing multiple references to the same literal to point to the same object, which saves memory. New string objects, created with the new keyword, are stored in the heap separately, even if they contain the same content as a string literal.
```java
public class Test {
    public static void main(String[] args) {
        String str1 = "knowprogram";
        String str2 = "knowprogram";

        if (str1 == str2) {
            System.out.println("Yes");
        } else {
            System.out.println("No");
        }

        String str3 = new String("knowprogram");
        if (str1 == str3) {
            System.out.println("Yes");
        } else {
            System.out.println("No");
        }
    }
}
```

Output:-

Yes  
No

The string contains() and equals() methods can be used to compare string content.
```java
public class Test {
    public static void main(String[] args) {
        String str1 = "knowprogram";
        String str2 = "know";

        System.out.println(str1.contains(str2)); // true
        System.out.println(str1.equals(str2)); // false
    }
}
```

String s1.compareTo(s2) returns 0 if both s1 and s2 are the same (content/data), a positive value if s1 is lexicographically greater than s2, and -negative if s2 is lexicographically greater than s1. The return value will be the difference of the first unmatched character.
```java
public class Test {
    public static void main(String[] args) {
        String str1 = "knowprogram";
        String str2 = "hello";

        System.out.println(str1.compareTo(str2)); // 3
        System.out.println(str2.compareTo(str1)); // -3
    }
}
```

The indexOf() method returns the first index of a given character/string either from the beginning (default) or from the given index.
```java
public class Test {
    public static void main(String[] args) {
        String str1 = "knowprogram";
        String str2 = "pro";

        // indexOf(String str)
        System.out.println(str1.indexOf(str2)); // 4

        // indexOf(int ch)
        System.out.println(str1.indexOf('r')); // 5

        // indexOf(String str, int fromIndex)
        // indexOf(char ch, int fromIndex)
        System.out.println(str1.indexOf("r", 6)); // 8
    }
}
```

⚠️ Since strings are immutable therefore it creates a new object in each modification operation.
```java
public class Test {
    public static void main(String[] args) {
        String str1 = "know";
        String str2 = str1;

        str1 = str1 + "program";
        // or
        // str1 = str1.concat("program");

        System.out.println(str1); // knowprogram
        System.out.println(str1 == str2); // false
    }
}
```

---

<a id="3-frequency-of-characters"></a>
## 3. Frequency of Characters 🔥

📊 **Problem Statement:** Print the frequency of characters in a sorted array in a string of lowercase alphabets.

**🎯 Practice Problem:** GFG — Frequency of Characters *(retired by GFG, no live replacement)* 🔥

**Input:** `string = "knowprogram"`
**Output:** `{a=1, g=1, k=1, m=1, n=1, o=2, p=1, r=2, w=1}`

**Algorithm:**
1. Create an integer array of size 26 (one slot per lowercase letter)
2. Traverse the string, incrementing `chars[ch - 'a']` for each character
3. Build a result map by iterating over the 26 slots and adding non-zero entries
4. Return the frequency map

<img src="img/string_frequency_array.png" alt="Character frequency array — int[26] counts for 'knowprogram'" width="700">

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class Test {
    public static void main(String[] args) {
        String str = "knowprogram";
        System.out.println(frequency(str));
    }

    private static Map<Character, Integer> frequency(String str) {
        int[] chars = new int[26];
        for (int i = 0; i < str.length(); i++) {
            chars[str.charAt(i) - 'a']++;
        }
        // to return
        Map<Character, Integer> frequency = new LinkedHashMap<>();
        for (int i = 0; i < chars.length; i++) {
            if (chars[i] != 0) {
                frequency.put((char) ('a' + i), chars[i]);
            }
        }
        return frequency;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1) (Because both array and frequency have fixed size 26)

---

<a id="4-check-if-a-string-is-a-subsequence-of-other"></a>
## 4. Check if a string is a subsequence of other 🔥

🔗 **Problem Statement:** Check if a string is a subsequence of another string. A subsequence of a string can be achieved by removing 0 or more characters, and unremoved characters should appear in the same order as they were in the original order.

**🎯 Practice Problems:** 🔥

> **LC 392** — [Is Subsequence](https://leetcode.com/problems/is-subsequence/description/) *(two-pointer O(n+m); learned preprocess-t + binary-search follow-up)*  
> **GFG** — [Check for Subsequence](https://www.geeksforgeeks.org/problems/check-for-subsequence4930/1)  
> **GFG** — [Sequence Pattern Matching](https://www.geeksforgeeks.org/problems/given-two-strings-find-if-first-string-is-a-subsequence-of-second/1)  
> ⚖️ **Same spec across all three** — boolean "is `a` a subsequence of `b`". The two GFG slugs are the same problem under different names; *Sequence Pattern Matching* is also indexed as LCS variation #10 in [19_Dynamic_Programming.md](19_Dynamic_Programming.md#sequence-pattern-matching).

```mermaid
flowchart TD
    A["Start: s1 and s2"] --> B["Initialize: i=0, j=0"]
    B --> C{"i < s1.length?"}
    C -->|No| D{"j == s2.length?"}
    C -->|Yes| E{"s1[i] == s2[j]?"}
    E -->|Yes| F["j++"]
    E -->|No| G["i++"]
    F --> G
    G --> C
    D -->|Yes| H["Subsequence: Yes"]
    D -->|No| I["Subsequence: No"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff
    classDef danger    fill:#DC2626,stroke:#DC2626,color:#fff
    classDef decision  fill:#D97706,stroke:#D97706,color:#fff

    class A primary
    class B secondary
    class H success
    class I danger
    class C decision
    class D decision
    class E decision
```

**Examples:**
- **Input:** `s1 = "ABCD"`, `s2 = "AD"`  
  **Output:** `true`
- **Input:** `s1 = "ABCDE"`, `s2 = "AED"`  
  **Output:** `false`

💡 A naive solution can be to generate all subsequences and compare a given string with subsequences. Time complexity will be O(2^n * n). But we can optimize this with below idea:-

Take two indexes i and j for both strings, and compare s1[i] with s2[j]. If they matched then move forward in both strings (increment both i and j), else move forward only in string s1. If we have iterated all characters of s2 it means s2 all characters are available in the s1 in original order, so return true.

If s2.length() > s1.length() then s2 is never going to be a subsequence of s1 therefore we will iterate only till s1.length().
```java
public class Test {
    public static void main(String[] args) {
        System.out.println(isSubsequence("ABCD", "AD")); // true
        System.out.println(isSubsequence("ABCDE", "AED")); // false
    }

    // iterative solution
    private static boolean isSubsequence(String s1, String s2) {
        int j = 0;
        for (int i = 0; i < s1.length(); i++) {
            if (j < s2.length() && s1.charAt(i) == s2.charAt(j)) {
                j++;
            }
        }
        return j == s2.length();
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

We can do the same through a recursive approach. In a recursive solution, we can check from the last index. If both characters matched then decrement the index for both strings, else decrement only in s1.
```java
public class Test {
    public static void main(String[] args) {
        String s1 = "ABCD";
        String s2 = "AD";
        System.out.println(isSubsequence(s1, s2, s1.length() - 1, s2.length() - 1)); 
        // true
    }

    // recursive solution
    private static boolean isSubsequence(String s1, String s2, int n, int m) {
        if (m == 0) {
            return true;
        }
        if (n == 0) {
            return false;
        }
        if (s1.charAt(n) == s2.charAt(m)) {
            return isSubsequence(s1, s2, n - 1, m - 1);
        }
        return isSubsequence(s1, s2, n - 1, m);
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(m + n)

---

<a id="also-solvable-as-dp-sequence-pattern-matching"></a>
### 🔁 Also Solvable as DP — Sequence Pattern Matching

📌 The same problem has a **Dynamic Programming** formulation. `s2` is a subsequence of `s1` **iff** the Longest Common Subsequence of the two equals the whole of `s2`:

```text
isSubsequence(s1, s2)  ⟺  LCS(s1, s2) == s2.length()
```

Because a subsequence must preserve relative order and use every character of `s2`, the only way LCS can reach `s2.length()` is if all of `s2` already sits inside `s1` in order.

```java
// DP formulation — standard LCS table, then one comparison
private static boolean isSubsequenceDP(String s1, String s2) {
    int n = s1.length(), m = s2.length();
    int[][] dp = new int[n + 1][m + 1];
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (s1.charAt(i - 1) == s2.charAt(j - 1)) {
                dp[i][j] = 1 + dp[i - 1][j - 1];
            } else {
                dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }
    return dp[n][m] == m;
}
```

**⚡ Time Complexity:** O(n × m)    
**💾 Auxiliary Space:** O(n × m) — reducible to O(m) with the rolling-row optimization

> ⚠️ **Don't lead with this in an interview.** The two-pointer scan is O(n) time / O(1) space; the DP is strictly worse on both axes for this problem. Its value is as a **reduction** — it is variation #10 of the LCS family, and it's the bridge an interviewer walks you across when the follow-up turns into edit distance, shortest common supersequence, or "how many characters must I delete". Know the equivalence, state it, then solve with two pointers.

> 📚 **Deep dive:** [19_Dynamic_Programming.md §4 → #10 Sequence Pattern Matching](19_Dynamic_Programming.md#sequence-pattern-matching) — the DP walkthrough for this exact reduction. Parent topic: [§4 Longest Common Subsequence](19_Dynamic_Programming.md#4-longest-common-subsequence), and the [LCS Family Summary](19_Dynamic_Programming.md#lcs-family-summary) table showing all 11 variations built on the same routine.

<a id="4a-lc-524-longest-word-in-dictionary-through-deleting"></a>
### 4.a LC 524 — Longest Word in Dictionary through Deleting ⚡

> 🎯 **Practice:** [LC 524 — Longest Word in Dictionary through Deleting](https://leetcode.com/problems/longest-word-in-dictionary-through-deleting/) ⚡

A direct application of the subsequence check: for each dictionary word, test whether it is a subsequence of `s`; keep the **longest** such word, breaking ties by the lexicographically **smaller** string. **Not a DP problem** — the check is the same linear two-pointer scan, run once per word.

<details>
<summary><b>💡 Solution — ① pruned two-pointer (submit this) · ② next-occurrence table (the follow-up)</b></summary>

#### ① Two-pointer with O(1) pruning — the interview answer

The naive loop runs the O(|s|) subsequence scan for **every** word, then decides afterwards whether it could even have won. Flip that: the length/lexicographic guards are O(1) and reject most candidates before you pay for the scan.

```java
class Solution {
    public String findLongestWord(String s, List<String> dictionary) {
        String res = "";
        for (String w : dictionary) {
            // O(1) guards first — never scan a word that cannot beat the incumbent
            if (w.length() < res.length()) {
                continue;
            }
            if (w.length() == res.length() && w.compareTo(res) >= 0) {
                continue;
            }
            if (isSubsequence(w, s)) {
                res = w;   // passed both guards ⇒ strictly better; nothing left to compare
            }
        }
        return res;
    }

    // is w a subsequence of s? classic two-pointer, early-exits once w is consumed
    private boolean isSubsequence(String w, String s) {
        if (w.length() > s.length()) {
            return false;
        }
        int j = 0;
        for (int i = 0; i < s.length() && j < w.length(); i++) {
            if (s.charAt(i) == w.charAt(j)) {
                j++;
            }
        }
        return j == w.length();
    }
}
```

**⚡ Time:** O(d · |s|) worst case over `d` dictionary words &nbsp;|&nbsp; **💾 Space:** O(1).

> ⚠️ **Two traps this version closes.** Guarding the loop with `j < w.length()` — not just returning early *after* `j++` — is what keeps `w.charAt(j)` in bounds when `w` is empty; the "return the moment `j` hits the end" formulation reads `charAt(0)` on `""` before it can exit. And because the guards already proved the word is strictly better, the update is a single assignment: no three-branch longer/equal/lexicographic ladder after the scan.

#### ② Preprocess `s` once — O(26·|s| + Σ|w|)

The `d · |s|` product is avoidable: a word should only have to consume **its own** characters, not walk all of `s`. Build `nxt[i][c]` = the smallest index `≥ i` where `s` holds character `c` (or `n` if there is none), then each check jumps straight to the next needed character.

```java
class Solution {
    public String findLongestWord(String s, List<String> dictionary) {
        int n = s.length();
        int[][] nxt = new int[n + 1][26];
        Arrays.fill(nxt[n], n);                    // past the end: nothing is findable
        for (int i = n - 1; i >= 0; i--) {
            nxt[i] = nxt[i + 1].clone();
            nxt[i][s.charAt(i) - 'a'] = i;         // position i wins for its own char
        }

        String res = "";
        for (String w : dictionary) {
            if (w.length() < res.length()) {
                continue;
            }
            if (w.length() == res.length() && w.compareTo(res) >= 0) {
                continue;
            }
            if (matches(w, nxt, n)) {
                res = w;
            }
        }
        return res;
    }

    private boolean matches(String w, int[][] nxt, int n) {
        int i = 0;
        for (int k = 0; k < w.length(); k++) {
            i = nxt[i][w.charAt(k) - 'a'];
            if (i == n) {
                return false;                      // that char never occurs from here on
            }
            i++;                                   // consume it, resume just after
        }
        return true;
    }
}
```

**⚡ Time:** O(26·|s| + Σ|w|) &nbsp;|&nbsp; **💾 Space:** O(26·|s|) for the table.

> 🎯 **Which one to write.** Under LC 524's constraints (|s| ≤ 1000, d ≤ 1000) the product caps at 10⁶ and ① is *faster in practice* — the table costs 26·|s| ints plus a `clone()` per position. Write ①. Reach for ② when the interviewer adds the follow-up that makes it necessary: **`s` fixed, dictionary huge or streaming.** Then ① is O(d·|s|) with an unbounded gap over the Ω(|s| + Σ|w|) input floor — a thousand one-character words against a thousand-character `s` is 10⁶ operations for 2 KB of input — while ② is within a constant factor of it.

> ⚠️ **Don't propose sorting.** "Sort the dictionary by length desc, then lexicographic, return the first match" is the common suggestion and it is strictly worse: O(d log d) *string* comparisons bought no asymptotic gain, because you still scan until the first subsequence hit. A single linear pass with an incumbent beats it.

> 💡 The subsequence check here is **not** an LCS DP — it early-exits the moment `w` is matched. The preprocess-once idea has a binary-search sibling (bucket each character's positions, `lowerBound` per query) → see [06_Searching.md §20](06_Searching.md).

---

</details>
<br/>

---

<a id="5-check-for-anagram"></a>
## 5. Check for Anagram 🔥🔥

🔤 **Problem Statement:** Check if two strings are anagrams. Anagram means permutations of each other. Both strings should have the same characters and the frequency of characters should be matched, however, the order of appearance may differ.

**🎯 Practice Problems:** 🔥🔥

> **LC 242** — [Valid Anagram](https://leetcode.com/problems/valid-anagram/description/) *(single `int[26]`, count `s` then early-exit on a negative — ② in shape; the code-point/Unicode follow-up ③ is still the weak half)*  
> **GFG** — [Anagram](https://www.geeksforgeeks.org/problems/anagram-1587115620/1)  
> ⚖️ **Same spec** — boolean, lowercase-only constraints on both. **Only LC prints the Unicode follow-up** (③ below); GFG does not ask it.

**Examples:**
- **Input:** `s1 = "listen"`, `s2 = "silent"`  
  **Output:** `Yes`
- **Input:** `s1 = "aaacb"`, `s2 = "cabaa"`  
  **Output:** `Yes`
- **Input:** `s1 = "aab"`, `s2 = "bab"`  
  **Output:** `No`

Steps:-

  * **Length Check:** if the two strings have different lengths they can't be anagrams. This guard is **load-bearing for correctness**, not a fast path — see the warning under ② below.
  * **Frequency Count:** one counter array is enough. Increment for characters of `s1`, decrement for characters of `s2`.
  * **Validation:** if every counter is zero, the strings are anagrams.

The only real design decision is **where the two loops go** — fused into one pass, or split into count-then-consume. They cost the same in character reads and differ in something more interesting: only one of them can exit early.

#### ① Fused single pass — the classic, and why it can't early-exit

```java
public class Test {
    private final static int CHAR = 256;

    public static void main(String[] args) {
        System.out.println(isAnagram("listen", "silent")); // true
    }

    private static boolean isAnagram(String s1, String s2) {
        if (s1.length() != s2.length()) {
            return false;
        }
        int[] chars = new int[CHAR];

        for (int i = 0; i < s1.length(); i++) {
            chars[s1.charAt(i)]++;
            chars[s2.charAt(i)]--;
        }

        // check for 0
        for (int k : chars) {
            if (k != 0) {
                return false;
            }
        }

        return true;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

`char[256]` covers the extended ASCII set, so this survives punctuation and special characters when the charset wasn't stated. Under LeetCode 242's *"lowercase English letters"* constraint, `int[26]` with `ch - 'a'` is the right size and makes the final scan 10× cheaper.

> ⚠️ **A negative counter proves nothing here.** Because `++` and `--` happen in the same iteration, a later character of `s1` can always rescue a negative bucket:
>
> ```text
> s1 = "ab", s2 = "ba"
> i=0:  chars['a']++ → +1,  chars['b']-- → -1     ← negative, yet they ARE anagrams
> i=1:  chars['b']++ →  0,  chars['a']-- →  0
> ```
>
> No intermediate state is conclusive, so this version is **forced** to run all `n` iterations and then scan the whole table — on every call, including the `true` case. For `"listen"/"silent"` that's 12 character reads followed by 256 array reads: the bookkeeping costs 20× the problem.

#### ② Split passes + early exit — write this one ✅

Count `s1` **completely first**. Now the full multiset of `s1` is known when the first character of `s2` is consumed, so "a counter went below zero" becomes immediately conclusive — that character appears more times in `s2` than in `s1`, and nothing later can fix it.

```java
class Solution {
    public boolean isAnagram(String s, String t) {
        if (s.length() != t.length()) {   // required for correctness — see warning below
            return false;
        }
        int[] cnt = new int[26];
        for (char ch : s.toCharArray()) {
            cnt[ch - 'a']++;
        }
        for (char ch : t.toCharArray()) {
            if (--cnt[ch - 'a'] < 0) {
                return false;             // surplus character — decided on the spot
            }
        }
        return true;                      // no final scan needed
    }
}
```

**⚡ Time Complexity:** O(n) — exits on the first surplus character &nbsp;|&nbsp; **💾 Auxiliary Space:** O(1)

The final all-zero scan disappears entirely: the lengths are equal, so total decrements equal total increments — if no counter ever went negative, every counter is exactly zero. Both versions read `2n` characters; ① then always pays the table scan, ② never does.

> ⚠️ **The length guard is part of the algorithm, not an optimization.** Delete it from ② and `s = "ab"`, `t = "a"` returns **`true`** — one decrement, nothing negative, and no final scan left to catch the leftover `+1`. Delete it from ① and you get an `IndexOutOfBoundsException` instead. Both need it; ② fails *silently* and ① fails *loudly*, so treat ②'s guard as untouchable.

> 🎤 **The sentence to say out loud:** *"I count `s` first so a negative counter in the second pass is immediately conclusive — fused, I'd have to finish both strings and scan the table."* That reasoning is the signal; the runtime difference is not.

#### ③ Follow-up — "what if the inputs contain Unicode?" 🔥

LeetCode 242 asks this explicitly, and **both versions above break** — not merely because 26 or 256 is too small. Java's `char` is a **UTF-16 code unit**, so any character above `U+FFFF` (emoji, rare CJK, historic scripts) arrives as a *surrogate pair* and gets counted as two meaningless halves. Count **code points**, not chars:

```java
class Solution {
    public boolean isAnagram(String s, String t) {
        if (s.length() != t.length()) {
            return false;
        }
        Map<Integer, Integer> freq = new HashMap<>();
        s.codePoints().forEach(cp -> freq.merge(cp, 1, Integer::sum));
        for (int cp : t.codePoints().toArray()) {
            if (freq.merge(cp, -1, Integer::sum) < 0) {
                return false;
            }
        }
        return true;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(k) in distinct code points

> 💡 **Where to stop.** Full correctness for human-visible "characters" also needs **normalization** (`é` as one code point vs `e` + combining accent — `Normalizer.normalize(s, Form.NFC)`) and **grapheme clusters** (a flag emoji or `👩‍👩‍👧` is several code points that render as one). Name both; nobody expects you to implement them. Knowing the difference between *char*, *code point*, and *grapheme* is the entire point of the follow-up.

> ⚖️ **The sorting alternative** — sort both strings and compare — is O(n log n), strictly worse here. It earns its place only when the alphabet is unbounded **and** extra space is forbidden.

---

<a id="6-leftmost-repeating-character"></a>
## 6. Leftmost Repeating Character ⚡

🔁 **Problem Statement:** Given a string with possible repetition, find the leftmost repeating character (which occurs more than once). Return the index of that leftmost character.

> ℹ️ **No live practice link.** GFG's *Leftmost Repeating Character* has been retired, and there is no LeetCode equivalent — LC 387 is the **non**-repeating problem and belongs to [§7](#7-leftmost-non-repeating-element). Treat this section as the mirror-image warm-up for §7, not as a problem to submit.

**Examples:**
- **Input:** `String = "abbcc"`  
  **Output:** `1` (Both character 'b' and 'c' occur 2 times, but 'b' is leftmost compared to 'c')
- **Input:** `String = "abccb"`  
  **Output:** `1` (Both character 'b' and 'c' occur 2 times, but 'b' is leftmost compared to 'c')
- **Input:** `String = "abcd"`  
  **Output:** `-1` (There is no repeating character)

💡 Naive approach: Traverse through every character, and for every character check if it repeats. Time complexity will be O(n^2) and space complexity O(1).

⚡ The efficient solution can be:- Use characters and indexes and store their frequencies. We need two traversals. In the first traversal, store the count/frequency of all the characters. In the second traversal we find the first character having count/frequency > 1.

**Algorithm:**
1. Create a count array of size 256 and traverse the string to populate character frequencies
2. Traverse the string a second time and return the index of the first character with count > 1
3. Return -1 if no repeating character exists

```java
public class Test {
    private final static int CHAR = 256;

    public static void main(String[] args) {
        System.out.println(leftMostRepeatingChar("adcbbc")); // 2
    }

    private static int leftMostRepeatingChar(String s) {
        int[] count = new int[CHAR];
        for (int i = 0; i < s.length(); i++) {
            count[s.charAt(i)]++;
        }
        for (int i = 0; i < s.length(); i++) {
            if (count[s.charAt(i)] > 1) {
                return i;
            }
        }

        return -1;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

⚡ How can we solve this problem in a single traversal? The idea is to traverse the string from left to right and keep track of the first occurrence of every character. Use character as an index.
```java
import java.util.Arrays;

public class Test {
    private final static int CHAR = 256;

    public static void main(String[] args) {
        System.out.println(leftMostRepeatingChar("adcbbc")); // 2
    }

    private static int leftMostRepeatingChar(String string) {
        int[] fIndex = new int[CHAR];
        Arrays.fill(fIndex, -1);
        int res = Integer.MAX_VALUE;
        for (int i = 0; i < string.length(); i++) {
            int fi = fIndex[string.charAt(i)];
            if (fi == -1) {
                fIndex[string.charAt(i)] = i;
            } else {
                res = Math.min(res, fi);
            }
        }
        return res == Integer.MAX_VALUE ? -1 : res;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

Another approach is to traverse from right to left. Create a visited array, it should be a boolean array, not an integer array. Traverse through the characters from left, if the character is already visited then update the result else mark it as visited. Since we are traversing from right to left therefore result will have the leftmost visited character.
```java
public class Test {
    private final static int CHAR = 256;

    public static void main(String[] args) {
        System.out.println(leftMostRepeatingChar("adcbbc")); // 2
    }

    private static int leftMostRepeatingChar(String s) {
        boolean[] visited = new boolean[CHAR];
        int res = -1;
        for (int i = s.length() - 1; i >= 0; i--) {
            if (visited[s.charAt(i)]) {
                res = i;
            } else {
                visited[s.charAt(i)] = true;
            }
        }
        return res;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

---

<a id="7-leftmost-non-repeating-element"></a>
## 7. Leftmost Non-repeating element ⚡

🔍 **Problem Statement:** Given a string with possible repetition, find the leftmost non-repeating character.

**🎯 Practice Problems:** ⚡

> **LC 387** — [First Unique Character in a String](https://leetcode.com/problems/first-unique-character-in-a-string/description/)  
> **GFG** — [Non Repeating Character](https://www.geeksforgeeks.org/problems/non-repeating-character-1587115620/1)  
> ⚠️ **Return types differ — same algorithm, different last line.** LC 387 returns the **index** (`-1` when none); GFG returns the **character** itself (`'$'` when none). Identical counting pass; only the second loop's `return` changes.

**Examples:**
- **Input:** `String = "swiss"`  
  **Output:** `1` (Both characters 'w', and 'i' occur only 1 time, but 'w' is leftmost)
- **Input:** `String = "abbcc"`  
  **Output:** `0` (Character 'a' occurs only 1 time)
- **Input:** `String = "bcdcb"`  
  **Output:** `3` (Character 'd' occurs only 1 time)
- **Input:** `String = "abcabc"`  
  **Output:** `-1` (There is no non-repeating character)

Create a count array of size 256. Traverse through the character and update the count. Again traverse the characters and if the count of characters is 1 then return the index.
```java
public class Test {
    public static void main(String[] args) {
        System.out.println(leftMostNonRepeatingChar("adcbbc")); // 0
    }

    private static int leftMostNonRepeatingChar(String s) {
        int[] count = new int[256];
        for (int i = 0; i < s.length(); i++) {
            count[s.charAt(i)]++;
        }
        for (int i = 0; i < s.length(); i++) {
            if (count[s.charAt(i)] == 1) {
                return i;
            }
        }
        return -1;
    }
}
```

**⚡ Time Complexity:** O(n)    
**💾 Auxiliary Space:** O(1)

> 🌊 **Related problem — the streaming variant (recognition only, don't drill).** *First non-repeating character in a stream* (GFG · LC 1429 *First Unique Number*) asks for the answer **after every arriving character**, so neither pass above applies — there is no "after" to re-scan.  
> The shape: a **queue of candidates** plus the count array — enqueue each arriving char, then drop spoiled heads while `cnt[q.peek()] > 1`; the head is the answer. Amortised O(1) per char.  
> The transferable idea is **lazy deletion** — never remove a stale entry when it goes stale, discard it when it reaches the head.  
> You'll meet it again where it matters more: [§16 Graph](16_Graph.md) (Dijkstra pushes duplicates and skips stale pops) and Sliding Window Maximum's monotonic deque.

---

<a id="8-reverse-words-in-a-string"></a>
## 8. Reverse Words in a String 🔥🔥

🔄 **Problem Statement:** Reverse the words in a given string.

**🎯 Practice Problems:** tracked separately — see [§8.a LC 151](#8a-lc-151-reverse-words-in-a-string) 🔥🔥 and [§8.b GFG](#8b-gfg-reverse-words-dot-delimited) ⚡

> ⚠️ **They are NOT the same problem — one solve never covers the other.**  
> • **LC 151** splits on **spaces**, and the input may carry leading, trailing and repeated spaces that the output must normalise to single spaces.  
> • **GFG** splits on **`.`**, exactly one between words, with no normalisation required — the compaction step disappears entirely.  
> The whitespace handling *is* the difficulty of LC 151, and a GFG solve does not demonstrate it.

```mermaid
flowchart TD
    A["Input String"] --> B["Step 1: Reverse Each Word"]
    B --> C["Step 2: Reverse Entire String"]
    C --> D["Output: Reversed Words"]

    A --> A1["abc bcd ef"]
    B --> B1["cba dcb fe"]
    C --> C1["ef bcd abc"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class A primary
    class B secondary
    class C secondary
    class D success
```

**Examples:**
- **Input:** `String = "Welcome to Java"`  
  **Output:** `"Java to Welcome"`
- **Input:** `String = "Hello, how are you"`  
  **Output:** `"you are how Hello,"`
- **Input:** `String = "Hi"`  
  **Output:** `"Hi"`

Modify the same character array instead of creating another one.

💡 Naive Solution using Stack:-

  * Create a stack
  * Push words one by one to the stack
  * Pop words from the stack and append the output.

However, it requires O(n) auxiliary space.

⚡ Efficient solution using Constant auxiliary space:-

  * Traverse through the given character array. Assume string = “abc bcd ef”
  * Reverse each word, based on space character. Now, string = “cba dcb fe”
  * Reverse a complete string. Now, string = “ef bcd abc”

> 🔀 **Two problems share this idea, and only one of them is hard.** The delimiter and the whitespace rules differ per platform, so they are tracked as separate sub-sections: **§8.a — LeetCode 151** (space-delimited, output must be normalised) and **§8.b — GFG** (dot-delimited, nothing to normalise). Solving one does not demonstrate the other.

<a id="8a-lc-151-reverse-words-in-a-string"></a>
### 8.a LC 151 — Reverse Words in a String (space-delimited, must normalise) 🔥🔥

> 🎯 **Practice:** [LC 151 — Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/description/) *(`split(" ")` + reverse-iterate, skipping blanks; separator keyed on `sb.length() > 0`)*

The input explicitly carries **leading, trailing, and repeated** spaces, and the output must collapse every run to a single space: `"  hello   world  "` → `"world hello"`. Apply §8's two reversals naively and each run of `k` spaces yields `k − 1` empty "words" while the leading/trailing runs survive into the output. **The whitespace handling is the difficulty of this problem** — the reversal part is the easy half.

Two solutions, answering two different questions: **①** is the one to write; **②** exists to answer the in-place follow-up LeetCode prints.

#### ① Scan from the end — write this one ✅

Walk backwards, and append each word straight into the output buffer. There is no reversal at all: words are *emitted* in reverse order, so the two-reversal machinery and the whitespace normalisation both disappear.

```java
class Solution {
    public String reverseWords(String s) {
        StringBuilder sb = new StringBuilder(s.length());   // pre-sized: no doubling
        int i = s.length() - 1;
        while (i >= 0) {
            while (i >= 0 && s.charAt(i) == ' ') {
                i--;                                        // skip a run of spaces
            }
            if (i < 0) {
                break;                                      // leading run — nothing left
            }
            int end = i;
            while (i >= 0 && s.charAt(i) != ' ') {
                i--;                                        // walk to the word's start
            }
            if (sb.length() > 0) {
                sb.append(' ');                             // separator keyed on output, not index
            }
            sb.append(s, i + 1, end + 1);                   // CharSequence range — no substring copy
        }
        return sb.toString();
    }
}
```

**⚡ Time Complexity:** O(n) — roughly `2n` character touches: one to find each boundary, one to copy  
**💾 Auxiliary Space:** O(n) for the output buffer

**🔍 Dry run** — `s = "  hello   world  "` (leading, repeated *and* trailing spaces, i.e. every case at once):

```text
index : 0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
char  : ␣  ␣  h  e  l  l  o  ␣  ␣  ␣  w  o  r  l  d  ␣  ␣
                                     └──── word ────┘
```

| Step | `i` before | Skip spaces → `i` | `end` | Walk word → `i` | Separator? | Append `s[i+1, end+1)` | `sb` after |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| **1** | `16` | `16→15→14` (2 trailing spaces eaten) | `14` | `14→…→9` | `sb` empty → no | `s[10,15)` = `world` | `"world"` |
| **2** | `9` | `9→8→7→6` (3 inner spaces eaten) | `6` | `6→…→1` | `sb.length()=5` → append `' '` | `s[2,7)` = `hello` | `"world hello"` |
| **3** | `1` | `1→0→-1` (2 leading spaces eaten) | — | — | — | `i < 0` → **break** | `"world hello"` |

Result: `"world hello"` ✅

Walk through what each column proves:

- **Step 1** — the trailing run is consumed by the skip loop *before* `end` is set, so it can never reach the output. No trailing-space bug, no `trim()` needed.
- **Step 2** — the 3-space run collapses to exactly one separator, because the separator is emitted by `sb.length() > 0` (one per word after the first) and **not** by counting the spaces that were there.
- **Step 3** — the leading run drives `i` to `-1`, and the `if (i < 0) break` fires *before* any append, so no empty word is emitted. This is the guard that also handles an all-spaces input.

Every whitespace case is handled **by construction** — the skip loop consumes leading, trailing and repeated spaces before a word is ever emitted, so there is no normalisation step to remember and no invariant to preserve.

> ⚠️ **If you reach for `s.trim().split(" ")` instead, `trim()` becomes load-bearing.** Keying the separator on the array index (`if (i != 0)`) is only correct because trim guarantees `words[0]` is non-blank — drop it and `" a b"` emits a trailing space. Key on `sb.length() > 0` and the invariant stops mattering. Splitting also allocates a `String[]` plus a fresh copy of every word before you write any output, which the scan above avoids entirely.

#### ② `char[]` + compaction — the answer to the printed follow-up

LC 151 asks: *"If the string data type is mutable in your language, can you solve it in-place with O(1) extra space?"* This is that answer. Add one pass that **compacts in place** — skip runs of spaces, emit a single separator before each word after the first, and return the new logical length `n` — then run the plain two-reversal routine bounded by `n` instead of `str.length`.

```java
public class Solution {
    public String reverseWords(String s) {
        char[] str = s.toCharArray();
        int n = clean(str);                 // squeeze spaces → logical length

        // Step 1: reverse each word within [0, n)
        int start = 0;
        for (int end = 0; end <= n; end++) {
            if (end == n || str[end] == ' ') {
                reverse(str, start, end - 1);
                start = end + 1;
            }
        }

        // Step 2: reverse the whole compacted region
        reverse(str, 0, n - 1);

        return new String(str, 0, n);
    }

    // Drop leading/trailing spaces and collapse inner runs to one.
    // `write` never overtakes `read`, so the compaction is safe in place.
    private int clean(char[] str) {
        int write = 0, read = 0, n = str.length;
        while (read < n) {
            while (read < n && str[read] == ' ') {
                read++;                                  // skip a run of spaces
            }
            if (read == n) {
                break;                                   // trailing run — nothing follows
            }
            if (write > 0) {
                str[write++] = ' ';                      // separator before every word but the first
            }
            while (read < n && str[read] != ' ') {
                str[write++] = str[read++];              // copy the word
            }
        }
        return write;
    }

    private void reverse(char[] str, int low, int high) {
        while (low <= high) {
            char ch = str[low];
            str[low] = str[high];
            str[high] = ch;
            low++;
            high--;
        }
    }
}
```

**⚡ Time Complexity:** O(n) — but ~`5n` character touches: copy in, compact, reverse each word, reverse all, copy out  
**💾 Auxiliary Space:** O(n) for the `char[]` in Java; O(1) auxiliary **only in a language with mutable strings**

> ⚠️ **The `end <= n` loop bound is load-bearing.** The last word has no trailing space to trigger its reversal, so the loop must run one step *past* `n` and treat `end == n` as a virtual separator. Writing `end < n` silently leaves the final word unreversed — and because reversing the whole string afterwards still moves it to the front, the output *looks* plausible and only the last word is scrambled.

> 🧮 **In Java this does not actually achieve O(1) extra space — say so out loud.** `String` is immutable, so you allocate `toCharArray()` on the way in *and* `new String(str, 0, n)` on the way out: ~2n either way, the same as ①, for ~2.5× the character traffic and two invariants to keep straight (`end <= n`, and `write` never overtaking `read`). It is genuinely in-place only in C/C++, or when the signature hands you the buffer — `void reverseWords(char[] s)`.

> 🎤 **What to say.** *"`split("\\s+")` plus `Collections.reverse` is two lines and O(n) — I'd write that if you want the shortest correct answer. Scanning from the end avoids the intermediate array. The reason to do it on a char array is the O(1)-extra-space follow-up — though in Java that's still O(n), because strings are immutable; it's O(1) auxiliary in a language where I can mutate the buffer."* Naming the trivial solution first, then the constraint each version is actually answering, is what makes the choice read as deliberate rather than as showing off.

> ♻️ **Keep this version for the trick, not for this problem.** *Reverse the parts, then reverse the whole* is the same move as **rotating an array by k** (LC 189 — reverse all, reverse the first `k`, reverse the rest). That transfer is the durable reason to know ②.

<a id="8b-gfg-reverse-words-dot-delimited"></a>
### 8.b GFG — Reverse Words (dot-delimited) ⚡

> 🎯 **Practice:** [GFG — Reverse words in a given string](https://www.geeksforgeeks.org/problems/reverse-words-in-a-given-string5459/1) *(scan-from-end, delimiter swapped to `.`)*

Words are separated by a **`.`**, exactly one between words, with no leading or trailing delimiter: `"i.like.this.program.very.much"` → `"much.very.program.this.like.i"`. Because the input contract guarantees single separators, **the entire compaction pass disappears** — leaving the two-reversal idea with nothing else attached.

#### Solution — §8.a ① with one character changed ✅

```java
class Solution {
    public String reverseWords(String s) {
        StringBuilder sb = new StringBuilder(s.length());
        int i = s.length() - 1;
        while (i >= 0) {
            while (i >= 0 && s.charAt(i) == '.') {
                i--;                                        // skip separators
            }
            if (i < 0) {
                break;
            }
            int end = i;
            while (i >= 0 && s.charAt(i) != '.') {
                i--;                                        // walk to the word's start
            }
            if (sb.length() > 0) {
                sb.append('.');
            }
            sb.append(s, i + 1, end + 1);
        }
        return sb.toString();
    }
}
```

**⚡ Time Complexity:** O(n) — ~`2n` character touches &nbsp;|&nbsp; **💾 Auxiliary Space:** O(n) for the output buffer

---

<a id="9-check-if-strings-are-rotations"></a>
## 9. Check if Strings are Rotations 🔥

> 🎯 **Practice:** [LC 796 — Rotate String](https://leetcode.com/problems/rotate-string/) *(`(s+s).contains(goal)` with the length guard)* 🔥

🔄 Given two strings S1 and S2, check whether S2 is a rotation of S1. A string S2 is a rotation of S1 if S2 can be obtained by moving some characters from the beginning of S1 to the end (or vice versa).

**Examples:**

```text
S1 = "ABCD", S2 = "CDAB"
→ Left rotate S1 by 2: A̲B̲CD → CDAB ✅ (rotation)

S1 = "AABB", S2 = "ABBA"
→ No number of rotations of S1 produces S2 ❌️ (not a rotation)

S1 = "abc", S2 = "ab"
→ Different lengths — a rotation never changes length ❌️ (not a rotation)
   ⚠️ but "abcabc" DOES contain "ab" — the substring search alone says true
```

> ⚠️ **The length guard is part of the algorithm, not a fast path.** The third example is the one that breaks the trick: `s1 + s1` contains **every substring** of `s1`, not just its rotations, so any shorter `s2` matches. `"abcabc".contains("ab")` is `true` while `"ab"` is obviously not a rotation of `"abc"`. Delete `if (s1.length() != s2.length()) return false;` and the method returns a **silently wrong `true`** — no exception to catch it. The concatenation identity is *"same length **and** substring of `s1+s1`"*; dropping either half breaks it.

> 💡 **Rotation equivalence:** If you can obtain S2 by X left rotations, you can also obtain it by **(N - X) right rotations**. For example, 2 left rotations of "ABCD" = 2 right rotations of "ABCD" → both give "CDAB".

#### Naive Approach — O(n²)

Try all N rotations one by one:
1. Left rotate S1 by 1, compare with S2
2. Left rotate S1 by 2, compare with S2
3. ... continue until match or all rotations exhausted

Each rotation + comparison takes O(n), and there are N rotations → **O(n²)** total.

#### Efficient Approach — Concatenation Trick

**Key Insight:** If S2 is a rotation of S1, then **S2 must appear as a substring inside S1 + S1**.

```text
S1 = "ABCD"
S1 + S1 = "ABCDABCD"
                ↑
S2 = "CDAB" → Found inside "ABCDABCD" ✅

S1 = "AABB"
S1 + S1 = "AABBAABB"
S2 = "ABBA" → NOT found inside "AABBAABB" ❌️
```

**Why does this work?** Concatenating S1 with itself creates a string that contains every possible rotation of S1 as a contiguous substring. Every rotation corresponds to starting at a different offset within S1+S1.

```text
S1+S1 = A B C D A B C D
        ─────────          rotation starting at 0: ABCD
          ─────────        rotation starting at 1: BCDA
            ─────────      rotation starting at 2: CDAB  ← S2 found!
              ─────────    rotation starting at 3: DABC
```

#### Algorithm

```text
1. If length(S1) ≠ length(S2) → return false
2. Concatenate: temp = S1 + S1
3. Check if S2 is a substring of temp
   → Use indexOf() / contains() (internally linear search)
4. If found → return true, else → return false
```

#### Java Implementation

```java
public class Test {
    public static void main(String[] args) {
        String s1 = "ABCD";
        String s2 = "CDAB";
        System.out.println(areRotations(s1, s2)); // true

        s1 = "AABB";
        s2 = "ABBA";
        System.out.println(areRotations(s1, s2)); // false
    }

    static boolean areRotations(String s1, String s2) {
        // Lengths must be equal
        if (s1.length() != s2.length()) {
            return false;
        }

        // Concatenate s1 with itself and search for s2
        String concatenated = s1 + s1;
        return concatenated.indexOf(s2) >= 0;
    }
}
```

**⚡ Time Complexity:** **O(n²) worst case** — the concatenation is O(n), but `String.indexOf` is the bottleneck (see the warning below)  
**💾 Auxiliary Space:** O(n) — for the concatenated temporary string

> ⚖️ **`contains(goal)` vs `indexOf(goal) >= 0` — identical cost, pick on intent.** `String.contains` is literally `return indexOf(s.toString()) > -1;` in the JDK, and `toString()` on a `String` returns `this`, so there is **no** allocation and **no** performance difference. Choose by what you need back:
>
> | | Use when |
> |:---|:---|
> | `(s1+s1).contains(s2)` | The answer is a **boolean** — reads as the question being asked, no `>= 0` noise. Best for LC 796. |
> | `(s1+s1).indexOf(s2)` | You need the **position**, because that index *is* the rotation count — `"ABCDABCD".indexOf("CDAB") == 2` means 2 left rotations. Required by the GFG-style variant that asks *how many* rotations. |
>
> Only real gotcha: `contains` accepts a `CharSequence` and calls `toString()` on it, so passing a `StringBuilder` allocates a copy. Passing a `String` never does.

> ⚠️ **`indexOf` is not O(n) — Java's is a naive scan.** `String.indexOf` in the JDK is a plain nested-loop search (`StringLatin1.indexOf` / `StringUTF16.indexOf`); there is **no** KMP or Boyer-Moore inside it. So `(s1+s1).indexOf(s2)` is O(2n × n) = **O(n²)** in the worst case — `s1 = "aaaa…ab"`, `s2 = "aaa…ba"` hits it. It's fast in practice because the inner loop dies on the first character mismatch and has excellent constants, not because it's asymptotically linear.
>
> | Approach | Worst case | Write this when |
> |:---|:---:|:---|
> | `(s1+s1).indexOf(s2)` | O(n²) | Always, unless asked for a guarantee — 2 lines, correct, fast in practice |
> | `(s1+s1)` searched with **KMP** | **O(n)** | The interviewer asks for a worst-case linear bound |

> 🧠 **What to say about the manual version.** Don't claim the library call is linear. Say: *"Concatenate and search — two lines, and the search dominates. Java's `indexOf` is naive, so that's O(n²) worst case; if you want a linear guarantee I'd run the KMP matcher from §15 over `s1+s1` instead of `indexOf`."* Recognising that the library call is the complexity — rather than waving at it — is the whole point of the follow-up.

> 🔗 **The twin identity — know it, don't drill it.** §9 says *every rotation of `s` lives inside `s + s`*. Its sibling: **`str1 + str2 == str2 + str1` ⟺ both strings are repetitions of one common base.** Once that holds, the longest such base has length `gcd(len1, len2)`, so the answer is `str1.substring(0, gcd(len1, len2))` — which is the whole of [LC 1071 — Greatest Common Divisor of Strings](https://leetcode.com/problems/greatest-common-divisor-of-strings/) ⚡.
>
> Deliberately **not** queued as practice: it's a recall-or-flounder problem with no derivation an interviewer can watch, which is why it appears in neither Blind 75 nor NeetCode 150. Reading this callout *is* the takeaway; solving it adds close to nothing.

---

<a id="10-palindromic-substrings"></a>
## 10. Palindromic Substrings 🔥

🧮 **Problem Statement:** Given a string `s`, return the **number of palindromic substrings** in it. Substrings starting and ending at different indices count separately even if their content is identical.

**🎯 Practice Problem:** [LeetCode 647 — Palindromic Substrings](https://leetcode.com/problems/palindromic-substrings/description/) 🔥

**Examples:**
- **Input:** `"abc"` **Output:** `3` (`"a"`, `"b"`, `"c"`)
- **Input:** `"aaa"` **Output:** `6` (`"a"`×3, `"aa"`×2, `"aaa"`×1)

> 💡 **Key Insight:** This is the **counting twin** of [§11 Longest Palindromic Substring](#11-longest-palindromic-substring) — the same scan, one accumulator apart. Reuse **expand-around-center**: there are `2n − 1` centers (n single-character centers + n−1 gap centers). Instead of tracking the *longest* expansion, **count every successful expansion** — each one is a distinct palindromic substring.

### Approach — Expand Around Center

For each center, expand outward while characters match; **every** matching expansion adds one palindrome.

```java
public class Solution {
    public int countSubstrings(String s) {
        int count = 0;
        for (int i = 0; i < s.length(); i++) {
            count += expand(s, i, i);     // odd-length palindromes
            count += expand(s, i, i + 1); // even-length palindromes
        }
        return count;
    }

    private int expand(String s, int left, int right) {
        int count = 0;
        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
            count++;   // each valid expansion is one more palindromic substring
            left--;
            right++;
        }
        return count;
    }
}
```

**⚡ Time Complexity:** O(n²) — `2n − 1` centers × O(n) expansion each  
**💾 Auxiliary Space:** O(1)

**Dry Run — `"aaa"`:**

**Total = 1 + 1 + 2 + 1 + 1 = 6** ✅

> 📌 **DP alternative:** A `boolean[n][n]` table (`dp[i][j]` = is `s[i..j]` a palindrome) also solves this in O(n²) time but uses O(n²) space. Expand-around-center is preferred — same time, O(1) space.

---

<a id="11-longest-palindromic-substring"></a>
## 11. Longest Palindromic Substring — LC 5 🔥🔥

🔍 **Problem Statement:** Given a string `s`, return the **longest palindromic substring** in `s`.

**🎯 Practice Problem:** [LeetCode 5 — Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) 🔥🔥

> 🔗 **The advanced form of [§10 Palindromic Substrings](#10-palindromic-substrings).** Same `2n − 1` centers, same expansion loop — §10 *counts* every successful expansion, this one *measures* them and remembers the widest. Solve §10 first; this is the same scan with a different accumulator.

> ⚠️ **Do not confuse with Longest Palindromic *Subsequence*** ([`19_Dynamic_Programming.md` §4 Variations of LCS](19_Dynamic_Programming.md#variations-of-lcs-)). That one allows gaps and is a genuine LCS-family DP; this one demands a **contiguous** substring.

**Examples:**

| Input | Longest Palindromic Substring | Length |
|:---|:---|:---|
| `"babad"` | `"bab"` or `"aba"` | 3 |
| `"cbbd"` | `"bb"` | 2 |
| `"racecar"` | `"racecar"` | 7 |
| `"a"` | `"a"` | 1 |

#### Approach 1 — Expand Around Center · O(n²) time, O(1) space ✅ Best for interviews

For every index `i`, try to expand a palindrome centered at `i` (odd length) and centered between `i` and `i+1` (even length). Track the longest found.

```java
public class Solution {
    public String longestPalindrome(String s) {
        int n = s.length();
        int start = 0, maxLen = 1;

        for (int i = 0; i < n; i++) {
            // Odd-length palindromes (single center)
            int lo = i, hi = i;
            while (lo >= 0 && hi < n && s.charAt(lo) == s.charAt(hi)) {
                if (hi - lo + 1 > maxLen) {
                    maxLen = hi - lo + 1;
                    start = lo;
                }
                lo--;
                hi++;
            }

            // Even-length palindromes (two-char center)
            lo = i;
            hi = i + 1;
            while (lo >= 0 && hi < n && s.charAt(lo) == s.charAt(hi)) {
                if (hi - lo + 1 > maxLen) {
                    maxLen = hi - lo + 1;
                    start = lo;
                }
                lo--;
                hi++;
            }
        }
        return s.substring(start, start + maxLen);
    }
}
```

**⚡ Time Complexity:** O(n²) — for each center, expansion takes O(n) worst case
**💾 Auxiliary Space:** O(1) — only indices tracked

> 🔑 **Key Insight:** The expand-around-center approach has the **same time complexity** as the DP approach but uses **O(1) space vs O(n²)**. **Prefer expand-around-center in interviews.** The DP table only earns its space when you need to *reuse* palindrome-check results — e.g. Palindrome Partitioning ([`19_Dynamic_Programming.md` §7.b](19_Dynamic_Programming.md#mcm-palindrome-partition)).

**🔍 Dry Run — `"babad"`**

| Center | Odd expansion | Even expansion | Best found |
|:---|:---|:---|:---|
| i=0, 'b' | "b" (len 1) | "b","ba" — 'b'≠'a' | "b" |
| i=1, 'a' | "a"→"bab" (len 3) | "a","ab" — 'a'≠'b' | **"bab"** |
| i=2, 'b' | "b"→"aba" (len 3) | "b","ba" — 'b'≠'a' | **"bab"** (tied) |
| i=3, 'a' | "a" (len 1) | "a","ad" — 'a'≠'d' | "bab" |
| i=4, 'd' | "d" (len 1) | — (end of string) | "bab" |

Result: `"bab"` (length 3, starting at index 0).

<details>
<summary><b>💡 Insight: Approach 2 — DP Tabulation · O(n²) time, O(n²) space 🔥</b></summary>

Strictly worse than expand-around-center — same time, O(n²) space instead of O(1). Worth knowing only because it generalises to the other palindrome-DP problems (longest palindromic *subsequence*, min insertions), where the table genuinely earns its keep.

`dp[i][j]` = true if `s[i..j]` is a palindrome.

**Filling rules:**
- All single characters: `dp[i][i] = true`
- Two characters: `dp[i][i+1] = (s[i] == s[i+1])`
- Length ≥ 3: `dp[i][j] = (s[i] == s[j]) && dp[i+1][j-1]`
- Track the longest `j - i + 1` where `dp[i][j]` is true.

```java
public class Solution {
    public String longestPalindrome(String s) {
        int n = s.length();
        boolean[][] dp = new boolean[n][n];
        int start = 0, maxLen = 1;

        // All single chars are palindromes
        for (int i = 0; i < n; i++)
            dp[i][i] = true;

        // Check length 2
        for (int i = 0; i < n - 1; i++) {
            if (s.charAt(i) == s.charAt(i + 1)) {
                dp[i][i + 1] = true;
                start = i;
                maxLen = 2;
            }
        }

        // Check lengths 3 to n (fill diagonally)
        for (int len = 3; len <= n; len++) {
            for (int i = 0; i + len - 1 < n; i++) {
                int j = i + len - 1;
                if (s.charAt(i) == s.charAt(j) && dp[i + 1][j - 1]) {
                    dp[i][j] = true;
                    if (len > maxLen) {
                        maxLen = len;
                        start = i;
                    }
                }
            }
        }
        return s.substring(start, start + maxLen);
    }
}
```

**⚡ Time Complexity:** O(n²)  
**💾 Auxiliary Space:** O(n²) — 2D dp table

---

</details>
<br/>

| Approach | Time | Space | Notes |
|:---|:---:|:---:|:---|
| Brute force | O(n³) | O(1) | Check every substring |
| DP table | O(n²) | O(n²) | Worth it only to reuse palindrome checks |
| **Expand around center** | **O(n²)** | **O(1)** | Best for interviews 🎯 |
| Manacher's Algorithm | O(n) | O(n) | Optimal, rarely asked |

---

<a id="12-encode-and-decode-strings"></a>
## 12. Encode and Decode Strings 🔥

🧬 **Problem Statement:** Design an algorithm to **encode** a list of strings into a single string (for transmission over a network) and **decode** it back into the original list. The strings may contain **any** characters — digits, spaces, and would-be delimiters included.

**🎯 Practice Problem:** [GFG — Encode and Decode Strings](https://www.geeksforgeeks.org/problems/encode-and-decode-strings/1) 🔥

> 🔒 **LeetCode 271 is premium-locked** — [leetcode.com/problems/encode-and-decode-strings](https://leetcode.com/problems/encode-and-decode-strings/) needs a subscription. Submit against [**GFG**](https://www.geeksforgeeks.org/problems/encode-and-decode-strings/1) (email/Google signup) or [NeetCode](https://neetcode.io/problems/string-encode-and-decode/question) (Google/GitHub, and it keeps LC's `List<String>` signature). [LintCode 659](https://www.lintcode.com/problem/659/) also mirrors it but demands a **phone number**. Interviewers still call it "LC 271", so keep the number. Also written up in [`07_Hashing.md` §16](07_Hashing.md#16-encode-and-decode-strings) — same length-prefix protocol, framed as hashing/key-design rather than string manipulation.

> ⚠️ **GFG's harness types the parameter and return as `ArrayList`, not `List`** — an *Effective Java* Item 64 violation you cannot fix locally, since the judge compiles against that signature. Don't let it into muscle memory: keep the real method `List`-typed and submit a two-line shim (`public ArrayList<String> decode(String s) { return new ArrayList<>(decodeImpl(s)); }`). The code below is the interview-shaped version and stays `List`-typed on purpose.

**Examples:**
- **Input:** `["lint","code"]` → **Encoded:** `"4#lint4#code"` → **Decoded:** `["lint","code"]`
- **Input:** `["we","say",":","yes"]` → **Encoded:** `"2#we3#say1#:3#yes"` → **Decoded:** `["we","say",":","yes"]`

> ⚠️ **Why a plain delimiter fails:** Joining with `,` (or any single character) breaks the moment a string *contains* that character — `["a,b","c"]` would be indistinguishable from `["a","b","c"]`.

<details>
<summary><b>🐛 Bug: the delimiter attempt that passed GFG — three separate defects</b></summary>

A two-character delimiter (`":;"`) plus `String.split` was accepted by the GFG judge and is still wrong. A multi-character separator is not safer than a single one — it just collides less often on weak test data. Recorded because the accept is the misleading part.

```java
private final String DELIMITER = ":;";

public String encode(String arr[]) {
    StringBuilder sb = new StringBuilder();
    for (String s : arr) {
        if (sb.length() > 0) sb.append(DELIMITER);   // ← defect 1
        sb.append(s);
    }
    return sb.toString();
}

public ArrayList<String> decode(String str) {
    return new ArrayList<>(Arrays.stream(str.split(DELIMITER))   // ← defects 2 & 3
                                 .collect(Collectors.toList()));
}
```

| # | Defect | Failing input | Produces | Should be |
|:---:|:---|:---|:---|:---|
| 1 | Guard tests the **buffer**, not the position — a leading empty string skips its delimiter | `["", "a"]` | `["a"]` | `["", "a"]` |
| 2 | `split` **discards trailing empty strings** by default | `["a", ""]` | `["a"]` | `["a", ""]` |
| 3 | **Delimiter collision** — the actual point of the problem | `["a:;b"]` | `["a", "b"]` | `["a:;b"]` |

- Defect 1 is `if (sb.length() > 0)` — must be an index check (`i > 0`), and has nothing to do with delimiters.
- Defect 2 needs `split(DELIMITER, -1)` to retain trailing empties.
- **Defect 3 cannot be fixed by choosing a better delimiter.** The spec allows any of the 256 ASCII characters in the payload, so every separator is a legal byte. Only length-prefixing is content-agnostic.

> ⚠️ **Latent trap that didn't fire:** `split` takes a **regex**, not a literal. `:;` has no metacharacters so it behaved; `.` or `|` would have split on every character.

Also `new ArrayList<>(Arrays.stream(x).collect(Collectors.toList()))` collects twice — `new ArrayList<>(Arrays.asList(x))` does it in one pass.

---

</details>
<br/>

> 💡 **Key Insight:** Use **length-prefix encoding**. Before each string write its **length** followed by a sentinel `#`: `<len>#<string>`. The decoder reads digits up to `#` to learn the length `L`, then consumes **exactly `L` characters** — completely **content-agnostic**, so the payload may itself contain `#`, digits, anything.

```mermaid
graph LR
    A["Original list<br/>['lint', 'code']"] --> B["encode()"]
    B --> C["'4#lint4#code'"]
    C --> D["decode()"]
    D --> E["List restored<br/>['lint', 'code']"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class A primary
    class C primary
    class B secondary
    class D secondary
    class E success
```

**Algorithm:**
- **Encode:** for each string `s`, append `s.length() + "#" + s`.
- **Decode:** repeatedly — read digits until `#` to get the length `L`, slice the next `L` characters as the string, then jump the cursor past it.

```java
import java.util.*;

public class Codec {
    // Encodes a list of strings to a single string.
    public String encode(List<String> strs) {
        StringBuilder sb = new StringBuilder();
        for (String s : strs) {
            sb.append(s.length()).append('#').append(s);
        }
        return sb.toString();
    }

    // Decodes a single string back to a list of strings.
    public List<String> decode(String s) {
        List<String> result = new ArrayList<>();
        int i = 0;
        while (i < s.length()) {
            // read the length prefix up to the '#' delimiter
            int j = i;
            while (s.charAt(j) != '#') {
                j++;
            }
            int len = Integer.parseInt(s.substring(i, j));

            // content is exactly `len` characters after the '#'
            String str = s.substring(j + 1, j + 1 + len);
            result.add(str);

            // advance cursor past this encoded chunk
            i = j + 1 + len;
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(N) for both encode and decode, where N = total characters across all strings  
**💾 Auxiliary Space:** O(N) — for the encoded string / decoded list

> 🔑 **Why length-prefix beats escaping:** An escaping scheme (e.g. doubling a reserved `#` to `##`) works but forces a stateful, character-by-character scan. Length-prefix lets the decoder **skip** straight over each payload — simpler, and impossible to confuse with content.

---

<a id="13-pattern-searching"></a>
## 13. Pattern Searching 💤

🔍 **Problem Statement:** For a given string and a pattern, find all occurrences of the pattern in the string.

**🎯 Practice Problem:** [LeetCode 28 — Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/description/) ⚡

> ⚠️ **A frequency array does NOT solve this.** Character counting is **order-blind**, so it answers *"is this window an anagram of the pattern?"* — the anagram-search question — not substring search. With `haystack = "cba"`, `needle = "abc"`, the frequency arrays match at window 0, so that method returns `0` where the answer is `-1`. Every permutation inside the haystack is a false positive. Substring search compares **positionally**: same sliding window, `haystack.charAt(i + j) == needle.charAt(j)` instead of `Arrays.equals`.

> 🧠 **`haystack.indexOf(needle)` is a legitimate answer, but it is not O(n + m).** Java's `String.indexOf` is the naive O(n·m) scan, not KMP — the same caveat as `(s1+s1).contains(s2)` in [§9](#9-check-if-strings-are-rotations). Asked for complexity, say **O(n·m)** and offer KMP ([§15](#15-kmp-algorithm)) as the linear alternative. Calling the library version linear is the trap.

```mermaid
graph TD
    A["Pattern Searching Algorithms"] --> B["Naive O n-m+1 * m"]
    A --> C["Naive Distinct O n"]
    A --> D["Rabin-Karp O n+m avg"]
    A --> E["KMP O n"]
    A --> F["Boyer-Moore O mn worst"]
    A --> G["Suffix Tree O m"]
    A --> H["Z Algorithm O n+m"]

    classDef root      fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef danger    fill:#DC2626,stroke:#DC2626,color:#fff
    classDef warning   fill:#D97706,stroke:#D97706,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff

    class A root
    class B danger
    class C warning
    class D secondary
    class E success
    class F warning
    class G success
    class H secondary
```

**Examples:**
- **Input:** `Text: "mississippi"`, `Pattern: "iss"`  
  **Output:** `[1, 4]` (Pattern is present at 1st and 4th indexes)
- **Input:** `Text: "banana"`, `Pattern: "ana"`  
  **Output:** `[1, 3]`
- **Input:** `Text: "abracadabra"`, `Pattern: "abra"`  
  **Output:** `[0, 7]`
- **Input:** `Text: "testtext"`, `Pattern: "test"`  
  **Output:** `[0]`
- **Input:** `Text: "aaaaa"`, `Pattern: "aa"`  
  **Output:** `[0, 1, 2, 3]` (Pattern is present everywhere)
- **Input:** `Text: "abcabad"`, `Pattern: "abcd"`  
  **Output:** `-1` (Pattern is not present)

🔍 It is a very common problem in computer science. Examples:- File searching, DNA matching, and regular expression searching. Therefore there exist multiple algorithms for its solution.

Consider **m** as the pattern length and **n** as the text length, where 1 ≤ m ≤ n.

| Algorithm | Time Complexity | Preprocessing |
|:---|:---|:---|
| **Naive** | O((n - m + 1) × m) | No Preprocessing |
| **Naive (Distinct Characters)** | O(n) | No Preprocessing |
| **Rabin-Karp** | O((n - m + 1) × m) — better on average | Preprocess Pattern |
| **KMP** | O(n) | Preprocess Pattern |
| **Boyer-Moore** | O(mn) worst case, often O(n/m) in practice | Preprocess Pattern |
| **Suffix Tree** | O(m) | Preprocess Text |
| **Z Algorithm** | O(n + m) | Preprocess Text |

> ✅ **What to do — read the table, solve the problem, skip the code.** The comparison table above is the deliverable: be able to *name* the options and their trade-offs ("naive is O(nm); Rabin-Karp is O(n+m) average via rolling hash; KMP is O(n) worst case via a prefix function"). Then go close out [LC 28](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/description/) — it is solvable with `indexOf` or a naive double loop in five minutes, and it is the only live practice problem in §13–§15.
>
> The two implementations below are collapsed because neither is ever asked: the plain naive scan you can rewrite from scratch on demand, and the "distinct characters in pattern" optimisation is a textbook curiosity that relies on an assumption no interviewer will hand you.

<details>
<summary><b>💤 Low-yield — naive pattern-search implementations (collapsed)</b></summary>

#### Naive Pattern Searching

🔍 This approach searches for all occurrences of a given pattern in a given string using a sliding window approach. It iterates through the main string, comparing substrings of equal length to the pattern. When a match is found, it records the starting index.

```mermaid
flowchart TD
    A["Start: Text & Pattern"] --> B["Slide window through text"]
    B --> C["Compare pattern with<br/>current window"]
    C --> D{"Match found?"}
    D -->|Yes| E["Record starting index"]
    D -->|No| F["Move window forward"]
    E --> F
    F --> G{"More windows?"}
    G -->|Yes| C
    G -->|No| H["Return all indices"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff
    classDef decision  fill:#D97706,stroke:#D97706,color:#fff

    class A primary
    class B secondary
    class C secondary
    class E success
    class H success
    class D decision
    class G decision
```
```java
import java.util.ArrayList;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        System.out.println(patternSearch("mississippi", "iss")); // [1, 4]
    }

    private static List<Integer> patternSearch(String text, String pattern) {
        int m = pattern.length(), n = text.length();
        List<Integer> result = new ArrayList<>();

        for (int i = 0; i <= n - m; i++) {
            int j;
            for (j = 0; j < m; j++) {
                if (pattern.charAt(j) != text.charAt(i + j)) {
                    break;
                }
            }
            if (j == m) {
                result.add(i);
            }
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O((n – m + 1) * m) (The first for loop runs for (n – m + 1) and the second loop runs for m times)    
**💾 Auxiliary Space:** O(1)

---

#### Improve Naive Algorithm for Pattern Searching having Distinct Characters in Pattern

⚡ We are **considering** that the **pattern contains distinct characters**(doesn't have duplicates). Example:- Text = "ABCABCDABCD", Pattern = "ABCD". O/P: [3, 7]
```java
import java.util.ArrayList;
import java.util.List;

public class Test {
    public static void main(String[] args) {
        System.out.println(patternSearch("ABCABCDABCD", "ABCD"));
    }

    private static List<Integer> patternSearch(String text, String pattern) {
        int m = pattern.length();
        int n = text.length();
        List<Integer> result = new ArrayList<>();

        for (int i = 0; i <= n - m;) {
            int j;
            for (j = 0; j < m; j++) {
                if (pattern.charAt(j) != text.charAt(i + j)) {
                    break;
                }
            }

            if (j == m) {
                result.add(i);
            }

            if (j == 0) {
                i++;
            } else {
                i = i + j;
            }
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(n)  
**💾 Auxiliary Space:** O(1)

---

</details>
<br/>

---

<a id="14-rabin-karp-algorithm"></a>
## 14. Rabin Karp Algorithm 💤

🔐 The Rabin-Karp algorithm is a string-searching algorithm that uses hashing to find any one of a set of pattern strings in a text. It is **particularly effective when searching for multiple patterns or when the pattern length is short relative to the text**.

**🎯 Practice Problem:** [LeetCode 28 — Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/description/) ⚡

Key Points:-

  * **Hashing** : It **computes** a **hash value for** the **pattern** **and** the **text substrings of the same length**. It uses a rolling hash function to efficiently compute hash values for the subsequent substrings.
  * **Matching** : **If the hash values match** , it performs a detailed comparison of the substrings. If the **detailed comparison** also matches, it confirms the occurrence of the pattern.

```mermaid
flowchart TD
    A["Start: Text & Pattern"] --> B["Compute hash of pattern"]
    B --> C["Compute hash of first<br/>text window"]
    C --> D{"Hash values match?"}
    D -->|Yes| E["Compare characters<br/>character by character"]
    D -->|No| F["Rolling hash: Compute<br/>next window hash"]
    E --> G{"Exact match?"}
    G -->|Yes| H["Pattern found!"]
    G -->|No| F
    F --> I{"More windows?"}
    I -->|Yes| D
    I -->|No| J["Search complete"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff
    classDef warning   fill:#D97706,stroke:#D97706,color:#fff
    classDef decision  fill:#D97706,stroke:#D97706,color:#fff

    class A primary
    class B secondary
    class C secondary
    class E secondary
    class F secondary
    class H success
    class J warning
    class D decision
    class G decision
    class I decision
```

Steps:

  * Compute the hash value of the pattern.
  * Compute the hash value of the first substring of the text with the same length as the pattern.
  * Slide the pattern over the text: Recompute the hash for the next substring using the rolling hash function. Compare the hash values. If they match, check the substrings for an exact match.
  * Return the starting indices where the pattern occurs in the text.

<img src="img/string_rabin_karp_rolling_hash.png" alt="Rabin-Karp rolling hash — text ABCCBABABAC, pattern BAB: slide i=4→5 (92→57) and hash of every window" width="700">

We will use the following terms:-

  * p: Hash value of pattern
  * t: Hash value of current window of text

> ✅ **What to do — know the idea, do not code it.** Be able to say this out loud: *"Rolling hash. Hash the pattern once, hash the first window, then slide — each new window costs O(1): subtract the leading character's contribution, shift the base, add the trailing character. Compare hashes first, and on a hash match verify character-by-character to rule out a collision."* That is the whole interview payload; the implementation below is collapsed.
>
> 👉 **Do read the insight block after it.** The modular-arithmetic checklist there is the highest-value content in this section and applies far beyond string hashing — counting DP, `nCr mod p`, any "return the answer mod 1e9+7" problem.
>
> ⚠️ The GFG practice problem for this section is **retired** (§17 row 14). The live rolling-hash problems worth a slot are [LC 187 — Repeated DNA Sequences](https://leetcode.com/problems/repeated-dna-sequences/) (the cheap one) and [LC 1044 — Longest Duplicate Substring](https://leetcode.com/problems/longest-duplicate-substring/) (binary search + Rabin-Karp, Hard).

<details>
<summary><b>💤 Low-yield — Rabin-Karp reference implementation (collapsed)</b></summary>

```java
public class Test {
    private final static int d = 256; // Number of characters in the input alphabet
    private final static int q = 101; // A prime number

    public static void main(String[] args) {
        String text = "ABCCBABABAC";
        String pattern = "BAB";
        search(pattern, text);
    }

    public static void search(String pattern, String text) {
        int m = pattern.length();
        int n = text.length();
        int i, j;
        int p = 0; // Hash value for pattern
        int t = 0; // Hash value for text
        int h = 1;

        // Calculate the value of h (d^(m-1) % q)
        for (i = 0; i < m - 1; i++) {
            h = (h * d) % q;
        }

        // Calculate the hash value of the pattern and first substring of text
        for (i = 0; i < m; i++) {
            p = (d * p + pattern.charAt(i)) % q;
            t = (d * t + text.charAt(i)) % q;
        }

        // Slide the pattern over the text one by one
        for (i = 0; i <= n - m; i++) {
            // Check the hash values
            if (p == t) {
                // Hash values match, check the characters
                for (j = 0; j < m; j++) {
                    if (text.charAt(i + j) != pattern.charAt(j)) {
                        break;
                    }
                }

                if (j == m) {
                    System.out.println("Pattern found at index " + i);
                }
            }

            // Calculate hash value for the next substring of text
            if (i < n - m) {
                t = (d * (t - text.charAt(i) * h) + text.charAt(i + m)) % q;

                // We might get negative values, convert to positive
                if (t < 0) {
                    t = (t + q);
                }
            }
        }
    }
}
```

**⚡ Time Complexity:** O(n + m) on average, but O(nm) in the worst case (with many hash collisions)    
**💾 Auxiliary Space:** O(1) (uses a constant amount of extra space regardless of the input size)

---

</details>
<br/>

<details>
<summary><b>💡 Insight: Prefix hashing (range-query variant) + modular arithmetic checklist</b></summary>

Rabin-Karp above uses a **rolling window** — a fixed-length hash sliding across the text to *find a pattern*. The same polynomial-hash math has a second use: precompute **prefix hashes once**, then read *any* substring's value in O(1) to answer **range queries**.

```java
hash[i] = (hash[i-1] * B + s[i]) % MOD;              // prefix hash, base B
// value of s[l..r] (0-indexed, inclusive):
long sub = ((hash[r] - hash[l-1] * pow[r-l+1]) % MOD + MOD) % MOD;
```

Identity: `rangeValue = prefixEnd − prefixBegin · B^(len)`. Same shape as prefix sum (`prefix[r] − prefix[l]`), just with a base-multiplier — see [`patterns/12_Hashing_Prefix_Patterns.md`](patterns/12_Hashing_Prefix_Patterns.md). Instance: [LC 3756 — Concatenate Non-Zero Digits and Multiply by Sum II](https://leetcode.com/problems/concatenate-non-zero-digits-and-multiply-by-sum-ii/) (base 10, digits) — the concatenated number overflows `long`, so it *must* be carried mod p from the start.

**🧮 Modular-arithmetic checklist** (applies far beyond hashing — counting DP, `nCr` mod p):
1. Take `% MOD` at **every** step, not just at the end (the raw value overflows `long` long before you finish).
2. **Subtraction** can go negative → always `((a - b) % MOD + MOD) % MOD`. Addition/multiplication of reduced non-negatives don't need the `+ MOD`.
3. **Precompute powers** `pow[k] = pow[k-1] * B % MOD` — never `Math.pow` (returns `double`, loses precision past ~15 digits).
4. Product of two already-reduced values is `< 1e18` → fits `long` (max ~9.2e18). Reduce after multiplying.
5. Small exact quantities (a digit sum, a count) can stay un-modded if they never overflow — only the compounding value needs mod.
6. **Pick the return type before you pick the algorithm.** Factorial/combinatorial counts outgrow every primitive almost immediately — `int` is safe only to **12** (`13! = 6,227,020,800 > 2³¹−1`), `long` only to **20** (`21! > 2⁶³−1`). The `int` case is the dangerous one: `factorial(13)` wraps to `1932053504`, **still positive** — no exception, no negative value to catch it in a debugger, just a confident wrong answer. Past `n = 20` there is no primitive left: return `BigInteger`, or carry the whole computation mod p from the start.
7. **Under a modulus there is no division.** Once you are working mod p, `a / b` must become `a * inverse(b) % MOD`, with `inverse(x) = x^(MOD−2) % MOD` by Fermat (MOD prime). This is what bites in `nCr mod p` and any "divide by a factorial" step.

---

</details>
<br/>

---

<a id="15-kmp-algorithm"></a>
## 15. KMP Algorithm 💤

⚡ The Knuth-Morris-Pratt algorithm is an efficient string-searching algorithm that uses preprocessing to avoid unnecessary character comparisons.

**🎯 Practice Problem:** [LeetCode 28 — Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/description/) ⚡

> ✅ **What to do — skip the matcher, keep one sentence.** *"`lps[i]` = the length of the longest **proper** prefix of `s[0..i]` that is also a suffix; it is built in O(n), and it lets the matcher resume after a mismatch without ever backtracking in the text."* That sentence is the entire interview payload — KMP is almost never asked to implement at product companies, which is why this section is 💤 and collapsed below.
>
> ⚠️ Its GFG practice problem is **retired** (see §16 row 16), so there is nothing here to drill. If you want the LPS array to actually pay off, the returns are in [LC 1392 — Longest Happy Prefix](https://leetcode.com/problems/longest-happy-prefix/) (the answer is literally `lps[n-1]`) and [LC 459 — Repeated Substring Pattern](https://leetcode.com/problems/repeated-substring-pattern/) — both fall out of the LPS idea alone, no matcher required.

<details>
<summary><b>💤 Low-yield — full LPS construction + KMP matcher (collapsed; read only if you want the derivation)</b></summary>

#### a. Construct the Longest Proper Prefix Suffix Array (LPS)

📐 Understanding the Longest Proper Prefix Suffix Array (LPS) is a prerequisite for the KMP Algorithm.

```mermaid
flowchart TD
    A["String: ababab"] --> B["Compute LPS Array"]
    B --> C["LPS = [0, 0, 1, 2, 3, 4]<br/>(one entry per index 0..5)"]

    A --> D["Proper Prefixes"]
    D --> E["'', 'a', 'ab',<br/>'aba', 'abab', 'ababa'"]

    A --> F["Suffixes"]
    F --> G["'', 'b', 'ab',<br/>'bab', 'abab', 'babab'"]

    C --> H["Longest Common<br/>Prefix-Suffix"]

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff
    classDef warning   fill:#D97706,stroke:#D97706,color:#fff

    class A primary
    class B secondary
    class D secondary
    class F secondary
    class C success
    class E secondary
    class G secondary
    class H warning
```

String = “abc”  
Proper prefixes of the string:- “”, “a”, “ab”  
Suffixes of the given string:- “”, “c”, “bc”, “abc”

Note that “abc” itself is not the proper prefix of “abc”. Whenever we add word “proper” it means resultant length should be < actual length.

String = “abcd”  
Proper prefixes are:- “”, “a”, “ab”, “abc”  
Suffixes are:- “”, “d”, “cd”, “bcd”, “abcd”

For a given string we have to find out the longest proper prefix which is also suffix at every point.

String = “ababab”  
lps[] = {0, 0, 1, 2, 3, 4}

Explanation for string = “ababab”:

  * Index 0 => “a”: No proper prefix = suffix → LPS[0] = 0
  * Index 1 => “ab”: No proper prefix = suffix → LPS[1] = 0
  * Index 2 => “aba”: Prefix “a” = Suffix “a” → LPS[2] = 1
  * Index 3 => “abab”: Prefix “ab” = Suffix “ab” → LPS[3] = 2
  * Index 4 => “ababa”: Prefix “aba” = Suffix “aba” → LPS[4] = 3
  * Index 5 => “ababab”: Prefix “abab” = Suffix “abab” → LPS[5] = 4

String = “abacabad”  
lps[] = {0, 0, 1, 0, 1, 2, 3, 0}

  * Index 0 => “a”: No proper prefix = suffix → LPS[0] = 0
  * Index 1 => “ab”: No proper prefix = suffix → LPS[1] = 0
  * Index 2 => “aba”: Prefix “a” = Suffix “a” → LPS[2] = 1
  * Index 3 => “abac”: No proper prefix = suffix → LPS[3] = 0
  * Index 4 => “abaca”: Prefix “a” = Suffix “a” → LPS[4] = 1
  * Index 5 => “abacab”: Prefix “ab” = Suffix “ab” → LPS[5] = 2
  * Index 6 => “abacaba”: Prefix “aba” = Suffix “aba” → LPS[6] = 3
  * Index 7 => “abacabad”: No proper prefix = suffix → LPS[7] = 0

<img src="img/string_kmp_lps_construction.png" alt="KMP — LPS construction trace for 'abacabad', 10 comparisons, lps = [0,0,1,0,1,2,3,0]" width="700"/>

String = “abbabb”;  
lps[] = {0, 0, 0, 1, 2, 3}

  * Index 0 => “a”: No proper prefix = suffix → LPS[0] = 0
  * Index 1 => “ab”: No proper prefix = suffix → LPS[1] = 0
  * Index 2 => “abb”: No proper prefix = suffix → LPS[2] = 0
  * Index 3 => “abba”: Prefix “a” = Suffix “a” → LPS[3] = 1
  * Index 4 => “abbab”: Prefix “ab” = Suffix “ab” → LPS[4] = 2
  * Index 5 => “abbabb”: Prefix “abb” = Suffix “abb” → LPS[5] = 3

String = “ababc”  
lps[] = {0, 0, 1, 2, 0}

String = “aaaa”  
lps[] = {0, 1, 2, 3} All characters in string are same.

String = “abcd”  
lps[] = {0, 0, 0, 0} All characters in string are different.

Naive program to find the LPS array for a given string.
```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        String string = "abacabad";
        System.out.println(Arrays.toString(lps(string)));
    }

    private static int[] lps(String s) {
        int[] lps = new int[s.length()];
        for (int i = 0; i < s.length(); i++) {
            lps[i] = longPropPreSuff(s, i + 1);
        }
        return lps;
    }

    private static int longPropPreSuff(String s, int n) {
        for (int len = n - 1; len > 0; len--) {
            boolean flag = true;
            for (int i = 0; i < len; i++) {
                if (s.charAt(i) != s.charAt(n - len + i)) {
                    flag = false;
                }
            }
            if (flag == true) {
                return len;
            }
        }
        return 0;
    }
}
```

**⚡ Time Complexity:** O(n³)  
**💾 Auxiliary Space:** O(n)

<details>
<summary><b>🤔 Doubt: Why is `len = lps[len - 1]` on mismatch and not `len = 0`?</b></summary>

When `str[i] != str[len]` and `len != 0`, we fall back to `lps[len - 1]` instead of resetting to 0 because we haven't lost all prefix-suffix overlap — only the **longest** match. `lps[len - 1]` gives the length of the **next-longest** proper prefix that is also a suffix for the portion already matched, so we resume from there without starting over.

**Example:** Pattern = `"aabaa"`, building LPS at index 4:
- `str[4]='a'`, `len=2` (prefix `"aa"` matched so far)
- `str[4]='a'` vs `str[2]='b'` → mismatch
- Fall back: `len = lps[1] = 1` (next longest prefix-suffix of `"aa"` is just `"a"`)
- `str[4]='a'` vs `str[1]='a'` → match → `lps[4] = 2` ✅

If we reset `len = 0`, we'd miss that `"a"` is still a valid prefix match and incorrectly compute `lps[4] = 1`.

---

</details>
<br/>

⚡ How can we optimize it? We can use already computed LPS value. At index i, we have already computed LPS from 0 to i-1. Therefore we can use existing computed LPS value.

Basic Idea:

  1. If len = lps[i-1] and str[len] and str[i] are same then lps[i] = len + 1
  2. If str[i] and str[len] are not same.

  * If len == 0, then lps[i] = 0
  * Else, we recursively apply lps[] as len = lps[len-1] then compare str[i] with str[len].

```mermaid
flowchart TD
    A["Compute LPS Array"] --> B["Initialize: len = 0, i = 1"]
    B --> C{"i < string.length?"}
    C -->|No| Z["Return LPS Array"]
    C -->|Yes| D{"str[i] == str[len]?"}
    D -->|Yes| E["len++<br/>lps[i] = len<br/>i++"]
    D -->|No| F{"len == 0?"}
    F -->|Yes| G["lps[i] = 0<br/>i++"]
    F -->|No| H["len = lps[len-1]"]
    E --> C
    G --> C
    H --> D

    classDef primary   fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success   fill:#059669,stroke:#059669,color:#fff
    classDef decision  fill:#D97706,stroke:#D97706,color:#fff

    class A primary
    class B secondary
    class Z success
    class E secondary
    class G secondary
    class H secondary
    class C decision
    class D decision
    class F decision
```

#### b. KMP Pattern Searching Algorithm

🔍 Once the LPS array is constructed, KMP uses it to skip redundant comparisons while sliding the pattern over the text. Instead of re-matching characters we already know will match, we consult the LPS array to jump ahead intelligently.

**Core Idea:** Maintain two pointers — `i` (index in text) and `j` (index in pattern). On a match, advance both. On a mismatch, use LPS to reposition `j` without ever moving `i` backward.

#### Algorithm Steps

```text
Initialize: i = 0 (text index), j = 0 (pattern index)

While i < n (text length):
  ┌─ CASE 1: Match → text[i] == pattern[j]
  │    → i++, j++
  │    → If j == m (full match found):
  │         Print "Found at index (i - j)"
  │         j = LPS[j - 1]   ← prepare for next potential match
  │
  ├─ CASE 2: Mismatch after some matches → j != 0
  │    → j = LPS[j - 1]      ← skip already-matched prefix
  │    → Do NOT increment i   ← no backtracking in text
  │
  └─ CASE 3: Mismatch at first character → j == 0
       → i++                  ← simply move ahead in text
```

> 💡 **Key Insight:** The text pointer `i` never moves backward. When a mismatch occurs after partial matches, the LPS array tells us the longest prefix of the pattern that is also a suffix of the matched portion — so we can resume matching from there, skipping characters that are guaranteed to match.

#### Dry Run

**Text:** `"ABABDABABCABABCABAB"` (n = 19)
**Pattern:** `"ABABCABAB"` (m = 9)

> ⚠️ **The pattern occurs twice — at index 5 and at index 10 — and they overlap.** The second occurrence starts *inside* the first (`…ABABC[ABAB` — the tail `"ABAB"` of match #1 is the head of match #2). This is precisely what the `j = lps[j-1]` line after a full match is for: it keeps the already-matched suffix instead of resetting `j = 0`, which would skip straight past the overlapping hit. Trace both, or the dry run teaches the wrong lesson.

**Step 1 — Build LPS Array for pattern "ABABCABAB":**

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Pattern | A | B | A | B | C | A | B | A | B |
| LPS | 0 | 0 | 1 | 2 | 0 | 1 | 2 | 3 | 4 |

**Step 2 — KMP Search:**

| Step | i | j | text[i] | pat[j] | Action | Notes |
|:---:|:---:|:---:|:---:|:---:|:---|:---|
| 1 | 0 | 0 | A | A | Match → i=1, j=1 | |
| 2 | 1 | 1 | B | B | Match → i=2, j=2 | |
| 3 | 2 | 2 | A | A | Match → i=3, j=3 | |
| 4 | 3 | 3 | B | B | Match → i=4, j=4 | |
| 5 | 4 | 4 | D | C | Mismatch, j≠0 → j=LPS[3]=2 | Skip via LPS |
| 6 | 4 | 2 | D | A | Mismatch, j≠0 → j=LPS[1]=0 | |
| 7 | 4 | 0 | D | A | Mismatch, j=0 → i=5 | Move ahead |
| 8 | 5 | 0 | A | A | Match → i=6, j=1 | |
| 9 | 6 | 1 | B | B | Match → i=7, j=2 | |
| 10 | 7 | 2 | A | A | Match → i=8, j=3 | |
| 11 | 8 | 3 | B | B | Match → i=9, j=4 | |
| 12 | 9 | 4 | C | C | Match → i=10, j=5 | |
| 13 | 10 | 5 | A | A | Match → i=11, j=6 | |
| 14 | 11 | 6 | B | B | Match → i=12, j=7 | |
| 14 | 12 | 7 | A | A | Match → i=13, j=8 | |
| 14 | 13 | 8 | B | B | Match → i=14, j=9 | **j == m** 🎉 |

**j == m → Pattern found at index i - j = 14 - 9 = 5.**

After finding match: j = LPS[j-1] = LPS[8] = 4. Continue searching...

| Step | i | j | text[i] | pat[j] | Action | Notes |
|:---:|:---:|:---:|:---:|:---:|:---|:---|
| 15 | 14 | 4 | C | C | Match → i=15, j=5 | |
| 16 | 15 | 5 | A | A | Match → i=16, j=6 | |
| 17 | 16 | 6 | B | B | Match → i=17, j=7 | |
| 18 | 17 | 7 | A | A | Match → i=18, j=8 | |
| 19 | 18 | 8 | B | B | Match → i=19, j=9 | **j == m** 🎉 |
| 20 | — | 9 | — | — | i=19 == n, loop ends | |

**j == m again → second occurrence at index i - j = 19 - 9 = 10.**

Note that the four characters `"ABAB"` at indices 10–13 were **never re-read**. They were already consumed as the tail of match #1, and `j = lps[8] = 4` carried that knowledge forward — the text pointer `i` sat at 14 and simply continued. A naive matcher would have restarted at index 6 and re-scanned all of it.

```text
Text:    A B A B D [A B A B C A B A B] C A B A B
Index:   0 1 2 3 4  5 6 7 8 9 10 11 12 13 14 15 16 17 18
                     ↑         └──────────────────────┘
              Match at index 5     Match at index 10 (overlapping)
```

> 🧠 **Why KMP is fast:** In the entire dry run, the text pointer `i` moved strictly forward from 0 to 19 — never backward. Every mismatch either advances `i` or reduces `j` using LPS. The total work is bounded by **2n** operations (at most n advances of `i` + at most n slides of pattern via LPS).

#### Complete Java Implementation

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        String text = "ABABDABABCABABCABAB";
        String pattern = "ABABCABAB";
        KMPSearch(text, pattern);
    }

    static void KMPSearch(String text, String pattern) {
        int n = text.length();
        int m = pattern.length();

        // Step 1: Build LPS array
        int[] lps = computeLPS(pattern);
        System.out.println("LPS Array: " + Arrays.toString(lps));

        // Step 2: Search using LPS
        int i = 0; // index for text
        int j = 0; // index for pattern

        while (i < n) {
            if (text.charAt(i) == pattern.charAt(j)) {
                i++;
                j++;
            }

            if (j == m) {
                // Full pattern matched
                System.out.println("Pattern found at index " + (i - j));
                j = lps[j - 1]; // Look for next occurrence
            } else if (i < n && text.charAt(i) != pattern.charAt(j)) {
                if (j != 0) {
                    j = lps[j - 1]; // Skip using LPS — no backtracking in text
                } else {
                    i++; // First char mismatch — move ahead
                }
            }
        }
    }

    static int[] computeLPS(String pattern) {
        int m = pattern.length();
        int[] lps = new int[m];
        int len = 0; // length of previous longest prefix suffix
        int i = 1;
        lps[0] = 0; // LPS[0] is always 0

        while (i < m) {
            if (pattern.charAt(i) == pattern.charAt(len)) {
                len++;
                lps[i] = len;
                i++;
            } else {
                if (len != 0) {
                    len = lps[len - 1]; // Do NOT increment i
                } else {
                    lps[i] = 0;
                    i++;
                }
            }
        }
        return lps;
    }
}
```

**⚡ Time Complexity:** O(n + m) — O(m) for LPS construction + O(n) for pattern search (text pointer never backtracks)  
**💾 Auxiliary Space:** O(m) — for the LPS array

> 📝 **Note on the 2n bound:** In the search loop, each iteration either increments `i` (at most n times) or decrements `j` via LPS (at most n times total, since `j` can only be incremented n times overall). Therefore the loop runs at most **2n** times.

#### Comparison: Naive vs Rabin-Karp vs KMP

| Feature | Naive | Rabin-Karp | KMP |
|:---|:---:|:---:|:---:|
| **Best Case** | O(n) | O(n + m) | O(n + m) |
| **Worst Case** | O((n-m+1) × m) | O((n-m+1) × m) | O(n + m) |
| **Auxiliary Space** | O(1) | O(1) | O(m) |
| **Preprocessing** | None | Hash computation | LPS array |
| **Backtracking in text** | Yes | No | No ✅ |
| **Hash collisions** | N/A | Possible (spurious hits) | N/A |
| **Multiple pattern search** | Poor | Good 🔥 | Single pattern only |
| **Best suited for** | Short texts | Multiple patterns | Single pattern, worst-case guarantee |

<img src="img/string_matching_comparison.png" alt="Pattern matching comparison — Naive vs Rabin-Karp vs KMP across time/space/features" width="700">

---

</details>
<br/>

---

<a id="16-quick-reference-all-practice-problems"></a>
## 16. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode**, **GeeksforGeeks**, and **Naukri** problem referenced in this document, organized by topic.

### 🟡 Basic Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | Frequency of Characters *(GFG retired)* | GFG | 🟢 Easy | [§3 Frequency of Characters](#3-frequency-of-characters) | 🔥 High |
| 2 | [Is Subsequence](https://leetcode.com/problems/is-subsequence/description/) | LC/GFG | 🟢 Easy | [§4 Check if a string is a subsequence of other](#4-check-if-a-string-is-a-subsequence-of-other) | 🔥 High |
| 3 | [Longest Word in Dictionary through Deleting](https://leetcode.com/problems/longest-word-in-dictionary-through-deleting/) | LC | 🟡 Medium | [§4.a Longest Word through Deleting](#4a-lc-524-longest-word-in-dictionary-through-deleting) | ⚡ Medium |
| 4 | [Valid Anagram](https://leetcode.com/problems/valid-anagram/description/) | LC/GFG | 🟢 Easy | [§5 Check for Anagram](#5-check-for-anagram) | 🔥🔥 Very High |
| 5 | Leftmost Repeating Character *(GFG retired)* | GFG | 🟢 Easy | [§6 Leftmost Repeating Character](#6-leftmost-repeating-character) | ⚡ Medium |
| 6 | [First Unique Character in a String](https://leetcode.com/problems/first-unique-character-in-a-string/description/) | LC/GFG | 🟢 Easy | [§7 Leftmost Non-repeating element](#7-leftmost-non-repeating-element) | ⚡ Medium |
| 7 | [Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/description/) | LC | 🟡 Medium | [§8.a LC 151 (space-delimited)](#8a-lc-151-reverse-words-in-a-string) | 🔥🔥 Very High |
| 7.a | [Reverse words in a given string](https://www.geeksforgeeks.org/problems/reverse-words-in-a-given-string5459/1) | GFG | 🟢 Easy | [§8.b GFG (dot-delimited)](#8b-gfg-reverse-words-dot-delimited) | ⚡ Medium |

### 🔴 Advanced Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 8 | [Rotate String](https://leetcode.com/problems/rotate-string/) | LC | 🟢 Easy | [§9 Check if Strings are Rotations](#9-check-if-strings-are-rotations) | 🔥 High |
| 9 | [Greatest Common Divisor of Strings](https://leetcode.com/problems/greatest-common-divisor-of-strings/) | LC | 🟢 Easy | [§9 Check if Strings are Rotations](#9-check-if-strings-are-rotations) | ⚡ Medium |
| 10 | [Palindromic Substrings](https://leetcode.com/problems/palindromic-substrings/description/) | LC | 🟡 Medium | [§10 Palindromic Substrings](#10-palindromic-substrings) | 🔥 High |
| 11 | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) | LC | 🟡 Medium | [§11 Longest Palindromic Substring](#11-longest-palindromic-substring) | 🔥🔥 Very High |
| 12 | [Encode and Decode Strings](https://www.geeksforgeeks.org/problems/encode-and-decode-strings/1) *(LC 271 🔒 premium)* | GFG | 🟡 Medium | [§12 Encode and Decode Strings](#12-encode-and-decode-strings) | 🔥 High |
| 13 | [Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/description/) | LC/GFG | 🟢 Easy | [§13 Pattern Searching](#13-pattern-searching) | ⚡ Medium |
| 14 | Search Pattern (Rabin-Karp Algorithm) *(GFG retired)* | GFG | 🟡 Medium | [§14 Rabin Karp Algorithm](#14-rabin-karp-algorithm) | ⚡ Medium |
| 15 | [Concatenate Non-Zero Digits and Multiply by Sum II](https://leetcode.com/problems/concatenate-non-zero-digits-and-multiply-by-sum-ii/) | LC | 🔴 Hard | [§14 Rabin Karp — prefix-hash insight](#14-rabin-karp-algorithm) | 💤 Low |
| 16 | Search Pattern (KMP Algorithm) *(GFG retired)* | GFG | 🔴 Hard | [§15 KMP Algorithm](#15-kmp-algorithm) | 💤 Low |

### 📊 Difficulty Distribution

```text
🟢 Easy / Basic  :  8 problems  (47%)
🟡 Medium        :  7 problems  (41%)
🔴 Hard          :  2 problems  (12%)
─────────────────────────────
📌 Total         : 17 problems
🔗 LeetCode      : 12 problems
🔗 GeeksforGeeks :  9 problems
```

> 💡 **Tip:** Start with 🟢 Easy problems to build fundamentals, then progress to 🟡 Medium. The 🔴 Hard problems are frequently asked in **FAANG** interviews.

---

<a id="17-section-coverage-tracker"></a>