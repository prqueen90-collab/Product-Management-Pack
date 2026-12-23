## 12. Build Brief

> For a coding agent. This section stands on its own: you can paste it into Claude Code as a prompt with no other context.

### Context
One paragraph: what the product is, who uses this feature, and the problem it solves. Name the codebase or repo if known; otherwise write "codebase: TBD".

### Scope
**In scope:** R1, R2, … (one line each)
**Out of scope:** list what NOT to build, even if it seems related.

### Acceptance criteria
Write each requirement as Given/When/Then, with concrete values. If several criteria share a setup, define it once here, with every setting it depends on.

**R1: <short name>**
- Given <starting state>, when <action>, then <observable result>.
- Given …

**R2: <short name>**
- …

### Data and interfaces
- Entities and fields (name, type, required or optional, validation rules).
- APIs or events: endpoint or event name, inputs, outputs and error codes. Mark unknowns as `TBD`.
- Permissions: who can see and do what.

### UI states
| Screen / component | Empty | Loading | Success | Error |
| --- | --- | --- | --- | --- |

### Constraints
- Tech stack and patterns to follow (or "follow the existing conventions in the repo").
- Performance, e.g. "results render in < 1 s at p95 for 1,000 items".
- Accessibility, e.g. WCAG 2.1 AA, keyboard navigation and screen-reader labels.
- Security and privacy: data handling, logging limits and PII.
- Analytics events to emit: event name, properties and the metric each one feeds.

### Definition of done
- [ ] Every Must requirement passes its acceptance criteria.
- [ ] Automated tests cover each acceptance criterion.
- [ ] Empty, loading and error states are built.
- [ ] Analytics events fire with the right properties.
- [ ] No new accessibility violations.
- [ ] README or docs updated where behavior changed.

### Ask before you assume
Build items marked `(suggested)` as written, unless they're on this list. Stop and ask the PM before deciding any of these. Where a safe fallback exists, it's given: build the fallback and flag it.
- …

### Suggested build order
1. … (smallest end-to-end slice first)
2. …
