---
name: code-review
description: Senior-level code review: identify security vulnerabilities, performance bottlenecks, maintainability issues, missing tests, edge cases, and architectural concerns.
compatibility: opencode
metadata:
  audience: senior-engineers
  workflow: code-review
---

## Review checklist
Before approving any change, verify:

### Security
- Input validation on all external inputs (API params, file uploads, env vars)
- SQL injection, XSS, CSRF, path traversal vulnerabilities
- Secrets or credentials in code, config, or logs
- Authentication/authorization bypass risks
- Dependency vulnerabilities (check for known CVEs)

### Correctness
- Edge cases: null/empty, negative numbers, large inputs, concurrent access
- Error paths are tested, not just happy path
- Race conditions in concurrent/async code
- Off-by-one errors in loops and array indexing
- Integer overflow/underflow in calculations

### Performance
- N+1 queries in database access patterns
- Unnecessary allocations or copies in hot paths
- Missing indexes or inefficient queries
- Blocking I/O in async contexts
- Memory leaks (unbounded collections, unclosed resources)

### Maintainability
- Clear, descriptive names for functions, variables, types
- Functions are small and single-purpose
- No dead code or commented-out blocks
- Consistent style with existing codebase conventions
- Adequate test coverage for critical paths

### Testing
- Unit tests for business logic
- Integration tests for external dependencies
- Test edge cases, not just happy path
- Tests are deterministic and fast

## When to use me
Load before reviewing PRs, after generating significant code, or when validating changes before commit.
