# Build a Second Brain with Hermes + Obsidian

A complete guide to connecting your AI agent (Hermes) to an Obsidian vault for persistent memory, task management, content capture, and knowledge retrieval.

> **Why build this?** Your AI assistant forgets everything between sessions. Obsidian is your long-term memory. By connecting them, Hermes can: read what you saved last month, update your project list, create tasks, surface old ideas, and even run scheduled reviews — without you re-explaining everything each time.

---

## Table of Contents

- [How It Works](#how-it-works)
- [Prerequisites](#prerequisites)
- [Step 1: Set Up the Obsidian Vault](#step-1-set-up-the-obsidian-vault)
- [Step 2: Create the Second Brain Folder Structure](#step-2-create-the-second-brain-folder-structure)
- [Step 3: Define Your Memory in Hermes](#step-3-define-your-memory-in-hermes)
- [Step 4: Create the Hermes Profile](#step-4-create-the-hermes-profile)
- [Step 5: Create the List Manager Skill](#step-5-create-the-list-manager-skill)
- [Step 6: Create Cron Jobs for Auto-Maintenance](#step-6-create-cron-jobs-for-auto-maintenance)
- [Step 7: Tell Hermes Where Your Vault Is](#step-7-tell-hermes-where-your-vault-is)
- [Step 8: Verify Everything Works](#step-8-verify-everything-works)
- [Using Your Second Brain](#using-your-second-brain)
- [Customization Guide](#customization-guide)
- [Troubleshooting](#troubleshooting)

---

## How It Works

```
┌─────────────┐      reads/writes      ┌──────────────────┐
│  Hermes     │ ──────────────────────▶ │  Obsidian Vault  │
│  (AI Agent) │ ◀────────────────────── │  (your Second    │
│             │                         │   Brain)         │
│  Tools:     │                         │                  │
│  ───────    │                         │  /Second Brain/  │
│  read_file  │                         │   01 - About Me  │
│  write_file │                         │   02 - Career    │
│  search_    │                         │   03 - Projects  │
│    files    │                         │   04 - Goals     │
│  cronjob    │                         │   05 - Ideas     │
│  list-      │                         │   06 - Prefs     │
│    manager  │                         │   07 - Tools     │
│  skill      │                         │   08 - Network   │
│             │                         │  /Lists/         │
│  cron jobs  │                         │  /Journal/       │
│  (auto-tag, │                         │                  │
│   weekly    │                         │  Synced to       │
│   review)   │                         │  iCloud/Phone    │
└─────────────┘                         └──────────────────┘
```

**Key principle:** Files are the interface. Hermes reads and writes markdown files in your Obsidian vault. You read them in Obsidian on any device. No API needed — just a filepath.

---

## Prerequisites

### What you need installed

| Tool | Why |
|---|---|
| [Obsidian](https://obsidian.md/) | Your second brain UI — available on macOS, Windows, Linux, iOS, Android |
| [Hermes Agent](https://hermes-agent.nousresearch.com/docs) | The AI agent that reads/writes your vault |
| [Git](https://git-scm.com/) | Optional but recommended for backup |
| iCloud Drive (optional) | Syncs Obsidian to your phone |

### Your Obsidian vault path

By default, iCloud-synced Obsidian vaults live at:

- **macOS:** `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/YourVaultName/`
- **iOS/Android:** Inside the Obsidian app (iCloud syncs automatically)

If you're not using iCloud, just use any local path like `~/Documents/Obsidian/YourVaultName/`.

---

## Step 1: Set Up the Obsidian Vault

1. Open Obsidian
2. Click **"Create new vault"**
3. Name it (e.g., "Obsidian Vault" or "Second Brain")
4. Choose a location (local folder or iCloud Drive)
5. Enable **"Settings → Files & Links → Automatically update internal links"**

**Optional: Enable iCloud sync**

If you want your Second Brain on your phone:

```bash
# Your vault will be at this path after setting up iCloud sync in Obsidian
ls ~/Library/Mobile\ Documents/iCloud~md~obsidian/Documents/
```

---

## Step 2: Create the Second Brain Folder Structure

Create the folders inside your vault. Hermes will create the files itself as it populates them.

```bash
VAULT="$HOME/Library/Mobile Documents/iCloud~md~obsidian/Documents/Obsidian Vault"

mkdir -p "$VAULT/Second Brain"
mkdir -p "$VAULT/Lists"
mkdir -p "$VAULT/Journal"
mkdir -p "$VAULT/Projects"
```

### What each folder is for

| Folder | Purpose |
|---|---|
| `Second Brain/` | Your core knowledge base — 8 indexed files |
| `Lists/` | Actionable lists (shopping, books, goals, etc.) |
| `Journal/` | Daily notes, auto-captured thoughts |
| `Projects/` | In-depth project docs (optional) |

### The 8 Second Brain files

These are the knowledge index. Keep them lean — they get read by Hermes every session:

| # | File | What it holds |
|---|---|---|
| 01 | `About Me.md` | Bio, identity, personal facts |
| 02 | `Career & Resume.md` | Work history, skills, target roles |
| 03 | `Projects.md` | Shipped and in-progress projects |
| 04 | `Goals & Tasks.md` | Priorities, deadlines, milestones |
| 05 | `Ideas.md` | Half-formed concepts, idea vault |
| 06 | `Preferences.md` | Work style, communication preferences, pet peeves |
| 07 | `Setup & Tools.md` | Dev environment, tools, accounts |
| 08 | `Contacts & Network.md` | People, communities, events |

The naming convention (`01 - `, `02 - `) keeps them sorted alphabetically in Obsidian's file explorer.

---

## Step 3: Define Your Memory in Hermes

Hermes uses a `memory` tool to store durable facts that persist across sessions. You can save anything that changes rarely.

**What to save:**

```bash
# Example — save your vault path
hermes memory add \
  "Obsidian vault is at ~/Library/Mobile Documents/iCloud~md~obsidian/Documents/Obsidian Vault/" \
  "Second Brain files are under 'Second Brain/' as 01-*.md through 08-*.md"

# Example — save the list manager skill convention
hermes memory add \
  "Lists are stored as markdown files in $VAULT/Lists/ with - [ ] checkboxes"
```

Save facts that:
- Your AI needs to know every session (vault path, folder structure)
- Change rarely or never
- Prevent the user from having to repeat themselves

Don't save: session-specific task progress, temporary notes, completed work logs.

---

## Step 4: Create the Hermes Profile

Hermes supports profiles — separate configs, skills, and cron jobs per context.

```yaml
# ~/.hermes/profiles/second-brain/config.yaml

skills:
  - list-manager

cron:
  enabled: true

# Restrict which tools the agent can use in this profile
toolsets:
  - file
  - terminal
  - cronjob
  - search
```

Then activate the profile:

```bash
hermes profile use second-brain
```

---

## Step 5: Create the List Manager Skill

The list manager is the most important skill for Second Brain workflows. It's what tells Hermes *how* to interact with your Lists folder.

**Clone this repo's skill:**

```bash
# Copy the list-manager skill to your Hermes profile
cp -r skills/list-manager ~/.hermes/skills/list-manager/
```

**Or create it manually:**

Your `SKILL.md` should teach Hermes to:

1. **Create lists** — write markdown files with `- [ ]` checkboxes
2. **Read lists** — open existing list files
3. **Update lists** — toggle checkboxes, append items
4. **Delete lists** — remove or archive done lists

See [`skills/list-manager/SKILL.md`](skills/list-manager/SKILL.md) for the full reference.

---

## Step 6: Create Cron Jobs for Auto-Maintenance

Cron jobs let Hermes run on a schedule — perfect for keeping your Second Brain clean without manual effort.

### Auto-tag newly captured content

Runs daily — scans your `Journal/` folder and suggests tags/organization:

```bash
hermes cron create \
  --name "daily-tag-scan" \
  --schedule "0 8 * * *" \
  --prompt "Scan the Journal/ folder in my Obsidian vault for unorganized notes. For each note, suggest which Second Brain file it belongs in (01-08) and extract key facts. Write a one-line summary at the top of each note."
```

### Weekly brain dump review

Every Sunday — surfaces scattered ideas so you don't lose them:

```bash
hermes cron create \
  --name "weekly-brain-review" \
  --schedule "0 10 * * 0" \
  --prompt "Open 05 - Ideas.md and 02 - Career & Resume.md in my Second Brain. Check for: ideas that should be promoted to active projects, stale entries to archive, new connections between existing entries. Summarize what changed."
```

### Monthly cleanup

Runs first of the month — archives completed items and prunes stale ones:

```bash
hermes cron create \
  --name "monthly-cleanup" \
  --schedule "0 9 1 * *" \
  --prompt "Review all Second Brain files and Lists/ for items marked [x] (completed) or that are >30 days stale. Archive completed items to a 'Completed' section. Remove entries that are empty or no longer relevant."
```

---

## Step 7: Tell Hermes Where Your Vault Is

The most important step — configure Hermes so it always knows where to read/write:

```bash
# Option A: Environment variable (recommended)
export OBSIDIAN_VAULT_PATH="$HOME/Library/Mobile Documents/iCloud~md~obsidian/Documents/Obsidian Vault"

# Add to your shell profile (~/.zshrc or ~/.bashrc)
echo 'export OBSIDIAN_VAULT_PATH="$HOME/Library/Mobile Documents/iCloud~md~obsidian/Documents/Obsidian Vault"' >> ~/.zshrc

# Option B: Save to Hermes memory
hermes memory add "Obsidian vault path: $OBSIDIAN_VAULT_PATH" target=memory
```

---

## Step 8: Verify Everything Works

### Test reading

Ask Hermes: *"Read my Second Brain. What files do I have?"*

If it finds and reads the files, everything is connected.

### Test writing

Ask Hermes: *"Add a test note to my Lists/ folder called 'test-entry.md' with one checkbox item."*

Then open Obsidian and check if the file appeared.

### Test cron

```bash
hermes cron list  # Should show your scheduled jobs
hermes cron run --job-id <id>  # Test manually
```

### Test the full cycle

1. Ask Hermes to save something to your Second Brain
2. Open Obsidian on your phone — it should be there (if iCloud sync is on)
3. Edit the file in Obsidian on your phone
4. Next time you talk to Hermes, it can read your edit

---

## Using Your Second Brain

### Everyday patterns

| You say | Hermes does |
|---|---|
| "Save this: I want to learn Rust" | Opens `04 - Goals.md`, adds item under Learning |
| "Add milk to my shopping list" | Appends to `Lists/Shopping.md` |
| "What projects am I working on?" | Reads `03 - Projects.md` |
| "I had an idea for an AI therapist app" | Appends to `05 - Ideas.md` |
| "Review my week" | Reads Journal + Goals, summarizes progress |
| "Capture this thought:..." | Creates a dated note in `Journal/` |
| "Who do I know at Stripe?" | Searches `08 - Contacts.md` |

### Content types that work well

- **Quick captures** → Journal/ (dated notes you tag later)
- **Actionable items** → Lists/ (checkboxes you can tick off)
- **Structured knowledge** → Second Brain/ (the 8 indexed files)
- **Deep dives** → Projects/ (one file per project)

---

## Customization Guide

### Different folder structures

Not everyone needs 8 files. Common alternatives:

**Minimalist (3 files):**
```
Second Brain/
  Personal.md
  Work.md
  Projects.md
```

**By domain:**
```
Second Brain/
  Career/
  Health/
  Finance/
  Relationships/
  Creativity/
```

**Zettelkasten-style:**
```
Second Brain/
  Notes/
    atomic-note-1.md
    atomic-note-2.md
  Maps-of-Content.md
```

### Different sync methods

| Method | Pros | Cons |
|---|---|---|
| iCloud Drive | Free, works on iPhone | Slow on large vaults |
| Dropbox | Fast, reliable | Paid tier for large files |
| Git + GitHub | Version history, free | Manual push/pull |
| Obsidian Sync | Official, encrypted | Subscription ($4/mo) |
| Syncthing | Free, self-hosted | Setup complexity |

### Different cron schedules

| Schedule | When |
|---|---|
| `0 9 * * 1` | Every Monday at 9 AM |
| `0 */4 * * *` | Every 4 hours |
| `30 18 * * 5` | Every Friday at 6:30 PM |
| `0 0 1 */3 *` | First of every quarter |

---

## Troubleshooting

### "Hermes can't find my vault"

**Fix:** Make sure `OBSIDIAN_VAULT_PATH` is set and the path is correct.

```bash
echo $OBSIDIAN_VAULT_PATH
ls "$OBSIDIAN_VAULT_PATH"
```

### "Changes don't show up on my phone"

**Fix:** iCloud sync can be slow. Open Obsidian on your phone and pull-to-refresh the file list. Check Obsidian Settings → About → "Sync status."

### "Cron job didn't run"

**Fix:** Check the scheduler is running:

```bash
hermes cron list
hermes status
```

If the scheduler is stopped, start it:

```bash
hermes start
```

### "The AI keeps forgetting my vault path"

**Fix:** Save it to Hermes memory explicitly:

```bash
hermes memory add "Obsidian vault path: $OBSIDIAN_VAULT_PATH" target=memory
```

### "My Lists/ files don't work as checklists"

**Fix:** Make sure you're using Obsidian checklist syntax:

```markdown
- [ ] Unchecked item
- [x] Completed item
```

Not:
```markdown
* [ ] This won't render as a checkbox in Obsidian
```

---

## Architecture Summary

```
┌─────────────────────────────────────────────────────┐
│                  Your Second Brain                   │
│                                                      │
│  ┌─────────────┐    ┌─────────────┐                  │
│  │   Obsidian   │◀──▶│  iCloud/     │◀── Phone App  │
│  │   Desktop    │    │  Sync       │                  │
│  └──────┬───────┘    └─────────────┘                  │
│         │                                              │
│  ┌──────▼───────┐    ┌─────────────┐                  │
│  │   Markdown   │◀──▶│  Hermes AI  │  ┌───────────┐  │
│  │   Files      │    │  Agent      │  │  Cron Jobs │  │
│  └──────────────┘    └──────┬──────┘  └───────────┘  │
│                             │                          │
│                      ┌──────▼──────┐                  │
│                      │  list-      │                  │
│                      │  manager    │                  │
│                      │  skill      │                  │
│                      └─────────────┘                  │
└─────────────────────────────────────────────────────┘
```

**The data stays on your machine.** Nothing leaves your vault unless you explicitly push it to a remote (git, iCloud, etc.). Hermes reads/writes local files — it doesn't upload your brain to a server.

---

## License

MIT — use this guide, fork it, remix it. If you build something cool, we'd love to hear about it.
