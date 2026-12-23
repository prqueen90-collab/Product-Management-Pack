---
name: prd-review
description: Reviews an existing PRD (Notion URL or repo path) against the PRD rubric, shows the score and top fixes, applies the fixes Rosa picks, and updates the review fields in Notion. Use for "review my PRD", "is this spec ready?", or before stakeholder review.
argument-hint: "<Notion URL | prds/.../prd.md>"
---

# /prd-review

Read `CLAUDE.md` first.

1. **Find the PRD.** Use `$ARGUMENTS`. If it's empty, list the 10 most recent rows in the PRDs data source (`collection://4324f46e-7e73-81c0-9add-000b143bfa82`) and ask Rosa which one. PRDs written outside this toolkit (a Google Doc, a pasted draft) work too: review the text as given.
2. **Review.** Start the **`prd-reviewer`** subagent on it. Show the score, verdict, rubric table, Top 5 fixes, Questions for the PM and Ambiguity hit list.
3. **Pick fixes.** Number the fixes and ask which to apply: all, some (she replies with the numbers) or none, just record the review. Five fixes don't fit in one AskUserQuestion.
4. **Apply.**
   - If the PRD has a repo copy, send the chosen fixes and Rosa's answers to **`prd-writer`** in revise mode, then update the Notion page body to match the new file.
   - If it exists only in Notion, make the smallest targeted edits to the Notion page, keeping her other wording as it is, and offer to create the repo copy.
   - If it's an outside document, return the revised text and offer to save it as a new PRD with `/prd`.
5. **Record.** On the Notion row, set `Last reviewed` to today and `Review result` to the score from `REVIEW_RESULT` plus the version that was reviewed. If the PRD was revised, set `Version` to match the front matter. `prd-writer` has already bumped it, so don't bump it again. For a PRD that exists only in Notion, bump `Version` here. Change `Status` only if Rosa asks.
6. Reply with a short summary of what changed, and link the page.
