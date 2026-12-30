# MiniSpec

MiniSpec is a lightweight way to do spec-driven development with a coding agent. You work out what to build and why, make the important design decisions together, then give the agent room to implement and verify the result.

## Why I built it

I started MiniSpec because I struggled to review the task lists my coding agent produced. Each task spelled out which files to edit and how to change them. That left the agent little room to decide how to organize the work. And for all that detail, I often had to read several tasks together to figure out what any one of them was supposed to accomplish.

One thing I really liked about [Spec Kit](https://github.com/github/spec-kit) was the distinction between the spec and the plan. The spec explains what we’re building and why. The plan explains how. But the specs felt too verbose. I kept reading the same idea under different headings, along with success criteria the agent had made up. For a small technical change, a few paragraphs are often enough.

Architecture is where I want more discussion. I’d often open a finished plan and discover the agent had already chosen a library or a data model. By then, half the plan depended on that choice. I’d rather talk through the trade-offs while the decision is still open.

I built MiniSpec around the way I work with AI as a copilot. I want a say in the design and a clear outcome I can review for each task. Once we agree on those, I trust the agent to handle the implementation. I usually work with frontier models and let the orchestrator decide when a faster, cheaper model can take over.

## Install

MiniSpec consists of six standalone [Agent Skills](https://agentskills.io/specification), each in a single Markdown file. You can use them with your existing tools and Git workflow.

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

The spec explains **why** the change matters and **what** should happen. **Functional Requirements** brings together the rules that are easy to miss when reading individual scenarios. The agent skips that section if it would only repeat the expected behavior.

The plan explains **how** the change fits into the existing system. It starts with the architecture and follows an operation through the components involved. It records the data model decisions those components need to agree on and leaves local details to the implementer.

Research happens automatically during planning. The agent saves evidence and comparisons in `research.md` when they’re worth revisiting. You can also run `mini-research` on its own to investigate a question without changing the plan.

Run `mini-sync` after planning or when a decision changes to check whether the documents still agree. It works before you have a task list and reports findings in chat. It only edits documents if you ask.

## Active feature

`mini-specify` sets the active feature when you create or select a spec. It saves the project-relative path in the `feature_directory` field of `specs/feature.json`. Other skills use that selection unless you pass a different path for a single run. If the selection is missing or invalid, they ask which spec to use.

The selection is shared by sessions in one checkout. Pass explicit paths when working on different features concurrently. To keep your selection local, add `/specs/feature.json` to `.git/info/exclude` or the project's `.gitignore`.

Inspired by [Spec Kit Lean](https://github.com/github/spec-kit/tree/main/presets/lean) and Matt Pocock's [to-tickets](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md) and [tdd](https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md).
