# Chapter 14: Collaboration

## Core Idea
Python collaboration is API stewardship: isolate dependencies, document behavior, structure packages, evolve interfaces carefully, and use static analysis where it pays off.

## Frameworks Introduced
- **Project environment discipline**: Keep dependencies discoverable, isolated, and reproducible.
  - When to use: Any project with third-party packages or multiple collaborators.
  - How: Use `pip` and `venv` as the universal baseline; prefer `uv` for fast modern environment/dependency workflows when no project standard exists; use `hatch` for packaging, build, environment matrix, versioning, and publishing workflows.
- **Documentation as interface**: Write docstrings for modules, classes, functions, generators, and coroutines.
  - When to use: Public APIs, reusable internal APIs, and behavior with non-obvious contracts.
  - How: Document purpose, arguments, return/yield behavior, raised exceptions, and async stopping behavior.
- **Stable package API**: Organize modules so callers depend on public surfaces, not incidental internals.
  - When to use: Any package consumed by other code.
  - How: Provide stable imports, root exceptions, and careful module-level configuration.
- **Migration without surprise**: Use root exceptions, dependency boundaries, warnings, and tests to evolve code safely.
  - When to use: Refactors, deprecations, circular dependencies, and API changes.
  - How: Define a root exception, break cycles with local imports/refactoring, and emit/test warnings.
- **Gradual typing strategy**: Add type hints where they reduce bugs and coordination cost.
  - When to use: Public APIs, complex internals, and risky dependency boundaries.
  - How: Add annotations after behavior exists, run a checker in CI, and avoid chasing 100 percent coverage blindly.

## Key Concepts
- **Virtual environment**: Isolated Python environment for project dependencies.
- **`uv`**: Fast modern Python package, environment, Python-version, script, and project workflow tool.
- **`hatch`**: Python project/build workflow tool for package metadata, build configuration, environment matrices, versioning, and publishing.
- **`pip` + `venv`**: Universal baseline for dependency installation and isolated environments.
- **Docstring**: Runtime-accessible documentation for modules, classes, and functions.
- **Package**: Directory/module structure that exposes a stable import API.
- **Module-scoped code**: Code executed at import time, often used for environment configuration.
- **Root exception**: Base exception for a package's public error hierarchy.
- **Circular dependency**: Modules/classes requiring each other during import or definition.
- **Warning**: Runtime signal for deprecation or migration that is not yet an exception.
- **Type annotation**: Syntax for variable, field, parameter, and return types.
- **Static analysis**: Tooling such as mypy or pyright that checks annotations before runtime.

## Mental Models
- Every import path is a promise if callers can see it.
- Warnings are migration tools; tests should verify they fire.
- Type hints are most valuable where humans and components meet.
- Use modern tooling to reduce friction, but respect the toolchain already encoded in the project.

## Anti-patterns
- **Working in the global Python environment**: Creates unreproducible dependency state.
- **Undocumented public APIs**: Forces callers to inspect implementation.
- **Import-time side effects everywhere**: Makes deployment and testing unpredictable.
- **Leaking low-level exceptions**: Couples callers to internals.
- **Breaking circular dependencies with hacks instead of design changes**.
- **Adding type hints everywhere before tests or stable behavior**: Slows exploration and can create discouraging error walls.
- **Using `zipimport` or `zipapp` where normal packaging tools fit better**.

## Reference Tables
| Need | Prefer | Avoid |
|---|---|---|
| Third-party package discovery | Community repositories and docs | Copying unknown code blindly |
| Universal dependency isolation | `pip` + `venv` | System/global installs |
| Fast environment/dependency workflow | `uv` | Migrating without project benefit |
| Packaging/build/publish workflow | `hatch` | Hand-rolled packaging scripts |
| Public behavior | Docstrings and stable package API | Caller spelunking |
| API error boundary | Root exception | Leaking internals |
| Deprecation/migration | `warnings` plus tests | Sudden breaking change |
| Bug-prone API boundary | Type hints plus checker | Relying on docs alone |
| Program bundling | Open source packaging projects | `zipimport` / `zipapp` by default |

## Key Takeaways
1. Know where to find community-built modules.
2. Use `pip` and `venv` as the universal baseline for isolated, reproducible dependencies.
3. Prefer `uv` for fast modern project workflows when the project has no existing standard.
4. Prefer `hatch` for package metadata, build configuration, environment matrices, versioning, and publishing; combine `uv` and `hatch` when that division is clearer.
5. Write docstrings for every function, class, and module that others rely on.
6. Use packages to organize modules and provide stable APIs.
7. Be deliberate about module-scoped deployment configuration.
8. Define root exceptions to insulate callers.
9. Break circular dependencies deliberately.
10. Use warnings to refactor and migrate usage.
11. Use static typing where it prevents bugs and improves collaboration.
12. Prefer mature packaging tools over `zipimport` and `zipapp` for bundling programs.

## Connects To
- **Ch 5**: Function signatures and exceptions are public collaboration surfaces.
- **Ch 10**: Root exceptions, warnings, and traceback clarity support robust APIs.
- **Ch 13**: Tests and static analysis complement each other.

## Official Examples
- [Effective Python example code](https://github.com/bslatkin/effectivepython/tree/main/example_code) covers this chapter in `item_116.py` through `item_125`.
