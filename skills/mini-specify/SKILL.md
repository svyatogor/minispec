---
name: mini-specify
description: Create, clarify or revise a concise Spec Kit Mini spec.md. Use to explain why a change matters and what behavior is expected before technical planning.
---

# Specify the outcome

## Principles

- A specification should preserve the intent behind a change and give an implementer enough context to make sound decisions independently.
- Every section must contribute new information. Omit sections that merely restate what is already clear.

## Select the feature

Use the supplied project-relative directory or resolve a feature name to `specs/<name>/`. For a new feature without a path, choose a fresh `specs/<short-kebab-case-name>/`. For a revision without a path, read `feature_directory` from `specs/feature.json` relative to the project root. Ask if the target is unclear, the selected spec is missing, or a new name collides with existing work. Stay inside the project and leave Git branches unchanged.

Once `spec.md` exists, record its directory in `specs/feature.json` as a project-relative path, for example `{"feature_directory":"specs/parser"}`. Preserve unrelated keys. A request to select an existing feature only updates this pointer. Never switch on a failed or abandoned draft.

## Understand

Read the request, prior decisions and any existing `spec.md`. Check relevant code, tests and examples before asking for facts. Identify the problem, who or what is affected, and the intended change. On revision, keep settled decisions intact unless new evidence challenges them.

Explain **why** the change matters and **what** should happen. Leave **how** to the plan. Mention a technology only when it defines the requested change or is an explicit constraint. A migration to SQLite names its destination. A request to keep data across restarts leaves storage open.

## Clarify when needed

If motivation, behavior and scope are clear, go straight to writing. Otherwise start with the ambiguity most likely to change the outcome.

- Ask one short question, recommend an answer and give one concrete reason. Wait for the reply. Accept free-form answers.
- Challenge a doubtful premise with a realistic counterexample. Skip speculative edge cases and leave implementation choices to planning.
- Reassess after each answer. Stop when the remaining choices cannot materially change the intended outcome or its boundaries. Never ask questions just to fill a section.

For example, “If one clause is malformed, should the parser reject the document? I recommend rejecting it with the clause number so consumers cannot mistake partial output for a complete document.”

## Write the spec

Write or revise `spec.md`. Integrate decisions directly into the relevant sections, replacing conflicting wording. Omit the interview transcript. If a review finds no gaps and no edits are needed, leave the spec unchanged.

Keep the spec short enough to review in one pass. Use the document's language or the user's language for a new spec. Translate headings and replace placeholders. Only **Motivation** and **Expected Behavior** are required. Include other sections only when they add information. Remove empty headings, including after revisions.

```markdown
# <Change>

## Motivation
<What problem makes the change worthwhile? Explain enough to guide future decisions.>

## Expected Behavior
<What should the user, caller or operator observe?>

## Requirements
- <A non-obvious constraint that rules out an otherwise reasonable outcome>

## Examples
<A concrete case that clarifies the intended behavior>

## Edge Cases
- <A boundary or failure with its expected outcome>

## Assumptions
- <A premise the scope depends on>

## Out of Scope
- <A likely misunderstanding about the boundary>
```

For each requirement, ask what a reasonable implementer might get wrong without it. For a parser that extracts numbered clauses, “extract clause numbers” adds nothing. “Preserve gaps and duplicate numbers exactly as published” matters if source fidelity is required. If no rule passes this test, omit **Requirements**.

Prefer examples when they make a distinction clearer than prose. Use input/output, before/after or a small table. Reserve Given/When/Then for cases where prior state and event order matter. State each fact once. Skip requirement IDs, priorities and separate success criteria.

Report the spec path, any open questions and downstream plans or tasks affected by revisions. Stop before planning unless asked to continue.
