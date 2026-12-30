# Human Approval & Audit

The rules for the moment an agent's work touches a real decision: when it stops, who writes the data, how a person approves, and how every correction makes the next run better. Spanish version: [`HUMAN_APPROVAL.es.md`](HUMAN_APPROVAL.es.md).

## When the agent stops and asks

| Situation | What the agent does | Why |
|---|---|---|
| It isn't sure (below the certainty gate) | Stops and asks one short question | A wrong guess costs more than a question |
| Two rules contradict each other | Stops, shows both rules side by side, does nothing | Picking one silently is a decision nobody approved |
| No rule covers the case | Doesn't decide. Flags it as a gap, with the case attached | A gap made visible becomes a rule; a gap filled by a guess becomes a habit |
| The action can't be undone | Waits for an explicit "go", every time | See the fixed checkpoints in `BOUNDARIES.md` |
| The same case failed twice | Stops retrying and reports | Retries hide problems; reports surface them |

## Who writes the data

| Rule | In practice |
|---|---|
| A person chooses, the system writes | The human picks an option (approve, reject, one of a list). The system writes it in the right format |
| Nobody types data by hand | Typed data breaks naming conventions and reports downstream |
| The agent never writes outside its fields | Each agent has a written list of what it may change |

## The approval inbox

Every action that needs a person lands in one inbox, as a proposal. Same shape for an email, an exception or a payment.

| Field | Example |
|---|---|
| Who it affects | Candidate: Lucía Paredes (fictional) |
| Which process | Data Analyst search |
| What kind of case | Took the assessment without being on the list |
| Proposed action | Add her to the search, stage Assessment |
| Options | Approve · Reject · Pick another stage |
| Evidence | Link to the record the proposal is based on |

A proposal without these fields is not sent to a person. It goes back to the agent.

## The audit log

| Recorded every time | Why |
|---|---|
| Who acted (person or agent, by name) | No anonymous changes |
| What changed, before and after | So it can be undone |
| Why: the rule or approval behind it | So it can be explained later |
| When | Order of events matters in a dispute |

The log is append-only. Agents can write to it, never edit or delete it.

## Corrections become rules and tests

| Step | What happens |
|---|---|
| 1. A person corrects the agent | The inbox records the correction, not just the final answer |
| 2. The correction becomes a rule | Written in the decision log with date and reason |
| 3. The case becomes a test | Added to the evaluation set, with the right answer written before the run |
| 4. Every change runs the tests | A change that breaks an old case doesn't ship |

## Hiring-specific rules

| Rule | Why |
|---|---|
| A rejection never goes out without a person's sign-off | Rejecting someone is a decision about a person, not a task |
| Candidate data is shown by who's looking | A client sees the shortlist summary; a reviewer sees the CV; only the recruiter sees notes and pay expectations |
| A score or test never rejects on its own | It shapes the interview, it doesn't replace it |
| No filter by age, gender or any protected trait | Not in searches, not in charts, not in rules |
| Examples and test sets use fictional people | Real candidates never appear in a demo or an eval |

## Policy vs enforcement

Like the rest of this repo, most of these rules are policy: they rely on the agent following them. The inbox and the append-only log are the two that should be enforced by the system itself, because they are what a person checks later.
