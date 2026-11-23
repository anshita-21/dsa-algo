# 🔢 Matrix

> 🎯 **Problems related to multidimensional arrays (Matrices):** traversal patterns, in-place rotations, efficient search, matrix exponentiation, and 2D prefix sums.

---

> ### 🎯 Interview Relevance Guide — Theory Sections
>
> #### 🔥 Must Know (Don't Skip)
>
> | Section | Why |  
> |:---|:---|  
> | [**Spiral Traversal**](#spiral-traversal-of-matrix) | Very commonly asked in FAANG; tests boundary-condition reasoning |  
> | [**Rotate Matrix**](#rotate-the-matrix-clockwise-by-90-degrees) | Classic in-place transformation; LeetCode 48 |  
> | [**2D Prefix Sum**](#2d-prefix-sum) | Foundation for all range-sum problems |
>
> #### ⭐ Good to Know (Skim Once)
>
> | Section | Why |  
> |:---|:---|  
> | [**Transpose**](#transpose-of-a-matrix) | Building block for rotation problems |  
> | [**Snake / Boundary Traversal**](#print-matrix-in-snake-pattern) | Quick pattern problems — low interview weight |  
> | [**Matrix Exponentiation**](#binary-exponentiation-of-matrix) | Niche but impressive for Fibonacci / recurrence in O(log n) |  
> | [**Range Update Queries**](#range-update-queries-on-a-2d-array) | Useful for competitive programming; rare in FAANG |
>
> 💡 **~60% of the theory is interview-relevant.** Focus on spiral traversal, rotation, search, and 2D prefix sums. Skip matrix exponentiation unless targeting competitive programming or specialized roles. Your time is better spent on the **problem sections**.

---

## 1. 📑 Table of Contents 💤

#### 📚 Matrix Theory
- [Multidimensional Arrays in Java](#-multidimensional-arrays-in-java)

#### 🟡 Basic Problems
- [1. Print Matrix in Snake Pattern](#print-matrix-in-snake-pattern)
- [2. Print Boundary Elements of Matrix](#print-boundary-elements-of-matrix)
- [3. Transpose of a Matrix](#transpose-of-a-matrix)
- [4. Rotate the Matrix Anti Clockwise by 90 Degrees](#rotate-the-matrix-anti-clockwise-by-90-degrees)
- [5. Rotate the Matrix Clockwise by 90 Degrees](#rotate-the-matrix-clockwise-by-90-degrees)
- [6. Set Matrix Zeroes](#set-matrix-zeroes)
- [7. Spiral Traversal of Matrix](#spiral-traversal-of-matrix)
- [9. The Median of a Row Wise Sorted Matrix](#the-median-of-a-row-wise-sorted-matrix)

#### 🔴 Advanced Problems

---

<a id="-multidimensional-arrays-in-java"></a>
## 2. 📊 Multidimensional Arrays in Java ⚡

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[][] arr = { { 1, 2, 3, 8, 9 }, { 4, 5, 6 } };
        System.out.println(Arrays.deepToString(arr));

        for (int i = 0; i < arr.length; i++) {
            for (int j = 0; j < arr[i].length; j++) {
                System.out.println(arr[i][j] + " ");
            }
        }
    }
}
```

Since it is an array of arrays therefore it is mandatory that arrays are stored in contiguous locations. It means array for array[0], and array for array[1] may stored in two different locations.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int m = 2, n = 3;
        int[][] arr = new int[m][n];
        System.out.println(Arrays.deepToString(arr)); 
        // [[0, 0, 0], [0, 0, 0]]

        for (int i = 0; i < arr.length; i++) {
            for (int j = 0; j < arr[i].length; j++) {
                arr[i][j] = j;
            }
        }
        System.out.println(Arrays.deepToString(arr)); 
        // [[0, 1, 2], [0, 1, 2]]
    }
}
```

💡 **Example of Jagged Array (having different row sizes) of user-specified sizes**
```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int m = 3;
        int[][] arr = new int[m][]; // column size is dynamic

        for (int i = 0; i < arr.length; i++) {
            arr[i] = new int[i + 1];
            for (int j = 0; j < arr[i].length; j++) {
                arr[i][j] = i;
            }
        }
        System.out.println(Arrays.deepToString(arr)); 
        // [[0], [1, 1], [2, 2, 2]]
    }
}
```

📤 **Passing 2D array as an argument in Java**
```java
public class Test {
    public static void main(String[] args) {
        int[][] arr = { { 1, 2, 3, 8, 9 }, { 4, 5, 6 } };
        print(arr);
    }

    private static void print(int[][] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = 0; j < arr[i].length; j++) {
                System.out.print(arr[i][j] + " ");
            }
            System.out.println();
        }
    }
}
```

---

<a id="print-matrix-in-snake-pattern"></a>
## 3. Print Matrix in Snake Pattern 💤

🐍 **Problem Statement:** Given a 2D matrix, traverse the matrix in a snake-like pattern and return the elements in the order they are visited.

**🎯 Practice Problem:** [GFG — Snake Pattern of Matrix](https://www.geeksforgeeks.org/problems/snake-pattern-of-matrix/1)

**Example 1:**

**Input:**
```java
int[][] matrix = {
    {1, 2, 3, 4},
    {5, 6, 7, 8},
    {9, 10, 11, 12},
    {13, 14, 15, 16}
};
```

**Output:** `1 2 3 4 8 7 6 5 9 10 11 12 16 15 14 13`

<img src="img/matrix_snake_pattern.png" alt="Snake pattern matrix traversal — alternating left-right row directions" width="700">

**Algorithm:**
1. Traverse each row of the matrix
2. For even-indexed rows (0, 2, ...), print elements left to right
3. For odd-indexed rows (1, 3, ...), print elements right to left
4. This alternating direction creates the snake pattern

**Example 2:**

**Input:**
```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9},
    {10, 11, 12}
};
```

**Output:** `1 2 3 6 5 4 7 8 9 12 11 10`
```java
public class Test {
    public static void main(String[] args) {
        int[][] matrix = { 
                { 1, 2, 3, 4 }, 
                { 5, 6, 7, 8 }, 
                { 9, 10, 11, 12 }, 
                { 13, 14, 15, 16 } 
           };
        snakePattern(matrix); // 1 2 3 4 8 7 6 5 9 10 11 12 16 15 14 13 
    }

    private static void snakePattern(int[][] matrix) {
        for (int i = 0; i < matrix.length; i++) {
            if (i % 2 == 0) {
                for (int j = 0; j < matrix[i].length; j++) {
                    System.out.print(matrix[i][j] + " ");
                }
            } else {
                for (int j = matrix[i].length - 1; j >= 0; j--) {
                    System.out.print(matrix[i][j] + " ");
                }
            }
        }
    }
}
```

**⚡ Time Complexity:** O(r \* c) where r and c are the number of rows and columns.  
**💾 Auxiliary Space:** O(1)

---

<a id="print-boundary-elements-of-matrix"></a>
## 4. Print Boundary Elements of Matrix 💤

🔲 **Problem Statement:** Given a 2D matrix, print all the boundary elements of the matrix in a single traversal.

**🎯 Practice Problem:** [GFG — Boundary Elements of Matrix](https://www.geeksforgeeks.org/problems/boundary-elements-of-matrix1102/1)

**Example 1:**

**Input:**
```java
int[][] matrix = {
    {1, 2, 3, 4},
    {5, 6, 7, 8},
    {9, 10, 11, 12},
    {13, 14, 15, 16}
};
```

**Output:** `1 2 3 4 8 12 16 15 14 13 9 5`

<img src="img/matrix_boundary_traversal.png" alt="Matrix boundary traversal — 4-phase perimeter path with color-coded legend" width="700">

**Example 2:**

**Input:**
```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9},
    {10, 11, 12}
};
```

**Output:** `1 2 3 6 9 12 11 10 7 4`

**Example 3:**

**Input:** `{{1, 2, 3, 4}}`  
**Output:** `1 2 3 4`

**Example 4:**

**Input:**
```java
int[][] matrix = {
    {1, 2},
    {3, 4},
    {5, 6}
};
```

**Output:** `1 2 4 6 5 3`

**Algorithm:**
1. Print the top row from left to right
2. Print the right column (excluding corners already printed) from top to bottom
3. If more than one row, print the bottom row from right to left
4. If more than one column, print the left column (excluding corners) from bottom to top

```java
public class Test {
    public static void main(String[] args) {
        int[][] matrix = {
                {1, 2, 3, 4},
                {5, 6, 7, 8},
                {9, 10, 11, 12},
                {13, 14, 15, 16}
            };
        int[][] matrix1 = {{1, 2, 3, 4}};
        int[][] matrix2 = {
                {1},
                {2},
                {3},
                {4}
            };
        boundaryTraversal(matrix2);  
    }

    private static void boundaryTraversal(int[][] matrix) {
        int rows = matrix.length, cols = matrix[0].length;
        // print top row
        for (int j = 0; j < cols; j++) {
            System.out.print(matrix[0][j] + " ");
        }

        // print right column
        for (int i = 1; i < rows - 1; i++) {
            System.out.print(matrix[i][matrix[i].length - 1] + " ");
        }

        // print bottom row, if rows > 1
        if (rows > 1) {
            for (int j = matrix[rows - 1].length - 1; j >= 0; j--) {
                System.out.print(matrix[rows - 1][j] + " ");
            }
        }

        // print left column, if matrix has more than one column
        if (cols > 1) {
            for (int i = rows - 2; i > 0; i--) {
                System.out.print(matrix[i][0] + " ");
            }
        }
    }
}
```

**⚡ Time Complexity:** O(r \* c)  
**💾 Auxiliary Space:** O(1)

---

<a id="transpose-of-a-matrix"></a>
## 5. Transpose of a Matrix ⚡

🔄 **Problem Statement:** Given a 2D square matrix (number of rows = number of cols), transpose the matrix. The transpose of a matrix is obtained by swapping rows with columns, i.e., the element at position (i, j) in the original matrix will be at position (j, i) in the transposed matrix. The rows get converted into the column, and the column gets converted into the rows.

**🎯 Practice Problem:** [LeetCode 867 — Transpose Matrix](https://leetcode.com/problems/transpose-matrix/description/) | [GFG — Transpose of Matrix](https://www.geeksforgeeks.org/problems/transpose-of-matrix-0-1587115621/1)

```mermaid
graph LR
    A[Original Matrix] --> B[Transpose Operation]
    B --> C[Transposed Matrix]
    
    A --> A1["1 2 3<br/>4 5 6<br/>7 8 9"]
    C --> C1["1 4 7<br/>2 5 8<br/>3 6 9"]
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class A primary
    class B secondary
    class C success
```

**Example 1:**

**Input:**
```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
```

**Output:**
```java
int[][] transposed = {
    {1, 4, 7},
    {2, 5, 8},
    {3, 6, 9}
};
```

**Example 2:**

**Input:** `Matrix = [[1,2,3],[4,5,6]]`  
**Output:** `Transposed = [[1,4],[2,5],[3,6]]`
```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[][] matrix1 = {
            {1, 2, 3},
            {4, 5, 6}
        };
        
        int[][] matrix2 = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };
        
        System.out.println(Arrays.deepToString(transpose(matrix1))); 
        // Output: [[1, 4], [2, 5], [3, 6]]
        System.out.println(Arrays.deepToString(transpose(matrix2))); 
        // Output: [[1, 4, 7], [2, 5, 8], [3, 6, 9]]
    }

    public static int[][] transpose(int[][] matrix) {
        int rows = matrix.length;
        int cols = matrix[0].length;
        int[][] transposedMatrix = new int[cols][rows];

        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                transposedMatrix[j][i] = matrix[i][j];
            }
        }

        return transposedMatrix;
    }
}
```

**⚡ Time Complexity:** O(r \* c)  
**💾 Auxiliary Space:** O(r \* c) for non-square; O(1) for in-place square

If it is a square matrix then we only need swapping. In transpose diagonal elements remain the same, and the lower half (below the diagonal) is swapped with the upper half.
```java
private static void transpose(int[][] matrix) {
    int rows = matrix.length, cols = matrix[0].length;
    for (int i = 0; i < rows; i++) {
        for (int j = i + 1; j < cols; j++) {
            // swap
            int temp = matrix[i][j];
            matrix[i][j] = matrix[j][i];
            matrix[j][i] = temp;
        }
    }
}
```

---

<a id="rotate-the-matrix-anti-clockwise-by-90-degrees"></a>
## 6. Rotate the Matrix Anti Clockwise by 90 Degrees 🔥

↪️ **Problem Statement:** Given a square matrix, rotate the matrix 90 degrees anticlockwise. The rotation should be done in place without using any extra space for another matrix.

**🎯 Practice Problem:** [GFG — Rotate by 90 degree](https://www.geeksforgeeks.org/problems/rotate-by-90-degree-1587115621/1)

**Input:**
```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
```

**Output:**
```java
int[][] rotated = {
    {3, 6, 9},
    {2, 5, 8},
    {1, 4, 7}
};
```

  1. **Transpose the Matrix** : Swap the elements across the main diagonal.
  2. **Reverse Rows** : Reverse the order of elements in each row.

```mermaid
flowchart LR
    A[Original Matrix] --> B[Step 1: Transpose]
    B --> C[Step 2: Reverse Rows]
    C --> D[Rotated 90° Anti-Clockwise]
    
    A --> A1["1 2 3<br/>4 5 6<br/>7 8 9"]
    B --> B1["1 4 7<br/>2 5 8<br/>3 6 9"]
    C --> C1["3 6 9<br/>2 5 8<br/>1 4 7"]
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class A primary
    class B secondary
    class C warning
    class D success
```

The transpose converts rows into columns. So the first row becomes the first column, and the second row becomes the second column. Example:-

Original matrix
    
    
    1 2 3
    4 5 6
    7 8 9

After transpose
    
    
    1 4 7
    2 5 8
    3 6 9

Now, reversing the row positions can give us the desired result. Matrix after reversing the rows:-
    
    
    3 6 9
    2 5 8
    1 4 7
```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[][] matrix = { { 1, 2, 3 }, { 4, 5, 6 }, { 7, 8, 9 } };
        rotate90DAntiClockwise(matrix);
        System.out.println(Arrays.deepToString(matrix));
    }

    private static void rotate90DAntiClockwise(int[][] matrix) {
        int n = matrix.length;
        transpose(matrix, n);
        reverseRows(matrix, n);
    }

    private static void transpose(int[][] matrix, int n) {
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                int temp = matrix[i][j];
                matrix[i][j] = matrix[j][i];
                matrix[j][i] = temp;
            }
        }
    }

    private static void reverseRows(int[][] matrix, int n) {
        for (int i = 0, j = n - 1; i < j; i++, j--) {
            int[] temp = matrix[i];
            matrix[i] = matrix[j];
            matrix[j] = temp;
        }
    }
}
```

---

<a id="rotate-the-matrix-clockwise-by-90-degrees"></a>
## 7. Rotate the Matrix Clockwise by 90 Degrees 🔥🔥

↩️ **Problem Statement:** You are given an n x n 2D matrix representing an image, rotate the image by 90 degrees (clockwise). You have to rotate the image in place, which means you have to modify the input 2D matrix directly. DO NOT allocate another 2D matrix and do the rotation.

**🎯 Practice Problem:** [LeetCode 48 — Rotate Image](https://leetcode.com/problems/rotate-image/) | [GFG — Rotate by 90 degree](https://www.geeksforgeeks.org/problems/rotate-by-90-degree-1587115621/1)

![Rotate Matrix](img/Rotate-the-Matrix-Clockwise-by-90-Degrees.webp)

<img src="img/matrix_rotate_90_mapping.png" alt="90-degree clockwise rotation — Original → Transpose → Reverse Rows panels" width="700">

  1. **Transpose the Matrix** : Swap the elements across the main diagonal.
  2. **Reverse Columns** : Reverse the order of elements in each column.

```mermaid
flowchart LR
    A[Original Matrix] --> B[Step 1: Transpose]
    B --> C[Step 2: Reverse Columns]
    C --> D[Rotated 90° Clockwise]
    
    A --> A1["1 2 3<br/>4 5 6<br/>7 8 9"]
    B --> B1["1 4 7<br/>2 5 8<br/>3 6 9"]
    C --> C1["7 4 1<br/>8 5 2<br/>9 6 3"]
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    class A primary
    class B secondary
    class C warning
    class D success
```

Original matrix
    
    
    1 2 3
    4 5 6
    7 8 9

After transpose
    
    
    1 4 7
    2 5 8
    3 6 9

Now, reversing the column positions can give us the desired result. Matrix after reversing the columns:-
    
    
    7 4 1
    8 5 2
    9 6 3
```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[][] matrix = { { 1, 2, 3 }, { 4, 5, 6 }, { 7, 8, 9 } };
        rotate90DClockwise(matrix);
        System.out.println(Arrays.deepToString(matrix));
    }

    private static void rotate90DClockwise(int[][] matrix) {
        int n = matrix.length;
        transpose(matrix, n);
        reverseColumns(matrix, n);
    }

    private static void transpose(int[][] matrix, int n) {
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                int temp = matrix[i][j];
                matrix[i][j] = matrix[j][i];
                matrix[j][i] = temp;
            }
        }
    }

    private static void reverseColumns(int[][] matrix, int n) {
        for (int i = 0; i < n; i++) {
            for (int j = 0, k = n - 1; j < k; j++, k--) {
                int temp = matrix[i][j];
                matrix[i][j] = matrix[i][k];
                matrix[i][k] = temp;
            }
        }
    }
}
```

---

<a id="set-matrix-zeroes"></a>
## 8. Set Matrix Zeroes 🔥🔥

🔲 **Problem Statement:** Given an `m × n` integer matrix, if an element is `0`, set its **entire row and column to 0's**. The transformation must be done **in-place**.

**🎯 Practice Problem:** [LeetCode 73 — Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/)

**Example 1:**

**Input:**
```java
int[][] matrix = {
    {1, 1, 1},
    {1, 0, 1},
    {1, 1, 1}
};
```

**Output:**
```java
int[][] result = {
    {1, 0, 1},
    {0, 0, 0},
    {1, 0, 1}
};
```

**Example 2:**

**Input:**
```java
int[][] matrix = {
    {0, 1, 2, 0},
    {3, 4, 5, 2},
    {1, 3, 1, 5}
};
```

**Output:**
```java
int[][] result = {
    {0, 0, 0, 0},
    {0, 4, 5, 0},
    {0, 3, 1, 0}
};
```

💡 **Naive** — copy matrix, scan zeroes, apply to copy: **O(m × n) space**.

💡 **Better** — two boolean arrays `zeroRows[m]` and `zeroCols[n]`: **O(m + n) space**.

**Optimal — O(1) space:** Use the **first row and first column as zero-flag storage**. Handle them separately since they double as markers.

**Algorithm:**
1. Record whether the first row itself contains a zero → `firstRowHasZero`
2. Record whether the first column itself contains a zero → `firstColHasZero`
3. Scan the inner matrix (row ≥ 1, col ≥ 1): if `matrix[i][j] == 0`, mark `matrix[i][0] = 0` and `matrix[0][j] = 0`
4. Apply zeroes for the inner matrix using the markers in row 0 and col 0
5. If `firstRowHasZero` → zero out the entire first row
6. If `firstColHasZero` → zero out the entire first column

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[][] matrix = {
            {1, 1, 1},
            {1, 0, 1},
            {1, 1, 1}
        };
        setZeroes(matrix);
        System.out.println(Arrays.deepToString(matrix));
        // [[1, 0, 1], [0, 0, 0], [1, 0, 1]]
    }

    private static void setZeroes(int[][] matrix) {
        int rows = matrix.length, cols = matrix[0].length;
        boolean firstRowHasZero = false, firstColHasZero = false;

        for (int j = 0; j < cols; j++) {
            if (matrix[0][j] == 0) { firstRowHasZero = true; break; }
        }
        for (int i = 0; i < rows; i++) {
            if (matrix[i][0] == 0) { firstColHasZero = true; break; }
        }

        // Use row 0 and col 0 as markers for the inner matrix
        for (int i = 1; i < rows; i++) {
            for (int j = 1; j < cols; j++) {
                if (matrix[i][j] == 0) {
                    matrix[i][0] = 0;
                    matrix[0][j] = 0;
                }
            }
        }

        // Apply zeroes to inner matrix from markers
        for (int i = 1; i < rows; i++) {
            for (int j = 1; j < cols; j++) {
                if (matrix[i][0] == 0 || matrix[0][j] == 0) {
                    matrix[i][j] = 0;
                }
            }
        }

        if (firstRowHasZero) {
            for (int j = 0; j < cols; j++) matrix[0][j] = 0;
        }
        if (firstColHasZero) {
            for (int i = 0; i < rows; i++) matrix[i][0] = 0;
        }
    }
}
```

**⚡ Time Complexity:** O(m × n)  
**💾 Auxiliary Space:** O(1)

<details>
<summary><b>💡 Insight: Why handle first row/column LAST?</b></summary>

Steps 5–6 must run **after** step 4 — not before. The first row and first column are the zero-flag arrays. If you zero them out in step 5/6 first, you destroy all the markers before they are applied to the inner cells, silently corrupting the output.

A very common bug: zero out `firstRow` immediately after detecting it, then proceed to scan the inner matrix — the inner scan reads `matrix[0][j]` for markers, but those flags are already gone.

---

</details>
<br/>

---

<a id="spiral-traversal-of-matrix"></a>
## 9. Spiral Traversal of Matrix 🔥🔥

🌀 **Problem Statement:** Given a 2D matrix, print the elements in a spiral order starting from the top-left corner of the matrix and moving inwards.

**🎯 Practice Problem:** [LeetCode 54 — Spiral Matrix](https://leetcode.com/problems/spiral-matrix/description/) | [GFG — Spirally traversing a matrix](https://www.geeksforgeeks.org/problems/spirally-traversing-a-matrix-1587115621/1)

![Spiral Matrix](img/Spiral-Matrix.webp)

**Input:**
```java
int[][] matrix = {
    {1, 2, 3, 4},
    {5, 6, 7, 8},
    {9, 10, 11, 12},
    {13, 14, 15, 16}
};
```

**Output:** `1 2 3 4 8 12 16 15 14 13 9 5 6 7 11 10`

<img src="img/matrix_spiral_numbered_path.png" alt="Spiral traversal — step-numbered circles with directional arrows" width="700">

Steps:-

  1. Initialize Boundaries:

  * **Top Boundary** (`top`): Starts at the first row, 0.
  * **Bottom Boundary** (`bottom`): Starts at the last row, n-1.
  * **Left Boundary** (`left`): Starts at the first column, 0.
  * **Right Boundary** (`right`): Starts at the last column, m-1.

**① Setup, the loop guard, and the two *unconditional* passes (top row → right column):**

```mermaid
flowchart TD
    A[Start Spiral Traversal] --> B[Initialize Boundaries:<br/>top, bottom, left, right]
    B --> C{top <= bottom AND<br/>left <= right?}
    C -->|No| Z[End: All elements traversed]
    C -->|Yes| D[Traverse Top Row: left to right]
    D --> E[top++]
    E --> F[Traverse Right Column: top to bottom]
    F --> G[right--]

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    class A primary
    class Z success
    class C warning
    class D neutral
    class F secondary
    class E,G neutral
```

**② The two *guarded* passes (bottom row → left column) — each re-checks its boundary first:**

```mermaid
flowchart TD
    G[right--] --> H{top <= bottom?}
    H -->|Yes| I[Traverse Bottom Row: right to left]
    H -->|No| C{top <= bottom AND<br/>left <= right?}
    I --> J[bottom--]
    J --> K{left <= right?}
    K -->|Yes| L[Traverse Left Column: bottom to top]
    K -->|No| C
    L --> M[left++]
    M --> C

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    class C,H,K warning
    class I,L secondary
    class G,J,M neutral
```

> `G` and `C` are the shared nodes — ② picks up right after the right column is consumed and loops back to the same guard `C`. The extra `H` and `K` re-checks in ② are the classic bug source: on a single remaining row or column, the bottom/left passes would otherwise re-traverse cells already visited by ①.

![Spiral Traversal of Matrix top bottom left right boundaries](img/Spiral-Traversal-of-Matrix-top-bottom-left-right-boundaries.webp)

  2. Traverse in Spiral Order:

  * **Left to Right** : Traverse the elements in the top boundary row from left to right. Move the top boundary down by incrementing it.
  * **Top to Bottom** : Traverse the elements in the right boundary column from top to bottom. Move the right boundary left by decrementing it.
  * **Right to Left** : Traverse the elements in the bottom boundary row from right to left. Move the bottom boundary up by decrementing it.
  * **Bottom to Top** : Traverse the elements in the left boundary column from bottom to top. Move the left boundary right by incrementing it.
  * Repeat these steps until all boundaries overlap.

```java
public class Test {
    public static void main(String[] args) {
        int[][] matrix = {
                {1, 2, 3, 4},
                {5, 6, 7, 8},
                {9, 10, 11, 12},
                {13, 14, 15, 16}
            };
        printSpiral(matrix);
    }

    private static void printSpiral(int[][] matrix) {
        int top = 0, left = 0, bottom = matrix.length - 1;
        int right = matrix[0].length - 1;

        while (top <= bottom && left <= right) {
            // top row
            for (int i = left; i <= right; i++) {
                System.out.print(matrix[top][i] + " ");
            }
            top++;

            // right column
            for (int i = top; i <= bottom; i++) {
                System.out.print(matrix[i][right] + " ");
            }
            right--;

            // bottom row (reverse order)
            if (top <= bottom) {
                for (int i = right; i >= left; i--) {
                    System.out.print(matrix[bottom][i] + " ");
                }
                bottom--;
            }

            // left column (reverse order)
            if (left <= right) {
                for (int i = bottom; i >= top; i--) {
                    System.out.print(matrix[i][left] + " ");
                }
                left++;
            }
        }
    }
}
```

**⚡ Time Complexity:** O(r \* c) where r is the number of rows, and c is the number of columns.  
**💾 Auxiliary Space:** O(1)

<details>
<summary><b>💡 Insight: Why are the inner `if (top <= bottom)` and `if (left <= right)` guards needed?</b></summary>

After traversing the top row (`top++`) and right column (`right--`), the remaining matrix may already be exhausted — for example, a single-row input like `[[1, 2, 3, 4]]`. Without the guards:
- The loop continues and tries to traverse the "bottom row" in reverse — but since `top > bottom`, there is no bottom row, and it would print already-visited elements.

The guards ensure correctness for non-square and degenerate inputs (1×N, M×1, and odd-sized matrices where the center row/column is traversed alone).

**Rule of thumb:** After each directional pass, re-check whether the remaining boundaries are still valid before starting the next direction.

---

</details>
<br/>

---

<a id="the-median-of-a-row-wise-sorted-matrix"></a>
## 11. The median of a Row Wise Sorted Matrix 🔥

📊 **Problem Statement:** Given a row-wise sorted m \* n matrix (odd-sized), find the median of the matrix. The median is the middle element in a sorted, 1D representation of the matrix.

**🎯 Practice Problem:** [Naukri — Median of a Row Wise Sorted Matrix](https://www.naukri.com/code360/problems/median-of-a-row-wise-sorted-matrix_1115473)

**Assumptions:**
- Matrix is of odd size.
- It has all distinct elements.

**Example 1:**

**Input:**
```java
int[][] matrix = {
    {1, 6, 10},
    {2, 5, 7},
    {3, 4, 9}
};
```

**Output:** `6` (The sorted 1D representation of the matrix is [1, 2, 4, 5, 6, 7, 8, 9, 10]. The median is the middle element 6)

💡 Naive solution:-

  * Put all elements in an array. It will take O(m \* n).
  * Sort the array. It will take O(m \* n log m \* n).
  * Return the middle element from the sorted array.
  * The overall time complexity will be O(m \* n log m \* n).

⚡ We can achieve an efficient solution using **binary search**. The time complexity will be O( m * log(maximumElement – minimumElement) * log n).

We will first find the maximum and minimum elements in the matrix. Some facts:-

  * The maximum element will be always present in the last column.
  * The minimum element will be always present in the first column.

Then we will use the binary search to find the mid element and then find the position of this mid element.

**Algorithm:**
1. Find the overall minimum (from first columns) and maximum (from last columns) of the matrix
2. Compute the median position as `(r * c + 1) / 2`
3. Binary search on the value range `[min, max]`: for each `mid`, count how many elements are <= `mid` using binary search on each row
4. If the count is less than the median position, search the right half; otherwise, search the left half
5. When `min == max`, the median is found

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[][] matrix = { { 1, 6, 10 }, { 2, 5, 7 }, { 3, 4, 9 } };
        System.out.println(median(matrix));
    }

    private static int median(int[][] matrix) {
        int r = matrix.length, c = matrix[0].length;
        int min = matrix[0][0], max = matrix[0][c - 1];
        for (int i = 1; i < r; i++) {
            min = Math.min(min, matrix[i][0]);
            max = Math.max(max, matrix[i][c - 1]);
        }
        int medPos = (r * c + 1) / 2;
        while (min < max) {
            int mid = (min + max) / 2, midPos = 0;
            for (int i = 0; i < r; i++) {
                int pos = Arrays.binarySearch(matrix[i], mid) + 1;
                midPos += Math.abs(pos);
            }
            if (midPos < medPos) {
                min = mid + 1;
            } else {
                max = mid;
            }
        }
        return min;
    }
}
```

**⚡ Time Complexity:** O(r \* log(max - min) \* log c)  
**💾 Auxiliary Space:** O(1)

**Note:** If the total number of elements is even, the median is the average of the two middle elements.

**Example:**

**Input:**
```java
int[][] matrix = {
    {1, 2, 3, 4},
    {5, 6, 7, 8},
    {9, 10, 11, 12},
    {13, 14, 15, 16}
};
```

**Output:** `8.5` (The sorted 1D representation of the matrix is [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]. The median is the average of the middle elements 8 and 9, i.e., (8 + 9) / 2 = 8.5)

---

<a id="binary-exponentiation-of-matrix"></a>
## 12. Binary Exponentiation of Matrix 💤

⚡ **Problem Statement:** Given an n x n matrix and an integer exponent k, compute the matrix raised to the power of k using binary exponentiation. Binary exponentiation is a method that reduces the time complexity of exponentiation to O(log k), making it efficient for large values of k.

**🎯 Practice Problem:** [GFG — Matrix Exponentiation](https://www.geeksforgeeks.org/problems/matrix-exponentiation/1)

**① Setup and the termination check:**

```mermaid
flowchart TD
    A[Start: Matrix M, Exponent k] --> B[Initialize Result = Identity Matrix]
    B --> C{k > 0?}
    C -->|No| Z[Return Result]
    C -->|Yes| D{k is odd?}

    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    class A primary
    class Z success
    class C,D warning
    class B neutral
```

**② Loop body — accumulate only on a set bit, then square and halve:**

```mermaid
flowchart TD
    D{k is odd?} -->|Yes| E[Result = Result × M]
    D -->|No| F[Skip multiplication]
    E --> G[M = M × M]
    F --> G
    G --> H[k = k / 2]
    H --> C{k > 0?}

    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    classDef neutral fill:#3B82F6,stroke:#3B82F6,color:#fff
    class C,D warning
    class E warning
    class G secondary
    class F,H neutral
```

> `C` (the `k > 0` guard) and `D` (the odd/even test) are shared between the two diagrams — together they form one loop that runs `⌊log₂ k⌋ + 1` times, which is the whole source of the O(log k) bound.

**Example 1:**

**Input:**
```java
int[][] matrix = {
    {1, 1},
    {1, 0}
};
int exponent = 5;
```

**Output:**
```java
int[][] result = {
    {8, 5},
    {5, 3}
};
```

**Example 2:**

**Input:**
```java
int[][] matrix = {
    {2, 0},
    {1, 3}
};
int exponent = 3;
```

**Output:**
```java
int[][] result = {
    {8, 0},
    {3, 27}
};
```

The solution is based on the Binary Exponentiation of a number. See here:- [Binary Exponentiation of a number](01_Basic_Mathematics.md#14-iterative-power-binary-exponentiation)
```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[][] matrix = { { 1, 1 }, { 1, 0 } };
        int exponent = 5;
        // int[][] matrix = { {2, 0}, {1, 3} }; int exponent = 3;
        int[][] result = matrixPower(matrix, exponent);
        System.out.println(Arrays.deepToString(result));
    }

    private static int[][] matrixPower(int[][] matrix, int exp) {
        int n = matrix.length;
        int[][] result = new int[n][n];

        // Initialize matrix as identity matrix
        for (int i = 0; i < n; i++) {
            result[i][i] = 1;
        }

        while (exp > 0) {
            if ((exp & 1) == 1) {
                result = multiplyMatrices(result, matrix);
            }
            matrix = multiplyMatrices(matrix, matrix);
            exp >>= 1;
        }

        return result;
    }

    private static int[][] multiplyMatrices(int[][] a, int[][] b) {
        int n = a.length;
        int[][] result = new int[n][n];

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                for (int k = 0; k < n; k++) {
                    result[i][j] += a[i][k] * b[k][j];
                }
            }
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(n³ \* log exp)  
**💾 Auxiliary Space:** O(n²)

---

<a id="fibonacci-number-using-matrix-exponentiation"></a>
## 13. Fibonacci Number Using Matrix Exponentiation ⚡

🔢 Using matrix exponentiation to find the n-th Fibonacci number is a highly efficient method that reduces the time complexity to O(log n). It is based on the previous Binary Exponentiation of the Matrix problem.

**🎯 Practice Problem:** [LeetCode 509 — Fibonacci Number](https://leetcode.com/problems/fibonacci-number/description/) | [GFG — Matrix Exponentiation](https://www.geeksforgeeks.org/problems/matrix-exponentiation/1)

The relation between Fibonacci numbers can be expressed using a matrix equation:
    
    
    ⎡ F(n)   ⎤   =   ⎡ 1  1 ⎤ ^ n   ×   ⎡ F(1) ⎤
    ⎣ F(n-1) ⎦       ⎣ 1  0 ⎦           ⎣ F(0) ⎦
            

Here, **F(n)** is the _n_ -th Fibonacci number, and the goal is to compute the matrix **A n**, where:
    
    
    A = ⎡ 1  1 ⎤
        ⎣ 1  0 ⎦
            

The matrix multiplication approach allows us to compute the _n_ -th Fibonacci number in **O(log n)** time using **exponentiation by squaring**.
```java
public class Test {
    public static void main(String[] args) {
        int n = 10;
        System.out.println(fib(n)); // 55
    }

    private static long fib(int n) {
        if (n == 0)
            return 0;
        if (n == 1 || n == 2)
            return 1;

        long[][] result = { { 1, 0 }, { 0, 1 } }; // identity matrix
        long[][] base = { { 1, 1 }, { 1, 0 } };

        n = n - 1;
        while (n > 0) {
            if ((n & 1) == 1) {
                result = multiplyMatrices(result, base);
            }
            base = multiplyMatrices(base, base);
            n >>= 1;
        }

        return result[0][0];
    }

    private static long[][] multiplyMatrices(long[][] a, long[][] b) {
        int n = a.length;
        long[][] result = new long[n][n];

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                for (int k = 0; k < n; k++) {
                    result[i][j] += a[i][k] * b[k][j];
                }
            }
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(log n)  
**💾 Auxiliary Space:** O(1)

---

<a id="tribonacci-number-using-matrix-exponentiation"></a>
## 14. Tribonacci Number Using Matrix Exponentiation 💤

🔢 The Tribonacci sequence is similar to the Fibonacci sequence, but instead of starting with two predetermined terms and each term being the sum of the two preceding ones, the Tribonacci sequence starts with three predetermined terms and each term is the sum of the three preceding ones.

**🎯 Practice Problem:** [LeetCode 1137 — N-th Tribonacci Number](https://leetcode.com/problems/n-th-tribonacci-number/description/) ⚡ | [GFG — Tribonacci Numbers](https://www.geeksforgeeks.org/problems/tribonacci-series/1)

Given an integer n, return the n-th Tribonacci number. The Tribonacci sequence Tn is defined as follows:-

  * T0 = 0, T1 = 1, T2 = 1
  * Tn = Tn-1 + Tn-2 + Tn-3 for n >= 3

Input: n = 4  
Output: 4  
Explanation: T0 = 0, T1 = 1, T2 = 1, T3 = 2, T4 = 4

Input: n = 10  
Output: 149  
Explanation: The first 11 terms of the Tribonacci sequence are: 0, 1, 1, 2, 4, 7, 13, 24, 44, 81, 149

We can apply binary exponentiation to the Tribonacci sequence as well\! The concept is similar to the Fibonacci matrix exponentiation but with a 3×3 matrix due to the nature of Tribonacci numbers.

The Tribonacci sequence can be represented using the following matrix:-![Tribonacci Number Using Matrix Exponentiation](img/Tribonacci-Number-Using-Matrix-Exponentiation.webp)

To find the n-th Tribonacci number, we need to raise this transformation matrix to the power of (𝑛 – 2) and multiply it by the initial vector.

At the end:-
    
    
    [a b c] [T2]
    [d e f] [T1]
    [g h i] [T0]

The result will be **a*T2 + b*T1 + c*T0**.
```java
public class Test {
    public static void main(String[] args) {
        int n = 10;
        System.out.println(fib(n)); // 149
    }

    private static long fib(int n) {
        if (n == 0)
            return 0;
        if (n == 1 || n == 2)
            return 1;

        // identity matrix
        long[][] result = { { 1, 0, 0 }, { 0, 1, 0 }, { 0, 0, 1 } };
        long[][] base = { { 1, 1, 1 }, { 1, 0, 0 }, { 0, 1, 0 } };

        n = n - 2;
        while (n > 0) {
            if ((n & 1) == 1) {
                result = multiplyMatrices(result, base);
            }
            base = multiplyMatrices(base, base);
            n >>= 1;
        }

        // The first element of the resulting matrix gives the nth Tribonacci number
        return result[0][0] * 1 + result[0][1] * 1 + result[0][2] * 0;
    }

    private static long[][] multiplyMatrices(long[][] a, long[][] b) {
        int n = a.length;
        long[][] result = new long[n][n];

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                for (int k = 0; k < n; k++) {
                    result[i][j] += a[i][k] * b[k][j];
                }
            }
        }
        return result;
    }
}
```

**⚡ Time Complexity:** O(log n)  
**💾 Auxiliary Space:** O(1)

💡 **How to construct the base pattern?**  
For any recurrence relation of the form:-  
Tn = a*Tn-1 \+ b*Tn-2 \+ c*Tn-3

The base matrix will be:-
    
    
    [ a b c ]
    [ 1 0 0 ]
    [ 0 1 0 ]

Example-1:- Tn = 3*Tn-1 \+ 2*Tn-2 \+ Tn-3  
The base matrix will be:-
    
    
    [ 3 2 1 ]
    [ 1 0 0 ]
    [ 0 1 0 ]

And it should return:- result[0][0] * 3 + result[0][1] * 2 + result[0][2];

Example-2:- Tn = 2*Tn-1 \+ 1*Tn-2 – 2*Tn-3  
The base matrix will be:-
    
    
    [ 2 1 -2 ]
    [ 1 0 0 ]
    [ 0 1 0 ]

And it should return:- result\[0\]\[0\] * 2 + result\[0\]\[1\] – 2 * result\[0\]\[2\];![Tribonacci Number Using Matrix Exponentiation Base Example](img/Tribonacci-Number-Using-Matrix-Exponentiation-Base-Example-1024x566.webp)

---

<a id="two-recurrence-problems-using-matrix-exponentiation"></a>
## 15. Two Recurrence Problems Using Matrix Exponentiation 💤

🔗 What if we have recurrence where terms are in 2 recurrence relation? One recursive formula is dependent on another. Example:-

Fn = 2*Fn-1 – 3*Fn-2 \+ Gn  
Gn = 5*Gn-1 \+ 4*Gn-2

In these cases, the matrix will have 4 terms (2 for Fn and 2 for Gn). See more:- https://www.youtube.com/watch?v=h41l3pJu6a8

---

<a id="2d-prefix-sum"></a>
### 2D Prefix Sum

📈 The prefix sum for a 2D matrix is an auxiliary matrix where each element at index (i, j) is the sum of all elements in the matrix from (0, 0) to (i, j).

**🎯 Practice Problem:** [LeetCode 304 — Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable/description/) | [GFG — 2D Prefix Sum](https://www.geeksforgeeks.org/problems/submatrix-sum/1)

```mermaid
graph LR
    A[2D Prefix Sum] --> B[Formula]
    B --> C["prefix[i][j] = matrix[i][j]<br/>+ prefix[i-1][j]<br/>+ prefix[i][j-1]<br/>- prefix[i-1][j-1]"]
    
    A --> D[Use Cases]
    D --> E[Range Sum Queries]
    D --> F[Range Update Queries]
    
    classDef primary fill:#7C3AED,stroke:#7C3AED,color:#fff
    classDef secondary fill:#0891B2,stroke:#0891B2,color:#fff
    classDef success fill:#059669,stroke:#059669,color:#fff
    classDef warning fill:#D97706,stroke:#D97706,color:#fff
    class A primary
    class B secondary
    class C success
    class D secondary
    class E warning
    class F warning
```

Formula:-
    
    
    prefix[i][j] = matrix[i][j]
                  + prefix[i-1][j] (if i > 0)
                  + prefix[i][j-1] (if j > 0)
                  - prefix[i-1][j-1] (if i > 0 and j > 0)

Here, prefix\[i-1\]\[j-1\] is subtracted because it is added twice in the prefix sums above and to the left.![Prefix 2D Sum](img/Prefix-2D-Sum-1024x422.webp)

<img src="img/matrix_2d_prefix_sum.png" alt="2D prefix sum — building prefix[1][1]=12 and querying (1,1)–(2,2)=28 by inclusion-exclusion" width="700"/>

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[][] matrix = { { 1, 2, 3 }, { 4, 5, 6 }, { 7, 8, 9 } };
        int[][] prefixSum = compute2DPrefixSum(matrix);
        System.out.println(Arrays.deepToString(prefixSum));
        // [[1, 3, 6], [5, 12, 21], [12, 27, 45]]
    }

    private static int[][] compute2DPrefixSum(int[][] matrix) {
        int rows = matrix.length, cols = matrix[0].length;
        int[][] prefixSum = new int[rows][cols];
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                prefixSum[i][j] = matrix[i][j] 
                        + (i > 0 ? prefixSum[i - 1][j] : 0) 
                        + (j > 0 ? prefixSum[i][j - 1] : 0)
                        - (i > 0 && j > 0 ? prefixSum[i - 1][j - 1] : 0);
            }
        }
        return prefixSum;
    }
}
```

**⚡ Time Complexity:** O(r \* c)  
**💾 Auxiliary Space:** O(r \* c)

---

<a id="range-sum-queries-in-2d-matrices"></a>
### Range Sum Queries in 2D Matrices

🔍 To efficiently handle range sum queries in a 2D matrix, you can use the 2D prefix sum technique. This approach enables quick calculation of the sum of elements within any submatrix.

**🎯 Practice Problem:** [LeetCode 304 — Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable/description/)

To find the sum of elements in a submatrix from (r1, c1) to (r2, c2) using a 2D prefix sum matrix, you can use the following formula:-
    
    
    Sum = prefix[r2][c2]
          - prefix[r1-1][c2] (if r1 > 0)
          - prefix[r2][c1-1] (if c1 > 0)
          + prefix[r1-1][c1-1] (if r1 > 0 and c1 > 0)

![2D range Summation](img/2D-range-Summation.webp)
```java
public class Test {
    public static void main(String[] args) {
        int[][] matrix = { { 1, 2, 3 }, { 4, 5, 6 }, { 7, 8, 9 } };
        int[][] prefixSum = compute2DPrefixSum(matrix);
        System.out.println("Sum of submatrix (1, 1) to (2, 2): " 
               + rangeSumQuery(prefixSum, 1, 1, 2, 2)); // Output: 28
    }

    // Add compute2DPrefixSum() method

    private static int rangeSumQuery(int[][] prefixSum, int i1, int j1, int i2, int j2) {
        return prefixSum[i2][j2] 
                - (i1 > 0 ? prefixSum[i1 - 1][j2] : 0) 
                - (j1 > 0 ? prefixSum[i2][j1 - 1] : 0)
                + (i1 > 0 && j1 > 0 ? prefixSum[i1 - 1][j1 - 1] : 0);
    }
}
```

**⚡ Time Complexity:** O(1) per query  
**💾 Auxiliary Space:** O(1) beyond the prefix sum matrix

---

<a id="range-update-queries-on-a-2d-array"></a>
### Range Update Queries on a 2D Array

🔄 **Problem Statement:** Given a 2D array of integers, perform multiple update queries. Each query specifies a submatrix and an increment value. For each query, increase every element in the specified submatrix by the given value. After performing all queries, print the resultant 2D array.

**🎯 Practice Problem:** [GFG — Range Update on 2D array](https://www.geeksforgeeks.org/problems/range-update-on-2d-array/1)

**Input:** A 2D array of integers.

Multiple queries, each having five integers r1, c1, r2, c2, x:
- r1, c1: Starting row and column of the submatrix
- r2, c2: Ending row and column of the submatrix
- x: The value by which elements within the submatrix are to be incremented

**Example:**

**Input:**
```java
[
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
]
```

**Queries:**  
`(0, 0, 1, 1, 1)`  
`(1, 1, 2, 2, 2)`

**Output:**
```java
[
  [2, 3, 3],
  [5, 8, 6],
  [7, 10, 11]
]
```

Approach:-

  * Initialize Difference Matrix: Create a difference matrix diff with extra rows and columns to handle boundary cases.
  * Process Each Query:
    * Update the corners of the submatrix specified by the query.
    * Increment the top-left corner by x.
    * Decrement the cells below and to the right of the bottom-right corner.
    * Adjust the bottom-right corner to avoid double subtraction.
  * Compute the Prefix Sum:
    * Convert the difference matrix back to the resultant matrix using prefix sums.
    * Update the original matrix with the computed values.
  * Add prefix sum matrix and original matrix.

```java
import java.util.Arrays;

public class Test {
    public static void main(String[] args) {
        int[][] matrix = {
            {2, 3, 2, 3, 5},
            {2, 3, 2, 3, 5},
            {2, 3, 2, 3, 5},
            {2, 3, 2, 3, 5},
            {2, 3, 2, 3, 5}
        };

        // top-left row, top-left col, bottom-right row, 
        // bottom-right col, increment value
        int[][] queries = {
            {0, 0, 2, 2, 1},
            {1, 1, 4, 4, 2},
            {3, 3, 3, 3, 3}
        };

        rangeUpdateQueries2D(matrix, queries);
        System.out.println(Arrays.deepToString(matrix));
    }

    private static void rangeUpdateQueries2D(int[][] matrix, int[][] queries) {
        int rows = matrix.length;
        int cols = matrix[0].length;
        // Difference array with extra row and column
        int[][] diff = new int[rows + 1][cols + 1]; 

        // Step 1: Process each query and update the difference array
        for (int[] query : queries) {
            int r1 = query[0];
            int c1 = query[1];
            int r2 = query[2];
            int c2 = query[3];
            int x = query[4];

            diff[r1][c1] += x;
            if (r2 + 1 < rows) {
                diff[r2 + 1][c1] -= x;
            }
            if (c2 + 1 < cols) {
                diff[r1][c2 + 1] -= x;
            }
            if (r2 + 1 < rows && c2 + 1 < cols) {
                diff[r2 + 1][c2 + 1] += x;
            }
        }

        // Step 2: Compute the prefix sum for the difference array to get the final matrix
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                if (i > 0) {
                    diff[i][j] += diff[i - 1][j];
                }
                if (j > 0) {
                    diff[i][j] += diff[i][j - 1];
                }
                if (i > 0 && j > 0) {
                    diff[i][j] -= diff[i - 1][j - 1];
                }
                matrix[i][j] += diff[i][j];
            }
        }
    }
}
```

Output:-
    
    
    [
      [3, 4, 3, 3, 5], 
      [3, 6, 5, 5, 7], 
      [3, 6, 5, 5, 7], 
      [2, 5, 4, 8, 7], 
      [2, 5, 4, 5, 7]
    ]

**⚡ Time Complexity:** O(r \* c + q) where q is the number of queries  
**💾 Auxiliary Space:** O(r \* c)

---

<a id="quick-reference--all-practice-problems"></a>
## 16. Quick Reference — All Practice Problems 💤

> 🗂️ A consolidated list of every **LeetCode**, **GeeksforGeeks**, and **Naukri** problem referenced in this document, organized by topic.

### 🟡 Basic Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 1 | [Snake Pattern of Matrix](https://www.geeksforgeeks.org/problems/snake-pattern-of-matrix/1) | GFG | 🟢 Easy | [§ Print Matrix in Snake Pattern](#print-matrix-in-snake-pattern) | 🔵 Low |
| 2 | [Boundary Elements of Matrix](https://www.geeksforgeeks.org/problems/boundary-elements-of-matrix1102/1) | GFG | 🟢 Easy | [§ Print Boundary Elements of Matrix](#print-boundary-elements-of-matrix) | 🔵 Low |
| 3 | [Transpose Matrix](https://leetcode.com/problems/transpose-matrix/description/) | LC | 🟢 Easy | [§ Transpose of a Matrix](#transpose-of-a-matrix) | 💡 Medium |
| 4 | [Rotate by 90 degree (Anti)](https://www.geeksforgeeks.org/problems/rotate-by-90-degree-1587115621/1) | GFG | 🟡 Medium | [§ Rotate Anti Clockwise by 90 Degrees](#rotate-the-matrix-anti-clockwise-by-90-degrees) | 🔥 High |
| 5 | [Rotate Image](https://leetcode.com/problems/rotate-image/) | LC | 🟡 Medium | [§ Rotate Clockwise by 90 Degrees](#rotate-the-matrix-clockwise-by-90-degrees) | 🔥 Very High |
| 5b | [Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/) | LC | 🟡 Medium | [§ Set Matrix Zeroes](#set-matrix-zeroes) | 🔥🔥 Very High |
| 6 | [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/description/) | LC | 🟡 Medium | [§ Spiral Traversal of Matrix](#spiral-traversal-of-matrix) | 🔥 Very High |
| 8 | [Median of a Row Wise Sorted Matrix](https://www.naukri.com/code360/problems/median-of-a-row-wise-sorted-matrix_1115473) | Naukri | 🔴 Hard | [§ The Median of a Row Wise Sorted Matrix](#the-median-of-a-row-wise-sorted-matrix) | 🔥 High |

### 🔴 Advanced Problems

| # | Problem | Platform | Difficulty | Section | Relevance |
|:---:|:---|:---:|:---:|:---|:---:|
| 9 | [Matrix Exponentiation](https://www.geeksforgeeks.org/problems/matrix-exponentiation/1) | GFG | 🔴 Hard | [§ Binary Exponentiation of Matrix](#binary-exponentiation-of-matrix) | 🔵 Low |
| 10 | [Fibonacci Number](https://leetcode.com/problems/fibonacci-number/description/) | LC | 🟢 Easy | [§ Fibonacci Number Using Matrix Exponentiation](#fibonacci-number-using-matrix-exponentiation) | 💡 Medium |
| 11 | [N-th Tribonacci Number](https://leetcode.com/problems/n-th-tribonacci-number/description/) | LC | 🟢 Easy | [§ Tribonacci Number Using Matrix Exponentiation](#tribonacci-number-using-matrix-exponentiation) | 🔵 Low |
| 12 | [Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable/description/) | LC | 🟡 Medium | [§ 2D Prefix Sum](#2d-prefix-sum) | 🔥 High |
| 13 | [Range Update on 2D array](https://www.geeksforgeeks.org/problems/range-update-on-2d-array/1) | GFG | 🔴 Hard | [§ Range Update Queries on a 2D Array](#range-update-queries-on-a-2d-array) | 📉 Very Low |

### 📊 Difficulty Distribution

```text
🟢 Easy / Basic  :  5 problems  ██████████░░░░░░░░░░░░░░░░  (38%)
🟡 Medium        :  5 problems  ██████████░░░░░░░░░░░░░░░░  (38%)
🔴 Hard          :  3 problems  ██████░░░░░░░░░░░░░░░░░░░░  (23%)
─────────────────────────────
📌 Total         : 13 problems
🔗 LeetCode      :  6 problems
🔗 GeeksforGeeks :  6 problems
🔗 Naukri        :  1 problems
```

> 💡 **Tip:** Start with 🟢 Easy problems to build fundamentals, then progress to 🟡 Medium. The 🔴 Hard problems are frequently asked in **FAANG** interviews.

---

<a id="17-section-coverage-tracker"></a>