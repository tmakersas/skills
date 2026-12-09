# TMAKER skills

Skills that come with our X articles. Each one is a folder of instructions you give to your AI agent (Claude Code, Codex, Cursor, Gemini CLI, the Claude app…), and the agent sets up what the article describes.

## Download a skill

Every skill has a direct zip link:

```
https://github.com/tmakersas/skills/releases/download/latest/<skill-name>.zip
```

| Skill | Article topic | Download |
|---|---|---|
| [ai-traffic-13-automations](skills/ai-traffic-13-automations) | 13 automations to get your product recommended by AI | [zip](https://github.com/tmakersas/skills/releases/download/latest/ai-traffic-13-automations.zip) |
| [ai-visibility-audit](skills/ai-visibility-audit) | Audit what ChatGPT, Perplexity, Gemini and Claude say about your brand | [zip](https://github.com/tmakersas/skills/releases/download/latest/ai-visibility-audit.zip) |

Each skill folder has its own README with install steps.

## Add a new skill (team)

1. Add the unzipped folder under `skills/<skill-name>/`, with a `SKILL.md` at its root. Use lowercase and hyphens for the name. It becomes the zip name and the URL.
2. Add a row to the table above.
3. Push to `main`. A GitHub Action zips every folder in `skills/` and uploads it to the `latest` release, so the download link works a minute later. Pushing changes to a skill updates its zip, and the link stays the same.

Link the zip from the blog post at tmaker.io/blog, and use that blog post as the link in "comment X to get the skill" replies.
