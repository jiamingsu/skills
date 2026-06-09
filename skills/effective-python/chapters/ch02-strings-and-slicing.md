# Chapter 2: Strings and Slicing

## Core Idea
Text and sequence handling are everywhere in Python, so keep boundaries explicit: know whether you have bytes or text, format values clearly, and slice in ways readers can reason about.

## Frameworks Introduced
- **bytes/str boundary discipline**: Convert at system edges and keep internal representations consistent.
  - When to use: File I/O, sockets, subprocesses, serialization, encodings, and APIs that cross process boundaries.
  - How: Decode bytes to `str` as early as possible for text work; encode `str` to bytes as late as possible for binary output.
- **Representation choice**: Use `repr` for debugging and `str` for human-facing display.
  - When to use: Logging, exceptions, print debugging, object display, and diagnostics.
  - How: Implement `__repr__` for developer clarity and `__str__` for user-facing text.
- **Slicing clarity rule**: Slice and stride separately when combined semantics are hard to parse.
  - When to use: Any nontrivial sequence extraction.
  - How: Prefer named intermediate slices over one dense expression.

## Key Concepts
- **`bytes`**: Raw 8-bit values, often encoded text or binary data.
- **`str`**: Unicode text values.
- **f-string**: Interpolated string literal that keeps formatting expressions near the rendered text.
- **`repr`**: Developer-oriented representation that should expose type and structure.
- **`str`**: Human-oriented representation.
- **Slice**: `seq[start:end]`, with omitted bounds and negative indexes supported.
- **Stride**: `seq[start:end:step]`, useful but easy to overcompress.
- **Catch-all unpacking**: Starred target assignment for first/rest/last style decomposition.

## Mental Models
- Treat encoding as a boundary protocol, not an internal detail.
- Debug strings should reveal ambiguity; user strings should remove it.
- Slice expressions are mini APIs for readers; keep them small enough to parse at sight.

## Anti-patterns
- **Mixing bytes and str casually**: Leads to surprising comparison, formatting, and I/O failures.
- **Using C-style formatting or `str.format` by habit**: Makes formatting harder to read than f-strings in most modern code.
- **Implicit string concatenation in lists**: Missing commas can silently merge adjacent literals.
- **Combining complex stride and slice logic**: Produces compact but brittle sequence code.

## Reference Tables
| Need | Prefer | Avoid |
|---|---|---|
| User text formatting | f-strings | `%` formatting or noisy `.format` |
| Debugging values | `repr(value)` or `{value!r}` | Plain `str(value)` when type matters |
| Binary I/O | bytes at boundary | Mixing decoded and encoded values |
| Sequence extraction | Simple slices | Dense stride/slice combinations |
| First/rest decomposition | Catch-all unpacking | Manual index and slice juggling |

## Key Takeaways
1. Keep text as `str` and binary data as `bytes`; convert deliberately at edges.
2. Prefer f-strings for most formatting tasks.
3. Use `repr` to expose precise debug information.
4. Be explicit when concatenating strings inside collections.
5. Keep slicing readable, especially when using strides.
6. Use catch-all unpacking instead of manual slicing when decomposing sequences.

## Connects To
- **Ch 1**: Readable slicing and formatting are central Pythonic idioms.
- **Ch 10**: Clear `repr` and error strings improve exception diagnostics.
- **Ch 12**: Sequence operations and sorted data structures rely on predictable ordering.

## Official Examples
- [Effective Python example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) covers this chapter in `item_010.py` through `item_016.py`.
