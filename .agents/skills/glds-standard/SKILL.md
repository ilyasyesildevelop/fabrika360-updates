---
name: glds-standard
description: Apply Green Labs Developer Standard for versioning, metadata, changelog, tests, documentation and licensing.
---

# Green Labs Developer Standard

Before modifying this project, read the root `AGENTS.md` and `.glds/project.yaml`.

- Use Conventional Commits: `feat`, `fix`, `perf`, `refactor`; use `!` or `BREAKING CHANGE:` for breaking changes.
- Do not manually edit `VERSION`; the installed Git `commit-msg` hook increments it and updates `version.json` and `CHANGELOG.md`.
- Add or update tests for behavior changes and run relevant checks.
- Keep `README.md` accurate. Do not change the license without explicit authorization.
- Do not expose secrets or personal contact data. Use the central developer profile only for approved public metadata.
- Before committing, inspect `git diff --check` and `git status`.
- In the completion report, state tests run and the expected version impact.
