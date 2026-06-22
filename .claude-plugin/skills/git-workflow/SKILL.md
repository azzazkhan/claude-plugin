---
name: git-workflow
description: 'Handles Git commits, PRs, and MR operations. Activates when committing changes, staging files, writing commit messages, opening PRs/MRs, or when the user mentions commit, git, push, stage, pull request, or merge request.'
license: MIT
metadata:
    author: azzazkhan
---

# Git Workflow

## When to Apply

Activate this skill when:

- The user asks to commit changes
- The user asks to stage files or check in code
- Writing commit messages
- Opening, updating, or describing a PR (GitHub) or MR (GitLab)
- Performing any git version control operations

## Commit Message Format

- Always use signed commits: `git commit -S -m "prefix: Message"`
- Single-line commit messages only — no multi-line body, no HEREDOC, no descriptions, no Co-Authored-By trailers
- Keep messages short but declarative
- Commit message (excluding the prefix) must not exceed 60 characters

## Conventional Prefixes

| Prefix      | Usage                                   |
| ----------- | --------------------------------------- |
| `feat:`     | New feature                             |
| `fix:`      | Bug fix                                 |
| `test:`     | Adding or updating tests                |
| `wip:`      | Work in progress                        |
| `doc:`      | Documentation changes                   |
| `break:`    | Breaking change                         |
| `refactor:` | Code refactoring (no behavior change)   |
| `chore:`    | Maintenance tasks, dependencies, config |
| `style:`    | Code style/formatting changes           |

## Staging Files

- Stage specific files by name rather than using `git add -A` or `git add .`
- Never stage files that may contain secrets (`.env`, credentials, etc.)

## Pre-Commit Hooks

- This project uses Husky + lint-staged for automatic formatting on commit
- Do NOT manually run Pint, Prettier, or any formatter before committing — the hooks handle it
- If a pre-commit hook fails, fix the underlying issue and create a NEW commit (never amend)

## Pull Requests & Merge Requests

- **Never add generated-by footers** — no `🤖 Generated with Claude Code`, no `Co-Authored-By: Claude`, no AI attribution lines in commit messages, PR/MR titles, or PR/MR descriptions
- PR/MR title follows the same conventional prefix format as commits: `feat: short description`
- Keep the title under 70 characters
- Description should explain *why*, not re-narrate the diff
- Do not add a "Test plan" section unless the user asks for one

## Safety Rules

- Never force push to master/main
- Never use `--no-verify` or `--no-gpg-sign`
- Never amend commits unless explicitly asked
- Never run destructive git commands (reset --hard, checkout ., clean -f) unless explicitly asked
- Always create new commits rather than amending existing ones
