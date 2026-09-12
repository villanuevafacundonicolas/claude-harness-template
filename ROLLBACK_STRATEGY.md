# Rollback Strategy

## Principle

Every material change is a commit. Every commit is revertible. If something can't be reverted with git, it needs a written manual-recovery note before it's done (e.g. a production deploy, a sent email, a purchased domain).

## Commit granularity

- One logical change per commit (not "end of day dump").
- Commit message states what changed and why in one line — enough for an agent with zero memory of this conversation to understand it from `git log` alone.
- Decisions with real consequence (schema change, scope change, architecture choice) get a matching entry in that project's `DECISION_LOG.md`, cross-referenced by commit hash.

## What's revertible how

| Change type | Rollback mechanism |
|---|---|
| Code/docs in a git repo | `git revert <hash>` — always preferred over `reset` (preserves history) |
| Governance rule change (this repo) | Same — this is itself a git repo, revert like any other |
| Database schema | Migration must ship with a paired down-migration before it's considered done |
| Hosted deploy (Vercel, Netlify, etc.) | Redeploy previous build via the platform's dashboard/API — note the previous deployment ID in the commit message before deploying |
| Sent email / public comment | Not revertible — this is exactly why `BOUNDARIES.md` requires explicit approval before sending |
| Purchased domain/paid resource | Not revertible without cost — this is exactly why `BOUNDARIES.md` requires explicit approval before spending |

## Session handoff

At the end of any session that made material changes, write a short handoff (what changed, what's ready, what's next) — either as the last commit message or appended to that project's own status doc. A new session (with no memory) must be able to pick up from `git log` + the handoff note alone.
