# AI Agent Skills Collection

A repository of modular skills designed for AI agents to extend their capabilities. Each skill provides specialized knowledge, tools, and workflows for specific tasks.

## What Are Skills?

Skills are knowledge packages that enhance an AI agent's ability to perform specific tasks. They consist of:
- **SKILL.md**: Documentation and instructions
- **scripts/**: Automation and helper scripts
- **examples/**: Usage examples and references
- **resources/**: Templates and assets

## Available Skills

### [github-committer](./skills/github-committer/)
Standardizes commit creation using Conventional Commits with a 50-character limit.

### [changelog-generator](./skills/changelog-generator/)
Automatically maintains a CHANGELOG.md file based on Git commit history.

### [skill-creator](./skills/skill-creator/)
Guides the agent in creating new skills following official standards.

### [gog](./skills/gog/)
Google Workspace CLI integration for Gmail, Calendar, Drive, Contacts, Sheets, and Docs.

### [livekit-agents](./skills/livekit-agents/)
Opinionated guidance for building voice AI agents with LiveKit Cloud and the Agents SDK.

### [crewai](./skills/crewai/)
CrewAI framework guidance for building multi-agent AI systems — covers agent design, task configuration, project scaffolding, and Flows.

## Conventions

- Skills live at `skills/<name>/SKILL.md` and may include `scripts/`, `references/`, `examples/`, `assets/`
- `skills/private/` is ignored by git
- Secrets (OAuth client_secret.json, API keys, tokens, etc.) should live under `~/.config/skills/`

## Adding New Skills

To add a new skill:

1. Use the `skill-creator` to generate the structure
2. Follow the SKILL.md template with frontmatter
3. Include scripts in `scripts/` if needed
4. Add examples in `examples/` for reference
5. Ensure all text is in English
6. Keep SKILL.md under 500 lines; split into multiple .md files if needed
7. Validate with `python skills/skill-creator/scripts/validate_skill.py <path>`

## Contributing

When adding skills:
- Keep documentation clear and concise
- Include practical examples
- Provide automation scripts where useful
- Ensure all text is in English
- Use placeholders or environment variables for secrets

## License

MIT License - See individual skill files for specific licensing information.