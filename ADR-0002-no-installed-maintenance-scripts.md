# ADR-0002-no-installed-maintenance-scripts

Status: accepted

Date: 2026-08-12

Supersedes: `project memory/decisions/ADR-0001-repository-local-js-scripts.md`

## Context

The project briefly installed local `doctor.js`, `repair.js`, and earlier `update.js` scripts under `AI-first memory workspace/scripts`. The owner clarified that `ai-first` should be a small memory layer, not a local command system. Updates should happen through the public installer entrypoint, not through an installed script.

## Decision

Do not install maintenance scripts into target repositories.

The installed project should contain only:

- root `AGENTS.md`;
- the installed memory workspace memory files;
- `AI-first memory workspace/manifest.json`;
- `AI-first memory workspace/VERSION`.

The installer remains a source/release artifact built to `dist/install.js` and eventually exposed through a command such as:

```bash
curl -fsSL https://ai-first.dev/install | sh
```

## Consequences

Installed repositories stay simpler and contain fewer project-owned executable files. Agents recover context by reading the installed memory workspace files, not by running local commands.

Health checks and repairs, if needed later, should be handled by the installer or another external entrypoint rather than persistent installed scripts.

## Alternatives Considered

- Keep `doctor.js` and `repair.js` installed under `AI-first memory workspace/scripts`.
- Keep `update.js` installed and use it for updates.
- Install a binary or `npx`-managed command surface.

---

## GitHub Links

- Project: https://github.com/users/ThePositree/projects/3
- Repository: https://github.com/ThePositree/ai-first-template
