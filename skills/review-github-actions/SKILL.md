---
name: review-github-actions
description: 'Review code changes for GitHub Actions: token permissions, untrusted input and dangerous triggers, script injection, action pinning and supply chain, secrets and OIDC, concurrency and timeouts, caching and path filters, reusable workflows and composite actions. Checks current docs instead of memory. Use when asked to review GitHub Actions in changes, or when dispatched by review-orchestrator.'
argument-hint: 'Optional: commits, range, or files to focus on. Default: all changes not yet on the default branch, including uncommitted work.'
---

# Review: GitHub Actions

Judge whether workflows and actions are secure, reliable, and maintainable: least-privilege tokens, no untrusted input reaching a shell or a privileged checkout, pinned third-party code, jobs that cannot hang or race, and shared logic kept in reusable workflows or composite actions.

GitHub Actions changes often, and memory is often out of date. Verify every claim about syntax, defaults, runner images, or action versions against current sources before you report it.

## Procedure

1. Resolve the scope: follow [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Resolve changes" section). Review only `.github/workflows/**`, `.github/actions/**`, any `action.yml` or `action.yaml`, the `github-actions` entry of `.github/dependabot.yml`, and scripts that a changed workflow step runs with secrets or untrusted input.
2. Check what the repo supports before suggesting anything:
   - Current docs, not memory: if the `github-actions-docs` skill is installed, read its `SKILL.md` and `references/topic-map.md`. Then fetch the matching docs.github.com page for each rule you are unsure of. For an action version, check `https://api.github.com/repos/<owner>/<repo>/releases/latest` (or the `get_latest_release` GitHub MCP tool). When you cannot verify a claim, say "unverified" in the finding. Cite the page you used in the fix line when it is not obvious.
   - Runners and versions: the runner labels in use (GitHub-hosted, larger, or self-hosted), and the major versions of the actions already used elsewhere in the repo. Prefer the repo's existing version of an action over a different one, unless that version is deprecated.
   - Config: repo or org defaults the workflow relies on (default `GITHUB_TOKEN` permissions, environments with protection rules, required reviewers). When unknown, do not assume permissive defaults are safe.
   - Lint: whether actionlint, zizmor, or a Dependabot `github-actions` ecosystem entry runs in CI. Do not duplicate what they enforce. When none runs, check pinning and expressions yourself.
3. Review the changes against the checklist, following [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md) ("Stay in your domain" section).
4. Report:
   - Dispatched by `review-orchestrator`: follow the "Findings format" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md).
   - Run directly by the user: follow the "User report" section of [../review-orchestrator/references/review-skill.md](../review-orchestrator/references/review-skill.md), with `github-actions` as the domain.

## Severity guide

- **P1:** security holes or broken pipelines. E.g. `pull_request_target` or `workflow_run` that checks out or runs the PR head code; `${{ github.event.* }}`, `github.head_ref`, or step outputs from untrusted input inside `run:` or `actions/github-script` `script:`; secrets echoed to logs, written to `GITHUB_ENV`, `GITHUB_OUTPUT`, or artifacts, or passed to forks; a third-party action pinned to a mutable tag or branch in a job that has secrets, write permissions, or `id-token: write`; `permissions: write-all`, or no `permissions` block on a workflow that runs on untrusted triggers; long-lived cloud keys where OIDC is available; deprecated `set-env`, `add-path`, `set-output`, or `save-state` commands; a deprecated or removed action major version or runner image; a syntax or expression error that stops the workflow.
- **P2:** works, but is fragile or wasteful. E.g. no `concurrency` group on deploys or on PR workflows that should cancel old runs; no `timeout-minutes` on long jobs; `if: always()` where `!cancelled()` fits; dependency installs without cache, or a cache key that never invalidates; no `paths` or `paths-ignore` filter on an expensive workflow; the same steps copied across workflows instead of a reusable workflow or composite action; `actions/checkout` keeping `persist-credentials` when later steps do not push; secrets passed with `secrets: inherit` to a workflow that needs only one; matrix `fail-fast` defaults that hide failures.
- **P3:** polish. E.g. a missing `name:` on a job or step that appears in the UI, an unpinned `ubuntu-latest` where the repo pins versions elsewhere, inline shell that would read better as a script file, unused `env` or `inputs`, missing `description` on `workflow_call` or `workflow_dispatch` inputs.

