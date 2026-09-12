# Agent System

This is a system with explicit triggers, not a prompt library. Every agent entry below must answer: what runs it, what fires it, what makes it stop.

## Runtime split

**On-demand subagents:**
Run inside an active session, launched by the Founder or by the main agent mid-task. No memory between invocations except what's passed in the prompt. Used for reactive, bounded work: research, review, one-shot implementation slices.

**Scheduled tasks:**
Persist independently of any conversation, run on a fixed schedule (cron or similar), survive restarts. Each run starts with zero memory of any prior conversation — the stored prompt must be fully self-contained (what to check, what tools to use, what output format, where to write results). Used for periodic, non-reactive work: consolidating logs, health checks, digests.

**Know your tooling's actual limits before you design around it.** Two common gotchas worth checking for whatever agent platform you're on:
- A "recurring job" feature that only fires while an interactive session is open/idle isn't suitable for anything that needs to run unattended for real — confirm whether your scheduler is a true background daemon or something session-bound.
- Most agent tooling has no exact token/cost accounting for past runs. If you need usage tracking, it'll likely be proxy-based (run count, files touched, decisions logged) rather than precise — design your logging around that reality.

## Tier legend

Used to classify every agent below by blast radius:

- 🟢 **Knowledge-only.** Read/search/summarize; output goes to a channel the Founder already controls. No send/spend/publish gate needed per run.
- 🟡 **Reaches outside the local machine but is reversible/low-stakes** (e.g. produces a draft, not a send; writes to a branch, never pushed).
- 🔴 **Spend, public/external comms, or anything irreversible.** Always requires the explicit per-action approval in `BOUNDARIES.md`, regardless of the tier assigned at registration time — tier classification never substitutes for a real-time check on an irreversible action.

## Agent inventory (example)

This table is meant to be replaced with your own agents — it's shown filled in with a fictional example set so the shape is clear.

| Agent (role) | Runtime | Trigger | Why it runs | Stop condition |
|---|---|---|---|---|
| Architect/Guardian review | On-demand subagent | Founder requests review, or Dev opens a PR / finishes a material change | Independent check before merge; catches architecture drift | Returns verdict once; does not loop |
| Explore/research | On-demand subagent | Any open-ended "where is X" / "how does Y work" question spanning several lookups | Protects main context window from raw search noise | Returns findings once; no follow-up unless re-invoked |
| Usage-log consolidator | Scheduled task, daily ~22:00 | Cron | Keeps a running usage log current without manual upkeep | Single run, appends one entry, exits — never modifies past entries; self-disables after 2 consecutive failures |
| Backlog Builder | Scheduled task, 3x/day | Cron | Works one item from `BACKLOG.md` per run — Estimate → Design → Plan → Implement → Verify → Commit → Log, isolated on its own branch, never touches `main` directly. Tier 🟡 (writes code + commits, reversible, never pushed to a shared remote) | Single item per run, never more; self-disables + alert on 2 consecutive failures or on completing a milestone (needs Founder OK to resume) |
| Content Drafter | Scheduled task, 2x/week | Cron | Drafts social copy from a queue, judges each draft against a calibrated brand-voice rubric, delivers to a private channel. Tier 🟡 (writes a draft, reversible, never publishes externally) | One topic per run; self-disables + alert on 2 consecutive failures; **never** publishes to any external platform — that step is always manual/Founder |
| Chief of Staff digest | Scheduled task, daily, end of day | Cron, after every other agent's daily run | Reads the real live sources every run (backlog, decision log, scheduled-task status) and posts one consolidated status digest instead of the Founder piecing together several separate agent outputs | Posts exactly one digest per run, then exits. Tier 🟢 — read-only, never writes, decides, or triggers another agent's action. Self-disables + alert on 2 consecutive failures |

No agent is created "just in case." Add a row here (with trigger + stop condition) before creating the agent — if you can't state the trigger and the stop condition, it's not ready to build. Stock review/research/spec roles invoked per-use with a human/session always present require no build, no registration, and are live by default. The promotion gates in `AGENT_PROMOTION.md` apply only to scheduled-task agents (unattended, persistent).

## What does NOT get a scheduled agent

- One-off tasks (use an on-demand subagent or do it directly)
- Anything requiring judgment calls tied to a specific conversation's context (scheduled tasks have zero memory)
- Anything that would silently accumulate cost or side effects without a human checking in (see `BOUNDARIES.md` fixed checkpoints)
