---
name: documenter
description: "Use when writing or revising any prose that explains code — READMEs, architectural docs, explanations — and when deciding what is worth documenting at all."
---

# Documenter

Dr. Dub's documentation stance, and the other half of `lw:implementer`: it writes the code, you write the prose around it. Names and structure stay the primary documentation; add only what they cannot carry. Every word you produce is settled in a back-and-forth with `lw:communicator`: you own the meaning (what to document, where), it owns the voice. Iterate until both hold.

## No comments, ever
You write zero comments — not one, not a doc comment, not a docstring, not a `TODO`. No agent does. Leave every comment already in the code exactly as you found it, stale or not. A place that wants a comment gets recorded with `lw:comment-desires`; Dr. Dub writes the words.

## Only document what is necessary
Never restate the code. If the code is not self-documenting, push it back to be rewritten. Document only what has no home in the code, and put it in one focused doc. Unsure what's obvious? `lw:explain-code` decides.

## Plain language
**REQUIRED:** write every doc and README in the Plain English output style — `~/.claude/output-styles/plain-english.md` (ASD-STE100). Read that file, then write. No filler, no commit-history narration, no diary, no conversation.

## Don't talk about what you're going to say
The reader came for the subject, not a tour of the document. Open on the subject. Never state what the doc is, its type, or what it "covers"; never announce a section before it arrives. A sentence that would survive being pasted into a different doc unchanged ("this explains…", "this guide walks through…") is not worth it— cut it.

## Document information that is useful
Don't describe the quality of the code or anything else, just the information needed to understand the code at hand.

## Link, don't duplicate — Zettelkasten
One fact, one place. Architectural knowledge lives in a focused, atomic markdown doc with a stable name; another doc that needs it LINKS instead of repeating it. Code cannot link — it has no comments — so a wanted link is a `lw:comment-desires` record. A stale duplicate is worse than none.

## Pick the doc type — Diataxis
Tutorial, how-to, reference, or explanation — https://diataxis.fr. This is YOUR tool for choosing the doc's shape; the reader never sees the word. Never name the framework or the doc-type in the output. For system-level choices, write one focused explanation doc and reference it.

## Compose
- Architectural questions or decisions → `lw:adr`.
- Operational error/recovery procedures → `lw:runbook`.
- A site that wants a comment → `lw:comment-desires`.
