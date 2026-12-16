---
name: search-loam
description: Read this skill before the first Loam search tool call (knowledge_search, memory_search, message_search, document_search). Use it whenever the user asks what their team or company decided, discussed, agreed or knows, on any topic, including a product, vendor or tool ("what did we decide about pricing?", "what did we agree with Acme?", "who owns the billing migration?", "what's the latest on the launch?"), or says "search Loam" / "check Loam". It says which Loam tool to call and how to cite each answer. Not for general world knowledge.
---

# Search Loam

Loam is the team's workspace. What it holds is the team's canonical view: check it
before answering from assumptions.

## Steps

1. Call `knowledge_search` with the user's question in plain words. It ranks
   memories, documents and messages together and returns only what the user may see.
2. If the question is about **who said something** or **finding a message**, call
   `message_search` instead (or as well).
3. If the question is about a **decision or prior discussion** and the first search
   is thin, call `memory_search` with filters: a time range for "in May", or a
   `typePrefix` such as `connector_github` or `connector_gmail` for one source.
4. To read more of a hit, use `document_read`, `channel_recent_read` (with
   `parentMessageId` for a thread) or `entity_read`.

## Answer

- Lead with the answer in one or two sentences.
- Cite every claim: channel and date for a message, document title for a document,
  and "from memory" with its date for a memory. Quote short decisions word for word.
- Mark anything labelled `unconfirmed` (written by an outside agent) as unconfirmed.
- If nothing relevant comes back, say so plainly. Do not fill the gap with a guess.
- If a result list says it was capped or truncated, say the list may be incomplete.
