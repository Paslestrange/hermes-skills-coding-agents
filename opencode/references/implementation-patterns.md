# Implementation Task Templates for OpenCode

## Template 1: New Feature Implementation
```bash
opencode run 'Implement <feature> in <path>. Requirements:
1. Use <technology/pattern>
2. Follow existing code style in the repo
3. Add unit tests in <test-path>
4. Run type checks: tsc --noEmit (or equivalent)
5. Run tests: npm test (or equivalent)
6. Commit with a descriptive message

Output a summary of files changed and test results.'
```

## Template 2: Bug Fix
```bash
opencode run 'Fix bug: <description>. 
The issue is in <file-path> around line <line-number>.
Steps to reproduce: <steps>
Expected behavior: <expected>
Actual behavior: <actual>

Fix the bug, add a regression test, and verify with npm test.
Output the root cause and fix summary.'
```

## Template 3: Refactoring
```bash
opencode run 'Refactor <component/service> to improve <aspect>.
Current issues: <list>
Target: <goal>

Extract functions, reduce coupling, improve naming.
Ensure all existing tests pass after refactoring.
Output a before/after comparison of the key changes.'
```

## Template 4: TypeScript Type Fixes
```bash
opencode run 'Fix TypeScript errors in <file-path>.
Errors:
- <error 1>
- <error 2>

Run tsc --noEmit to verify all errors are resolved.
Do not change runtime behavior.
Output the fixes applied.'
```

## Template 5: Test Addition
```bash
opencode run 'Add tests for <component/service> in <test-path>.
Cover:
- Happy path
- Edge cases: <list>
- Error handling

Use existing test patterns in the repo (jest, vitest, etc.).
Run tests to verify coverage.
Output test coverage summary.'
```

## Template 6: Documentation
```bash
opencode run 'Add JSDoc/TSDoc comments to <file-path>.
Document all public functions, classes, and interfaces.
Follow existing comment style in the repo.
Output the number of symbols documented.'
```

## Timeout Guidelines

| Task Type | Recommended Timeout |
|-----------|-------------------|
| Simple fix (< 5 files) | 5 minutes |
| Feature implementation | 10-15 minutes |
| Large refactoring | 15-20 minutes |
| Complex debugging | 20-30 minutes |
| Multi-step task | Use interactive mode |

## Interactive Mode for Complex Tasks

```bash
# Start
terminal(command="opencode", workdir="/path/to/repo", background=true, pty=true)

# Step 1
process(action="submit", session_id="<id>", data="Start implementing feature X. First, analyze the existing code structure.")

# Step 2 (after analysis)
process(action="submit", session_id="<id>", data="Now implement the core logic in src/services/XService.ts.")

# Step 3 (after implementation)
process(action="submit", session_id="<id>", data="Add tests in src/services/__tests__/XService.test.ts. Run them.")

# Step 4 (after tests)
process(action="submit", session_id="<id>", data="Run tsc --noEmit and fix any type errors.")

# Exit
process(action="write", session_id="<id>", data="\x03")
```

## Post-Implementation Verification

Always verify independently:
```bash
# Check what changed
git diff --stat

# Run tests
npm test

# Type check
npx tsc --noEmit

# Lint
npm run lint

# Review the actual diff
git diff
```
