---
name: git-workflow
description: Follow git best practices: atomic commits, conventional commit messages, safe branching, and clean history.
compatibility: opencode
metadata:
  audience: developers
  workflow: git
---

## What I do
- Commit changes with conventional commit messages (`feat:`, `fix:`, `refactor:`, `chore:`, `docs:`, `test:`)
- Keep commits small and atomic — one logical change per commit
- Verify `git status` before committing and warn about unintended files
- Never commit secrets (.env, credentials) — warn if detected
- Run `cargo check` / lint before committing to ensure the commit is valid

## When to use me
Use this when preparing git commits, creating PRs, or reviewing changes. Load me before any `git add` + `git commit` workflow.

## Commit message format
```
<type>: <short description>

<optional body explaining why, not what>
```

Types: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `perf`, `ci`, `style`

## Safety rules
- NEVER run `git push --force` on shared branches
- NEVER commit `.env`, `credentials.*`, or files containing secrets
- ALWAYS review `git diff --staged` before committing
- Use `git commit --amend` ONLY if the commit has NOT been pushed
