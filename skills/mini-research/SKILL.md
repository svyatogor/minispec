---
name: mini-research
description: Investigate a concrete uncertainty for a Spec Kit Mini spec or plan. Use when evidence could change a design, feasibility decision or verification strategy.
---

# Resolve a technical question

Use an explicit feature name or path for this run only. Otherwise read `feature_directory` from `specs/feature.json` at the project root. Resolve the directory relative to that root and verify it contains `spec.md` inside the project. If the selection is missing, invalid or ambiguous, ask which spec to use before writing. Keep the same directory throughout this run. Leave `feature.json` and Git branches unchanged.

Read `spec.md` and any existing `plan.md` and `research.md`. Use the spec's language. Identify the decision at stake and what evidence would change it. If there is no material uncertainty, report that and skip the file.

Start with local code, tests, fixtures and pinned versions. Consult primary sources or run a small isolated experiment when needed. Respect project permissions and keep private inputs local. Distinguish observed results from assumptions. Stop once the evidence supports a decision or a specific blocker is clear.

For findings worth retaining, update `research.md`. Use one title per file and repeat the question block as needed. Translate headings to the document language, replace placeholders and omit the open item if resolved.

```markdown
# Research — <Change>

## <Question that affects a decision?>

**Evidence** — <Observation and reproducible check or source>

**Conclusion** — <What follows from the evidence and how it affects the approach>

**Still open** — <Remaining uncertainty and what would resolve it>
```

Replace superseded findings on the same question. Preserve unrelated decisions. Report which part of the plan should change. When invoked independently, leave the plan and code untouched.
