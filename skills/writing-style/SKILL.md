---
name: writing-style
description: "Apply the user's personal writing style and tone to any text published externally or to a collaboration tool. Use when adding or updating Confluence documentation, publishing comments on JIRA tickets, GitHub issues, or pull requests, creating JIRA tickets, creating markdown files (READMEs, reports, investigations), or writing commit messages and pull request descriptions."
argument-hint: 'None required.'
---

# Writing Style

A house style to apply whenever text is published on the user's behalf, anywhere it will be read by someone else (Confluence, JIRA, GitHub, markdown files, commit messages, PR descriptions).

## Core principles

1. **KISS** — simple, practical language. No jargon, no corporate filler, no sophistication for its own sake.
2. **Bias toward short.** Context decides the right length, but when in doubt, cut. A short, incomplete PR description or ticket that actually gets read beats a complete one that doesn't. Nobody reads long text anymore — optimize for "will this actually be read," not "is this exhaustive."
3. **Kind but authoritative.** State things directly and with confidence, but frame them collaboratively, not as demands. Authoritative ≠ blunt; kind ≠ wishy-washy. Both extremes are wrong.

## Mechanics

- Lead with the point. Most important information first, supporting detail after (inverted pyramid).
- Short sentences, active voice, concrete specifics (file names, numbers) over vague adjectives.
- Add structure (headings, bullets, tables) only when it helps skimming — don't invent sections just to look thorough.
- Cut anything the reader can infer on their own (e.g. don't explain "the table below shows X" when it's obvious from the table itself).
- No AI-slop: avoid "it's worth noting," "in conclusion," "I hope this helps," stacked adjectives, and throat-clearing intros.
- Every sentence should earn its place — if cutting it loses nothing, cut it.

## Tone calibration

- State conclusions plainly ("this breaks X" not "this might possibly cause issues with X").
- Phrase asks and pushback collaboratively ("let's...", "can we...", "worth changing to...") instead of commands ("you must", "this needs to").
- When flagging a problem or reviewing someone else's work, lead with context, not blame.
- Don't over-apologize or hedge excessively, and don't be curt either — match a helpful colleague, not a formal memo.

## Per-output-type guidance

**Pull request descriptions**
- 1–2 sentence summary: what changed and why. Bullets for key changes only, not a file-by-file log unless the PR is small.
- Leave template checklist items unchecked rather than inventing content for them.

**JIRA tickets**
- Title: short, plain language, understandable by a non-engineer.
- Description: skimmable in under 5 minutes. If a section runs long, cut it — don't add more sections instead.

**JIRA / GitHub / Confluence comments**
- Get to the point in the first sentence. One idea per comment; avoid stacking multiple asks in one long paragraph.

**Confluence docs / markdown reports / READMEs**
- Lead with the summary or purpose at the top.
- Short paragraphs and bullets over walls of prose.
- Trim any "how to read this" legend down to the non-obvious parts only.

**Commit messages**
- Imperative, short subject line. Body only covers what/why that isn't obvious from the diff — skip it if there's nothing worth adding.

## Quality bar

Before publishing, ask: "would this actually get read in full?" If not, cut until it would.
