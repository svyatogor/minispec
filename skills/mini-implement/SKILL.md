---
name: mini-implement
description: Implement and verify selected or remaining tasks from an existing Spec Kit Mini tasks.md. Use when the user asks to start or resume execution of the recorded breakdown.
---

# Deliver verified outcomes

Use an explicit feature name or path for this run only. Otherwise read `feature_directory` from `specs/feature.json` at the project root. Resolve the directory relative to that root and verify it contains `spec.md` inside the project. If the selection is missing, invalid or ambiguous, ask which spec to use before writing. Keep the same directory throughout this run. Leave `feature.json` unchanged. Leave Git branches and commits to the user.

Read `spec.md`, `plan.md`, `tasks.md` and relevant research. Follow project rules and inspect the current code and local changes. Preserve unrelated work. If the documents conflict, flag the specific conflict before acting on affected tasks.

1. Treat IDs such as T001 as tasks within the selected feature. Honor the requested task IDs or scope. Otherwise work through remaining tasks. A task is ready when every listed blocker is checked. If a selected task is blocked, report its prerequisites without widening scope.
2. Choose a ready task. Identify observable evidence for its checks. Follow existing test conventions. Where practical, exercise one failing case, implement the smallest working path, verify it, then extend or refactor.
3. Check the result against the task, expected behavior and any examples or constraints in the spec. For scaffolding, demonstrate the promised build or startup. For migrations, verify compatibility at each step.
4. Mark only the verified task `[x]` in `tasks.md`. Leave failed or unverified tasks open and report what prevented verification. Continue independent requested work where safe. Reassess readiness after each change.
5. When the full set is complete, run appropriate integration and regression checks against the spec. Reopen any task whose acceptance checks fail.

Keep task and requirement IDs out of code comments. Report completed task IDs, evidence, remaining blockers and any checks skipped. Do not equate checked boxes with a successful end-to-end run.
