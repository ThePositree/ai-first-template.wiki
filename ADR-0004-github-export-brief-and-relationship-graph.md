# ADR-0004-github-export-brief-and-relationship-graph

Status: superseded by ADR-0005

Date: 2026-08-24

## Context

The owner clarified that GitHub export should not be a fixed Issues-only action. When an owner asks to sync with GitHub, the agent should first ask what GitHub surfaces to use, such as Issues, Projects, Wiki, Discussions, and whether the export should be one-time or ongoing sync.

Local the installed memory workspace files contain path references that are useful to agents but not rich enough in GitHub. GitHub should present nicer relationships between issues, wiki pages, discussions, decisions, and project views without polluting local Markdown with GitHub-specific links.

## Decision

Before GitHub sync, agents run a briefing. Prefer ask mode when available; otherwise ask questions in chat and wait for the owner's next response.

AI-first instructions should describe briefing topics, not dictate one fixed questionnaire or fixed answer set. The agent should formulate questions and answer options naturally for the owner, repository, language, and available GitHub surfaces. When offering choices, the agent should include a path for a custom owner answer.

The briefing should cover surfaces, entity placement, scope, labels, Projects, Wiki, Discussions, relationship detail, existing GitHub data, sync mode, source of truth, conflict handling, approval semantics, visibility/noise, and dry-run preference.

Approved briefing results should be recorded in `project memory/github-sync.md`. For one-time export, this records the selected export policy and `sync: disabled`. For ongoing sync, it also records source-of-truth, conflict, and relationship mapping policy.

GitHub export must generate GitHub-only relationship blocks and stable hidden markers in exported entities. Local the installed memory workspace Markdown remains clean and is not rewritten with GitHub-only relationship links unless the owner explicitly approves an ongoing sync policy that makes GitHub a source of truth.

Issues remain the portable baseline. Projects, Wiki, and Discussions are optional surfaces selected in the briefing and used only when enabled and permissioned.

## Consequences

The owner gets control over the shape of GitHub infrastructure before anything is created. Exported GitHub records can have rich navigation and relationship context without making local the installed memory workspace harder to read.

Ongoing sync becomes a separate explicit mode instead of a side effect of export. Future implementation needs a relationship registry for sync-approved repositories so new local entities can be matched to existing or new GitHub entities. Even one-time export should leave a local policy record so future agents know what the owner chose.

## Alternatives Considered

- Always export only to Issues: rejected because Projects, Wiki, and Discussions are useful when the owner wants richer GitHub infrastructure.
- Write GitHub links back into the installed memory workspace: rejected because local memory should stay plain and portable by default.
- Enable ongoing sync automatically: rejected because sync creates conflict and source-of-truth decisions that need owner approval.

## References

- `project memory/specs/github-memory-export.md`
- GitHub docs: Projects support views, fields, charts, templates, status updates, and automation.
- GitHub docs: Wiki is for long-form repository documentation.
- GitHub docs: Discussions use categories and formats for organized conversations.

---

## GitHub Links

- Project: https://github.com/users/ThePositree/projects/3
- Repository: https://github.com/ThePositree/ai-first-template