## Checklist

**Permissions and tokens**
- `permissions` is set at workflow or job level, starts from `contents: read`, and adds only the scopes each job needs.
- `id-token: write` appears only on jobs that use OIDC. Cloud access uses OIDC with a scoped trust policy instead of stored keys.
- Jobs that deploy or publish use an `environment` with protection rules where the repo has them.
- `actions/checkout` sets `persist-credentials: false` when later steps do not need the token.

**Untrusted input and triggers**
- Values an outside user controls (PR title, body, branch name, commit message, issue and comment text, `github.head_ref`, artifacts from untrusted runs) reach shells only through `env:` variables, quoted in the script. They never appear as `${{ }}` inside `run:` or `script:`.
- `pull_request_target`, `workflow_run`, and `issue_comment` workflows do not check out or build PR head code with secrets or write permissions. Gating on labels or author association is checked against the docs.
- Artifacts and caches from untrusted runs are treated as untrusted input.
- Self-hosted runners do not run untrusted PR code.

**Supply chain and secrets**
- Third-party actions are pinned to a full commit SHA, with the version in a trailing comment. First-party `actions/*` follow the repo's existing pinning style.
- Action versions are current and not deprecated (verified, see step 2). New actions come from trusted publishers or are replaced by a few lines of shell.
- Secrets are passed to the steps that need them through `env` or `with`, never printed, and masked with `::add-mask::` when derived at runtime.
- Reusable workflows receive only the named secrets they need.

**Reliability**
- `concurrency` groups prevent overlapping deploys and cancel stale PR runs where that is safe (`cancel-in-progress` is not used for deploys that must finish).
- Jobs have `timeout-minutes`. Status conditions use `success()`, `failure()`, or `!cancelled()` on purpose.
- `needs`, outputs, and conditional jobs line up: every referenced output exists, and skipped jobs do not break dependents.
- Step outputs use `$GITHUB_OUTPUT`, multiline values use a delimiter, and shell steps fail fast (`bash` default `-e`, or `set -euo pipefail` in custom shells).

**Performance**
- Dependency and build caches use keys based on lockfile hashes, with sensible `restore-keys`, or the cache input of the setup action.
- `paths`, `paths-ignore`, and branch filters keep expensive workflows from running on unrelated changes. Required checks still report when filtered.
- Matrices cover only the combinations that add signal.

**Maintainability**
- Logic repeated across workflows lives in a reusable workflow (`workflow_call`) or a composite action in `.github/actions/`, with typed and described inputs.
- Runner labels, Node and tool versions match the rest of the repo or a single source (for example `.nvmrc`).
- Workflow and job names describe what runs. Long inline scripts move to files.

## Out of scope

- Logic inside scripts the workflow calls (Node, Bash, Python), other than how secrets and untrusted input reach them → `review-clean-code`, `review-javascript`, and `review-typescript`.
- Webpack and app build config the workflow invokes → `review-webpack`.
- Contentful migrations, cache purges, or content syncs the workflow triggers: the Contentful logic itself → `review-contentful`. How the workflow passes tokens and input stays here.
- Anything a configured linter or formatter (actionlint, zizmor, Prettier) already enforces.

## Authoritative sources

Use only when unsure whether a rule applies:

- Secure use reference (untrusted input, pinning, tokens): https://docs.github.com/en/actions/reference/security/secure-use
- Workflow syntax: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
- Reusable workflows: https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows
- OpenID Connect: https://docs.github.com/en/actions/concepts/security/openid-connect
