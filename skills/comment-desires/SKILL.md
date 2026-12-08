---
name: comment-desires
description: "Use when code seems to need a comment, or an existing comment looks stale or wrong — the place and the reason get recorded as a doc, because no agent may write or edit comment text."
---

# Comment Desires

No agent writes comments. When code seems to need one, record the wish — where, and what a reader cannot learn from the code — never the words. Dr. Dub writes the comment, or the code gets rewritten until none is wanted. Doctrine comes from `lw:documenter`.

## First, try to kill it
A comment desire is a defect report on the code. Try names and structure first; hand the rewrite to `lw:implementer`. Ask `lw:explain-code` whether the fact is already evident. If it is, there is no desire. Record only what code cannot carry.

## Record, never draft
Never emit comment text — not a draft, not an example, not "something like". Name the site and the missing knowledge only.

## Format
One markdown file per desire, beside the ADR or spec it belongs to — `docs/comment-desires/NNNN-short-slug.md`.
- **Site** — `path:symbol`.
- **Missing knowledge** — what a reader cannot get from the code.
- **Why code cannot carry it** — what was tried.
- **Source** — the ADR, runbook, or doc that already holds the fact.

**REQUIRED:** write it in the Plain English output style — `~/.claude/output-styles/plain-english.md` (ASD-STE100). Read that file, then write.
