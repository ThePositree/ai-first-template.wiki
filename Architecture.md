# Architecture

Current shape:

- `envelope/files` is the installable Markdown envelope for target repositories.
- Installed root `AGENTS.md` tells agents to read `.ai-first/README.md`.
- `.ai-first/context` stores compact durable memory for product state, tasks, decisions, architecture notes, and recent history.
- `.ai-first/playbooks` stores detailed workflow guidance loaded only when the owner request or current task triggers it.
- `src/installer/install.ts` contains the local installer source.
- `src/lib/install-plan.ts` contains shared installer planning and apply logic.
- `rolldown.config.mjs` builds the installer into `dist/install.js`.
- `scripts/install.sh` is the public install entrypoint.
- `site` is a Next.js documentation app in the root pnpm workspace.
- `mise.toml` pins project tool versions, including Node.js and pnpm.

Tooling:

- package manager: pnpm;
- source bundler: Rolldown;
- tests: Vitest;
- lint: Oxlint with Ultracite presets;
- format: Oxfmt with Ultracite formatting presets;
- docs: Next.js.

Install flow:

1. The owner runs the public install entrypoint against a target repository.
2. Hosted mode downloads the selected GitHub ref tarball.
3. Source repository tooling builds and runs outside the target repository.
4. The installer copies `envelope/files`, `VERSION`, and `manifest.json`.
5. Installed agents start from root `AGENTS.md`, then `.ai-first/README.md`.

Installed target repositories do not depend on pnpm, Node.js, `npx`, `node_modules`, a daemon, a hidden database, or a persistent AI-first CLI after installation.

Memory surfaces:

- source project Markdown describes the `ai-first` OSS project itself through maintainer-facing docs such as root `PRODUCT.md`, root `AGENTS.md`, README, site docs, GitHub Wiki, Discussions, Issues, and release notes. It does not mean a root `.ai-first` directory in this source repository;
- installable envelope Markdown lives under `envelope/files` and is installed into user repositories;
- public-facing documentation lives in `README.md`, `site`, changelog, release notes, Issues, Discussions, and Wiki.

Tracker migration:

- tracker migration is an owner-approved agent workflow;
- AI-first provides guidance and policy memory, not a prepared background sync service or installed exporter;
- agents must run a fresh briefing unless the owner explicitly says to reuse an existing recorded policy;
- agents choose appropriate tracker tooling per repository, such as `gh`, MCP tools, API calls, temporary scripts, or manual CLI steps;
- GitHub Issues are the portable baseline for GitHub active/backlog work;
- Projects, Wiki, and Discussions are optional selected GitHub surfaces;
- use repository-native labels or fields instead of AI-first-branded tracker metadata;
- if a selected surface is disabled or inaccessible, the agent asks whether to enable it, explains exact owner-side setup when needed, and waits or falls back only after approval;
- `.ai-first/context` remains the active task source until the owner approves a different source of truth;
- do not mirror task state between `.ai-first` and a tracker by default.

When project behavior changes, agents must decide whether each surface needs the same update. Source-only behavior does not automatically belong in the installable envelope, and installed-repository behavior should not be documented only in source memory.

Progressive memory graph design is tracked in `progressive-memory-graph`. The current implemented model uses compact startup context plus triggered playbooks.

---

## GitHub Links

- Project: https://github.com/users/ThePositree/projects/3
- Repository: https://github.com/ThePositree/ai-first-template
