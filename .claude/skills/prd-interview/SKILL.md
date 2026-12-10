---
name: prd-interview
description: Runs a structured discovery interview with Rosa to gather what a PRD needs (problem, users, evidence, goals, scope, constraints, risks), asking only for what's missing. Produces a discovery brief. Use when starting a PRD from scratch or when a brief has big gaps.
argument-hint: "[feature idea or Notion link]"
---

# PRD discovery interview

Goal: get enough from Rosa to write a strong PRD, in **2 or 3 short rounds and at most about 10 questions in total**. Respect her time, and don't ask for anything you already have.

Read `CLAUDE.md` first.

## Before asking
If `$ARGUMENTS` or the conversation already contains an idea, notes or a Notion link, read it (fetch any Notion link) and work out what's already answered. Ask only about the gaps.

## Round 1: the core (always cover these, unless already answered)
1. **Problem:** what's broken or missing, and for whom? What triggered this now?
2. **Evidence:** what data, customer quotes, tickets or incidents show it's real?
3. **Outcome:** if this works, what changes? Which number moves?
4. **Scope:** what's the smallest version worth shipping? What's definitely out of scope?

Use the AskUserQuestion tool where the options are predictable, for example the type of user, a deadline range or the platform. Ask open questions in plain chat. Group the questions; don't ask them one at a time.

## Round 2: only what's still missing
Choose from: users and segments · constraints (deadline, platform, tech stack, compliance) · dependencies on other teams or systems · known risks · stakeholders and approvers · rollout (flag, beta, phased) · the codebase or repo the coding agent will work in · decisions already made.

## Round 3 (optional)
Ask only if an answer opened a significant new question. Otherwise stop.

If Rosa says "I don't know" or "you decide", write it down as an Open Question or a `(suggested)` default. Don't push.

## Output
Produce a discovery brief in the same structure the `spec-from-notes` agent uses: Problem, Who it's for, Evidence, Desired outcome, Solution ideas, Constraints and dependencies, Decisions already made, Stakeholders, and Gaps. Keep Rosa's own words. Show it to her in chat in a compact form and ask: "Anything to correct before I draft?"

When this skill runs on its own (not from `/prd`), finish by offering to run `/prd` with this brief.
