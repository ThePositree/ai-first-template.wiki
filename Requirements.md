# Requirements

Core requirements:

- install one small Markdown envelope into a repository;
- keep installed repositories passive by default: no daemon, hosted service, hidden database, global CLI, repeated runner command, or target-repository `node_modules`;
- keep root `AGENTS.md` as a thin handoff to `.ai-first/README.md`;
- store compact durable project memory under `.ai-first/context`;
- use progressive disclosure: agents read compact startup context first and load detailed playbooks only when triggered;
- support detailed workflow guidance through `.ai-first/playbooks`;
- avoid overwriting user files silently;
- make fresh chats able to recover project state with less repeated owner explanation;
- cover source code behavior with tests, including installer behavior, clean targets, and existing repositories with owner-authored files;
- keep source tooling on pnpm, mise, Rolldown, Vitest, Oxlint, and Oxfmt;
- provide a documentation website that explains installation, owner workflow, agent workflow, and AI-first memory;
- let an owner ask an agent to migrate AI-first task state into GitHub or another tracker without requiring the owner to learn a CLI, hook, or skill;
- require a fresh owner briefing before tracker migration unless the owner explicitly says to reuse an existing recorded policy;
- brief the owner by topic rather than a hard-coded questionnaire, including surfaces, entity placement, scope, labels or fields, Projects, Wiki, Discussions, relationships, existing data, source of truth, conflict handling, approvals, visibility, and dry-run preference;
- let the owner provide custom answers in the tracker migration brief;
- show the planned external entities and get explicit apply confirmation before writing to GitHub or another tracker;
- support tracker migration, not default mirroring, so task state has one active source of truth;
- use repository-native tracker labels or fields instead of AI-first-branded tracker metadata;
- optionally use GitHub Projects, Wiki, and Discussions when the owner selects them and the repository supports them;
- ask about enabling selected-but-disabled GitHub surfaces, explain exact owner-side setup when the agent cannot enable them, and wait for owner instruction before falling back;
- avoid prepared AI-first exporter scripts; agents should choose suitable tracker tooling, temporary scripts, API calls, or manual CLI steps per repository;
- keep tracker-only relationship links out of normal `.ai-first` memory unless the owner explicitly approves the tracker as source of truth.

Open questions:

- when to add a release-level checksum manifest for prebuilt release archives or binaries;
- how much context belongs only in the installable envelope versus public project docs.

---

## GitHub Links

- Project: https://github.com/users/ThePositree/projects/3
- Repository: https://github.com/ThePositree/ai-first-template
