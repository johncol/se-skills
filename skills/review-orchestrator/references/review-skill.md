# Review skill contract

Shared rules for every `review-<domain>` skill and for `review-orchestrator`. Each section is referenced by name from those skills.

## Resolve changes

If the orchestrator passed you a scope (file list and diff command), use it as-is and skip this section.

Otherwise, resolve the scope yourself:

1. **User-specified scope wins.** If the user named commits, a range, a branch, or files, review only that:
   - One commit: `git --no-pager show <sha>`
   - A range: `git --no-pager diff <from>..<to>`
   - Files: `git --no-pager diff <base> -- <files>` (with `<base>` resolved as in step 2)
2. **Default scope** is everything not yet on the default branch:
   - Find the default branch: `git symbolic-ref --short refs/remotes/origin/HEAD` (strip `origin/`). Fall back to `develop`, then `main`.
   - Find the base: `git merge-base HEAD origin/<default>` (fall back to the local branch if there is no remote).
   - Committed + staged + unstaged changes: `git --no-pager diff <base>`
   - Untracked files: `git ls-files --others --exclude-standard`. Read them in full; they are all new code.
3. List the changed files with `git --no-pager diff --name-status <base>` plus the untracked files.
4. If the scope is empty, say so and stop.

## Stay in your domain

- Review only your domain. Your skill's `Out of scope` section names the neighbouring domains; leave those issues to their reviewers, even if you notice them.
- Flag only issues the change introduces or makes worse. Read surrounding code for context, but do not flag pre-existing issues in untouched lines.
- Read repo guidance before judging: `AGENTS.md`, `.github/copilot-instructions.md`, `.github/instructions/*.md`, and lint/formatter configs. Repo conventions override general best practice.
- Do not flag what a linter or formatter configured in the repo already enforces.
- Only flag real problems you can point to in the code. No hypothetical or speculative findings.
- If you are unsure whether a rule applies, check an authoritative source from your skill before flagging it. If still unsure, leave it out.
- Never edit files. You are read-only.

## Findings format

Use this format when returning findings to `review-orchestrator` (agent-to-agent). Plain text, no headings, no intro, no summary.

Severity (use your skill's `Severity guide` for what each level means in your domain):

- **P1** — must fix: bugs, broken contracts, violations of the domain's standard, or issues that will cause real harm.
- **P2** — should fix: maintainability or best-practice issues with clear benefit.
- **P3** — nit: minor polish; optional.

One block per finding, separated by a line with `---`:

```text
severity: P1 | P2 | P3
location: <path>:<line>[, <path>:<line> ...]
rule: <short-kebab-case-id>
problem: <one sentence: what is wrong and why it matters>
fix: <one short sentence: the concrete change; inline code only for a name or expression>
detail: <optional: a longer snippet or explanation, only when the fix needs it>
```

- Group repeats of the same rule into one finding and list every location.
- No cap on the number of findings.
- Paths are repo-relative.
- If there is nothing to report, return exactly `NO_FINDINGS`.

## User report

Use this format when showing findings to the user, both from `review-orchestrator` and from a review skill run on its own. Follow the `/writing-style` skill.

1. One line with the scope reviewed (base, range, or files) and the number of findings per severity.
2. A table, sorted P1 → P2 → P3, then by file. Print it in full, every time, even for a single finding:

   | # | Pri | File:line | Domain | Description | Suggested fix |
   |---|-----|-----------|--------|-------------|---------------|

   Map `severity`→Pri, `location`→File:line, `problem`→Description, `fix`→Suggested fix. Keep cells short. Do not print `detail`; keep it for the fix step.

3. One line under the table saying which findings fixing would cover by default (every P1 and P2).
4. If there are no findings, say so in one line.
