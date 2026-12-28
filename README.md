# MiniSpec

MiniSpec is a lightweight way to do spec-driven development with a coding agent. You work out what to build and why, make the important design decisions together, then give the agent room to implement and verify the result.

## Why I built it

I really liked the way [Spec Kit](https://github.com/github/spec-kit) forced a clear cut between the spec which answers the questions "what" and "why" vs the plan ansering the quation "how" and taking me from the business need to a plan to a set of tasks. But I lacked control in the process, agent would take decisions I would strugle to review. What frustrated me most was the tasks list, each task spelled out which files to edit and how to change them, leaving the agent little room to use its capabilities and orchestration features, bust most importantly each task was almost imposible to review on its own. 

The specs also felt too verbose and enterprise styled. I kept reading the same idea under different headings, the success criteria were invented and useless. For a small technical change, a few paragraphs about why it matters and what should happen are often enough.

Architecture is where I want more discussion. I’d often open a finished plan and discover the agent had already chosen a library or a data model. By then, half the plan depended on that choice. I’d rather talk through the trade-offs while the decision is still open.

MiniSpec takes the ideas of SpecKit and packages them in the format that works for me. Its not for everyone! I like to use AI as copilot, rather than let it make decisions and imlement things unatended. I tend to use frontier models and let the orchestrator decide when it can fall back to cheaper and faster alternatives.

## Install

MiniSpec consists of five standalone [Agent Skills](https://agentskills.io/specification), each in a single Markdown file. You can use them without Spec Kit, helper scripts or a particular Git branching convention.

Run this command to install them for your user account in Codex and Claude Code with [the skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add svyatogor/minispec -g -a codex claude-code -y
```

For just one client, keep only its name after `-a`. To install in the current repository instead, replace `-g` with `-p`. Omit `-y` to review the selection interactively.

To try a local checkout, run `npx skills add ./skills -g -a codex claude-code -y` from its root.

## Workflow

Prefix skill names with `/` in Claude Code or `$` in Codex. Both clients can resume the active feature in a fresh conversation in the same checkout.

| Skill | What happens |
| --- | --- |
| `mini-specify` | Clarify what matters and capture the motivation and expected behavior in `spec.md`. |
| `mini-plan` | The agent researches open questions, discusses major design choices with you and records the agreed design in `plan.md`. |
| `mini-tasks` | Review outcomes and dependencies together. The agent saves the agreed tasks and their acceptance checks in `tasks.md`. |
| `mini-implement` | The agent implements and verifies selected tasks or works through all remaining tasks. |

Only **Motivation** and **Expected Behavior** are required in a spec. The agent asks one question at a time if something important is unclear. It includes **Requirements** only when a constraint rules out a plausible interpretation.

Research happens automatically during planning. The agent saves evidence and comparisons in `research.md` when they’re worth revisiting. You can also run `mini-research` on its own to investigate a question without changing the plan.

## Active feature

`mini-specify` sets the active feature when you create or select a spec. It saves the project-relative path in the `feature_directory` field of `specs/feature.json`. Other skills use that selection unless you pass a different path for a single run. If the selection is missing or invalid, they ask which spec to use.

The selection is shared by sessions in one checkout. Pass explicit paths when working on different features concurrently. To keep your selection local, add `/specs/feature.json` to `.git/info/exclude` or the project's `.gitignore`.

Inspired by [Spec Kit Lean](https://github.com/github/spec-kit/tree/main/presets/lean) and Matt Pocock's [to-tickets](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md) and [tdd](https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md).
