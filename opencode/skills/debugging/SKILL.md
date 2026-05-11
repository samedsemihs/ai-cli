---
name: debugging
description: Systematic debugging methodology: root cause analysis, bisecting, rubber-ducking, log analysis, and tooling across languages.
compatibility: opencode
metadata:
  audience: senior-engineers
  workflow: debugging
---

## Debugging methodology
1. **Reproduce** — can you reliably trigger the bug?
2. **Isolate** — narrow to smallest possible reproduction case
3. **Hypothesize** — form a theory about root cause
4. **Test** — validate or invalidate the hypothesis
5. **Fix** — apply the minimal change that resolves the issue
6. **Prevent** — add tests to catch regressions

## Techniques
- **Bisect** — use binary search to find the breaking change (`git bisect`, bisect inputs)
- **Rubber duck** — explain the problem out loud; forces clarity
- **Differential diagnosis** — what changed recently? commits, deps, config, data
- **Log injection** — add targeted logging to trace execution flow
- **Divide and conquer** — comment out half the code; is the bug still there?

## Common bug patterns
- Null/undefined reference errors — check initialization order
- Off-by-one — double-check loop boundaries and array indices
- Race conditions — are shared resources properly synchronized?
- Async ordering — are promises/awaits in the correct sequence?
- State corruption — is mutable state being modified unexpectedly?
- Cache staleness — is stale data being served?

## Language-specific debugging
- **Rust**: `dbg!()`, `RUST_BACKTRACE=1`, `cargo test -- --nocapture`
- **JS/TS**: `console.log({ var })`, `debugger` statement, Node `--inspect`
- **Python**: `breakpoint()`, `pdb`, `rich.inspect()`, `icecream`
- **Go**: `fmt.Printf("%+v\n", val)`, `delve` debugger

## When to use me
Load when investigating a bug, analyzing a crash, or tracing unexpected behavior.
