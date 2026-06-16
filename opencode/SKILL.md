---
name: opencode
description: "Delegate coding to OpenCode CLI (features, PR review)."
version: 1.2.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Coding-Agent, OpenCode, Autonomous, Refactoring, Code-Review]
    related_skills: [claude-code, codex, hermes-agent]
---

# OpenCode CLI

Use [OpenCode](https://opencode.ai) as an autonomous coding worker orchestrated by Hermes terminal/process tools. OpenCode is a provider-agnostic, open-source AI coding agent with a TUI and CLI.

## When to Use

- User explicitly asks to use OpenCode
- You want an external coding agent to implement/refactor/review code
- You need long-running coding sessions with progress checks
- You want parallel task execution in isolated workdirs/worktrees
- **Code review** — `opencode run` can review PRs, though output may be verbose; use `opencode pr` if available
- **Quick tasks** — `opencode run` for bounded, non-interactive work
- **Debugging** — Interactive TUI sessions for iterative investigation

## Prerequisites

- OpenCode installed: `npm i -g opencode-ai@latest` or `brew install anomalyco/tap/opencode`
- Auth configured: `opencode auth login` or set provider env vars (OPENROUTER_API_KEY, etc.)
- Verify: `opencode auth list` should show at least one provider
- Git repository for code tasks (recommended)
- `pty=true` for interactive TUI sessions

## Binary Resolution (Important)

Shell environments may resolve different OpenCode binaries. If behavior differs between your terminal and Hermes, check:

```
terminal(command="which -a opencode")
terminal(command="opencode --version")
```

If needed, pin an explicit binary path:

```
terminal(command="$HOME/.opencode/bin/opencode run '...'", workdir="~/project", pty=true)
```

## One-Shot Tasks

Use `opencode run` for bounded, non-interactive tasks:

```
terminal(command="opencode run 'Add retry logic to API calls and update tests'", workdir="~/project")
```

Attach context files with `-f`:

```
terminal(command="opencode run 'Review this config for security issues' -f config.yaml -f .env.example", workdir="~/project")
```

Show model thinking with `--thinking`:

```
terminal(command="opencode run 'Debug why tests fail in CI' --thinking", workdir="~/project")
```

Force a specific model:

```
terminal(command="opencode run 'Refactor auth module' --model openrouter/anthropic/claude-sonnet-4", workdir="~/project")
```

## Interactive Sessions (Background)

For iterative work requiring multiple exchanges, start the TUI in background:

```
terminal(command="opencode", workdir="~/project", background=true, pty=true)
# Returns session_id

# Send a prompt
process(action="submit", session_id="<id>", data="Implement OAuth refresh flow and add tests")

# Monitor progress
process(action="poll", session_id="<id>")
process(action="log", session_id="<id>")

# Send follow-up input
process(action="submit", session_id="<id>", data="Now add error handling for token expiry")

# Exit cleanly — Ctrl+C
process(action="write", session_id="<id>", data="\x03")
# Or just kill the process
process(action="kill", session_id="<id>")
```

**Important:** Do NOT use `/exit` — it is not a valid OpenCode command and will open an agent selector dialog instead. Use Ctrl+C (`\x03`) or `process(action="kill")` to exit.

### TUI Keybindings

| Key | Action |
|-----|--------|
| `Enter` | Submit message (press twice if needed) |
| `Tab` | Switch between agents (build/plan) |
| `Ctrl+P` | Open command palette |
| `Ctrl+X L` | Switch session |
| `Ctrl+X M` | Switch model |
| `Ctrl+X N` | New session |
| `Ctrl+X E` | Open editor |
| `Ctrl+C` | Exit OpenCode |

### Resuming Sessions

After exiting, OpenCode prints a session ID. Resume with:

```
terminal(command="opencode -c", workdir="~/project", background=true, pty=true)  # Continue last session
terminal(command="opencode -s ses_abc123", workdir="~/project", background=true, pty=true)  # Specific session
```

## Common Flags

| Flag | Use |
|------|-----|
| `run 'prompt'` | One-shot execution and exit |
| `--continue` / `-c` | Continue the last OpenCode session |
| `--session <id>` / `-s` | Continue a specific session |
| `--agent <name>` | Choose OpenCode agent (build or plan) |
| `--model provider/model` | Force specific model |
| `--format json` | Machine-readable output/events |
| `--file <path>` / `-f` | Attach file(s) to the message |
| `--thinking` | Show model thinking blocks |
| `--variant <level>` | Reasoning effort (high, max, minimal) |
| `--title <name>` | Name the session |
| `--attach <url>` | Connect to a running opencode server |

## Procedure

1. Verify tool readiness:
   - `terminal(command="opencode --version")`
   - `terminal(command="opencode auth list")`
2. For bounded tasks, use `opencode run '...'` (no pty needed).
3. For iterative tasks, start `opencode` with `background=true, pty=true`.
4. Monitor long tasks with `process(action="poll"|"log")`.
5. If OpenCode asks for input, respond via `process(action="submit", ...)`.
6. Exit with `process(action="write", data="\x03")` or `process(action="kill")`.
7. Summarize file changes, test results, and next steps back to user.

## PR Review Workflow

**Note:** OpenCode versions vary in available subcommands. Verify what the installed binary actually supports with `opencode help` before assuming `pr` or `review` commands exist.

### Option 1: `opencode pr` (Built-in PR command)

If `opencode help` shows `pr` as an available subcommand, use it directly:

```bash
# Fetch PR and start interactive review
opencode pr <number>

# Or fetch PR and run non-interactive review
opencode pr <number> --print "Review this PR for security issues, missing tests, and architecture concerns."
```

**Pros:** Native PR handling, fetches branch automatically.  
**Cons:** Starts interactive TUI by default; use `--print` for non-interactive.

### Option 2: `opencode run` (Manual clone + review)

For non-interactive, one-shot reviews:

```bash
# Clone and review in temp dir
terminal(command="REVIEW=$(mktemp -d) && git clone https://github.com/user/repo.git $REVIEW && cd $REVIEW && git fetch origin pull/<number>/head:pr-<number> && git checkout pr-<number> && opencode run 'Review this PR vs main. Report bugs, security risks, test gaps, and style issues.'", timeout=300)
```

**Pros:** Full control over review process, can attach specific files.  
**Cons:** More verbose output than Antigravity; may need post-processing.

### Option 3: `opencode run` in existing repo

If you already have the repo checked out:

```bash
terminal(command="cd /path/to/repo && git fetch origin pull/<number>/head:pr-<number> && git checkout pr-<number> && opencode run 'Review the current branch vs main. Focus on: security, tests, architecture. Output in table format.'", timeout=300)
```

### Comparison with Antigravity for Reviews

| Aspect | OpenCode | Antigravity |
|--------|----------|-------------|
| Speed | Slower (5-10 min) | Faster (2-3 min) |
| Output | Verbose, narrative | Structured tables |
| File attach | Yes (`-f`) | No |
| Session | Persistent | Stateless |
| **Best for** | Deep dive with context | Quick structured review |

**Recommendation:** For quick PR reviews, use Antigravity (`agy --print`). For reviews requiring specific file context or deep investigation, use OpenCode (`opencode run -f ...`).

## Parallel Work Pattern

Use separate workdirs/worktrees to avoid collisions:

```
terminal(command="opencode run 'Fix issue #101 and commit'", workdir="/tmp/issue-101", background=true, pty=true)
terminal(command="opencode run 'Add parser regression tests and commit'", workdir="/tmp/issue-102", background=true, pty=true)
process(action="list")
```

## Session & Cost Management

List past sessions:

```
terminal(command="opencode session list")
```

Check token usage and costs:

```
terminal(command="opencode stats")
terminal(command="opencode stats --days 7 --models anthropic/claude-sonnet-4")
```

## Pitfalls

- **Verify available subcommands before assuming they exist.** `opencode pr` and other commands may not exist in the installed version. Run `opencode help` to check what the binary actually supports.
- Interactive `opencode` (TUI) sessions require `pty=true`. The `opencode run` command does NOT need pty.
- `/exit` is NOT a valid command — it opens an agent selector. Use Ctrl+C to exit the TUI.
- PATH mismatch can select the wrong OpenCode binary/model config.
- If OpenCode appears stuck, inspect logs before killing:
  - `process(action="log", session_id="<id>")`
- Avoid sharing one working directory across parallel OpenCode sessions.
- Enter may need to be pressed twice to submit in the TUI (once to finalize text, once to send).
- **PR/code review verbosity:** `opencode run` for large reviews often produces verbose, unstructured output that mixes file reads, intermediate shell commands, and the final review in a single hard-to-parse stream. It may also prefix every terminal line with a toolchain marker (e.g. `rtk`) when the RTK plugin is active. For structured, concise PR reviews, prefer `opencode pr` (if available) or delegate to an agent with cleaner non-interactive output such as Antigravity (`agy --print`).
- **Review timeout:** One-shot review commands that run tests or compile may exceed the default `--print-timeout` (5 min). Increase it or use a background TUI session for long-running review tasks.
- **Implementation vs review:** OpenCode excels at implementation (writing code, refactoring) but can be overkill for pure analysis. For analysis tasks, consider Antigravity for faster, more structured output.

## Verification

Smoke test:

```
terminal(command="opencode run 'Respond with exactly: OPENCODE_SMOKE_OK'")
```

Success criteria:
- Output includes `OPENCODE_SMOKE_OK`
- Command exits without provider/model errors
- For code tasks: expected files changed and tests pass

## Rules

1. Prefer `opencode run` for one-shot automation — it's simpler and doesn't need pty.
2. Use interactive background mode only when iteration is needed.
3. Always scope OpenCode sessions to a single repo/workdir.
4. For long tasks, provide progress updates from `process` logs.
5. Report concrete outcomes (files changed, tests, remaining risks).
6. Exit interactive sessions with Ctrl+C or kill, never `/exit`.

---

## Orchestration Patterns

### One-Shot Implementation Workflow

1. **Verify readiness:** `opencode auth list`, `git status`
2. **Run task:** `opencode run 'Implement ...'` with `timeout=300`
3. **Hermes verification:** Check `git diff --stat`, run tests, run type-checker
4. **Iterate if needed:** Fix issues with follow-up `opencode run` commands

### Interactive Debugging Workflow

For complex bugs requiring multiple investigation steps:

```bash
# Start interactive session
terminal(command="opencode", workdir="/path/to/repo", background=true, pty=true)
# Returns session_id

# Send initial prompt
process(action="submit", session_id="<id>", data="Debug why tests fail in CI but pass locally.")

# Check progress
process(action="poll", session_id="<id>")

# Send follow-up
process(action="submit", session_id="<id>", data="Check the Firestore mock in test-setup.ts.")

# Exit
process(action="write", session_id="<id>", data="\x03")
```

### Parallel Work Pattern

Run multiple independent tasks simultaneously:

```bash
# Task 1
terminal(command="opencode run 'Fix issue #101'", workdir="/tmp/issue-101", background=true, pty=true)

# Task 2
terminal(command="opencode run 'Add parser tests'", workdir="/tmp/issue-102", background=true, pty=true)

# Monitor
process(action="list")
```

### Verification Checklist

Before trusting OpenCode output:
- [ ] Check `git diff --stat` to see what files changed
- [ ] Run tests independently
- [ ] Run type-checker independently
- [ ] Review the actual diff for quality
- [ ] Verify no unintended files modified
- [ ] Distinguish pre-existing vs. newly introduced issues

## References

- `references/opencode-vs-antigravity.md` — Detailed comparison with examples
- `references/implementation-patterns.md` — Common implementation task templates
