# PR/MR Description Template

Use this template to build the description body. The description must contain **only** these two sections, in this order: `Summary` and `Motivation`. Do not add any other sections (Key Changes, Breaking Changes, Testing, Deployment Notes, Checklist, etc.).

**IMPORTANT:** All file names (`auth.go`, `db.ts`) and function/identifier names (`validateInput`, `handleLogin`) in the generated description must be wrapped in backticks so they render as highlighted code in GitHub/GitLab markdown.

```markdown
## Summary

{2-4 sentences: what changed, which system/area, what behavior changed — backtick all file/function names}

## Motivation

{The problem being solved, user impact, or business context. Backtick all file/function names.}
{If fixing a bug: what went wrong, how it manifested — backtick all file/function names.}
{If adding a feature: what use case this enables — backtick all file/function names.}
```

## Section Rules

| Section | Include when |
| --- | --- |
| Summary | Always |
| Motivation | Always |

No other sections are allowed. If something notable (breaking change, migration, new env var, testing caveat, deployment step) matters to reviewers, mention it briefly inside `Summary` or `Motivation` rather than adding a new section.

## Title Format

```text
<type>(<scope>): <description>
```

Examples:

- `feat(auth): add JWT token refresh endpoint`
- `fix(api): handle null user in profile endpoint`
- `refactor(db): extract connection pool into shared module`
- `chore(deps): upgrade express to v5`
