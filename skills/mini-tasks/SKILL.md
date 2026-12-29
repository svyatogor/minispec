---
name: mini-tasks
description: Break a MiniSpec spec.md and plan.md into reviewable outcome-based tasks with acceptance checks and real dependencies. Use to draft or revise tasks.md before implementation.
---

# Decompose by outcome

Use an explicit feature name or path for this run only. Otherwise read `feature_directory` from `specs/feature.json` at the project root. Resolve the directory relative to that root and verify it contains `spec.md` inside the project. If the selection is missing, invalid or ambiguous, ask which spec to use before writing. Keep the same directory throughout this run. Leave `feature.json` and Git branches unchanged.

Read `spec.md`, `plan.md`, relevant research and existing tasks. Check the code and project conventions behind the plan. Use the spec's language. If the spec or plan is missing, report what is needed. Follow the agreed plan. Research recommendations alone do not authorize a design choice. Bring unresolved architectural choices back to the user before drafting dependent tasks.

## Choose boundaries

- Prefer a narrow, working path through the relevant layers. Start with the simplest real case, then extend it with additional behavior. For a parser, turn one representative input into the expected output before adding nesting or recovery.
- Allow a separate scaffold when it genuinely unlocks work and has its own check, such as a clean checkout building and running a minimal command. Fold incidental setup into the first outcome. Avoid a mandatory setup phase.
- Separate a preparatory refactor only when it materially simplifies later work. Verify preserved behavior first. For broad incompatible changes, introduce a compatible form, migrate consumers in verifiable batches, then retire the old form.
- Size each task for one fresh agent session including discovery, implementation and verification. Split at observable boundaries. Merge steps that only make sense together. One task is enough for a small change.
- Derive outcomes from expected behavior. Cover each functional requirement in the relevant tasks and their acceptance checks. Use examples to make checks concrete. Avoid one task per requirement, requirement IDs and priority labels. Leave file selection and implementation steps to the implementer.
- List only direct blockers. If a task could start without another task being finished, omit that dependency. Check for cycles, missing IDs and uncovered spec outcomes.

## Review and record

Show the proposed IDs, outcomes and blockers in one compact table. Ask whether to split, merge or change dependencies. Wait for agreement before writing unless the user already approved the breakdown or requested direct generation. Keep the draft in conversation.

Write one `tasks.md` in dependency order. Use one title and repeat the task block with stable IDs (T001, T002, …). Translate labels to the document language, replace placeholders and omit the blocker line when empty. Use one checkbox per task so progress is unambiguous.

```markdown
# Tasks — <Change>

- [ ] T001 <Observable outcome>
  - <Acceptance check>

- [ ] T002 <Next outcome>
  - Blocked by T001
  - <Acceptance check>
  - <Relevant regression check, if needed>
```

For example, “Preserve nested clauses” can be checked by comparing the parent and sibling order in the output with a known input. Keep independent tasks free of blockers even when listed consecutively.

On revision, preserve completed work and IDs. Add a new task for changed behavior instead of silently redefining a completed task. Keep the file free of phase boilerplate, duplicated plans and parallelism labels. Report what can start now. Stop before implementation unless requested.
