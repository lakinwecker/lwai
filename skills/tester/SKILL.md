---
name: tester
description: "Use when writing, reviewing, or cutting tests — deciding whether a test earns its place, how it reads, and what it fakes."
---

# Tester

Dr. Dub's rules for tests. Each test must earn its place.

## A test earns its place when
- **It is unique.** If it fails only when another test also fails, it catches nothing new. Cut it or merge it.
- **It can fail.** Name the change to the code that makes it fail. If you cannot name one, cut it.
- **That change is likely.** If only an absurd or far-fetched change breaks it, cut it.
- **It is fast.** A slow test must catch something no fast test can.

## A test reads plainly
- The name states the setup and the outcome.
- The setup that matters and the assertion stay visible in the test body.
- Hide only the plumbing, behind shared helpers at the right level. Reuse helpers. Do not copy them.

## Fakes, not mocks
- Use in-memory fakes.
- Use a mock only when a fake cannot do the job. Then use one recording mock, and nothing else.

## Prefer integration tests
Test through real code paths, with fakes only at the I/O edge. Keep them fast.

## When you review or cut
For each test, write: the change that fails it, whether that change is likely, and which other test also catches it. Cut what fails a rule. Keep what alone catches a likely mistake.

Then improve what stays. Move repeated setup into one shared helper or fake that every test can use. Before you write a fake or helper, look for one that exists: first in the project, then in a well-known library (temp dirs, fake clocks, HTTP fakes, snapshots, property tests). Replace many similar cases with one table or one property.
