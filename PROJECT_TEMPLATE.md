# Project Governance Template

Copy this into a new project as `PROJECT_GOVERNANCE.md` and fill in. This inherits everything in the global governance files — don't repeat it here, only add what's project-specific.

```markdown
# [Project Name] — Governance

Inherits: [path to your global governance files] (global, always wins — see precedence rule in your agent's memory/instructions file)

## What this project is
[One paragraph: what it does, who it's for, current phase]

## Project-specific non-negotiables
[Things that can't change without Founder approval, specific to this project — e.g. "scoring algorithm must match original exactly"]

## Security tier
[Critical / Moderate / Minimal. If unsure, default to Critical. Determines how strict the pre-launch security review is; doesn't exempt the project from it.]

## Project-specific roles (if different from global defaults)
[Usually none — global GOVERNANCE.md roles apply as-is]

## Repo / rollback
- Repo: [URL]
- Branch strategy: [e.g. main + feature branches, or trunk-based]

## Exceptions to global rules (if any)
[Must be logged here with rationale and date — never silent. If none, write "None."]

## Decision Log
[Project-specific decisions — same format as the global decision log, see examples/acme-crm/DECISION_LOG.md]
```
