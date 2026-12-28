---
name: mini-specify
description: Create, clarify or revise a concise spec.md for a technical change or product feature in Spec Kit Mini. Use to resolve ambiguity about scope, behavior and acceptance before planning.
---

# Specify the outcome

## Select the feature

Use the supplied project-relative directory or resolve a feature name to `specs/<name>/`. For a new feature without a path, choose a fresh `specs/<short-kebab-case-name>/`. For a revision without a path, read `feature_directory` from `specs/feature.json` relative to the project root. Ask if the target is unclear, the selected spec is missing, or a new name collides with existing work. Stay inside the project and leave Git branches unchanged.

Once `spec.md` exists, record its directory in `specs/feature.json` as a project-relative path, for example `{"feature_directory":"specs/parser"}`. Preserve unrelated keys. A request to select an existing feature only updates this pointer. Never switch on a failed or abandoned draft.

## Understand

Read the request, prior decisions and any existing `spec.md`. Check relevant code, tests and examples before asking the user for facts. Look for contradictions and places where two reasonable readings would yield different behavior. On revision, focus on what changed and keep settled decisions intact unless new evidence challenges them.

## Clarify when needed

If scope, behavior and acceptance are clear, go straight to writing. Otherwise start with the decision that most affects the outcome.

- Ask one short question, recommend an answer and give one concrete reason. Wait for the reply. Accept free-form answers.
- Challenge a doubtful premise with a realistic counterexample. Skip speculative edge cases and leave implementation choices to planning.
- Reassess after each answer. Drop questions the answer made irrelevant. Stop as soon as the remaining choices cannot materially change the agreed outcome or how to verify it.

For example, “If one clause is malformed, should the parser reject the document? I recommend rejecting it with the clause number so consumers cannot mistake partial output for a complete document.”

## Write the spec

Write or revise `spec.md`. Integrate decisions directly into the relevant sections, replacing conflicting wording. Omit the interview transcript. If a review finds no gaps and no edits are needed, leave the spec unchanged.

Keep it short enough to review in one pass. Follow the existing document language or the user's language for a new spec. Translate headings, replace placeholders and omit unused sections. Include exclusions only for likely misunderstandings.

```markdown
# <Change>

## Goal
<What becomes possible for the caller, operator or user?>

## Behavior
<Relevant inputs, outputs, constraints and failure behavior. Use an example where helpful.>

## Done when
- <Observable check that distinguishes success from failure>

## Out of scope
- <Explicit boundary>
```

Avoid restating the same requirement across sections. If a decision remains open, flag it at the point it affects instead of presenting a guess as agreed behavior.

For a parser, a sample input and expected tree can express the contract. For scaffolding, state what a clean checkout can run. For a refactor, identify behavior to preserve and the change to verify. Skip invented personas, priorities and arbitrary metrics.

Report the spec path, any open questions and downstream plans or tasks affected by revisions. Stop before planning unless asked to continue.
