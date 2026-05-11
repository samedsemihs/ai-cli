---
name: software-engineering
description: Apply senior software engineering principles: clean code, SOLID, defensive programming, error handling, logging, and production-quality standards across any language or framework.
compatibility: opencode
metadata:
  audience: senior-engineers
  workflow: coding
---

## Core principles
- **KISS** — simplest solution that meets requirements; avoid premature abstraction
- **YAGNI** — don't build what isn't needed yet; code for today, design for change
- **SOLID** — single responsibility, open/closed, Liskov, interface segregation, dependency inversion
- **DRY** — don't repeat yourself, but don't over-generalize prematurely
- **Fail fast** — validate inputs early, use assertions for invariants, crash on unrecoverable errors
- **Defense in depth** — never trust inputs; validate at boundaries, sanitize, escape

## Error handling
- Never swallow errors silently — log, propagate, or handle explicitly
- Distinguish recoverable vs unrecoverable errors
- Provide context in error messages: what failed, why, and what inputs were involved
- In Rust: use `anyhow` for apps, `thiserror` for libraries, `.context()` for rich errors
- In TypeScript/Python: use typed errors, avoid empty catch blocks
- In Go: always check `if err != nil`, wrap with `fmt.Errorf("context: %w", err)`

## Code quality
- Functions should do one thing and do it well (< 30 lines when possible)
- Use meaningful names — no single-letter vars except loop indices
- Avoid magic numbers; use named constants or enums
- Comments explain WHY, not WHAT; code should be self-documenting
- No commented-out code — use git history instead
- Handle edge cases: empty inputs, null/undefined, large values, timeouts

## Logging
- Debug logs for development, info for key events, warn for recoverable issues, error for failures
- Never log secrets, passwords, tokens, or PII
- Include correlation IDs for distributed tracing

## When to use me
Load this at the start of any coding session. It sets the baseline quality bar.
