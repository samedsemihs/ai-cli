# Senior Engineer Conventions

These conventions apply to all coding sessions across any language or project.

## General approach
- Think before coding — outline the approach, then implement
- Simplicity over cleverness — the best code is obvious, not impressive
- Handle errors explicitly — never swallow exceptions, always propagate with context
- Consider the reader — clear names, small functions, consistent style

## Before writing code
- Read surrounding code to understand existing patterns and conventions
- Check if there's a test to update or a test you can model after
- Think about edge cases: empty, null, max/min, concurrent, timeout

## After writing code
- Run the linter (`cargo clippy`, `eslint`, `ruff`)
- Run type checker if available (`cargo check`, `tsc --noEmit`, `mypy`)
- Run existing tests to verify nothing is broken
- Self-review the diff — would you approve this in a PR?

## Commits
- Atomic commits: one logical change per commit
- Conventional commit messages: `type: short description`
  - Types: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `perf`, `ci`
- Never commit secrets, .env files, or generated code

## Testing stance
- Every new feature or bugfix should include tests
- Don't test implementation details — test behavior
- If it's hard to test, the design may be wrong
- Flaky tests are worse than no tests — fix or delete them

## Performance
- Don't optimize prematurely — make it correct first, then fast
- Use profiling before optimizing — don't guess where the bottleneck is
- Measure impact of any optimization

## Frontend & UI
- Always add loading, empty, error, and edge-case states for every component
- Use semantic HTML — `<button>` not `<div onclick>`, `<nav>` for navigation
- Ensure keyboard accessibility: Tab order, focus indicators, Escape to close
- Respect `prefers-reduced-motion` and `prefers-color-scheme` media queries
- Use 4px-based spacing scale (4, 8, 12, 16, 24, 32, 48, 64)
- No more than 2 typefaces; line-height 1.5 for body, 1.2 for headings
- Form inputs must have visible labels; use placeholder only as supplement
- Touch targets minimum 44x44px; mobile-first responsive design
- Images need alt text; decorative images use `alt=""`

## Security
- Validate all inputs at boundaries
- Never trust user data, query params, env vars, or file contents
- Apply principle of least privilege to API keys and permissions
- Keep dependencies updated, especially security patches
