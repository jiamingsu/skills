# Chapter 5: Functions

## Core Idea
Function APIs are where Python code becomes understandable or brittle; make calls clear, results explicit, defaults safe, and wrappers transparent.

## Frameworks Introduced
- **API clarity through arguments**: Use Python's argument features to make misuse harder.
  - When to use: Public functions, reusable helpers, and APIs with optional behavior.
  - How: Use keyword arguments, keyword-only parameters, positional-only parameters, and variable positional arguments carefully.
- **Explicit result strategy**: Return values should communicate success, failure, and structure.
  - When to use: Functions that might fail or return multiple values.
  - How: Raise exceptions for failure and return named result objects when there are more than three values.
- **Closure scope discipline**: Understand `nonlocal` and mutation when closures capture state.
  - When to use: Sorting helpers, callbacks, decorators, and factories.
  - How: Keep captured state small and explicit; prefer classes when state grows.
- **Transparent decorator rule**: Decorators should preserve wrapped function metadata.
  - When to use: Any decorator intended for normal functions.
  - How: Apply `functools.wraps`.

## Key Concepts
- **Mutable argument**: A value passed to a function that can be changed in place.
- **Dedicated result object**: A dataclass, named tuple, or class that names return fields.
- **Dynamic default argument**: A default that should be computed per call, usually represented by `None`.
- **Keyword-only argument**: Parameter callers must specify by name.
- **Positional-only argument**: Parameter callers cannot specify by name.
- **`functools.wraps`**: Preserves name, docs, and metadata in decorators.
- **`functools.partial`**: Binds some arguments to create a simpler callable.

## Mental Models
- Treat function signatures as documentation that Python can enforce.
- Treat `None` returns as ambiguous unless `None` is a real domain value.
- Treat decorators as API-preserving transformations.

## Anti-patterns
- **Mutating caller-owned arguments accidentally**: Creates hidden side effects.
- **Returning `None` for errors**: Forces callers into fragile checks.
- **Returning many positional values**: Encourages unpacking mistakes.
- **Using mutable defaults**: Shares state across calls unexpectedly.
- **Writing decorators without `wraps`**: Breaks introspection, docs, debugging, and tools.
- **Using lambda for glue that `partial` expresses better**.

## Reference Tables
| Situation | Prefer | Avoid |
|---|---|---|
| Failure path | Raise an exception | Return `None` |
| Many return fields | Dataclass/result object | Tuple unpacking beyond three values |
| Optional behavior | Keyword arguments | Boolean positional flags |
| Per-call default | `default=None` plus construction inside | Mutable/default computed at definition |
| Public clarity | Keyword-only / positional-only where useful | Ambiguous permissive signatures |
| Simple argument binding | `functools.partial` | Opaque lambda glue |

## Key Takeaways
1. Know whether function arguments can be mutated, and document or avoid that behavior.
2. Use result objects instead of large positional return tuples.
3. Raise exceptions for exceptional failure instead of returning `None`.
4. Keep closure state explicit and use `nonlocal` sparingly.
5. Use keyword arguments to make call sites readable.
6. Use `None` defaults for dynamic values.
7. Use `functools.wraps` for decorators and `partial` for simple callable adaptation.

## Connects To
- **Ch 1**: Helper functions are the antidote to expression complexity.
- **Ch 7**: Classes are often better once callable state grows.
- **Ch 10**: Exception strategy and cleanup patterns define robust function APIs.

## Official Examples
- [Effective Python example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) covers this chapter in `item_030.py` through `item_039.py`.
