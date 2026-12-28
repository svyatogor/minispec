# Spec Kit Mini

Five standalone [Agent Skills](https://agentskills.io/specification) for planning and delivering a change. Each folder in `skills/` contains one Markdown file. No runtime, Spec Kit installation, Git branch convention or hidden state is required.

Clone this repository once, then choose a project or personal installation.

```sh
git clone https://github.com/svyatogor/minispec.git
```

## Use in a team project

From the target repository, set `MINI` to this checkout and copy the skills for the client you use. Commit the copied folders to share them with your team.

```sh
MINI=/path/to/minispec

# Claude Code
mkdir -p .claude/skills
cp -R "$MINI"/skills/mini-* .claude/skills/

# Codex
mkdir -p .agents/skills
cp -R "$MINI"/skills/mini-* .agents/skills/
```

For a team using both clients, keep one copy in `.claude/skills/` and link to it from Codex instead of making the second copy. Run from the repository root with no existing `mini-*` entries in `.agents/skills/`.

```sh
mkdir -p .agents/skills
(cd .agents/skills && ln -s ../../.claude/skills/mini-* .)
```

## Use across local projects

For a personal installation, run these commands once from the root of this checkout. The links track edits here. Choose either project or personal installation to avoid duplicate entries.

```sh
mkdir -p ~/.agents/skills ~/.claude/skills
ln -s "$PWD"/skills/mini-* ~/.agents/skills/
ln -s "$PWD"/skills/mini-* ~/.claude/skills/
```

See the [Codex](https://developers.openai.com/codex/skills/) and [Claude Code](https://code.claude.com/docs/en/skills) discovery rules.

## Example workflow

Use `/mini-…` in Claude Code or `$mini-…` in Codex. Each stage can run in a fresh conversation. Pass the same directory to resume on another client.

| Claude Code example | Output under `specs/parser/` |
| --- | --- |
| `/mini-specify specs/parser/ Parse numbered HTML clauses into ordered JSON. Preserve nesting.` | `spec.md` with a concrete input, expected output and boundaries |
| `/mini-plan specs/parser/` | `plan.md` with the approach, decisions and verification |
| `/mini-research specs/parser/ Can our current HTML library recover malformed lists?` | Optional `research.md` with evidence. Refresh the plan if the answer changes it. |
| `/mini-tasks specs/parser/` | Review outcomes and dependencies in chat, then save one `tasks.md` on agreement |
| `/mini-implement specs/parser/ T001` | Implement and check one task. Omit the ID to work through all remaining tasks. |

`mini-specify` checks the project first. If a decision affects scope, behavior or acceptance, it asks one question at a time with a brief recommendation. A clear request goes straight to `spec.md`. Run it again on the same directory to clarify an existing spec. Only the resulting decisions go into the document.

Research can also happen during planning. Project rules and architecture decisions stay in their existing locations. No separate constitution is required.

A typical first task turns one real document into the expected JSON. A scaffold can come first if it unlocks later work and has its own observable result, such as a smoke test passing on a clean checkout.

Inspired by [Spec Kit Lean](https://github.com/github/spec-kit/tree/main/presets/lean) and Matt Pocock's [to-tickets](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md) and [tdd](https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md).
