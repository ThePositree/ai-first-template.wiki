# github-memory-export

Status: implemented

## Goal

Let the owner ask an agent, in natural language, to move local the installed memory workspace memory into GitHub infrastructure.

The owner should not need to learn a skill, hook, CLI, command, or prepared AI-first script. The product-facing workflow is: "ask your agent to export AI-first memory to GitHub." The agent then chooses suitable GitHub tooling for that repository.

## Surface Model

Use GitHub Issues as the portable baseline because Issues are widely available and work with the GitHub CLI.

- `project memory/IN_PROGRESS.md` sections become open issues labeled `ai-first` and `ai-first:active`.
- `project memory/BACKLOG.md` sections become open issues labeled `ai-first` and `ai-first:backlog`.
- `project memory/IDEAS.md` sections become open issues labeled `ai-first` and `ai-first:idea`, with clear text that ideas are not approved work.
- Priorities `P0`, `P1`, and `P2` become labels `priority:P0`, `priority:P1`, and `priority:P2`.
- Long-form memory such as project, vision, requirements, architecture, decisions, post-mortems, and changelog summaries should use Wiki when the owner selects Wiki and Wiki is enabled. If Wiki is disabled or not selected, the agent must ask before using an issue summary fallback.

Optional surfaces:

- GitHub Projects can provide board/table/roadmap views over the exported Issues when the repository or organization supports Projects and the agent has permissions.
- GitHub Wiki can hold long-form project memory such as project overview, vision, architecture, requirements, ADRs, and post-mortems when Wiki is enabled.
- GitHub Discussions can hold ideas, proposals, decision-needed conversations, and owner-agent Q&A when Discussions are enabled.

The portable baseline must not require GitHub Projects, Wiki, Discussions, custom apps, webhooks, prepared AI-first exporter scripts, or persistent installed scripts.

## Briefing

When the owner asks to sync with GitHub, the agent should run a fresh briefing before export unless the owner explicitly says to reuse an existing recorded policy. Prefer the agent's ask mode when available. If ask mode is not available, ask in chat and wait for the next owner response.

Do not hard-code one canonical questionnaire in AI-first instructions. Agents should formulate the questions, answer options, and language naturally for the owner and repository. When presenting choices, include a way for the owner to give a custom answer.

The briefing should cover these topics:

- GitHub surfaces: Issues, Projects, Wiki, Discussions, or any custom combination.
- Entity placement: where active work, backlog, ideas, ADRs, post-mortems, project overview, requirements, architecture, changelog summaries, and decision-needed items should live.
- Scope: which the installed memory workspace memory categories should be projected into GitHub now, and which should stay local-only.
- Labels: label naming scheme, default label set, priority labels, status labels, sync labels, owner-approval labels, and whether to preserve existing repository label conventions.
- Projects: whether to create/update a GitHub Project, what views it should have, and what custom fields matter.
- Wiki: whether to mirror long-form memory into Wiki pages and how pages should be named/grouped.
- Discussions: whether ideas, proposals, questions, and decision-needed items should use Discussions, and which categories/formats fit.
- Relationship graph: how much relationship detail to generate in GitHub bodies and which relation types matter for this repository.
- Existing GitHub data: whether to update matching AI-first markers, link existing issues/discussions/wiki pages, skip existing records, or ask before touching them.
- Sync mode: one-time export or ongoing sync.
- Source of truth for ongoing sync: the installed memory workspace, GitHub, or ask-on-conflict.
- Conflict handling: what the agent should do when both local memory and GitHub changed.
- Ownership and approvals: which exported entities represent approved work versus ideas or proposals.
- Visibility and noise: whether to create many fine-grained entities or fewer summary entities.
- Dry-run preference: whether the agent should show a plan before writing to GitHub.

The agent should persist the briefing result after owner approval. Suggested local record:

```text
project memory/github-sync.md
```

