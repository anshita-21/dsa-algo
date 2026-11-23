# DSA Patterns – Tips & Tricks

DSA Patterns – Tips & Tricks | 🎯 While solving DSA problems efficiently, recognizing patterns is 𝗰𝗿𝘂𝗰𝗶𝗮𝗹. Here's a quick cheat sheet to help you ace your coding interviews\!

<a id="1-pattern-technique-cheat-sheet"></a>
## 1. Pattern → Technique Cheat Sheet ⚡

**① Structure-driven signals — the input's *shape* names the technique:**

```mermaid
graph LR
    B{"Input Type?"} -->|Sorted Array| C["Binary Search<br/>Two Pointers"]
    B -->|Tree| E["DFS / BFS"]
    B -->|Graph| F["DFS / BFS"]
    B -->|Linked List| G["Two Pointers"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff

    class B primary
    class C,E,F,G secondary
```

**② Goal- and constraint-driven signals — what the question *asks for* names the technique:**

```mermaid
graph LR
    B{"What is asked?"} -->|All Permutations/Subsets| D["Backtracking"]
    B -->|Recursion Banned| H["Stack"]
    B -->|In-place Required| I["Swap Values"]
    B -->|Max/Min Subarray| J["Dynamic Programming"]
    B -->|Top/Least K Items| K["Heap / QuickSelect"]
    B -->|Common Strings| L["Maps / Trie"]
    B -->|Other| M["Map/Set O 1<br/>Sort O n log n"]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class B primary
    class D,H,I success
    class J,K,L,M warning
```

> Both diagrams are branches of the same decision tree — **DSA Problem Patterns → Input Type?**. Read ① first (does the input shape already commit you?), then ② (does the goal or a stated constraint commit you?).

  
💻 𝗜𝗳 𝘁𝗵𝗲 𝗶𝗻𝗽𝘂𝘁 𝗮𝗿𝗿𝗮𝘆 𝗶𝘀 𝘀𝗼𝗿𝘁𝗲𝗱:  
➡️ Use 𝗕𝗶𝗻𝗮𝗿𝘆 𝗦𝗲𝗮𝗿𝗰𝗵 or 𝗧𝘄𝗼 𝗣𝗼𝗶𝗻𝘁𝗲𝗿𝘀 to save time\!  
  
🧩 𝗜𝗳 𝗮𝘀𝗸𝗲𝗱 𝗳𝗼𝗿 𝗮𝗹𝗹 𝗽𝗲𝗿𝗺𝘂𝘁𝗮𝘁𝗶𝗼𝗻𝘀/𝘀𝘂𝗯𝘀𝗲𝘁𝘀:  
➡️ Think Backtracking to explore all possibilities.  
  
🌳 𝗜𝗳 𝗴𝗶𝘃𝗲𝗻 𝗮 𝗧𝗿𝗲𝗲:  
➡️ Apply 𝗗𝗙𝗦 or 𝗕𝗙𝗦 to traverse effectively.  
  
🕸️ 𝗜𝗳 𝗴𝗶𝘃𝗲𝗻 𝗮 𝗚𝗿𝗮𝗽𝗵:  
➡️ Choose between 𝗗𝗙𝗦 and 𝗕𝗙𝗦 for navigation.  
  
🔗 𝗜𝗳 𝗴𝗶𝘃𝗲𝗻 𝗮 𝗟𝗶𝗻𝗸𝗲𝗱 𝗟𝗶𝘀𝘁:  
➡️ 𝗧𝘄𝗼 𝗣𝗼𝗶𝗻𝘁𝗲𝗿𝘀 will help you solve it efficiently.  
  
📦 𝗜𝗳 𝗿𝗲𝗰𝘂𝗿𝘀𝗶𝗼𝗻 𝗶𝘀 𝗯𝗮𝗻𝗻𝗲𝗱:  
➡️ Use a 𝗦𝘁𝗮𝗰𝗸 to mimic recursive behavior.  
  
🔄 𝗜𝗳 𝗺𝘂𝘀𝘁 𝘀𝗼𝗹𝘃𝗲 𝗶𝗻-𝗽𝗹𝗮𝗰𝗲:  
➡️ 𝗦𝘄𝗮𝗽 𝘃𝗮𝗹𝘂𝗲𝘀 or store multiple values in the same pointer.  
  
📈 𝗜𝗳 𝗮𝘀𝗸𝗲𝗱 𝗳𝗼𝗿 𝗺𝗮𝘅𝗶𝗺𝘂𝗺/𝗺𝗶𝗻𝗶𝗺𝘂𝗺 𝘀𝘂𝗯𝗮𝗿𝗿𝗮𝘆:  
➡️ Think 𝗗𝘆𝗻𝗮𝗺𝗶𝗰 𝗣𝗿𝗼𝗴𝗿𝗮𝗺𝗺𝗶𝗻𝗴 for optimal solutions.  
  
🏆 𝗜𝗳 𝗮𝘀𝗸𝗲𝗱 𝗳𝗼𝗿 𝘁𝗼𝗽/𝗹𝗲𝗮𝘀𝘁 𝗞 𝗶𝘁𝗲𝗺𝘀:  
➡️ Utilize a 𝗛𝗲𝗮𝗽 or 𝗤𝘂𝗶𝗰𝗸𝗦𝗲𝗹𝗲𝗰𝘁 to get the best result.  
  
🧵 𝗜𝗳 𝗮𝘀𝗸𝗲𝗱 𝗳𝗼𝗿 𝗰𝗼𝗺𝗺𝗼𝗻 𝘀𝘁𝗿𝗶𝗻𝗴𝘀:  
➡️ Rely on 𝗠𝗮𝗽𝘀 or a 𝗧𝗿𝗶𝗲 for fast lookup.  
  
