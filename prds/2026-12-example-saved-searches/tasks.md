# Build tasks: [Example] Saved searches
Source PRD: https://app.notion.com/p/4324f46e7e7381c1a0d6dd9a725debcb · prds/2026-12-example-saved-searches/prd.md · as of 2026-12-10

## How to use
Give a coding agent this file plus the Build Brief section of prd.md. Work through the tasks in order. Each task ends with its tests passing.

## Tasks
### 1. Save a search and see it in my list  (M · Must · R1, R2)
As a frequent searcher, I want to save my current search and see it in a list, so that I can find it again.
**Acceptance criteria**
- Given a signed-in user with query "laptop" and brand=Acme, when they save it as "Acme laptops", then it is stored for that user.
- Given a user with 3 saved searches, when they open Saved searches, then all 3 show, newest first.
- Given a user with none, when they open Saved searches, then the empty state shows.
**Depends on:** none
**Done when:** the criteria pass as automated tests

### 2. Rerun a saved search  (S · Must · R3)
As a frequent searcher, I want to rerun a saved search in one click, so that I can check for changes quickly.
**Acceptance criteria**
- Given a saved search "Acme laptops", when the user selects it, then results load with query "laptop" and brand=Acme applied.
**Depends on:** 1
**Done when:** the criteria pass as automated tests

### 3. Delete saved searches and enforce the limit  (S · Should · R4, R5)
As a frequent searcher, I want to remove searches I no longer need, so that my list stays useful.
**Acceptance criteria**
- Given a saved search, when the user deletes it and confirms, then it no longer appears.
- Given 50 saved searches, when the user tries to save another, then saving is blocked with the limit message.
**Depends on:** 1
**Done when:** the criteria pass as automated tests

## Blocked on (needs a PM decision)
- Storage location for saved searches (Ask before you assume).
- Final limit value (Q2).

## Coverage check
| Requirement | Stories |
| --- | --- |
| R1 | 1 |
| R2 | 1 |
| R3 | 2 |
| R4 | 3 |
| R5 | 3 |
