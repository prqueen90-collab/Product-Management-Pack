# product-management-pack

Claude Code skills and subagents for product management, starting with **PRDs and specs**.
Each PRD works for two readers: **stakeholders** read the PRD, and **coding agents** build from its **Build Brief**.

## What's inside

| Type | Name | Use it to… |
| --- | --- | --- |
| Skill | `/prd` | Go from an idea or notes to a reviewed PRD saved in Notion and the repo |
| Skill | `/prd-interview` | Get interviewed about a new feature, with only the questions that matter |
| Skill | `/prd-review` | Score any PRD against the rubric and fix what's weak |
| Skill | `/prd-split` | Turn a PRD into user stories (Notion) and ordered build tasks (`tasks.md`) |
| Skill | `/status-update` | Turn rough notes into a stakeholder status update, with missing numbers and dates called out |
| Agent | `spec-from-notes` | Turn messy notes into a discovery brief |
| Agent | `prd-writer` | Draft or revise the PRD and Build Brief |
| Agent | `prd-reviewer` | Critique a PRD independently, read-only |
| Agent | `story-splitter` | Slice a PRD into stories and build tasks |
| Agent | `status-writer` | Draft a status update from notes without inventing facts |

The skills run the agents for you. You can also call an agent directly, e.g. *"use the prd-reviewer agent on prds/2026-12-foo/prd.md"*.

## Setup
1. **Notion connector:** in claude.ai, go to Settings → Connectors and make sure Notion is connected. The agents use it to read and write the **Product Management** page and its two databases (**PRDs**, **User Stories**). The IDs are in `CLAUDE.md`.
2. **Open this repo in Claude Code.** In the web or mobile app, start a session with this repo selected. On a laptop, clone it and run `claude` in the folder. The skills and agents load automatically from `.claude/`.
3. Type `/prd`.

Using the Claude Code CLI with your own Notion MCP server works too. The agents don't hard-code tool names.

## Typical flow
```
/prd  →  interview or notes  →  draft  →  review + fixes  →  saved (Notion + prds/…/prd.md)
/prd-review <link>   whenever the PRD changes
/prd-split <link>    once approved  →  User Stories in Notion + prds/…/tasks.md
```
Hand-off prompt for a coding agent:
> Read `prds/<slug>/prd.md` (section 12, Build Brief) and `prds/<slug>/tasks.md`. Build task 1 only, with tests for its acceptance criteria. Stop and ask about anything under "Ask before you assume".

## Status updates
```
/status-update <pasted notes | Notion link | path>
```
You get progress against goals, risks, decisions needed and next steps. Then you confirm or change what the draft inferred:
- Anything inferred is labeled `(suggested)`.
- Missing numbers, dates and owners are written as missing, never guessed.
- Nothing is sent or posted. The update stays in chat unless you ask to save it. Local copies go to `updates/*.local.md`, which git ignores.

## Customize
- **Templates:** edit `templates/prd-template.md`, `templates/build-brief-template.md`, `templates/review-rubric.md` and `templates/status-update-template.md`. The agents read them every run.
- **House rules:** edit `CLAUDE.md`, for example tone, required sections, or the Product area options.
- **New agents:** add a markdown file to `.claude/agents/` with `name` and `description` front matter.

## Layout
```
CLAUDE.md                 rules + Notion IDs every agent follows
.claude/skills/<name>/SKILL.md
.claude/agents/<name>.md
templates/                PRD, Build Brief, review rubric, status update
prds/<yyyy-mm>-<slug>/    prd.md + tasks.md per PRD
```
