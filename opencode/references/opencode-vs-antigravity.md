# OpenCode vs Antigravity — Detailed Comparison

## Real-World Example: PR #170 Review

Both agents were tasked with reviewing the same PR (~4,200 lines changed).

### OpenCode Output
- **Time**: ~5 minutes (hit timeout)
- **Style**: Verbose narrative, reasoning steps, todo lists
- **Coverage**: 8 security issues, 10 missing test files, 10 architecture concerns
- **Accuracy**: High — found additional issues (debug functions exposed on window, destructive Firestore sync)
- **Verdict**: More thorough but harder to parse; output truncated at timeout

### Antigravity Output
- **Time**: ~2 minutes
- **Style**: Structured tables, severity ratings, concise
- **Coverage**: 5 security issues, 4 missing test areas, 4 architecture concerns
- **Accuracy**: High — correctly identified stack overflow risk, plaintext storage, hardcoded keys
- **Verdict**: Ready to use with minimal Hermes verification

## Key Differences

| Aspect | OpenCode | Antigravity |
|--------|----------|-------------|
| **Primary strength** | Implementation & iteration | Structured analysis |
| **Output format** | Narrative, reasoning blocks | Tables, bullet points |
| **Speed** | Slower (5-10 min) | Fast (2-3 min) |
| **Timeout resilience** | Poor (needs 10m+) | Good (5m default) |
| **Session persistence** | Yes (sessions, resume) | None (stateless) |
| **Interactive mode** | TUI with keybindings | None |
| **File attachments** | Yes (`-f` flag) | No |
| **Model flexibility** | Any provider | Gemini only |
| **Cost tracking** | `opencode stats` | No |
| **Plugin ecosystem** | Rich (MCP, custom plugins) | None |
| **Native commands** | `run`, `pr`, `session`, `mcp` | `pr`, `run`, `plugin` |

## When to Use Which

### Use OpenCode when:
- Task requires iterative refinement
- You need to attach specific files for context
- Long-running implementation (30+ min)
- You need session persistence across turns
- You want to use a specific model (Claude, GPT-4)
- You need plugin integrations (MCP, GitHub)

### Use Antigravity when:
- You need a quick, structured review
- Output must be concise (for reports, PR comments)
- Task is analysis, not implementation
- You want minimal post-processing
- Speed matters more than depth

## Hybrid Pattern

For complex tasks, use both agents in sequence:

1. **Antigravity** — Quick analysis/review to identify issues
2. **Hermes** — Verify findings, run tests, check line numbers
3. **OpenCode** — Deep implementation/fix for critical issues found

Example:
```bash
# Step 1: Antigravity identifies issues
agy --print 'Review PR #170 for security issues'

# Step 2: Hermes verifies
terminal(command="grep -n 'hardcoded' src/services/*.ts")
terminal(command="npm test")

# Step 3: OpenCode fixes
opencode run 'Fix the hardcoded key in XtreamAuthService.ts and add tests'
```

## Command Equivalents

| Task | OpenCode | Antigravity |
|------|----------|-------------|
| PR Review | `opencode run 'Review PR #...'` | `agy --print 'Review PR #...'` |
| Security Audit | `opencode run 'Audit for security...'` | `agy --print 'Audit for security...'` |
| Implementation | `opencode run 'Implement...'` | Limited (timeout) |
| Interactive debug | `opencode` (TUI) | Not supported |
| Attach files | `opencode run -f file.ts '...'` | Not supported |
| Continue session | `opencode -c` | Not supported |
