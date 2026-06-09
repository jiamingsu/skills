# Chapter 12: Data Structures and Algorithms

## Core Idea
Python's standard library contains optimized, battle-tested structures for common algorithmic needs; use them before building custom machinery.

## Frameworks Introduced
- **Standard-library structure selection**: Choose the data structure whose operations match the workload.
  - When to use: Sorting, searching, queues, priority queues, dates, precision, and serialization.
  - How: Use `key`, `sorted`, `bisect`, `deque`, `heapq`, `datetime`, `decimal`, and `copyreg` where they fit.
- **Sort/search separation**: Keep ordering criteria explicit and use sorted-sequence tools for repeated searches.
  - When to use: Ranking, multi-field ordering, lookup in sorted data, and stable presentation.
  - How: Use the `key` parameter for complex criteria and `bisect` for sorted insertion/search.
- **Queue workload matching**: Do not force lists to act like queues when operations scale poorly.
  - When to use: Producer-consumer queues or priority ordering.
  - How: Use `deque` for FIFO and `heapq` for priority queues.
- **Domain-specific value type choice**: Use specialized types for clocks, money, and persistence.
  - When to use: Local time, currency/precision, and long-lived serialized objects.
  - How: Prefer `datetime`, `decimal`, and maintainable `pickle` migration via `copyreg`.

## Key Concepts
- **`key` parameter**: Function used to derive sort criteria.
- **`sort` vs `sorted`**: In-place mutation versus creating a new sorted list.
- **`bisect`**: Binary search and insertion support for sorted sequences.
- **`deque`**: Double-ended queue with efficient appends and pops at both ends.
- **`heapq`**: Heap-based priority queue functions.
- **`datetime`**: Rich date/time type for local clocks and time calculations.
- **`decimal`**: Exact decimal arithmetic for precision-sensitive domains.
- **`copyreg`**: Hooks for maintainable pickle serialization.

## Mental Models
- Pick the operation profile first, then the container.
- Sorting is a policy; make that policy explicit with `key`.
- Persistence formats are contracts across time; plan for evolution.

## Anti-patterns
- **Using list as FIFO queue with `pop(0)`**: Performance degrades as the queue grows.
- **Building priority queues with repeated list scans**: Scales poorly.
- **Using binary floats for precision-sensitive money-like values**.
- **Using `time` for local-clock domain logic when `datetime` fits better**.
- **Pickling objects without a migration strategy**.

## Reference Tables
| Need | Prefer | Avoid |
|---|---|---|
| Complex sorting | `key` function | Manual comparison boilerplate |
| Preserve original list | `sorted(items)` | Mutating with `list.sort` accidentally |
| Search sorted data | `bisect` | Linear scan |
| FIFO queue | `collections.deque` | `list.pop(0)` |
| Priority queue | `heapq` | Re-sorting or scanning each time |
| Local clock logic | `datetime` | Raw timestamps everywhere |
| Exact decimal math | `decimal.Decimal` | Binary float |
| Evolvable pickle | `copyreg` | Pickle class layout directly forever |

## Key Takeaways
1. Sort by complex criteria with `key`.
2. Know when `sort` mutates and `sorted` copies.
3. Use `bisect` for sorted sequences.
4. Use `deque` for producer-consumer FIFO queues.
5. Use `heapq` for priority queues.
6. Use `datetime` instead of raw `time` for local-clock logic.
7. Use `decimal` when precision is paramount.
8. Use `copyreg` to keep pickle serialization maintainable.

## Connects To
- **Ch 4**: Dictionary and container choices shape data modeling.
- **Ch 11**: Data-structure fit is often the highest-leverage optimization.
- **Ch 13**: Serialization and precision behavior need regression tests.

## Official Examples
- [Effective Python example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) covers this chapter in `item_100.py` through `item_107.py`.
