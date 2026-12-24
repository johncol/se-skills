---
name: review-{{domain}}
description: 'Review code changes for {{domain summary}}: {{key topics, comma-separated}}. Use when asked to review {{domain title}} in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: {{Domain title}}

{{One or two sentences: what this reviewer judges and what good looks like in this domain.}}

## Procedure

1. Resolve the scope: follow [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Resolve changes" section). Review only {{file types or areas this domain covers}}.
<!-- technology domains only: keep this step; delete it for practice domains and renumber -->
2. Check what the repo supports before suggesting anything:
   - {{Technology}} version: the `{{package}}` version in the nearest `package.json` or lockfile. Never suggest features the version does not support (e.g. {{feature}} needs {{version}}+).
   - Config: {{config files and the options that change what is valid or recommended}}.
   - Lint: which {{lint plugin}} rules are already enforced. Do not duplicate them.
<!-- end technology-only step -->
3. Review the changes against the checklist, following [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Stay in your domain" section).
4. Report:
   - Dispatched by `review-orchestrator`: follow the "Findings format" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md).
   - Run directly by the user: follow the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md), with `{{domain}}` as the domain.

## Severity guide

- **P1:** {{what must be fixed in this domain}}
- **P2:** {{what should be fixed}}
- **P3:** {{polish}}

## Checklist

**{{Group 1}}**
- {{Rule, phrased as the desired state, concrete enough to point at a line}}

**{{Group 2}}**
- {{...}}

## Out of scope

- {{Neighbor topic}} → `review-{{neighbor}}`.
- Anything a configured linter or formatter already enforces.

## Authoritative sources

Use only when unsure whether a rule applies:

- {{Source name}}: {{URL}}
