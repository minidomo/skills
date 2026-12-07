# skills

Agent skills by minidomo.

| Skill | What it does |
|---|---|
| [`create-technical-writer`](skills/create-technical-writer/SKILL.md) | Generates a `technical-writer` skill for any repository. It adapts Vercel's technical-writer skill to the repo's docs, sources of truth, and checks. |

## Install

Install with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add minidomo/skills --skill create-technical-writer
```

Add `-g` to install it for all projects instead of the current one.

## Use

From the repository you want a skill for, ask your agent:

```text
Create a technical-writer skill for this repo.
```

The agent surveys the repo, copies the base skill to `.agents/skills/technical-writer/` (or the repo's existing skills folder), fills in the repo-specific sections, and reports the sources and checks behind each one. Review the result before committing it.

## Credits

`skills/create-technical-writer/base/` is Vercel's technical-writer skill, copied unchanged from [vercel/chat](https://github.com/vercel/chat) under the MIT license in [`base/LICENSE`](skills/create-technical-writer/base/LICENSE). The excerpts in `references/examples.md` come from [vercel-labs/tui](https://github.com/vercel-labs/tui) and [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) (Apache-2.0).
