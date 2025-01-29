# Chunked Cell Memory Model  - https://github.com/jhlagado/Tacit/blob/main/design.md

This document describes a **chunked cell memory model**, designed for use in systems with constrained resources, such as Z80-based microprocessors. The model balances memory efficiency and simplicity.

## Overview

- **28 bytes of payload**: Used for storing data, divided into smaller structures.
- **2 bytes for pointer**: Used to link cells together, creating a logical chain or list.
- **1 byte for length**: Tracks the number of used elements in the payload.
- **1 unused byte**: Reserved for future use or expansion.

This design allows efficient traversal and dynamic data management, minimizing pointer overhead while leveraging structured payloads.

## Key Features

### Structure Layout

- **Payload**: Contains up to **7 elements** of 4 bytes each, providing space for small structures or compact data.
- **Pointer**: A 16-bit value linking to the next chunk in the chain.
- **Length**: A single byte to record the number of used elements (3 bits needed for a maximum of 7).
- **Unused Bytes**: Reserved for future use.

Each cell is aligned to **32 bytes**, ensuring predictable memory layout and simplifying pointer arithmetic.

### Pointer Optimization

- The **11 most significant bits** of the pointer are used to address up to **2048 chunks** within a 64KB memory space, due to the 32-byte alignment.
- Only **3 bits** are required to represent the length (max 7).
- This leaves **18 additional bits** (5 + 5 + 8) that can be used for:
  - **Flags**: Application-specific metadata or control flags.
  - **Type Information**: Encoding data types for the payload.

### Benefits

1. **Efficient Memory Usage**: Reduces pointer overhead by grouping multiple elements in a single chunk.
2. **Simple Alignment**: Keeps all cells aligned to 32 bytes, minimizing fragmentation and ensuring fast pointer calculations.
3. **Embedded Metadata**: Leverages pointer bits to store additional information, avoiding separate metadata structures.
4. **Scalability**: Supports up to 2048 chunks within a 64KB memory space.

## Example Layout

### Chunk Structure

```
[Payload (28 bytes)] [Pointer (2 bytes)] [Length (1 byte)] [Unused (1 byte)]
```

### Pointer Encoding

- Example: `11010 000 00000001001`
  - **Type**: `11` (Custom type).
  - **Flags**: Reserved bits for application-specific metadata.
  - **Index**: Points to the 10th chunk (aligned at `10 * 32 = 320` bytes).

## Supported Operations

### Traversal

1. Start at the head chunk.
2. Follow the **pointer index** to the next chunk.
3. Use the **length** field to determine valid elements in each payload.

### Insertion

1. Check the **length field** for available space.
2. If space is available, insert the element and increment the length.
3. If the chunk is full, allocate a new chunk, link it via the pointer, and insert the element.

### Deletion

1. Locate the element to delete.
2. Shift subsequent elements left within the payload.
3. Decrement the length field.
4. If the chunk becomes empty, update the previous chunk’s pointer.

### Concatenation

1. Update the **pointer field** of the last chunk in the first list to point to the head of the second list.

## Trade-offs

### Pros

- Significantly reduces pointer overhead compared to traditional linked lists.
- Improves locality of reference for sequential access.
- Supports dynamic payload sizes with minimal wasted space.

### Cons

- Leaves 1 byte unallocated per 32-byte payload.
- Limited flexibility for payload sizes larger than 28 bytes without structural changes.

## Use Cases

This memory model is ideal for:

- Systems with constrained resources, such as microcontrollers.
- Applications requiring efficient list or buffer management with dynamic elements.
- Scenarios where type-specific operations are common, leveraging embedded type metadata.



# Plan from chat

- **Transition from MINT to TACIT**:
  - MINT and Forth were abandoned due to their low-level nature, making them less suitable for expressing algorithms.

- **Inspiration for TACIT**:
  - Derived from languages like:
    - **APL**: A mathematical notation language from the 1950s, better for expressing mathematics than Fortran or COBOL.
    - **Joy**: A higher-level, stack-based language using reverse Polish notation, developed at Latrobe University, Melbourne.

- **Discussion on Quantum Logic**:
  - Quantum gates and their complex matrix math could theoretically be expressed as functions in programming languages.
  - However, the focus remains on more traditional mathematical constructs, as quantum gates are outside the current scope.

- **Factor Programming Language**:
  - Recognized as inspired by Joy.
  - TACIT aims to be smaller and simpler in scope than Factor.

- **Resource Mentioned**:
  - Informal Joy tutorial available at **hypercubed.github.io**.





# Proposed New Commands for TACIT Based on the Chat Notes:

---

#### **Mathematical Commands**
1. **`APL-MATRIX`**: Execute matrix operations in APL-inspired notation.
   - Example: `[[1 0] [0 1]] [[0 1] [1 0]] APL-MATRIX`

