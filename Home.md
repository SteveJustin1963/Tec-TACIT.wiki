# Plan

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

