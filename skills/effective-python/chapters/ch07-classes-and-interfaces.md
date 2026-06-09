# Chapter 7: Classes and Interfaces

## Core Idea
Use classes when they clarify state, behavior, and interfaces; keep simple behavior callable, favor polymorphism over type checks, and use dataclasses for lightweight objects.

## Frameworks Introduced
- **Function-to-class threshold**: Accept callables for simple interfaces and classes when state or multiple behaviors matter.
  - When to use: Hooks, callbacks, strategies, and adapters.
  - How: Start with a function if one operation is enough; introduce a class when state or protocol grows.
- **Polymorphism over inspection**: Let objects implement behavior instead of branching on their concrete types.
  - When to use: Type-specific logic, serialization, construction, or behavior selection.
  - How: Use methods, classmethods, abstract/container base classes, or `singledispatch`.
- **Dataclass default for records**: Use dataclasses for lightweight structured values.
  - When to use: Objects that primarily store named fields.
  - How: Add methods only when behavior belongs with the data; use frozen dataclasses for immutable objects.
- **Composition with mix-ins**: Use mix-ins for small, orthogonal reusable behaviors.
  - When to use: Multiple classes share optional capabilities.
  - How: Keep mix-ins focused and avoid constructor complexity.

## Key Concepts
- **Callable interface**: Any function-like object that can be invoked.
- **Object-oriented polymorphism**: Dispatching behavior through object methods.
- **`functools.singledispatch`**: Function-style dispatch based on argument type.
- **Dataclass**: Class generated from field declarations for lightweight data storage.
- **`@classmethod` polymorphism**: Alternate constructors that work through inheritance.
- **`super`**: Cooperative parent-class initialization and method dispatch.
- **Mix-in**: Small class providing optional behavior through inheritance.
- **Public attribute**: Direct field access as the normal Python default.
- **Container ABC**: `collections.abc` base class for custom container protocols.

## Mental Models
- Use the smallest interface that still names the concept.
- Prefer "objects know how" over "caller checks what."
- Dataclasses are named structure; do not hand-roll boilerplate without a reason.

## Anti-patterns
- **Using classes for one stateless operation**: A function may be clearer.
- **Large `isinstance` chains**: Pushes behavior out of the object model.
- **Manual lightweight classes**: Reimplements dataclass features noisily.
- **Private attributes by default**: Fights Python conventions unless protection is needed.
- **Fragile inheritance initialization**: Skipping `super` can break cooperative hierarchies.

## Reference Tables
| Need | Prefer | Avoid |
|---|---|---|
| Simple hook | Function/callable | Boilerplate class |
| Type-varying behavior | Polymorphic method | `isinstance` chain |
| Function-style dispatch | `singledispatch` | Manual dispatch table if less clear |
| Lightweight data | `dataclass` | Hand-written init/repr/compare |
| Generic construction | `@classmethod` | Hard-coded concrete constructors |
| Shared optional behavior | Focused mix-in | Deep tangled inheritance |
| Custom container | `collections.abc` | Partial protocol implementation |

## Key Takeaways
1. Accept functions for simple interfaces.
2. Prefer polymorphism to external type checks.
3. Use `singledispatch` for functional-style type dispatch.
4. Prefer dataclasses for lightweight and immutable objects.
5. Use classmethod polymorphism for generic construction.
6. Initialize parent classes with `super`.
7. Use public attributes by default and ABCs for custom containers.

## Connects To
- **Ch 4**: Classes replace deeply nested dictionary schemas.
- **Ch 8**: Attribute and metaclass features extend class behavior.
- **Ch 14**: Stable public APIs depend on clear interfaces.

## Official Examples
- [Effective Python example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) covers this chapter in `item_048.py` through `item_057.py`.
