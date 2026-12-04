# Skills

Agent Skills by [Shashank Shekhar Pandey](https://github.com/shashankx86), built for the [skills CLI](https://skills.sh) and the open [Agent Skills](https://agentskills.io) format.

## Install

```sh
npx skills add shashankx86/skills
```

Install one skill:

```sh
npx skills add shashankx86/skills --skill unslop
```

Add `-g` to install globally. The CLI detects supported agents and installs into the right directory.

## Skills

| Skill | Description |
| --- | --- |
| [project-docs](skills/project-docs/SKILL.md) | Design and write technical documentation suites. |
| [project-readme](skills/project-readme/SKILL.md) | Write or audit zero-fluff README files for any stack. |
| [unslop](skills/unslop/SKILL.md) | Remove AI writing patterns and tighten prose. |

## Add a skill

Create `skills/<name>/SKILL.md`:

```markdown
---
name: my-skill
description: What the skill does and when to use it.
---

# My Skill

Instructions for the agent.
```

The folder name must match `name`. Use lowercase letters, numbers, and hyphens.

## License

MIT
