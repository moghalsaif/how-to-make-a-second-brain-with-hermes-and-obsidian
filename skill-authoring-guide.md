# How to Create a Hermes Skill for Your Second Brain

Skills are how you teach Hermes to handle recurring tasks. This skill tells
Hermes how to interact with your Obsidian vault.

## Skill File Structure

A skill is just a markdown file with YAML frontmatter:

```
~/.hermes/skills/<category>/<skill-name>/SKILL.md
```

## The Anatomy of a SKILL.md

```markdown
---
name: your-skill-name
skill_id: your-skill-name
category: productivity         # optional grouping
description: What this skill teaches the agent to do
triggers:                      # conversational cues
  - user says "create a list"
  - user says "make a list"
---

# Skill Title

## Context
- Vault path: $OBSIDIAN_VAULT_PATH
- Key directories, configs, or conventions

## Workflow
Step-by-step instructions the agent should follow.
Be prescriptive — tell it exactly what tools to call
and in what order.

## Pitfalls
Common mistakes to avoid. The agent reads these
before executing.
```

## Installing the Skill

```bash
# The list-manager skill from this repo
cp -r skills/list-manager ~/.hermes/skills/productivity/list-manager/

# Verify it loaded
hermes skills list | grep list-manager
```

If you see it listed, Hermes will now use it whenever the triggers match.

## Creating Your Own Skill

1. Decide what task you want to automate (e.g., "journal capture")
2. Create the folder and file:

```bash
mkdir -p ~/.hermes/skills/productivity/journal-capture
touch ~/.hermes/skills/productivity/journal-capture/SKILL.md
```

3. Write the SKILL.md with: triggers, context, workflow, pitfalls
4. Reload Hermes and test by saying the trigger phrase

## Testing a Skill

```bash
# Force-reload skills after editing
hermes skill reload

# List all loaded skills
hermes skills list

# View full content
hermes skills view list-manager
```

## Skill Design Principles

- **Be specific** — tell the agent the exact tool calls and order
- **Cover pitfalls** — what would go wrong if the agent guessed?
- **Use triggers** — natural language cues that activate the skill
- **One skill per task** — don't cram unrelated workflows into one file
- **Keep instructions flat** — the agent needs linear steps, not nested logic
