# Adapted examples

Two Vercel repos that adapted the base skill properly. Shown as excerpts. Use them to judge how specific and how short each slot should be. Write the target repo's own facts; never copy these.

Sources: [vercel-labs/tui](https://github.com/vercel-labs/tui) (Apache-2.0) and [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) (Apache-2.0), `.agents/skills/technical-writer/`, version 1.3.

## tui: a TypeScript library

**description**

> Write, review, and edit developer documentation for tui, a TypeScript library for terminal interfaces that compiles to native executables with scriptc, including its README and JSDoc. Use for getting-started guides, tutorials, API references, conceptual explanations, integration guides, migration guides, troubleshooting, and code examples.

**Repo section** (inserted after the intro paragraph)

> ## tui documentation
>
> tui is a TypeScript library for terminal interfaces, built to compile with scriptc. Its documentation is the root `README.md`, which follows scriptc's README and stays as short, the docs site in `apps/docs` (its pages in `content/docs`, and a type-checked copy of each code sample in `snippets`), which the README links to, and the JSDoc on every public export in `packages/tui/src`, marked `@stable` or `@experimental`. Read `AGENTS.md` before editing either.
>
> Compile every example before publishing it: run it with `node`, and build it with `npx scriptc build`. Take performance numbers only from `pnpm bench` and `node benchmarks/start.ts`, and say the screen size and the machine. Run `pnpm format` and `pnpm lint` after editing.

**Source of truth** (sentence added to "Ground the content")

> For tui subjects, start with the implementation in `packages/tui/src` and its tests; for scriptc behavior, use scriptc.dev.

**Names** (`references/technical-verification.md`, capitalization line)

> Preserve capitalization such as Vercel, Next.js, GitHub, GitLab, Bitbucket, Turborepo, Turbopack, AI SDK, and scriptc where those names apply. Use npm and pnpm in lowercase. Distinguish the Yarn brand from the `yarn` command. Keep generic concepts lowercase unless their position requires capitalization. Write tui and scriptc in lowercase, even at the start of a sentence.

## agent-desktop: a CLI and C library, read by humans and agents

**description**

> Write, review, and edit agent-desktop documentation, including the docs site in apps/docs served at agent-browser.dev/desktop, READMEs, the agent skills in skills/, changelog entries, commit messages, PR descriptions, and issues. Use for getting-started guides, command references, conceptual explanations, integration guides, troubleshooting, and code examples.

**Intro paragraph** (first sentence rewritten for the readers)

> Write documentation that helps developers and AI agents understand agent-desktop, choose a command, automate a desktop app, and diagnose failures.

**Repo section**

> ## Write for people and agents
>
> agent-desktop's docs have two readers: developers who install and wire up the CLI or the C library, and AI agents that call it. Agents read the same pages as Markdown (`/desktop/<page>.md`, `/desktop/llms.txt`) and read the skills in `skills/` through `agent-desktop skills get`. Write every page so both can act on it:
>
> - Lead with the command or answer. Show the exact invocation and the JSON it returns, then explain the fields that matter.
> - Keep each page to one task or topic. Be complete within that topic and short everywhere else. Link to the command reference instead of repeating flags.
> - Make every example runnable as written in the platform's default shell. Use real command names, flags, error codes, and ref formats.
> - State platform differences in place, next to the claim they qualify, and link to the platform skill for the full list.
> - Prefer plain structure that survives conversion to Markdown: headings, lists, tables, and fenced code. Do not hide required steps in tabs, images, or interactive components.

**Docs site** (paragraph added to "Work within the documentation site")

> The docs site is a Geistdocs app in `apps/docs`. Pages are MDX files in `apps/docs/content/docs/` with `title`, `navTitle`, and `description` frontmatter, and `meta.json` sets their order in the sidebar. Follow the page style of agent-browser's docs at agent-browser.dev: no H1 in the body, `bash` code blocks with aligned `#` comments, and HTML `<table>` instead of pipe tables. When a page documents behavior, update the matching skill in `skills/` and the README in the same change, because agents read those too.

**Source of truth** (replaces the "Verify changeable product facts" sentence)

> Verify changeable product facts before presenting them as established. For agent-desktop, the code and its tests are the source of truth. `skills/` holds agent usage, `CONCEPTS.md` holds vocabulary, `docs/json-output.md` holds the JSON contract, and `agent-desktop <command> --help` shows the shipped flags. A doc that contradicts the code is a defect; fix it rather than copying it. For other Vercel subjects, use the relevant official documentation, such as vercel.com, nextjs.org, and agent-browser.dev. Verify integrations against the dependency's own documentation as well.

**Domain checks** (section added to `references/technical-verification.md`, before "Validation")

> ## agent-desktop commands and output
>
> Check each command against its source before documenting it. Commands are declared in `src/cli/` with arguments in `src/cli_args/`, and each command's behavior lives in `crates/core/src/commands/<name>.rs`. Platform behavior lives in `crates/macos`, `crates/windows`, and `crates/linux`.
>
> - Copy JSON examples from real output or from `docs/json-output.md`. Keep the envelope fields (`version`, `ok`, `command`, `data` or `error`) and the current contract version.
> - Use the documented error codes and exit codes, and name the `recovery` strategy only where the error carries one.
> - Write refs in their qualified form (`@s8f3k2p9:e1`). A bare `@e1` is rejected as input.
> - Check each platform claim against that platform's skill (`skills/agent-desktop-macos/`, `skills/agent-desktop-windows/`, `skills/agent-desktop-linux/`). A command name that exists on every platform can still fail closed on one.
> - For the C library, check signatures against the generated header `crates/ffi/include/agent_desktop.h` and the FFI skill in `skills/agent-desktop-ffi/`.

agent-desktop also pointed `AGENTS.md` and `CONTRIBUTING.md` at the skill and linked `.claude` to `.agents` so Claude Code finds it.
