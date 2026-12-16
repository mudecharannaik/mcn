# NumPy — The Complete Cheatsheet

**Beginner → Intermediate · Every concept includes code and output**

Based on *NumPy Tutorial: Beginner to Intermediate* by **Chandan Kumar** (8 October 2026), expanded into a complete, example-driven reference.

> **Verified environment:** Python **3.12.10**, NumPy **2.5.5** (Windows).
> Your exact random numbers, `dtype` names, and whitespace may differ slightly by platform/version.

---

## How to read this cheatsheet

| Symbol | Meaning |
|---|---|
| `PYTHON` block | Code you can copy and run |
| `OUTPUT` block | The actual printed result (verified) |
| `# ->` | Result shown inline as a comment |
| **Example output** | Random or timing output — your numbers will differ |
| ⚠️ | Common trap / beginner mistake |

**Conventions used below**

```python
import numpy as np
```

`np` is the standard alias used across the Python data ecosystem.

---

## Table of Contents

0. [The 60-Second Quick Reference](#0-the-60-second-quick-reference)
1. [What is NumPy?](#1-what-is-numpy)
2. [Install, Import, Version](#2-install-import-version)
3. [NumPy vs Python Lists](#3-numpy-vs-python-lists)
4. [Creating Arrays](#4-creating-arrays)
5. [Array Properties](#5-array-properties)
6. [Indexing](#6-indexing)
7. [Slicing](#7-slicing)
8. [Boolean Indexing](#8-boolean-indexing)
9. [Changing Array Values](#9-changing-array-values)
10. [Array Arithmetic](#10-array-arithmetic)
11. [Broadcasting](#11-broadcasting)
12. [Mathematical Functions](#12-mathematical-functions)
13. [Reshaping Arrays](#13-reshaping-arrays)
14. [Combining & Splitting Arrays](#14-combining--splitting-arrays)
15. [Aggregation & Statistics](#15-aggregation--statistics)
16. [Understanding axis](#16-understanding-axis)
17. [Working with 2D Arrays](#17-working-with-2d-arrays)
18. [Working with 3D Arrays](#18-working-with-3d-arrays)
19. [Linear Algebra Basics](#19-linear-algebra-basics)
20. [Saving & Loading Arrays](#20-saving--loading-arrays)
21. [Common Data Manipulation Patterns](#21-common-data-manipulation-patterns)
22. [Practical Examples](#22-practical-examples)
23. [A Simple Mental Model](#23-a-simple-mental-model)
24. [Common Beginner Mistakes](#24-common-beginner-mistakes)
25. [NumPy vs Loops](#25-numpy-vs-loops)
26. [Performance Tips](#26-performance-tips)
27. [Master Cheat Sheet Table](#27-master-cheat-sheet-table)
28. [Function Index A–Z](#28-function-index-az)
29. [Learning Checklist & Next Steps](#29-learning-checklist--next-steps)
30. [Final Takeaway](#30-final-takeaway)

---

## 0. The 60-Second Quick Reference

If you remember only one screen, remember this:

```python
import numpy as np

a = np.array([10, 20, 30, 40])       # create
a.shape                              # (4,)
a[1:3]                               # [20 30]
a[a > 20]                            # [30 40]
a * 2                                # [20 40 60 80]
a + 5                                # [15 25 35 45]
np.sum(a)                            # 100
np.mean(a)                           # 25.0
a.reshape(2, 2)                      # [[10 20] [30 40]]
```

| Goal | Code |
|---|---|
| Create array | `np.array([1, 2, 3])` |
| Shape | `arr.shape` |
| Dimensions | `arr.ndim` |
| Element count | `arr.size` |
| Data type | `arr.dtype` |
| One element | `arr[2]` |
| Range | `arr[1:4]` |
| Filter | `arr[arr > 10]` |
| Add scalar | `arr + 10` |
| Total | `np.sum(arr)` |
| Average | `np.mean(arr)` |
| Reshape | `arr.reshape(2, 3)` |
| Join | `np.concatenate((a, b))` |
| Matrix product | `A @ B` |
| Save | `np.save("a.npy", arr)` |

---

## 1. What is NumPy?

**NumPy = Numerical Python.** It is a Python library for fast numerical computing and multi-dimensional arrays.

The core object is the **`ndarray`** (N-dimensional array), usually called a NumPy array.

```python
import numpy as np

numbers = np.array([10, 20, 30, 40])
print(numbers)
```

**OUTPUT**

```text
[10 20 30 40]
```

### Why NumPy matters

- Fast numerical calculations
- Multi-dimensional arrays
- Mathematical functions
- Statistical operations
- Reshaping and combining arrays
- Boolean filtering
- Broadcasting
- Basic linear algebra
- Efficient storage of numerical data

NumPy sits underneath much of the data-science stack (pandas, machine learning libraries, image processing, scientific computing).

### When to use NumPy

Use NumPy for:

- Numerical datasets
- Matrices and vectors
- Measurements and sensor data
- Statistical calculations
- Image data
- Scientific calculations
- Large collections of numbers

### The ndarray idea

```text
0D → single value
1D → row of values
2D → table
3D → collection of tables
```

```python
print(np.array(5).ndim)                 # 0
print(np.array([1, 2, 3]).ndim)         # 1
print(np.array([[1, 2], [3, 4]]).ndim)  # 2
```

**OUTPUT**

```text
0
1
2
```

---

## 2. Install, Import, Version

### Install

```bash
pip install numpy
```

Jupyter Notebook:

```python
!pip install numpy
```

Anaconda:

```bash
conda install numpy
```

### Standard import

```python
import numpy as np
```

### Verify installation

```python
import numpy as np
print(np.__version__)
```

**OUTPUT** (our environment)

```text
2.5.5
```

> The tutorial's environment showed `2.3.0`. Your version may be different — that is normal.
> Checking the version is useful for debugging, reproducing projects, and confirming NumPy is installed.

```python
numbers = np.array([1, 2, 3])
print(numbers)
```

**OUTPUT**

```text
[1 2 3]
```

---

## 3. NumPy vs Python Lists

A Python list is a general-purpose container. A NumPy array is designed for numerical data and calculations.

### The key difference: arithmetic

```python
numbers = [10, 20, 30]
result = numbers * 2
print(result)
```

**OUTPUT**

```text
[10, 20, 30, 10, 20, 30]
```

List multiplication **repeats** the list.

```python
import numpy as np

numbers = np.array([10, 20, 30])
result = numbers * 2
print(result)
```

**OUTPUT**

```text
[20 40 60]
```

Every element was multiplied by `2`. This is an **element-wise operation**.

### Side-by-side comparison

| Feature | Python List | NumPy Array |
|---|---|---|
| Numerical calculations | Less convenient | Very convenient |
| Multi-dimensional data | Possible but cumbersome | Built-in |
| Element-wise arithmetic | Not directly | Yes |
| Mathematical functions | Limited | Extensive |
| Homogeneous data | Not required | Normally one `dtype` |
| Numerical processing | General-purpose | Designed for it |
| Data science | Less suitable | Fundamental |
| Memory efficiency | Lower | Higher |
| Speed | Slower for large numeric data | Much faster (vectorized C loops) |

### Practical idea

- **Python list** → general-purpose container.
- **NumPy array** → structure specifically designed for numerical data and calculations.

---

## 4. Creating Arrays

### 4.1 `np.array()` — from a Python list or tuple

```text
np.array(object, dtype=None)
```

| Parameter | Meaning | Default |
|---|---|---|
| `object` | List, tuple, or nested list to convert | required |
| `dtype` | Element type: `int`, `float`, `bool`, `"int32"`, … | `None` (inferred) |

```python
import numpy as np

numbers = np.array([10, 20, 30, 40])
print(numbers)
```

**OUTPUT**

```text
[10 20 30 40]
```

**2D array** (a list of lists):

```python
data = np.array([
    [10, 20, 30],
    [40, 50, 60]
])
print(data)
```

**OUTPUT**

```text
[[10 20 30]
 [40 50 60]]
```

This represents:

```text
10 20 30
40 50 60
```

**Choose the dtype explicitly:**

```python
print(np.array([1, 2, 3], dtype=float))
print(np.array([1.9, 2.1, 3.7], dtype=int))
```

**OUTPUT**

```text
[1. 2. 3.]
[1 2 3]
```

> ⚠️ Casting a float to `int` **truncates** toward zero — it does not round.

**Convert an existing array with `astype()`:**

```python
arr = np.array([1.2, 2.8])
print(arr.astype(int))
print(np.array([0, 1, 2]).astype(bool))
```

**OUTPUT**

```text
[1 2]
[False  True  True]
```

**When to use `np.array()`:** when your data already exists as a Python list/tuple and you want NumPy operations on it.

**2D arrays are useful for:** tables, matrices, student marks, sales data, image data, and numerical datasets.

---

### 4.2 `np.zeros()`, `np.ones()`, `np.full()`

```text
np.zeros(shape, dtype=float)
np.ones(shape, dtype=float)
np.full(shape, fill_value, dtype=None)
```

| Function | Fills every element with | Default dtype |
|---|---|---|
| `np.zeros` | `0` | `float` |
| `np.ones` | `1` | `float` |
| `np.full` | `fill_value` | type of `fill_value` |

**Zeros:**

```python
print(np.zeros(5))
print(np.zeros((2, 3)))
```

**OUTPUT**

```text
[0. 0. 0. 0. 0.]
[[0. 0. 0.]
 [0. 0. 0.]]
```

**Ones:**

```python
print(np.ones(5))
print(np.ones((2, 3)))
```

**OUTPUT**

```text
[1. 1. 1. 1. 1.]
[[1. 1. 1.]
 [1. 1. 1.]]
```

**Full:**

```python
print(np.full((2, 3), 7))
```

**OUTPUT**

```text
[[7 7 7]
 [7 7 7]]
```

**Integer dtype:**

```python
print(np.ones((2, 3), dtype=int))
```

**OUTPUT**

```text
[[1 1 1]
 [1 1 1]]
```

**`*_like` helpers — copy the shape and dtype of an existing array:**

```python
a = np.array([[1, 2], [3, 4]])

print(np.zeros_like(a))
print(np.ones_like(a))
print(np.full_like(a, 9))
```

**OUTPUT**

```text
[[0 0]
 [0 0]]
[[1 1]
 [1 1]]
[[9 9]
 [9 9]]
```

**When to use them:**

- Pre-allocating storage before a calculation
- Creating a blank numerical matrix
- Initializing arrays where every element starts at the same value
- `*_like` when the result must match an existing array's shape/dtype

---

### 4.3 `np.arange()` and `np.linspace()`

```text
np.arange(start, stop, step, dtype=None)
np.linspace(start, stop, num=50, endpoint=True, dtype=None)
```

| Function | You control | Endpoint included? |
|---|---|---|
| `arange` | The **step size** | No (`stop` excluded) |
| `linspace` | The **number of values** | Yes by default |

**arange — fixed step:**

```python
print(np.arange(1, 6))
print(np.arange(0, 10, 2))
print(np.arange(5))
print(np.arange(0, 1.5, 0.25))
```

**OUTPUT**

```text
[1 2 3 4 5]
[0 2 4 6 8]
[0 1 2 3 4]
[0.   0.25 0.5  0.75 1.   1.25]
```

> `np.arange(5)` treats the single argument as `stop`, so you get `0 1 2 3 4`.
> `np.arange(0, 100, 10)` gives `[0 10 20 30 40 50 60 70 80 90]`.

**linspace — fixed count:**

```python
print(np.linspace(0, 10, 5))
print(np.linspace(0, 10, 5, endpoint=False))
```

**OUTPUT**

```text
[ 0.   2.5  5.   7.5 10. ]
[0. 2. 4. 6. 8.]
```

Meaning of `np.linspace(0, 10, 5)`:

```text
start = 0
stop  = 10
count = 5 values
```

**When to use which:**

| Use case | Choose |
|---|---|
| Values with a fixed gap (`0, 2, 4, …`) | `np.arange` |
| A fixed number of evenly spaced values | `np.linspace` |
| Graphs, simulations, mathematical ranges | `np.linspace` |
| Loop indices / simple counters | `np.arange` |

> ⚠️ With decimal steps, `arange` can accumulate floating-point error. Prefer `linspace` when the exact endpoint matters.

---

### 4.4 Random arrays

NumPy has two random APIs:

- **Legacy:** `np.random.random`, `np.random.randint`, `np.random.seed`
- **Modern (recommended):** `np.random.default_rng()`

Both are shown below. Use one style consistently in a project — do not mix them.

#### Legacy: random decimals and integers

```text
np.random.random(size=None)          # floats in [0.0, 1.0)
np.random.randint(low, high=None, size=None)  # ints in [low, high)
```

```python
import numpy as np

np.random.seed(0)                    # reproducible for teaching/testing
print(np.random.random(5))

np.random.seed(0)
print(np.random.randint(1, 10, size=5))

np.random.seed(0)
print(np.random.randint(1, 100, size=(2, 3)))
```

**OUTPUT** (with `seed(0)`)

```text
[0.5488135  0.71518937 0.60276338 0.54488318 0.4236548 ]
[6 1 4 4 8]
[[45 48 65]
 [68 68 10]]
```

> Without a seed, the numbers change every run. The **upper limit is excluded**: `randint(1, 10)` returns `1`–`9`.

#### Modern: `default_rng`

```python
import numpy as np

rng = np.random.default_rng(42)       # seed = 42

print(rng.random(5))
print(rng.integers(1, 10, size=5))
print(rng.normal(0, 1, 5))
print(rng.choice([10, 20, 30, 40], size=3))
```

**OUTPUT** (with `default_rng(42)`)

```text
[0.77395605 0.43887844 0.85859792 0.69736803 0.09417735]
[5 9 7 7 7]
[-0.01680116 -0.85304393  0.87939797  0.77779194  0.0660307 ]
[40 20 40]
```

| Modern method | What it returns |
|---|---|
| `rng.random(shape)` | Floats in `[0, 1)` |
| `rng.integers(low, high, size=...)` | Integers in `[low, high)` |
| `rng.normal(mean, std, size=...)` | Normal (Gaussian) values |
| `rng.choice(array, size=...)` | Random picks from an array |

**When to use random arrays:**

- Testing and practice datasets
- Simulations
- Generating sample data
- Machine-learning experiments
- Random initialization (weights, starting points)

> ⚠️ For reproducible results, always set a seed (`np.random.seed(0)` or `default_rng(42)`).
> ⚠️ `np.random.random()` returns floats; for integers use `randint` / `integers`.

---

### 4.5 Identity matrix: `np.eye()`, `np.identity()`, `np.diag()`

```text
np.eye(N, M=None, k=0, dtype=float)
```

| Parameter | Meaning | Default |
|---|---|---|
| `N` | Number of rows | required |
| `M` | Number of columns | `None` (= `N`) |
| `k` | Diagonal offset: `0` main, positive up, negative down | `0` |
| `dtype` | Element type | `float` |

```python
print(np.eye(3))
print(np.eye(3, k=1))
print(np.identity(3))
```

**OUTPUT**

```text
[[1. 0. 0.]
 [0. 1. 0.]
 [0. 0. 1.]]
[[0. 1. 0.]
 [0. 0. 1.]
 [0. 0. 0.]]
[[1. 0. 0.]
 [0. 1. 0.]
 [0. 0. 1.]]
```

**`np.diag()` — build a matrix from a 1D array, or extract a diagonal from a 2D array:**

```python
print(np.diag([1, 2, 3]))
print(np.diag(np.array([[1, 2], [3, 4]])))
```

**OUTPUT**

```text
[[1 0 0]
 [0 2 0]
 [0 0 3]]
[1 4]
```

**When to use identity matrices:** linear algebra, matrix multiplication checks, solving systems, and constructing diagonal matrices.

---

### 4.6 `np.empty()` and `np.empty_like()`

`np.empty(shape)` allocates memory **without initializing it**. The values are whatever happened to be in memory — they look random and can change between runs.

```python
arr = np.empty((2, 2))
print(arr.shape)     # (2, 2)
print(arr.dtype)     # float64
```

**OUTPUT**

```text
(2, 2)
float64
```

> ⚠️ Never assume `np.empty()` contains zeros. Use `np.zeros()` unless you are about to overwrite every element and want to skip initialization for speed.

---

### 4.7 Array creation — complete reference

| Task | Code | Example result |
|---|---|---|
| From a list | `np.array([1, 2, 3])` | `[1 2 3]` |
| From a nested list | `np.array([[1, 2], [3, 4]])` | 2×2 matrix |
| With explicit dtype | `np.array([1, 2], dtype=float)` | `[1. 2.]` |
| Zeros | `np.zeros((2, 3))` | 2×3 of `0.` |
| Ones | `np.ones((2, 3))` | 2×3 of `1.` |
| Constant | `np.full((2, 3), 7)` | 2×3 of `7` |
| Zeros like another array | `np.zeros_like(a)` | same shape/dtype as `a` |
| Ones like another array | `np.ones_like(a)` | same shape/dtype as `a` |
| Constant like another | `np.full_like(a, 9)` | same shape/dtype as `a` |
| Fixed step | `np.arange(0, 10, 2)` | `[0 2 4 6 8]` |
| Fixed count | `np.linspace(0, 10, 5)` | `[0. 2.5 5. 7.5 10.]` |
| Uniform floats | `np.random.random(5)` | 5 floats in `[0, 1)` |
| Uniform integers | `np.random.randint(1, 10, 5)` | 5 ints in `[1, 10)` |
| Normal values | `rng.normal(0, 1, 5)` | 5 Gaussian floats |
| Identity | `np.eye(3)` | 3×3 identity |
| Diagonal | `np.diag([1, 2, 3])` | 3×3 diagonal matrix |
| Uninitialized | `np.empty((2, 2))` | arbitrary values |
| Repeat values | `np.repeat([1, 2], 3)` | `[1 1 1 2 2 2]` |
| Tile values | `np.tile([1, 2], 3)` | `[1 2 1 2 1 2]` |

```python
print(np.repeat([1, 2], 3))
print(np.tile([1, 2], 3))
```

**OUTPUT**

```text
[1 1 1 2 2 2]
[1 2 1 2 1 2]
```

---

## 5. Array Properties

Start with:

```python
import numpy as np

arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])
```

### 5.1 `shape`

```python
print(arr.shape)
```

**OUTPUT**

```text
(2, 3)
```

Meaning:

```text
2 rows
3 columns
```

For a 1D array:

```python
print(np.array([10, 20, 30, 40]).shape)
```

**OUTPUT**

```text
(4,)
```

> The comma in `(4,)` is Python's way of writing a **one-element tuple** — it means "4 elements along one axis".

`shape` is one of the most important properties. Use it whenever you need to understand the structure of your data.

### 5.2 `ndim`

```python
print(arr.ndim)
print(np.array([1, 2, 3]).ndim)
```

**OUTPUT**

```text
2
1
```

`ndim` tells you how many dimensions the array has. Use it when you are unsure whether an array is 1D, 2D, 3D, etc.

### 5.3 `size`

```python
print(arr.size)
```

**OUTPUT**

```text
6
```

Because `2 × 3 = 6`. `size` is the **total number of elements**.

### 5.4 `dtype`

```python
print(np.array([10, 20, 30]).dtype)
print(np.array([1.2, 2.5, 3.7]).dtype)
print(np.array([1, 2.5, 3]).dtype)
```

**OUTPUT**

```text
int64
float64
float64
```

> The exact integer type can depend on platform and version. In our Windows + NumPy 2.5.5 environment it is `int64`.

When a list mixes integers and floats, NumPy promotes everything to a common type (`float64` here).

### 5.5 `itemsize` and `nbytes`

```python
print(arr.itemsize)   # bytes per element
print(arr.nbytes)     # total bytes
```

**OUTPUT**

```text
8
48
```

`6 elements × 8 bytes = 48 bytes`.

### 5.6 `.T` — transpose shortcut

```python
print(arr.T)
```

**OUTPUT**

```text
[[10 40]
 [20 50]
 [30 60]]
```

### 5.7 Quick inspection pattern

```python
print(arr.shape)
print(arr.ndim)
print(arr.size)
print(arr.dtype)
```

**OUTPUT**

```text
(2, 3)
2
6
int64
```

### Properties summary

| Property / method | Gives you | Example |
|---|---|---|
| `arr.shape` | Tuple of dimension sizes | `(2, 3)` |
| `arr.ndim` | Number of dimensions | `2` |
| `arr.size` | Total element count | `6` |
| `arr.dtype` | Element data type | `int64` |
| `arr.itemsize` | Bytes per element | `8` |
| `arr.nbytes` | Total bytes | `48` |
| `arr.T` | Transposed view | shape `(3, 2)` |
| `arr.strides` | Bytes to step in each dimension | advanced |
| `arr.flags` | Memory-layout flags | advanced |

> ⚠️ `shape`, `ndim`, `size`, and `dtype` are **attributes**, not methods — write `arr.shape`, not `arr.shape()`.

---

## 6. Indexing

```text
array[index]
array[row, column]
array[block, row, column]
```

Indexing retrieves **one element** (or one row/block). NumPy uses **zero-based indexing**.

```python
import numpy as np

arr = np.array([10, 20, 30, 40, 50])
```

```text
Index:  0   1   2   3   4
Value: 10  20  30  40  50
```

### 6.1 1D indexing

```python
print(arr[0])
print(arr[2])
print(arr[-1])
print(arr[-2])
```

**OUTPUT**

```text
10
30
50
40
```

| Index | Meaning | Result |
|---|---|---|
| `arr[0]` | First element | `10` |
| `arr[2]` | Third element | `30` |
| `arr[-1]` | Last element | `50` |
| `arr[-2]` | Second last | `40` |

### 6.2 2D indexing

```python
arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

print(arr[0, 1])
print(arr[1, 2])
```

**OUTPUT**

```text
20
60
```

```text
         column
          0   1   2
row 0  [ 10  20  30 ]
row 1  [ 40  50  60 ]
```

- First number = **row**
- Second number = **column**

So `arr[1, 2]` → row 1, column 2 → `60`.

### 6.3 Selecting a whole row or column

```python
print(arr[0])       # whole first row
print(arr[:, 1])    # whole second column
```

**OUTPUT**

```text
[10 20 30]
[20 50 60]
```

> `arr[row]` with only one index returns the entire row.

### 6.4 3D indexing

```python
arr3 = np.array([
    [[1, 2, 3], [4, 5, 6]],
    [[7, 8, 9], [10, 11, 12]]
])

print(arr3[0, 1, 2])
print(arr3[1])
print(arr3[0, 0])
```

**OUTPUT**

```text
6
[[ 7  8  9]
 [10 11 12]]
[1 2 3]
```

The three indices mean **block, row, column**.

### 6.5 Fancy indexing — index with a list of positions

```python
arr = np.array([10, 20, 30, 40, 50])

print(arr[[0, 2, 4]])
```

**OUTPUT**

```text
[10 30 50]
```

For 2D arrays:

```python
m = np.array([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
])

print(m[[0, 2]])           # rows 0 and 2
print(m[[0, 1], [0, 2]])   # (row 0,col 0) and (row 1,col 2)
```

**OUTPUT**

```text
[[10 20 30]
 [70 80 90]]
[10 60]
```

### 6.6 Selecting row/column combinations with `np.ix_`

```python
print(m[np.ix_([0, 2], [0, 1])])
```

**OUTPUT**

```text
[[10 20]
 [70 80]]
```

> `m[[0, 2], [0, 1]]` pairs the indices (`0,0` and `2,1`), while `np.ix_` builds the full grid of the selected rows and columns.

### Indexing summary

| Task | Code |
|---|---|
| First element | `arr[0]` |
| Last element | `arr[-1]` |
| Element at row 0, column 1 | `arr[0, 1]` |
| Whole row | `arr[0]` or `arr[0, :]` |
| Whole column | `arr[:, 1]` |
| Several positions | `arr[[0, 2, 4]]` |
| Several rows | `m[[0, 2]]` |
| Paired positions | `m[[0, 1], [0, 2]]` |
| Row/column grid | `m[np.ix_([0, 2], [0, 1])]` |

> ⚠️ Indexing starts at `0`. `arr[0]` is the first element, not the second.

---

## 7. Slicing

```text
array[start:stop:step]
array[row_start:row_stop, col_start:col_stop]
```

| Part | Meaning | Default |
|---|---|---|
| `start` | Where the slice begins (**included**) | `0` |
| `stop` | Where the slice ends (**excluded**) | end of array |
| `step` | Gap between picked elements | `1` |

Any part may be omitted.

### 7.1 1D slicing

```python
import numpy as np

arr = np.array([10, 20, 30, 40, 50])

print(arr[1:4])
print(arr[:3])
print(arr[2:])
print(arr[::2])
print(arr[::-1])
```

**OUTPUT**

```text
[20 30 40]
[10 20 30]
[30 40 50]
[10 30 50]
[50 40 30 20 10]
```

| Slice | Result | Meaning |
|---|---|---|
| `arr[1:4]` | `[20 30 40]` | indices 1, 2, 3 |
| `arr[:3]` | `[10 20 30]` | first three |
| `arr[2:]` | `[30 40 50]` | from index 2 to the end |
| `arr[::2]` | `[10 30 50]` | every second element |
| `arr[::-1]` | `[50 40 30 20 10]` | reversed |

> The `stop` position is **excluded**: `arr[1:4]` stops before index 4.

### 7.2 2D slicing

```python
m = np.array([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
])

print(m[0:2, 1:3])
```

**OUTPUT**

```text
[[20 30]
 [50 60]]
```

This means:

```text
rows 0 through 1
columns 1 through 2
```

**Entire row / column:**

```python
print(m[1, :])     # row 1, all columns
print(m[:, 1])     # all rows, column 1
```

**OUTPUT**

```text
[40 50 60]
[20 50 80]
```

**Every other row:**

```python
print(m[::2, :])
```

**OUTPUT**

```text
[[10 20 30]
 [70 80 90]]
```

### 7.3 Slices are views, not copies

A basic slice shares memory with the original array. Changing the slice changes the original:

```python
a = np.array([1, 2, 3, 4])
view = a[1:3]
view[0] = 99
print(a)
```

**OUTPUT**

```text
[ 1 99  3  4]
```

To make an independent copy:

```python
a = np.array([1, 2, 3, 4])
copy = a[1:3].copy()
copy[0] = 99
print(a)
print(copy)
```

**OUTPUT**

```text
[1 2 3 4]
[99  3]
```

> ⚠️ This view behavior is a common source of surprising bugs. Use `.copy()` when you need independence.

### Slicing summary

| Goal | Code |
|---|---|
| First three | `arr[:3]` |
| From index 2 onward | `arr[2:]` |
| Middle range | `arr[1:4]` |
| Every second | `arr[::2]` |
| Reverse | `arr[::-1]` |
| Sub-matrix | `m[0:2, 1:3]` |
| Entire row | `m[1, :]` |
| Entire column | `m[:, 1]` |
| Independent copy | `arr[1:3].copy()` |

---

## 8. Boolean Indexing

```text
array[condition]
```

Boolean indexing is one of the most useful NumPy features. A comparison produces a Boolean array, and NumPy uses it to select values.

```python
import numpy as np

arr = np.array([10, 25, 5, 40, 15])
print(arr > 20)
print(arr[arr > 20])
```

**OUTPUT**

```text
[False  True False  True False]
[25 40]
```

What happens:

```text
arr > 20  →  [False, True, False, True, False]
arr[...]  →  keeps only the True positions
```

### 8.1 Basic filters

```python
arr = np.array([10, 20, 30, 40, 50])

print(arr[arr >= 30])
print(arr[arr == 20])
print(arr[arr != 20])
```

**OUTPUT**

```text
[30 40 50]
[20]
[10 30 40 50]
```

### 8.2 Multiple conditions

Use **`&` (AND)**, **`|` (OR)**, and **`~` (NOT)** — not Python's `and` / `or` / `not`.

| Operator | Meaning | Example |
|---|---|---|
| `&` | AND — both true | `(arr > 10) & (arr < 40)` |
| `\|` | OR — at least one true | `(arr < 20) \| (arr > 40)` |
| `~` | NOT — reverse | `~(arr > 20)` |

```python
arr = np.array([10, 20, 30, 40, 50])

print(arr[(arr > 20) & (arr < 50)])
print(arr[(arr < 20) | (arr > 40)])
print(arr[~(arr > 20)])
```

**OUTPUT**

```text
[30 40]
[10 50]
[10 20]
```

> ⚠️ Put **each condition in its own parentheses**:
> `arr[(arr > 10) & (arr < 30)]` ✅
> `arr[arr > 10 & arr < 30]` ❌ (operator precedence gives the wrong result)
> `arr[(arr > 10) and (arr < 30)]` ❌ (`ValueError` — use `&`).

### 8.3 Boolean masks on 2D arrays

```python
m = np.array([
    [10, 25],
    [30, 15]
])

print(m > 20)
print(m[m > 20])
```

**OUTPUT**

```text
[[False  True]
 [ True False]]
[25 30]
```

> Filtering a 2D array with a Boolean mask returns a **1D array** of the values that passed.

### 8.4 Finding positions with `np.where`

```python
arr = np.array([10, 25, 30, 15, 40])

print(np.where(arr > 20))
```

**OUTPUT**

```text
(array([1, 2, 4]),)
```

Values greater than `20` are at indices `1, 2, 4`.

`np.where` can also choose between two values:

```python
print(np.where(arr > 20, 1, 0))
```

**OUTPUT**

```text
[0 1 1 0 1]
```

```text
condition True  → 1
condition False → 0
```

For 2D arrays:

```python
m = np.array([[10, 25], [30, 15]])
print(np.where(m > 20, 1, 0))
```

**OUTPUT**

```text
[[0 1]
 [1 0]]
```

### 8.5 Detecting missing / invalid values

```python
arr = np.array([1.0, np.nan, 3.0])

print(np.isnan(arr))
print(arr[~np.isnan(arr)])
```

**OUTPUT**

```text
[False  True False]
[1. 3.]
```

**When to use Boolean indexing:**

- Filtering data
- Finding values above/below thresholds
- Removing invalid values
- Data cleaning
- Selecting records based on conditions
- Creating flags and categorical indicators

---

## 9. Changing Array Values

```text
array[index] = new_value
array[start:stop] = new_value
array[condition] = new_value
```

NumPy arrays are **mutable**.

### 9.1 Change one element

```python
import numpy as np

arr = np.array([10, 20, 30])
arr[1] = 99
print(arr)
```

**OUTPUT**

```text
[10 99 30]
```

### 9.2 Change a slice

```python
arr = np.array([10, 20, 30, 40])
arr[1:3] = 0
print(arr)
```

**OUTPUT**

```text
[10  0  0 40]
```

### 9.3 Change by condition

```python
arr = np.array([10, 20, 30, 40])
arr[arr > 25] = 100
print(arr)
```

**OUTPUT**

```text
[ 10  20 100 100]
```

### 9.4 Change with fancy indexing

```python
arr = np.array([10, 20, 30, 40, 50])
arr[[0, 2]] = 0
print(arr)
```

**OUTPUT**

```text
[ 0 20  0 40 50]
```

### Changing values summary

| Form | What it does | Example |
|---|---|---|
| `arr[index] = value` | One element | `arr[1] = 99` |
| `arr[start:stop] = value` | Whole slice | `arr[1:3] = 0` |
| `arr[condition] = value` | Every matching element | `arr[arr > 25] = 100` |
| `arr[[i, j]] = value` | Selected positions | `arr[[0, 2]] = 0` |
| `arr += 5` | In-place arithmetic | adds 5 to every element |

> ⚠️ Assigning a slice to a scalar fills every position. Assigning a shorter array to a slice requires broadcasting to match.

---

## 10. Array Arithmetic

NumPy performs arithmetic **element by element** (vectorized).

```python
import numpy as np

arr = np.array([10, 20, 30])

print(arr + 5)
print(arr * 2)
print(arr / 10)
print(arr ** 2)
print(arr % 3)
```

**OUTPUT**

```text
[15 25 35]
[20 40 60]
[1. 2. 3.]
[100 400 900]
[1 2 0]
```

### 10.1 Array with array

```python
a = np.array([10, 20, 30])
b = np.array([1, 2, 3])

print(a + b)
print(a - b)
print(a * b)
print(a / b)
```

**OUTPUT**

```text
[11 22 33]
[ 9 18 27]
[10 40 90]
[10. 10. 10.]
```

Each operation pairs matching positions.

### 10.2 Arithmetic operators

| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+` | Addition | `arr + 5` | `[15 25 35]` |
| `-` | Subtraction | `arr - 5` | `[5 15 25]` |
| `*` | Multiplication | `arr * 2` | `[20 40 60]` |
| `/` | True division (float) | `arr / 10` | `[1. 2. 3.]` |
| `//` | Floor division | `arr // 4` | `[2 5 7]` |
| `%` | Remainder | `arr % 3` | `[1 2 0]` |
| `**` | Power | `arr ** 2` | `[100 400 900]` |

### 10.3 Comparison operators produce Boolean arrays

```python
arr = np.array([10, 20, 30])

print(arr > 15)
print(arr == 20)
print(arr != 20)
```

**OUTPUT**

```text
[False  True  True]
[False  True False]
[ True False  True]
```

### 10.4 Augmented assignment (in-place)

```python
arr = np.array([10, 20, 30])
arr += 5
print(arr)
```

**OUTPUT**

```text
[15 25 35]
```

Other in-place forms: `-=`, `*=`, `/=`, `**=`, `%=`.

> ⚠️ `*` is element-wise multiplication, **not** matrix multiplication. Use `@` for matrix products.
> ⚠️ Integer arrays stay integer under `+ - * // %`; division `/` always produces floats.

---

## 11. Broadcasting

**Broadcasting** lets NumPy combine arrays with different but compatible shapes without writing loops.

### 11.1 Scalar broadcasting

```python
import numpy as np

arr = np.array([10, 20, 30])
print(arr + 5)
```

**OUTPUT**

```text
[15 25 35]
```

Think of `5` as being stretched to:

```text
[10, 20, 30]
+ [ 5,  5,  5]
= [15, 25, 35]
```

### 11.2 2D array + scalar

```python
arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

print(arr + 10)
```

**OUTPUT**

```text
[[20 30 40]
 [50 60 70]]
```

The `10` is applied to every element.

### 11.3 2D array + 1D row

```python
values = np.array([1, 2, 3])
print(arr + values)
```

**OUTPUT**

```text
[[11 22 33]
 [41 52 63]]
```

`[1, 2, 3]` is applied across each row:

```text
[[10 20 30]   [[1 2 3]   [[11 22 33]
 [40 50 60]] +  [1 2 3]] = [41 52 63]]
```

### 11.4 2D array + column vector

Use `np.newaxis` (or `reshape`) to make a column:

```python
col = np.array([[1], [2]])
print(arr + col)
```

**OUTPUT**

```text
[[11 21 31]
 [42 52 62]]
```

```text
[[1]      [[10 20 30]   [[11 21 31]
 [2]]  +   [40 50 60]] = [42 52 62]]
```

### 11.5 Broadcasting rules

Align shapes from the **right**. Two dimensions are compatible when:

1. They are **equal**, or
2. One of them is **1** (it stretches), or
3. One array has **fewer dimensions** (missing leading dimensions are treated as 1).

```text
(2, 3) + (3,)    → (3,) becomes (1, 3) → (2, 3) ✅
(2, 3) + (2, 1)  → (2, 1) stretches to (2, 3) ✅
(2, 3) + (2,)    → (2,) aligns to columns → mismatch ❌
```

```python
arr = np.array([[10, 20, 30], [40, 50, 60]])
try:
    print(arr + np.array([1, 2]))
except ValueError as e:
    print("ValueError:", e)
```

**OUTPUT**

```text
ValueError: operands could not be broadcast together with shapes (2,3) (2,)
```

> A `(2,)` array is treated as a row with 2 columns, but `arr` has 3 columns, so the shapes do not match.

### 11.6 Practical broadcasting

```python
sales = np.array([
    [100, 120, 130, 110],
    [200, 180, 220, 250]
])

print(sales * 1.10)
```

**OUTPUT**

```text
[[110. 132. 143. 121.]
 [220. 198. 242. 275.]]
```

Increase every sale by 10% — no loop required.

Normalize each row by its maximum:

```python
scores = np.array([
    [20, 40, 60],
    [10, 30, 50]
])

print(scores / np.max(scores, axis=1, keepdims=True))
```

**OUTPUT**

```text
[[0.33333333 0.66666667 1.        ]
 [0.2        0.6        1.        ]]
```

**When to use broadcasting:**

- Add a constant to an entire dataset
- Apply row or column adjustments
- Normalize data
- Scale features
- Avoid manual loops

---

## 12. Mathematical Functions

NumPy provides vectorized mathematical functions — they apply to every element.

### 12.1 `np.sqrt()` — square root

```python
import numpy as np

arr = np.array([4, 9, 16, 25])
print(np.sqrt(arr))
```

**OUTPUT**

```text
[2. 3. 4. 5.]
```

> Negative values produce `nan` (and a runtime warning).

### 12.2 `np.square()` — x²

```python
print(np.square(np.array([2, 3, 4])))
```

**OUTPUT**

```text
[ 4  9 16]
```

### 12.3 `np.abs()` — absolute value

```python
print(np.abs(np.array([-10, -5, 3, 8])))
```

**OUTPUT**

```text
[10  5  3  8]
```

### 12.4 `np.round()` — round to decimals

```python
print(np.round(np.array([1.234, 2.678, 3.456]), 2))
```

**OUTPUT**

```text
[1.23 2.68 3.46]
```

> ⚠️ Rounding uses **banker's rounding**: values exactly halfway go to the nearest **even** number.
> `np.round(2.5)` → `2.0`, not `3.0`.

```python
print(np.round(2.5))
```

**OUTPUT**

```text
2.0
```

### 12.5 `np.floor()` and `np.ceil()`

```python
print(np.floor(np.array([1.2, 2.9, 3.1])))
print(np.ceil(np.array([1.2, 2.1, 3.8])))
```

**OUTPUT**

```text
[1. 2. 3.]
[2. 3. 4.]
```

- `floor` rounds **down** to the nearest whole number (as float).
- `ceil` rounds **up** to the nearest whole number (as float).

### 12.6 `np.exp()` — eˣ

```python
print(np.exp(np.array([0, 1, 2])))
```

**OUTPUT**

```text
[1.         2.71828183 7.3890561 ]
```

### 12.7 `np.log()` — natural logarithm

```python
print(np.log(np.array([1, np.e, np.e**2])))
```

**OUTPUT**

```text
[0. 1. 2.]
```

### 12.8 Trigonometry

```python
print(np.sin(np.array([0, np.pi/2])))
```

**OUTPUT**

```text
[0. 1.]
```

### 12.9 Powers and remainders

```python
print(np.power(np.array([2, 3, 4]), 2))
print(np.mod(np.array([10, 20, 30]), 3))
```

**OUTPUT**

```text
[ 4  9 16]
[1 2 0]
```

### 12.10 `np.clip()` — keep values inside a range

```text
np.clip(a, a_min, a_max)
```

```python
arr = np.array([-5, 0, 5, 10])
print(np.clip(arr, 0, 5))
```

**OUTPUT**

```text
[0 0 5 5]
```

> In NumPy 2.1+, you may also write `np.clip(arr, min=0, max=5)`.

### 12.11 Handling `nan` / `inf`

```python
arr = np.array([1.0, np.nan, np.inf, -np.inf])
print(np.nan_to_num(arr))
```

**OUTPUT**

```text
[ 1.00000000e+000  0.00000000e+000  1.79769313e+308 -1.79769313e+308]
```

`nan_to_num` replaces `nan` with `0` and infinities with the largest/smallest finite floats by default.

### Mathematical functions summary

| Function | Purpose | Example |
|---|---|---|
| `np.sqrt(x)` | Square root | `[2. 3. 4. 5.]` |
| `np.square(x)` | x² | `[ 4 9 16]` |
| `np.abs(x)` | Absolute value | `[10 5 3 8]` |
| `np.round(x, n)` | Round to `n` decimals | `[1.23 2.68 3.46]` |
| `np.floor(x)` | Round down | `[1. 2. 3.]` |
| `np.ceil(x)` | Round up | `[2. 3. 4.]` |
| `np.exp(x)` | eˣ | `[1. 2.718… 7.389…]` |
| `np.log(x)` | Natural log | `[0. 1. 2.]` |
| `np.log10(x)` | Base-10 log | — |
| `np.sin(x)`, `np.cos(x)` | Trigonometry | `[0. 1.]` |
| `np.power(x, p)` | Raise to power | `[ 4 9 16]` |
| `np.mod(x, m)` | Remainder | `[1 2 0]` |
| `np.clip(x, lo, hi)` | Limit to range | `[0 0 5 5]` |
| `np.nan_to_num(x)` | Replace nan/inf | finite values |
| `np.isnan(x)` | Detect nan | Boolean array |

**When to use mathematical functions:**

- Transforming numerical data
- Statistical calculations
- Scientific calculations
- Feature transformations
- Mathematical models and simulations

---

## 13. Reshaping Arrays

Reshaping changes the **structure** of an array without changing its values.

### 13.1 `reshape()`

```text
array.reshape(new_shape)          # or np.reshape(array, new_shape)
```

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5, 6])

print(arr.reshape(2, 3))
print(arr.reshape(3, 2))
```

**OUTPUT**

```text
[[1 2 3]
 [4 5 6]]
[[1 2]
 [3 4]
 [5 6]]
```

The total number of elements must stay the same:

```text
6 elements → 2×3 ✅   3×2 ✅   1×6 ✅   6×1 ✅   4×2 ❌ (needs 8)
```

```python
arr = np.array([1, 2, 3, 4, 5, 6])
arr.reshape(4, 2)
```

**OUTPUT** (error)

```text
ValueError: cannot reshape array of size 6 into shape (4,2)
```

**Use `-1` to let NumPy compute one dimension:**

```python
print(arr.reshape(2, -1))
```

**OUTPUT**

```text
[[1 2 3]
 [4 5 6]]
```

### 13.2 `flatten()` vs `ravel()`

```python
arr = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

print(arr.flatten())
print(arr.ravel())
```

**OUTPUT**

```text
[1 2 3 4 5 6]
[1 2 3 4 5 6]
```

They look identical but differ in memory:

| Method | Returns | Changing it affects the original? |
|---|---|---|
| `flatten()` | A **copy** | No |
| `ravel()` | A **view** when possible | Yes |

```python
arr = np.array([[1, 2], [3, 4]])
flat = arr.flatten()
flat[0] = 99
print(arr)
```

**OUTPUT**

```text
[[1 2]
 [3 4]]
```

```python
arr = np.array([[1, 2], [3, 4]])
rav = arr.ravel()
rav[0] = 99
print(arr)
```

**OUTPUT**

```text
[[99  2]
 [ 3  4]]
```

> ⚠️ Use `flatten()` when you need a safe independent copy; `ravel()` is faster but shares memory.

### 13.3 `transpose()` and `.T`

```python
arr = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

print(arr.transpose())
print(arr.T)
```

**OUTPUT**

```text
[[1 4]
 [2 5]
 [3 6]]
[[1 4]
 [2 5]
 [3 6]]
```

Shape changes from `(2, 3)` to `(3, 2)`.

### 13.4 Adding and removing dimensions

```python
arr = np.array([1, 2, 3])

print(arr[np.newaxis, :])
print(arr[:, np.newaxis])
print(np.expand_dims(arr, axis=0))
print(np.squeeze(np.array([[[1], [2], [3]]])))
```

**OUTPUT**

```text
[[1 2 3]]
[[1]
 [2]
 [3]]
[[1 2 3]]
[1 2 3]
```

| Operation | Shape change | Use |
|---|---|---|
| `arr[np.newaxis, :]` | `(3,)` → `(1, 3)` | Make a row |
| `arr[:, np.newaxis]` | `(3,)` → `(3, 1)` | Make a column |
| `np.expand_dims(arr, 0)` | `(3,)` → `(1, 3)` | Add an axis |
| `np.squeeze(arr)` | removes size-1 axes | Clean up dimensions |

### Reshaping summary

| Task | Code |
|---|---|
| Reshape | `arr.reshape(2, 3)` |
| Auto-compute one axis | `arr.reshape(2, -1)` |
| Flatten to a copy | `arr.flatten()` |
| Flatten to a view | `arr.ravel()` |
| Transpose | `arr.T` / `arr.transpose()` |
| Add a row axis | `arr[np.newaxis, :]` |
| Add a column axis | `arr[:, np.newaxis]` |
| Remove size-1 axes | `np.squeeze(arr)` |

**When to use reshaping:**

- Preparing data for a model
- Converting 1D data into tables
- Rearranging numerical data
- Preparing image arrays
- Making broadcasting shapes line up

---

## 14. Combining & Splitting Arrays

### 14.1 `np.concatenate()` — join along an existing axis

```text
np.concatenate((array1, array2, ...), axis=0)
```

| Parameter | Meaning | Default |
|---|---|---|
| `(array1, array2, …)` | Arrays to join, in one tuple/list | required |
| `axis` | `0` adds rows, `1` adds columns | `0` |

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print(np.concatenate((a, b)))
```

**OUTPUT**

```text
[1 2 3 4 5 6]
```

**2D — add rows (`axis=0`):**

```python
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

print(np.concatenate((A, B), axis=0))
```

**OUTPUT**

```text
[[1 2]
 [3 4]
 [5 6]
 [7 8]]
```

**2D — add columns (`axis=1`):**

```python
print(np.concatenate((A, B), axis=1))
```

**OUTPUT**

```text
[[1 2 5 6]
 [3 4 7 8]]
```

> ⚠️ Arrays must match in every dimension **except** the one you join along.

### 14.2 `np.stack()` — create a new axis

```text
np.stack(arrays, axis=0)
```

```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

result = np.stack((a, b))
print(result)
print(result.shape)
```

**OUTPUT**

```text
[[1 2 3]
 [4 5 6]]
(2, 3)
```

Stack along a new column axis:

```python
print(np.stack((a, b), axis=1))
```

**OUTPUT**

```text
[[1 4]
 [2 5]
 [3 6]]
```

### 14.3 `vstack`, `hstack`, `column_stack`

```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print(np.vstack((a, b)))
print(np.hstack((a, b)))
print(np.column_stack((a, b)))
```

**OUTPUT**

```text
[[1 2 3]
 [4 5 6]]
[1 2 3 4 5 6]
[[1 4]
 [2 5]
 [3 6]]
```

| Function | Effect |
|---|---|
| `vstack` | Stack rows (vertical) |
| `hstack` | Join side by side (horizontal) |
| `column_stack` | Stack 1D arrays as columns |

### 14.4 `np.split()` — divide into parts

```python
arr = np.arange(6)
print(np.split(arr, 3))
```

**OUTPUT**

```text
[array([0, 1]), array([2, 3]), array([4, 5])]
```

```python
m = np.arange(6).reshape(2, 3)
print(np.hsplit(m, 3))
```

**OUTPUT**

```text
[array([[0],
       [3]]), array([[1],
       [4]]), array([[2],
       [5]])]
```

### Combining summary

| Task | Code |
|---|---|
| Join 1D arrays | `np.concatenate((a, b))` |
| Add rows | `np.concatenate((A, B), axis=0)` |
| Add columns | `np.concatenate((A, B), axis=1)` |
| Stack into a new dimension | `np.stack((a, b))` |
| Stack rows | `np.vstack((a, b))` |
| Stack side by side | `np.hstack((a, b))` |
| Stack as columns | `np.column_stack((a, b))` |
| Split into equal parts | `np.split(arr, 3)` |
| Split columns | `np.hsplit(m, 3)` |
| Split rows | `np.vsplit(m, 3)` |

**Mental model:**

```text
concatenate → joins along an existing dimension
stack       → creates a new dimension
```

---

## 15. Aggregation & Statistics

Aggregation reduces many values to a summary value.

```python
import numpy as np

arr = np.array([10, 20, 30, 40, 50])
```

### 15.1 `sum()` — total

```python
print(np.sum(arr))
print(arr.sum())
```

**OUTPUT**

```text
150
150
```

### 15.2 `mean()` — average

```python
print(np.mean(arr))
```

**OUTPUT**

```text
30.0
```

### 15.3 `median()` — middle value after sorting

```python
print(np.median(arr))
print(np.median(np.array([10, 20, 100])))
```

**OUTPUT**

```text
30.0
20.0
```

### 15.4 `std()` — standard deviation

```python
print(np.std(arr))
print(np.std(arr, ddof=1))
```

**OUTPUT**

```text
14.142135623730951
15.811388300841896
```

| `ddof` | Meaning |
|---|---|
| `0` (default) | Population standard deviation |
| `1` | Sample standard deviation |

Think of standard deviation as: **how much do the values vary around the mean?**

### 15.5 `var()` — variance

```python
print(np.var(arr))
```

**OUTPUT**

```text
200.0
```

### 15.6 `min()` and `max()`

```python
print(np.min(arr))
print(np.max(arr))
```

**OUTPUT**

```text
10
50
```

### 15.7 `argmin()` and `argmax()` — positions of extremes

```python
print(np.argmin(arr))
print(np.argmax(arr))
```

**OUTPUT**

```text
0
4
```

> `min`/`max` return the **value**; `argmin`/`argmax` return the **index**.

### 15.8 `cumsum()` — running total

```python
print(np.cumsum(arr))
```

**OUTPUT**

```text
[ 10  30  60 100 150]
```

### 15.9 `percentile()`

```python
print(np.percentile(arr, 50))
```

**OUTPUT**

```text
30.0
```

### 15.10 `any()`, `all()`, `count_nonzero()`

```python
print(np.any(arr > 40))
print(np.all(arr > 5))
print(np.count_nonzero(arr > 25))
```

**OUTPUT**

```text
True
True
3
```

### 15.11 Ignoring `nan`

```python
arr_nan = np.array([1.0, np.nan, 3.0])
print(np.nanmean(arr_nan))
```

**OUTPUT**

```text
2.0
```

### 15.12 Axis in aggregation

```python
m = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

print(np.sum(m, axis=0))    # per column
print(np.sum(m, axis=1))    # per row
```

**OUTPUT**

```text
[50 70 90]
[ 60 150]
```

### Aggregation summary

| Function | Returns |
|---|---|
| `np.sum(a)` | Total |
| `np.mean(a)` | Average |
| `np.median(a)` | Middle value |
| `np.std(a)` | Standard deviation |
| `np.var(a)` | Variance |
| `np.min(a)` / `np.max(a)` | Smallest / largest value |
| `np.argmin(a)` / `np.argmax(a)` | Index of smallest / largest |
| `np.cumsum(a)` | Running total |
| `np.percentile(a, p)` | p-th percentile |
| `np.any(a)` | True if any element is True |
| `np.all(a)` | True if all elements are True |
| `np.count_nonzero(a)` | Count of non-zero elements |
| `np.nanmean(a)` | Mean ignoring `nan` |

**Typical meanings in data analysis:**

```text
sum    → total sales
mean   → average sales
median → middle salary (robust to outliers)
min    → lowest price
max    → highest price
std    → variability / consistency
```

> ⚠️ `np.mean` of an integer array returns a float. Use `np.nanmean` when your data contains `nan`.
> ⚠️ `std` with `ddof=1` is the sample standard deviation; the default `ddof=0` is the population version.

---

## 16. Understanding axis

`axis` tells NumPy **which dimension to collapse**.

```text
np.function(array, axis=value)
```

| Value | Effect on a 2D array | Result shape |
|---|---|---|
| `axis=None` | Use all elements together | one number |
| `axis=0` | Collapse rows → calculate **down each column** | one value per column |
| `axis=1` | Collapse columns → calculate **across each row** | one value per row |
| `axis=2` | Third dimension (3D arrays) | depends on shape |

### 16.1 The 2D picture

```python
import numpy as np

arr = np.array([
    [10, 20, 30],
    [40, 50, 60]
])
```

```text
            columns
            ↓ ↓ ↓
           0  1  2
row 0   [ 10 20 30 ]
row 1   [ 40 50 60 ]
```

```text
axis=0 → operate down the rows (combine rows)
axis=1 → operate across the columns (combine columns)
```

### 16.2 Sum with `axis=0`

```python
print(np.sum(arr, axis=0))
```

**OUTPUT**

```text
[50 70 90]
```

Calculation:

```text
10 + 40 = 50
20 + 50 = 70
30 + 60 = 90
```

So `axis=0` gives **column-wise** results.

### 16.3 Sum with `axis=1`

```python
print(np.sum(arr, axis=1))
```

**OUTPUT**

```text
[ 60 150]
```

Calculation:

```text
10 + 20 + 30 = 60
40 + 50 + 60 = 150
```

So `axis=1` gives **row-wise** results.

### 16.4 Mean and max with axis

```python
print(np.mean(arr, axis=0))
print(np.mean(arr, axis=1))
print(np.max(arr, axis=0))
```

**OUTPUT**

```text
[25. 35. 45.]
[20. 50.]
[40 50 60]
```

### 16.5 The mental model

For a 2D array:

```text
axis=0 → collapse rows    → result for each column
axis=1 → collapse columns → result for each row
```

Another way to say it: **the axis you name is the dimension that disappears.**

```text
(2, 3) summed with axis=0 → (3,)
(2, 3) summed with axis=1 → (2,)
```

### 16.6 `keepdims=True`

Keep the collapsed dimension as size 1 — useful for broadcasting:

```python
m = np.array([
    [10, 20, 30],
    [40, 50, 60]
])

print(np.sum(m, axis=1, keepdims=True))
```

**OUTPUT**

```text
[[ 60]
 [150]]
```

Shape is `(2, 1)` instead of `(2,)`, so it lines up with a `(2, 3)` array.

### 16.7 Axis in 3D

```python
arr3 = np.array([
    [[1, 2, 3], [4, 5, 6]],
    [[7, 8, 9], [10, 11, 12]]
])

print(arr3.shape)
print(np.sum(arr3, axis=0))
```

**OUTPUT**

```text
(2, 2, 3)
[[ 8 10 12]
 [14 16 18]]
```

- `axis=0` collapses the **blocks**
- `axis=1` collapses the **rows within each block**
- `axis=2` collapses the **columns**

### 16.8 Practical example

Rows = students, columns = subjects:

```text
             Math  English  Science
Student 1      80     70       90
Student 2      60     75       85
```

```python
data = np.array([
    [80, 70, 90],
    [60, 75, 85]
])

print(np.mean(data, axis=1))   # each student's average
print(np.mean(data, axis=0))   # each subject's average
```

**OUTPUT**

```text
[80.         73.33333333]
[70.  72.5 87.5]
```

> ⚠️ Don't memorize `axis=0` / `axis=1` blindly. Say out loud which dimension should disappear, then check the result's shape.

---

## 17. Working with 2D Arrays

2D arrays are the workhorse of tabular numerical data.

```python
import numpy as np

marks = np.array([
    [80, 75, 90],
    [60, 85, 70],
    [90, 95, 85]
])

print(marks)
```

**OUTPUT**

```text
[[80 75 90]
 [60 85 70]
 [90 95 85]]
```

Suppose columns represent:

```text
Math  English  Science
```

### 17.1 Average of each student (row-wise)

```python
student_average = np.mean(marks, axis=1)
print(student_average)
```

**OUTPUT**

```text
[81.66666667 71.66666667 90.        ]
```

### 17.2 Average of each subject (column-wise)

```python
subject_average = np.mean(marks, axis=0)
print(subject_average)
```

**OUTPUT**

```text
[76.66666667 85.         81.66666667]
```

### 17.3 Highest mark in each subject

```python
highest = np.max(marks, axis=0)
print(highest)
```

**OUTPUT**

```text
[90 95 90]
```

### 17.4 Selecting and filtering rows

```python
print(marks[0])                    # first student's marks
print(marks[:, 0])                 # all Math marks
print(marks[marks > 85])           # all marks above 85
```

**OUTPUT**

```text
[80 75 90]
[80 60 90]
[90 90 95]
```

### 17.5 A compact student report

```python
for i, avg in enumerate(student_average):
    print(f"Student {i + 1}: average = {avg:.2f}")
```

**OUTPUT**

```text
Student 1: average = 81.67
Student 2: average = 71.67
Student 3: average = 90.00
```

**When to use 2D arrays:**

- Tabular numerical data
- Matrices
- Student marks
- Sales tables
- Feature datasets
- Images (grayscale)

---

## 18. Working with 3D Arrays

A 3D array can be thought of as a **collection of 2D arrays** (blocks/tables).

```python
import numpy as np

arr = np.array([
    [
        [1, 2, 3],
        [4, 5, 6]
    ],
    [
        [7, 8, 9],
        [10, 11, 12]
    ]
])

print(arr)
```

**OUTPUT**

```text
[[[ 1  2  3]
  [ 4  5  6]]

 [[ 7  8  9]
  [10 11 12]]]
```

### 18.1 Properties

```python
print(arr.shape)
print(arr.ndim)
print(arr.size)
```

**OUTPUT**

```text
(2, 2, 3)
3
12
```

Interpretation:

```text
2 blocks
2 rows per block
3 columns per row
```

As two tables:

```text
Block 1:          Block 2:
1  2  3           7  8  9
4  5  6          10 11 12
```

### 18.2 Indexing a 3D array

```python
print(arr[0, 1, 2])
print(arr[1])
```

**OUTPUT**

```text
6
[[ 7  8  9]
 [10 11 12]]
```

The three indices mean:

```text
block
row
column
```

### 18.3 Aggregating over an axis

```python
print(np.sum(arr, axis=0))
```

**OUTPUT**

```text
[[ 8 10 12]
 [14 16 18]]
```

Each position is the sum of the two blocks:

```text
1+7=8    2+8=10   3+9=12
4+10=14  5+11=16  6+12=18
```

**When to use 3D arrays:**

- Multiple images (height × width × channels)
- RGB image representations
- Video-like data (frames × height × width)
- Collections of tables
- Time-series data with multiple dimensions

---

## 19. Linear Algebra Basics

NumPy supports basic linear algebra without advanced mathematics.

### 19.1 Dot product

```text
np.dot(a, b)
a @ b
```

For two 1D arrays, the dot product multiplies matching elements and adds them.

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print(np.dot(a, b))
print(a @ b)
```

**OUTPUT**

```text
32
32
```

Calculation:

```text
1×4 + 2×5 + 3×6 = 4 + 10 + 18 = 32
```

**When to use dot products:**

- Machine learning
- Statistics
- Vector calculations
- Similarity calculations
- Linear algebra

### 19.2 Matrix multiplication

```text
np.matmul(a, b)
a @ b
```

For `A` of shape `(2, 3)` and `B` of shape `(3, 4)`, the result has shape `(2, 4)`.

```python
A = np.array([
    [1, 2],
    [3, 4]
])
B = np.array([
    [5, 6],
    [7, 8]
])

print(A @ B)
print(np.matmul(A, B))
```

**OUTPUT**

```text
[[19 22]
 [43 50]]
[[19 22]
 [43 50]]
```

### 19.3 `*` vs `@` — the critical distinction

```python
print(A * B)
```

**OUTPUT**

```text
[[ 5 12]
 [21 32]]
```

```python
print(A @ B)
```

**OUTPUT**

```text
[[19 22]
 [43 50]]
```

| Operator | Meaning |
|---|---|
| `A * B` | **Element-wise** multiplication |
| `A @ B` | **Matrix** multiplication |

> ⚠️ `*` does not perform matrix multiplication. Use `@` (or `np.matmul` / `np.dot`) when you mean the matrix product.

### 19.4 Transpose

```python
print(A.T)
```

**OUTPUT**

```text
[[1 3]
 [2 4]]
```

### 19.5 Inverse and determinant

```python
print(np.linalg.inv(A))
print(np.linalg.det(A))
```

**OUTPUT**

```text
[[-2.   1. ]
 [ 1.5 -0.5]]
-2.0000000000000004
```

> The tiny floating-point error (`-2.0000000000000004` instead of `-2`) is normal.

### 19.6 Solving a linear system

```python
A = np.array([[3.0, 1.0], [1.0, 2.0]])
b = np.array([9.0, 8.0])

print(np.linalg.solve(A, b))
```

**OUTPUT**

```text
[2. 3.]
```

This solves:

```text
3x + 1y = 9
1x + 2y = 8
→ x = 2, y = 3
```

### 19.7 Norm and trace

```python
print(np.linalg.norm(np.array([3.0, 4.0])))
print(np.trace(np.array([[1, 2], [3, 4]])))
```

**OUTPUT**

```text
5.0
5
```

### 19.8 Identity check

```python
print(np.eye(2, dtype=int) @ A)
```

**OUTPUT**

```text
[[1 2]
 [3 4]]
```

Multiplying by the identity matrix leaves the matrix unchanged.

### Linear algebra summary

| Task | Code |
|---|---|
| Dot product of vectors | `np.dot(a, b)` or `a @ b` |
| Matrix product | `A @ B` |
| Element-wise product | `A * B` |
| Transpose | `A.T` |
| Inverse | `np.linalg.inv(A)` |
| Determinant | `np.linalg.det(A)` |
| Solve `Ax = b` | `np.linalg.solve(A, b)` |
| Euclidean norm | `np.linalg.norm(v)` |
| Trace | `np.trace(A)` |
| Identity | `np.eye(n)` |

---

## 20. Saving & Loading Arrays

### 20.1 `np.save()` and `np.load()` — one array, binary

```text
np.save(file, arr)
np.load(file)
```

```python
import numpy as np

arr = np.array([10, 20, 30, 40])
np.save("numbers.npy", arr)

loaded = np.load("numbers.npy")
print(loaded)
```

**OUTPUT**

```text
[10 20 30 40]
```

- `.npy` is added automatically if you omit it.
- Binary format preserves `shape` and `dtype` exactly.

### 20.2 `np.savez()` — several arrays in one file

```text
np.savez(file, name1=array1, name2=array2, ...)
```

```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

np.savez("data.npz", first=a, second=b)

data = np.load("data.npz")
print(data["first"])
print(data["second"])
```

**OUTPUT**

```text
[1 2 3]
[4 5 6]
```

> `np.load()` on a `.npz` returns a dictionary-like object. Access arrays by the names you gave them.
> `np.savez_compressed()` works the same way but compresses the file (slower to write, smaller on disk).

### 20.3 `np.savetxt()` and `np.loadtxt()` — human-readable text

```python
arr = np.array([10, 20, 30, 40])
np.savetxt("numbers.txt", arr, fmt="%d")

print(np.loadtxt("numbers.txt", dtype=int))
```

**OUTPUT**

```text
[10 20 30 40]
```

### File I/O summary

| Task | Code | Format |
|---|---|---|
| Save one array | `np.save("a.npy", arr)` | Binary `.npy` |
| Load one array | `np.load("a.npy")` | Binary `.npy` |
| Save several arrays | `np.savez("a.npz", x=x, y=y)` | Binary `.npz` |
| Load several arrays | `np.load("a.npz")["x"]` | Binary `.npz` |
| Save compressed | `np.savez_compressed(...)` | Binary `.npz` |
| Save as text | `np.savetxt("a.txt", arr, fmt="%d")` | Text |
| Load text | `np.loadtxt("a.txt", dtype=int)` | Text |

**When to use file I/O:**

- Saving processed numerical data
- Reusing arrays later
- Avoiding repeated calculations
- Storing intermediate results
- Exchanging data with other programs (text formats)

> ⚠️ `.npy`/`.npz` are the safest choice for NumPy data — they preserve shape and dtype.
> ⚠️ Text files lose dtype information; you must specify or infer it when loading.

---

## 21. Common Data Manipulation Patterns

NumPy becomes especially powerful when you combine its features.

### Pattern 1 — Filter values

```python
import numpy as np

sales = np.array([100, 250, 80, 400, 150])
high_sales = sales[sales > 200]
print(high_sales)
```

**OUTPUT**

```text
[250 400]
```

### Pattern 2 — Replace values

```python
prices = np.array([100, 200, 300, 400])
prices[prices > 250] = 0
print(prices)
```

**OUTPUT**

```text
[100 200   0   0]
```

### Pattern 3 — Normalize by the maximum

```python
scores = np.array([20, 40, 60, 80, 100])
normalized = scores / np.max(scores)
print(normalized)
```

**OUTPUT**

```text
[0.2 0.4 0.6 0.8 1. ]
```

This converts values to the range `0`–`1`.

### Pattern 4 — Calculate percentage

```python
sales = np.array([100, 200, 300])
percentage = sales / np.sum(sales) * 100
print(percentage)
```

**OUTPUT**

```text
[16.66666667 33.33333333 50.        ]
```

### Pattern 5 — Find positions matching a condition

```python
arr = np.array([10, 25, 30, 15, 40])
positions = np.where(arr > 20)
print(positions)
```

**OUTPUT**

```text
(array([1, 2, 4]),)
```

Values greater than `20` are at indices `1, 2, 4`.

### Pattern 6 — Conditional replacement with `np.where`

```python
print(np.where(arr > 20, 1, 0))
```

**OUTPUT**

```text
[0 1 1 0 1]
```

```text
condition True  → 1
condition False → 0
```

### Pattern 7 — Sort values

```python
arr = np.array([3, 1, 2, 5, 4])

print(np.sort(arr))
print(np.sort(arr)[::-1])
```

**OUTPUT**

```text
[1 2 3 4 5]
[5 4 3 2 1]
```

### Pattern 8 — Get sorting order with `argsort`

```python
arr = np.array([3, 1, 2, 5, 4])

print(np.argsort(arr))
print(arr[np.argsort(arr)])
```

**OUTPUT**

```text
[1 2 0 4 3]
[1 2 3 4 5]
```

### Pattern 9 — Unique values and counts

```python
arr = np.array([3, 1, 3, 2, 1])

print(np.unique(arr))
print(np.unique(arr, return_counts=True))
```

**OUTPUT**

```text
[1 2 3]
(array([1, 2, 3]), array([2, 1, 2]))
```

### Pattern 10 — Clip values to a valid range

```python
image = np.array([
    [0, 50, 100],
    [150, 200, 255],
    [100, 50, 0]
])

print(np.clip(image + 50, 0, 255))
```

**OUTPUT**

```text
[[ 50 100 150]
 [200 250 255]
 [150 100  50]]
```

### Pattern 11 — Sort each row / column

```python
m = np.array([
    [3, 1],
    [2, 4]
])

print(np.sort(m, axis=0))
print(np.sort(m, axis=1))
```

**OUTPUT**

```text
[[2 1]
 [3 4]]
[[1 3]
 [2 4]]
```

### Pattern summary

| Pattern | Code |
|---|---|
| Filter | `arr[arr > 200]` |
| Replace | `arr[arr > 250] = 0` |
| Normalize | `arr / np.max(arr)` |
| Percentages | `arr / np.sum(arr) * 100` |
| Positions | `np.where(arr > 20)` |
| Conditional choice | `np.where(cond, a, b)` |
| Sort | `np.sort(arr)` |
| Sort order | `np.argsort(arr)` |
| Unique | `np.unique(arr)` |
| Clip | `np.clip(arr, lo, hi)` |
| Column sort | `np.sort(m, axis=0)` |
| Row sort | `np.sort(m, axis=1)` |

---

## 22. Practical Examples

### 22.1 Example 1 — Student marks

Suppose we have:

```text
             Math  English  Science
Student 1      80     70       90
Student 2      60     85       75
Student 3      90     95       88
```

```python
import numpy as np

marks = np.array([
    [80, 70, 90],
    [60, 85, 75],
    [90, 95, 88]
])

print(marks)
```

**OUTPUT**

```text
[[80 70 90]
 [60 85 75]
 [90 95 88]]
```

**Average score per student:**

```python
student_avg = np.mean(marks, axis=1)
print(student_avg)
```

**OUTPUT**

```text
[80.         73.33333333 91.        ]
```

**Highest score in each subject:**

```python
subject_max = np.max(marks, axis=0)
print(subject_max)
```

**OUTPUT**

```text
[90 95 90]
```

**Students whose average is above 80:**

```python
print(student_avg[student_avg > 80])
```

**OUTPUT**

```text
[91.]
```

**Why NumPy is useful here:** instead of writing loops for every calculation, NumPy operates across whole arrays.

### 22.2 Example 2 — Sales data

Daily sales for two products:

```python
sales = np.array([
    [100, 120, 130, 110],
    [200, 180, 220, 250]
])

print(sales)
```

**OUTPUT**

```text
[[100 120 130 110]
 [200 180 220 250]]
```

```text
Row 0 → Product A
Row 1 → Product B
```

**Total sales for each product:**

```python
total = np.sum(sales, axis=1)
print(total)
```

**OUTPUT**

```text
[460 850]
```

**Average daily sales:**

```python
average = np.mean(sales, axis=1)
print(average)
```

**OUTPUT**

```text
[115.  212.5]
```

**Sales greater than 200:**

```python
print(sales[sales > 200])
```

**OUTPUT**

```text
[220 250]
```

**Increase every sale by 10%:**

```python
new_sales = sales * 1.10
print(new_sales)
```

**OUTPUT**

```text
[[110. 132. 143. 121.]
 [220. 198. 242. 275.]]
```

This is broadcasting + vectorized arithmetic in action.

### 22.3 Example 3 — Image data

A grayscale image can be represented as a 2D array of pixel intensities.

```python
image = np.array([
    [0, 50, 100],
    [150, 200, 255],
    [100, 50, 0]
])

print(image)
```

**OUTPUT**

```text
[[  0  50 100]
 [150 200 255]
 [100  50   0]]
```

Intensity convention:

```text
0   → dark
255 → bright
```

**Increase brightness by 50:**

```python
brighter = image + 50
print(brighter)
```

**OUTPUT**

```text
[[ 50 100 150]
 [200 250 305]
 [150 100  50]]
```

There is a problem: pixel values should stay within `0`–`255`. Use `np.clip()`:

```python
brighter = np.clip(image + 50, 0, 255)
print(brighter)
```

**OUTPUT**

```text
[[ 50 100 150]
 [200 250 255]
 [150 100  50]]
```

`np.clip()` keeps values inside the allowed range.

**Why this matters:** real images contain enormous numbers of pixel values. NumPy lets you manipulate all of them as one array — no per-pixel loop.

### 22.4 Example 4 — Simple data cleaning

Suppose sensor data contains an invalid value:

```python
temperature = np.array([25, 27, 26, -999, 28, 30])
print(temperature)
```

**OUTPUT**

```text
[  25   27   26 -999   28   30]
```

Suppose `-999` represents missing/invalid data.

**Find valid values:**

```python
valid = temperature[temperature != -999]
print(valid)
```

**OUTPUT**

```text
[25 27 26 28 30]
```

**Calculate the average:**

```python
average = np.mean(valid)
print(average)
```

**OUTPUT**

```text
27.2
```

**Why this pattern matters:** real datasets often contain:

- Invalid values
- Missing values
- Outliers
- Values outside expected ranges

Boolean indexing is one of the simplest tools for handling these situations.

### 22.5 Example 5 — A full mini-report

```python
import numpy as np

sales = np.array([
    [100, 150, 200],
    [120, 180, 220],
    [90, 160, 250]
])

print("Shape:", sales.shape)
print("Total:", np.sum(sales))
print("Average:", np.mean(sales))
print("Product totals:", np.sum(sales, axis=1))
print("Sales above 180:", sales[sales > 180])
print("Normalized:")
print(sales / np.max(sales))
```

**OUTPUT**

```text
Shape: (3, 3)
Total: 1470
Average: 163.33333333333334
Product totals: [450 520 500]
Sales above 180: [200 220 250]
Normalized:
[[0.4  0.6  0.8 ]
 [0.48 0.72 0.88]
 [0.36 0.64 1.  ]]
```

This combines shape, aggregation, axis, filtering, normalization, and broadcasting in one small workflow.

---

## 23. A Simple Mental Model

When you see a NumPy problem, think in this order:

### Step 1 — What is the data?

```python
arr = np.array(...)
```

### Step 2 — What is its shape?

```python
arr.shape
```

### Step 3 — How many dimensions?

```python
arr.ndim
```

### Step 4 — Do I need specific elements?

```python
arr[index]
arr[row, column]
```

### Step 5 — Do I need a subset?

```python
arr[start:stop]
```

### Step 6 — Do I need filtering?

```python
arr[arr > value]
```

### Step 7 — Do I need calculations?

```python
np.sum(arr)
np.mean(arr)
np.min(arr)
np.max(arr)
np.std(arr)
```

### Step 8 — Do I need to change the shape?

```python
arr.reshape(...)
arr.flatten()
arr.T
```

### Step 9 — Do I need to combine arrays?

```python
np.concatenate(...)
np.stack(...)
```

### Step 10 — Am I working across rows or columns?

```python
axis=0
axis=1
```

This thought process solves a large percentage of beginner and intermediate NumPy problems.

### The learning ladder

```text
array
  ↓
shape
  ↓
indexing / slicing
  ↓
filtering
  ↓
arithmetic
  ↓
broadcasting
  ↓
aggregation
  ↓
axis
  ↓
reshaping
  ↓
real-world data manipulation
```

---

## 24. Common Beginner Mistakes

### Mistake 1 — Forgetting that indexing starts at 0

```python
arr = np.array([10, 20, 30])
print(arr[0])
```

**OUTPUT**

```text
10
```

Not `20`.

### Mistake 2 — Forgetting that the slice stop is excluded

```python
arr = np.array([10, 20, 30, 40])
print(arr[1:3])
```

**OUTPUT**

```text
[20 30]
```

Index `3` is not included.

### Mistake 3 — Using `and` / `or` instead of `&` / `|`

Incorrect:

```python
arr = np.array([10, 20, 30, 40])
arr[(arr > 10) and (arr < 30)]
```

**OUTPUT** (error)

```text
ValueError: The truth value of an array with more than one element is ambiguous. Use a.any() or a.all()
```

Correct:

```python
arr = np.array([10, 20, 30, 40])
print(arr[(arr > 10) & (arr < 30)])
```

**OUTPUT**

```text
[20]
```

### Mistake 4 — Confusing `*` and `@`

```python
A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

print(A * B)   # element-wise
print(A @ B)   # matrix product
```

**OUTPUT**

```text
[[ 5 12]
 [21 32]]
[[19 22]
 [43 50]]
```

### Mistake 5 — Reshaping to an incompatible size

This works:

```python
arr = np.array([1, 2, 3, 4, 5, 6])
print(arr.reshape(2, 3))
```

**OUTPUT**

```text
[[1 2 3]
 [4 5 6]]
```

This does not:

```python
arr.reshape(4, 2)
```

**OUTPUT** (error)

```text
ValueError: cannot reshape array of size 6 into shape (4,2)
```

Because `6 ≠ 4 × 2`.

### Mistake 6 — Getting confused by axis

```python
arr = np.array([
    [10, 20],
    [30, 40]
])

print(np.sum(arr, axis=0))
print(np.sum(arr, axis=1))
```

**OUTPUT**

```text
[40 60]
[30 70]
```

- `axis=0` → `10+30`, `20+40`
- `axis=1` → `10+20`, `30+40`

### Mistake 7 — Expecting float-to-int casting to round

```python
print(np.array([1.9, 2.1, 3.7], dtype=int))
```

**OUTPUT**

```text
[1 2 3]
```

Casting truncates. Use `np.round()` first if you want rounding.

### Mistake 8 — Modifying a slice and being surprised

```python
a = np.array([1, 2, 3, 4])
view = a[1:3]
view[0] = 99
print(a)
```

**OUTPUT**

```text
[ 1 99  3  4]
```

Slices are views. Use `.copy()` for independence.

### Mistake 9 — Broadcasting incompatible shapes

```python
arr = np.array([[10, 20, 30], [40, 50, 60]])
arr + np.array([1, 2])
```

**OUTPUT** (error)

```text
ValueError: operands could not be broadcast together with shapes (2,3) (2,)
```

### Mistake 10 — Assuming `np.empty()` is zero-filled

```python
arr = np.empty((2, 2))
```

**OUTPUT** (varies — uninitialized memory)

```text
arbitrary values
```

Use `np.zeros()` unless you will overwrite every element.

### Mistake checklist

| # | Mistake | Fix |
|---|---|---|
| 1 | Indexing from 1 | Start at `0` |
| 2 | Including the stop | Remember `stop` is excluded |
| 3 | `and` / `or` | Use `&` / `\|` with parentheses |
| 4 | `*` for matrix product | Use `@` |
| 5 | Bad reshape size | Match total element count |
| 6 | Guessing axis | Check which dimension disappears |
| 7 | Float → int rounds | It truncates; use `round` |
| 8 | Slice modifies original | Use `.copy()` |
| 9 | Shape mismatch | Align shapes from the right |
| 10 | `empty` is zeros | Use `zeros` |

---

## 25. NumPy vs Loops

A common reason NumPy feels different is that you often **do not need explicit loops**.

### With a loop

```python
numbers = [10, 20, 30, 40]

result = []
for number in numbers:
    result.append(number * 2)

print(result)
```

**OUTPUT**

```text
[20, 40, 60, 80]
```

### With NumPy

```python
import numpy as np

numbers = np.array([10, 20, 30, 40])
result = numbers * 2
print(result)
```

**OUTPUT**

```text
[20 40 60 80]
```

The NumPy version expresses the mathematical operation directly. This style is called a **vectorized operation**.

### Why vectorization is faster

| Reason | Explanation |
|---|---|
| C loops | Operations run in compiled code, not Python bytecode |
| No per-element type checks | All elements share one `dtype` |
| Contiguous memory | Better CPU cache behavior |
| Fewer Python objects | No boxing/unboxing of numbers |
| Specialized kernels | NumPy/SIMD can process multiple values at once |

### Example timing

On our machine, doubling 100,000 numbers (20 repetitions):

```text
Python loop:   ~0.247 s
NumPy version: ~0.008 s
```

**Example output** — exact timings vary by machine.

```python
import timeit

setup = "import numpy as np\ndata = np.arange(100000)"

t_loop = timeit.timeit(
    "out = []\nfor x in data:\n    out.append(x * 2)",
    setup=setup + "\ndata = data.tolist()",
    number=20
)

t_vec = timeit.timeit(
    "out = data * 2",
    setup=setup,
    number=20
)

print(round(t_loop, 4), round(t_vec, 4))
```

**Example OUTPUT**

```text
0.2468 0.0081
```

> The exact numbers depend on hardware and current system load. The important point is the **order of magnitude**.

### The beginner takeaway

Instead of manually processing every value one by one, NumPy lets you describe an operation on the **whole array**.

```text
Loop mindset:      "for each value, do this"
NumPy mindset:     "apply this operation to the array"
```

---

## 26. Performance Tips

| Tip | Better | Avoid |
|---|---|---|
| Vectorize | `arr * 2` | `for x in arr: x * 2` |
| Preallocate | `out = np.empty(n)` then fill | Growing a list in a loop |
| Use views | `arr[1:3]` | Unnecessary `.copy()` |
| Keep one dtype | `np.array([1, 2, 3], dtype=np.int32)` | Mixed types that upcast |
| Use in-place ops | `arr += 1` | `arr = arr + 1` (extra allocation) |
| Use built-ins | `np.sum(arr)` | Python `sum(arr)` |
| Use `np.where` | `np.where(cond, a, b)` | Python loop with `if` |
| Use broadcasting | `arr + row_vector` | Nested loops over rows/columns |
| Choose the right dtype | `int32` / `float32` when precision allows | Always `float64` for huge data |
| Avoid `np.vectorize` for speed | True vectorized ufuncs | `np.vectorize` (convenience only) |

### Memory rule of thumb

```text
float64 = 8 bytes per element
int32   = 4 bytes per element
bool    = 1 byte per element
```

A `(1000, 1000)` float64 array is `1,000,000 × 8 = 8,000,000` bytes ≈ **8 MB**.

```python
arr = np.zeros((1000, 1000))
print(arr.nbytes)
```

**OUTPUT**

```text
8000000
```

### Vectorization checklist

- Can this be written as array arithmetic? → do it
- Can a loop be replaced by `axis=` aggregation? → do it
- Can a condition be replaced by Boolean indexing? → do it
- Can a row/column adjustment use broadcasting? → do it
- Are you copying when a view would do? → remove the copy

---

## 27. Master Cheat Sheet Table

### 27.1 Creation

| Task | Code | Result |
|---|---|---|
| Import | `import numpy as np` | — |
| From list | `np.array([1, 2, 3])` | `[1 2 3]` |
| 2D from nested list | `np.array([[1, 2], [3, 4]])` | 2×2 |
| Specify dtype | `np.array([1, 2], dtype=float)` | `[1. 2.]` |
| Convert dtype | `arr.astype(int)` | cast |
| Zeros | `np.zeros((2, 3))` | 2×3 zeros |
| Ones | `np.ones((2, 3))` | 2×3 ones |
| Constant | `np.full((2, 3), 7)` | 2×3 sevens |
| Empty | `np.empty((2, 2))` | uninitialized |
| Like another array | `np.zeros_like(a)` | same shape/dtype |
| Range with step | `np.arange(0, 10, 2)` | `[0 2 4 6 8]` |
| Range with count | `np.linspace(0, 10, 5)` | `[0. 2.5 5. 7.5 10.]` |
| Identity | `np.eye(3)` | 3×3 identity |
| Diagonal | `np.diag([1, 2, 3])` | diagonal matrix |
| Repeat | `np.repeat([1, 2], 3)` | `[1 1 1 2 2 2]` |
| Tile | `np.tile([1, 2], 3)` | `[1 2 1 2 1 2]` |
| Uniform floats | `np.random.random(5)` | 5 floats |
| Uniform ints | `np.random.randint(1, 10, 5)` | 5 ints |
| Modern RNG | `np.random.default_rng(42)` | generator |
| Normal values | `rng.normal(0, 1, 5)` | 5 floats |
| Random choice | `rng.choice([1, 2, 3], 2)` | 2 picks |

### 27.2 Inspection

| Task | Code | Example |
|---|---|---|
| Shape | `arr.shape` | `(2, 3)` |
| Dimensions | `arr.ndim` | `2` |
| Total elements | `arr.size` | `6` |
| Data type | `arr.dtype` | `int64` |
| Bytes per element | `arr.itemsize` | `8` |
| Total bytes | `arr.nbytes` | `48` |
| Transpose view | `arr.T` | `(3, 2)` |
| Is array? | `isinstance(arr, np.ndarray)` | `True` |
| Equality | `np.array_equal(a, b)` | `True` |
| Approx equality | `np.allclose(a, b)` | `True` |
| Any true | `np.any(arr > 0)` | `True` |
| All true | `np.all(arr > 0)` | `True` |
| Count non-zero | `np.count_nonzero(arr)` | integer |

### 27.3 Indexing & slicing

| Task | Code |
|---|---|
| First element | `arr[0]` |
| Last element | `arr[-1]` |
| Element at row/col | `arr[0, 1]` |
| Whole row | `arr[0]` or `arr[0, :]` |
| Whole column | `arr[:, 1]` |
| Slice | `arr[1:4]` |
| From index to end | `arr[2:]` |
| Up to index | `arr[:3]` |
| Every second | `arr[::2]` |
| Reverse | `arr[::-1]` |
| Sub-matrix | `m[0:2, 1:3]` |
| Several positions | `arr[[0, 2, 4]]` |
| Several rows | `m[[0, 2]]` |
| Paired positions | `m[[0, 1], [0, 2]]` |
| Row/column grid | `m[np.ix_([0, 2], [0, 1])]` |
| Filter | `arr[arr > 20]` |
| AND filter | `arr[(arr > 10) & (arr < 40)]` |
| OR filter | `arr[(arr < 20) \| (arr > 40)]` |
| NOT filter | `arr[~(arr > 20)]` |
| Positions | `np.where(arr > 20)` |
| Conditional values | `np.where(arr > 20, 1, 0)` |

### 27.4 Mutation

| Task | Code |
|---|---|
| Change one | `arr[1] = 99` |
| Change slice | `arr[1:3] = 0` |
| Change by condition | `arr[arr > 25] = 100` |
| Change selected positions | `arr[[0, 2]] = 0` |
| In-place add | `arr += 5` |
| In-place multiply | `arr *= 2` |
| Clip | `arr = np.clip(arr, 0, 255)` |

### 27.5 Arithmetic & math

| Task | Code | Example |
|---|---|---|
| Add scalar | `arr + 10` | `[20 30 40]` |
| Subtract scalar | `arr - 10` | `[0 10 20]` |
| Multiply scalar | `arr * 2` | `[20 40 60]` |
| Divide | `arr / 10` | `[1. 2. 3.]` |
| Floor divide | `arr // 4` | `[2 5 7]` |
| Remainder | `arr % 3` | `[1 2 0]` |
| Power | `arr ** 2` | `[100 400 900]` |
| Square root | `np.sqrt(arr)` | `[2. 3. 4. 5.]` |
| Square | `np.square(arr)` | `[ 4 9 16]` |
| Absolute | `np.abs(arr)` | `[10 5 3 8]` |
| Round | `np.round(arr, 2)` | `[1.23 2.68 3.46]` |
| Floor | `np.floor(arr)` | `[1. 2. 3.]` |
| Ceil | `np.ceil(arr)` | `[2. 3. 4.]` |
| Exp | `np.exp(arr)` | `[1. 2.718… 7.389…]` |
| Log | `np.log(arr)` | `[0. 1. 2.]` |
| Sin | `np.sin(arr)` | `[0. 1.]` |
| Power function | `np.power(arr, 2)` | `[ 4 9 16]` |
| Clip | `np.clip(arr, 0, 5)` | `[0 0 5 5]` |
| Replace nan/inf | `np.nan_to_num(arr)` | finite |
| Detect nan | `np.isnan(arr)` | Boolean array |

### 27.6 Aggregation & statistics

| Task | Code | Example |
|---|---|---|
| Sum | `np.sum(arr)` | `150` |
| Mean | `np.mean(arr)` | `30.0` |
| Median | `np.median(arr)` | `30.0` |
| Std | `np.std(arr)` | `14.142…` |
| Sample std | `np.std(arr, ddof=1)` | `15.811…` |
| Variance | `np.var(arr)` | `200.0` |
| Minimum | `np.min(arr)` | `10` |
| Maximum | `np.max(arr)` | `50` |
| Index of min | `np.argmin(arr)` | `0` |
| Index of max | `np.argmax(arr)` | `4` |
| Running sum | `np.cumsum(arr)` | `[10 30 60 100 150]` |
| Running product | `np.cumprod(arr)` | cumulative |
| Percentile | `np.percentile(arr, 50)` | `30.0` |
| Any true | `np.any(arr > 40)` | `True` |
| All true | `np.all(arr > 5)` | `True` |
| Count non-zero | `np.count_nonzero(arr > 25)` | `3` |
| Mean ignoring nan | `np.nanmean(arr)` | float |
| Column stats | `np.sum(m, axis=0)` | per column |
| Row stats | `np.sum(m, axis=1)` | per row |
| Keep dimensions | `np.sum(m, axis=1, keepdims=True)` | `(2, 1)` |

### 27.7 Reshaping & combining

| Task | Code |
|---|---|
| Reshape | `arr.reshape(2, 3)` |
| Auto dimension | `arr.reshape(2, -1)` |
| Flatten (copy) | `arr.flatten()` |
| Flatten (view) | `arr.ravel()` |
| Transpose | `arr.T` |
| Add axis | `arr[np.newaxis, :]` |
| Column axis | `arr[:, np.newaxis]` |
| Expand dims | `np.expand_dims(arr, 0)` |
| Squeeze | `np.squeeze(arr)` |
| Concatenate | `np.concatenate((a, b))` |
| Concatenate rows | `np.concatenate((A, B), axis=0)` |
| Concatenate cols | `np.concatenate((A, B), axis=1)` |
| Stack | `np.stack((a, b))` |
| Vstack | `np.vstack((a, b))` |
| Hstack | `np.hstack((a, b))` |
| Column stack | `np.column_stack((a, b))` |
| Split | `np.split(arr, 3)` |
| Split columns | `np.hsplit(m, 3)` |
| Split rows | `np.vsplit(m, 3)` |

### 27.8 Linear algebra & file I/O

| Task | Code |
|---|---|
| Dot product | `np.dot(a, b)` / `a @ b` |
| Matrix product | `A @ B` |
| Element-wise product | `A * B` |
| Transpose | `A.T` |
| Inverse | `np.linalg.inv(A)` |
| Determinant | `np.linalg.det(A)` |
| Solve `Ax = b` | `np.linalg.solve(A, b)` |
| Norm | `np.linalg.norm(v)` |
| Trace | `np.trace(A)` |
| Identity | `np.eye(n)` |
| Save one array | `np.save("a.npy", arr)` |
| Load one array | `np.load("a.npy")` |
| Save several | `np.savez("a.npz", x=x, y=y)` |
| Load several | `np.load("a.npz")["x"]` |
| Save text | `np.savetxt("a.txt", arr, fmt="%d")` |
| Load text | `np.loadtxt("a.txt", dtype=int)` |

---

## 28. Function Index A–Z

A compact reference of the functions and attributes used in this cheatsheet.

### A–C

| Name | Purpose |
|---|---|
| `np.abs` | Absolute value |
| `np.all` | True if every element is True |
| `np.allclose` | Compare arrays with tolerance |
| `np.any` | True if any element is True |
| `np.arange` | Evenly spaced values with a step |
| `np.argmax` | Index of the maximum |
| `np.argmin` | Index of the minimum |
| `np.argsort` | Indices that would sort the array |
| `np.array` | Create an array from a list/tuple |
| `np.array_equal` | Exact equality of two arrays |
| `arr.astype` | Convert to another dtype |
| `np.ceil` | Round up |
| `np.clip` | Limit values to a range |
| `np.column_stack` | Stack 1D arrays as columns |
| `np.concatenate` | Join arrays along an axis |
| `arr.copy` | Independent copy |
| `np.count_nonzero` | Count non-zero elements |
| `np.cumprod` | Running product |
| `np.cumsum` | Running sum |

### D–N

| Name | Purpose |
|---|---|
| `np.diag` | Build/extract a diagonal |
| `np.diff` | Differences between consecutive values |
| `np.dot` | Dot product |
| `arr.dtype` | Element data type |
| `np.empty` | Uninitialized array |
| `np.empty_like` | Uninitialized array shaped like another |
| `np.exp` | eˣ |
| `np.eye` | Identity matrix |
| `arr.flatten` | Flatten to a copy |
| `np.floor` | Round down |
| `np.full` | Array filled with a constant |
| `np.full_like` | Constant array shaped like another |
| `np.hsplit` | Split along columns |
| `np.hstack` | Join horizontally |
| `np.identity` | Identity matrix |
| `np.isinf` | Detect infinity |
| `np.isnan` | Detect `nan` |
| `arr.itemsize` | Bytes per element |
| `np.ix_` | Build an open mesh for indexing |
| `np.linspace` | Evenly spaced values with a count |
| `np.load` | Load `.npy` / `.npz` |
| `np.loadtxt` | Load a text file |
| `np.log` | Natural logarithm |
| `np.log10` | Base-10 logarithm |
| `np.matmul` | Matrix product |
| `np.max` | Maximum value |
| `np.mean` | Average |
| `np.median` | Median |
| `np.min` | Minimum value |
| `np.mod` | Remainder |
| `np.nan_to_num` | Replace `nan` / `inf` with finite values |
| `np.nanmean` | Mean ignoring `nan` |
| `arr.ndim` | Number of dimensions |
| `arr.nbytes` | Total bytes |
| `np.linalg.norm` | Vector/matrix norm |

### O–Z

| Name | Purpose |
|---|---|
| `np.ones` | Array of ones |
| `np.ones_like` | Ones shaped like another array |
| `np.percentile` | Percentile value |
| `np.power` | Raise values to a power |
| `arr.ravel` | Flatten to a view when possible |
| `np.repeat` | Repeat elements |
| `arr.reshape` | Change shape |
| `np.round` | Round decimals |
| `np.save` | Save one array to `.npy` |
| `np.savetxt` | Save an array as text |
| `np.savez` | Save several arrays to `.npz` |
| `arr.shape` | Dimension sizes |
| `np.sin` | Sine |
| `arr.size` | Total element count |
| `np.linalg.solve` | Solve a linear system |
| `np.split` | Split into equal parts |
| `np.sqrt` | Square root |
| `np.square` | Square |
| `np.squeeze` | Remove size-1 axes |
| `np.stack` | Join along a new axis |
| `np.std` | Standard deviation |
| `np.sum` | Total |
| `arr.T` | Transposed view |
| `np.tile` | Repeat a whole array |
| `np.trace` | Sum of the diagonal |
| `np.transpose` | Transpose dimensions |
| `np.unique` | Unique values |
| `np.var` | Variance |
| `np.vsplit` | Split along rows |
| `np.vstack` | Join vertically |
| `np.where` | Positions or conditional choice |
| `np.zeros` | Array of zeros |
| `np.zeros_like` | Zeros shaped like another array |

### Random

| Name | Purpose |
|---|---|
| `np.random.random` | Uniform floats in `[0, 1)` |
| `np.random.randint` | Uniform integers |
| `np.random.seed` | Set the legacy seed |
| `np.random.default_rng` | Modern generator |
| `rng.random` | Uniform floats |
| `rng.integers` | Uniform integers |
| `rng.normal` | Normal values |
| `rng.choice` | Random picks |

---

## 29. Learning Checklist & Next Steps

### 29.1 The 23 must-know items

Use this as a self-test. You should be able to explain and use each one without looking it up.

- [ ] 1. `np.array()`
- [ ] 2. `shape`
- [ ] 3. `ndim`
- [ ] 4. `dtype`
- [ ] 5. `size`
- [ ] 6. Indexing
- [ ] 7. Slicing
- [ ] 8. Boolean indexing
- [ ] 9. Element-wise operations
- [ ] 10. Broadcasting
- [ ] 11. `axis`
- [ ] 12. `reshape()`
- [ ] 13. `flatten()`
- [ ] 14. `transpose()`
- [ ] 15. `concatenate()`
- [ ] 16. `stack()`
- [ ] 17. `sum()`
- [ ] 18. `mean()`
- [ ] 19. `min()` / `max()`
- [ ] 20. `std()`
- [ ] 21. `np.where()`
- [ ] 22. Dot product / matrix multiplication
- [ ] 23. Saving/loading arrays

### 29.2 Skills check

| You should be able to… | Code |
|---|---|
| Create a 1D and 2D array | `np.array(...)` |
| Inspect structure | `arr.shape`, `arr.ndim`, `arr.size`, `arr.dtype` |
| Get one element | `arr[0]`, `arr[0, 1]` |
| Get a subset | `arr[1:4]`, `m[0:2, 1:3]` |
| Filter rows/values | `arr[arr > 10]` |
| Combine conditions | `arr[(arr > 10) & (arr < 30)]` |
| Do element-wise math | `arr * 2`, `arr + 10` |
| Explain broadcasting | scalar, row, column examples |
| Aggregate over an axis | `np.mean(m, axis=1)` |
| Reshape data | `arr.reshape(2, 3)` |
| Flatten data | `arr.flatten()` |
| Transpose a matrix | `arr.T` |
| Join arrays | `np.concatenate`, `np.stack` |
| Sort and count | `np.sort`, `np.unique` |
| Do matrix math | `A @ B`, `np.dot(a, b)` |
| Save and reload | `np.save`, `np.load` |

### 29.3 What you should be comfortable writing

```python
import numpy as np

sales = np.array([
    [100, 150, 200],
    [120, 180, 220],
    [90, 160, 250]
])

print("Shape:", sales.shape)
print("Total:", np.sum(sales))
print("Average:", np.mean(sales))
print("Product totals:", np.sum(sales, axis=1))
print("Sales above 180:", sales[sales > 180])

normalized = sales / np.max(sales)
print("Normalized:")
print(normalized)
```

**OUTPUT**

```text
Shape: (3, 3)
Total: 1470
Average: 163.33333333333334
Product totals: [450 520 500]
Sales above 180: [200 220 250]
Normalized:
[[0.4  0.6  0.8 ]
 [0.48 0.72 0.88]
 [0.36 0.64 1.  ]]
```

The important part is not memorizing every function — it is understanding the ideas behind the code.

### 29.4 What to learn next

The natural progression for data science:

```text
Python basics
  ↓
Python data structures
  ↓
NumPy
  ↓
Pandas
  ↓
Data cleaning
  ↓
Data visualization
  ↓
Statistics
  ↓
SQL
  ↓
Machine Learning
```

For data-analyst work, NumPy becomes much more useful when combined with **Pandas**. A Pandas DataFrame often contains numerical columns that can be manipulated using NumPy operations.

### 29.5 Practice projects

1. **Gradebook** — build a marks matrix, compute student and subject averages, find the top student.
2. **Sales dashboard** — totals per product, best day, percentage growth, filter high-sales days.
3. **Image brightness** — load a grayscale array, add brightness, clip to `0–255`.
4. **Sensor cleaning** — replace invalid values (`-999`, `nan`) and compute clean statistics.
5. **Normalization tool** — min–max scale each column to `[0, 1]` using broadcasting.
6. **Matrix calculator** — multiply, transpose, invert, and solve small linear systems.
7. **Random simulation** — simulate dice rolls or random walks with `default_rng`, then summarize with `mean`/`std`/`unique`.

---

## 30. Final Takeaway

NumPy is fundamentally about working with **arrays of numerical data** efficiently and conveniently.

A simple Python list:

```python
[10, 20, 30]
```

becomes a powerful numerical object when converted to:

```python
np.array([10, 20, 30])
```

From there, NumPy lets you perform operations such as:

```python
import numpy as np

arr = np.array([10, 20, 30])

print(arr * 2)
print(arr + 10)
print(arr[arr > 20])
print(np.mean(arr))
print(np.sum(arr))
print(arr.reshape(3, 1))
```

**OUTPUT**

```text
[20 40 60]
[20 30 40]
[30]
20.0
60
[[10]
 [20]
 [30]]
```

…without manually processing every element.

### The core foundation

```text
arrays
  +
shape
  +
indexing
  +
broadcasting
  +
axis
  +
aggregation
  =
practical NumPy for data science
```

### The one-paragraph summary

> A NumPy array is a typed, multi-dimensional grid of values. You create it with `np.array` or helpers like `zeros`/`ones`/`arange`/`linspace`; inspect it with `shape`, `ndim`, `size`, and `dtype`; select data with indexing, slicing, and Boolean masks; transform it with element-wise arithmetic and broadcasting; summarize it with `sum`, `mean`, `std`, and `axis`; restructure it with `reshape`, `flatten`, and `transpose`; combine it with `concatenate` and `stack`; and persist it with `save`/`load`. Master those ideas and you have the foundation for Pandas, data cleaning, visualization, statistics, and machine learning.

---

*Cheatsheet compiled from the NumPy tutorial by Chandan Kumar and verified with Python 3.12.10 / NumPy 2.5.5.*
