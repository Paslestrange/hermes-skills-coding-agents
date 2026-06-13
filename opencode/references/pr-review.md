# PR Review with OpenCode — Reference

## Verified working command pattern

```bash
opencode run 'Review PR #<number> from https://github.com/<owner>/<repo>.git. Clone the repo, fetch the PR, and provide a detailed code review covering: bugs, security risks, test gaps, style issues, and architecture concerns. Output the review in English.'
```

What happens inside the agent:
1. `git clone` the repo into a temp dir
2. `git fetch origin pull/170/head:pr-170 && git checkout pr-170`
3. Reads the full diff, file list, and commit messages
4. Runs tests if possible (`npm install`, `npm run test`)
5. Runs `npx tsc --noEmit` if a TypeScript project
6. Produces a structured review

## Review framework to request

When the user asks for a review, request this coverage in the prompt:

- **Bugs & Logic Issues** — incorrect conditions, off-by-one, race conditions, dead code
- **Security Risks** — plaintext storage, hardcoded secrets, insecure crypto, missing auth checks
- **Test Gaps** — uncovered files, missing edge cases, no integration tests
- **Style Issues** — type mismatches, naming, dead imports, inconsistent patterns
- **Architecture Concerns** — tight coupling, god components, duplicate logic, missing abstractions

## Output structure (terse, table-oriented)

The review should be delivered in severity-rated tables:

| Severity | Issue | Location |
|----------|-------|----------|
| High | Plaintext key storage | `SecureStorage.ts` |
| Medium | Dead code | `App.tsx:233` |

Followed by:
- ✅ What works well (specific, concrete)
- 📋 Recommendations (numbered, actionable)
- **Overall** verdict (merge / fix then merge / request changes)

## Pitfalls observed

- `opencode run` with `timeout=300` (5 min) is often not enough for large PRs; use `timeout=600` for 4,000+ line diffs
- The agent may install dependencies and run tests — this burns time; explicitly request `npm install` only if needed
- Pre-existing TypeScript errors in `__tests__/` can swamp the output; ask the agent to distinguish new vs. pre-existing errors
- The `opencode run` prompt should be explicit about English output if the user's language is not English

## Version note

OpenCode v1.17.3 (npm: `opencode-ai@latest`) verified to NOT have a `pr` subcommand. Only subcommands: `changelog`, `help`, `install`, `models`, `plugin`, `plugins`, `update`, `session`, `stats`, `auth`, `run`, `version`.
