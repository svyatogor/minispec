# Spec Kit Mini

Five standalone [Agent Skills](https://agentskills.io/specification) for planning and delivering a change. Each skill is one Markdown file. No Spec Kit installation, scripts or branch convention required.

## Install

Install all five skills for your user account in Codex and Claude Code with [the skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add svyatogor/minispec -g -a codex claude-code -y
```

For just one client, keep only its name after `-a`. To install in the current repository instead, replace `-g` with `-p`. Omit `-y` to review the selection interactively.

To try a local checkout, run `npx skills add ./skills -g -a codex claude-code -y` from its root.

## Example workflow

Use `/mini-…` in Claude Code or `$mini-…` in Codex. Both clients can resume the active feature in a fresh conversation in the same checkout.

| Claude Code example | Output under `specs/parser/` |
| --- | --- |
| `/mini-specify specs/parser/ Parse numbered HTML clauses into ordered JSON. Preserve nesting.` | `spec.md` with a concrete input, expected output and boundaries |
| `/mini-plan` | `plan.md` with the approach, decisions and verification |
| `/mini-research Can our current HTML library recover malformed lists?` | Optional `research.md` with evidence. Refresh the plan if the answer changes it. |
| `/mini-tasks` | Review outcomes and dependencies in chat, then save one `tasks.md` on agreement |
| `/mini-implement T001` | Implement and check one task. Omit the ID to work through all remaining tasks. |

`mini-specify` checks the project first. If a decision affects scope, behavior or acceptance, it asks one question at a time with a brief recommendation. A clear request goes straight to `spec.md`. Run it again on the same directory to clarify an existing spec. Only the resulting decisions go into the document.

Research can also happen during planning. Project rules and architecture decisions stay in their existing locations. No separate constitution is required.

A typical first task turns one real document into the expected JSON. A scaffold can come first if it unlocks later work and has its own observable result, such as a smoke test passing on a clean checkout.

## Active feature

After creating or selecting a spec, `mini-specify` saves its directory in `specs/feature.json`. The path is relative to the project root.

```json
{
  "feature_directory": "specs/parser"
}
```

- Switch the active feature with `/mini-specify Select specs/parser/`. This leaves the existing spec intact.
- Target a different feature for one run with `/mini-plan specs/export/`. Only `mini-specify` changes the saved selection.
- If the saved selection is missing or invalid, the other skills ask which spec to use.

The selection is shared by sessions in one checkout. Pass explicit paths when working on different features concurrently. To keep your selection local, add `/specs/feature.json` to `.git/info/exclude` or the project's `.gitignore`.

Inspired by [Spec Kit Lean](https://github.com/github/spec-kit/tree/main/presets/lean) and Matt Pocock's [to-tickets](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md) and [tdd](https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md).
