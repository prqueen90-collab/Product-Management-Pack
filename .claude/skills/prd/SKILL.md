---
name: prd
description: End-to-end PRD workflow. Gathers input (interview or notes), drafts the PRD and Build Brief, runs an independent review, applies the fixes Rosa picks, saves the PRD to the Notion PRDs database and the repo, then offers to split it into stories. Use whenever Rosa wants a new PRD or spec.
argument-hint: "[feature idea | Notion link | path to notes]"
---

# /prd: write a PRD from idea to saved draft

Read `CLAUDE.md` first: it has the Notion IDs, the saving rules and the writing rules.

## Step 1: Choose a starting point
If `$ARGUMENTS` already makes it obvious (for example a Notion link or a pasted block of notes), skip the question. Otherwise ask with AskUserQuestion:
- **Interview me:** run the `prd-interview` skill's process here in the main conversation.
- **From my notes:** Rosa pastes text or gives Notion links or file paths.
- **From my Notion Inbox:** query the Second Brain Inbox (`collection://1e17b066-ab33-477e-9867-1a697da4a0d2`, rows where Filed is unticked) and let her pick a row. Remember its URL so you can mark it filed in Step 6.

## Step 2: Discovery brief
- Interview: follow `.claude/skills/prd-interview/SKILL.md`.
- Notes or Inbox: start the **`spec-from-notes`** subagent with the sources. Show Rosa the brief's Gaps and ask the important ones (max 2 rounds). Her answers update the brief.
- If the material covers several features, ask which one to do first.

## Step 3: Draft
Start the **`prd-writer`** subagent with the final brief (and any of Rosa's answers). It writes `prds/<yyyy-mm>-<slug>/prd.md` and returns a summary. Show Rosa:
- the file path,
- the requirements list (IDs and one line each),
- the `(suggested)` items, which she should confirm or change,
- the open questions.

## Step 4: Review
Start the **`prd-reviewer`** subagent on the file. Show the score, the verdict, the Top 5 fixes and the Questions for the PM. Then ask with AskUserQuestion (multiSelect) which fixes to apply. Include "None for now".

If she picks any, send them, together with her answers to the reviewer's questions and any changes to `(suggested)` items, to **`prd-writer`** in revise mode. Run the reviewer once more only if a check was Missing; don't loop more than twice.

## Step 5: Save to Notion and link both copies
1. Read the final `prd.md`. Create a page in the PRDs data source `collection://4324f46e-7e73-81c0-9add-000b143bfa82`:
   - `Name`: the PRD title
   - `Status`: "In review" if the review verdict was "Ready for review", otherwise "Draft"
   - `Version`: from the front matter
   - `Product area`: ask, or use an existing option. Add a new option if none fits.
   - `date:Last reviewed:start`: today
   - `Review result`: from the reviewer's `REVIEW_RESULT` line
   - `Repo path`: the file path
   - Content: the markdown without the front matter and without the top `# Title` line.
2. Put the new page URL into the `notion_url` field of the front matter in `prd.md`.
3. If the PRD was already in Notion (a revision), update that page instead of creating a new one.

## Step 6: Wrap up
- If the PRD came from a Second Brain Inbox row, tick that row's `Filed` and set `Filed to` to the PRD page URL.
- Reply in a few lines: the Notion link, the repo path, the status, the review score, and the remaining open questions.
- Offer: "Run `/prd-split` to turn this into stories and build tasks?" (best once it's Approved).
- Remind Rosa that repo changes stay local until they're committed and pushed. Offer to commit them.
