# PRD review rubric

Score each check **Pass**, **Weak** or **Missing**, and quote the line or section that justifies the score.

| # | Check | Pass looks like |
| --- | --- | --- |
| 1 | **Clear problem** | States the user or business problem without naming the solution, and cites evidence or says that evidence is missing. |
| 2 | **Defined users** | Named segments with jobs to be done, not "users" in general. |
| 3 | **Measurable success** | At least one primary metric with a baseline (or "unknown, to measure"), a target and a measurement method, plus a guardrail metric. |
| 4 | **Scoped** | Non-goals are listed, and the Build Brief's out-of-scope list matches them. |
| 5 | **Requirements are atomic and prioritized** | One behavior per requirement, every one with an ID and a MoSCoW priority, and no "and/or" bundles. |
| 6 | **Testable acceptance criteria** | Every Must requirement has Given/When/Then criteria with concrete values. No unmeasurable adjectives such as fast, easy, intuitive or seamless. |
| 7 | **Edge cases and errors** | Empty, error, permission and limit cases are covered and linked to requirements. |
| 8 | **Dependencies and risks** | External teams, systems, data and legal or compliance needs are named, with owners or mitigations. |
| 9 | **Build Brief is self-contained** | A coding agent with no other context could start work: context, scope, data and interfaces, UI states, constraints, definition of done and an "ask before you assume" list. |
| 10 | **Honest about unknowns** | Assumptions are labeled `(suggested)`, open questions have someone who can answer them, and nothing is invented and presented as fact. |

## Output format

```
## Review: <PRD name>, as of YYYY-MM-DD
**Score:** X pass / Y weak / Z missing
**Verdict:** Ready for review | Needs another pass | Not ready

| # | Check | Score | Evidence / gap |
| --- | --- | --- | --- |

### Top 5 fixes (most important first)
1. [Check #] What to change, and a suggested rewrite where it helps.

### Questions for the PM
- Questions only Rosa or a stakeholder can answer.

### Ambiguity hit list
- Quoted phrases a coding agent could read two ways, with a sharper version of each.
```

Verdict rule: **Not ready** if check 1, 5 or 6 is Missing. **Ready for review** if there are no Missing scores and at most 2 Weak. Otherwise **Needs another pass**.
