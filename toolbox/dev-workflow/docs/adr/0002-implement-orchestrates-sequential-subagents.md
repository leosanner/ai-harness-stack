# `implement` orchestrates one subagent per ticket, sequentially

`implement` no longer has one agent build every ticket itself. The session acts as an **orchestrator** on a stronger model: it keeps the overview of the spec and starts one **implementer subagent** per ticket, on a cheaper model, one at a time in the order recorded in the milestone. The orchestrator never reads or writes code; it briefs each subagent with pointers (spec, ticket, branch), checks the report, and decides whether to continue, retry once, or stop and ask the operator.

Review happens at two levels. Each implementer subagent runs `code-review` on its own ticket before reporting, so mistakes are caught before later tickets build on them. After the last ticket, one review subagent runs `code-review` on the whole branch against the spec, for what a per-ticket review can't see: spec coverage across tickets and consistency between them.

Both models are chosen before implementation, together with the execution mode, and recorded in the milestone's `Models:` line, so the choice is visible in the PRD and doesn't depend on whoever starts the session.

Why: a single agent working through every ticket fills its context with the earlier tickets' code, and runs the whole job on one model. A fresh subagent per ticket gives each ticket a clean context, puts the expensive model only where judgement is needed (sequencing, checking reports, deciding when to escalate), and keeps `implement` sequential on one branch, which is the difference from `implement-spec`.

This is a local change to a third-party skill, which [ADR-0001](./0001-feature-docs-in-docs-features.md) tried to avoid. It is recorded in `.agents/skills/SOURCES.md` and has to be carried over by hand when the upstream skill is updated.
