---
name: capture-decision
description: Record a team decision in Loam so future answers surface it, and optionally announce it in a Loam channel. Use when the user says "record this decision", "commit this as a decision", "log that we decided X", "capture the decision" or "formalise what we just agreed". Not for decisions merely discussed in passing, and not for plain facts (use memory_create for those).
---

# Capture a decision

## Steps

1. **Write the decision as one self-contained sentence**: who decided what, with no
   pronouns and no "this" or "it". Example: "Loam lists its Claude plugin in the
   Claude directory on the getloam.co domain before the move to loam.chat."
   Show it to the user and get a yes before writing anything.
2. **Find the evidence.** Call `knowledge_search` for the discussion that led to the
   decision. Keep the ids of the memories that support it.
3. **Commit it.** Call `decision_commit` with `content` set to the sentence and
   `evidenceMemoryIds` set to the ids from step 2. The decision is stored as a
   committed decision that later answers show with a [Committed] tag.
   - If `decision_commit` is refused as unavailable or forbidden for this
     connection, fall back to `memory_create` with the same sentence and tell the
     user it was saved as a memory, not a committed decision.
   - If the user is stating a durable fact rather than a decision, use
     `memory_create` instead and say so.
4. **Announce it, only if asked.** If the user names a channel, call `channel_post`
   with a short summary of the decision. Never post without being asked.
5. **Confirm** what was stored, in one line, quoting the sentence.

## Rules

- Never commit a decision the user has not confirmed word for word.
- Never record someone else's decision on their behalf without saying whose it is.
