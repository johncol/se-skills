---
name: review-github-actions
description: 'Review code changes for GitHub Actions: token permissions, untrusted input and dangerous triggers, script injection, action pinning and supply chain, secrets and OIDC, concurrency and timeouts, caching and path filters, runner and Node deprecations, reusable workflows and composite actions. Checks current docs instead of memory. Use when asked to review GitHub Actions in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: GitHub Actions

Judge whether workflows and actions are secure, reliable, and maintainable. Good workflows use least-privilege tokens, keep untrusted input away from shells and secrets, pin third-party code, cannot hang or race, and share repeated logic.

GitHub Actions changes often, and memory is often out of date. Check claims about syntax, defaults, runner images, and action versions against current docs before you report them.

## Procedure

Follow the [review contract](../review-orchestrator/references/review-skill.md). The quoted section names below are in that file.

1. **Resolve the scope** ("Resolve changes"). Look at `.github/workflows/**`, `.github/actions/**`, any `action.yml` or `action.yaml`, `.github/dependabot.yml`, and scripts that a changed workflow step runs.
2. **Check what the repo uses** before suggesting anything:
   - Docs: if the `github-actions-docs` skill is installed, read its `SKILL.md` and `references/topic-map.md`, then fetch the matching docs.github.com page for each rule you are unsure of. Name the page in the finding's `detail` when the rule is not obvious.
   - Versions: the action versions and runner labels already used in the repo; prefer them unless they are deprecated. For the latest release, run `gh api repos/<owner>/<repo>/releases/latest`. Known cut-offs:
     - runners dropped Node 20 in September 2026 and run `node20` actions on Node 24, which can break them; use releases built for Node 24.
     - `actions/upload-artifact` and `download-artifact` v3, and `actions/cache` v1 and v2, are shut down.
     - `ubuntu-22.04` runners stop working in April 2027.
   - Config: repo or org defaults the workflow relies on (token permissions, environments, required reviewers, enforced SHA pinning). When unknown, do not assume they are safe.
   - Lint: whether actionlint or zizmor runs in CI, and whether Dependabot or Renovate updates actions.
3. **Review** the changes against the checklist ("Review rules").
4. **Report** in the "Findings format" when dispatched by `review-orchestrator`, or as the "User report" when run directly by the user.

## Severity guide

- **P1:** security holes or broken pipelines. E.g. `pull_request_target` that runs code from the pull request; `${{ github.event.* }}` with user-controlled text inside `run:`; a secret printed or written to an artifact; a third-party action on a mutable tag in a job with secrets or write access; `permissions: write-all`; long-lived cloud keys where OIDC is available; a removed action version, runner image, or command; a syntax error that stops the workflow.
- **P2:** works, but is fragile or wasteful. E.g. no `concurrency` group on deploys; no `timeout-minutes`; `if: always()` where `!cancelled()` fits; installs with no cache; no path filter on an expensive workflow; steps copied across workflows; `secrets: inherit` for a workflow that needs one secret; `persist-credentials` left on when nothing pushes.
- **P3:** polish. E.g. a missing `name` on a step that shows in the UI; long inline shell that would read better as a script; an unused input; an input with no `description`.

## Checklist

**Permissions and tokens**
- `permissions` is set at workflow or job level, starts from `contents: read`, and adds only the scopes each job needs.
- `id-token: write` appears only on jobs that use OIDC. Cloud access uses OIDC, not stored keys.
- OIDC trust policies match a specific repo and branch or environment. Repos created, renamed, or transferred after July 15, 2026 use a `sub` format with owner and repo ids, so policies written for the old format do not match.
- Jobs that deploy or publish use an `environment` with protection rules where the repo has them. For pull request events, branch rules are checked against the ref the workflow runs on, not the pull request's branch.
- `actions/checkout` sets `persist-credentials: false` when later steps do not need the token.

**Untrusted input and triggers**
- Values an outside user controls (titles, bodies, comments, branch names, commit messages, `github.head_ref`) reach shells only through `env:` variables, quoted in the script. They never appear as `${{ }}` inside `run:` or `github-script`.
- `pull_request_target`, `workflow_run`, and `issue_comment` workflows never check out, build, or run pull request code with secrets or write access. Look for `allow-unsafe-pr-checkout`, `ref:` set to the pull request head, `gh pr checkout`, and `git fetch` of a pull request ref.
- Artifacts and caches from untrusted runs are treated as untrusted. Privileged triggers share the default branch's cache, so they do not run code that could poison it.
- Untrusted values are not written to `$GITHUB_ENV` or `$GITHUB_PATH`.
- Self-hosted runners do not run code from public forks, and are ephemeral where possible.

**Supply chain and secrets**
- Third-party actions, reusable workflows, and container images are pinned to a full commit SHA or digest, with the version in a comment. `actions/*` follow the org policy or the repo's style.
- Something keeps the pins current (Dependabot or Renovate).
- Actions are supported releases (see step 2). New ones come from trusted publishers, or are replaced by a few lines of shell.
- Secrets go only to the steps that need them, are never printed, and are masked with `::add-mask::` when derived at runtime. JSON or YAML blobs are not stored as one secret, because redaction fails.
- Reusable workflows receive only the named secrets they need.
- Installs use the lockfile (`npm ci` or similar), and tools are not piped from a URL into a shell without a checksum.
- `CODEOWNERS` covers `.github/workflows/` where the repo uses it.

**Reliability**
- `concurrency` groups prevent overlapping deploys and cancel stale pull request runs. Deploys use `cancel-in-progress: false`. By default a newer pending run replaces the older one; `queue: max` keeps them all.
- Jobs have `timeout-minutes`. Conditions use `success()`, `failure()`, or `!cancelled()` on purpose.
- `needs`, outputs, and conditional jobs line up: every referenced output exists, and a skipped job does not break its dependents or a required check.
- Step outputs use `$GITHUB_OUTPUT`, not the deprecated `set-output` or `save-state` commands. Multiline values use a random delimiter.
- Shell steps fail fast. `shell: bash` turns on `pipefail`; the default shell does not.
- Matrix `fail-fast` is set on purpose.
- Scheduled workflows allow for delays and set `timezone` when local time matters.

**Performance**
- Dependency and build caches use keys based on lockfile hashes, or the cache input of the setup action.
- `paths` and branch filters keep expensive workflows from running on unrelated changes. A required check still reports when its workflow is filtered out.
- Matrices cover only the combinations that add signal. Checkout is shallow unless history is needed. Artifacts have a sensible `retention-days`.

**Maintainability**
- Logic repeated across workflows lives in a reusable workflow or a composite action, with typed and described inputs. Repeated config within a file can use YAML anchors.
- Runner labels and tool versions match the rest of the repo or come from one file (e.g. `.nvmrc`).
- Workflow, job, and step names say what runs. Long inline scripts move to files.

## Out of scope

- App logic in scripts the workflow calls, except how secrets and untrusted input reach them.

## Authoritative sources

Use only when unsure whether a rule applies:

- Secure use reference: https://docs.github.com/en/actions/reference/security/secure-use
- Securely using `pull_request_target`: https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target
- Workflow syntax: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
- OpenID Connect: https://docs.github.com/en/actions/concepts/security/openid-connect
- Changelog (deprecations and new features): https://github.blog/changelog/label/actions/
