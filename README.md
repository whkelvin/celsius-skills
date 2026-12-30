# Celsius skills

Agent skill for Celsius, my second brain: a private GitHub repo of Markdown notes. It works from any project by cloning that repo, making a change and pushing to `main`.

| Skill | What it does |
|---|---|
| `ingress` | Saves a note to `raw/` with its author and timestamp |

## Install

```
npx skills add whkelvin/celsius-skills -g
```

`ingress` needs the [GitHub CLI](https://cli.github.com), logged in to an account that can push to `whkelvin/celsius`. To use it with your own notes, replace that repo name in its `SKILL.md`, along with the author name `kelvin`.
