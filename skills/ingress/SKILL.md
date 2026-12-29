---
name: ingress
description: Save a note to Celsius, the user's second brain on GitHub, from any project. Use when the user runs /ingress or asks to save, keep, remember or write up a note, a conversation or something they learned in their second brain. Only saves the raw note; /organize files it later.
---

# Ingress

Save one or more notes to `raw/` in the private GitHub repo `whkelvin/celsius`, on `main`. Don't ask for approval, and don't sort or file the note.

## 1. Decide what to save

- **The user gave a note** (text, a file or a link with their comments): save their words exactly. Don't fix, translate or summarize them.
- **The user asked to save the conversation or what they learned:** write the note yourself. Keep conclusions, reasons, decisions and useful examples. Leave out dead ends and tool output. Make it readable without the conversation, and say what was verified, what was inferred and what the user decided.
- **Nothing clear to save:** ask what they want to save.

Never save passwords, keys or tokens. If a note contains one, replace it with `[removed]` and tell the user.

## 2. Get a fresh copy of the repo

```bash
work=$(mktemp -d) && gh repo clone whkelvin/celsius "$work/celsius" -- --quiet && echo "$work/celsius"
```

Always work in this copy, never in a local checkout the user may be editing. If cloning fails, show the error and the unsaved note, then stop.

## 3. Write the note

Path: `raw/<YYYY-MM-DD-HHmm>-<short-title>.md`, using the current local time from `date`. If the path is taken, add `-2`.

```markdown
---
title: <short title>
author: <kelvin or claude>
created: <output of date -Iseconds>
source: <URL, book title, or conversation>
---

<the note>
```

- `author` is who wrote the words: `kelvin` for text the user wrote or collected, `claude` for anything you wrote, including summaries of what the user said.
- Never mix authors in one file. If the user adds their own comment to your summary, save two notes.
- Put text quoted from someone else in `>` quotes and name them in `source`.
- Never change a note already in `raw/`.

## 4. Commit and push

From the cloned folder:

```bash
git add raw/ && git commit -m "ingress: <title>" && git push origin HEAD:main
```

If the push is rejected because `main` moved, run `git pull --rebase origin main` and push again. Never force-push.

## 5. Finish

Once the push succeeds, delete the temporary folder and tell the user the file path and author. If it fails, keep the folder, give its full path and show the error.
