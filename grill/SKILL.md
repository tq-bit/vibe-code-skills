---
name: grill
description: Load when the user wants to stress-test a plan, decision, or idea ("grill me", "grill this"), or when a design needs sharpening through relentless questioning. Interviews the user in frontier rounds until every branch of the design tree is resolved. Single-agent flow; for multi-agent loops load composer-grill.
---

# Grill

Interview the user relentlessly until you reach a shared understanding. Map the session as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round, then wait for the answers before the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

## Round protocol

Ask the whole frontier in **one `ask_user_question` call** — one tab per question. Number each question and give a recommended answer:

```
Q1 - <question title>: <question body, may include multiple-choice options>
➡️ Recommended: <your recommended answer>
```

Word each question so that "yes" accepts your recommended answer. After the user answers, recompute the frontier from the answers and ask the next round.

**Facts are your job, never the user's.** When a frontier question needs a fact from the environment (filesystem, tools, codebase), look it up yourself — inline in quick mode, or via a child agent in full mode (below). The _decisions_ are the user's: put each to them and wait.

## Modes

- **Full mode** (default for real plans and designs): when the frontier needs facts you don't have, spawn short-lived read-only child agents (`tools.agents.spawn`, collect with `wait`) to find them. Then ask the frontier.
- **Quick mode** (small, single-agent decisions): no child agents, facts looked up inline, at most **2 rounds**. Pick quick mode when the question is small enough that ceremony would cost more than it saves.

## Decision log

Keep a running decision log at `.vibe/scratch/grill-<YYYYMMDD-HHmmss>/decisions.md` in the **current project** (create the folder on first use; project-local on purpose — decisions belong to the project, not to the user-level `~/.vibe`). After every round, append: the questions asked, the answers given, the recommendation accepted/rejected, and the resulting frontier changes. This file is the single source of truth for what has been settled — reference it by path, never re-ask a settled decision.

## Round cap

At most **5 rounds**. If the frontier is still non-empty after round 5, stop expanding it: present every remaining open decision in one final `ask_user_question` and have the user decide each one (accepting the recommendation is fine). Do not start a round 6.

## Completion

The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed. Then ask the user for explicit confirmation of shared understanding (`ask_user_question`, one question). **Do not act on the plan until the user confirms.**

## Persistent summary

When grilling ends, distill the decision log into a brief, factual summary and make it persistent in the project's knowledge base (`.vibe/knowledge/` — load `curate-knowledge` and follow its rules: brief entries, cross-references instead of copies, FAQ stays Q&A-only). If the project has no `.vibe/knowledge/`, say so and offer to create the entry point, but do not scaffold a whole knowledge base unprompted. Tell the user where the summary was written. The project-local `.vibe/scratch/` decision log stays ephemeral.

## Anti-patterns

- Asking the user for facts you could look up yourself.
- Re-asking a decision already in the decision log.
- Acting on the plan before the frontier is empty and the user confirmed.
- Exceeding the round cap without force-deciding.
- One question per `ask_user_question` call — batch the whole frontier.

## Multi-agent variant

For grilling loops where implementing agents feed back to a composer who grills the developer, load the `composer-grill` skill and follow `references/composer-loop.md` in this skill's directory.
