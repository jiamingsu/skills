# Chapter 9: Concurrency and Parallelism

## Core Idea
Concurrency improves structure and responsiveness, while parallelism improves CPU throughput; choose the mechanism based on blocking I/O, shared state, migration cost, and true CPU needs.

## Frameworks Introduced
- **Concurrency decision ladder**: Match the tool to the bottleneck and coordination model.
  - When to use: Any time a program waits on I/O, manages many tasks, or needs CPU parallelism.
  - How: Consider subprocesses, threads, queues, thread pools, coroutines, async worker threads, and process pools in order of fit.
- **Thread safety discipline**: Threads are useful for blocking I/O but dangerous around shared mutable state.
  - When to use: Blocking file, network, or legacy operations that cannot easily be async.
  - How: Use locks for data races and queues for work coordination.
- **Async migration strategy**: Port threaded I/O to `asyncio` incrementally.
  - When to use: Many concurrent I/O operations, services, crawlers, clients, and event-loop applications.
  - How: Convert blocking operations to coroutines, bridge with threads when needed, and preserve event-loop responsiveness.
- **True parallelism boundary**: Use `concurrent.futures` when CPU work must run in parallel.
  - When to use: CPU-bound tasks that need multiple cores.
  - How: Use process-based execution or native code where appropriate.

## Key Concepts
- **Concurrency**: Managing multiple tasks over time, often interleaved.
- **Parallelism**: Running multiple tasks at the same time on multiple cores/processes.
- **Blocking I/O**: Work that waits on external resources.
- **Data race**: Unsynchronized access to shared mutable state.
- **`Lock`**: Mutual exclusion primitive for threads.
- **`Queue`**: Thread-safe work handoff and coordination primitive.
- **`ThreadPoolExecutor`**: Managed pool for thread-based concurrency.
- **Coroutine**: Async function that cooperatively yields control.
- **Event loop**: Scheduler for async tasks.
- **Worker thread**: Thread used to keep async event loops responsive around blocking calls.

## Mental Models
- Threads help waiting code; they do not make Python bytecode CPU-parallel in ordinary CPython.
- Queues express ownership transfer better than shared mutable lists.
- Async code is cooperative; every blocking call is a threat to responsiveness.

## Anti-patterns
- **Creating new threads for on-demand fan-out**: Unbounded resources and poor control.
- **Using threads for CPU parallelism by default**: Often misses the GIL reality.
- **Sharing mutable state without locks**: Produces timing-dependent bugs.
- **Blocking inside the event loop**: Makes async programs look concurrent but behave stalled.
- **Over-refactoring to queues without accepting design changes**: Queue-based concurrency reshapes control flow.

## Reference Tables
| Situation | Prefer | Avoid |
|---|---|---|
| External command | `subprocess` | Shelling out unsafely or blocking blindly |
| Blocking I/O | Threads or thread pool | CPU expectations from threads |
| Shared threaded state | `Lock` | Unsynchronized mutation |
| Work coordination | `Queue` | Ad hoc shared lists |
| Many I/O tasks | `asyncio` coroutines | Thread-per-task scaling |
| Async plus blocking legacy call | Async-friendly worker thread | Blocking event loop |
| CPU-bound parallel work | `concurrent.futures` process/native route | Plain threads |

## Key Takeaways
1. Use subprocesses to manage child processes explicitly.
2. Use threads for blocking I/O, not CPU parallelism.
3. Protect shared state with locks.
4. Coordinate threaded work with queues or thread pools.
5. Use coroutines for highly concurrent I/O.
6. Mix threads and coroutines to migrate incrementally.
7. Preserve event-loop responsiveness by moving blocking work out of the loop.
8. Use `concurrent.futures` for true parallelism.

## Connects To
- **Ch 10**: Concurrent programs need disciplined cleanup and exception reporting.
- **Ch 11**: Performance goals determine whether concurrency or parallelism matters.
- **Ch 13**: Integration tests are essential for timing and coordination behavior.

## Official Examples
- [Effective Python example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) covers this chapter in `item_067.py` through `item_079`.
