# Acme CRM — Governance

Inherits: `../../` (global governance, always wins — see precedence rule)

*Fictional example project, shown here to make the template above concrete instead of abstract.*

## What this project is

A lightweight CRM built for a two-person sales team, tracking leads through a 4-stage pipeline (New → Contacted → Demo → Closed). Currently in active build, pre-launch — no real customer data in it yet.

## Project-specific non-negotiables

- Lead data is never sent to any third-party service beyond the email provider already in use — no analytics or marketing pixels added without a fresh non-negotiable review.
- Pipeline stage names must stay exactly as sales defined them (New/Contacted/Demo/Closed) — a Dev "improvement" to the naming requires Founder sign-off, not a unilateral rename.

## Security tier

**Moderate.** Handles personal contact data (names, emails, phone numbers) for leads, but no payment data and no auth beyond a single shared team login for now. Escalates to Critical the moment per-user auth or payment handling is added.

## Project-specific roles

None — global roles apply as-is.

## Repo / rollback

- Repo: `github.com/example-org/acme-crm` (fictional)
- Branch strategy: `main` + feature branches, squash-merged

## Exceptions to global rules

None.

## Decision Log

See [`DECISION_LOG.md`](DECISION_LOG.md) in this folder.
