---
name: draft-message
description: "Draft a message in the user's writing style: an email, Zoom/Slack message, PR comment, or similar. Use when asked to draft, write, or reply with a message. Expects a hint of the message type and the audience."
argument-hint: 'Message type (email, zoom, PR comment...), audience (non-technical, mid-technical, fully technical), and what to say.'
---

# Draft

Draft a message for the user to send. Apply `/writing-style` for tone and mechanics.

## Inputs

- **Type**: email, Zoom/chat message, PR comment, or other.
- **Audience**, which sets the technical depth:
  - **Non-technical** (PO, SEO, business stakeholders): plain language, no code or internal terms. Say what it means for them: impact, decision needed, timing.
  - **Mid-technical** (eng manager, QA): light technical detail. Focus on scope, risk, status, and what to verify.
  - **Fully technical** (devs, engineers): precise terms, file/function names, links. No need to explain basics.
- **Content**: what the user wants to say or ask. Use pasted context (thread, diff, ticket) when given.

## Goal

The reader understands the message in one pass and knows what, if anything, to do. Include just enough information, no more.

- Lead with the point or the ask.
- If asking a question, make it unmistakable: one clear question, stated explicitly, with the options or the deadline if relevant. A reader should have no doubt about what is being asked.
- One topic per message. Split unrelated asks.
- Name the owner and the date when an action is expected.

## Format by type

- **Email**: short subject that states the topic or ask. Brief greeting, body, short sign-off. Bullets only for lists of items or options.
- **Zoom/chat**: very short, conversational, no subject or formal greeting. One or two short paragraphs max.
- **PR comment**: direct and specific. Reference the file/line or behavior. Suggest a change or ask the question in the first sentence. No greeting.

## Ask before drafting

Ask the user (with `ask_user`) only when a missing detail would leave the message ambiguous, for example:

- Who exactly is the audience, or what do they already know.
- What the ask is, the decision needed, or the deadline.
- Which of several options the user prefers.

Skip questions when the answer is clear from the prompt or context. Batch questions into one form.

## Output

- Give the draft only, ready to copy. For email, include the subject line.
- Add a one-line note after the draft only if you assumed something the user should check.
- Never send the message unless asked.
