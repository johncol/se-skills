# Review skill conventions

Rules every `review-<domain>` skill follows. Use `review-typescript` and `review-react` as reference examples.

## Naming

- Folder and `name`: `review-<domain>`, kebab-case, e.g. `review-vanilla-extract`.
- Domain id: the part after `review-`. It is used in the `Domain` column of the user report.
- Title: `# Review: <Domain title>`, with the domain written the way its own docs write it, e.g. `# Review: vanilla-extract`.

## Frontmatter

- `description`: `Review code changes for <domain summary>: <key topics>. Use when asked to review <domain> in changes, or when dispatched by review-orchestrator.` Quoted with single quotes.
- `argument-hint`: always the same sentence as the existing reviewers.
- No other keys.

## Intro

- Two sentences: `Judge whether …`, then what good looks like.

## Procedure

- Keep the step wording from the template word for word, so every reviewer behaves the same. Change only the placeholders.
- Step 2 uses the labels `Versions`, `Config`, and `Lint`, in that order. Drop a label only when the domain has nothing to check there. A domain may add a label of its own.
- Version gates live in step 2, not scattered over the checklist. Give exact versions, and verify each one against a changelog or release notes.
- Shared rules (read-only, linters, generated code, when to leave a finding out) live in the contract. Do not repeat them.

## Severity guide

- Three bullets: P1, P2, P3. Each has a short definition, then `E.g.` and concrete examples from the domain, separated by semicolons.
- 4 to 8 examples for P1 and P2, 2 to 5 for P3. The examples calibrate; they are not a second checklist. Every example has a matching checklist rule.
- P1 means real harm: bugs, broken behaviour for users, standard violations (e.g. WCAG A/AA for a11y), security or data issues.

## Checklist

- 4 to 8 groups with bold labels, 2 to 10 bullets each. Put the groups that catch the most harm first.
- Each bullet is phrased as the desired state and is concrete enough to point at a line of code. Add the reason when it is not obvious.
- One idea per bullet, or a few closely related ones.
- Cover the whole domain, including topics that a neighbouring reviewer may also flag. Overlap is fine; the orchestrator merges duplicates.
- Current best practice only; no deprecated APIs or patterns, except as things to flag.

## Out of scope

- 1 to 4 high-level bullets. List only whole areas that are clearly not this domain, and what cannot be judged from code (e.g. it needs a browser).
- Do not assign topics to other reviewers, and do not split a shared topic between two of them. When in doubt, leave the topic in scope.

## Authoritative sources

- 2 to 5 links: official specs and docs first, then widely accepted guides.
- Introduced with `Use only when unsure whether a rule applies:`.

## Registry row

Row in the `Reviewer registry` table of `review-orchestrator/SKILL.md`:

| Skill | Files | Diff signals | Skip when |
|-------|-------|--------------|-----------|
| `review-<domain>` | Globs or kinds of files. | Strings the orchestrator can see in the diff: imports, JSX, attributes, API calls, config keys. | Only a real exception to the first two columns, or `—`. |

- Signals lean towards running: when unsure, a reviewer runs.
- Do not use `Skip when` to restate that no signal matched.
