# Chapter 6: Comprehensions and Generators

## Core Idea
Comprehensions and generators let you express transformations compactly and lazily, but the best choice depends on readability, memory use, and how much state the iteration needs.

## Frameworks Introduced
- **Comprehension complexity limit**: Use comprehensions for simple transforms and filters only.
  - When to use: Lists, dictionaries, and sets derived with one or two simple clauses.
  - How: Avoid more than two control subexpressions; extract helpers when logic grows.
- **Lazy stream strategy**: Use generators when returning a full list would waste memory or hide streaming behavior.
  - When to use: Large inputs, pipelines, file processing, network data, and incremental outputs.
  - How: Yield values as they are produced; document that callers receive an iterator.
- **Generator composition**: Use `yield from` to delegate cleanly.
  - When to use: Recursive traversal, wrapper generators, and pipelines that combine sources.
  - How: Delegate to sub-generators instead of writing manual nested loops.
- **State transition escalation**: Use a class instead of generator control methods when state transitions become complex.
  - When to use: Code tempted to use `send` or `throw`.
  - How: Model the state explicitly with methods and fields.

## Key Concepts
- **Comprehension**: Concise syntax for deriving a list, dict, or set.
- **Generator function**: Function that uses `yield` and returns an iterator.
- **Generator expression**: Lazy expression form similar to a list comprehension.
- **`yield from`**: Delegates yielding to another iterable or generator.
- **`send`**: Sends a value into a suspended generator.
- **`throw`**: Raises an exception inside a suspended generator.

## Mental Models
- Comprehensions are for readable transformations; generators are for streams.
- A generator is a protocol boundary: callers pull values when they are ready.
- If generator control flow needs a conversation, a class may be the clearer object.

## Anti-patterns
- **Using `map` and `filter` when comprehensions are clearer**.
- **Stacking too many clauses in a comprehension**: Compactness becomes obscurity.
- **Returning lists for huge or incremental data**: Consumes memory unnecessarily.
- **Using `send` / `throw` for complex control**: Makes state implicit and hard to test.

## Reference Tables
| Need | Prefer | Avoid |
|---|---|---|
| Small clear transform | Comprehension | `map` / `filter` noise |
| Large output stream | Generator function/expression | Building a full list |
| Pipeline delegation | `yield from` | Manual forwarding loops |
| Stateful iteration | Class with methods | Generator `throw` protocol |
| Avoid repeated expression | Assignment expression inside simple comprehension | Recomputing expensive work |

## Key Takeaways
1. Use comprehensions instead of `map` and `filter` when they are clearer.
2. Keep comprehensions below the complexity threshold.
3. Use assignment expressions in comprehensions to reduce repetition when they remain readable.
4. Use generators for large or incremental outputs.
5. Prefer generator expressions for large list-comprehension-shaped work.
6. Use `yield from` for clean composition.
7. Prefer explicit classes over advanced generator control methods for state machines.

## Connects To
- **Ch 3**: Iteration protocols are the foundation.
- **Ch 10**: Resource cleanup around generators needs careful ownership.
- **Ch 13**: Generator behavior often needs edge-case and integration tests.

## Official Examples
- [Effective Python example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) covers this chapter in `item_040.py` through `item_047.py`.
