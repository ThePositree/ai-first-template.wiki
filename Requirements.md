# Requirements

Core requirements:

- install one small the installed memory workspace workspace into a repository;
- keep root `AGENTS.md` as a thin handoff to `AI-first memory workspace/README.md`;
- store durable project memory under the project memory;
- avoid overwriting user files silently;
- make fresh chats able to recover project state with less repeated owner explanation;
- cover source code behavior with tests, including installer behavior, clean targets, and existing repositories with owner-authored files;
- keep source tooling on pnpm, mise, Rolldown, Vitest, Oxlint, and Oxfmt;
- provide a documentation website that explains installation, owner workflow, agent workflow, and AI-first memory;
- let an owner ask an agent to export the installed memory workspace memory into GitHub without requiring the owner to learn a CLI, hook, or skill;
- require a fresh owner briefing before GitHub sync/export unless the owner explicitly says to reuse an existing recorded policy;
- brief the owner by topic rather than a hard-coded questionnaire, including surfaces, entity placement, scope, labels, Projects, Wiki, Discussions, relationships, existing data, sync policy, source of truth, conflict handling, approvals, visibility, and dry-run preference;
- let the owner provide custom answers in the GitHub sync brief;
- record owner-approved GitHub export/sync briefing results under the project memory without treating that record as permission for future writes;
- show the planned GitHub entities and get explicit apply confirmation before writing to GitHub;
- map AI-first active work and backlog into GitHub Issues and labels while keeping the project memory as the source of truth until the owner approves ongoing sync;
- optionally use GitHub Projects, Wiki, and Discussions when the owner selects them and the repository supports them;
- ask about enabling selected-but-disabled GitHub surfaces, explain exact owner-side setup when the agent cannot enable them, and wait for owner instruction before falling back;
- avoid prepared AI-first GitHub exporter scripts; agents should choose suitable GitHub tooling, temporary scripts, API calls, or manual CLI steps per repository;
- generate GitHub-only relationship blocks so local the installed memory workspace path references become useful GitHub navigation without rewriting local memory by default;
- after a GitHub export, require the agent to ask whether GitHub and the installed memory workspace should be kept in sync.

Open questions:

- final public install URL;
- release manifest format and checksum strategy;
- exact conflict report shape;
- how much context belongs only in the installed memory workspace versus public project docs.

---

## GitHub Links

- Project: https://github.com/users/ThePositree/projects/3
- Repository: https://github.com/ThePositree/ai-first-template