2. **`COMPLEX-MATH`**: Perform operations on complex numbers.
   - Example: `(2+3i) (1-4i) COMPLEX-MATH ADD`

3. **`GATE-FUNCTION`**: Define and apply a custom quantum-like gate function.
   - Example: `[XOR-SWAP] GATE-FUNCTION APPLY`

---

#### **Stack Manipulation (Inspired by Joy)**
4. **`DUP2`**: Duplicate the top two elements of the stack.
   - Example: `5 6 DUP2` → `5 6 5 6`

5. **`MAP`**: Apply a function to each element of a stack or list.
   - Example: `[1 2 3] [SQUARE] MAP` → `[1 4 9]`

6. **`FILTER`**: Keep only elements satisfying a condition.
   - Example: `[1 2 3 4] [EVEN?] FILTER` → `[2 4]`

---

#### **Quantum-Inspired Logic**
7. **`QGATE`**: Define or apply a quantum gate operation.
   - Example: `[HADAMARD] QGATE APPLY`

8. **`ENTANGLE`**: Simulate entanglement between two variables.
   - Example: `A B ENTANGLE`

9. **`SUPERPOSE`**: Create a superposition of two states.
   - Example: `|0⟩ |1⟩ SUPERPOSE` → `(|0⟩ + |1⟩)/√2`

---

#### **New TACIT-Specific Utilities**
10. **`EXPR`**: Define and evaluate a mathematical expression inline.
    - Example: `EXPR ""2 * (3 + 4)""` → `14`

11. **`DEFINE-MODE`**: Switch between low-level (like MINT) and high-level (like Joy) modes.
    - Example: `DEFINE-MODE LOWLEVEL`

12. **`TUTORIAL`**: Access an informal guide or example set for learning TACIT.
    - Example: `TUTORIAL ""basic stack operations""`

---

#### **Additional Commands**
13. **`JOYIFY`**: Convert a MINT/Forth routine into Joy-like syntax.
    - Example: `[3 4 +] JOYIFY` → `[3 4 ADD]`

14. **`INSPIRATION`**: Fetch or list sources of TACIT's language design.
    - Example: `INSPIRATION` → Displays ""APL, Joy, Factor""

15. **`HYPERCUBE-TUTORIAL`**: Directly access the Joy tutorial link mentioned.
    - Example: `HYPERCUBE-TUTORIAL`

---

These commands blend mathematical, stack-based, and quantum-inspired concepts with a focus on higher-level expressiveness, reflecting the goals discussed.


# **Factor** and **Joy**. Here's an overview of each:

---

# **Factor**
- **Overview**:
  - A modern, stack-based programming language inspired by Forth.
  - Designed for high-level programming with a strong focus on composability and functional programming.
  - Includes a garbage collector, object-oriented features, and extensive libraries.

- **Key Features**:
  - **Concatenative Syntax**: Programs are composed by chaining words (functions) together.
  - **Stack Manipulation**: Operates heavily on a data stack, where functions consume and produce values.
  - **High-Level Constructs**: Includes advanced features like sequences, macros, and user-defined vocabularies (namespaces).
  - **Interactive Development**: Comes with a powerful REPL (Read-Eval-Print Loop) and visual debugger.

- **Example Code**:
  ```factor
  { 1 2 3 4 5 } [ sq ] map .
  ```
  Output: `{ 1 4 9 16 25 }`

  Explanation:
  - `{ 1 2 3 4 5 }`: Pushes an array onto the stack.
  - `[ sq ]`: A quotation (anonymous function) that squares a number.
  - `map`: Applies the quotation to each element in the array.
  - `.`: Prints the result.

---

# **Joy**

https://hypercubed.github.io/joy/html/j01tut.html

- **Overview**:
  - A minimalist, stack-based, concatenative programming language.
  - It influenced modern languages like Factor.
  - Unlike other languages, Joy doesn’t have variables—computation is achieved solely by combining and manipulating functions and data on the stack.

- **Key Features**:
  - **Concatenative Paradigm**: Programs are written as compositions of functions (no explicit variables or state).
  - **Purely Functional**: All functions are pure, and there are no side effects.
  - **Code as Data**: Functions and data are treated interchangeably, enabling meta-programming.

- **Example Code**:
  ```joy
  [1 2 3 4 5] [dup *] map.
  ```
  Output: `[1 4 9 16 25]`

  Explanation:
  - `[1 2 3 4 5]`: Pushes a list onto the stack.
  - `[dup *]`: A quotation that duplicates a number (`dup`) and squares it (`*`).
  - `map`: Applies the quotation to each element of the list.
  - `.`: Prints the result.

---

