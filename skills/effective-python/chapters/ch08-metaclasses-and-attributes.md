# Chapter 8: Metaclasses and Attributes

## Core Idea
Python's attribute and class-construction hooks are powerful enough to reshape APIs; use them to remove repetition while preserving the rule of least surprise.

## Frameworks Introduced
- **Plain attribute default**: Prefer direct public attributes until behavior is needed.
  - When to use: Most object fields and simple records.
  - How: Start simple; add `@property` later when validation or derived behavior becomes necessary.
- **Reusable managed attribute**: Use descriptors when multiple attributes need the same get/set behavior.
  - When to use: Repeated validation, lazy loading, computed storage, or ORM-like fields.
  - How: Implement descriptor methods and use `__set_name__` to learn the owning class and attribute name.
- **Class creation hook ladder**: Prefer simpler class extension tools before metaclasses.
  - When to use: Subclass validation, registration, attribute wiring, and class-level transformations.
  - How: Try `__init_subclass__`, `__set_name__`, and class decorators before a metaclass.
- **Dynamic attribute containment**: Use `__getattr__`, `__getattribute__`, and `__setattr__` only for narrowly defined behavior.
  - When to use: Lazy attributes, proxies, adapters, or controlled dynamic objects.
  - How: Keep behavior predictable, test introspection, and avoid broad magic.

## Key Concepts
- **`@property`**: Method-like behavior exposed as an attribute.
- **Descriptor**: Object that controls attribute access through methods such as `__get__`, `__set__`, and `__delete__`.
- **`__getattr__`**: Called when normal attribute lookup fails.
- **`__getattribute__`**: Called for every attribute access.
- **`__setattr__`**: Intercepts attribute assignment.
- **`__init_subclass__`**: Hook run when a subclass is created.
- **`__set_name__`**: Hook that tells a descriptor its owner and attribute name.
- **Class decorator**: Function that modifies or replaces a class after definition.
- **Metaclass**: Class of a class; the most powerful and surprising customization point.

## Mental Models
- Attributes are part of the public interface; preserve field-like expectations when using properties.
- Reach for the narrowest hook that solves the problem.
- Metaclasses are global class-shape machinery; most problems need less.

## Anti-patterns
- **Setter/getter boilerplate from other languages**: Not Pythonic until behavior is needed.
- **Refactoring public attributes into methods**: Breaks callers when `@property` could preserve syntax.
- **Broad `__getattribute__` magic**: Easy to break introspection and recursion safety.
- **Metaclass-first design**: Creates hard-to-compose behavior.

## Reference Tables
| Need | Prefer | Avoid |
|---|---|---|
| Simple field | Public attribute | Getter/setter pair |
| Add validation to existing field | `@property` | Breaking API with method calls |
| Reusable field behavior | Descriptor | Copy-pasted properties |
| Validate subclasses | `__init_subclass__` | Metaclass if hook is enough |
| Field knows its name | `__set_name__` | Manual duplicated names |
| Composable class transform | Class decorator | Metaclass when not required |

## Key Takeaways
1. Use plain attributes by default.
2. Use `@property` to add behavior without breaking attribute syntax.
3. Use descriptors for reusable managed attributes.
4. Use dynamic attribute hooks only for controlled lazy/proxy behavior.
5. Use `__init_subclass__` for subclass validation and registration.
6. Use `__set_name__` for descriptor wiring.
7. Prefer class decorators over metaclasses for composable extensions.

## Connects To
- **Ch 7**: Class design should stay simple before adding magic hooks.
- **Ch 10**: Dynamic features need robust errors and debugging support.
- **Ch 14**: Surprising class behavior makes public APIs harder to collaborate on.

## Official Examples
- [Effective Python example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) covers this chapter in `item_058.py` through `item_066.py`.
