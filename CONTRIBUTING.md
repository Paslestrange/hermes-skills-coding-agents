# Contributing to Hermes Skills: Coding Agents

Thanks for contributing! This repository is vendor-neutral — all skills must work for any user, not just your setup.

## Quick Start

1. Fork the repo
2. Clone your fork: `git clone https://github.com/<your-username>/hermes-skills-coding-agents.git`
3. Create a branch: `git checkout -b add-<skill-name>`
4. Add your skill
5. Test it works
6. Submit a PR

## Skill Requirements

Every new skill must:

- [ ] Be vendor-neutral (no hardcoded project names, paths, or personal IDs)
- [ ] Use generic placeholders: `<owner>`, `<repo>`, `<number>`, `<path>`, `<file>`
- [ ] Include a `SKILL.md` with YAML frontmatter
- [ ] Have a clear "When to Use" / "When NOT to Use" section
- [ ] Include command examples with actual flags (not just placeholders)
- [ ] List prerequisites (binary, auth, env vars)
- [ ] Document pitfalls and verification steps
- [ ] Include a `references/` directory with at least one reference file
- [ ] Be tested on a real project before submitting

## YAML Frontmatter Template

```yaml
---
name: <skill-name>
description: "Short description of what this skill does."
version: 1.0.0
author: <your-name>
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Coding-Agent, <Agent-Name>, <Task-Type>]
    related_skills: [antigravity-cli, opencode]
---
```

## File Structure

```
<skill-name>/
├── SKILL.md              # Main skill file
└── references/
    ├── decision-matrix.md  # If skill compares to others
    ├── <topic>.md          # Topic-specific reference
    └── <template>.md       # Reusable templates
```

## What NOT to Include

| ❌ Don't | ✅ Do Instead |
|----------|-------------|
| Personal project names | Use `<owner>/<repo>` placeholders |
| Hardcoded paths like `/home/pascal/...` | Use `~` or relative paths |
| Ticket IDs (`IPTV-204`) | Generic descriptions |
| Phone numbers, case IDs | Remove entirely |
| API keys or credentials | Use env var references (`$OPENROUTER_API_KEY`) |
| Vendor-specific features without alternatives | Document limitations |

## Testing Checklist

Before submitting:

- [ ] Skill loads without errors in Hermes
- [ ] All command examples actually work (copy-paste test)
- [ ] No personal references in any file
- [ ] Decision matrix updated if adding a new agent
- [ ] README.md updated with new skill

## Decision Matrix Updates

If adding a new agent skill, update both `references/decision-matrix.md` files:
- `antigravity-cli/references/decision-matrix.md`
- `opencode/references/decision-matrix.md`

Add the new agent to the comparison table and decision tree.

## Submitting

1. Push to your fork
2. Open a PR with:
   - Skill name and purpose
   - What you tested it on
   - Any known limitations
3. Wait for review — we check vendor-neutrality and completeness

## Questions?

Open an issue with the `question` label.
