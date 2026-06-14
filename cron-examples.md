# Cron Job Examples

Recurring tasks that keep your Second Brain alive. Copy, paste, and modify
the `--prompt` text to match your needs.

---

## Daily: Journal Prompt

Runs every morning to ask what you're working on:

```bash
hermes cron create \
  --name "daily-journal-prompt" \
  --schedule "0 9 * * *" \
  --prompt "Check if there's a Journal entry for today in $OBSIDIAN_VAULT_PATH/Journal/. If not, create one with today's date. Ask me what I'm working on today."
```

---

## Daily: Idea Backup Scan

Scans your journal for new ideas and promotes them:

```bash
hermes cron create \
  --name "daily-idea-scan" \
  --schedule "0 8 * * *" \
  --prompt "Read today's journal entry. If I mentioned any new ideas, project concepts, or goals, append them to the relevant Second Brain file (03 - Projects.md, 04 - Goals.md, or 05 - Ideas.md). Tell me what you moved."
```

---

## Weekly: Sunday Review

Every Sunday — align projects with goals:

```bash
hermes cron create \
  --name "sunday-review" \
  --schedule "0 10 * * 0" \
  --prompt "Read 03 - Projects.md and 04 - Goals & Tasks.md from my Second Brain. Compare: are my active projects supporting my stated goals? If a project doesn't map to any goal, flag it. If a goal has no active project, flag it. Send me a table of aligned vs. drifting items."
```

---

## Weekly: Friday Debrief

End-of-week capture:

```bash
hermes cron create \
  --name "friday-debrief" \
  --schedule "0 17 * * 5" \
  --prompt "Read this week's journal entries. Summarize: what was accomplished, what stalled, what changed. Update 03 - Projects.md with any status changes. Append the summary to a Weekly Log entry."
```

---

## Monthly: Idea Cleanup

First of the month — archive stale concepts:

```bash
hermes cron create \
  --name "monthly-idea-cleanup" \
  --schedule "0 9 1 * *" \
  --prompt "Read 05 - Ideas.md and 03 - Projects.md. Check for ideas that: (1) have been sitting for >60 days with no action, or (2) were explored and abandoned. Move those to an 'Archived' section at the bottom of 05 - Ideas.md. Report what you archived."
```

---

## Monthly: Resume/Profile Refresh

Keep your career file current:

```bash
hermes cron create \
  --name "monthly-profile-refresh" \
  --schedule "0 9 1 * *" \
  --prompt "Read 02 - Career & Resume.md and 03 - Projects.md. Check if any shipped projects are missing from the resume file. If a project is 'built' but not listed in Career, suggest adding it."
```

---

## On-Demand: Brain Snapshot

Manual trigger — no schedule, run when you want a snapshot:

```bash
hermes cron create \
  --name "brain-snapshot" \
  --schedule "2026-12-31T00:00:00" \
  --prompt "Read all 8 Second Brain files and all Lists. Compile into a single summary organized by section. This is your brain snapshot."
```

(Set the schedule to a future date and only run it manually with `hermes cron run --job-id <id>`.)

---

## Cron scheduling reference

| Expression | Meaning |
|---|---|
| `0 9 * * *` | Daily at 9:00 AM |
| `0 9 * * 1-5` | Weekdays at 9:00 AM |
| `0 9 * * 1` | Every Monday at 9:00 AM |
| `0 */6 * * *` | Every 6 hours |
| `30 18 * * 5` | Every Friday at 6:30 PM |
| `0 0 1 * *` | 1st of every month at midnight |
| `0 0 1 */3 *` | First of every quarter |
| `every 2h` | Every 2 hours (Hermes shorthand) |
| `30m` | Every 30 minutes (Hermes shorthand) |

Detailed cron syntax: https://crontab.guru/
