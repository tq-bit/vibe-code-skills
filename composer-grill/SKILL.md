---
name: composer-grill
description: Load when the user wants a grilling loop across multiple implementing agents — agents report feedback to the composer, the composer grills the developer in frontier rounds, and routes the answers back into the agent loop. Multi-agent variant of grill.
---

# Composer Grill

Multi-agent grilling: you are the **composer**, child agents are the implementers, the user is the developer being grilled.

1. Load the `grill` skill — its shared core applies unchanged (design tree, frontier rounds via one `ask_user_question` per round, recommended answers, facts-never-asked-of-the-user, round cap of 5, decision log at `.vibe/scratch/grill-<YYYYMMDD-HHmmss>/decisions.md` in the current project, persistent summary into the project's `.vibe/knowledge/` at the end).
2. Read `references/composer-loop.md` in the `grill` skill directory (`~/.vibe/skills/grill/references/composer-loop.md` — the absolute path assumes the default skills location) and follow the composer protocol there: spawn implementing agents with `tools.agents.spawn` (self-contained briefs, context pointers), collect feedback with `wait`, fold their open decisions into the frontier, grill the developer, route answers back to the relevant children with `tools.agents.send_message`, loop until the frontier is empty and the developer confirms.

Only the composer talks to the user. Implementers never ask the user directly.
