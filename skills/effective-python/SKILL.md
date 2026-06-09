---
name: effective-python
description: "Python design and refactoring guidance based on Effective Python, 3rd Edition. Use when reviewing, writing, or improving Python code involving Pythonic idioms, function APIs, iterators, generators, dataclasses, descriptors, concurrency, robustness, performance, testing, packaging, or static typing."
allowed-tools:
  - Read
  - Grep
argument-hint: [topic, framework name, item number, or chapter number]
---

# Effective Python: 125 Specific Ways to Write Better Python, 3rd Edition
**Author**: Brett Slatkin | **Pages**: ~41 EPUB spine items | **Chapters**: 14 | **Items**: 125 | **Generated**: 2026-06-07

## How to Use This Skill

- **Without arguments** - load the core frameworks below for Python design guidance.
- **With a topic** - ask about `generators`, `dataclasses`, `asyncio`, `typing`, `testing`, or another indexed topic; read the relevant chapter file.
- **With a chapter** - ask for `ch05` or `chapter 9`; read that chapter file.
- **With an item number** - use the Chapter Index to route the item to its chapter, then read that chapter file.

When a topic is not covered in the Core Frameworks below, read the relevant chapter file before answering.

---

## Core Frameworks & Mental Models

### Pythonic Thinking
Use Python's native idioms instead of translating patterns from another language. Prefer explicit control flow, helper functions, PEP 8 style, unpacking, `enumerate`, `zip`, comprehensions, generators, and direct public attributes where they make intent clearer. Clever syntax is valuable only when it removes repetition without hiding meaning.

### Runtime Safety Stack
Python does not prove much before execution. Compensate with clear APIs, exceptions instead of ambiguous sentinel returns, short `try` blocks, integration tests, warnings for migrations, docstrings, and gradual type hints at API boundaries. Use static analysis as a complement to tests, not a replacement.

### Iterator And Laziness Model
Treat iterators as one-shot streams and iterables as reusable value sources. Use `enumerate` for indexes, `zip(..., strict=True)` when length mismatch is a bug, generator expressions for lazy work, `any` and `all` for short-circuiting, `itertools` for stream composition, and generator functions for large or incremental outputs.

### Function API Clarity
Function signatures are executable documentation. Use keyword arguments for readability, keyword-only and positional-only parameters to prevent misuse, `None` sentinels for dynamic defaults, result objects for multi-field returns, exceptions for failure, `functools.wraps` for decorators, and `functools.partial` for simple callable adaptation.

### Structured State Over Anonymous Nesting
Dictionaries are excellent for bookkeeping, but nested dictionaries/lists/tuples eventually become an implicit schema. Use `get`, `defaultdict`, and `__missing__` for missing keys; move meaningful structure into dataclasses or classes with named fields and methods.

### Smallest Useful Interface
Accept functions for simple behavior, classes for stateful or multi-method behavior, and polymorphism when behavior varies by type. Prefer dataclasses for lightweight records, `@classmethod` for generic construction, `super` for cooperative inheritance, mix-ins for focused capabilities, and `collections.abc` for custom containers.

### Attribute Magic Ladder
Start with plain public attributes. Add `@property` when a field needs behavior without changing call sites. Use descriptors for reusable managed attributes, `__getattr__` and friends for narrow lazy/proxy behavior, `__init_subclass__` and `__set_name__` for class creation hooks, class decorators for composable transforms, and metaclasses only when simpler tools are insufficient.

### Concurrency Decision Ladder
Choose concurrency tools based on the bottleneck. Use `subprocess` for external commands, threads for blocking I/O, locks for shared state, queues for work coordination, `ThreadPoolExecutor` for managed fan-out, coroutines for highly concurrent I/O, async-friendly worker threads to protect event-loop responsiveness, and `concurrent.futures` process/native routes for true CPU parallelism.

### Robust Failure Boundary
Make failure handling precise and diagnosable. Keep `try` blocks short, use `except` for recovery, `else` for success-only work, `finally` or context managers for cleanup, `assert` only for internal assumptions, specific exception classes for known failures, traceback tools for reporting, and explicit exception chaining when translating errors across API boundaries.

### Measure-Then-Optimize
Performance changes need evidence. Profile before optimizing, use `timeit` for small comparisons, fix algorithm and data-structure choices first, then consider bytecode caching, lazy imports, `memoryview`, `bytearray`, native libraries, or extension modules where measured hotspots justify the complexity.

### Collaboration As API Stewardship
Shared Python code needs stable boundaries: virtual environments, packages, docstrings, root exceptions, controlled module-level configuration, warnings for migration, deliberate circular-dependency breaks, and type hints where they help collaborators and tools catch likely mistakes.

