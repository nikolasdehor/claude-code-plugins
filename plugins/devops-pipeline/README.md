# devops-pipeline

CI/CD automation for Claude Code: git worktrees, deploy pipeline, canary monitoring, auto-format/test hooks, and GitHub Actions templates.

## What's included

**Hook scripts (8 bash)**: 7 wired automatically, 1 manual. A PowerShell `auto-format.ps1` is also shipped and not wired.

## Hooks

| Hook | Event | Matcher | Effect |
|------|-------|---------|--------|
| `setup-init.sh` | Setup | all | Project checks. Runs only with `claude --init-only`, `-p --init` or `-p --maintenance` |
| `auto-format.sh` | PostToolUse | `Write\|Edit` | Formats the edited file when a formatter is available |
| `typecheck-on-save.sh` | PostToolUse | `Write\|Edit` | Reports TypeScript errors |
| `test-on-change.sh` | PostToolUse | `Write\|Edit` | Runs the matching test file and reports failures |
| `auto-checkpoint.sh` | Stop | none | Stores a `git stash` snapshot of tracked changes, working tree untouched |
| `auto-rename-session.sh` | SessionEnd | all | Titles the session. When the `timeout` command is on `PATH` (it was not found on the macOS test machine), calls `claude -p` with a Haiku model, which costs API usage; otherwise uses the first message (timeout 30 s) |
| `notification.sh` | Notification | all | macOS sound and notification |

SessionEnd hooks share a 1.5 s budget by default, and the [hooks reference](https://code.claude.com/docs/en/hooks#sessionend) states that timeouts set on plugin hooks do not raise it. For `auto-rename-session.sh` to finish, start Claude Code with `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS=30000`. Disable it with `SESSION_AUTORENAME=0`. `session-tools` ships the same script: with both plugins installed, both copies run.

### Manual installation

`pre-commit-evaluator.sh` is a Git pre-commit hook, not listed in `hooks.json`: it evaluates the staged diff and exits 1 to refuse a commit, which does not block a Claude Code tool call. Copy it to `.git/hooks/pre-commit`, `chmod +x` it, and set `CLAUDE_PRECOMMIT_EVAL=1` to enable it. Each evaluation calls the `claude` CLI and costs API usage.

**Workflows**: database-branch-setup

**Skills (13)**: ci-all, ci-pipeline, ci-status, ci-tests, canary, land-and-deploy, ship, commit, sandbox-status, git-worktree, git-worktree-clean, git-worktree-remove, git-worktree-status

**GitHub Actions templates**, **integrations**, and **utility scripts**

## Install

```bash
claude plugin install github:FlorianBruniaux/claude-code-plugins/plugins/devops-pipeline
```

## Quick start

```
/ci-all          # Full local CI (tests + typecheck + push + pipeline URL)
/ship            # Pre-deployment verification checklist
/land-and-deploy # Merge PR → wait CI → verify deploy → canary
```
