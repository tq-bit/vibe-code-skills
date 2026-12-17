# Composer Loop (multi-agent grilling)

The multi-agent variant of `grill`. Load the `grill` skill first for the shared core (design tree, frontier, round protocol, round cap of 5, decision log at `.vibe/scratch/grill-<id>/decisions.md` in the current project, persistent summary at the end). This file adds the composer topology on top.

## Roles and topology

```
developer ←─ask_user_question── composer (you, the main agent) ←─messages── implementing child agents
```

- **Composer** (you): the only role that talks to the user. Owns the design tree, the frontier, and the decision log.
- **Implementing agents**: children spawned via `tools.agents.spawn`, each with a fresh context and a self-contained brief. They do the work and report feedback. **They never ask the user directly** — every user-bound question flows through the composer.
- **Developer**: answers decision questions only, never fact questions.

## Loop

1. **Frame.** Write the problem space (constraints, dependencies, decision points) as a short document in the decision-log folder. Spawn the implementing agents; each brief points to that document and to the project's `.vibe/knowledge/` by path — context pointers, no duplicated context.
2. **Collect feedback.** `wait` for the agents. Each reports: what it did/found, what is blocked, and which _decisions_ it needs from the developer. Facts belong in the reports; questions belong in the frontier.
3. **Grill.** Fold the agents' open decisions into the frontier and ask the developer the whole frontier in one `ask_user_question` (numbered questions, recommended answers — see the `grill` skill). Append Q&A to the decision log.
4. **Route answers back.** Send each child only the answers that concern it: `tools.agents.send_message` with the decision-log path and the specific settled decisions for that agent. Sparse — never re-dump the whole conversation. The child keeps its context and resumes work.
5. **Repeat** from step 2 with `wait`. Recompute the frontier after every round.
6. **Round cap.** After 5 rounds with a non-empty frontier, force-decide the remainder in one final `ask_user_question` (per the `grill` skill).

## Completion

Done when: the frontier is empty, the developer explicitly confirmed shared understanding, and the composer has broadcast the final "go" with the decision-log path to all implementing agents (`send_message` to each). Then write the persistent summary into the project's `.vibe/knowledge/` per `curate-knowledge`, and tell the user where it lives.

## Anti-patterns

- An implementing agent asking the user directly — all user traffic goes through the composer.
- Spawning a new child for follow-up work instead of `send_message` (the child keeps its context; spawn only for new work).
- Duplicating context in briefs instead of pointing at the decision log / knowledge files.
- Letting the loop run past the round cap without force-deciding.
