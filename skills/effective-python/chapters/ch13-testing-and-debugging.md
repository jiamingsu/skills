# Chapter 13: Testing and Debugging

## Core Idea
Python's flexibility makes tests especially important; verify behavior at useful boundaries, isolate dependencies deliberately, and use runtime debugging tools when behavior surprises you.

## Frameworks Introduced
- **Behavior grouping with TestCase**: Organize related expectations together.
  - When to use: Related functions, class methods, edge cases, and regression scenarios.
  - How: Use `unittest.TestCase`, assertions, helpers, and `subTest` for data-driven checks.
- **Integration-over-mock bias**: Prefer integration tests when interoperability is the real risk.
  - When to use: Dynamic APIs, multi-module behavior, concurrency, serialization, and end-to-end workflows.
  - How: Use unit tests for sharp edge cases and integration tests for contracts between components.
- **Dependency isolation pattern**: Encapsulate dependencies so tests can substitute them cleanly.
  - When to use: Databases, networks, filesystems, clocks, random sources, and third-party APIs.
  - How: Wrap dependencies behind functions/classes and patch or mock at the boundary.
- **Runtime inspection toolkit**: Use `pdb` and `tracemalloc` to inspect live state and memory behavior.
  - When to use: Bugs that are hard to reason about statically or memory leaks/growth.
  - How: Add breakpoints, use postmortem debugging, and trace allocation sources.

## Key Concepts
- **`TestCase`**: `unittest` class grouping related tests and assertions.
- **Integration test**: Test that verifies multiple components working together.
- **Unit test**: Focused test of a small isolated unit.
- **Test harness**: Setup/teardown environment around tests.
- **Mock**: Test double that records calls and replaces complex dependencies.
- **`assertAlmostEqual`**: Floating-point comparison with controlled precision.
- **`pdb`**: Interactive debugger.
- **Postmortem debugging**: Inspecting program state after an uncaught exception.
- **`tracemalloc`**: Memory allocation tracing tool.

## Mental Models
- In Python, if two components must work together, prove it by running them together.
- Mock at boundaries, not deep inside the behavior you care about.
- Debuggers are controlled experiments on a paused program.

## Anti-patterns
- **Testing implementation details instead of behavior**: Makes refactoring expensive.
- **Overusing mocks**: Can produce tests that pass while real integration fails.
- **Shared test state**: Makes tests order-dependent.
- **Ignoring floating-point precision**: Creates brittle or false tests.
- **Guessing memory leaks without allocation traces**.

## Reference Tables
| Need | Prefer | Avoid |
|---|---|---|
| Group related checks | `TestCase` subclass | Scattered assertions |
| Verify component fit | Integration test | Only isolated unit tests |
| Expensive setup | `setUpModule` / shared harness where appropriate | Repeating costly setup blindly |
| Complex dependency | Encapsulate and mock boundary | Patching internals everywhere |
| Float comparison | `assertAlmostEqual` | Exact equality |
| Live state inspection | `pdb` / `breakpoint()` | Print-only guessing |
| Memory leak analysis | `tracemalloc` | Watching total memory alone |

## Key Takeaways
1. Verify related behavior in `TestCase` subclasses.
2. Prefer integration tests when dynamic component compatibility matters.
3. Isolate tests with setup and teardown hooks.
4. Use mocks for complex dependencies, but keep boundaries clear.
5. Encapsulate dependencies to make testing easier.
6. Use `assertAlmostEqual` for floating-point tests.
7. Use `pdb` and postmortem debugging for live inspection.
8. Use `tracemalloc` to understand memory growth and leaks.

## Connects To
- **Ch 1**: Runtime errors make test coverage nonoptional.
- **Ch 9**: Concurrency behavior is rarely proven by unit tests alone.
- **Ch 14**: Static typing, warnings, and docstrings complement tests.
