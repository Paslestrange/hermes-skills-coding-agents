---
name: antigravity
description: "Antigravity CLI (agy): operate, orchestrate, and debug the Gemini-powered autonomous coding agent."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Coding-Agent, Antigravity, CLI, PR-Review, Code-Audit]
---

# Antigravity

Operate and orchestrate the Antigravity CLI (`agy`), a Gemini-powered autonomous coding agent for structured reviews, audits, and quick implementations.

## When to Use

- **Code review** — structured, table-formatted reviews with severity ratings
- **Architecture analysis** — coupling, component size, separation of concerns
- **Quick implementation** — bounded tasks under 5-10 minutes
- **Any task needing concise output** — Antigravity is terse; OpenCode is verbose

## When NOT to Use

- Long-running implementation (30+ min) — 5-minute `--print` timeout
- Interactive debugging — no TUI mode; use OpenCode
- Multi-file refactoring — better for analysis than large edits
- Tasks requiring specific models — always uses Gemini
- Tasks requiring file attachments — no `-f` equivalent

## Quick Start

```bash
# Verify install
agy --version

# One-shot analysis
agy --print "Review this codebase for security issues"

# Extend timeout for large repos
agy --print-timeout 10m --print "Analyze architecture of /path/to/repo"
```

## Core Commands

| Command | Purpose |
|---------|---------|
| `agy --print '<prompt>'` | One-shot analysis, review, audit |
| `agy --print-timeout 10m` | Extend timeout |
| `agy --dangerously-skip-permissions` | Auto-approve (caution) |
| `agy plugin list` | List plugins |
| `agy update` | Update CLI |

## In-Session Slash Commands

- `/config`, `/settings`, `/permissions` — configuration
- `/skills`, `/agents`, `/tasks` — management
- `/resume`, `/rewind`, `/clear` — session control
- `!` — run terminal command directly
- `?` — help

## Core Paths

- Binary: `agy`
- App data: `~/.gemini/antigravity-cli/`
- Settings: `~/.gemini/antigravity-cli/settings.json`
- Logs: `~/.gemini/antigravity-cli/log/cli-*.log`
- Conversations: `~/.gemini/antigravity-cli/conversations/`

## PR Review Workflow
```bash
# PR Review (bugs, style, architecture) 
agy --print "Review PR #<number> from https://github.com/<owner>/<repo>.git.
Clone the repo, fetch the PR branch, and provide a detailed code review covering:
1) Bugs and logic errors, 2) Missing test coverage, 3) Architecture concerns, 4) Style issues.
Use table format with severity ratings (Critical/High/Medium/Low)."

# Architecture review
agy --print "Analyze the architecture of /path/to/repo.
Identify: god classes, tight coupling, missing abstractions, duplicate logic.
Suggest concrete refactorings."
```

```bash
agy --print "Analyze the architecture of /path/to/repo.
Identify: god classes, tight coupling, missing abstractions, duplicate logic.
Suggest concrete refactorings."
```

## Antigravity vs OpenCode

| Criterion | Antigravity | OpenCode |
|-----------|-------------|----------|
| Output | Terse, structured tables | Verbose, narrative |
| PR Review | ⭐⭐⭐ Excellent | ⭐⭐ Good |
| Implementation | ⭐⭐ Limited | ⭐⭐⭐ Excellent |
| Interactive debug | ❌ No TUI | ⭐⭐⭐ TUI |
| Model | Gemini only | Any provider |
| Speed | ⭐⭐⭐ Fast | ⭐⭐ Medium |

**Rule of thumb:** Analysis/review/audit → Antigravity. Implementation/refactoring → OpenCode.

## Pitfalls

- Always use `--print` for non-interactive execution; bare `agy` requires a TTY
- Default timeout is 5 minutes; extend for large repos
- Each `--print` is stateless; no session persistence
- Cannot attach specific files; reads working directory only
- **Security vulnerability analysis is refused by Gemini policy** — use OpenCode with a non-Gemini model for security audits

## Verification

1. `command -v agy`
2. `agy --version`
3. `agy --print 'Respond with exactly: AGY_SMOKE_OK'`
4. `read_file` on `~/.gemini/antigravity-cli/settings.json`
5. `read_file` on latest `~/.gemini/antigravity-cli/log/cli-*.log`

## References

- `references/antigravity-vs-opencode.md` — Detailed comparison
- `references/pr-review-template.md` — Copy-paste prompt templates
- `references/cli-docs.md` — Condensed getting-started notes