For one-time export, record the selected export profile, date, GitHub repository, selected surfaces, label policy, relationship policy, and the fact that sync is disabled. For ongoing sync, also record source-of-truth and conflict policy. This file is a sync/export policy record, not GitHub-only decoration inside normal task files, and not permission to run future GitHub writes without asking.

Default if the owner wants the shortest path:

- Issues for active work and backlog.
- Ideas as Discussions when Discussions are enabled, otherwise as clearly labeled idea Issues.
- Long-form memory in Wiki when selected and enabled; otherwise ask before creating an issue summary fallback.
- Labels use the standard `ai-first:*`, `priority:*`, `sync:*`, and `owner-approval:*` scheme.
- Wiki and Projects skipped unless the owner explicitly chooses them.
- One-time export unless the owner explicitly chooses ongoing sync.

## GitHub Relationship Graph

GitHub should contain the rich cross-links; local the installed memory workspace Markdown should stay clean and should not be rewritten to include GitHub-only relationship markup.

The agent should build relationship links after it creates or finds the relevant GitHub entities and knows their actual URLs, issue numbers, discussion URLs, wiki page URLs, or project URLs. A one-pass export that only writes local paths is not enough when the owner asked for rich GitHub relationships.

Every exported GitHub entity should include:

- a hidden stable marker, for example `<!-- ai-first-export:backlog:p1:task-slug -->`;
- a source pointer, for example `Source: project memory/BACKLOG.md`;
- a relationship block generated only for GitHub;
- labels that encode kind, priority, and sync status.

Suggested labels:

- `ai-first`
- `ai-first:active`
- `ai-first:backlog`
- `ai-first:idea`
- `ai-first:memory`
- `ai-first:decision`
- `ai-first:post-mortem`
- `priority:P0`, `priority:P1`, `priority:P2`
- `sync:one-time`
- `sync:enabled`
- `owner-approval:needed`

Suggested relationship block in GitHub entity bodies:

```markdown
## AI-first Links

- Source memory: `project memory/BACKLOG.md`
- Related memory: #12
- Related decision: #18
- Parent project item: AI-first Project / Backlog
- Sync mode: one-time
```

Preprocessing rules:

- Convert local `AI-first memory workspace/...` links and path mentions into GitHub-friendly links where possible.
- If a source file has a GitHub mirror entity, link to that issue, wiki page, discussion, or project item instead of leaving a raw local path.
- Keep the raw local path as a small source pointer for traceability.
- Never write GitHub-only links back into local the installed memory workspace files unless ongoing sync explicitly says GitHub is the source of truth.
- Preserve idea boundaries: links from ideas to backlog/issues must not imply owner approval.

Relationship registry:

- For one-time export, the registry can live only inside hidden GitHub markers and generated relationship blocks.
- For ongoing sync, the agent should maintain a local mapping file only after owner approval, for example `project memory/github-sync.md` or a future manifest field.
- New local entities created after sync approval must either reuse an existing GitHub entity by marker or create a new GitHub entity and update the relationship graph.
- When conflicts appear, ask before choosing the installed memory workspace or GitHub as winner unless the owner selected a source-of-truth policy in the briefing.

## Projects Design

When the owner chooses Projects and permissions allow it, create or update an AI-first Project with:

- Board view grouped by `Status`: Active, Backlog, Ideas, Done.
- Table view sorted by Priority and updated date.
- Roadmap view only when date fields exist.
- Custom fields:
  - `AI-first Kind`: active, backlog, idea, memory, decision, post-mortem.
  - `Priority`: P0, P1, P2.
  - `Source file`: local the installed memory workspace path.
  - `Sync mode`: one-time, enabled, local-source, github-source, ask-on-conflict.
  - `Owner approval`: approved, not-approved, needs-decision.

Projects should reference Issues/PRs/discussions rather than replace them as durable records.

If Projects are disabled or the agent lacks permission, ask whether the owner wants Projects enabled. If the agent cannot enable Projects or refresh permissions, explain the required owner-side action and wait for the owner or choose a fallback only after approval.

## Wiki Design

