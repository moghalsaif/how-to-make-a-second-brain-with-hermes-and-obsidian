---
title: "Second Brain Context Import"
description: "Process structured context exports from other AI tools and merge into the Obsidian Second Brain."
---

# Context Import Skill

This skill teaches Hermes how to process context-export files from other AI tools (Claude, ChatGPT, Gemini, Grok, Perplexity) and merge the new information into your Second Brain vault while avoiding duplication.

## When to Load

Load this skill whenever the user sends you a structured markdown file containing context exports from multiple AI tools (typically named something like "Untitled document.md" or "context-export-YYYY-MM-DD.md").

## Workflow

### Step 1: Read the full export file

Read the complete document. It will contain multiple sections, each from a different AI tool's knowledge-export prompt. Some sections will have useful data, some will be empty.

### Step 2: Identify which tool's export is most useful

Based on the user's history, different tools have different knowledge depths:

- **Claude** (with project knowledge / memory) — usually the richest export. Contains career details, project history, preference analysis, resume corrections.
- **ChatGPT** — medium. May have astrology/esoteric data, older projects.
- **Grok/X** — may have confirmed X handle, subscription info.
- **Gemini** — typically sparse unless user has heavy Gemini history.
- **Perplexity** — typically sparse.

### Step 3: Classify each piece of information

For each fact in the export:

| Category | Example |
|---|---|
| **Correction** | Title is "AI Consultant" not "founder" |
| **New fact** | User has an incoming Deloitte offer |
| **Confirmation** | X handle is @moghalsaifa |
| **Uncertain/Inferred** | Marked [UNCERTAIN] — verify with user |
| **Noise** | Philosophical analysis, opinions, gpt advice — skip |
| **Empty/Stale** | "No data known" sections — skip |

### Step 4: Update Second Brain files

Write to the correct vault file only what's **new** or **corrected**:

| File | What goes there |
|---|---|
| `01 - About Me.md` | Bio, identity, personal facts, handles, website, education |
| `02 - Career & Resume.md` | Roles, companies, skills, target roles, resume corrections |
| `03 - Projects.md` | Each project gets its own section (name, stack, status, description) |
| `04 - Goals & Tasks.md` | Career goals, content goals, education targets, milestones |
| `05 - Ideas.md` | Half-formed concepts, product ideas |
| `06 - Preferences.md` | Work style, communication, learning style, pet peeves |
| `07 - Setup & Tools.md` | Dev environment, tools, installed skills |
| `08 - Contacts & Network.md` | People, communities, events, speaking engagements |
| `09 - Context Import.md` | Copy of the tool-specific prompts (for re-use) |

### Step 5: Skip these types of content

Do NOT add to the Second Brain:
- Philosophical analysis ("You are a builder of explanatory systems")
- Personal advice or opinions from AI tools
- Empty sections ("No data stored")
- Low-confidence or [UNCERTAIN] items without user confirmation
- College class schedules (weekly timetables)
- Items already present in the Second Brain (dedupe)
- Astrology interpretations/theories (birth date fact is OK to keep)

### Step 6: Verify

After writing, confirm with the user what was added and what was skipped.

## Pitfalls

- **Multiple vaults**: The user may have both `~/Documents/Obsidian Vault` (Mac) and iCloud. Write to BOTH by copying after updates.
- **Data loss from overwrite**: Always read the existing file first, then append new info. Never wipe existing content.
- **Resume corrections are recurring**: The user repeatedly corrects the same things (title, CGPA, founder role). If the export says it, the existing file likely already has it — but flag it if missing.
- **Graph view connections**: After adding new files or sections, add [[wikilinks]] between related files so Obsidian's graph view shows connections.
