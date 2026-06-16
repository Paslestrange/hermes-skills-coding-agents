# Agent Decision Matrix: OpenCode vs Antigravity

## Quick Decision Tree

```
Is the task analysis/review/audit?
  ├── Yes → Is speed critical?
  │         ├── Yes → Antigravity (--print)
  │         └── No  → OpenCode (run) or Antigravity
  └── No (implementation/debugging) → Is it interactive/iterative?
            ├── Yes → OpenCode (TUI mode)
            └── No  → Is it quick (< 10 min, < 5 files)?
                      ├── Yes → Antigravity (--print)
                      └── No  → OpenCode (run)
```

## Detailed Comparison

| Criterion | Antigravity | OpenCode |
|-----------|-------------|----------|
| **Output style** | Terse, structured tables | Verbose, narrative with reasoning |
| **Speed** | ⭐⭐⭐ Fast (2-3 min) | ⭐⭐ Medium (5-10 min) |
| **PR Review** | ⭐⭐⭐ Excellent (structured) | ⭐⭐ Good (too chatty) |
| **Architecture Analysis** | ⭐⭐⭐ Excellent | ⭐⭐ Good |
| **Quick Implementation** | ⭐⭐⭐ Good (bounded tasks) | ⭐⭐⭐ Good |
| **Complex Implementation** | ⭐⭐ Limited (timeout) | ⭐⭐⭐ Excellent (long-running) |
| **Interactive Debug** | ❌ No TUI | ⭐⭐⭐ TUI with sessions |
| **Refactoring** | ⭐⭐ Limited | ⭐⭐⭐ Excellent |
| **Security Audit** | ❌ Refused by Gemini policy | ⭐⭐⭐ Possible (model-dependent) |
| **Model choice** | Gemini only | Any provider (OpenRouter, etc.) |
| **File attachments** | ❌ No | ⭐⭐⭐ `-f` flag |
| **Session persistence** | ❌ Stateless | ⭐⭐⭐ Sessions, resume |
| **Cost tracking** | None | `opencode stats` |
| **Native tooling** | Basic | Rich (plugins, MCP, export) |

## Use Case Scenarios

### Scenario 1: Quick PR Review
**Task:** Review a 500-line PR for security issues  
**Best:** Antigravity  
**Why:** 2-minute turnaround, structured severity tables

```bash
agy --print "Review PR #123 from https://github.com/user/repo.git. Focus on security. Table format."
```

### Scenario 2: Deep PR Review with Context
**Task:** Review a complex PR, need to attach design docs  
**Best:** OpenCode  
**Why:** Can attach files (`-f design.md`), persistent session

```bash
opencode run -f design.md "Review PR #123 with context from design.md"
```

### Scenario 3: Implement New Feature
**Task:** Add OAuth2 login flow (multiple files, tests)  
**Best:** OpenCode  
**Why:** Long-running, iterative, can run tests incrementally

```bash
opencode run "Implement OAuth2 login in src/auth/. Add tests. Run npm test."
```

### Scenario 4: Quick Bug Fix
**Task:** Fix null pointer in one file  
**Best:** Antigravity  
**Why:** Fast, concise, no session overhead

```bash
agy --print "Fix null pointer in src/utils.ts line 45. Run tests."
```

### Scenario 5: Interactive Debugging
**Task:** Investigate why tests fail in CI but pass locally  
**Best:** OpenCode  
**Why:** TUI mode, multiple investigation steps, session persistence

```bash
opencode  # Start TUI
# Then interactively investigate
```

### Scenario 6: Security Audit
**Task:** Audit entire codebase for vulnerabilities  
**Best:** Both (hybrid)  
**Why:** Antigravity for quick scan, OpenCode for deep dive on critical findings

```bash
# Step 1: Quick scan
agy --print "Audit /path/to/repo for security issues. Table format."

# Step 2: Deep dive on critical findings
opencode run "Investigate the hardcoded key issue found in src/auth.ts. Propose fix."
```

## Hybrid Pattern

For complex projects, use both agents in sequence:

1. **Antigravity** — Quick scan/review to identify issues (2 min)
2. **Hermes** — Verify findings, run tests, check line numbers (1 min)
3. **OpenCode** — Deep implementation/fix for critical issues (10+ min)

Example:
```bash
# Step 1: Antigravity identifies issues
agy --print 'Review PR #<number> for security issues'

# Step 2: Hermes verifies
terminal(command="grep -n 'hardcoded' src/services/*.ts")
terminal(command="npm test")

# Step 3: OpenCode fixes
opencode run 'Fix the hardcoded key in AuthService.ts and add tests'
```

## Command Equivalents

| Task | Antigravity | OpenCode |
|------|-------------|----------|
| PR Review | `agy --print 'Review PR #...'` | `opencode run 'Review PR #...'` or `opencode pr <number>` |
| Security Audit | `agy --print 'Audit for security...'` | `opencode run 'Audit for security...'` |
| Quick Fix | `agy --print 'Fix bug in...'` | `opencode run 'Fix bug in...'` |
| Implementation | `agy --print 'Implement...'` (bounded) | `opencode run 'Implement...'` |
| Interactive Debug | Not supported | `opencode` (TUI) |
| Attach Files | Not supported | `opencode run -f file.ts '...'` |
| Continue Session | Not supported | `opencode -c` |

## Anti-Patterns

| Don't | Do Instead |
|-------|-----------|
| Use OpenCode for quick 2-minute checks | Use Antigravity `--print` |
| Use Antigravity for 30-minute refactoring | Use OpenCode TUI mode |
| Use OpenCode `run` for structured reviews | Use Antigravity or add `--format json` |
| Use Antigravity for file-specific context | Use OpenCode with `-f` |
| Use either without verifying output | Always run tests/type-checker independently |
