---
name: mini-specify
description: Create, clarify or revise a concise MiniSpec spec.md. Use to explain why a change matters and what behavior is expected before technical planning.
---

# Specify the outcome

## Principles

- A specification should preserve the intent behind a change and give an implementer enough context to make sound decisions independently.
- Every section must contribute new information. Omit sections that merely restate what is already clear.
- Explain **what** must change and **why**. Keep **how** out of every section, including examples, assumptions and requirements.

## Select the feature

Use the supplied project-relative directory or resolve a feature name to `specs/<name>/`. For a new feature without a path, choose a fresh `specs/<short-kebab-case-name>/`. For a revision without a path, read `feature_directory` from `specs/feature.json` relative to the project root. Ask if the target is unclear, the selected spec is missing, or a new name collides with existing work. Stay inside the project and leave Git branches unchanged.

Once `spec.md` exists, record its directory in `specs/feature.json` as a project-relative path, for example `{"feature_directory":"specs/parser"}`. Preserve unrelated keys. A request to select an existing feature only updates this pointer. Never switch on a failed or abandoned draft.

## Understand

Read the request, prior decisions and any existing `spec.md`. Check relevant code, tests and examples before asking for facts. Identify the problem, who or what is affected, and the intended change. On revision, keep settled decisions intact unless new evidence challenges them.

Distinguish the underlying problem from the immediate use case. Preserve the broader purpose without expanding scope.

## Separate the contract from the implementation

Keep technical detail when it defines the deliverable, an externally observable contract or a binding constraint. Preserve exact formats, compatibility guarantees and mandated technologies where they matter. A migration to SQLite names its destination. A request to keep data across restarts leaves storage open.

Leave proposed architecture, internal interfaces, storage layouts, algorithms, file paths and verification procedures to planning, even if a solution came up in discussion. A reference to existing code helps you understand the request. It does not make that code part of the contract.

For example, “Replaying a recorded step must make zero network requests” is a requirement. A cache key or a sequence of internal calls belongs in the plan.

## Clarify when needed

If motivation, behavior and scope are clear, go straight to writing. Otherwise start with the ambiguity most likely to change the outcome.

- Ask one short question, recommend an answer and give one concrete reason. Wait for the reply. Accept free-form answers.
- Challenge a doubtful premise with a realistic counterexample. If a technical detail could be either a firm constraint or a suggested approach, ask whether an alternative with the same behavior would be acceptable.
- Reassess after each answer. Stop when the remaining choices cannot materially change the intended outcome or its boundaries. Never ask questions just to fill a section.

For example, “If one clause is malformed, should the parser reject the document? I recommend rejecting it with the clause number so consumers cannot mistake partial output for a complete document.”

## Write the spec

Write or revise `spec.md`. Integrate decisions directly into the relevant sections, replacing conflicting wording. Omit the interview transcript. If a review finds no gaps and no edits are needed, leave the spec unchanged.

Keep the spec short enough to review in one pass. Use the document's language or the user's language for a new spec. Translate headings and replace placeholders. Always include **Motivation** and **Expected Behavior**. Collect binding rules in **Functional Requirements**, especially those that apply across scenarios. Omit empty sections.

```markdown
# <Change>

## Motivation
<What problem makes the change worthwhile? Explain enough to guide future decisions.>

## Expected Behavior
<What should the user, caller or operator observe?>

## Functional Requirements
- <A specific, verifiable obligation or prohibition and when it applies>

## Examples
<A concrete case that clarifies the intended behavior>

## Edge Cases
- <A boundary or failure with its expected outcome>

## Assumptions
- <A premise the scope depends on>

## Out of Scope
- <A likely misunderstanding about the boundary>
```

Describe the normal flow in **Expected Behavior**. For each functional requirement, ask what a reasonable implementer might get wrong without it. Pull material rules out of the narrative so they are easy to find. State each rule once. If none adds information, omit the heading.

Prefer examples when they make a distinction clearer than prose. Use input/output, before/after or a small decision table. Reserve Given/When/Then for cases where prior state and event order matter. Skip requirement IDs, priorities and separate success criteria.

## Review before saving

Could a different implementation meet the same obligations? Remove details that would rule it out without a stated reason. Rewrite them as observable outcomes where possible. Check that the resulting spec still serves the motivation. Flag any deferred design choices in the handoff without editing the plan.

Report the spec path, any open questions and downstream plans or tasks affected by revisions. Stop before planning unless asked to continue.
