# Hermes Skills: Coding Agents

Vendor-neutral [Hermes Agent](https://hermes-agent.nousresearch.com/) skills for delegating coding tasks to autonomous AI agents.

## Skills

| Skill | Agent | Best For |
|-------|-------|----------|
| [`antigravity-cli`](antigravity-cli/) | [Antigravity](https://github.com/Paslestrange/antigravity-cli) (`agy`) | Quick reviews, security audits, concise output |
| [`opencode`](opencode/) | [OpenCode](https://opencode.ai) (`opencode`) | Implementation, refactoring, interactive debugging |

## Quick Decision Tree

```
Analysis/Review/Audit?
  ├─ Yes → Speed critical?
  │       ├─ Yes → Antigravity (--print)
  │       └─ No  → Both possible
  └─ No (Implementation/Debugging) → Interactive?
          ├─ Yes → OpenCode (TUI)
          └─ No  → Quick (< 10 min)?
                    ├─ Yes → Antigravity
                    └─ No  → OpenCode (run)
```

## Installation

```bash
# Copy skill directories to your Hermes skills folder
cp -r antigravity-cli opencode ~/.hermes/skills/

# Or symlink for development
ln -s $(pwd)/antigravity-cli ~/.hermes/skills/antigravity-cli
ln -s $(pwd)/opencode ~/.hermes/skills/opencode
```

## Usage

### Antigravity — Quick PR Review

```bash
agy --print "Review PR #<number> from https://github.com/<owner>/<repo>.git. 
Focus on security. Table format with severity ratings."
```

### OpenCode — Implementation

```bash
opencode run "Implement OAuth2 login in src/auth/. Add tests. Run npm test."
```

## License

MIT — See individual skill files for details.
# Test
