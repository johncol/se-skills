---
name: review-{{domain}}
description: 'Review code changes for {{domain summary}}: {{key topics, comma-separated}}. Use when asked to review {{domain title}} in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: {{Domain title}}

Judge whether {{what this reviewer judges}}. Good {{domain}} code {{what good looks like, in one sentence}}.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at {{file types or areas this domain covers}}.
2. **Check what the repo uses** before suggesting anything:
   - Versions: {{packages to check, and the version gates of features the checklist recommends}}.
   - Config: {{config files, options, and existing helpers that change what is valid or recommended}}.
   - Lint: {{lint plugins or checks that may already cover the checklist}}.
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** {{what must be fixed in this domain}}. E.g. {{4 to 8 examples, separated by semicolons}}.
- **P2:** {{what should be fixed}}. E.g. {{4 to 8 examples}}.
- **P3:** {{polish}}. E.g. {{2 to 5 examples}}.

## Checklist

**{{Group 1}}**
- {{Rule, phrased as the desired state, concrete enough to point at a line}}

**{{Group 2}}**
- {{...}}

## Out of scope

- {{An area that is clearly not this domain, or that cannot be judged from code}}.

## Authoritative sources

Use only when unsure whether a rule applies:

- {{Source name}}: {{URL}}
