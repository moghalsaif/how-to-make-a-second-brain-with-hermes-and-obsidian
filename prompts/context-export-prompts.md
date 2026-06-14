# Context Export Prompts

Use these prompts in your AI tools to get a structured knowledge export of everything they know about you. Paste the result back to Hermes for automatic import into your Second Brain.

---

## Claude (via project knowledge)

Paste this into Claude in a new conversation:

```
I need you to export everything you know about me as a structured markdown
document. Use the following sections:

## BIO
Full name, location, handles, website, education, any personal details

## CAREER
Every role, company, title, project, skill, and technical competency
you've discussed with me. Include corrections I've made (e.g. "my title
is X not Y").

## PROJECTS
Every project I've built or explored — name, stack, status, description.

## GOALS & TASKS
Active goals, deadlines, milestones, courses, exams.

## IDEAS
Half-formed concepts, product ideas, areas I've expressed interest in.

## PREFERENCES
Work style, communication preferences, learning style, pet peeves.

## DEVICE & TOOLS
OS, hardware, dev environment, software stack, AI tools.

## CONTACTS & NETWORK
Communities, events, speaking, people, companies.

## CONTENT
Newsletters, books, social platforms, content themes.

## EVERYTHING ELSE
Family background, intellectual interests, previous ventures,
philosophy, spirituality, relocation strategy, resume history.

Be honest about confidence levels — mark items [UNCERTAIN] if you're
guessing. Note if you have no data for a section. Include any recurring
corrections I've made.
```

---

## ChatGPT

Paste:

```
Export everything you know about me. Use these sections:
BIO, CAREER, PROJECTS, GOALS & TASKS, IDEAS, PREFERENCES, DEVICE & TOOLS,
CONTACTS & NETWORK, CONTENT, EVERYTHING ELSE.

Be honest if you have no data for a section. Mark [UNCERTAIN] on guesses.
Include any corrections I've made to you about my details.
```

---

## Gemini / Grok / Perplexity

Paste:

```
What do you know about me? Export as structured markdown with sections:
BIO, CAREER, PROJECTS, GOALS, IDEAS, PREFERENCES, TOOLS, CONTACTS,
CONTENT, EVERYTHING ELSE.

If you have no data, say "No data stored." Don't guess.
```

---

## How to use

1. **Run the prompt** in each tool you've used with memory enabled
2. **Copy each response** into a single markdown file (append one after another)
3. **Send the file to Hermes** — it will parse, dedupe, and update your Second Brain
