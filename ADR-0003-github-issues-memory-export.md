# ADR-0003-github-issues-memory-export

Status: superseded by ADR-0005

Date: 2026-08-24

## Context

The owner wants the installed memory workspace memory to be transferable into GitHub infrastructure by simply asking an agent. The owner should not need to learn a command, skill, hook, or GitHub-specific process.

GitHub has several possible surfaces: Issues, Projects, Wiki, Discussions, labels, milestones, and repository files. Projects require additional permissions and setup. Wiki and Discussions may be disabled. Issues and labels are the most common baseline.

## Decision

Use GitHub Issues and labels as the first export target.

AI-first remains local-first. the project memory stays the source of truth until the owner explicitly approves ongoing sync. A source helper may assist agents, but installed repositories do not get persistent maintenance scripts.

After a successful export, the agent must ask the owner whether GitHub and the installed memory workspace should be kept in ongoing sync.

## Consequences

Owners can ask naturally for GitHub export without learning a new interface. Agents get a deterministic path that works in ordinary GitHub repositories.

The first version may create more issues than a richer GitHub Projects or Discussions integration would. Ideas must be labeled clearly so exporting them does not silently approve them as work.

## Alternatives Considered

- GitHub Projects first: rejected because project scope and setup are less consistently available.
- GitHub Wiki for docs and Issues only for tasks: rejected for the first version because Wiki is often disabled.
- Installed sync script: rejected because AI-first currently avoids persistent installed maintenance scripts.

## References

- `project memory/specs/github-memory-export.md`
- `project memory/IDEAS.md`

---

## GitHub Links

- Project: https://github.com/users/ThePositree/projects/3
- Repository: https://github.com/ThePositree/ai-first-template
