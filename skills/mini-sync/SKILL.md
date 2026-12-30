---
name: mini-sync
description: Check a MiniSpec feature for contradictions, gaps and stale decisions across spec.md, plan.md, research.md and tasks.md. Use after planning or when a decision changes.
---

# Check agreement across documents

Use an explicit feature name or path for this run only. Otherwise read `feature_directory` from `specs/feature.json` relative to the project root. Verify the directory contains `spec.md` inside the project. If the selection is missing, invalid or ambiguous, ask which spec to use. Leave the selection and Git branches unchanged.

Read `spec.md` and whichever of `plan.md`, `research.md` and `tasks.md` exist. If there is nothing to compare, say so.

Follow the intent and behavior in the spec through the agreed design in the plan and the outcomes in the tasks. Use research as evidence. Look for consequential contradictions, missing support for a requirement, stale decisions and work that depends on an unverified assumption. Allow the plan to reference the spec and leave routine implementation choices open.

Report only actionable findings in chat, most important first. For each, point to the passages, explain the consequence and suggest the smallest correction. If there are none, say so briefly.

Review only by default. If asked to reconcile the documents, apply settled decisions where they belong, preserve completed task history and ask before resolving a disputed choice. Never create a separate report or change code.
