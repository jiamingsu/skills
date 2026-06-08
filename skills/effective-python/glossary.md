# Glossary

**`__debug__`** - Runtime optimization flag; do not set it manually because assertions and debug assumptions depend on it. (Ch 10)

**`__getattr__`** - Attribute hook called only after normal lookup fails; useful for lazy attributes and proxies. (Ch 8)

**`__getattribute__`** - Attribute hook called for every lookup; powerful and easy to misuse. (Ch 8)

**`__init_subclass__`** - Class creation hook for validating or registering subclasses. (Ch 8)

**`__missing__`** - Dictionary hook for constructing missing values based on the absent key. (Ch 4)

**`__repr__`** - Developer-facing object representation for debugging and diagnostics. (Ch 2)

**`__set_name__`** - Descriptor hook that tells a descriptor its owner and attribute name. (Ch 8)

**`__str__`** - Human-facing object representation. (Ch 2)

**`asyncio`** - Coroutine/event-loop framework for highly concurrent I/O. (Ch 9)

**Assignment expression** - The `:=` operator, used to bind a value inside an expression when it reduces repetition. (Ch 1, Ch 6)

**bytes** - Raw 8-bit values, often encoded text or binary data. (Ch 2)

**Class decorator** - Function that transforms a class after definition; often simpler than a metaclass. (Ch 8)

**Concurrency** - Managing overlapping tasks, usually to handle waiting or responsiveness. (Ch 9)

**Context manager** - Object used with `with` to guarantee setup and cleanup behavior. (Ch 10)

**Coroutine** - Async function that cooperatively yields control to an event loop. (Ch 9)

**Dataclass** - Lightweight class generated from field declarations for named structured data. (Ch 7)

**Data race** - Bug caused by unsynchronized shared mutable state between threads. (Ch 9)

**Decorator** - Callable that wraps or transforms another callable; should usually use `functools.wraps`. (Ch 5)

**Descriptor** - Object controlling attribute access with methods such as `__get__` and `__set__`. (Ch 8)

**Dynamic import** - Importing a module only when needed, often to reduce startup cost. (Ch 11)

**Event loop** - Scheduler that runs async tasks and resumes coroutines. (Ch 9)

**Exception chaining** - Raising a higher-level exception while preserving the original cause. (Ch 10)

**f-string** - Interpolated string literal preferred for most formatting. (Ch 2)

**Generator expression** - Lazy expression that produces values on demand. (Ch 6)

**Generator function** - Function using `yield` to produce an iterator. (Ch 6)

**Integration test** - Test that verifies multiple components working together. (Ch 13)

**Iterable** - Object that can produce an iterator, often repeatedly. (Ch 3)

**Iterator** - Object that produces values one at a time and is consumed as it is used. (Ch 3)

**Keyword-only argument** - Parameter callers must specify by name. (Ch 5)

**Metaclass** - Class of a class; a powerful class-construction customization mechanism. (Ch 8)

**Microbenchmark** - Focused performance measurement of a small operation, commonly using `timeit`. (Ch 11)

**Mock** - Test double used to substitute and inspect complex dependencies. (Ch 13)

**Parallelism** - Running work at the same time, usually for CPU throughput. (Ch 9)

**PEP 8** - Shared Python style guide for familiar, readable code. (Ch 1)

**Polymorphism** - Letting objects provide behavior through methods instead of external type checks. (Ch 7)

**Positional-only argument** - Parameter callers cannot specify by name. (Ch 5)

**Property** - Method exposed with attribute syntax, usually via `@property`. (Ch 8)

**Root exception** - Package-level base exception that insulates callers from internal error types. (Ch 14)

**Short-circuiting** - Stopping evaluation once a result is known, as with `any` and `all`. (Ch 3)

**Static analysis** - Tooling that reads type annotations and source code to catch likely bugs before runtime. (Ch 14)

**Structural pattern matching** - `match` / `case` syntax for destructuring values by shape. (Ch 1)

**Thread pool** - Managed group of worker threads, such as `ThreadPoolExecutor`. (Ch 9)

**Type annotation** - Syntax for documenting variable, parameter, field, and return types. (Ch 14)

**Virtual environment** - Isolated Python environment for project dependencies. (Ch 14)

**Warning** - Runtime migration signal used for deprecations and behavior changes. (Ch 14)
