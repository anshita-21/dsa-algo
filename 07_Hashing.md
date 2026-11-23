# Hashing Data Structure

**Hashing Data Structure** | Hashing is mainly used to introduce Dictionaries where we have key, value pair. It is also used to use Sets. The set can have only unique values. In Map/Dictionary keys are Set type therefore they are also unique. The most interesting fact about hashing is it provides search, insert, and delete in O(1) time on average.

> ### 🎯 Interview Relevance Guide — Theory Sections
>
> #### 🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**Comparison Table**](#2-why-hashing) | Interviewers love asking "why hashing over BST?" — know the O(1) vs O(log n) tradeoff |  
> | [**When NOT to use Hashing**](#2-why-hashing) | Frequently asked — closest value, sorted order, prefix search |  
> | [**Hash Function basics**](#4-hashing) | Know how `key % m` works, why uniform distribution matters |  
> | [**Collision Handling overview**](#5-collision-handling) | Know Chaining vs Open Addressing at a high level |  
> | [**Chaining concept + performance**](#chaining) | Load factor α = n/m, expected search time O(1 + α) — asked in theory rounds |  
> | [**HashSet in Java**](#6-hashset-in-java) · [**HashMap in Java**](#7-hashmap-in-java) | You'll use these in every coding round — must know the API |
>
> #### ⭐ Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**Direct Address Table**](#3-direct-address-table) | Helps explain *why* hashing exists — useful for conceptual understanding, rarely asked directly |  
> | [**Linear Probing concept**](#linear-probing) | Know the idea (check i+1, i+2...) but don't memorize the walkthrough |  
> | [**Clustering**](#clustering) | Just know it's a problem with linear probing, quadratic probing partially solves it |  
> | [**Chaining vs Open Addressing**](#chaining-vs-open-addressing) | Know cache-friendliness of open addressing vs simplicity of chaining — 1-2 lines is enough |
>
> #### 🔵 Safe to Skip (Low Interview Value)
>
> | Section | Why |  
> |:---|:---|  
> | **Direct Address Table Java implementation** | Nobody asks you to code a DAT |  
> | **Chaining full Java implementation** | You won't be asked to implement a HashMap from scratch in most interviews |  
> | [**Double Hashing detailed walkthrough**](#double-hashing) | Too deep — just know it exists and avoids clustering |  
> | [**Open Addressing full Java implementation**](#implementation-of-open-addressing) | Implementation details of linear probing with `-1`/`-2` markers — too low-level |  
> | **Wrapper class for -1/-2 edge case** | Very niche edge case handling |  
> | **Performance analysis formula** (E = 1/(1-α)) | Academic — unlikely in coding interviews |  
> | **Universal Hashing** | One-liner mention, no practical interview value |
>
> 💡 **~40% of the theory is interview-relevant.** Focus on the **conceptual understanding** (what hashing is, why O(1), collision handling strategies, load factor) and the **Java API** (HashSet/HashMap). Skip the **detailed implementations** and **mathematical proofs**. Your time is better spent on the **15 problem sections** that follow.

---

<a id="1-table-of-contents"></a>
## 1. Table of Contents 💤

- [2. Why Hashing? 🔥🔥](#2-why-hashing)
- [3. Direct Address Table ⚡](#3-direct-address-table)
- [4. Hashing 🔥🔥](#4-hashing)
- [5. Collision Handling 🔥](#5-collision-handling)
- [6. HashSet in Java 🔥🔥](#6-hashset-in-java)
- [7. HashMap in Java 🔥🔥](#7-hashmap-in-java)

🟢 **Counting & Frequency**
  - [8. Count Distinct Elements in Array ⚡](#8-count-distinct-elements-in-array)
  - [9. Frequencies of Array Elements 🔥🔥](#9-frequencies-of-array-elements)
  - [10. In-Place Frequency Count in an Array 🔥](#10-in-place-frequency-count-in-an-array)
  - [11. Top K by Frequency Pattern — LC 347 · 451 · 692 🔥🔥](#11-top-k-by-frequency-pattern--lc-347--451--692)
  - [12. Valid Anagram 🔥🔥](#12-valid-anagram)
  - [13. Group Anagrams 🔥🔥](#13-group-anagrams)
  - [14. Contains Duplicate 🔥🔥](#14-contains-duplicate)
  - [15. Valid Sudoku ⚡](#15-valid-sudoku)
  - [16. Encode and Decode Strings 🔥](#16-encode-and-decode-strings)

🔵 **Set Operations & Pairing**
  - [17. Intersection of Two Array 🔥](#17-intersection-of-two-array)
  - [18. Union of two unsorted Array ⚡](#18-union-of-two-unsorted-array)
  - Pair sum / Two Sum → [Searching §13a](06_Searching.md#a-pair-sum-in-unsorted-array)

🟡 **Prefix Sum + Hashing**
  - [19. Subarray with Zero Sum 🔥](#19-subarray-with-zero-sum)
  - [20. Subarray With Given Sum 🔥](#20-subarray-with-given-sum)
  - [21. Count Subarray with Given Sum 🔥🔥](#21-count-subarray-with-given-sum)
  - [22. Longest Subarray with given Sum 🔥🔥](#22-longest-subarray-with-given-sum)
  - [23. Longest Subarray with Equal Number of 0's and 1's 🔥🔥](#23-longest-subarray-with-equal-number-of-0s-and-1s)
  - [24. Longest Common Span with Same Sum in Two Binary Arrays ⚡](#24-longest-common-span-with-same-sum-in-two-binary-arrays)

🔴 **Advanced Hashing**
  - [25. Longest Consecutive Subsequence 🔥🔥](#14-longest-consecutive-subsequence)
  - [26. More Than n/k Occurrences 🔥](#26-more-than-nk-occurrences)

📊 **Reference**

---

<a id="2-why-hashing"></a>
## 2. Why Hashing? 🔥🔥

| Data Structure | Search | Insert | Delete |
|:---|:---:|:---:|:---:|
| Sorted Array | O(log n) | O(n) | O(n) |
| Unsorted Array | O(n) | O(1) | O(n) |
| Binary Search Tree | O(log n) | O(log n) | O(log n) |
| **Hashing** | **O(1)** | **O(1)** | **O(1)** |

**Hashing is not useful in these cases**:

1. Finding the closest value (Like if the key is not present then find the nearest smaller/greater value)
2. Keeping data in sorted order.
3. Prefix searching.

In the case of the 1st and 2nd points, we generally use the AVL tree or Red-Black tree. For 3rd point, we use the Trie data structure.

**Applications of Hashing**  
After Array/ArrayList, hashing (Hashtable/HashMap) is the most commonly used data structure in computer science. Here are a few common applications of hashing:-

  1. Dictionaries
  2. Database Indexing
  3. Cryptography
  4. Caches
  5. Symbol Tables in Compilers/Interpreters
  6. Routers
  7. Getting data from databases

---

<a id="3-direct-address-table"></a>
## 3. Direct Address Table ⚡

💭 Imagine a situation where you have 1000 keys with values from 0 to 999, how would you implement the following in O(1) time:-

  1. 🔍 Search
  2. ➕ Insert
  3. ❌️ Delete

Sample operations to perform:- insert(10), insert(20), search(10), search(20), delete(119), and etc.

To implement search, insert, and delete operations in O(1) time for a set of keys with values from 0 to 999, you can use a Direct Address Table (DAT). This approach leverages the fact that the range of keys is known and limited.

Direct Address Table Implementation:-

  1. **Initialize the Table** : Create an array of size 1000. Each index in the array represents a key.
  2. **Insert Operation** : Directly place the value at the index corresponding to the key. Assuming -1 indicates the key is not present.
  3. **Search Operation** : Directly access the value at the index corresponding to the key. Array has random access therefore it can be done in O(1).
  4. **Delete Operation** : Set the value at the index corresponding to the key to -1 to indicate deletion.

```java
public class DirectAddressTable {
    private int[] table;

    public DirectAddressTable() {
        table = new int[1000];
        // Initialize all keys to -1 (indicating empty)
        for (int i = 0; i < table.length; i++) {
            table[i] = -1;
        }
    }

    public void insert(int key, int value) {
        table[key] = value;
    }

    public int search(int key) {
        return table[key];
    }

    public void delete(int key) {
        table[key] = -1;
    }

    public static void main(String[] args) {
        DirectAddressTable dat = new DirectAddressTable();
        dat.insert(105, 500);
        System.out.println("Value at key 105: " + dat.search(105));
        dat.delete(105);
        System.out.println("Value at key 105 after deletion: " + dat.search(105));
    }
}
```

Even if our keys are from 1000 – 1999 then still we can use them as table[i-1000].

**Limitation of Direct Address Table**

The Direct Address Table (DAT) is highly efficient for certain scenarios, but it does come with a few limitations:

  * **Space Utilization** : High Memory Usage. It requires a large amount of memory proportional to the key range. If the key range is large but sparsely populated, it can be inefficient.
  * **Fixed Key Range** : Rigid Structure. It only works well when the key range is known and limited. It’s not suitable for applications where keys can be arbitrary or dynamic.
  * **Lack of Flexibility** : It is not suitable for data types beyond integers without additional mapping logic. We can’t use String/Address as a key.
  * **No Handling of Collisions** : Assumes Unique Keys. It assumes keys are unique and does not inherently handle collisions like hashing does.

---

<a id="4-hashing"></a>
## 4. Hashing 🔥🔥

🔑 Key principles of Hashing:-

1. **Hash Function** — Converts a large range of keys into a smaller, fixed-size range (hash table indices). Ideally distributes keys uniformly to minimize collisions.

2. **Collision Handling** — When two keys map to the same index:
   - **Separate Chaining** — Uses linked lists to store multiple keys at the same index.
   - **Open Addressing** — Finds another empty slot using linear probing, quadratic probing, or double hashing.

3. **Flexibility** — Adapts to various use cases:
   - **Dynamic Range** — Can handle arbitrary key types (integers, strings, etc.) by converting them into a numerical index through the hash function.
   - **Scalability** — Hash tables can grow dynamically to accommodate more keys without significant performance degradation.
```java
import java.util.Map;
import java.util.HashMap;

public class HashingExample {
    public static void main(String[] args) {
        Map<Integer, String> hashMap = new HashMap<>();

        // Insert
        hashMap.put(105, "Alice");
        hashMap.put(210, "Bob");

        // Search
        System.out.println("Key 105: " + hashMap.get(105)); // Output: Alice

        // Delete
        hashMap.remove(105);
        System.out.println("Key 105 after deletion: " + hashMap.get(105)); 
        // Output: null
    }
}
```

How do Hash functions work?

  * It should always map a large key to the same small key.
  * It should generate values from 0 to m-1.
  * It should be fast, O(1) from integer and O(len) for a string of length “len”.
  * It should uniformly distribute large keys into Hash table slots.

<img src="img/hashing_hash_function_mapping.png" alt="Hash Function — keys mapping through hash(key)=key%7 to indices, with collision arrows highlighted" width="700">

Sample hash function:-

```java
public int simpleHash(String key, int tableSize) {
    int hash = 0;
    for (char c : key.toCharArray()) {
        hash += c; 
    }
    return hash % tableSize;
}
```

Example Hash Functions:-

  1. `hash(large_key) = large_key % m`
  2. For strings, weighted sum.  
`str[] = "abcd";`  
`(str[0] * pow(x, 0) + str[1] * pow(x, 1) + str[2] * pow(x, 2) + str[3] * pow(x, 3)) % m`
  3. Universal Hashing:- Universal hashing is a technique used to minimize collisions in hash tables by randomly selecting a hash function from a family of hash functions. A hash function is chosen at random from this family for each new instance of the hash table. This makes it difficult for an adversary to predict which hash function will be used.

---

<a id="5-collision-handling"></a>
## 5. Collision Handling 🔥

🎂 Let us first see the Birthday Paradox. The Birthday Paradox is a fascinating concept in probability theory that demonstrates how counterintuitive probabilities can be. It explores the likelihood that, in a group of people, at least two individuals share the same birthday.

Surprising Result: In a group of just 23 people, there's a more than 50% chance that at least two people have the same birthday. For 70 people, the probability that at least two people share the same birthday is nearly 99.9%.

This isn't because birthdays cluster around specific dates, but rather due to the sheer number of possible pairs. Each person can pair with every other person, rapidly increasing the chance of a match.

⚠️ Now we can imagine how serious the collision problem is. Collisions are bound to happen if we don't know the keys in advance.

If we know the keys in advance, then we can use the perfect hashing method, which guarantees that collision won’t happen. But if we do not know the key in advance, then we use one of the following:-

  1. Chaining
  2. Open Addressing
     * Linear Probing
     * Quadratic Probing
     * Double Hashing

---

<a id="chaining"></a>
### Chaining 🔥

🔗 We maintain an array of LinkedList. The array size is 7 (from 0 to 6). Assume:-  
hash(key) = key % 7  
Input Keys:- 50, 21, 58, 17, 15, 49, 56, 22, 23, 25

Whenever the collision happens we will insert the item at the end of the LinkedList.

<img src="img/hashing_chaining_linked_lists.png" alt="Chaining — hash table with linked list chains off each slot, null for empty indices" width="700">

Let us insert the keys:-

  * 50 % 7 = 1: Stored in Bucket 1.
  * 21 % 7 = 0: Stored in Bucket 0.
  * 58 % 7 = 2: Stored in Bucket 2.
  * 17 % 7 = 3: Stored in Bucket 3.
  * 15 % 7 = 1: Stored in Bucket 1 (collision, added to the list).
  * 49 % 7 = 0: Stored in Bucket 0 (collision, added to the list).
  * 56 % 7 = 0: Stored in Bucket 0 (collision, added to the list).
  * 22 % 7 = 1: Stored in Bucket 1 (collision, added to the list).
  * 23 % 7 = 2: Stored in Bucket 2 (collision, added to the list).
  * 25 % 7 = 4: Stored in Bucket 4.

**Performance of Chaining**

  * m = Number of slots in Hashtable
  * n = Number of keys to be inserted
  * Load factor (α) = n / m
  * Expected chain length = α
  * Expected time to search = O(1 + α)
  * Expected time to insert/delete = O(1 + α)

Data Structures to Store Chains:-

  1. **Linked List** :- It takes O(len) to search, delete, and insert. It is not cache-friendly and uses extra space to store references.
  2. **Dynamic Sized Arrays** (ArrayList in Java):- Due to unsorted order search and delete takes O(len) and insert takes O(1). It is cache-friendly because of its contiguous locations.
  3. **Self Balancing BST** (AVL Tree, Red Black Tree):- It takes O(log n) to search, delete, and insert. It is not cache-friendly.

**Implementation of Chaining Using LinkedList**
```java
import java.util.LinkedList;

class HashMap<K, V> {
    private static final int INITIAL_CAPACITY = 7; // initial capacity of hash table
    private LinkedList<Entry<K, V>>[] buckets;

    public HashMap() {
        buckets = new LinkedList[INITIAL_CAPACITY];
        for (int i = 0; i < INITIAL_CAPACITY; i++) {
            buckets[i] = new LinkedList<>();
        }
    }

    private int getIndex(K key) {
        return key.hashCode() % INITIAL_CAPACITY;
    }

    public void put(K key, V value) {
        int index = getIndex(key);
        LinkedList<Entry<K, V>> bucket = buckets[index];
        for (Entry<K, V> entry : bucket) {
            if (entry.key.equals(key)) {
                entry.value = value; // update value if key already exists
                return;
            }
        }
        bucket.add(new Entry<>(key, value)); // add new entry
    }

    public V get(K key) {
        int index = getIndex(key);
        LinkedList<Entry<K, V>> bucket = buckets[index];
        for (Entry<K, V> entry : bucket) {
            if (entry.key.equals(key)) {
                return entry.value;
            }
        }
        return null; // return null if key is not found
    }

    public void remove(K key) {
        int index = getIndex(key);
        LinkedList<Entry<K, V>> bucket = buckets[index];
        bucket.removeIf(entry -> entry.key.equals(key)); // remove entry if key is found
    }
}

class Entry<K, V> {
    K key;
    V value;

    public Entry(K key, V value) {
        this.key = key;
        this.value = value;
    }
}
```

---

<a id="open-addressing"></a>
### Open Addressing ⚡

📍 Open addressing is an efficient collision resolution technique used in hash tables. Instead of storing all entries that hash to the same index in a linked list (like in chaining), open addressing stores all entries directly within the array and uses a systematic method to resolve collisions by finding another open slot within the array.

The basic requirement for open addressing:- **Number of slots in Hash table >= Number of keys to be inserted.** It is cache-friendly.

Key Methods of Open Addressing:

  1. **Linear Probing** : If a collision occurs at index i, check the next slot (i + 1) % TableSize, and continue this process until an open slot is found.
  2. **Quadratic Probing** : If a collision occurs at index i, check the slots i + 1^2, i + 2^2, i + 3^2, and so on, modulo TableSize, to find an open slot.
  3. **Double Hashing** : Uses a secondary hash function to calculate the step size when a collision occurs. This ensures a more uniform probe sequence.

```mermaid
graph LR
    A[Open Addressing] --> B[Linear Probing]
    A --> C[Quadratic Probing]
    A --> D[Double Hashing]
    
    B --> B1[Check i+1, i+2, i+3...]
    C --> C1[Check i+1², i+2², i+3²...]
    D --> D1[Use secondary hash function]
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A primary
    class B,B1 secondary
    class C,C1 warning
    class D,D1 neutral
```

<a id="linear-probing"></a>
#### Linear Probing ⚡

➡️ Linear probing is a collision resolution technique in hash tables where if a collision occurs, the algorithm searches for the next available slot in a sequential manner.

**Insert Operation Steps**

  1. Calculate Hash: Compute the hash index for the key. `int index = hash(key);`
  2. Check for Collision: If the slot at the computed index is already occupied, move to the next slot.
  3. Find Next Available Slot: Continue checking subsequent slots (wrap around if necessary) until an empty slot is found.
  4. Insert Key-Value Pair: Place the key-value pair in the found slot.

```mermaid
flowchart TD
    A[Insert Key] --> B[Calculate hash index]
    B --> C{Slot empty?}
    C -->|Yes| D[Insert key]
    C -->|No| E[Collision!]
    E --> F[Check next slot: index+1]
    F --> G{Slot empty?}
    G -->|Yes| D
    G -->|No| H[Wrap around if needed]
    H --> F
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A,B,F,H primary
    class D success
    class E danger
    class C,G neutral
```

Let’s insert keys 50, 21, 58, 17, and 15 into a hash table of size 7 using linear probing.

  * Insert 50:
    * 50 % 7 = 1
    * Slot 1 is empty → Insert 50 at index 1.
  * Insert 21:
    * 21 % 7 = 0
    * Slot 0 is empty → Insert 21 at index 0.
  * Insert 58:
    * 58 % 7 = 2
    * Slot 2 is empty → Insert 58 at index 2.
  * Insert 17:
    * 17 % 7 = 3
    * Slot 3 is empty → Insert 17 at index 3.
  * Insert 15:
    * 15 % 7 = 1
    * Slot 1 is occupied → Check the next slot (index 2).
    * Slot 2 is occupied → Check the next slot (index 3).
    * Slot 3 is occupied → Check the next slot (index 4).
    * Slot 4 is empty → Insert 15 at index 4.

<img src="img/hashing_linear_probing_walkthrough.png" alt="Linear Probing — probe sequence for key 15 hopping slots 1→2→3→4 with occupied/empty annotations" width="700">

**Search Operation Steps**

  1. Calculate Hash: Compute the hash index for the key.
  2. Check Slot: If the slot at the computed index contains the key, return the value.
  3. Check Subsequent Slots: If the key is not found, continue checking subsequent slots (wrap around if necessary) until an empty slot is encountered (indicating the key is not present) or all slots have been traversed.

Example: Let’s search for key 15 in the hash table after the above insertions. Search for 15:  
-15 % 7 = 1

  * Slot 1 contains 50 (not 15) → Check the next slot (index 2).
  * Slot 2 contains 58 (not 15) → Check the next slot (index 3).
  * Slot 3 contains 17 (not 15) → Check the next slot (index 4).
  * Slot 4 contains 15 → Key found, return value.

**Delete Operation**

In linear probing, the delete operation requires special handling to ensure that subsequent search operations can still find elements that were inserted after the deleted element.

Steps for Delete Operation:-

  * Calculate Hash: Compute the hash index for the key.
  * Locate Key: Use linear probing to locate the key to be deleted.
  * Remove Key: Set the slot to a special marker value (like null) to indicate it has been deleted.
  * Rehash Subsequent Elements: Continue to probe and rehash any subsequent elements to ensure the integrity of the search operation.

Suppose you have the following hash table after inserting the keys: 50, 21, 58, 17, 15:
    
    
    Index:  0  1  2  3  4  5  6
    Keys:  21 50 58 17 15

If you delete the key 21:

  * Calculate Hash: 21 % 7 = 0
  * Locate Key: Found at index 0.
  * Remove Key: Set table[0] to null.
  * Rehash Subsequent Elements: Reinsert keys following the deleted element to prevent search failures.

<a id="clustering"></a>
##### Clustering ⚡

Clustering (a problem with probing). Clustering refers to the phenomenon in hash tables where a sequence of adjacent slots becomes filled due to collisions, causing subsequent insertions to experience more collisions. This significantly degrades the performance of hash table operations.

Types of Clustering in Linear Probing:-

  1. Primary Clustering
  2. Secondary Clustering

Primary clustering occurs when a collision causes a contiguous block of slots to be occupied. It Increases the length of probe sequences and the probability of future collisions within the cluster.

Example of Primary Clustering in Linear Probing: Suppose we insert the keys 50, 21, 58, 17, and 15 into a hash table of size 7 using linear probing.
    
    
    Index:  0    1    2    3    4    5    6
    Keys:  21   50   58   17   15

Here, primary clustering has occurred from index 1 to 4. Future insertions in this cluster will likely result in more collisions.

<img src="img/hashing_clustering_problem.png" alt="Primary clustering — consecutive filled slots 1–4 forcing future keys to probe further" width="700">

**Mitigation Clustering**

How to handle clustering problems with linear probing? In linear probing, the hash function was calculated as:- hash(key, i) = (h(key) + i) % TABLE\_SIZE. Here h(key) = key % TABLE\_SIZE.

  1. Better Hash Functions: Use hash functions that provide a more uniform distribution of keys across the hash table. Example: Universal hashing or double hashing can help minimize clustering.
  2. Different Probing Methods:
     * **Quadratic Probing** : Instead of linear increments, use quadratic increments to reduce clustering. `hash(key, i) = (h(key) + i^2) % TABLE_SIZE;`
       * In this approach also, the problem of clustering is still there. The disadvantage of quadratic probing over linear probing is that sometimes it may not be able to find the slot even though there is an empty slot.
       * There is a mathematically proven fact that if the load factor is less than 0.5 and TABLE\_SIZE (m) = a prime number then only it will guarantee that it will find the empty slot.
     * **Double Hashing** : Use a secondary hash function to calculate the probe step size. `hash(key, i) = (h(key) + i * secondaryHash(key)) % TABLE_SIZE;`
  3. Dynamic Resizing: Increase the size of the hash table and rehash all keys when the load factor (number of elements/size of table) exceeds a certain threshold. This helps maintain a lower load factor and reduce clustering.

<a id="double-hashing"></a>
#### Double Hashing 💤

🔀 In Double Hashing we use two hash functions:- `hash(key, i) = (h(key) + i * secondaryHash(key)) % TABLE_SIZE;` Where `h(key) = key % TABLE_SIZE`. The secondaryHash(key) should never return the 0.
  * If secondaryHash(key) is relatively prime to TABLE\_SIZE then it always find a free slot if there is one.
  * Distribute keys more uniformly then linear probing and quadratic hashing.
  * Here there will be no clustering.

```mermaid
flowchart TD
    A[Insert Key] --> B[Calculate h1 key = key % m]
    B --> C{Slot empty?}
    C -->|Yes| D[Insert key]
    C -->|No| E[Collision!]
    E --> F[Calculate h2 key = secondary hash]
    F --> G[Calculate new index:<br/>h1 + i * h2 mod m]
    G --> H{Slot empty?}
    H -->|Yes| D
    H -->|No| I[i++]
    I --> G
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef danger fill:#DC2626,stroke:#DC2626,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff

    class A,B,G,I primary
    class D success
    class E danger
    class F warning
    class C,H neutral
```

Example:-  
`h(key) = key % TABLE_SIZE`  
`h2(key) = 6 - (key % (TABLE_SIZE - 1))`  
`hash(key, i) = (h(key) + i * h2(key)) % TABLE_SIZE;`

Insert 49, 63, 52, 54, 48.

Hash Functions:

  * Primary Hash Function: h(key) = key % 7
  * Secondary Hash Function: h2(key) = 6 – (key % 6)
  * Combined Hash Function for Probing: hash(key, i) = (h(key) + i \* h2(key)) % 7

Inserting Keys:-

  1. Insert 49: Primary Hash: 49 % 7 = 0. Slot 0 is empty, insert 49 at index 0.
  2. Insert 63:
     * Primary Hash: 63 % 7 = 0
     * Collision occurs.
     * Secondary Hash: 6 – (63 % 6) = 6 – 3 = 3
     * Probe 1: (0 + 1 \* 3) % 7 = 3
     * Slot 3 is empty → Insert 63 at index 3.
  3. Insert 52:
     * Primary Hash: 52 % 7 = 3
     * Collision occurs.
     * Secondary Hash: 6 – (52 % 6) = 6 – 4 = 2
     * Probe 1: (3 + 1 \* 2) % 7 = 5
     * Slot 5 is empty → Insert 52 at index 5.
  4. Insert 54:
     * Primary Hash: 54 % 7 = 5
     * Collision occurs.
     * Secondary Hash: 6 – (54 % 6) = 6 – 0 = 6
     * Probe 1: (5 + 1 \* 6) % 7 = 4
     * Slot 4 is empty → Insert 54 at index 4.
  5. Insert 48: Primary Hash: 48 % 7 = 6. Slot 6 is empty → Insert 48 at index 6.

    
    
    Index:  0   1  2  3  4  5  6
    Keys:  49   -  -  63  54  52  48

Why h2(key) and m (TABLE\_SIZE) should be relatively prime? It ensures that the entire hash table is probed before repeating any slots. This avoids clustering and ensures better distribution of keys, reducing the chances of collisions. Example:- h2(key) = 6, so `(i * h2(key)) % m` returns the following:-

(1 * 6) % 7 = 6  
(2 * 6) % 7 = 5  
(3 * 6) % 7 = 4  
(4 * 6) % 7 = 3  
(5 * 6) % 7 = 2  
(6 * 6) % 7 = 1
    
    
    void doubleHashingInsert(key) {
        if(table if full) return error;
        probe = h1(key);
        offset = h2(key);
        i = 1;
        while(table[probe] is occupied) {
            probe = (probe + i * offset) % m;
            i = i + 1;
        }
        table[probe] = m;
    }

In the case of linear probing, it uses offset = 1.

**Performance Analysis of Unsuccessful Search Operation**

Load Factor (α): 𝛼 = 𝑛 / 𝑚, where 𝑛 is the number of elements in the table and 𝑚 is the table size. The load factor should be ≤ 1.

**Assumption** : Every probe sequence looks at a random location. Since the (1 – 𝛼) fraction of the table is empty, the expected number of probes required for an unsuccessful search can be calculated.

Expected Number of Probes: For an open addressing hash table, the expected number of probes 𝐸 for an unsuccessful search is given by:-
    
    
    𝐸 = 1 / (1 - 𝛼)

This formula reflects the inverse relationship between the fraction of empty slots and the number of probes required. As the table gets fuller (𝛼 approaches 1), the number of probes increases, indicating more effort is needed to determine that an element is not present.

This means:

  * When the table is empty (α = 0), only one probe is needed (E = 1).
  * When the table is half full (α = 0.5), on average two probes are required (E = 2).
  * When the table is almost full (α approaches 1), the number of probes required approaches infinity (E approaches infinity).

<img src="img/hashing_load_factor_performance.png" alt="Load Factor vs Search Performance — chaining vs open addressing probe curves" width="700"/>

---

<a id="implementation-of-open-addressing"></a>
### Implementation of Open Addressing 💤
```java
public class MyHash {
    private int[] hashTable;
    private int capacity;
    private int size;

    public MyHash(int capacity) {
        this.capacity = capacity;
        this.size = 0;
        this.hashTable = new int[capacity];
        for (int i = 0; i < capacity; i++) {
            hashTable[i] = -1; // -1 indicates an empty slot
        }
    }

    private int hash(int key) {
        return key % capacity;
    }

    // linear probing
    public boolean search(int key) {
        int index = hash(key);
        int startIndex = index;
        while (hashTable[index] != -1) {
            if (hashTable[index] == key) {
                return true;
            }
            index = (index + 1) % capacity;
            if (index == startIndex) {
                return false;
            }
        }
        return false;
    }

    // linear probing
    public boolean insert(int key) {
        if (size == capacity) {
            System.out.println("Hash table is full");
            return false;
        }
        int index = hash(key);
        while (hashTable[index] != -1  // empty location
            && hashTable[index] != -2  // deleted location
            && hashTable[index] != key) { // key already not present
            index = (index + 1) % capacity;
        }
        if (hashTable[index] != key) {
            hashTable[index] = key;
            size++;
            return true;
        } else {
            return false;
        }
    }

    // very similar to search() method
    public void erase(int key) {
        int index = hash(key);
        int startIndex = index;
        while (hashTable[index] != -1) {
            if (hashTable[index] == key) {
                hashTable[index] = -2; // -2 indicates a deleted slot
                size--;
                return;
            }
            index = (index + 1) % capacity;
            if (index == startIndex) {
                return;
            }
        }
    }

    public void print() {
        for (int i = 0; i < capacity; i++) {
            if (hashTable[i] == -1) {
                System.out.print("-1 ");
            } else if (hashTable[i] == -2) {
                System.out.print("-2 ");
            } else {
                System.out.print(hashTable[i] + " ");
            }
        }
        System.out.println();
    }

    public static void main(String[] args) {
        MyHash mh = new MyHash(7);
        mh.insert(49);
        mh.insert(56);
        mh.insert(72);

        if (mh.search(56)) {
            System.out.println("Yes!");
        } else {
            System.out.println("No");
        }

        mh.erase(56);

        if (mh.search(56)) {
            System.out.println("Yes!");
        } else {
            System.out.println("No");
        }

        mh.print();
    }
}
```

**How to handle the case when -1 and -2 are the input keys?** To handle the case when -1 and -2 are input keys, you can use a special wrapper class for keys and values. This way, you avoid using -1 and -2 as special markers directly. Instead, use an additional flag within the wrapper class to indicate if a slot is empty or deleted.
```java
public class MyHash {
    class Entry {
        int key;
        String value;
        boolean isDeleted;

        public Entry(int key, String value, boolean isDeleted) {
            this.key = key;
            this.value = value;
            this.isDeleted = isDeleted;
        }
    }

    private Entry[] hashTable;
    private int capacity;
    private int size;

    public MyHash(int capacity) {
        this.capacity = capacity;
        this.size = 0;
        this.hashTable = new Entry[capacity];
    }

    private int hash(int key) {
        return key % capacity;
    }

    public void insert(int key, String value) {
        if (size == capacity) {
            System.out.println("Hash table is full");
            return;
        }
        int index = hash(key);
        while (hashTable[index] != null && 
               !hashTable[index].isDeleted && 
               hashTable[index].key != key) {
            index = (index + 1) % capacity;
        }
        if (hashTable[index] == null || hashTable[index].isDeleted) {
            hashTable[index] = new Entry(key, value, false);
            size++;
        } else {
            hashTable[index].value = value; // Update existing key
        }
    }

    public String search(int key) {
        int index = hash(key);
        int startIndex = index;
        while (hashTable[index] != null) {
            if (hashTable[index].key == key && !hashTable[index].isDeleted) {
                return hashTable[index].value;
            }
            index = (index + 1) % capacity;
            if (index == startIndex) {
                return null;
            }
        }
        return null;
    }

    public void erase(int key) {
        int index = hash(key);
        int startIndex = index;
        while (hashTable[index] != null) {
            if (hashTable[index].key == key && !hashTable[index].isDeleted) {
                hashTable[index].isDeleted = true;
                size--;
                return;
            }
            index = (index + 1) % capacity;
            if (index == startIndex) {
                return;
            }
        }
    }

    public void print() {
        for (int i = 0; i < capacity; i++) {
            if (hashTable[i] == null) {
                System.out.print("null ");
            } else if (hashTable[i].isDeleted) {
                System.out.print("deleted ");
            } else {
                System.out.print(hashTable[i].key + ":" + hashTable[i].value + " ");
            }
        }
        System.out.println();
    }

    public static void main(String[] args) {
        MyHash mh = new MyHash(7);
        mh.insert(49, "Value49");
        mh.insert(56, "Value56");
        mh.insert(72, "Value72");
        mh.insert(-1, "ValueMinus1");
        mh.insert(-2, "ValueMinus2");

        System.out.println("Search for key 56: " 
             + (mh.search(56) != null ? "Found" : "Not Found"));
        System.out.println("Search for key -1: " 
             + (mh.search(-1) != null ? "Found" : "Not Found"));

        mh.erase(56);
        System.out.println("Search for key 56 after deletion: " 
             + (mh.search(56) != null ? "Found" : "Not Found"));

        mh.print();
    }
}
```

---

<a id="chaining-vs-open-addressing"></a>
### Chaining vs Open Addressing 🔥

**① Chaining — buckets hold lists, so the table itself can never overflow:**

```mermaid
graph TD
    A[Collision Handling] --> B[Chaining]

    B --> B1[Hash table never fills]
    B --> B2[Less sensitive to hash functions]
    B --> B3[Poor cache performance]
    B --> B4[Performance: 1 + α]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class A primary
    class B,B1,B2,B3,B4 secondary
```

**② Open Addressing — everything lives in the array itself, so load factor rules everything:**

```mermaid
graph TD
    A[Collision Handling] --> C[Open Addressing]

    C --> C1[Table may become full]
    C --> C2[Extra care for clustering]
    C --> C3[Cache friendly]
    C --> C4[Performance: 1 / 1-α]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class A primary
    class C,C1,C2,C3,C4 warning
```

> The two trade off the same way every time: ① never fails but chases pointers (cache-hostile); ② is cache-friendly but degrades sharply as α → 1 and must be resized/rehashed.

<img src="img/hashing_chaining_vs_open_addressing.png" alt="Chaining vs Open Addressing — side-by-side structural comparison with key traits summary" width="700">

Chaining| Open Addressing| The hash table never fills| Table may become full and resizing becomes mandatory| Less sensitive to Hash functions| Extra care is required for clustering| Poor cache performance| Cache friendly| Extra space for links in case of LinkedList| Extra space might be needed to achieve the same performance as chaining| Performance is 1 + α for unsuccessful search| Performance is 1 / (1 – α) for unsuccessful search  
---|---  
  
If α = 0.9 then chaining will require 1 + 0.9 = 1.9 comparison. Whereas open addressing would require 1 / (1 – 0.9) = 1 / 0.1 = 10 comparisons. To minimize the number of comparisons in open addressing we have to increase the size of the table (capacity).

Common Usage

  * Chaining: Often used when the load factor might exceed 0.7 or when simplicity and flexibility are more important.
  * Open Addressing: Preferred in scenarios with a high cache locality requirement and when memory overhead needs to be minimized.

In summary, chaining is more flexible and handles higher load factors well, while open addressing offers better space efficiency and cache performance but requires more careful management to avoid clustering.

---

<a id="6-hashset-in-java"></a>
## 6. HashSet in Java 🔥🔥

📦 It is used to store set of keys and uses hashing technique. It has add(), contains(), iterator() operations and can be done in O(1) time.
```java
import java.util.HashSet;
import java.util.Iterator;
import java.util.Set;

public class Test {
    public static void main(String[] args) {
        Set<String> set = new HashSet<>();
        set.add("Java");
        set.add("Courses");
        set.add("IDE");

        System.out.println(set);
        System.out.println(set.contains("IDE"));

        Iterator<String> iterator = set.iterator();
        while (iterator.hasNext()) {
            System.out.println(iterator.next() + " ");
        }

        set.remove("Java");
        System.out.println(set);
    }
}
```

Output:-

[Java, Courses, IDE]  
true  
Java  
Courses  
IDE  
[Courses, IDE]

Points to be noted:-

  * The add() method returns true if the element is successfully added, else it ignores the item if it is already present and returns false.
  * When we traverse the HashSet there is no guarantee about the order of the output.
  * Set classes don’t have the get(index) method, for that we have to convert it to a list.

```java
import java.util.HashSet;
import java.util.Set;

public class Test {
    public static void main(String[] args) {
        Set<String> set = new HashSet<>();
        set.add("Java");
        set.add("Courses");
        set.add("IDE");

        System.out.println(set.size());
        set.remove("Java");
        System.out.println(set.size());
        System.out.println(set.isEmpty());

        for (String str : set) {
            System.out.println(str);
        }

        set.clear();
        System.out.println(set.isEmpty()); // true
    }
}
```

Output:-  
3  
2  
false  
Courses  
IDE  
true

If we know the number of keys in advance then we can use:

```java
Set<String> set = new HashSet<>(3);
```

The HashSet class in Java does not provide a method to directly get its capacity. The capacity of a HashSet is based on its underlying HashMap, but this detail is not exposed. If you need to manage or track the capacity, you might want to use a HashMap directly or consider designing a custom set class.

**Time Complexity:**

- The `size()` and `isEmpty()` take O(1).
- The `add()`, `remove()`, and `contains()` take O(1) on average.

---

<a id="7-hashmap-in-java"></a>
## 7. HashMap in Java 🔥🔥

🗺️ HashSet is used to store only keys but HashMap can be used to create key-value pair.
```java
import java.util.HashMap;
import java.util.Map;

public class Test {
    public static void main(String[] args) {
        Map<String, Integer> map = new HashMap<>();
        map.put("Java", 1);
        map.put("Rocco", 100);
        map.put("C", 11);

        System.out.println(map);
        System.out.println(map.size());
        for (Map.Entry<String, Integer> entry : map.entrySet()) {
            System.out.println(entry.getKey() + " " + entry.getValue());
        }
    }
}
```

Output:-

{Java=1, C=11, Rocco=100}  
3  
Java 1  
C 11  
Rocco 100

There is no guarantee of the order of keys.

If we know the number of keys in advance then we can use:

```java
Map<String, Integer> map = new HashMap<>(3);
```

More Methods

The `containsKey()` method checks whether the key exists in the key set or not and returns true/false.

```java
if (map.containsKey("Java")) {
    System.out.println("Yes");
}
map.remove("Java");
System.out.println(map.size()); // 2
System.out.println(map.containsKey("Java")); // false
```

The `remove()` method deletes the key-value pair and returns the value. If the key is not present then it returns null.

```java
System.out.println(map.remove("C")); // 11
System.out.println(map.remove("C")); // null
```

The `containsValue()` checks whether the value is present in the HashMap or not.

```java
System.out.println(map.containsValue(100)); // true
```

The `get()` method is used to fetch the value corresponding to the key. If the key is not present in the map then it returns null.

```java
System.out.println(map.get("Rocco")); // 100
System.out.println(map.get("C")); // null
```

**Time Complexity:**

- `put()`, `containsKey()`, `remove()`, `get()` take O(1) on average.
- The `size()` and `isEmpty()` take O(1).

---

<a id="8-count-distinct-elements-in-array"></a>
## 8. Count Distinct Elements in Array ⚡

**🎯 Problem:** [GFG — Count Distinct Elements](https://www.geeksforgeeks.org/problems/count-distinct-elements-in-every-window/1) 🔥🔥 · **Related:** [GFG — Count Non-Repeated Elements](https://www.geeksforgeeks.org/problems/non-repeating-element3958/1) ⚡

🔢 **Problem Statement:** Given an array, count the number of distinct elements.

**Input:** `Array = {15, 12, 13, 12, 13, 13, 18}`  
**Output:** `Distinct elements = 4`
```java
import java.util.HashSet;
import java.util.Set;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 15, 12, 13, 12, 13, 13, 18 };
        Set<Integer> set = new HashSet<>();
        for (int k : arr) {
            set.add(k);
        }
        System.out.println("Distinct elements: " + set.size()); // 4
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

This program can be further improved as follows, however, the elements should be of Integer class type:

```java
// use wrapper class
Integer[] arr = { 15, 12, 13, 12, 13, 13, 18 };
Set<Integer> set = new HashSet<>(Arrays.asList(arr));
```

`Arrays.asList(arr)` returns a fixed-size list backed by the original array, so no extra space is needed for the list elements. The HashSet requires additional space to store the unique elements. This space usage is O(n) in the worst case, where n is the number of elements in the input array.

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

In the case of primitives we can convert them as follows:

```java
int[] arr = { 15, 12, 13, 12, 13, 13, 18 };
Integer[] arrInteger = Arrays.stream(arr).boxed().toArray(Integer[]::new);
Set<Integer> set = new HashSet<>(Arrays.asList(arrInteger));
```

However, using `Arrays.stream(arr).boxed().toArray(Integer[]::new)` creates a new array.

---

<a id="9-frequencies-of-array-elements"></a>
## 9. Frequencies of Array Elements 🔥🔥

📊 **Problem Statement:** Given an array, find the frequency of each element.

**Input:** `Array = { 15, 12, 13, 12, 13, 13, 18 }`  
**Output:** `{18=1, 12=2, 13=3, 15=1}`
```java
import java.util.HashMap;
import java.util.Map;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 15, 12, 13, 12, 13, 13, 18 };
        Map<Integer, Integer> frequency = new HashMap<>();
        for (int k : arr) {
            frequency.put(k, frequency.getOrDefault(k, 0) + 1);
        }
        System.out.println(frequency);
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

> 💡 **Alternative Approaches for Frequency Counting:**
>
> ```java  
> // ✅ merge() — Cleanest one-liner  
> frequency.merge(k, 1, Integer::sum);  
> // If key absent → puts 1. If key present → applies Integer::sum (adds 1 to existing value).
>
> // compute() — Full control over logic  
> frequency.compute(k, (key, val) -> val == null ? 1 : val + 1);  
> ```
>
> | Method | Code | Best For |  
> |:---|:---|:---|  
> | `getOrDefault` + `put` | `map.put(k, map.getOrDefault(k, 0) + 1)` | Most readable, interview-safe ✅ |  
> | `merge` | `map.merge(k, 1, Integer::sum)` | Cleanest one-liner for counting |  
> | `compute` | `map.compute(k, (key, v) -> ...)` | Full control over update logic |

<details>
<summary><b>🤔 Doubt: How exactly does <code>freq.merge(n, 1, Integer::sum)</code> work?</b></summary>

`map.merge(key, value, remapper)` is HashMap's cleanest way to **upsert** — insert if absent, combine if present.

**Signature:**
```java
V merge(K key, V value, BiFunction<V, V, V> remapper)
```

**Logic — 3 cases:**

| Current state | Action |
|:---|:---|
| Key absent (or existing value is `null`) | Put `value` directly |
| Key present and `remapper(old, value)` returns non-null | Store the returned value |
| `remapper` returns `null` | **Remove** the key |

**`Integer::sum`** is a method reference to `Integer.sum(int a, int b)` which returns `a + b`. Equivalent lambda: `(a, b) -> a + b`.

**Trace for `n = 5` called 3 times:**

| Iteration | `freq` before | Branch taken | `freq` after |
|:---|:---|:---|:---|
| 1st | `{}` | Absent → put 1 | `{5: 1}` |
| 2nd | `{5: 1}` | Present → `sum(1, 1) = 2` | `{5: 2}` |
| 3rd | `{5: 2}` | Present → `sum(2, 1) = 3` | `{5: 3}` |

**Why prefer it:**
- **One lookup** internally — `getOrDefault + put` does two.
- **Thread-safe on `ConcurrentHashMap`** — the upsert is atomic. The verbose `getOrDefault + put` version has a race window between the read and the write.
- Shortest code for the common "count or update" pattern.

**Gotcha:** the `value` parameter (the `1` here) **cannot be null** — `merge()` throws `NullPointerException`. Only the *existing* value being null is fine.

---

</details>
<br/>

Also see:- [Frequency in Sorted Array](04_Arrays.md#12-frequencies-in-a-sorted-array)

---

<a id="10-in-place-frequency-count-in-an-array"></a>
## 10. In-Place Frequency Count in an Array 🔥

**🎯 Problem:** [GFG — Frequency of Limited Range Array Elements](https://www.geeksforgeeks.org/problems/frequency-of-array-elements-1587115620/1) ⚡ · **Related:** [442 — Find All Duplicates in an Array](https://leetcode.com/problems/find-all-duplicates-in-an-array/) 🔥 · [448 — Find All Numbers Disappeared in an Array](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/) 🔥

**Given:** An array of `n` integers where elements are in range `[1, n]`.

**Objective:** Count the frequency of each element — `output[i]` holds the frequency of element `(i + 1)`. The space-optimal version does it **in-place** (no extra array or `HashMap`).

**Input:** `arr = {1, 2, 2, 1, 1, 3, 2}` → **Output:** `[3, 3, 1, 0, 0, 0, 0]`

> 💡 **Core idea — direct addressing:** since values are bounded to `[1, n]`, the value itself *is* the index — no hashing or `HashMap` needed. This is the perfect-hash / **Direct Address Table** case from §3, not hashcode-based hashing. The two methods below just trade space for the in-place constraint.

#### Method 1: Counting Array — O(n) time, O(n) space

The straightforward approach when O(n) extra space is allowed: index a fresh `res[]` array by value (`value → index value − 1`) and increment.

```java
class Solution {
    public List<Integer> frequencyCount(int[] arr) {
        int n = arr.length;
        int[] res = new int[n];
        for (int k : arr) {
            res[k - 1]++;              // value used directly as index (direct address)
        }
        return Arrays.stream(res).boxed().toList();
    }
}
```

**⚡ Time:** O(n) · **💾 Space:** O(n) for the result array

#### Method 2: In-Place Encoding — O(n) time, O(1) space

The trick is to store **both** the original value and the frequency count in the same array cell using arithmetic:

```
arr[i] = originalValue + (frequency × (n + 1))
```

- **Recover original:** `arr[i] % (n + 1)` → strips away frequency, gives back original value
- **Extract frequency:** `arr[i] / (n + 1)` → gives how many times `(n + 1)` was added = frequency

> Why `(n + 1)`? Because original values are in `[1, n]`, so `% (n + 1)` always recovers them correctly — no collision between original and encoded data.

#### 🔧 Algorithm

1. **Encode:** For each element, find its original value using `% (n+1)`, then add `(n+1)` to the target index
2. **Decode:** Divide each cell by `(n+1)` to extract the frequency

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 1, 2, 2, 1, 1, 3, 2 };
        int n = arr.length;  // n = 7, so n+1 = 8

        // Step 1: Encode — add (n+1) to target index for each element
        for (int i = 0; i < n; i++) {
            int original = arr[i] % (n + 1);   // recover original value (even if modified)
            arr[original - 1] += (n + 1);       // increment target index by (n+1)
        }

        // Step 2: Decode — extract frequencies
        for (int i = 0; i < n; i++) {
            arr[i] = arr[i] / (n + 1);
        }

        System.out.println(Arrays.toString(arr));
        // Output: [3, 3, 1, 0, 0, 0, 0]
    }
}
```

#### 🔍 Dry Run — `arr = {1, 2, 2, 1, 1, 3, 2}`, `n = 7`, `n+1 = 8`

**Step 1 — Encoding phase:**

| i | `arr[i]` (current) | `% 8` (original) | Action | Array After |
|:---:|:---:|:---:|:---|:---|
| 0 | 1 | 1 | `arr[0] += 8` | `[9, 2, 2, 1, 1, 3, 2]` |
| 1 | 2 | 2 | `arr[1] += 8` | `[9, 10, 2, 1, 1, 3, 2]` |
| 2 | 2 | 2 | `arr[1] += 8` | `[9, 18, 2, 1, 1, 3, 2]` |
| 3 | 1 | 1 | `arr[0] += 8` | `[17, 18, 2, 1, 1, 3, 2]` |
| 4 | 1 | 1 | `arr[0] += 8` | `[25, 18, 2, 1, 1, 3, 2]` |
| 5 | 3 | 3 | `arr[2] += 8` | `[25, 18, 10, 1, 1, 3, 2]` |
| 6 | 2 | 2 | `arr[1] += 8` | `[25, 26, 10, 1, 1, 3, 2]` |

**Step 2 — Decoding phase (÷ 8):**

| Index | Encoded Value | `÷ 8` | Meaning |
|:---:|:---:|:---:|:---|
| 0 | 25 | **3** | Element `1` appeared 3 times |
| 1 | 26 | **3** | Element `2` appeared 3 times |
| 2 | 10 | **1** | Element `3` appeared 1 time |
| 3 | 1 | **0** | Element `4` not present |
| 4 | 1 | **0** | Element `5` not present |
| 5 | 3 | **0** | Element `6` not present |
| 6 | 2 | **0** | Element `7` not present |

**Final Array:** `[3, 3, 1, 0, 0, 0, 0]` ✅

---

<a id="11-top-k-by-frequency-pattern--lc-347--451--692"></a>
## 11. Top K by Frequency Pattern — LC 347 · 451 · 692 🔥🔥

**🎯 Problems (same pattern, different finish):**
- [347 — Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) 🔥🔥 — int array → top-`k` values
- [451 — Sort Characters By Frequency](https://leetcode.com/problems/sort-characters-by-frequency/) 🔥 — string → all chars in freq-DESC order
- [692 — Top K Frequent Words](https://leetcode.com/problems/top-k-frequent-words/) 🔥 — string array → top-`k` with lexicographic tie-break

🏆 **Pattern:** Count frequencies with a HashMap, then extract elements ordered by that frequency. **All three problems share this skeleton** — only the value type (`Integer` / `Character` / `String`) and the final assembly change.

We'll walk through the three approaches against **LC 347** as the canonical example. **Input:** `nums = [1,1,1,2,2,3]`, `k = 2` → **Output:** `[1,2]`. Variations for LC 451 / 692 are at the end of this section.

Every approach starts the same way — **build a frequency map** in O(n). They differ only in how they extract the top `k`.

#### Approach 1 — Sort by Frequency (Brute Force)

Dump the map keys into a list, sort by count descending, take the first `k`.

```java
import java.util.*;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> freq = new HashMap<>();
        for (int n : nums) freq.merge(n, 1, Integer::sum);

        List<Integer> keys = new ArrayList<>(freq.keySet());
        keys.sort((a, b) -> freq.get(b) - freq.get(a)); // descending by count

        int[] res = new int[k];
        for (int i = 0; i < k; i++) res[i] = keys.get(i);
        return res;
    }
}
```

**Time Complexity:** O(n log n) — sorting dominates  
**Space Complexity:** O(n)

#### Approach 2 — Min-Heap of size k

Keep a **min-heap** (ascending by frequency) capped at size `k`; once it overflows, `poll()` evicts the **least-frequent** element at the root. The `k` survivors are the top-`k` most frequent.

> 🤔 **Why min-heap, not max-heap?** Counter-intuitive but optimal. A max-heap forces you to push *all* `m` distinct elements then poll `k` times — that's O(n + m log m). A min-heap of size `k` caps the heap at `k`, so each push/pop is O(log **k**), giving O(n + m log k) — better when `k ≪ m`. Trade-off: the result comes out in **ascending** order of frequency (the problem accepts any order, so this is fine for LC 347).

```java
import java.util.*;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> freq = new HashMap<>();
        for (int n : nums) freq.merge(n, 1, Integer::sum);

        // min-heap keyed by frequency
        PriorityQueue<Integer> heap =
            new PriorityQueue<>((a, b) -> freq.get(a) - freq.get(b));
        for (int key : freq.keySet()) {
            heap.offer(key);
            if (heap.size() > k) heap.poll(); // drop least frequent
        }

        int[] res = new int[k];
        for (int i = 0; i < k; i++) res[i] = heap.poll();
        return res;
    }
}
```

**Time Complexity:** O(n log k) — better than sorting when k ≪ n  
**Space Complexity:** O(n + k)

<details>
<summary><b>💡 LC 692 — heap variant & Optimal Solution</b></summary>

**1. LC 692 — heap variant (push all `m` distinct words, poll `k`)**

For LC 692 the output must already be in **freq DESC, lex ASC** order, so the **max-heap-of-all** variant is more natural than the min-heap-of-size-k from Approach 2 — poll `k` times and the order is correct directly (no reverse needed).

```java
// MAX-HEAP comparator: highest freq at root; on tie, lex-smaller at root
PriorityQueue<String> heap = new PriorityQueue<>((a, b) -> {
    int fa = freq.get(a), fb = freq.get(b);
    return fa == fb ? a.compareTo(b) : fb - fa;   // freq DESC, lex ASC on tie
});
heap.addAll(freq.keySet());

List<String> res = new ArrayList<>(k);
for (int i = 0; i < k; i++) res.add(heap.poll());
```

**Time:** O(n + m log m) — `freq.merge` is O(n); the heap build via `addAll` is **O(m log m)**, *not* O(m). `PriorityQueue` inherits `AbstractQueue.addAll`, which inserts one-by-one (each `add` is O(log size)) — it does **not** bulk-heapify. The O(m) Floyd heapify exists only on the `PriorityQueue(Collection)` **constructor**, and there's no `(Collection, Comparator)` constructor, so a custom comparator can't use it. To beat this, use the **min-heap-of-size-k** variant below → O(n + m log k), better when `k ≪ m`.

**2. 💡 Alt: min-heap of size k for LC 692 (Approach-2 style)**

If you stick with Approach 2's pattern (cap heap at `k`), the comparator **flips**: freq ASC, lex DESC on tie — so lex-*larger* sits at the root and gets evicted first. Then `poll` `k` times and **reverse** the result.

```java
// MIN-HEAP of size k: lowest freq at root; on tie, lex-larger at root (so it's evicted first)
PriorityQueue<String> heap = new PriorityQueue<>((a, b) -> {
    int fa = freq.get(a), fb = freq.get(b);
    return fa == fb ? b.compareTo(a) : fa - fb;   // freq ASC, lex DESC on tie
});
for (String w : freq.keySet()) {
    heap.offer(w);
    if (heap.size() > k) heap.poll();
}
List<String> res = new LinkedList<>();
while (!heap.isEmpty()) res.add(0, heap.poll());  // reverse: prepend
```

**Time:** O(n + m log k). Better when `k ≪ m`, but the comparator inversion is a common bug source — most candidates use the max-heap-of-all variant above.

> ⚠️ **What's "optimal" for LC 692?**  
> - **Heap** is the **interview-standard answer** — pick the max-heap-of-all variant above for readability, or the min-heap-of-size-k variant for asymptotic edge when `k ≪ m`. Both are O(n) frequency map + heap work.  
> - **Bucket sort** fails as the clean optimal here — within each frequency bucket you still need a **lex sort**, so the worst case (all freqs equal) degrades to O(n log n).  
> - **Trie + Bucket — O(n × L)** (`L` = avg word length) is the **true asymptotic optimal**: each freq-bucket is a Trie, then DFS the Trie for lex order. Rarely asked but worth name-dropping as a follow-up: *"the true optimal is O(n × L) with a Trie keyed by frequency-bucket."*

---

</details>
<br/>

<details>
<summary><b>🐛 Bug: <code>for-each</code> on a PriorityQueue does NOT respect heap order</b></summary>

Iterating a `PriorityQueue` via `for-each`, `toString()`, `iterator()`, or `toArray()` walks the **internal array**, not the priority order. A valid max-heap can print as `[e, a, d, r]` — the heap only guarantees `parent ≥ children`, never sibling order.

```
         e(4)            ← index 0
        /    \
     a(3)   d(1)         ← indices 1, 2 (d < a is fine — siblings unordered)
      /
    r(2)                 ← index 3
```

**Wrong (LC 451 attempt):**
```java
for (Character c : heap) {                  // ❌️ insertion/array order, not freq order
    for (int i = 0; i < freq.get(c); i++) sb.append(c);
}
```

**Right — drain via `poll()`:**
```java
while (!heap.isEmpty()) {
    char c = heap.poll();                   // ✅ respects comparator
    for (int i = 0; i < freq.get(c); i++) sb.append(c);
}
```

**Rule:** any time you need elements in priority order, use `poll()` in a `while (!heap.isEmpty())` loop. `for-each`, `iterator()`, `toArray()`, and `toString()` all return arbitrary internal order.

---

</details>
<br/>

#### Approach 3 — Bucket Sort (Optimal, O(n))

A number can appear **at most `n` times**, so use frequency itself as an array index. `bucket[f]` holds every element that appears exactly `f` times. Walk the buckets from high frequency to low and collect the first `k`.

```java
import java.util.*;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> freq = new HashMap<>();
        for (int n : nums) freq.merge(n, 1, Integer::sum);

        // bucket[f] = elements with frequency f; max possible freq = nums.length
        List<Integer>[] bucket = new List[nums.length + 1];
        for (var e : freq.entrySet()) {
            int f = e.getValue();
            if (bucket[f] == null) bucket[f] = new ArrayList<>();
            bucket[f].add(e.getKey());
        }

        int[] res = new int[k];
        int idx = 0;
        // walk from highest frequency down
        for (int f = nums.length; f >= 1 && idx < k; f--) {
            if (bucket[f] != null) {
                for (int val : bucket[f]) {
                    res[idx++] = val;
                    if (idx == k) break;
                }
            }
        }
        return res;
    }
}
```

**Time Complexity:** O(n) — no sort, no heap  
**Space Complexity:** O(n)

#### 🔍 Dry Run — Bucket Sort, `nums = [1,1,1,2,2,3]`, `k = 2`

**Frequency map:** `{1: 3, 2: 2, 3: 1}`

| Frequency `f` | `bucket[f]` |
|:---:|:---|
| 1 | `[3]` |
| 2 | `[2]` |
| 3 | `[1]` |

Walking `f` from `6 → 1`: `f=3 → add 1` (idx=1), `f=2 → add 2` (idx=2 == k, stop). **Result:** `[1, 2]` ✅

#### 🧩 Same pattern, different finish: LC 451 & LC 692

The skeleton (frequency map → heap or bucket sort) is identical. Only the **finish** changes:

| Problem | Value Type | Recommended Approach | What changes |
|:---|:---|:---|:---|
| **LC 347** | `Integer` | Min-heap size k *or* Bucket Sort | Return top-`k` keys (any order) |
| **LC 451** | `Character` | Bucket Sort (O(n)) | Walk freq-DESC, append `freq[ch]` copies of each char |
| **LC 692** | `String` | **Heap** (bucket sort degrades — see note below) | Composite comparator: freq DESC, lex ASC on tie |

<details>
<summary><b>💡 Insight: Which approach to mention in an interview?</b></summary>

Lead with the **heap O(n log k)** — it's the expected answer and shows you know `PriorityQueue`. Then offer the **bucket-sort O(n)** as the optimal follow-up; interviewers like that frequencies are bounded by `n`, which unlocks counting-sort-style indexing. Skip the plain sort answer unless asked for the simplest version — it's the slowest.

The bucket-sort trick (frequency as an array index) recurs across hashing problems:
- **LC 451** — same idea, indexed by character frequency. O(n) optimal.
- **LC 692** — heap is cleaner because tie-breaking within a bucket needs an extra lex sort.

---

</details>
<br/>

#### 🧩 Bonus sibling: LC 1636 — Sort Array by Increasing Frequency

**🎯 Problem:** [1636 — Sort Array by Increasing Frequency](https://leetcode.com/problems/sort-array-by-increasing-frequency/) ⭐ — Sort the array by **frequency ascending**; when multiple values share a frequency, order **those values in *descending*** value order.

**Input:** `[2,3,1,3,2]` → **Output:** `[1,3,3,2,2]`
> freq: `1→1, 2→2, 3→2`. Ascending freq: `1` (freq 1) first; then the freq-2 group `{2,3}` sorted by **value DESC** → `3,3,2,2`. Result `[1,3,3,2,2]`.

📌 **Why this is the perfect tie-break drill.** It's the exact two-key comparator from LC 692 — *primary = frequency, secondary = value on tie* — but the secondary direction is **flipped to DESC**. Sort the **distinct keys only** (m of them), then expand each by its frequency:

```java
import java.util.*;

class Solution {
    public int[] frequencySort(int[] nums) {
        Map<Integer, Integer> freq = new HashMap<>();
        for (int n : nums) freq.merge(n, 1, Integer::sum);

        // sort DISTINCT keys: freq ASC, value DESC on tie
        List<Integer> keys = new ArrayList<>(freq.keySet());
        keys.sort((a, b) -> freq.get(a).equals(freq.get(b))
                ? Integer.compare(b, a)                          // tie → value DESC
                : Integer.compare(freq.get(a), freq.get(b)));    // primary → frequency ASC

        int[] res = new int[nums.length];
        int idx = 0;
        for (int key : keys)                                     // expand each key by its frequency
            for (int i = 0; i < freq.get(key); i++) res[idx++] = key;
        return res;
    }
}
```

**Time Complexity:** O(n + m log m) — sort the `m` *distinct* keys, then an O(n) expansion (`m` = distinct count). Beats the naive "box all `n` and `Arrays.sort` the full array" (O(n log n)) when duplicates are heavy (`m ≪ n`).  
**Space Complexity:** O(m) — frequency map + key list.

> ⚠️ **Don't reach for a heap here.** 1636 is a **full** ordering, so a `PriorityQueue` (also O(m log m)) only adds object/sift overhead for zero gain. A heap earns its keep only for a **partial** result — *top-k* or *streaming* (347, 692, 703) — where it avoids fully sorting. Full sort → plain `sort`; top-k → heap. Same comparator either way.

> 💡 **Map this against 692 to lock in the rule.** 692 (max-heap-of-all) = *freq DESC, lex ASC* → `fb - fa : a.compareTo(b)`. Here 1636 = *freq ASC, value DESC* → `freq(a) - freq(b) : b - a`. **Both keys point the opposite way** — that's the same total reversal the size-k min-heap forces. Train the habit: write the **primary key** and its direction first, then the **tie-break key** and its direction, and never let one carry over from the other problem.

---

<a id="12-valid-anagram"></a>
## 12. Valid Anagram 🔥🔥

**🎯 Problem:** [242 — Valid Anagram](https://leetcode.com/problems/valid-anagram/) 🔥🔥 · **Extended:** [49 — Group Anagrams](https://leetcode.com/problems/group-anagrams/) · [438 — Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/)

📝 **Problem Statement:** Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`. An anagram uses all original letters exactly once.

**Input:** `s = "anagram"`, `t = "nagaram"` → **Output:** `true`  
**Input:** `s = "rat"`, `t = "car"` → **Output:** `false`

#### Approach 1 — Sort (Brute Force)

Sort both strings; anagrams produce identical sorted output.

```java
import java.util.Arrays;

class Solution {
    public boolean isAnagram(String s, String t) {
        if (s.length() != t.length()) return false;
        char[] sc = s.toCharArray(), tc = t.toCharArray();
        Arrays.sort(sc);
        Arrays.sort(tc);
        return Arrays.equals(sc, tc);
    }
}
```

**Time Complexity:** O(n log n)  
**Space Complexity:** O(n)

#### Approach 2 — Character Frequency Array (Optimal)

Fixed `int[26]` array: increment for `s`, decrement for `t`. All zeros at end → anagram.

```java
class Solution {
    public boolean isAnagram(String s, String t) {
        if (s.length() != t.length()) return false;
        int[] freq = new int[26];
        for (int i = 0; i < s.length(); i++) {
            freq[s.charAt(i) - 'a']++;
            freq[t.charAt(i) - 'a']--;
        }
        for (int count : freq) {
            if (count != 0) return false;
        }
        return true;
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1) — fixed 26-element array

> **Unicode variant:** If inputs may contain Unicode characters (not just `a-z`), use `HashMap<Character, Integer>` with the same increment/decrement logic — O(n) time, O(k) space where k is the distinct character count.

---

<a id="13-group-anagrams"></a>
## 13. Group Anagrams 🔥🔥

**🎯 Problem:** [49 — Group Anagrams](https://leetcode.com/problems/group-anagrams/) 🔥🔥 · **Related:** [242 — Valid Anagram](https://leetcode.com/problems/valid-anagram/)

📝 **Problem Statement:** Given an array of strings, group the anagrams together and return them in any order.

**Input:** `["eat","tea","tan","ate","nat","bat"]`  
**Output:** `[["bat"],["nat","tan"],["ate","eat","tea"]]`

> 💡 **Key Insight:** Two strings are anagrams **iff their sorted characters are identical**. That gives every anagram group a canonical key — which turns grouping into a single HashMap pass.

#### Approach 0 — Brute Force (for contrast)

Compare every pair of strings, sorting both to test anagram-ness, and merge matches into groups. Nested loops over `n` strings with an O(k log k) sort per comparison.

**⚡ Time Complexity:** O(n² × k log k) where k = max string length  
**💾 Auxiliary Space:** O(n × k)

The insight that kills the outer loop: you never need to compare two strings *to each other*. Canonicalise each string once and let the map do the grouping.

#### Approach 1 — Sort Each String as Key

Sort each string alphabetically; anagrams share the same sorted key. Use the sorted string as a HashMap key to group.

```java
import java.util.*;

class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> map = new HashMap<>();
        for (String s : strs) {
            char[] ch = s.toCharArray();
            Arrays.sort(ch);
            String key = new String(ch);
            map.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
        }
        return new ArrayList<>(map.values());
    }
}
```

**Time Complexity:** O(n × k log k) — `n` strings, each sorted in O(k log k)  
**Space Complexity:** O(n × k)

#### Approach 2 — Character Frequency Array as Key (Optimal)

Encode each string as a 26-count frequency string `"#2#1#0..."` — avoids sorting entirely.

```java
import java.util.*;

class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> map = new HashMap<>();
        for (String s : strs) {
            int[] count = new int[26];
            for (char c : s.toCharArray()) count[c - 'a']++;
            StringBuilder key = new StringBuilder();
            for (int c : count) key.append('#').append(c);
            map.computeIfAbsent(key.toString(), k -> new ArrayList<>()).add(s);
        }
        return new ArrayList<>(map.values());
    }
}
```

**Time Complexity:** O(n × k) — no sort  
**Space Complexity:** O(n × k)

| Approach | Time | Space | Key idea |
|:---|:---:|:---:|:---|
| Brute Force | O(n² × k log k) | O(n × k) | Check every pair |
| **Sort-based** | **O(n × k log k)** | **O(n × k)** | Sorted string as HashMap key |
| **Frequency key (optimal)** | **O(n × k)** | **O(n × k)** | Count array encoded as string key |

<details>
<summary><b>💡 Insight: Why use a frequency-count key instead of a sorted string?</b></summary>

`Arrays.sort(char[])` is O(k log k) per string. For large inputs with long strings, the char-count key (`O(k)` per string) is faster. In interviews, mentioning this optimisation after giving the sorted-key answer signals depth.

The encoded key `"#1#0#0...#1#0"` is unique per frequency profile — two strings have the same key iff they are anagrams. The `#` separators prevent collision between, e.g., `a=12,b=0` (key `"#12#0..."`) and `a=1,b=20` (key `"#1#20..."`).

---

</details>
<br/>

#### 🧩 Same pattern on a matrix: LC 1072 — Flip Columns For Maximum Number of Equal Rows ⚡

**🎯 Problem:** [1072 — Flip Columns For Maximum Number of Equal Rows](https://leetcode.com/problems/flip-columns-for-maximum-number-of-equal-rows/)

📝 **Problem Statement:** You get a binary matrix. You may flip any set of columns (flip = every 0 in the column becomes 1, and every 1 becomes 0). Return the largest number of rows that can have **all values equal** (all 0s or all 1s) after the flips.

**Input:** `[[0,0,0],[0,0,1],[1,1,0]]` → **Output:** `2`. Flip column 2: rows 1 and 2 become `[0,0,0]` and `[1,1,1]`.

> 💡 **Key Insight:** Two rows can both become all-equal with the **same** flips only when they are **the same row or exact complements** (`[0,0,1]` and `[1,1,0]`). So give each row a key that is the same for a row and its complement: flip the row so it **starts with 0** (`v ^ row[0]`). Then it is Group Anagrams again — count rows per key and return the largest group.

```java
class Solution {
    public int maxEqualRowsAfterFlips(int[][] matrix) {
        Map<String, Integer> count = new HashMap<>();
        int best = 0;
        for (int[] row : matrix) {
            // Normalize: flip the row (XOR with row[0]) so that it starts with 0.
            // A row and its complement now get the same key.
            StringBuilder key = new StringBuilder();
            for (int v : row) {
                key.append(v ^ row[0]);
            }
            int c = count.merge(key.toString(), 1, Integer::sum);
            best = Math.max(best, c);
        }
        return best;
    }
}
```

| Row | `row[0]` | Key (`v ^ row[0]`) |
|:---:|:---:|:---:|
| `[0,0,0]` | 0 | `000` |
| `[0,0,1]` | 0 | `001` |
| `[1,1,0]` | 1 | `001` ← same key as row 1 |

Largest group = 2.

**Time Complexity:** O(m × n) — each cell is read once  
**Space Complexity:** O(m × n) — one key per row

> 🔑 **The pattern to remember:** when the problem says "these things count as the same", build a key that is equal for all of them. Group Anagrams sorts the letters; LC 1072 flips the row to start with 0; [LC 694 Distinct Islands](16_Graph.md#14c-related-flood-fill-problems) stores each cell's offset from the island's first cell.

---

<a id="14-contains-duplicate"></a>
## 14. Contains Duplicate 🔥🔥

**🎯 Problem:** [217 — Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)

🔁 **Problem Statement:** Given an integer array `nums`, return `true` if any value appears **at least twice**, and `false` if every element is distinct.

| Input | Output |
|:---|:---:|
| `nums = [1, 2, 3, 1]` | `true` |
| `nums = [1, 2, 3, 4]` | `false` |
| `nums = [1, 1, 1, 3, 3, 4, 3, 2, 4, 2]` | `true` |

> 💡 The canonical **HashSet** problem — `HashSet.add()` returns `false` when the element is already present, so a duplicate is caught the moment insertion fails. **Early-exit** right there; no need to scan the rest of the array.

**⚠️ Naive — O(n²):** compare every pair `(i, j)` — too slow for large inputs.

**✅ Optimal — HashSet, single pass with early exit:**

```java
import java.util.HashSet;
import java.util.Set;

class Solution {
    public boolean containsDuplicate(int[] nums) {
        Set<Integer> seen = new HashSet<>();
        for (int n : nums) {
            // add() returns false if n is already present → duplicate found
            if (!seen.add(n)) {
                return true;
            }
        }
        return false;
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

> 🔁 **Alternative — sort first:** `Arrays.sort(nums)`, then check adjacent pairs `nums[i] == nums[i - 1]`. O(n log n) time but O(1) extra space — useful when memory is constrained.

> 🔗 **Also see:** [Count Distinct Elements in Array](#8-count-distinct-elements-in-array) — same HashSet idea, counts uniques instead of detecting a repeat.

---

<a id="15-valid-sudoku"></a>
## 15. Valid Sudoku ⚡

**🎯 Problem:** [36 — Valid Sudoku](https://leetcode.com/problems/valid-sudoku/) · **Extended:** [37 — Sudoku Solver](https://leetcode.com/problems/sudoku-solver/) (backtracking)

🔲 **Problem Statement:** Determine if a `9 × 9` Sudoku board is valid. Only the **filled** cells are validated against three rules:
1. Each **row** contains the digits `1–9` without repetition.
2. Each **column** contains the digits `1–9` without repetition.
3. Each of the nine `3 × 3` **sub-boxes** contains the digits `1–9` without repetition.

Empty cells are `'.'`. A valid board is **not** necessarily solvable — we only check for current rule violations.

#### 💡 Approach — One HashSet across Rows, Columns, and Boxes

The whole problem is duplicate detection across three groupings. Walk the board once; for each filled cell, try to register its digit in the row, column, and box. If `add()` ever returns `false`, a duplicate exists → invalid.

The only trick is **identifying the box**: `box = (row / 3) * 3 + (col / 3)` maps each cell to one of nine boxes `0–8`.

```java
import java.util.*;

class Solution {
    public boolean isValidSudoku(char[][] board) {
        Set<String> seen = new HashSet<>();
        for (int r = 0; r < 9; r++) {
            for (int c = 0; c < 9; c++) {
                char d = board[r][c];
                if (d == '.') continue; // skip empty cells

                int box = (r / 3) * 3 + (c / 3);
                // encode three distinct claims with prefixes so they never collide
                if (!seen.add(d + "@row" + r) ||
                    !seen.add(d + "@col" + c) ||
                    !seen.add(d + "@box" + box)) {
                    return false; // duplicate in row, column, or box
                }
            }
        }
        return true;
    }
}
```

**Time Complexity:** O(1) — the board is fixed at 81 cells (formally O(n²) for an n×n board)  
**Space Complexity:** O(1) — at most 81 × 3 entries (O(n²) for general n)

<details>
<summary><b>💡 Insight: Why the <code>@row</code> / <code>@col</code> / <code>@box</code> prefixes?</b></summary>

A single shared `HashSet<String>` works only if the three claim types can't collide. Encoding `5@row0` vs `5@col0` vs `5@box0` keeps them distinct — the digit `5` in row 0, column 0, and box 0 are three independent facts. The literal text guarantees no accidental overlap (same idea as the `#` separator in [Group Anagrams](#13-group-anagrams)).

**Cleaner alternative:** three arrays of bitmasks — `int[] rows, cols, boxes` — set bit `d` via `mask |= (1 << d)`, checking `(mask >> d) & 1` first. Pure O(1) integer ops, no string allocation. Mention this if asked to optimize.

---

</details>
<br/>

---

<a id="16-encode-and-decode-strings"></a>
## 16. Encode and Decode Strings 🔥

**🎯 Problem:** [GFG — Encode and Decode Strings](https://www.geeksforgeeks.org/problems/encode-and-decode-strings/1) 🔥

> 🔒 **LeetCode 271 is premium-locked** — [leetcode.com/problems/encode-and-decode-strings](https://leetcode.com/problems/encode-and-decode-strings/) needs a subscription. Submit against [**GFG**](https://www.geeksforgeeks.org/problems/encode-and-decode-strings/1) (email/Google) or [NeetCode](https://neetcode.io/problems/string-encode-and-decode/question) (Google/GitHub, keeps LC's `List<String>` signature); [LintCode 659](https://www.lintcode.com/problem/659/) mirrors it too but demands a **phone number**. Interviewers still call it "LC 271", so keep the number.

> 🔴 **A version with a `":;"` delimiter — accepted by GFG, still wrong.** Any separator is a legal payload byte, so only length-prefixing is content-agnostic. Failure analysis in [`09_String.md` §12](09_String.md#12-encode-and-decode-strings), which also holds the string-design framing of this same protocol.

🔐 **Problem Statement:** Design an algorithm to **encode** a list of strings into a single string, then **decode** that string back into the original list. The strings can contain **any** characters — including digits, spaces, and any delimiter you might pick.

**Example:** `["lint", "code", "love", "you"]` → encode → one string → decode → `["lint", "code", "love", "you"]`

#### ⚠️ Why a naive delimiter fails

Joining with a separator like `","` breaks the moment a string **contains** that separator: `["a,b", "c"]` encodes to `"a,b,c"` — indistinguishable from `["a", "b", "c"]`. No single character is safe, because the input alphabet is unrestricted.

#### 💡 Approach — Length Prefixing (Chunked Encoding)

Prefix each string with **its length and a delimiter**: `<len>#<string>`. The decoder reads the number up to `#`, then takes exactly that many characters as the payload — so the payload's contents (even `#` or digits) can never be misread.

```
["lint", "code"]  →  "4#lint4#code"
["a,b", "c"]      →  "3#a,b1#c"
```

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
        List<String> res = new ArrayList<>();
        int i = 0;
        while (i < s.length()) {
            int j = i;
            while (s.charAt(j) != '#') j++;          // read length digits up to '#'
            int len = Integer.parseInt(s.substring(i, j));
            String word = s.substring(j + 1, j + 1 + len); // take exactly len chars
            res.add(word);
            i = j + 1 + len;                          // jump past this chunk
        }
        return res;
    }
}
```

**Time Complexity:** O(N) for both encode and decode, where N is the total length of all strings  
**Space Complexity:** O(N) for the output

<details>
<summary><b>💡 Insight: Why length-prefixing beats escaping</b></summary>

The alternative is **escaping** the delimiter (e.g. replace `#` with `##`, use a single `#` as the real separator). It works but is fiddly and error-prone. Length-prefixing sidesteps the problem entirely: the decoder never *searches* for a delimiter inside the payload — it knows up front exactly how many characters to read. This is the same framing real protocols use (HTTP `Content-Length`, Redis RESP bulk strings). Mentioning that connection signals systems depth.

---

</details>
<br/>

---

<a id="17-intersection-of-two-array"></a>
## 17. Intersection of Two Array 🔥

**🎯 Problem:** [349 — Intersection of Two Arrays](https://leetcode.com/problems/intersection-of-two-arrays/) · [GFG — Intersection of two arrays](https://www.geeksforgeeks.org/problems/intersection-of-two-arrays2404/1) · **Extended:** [350 — Intersection of Two Arrays II](https://leetcode.com/problems/intersection-of-two-arrays-ii/)

🔗 **Problem Statement:** Count distinct common elements between two arrays.

**Input:**  
`Array1 = {10, 15, 20, 15, 30, 30, 5}`  
`Array2 = {30, 5, 30, 80}`

**Output:** `Common elements: 2`

Steps:-

  * Store Elements of First Array: set1 will hold the unique elements from array1.
  * Find Common Elements: Iterate through array2 and add elements to commonElements if they are in set1.
  * Since commonElements is a HashSet, it will only store distinct elements and ignore duplicates.
  * Count Common Elements: The size of commonElements gives the number of distinct common elements.

```java
import java.util.Arrays;
import java.util.HashSet;
import java.util.Set;

public class Test {
    public static void main(String[] args) {
        Integer[] array1 = { 10, 15, 20, 15, 30, 30, 5 };
        Integer[] array2 = { 30, 5, 30, 80 };

        Set<Integer> set1 = new HashSet<>(Arrays.asList(array1));
        Set<Integer> commonElements = new HashSet<>();
        for (int k : array2) {
            if (set1.contains(k)) {
                commonElements.add(k);
            }
        }
        System.out.println(commonElements.size());
    }
}
```

**Time Complexity:** O(m + n)
- Building the Set from array1: O(m) time
- Finding Common Elements in array2: O(n) time

**Space Complexity:** O(m + min(m, n))

It can be also done using `retainAll()`. The `retainAll()` keeps only the elements that are present in both sets:

```java
Set<Integer> set1 = new HashSet<>(Arrays.asList(array1)); 
Set<Integer> set2 = new HashSet<>(Arrays.asList(array2)); 
set1.retainAll(set2); 
System.out.println(set1.size()); // Output: 2
```

Also see:- [Intersection of two sorted array](05_Sorting.md#intersection-of-two-sorted-arrays)

**Extended Problem:** [350 — Intersection of Two Arrays II](https://leetcode.com/problems/intersection-of-two-arrays-ii/)

Problem Description: Given two integer arrays nums1 and nums2, return an array of their intersection. Each element in the result must appear as many times as it shows in both arrays and you may return the result in any order.

Unlike Problem 349 which returns **unique** common elements, this problem returns the intersection **with duplicates** — each element appears as many times as it shows in **both** arrays.

**Input:** `nums1 = [1, 2, 2, 1]`, `nums2 = [2, 2]` → **Output:** `[2, 2]`  
**Input:** `nums1 = [4, 9, 5]`, `nums2 = [9, 4, 9, 8, 4]` → **Output:** `[4, 9]`

**Approach:** Build a frequency map of `nums1`, then iterate `nums2` — if element exists in map, add to result and **decrement** count (so we don't use more than available).

**Algorithm:**
1. Build a frequency map from `nums1` counting how many times each element appears
2. Iterate through `nums2`; if an element exists in the map with count > 0, add it to the result and decrement the count
3. Convert the result list to an array and return it

```java
import java.util.Map.Entry;
import java.util.*;

class Solution {
    public int[] intersect(int[] nums1, int[] nums2) {
        Map<Integer, Integer> map = new HashMap<>();
        List<Integer> list = new ArrayList<>();
        for (int k : nums1) {
            map.put(k, map.getOrDefault(k, 0) + 1);
        }
        for (int k : nums2) {
            if (map.containsKey(k) && map.get(k) > 0) {
                list.add(k);
                map.put(k, map.get(k) - 1);
            }
        }
        int[] array = new int[list.size()];
        for (int i = 0; i < list.size(); i++) {
            array[i] = list.get(i);
        }
        return array;
    }
}
```

---

<a id="18-union-of-two-unsorted-array"></a>
## 18. Union of two unsorted Array ⚡

**🎯 Problem:** [GFG — Union of Two Arrays](https://www.geeksforgeeks.org/problems/union-of-two-arrays3538/1)

🔀 Ignore the duplicates in the union and count the number of elements in the union.

**Input:**  
`Array1 = {15, 20, 5, 20}`  
`Array2 = {15, 15, 15, 20, 10}`

**Output:** Union elements: 4

```java
Integer[] array1 = { 15, 20, 5, 20 };
Integer[] array2 = { 15, 15, 15, 20, 10 };

Set<Integer> unionSet = new HashSet<>(Arrays.asList(array1));
unionSet.addAll(Arrays.asList(array2));
System.out.println(unionSet.size()); // 4
```

**Time Complexity:** O(m + n)  
**Space Complexity:** O(m + n), where m and n are the sizes of array1 and array2, respectively.

In the case of sorted arrays, The two-pointer technique is more straightforward for sorted arrays and avoids the overhead of set operations, making it a better choice for this specific scenario. Also see:- [Union of two sorted array](05_Sorting.md#union-of-two-sorted-arrays)

---

Pair sum in an unsorted array and Two Sum (LC 1) — HashSet, HashMap value → index and frequency-map variants — are covered in [Searching §13a — Pair Sum in Unsorted Array](06_Searching.md#a-pair-sum-in-unsorted-array), alongside the sorted two-pointer versions.

---

<a id="19-subarray-with-zero-sum"></a>
## 19. Subarray with Zero Sum 🔥

**🎯 Problem:** [GFG — Subarray with 0 Sum](https://www.geeksforgeeks.org/problems/subarray-with-0-sum-1587115621/1)

🔍 **Problem Statement:** Find whether there is a subarray with sum = 0 or not.

**Examples:**

- **Input:** `Array = {1, 4, 13, -3, -10, 5}`  
  **Output:** `Yes`

- **Input:** `Array = {-1, 4, -3, 5, 1}`  
  **Output:** `Yes`

- **Input:** `Array = {5, 6, 0, 8}`  
  **Output:** `Yes`

- **Input:** `Array = {3, 1, -2, 5, 6}`  
  **Output:** `No`

Sub array are contiguous elements in the array. Sub array of {5, 10, 15} are:-

  * Subarray starting from index 0: {5}, {5, 10}, {5, 10, 15}
  * Subarray starting from index 1: {10}, {10, 15}
  * Subarray starting from index 2: {15}

To solve this problem we can use prefixSum and hashing. **Calculate the prefix sum, store it in the HashSet, and find whether the current prefix_sum already exists or not.**

#### 💡 Example Walkthrough

**Array:** `{1, 4, 13, -3, -10, 5}`

```
Array:    [1,   4,   13,  -3,  -10,   5]
Index:     0    1    2     3     4     5
                ↑                ↑
           prefixSum=5      prefixSum=5 again!
                └─── subarray sum = 0 ───┘
                     {4, 13, -3, -10}
```

| Index | Element | Prefix Sum | HashSet (before check) | Already in Set? | Result |
|:---:|:---:|:---:|:---|:---:|:---|
| 0 | 1 | 1 | `{}` | No | Add `1` → `{1}` |
| 1 | 4 | 5 | `{1}` | No | Add `5` → `{1, 5}` |
| 2 | 13 | 18 | `{1, 5}` | No | Add `18` → `{1, 5, 18}` |
| 3 | -3 | 15 | `{1, 5, 18}` | No | Add `15` → `{1, 5, 18, 15}` |
| 4 | -10 | **5** | `{1, 5, 18, 15}` | ✅ **Yes!** | **Found! Return `true`** |

At index 4, the prefix sum becomes `5`, which **already exists** in the set (added at index 1).

> 🔑 **Key Insight:** If `prefixSum[i] == prefixSum[j]` (where `j > i`), then `sum(arr[i+1]...arr[j]) = prefixSum[j] - prefixSum[i] = 0`. The subarray between those indices has a zero sum!
>
> **Special Case:** If `prefixSum` itself becomes `0` at any point, it means the subarray from index `0` to current index sums to `0`. Example: `{-3, 2, 1, 4}` → prefix sums: `-3, -1, 0` → at index 2, `prefixSum = 0`, so `{-3, 2, 1}` sums to `0`.

Steps:

  * Prefix Sum: Calculate the cumulative sum of elements as you iterate through the array.
  * Hash Set: Store each prefix sum in a hash set.
  * Check Conditions: If a prefix sum is repeated or equals zero, a subarray with sum 0 exists.

```java
import java.util.HashSet;
import java.util.Set;

public class Test {
    public static void main(String[] args) {
        int[] array = { 1, 4, 13, -3, -10, 5 };
        System.out.println(subArrayWith0Sum(array));
    }

    private static boolean subArrayWith0Sum(int[] array) {
        Set<Integer> set = new HashSet<>();
        int prefixSum = 0;
        for (int k : array) {
            prefixSum += k;
            if (set.contains(prefixSum)) {
                return true;
            }

            // handle the case where prefixSum =0 exist from 0 to j
            // like {-3, 2, 1, 4}
            if (prefixSum == 0) {
                return true;
            }
            set.add(prefixSum);
        }
        return false;
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

---

<a id="20-subarray-with-given-sum"></a>
## 20. Subarray With Given Sum 🔥

**🎯 Problem:** [560 — Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) · **Related:** [2461 — Max Sum of Distinct Subarrays With Length K](https://leetcode.com/problems/maximum-sum-of-distinct-subarrays-with-length-k/)

📈 **Problem Statement:** Given an array and a target sum, find whether there exists a subarray with the given sum.

**Examples:**

- **Input:** `Array = {5, 8, 6, 13, 3, -1}`, `Sum = 22`  
  **Output:** `Yes`

- **Input:** `Array = {15, 2, 8, 10, -5, -8, 6}`, `Sum = 3`  
  **Output:** `Yes`

- **Input:** `Array = {3, 2, 5, 6}`, `Sum = 10`  
  **Output:** `No`

We can use a **HashMap** to track the **cumulative** sum and check if the subarray with the given sum exists.

It is very similar to the previous problem. **Calculate the prefix sum, store it in the HashSet, and find whether the (prefix_sum – sum) exists or not.** If there is a subarray with sum 0 then in the prefix_sum array, there will be a duplicate.

  * **Prefix Sum** : Calculate the cumulative sum (prefix sum) as you iterate through the array.
  * **Hash Map** : Use a hash map to store the prefix sums and their indices.
  * **Check for Subarray** : For each element, check if the difference between the current prefix sum and the target sum exists in the hash map. If it does, it means there is a subarray with the given sum.

```java
import java.util.HashSet;
import java.util.Set;

public class Test {
    public static void main(String[] args) {
        int[] array = { 5, 8, 6, 13, 3, -1 };
        System.out.println(subArrayWithSum(array, 22));
    }

    private static boolean subArrayWithSum(int[] array, int sum) {
        Set<Integer> set = new HashSet<>();
        int prefixSum = 0;
        for (int k : array) {
            prefixSum += k;
            if (set.contains(prefixSum - sum)) {
                return true;
            }

            // handle the case where prefixSum = sum exist from 0 to j
            if (prefixSum == sum) {
                return true;
            }
            set.add(prefixSum);
        }
        return false;
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

---

<a id="21-count-subarray-with-given-sum"></a>
## 21. Count Subarray with Given Sum 🔥🔥

**🎯 Problem:** [560 — Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) 🔥🔥 | [Solution](https://www.youtube.com/watch?v=xvNwoz-ufXA) · **Related:** [974 — Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/) · [523 — Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum/)

🔢 **Problem Statement:** Given an array of integers `nums` and an integer `k`, return the total number of subarrays whose sum equals to k.

A subarray is a contiguous non-empty sequence of elements within an array.

**Examples:**

- **Input:** `nums = [1,1,1]`, `k = 2`  
  **Output:** `2`

- **Input:** `nums = [1,2,3]`, `k = 3`  
  **Output:** `2`

Prefix Sum and HashMap: The solution uses the concept of prefix sums to efficiently find subarrays that sum up to k. The prefix sum up to the current element is stored in prefixSum, and a HashMap (map) is used to track the frequency of each prefix sum encountered.

Finding Subarrays: When iterating through the array, the key insight is that if prefixSum – k is found in the map, it indicates that there is a subarray (or multiple subarrays) ending at the current index that sums to k. By adding the frequency of prefixSum – k to count, we ensure all such subarrays are counted.

Efficient Update: The map is updated with the current prefixSum to keep track of all the prefix sums encountered so far, allowing for efficient lookups and updates.
```java
import java.util.*;

class Solution {
    public int subarraySum(int[] nums, int k) {
        int count = 0, prefixSum = 0;
        Map<Integer, Integer> map = new HashMap<>();
        for (int i : nums) {
            prefixSum += i;

            // handle the case where prefixSum = k exists from index 0 to current
            if (prefixSum == k) {
                count++;
            }

            if (map.containsKey(prefixSum - k)) {
                count += map.get(prefixSum - k);
            }
            map.put(prefixSum, map.getOrDefault(prefixSum, 0) + 1);
        }
        return count;
    }
}
```

<details>
<summary><b>💡 Insight: Two ways to handle subarrays starting at index 0</b></summary>

When `prefixSum == k`, the subarray from index `0` to current index has sum `k`. Two equivalent approaches exist:

**Approach 1 — Special-case check (used above)**
```java
if (prefixSum == k) count++;   // handles arr[0..j] directly
// then: if (map.containsKey(prefixSum - k)) count += map.get(prefixSum - k);
```

**Approach 2 — Seed the map with `{0: 1}` (cleaner, interview-preferred)**
```java
map.put(0, 1);  // empty prefix has sum 0, seen once
// then ONLY: if (map.containsKey(prefixSum - k)) count += map.get(prefixSum - k);
// when prefixSum == k → (prefixSum - k) == 0 → hits the seed → count++
```

Approach 2 eliminates the special-case branch entirely. Most interviewers expect this pattern — seeding `{0: 1}` signals you understand the prefix-sum invariant, not just the code.

---

</details>
<br/>

---

<a id="22-longest-subarray-with-given-sum"></a>
## 22. Longest Subarray with given Sum 🔥🔥

**🎯 Problem:** [GFG — Longest Sub-Array with Sum K](https://www.geeksforgeeks.org/problems/longest-sub-array-with-sum-k0809/1) · **Related:** [GFG — Largest Subarray with 0 Sum](https://www.geeksforgeeks.org/problems/largest-subarray-with-0-sum/1)

📏 **Problem Statement:** Given an array of integers and a target sum, find the length of the longest subarray that sums to the target sum. If no such subarray exists, return 0.

**Examples:**

- **Input:** `Array = {5, 8, -4, -4, 9, -2, 2}`, `Sum = 0`  
  **Output:** `3` (max_len: (8, -4, -4) or (-2, 2))

- **Input:** `Array = {3, 1, 0, 1, 8, 2, 3, 6}`, `Sum = 5`  
  **Output:** `4`

- **Input:** `Array = {8, 3, 7}`, `Sum = 15`  
  **Output:** `0`

We can use a combination of prefix sums and a hash map to efficiently find the longest subarray with the given sum. This ensures an O(n) time complexity.

We use the prefix sum and check whether prefix_sum – sum already exists in the previously occurred prefix sum or not. If yes then after that point to till this point subarray exist. In HashMap store prefix and index (leftmost appearance).

For prefix_sum = {8, 11, 12, 17, 11, 17, 19, 21}. If the value appears multiple times, then just store the first appearance.  
Prefix sum Map = {(8, 0), (11, 1), (12, 2), (17, 3), (19, 6), (21, 7)}
```java
import java.util.HashMap;
import java.util.Map;

public class Test {
    public static void main(String[] args) {
        int[] array = { 8, 3, 1, 5, -6, 6, 2, 2 };
        System.out.println(longestSubArrayWithSum(array, 4)); // 4 from {-6, 6, 2, 2}
    }

    private static int longestSubArrayWithSum(int[] array, int sum) {
        Map<Integer, Integer> map = new HashMap<>();
        int prefixSum = 0, res = 0;
        for (int i = 0; i < array.length; i++) {
            prefixSum += array[i];

            // Check if the prefix sum is equal to the target sum
            if (prefixSum == sum) {
                res = i + 1;
            }

            // If the prefix sum is not seen before, put it in the map
            if (!map.containsKey(prefixSum)) {
                map.put(prefixSum, i);
            }

            // Check if there exists a subarray with the target sum
            if (map.containsKey(prefixSum - sum)) {
                res = Math.max(res, i - map.get(prefixSum - sum));
            }
        }
        return res;
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

---

<a id="23-longest-subarray-with-equal-number-of-0s-and-1s"></a>
## 23. Longest Subarray with Equal Number of 0's and 1's 🔥🔥

**🎯 Problem:** [525 — Contiguous Array](https://leetcode.com/problems/contiguous-array/) · **Related:** [GFG — Largest Subarray of 0s and 1s](https://www.geeksforgeeks.org/problems/largest-subarray-of-0s-and-1s/1)

⚖️ **Problem Statement:** Given a binary array, find the longest subarray with an equal number of 0's and 1's.

**Example:** `{0, 0, 0, 1, 1, 0, 0, 0, 0, 1}`  
The longest sub-array where 0's and 1's are the same count: `{0, 0, 1, 1}`, `{0, 1, 1, 0}`, or `{1, 1, 0, 0}`

This problem is going to be reduced to the problem of finding the length of the longest subarray with 0 sum.

**If we replace all the 0 with -1, then the array becomes {-1, -1, -1, 1, 1, -1, -1, -1, -1, 1}, and the problem becomes finding the longest subarray with 0 sum.**

Therefore while doing prefix sum consider 0 as -1.
```java
import java.util.HashMap;
import java.util.Map;

public class Test {
    public static void main(String[] args) {
        int[] array = { 1, 0, 1, 1, 1, 0, 0 };
        System.out.println(longestEqual0And1(array)); // 4
    }

    private static int longestEqual0And1(int[] array) {
        Map<Integer, Integer> map = new HashMap<>();
        map.put(0, -1); // Initialize to handle the case when subarray starts from index 0

        int prefixSum = 0, res = 0;
        for (int i = 0; i < array.length; i++) {
            int key = array[i] == 0 ? -1 : 1;
            prefixSum += key;

            // Check if the prefix sum is equal to the target sum
            if (prefixSum == 0) {
                res = i + 1;
            }

            // If the prefix sum is not seen before, put it in the map
            if (map.containsKey(prefixSum)) {
                res = Math.max(res, i - map.get(prefixSum));
            } else {
                map.put(prefixSum, i);
            }
        }
        return res;
    }
}
```

<details>
<summary><b>💡 Insight: Why seed <code>map.put(0, -1)</code> and why treat 0 as -1?</b></summary>

**Why replace 0 with -1?**
Equal 0s and 1s means `count(1) - count(0) = 0`. Mapping `0 → -1` turns the array into `+1`/`-1` values, and "equal 0s and 1s" becomes a **zero-sum subarray** problem. Clean reduction to a known pattern.

**Why seed `map.put(0, -1)` instead of `map.put(0, 0)`?**
We store `(prefixSum → earliest_index)` to maximise length via `i - map.get(prefixSum)`. The seed value `-1` means "before the array starts." When `prefixSum == 0` at index `i`, the full subarray `arr[0..i]` qualifies: length = `i - (-1) = i + 1`. Using `0` instead gives `i - 0 = i`, silently dropping element at index 0.

**Pattern generalisation:** `{0: -1}` is the correct seed whenever you want the longest subarray with a given sum starting from index 0. It represents "the empty prefix at position before the array."

---

</details>
<br/>

---

<a id="24-longest-common-span-with-same-sum-in-two-binary-arrays"></a>
## 24. Longest Common Span with Same Sum in Two Binary Arrays ⚡

**🎯 Problem:** [GFG — Longest Common Span with Same Sum in Binary Arrays](https://www.geeksforgeeks.org/problems/longest-span-with-same-sum-in-two-binary-arrays5Group/1)

🔗 **Problem Statement:** Given two binary arrays `arr1` and `arr2` of the same size, find the length of the longest span (subarray) where the sum of elements is the same in both arrays.

**Examples:**

- **Input:**  
  `Array 1: [0, 1, 0, 0, 0, 0]`  
  `Array 2: [1, 0, 1, 0, 0, 1]`  
  **Output:** `4` (span from index 1 to 4: arr1 sum = 1, arr2 sum = 1)

- **Input:**  
  `Array 1: {0, 1, 0, 1, 1, 1, 1}`  
  `Array 2: {1, 1, 1, 1, 1, 0, 1}`  
  **Output:** `6` (from 1st index to end in both arrays)

- **Input:**  
  `Array 1: {0, 0, 0}`  
  `Array 2: {1, 1, 1}`  
  **Output:** `0`

- **Input:**  
  `Array 1: {0, 0, 1, 0}`  
  `Array 2: {1, 1, 1, 1}`  
  **Output:** `1` (at 2nd index)

This problem is going to be reduced to the problem of finding the longest subarray with 0 sum.

1. Subtract one array from another.
2. Find the longest sub-array with 0 sum in the resultant array.

We subtract both arrays because 0-0 & 1-1 become 0 therefore they belong to our subarray. The 0-1 and 1-0 results in 1, -1. If there is a common distribution between 1 & -1 then they belong to the subarray.

```java
import java.util.HashMap;
import java.util.Map;

public class Test {
    public static void main(String[] args) {
        int[] array1 = { 0, 1, 0, 1, 1, 1, 1 };
        int[] array2 = { 1, 1, 1, 1, 1, 0, 1 };
        System.out.println(longestCommonSpan(array1, array2)); // 6
    }

    private static int longestCommonSpan(int[] arr1, int[] arr2) {
        // subtract one array from another array
        for (int i = 0; i < arr1.length; i++) {
            arr1[i] -= arr2[i];
        }
        return longestEqual0And1(arr1);
    }

    // longestEqual0And1() method from previous example
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

---

<a id="14-longest-consecutive-subsequence"></a>
<a id="25-longest-consecutive-subsequence--lc-128"></a>
## 25. Longest Consecutive Subsequence — LC 128 🔥🔥

**🎯 Problem:** [128 — Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) · **Related:** [GFG — Longest Consecutive Subsequence](https://www.geeksforgeeks.org/problems/longest-consecutive-subsequence2449/1)

🔢 **Problem Statement:** Given an array of integers, find the length of the longest subsequence of consecutive integers in the array.

**Input:** `Array: [100, 4, 200, 1, 3, 2]`  
**Output:** `4` (The longest consecutive subsequence is [1, 2, 3, 4])

Method-1: Use sorting. In the sorted array, find the max length of the consecutive elements. The time complexity will be O(n log n) + O(n) = O(n log n).

Method 2: Use Hashing.

  * Use a HashSet: Insert all elements of the array into a hash set to allow O(1) time complexity for lookups.
  * Find the Starting Points: Iterate through the array, and for each element, check if it is the start of a sequence (i.e., element – 1 is not in the hash set).
  * Count the Sequence Length: For each starting point, count the length of the consecutive sequence by checking subsequent elements (element + 1, element + 2, etc.).
  * Track the Maximum Length: Keep track of the maximum length of consecutive sequences found.

```java
import java.util.Arrays;
import java.util.HashSet;
import java.util.Set;

public class Test {
    public static void main(String[] args) {
        Integer[] arr = { 100, 4, 200, 1, 3, 2 };
        System.out.println(longestConsSequence(arr)); // 4
    }

    private static int longestConsSequence(Integer[] arr) {
        int max = 0;
        // Insert all array elements into the hash set
        Set<Integer> set = new HashSet<>(Arrays.asList(arr));

        for (int k : arr) {
            // Check if k is the start of a sequence
            if (!set.contains(k - 1)) {
                int count = 1;
                int num = k;
                // Count the length of the sequence
                while (set.contains(++num)) {
                    count++;
                }
                // Update the maximum length of consecutive sequence found
                max = Math.max(max, count);
            }
        }
        return max;
    }
}
```

**Time Complexity:** O(n)

Although it's close to linear time, it still ends up traversing the array multiple times, causing a time limit exceeded error for large inputs. Here's a more efficient solution that ensures linear time complexity, O(n), by avoiding unnecessary checks:

```java
for (int k : nums) {
    count = 1;
    // Check if current element is the start of a sequence
    if (!set.contains(k - 1)) {
        // Count the length of the sequence
        while (set.contains(++k)) {
            count++;
        }
    }
    // Update the result with the maximum length found
    res = Math.max(res, count);
}
```

---

<a id="26-more-than-nk-occurrences"></a>
## 26. More Than n/k Occurrences 🔥

**🎯 Problem:** [GFG — Count Element with More than n/k Occurrences](https://www.geeksforgeeks.org/problems/count-element-occurences/1) · **Related:** [169 — Majority Element](https://leetcode.com/problems/majority-element/) · [229 — Majority Element II](https://leetcode.com/problems/majority-element-ii/)

📊 **Problem Statement:** For a given array and integer k, print all elements which occur more than n/k times, where n is the length of the array.

**Examples:**

- **Input:** `Array = {30, 10, 20, 20, 10, 20, 30, 30}`, `k = 4`  
  **Output:** `20, 30` (As n = 8, n/k = 2, elements appearing more than 2 times)

- **Input:** `Array = {30, 10, 20, 30, 30, 40, 30, 40, 30}`, `k = 2`
  **Output:** `30` (As n = 9, n/k = 4.5, elements appearing more than 4 times)

**Algorithm:**
1. Build a frequency map by iterating through the array and counting each element
2. Iterate through the map entries and print elements whose count exceeds `n/k`

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Map.Entry;

public class Test {
    public static void main(String[] args) {
        int[] arr = { 30, 10, 20, 20, 10, 20, 30, 30 };
        int k = 4;
        nkOccurrence(arr, k); // 20 30
    }

    private static void nkOccurrence(int[] arr, int k) {
        int n = arr.length;
        Map<Integer, Integer> map = new HashMap<>();
        for (int a : arr) {
            map.put(a, map.getOrDefault(a, 0) + 1);
        }
        for (Entry<Integer, Integer> e : map.entrySet()) {
            if (e.getValue() > Math.ceil(n / k)) {
                System.out.println(e.getKey());
            }
        }
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

---

<a id="on--k-solution"></a>
### O(n * k) Solution

Assume N is very large compared to k. In that case, we can use an extended version of the [Boyer-Moore Voting Algorithm](04_Arrays.md#boyer-moore-voting-algorithm) to handle the n/k occurrences case.

Let ‘res\_count’ be the number of elements in the result. Therefore:- res\_count <= k-1.

k * (n/k + 1) <= n  
n + k <= n  
Which can’t be true therefore the number of results <= k-1.

  1. Create an empty map. The size of the map will be <= k-1.
  2. Traverse the elements of the map.

  * If it already occurred then increment the count.
  * Else if map.size() is less than k-1 then store map.put(element, 1).
  * Otherwise, decrease all values in the map by one. If the value becomes 0, then remove that element.

  1. Verify: For all elements in the map, print the elements that actually appear more than n/k times.

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Map.Entry;

public class Test {
    public static void main(String[] args) {
        int[] arr = {30, 10, 20, 20, 10, 20, 30, 30};
        int k = 4;
        nkOccurrence(arr, k); // 20 30
    }

    private static void nkOccurrence(int[] arr, int k) {
        int n = arr.length;
        // Find possible candidates
        Map<Integer, Integer> cand = new HashMap<>();
        for (int a : arr) {
            if (cand.containsKey(a)) {
                cand.put(a, cand.get(a) + 1);
            } else if (cand.size() < k) {
                cand.put(a, 1);
            } else {
                // Decrease count of existing candidates
                for (Entry<Integer, Integer> e : cand.entrySet()) {
                    if (e.getValue() > 1) {
                        cand.put(e.getKey(), cand.get(e.getKey()) - 1);
                    } else {
                        cand.remove(e.getKey());
                    }
                }
            }
        }

        // Verify candidates
        for (Integer key : cand.keySet()) {
            cand.put(key, 0); // Reset count
        }
        for (int a : arr) {
            if (cand.containsKey(a)) {
                cand.put(a, cand.get(a) + 1);
            }
        }

        // Print elements that occur more than n/k times
        for (Entry<Integer, Integer> e : cand.entrySet()) {
            if (e.getValue() > n / k) {
                System.out.println(e.getKey());
            }
        }
    }
}
```

**Time Complexity:** O(n * k) (because when we decrease the count from the map then it runs for k times)  
**Space Complexity:** O(k)

The previous solution took O(n) time and O(n) space, but since in this case n is very large, we have used an extended version of the Boyer-Moore Voting Algorithm which takes O(n * k) time and O(k) space.

---

<a id="27-quick-reference--all-practice-problems"></a>
## 27. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode** and **GeeksforGeeks** problem referenced in this document, organized by topic with difficulty and relevance.

The table contains **32 problems** organized into **4 category sections** matching the document structure:

| Category | Problems | Topics Covered |
|:---|:---:|:---|
| 🟢 **Counting & Frequency** | 14 | Distinct elements, Frequency, In-place count, Top K, Anagram, Flip Columns, Duplicate, Valid Sudoku, Encode/Decode |
| 🔵 **Set Operations & Pairing** | 3 | Intersection, Union — pair/triplet sum moved to [Searching §13](06_Searching.md#13-two-pointer-approach) |
| 🟡 **Prefix Sum + Hashing** | 11 | Subarray sum, Zero sum, Longest subarray, Contiguous array |
| 🔴 **Advanced Hashing** | 5 | Consecutive sequence, n/k occurrences, Majority element |

### 🟢 Counting & Frequency

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [Count Distinct Elements in Every Window](https://www.geeksforgeeks.org/problems/count-distinct-elements-in-every-window/1) | GFG | 🟡 Medium | [§8 Count Distinct](#8-count-distinct-elements-in-array) | ⭐ High — Sliding window + HashSet |
| 2 | [Non-Repeating Element](https://www.geeksforgeeks.org/problems/non-repeating-element3958/1) | GFG | 🟢 Easy | [§8 Count Distinct](#8-count-distinct-elements-in-array) | 🟡 Medium — Good warmup |
| 3 | [Frequency of Limited Range Array Elements](https://www.geeksforgeeks.org/problems/frequency-of-array-elements-1587115620/1) | GFG | 🟢 Easy | [§10 In-Place Frequency](#10-in-place-frequency-count-in-an-array) | ⭐ High — Bounded-range direct-address count |
| 4 | [347 — Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | LC | 🟡 Medium | [§11 Top K Pattern](#11-top-k-by-frequency-pattern--lc-347--451--692) | 🔥 Very High — Top interview question |
| 5 | [451 — Sort Characters By Frequency](https://leetcode.com/problems/sort-characters-by-frequency/) | LC | 🟡 Medium | [§11 Top K Pattern](#11-top-k-by-frequency-pattern--lc-347--451--692) | ⭐ High — String variant of Top-K pattern |
| 5a | [692 — Top K Frequent Words](https://leetcode.com/problems/top-k-frequent-words/) | LC | 🟡 Medium | [§11 Top K Pattern](#11-top-k-by-frequency-pattern--lc-347--451--692) | ⭐ High — Lex tie-break variant |
| 5b | [1636 — Sort Array by Increasing Frequency](https://leetcode.com/problems/sort-array-by-increasing-frequency/) | LC | 🟢 Easy | [§11 Top K Pattern](#11-top-k-by-frequency-pattern--lc-347--451--692) | ⭐ High — freq-ASC + value-DESC tie-break drill |
| 6 | [442 — Find All Duplicates in an Array](https://leetcode.com/problems/find-all-duplicates-in-an-array/) | LC | 🟡 Medium | [§10 In-Place Frequency](#10-in-place-frequency-count-in-an-array) | ⭐ High — In-place marking trick |
| 7 | [448 — Find All Numbers Disappeared in an Array](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/) | LC | 🟢 Easy | [§10 In-Place Frequency](#10-in-place-frequency-count-in-an-array) | ⭐ High — Clever in-place approach |
| 8 | [242 — Valid Anagram](https://leetcode.com/problems/valid-anagram/) | LC | 🟢 Easy | [§12 Valid Anagram](#12-valid-anagram) | 🔥 Very High — Core B75/NC150; most-asked string hashing |
| 9 | [49 — Group Anagrams](https://leetcode.com/problems/group-anagrams/) | LC | 🟡 Medium | [§13 Group Anagrams](#13-group-anagrams) | 🔥 Very High — `computeIfAbsent` + sorted/freq key pattern |
| 9a | [1072 — Flip Columns For Maximum Number of Equal Rows](https://leetcode.com/problems/flip-columns-for-maximum-number-of-equal-rows/) | LC | 🟡 Medium | [§13 Group Anagrams](#13-group-anagrams) | ⭐ High — same "build one key for things that count as the same" idea, on a matrix |
| 10 | [217 — Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) | LC | 🟢 Easy | [§14 Contains Duplicate](#14-contains-duplicate) | 🔥 Very High — Core B75/NC150; canonical HashSet problem |
| 11 | [36 — Valid Sudoku](https://leetcode.com/problems/valid-sudoku/) | LC | 🟡 Medium | [§15 Valid Sudoku](#15-valid-sudoku) | ⭐ High — HashSet per row/col/box; matrix application |
| 12 | [Encode and Decode Strings](https://www.geeksforgeeks.org/problems/encode-and-decode-strings/1) *(LC 271 🔒 premium)* | GFG | 🟡 Medium | [§16 Encode/Decode](#16-encode-and-decode-strings) | 🔥 Very High — NC150 design-string classic |

### 🔵 Set Operations & Pairing

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 13 | [349 — Intersection of Two Arrays](https://leetcode.com/problems/intersection-of-two-arrays/) | LC | 🟢 Easy | [§17 Intersection](#17-intersection-of-two-array) | ⭐ High — HashSet fundamental |
| 14 | [350 — Intersection of Two Arrays II](https://leetcode.com/problems/intersection-of-two-arrays-ii/) | LC | 🟢 Easy | [§17 Intersection](#17-intersection-of-two-array) | ⭐ High — Follow-up with duplicates |
| 15 | [Union of Two Arrays](https://www.geeksforgeeks.org/problems/union-of-two-arrays3538/1) | GFG | 🟢 Easy | [§18 Union](#18-union-of-two-unsorted-array) | 🟡 Medium — Basic set operation |

### 🟡 Prefix Sum + Hashing

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 16 | [Subarray with 0 Sum](https://www.geeksforgeeks.org/problems/subarray-with-0-sum-1587115621/1) | GFG | 🟡 Medium | [§19 Zero Sum](#19-subarray-with-zero-sum) | ⭐ High — Core prefix sum pattern |
| 17 | [Subarray with Given Sum](https://www.geeksforgeeks.org/problems/subarray-with-given-sum-1587115621/1) | GFG | 🟡 Medium | [§20 Given Sum](#20-subarray-with-given-sum) | ⭐ High — Important base problem |
| 18 | [560 — Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | LC | 🟡 Medium | [§21 Count Subarray Sum](#21-count-subarray-with-given-sum) | 🔥 Very High — Top interview classic |
| 19 | [974 — Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/) | LC | 🟡 Medium | [§21 Count Subarray Sum](#21-count-subarray-with-given-sum) | ⭐ High — Tricky modular variant |
| 20 | [2461 — Max Sum of Distinct Subarrays With Length K](https://leetcode.com/problems/maximum-sum-of-distinct-subarrays-with-length-k/) | LC | 🟡 Medium | [§21 Count Subarray Sum](#21-count-subarray-with-given-sum) | ⭐ High — Sliding window + HashSet (relocated from Arrays) |
| 21 | [523 — Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum/) | LC | 🟡 Medium | [§21 Count Subarray Sum](#21-count-subarray-with-given-sum) | ⭐ High — Multiple of K variant |
| 22 | [Longest Sub-Array with Sum K](https://www.geeksforgeeks.org/problems/longest-sub-array-with-sum-k0809/1) | GFG | 🟡 Medium | [§22 Longest Subarray Sum](#22-longest-subarray-with-given-sum) | 🔥 Very High — Must-know pattern |
| 23 | [Largest Subarray with 0 Sum](https://www.geeksforgeeks.org/problems/largest-subarray-with-0-sum/1) | GFG | 🟡 Medium | [§22 Longest Subarray Sum](#22-longest-subarray-with-given-sum) | 🔥 Very High — Freq. asked on GFG |
| 24 | [525 — Contiguous Array](https://leetcode.com/problems/contiguous-array/) | LC | 🟡 Medium | [§23 Equal 0s and 1s](#23-longest-subarray-with-equal-number-of-0s-and-1s) | 🔥 Very High — Clever 0→1 transformation |
| 25 | [Largest Subarray of 0s and 1s](https://www.geeksforgeeks.org/problems/largest-subarray-of-0s-and-1s/1) | GFG | 🟡 Medium | [§23 Equal 0s and 1s](#23-longest-subarray-with-equal-number-of-0s-and-1s) | ⭐ High — GFG version |
| 26 | [Longest Common Span](https://www.geeksforgeeks.org/problems/longest-span-with-same-sum-in-two-binary-arrays5Group/1) | GFG | 🟡 Medium | [§24 Common Span](#24-longest-common-span-with-same-sum-in-two-binary-arrays) | 🟡 Medium — Good reduction exercise |

### 🔴 Advanced Hashing

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 27 | [128 — Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | LC | 🟡 Medium | [§25 Consecutive Subsequence](#14-longest-consecutive-subsequence) | 🔥 Very High — Top FAANG question |
| 28 | [Longest Consecutive Subsequence](https://www.geeksforgeeks.org/problems/longest-consecutive-subsequence2449/1) | GFG | 🟡 Medium | [§25 Consecutive Subsequence](#14-longest-consecutive-subsequence) | ⭐ High — GFG version |
| 29 | [Count Element Occurrences > n/k](https://www.geeksforgeeks.org/problems/count-element-occurences/1) | GFG | 🟡 Medium | [§26 n/k Occurrences](#26-more-than-nk-occurrences) | ⭐ High — Generalized voting |
| 30 | [169 — Majority Element](https://leetcode.com/problems/majority-element/) | LC | 🟢 Easy | [§26 n/k Occurrences](#26-more-than-nk-occurrences) | 🔥 Very High — Boyer-Moore must-know |
| 31 | [229 — Majority Element II](https://leetcode.com/problems/majority-element-ii/) | LC | 🟡 Medium | [§26 n/k Occurrences](#26-more-than-nk-occurrences) | 🔥 Very High — Extended voting classic |

---

### 📊 Difficulty Distribution

```
🟢 Easy / Basic  :  9 problems  ███████░░░░░░░░░░░░░░░░░░░  (28%)
🟡 Medium        : 23 problems  ███████████████████░░░░░░  (72%)
🔴 Hard          :  0 problems  ░░░░░░░░░░░░░░░░░░░░░░░░░░  ( 0%)
─────────────────────────────
📌 Total         : 32 unique problems
🔗 LeetCode      : 19 problems
🔗 GeeksforGeeks : 13 problems
```

> 💡 **Tip:** Hashing problems are primarily 🟡 Medium because they require combining **prefix sums** with **HashMap/HashSet** for efficient lookups. Start with **Two Sum** and **Frequencies** to build fundamentals, then progress to **subarray sum** problems which form a common pattern family.

---

<a id="28-section-coverage-tracker"></a>