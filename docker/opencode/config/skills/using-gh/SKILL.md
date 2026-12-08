---
name: using-gh
description: "GitHub CLI surface allowed by Thor's server-side gh policy. Append-only: Thor can create PRs, comments, and non-approval reviews but cannot approve, merge, edit, or delete prior artifacts."
---

## Posture

All `gh` commands go through a server-side policy which enforces:

- **Append-only writes.** Create PRs, post PR/issue comments, submit `--comment`/`--request-changes` reviews, create and edit issue artifacts (versioned, so edits keep history). Issue creation is supported only after human approval. Approval, merge, edit, and delete are human gates.
- **`cd` into the target worktree** before running write commands — repo-targeting flags aren't part of the supported surface. For cross-repo API reads, use explicit REST endpoints such as `repos/<owner>/<repo>/...`.
- **Stdin prose bodies only.** For GitHub PR/issue/comment/review prose bodies, use `gh ... --body-file -`: it takes the Markdown body on stdin. Feed it with a quoted heredoc (see below).
- **`gh api` is a small explicit subset.** REST implicit GET reads are allowed with output shaping.
- **PR review through the worktree.** `gh pr diff` is fine for a quick scan; a fetched worktree gives the deeper surface (tests, grep, build). See `using-git` for the fetch + worktree-add pattern.

Anything not listed below — or any unsupported flag combination — returns a policy denial; treat that as the authoritative signal.

## Structured commands

### `gh pr diff`

Read-only PR file/patch view. `gh pr diff <N> [--patch] [--name-only]` is allowed. For a fuller review surface (tests, build, grep), prefer the fetch + worktree pattern above.

### `gh pr create`

Required: `--title`/`-t` plus `--body-file -`. Optional: `--base`/`-B`, `--head`/`-H`, `--draft`, `--label`/`-l` (repeatable), `--assignee`/`-a` (repeatable), `--reviewer`/`-r` (repeatable).

```bash
gh pr create --title "..." --body-file - <<'EOF'
...markdown body...
EOF
```

Use the quoted delimiter `<<'EOF'` (not `<<EOF`) so backticks and `$()` are not interpolated.

`--head` must equal the branch implied by cwd (`/workspace/worktrees/<repo>/<branch>`) — the explicit form of the default that `gh pr create` would pick anyway. To PR from a different branch, `cd` into that worktree first.

### `gh issue create`

Required: `--title`/`-t` plus `--body-file -`. Optional: `--label`/`-l` (repeatable), `--assignee`/`-a` (repeatable), `--milestone`/`-m`, `--parent` (parent issue number or URL for a sub-issue). Issue creation requires human approval: calling it returns an action ID instead of creating the issue; check status with `approval status <action-id>` for the approved result.

### `gh pr comment`

Required: numeric PR selector plus `--body-file -`. Use this for PR conversation-level replies.

### `gh issue comment`

Required: numeric issue selector plus `--body-file -`. For PR conversation comments, prefer `gh pr comment`; both comment paths receive Thor's traceability footer.

### `gh issue artifact`

Working material attached to an issue (investigations, design notes, review rounds). Selectors are numeric: issue number, then artifact number.

- `gh issue artifact list <issue>`: optional `--type`, `--limit`/`-L`, `--json`, `--jq`/`-q`, `--template`/`-t`.
- `gh issue artifact view <issue> <artifact>`: optional `--version`, `--json`, `--jq`/`-q`, `--template`/`-t`.
- `gh issue artifact create <issue> --body-file -`: optional `--name`, `--type`.
- `gh issue artifact edit <issue> <artifact>`: `--body-file -` (replaces the content; GitHub keeps earlier versions), `--name`, or both.

### `gh pr review`

Required: `--body-file -` and exactly one of `--comment`/`-c` or `--request-changes`/`-r`. Optional positional selector: numeric PR number only.

### `gh run rerun`

Required: numeric run ID. Optional: `--failed` (rerun only failed jobs), `--debug`.

### `gh run download`

Required: numeric run ID. Optional: `--dir`/`-D <path>`, `--name`/`-n <artifact>` (repeatable), `--pattern`/`-p <glob>` (repeatable).

### `gh workflow run`

Required: workflow selector (workflow file name or numeric ID, positional, no flag-leading values). Optional: `--ref <branch>`, and repeatable workflow inputs via `-f key=value` (raw string) or `-F key=value` (typed: number, boolean, null, or `@file` to load from disk).

### `gh api`

REST read path: implicit GET only. Required: REST endpoint as the first positional argument. Optional flags: `--jq`/`-q`, `--template`/`-t`, `--silent`, `--include`/`-i`, and `--paginate` (follow `Link` headers across pages).

For prose writes, use the structured PR/issue/comment/review commands with `--body-file -`.

## Read-only (passthrough) commands

- `gh auth status`
- `gh cache list`
- `gh issue list`
- `gh issue view`
- `gh label list`
- `gh pr checks`
- `gh pr diff`
- `gh pr list`
- `gh pr status`
- `gh pr view` (numeric selectors and PR URLs are both allowed on the read path)
- `gh repo view`
- `gh release list`
- `gh run list`
- `gh run view`
- `gh run watch`
- `gh search code`
- `gh search issues`
- `gh search prs`
- `gh search repos`
- `gh workflow list`
- `gh workflow view`

## Additional constrained read-only commands

- `gh release view <tag|latest> ...`
