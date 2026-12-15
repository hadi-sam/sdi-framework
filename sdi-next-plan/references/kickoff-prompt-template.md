# Kickoff Prompt Template

After this skill generates the next plan, the user hands it to a coding agent. The kickoff requires audit-first and the persistent operating profile, while leaving checkpoints, tests and review proportional to real risk.

Keep this template in sync with the equivalent file in `mvp-architect/references/kickoff-prompt-template.md`. Both skills carry their own copy on purpose: each skill is self-contained.

## The template

Paste this at the start of the user's first session for the new work item, replacing the placeholders.

```
Implementing [Phase N / <slug>] of this project per docs/IMPLEMENTATION_PLAN_[PHASE_N | <slug>].md.

[For Claude Code / Codex:] Use the `sdi-mode` skill for this work.
[For Roo Code / Kilo Code / OpenCode:] Activate the `sdi-mode` custom mode for this work.

Read in this order before writing any code:
1. README.md to get context.
2. AGENTS.md or CLAUDE.md (project facts — stack, doc map, conventions, and the work index if the fact sheet carries one).
3. docs/IMPLEMENTATION_PLAN_[PHASE_N | <slug>].md fully.
4. docs/PROJECT_STRUCTURE.md for conventions.
5. docs/ARCHITECTURE.md — at minimum the type-specific section and the critical flows.
6. docs/KNOWN_ISSUES.md — confirm whether any known issue is in scope or must stay deferred.

Then audit the plan against the actual repo state. Produce an audit report covering:
- Blockers (things preventing start)
- Plan-repo divergences (where plan and repo disagree — the repo wins)
- Open questions for me
- Aligned / no action items

Read the work-item operating profile in plan §0. If a function to dispatch is pending, ask me once before its first dispatch and persist my answer. Do not choose a model, effort, vendor, replacement or reviewer quantity yourself.

After the audit, stop only if there is an open product/architecture/scope decision, irreversible or production action, migration hazard, or other material risk that the plan's Autonomy field does not cover under the project's standing authorization. Otherwise implement the smallest sufficient change and use only evidence justified by the changed flow, an approved acceptance criterion or an existing mandatory gate.
```

The prompt is short because the SDI discipline (8-step loop, audit-first, stop-and-review, DECISIONS, memory, document precedence, tone) is loaded by the `sdi-mode` skill or custom mode. The kickoff just signals "we're starting this work item — proceed with audit".

Substitute `[Phase N / <slug>]` with whichever naming applies — `PHASE_N` for discrete phases (greenfield/migrations) or `<slug>` for free-form work (features/maintenance in ongoing projects). Drop the line that doesn't match the user's tool.

## When generating the kickoff for a specific user

The output to the user includes the kickoff prompt with the right line picked, not both. Decide based on what the user said about their tool:

- User mentioned Claude Code or Codex → keep the **skill** line.
- User mentioned Roo, Kilo, or OpenCode → keep the **custom mode** line.
- User didn't say → present both inline (so they can pick) or ask which they're using before generating the final prompt.

## Variations for mid-project prompts

### Starting Phase N (where N > 1)

```
Phase N-1 is shipped (see DECISIONS.md, KNOWN_ISSUES.md, and PROJECT_STRUCTURE.md for what was delivered, deferred, or fixed).

Now implementing Phase N per docs/IMPLEMENTATION_PLAN_PHASE_N.md.

[For Claude Code / Codex:] Use the `sdi-mode` skill for this work.
[For Roo Code / Kilo Code / OpenCode:] Activate the `sdi-mode` custom mode for this work.

Follow the same proportional SDI discipline as Phase 1:
1. Read the plan fully.
2. Audit against the current repo.
3. Produce an audit report before writing code.
4. Use checkpoints/review only at independent risk, decision or delivery boundaries.
5. Add a test only for material silent harm to data/access or an explicitly approved acceptance criterion.
6. DECISIONS.md for non-obvious choices; KNOWN_ISSUES.md for pre-existing bugs/tech debt/security gaps that stay out of scope.

Start with the audit.
```

### Continuing within a work item (phase or slug)

```
Continuing [Phase N / <slug>] from where we stopped. Last round delivered [X]; next suggested round is [Y].

[For Claude Code / Codex:] Use the `sdi-mode` skill (it should already be loaded if you're in the same session — re-invoke if needed).
[For Roo Code / Kilo Code / OpenCode:] Stay in the `sdi-mode` custom mode.

Before starting, verify:
- Round [X] is fully merged and tests are green.
- Audit state from the start of the phase is still valid (no new divergences).
- Plan §[section] for round [Y] has what you need, or needs a revision note.

Implement the smallest approved deliverable; stop only for a required user gate.
```

## What the prompts do

- **Force context loading before code.** The agent reads before writing.
- **Prime the audit discipline.** The audit is the highest-leverage step; make it explicit.
- **Establish repo-wins rule.** Prevents the agent from being hostage to a stale plan.
- **Make stops proportional.** The agent stops for real gates, not checkpoint ceremony.
- **Normalize DECISIONS.md and KNOWN_ISSUES.md.** Makes the decision trail and known-issue catalog defaults, not afterthoughts.
- **Set tone for revision notes.** Plans evolve; the agent knows how to mark that.

The skill / custom-mode mechanism differs per tool, but the behaviors expected from the agent are identical.

## When NOT to use the kickoff prompt

- If the project is a simple one-off task (script, single component, throwaway prototype), this is overkill.
- If the user is pair-coding interactively and doesn't want the audit-first discipline (short tasks, exploratory work), respect that — neither the skill nor the mode is meant to be coercive.
