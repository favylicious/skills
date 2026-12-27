---
name: git
description: Git conventions for commits, pushes, and pull requests. Use when staging, committing, splitting changes, writing a commit message, pushing, or working with GitHub.
---

# Git

- Preserve unrelated user changes. Commit and push only when requested.
- Split independent changes into focused commits; keep implementation and its
  tests together. Each commit should leave the project working.
- Use `<type>(<scope>): <concise imperative description>`, with `feat`, `fix`,
  `refactor`, `chore`, `docs`, or `test` as appropriate. Add a body when useful.
- Before committing, inspect staged filenames and run relevant checks. Exclude
  private environment files and generated dependencies.
- Use GitHub CLI (`gh`) for GitHub operations. Write PR bodies with the `pr`
  skill when it is available.
