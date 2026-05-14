# Agent Skills

A collection of reusable [Agent Skills](https://agentskills.io/specification) for AI coding assistants. Each skill is a self-contained folder with a `SKILL.md` that agents load on demand.

## Available Skills

| Skill | Description |
|-------|-------------|
| [software-concepts-guide](software-concepts-guide/) | Explains 130+ software engineering concepts and technical decisions using plain language and real-world analogies. Covers data structures, algorithms, networking, security, cloud/DevOps, databases, frontend, design patterns, architecture, and testing. |

## Install

```bash
# Install all skills
npx skills add rully-saputra15/learning-skills --all

# Install a specific skill
npx skills add rully-saputra15/learning-skills --skill software-concepts-guide

# Install globally (available across all projects)
npx skills add -g rully-saputra15/learning-skills --skill software-concepts-guide

# List available skills without installing
npx skills add rully-saputra15/learning-skills --list
```

## Adding a New Skill

1. Create a new folder at the root (lowercase, hyphens only):
   ```
   my-new-skill/
   └── SKILL.md
   ```

2. `SKILL.md` must have YAML frontmatter with `name` (matching the folder name) and `description`:
   ```yaml
   ---
   name: my-new-skill
   description: Does X for Y. Use when the user asks about X or mentions Y.
   ---
   ```

3. Add optional supporting files in `references/`, `scripts/`, or `assets/` subdirectories.

4. Add the skill to the table in this README.

## Compatibility

Works with any AI agent that reads Markdown skill files:

- GitHub Copilot (VS Code, JetBrains, CLI)
- Claude Code
- Cursor
- Windsurf
- Cline
- Codex / OpenAI Assistants
- Gemini CLI

## License

MIT
