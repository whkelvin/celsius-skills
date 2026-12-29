# Celsius skills

Agent skills for Celsius, my second brain: a private GitHub repo of Markdown notes. They work from any project by cloning that repo, making a change and pushing to `main`.

| Skill | What it does |
|---|---|
| `ingress` | Saves a note to `raw/` with its author and timestamp |
| `organize` | Files notes added since the last run into `me/` and `learnings/` |
| `write-resume` | Writes a resume tailored to a job posting from an experience library |
| `socratic-tutor` | Teaches a topic by asking questions. From [janestreet/agent_skills](https://github.com/janestreet/agent_skills), MIT license |

## Install

```
npx skills add whkelvin/celsius-skills -g
```

`ingress`, `organize` and `write-resume` need the [GitHub CLI](https://cli.github.com), logged in to an account that can push to `whkelvin/celsius`. To use them with your own notes, replace that repo name in each `SKILL.md`, along with the author name `kelvin`.
