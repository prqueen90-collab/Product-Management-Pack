---
name: prd-split
description: Splits a PRD into user stories (saved to the Notion User Stories database, linked to the PRD) and an ordered tasks.md that a coding agent can build from. Use when a PRD is approved or close to it, or when Rosa asks for stories, tickets or a build plan.
argument-hint: "<Notion URL | prds/.../prd.md>"
---

# /prd-split

Read `CLAUDE.md` first.

1. **Find the PRD** from `$ARGUMENTS`, or ask (list recent PRDs from `collection://4324f46e-7e73-81c0-9add-000b143bfa82`). Note its Notion page URL and repo path. If `notion_url` is empty, the PRD isn't in Notion yet: skip step 3, and in step 5 offer to save the PRD first (Step 5 of `/prd`), because stories must link to its page. If there's no repo copy yet, create one from the Notion page first, following the saving rules in CLAUDE.md.
2. **Check readiness.** If Status is Draft, or the last review verdict was "Not ready", warn Rosa and ask whether to go ahead anyway.
3. **Check for an earlier split.** Query the User Stories data source (`collection://4324f46e-7e73-8167-9a3d-000b20686446`) for rows already linked to this PRD. If there are some, ask: add only new stories, or stop? Never delete or duplicate existing stories.
4. **Split.** Start the **`story-splitter`** subagent. It writes `tasks.md` next to `prd.md` and returns the stories as JSON.
5. **Confirm.** Show Rosa a compact table (order, story, priority, size, requirements) and the "Blocked on" list. Ask whether to save the stories to Notion.
6. **Save.** Create one row per story in the User Stories data source:
   - `Story`, `PRD` (array with the PRD page URL), `Requirement ID`, `Priority`, `Size`, `Build order`, `Acceptance criteria`, and `Status` "To do".
   - Then, if `tasks.md` says the PRD isn't in Notion yet, replace that with the page URL.
7. **Wrap up.** Link the User Stories database and `tasks.md`. Suggest setting the PRD's Status to "In build" when work starts, but change it only if Rosa says so. Offer to commit the repo changes.

### Handing off to a coding agent
Tell Rosa the hand-off prompt:
> "Read `prds/<yyyy-mm>-<slug>/prd.md` (section 12, Build Brief) and `prds/<yyyy-mm>-<slug>/tasks.md`. Build task 1 only, with tests for its acceptance criteria. Stop and ask about anything listed under 'Ask before you assume'."
