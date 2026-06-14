# Prompts Used Throughout This Guide

These are the actual prompts you'd give to Hermes (or any AI agent)
to get the Second Brain working. Replace placeholder paths with your own.

---

## Step 1: Initial Vault Discovery

Use this to verify Hermes can see your vault:

```
Check if my Obsidian vault exists at $OBSIDIAN_VAULT_PATH.
List the folders and files inside it.
```

---

## Step 2: Populating the Second Brain

Use this to get Hermes to read your existing knowledge and write it
into the structured files:

```
I want to create a Second Brain in my Obsidian vault. The vault is at
$OBSIDIAN_VAULT_PATH.

Create the following structure:
1. A folder called "Second Brain" with 8 files:
   - 01 - About Me.md
   - 02 - Career & Resume.md
   - 03 - Projects.md
   - 04 - Goals & Tasks.md
   - 05 - Ideas.md
   - 06 - Preferences.md
   - 07 - Setup & Tools.md
   - 08 - Contacts & Network.md
2. A folder called "Lists"
3. A folder called "Journal"

Let me ask you questions to fill each file. Start with 01 - About Me.
```

---

## Step 3: Saving Lists

Capture actionable to-do items:

```
Create a list called "Books to Read" in my Lists folder with these items:
- The Pragmatic Programmer
- Deep Work
- Atomic Habits
```

---

## Step 4: Reading the Second Brain

Check what Hermes knows about you:

```
Read through all 8 files in my Second Brain and summarize what you know
about me. Are there any gaps you'd like filled?
```

---

## Step 5: Adding Ideas on the Fly

Quick capture while in conversation:

```
Save this to my ideas vault: I want to build a voice-first standup bot
that calls team members at a scheduled time and transcribes their updates
into a shared log.
```

---

## Step 6: Connecting Two Topics

Hermes can cross-reference entries:

```
Read my career file and my ideas file. Are there any ideas that could
help me land a better role?
```

---

## Step 7: Cron Job — Weekly Review

Schedule a recurring check-in:

```
Create a cron job that runs every Sunday at 10 AM. It should:
1. Read my Goals file to see what I'm working on
2. Read my Projects file for status
3. Compare them — are my current projects aligned with my goals?
4. Send me a summary with any mismatches
```

---

## Step 8: Cron Job — Idea Cleanup

Archive stale ideas automatically:

```
Create a monthly cron job that runs on the 1st at 9 AM. It should:
1. Read 05 - Ideas.md
2. Check the dates on each idea
3. Flag any idea that's been sitting for more than 60 days
4. Ask me if I want to archive it or promote it to an active project
```

---

## Step 9: Content Capture

Save something from another surface (email, message, web):

```
I just read this: "The best time to start was yesterday. The second best
time is now." Capture this as a note in my Journal with today's date and
tag it #motivation.
```

---

## Step 10: Full Brain Export

When you want everything backed up or transferred:

```
Export all of my Second Brain files and Lists into a single markdown
document organized by file name, sent to me as a file.
```

---

## Prompt design principles

These aren't magic incantations. They follow a pattern:

1. **State the location** — "my Obsidian vault at $PATH"
2. **Say what you want** — "create a list", "read my goals file"
3. **Provide the content** — inline or as bullet points
4. **Let the agent structure it** — the skill handles formatting

You can use any of these as templates. Replace the content with yours.
