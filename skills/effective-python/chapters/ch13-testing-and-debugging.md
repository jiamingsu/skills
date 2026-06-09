# Chapter 13: Testing and Debugging

## Core Idea
Python's flexibility makes tests especially important; verify behavior at useful boundaries, isolate dependencies deliberately, and use runtime debugging tools when behavior surprises you.

## Frameworks Introduced
- **Pytest-first behavior checks**: Prefer concise `pytest` tests for new project code.
  - When to use: Related functions, class methods, edge cases, and regression scenarios.
  - How: Use plain test functions/classes, direct `assert` statements, fixtures, and `pytest.mark.parametrize` for data-driven checks.
- **Property-based testing with Hypothesis**: Use `hypothesis` when behavior can be expressed as invariants over broad input spaces.
  - When to use: Parsers, validators, serializers, numeric code, collection algorithms, state transitions, and boundary-heavy input handling.
  - How: Combine `pytest` with `@given`, strategies, and a few example-based regression tests for known bugs.
- **Integration-over-mock bias**: Prefer integration tests when interoperability is the real risk.
  - When to use: Dynamic APIs, multi-module behavior, concurrency, serialization, and end-to-end workflows.
  - How: Use unit tests for sharp edge cases and integration tests for contracts between components.
- **Dependency isolation pattern**: Encapsulate dependencies so tests can substitute them cleanly.
  - When to use: Databases, networks, filesystems, clocks, random sources, and third-party APIs.
  - How: Wrap dependencies behind functions/classes and use fixtures, `monkeypatch`, or mocks at the boundary.
- **Stdlib compatibility path**: Use `unittest` when dependencies are constrained or a legacy suite already uses it.
  - When to use: Stdlib-only environments, older test suites, or compatibility with existing `TestCase` patterns.
  - How: Use `unittest.TestCase`, helpers, `subTest`, and assertion helpers such as `assertAlmostEqual`.
- **Runtime inspection toolkit**: Use `pdb` and `tracemalloc` to inspect live state and memory behavior.
  - When to use: Bugs that are hard to reason about statically or memory leaks/growth.
  - How: Add breakpoints, use postmortem debugging, and trace allocation sources.

## Key Concepts
- **`pytest`**: Preferred test runner and framework for new project tests.
- **Fixture**: Reusable setup object or behavior injected into tests by name.
- **`pytest.mark.parametrize`**: Runs one test over multiple input/expected cases.
- **`pytest.raises`**: Verifies expected exception behavior.
- **`monkeypatch`**: `pytest` fixture for temporarily replacing attributes, environment variables, or paths.
- **`hypothesis`**: Property-based testing library that generates many inputs from declared strategies.
- **`@given`**: Hypothesis decorator that supplies generated inputs to a test.
- **Strategy**: Hypothesis object describing a space of valid generated values.
- **Invariant**: Property that should hold for every generated input.
- **`TestCase`**: `unittest` class grouping related tests and assertions when stdlib-only or legacy compatibility matters.
- **Integration test**: Test that verifies multiple components working together.
- **Unit test**: Focused test of a small isolated unit.
- **Test harness**: Setup/teardown environment around tests.
- **Mock**: Test double that records calls and replaces complex dependencies.
- **`pytest.approx` / `assertAlmostEqual`**: Floating-point comparison with controlled precision.
- **`pdb`**: Interactive debugger.
- **Postmortem debugging**: Inspecting program state after an uncaught exception.
- **`tracemalloc`**: Memory allocation tracing tool.

## Mental Models
- In Python, if two components must work together, prove it by running them together.
- If a function must behave correctly across a wide input space, prove properties instead of only hand-picking examples.
- Mock at boundaries, not deep inside the behavior you care about.
- Debuggers are controlled experiments on a paused program.

## Anti-patterns
- **Testing implementation details instead of behavior**: Makes refactoring expensive.
- **Overusing mocks**: Can produce tests that pass while real integration fails.
- **Using property tests without clear invariants**: Produces noisy tests that are hard to debug or maintain.
- **Shared test state**: Makes tests order-dependent.
- **Ignoring floating-point precision**: Creates brittle or false tests.
- **Guessing memory leaks without allocation traces**.

## Reference Tables
| Need | Prefer | Avoid |
|---|---|---|
| Group related checks | `pytest` test functions/classes | Scattered assertions |
| Reusable setup | `pytest` fixtures | Shared mutable test state |
| Data-driven checks | `pytest.mark.parametrize` | Copy-pasted cases |
| Broad input space | `hypothesis` property tests | Only hand-picked examples |
| Known bug | Example-based regression test | Overgeneralizing too early |
| Verify component fit | Integration test | Only isolated unit tests |
| Expensive setup | Fixture scopes / shared harness where appropriate | Repeating costly setup blindly |
| Complex dependency | Encapsulate and fixture/monkeypatch/mock boundary | Patching internals everywhere |
| Expected exception | `pytest.raises` | Broad exception swallowing |
| Float comparison | `pytest.approx` | Exact equality |
| Stdlib-only suite | `unittest.TestCase` and helpers | Mixing frameworks accidentally |
| Live state inspection | `pdb` / `breakpoint()` | Print-only guessing |
| Memory leak analysis | `tracemalloc` | Watching total memory alone |

## Key Takeaways
1. Prefer `pytest` for new tests: plain asserts, fixtures, parametrization, `pytest.raises`, and `pytest.approx`.
2. Add `hypothesis` when correctness depends on broad input spaces and stable invariants.
3. Prefer integration tests when dynamic component compatibility matters.
4. Isolate tests with fixtures and setup/teardown hooks.
5. Use fixtures, `monkeypatch`, or mocks for complex dependencies, but keep boundaries clear.
6. Encapsulate dependencies to make testing easier.
7. Keep `unittest.TestCase` available for stdlib-only or legacy suites.
8. Use `pdb` and postmortem debugging for live inspection.
9. Use `tracemalloc` to understand memory growth and leaks.

## Connects To
- **Ch 1**: Runtime errors make test coverage nonoptional.
- **Ch 9**: Concurrency behavior is rarely proven by unit tests alone.
- **Ch 14**: Static typing, warnings, and docstrings complement tests.

## Official Examples
- [Effective Python example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) covers this chapter in `item_108` through `item_115`, including `item_108/testing`, `item_110/testing`, `item_114/debugging`, and `item_115/tracemalloc`.