# **Comparison**
| Feature            | Factor                        | Joy                           |
|--------------------|-------------------------------|-------------------------------|
| **Origin**         | Inspired by Forth and Joy     | Inspired by mathematical notation |
| **Type System**    | Dynamic and extensible        | Implicit, stack-based         |
| **Libraries**      | Rich standard libraries       | Minimal core functionality    |
| **Meta-programming** | Powerful, via quotations     | Simplistic but elegant        |

---

# side-by-side **Factor** and **Joy** commands 
based on their common and unique functionalities:

---

| **Category**            | **Factor Commands**         | **Joy Commands**            |
|--------------------------|-----------------------------|-----------------------------|
| **Stack Manipulation**   | `dup`                      | `dup`                      |
|                          | `drop`                    | `drop`                     |
|                          | `swap`                    | `swap`                     |
|                          | `over`                    | `over`                     |
|                          | `nip`                     | `nip`                      |
|                          | `tuck`                    | `tuck`                     |
|                          | `pick`                    | `pick`                     |
|                          | `roll`                    | `roll`                     |
|                          | `depth`                   | `depth`                    |
|                          | `clear`                   | `clear`                    |

| **Arithmetic**           | `+`                       | `+`                        |
|                          | `-`                       | `-`                        |
|                          | `*`                       | `*`                        |
|                          | `/`                       | `/`                        |
|                          | `mod`                     | `mod`                      |
|                          | `abs`                     | `abs`                      |
|                          | `max`                     | `max`                      |
|                          | `min`                     | `min`                      |

| **Logical Operations**   | `and`                     | `and`                      |
|                          | `or`                      | `or`                       |
|                          | `xor`                     | `xor`                      |
|                          | `not`                     | `not`                      |
|                          | `=`                       | `=`                        |
|                          | `<`                       | `<`                        |
|                          | `>`                       | `>`                        |

| **Control Structures**   | `[ ... ] if`              | `[ ... ] [ ... ] ifte`     |
|                          | `[ ... ] [ ... ] if`      | `[ ... ] while`            |
|                          | `[ ... ] dip`             | `[ ... ] dip`              |
|                          | `[ ... ] map`             | `[ ... ] map`              |
|                          | `[ ... ] filter`          | `[ ... ] filter`           |
|                          | `[ ... ] fold`            | `[ ... ] fold`             |

| **Data Structures**      | `{ ... }` (arrays)        | `[ ... ]` (lists)          |
|                          | `assoc` (associations)    | -                          |
|                          | `hash` (hash tables)      | -                          |

| **Quotations**           | `[ ... ]`                 | `[ ... ]`                  |
|                          | `compose`                 | `compose`                  |
|                          | `apply`                   | `i` (apply)                |
|                          | `call`                    | -                          |

| **I/O Operations**       | `print`                  | `.`                        |
|                          | `readln`                 | -                          |
|                          | `write`                  | -                          |

| **Meta-programming**     | `eval`                   | `eval`                     |
|                          | `execute`                | `execute`                  |
|                          | `quote`                  | `quote`                    |

| **Miscellaneous**        | `words` (list functions) | -                          |
|                          | `help` (documentation)   | -                          |
|                          | `load` (load file)       | `include`                  |

---

# Observations:
1. **Shared Commands**: Factor and Joy share many fundamental stack operations, arithmetic, and logical operators.
2. **Factor-Specific Commands**:
   - More advanced data structures like arrays, hashes, and associations.
   - Commands for interactive development (`help`, `words`).
3. **Joy-Specific Commands**:
   - Focuses on minimalism and purity, sticking with basic lists and quotations.
   - Includes simpler, more concise control structures like `ifte`.

# DeepSeek R1 review

Here's an expanded command set for **Tacit**, designed to create a complete APL-inspired concatenative language while leveraging its chunked memory model:

---

### **Core Stack Operations** (Joy/Forth-inspired)
| Command      | Description                          | Example                      |
|--------------|--------------------------------------|------------------------------|
| `DUP`        | Duplicate top element                | `5 DUP → 5 5`                |
| `DROP`       | Remove top element                   | `5 6 DROP → 5`               |
| `SWAP`       | Swap top two elements                | `5 6 SWAP → 6 5`             |
| `ROT`        | Rotate top three elements            | `1 2 3 ROT → 2 3 1`          |
| `OVER`       | Copy second element to top           | `5 6 OVER → 5 6 5`           |
| `ROLL`       | Rotate stack elements by `n`         | `1 2 3 4 2 ROLL → 1 3 4 2`   |
| `CLEAR`      | Clear the stack                      | `1 2 CLEAR → (empty)`        |

---

