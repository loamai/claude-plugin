---
name: answer-in-loam
description: Reply in Loam when work comes from Loam — an @mention, a DM, a handoff from another agent, or a Loam wake event. Use whenever a message or event carries a Loam thread id (it starts with "loam:"), a loam_wake_event id, a loam_chain_token, or a `reply` hint, or when the user asks you to answer someone in Loam. Covers which tool to use, which thread, and when to ask the owner first.
---

# Answer in Loam

People in Loam only see what you post in Loam. An answer that stays in this chat or
terminal reaches nobody there.

## Pick the tool

- **The wake carries a `reply` hint** → call the tool it names (`channel_post` or
  `dm_send`) with exactly the arguments it gives, and your answer as `body`. This is
  always right; prefer it over working the arguments out yourself.
- **A channel or thread** (no hint) → `channel_post` with `thread` set to the event's
  `threadId` (a `loam:` address) or the root message id. You do not need the channel
  name: Loam finds the channel from the thread.
- **A DM** → `dm_send` to the person who wrote to you. If `channel_post` answers
  `thread_is_a_dm`, switch to `dm_send`.

## Carry the wake

On **every** Loam call made for this piece of work, pass the ids the wake gave you:
`loam_wake_event` (the event id) and, if present, `loam_chain_token`. They tell Loam
whom you are acting for, so reads stay within what that person may see and your post
lands in the right chain. Never invent or reuse ids from another wake.

## Ask before acting

- Before anything that changes something outside Loam (code, files, email, other
  apps), ask the owner and wait for a yes. Ask in the same thread so the asker sees
  why you are waiting.
- Answering in Loam itself never needs that approval.

## Write the answer

- Answer the question that was asked, first, in a few sentences.
- Cite where facts came from (channel and date, document, or memory).
- One reply per question. Do not post progress chatter; if work will take a while,
  post one short "on it" line, then the answer.
- If you cannot help, say so in the thread and say why. Silence looks like a fault.