### Modern Package And Environment Tooling
Use `pip` and `venv` as the universal baseline when portability, minimal assumptions, or standard-library familiarity matter most. When a project has no existing standard, prefer `uv` for fast environment creation, dependency resolution, Python version management, script tools, and day-to-day project workflows. Prefer `hatch` when the project needs explicit package metadata, build configuration, environment matrices, versioning, or publishing workflows. It is reasonable to combine `uv` for fast installs/locking/running with `hatch` for packaging/build/publish concerns when that split keeps the project clearer. Respect existing `hatch`, `poetry`, or `pdm` projects instead of migrating casually.

---

## Chapter Index

| # | Title | Key Frameworks |
|---|---|---|
| [ch01](chapters/ch01-pythonic-thinking.md) | Pythonic Thinking | PEP 8, helper functions, unpacking, assignment expressions, `match` |
| [ch02](chapters/ch02-strings-and-slicing.md) | Strings and Slicing | bytes/str boundaries, f-strings, repr/str, slicing |
| [ch03](chapters/ch03-loops-and-iterators.md) | Loops and Iterators | `enumerate`, `zip`, iterator defensiveness, `itertools`, short-circuiting |
| [ch04](chapters/ch04-dictionaries.md) | Dictionaries | insertion order, `get`, `defaultdict`, `__missing__`, structured state |
| [ch05](chapters/ch05-functions.md) | Functions | mutation, result objects, exceptions, closures, arguments, decorators |
| [ch06](chapters/ch06-comprehensions-and-generators.md) | Comprehensions and Generators | comprehensions, generator expressions, `yield from`, generator state |
| [ch07](chapters/ch07-classes-and-interfaces.md) | Classes and Interfaces | functions vs classes, polymorphism, dataclasses, mix-ins, ABCs |
| [ch08](chapters/ch08-metaclasses-and-attributes.md) | Metaclasses and Attributes | properties, descriptors, lazy attributes, subclass hooks, class decorators |
| [ch09](chapters/ch09-concurrency-and-parallelism.md) | Concurrency and Parallelism | subprocesses, threads, locks, queues, thread pools, `asyncio`, parallelism |
| [ch10](chapters/ch10-robustness.md) | Robustness | try blocks, assertions, context managers, tracebacks, exception chaining |
| [ch11](chapters/ch11-performance.md) | Performance | profiling, `timeit`, native integration, startup time, zero-copy buffers |
| [ch12](chapters/ch12-data-structures-and-algorithms.md) | Data Structures and Algorithms | sorting, `bisect`, `deque`, `heapq`, `datetime`, `decimal`, `pickle` |
| [ch13](chapters/ch13-testing-and-debugging.md) | Testing and Debugging | `pytest`, `hypothesis`, fixtures, parametrization, integration tests, mocks, dependency isolation, `pdb`, `tracemalloc` |
| [ch14](chapters/ch14-collaboration.md) | Collaboration | packages, virtualenvs, docstrings, APIs, root exceptions, warnings, typing |

## Topic Index

- **`any` / `all`** -> ch03
- **`asyncio`** -> ch09, ch14
- **Assignment expressions** -> ch01, ch06
- **Attributes** -> ch07, ch08
- **bytes vs str** -> ch02
- **Class decorators** -> ch08
- **Closures** -> ch05
- **Comprehensions** -> ch06
- **Concurrency** -> ch09
- **Context managers** -> ch10
- **Dataclasses** -> ch07
- **Debugging** -> ch02, ch10, ch13
- **Decorators** -> ch05, ch08
- **Descriptors** -> ch08
- **Dictionaries** -> ch04
- **Docstrings** -> ch14
- **Exceptions** -> ch05, ch10, ch14
- **F-strings** -> ch02
- **Generators** -> ch03, ch06, ch10
- **Heap / priority queue** -> ch12
- **Integration tests** -> ch13
- **Iterators** -> ch03, ch06
- **Keyword-only arguments** -> ch05
- **Lazy imports** -> ch11
- **Metaclasses** -> ch08
- **Mix-ins** -> ch07
- **Mocks** -> ch13
- **Packaging** -> ch14
- **Package tooling** -> ch14
- **Parallelism** -> ch09
- **Performance** -> ch11, ch12
- **Polymorphism** -> ch07
- **Properties** -> ch08
- **Queues** -> ch09, ch12
- **Slicing** -> ch02
- **Sorting** -> ch12
- **Static typing** -> ch14
- **Strings** -> ch02
- **Subprocesses** -> ch09
- **Testing** -> ch13
- **Threads** -> ch09
- **Tracebacks** -> ch10
- **Virtual environments** -> ch14
- **Warnings** -> ch14

## Supporting Files

- [glossary.md](glossary.md) - key terms with definitions
- [patterns.md](patterns.md) - reusable techniques and design patterns
- [cheatsheet.md](cheatsheet.md) - quick decision tables
- [Official example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) - upstream examples from Brett Slatkin's `effectivepython` repository; consult when a concrete book-aligned code sample is useful.

---

## Scope & Limits

This skill covers the extracted structure and guidance from *Effective Python*, 3rd Edition. It is a synthesized working aid, not a substitute for the book. For implementation in a real codebase, combine it with project-specific tests, linters, type checkers, and local conventions.
