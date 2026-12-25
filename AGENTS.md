## se-skills

Personal software engineering skills, meant to work in any repo and at any company.

#### Rules for editing skills

- One folder per skill: `skills/<name>/SKILL.md`. The folder name matches the `name` field.
- No company, repo, or project details: no internal names, paths, URLs, or domain terms. Tool and technology names are fine.
- Company or repo specifics go in a separate local skill outside this repo.
- No absolute paths. Link files with relative paths. To reach another skill's folder at runtime, start from the current skill's base directory.
- Refer to other skills by name. Skills outside this repo are optional: the skill must still work without them.
- Same shape for every skill (`review-*` skills use [their own](skills/create-review-skill/references/conventions.md)):
  - `description` says what the skill does, then "Use when ...". Add `argument-hint` only if the skill takes input.
  - A `#` title, a one or two sentence intro, then short sections with sentence-case headings. If the skill reports back, the last section is `## Report`.
- References between skills go one way, with no loops. `coding-conventions` and `writing-style` refer to no other skill.
- A skill doesn't check who called it. The caller passes its extra rules in the request, and the skill says that the request wins. The one exception is the `review-*` skills, which report in one format to agents and another to users.
- Other skills refer to some headings and step names. Search for them before renaming one.
- All `review-*` skills follow [the shared review contract](skills/review-orchestrator/references/review-skill.md).

#### Git

- Commit only after the user approves the changes.
