# security-suite

Security auditing pipeline for Claude Code: OWASP vulnerability scanning, multi-agent cyber defense, threat detection, and 11 auto-wired hooks.

## What's included

**Agents (7)**: security-auditor, security-patcher, anomaly-detector, log-ingestor, risk-classifier, threat-reporter, cyber-defense pipeline (4-stage)

**Skills (8)**: security, security-audit, security-check, update-threat-db, sandbox-status, cyber-defense-team, security-checklist, eval-rules

**Hook scripts (14 bash)**: 11 wired automatically, 3 manual. A PowerShell `security-check.ps1` is also shipped and not wired.

## Hooks

| Hook | Event | Matcher | Effect |
|------|-------|---------|--------|
| `file-guard-mcp.sh` | SessionStart | `startup` | Warns about MCP config changes and risky entries |
| `claudemd-scanner.sh` | SessionStart | `startup` | Warns about suspicious text in `CLAUDE.md` and `.claude/*.md` |
| `privacy-warning.sh` | SessionStart | `startup` | Data privacy reminder |
| `dangerous-actions-blocker.sh` | PreToolUse | `Bash` | Blocks destructive commands, publication, credential file references |
| `security-check.sh` | PreToolUse | `Bash` | Blocks commands containing secret-like assignments or `sk-`/`pk_` keys |
| `sandbox-validation.sh` | PreToolUse | `Bash` | Blocks only with `SANDBOX_VALIDATION_STRICT=true`, when sandbox validation fails |
| `security-gate.sh` | PreToolUse | `Write\|Edit` | Blocks hardcoded secrets and injection patterns in source files |
| `unicode-injection-scanner.sh` | PreToolUse | `Write\|Edit` | Blocks invisible, bidirectional and ANSI characters. Requires `perl`, blocks without it |
| `permission-request.sh` | PermissionRequest | `Bash\|Write\|Edit` | Logs requests, denies writes under a `production/` directory, warns on `sudo` |
| `output-secrets-scanner.sh` | PostToolUse | `Bash` | Warns about secrets in command output |
| `governance-enforcement-hook.sh` | PostToolUse | `Edit\|Write` | Audit log, warns on sensitive files |

`jq` is required. Without it the PreToolUse gates fail with a non-blocking error or exit 0, so tool calls go ahead unchecked. This includes `unicode-injection-scanner.sh`, which stops at its first `jq` call.

Known limits of the gates:

- `security-gate.sh` is a line-based pattern match. It misses a SQL statement whose keywords and interpolation sit on different lines. Hardcoded test credentials in source files are blocked.
- `unicode-injection-scanner.sh` allows a leading BOM and the joiner inside composed emoji. It still blocks U+200C, which Persian and some other scripts use.
- `security-check.sh` does not block bare hexadecimal strings, so a hex API key without a keyword is not detected.
- `dangerous-actions-blocker.sh` also blocks any file name ending in `.env` (for example `prod.env`).

### Manual installation

These scripts are shipped but not listed in `hooks.json`.

| Script | Why | How to use it |
|--------|-----|---------------|
| `pre-commit-secrets.sh` | A Git pre-commit hook: it reads the Git index, not hook input, and exits 1, which does not block a Claude Code tool call | Copy to `.git/hooks/pre-commit` and `chmod +x` it |
| `prompt-injection-detector.sh` | Blocks ordinary commands: commit messages or titles that mention "bypass", "debug mode" or "maintenance mode", phrases such as "this is a test" or "you are now", and a `find` for shell scripts inside command substitution | Review its pattern lists, then register it under PreToolUse with matcher `Bash`. Its Write, Edit and WebFetch branches were not tested |
| `repo-integrity-scanner.sh` | Blocks reading ordinary files: a README with a `prettier-ignore` comment or "you are now" in its text, a `package.json` whose scripts contain `bash`, `publish`, `rsync` or a command substitution, a `.claude/settings.json` with a hook command | Fix the patterns first, then register it under PreToolUse with matcher `Read` |

## Install

```bash
claude plugin install github:FlorianBruniaux/claude-code-plugins/plugins/security-suite
```

## Quick start

```
/security-audit          # Full scored security audit (2-5 min)
/security-check          # Quick scan against threat DB (~30s)
/security                # OWASP Top 10 rapid assessment
```
