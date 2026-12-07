---
name: create-technical-writer
description: Generate a repo-specific technical-writer skill for any repository by adapting Vercel's technical-writer skill to the repo's docs, sources of truth, and checks. Use when asked to create, generate, or refresh a technical-writer or docs-writing skill for a repo.
---

# Create a technical-writer skill

`base/` holds Vercel's technical-writer skill, copied unchanged from [vercel/chat](https://github.com/vercel/chat) (MIT, `base/LICENSE`, version 1.3). Every Vercel repo that uses it keeps the general guidance word for word and adapts only the slots below. The generic copies change only the description and add little. The useful ones (tui, agent-desktop) record facts an agent can't get from one lookup. Read [examples](references/examples.md) for both before drafting.

The target repo is the current working directory unless the user names another.

## 1. Survey the repo

Find each fact below and note the file that proves it. The step is done when every fact has a source path, a command you ran, or a note that it is absent.

- **Product**: its name, what it is, and its spelling or capitalization rules (lowercase names such as `tui`).
- **Readers**: developers, operators, end users, or AI agents. Check for `llms.txt`, `.md` page routes, and `skills/` folders that agents read.
- **Docs surfaces**: README files, the docs app and its framework (Fumadocs, Geistdocs, Docusaurus, Mintlify, VitePress, and so on), API reference generated from JSDoc, docstrings, or schemas, changelog or changesets, and agent skills.
- **Site conventions**: frontmatter fields, nav or sidebar config, MDX components, heading and table style, where code samples live and whether they are type-checked.
- **Sources of truth**: the source and test folders behind public behavior, contract files (schemas, JSON output specs, generated headers), `--help` output, and upstream docs for important dependencies.
- **Checks**: the manifest's build, typecheck, lint, format, test, docs, and bench scripts, and how to run an example.
- **Domain gotchas**: identifier formats, error codes, platform differences, or versioning rules a docs writer would get wrong. Use `AGENTS.md`, `CONTRIBUTING.md`, `CONCEPTS.md` or a glossary, and the tests.
- **Existing skill**: a `technical-writer` skill already in the repo, and where the repo keeps skills (`.agents/skills/`, `.claude/skills/`, `skills/`).

Record only facts that change what a writer does in this repo. Leave out anything the agent can learn from one obvious file read, such as the full list of manifest scripts or rules `AGENTS.md` already states. Point to that file instead.

## 2. Copy the base

Copy `base/SKILL.template.md` to `<skills-dir>/technical-writer/SKILL.md`, and copy `base/references/` next to it. Use the repo's existing skills folder; if it has none, use `.agents/skills/`. If a technical-writer skill already exists, keep its repo-specific passages and apply the steps below on top of the current base.

## 3. Fill the slots

Change only these places. Write in the style of the base: plain declarative sentences, exact paths in backticks, and no em dashes. Keep the added text short. The repo section of the real adaptations runs about 150 words, and each other slot is a sentence or a short paragraph. A fact belongs in the skill only if a writer would get it wrong without it.

| Slot | Where | Content |
|---|---|---|
| `description` | frontmatter | Product name, what it is, and the docs surfaces this skill covers. Keep the base's trailing "Use for …" list as it is. |
| `internal` | frontmatter `metadata` | Remove `internal: true` so `npx skills add` can install the skill. Keep it only when the user asks to hide the skill. Keep `version` at the base version. |
| Intro | first paragraph under `# Technical writer` | Rewrite the first sentence for this repo's readers and tasks ("choose a command", "configure a provider"). |
| Repo section | new `## <product> documentation` section right after the intro | Where the docs live and how they relate, what to read before editing, how to verify examples, where benchmark or performance numbers may come from, and commands to run after editing. Name a second reader here when agents read the docs, as agent-desktop does. |
| Docs site | new paragraph in "Work within the documentation site", after its first paragraph | Framework, content path, frontmatter fields, nav config, house style, and docs that must change together. Skip it when the repo has no docs site. |
| Sources of truth | the "Verify changeable product facts" sentence in "Ground the content" | Name the source folders, contract files, and CLI help that decide disputes, and the upstream docs for key dependencies. Replace the Vercel site list with the sites that matter to this repo. |
| Names | capitalization line in `references/technical-verification.md` | Add the product's names and casing rules. For a non-Vercel repo, replace the Vercel brand list with the names the docs actually use. |
| Domain checks | new `## <product> <topic>` section in `references/technical-verification.md`, before "## Validation" | Only when the survey found domain gotchas: where each kind of claim is checked, plus formats and codes that must be exact. |

For a repo outside Vercel, also make these changes:
- Drop "Use Vercel's editorial voice for Vercel projects." from the intro.
- Rename `## Write in the Vercel voice` to `## Write in a direct, technical voice`.
- Keep the rules under that heading unless the repo's style guide contradicts them. Follow the style guide where it does, and list the conflicts in the handoff.

Leave the rest of the base and `references/editorial-standards.md` and `references/content-patterns.md` unchanged. Those shared rules are what make the copies consistent across repos.

## 4. Wire it in

If `AGENTS.md` (or `CLAUDE.md`) exists, add one line naming the skill and when to use it. When the repo keeps skills only in `.agents/skills/`, check whether the agents it targets read that folder. agent-desktop linked `.claude` to `.agents` for Claude Code. Ask before changing `.gitignore` or adding symlinks.

## 5. Verify

Done means every check below passes:

- Run the repo's Markdown formatter on the new skill files if it has one (tui's reformats the base tables). After that, diff against `base/`: the only differences are the slots from step 3 and formatting.
- Every path in the added text exists in the repo, and every command exists in a manifest or as a binary. Run each fast, non-destructive command once (a lint, format check, or typecheck), and report the commands you didn't run.
- The frontmatter parses, `name` is `technical-writer`, and the description names the product.
- Each added sentence states a fact or rule a writer could otherwise get wrong in this repo.

Report the files created, the slots filled with their source paths, the facts you couldn't find, and the checks you ran with their results.
