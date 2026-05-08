# Agent Instructions for agent-kit

This file provides context-specific guidance for AI agents working in this repository.

## Project Context
- **Type**: Skills collection for AI agents
- **Purpose**: Maintain and extend modular skills that enhance agent capabilities

## Available Skills
| Skill | Purpose | When to Use |
|-------|---------|-------------|
| skill-creator | Create new skills | Adding new skills to repo |
| github-committer | Standardized commits | Every commit (type: description, 50 chars) |
| changelog-generator | Auto-update CHANGELOG | After significant changes |
| gog | Google Workspace CLI | Google integration tasks |
| livekit-agents | Voice AI development | Building LiveKit agents |

## Working Rules
- **Commits**: Use github-committer → format: `type: description` (max 50 chars)
- **New skills**: Use skill-creator to generate structure
- **Max 500 lines per SKILL.md**: Split into multiple .md files if needed
- **Language**: English everywhere (README, SKILL.md, scripts, comments)
- **Maintenance**: Update skills when new conventions are discovered
- **Secrets**: Use placeholders or environment variables (never hardcode tokens, URLs, IDs)
- **No ship w/o docs**: Update docs when behavior or API changes
- **Bugs**: Add regression tests when appropriate
- **Branch changes**: Require user consent before creating/switching branches
- **Amend**: Do not amend commits unless explicitly asked
- **New dependencies**: Quick health check (recent releases, active maintenance)

## Development Workflow
1. Understand requirement
2. Plan structure (check if SKILL.md will exceed 500 lines)
3. Implement
4. Validate (run validate_skill.py, scripts executable, YAML valid, links work)
5. Commit using github-committer
6. Update CHANGELOG if significant
7. Update relevant docs

## Adding New Skills
1. Run skill-creator to generate structure
2. Create SKILL.md with valid frontmatter (name + description)
3. Add scripts in `scripts/`, examples in `examples/`
4. If content > 500 lines: split into SKILL.md + supplementary .md files
5. Update README.md with new skill
6. Commit

## Directory Structure
- `skills/` - All skills (SKILL.md + resources)
- `skills/private/` - Private skills (git ignored)
- `skills/skill-creator/` - Tooling for creating skills