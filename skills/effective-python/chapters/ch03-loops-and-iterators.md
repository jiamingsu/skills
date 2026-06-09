# Chapter 3: Loops and Iterators

## Core Idea
Python iteration is a shared abstraction across containers, files, generators, and custom objects; use iterator-aware tools to make loops clearer, more memory efficient, and safer.

## Frameworks Introduced
- **Iterator-first looping**: Loop over values and pairs directly instead of indexing through containers.
  - When to use: Any loop that currently uses `range(len(...))` or manual indexes.
  - How: Reach for `enumerate`, `zip`, unpacking, and iterator helpers.
- **Defensive iteration**: Know whether an argument is a reusable iterable or a one-shot iterator.
  - When to use: Functions that iterate over input more than once.
  - How: Accept a container, accept a factory that returns a fresh iterator, or define an iterable class with `__iter__`.
- **Short-circuit iterator logic**: Use `any` and `all` with generator expressions to stop work early.
  - When to use: Searching, validation, predicates, and expensive checks.
  - How: Pass a generator expression, not a list comprehension.

## Key Concepts
- **`enumerate`**: Pairs each item with its index lazily.
- **`zip`**: Combines parallel iterators lazily and stops at the shortest input unless `strict=True`.
- **Iterator**: Object that produces values once.
- **Iterable**: Object that can return a new iterator.
- **Loop variable leakage**: A loop variable remains bound after a `for` loop ends.
- **`itertools`**: Standard library tools for linking, filtering, and combining iterators.
- **Short-circuiting**: Stopping as soon as the answer is known.

## Mental Models
- Prefer "ask the iterable for values" over "walk indexes yourself."
- Treat iterators as streams: once consumed, they are gone.
- Treat `any` and `all` as lazy control-flow tools, not just boolean helpers.

## Anti-patterns
- **Using `range(len(...))` by default**: Hides intent and creates indexing noise.
- **Relying on `for`/`while` `else` blocks**: Often surprises readers.
- **Using loop variables after the loop**: Couples code to a loop's final state.
- **Mutating containers during iteration**: Can skip values, duplicate work, or raise errors.
- **Passing list comprehensions into `any`/`all`**: Defeats lazy short-circuiting.

## Reference Tables
| Situation | Prefer | Avoid |
|---|---|---|
| Need index and value | `enumerate(items)` | `range(len(items))` |
| Parallel iteration | `zip(a, b, strict=True)` when lengths must match | Manual indexing |
| Multiple passes | Iterable container or iterator factory | Reusing a consumed iterator |
| Modify while scanning | Copy or staged cache | Mutating the active container |
| Stop on True | `any(generator)` | Building a full list |
| Stop on False | `all(generator)` | Building a full list |

## Key Takeaways
1. Prefer `enumerate` for index-aware loops.
2. Use `zip` for parallel iteration and `strict=True` when truncation would be a bug.
3. Avoid loop `else` unless the team clearly understands it.
4. Do not depend on loop variables after iteration ends.
5. Distinguish one-shot iterators from reusable iterables.
6. Stage container changes outside the iteration pass.
7. Use `itertools`, `any`, and `all` to keep streaming logic lazy.

## Connects To
- **Ch 6**: Generators deepen the iterator model.
- **Ch 12**: `deque`, `heapq`, and sorted tools often pair with iterator pipelines.
- **Ch 13**: Iterator edge cases need integration-style tests.

## Official Examples
- [Effective Python example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) covers this chapter in `item_017.py` through `item_024.py`.
