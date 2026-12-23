---
name: status-update
description: Turns rough notes into a stakeholder status update covering progress against goals, risks, decisions needed and next steps. Asks about missing numbers and dates instead of inventing them. Use for "write my status update", "weekly update for leadership", or "turn these notes into an update". Drafts only; it never sends or posts.
argument-hint: "[pasted notes | Notion link | path to notes]"
---

# /status-update: rough notes to a stakeholder update

Read `CLAUDE.md` first and follow its writing and safety rules. In this skill, "the PM" is the person running the command.

## Step 1: Get the notes
Use `$ARGUMENTS` or notes already in the conversation. If there are none, ask the PM to paste them or give Notion links or file paths. A previous update or a PRD is useful for goals and targets, but don't go looking for one unless the PM points to it.

If the notes don't make these clear, ask once, in one message:
- **Audience:** leadership, the delivery team, or a mixed group. Default: mixed.
- **Period covered:** default: "not stated".
- **Goals:** what the work is measured against. If the PM doesn't have them to hand, carry on without them.

If the notes cover several projects, ask whether to write one update or one per project.

## Step 2: Draft
Start the **`status-writer`** subagent with the notes or their links and paths, the audience, the period, today's date and any answers. It returns the draft, a "To confirm" list and anything flagged in the source.

## Step 3: Check the draft against the notes
Before showing it, compare every number, date, name and decision in the draft with the notes and the PM's answers. Anything that isn't there must be removed, or replaced with the template's wording for missing information. A label doesn't make an invented number or date acceptable.

## Step 4: Confirm
Show the draft, then the "To confirm" list and any flagged items. Ask for:
- the missing numbers, dates and owners that matter most (at most 5; "leave it as not in notes" is always a fine answer),
- a yes or a change for each `(suggested)` item.

Apply the answers. Remove `(suggested)` only from items the PM confirmed. Change nothing else. If some items are still unconfirmed, keep their labels and say how many are left.

## Step 5: Hand over
Give the final update in chat, ready to copy. Then offer to save it, and save only if the PM says yes:
- **Local file:** `updates/<yyyy-mm-dd>-<slug>.local.md`. Git ignores `*.local.*` files, so work details stay out of the repo. Don't rename it to get around that, and don't commit it.
- **Notion:** only on a page the PM names. Don't put updates in the PRDs or User Stories databases.

Never send, post or share the update, and never change sharing settings, unless the PM asks for that specific thing.
