# Agent Promotion Pipeline

How a scheduled-task agent goes from *planned* to *live*. Applies only to scheduled-task agents (unattended, persistent, no human watching in real time). On-demand subagent roles are exempt — a human/session is always present when they run, so the unattended-execution gates below don't apply to them.

## The gates

- **Gate 0 — Row exists.** Trigger + stop condition stated in `AGENT_SYSTEM.md`'s inventory table. Nothing gets built before this.
- **Gate 1 — Spec confirmed.** A short spec states: trigger/cron, tier, scope (which files/dirs it may touch), a kill-switch check, and failure handling. The Founder reads it and either approves or returns open questions.
- **Gate 2 — Founder go/no-go to BUILD.** Explicit, dated decision-log entry **before** any spec is written or the schedule is registered. Registering something that then runs unattended is functionally a production deploy — the fixed-checkpoint rule in `BOUNDARIES.md` applies here, no confidence threshold overrides it.
- **Gate 3 — Build.** The agent's spec/instructions must include: a kill-switch check (step 0), explicit scope/file-write boundaries, and a cross-run consecutive-failure tracker with self-disable at 2 failures — written defensively enough that a crash mid-run doesn't silently bypass it (e.g. don't gate the failure counter behind a step a crash upstream would skip).
- **Gate 3.5 — Calibration** (only when it applies). If the agent's output quality depends on subjective judgment — not just pass/fail correctness (e.g. "is this on-brand," "is this a good headline") — build a calibration set before Gate 4: a scoring rubric plus at least one deliberately-bad and one deliberately-good example, run once to confirm it actually separates them, before the judge is trusted on real input. Agents that only need pass/fail checks (build succeeds, tests green, a required field is non-empty) skip this gate.
- **Gate 4 — Dry-run.** Register disabled, or trigger one manual run, before any recurring unattended execution. Inspect the actual output artifacts (log file, state file, any external send) — "it returned without error" is not enough.
- **Gate 5 — Founder go/no-go to ENABLE.** A second, distinct, explicit decision-log entry authorizing the recurring schedule to go live. Distinct from Gate 2 because "approved to build and test" ≠ "approved to run autonomously forever."
- **Gate 6 — Monitor N cycles** (pick a minimum, e.g. 3 real fires). Confirm per fire: it fired on schedule (or a known scheduling limitation explains a delay), output artifacts updated as expected, and there's no silent gap between "the scheduler says it ran" and "the task's own files say it ran."
- **Gate 7 — Close-out.** `AGENT_SYSTEM.md` row annotated with live status, a closing decision-log entry, everything committed.

## Status (example)

Replace with your own agents. Shown here so the table's shape is clear against `AGENT_SYSTEM.md`'s example inventory.

| Agent | Gate reached | Notes |
|---|---|---|
| Usage-log consolidator | Gate 7, live | Full pipeline run properly; 3 real fires observed before close-out. |
| Backlog Builder | Gate 7, live | Dry-run caught a scope-boundary bug before enable; fixed, re-run, then promoted. |
| Content Drafter | Gate 5, live | Calibration (Gate 3.5) run against one deliberately weak draft and one strong one before trusting the judge on real topics. Gate 6 still accumulating fires. |

## Open decisions

Keep a running list here of anything about an agent's promotion that's still an open question for the Founder — so it doesn't get buried inside a status table cell. Clear an item by linking to the decision-log entry that resolved it, don't just delete the line.
