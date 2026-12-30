# Claude Harness Template

A governance framework for running Claude (or any AI coding agent) as an operator, not just an autocomplete — built by a solo founder running multiple real projects through Claude Code and scheduled agents.

This is not a product. It's the operating rules that sit above the code: who decides what, what an agent is never allowed to do without asking, how a mistake gets rolled back, and how a new agent earns the right to run unattended.

## Why this exists

The moment you let an AI agent write code, send messages, or run on a schedule without you watching every action, you've delegated real authority — not just typing. Most people find that out the hard way, after an agent pushes to the wrong branch or sends an email that shouldn't have gone out. This is the ruleset that was written *before* that happened, not after.

## What's in here

| File | What it answers |
|---|---|
| [`GOVERNANCE.md`](GOVERNANCE.md) | Who decides what — roles, decision authority, escalation, conflict resolution |
| [`BOUNDARIES.md`](BOUNDARIES.md) | Hard rules an agent never crosses regardless of confidence — money, external comms, scope, the kill switch |
| [`AGENT_SYSTEM.md`](AGENT_SYSTEM.md) | What kinds of agents exist in this setup, what triggers each, what makes each one stop |
| [`AGENT_PROMOTION.md`](AGENT_PROMOTION.md) | The gate checklist an unattended agent has to pass before it's trusted to run on its own |
| [`ROLLBACK_STRATEGY.md`](ROLLBACK_STRATEGY.md) | How every change stays reversible, and what to do about the few that aren't |
| [`HUMAN_APPROVAL.md`](HUMAN_APPROVAL.md) ([español](HUMAN_APPROVAL.es.md)) | When the agent stops, who writes the data, the approval inbox, the audit log, and how corrections become rules and tests. Includes hiring-specific rules |
| [`PROJECT_TEMPLATE.md`](PROJECT_TEMPLATE.md) | Copy-paste template for a new project's own local governance file |
| [`examples/acme-crm/`](examples/acme-crm) | A fictional project showing the framework actually filled in — not just the blank template |

## The core idea

Three rules do most of the work:

1. **Certainty gate.** Below ~90% confidence on anything non-trivial or irreversible, the agent asks instead of guessing. A wrong assumption costs more than a question.
2. **Fixed checkpoints.** Some moments always require an explicit human "go," no matter how confident the agent is — end of a project phase, before a production deploy, before spending money, before anything leaves the local machine.
3. **Reversibility by default.** Every material change is a commit; every commit is revertible. The few things that genuinely aren't reversible (a sent email, a purchased domain) are exactly the things gated behind rule #2.

A fourth rule covers decisions about people: **a person chooses, the system writes**, and every correction becomes a rule and a test case. See `HUMAN_APPROVAL.md`.

Everything else in this repo is these rules applied to specific situations: which role owns which decision, what an unattended scheduled agent has to prove before it runs alone, how a change gets rolled back when it goes wrong.

## How to use this

1. Copy this repo (or just the files you need) into your own `governance/` directory, loaded by your agent's memory/instructions file (e.g. `CLAUDE.md` for Claude Code).
2. Replace "Founder" with however you refer to the human in charge — could be you, could be a small team's lead.
3. Strip or adapt the agent inventory in `AGENT_SYSTEM.md` — it's meant to be rewritten per setup, not reused verbatim.
4. Start every new project by copying `PROJECT_TEMPLATE.md` into that project and filling it in.
5. The moment you're tempted to skip the kill switch or the promotion gates "just this once" — that's the moment they exist for.

## What this is not

- Not a framework you install — there's no code here, just markdown rules an agent is instructed to follow.
- Not enforcement-proof — most of what's written here is policy, not a technical block. A few things (the `HALT` kill switch, permission prompts on destructive git commands) are mechanically enforced via hooks; the rest depends on the agent actually reading and following it. That gap is called out explicitly, not hidden.
- Not a multi-tenant / enterprise governance model — this is built for a solo operator directing AI agents across several of their own projects. Scale it up carefully if you're adding real human collaborators.

---

Built and battle-tested running a real HRIS/recruiting product in production, plus several scheduled agents in daily use. This is the sanitized, reusable version of that private ruleset.
