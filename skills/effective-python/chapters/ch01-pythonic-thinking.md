# Chapter 1: Pythonic Thinking

## Core Idea
Write Python in the style the language rewards: explicit, readable, simple, and checked at runtime instead of relying on a compiler to protect you.

## Frameworks Introduced
- **Pythonic style**: Prefer constructs that communicate intent directly to other Python programmers.
  - When to use: Every time you translate an idea from another language into Python.
  - How: Favor clarity, helper functions, unpacking, straightforward conditionals, and idioms from PEP 8.
- **Runtime awareness**: Treat Python execution as the real proof of correctness.
  - When to use: Any time code depends on argument types, method names, return shapes, or API compatibility.
  - How: Combine tests, static analysis, linters, and clear exceptions.
- **Expression complexity budget**: Move dense logic out of expressions once it becomes hard to read.
  - When to use: Nested ternaries, repeated lookups, inline parsing, or multi-step boolean logic.
  - How: Extract helper functions and name intermediate values.

## Key Concepts
- **PEP 8**: The shared style guide that keeps Python code familiar across projects.
- **Assignment expression**: The `:=` operator, useful for avoiding repeated work in simple expressions.
- **Multiple assignment unpacking**: Assigning structured values by shape instead of by index.
- **Single-element tuple**: A tuple of one value that must include a trailing comma and should be parenthesized for clarity.
- **Structural pattern matching**: `match` / `case` flow control for destructuring shapes, not a replacement for ordinary `if` logic.

## Mental Models
- Use "boring and obvious" as a feature: Python code is often best when a future reader can skim it.
- Treat clever expressions as compression; compression is useful only while meaning remains visible.
- Think of `match` as destructuring-first control flow, not a prettier switch statement.

## Anti-patterns
- **Writing Python as C++/Java**: Produces extra boilerplate and misses built-in idioms.
- **Expecting compile-time safety**: Python will miss many errors until execution.
- **Overusing assignment expressions or match**: Both can reduce clarity when ordinary statements are enough.

## Reference Tables
| Situation | Prefer | Avoid |
|---|---|---|
| Complex expression | Helper function | Nested expression gymnastics |
| Index-based tuple/list access | Unpacking | Repeated `values[0]`, `values[1]` |
| Simple inline condition | Conditional expression | Verbose branching for one value |
| Complex branching | `if` / helper functions | Overextended ternaries |
| Shape-based parsing | `match` | Manual nested `isinstance` and indexing |

## Key Takeaways
1. Know the exact Python runtime and version you are using.
2. Follow PEP 8 because consistency reduces review and maintenance cost.
3. Python will not catch many errors before execution; compensate deliberately.
4. Extract helper functions before expressions become opaque.
5. Prefer unpacking over index-driven code when structure is known.
6. Use assignment expressions and `match` only where they reduce repetition or clarify shape.

## Connects To
- **Ch 13**: Tests compensate for Python's runtime error model.
- **Ch 14**: Static typing and linters add collaboration-time safety.
- **Ch 5**: Helper functions and argument clarity turn Pythonic style into API design.

## Official Examples
- [Effective Python example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) covers this chapter in `item_001.py` through `item_009.py`.