### **APL-Style Array Programming**
| Command        | Description                          | Example                      |
|----------------|--------------------------------------|------------------------------|
| `ARRAY`        | Create an array from stack elements  | `1 2 3 4 ARRAY → [1 2 3 4]`  |
| `IOTA`         | Generate sequence (⍳)               | `5 IOTA → [1 2 3 4 5]`       |
| `RHO`          | Reshape array (⍴)                   | `[1 2 3 4] [2 2] RHO → [[1 2][3 4]]` |
| `REDUCE`       | Fold array with operator (/)         | `[1 2 3 4] [+] REDUCE → 10`  |
| `SCAN`         | Prefix scan (\)                      | `[1 2 3] [+] SCAN → [1 3 6]` |
| `INNER-PRODUCT`| Matrix inner product (`.`)           | `[[1 2][3 4]] [[5 6][7 8]] INNER-PRODUCT → [[19 22][43 50]]` |
| `TRANSPOSE`    | Transpose matrix (⍉)                | `[[1 2][3 4]] TRANSPOSE → [[1 3][2 4]]` |
| `EACH`         | Apply function to elements           | `[1 2 3] [SQRT] EACH → [1 1.414 1.732]` |

---

### **Memory Model Integration**
| Command          | Description                          | Example                      |
|------------------|--------------------------------------|------------------------------|
| `CHUNK`          | Allocate new chunk                   | `CHUNK → addr`               |
| `SPLIT`          | Split array into chunked memory      | `[1 2 3 4 5 6 7 8] SPLIT → [chunk1 chunk2]` |
| `MERGE`          | Merge chunks into contiguous array   | `[chunk1 chunk2] MERGE → [1 2 3 4 5 6 7 8]` |
| `CHUNK-LEN`      | Get used length of chunk             | `chunk1 CHUNK-LEN → 4`       |
| `CHUNK-TYPE`     | Get/set chunk type metadata          | `chunk1 CHUNK-TYPE → 0x11`   |

---

### **Mathematical Operations**
| Command      | Description                          | Example                      |
|--------------|--------------------------------------|------------------------------|
| `DOT`        | Vector dot product                   | `[1 2] [3 4] DOT → 11`       |
| `DET`        | Matrix determinant                   | `[[1 2][3 4]] DET → -2`      |
| `FFT`        | Fast Fourier Transform               | `[1 0 1 0] FFT → [complex_array]` |
| `COMPOSE`    | Function composition                 | `[SQRT] [INC] COMPOSE → [SQRT-INC]` |

---

### **Control Structures**
| Command      | Description                          | Example                      |
|--------------|--------------------------------------|------------------------------|
| `IFTE`       | If-then-else (Joy-style)             | `condition [true-branch] [false-branch] IFTE` |
| `WHILE`      | While loop                           | `[condition] [body] WHILE`   |
| `CASE`       | Pattern matching                     | `value [0: "zero" 1: "one" *: "other"] CASE` |

---

### **Quantum-Inspired Extensions**
| Command      | Description                          | Example                      |
|--------------|--------------------------------------|------------------------------|
| `QUBIT`      | Create qubit state                   | `QUBIT → |0〉`              |
| `MEASURE`    | Collapse quantum state               | `|ψ〉 MEASURE → 0/1`         |
| `CNOT`       | Apply controlled-NOT gate            | `|control〉 |target〉 CNOT` |

---

### **System Utilities**
| Command          | Description                          | Example                      |
|------------------|--------------------------------------|------------------------------|
| `MODE`           | Switch modes (Low/High-level)        | `"HIGH-LEVEL" MODE`          |
| `PROFILE`        | Memory usage statistics              | `PROFILE → {used: 70%, chunks: 42}` |
| `SERIALIZE`      | Convert data to byte stream          | `[1 2 3] SERIALIZE → 0xA1B2C3` |

---

### **APL Symbol Equivalents**
Implement symbolic shorthand for common operations (using ASCII approximations):

| APL    | Tacit Command | Example                 |
|--------|---------------|-------------------------|
| `⍴`    | `RHO`         | `[1 2 3 4] [2 2] RHO`  |
| `⍳`    | `IOTA`        | `5 IOTA`                |
| `+.×`  | `INNER-PRODUCT`| `matrix1 matrix2 INNER-PRODUCT` |
| `⌈/`   | `[MAX] REDUCE` | `[3 1 4] [MAX] REDUCE` |
| `∘.`   | `OUTER-PRODUCT`| `vec1 vec2 OUTER-PRODUCT` |

---

### **Example Program**
Matrix multiplication using chunked memory:
```tacit
[[1 2] [3 4]] SPLIT → chunk1
[[5 6] [7 8]] SPLIT → chunk2
chunk1 chunk2 [MERGE] [INNER-PRODUCT] COMPOSE → result
result MERGE DISPLAY
```

This design preserves Tacit's memory efficiency while providing APL-like expressiveness through:
1. Concise array/matrix operations
2. Metadata-rich chunk management
3. Joy/Forth-style stack manipulation
4. Quantum-inspired extensions for specialized use cases

The language can be extended further with domain-specific vocabularies while maintaining compatibility with Z80-era constraints through its chunked memory model.
