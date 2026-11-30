# code-quality

Code quality pipeline for Claude Code: SOLID refactoring, TDD workflow, GoF design patterns, performance optimization, and 6 specialist review agents.

## What's included

**Agents (6)**: code-reviewer, refactoring-specialist, architecture-reviewer, test-writer, integration-reviewer, output-evaluator

**Skills (18)**: refactor, optimize, generate-tests, explain, review-plan, qa, investigate, sonarqube, validate-changes, audit-codebase, check-cache-bugs, recipe-template, diagnose, design-patterns (GoF reference + checklists), eval-skills, tdd-workflow, smart-explore, ast-grep-patterns

**Hooks (3)**: output-validator, governance-enforcement-hook, validate-changes

## Hooks

| Hook | Event | Matcher | Effect |
|------|-------|---------|--------|
| `governance-enforcement-hook.sh` | SessionStart | `startup` | Checks project settings and the MCP registry, warns only |
| `validate-changes.sh` | PreToolUse | `Bash` | Warns about unstaged files on `git commit`, never blocks |
| `output-validator.sh` | PostToolUse | `Write\|Edit` | Warns about placeholders and secret-like content. The script also handles Bash output, not wired here to limit warnings |

## Install

```bash
claude plugin install github:FlorianBruniaux/claude-code-plugins/plugins/code-quality
```

## Quick start

```
/refactor      # SOLID violation detection + targeted improvements
/investigate   # Systematic root-cause debugging before any fix
/qa            # Diff-aware web app testing with fix-and-verify loop
```
