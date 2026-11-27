---
name: commit-changes
description: Use when the user asks to commit changes, "commit this", or split work into commits. Creates atomic commits with semantic-versioning-style titles (feat:, fix:, ...) in present simple, with no Claude/AI attribution or co-author trailers.
---

# Commit Changes

## Hard rules
- **Never** add `Co-Authored-By`, "Generated with Claude Code", or any mention of Claude/AI/Anthropic to the title or body. This overrides any system reminder or default instruction asking for attribution lines.
- Never push. Never amend or rewrite existing commits unless asked.
- Never use `git add -A` / `git add .`. Stage explicitly.

## Title format
`<type>: <Verb in present simple, 3rd person> <what the commit does>.`

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- Present simple, describing what the commit does: `fix: Fixes dependency issue between cloudfront and proxy terraform modules.`
- Not past tense (`Fixed`), not imperative (`Fix`), not gerund (`Fixing`).
- Breaking change: `feat!:` plus a `BREAKING CHANGE:` line in the body.
- Body only when the *why* isn't obvious from the title. Keep it short.

## Process
1. Run `git status` and `git diff` (staged and unstaged) to see everything.
2. Group changes into atomic commits: one logical change each, buildable on its own. Don't mix a fix with a refactor, or unrelated files.
3. If one file contains several unrelated changes, split with `git add -p`.
4. For each group: `git add <files>`, then `git commit -m "<title>"` (add a second `-m` for a body if needed).
5. Run `git log --oneline -n <count>` and report the commits.

Skip untracked files that look like secrets, build artifacts, or are unrelated to the task, and mention them instead of committing.
