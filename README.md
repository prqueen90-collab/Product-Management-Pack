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
| Agent | `spec-from-notes` | Turn messy notes into a discovery brief |
| Agent | `prd-writer` | Draft or revise the PRD and Build Brief |
| Agent | `prd-reviewer` | Critique a PRD independently, read-only |
| Agent | `story-splitter` | Slice a PRD into stories and build tasks |

The skills run the agents for you. You can also call an agent directly, e.g. *"use the prd-reviewer agent on prds/2026-12-foo/prd.md"*.

## Setup
1. **Notion connector:** in claude.ai, go to Settings → Connectors and make sure Notion is connected. The agents use it to read and write the **Product Management** page and its two databases (**PRDs**, **User Stories**). The IDs are in `CLAUDE.md`.
2. **Open this repo in Claude Code.** In the web or mobile app, start a session with this repo selected. On a laptop, clone it and run `claude` in the folder. The skills and agents load automatically from `.claude/` when the session starts in this repo. If you add the repo to a session that's already running, the skills load but the agents may not. The skills then run the same agent instructions through a general-purpose agent.
3. Type `/prd`.

Using the Claude Code CLI with your own Notion MCP server works too. The agents don't hard-code tool names.

## Typical flow
```
/prd  →  interview or notes  →  draft  →  review + fixes  →  saved (Notion + prds/…/prd.md)
/prd-review <link>   whenever the PRD changes
/prd-split <link>    once approved  →  User Stories in Notion + prds/…/tasks.md
```
Hand-off prompt for a coding agent:
> Read `prds/<yyyy-mm>-<slug>/prd.md` (section 12, Build Brief) and `prds/<yyyy-mm>-<slug>/tasks.md`. Build task 1 only, with tests for its acceptance criteria. Stop and ask about anything under "Ask before you assume".

## Customize
- **Templates:** edit `templates/prd-template.md`, `templates/build-brief-template.md` and `templates/review-rubric.md`. The agents read them every run.
- **House rules:** edit `CLAUDE.md`, for example tone, required sections, or the Product area options.
- **New agents:** add a markdown file to `.claude/agents/` with `name` and `description` front matter.

## Layout
```
CLAUDE.md                 rules + Notion IDs every agent follows
.claude/skills/<name>/SKILL.md
.claude/agents/<name>.md
templates/                PRD, Build Brief, review rubric
prds/<yyyy-mm>-<slug>/    prd.md + tasks.md per PRD
```
