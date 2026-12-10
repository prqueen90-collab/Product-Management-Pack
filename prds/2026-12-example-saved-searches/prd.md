---
title: "[Example] Saved searches"
status: Draft
version: v0.1
notion_url: https://app.notion.com/p/4324f46e7e7381c1a0d6dd9a725debcb
updated: 2026-12-10
---

# [Example] Saved searches

> **Status:** Draft, as of 2026-12-10 · **Owner:** Rosa · **Version:** v0.1
> This is a sample PRD that shows the format the agents produce. Every specific in it is `(suggested)`.

## 1. Summary
Let signed-in users save a search (query and filters) and rerun it in one click from a "Saved searches" list. This cuts repeat work for people who run the same searches every week.

## 2. Problem and evidence
- **Problem:** users who check the same results regularly have to retype the query and reapply filters every time.
- **Evidence:** none collected yet. See Q1.
- **Cost of doing nothing:** slower repeat workflows, and users keep their own lists of queries outside the product.

## 3. Users and jobs to be done
| User / segment | Job to be done | Current workaround |
| --- | --- | --- |
| Frequent searcher (suggested) | When I check the same results every week, I want to rerun my search instantly, so I can spot changes fast. | Bookmarks a URL, or retypes the query |

## 4. Goals and non-goals
**Goals**
- G1: Repeat searches take one click.

**Non-goals**
- Alerts or emails when new results appear.
- Sharing saved searches with other users.

## 5. Success metrics
| Metric | Baseline | Target | How measured | When |
| --- | --- | --- | --- | --- |
| Primary: % of weekly active searchers with 1 or more saved search | 0% | 20% (suggested) | `saved_search_created` event | 8 weeks after launch |
| Guardrail: search page p95 load time | unknown, to measure | no regression > 100 ms | RUM | ongoing |

## 6. Requirements
| ID | Requirement | Priority | Notes |
| --- | --- | --- | --- |
| R1 | The system shall let a signed-in user save the current query and filters with a name. | Must | |
| R2 | The system shall list the user's saved searches, newest first. | Must | |
| R3 | The system shall rerun a saved search when it's selected, restoring its query and filters. | Must | |
| R4 | The system shall let a user delete a saved search. | Should | |
| R5 | The system shall limit each user to 50 saved searches (suggested). | Should | See Q2 |

## 7. User flows
1. The user runs a search and applies filters.
2. The user clicks "Save search", enters a name and confirms.
3. Later, the user opens "Saved searches" and picks one. The results load with its query and filters.

## 8. Edge cases and error handling
| Case | Expected behavior | Req |
| --- | --- | --- |
| No saved searches yet | Empty state with a hint to save one | R2 |
| Name left blank | Default name = the query text, cut to 60 characters (suggested) | R1 |
| At the 50-search limit | Saving is blocked, with a message to delete one first | R5 |
| A filter value no longer exists | Rerun without that filter, and show a notice | R3 |

## 9. Dependencies and risks
| Item | Type | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| Search filters can be serialized | Dependency | High | Confirm with the search team | TBD |

## 10. Open questions
- [ ] Q1: What evidence shows users repeat searches? (analytics, by TBD)
- [ ] Q2: Is 50 the right limit? (engineering)

## 11. Rollout
Behind a feature flag, then 10% of users, then everyone. Rollback: turn the flag off; saved data stays in place.

## 12. Build Brief

> For a coding agent. This section stands on its own.

### Context
A web app with search and filters. Signed-in users need to save searches and rerun them. Codebase: TBD.

### Scope
**In scope:** R1 to R5.
**Out of scope:** alerts or notifications, sharing, saving searches for signed-out users.

### Acceptance criteria
**R1: Save search**
- Given a signed-in user on a results page with query "laptop" and filter brand=Acme, when they click "Save search", enter "Acme laptops" and confirm, then a saved search named "Acme laptops" with that query and filter is stored for that user.

**R2: List saved searches**
- Given a user with 3 saved searches, when they open "Saved searches", then all 3 are shown, newest first.
- Given a user with none, when they open "Saved searches", then the empty state is shown.

**R3: Rerun**
- Given a saved search "Acme laptops", when the user selects it, then the results page loads with query "laptop" and brand=Acme applied.

**R4: Delete**
- Given a saved search, when the user deletes it and confirms, then it no longer appears in the list.

**R5: Limit**
- Given a user with 50 saved searches, when they try to save another, then saving is blocked and the message "Limit of 50 reached. Delete one to save a new search." is shown.

### Data and interfaces
- `SavedSearch`: id, user_id (required), name (required, 1 to 60 characters), query (string), filters (JSON), created_at.
- API: TBD. Follow the existing conventions.
- Permissions: users can only see and change their own saved searches.

### UI states
| Screen / component | Empty | Loading | Success | Error |
| --- | --- | --- | --- | --- |
| Saved searches list | Hint to save a search | Skeleton rows | List | "Couldn't load saved searches. Retry" |

### Constraints
- Follow the existing stack and patterns.
- Accessibility: WCAG 2.1 AA, and the Save dialog can be used with the keyboard alone.
- Analytics: `saved_search_created`, `saved_search_run`, `saved_search_deleted`.

### Definition of done
- [ ] R1 to R3 pass their acceptance criteria.
- [ ] Tests cover each criterion.
- [ ] Empty, loading and error states are built.
- [ ] The analytics events fire.

### Ask before you assume
- Where saved searches are stored (new table or existing user preferences).
- The final limit (Q2).

### Suggested build order
1. Data model, plus saving one search and listing it (R1, R2).
2. Rerun (R3).
3. Delete and the limit (R4, R5).

## 13. Changelog
| Date | Version | Change | By |
| --- | --- | --- | --- |
| 2026-12-10 | v0.1 | Example draft | Claude |
