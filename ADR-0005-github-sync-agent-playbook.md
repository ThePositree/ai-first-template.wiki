# ADR-0005-github-sync-agent-playbook

Status: accepted

Date: 2026-08-24

Supersedes: ADR-0003 and ADR-0004.

## Context

The first GitHub export implementation added a source-repository helper that could build and apply a GitHub export plan. In practice this encouraged an agent to treat an old `project memory/github-sync.md` policy and a helper command as permission to write to GitHub without a fresh owner briefing.

AI-first is installed into arbitrary repositories as local memory and agent instructions. Installed projects do not receive source-repository npm scripts, and AI-first cannot predict every repository's GitHub setup, permissions, preferred surfaces, or relationship model.

## Decision

GitHub sync/export is an agent playbook, not a prepared exporter script.

AI-first instructions require a fresh owner briefing before each GitHub export/sync request unless the owner explicitly says to reuse an existing recorded policy. The agent records approved policy in `project memory/github-sync.md`, but that file is not permission to run future GitHub writes.

Before writing to GitHub, the agent must show the planned entities and get explicit apply confirmation. The agent chooses the appropriate implementation mechanism for the repository: GitHub CLI, MCP tools, API calls, temporary scripts, or manual CLI steps.

Issues remain the portable baseline for active and backlog work. Projects, Wiki, Discussions, labels, milestones, and other GitHub surfaces are selected during the briefing. If a selected surface is disabled or inaccessible, the agent asks whether the owner wants it enabled. If the agent cannot enable it, the agent explains the exact owner-side setup required and waits for the owner or chooses a fallback only after approval.

GitHub-only relationship links are generated in GitHub entities after the agent creates or finds those entities and knows their URLs. Normal the installed memory workspace Markdown stays clean unless the owner explicitly approves GitHub as a source of truth.

## Consequences

Future agents cannot justify skipping the briefing by pointing at an old policy file or source helper. The workflow remains portable to installed repositories and can adapt to each repository's GitHub capabilities.

The project no longer maintains a GitHub exporter helper or source tests for it. Quality now depends on clear agent instructions, explicit owner confirmation, and local policy records.

## Alternatives Considered

- Keep the helper and add an apply guard: rejected because it still centers the workflow on a source-only script installed projects do not have.
- Ship an installed exporter script: rejected because AI-first should not require persistent maintenance scripts or preguess each repository's GitHub model.
- Issues-only export without briefing: rejected because the owner wants Projects, Wiki, Discussions, and relationship choices to be discussed rather than silently degraded.

## References

- `project memory/specs/github-memory-export.md`
- `project memory/github-sync.md`

---

## GitHub Links

- Project: https://github.com/users/ThePositree/projects/3
- Repository: https://github.com/ThePositree/ai-first-template
