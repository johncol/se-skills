## se-skills

Software engineering skills. Current setup for GH copilot only.

#### Set up a new machine

1. Clone the repo:

   ```sh
   git clone git@github.com:johncol/se-skills.git REPOS_FOLDER/se-skills
   ```

2. Register the folder:

   ```sh
   copilot skill add REPOS_FOLDER/se-skills/skills
   ```

3. Optional, used by `review-github-actions`:

   ```sh
   npx skills@latest add xixu-me/skills --skill github-actions-docs -g -a github-copilot
   ```

#### Add or change a skill

Create or edit `skills/<name>/SKILL.md`, then start a new Copilot session. See [AGENTS.md](AGENTS.md) for the rules.

Don't `npx skills add` this repo: it makes a copy that drifts.
