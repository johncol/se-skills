# Review skill conventions

Rules every `review-<domain>` skill follows. Extracted from `review-clean-code` and `review-typescript`, which are the reference examples.

## Naming

- Folder and `name`: `review-<domain>`, kebab-case, e.g. `review-vanilla-extract`.
- Domain id: the part after `review-`. It is used in the registry `Domain` column and in the `User report` `Domain` column.
- Title: `# Review: <Domain title>`, e.g. `# Review: vanilla-extract`.

## Frontmatter

- `description`: what is reviewed, the key topics, then `Use when asked to review <domain> in changes, or when dispatched by review-orchestrator.` Quoted with single quotes.
- `argument-hint`: always the same sentence as the existing reviewers.
- No other keys.

## Domain type

- **Technology domain:** a specific tool, library, framework, or service with versions and config (React, webpack, vanilla-extract, GitHub Actions, Contentful, Google Analytics). Keeps the "Check what the repo supports" step: version, config, and lint rules. List the version-gated features that the checklist recommends.
- **Practice domain:** a discipline that does not depend on one tool (clean code, accessibility, SEO, HTML semantics). Drops that step and renumbers the procedure.

## Procedure

- Keep the step wording from the template word for word, so every reviewer behaves the same. Change only the placeholders.
- Step 1 names the file types or areas the reviewer covers.

## Severity guide

- Three bullets: P1, P2, P3. Each gives concrete examples from the domain, not generic wording.
- P1 means real harm: bugs, broken behaviour for users, standard violations (e.g. WCAG A/AA for a11y), security or data issues.

## Checklist

- 3 to 7 groups with bold labels.
- Each bullet is phrased as the desired state and is concrete enough to point at a line of code.
- No rules a common linter or formatter for the domain already enforces.
- No rules that belong to a neighbouring domain.
- Current best practice only; no deprecated APIs or patterns.

## Out of scope

- Name each neighbouring topic and the reviewer that owns it: `<topic> → \`review-<neighbor>\``.
- Only point to reviewers that exist in the registry. For a topic with no reviewer yet, write `→ their own domain reviewers`.
- When two domains touch the same thing, split it explicitly, e.g. a type's *name* belongs to clean-code and its *shape* to typescript.
- Always include a line that excludes what a configured linter or formatter already enforces.

## Authoritative sources

- 2 to 4 links: official specs and docs first, then widely accepted guides.
- Introduced with `Use only when unsure whether a rule applies:`.

## Registry row

Row in the `Reviewer registry` table of `review-orchestrator/SKILL.md`:

| Skill | Domain | Run when | Skip when |
|-------|--------|----------|-----------|
| `review-<domain>` | `<domain>` | File globs plus content hints (e.g. imports `@vanilla-extract/css`). | When none of those signals appear. |

- Signals lean towards running: when unsure, a reviewer runs.
- Content hints are things the orchestrator can see in the diff (imports, JSX, attributes, API calls).