When the owner chooses Wiki and Wiki is enabled, mirror long-form memory into Wiki pages:

- `PROJECT.md` -> `AI-first Project`
- `VISION.md` -> `AI-first Vision`
- `REQUIREMENTS.md` -> `AI-first Requirements`
- `ARCHITECTURE.md` -> `AI-first Architecture`
- ADRs -> `AI-first Decisions / ADR-xxxx`
- post-mortems -> `AI-first Post-mortems / <name>`

Wiki pages should include a source pointer and relationship block, but local the installed memory workspace files should not be rewritten with Wiki links unless sync policy later requires it.

If Wiki is disabled and the owner selected Wiki or long-form memory, ask whether the owner wants Wiki enabled. If the agent cannot enable Wiki, explain the required owner-side action and wait for the owner or choose a fallback only after approval.

## Discussions Design

When the owner chooses Discussions and Discussions are enabled:

- ideas can become Discussions in an Ideas or Proposals category;
- decision-needed questions can become Discussions in a Q&A or Decisions category;
- open-ended owner-agent questions can become Discussions when durable conversation is useful.

Discussions should not be used for approved implementation tasks. Approved active/backlog work should remain Issues so it can be assigned, labeled, tracked, and included in Projects.

If Discussions are disabled and the owner selected Discussions for ideas, proposals, or questions, ask whether the owner wants Discussions enabled. If the agent cannot enable Discussions, explain the required owner-side action and wait for the owner or choose a fallback only after approval.

## Agent Workflow

When the owner asks to export AI-first memory to GitHub, the agent should:

1. Read `AI-first memory workspace/README.md` and the project memory.
2. Run a fresh briefing that covers the topics above and lets the owner provide custom answers, unless the owner explicitly says to reuse an existing recorded policy.
3. Confirm selected GitHub surfaces are enabled and the agent has the needed permissions.
4. For each selected-but-disabled surface, ask whether the owner wants it enabled; if the agent cannot enable it, explain the exact owner action required and wait or fall back only after approval.
5. Record the owner-approved briefing result in `project memory/github-sync.md`.
6. Show a plan of labels and GitHub entities to create/update/link, then wait for explicit apply confirmation.
7. Create or update the selected GitHub entities using stable hidden markers.
8. After entities exist, update GitHub bodies with GitHub-native relationship links between issues, discussions, wiki pages, projects, and source the installed memory workspace paths.
9. Report the created/updated/skipped records.
10. If ongoing sync was not answered in the briefing, ask whether GitHub and the installed memory workspace should be kept in ongoing sync.

Until the owner approves ongoing sync, GitHub is a projection of the installed memory workspace, not a second source of truth.

## Non-Goals

- No required CLI knowledge for owners.
- No installed `AI-first memory workspace/scripts` directory.
- No prepared source-repository GitHub exporter as product behavior.
- No automatic two-way sync unless the briefing explicitly approves it.
- No promotion of ideas into approved tasks.
- No GitHub-only relationship markup written into local the installed memory workspace memory by default.

## Acceptance

- Installed envelope tells future agents how to perform the natural-language export without relying on prepared scripts.
- Agent briefing captures selected GitHub surfaces and sync policy before export.
- Agent briefing captures label policy, entity placement, scope, relationship policy, existing-data policy, and dry-run preference.
- A recorded policy does not authorize future GitHub writes without a fresh briefing or explicit owner instruction to reuse it.
- Agent asks about selected-but-disabled GitHub surfaces and explains owner-side setup when needed.
- Agent shows a plan and waits for explicit apply confirmation before writing to GitHub.
- The approved briefing result is recorded in `project memory/github-sync.md`.
- GitHub export bodies contain generated relationship blocks that make the installed memory workspace links navigable in GitHub.
- Local the installed memory workspace files stay clean unless ongoing sync is approved with an explicit policy.

---

## GitHub Links

- Project: https://github.com/users/ThePositree/projects/3
- Repository: https://github.com/ThePositree/ai-first-template
