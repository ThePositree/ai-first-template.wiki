# Architecture

Current shape:

- `envelope/files` is the installable file tree for target repositories.
- Installed root `AGENTS.md` tells agents to read `AI-first memory workspace/README.md`.
- the project memory is durable Markdown memory for product state, tasks, decisions, architecture notes, and recent history.
- `src/installer/install.ts` contains the local installer source.
- `src/lib/install-plan.ts` contains shared installer planning and apply logic.
- `rolldown.config.mjs` builds the installer into `dist/install.js`.
- `scripts/install.sh` is the draft public install entrypoint used for local dogfooding.
- `site` is a Next.js documentation app in the root pnpm workspace. As of 2026-08-18, its UI has been reset to a clean Next.js + shadcn/ui baseline. Every future site layout or component change must use the shadcn skill and available shadcn MCP/CLI tooling, inspect local shadcn config/components first, search registries by functionality and UI pattern, inspect promising registry items/docs/examples/source before use, and only then compose primitives or write custom Tailwind markup.
- `mise.toml` pins project tool versions, including Node.js and pnpm.

Tooling:

- package manager: pnpm;
- source bundler: Rolldown;
- tests: Vitest;
- lint: Oxlint with Ultracite presets. Root source uses the core preset; `site` uses core, React, Next, and Ultracite's Oxlint JS-plugin presets. Agents must satisfy lint rules by changing owned source code, not by disabling rules or hiding violations. Config-level boundaries are allowed for external tool state and separately linted workspaces, but owned-source exceptions require explicit owner approval with a concrete justification.
- format: Oxfmt with Ultracite formatting presets;
- docs: Next.js.

Install flow:

1. Install dependencies with `pnpm install`.
2. Build with `pnpm build`.
3. Run `pnpm install:local -- <directory>`.
4. Installer copies `envelope/files`, `VERSION`, and `manifest.json`.
5. Installed agents start from `AGENTS.md`, then `AI-first memory workspace/README.md`.

Updates are expected to use the public install entrypoint again rather than an installed `update.js` script.

Memory surfaces:

- source project memory lives in the project memory;
- installable first-run memory lives in `envelope/files/project memory`;
- root `AGENTS.md` governs this source repository;
- `envelope/files/AGENTS.md` hands installed repositories to their local `AI-first memory workspace/README.md`;
- public-facing documentation lives in `README.md` and `site`.

GitHub export:

- owner-facing workflow is natural language: the owner asks the agent to move AI-first memory into GitHub;
- AI-first provides an agent playbook and policy memory, not a prepared exporter script;
- agents must run a fresh briefing unless the owner explicitly says to reuse an existing recorded policy;
- agents choose appropriate GitHub tooling per repository, such as `gh`, GitHub MCP tools, API calls, temporary scripts, or manual CLI steps;
- GitHub Issues are the portable baseline for active/backlog work; Projects, Wiki, and Discussions are optional selected surfaces;
- if a selected surface is disabled or inaccessible, the agent asks whether to enable it, explains exact owner-side setup when needed, and waits or falls back only after approval;
- approved GitHub export/sync briefing results are recorded in `project memory/github-sync.md`, including selected surfaces, label policy, relationship policy, sync mode, source-of-truth policy, and conflict policy;
- `github-sync.md` is not permission to run future GitHub writes; agents show the planned entities and get explicit apply confirmation before writing;
- local the installed memory workspace files must remain free of GitHub-only relationship markup unless the owner explicitly approves ongoing sync with GitHub as source of truth;
- the project memory remains source of truth until the owner explicitly approves ongoing sync.

When project behavior changes, agents must decide whether each surface needs the same update. Source-only behavior does not automatically belong in the installable envelope, and installed-repository behavior should not be documented only in source memory.

Progressive memory graph design is tracked in `project memory/specs/progressive-memory-graph.md`. The current runtime recovery model remains flat Markdown reading until that design is explicitly implemented.

---

## GitHub Links

- Project: https://github.com/users/ThePositree/projects/3
- Repository: https://github.com/ThePositree/ai-first-template
