# Acme CRM — Decision Log

*Fictional example log, showing the format the framework expects: dated, one decision per entry, states the "why," cross-referenced to a commit where relevant.*

## D-001 (2026-01-08) — Pipeline stored as an enum, not a free-text field

**Decision:** Lead stage is a fixed 4-value enum (`new`/`contacted`/`demo`/`closed`), not a free-text or configurable-per-team field.
**Why:** Sales explicitly said they never want a rep inventing a 5th stage ad hoc — the whole point of the tool is a pipeline every rep reports against the same way. Configurability was considered and rejected for v1.
**Commit:** `a1b2c3d`

## D-002 (2026-01-15) — Agent Promotion Gate 2 approved: daily stale-lead digest

**Decision:** Founder approved building a scheduled agent that posts a daily digest of leads untouched for 5+ days to the team's private Slack channel. Tier 🟢 (read-only, posts to a channel the Founder already controls).
**Why:** Manual pipeline review was already happening ad hoc and inconsistently; automating the read-only surfacing step removes the toil without removing the human judgment call of what to do about a stale lead.
**Next:** Gate 3 (build) → Gate 4 (dry-run, register disabled first).

## D-003 (2026-01-22) — Gate 4 dry-run caught a scope bug, fixed before enable

**Decision:** Dry-run of the stale-lead digest agent showed it was reading leads across all pipelines in the workspace, not just Acme CRM's — a scope-boundary bug from a copy-pasted query. Fixed to filter by project ID explicitly before requesting Gate 5.
**Why:** This is exactly what Gate 4 (dry-run, inspect real output before going live) is for — the bug would have leaked unrelated pipeline data into a channel that shouldn't see it.
**Commit:** `e4f5a6b`

## D-004 (2026-01-23) — Gate 5 approved: stale-lead digest enabled

**Decision:** Founder approved enabling the recurring daily schedule after the Gate 4 fix.
**Why:** Distinct approval from D-002 on purpose — "approved to build and test" isn't the same authorization as "approved to run autonomously forever." See `AGENT_PROMOTION.md` Gate 5.