✨ 𝗘𝗹𝘀𝗲:  
➡️ 𝗠𝗮𝗽/𝗦𝗲𝘁 for O(1) time or 𝗦𝗼𝗿𝘁 for O(n log n) time.

**③ The three axes of a problem-solving guide, and the pattern-recognition drill:**

```mermaid
graph LR
    A["Problem Solving Guide"] --> B["Pattern Recognition"]
    A --> C["Time Complexity"]
    A --> D["Space Complexity"]

    B --> E["Identify Input Type"]
    B --> F["Match to Pattern"]
    B --> G["Apply Technique"]

    classDef info fill:#3B82F6,stroke:#3B82F6,color:#fff
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff

    class A info
    class B primary
    class C,D secondary
    class E,F,G success
```

**④ The Time Complexity axis expanded — target complexity → the tool that gets you there:**

```mermaid
graph LR
    C["Time Complexity"] --> H["O 1: Map/Set"]
    C --> I["O n: Linear Scan"]
    C --> J["O n log n: Sort"]
    C --> K["O log n: Binary Search"]

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff

    class C secondary
    class H,I,J,K warning
```

> Diagram ④ drills into the **Time Complexity** node of ③ — cyan in both, so the link is visible at a glance.

---

<a id="2-study-and-retention-strategy"></a>
## 2. Study & Retention Strategy 💤

### 1. Notebook + Spaced Repetition

Maintain a notebook (physical or digital) for every problem you solve. For each entry write:
- **Topic / concept** (e.g., Dynamic Programming)
- **Approach 1 / 2 / 3** — 2-3 lines summarising each approach, not full code
- **Time & Space complexity** for each approach

Next to each problem, draw a block with 7 slots and fill in the date each time you revisit it using the **1 → 3 → 7 → 15 → 30 → 60 → 120 day rule**:

| Slot | Revisit on |
|---|---|
| 1 | Day 1 (same day) |
| 2 | Day 3 |
| 3 | Day 7 |
| 4 | Day 15 |
| 5 | Day 30 |
| 6 | Day 60 |
| 7 | Day 120 |

> Questions are in the thousands; **concepts are finite**. Revisiting concepts on this schedule bakes them into long-term memory.

---

### 2. Topic-wise / Pattern-wise Solving

Never solve questions randomly. Use **NeetCode 250** — it is already sorted by topic. Pick one topic, do 15-20 questions back-to-back, and actively look for the common signature:

| Topic | Pattern Signature |
|---|---|
| Binary Search | Sorted array / sorted sequence given |
| Heap | "Top K / min K / max K elements" asked |
| Dynamic Programming | Repeated sub-problems → memoization/tabulation |
| Sliding Window | Contiguous subarray / substring with a constraint |
| Two Pointers | Sorted input or linked list traversal |
| Backtracking | All permutations / combinations / subsets |
| Graph / Tree | BFS for shortest path; DFS for traversal/cycle |

Once your brain internalises these signatures, it fires the right data structure automatically when reading a new problem.

---

### 3. Weekly Revision Day

Block one day per week (Saturday or Sunday) to flip through your entire notebook.
- Read the 2-3 line summary — if the full approach comes back to you, move on.
- If you blank out, mark it for re-solve.
- Once a question has been cleanly revisited 4-5 times, you can skip it in future sweeps.

---

### 4. Teach to Retain

For any problem you kept forgetting:
1. Explain it out loud to a friend, sibling, or study partner.
2. If no one is available — **record yourself explaining it** on your phone, upload privately to YouTube, and use that video as a future revision resource.

Teaching forces you to confront gaps in your own understanding and encodes the solution far more durably than re-reading.

---

<a id="3-quick-reference--pattern-signature-lookup"></a>
## 3. Quick Reference — Pattern Signature Lookup 💤

> 🗂️ This file is a **pattern-recognition cheat sheet and study-method note** — it contains no worked LeetCode/GFG problems of its own, so there is no "All Practice Problems" list here. The consolidated problem lists live in the per-topic files (`00_*.md` – `22_*.md`), each with its own Quick Reference table. What follows is the equivalent index for *this* file: the signal you spot in the prompt → the technique it points at → where to go practise it.

| Signal in the prompt | Technique | Home topic file |
|:---|:---|:---|
| Input array/sequence is **sorted** | Binary Search · Two Pointers | `06_Searching.md` · `04_Arrays.md` |
| Asked for **all permutations / subsets / combinations** | Backtracking | `18_Backtracking.md` |
| Given a **Tree** | DFS / BFS | `13_Tree.md` |
| Given a **Graph** | DFS / BFS | `16_Graph.md` |
| Given a **Linked List** | Two Pointers (fast/slow) | `10_Linked_List.md` |
| **Recursion is banned** | Explicit Stack | `11_Stack.md` |
| Must solve **in-place** | Swap values · pack values into one slot | `04_Arrays.md` |
| Asked for **maximum / minimum subarray** | Dynamic Programming (Kadane, then general DP) | `19_Dynamic_Programming.md` |
| Asked for **top / least K items** | Heap · QuickSelect | `14_Binary_Heap.md` · `05_Sorting.md` |
| Asked for **common strings / prefixes** | Maps · Trie | `20_Trie.md` · `07_Hashing.md` |
| **Contiguous** subarray/substring with a constraint | Sliding Window | `04_Arrays.md` · `09_String.md` |
| **Range queries with updates** | Segment Tree · Fenwick | `21_Segment_Tree.md` |
| **Connectivity / grouping** queries | Disjoint Set Union | `22_Disjoint_Set.md` |
| Nothing above fits | Map/Set for O(1) · Sort for O(n log n) | `07_Hashing.md` · `05_Sorting.md` |

---

<a id="4-section-coverage-tracker"></a>