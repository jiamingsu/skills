# Chapter 11: Performance

## Core Idea
Python performance work should begin with measurement, then use the smallest targeted optimization that preserves Python's productivity and maintainability.

## Frameworks Introduced
- **Measure-first optimization**: Profile before changing code.
  - When to use: Any performance concern, especially before rewriting algorithms or adding native code.
  - How: Use profilers to locate hotspots and `timeit` for focused microbenchmarks.
- **Escape-hatch ladder**: Move from Python-level improvements to native integration only as needed.
  - When to use: Hot paths remain too slow after algorithmic and data-structure fixes.
  - How: Consider other runtimes/languages, `ctypes`, extension modules, or precompiled/native paths.
- **Startup-time strategy**: Reduce import and initialization costs when launch latency matters.
  - When to use: CLIs, serverless functions, short-lived jobs, and large dependency graphs.
  - How: Rely on bytecode/file-system caching and lazy-load modules with dynamic imports.
- **Zero-copy buffer model**: Avoid copying bytes when moving large binary data.
  - When to use: Binary protocols, media, memory-mapped data, and high-throughput I/O.
  - How: Use `memoryview` and `bytearray` for slicing and mutation without needless copies.

## Key Concepts
- **Profiling**: Measuring where a program spends time.
- **Microbenchmark**: Focused performance measurement for a small operation.
- **`timeit`**: Standard tool for repeatable small benchmarks.
- **Native library integration**: Calling non-Python code for performance or existing functionality.
- **Extension module**: Native module exposed to Python with ergonomic APIs.
- **Bytecode cache**: Compiled `.pyc` files that reduce startup work.
- **Dynamic import**: Importing modules only when needed.
- **`memoryview`**: Zero-copy view over bytes-like data.
- **`bytearray`**: Mutable bytes-like sequence.

## Mental Models
- Performance is a hypothesis until measured.
- Native code buys speed at the cost of build, packaging, portability, and debugging complexity.
- Imports are work; defer them only where latency evidence matters.

## Anti-patterns
- **Optimizing by intuition**: Often changes the wrong code.
- **Microbenchmarking without realistic context**: Can overfit local operations.
- **Rewriting Python in another language too early**: Adds complexity before proving need.
- **Eagerly importing expensive modules in startup-sensitive code**.
- **Copying large byte buffers unnecessarily**.

## Reference Tables
| Need | Prefer | Avoid |
|---|---|---|
| Find bottleneck | Profiler | Guessing |
| Compare tiny alternatives | `timeit` | One-off timing |
| CPU hotspot beyond Python | Native library/extension or other language | Whole-system rewrite first |
| Startup latency | Bytecode cache, lazy import | Heavy module import at startup |
| Large bytes processing | `memoryview`, `bytearray` | Repeated slicing copies |

## Key Takeaways
1. Profile before optimizing.
2. Use `timeit` for performance-critical microbenchmarks.
3. Replace Python with another language only when evidence justifies it.
4. Use `ctypes` for rapid native-library integration when appropriate.
5. Consider extension modules for maximum performance and better APIs.
6. Use bytecode and file-system caching to improve startup time.
7. Lazy-load modules where startup cost matters.
8. Use `memoryview` and `bytearray` for zero-copy binary work.

## Connects To
- **Ch 3**: Iterator pipelines can reduce memory and work.
- **Ch 9**: Concurrency is not the same as CPU performance.
- **Ch 12**: Data-structure choice often beats low-level optimization.

## Official Examples
- [Effective Python example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) covers this chapter in `item_092.py` through `item_099.py`.
