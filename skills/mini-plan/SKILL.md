---
name: mini-plan
description: Turn an existing Spec Kit Mini spec.md into a short technical plan.md. Use for design decisions, implementation approach and targeted research before task breakdown.
---

# Plan the change

Use an explicit feature name or path for this run only. Otherwise read `feature_directory` from `specs/feature.json` at the project root. Resolve the directory relative to that root and verify it contains `spec.md` inside the project. If the selection is missing, invalid or ambiguous, ask which spec to use before writing. Keep the same directory throughout this run. Leave `feature.json` and Git branches unchanged.

Read `spec.md`, the existing plan and relevant research if present. Check project rules, architecture decisions, code and tests around the affected behavior. Keep the spec's language.

Resolve ordinary questions from the repository. For a consequential unknown, investigate just enough to choose an approach. Use the mini-research skill if available, or record the finding and evidence inline. Ask the user about unresolved product choices. Never assume a blocking technical question is settled.

Write or revise `plan.md`. Keep only material decisions.

- **Approach** — how the change fits existing components, interfaces and data flow. Mention concrete locations only when useful for orientation.
- **Decisions** — choices, rationale and relevant constraints. Link to evidence in `research.md` when available. Skip alternatives that were never plausible.
- **Verification** — how to demonstrate the spec's outcomes, including meaningful failure cases and regressions.
- **Open questions** — unresolved items and what each blocks. Omit if none.

Identify any necessary scaffold, behavior-preserving preparation or compatibility rollout. Explain why it needs separate verification. Avoid boilerplate architecture, task lists and speculative file trees.

Report the plan path and blockers. Flag existing tasks invalidated by a change. Stop before task breakdown unless asked to continue.
