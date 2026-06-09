# Cheatsheet

## Pythonic Defaults
| Need | Reach for |
|---|---|
| Index plus value | `enumerate` |
| Parallel iteration | `zip(..., strict=True)` when lengths must match |
| Simple transform/filter | Comprehension |
| Large/streaming output | Generator function or generator expression |
| Stop on first true | `any(generator)` |
| Stop on first false | `all(generator)` |
| Human formatting | f-string |
| Debug formatting | `repr`, `{value!r}`, or `__repr__` |

## API Design
| Problem | Prefer | Avoid |
|---|---|---|
| Failure | Raise specific exception | Return ambiguous `None` |
| Many return values | Dataclass/result object | Tuple unpacking beyond three fields |
| Optional behavior | Keyword argument | Positional boolean flag |
| Dynamic default | `None` sentinel plus construction inside | Mutable default argument |
| Public wrapper | `functools.wraps` | Metadata-losing decorator |
| Simple callback | Function/callable | Boilerplate class |
| Type-varying behavior | Polymorphism or `singledispatch` | `isinstance` chain |

## Containers
| Need | Tool |
|---|---|
| Missing simple value | `dict.get` |
| Internal grouped defaults | `defaultdict` |
| Key-dependent default | `__missing__` |
| Structured record | `dataclass` |
| FIFO queue | `collections.deque` |
| Priority queue | `heapq` |
| Sorted search | `bisect` |
| Decimal precision | `decimal.Decimal` |

## Attribute Customization Ladder
1. Public attribute
2. `@property`
3. Descriptor
4. `__getattr__` / `__setattr__` for narrow dynamic behavior
5. `__init_subclass__`
6. `__set_name__`
7. Class decorator
8. Metaclass only when the above are insufficient

## Concurrency Choice
| Situation | Tool |
|---|---|
| External process | `subprocess` |
| Blocking I/O | Threads |
| Shared threaded state | `Lock` |
| Threaded work handoff | `Queue` |
| Managed thread fan-out | `ThreadPoolExecutor` |
| Many concurrent I/O operations | `asyncio` |
| Blocking call inside async app | Worker thread bridge |
| CPU-bound parallel work | `concurrent.futures` process/native route |

## Robustness
| Need | Rule |
|---|---|
| Error source clarity | Keep `try` blocks short |
| Cleanup | `finally` or context manager |
| Success-only follow-up | `else` |
| Internal invariant | `assert` |
| User/input validation | `raise`, not `assert` |
| API-level error translation | Explicit exception chaining |
| Deprecation | `warnings` plus tests |

## Performance
1. Profile before optimizing.
2. Use `timeit` for focused alternatives.
3. Fix algorithm/data-structure fit first.
4. Consider lazy imports for startup-sensitive code.
5. Use `memoryview` / `bytearray` for large bytes work.
6. Move to native code only after evidence supports it.

## Testing And Collaboration
| Need | Prefer |
|---|---|
| Related behavior | `pytest` test functions/classes |
| Reusable setup | `pytest` fixtures |
| Data-driven checks | `pytest.mark.parametrize` |
| Broad input space | `hypothesis` property tests |
| Known bug | Example-based regression test |
| Component compatibility | Integration tests |
| Complex dependency | Encapsulate boundary, then fixture/monkeypatch/mock there |
| Expected exceptions | `pytest.raises` |
| Float checks | `pytest.approx` |
| Runtime inspection | `pdb` / `breakpoint()` |
| Memory investigation | `tracemalloc` |
| Shared dependency state | Virtual environment |
| Public API clarity | Docstrings, stable package imports, root exceptions |
| Bug-prone boundaries | Gradual type hints plus static checker |

## Package And Environment Tooling
| Need | Prefer |
|---|---|
| Universal fallback | `pip` + `venv` |
| Fast default package/env workflow | `uv` |
| Build, metadata, env matrices, publishing | `hatch` |
| Fast env/deps plus packaging workflow | `uv` + `hatch` |
| Existing managed project | Respect `hatch`, `poetry`, or `pdm` |
