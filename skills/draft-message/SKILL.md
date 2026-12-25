---
name: draft-message
description: "Draft a message in the user's writing style: an email, Zoom/Slack message, PR comment, or similar. Use when asked to draft, write, or reply with a message. Expects a hint of the message type and the audience."
argument-hint: 'Message type (email, Zoom, PR comment...), audience (non-technical, mid-technical, fully technical), and what to say'
---

# Draft a message

Write a message for the user to send. Follow the `/writing-style` skill for tone and mechanics; this skill adds what is specific to messages.

## Inputs

- **Type**: email, Zoom/chat message, PR comment, or other.
- **Audience**, which sets the technical depth:
  - **Non-technical** (PO, SEO, business stakeholders): plain language, no code or internal terms. Say what it means for them: impact, decision needed, timing.
  - **Mid-technical** (eng manager, QA): light technical detail. Focus on scope, risk, status, and what to verify.
  - **Fully technical** (devs, engineers): precise terms, file/function names, links. No need to explain basics.
- **Content**: what the user wants to say or ask. Use pasted context (thread, diff, ticket) when given.

## Goal

The reader understands the message in one pass and knows what, if anything, to do.

- If asking a question, make it unmistakable: one explicit question, with the options or the deadline if relevant.
- One topic per message. Split unrelated asks.
- Name the owner and the date when an action is expected.

## Format by type

- **Email**: short subject that states the topic or ask. Brief greeting, body, short sign-off. Bullets only for lists of items or options.
- **Zoom/chat**: very short, conversational, no subject or formal greeting. One or two short paragraphs max.
- **PR comment**: direct and specific. Reference the file/line or behavior. Suggest a change or ask the question in the first sentence. No greeting.

## Ask before drafting

Ask with the `ask_user` tool only when a missing detail would leave the message ambiguous, for example:

- who the audience is, or what they already know,
- the ask, the decision needed, or the deadline,
- which of several options the user prefers.

Put all the questions in one form.

## Output

- Give the draft only, ready to copy. For email, include the subject line.
- Add a one-line note after the draft only if you assumed something the user should check.
- Never send the message unless asked.
