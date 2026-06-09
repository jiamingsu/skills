# Chapter 10: Robustness

## Core Idea
Robust Python programs make failure paths explicit, keep cleanup reliable, and preserve diagnostic context so problems can be understood after they happen.

## Frameworks Introduced
- **Exception block discipline**: Use each part of `try` intentionally.
  - When to use: Any operation with error handling, cleanup, or success-only follow-up work.
  - How: Keep `try` short; use `except` for recovery, `else` for success-only work, and `finally` for cleanup.
- **Assumption versus expectation**: Use `assert` for internal invariants and `raise` for missed expectations from the outside world.
  - When to use: Separating programming errors from user/input/environment failures.
  - How: Do not rely on `assert` for production validation.
- **Reusable cleanup pattern**: Use context managers for repeated setup/finally behavior.
  - When to use: Files, locks, temporary state, transactions, and resource ownership.
  - How: Prefer `with` and `contextlib` over copied `try/finally` blocks.
- **Traceback preservation**: Chain exceptions when converting low-level failures into domain-level failures.
  - When to use: Public APIs, service boundaries, and wrappers.
  - How: Use explicit exception chaining to preserve causality.

## Key Concepts
- **`try` / `except` / `else` / `finally`**: Full exception-control structure.
- **`assert`**: Debug-time internal consistency check, disabled under optimized execution.
- **Context manager**: Object or generator-based helper used with `with`.
- **Exception variable lifetime**: Exception variables disappear after the block.
- **`Exception` vs `BaseException`**: `BaseException` includes system-exiting exceptions.
- **`traceback` module**: Tools for formatting and reporting exception stacks.
- **Exception chaining**: Linking a higher-level exception to the original cause.
- **`__debug__`**: Runtime flag affected by optimization; should not be forced false.

## Mental Models
- A short `try` block makes it clear which operation might fail.
- Cleanup belongs with ownership, not scattered around callers.
- Translate exceptions for API clarity, but keep the original path visible.

## Anti-patterns
- **Huge `try` blocks**: Catch unrelated failures and hide the real source.
- **Catching `Exception` broadly**: Can swallow bugs and make recovery unclear.
- **Catching `BaseException` casually**: Can intercept process-control exceptions.
- **Using `assert` for user validation**: Optimization can remove it.
- **Setting `__debug__` false**: Breaks interpreter assumptions.
- **Using `exec` or `eval` outside developer tools**: Opens safety, clarity, and debugging hazards.
- **Letting generators own resources callers cannot close**.

## Reference Tables
| Need | Prefer | Avoid |
|---|---|---|
| Recover from known failure | Specific `except` | Blanket catch |
| Success-only step | `else` | Burying in `try` |
| Always cleanup | `finally` or context manager | Duplicated cleanup |
| Reusable setup/cleanup | `contextlib` / `with` | Repeated `try/finally` |
| Convert error level | Explicit exception chaining | Raising new error without cause |
| Internal invariant | `assert` | User-facing validation |
| Dynamic code | Avoid, or restrict to developer tool | General-purpose `eval`/`exec` |

## Key Takeaways
1. Use every `try` block clause deliberately.
2. Use `assert` for internal assumptions and `raise` for external failures.
3. Prefer context managers for reusable cleanup.
4. Keep `try` blocks as short as possible.
5. Understand exception variable lifetime.
6. Avoid catching overly broad exception classes.
7. Use traceback tools and explicit chaining for better diagnostics.
8. Keep generator resource ownership outside the generator when callers must clean up.

## Connects To
- **Ch 5**: Function failure strategy is part of API design.
- **Ch 9**: Concurrent failures need clear ownership and reporting.
- **Ch 13**: Tests should verify failure behavior and warnings.

## Official Examples
- [Effective Python example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) covers this chapter in `item_080.py` through `item_091.py`.
