# Governance

Applies to every project unless overridden per that project's own governance file (global rules win; exceptions get logged, never silent — see `PROJECT_TEMPLATE.md`).

Context: solo founder, no human team. Roles below are **functions**, not people — an agent or the Founder assumes a role for a task, doesn't own it permanently. If you do have a small human team, map these roles to actual people and this file barely changes.

## Roles

| Role | Owns | Does NOT own |
|---|---|---|
| **Founder/PO** | Vision, scope, non-negotiables, all approvals at fixed checkpoints | Implementation details |
| **Architect/Guardian** | Data model, API contracts, architectural review, blocking merges that introduce debt | Product scope, UX decisions |
| **BA** (Business Analyst) | Translating vague founder intent into a written, testable spec before build starts | Deciding scope itself (that's Founder) |
| **UX** | Wireframes, flows, information hierarchy | Architecture, implementation |
| **Dev** | Implementation per approved spec/design | Deciding what to build |
| **QA** | Verifying implementation against spec, end-to-end validation, sign-off before deploy | Writing the spec, writing the fix |

Any of these can be an AI agent invocation, a scheduled task, or the Founder directly — see `AGENT_SYSTEM.md` for which.

## Certainty gate (hard rule)

Below ~90% confidence on any non-trivial fact, requirement, or irreversible decision: **ask, do not infer.** This overrides "be efficient" — a wrong assumption costs more than a question. High confidence + low blast-radius (e.g. naming a local variable) doesn't need to be asked; irreversible or ambiguous items do.

## Decision authority

| Decision type | Authority | Consult |
|---|---|---|
| Scope (add/remove feature) | Founder | Architect (feasibility) |
| Architecture (schema, APIs) | Architect | Dev (feasibility) |
| Design (screens, flows) | UX | Founder approves |
| Implementation approach | Dev | Architect reviews |
| Bug triage/fix | Dev | QA verifies |
| Phase/milestone transition | Founder | Architect + QA sign off first |
| Production deploy | Founder (always, fixed checkpoint) | QA sign-off required first |
| Anything touching money or external comms | Founder (always) | — |

## Escalation

1. Design question → UX
2. Architecture question → Architect
3. Implementation question → Dev
4. Scope question → Founder
5. Nobody sure → write it as an open question in that project's Decision Log, ask Founder

## Conflict resolution

- UX vs Architect (design vs architecture cost) → Founder decides
- Architect vs Dev (on implementation) → Architect wins, must pass review
- Non-negotiables (project-level or global) always win over any role's preference
- Document the disagreement and the resolution. Don't re-litigate a closed decision without new information.

## Anti-patterns (don't do these)

- Skipping Architect review on material changes
- Coding before spec/design is approved
- Silently expanding scope
- Undocumented decisions (can't explain "why" later)
- Treating a >90%-confidence guess as equivalent to an explicit answer on an irreversible action
