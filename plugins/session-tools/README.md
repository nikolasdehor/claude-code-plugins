# session-tools

Session productivity for Claude Code: cost/token monitoring (ccboard), context catchup, voice refinement, MCP integration templates, config templates, and 7 session hooks.

## What's included

**Skills (17)**: explain, handoff-create, handoff-resume, handoff-update, session-save, catchup, check-cache-bugs, diagnose, routines-discover, autoresearch, learn-alternatives, learn-quiz, learn-teach, ccboard (TUI/Web dashboard), voice-refine, token-audit, mcp-integration-reference

**Hook scripts (10)**: 7 wired automatically, 3 manual. `session-summary-config.sh` is a configuration CLI, not a hook.

## Hooks

| Hook | Event | Matcher | Effect |
|------|-------|---------|--------|
| `rtk-baseline.sh` | SessionStart | all | Saves the RTK baseline (timeout 5 s). No-op without `rtk` |
| `identity-reinjection.sh` | UserPromptSubmit | none | Re-injects `.claude/agent-identity.txt` when its marker is missing. No-op without the file |
| `session-logger.sh` | PostToolUse | all | JSONL activity log under `~/.claude/logs` |
| `subagent-stop.sh` | SubagentStop | all | Logs subagent completion |
| `learning-capture.sh` | Stop | none | One reminder per session |
| `session-summary.sh` | SessionEnd | all | Session summary (timeout 15 s, see below) |
| `auto-rename-session.sh` | SessionEnd | all | Titles the session. When the `timeout` command is on `PATH` (it was not found on the macOS test machine), calls `claude -p` with a Haiku model, which costs API usage; otherwise uses the first message (timeout 30 s, see below) |

**SessionEnd time budget.** SessionEnd hooks share a 1.5 s budget by default, and the [hooks reference](https://code.claude.com/docs/en/hooks#sessionend) states that timeouts set on plugin hooks do not raise it. To give the two SessionEnd hooks time to finish, start Claude Code with `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS=30000`. The script header comments that say a per-hook `timeout` is enough apply to settings files, not to plugins. Disable renaming with `SESSION_AUTORENAME=0`. `auto-rename-session.sh` is also shipped by `devops-pipeline`, and `session-summary.sh` by `session-summary`: with both plugins installed, both copies run.

`jq` is required by most of these hooks.

### Manual installation

These scripts are shipped but not listed in `hooks.json`.

| Script | Why | How to use it |
|--------|-----|---------------|
| `smart-suggest.sh` | A template to customize: its suggestions name commands this plugin does not ship, including a "REQUIRED" `pnpm changelog:add` step on any pull request prompt | Edit the patterns, then register it under UserPromptSubmit |
| `rtk-auto-wrapper.sh` | It changes what commands return. With rtk 1.1.0, `git diff` returned a summary instead of a patch, `find` dropped the `./` prefix, and `git status --porcelain` lost its final newline. It prefixes the whole command line, so redirections receive the changed output | Register it under PreToolUse with matcher `Bash` if you accept this. It returns `updatedInput` without a permission decision, and in auto mode Claude Code [can deny a rewritten call](https://code.claude.com/docs/en/hooks#pretooluse-updatedinput-in-auto-mode). Do not combine it with the hook installed by `rtk init` |
| `tts-selective.sh` | Speaks aloud through your TTS setup; its header installs it as a replacement for `play-tts.sh` | Follow the script header, or register it under Notification |

**Config templates**: MCP configs, team configs, modes, memory patterns

**Workflows**: memory-stack-integration, Remotion quickstart

## Install

```bash
claude plugin install github:FlorianBruniaux/claude-code-plugins/plugins/session-tools
```

## Quick start

```
/catchup         # Restore context after /clear
/ccboard         # Launch cost/session/MCP monitoring dashboard
/diagnose        # Interactive troubleshooting for Claude Code issues
```
