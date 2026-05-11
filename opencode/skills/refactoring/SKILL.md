---
name: refactoring
description: Safe, incremental refactoring patterns: extract method, rename, simplify conditionals, eliminate duplication, and improve structure without breaking functionality.
compatibility: opencode
metadata:
  audience: senior-engineers
  workflow: refactoring
---

## Refactoring rules
1. **Tests first** — ensure existing tests pass before starting
2. **Small steps** — each change should be atomic and reversible
3. **Run tests after every change** — catch breakage immediately
4. **Don't mix refactoring with features** — separate PRs
5. **Commit often** — easy to revert a single step

## Common refactorings
- **Extract function** — break large functions into smaller, named ones
- **Rename** — improve clarity; use IDE refactoring tools when possible
- **Replace conditional with polymorphism** — strategy/state patterns over if-else chains
- **Replace magic number with constant/enum** — document intent
- **Introduce parameter object** — group related params into a struct/class
- **Decompose conditional** — extract complex boolean expressions into named functions
- **Remove dead code** — unused variables, unreachable branches, commented-out code
- **Inline variable** — remove unnecessary intermediate variables
- **Replace loop with pipeline** — `.map()`, `.filter()`, `.reduce()` over manual loops

## Code smells to fix
- Duplicated code — extract shared logic
- Long parameter lists — group into objects
- Feature envy — method uses another class's data more than its own
- Divergent change — one class changes for multiple reasons
- Shotgun surgery — one change requires editing many classes
- Primitive obsession — using primitives instead of domain types
- Switch statements — consider polymorphism

## Safety net
- Always run the full test suite before and after
- Use compiler/type checker to catch issues (cargo check, tsc --noEmit)
- Run linters (clippy, eslint, ruff) — they catch common issues
- If no tests exist, add characterization tests first

## When to use me
Load when cleaning up code, improving structure, or reducing technical debt.
