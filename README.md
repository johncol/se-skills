# se-skills

My software engineering skills for [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli).

Copilot reads them straight from this folder, so there is no install or sync step.

## Set up a new machine

1. Clone the repo:

   ```sh
   git clone git@github-personal.com:johncol/se-skills.git ~/ReposJohn/se-skills
   ```

   `github-personal.com` is an SSH host alias in `~/.ssh/config`. Without it, use `github.com`.

2. Register the folder:

   ```sh
   copilot skill add ~/ReposJohn/se-skills/skills
   ```

3. Optional, used by `review-github-actions`:

   ```sh
   npx skills@latest add xixu-me/skills --skill github-actions-docs -g -a github-copilot
   ```

## Add or change a skill

Create or edit `skills/<name>/SKILL.md`, then start a new Copilot session. See [AGENTS.md](AGENTS.md) for the rules.

Don't `npx skills add` this repo: it makes a copy that drifts.
