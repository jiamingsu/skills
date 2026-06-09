# Patterns

## Pythonic Refactor
**When to use**: Code feels translated from another language, dense, or index-heavy.  
**How**: Apply PEP 8, replace index loops with unpacking/`enumerate`/`zip`, extract helper functions, and name intermediate results.  
**Trade-offs**: More lines can be better if they expose intent.

## Boundary Encoding
**When to use**: Text crosses files, sockets, subprocesses, APIs, or binary formats.  
**How**: Decode bytes to `str` at input boundaries; encode `str` to bytes at output boundaries; keep internals consistent.  
**Trade-offs**: Requires explicit boundary ownership but prevents subtle text bugs.

## Lazy Pipeline
**When to use**: Processing large, streaming, or expensive sequences.  
**How**: Compose iterators, generator expressions, generator functions, `yield from`, `itertools`, `any`, and `all`.  
**Trade-offs**: One-shot consumption and resource ownership must be documented.

## Missing-Key Strategy
**When to use**: Dictionary code handles absent keys.  
**How**: Use `get` for simple defaults, `defaultdict` for repeated internal defaults, and `__missing__` for key-dependent construction.  
**Trade-offs**: `defaultdict` can hide writes; `__missing__` is more specialized.

## Structured State Escalation
**When to use**: Nested dictionaries/lists/tuples start representing domain concepts.  
**How**: Introduce dataclasses or classes with named fields, validation, and behavior.  
**Trade-offs**: Adds definitions, but makes schema visible and refactorable.

## Explicit Function Contract
**When to use**: A function is reused, public, or easy to call incorrectly.  
**How**: Use keyword arguments, keyword-only or positional-only markers, result objects, exceptions, and safe default handling.  
**Trade-offs**: More deliberate signatures can require call-site changes.

## Transparent Decorator
**When to use**: Wrapping functions for tracing, caching, validation, registration, or instrumentation.  
**How**: Use `functools.wraps`; preserve metadata; keep wrapper behavior narrow.  
**Trade-offs**: Decorators can hide control flow if overused.

## Polymorphic Interface
**When to use**: Code branches on object type to choose behavior.  
**How**: Move behavior into methods, use classmethod constructors, container ABCs, or `singledispatch` where functional style is clearer.  
**Trade-offs**: Requires designing stable interfaces, but reduces scattered branching.

## Managed Attribute Ladder
**When to use**: Attribute access needs validation, lazy loading, repeated behavior, or class-level wiring.  
**How**: Start with public attributes, then `@property`, descriptors, `__init_subclass__`, `__set_name__`, class decorators, and only then metaclasses.  
**Trade-offs**: More magic requires more tests and documentation.

## Concurrency Tool Selection
**When to use**: Program waits on I/O, coordinates many tasks, or needs CPU throughput.  
**How**: Use subprocesses for external commands, threads for blocking I/O, locks/queues for shared state, thread pools for managed fan-out, `asyncio` for many I/O tasks, and process/native execution for CPU parallelism.  
**Trade-offs**: Each tool changes failure handling, testing, and observability.

## Robust Failure Boundary
**When to use**: APIs convert low-level operations into caller-facing behavior.  
**How**: Keep `try` blocks short, catch specific exceptions, use `else` and `finally`, prefer context managers, define root exceptions, and chain exceptions explicitly.  
**Trade-offs**: Extra structure pays off during debugging and API evolution.

## Measure-Then-Optimize
**When to use**: Code is suspected to be slow.  
**How**: Profile to find hotspots, use `timeit` for small alternatives, then select better algorithms/data structures or native integration only where justified.  
**Trade-offs**: Measurement takes time but avoids speculative complexity.

## Standard Structure Selection
**When to use**: Implementing queues, priority queues, sorted lookup, dates, decimal math, or serialization.  
**How**: Prefer `deque`, `heapq`, `bisect`, `datetime`, `decimal`, and `copyreg` before custom structures.  
**Trade-offs**: Standard tools have specific semantics that should be understood.

## Integration-First Testing
**When to use**: Dynamic components must interoperate.  
**How**: Prefer `pytest` for new tests, add `hypothesis` when behavior has broad input spaces and stable invariants, use integration tests for contracts, unit tests for focused edges, fixtures for setup, parametrization for repeated cases, and monkeypatch/mocks at dependency boundaries.  
**Trade-offs**: Integration tests can be slower but catch Python-specific runtime mismatches.

## Gradual Typing Boundary
**When to use**: APIs or complex internals are bug-prone or shared by collaborators.  
**How**: Add annotations after behavior exists, prioritize public boundaries, run mypy/pyright in CI, and keep checker config in the repository.  
**Trade-offs**: Full coverage may not be worth the cost; targeted typing is usually higher leverage.
