---
name: create-mr
description: "Analyze code changes and create GitHub PRs or GitLab MRs with auto-generated title and a description containing only Summary and Motivation. Detects platform from remote URL, analyzes git diff against target branch, determines change type/scope/breaking changes. Use when user asks to create a PR, MR, pull request, or merge request."
---

# Create MR/PR

Analyze git diff against a target branch, generate a PR/MR with auto-title and a description containing only `Summary` and `Motivation`, then submit via `gh` or `glab` CLI.

## When to use

User says: "create a PR", "create an MR", "open a pull request", "make a merge request", "submit changes".

## Workflow

### 1. Ask target branch — CRITICAL: NEVER SKIP THIS STEP

**You MUST always ask the user which branch to merge into. Never guess, never default, never infer from `git branch`. You cannot proceed until the user explicitly provides the target branch name.**

Ask: "Which branch should this merge into?"

Repeat the question if the user says something non-committal like "the usual one" or "same as always." You need the exact branch name.

### 2. Check diff

```bash
git diff <target_branch>...HEAD --stat
git diff <target_branch>...HEAD
```

If no diff, abort with error.
If uncommitted changes exist (`git status --porcelain`), show them and say:
"Uncommitted changes detected. Please commit first or use `/commit`."

### 3. Detect platform

```bash
git remote get-url origin
```

- `github.com` → use `gh`
- `gitlab.com` → use `glab`
- Else → ask user which platform

Verify CLI is installed (`gh --version` or `glab --version`). If missing, error with install instructions.

### 4. Analyze diff

From the diff output, determine:

| Property         | How                                                     |
| ---------------- | ------------------------------------------------------- |
| **Type**         | feat/fix/refactor/chore/docs/test/style/perf            |
| **Scope**        | Module/directory name from changed files                |
| **Breaking**     | `BREAKING CHANGE` in commit msgs or removed public APIs |
| **Migration**    | Presence of migration/DDL files                         |
| **New env vars** | `.env.example` or `process.env` additions               |
| **New deps**     | `package.json`, `requirements.txt`, `go.mod` changes    |

Use these findings for the title and as context when writing `Summary` and `Motivation`. Do not turn them into separate description sections.

### 5. Generate title

Format: `<type>(<scope>): <description>`

Rules:

- Imperative present tense ("add" not "added")
- Under 72 chars
- Lowercase after colon

### 6. Generate description

Pull from the template at `references/description-template.md`.

The description must **always** contain only these two sections, in this order:

1. `## Summary` — what changed, which system/area, what behavior changed.
2. `## Motivation` — the problem being solved, user impact, or business context.

Never add any other sections (e.g. Key Changes, Breaking Changes, Testing, Deployment Notes, Checklist). If something notable — such as a breaking change, migration, new env var, or testing caveat — matters to reviewers, mention it as a sentence inside `Summary` or `Motivation` instead of creating a new section.

### 7. Create PR/MR

```bash
# GitHub
gh pr create --title "<title>" \
  --body "$(cat << 'PRBODY'
<description>
PRBODY
)" \
  --base <target_branch>

# GitLab
glab mr create --title "<title>" \
  --description "$(cat << 'MRBODY'
<description>
MRBODY
)" \
  --target-branch <target_branch>
```

### 8. Return result

Show the URL and a summary:

```text
Created PR: https://github.com/owner/repo/pull/123
Type: feat(auth) — implement JWT login
Target: main
```

## Template

See `references/description-template.md` for the full description template.

## Platform CLI Installation

- **GitHub (`gh`)**: `brew install gh` or <https://cli.github.com>
- **GitLab (`glab`)**: `brew install glab` or <https://gitlab.com/gitlab-org/cli>
