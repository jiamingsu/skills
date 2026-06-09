# Chapter 4: Dictionaries

## Core Idea
Dictionaries are Python's core bookkeeping structure, but readable and maintainable dictionary code depends on choosing the right missing-key strategy and not letting nested containers become an implicit schema.

## Frameworks Introduced
- **Missing-key decision ladder**: Choose the simplest missing-key mechanism that communicates intent.
  - When to use: Counting, grouping, caching, default construction, and key-dependent defaults.
  - How: Prefer `get` for simple values, `defaultdict` for internal repeated defaults, and `__missing__` for key-aware construction.
- **Data-shape escalation**: Move from nested built-ins to classes when structure gains meaning.
  - When to use: Deeply nested dictionaries, lists, and tuples that represent domain objects.
  - How: Introduce dataclasses, named fields, helper methods, and explicit validation.
- **Ordering caution**: Dictionary insertion order is useful but should not become an accidental contract.
  - When to use: Serialization, deterministic tests, user-visible ordering, and cache-like structures.
  - How: Document ordering dependencies or use a specialized type where performance/semantics require it.

## Key Concepts
- **Insertion order**: Standard dictionaries preserve insertion order in modern Python.
- **`get`**: Retrieves a value or a default without raising `KeyError`.
- **`setdefault`**: Inserts and returns a default, but can be awkward and wasteful.
- **`defaultdict`**: Constructs missing default values with a factory.
- **`__missing__`**: Custom dictionary hook for constructing values based on the missing key.
- **Nested state**: Multi-level dictionaries/lists/tuples that often hide structure.

## Mental Models
- Missing-key handling is part of your API; choose the tool that makes the rule obvious.
- A nested dictionary schema is still a schema; if it matters, give it names.
- Dictionary order is convenient, but explicit contracts beat accidental behavior.

## Anti-patterns
- **Catching `KeyError` for routine defaults**: Adds noise when `get` or `defaultdict` fits.
- **Using `setdefault` for complex defaults**: Can obscure intent and construct values unnecessarily.
- **Deeply nesting dictionaries, lists, and tuples**: Makes data fragile and hard to refactor.
- **Assuming every mapping has standard dict ordering/performance**: Custom mappings may differ.

## Reference Tables
| Need | Prefer | Avoid |
|---|---|---|
| Simple fallback value | `dict.get(key, default)` | `if key in d` plus lookup |
| Grouping/counting internal state | `defaultdict` | Repeated `setdefault` gymnastics |
| Default depends on key | `__missing__` | Two-phase lookup and insert everywhere |
| Domain-shaped state | dataclass/class | Deep anonymous containers |
| High-ordering operations | Specialized type if needed | Assuming `dict` is optimal |

## Key Takeaways
1. Use `get` for simple missing-key cases.
2. Prefer `defaultdict` over `setdefault` for internal mutable default state.
3. Use `__missing__` when defaults depend on the missing key.
4. Be careful when relying on dictionary insertion order as behavior.
5. Replace deeply nested built-ins with composed classes once data has meaning.

## Connects To
- **Ch 7**: Dataclasses and polymorphism give structure to dictionary-heavy data.
- **Ch 8**: Attribute customization can support mapping-like behavior, but use it sparingly.
- **Ch 12**: Performance-sensitive mapping and queue choices need data-structure awareness.

## Official Examples
- [Effective Python example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) covers this chapter in `item_025.py` through `item_029.py`.
