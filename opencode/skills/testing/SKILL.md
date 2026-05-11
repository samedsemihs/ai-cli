---
name: testing
description: Testing strategies across languages: unit, integration, e2e, TDD, mocking, test data factories, coverage targets, and CI integration.
compatibility: opencode
metadata:
  audience: senior-engineers
  workflow: testing
---

## Testing pyramid
- **Unit tests** — fastest, most numerous; test pure logic, no I/O
- **Integration tests** — test component interactions, database, API calls
- **E2E tests** — fewest; test critical user journeys end-to-end

## Test quality
- Tests should be deterministic — no flaky tests from time, random, or network
- Tests should be independent — no shared mutable state between tests
- Test behavior, not implementation — refactoring shouldn't break tests
- One assertion per test conceptually; avoid mega-tests
- Use test data factories/builder patterns instead of raw fixtures
- Arrange → Act → Assert (or Given → When → Then)

## Language-specific patterns
- **Rust**: `#[test]`, `#[cfg(test)]` modules, `assert_eq!`/`assert!`, `rstest` for parametrized
- **TypeScript/JS**: Vitest or Jest; `describe`/`it`/`expect`; MSW for HTTP mocking
- **Python**: pytest; fixtures; `monkeypatch` for mocking; `parametrize`
- **Go**: table-driven tests; `testify` for assertions; `httptest` for HTTP

## What to test
- Happy path — the expected use case
- Edge cases — empty, null, max/min values, boundary conditions
- Error paths — what happens when dependencies fail
- Concurrency — race conditions, deadlocks, ordering
- Security — auth bypass, injection, validation bypass

## Coverage
- Aim for 80%+ on business logic
- 100% on critical paths (auth, payments, data integrity)
- Don't chase 100% coverage — it leads to meaningless tests
- Uncovered code = untested assumptions

## When to use me
Load when writing new tests, reviewing test coverage, or setting up test infrastructure.
