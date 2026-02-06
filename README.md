# iOS Skills

A collection of Agent Skills for iOS/macOS development workflows.

## What are Skills?

Skills are modular packages that extend AI agent capabilities with specialized knowledge, workflows, and tools. Each skill contains a `SKILL.md` with instructions and optional bundled resources (scripts, references, assets).

## Skills Index

| Skill | Description |
|-------|-------------|
| *Coming soon* | Skills will be added here as they are created |

<!-- Example:
| [ghpages-deploy](skills/ghpages-deploy/) | Deploy static sites to GitHub Pages via `gh` CLI |
| [another-skill](skills/another-skill/) | Description here |
-->

## Usage

Each skill is a self-contained folder under `skills/`. To use a skill:

1. Copy or install the skill folder to your agent's skill directory
2. The agent reads `SKILL.md` to understand when and how to use it
3. Bundled resources (scripts, references, assets) are loaded as needed

## Adding a New Skill

1. Create a new folder under `skills/` with the skill name
2. Add `SKILL.md` with YAML frontmatter (`name` + `description`) and instructions
3. Optionally add `scripts/`, `references/`, `assets/` subdirectories
4. Update the Skills Index table above

## License

MIT License - see [LICENSE](LICENSE)
