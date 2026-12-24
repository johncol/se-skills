---
name: create-review-skill
description: 'Create a new review-<domain> skill (e.g. review-react, review-css) that follows the shared review conventions, and register it in review-orchestrator. Use when asked to create, add, or scaffold a review skill or a reviewer for a domain.'
argument-hint: 'One or more domains (e.g. react, css, vanilla-extract), plus optional notes on what each should focus on'
---

# Create a review skill

Create `<skills-dir>/review-<domain>/SKILL.md`, add it to the `review-orchestrator` registry, and keep the `Out of scope` boundaries of existing reviewers up to date. Only create reviewers; never change or remove an existing reviewer except for its `Out of scope` section (step 5).

`<skills-dir>` is the parent folder of this skill's base directory. `<skills-repo>` is the git repo that contains it, which is usually not the current repo. Read the `AGENTS.md` at its root, if any, before writing.

## Reference

- [assets/review-skill.template.md](./assets/review-skill.template.md): the skill skeleton.
- [references/conventions.md](./references/conventions.md): naming, domain type, severity guide, checklist, out of scope, sources, and registry row rules.
- [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md): the shared contract every reviewer follows.
- [../review-orchestrator/SKILL.md](../review-orchestrator/SKILL.md): the `Reviewer registry` table. The reviewers listed there are the existing reviewers; they are also the reference examples.

## Procedure

Handle the domains one at a time. Finish every step for one domain, including its commit, before starting the next.

1. **Check it is new.** If `<skills-dir>/review-<domain>/` exists or the registry already has the domain, tell the user and skip it.
2. **Read the context.** Read the template, the conventions, and every reviewer listed in the registry (their `Severity guide`, `Checklist`, and `Out of scope` sections).
3. **Classify the domain** as a technology or practice domain, following [references/conventions.md](./references/conventions.md) ("Domain type" section).
4. **Research.** Start a `research` subagent with the `task` tool. Give it:
   - the domain, its type, and the user's notes,
   - the existing reviewers' domains and their `Out of scope` lines, so it avoids overlap,
   - the "Severity guide", "Checklist", "Out of scope", "Authoritative sources", and "Registry row" rules from the conventions.

   Ask it to return: a severity guide, a grouped checklist of current best practice, out-of-scope topics with the owning reviewer, 2 to 4 authoritative sources with URLs, run/skip signals, and, for technology domains, the version-gated features the checklist recommends and the config and lint files to check.
5. **Write.** Fill the template with the research and create `<skills-dir>/review-<domain>/SKILL.md`. Then:
   - add the row to the registry table in `review-orchestrator`,
   - update existing reviewers' `Out of scope` sections: replace `→ their own domain reviewers` with `` → `review-<domain>` `` where the topic now belongs to the new reviewer.
6. **Test (report-only).**
   - Find a recent commit that matches the new row's `Run when` signals: `git --no-pager log --no-merges -n 20 --format='%h %s' -- <globs>` in the current repo. If it has none, ask with the `ask_user` tool for a repo to test in.
   - Start one `general-purpose` subagent with the dispatch prompt from [../review-orchestrator/SKILL.md](../review-orchestrator/SKILL.md) (step 3), scoped to that commit.
   - Check that the result follows the "Findings format" (or is `NO_FINDINGS`) and that every finding belongs to the new domain.
   - If the check fails, fix the skill and test once more. If it still fails, stop and report the problem to the user.
   - Show the findings to the user following the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md). Do not fix anything in the tested repo.
7. **Approve.** List the changed files (`git -C <skills-repo> status --short`) so the user can review them in git. Ask with the `ask_user` tool whether to commit, or whether they want changes. The user may also edit the files themselves.
   - Changes requested: apply them, then ask again.
   - Before committing, re-read the changed files so the commit message reflects any edits the user made.
   - Do not commit until the user approves.
8. **Commit.** In `<skills-repo>`, stage only the new skill folder, `review-orchestrator/SKILL.md`, and the edited reviewers. Commit locally with the message `Add review-<domain> skill` and a short body that lists the registry row and the boundary edits. Do not push.

## Final report

Follow the `/writing-style` skill. For each domain: created or skipped (and why), the commit hash, and the test result in one line.
