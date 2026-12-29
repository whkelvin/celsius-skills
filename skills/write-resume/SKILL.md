---
name: write-resume
description: Write a resume tailored to a job posting, from any project, using the experience library in Celsius, the user's second brain on GitHub. Use when the user asks to write, create, generate, or tailor a resume for a company, or points at a career/job/<company>/posting.md. Pulls experience from career/lib/ and writes career/job/<company>/resume.md.
---

# Write a tailored resume

Generate `career/job/<company>/resume.md` from the posting in `career/job/<company>/posting.md`, drawing only on material in `career/lib/`.

Everything lives in the private GitHub repo `whkelvin/celsius`, on `main`. Get a fresh copy first, and work only in it. All paths below are relative to it.

```bash
work=$(mktemp -d) && gh repo clone whkelvin/celsius "$work/celsius" -- --quiet && echo "$work/celsius"
```

## 1. Find the posting

- Match the company the user named to a folder in `career/job/`. Folder names are kebab-case (e.g. "Acme Corp" → `career/job/acme-corp/`).
- If the user gave the posting as text or a file, save it as-is to `career/job/<company>/posting.md`, creating the folder.
- If there's no `posting.md` and the user didn't give one, stop and ask them to paste it. Don't search the web for the posting.
- If `resume.md` already exists in that folder, ask before overwriting it.

## 2. Analyze the posting

Read `posting.md` and note:

- **Must-haves**: required skills, years of experience, domain.
- **Nice-to-haves**: preferred skills and bonus experience.
- **Keywords**: the exact terms the posting uses for tools, practices, and responsibilities. ATS filters match these literally.
- **Angle**: what the role is really about (e.g. AI tooling, platform/DevOps, product-minded full stack, leadership). This decides which bullet variants to pick.
- **Seniority**: this sets how much leadership and mentoring content to include.

## 3. Read the whole library

Read every file under `career/lib/` (`career/lib/work-experiences/workExperiences.md`, plus anything in `career/lib/projects/`). Each entry has **Facts**, **Variants**, **Notes**, and **Tags**.

## 4. Select and adapt content

**Roles:** list every role in reverse chronological order with no gaps. Size each role by recency and relevance:

| Role                  | Bullets                                         |
| --------------------- | ----------------------------------------------- |
| Most recent 1–2 roles | 3–5                                             |
| Older roles           | 2–3                                             |
| Internships / co-ops  | 0–2 (omit for senior roles if space is tight)   |
| Founder role          | 2–3; frame around shipping and product judgment |

**Bullets:**

- Rank entries by how well their Tags and Facts match the posting's must-haves and angle. Use the strongest matches and drop the weakest.
- Start from the Variant that best fits the angle. You may reword it to mirror the posting's keywords, combine Facts into a new bullet, or trim for length.
- **Never introduce a fact, number, technology, or outcome that isn't in the library's Facts.** If the posting wants something the library doesn't support, report it as a gap (step 7). Don't stretch a bullet to cover it.
- Follow each entry's **Notes**. They list things not to claim.
- Each bullet: start with a strong past-tense verb (present tense for a current role), lead with the outcome, and keep it to one or two lines.

**Company blurbs:** under each role's title, add a one-line italic blurb as a `####` heading (same level as the date) describing what the company does, taken from the role's `Company:` line in the library. Include a credential (e.g. a Forbes ranking) only if the library records one. Never invent or look up credentials. If a role has no `Company:` line, leave a `<company blurb>` placeholder and list it in the report.

**Projects:** include a Projects section only if `career/lib/projects/` has entries relevant to the posting.

**Summary:** The user writes it. In its place, put a suggestion block for this posting (see the template in step 5) covering three parts:

- **Identity**: how to describe themselves in the posting's own language (e.g. "full-stack engineer" vs. "platform engineer" vs. "AI engineer").
- **Hook**: the single most distinctive, posting-relevant fact from the library, with its number. Name the specific Fact to use.
- **Fit**: which of the posting's core problems or must-haves to tie to, and what to say they'd bring to it.

Also include 2–3 keywords from the posting worth working in, and 1–2 things to leave out (e.g. less relevant experience that would muddy the angle). Keep the summary focused on value to the company, not on why they want to work there; that belongs in a cover letter.

at the end, write a summary section based on these criterias.

**Skills:** the Skills section is for ATS keyword matching and a quick fit check. The bullets are what prove each skill.

- List only technologies that appear in the library. Never add a skill just because the posting asks for it; report it as a gap instead.
- Use the posting's exact spelling and naming for each skill (e.g. "PostgreSQL" if the posting says so, even if the library says "Postgres").
- Put skills that match the posting first, and prefer skills that are demonstrated in the resume's bullets.
- Group the section (e.g. Languages / Frameworks / Cloud & DevOps / AI Tools) and keep it to 10–20 items.
- Leave out soft skills (show them in bullets instead), universal tools (Git, VS Code, Jira) unless the posting emphasizes them, and proficiency ratings.
- Keep track of every listed skill that no bullet in this resume demonstrates; these go in the report (step 7).

## 5. Write `career/job/<company>/resume.md`

Start with the header from `career/lib/contact.md`, copied exactly. If a detail there is a placeholder or missing, list it in the report. Use this layout:

```markdown
<contents of career/lib/contact.md: name, education, contact details>

## Summary

> **Suggestion — replace this block with your own 2–3 line summary.**
>
> - **Identity:** <how to describe yourself for this role, in the posting's language>
> - **Hook:** <the most relevant standout fact + number, and which library entry it comes from>
> - **Fit:** <which posting requirement/problem to tie to, and what you'd bring>
> - **Keywords to include:** <2–3 terms from the posting>
> - **Leave out:** <1–2 things that would dilute the angle>

## Experience

### <Title>, <Company>

#### _<Company blurb: what the company does, plus any notable credential>_

#### <Mon YYYY> – <Mon YYYY>

- <bullet>
- <bullet>

## Projects

### <Project name>

- <bullet>

## Skills

#### Languages: …

#### Frameworks: …

#### Cloud & DevOps: …

#### AI Tools: …
```

## 6. Commit and push

```bash
git add career/ && git commit -m "resume: <company>" && git push origin HEAD:main
```

If the push is rejected because `main` moved, run `git pull --rebase origin main` and push again. Never force-push. If it still fails, show the error and the full path of the copy, and don't delete it.

## 7. Report back

After pushing, give the user a short summary:

- **Coverage:** each must-have and the bullet(s) that address it.
- **Gaps:**
  - Posting requirements the library can't support. Suggest an honest framing, or ask whether there's experience that's missing from the library.
  - Skills listed in the Skills section that no bullet in this resume demonstrates. For each, say whether a library Fact could be worked into a bullet to back it up, or whether to consider dropping it.
- **Placeholders:** anything the user needs to fill in, including the summary they still need to write from the suggestion block.
- **Library updates:** if the user gives you new facts while you work, offer to add them to `career/lib/` so future resumes can use them.

If the user then sends their summary, new facts or edits, apply them in the same copy, commit and push again.

For a PDF, tell the user to open the Celsius repo and run `/resume-pdf`, which is only available there. Delete the temporary folder when the work is finished.
