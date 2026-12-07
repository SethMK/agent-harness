# Agent harness

My own setup for running coding agents: Claude Code on a server that stays on, and two flows on top of it. One tests every new tool as an experiment before it changes my setup. The other takes a ticket from spec to deploy and asks me only when the risk calls for it.

![The job board: one job in build, with its risk call, zone and stage documents](assets/job-board.png)

The real board is in Polish, because I am its only user. This is the same screen redrawn in English.

## The server

Claude Code runs around the clock on a small VPS. I reach it from a laptop or a phone, and sessions keep running when the laptop sleeps. I moved there because a 16 GB laptop ran out of memory with several agents in parallel.

Executable files only travel from my laptop to the server, never back. Agents on the server read untrusted web pages, so nothing they write is allowed to become code on my machine.

## Flow one: test a tool before adopting it

Every new tool, skill or idea becomes a ticket. Background agents research it, criticise the plan and draw it. I approve, they build, and then it has to be measured.

An experiment cannot reach my decision without a verdict script. The script holds the pass and fail thresholds, it is written before the build, and its hash is pinned to the ticket at approval. I added this rule after an experiment arrived for a decision with all three tests marked "no data". The reviewer had passed it, because the tools worked. Nobody had run them.

## Flow two: ticket to deploy

```mermaid
flowchart LR
  A[Ticket] --> B[Spec and risk call]
  B --> C[Build in a sandbox]
  C --> D[Test gate]
  D --> E[Reviewers picked by risk]
  E --> F{Zone}
  F -->|green| G[Merge and deploy]
  F -->|red| H[I approve]
  H --> G
  G --> I[Smoke test, rollback on failure]
  I --> J[My sign-off]
```

A script decides the zone from the files a job touches. A model does not. Low-risk jobs merge and deploy on their own. Red-zone and high-risk jobs wait for me.

The design follows ZazenCodes' "software factory v2".

## What the pilot showed

Four jobs, 25 and 26 November 2026.

- The first job went from ticket to sign-off in 23 minutes, 15 of them machine time.
- The other three stood for 10 to 13 hours each. Their content was never the problem.
- A job waited for me 12 times. Two of those were by design. The other 10 were defects in the factory: a stale branch, a queue that hid why a job was parked, and tamper alarms with harmless causes.
- About 1.1 million output tokens went into runs that were thrown away.

So I rebuilt the factory before giving it more work. The base branch is now refreshed before every build, a parked job no longer blocks its neighbours, and an alarm names the file that changed.

## Code

The code is in a private repo. This one carries the write-up.

Built by [Marcin Kokott](https://linkedin.com/in/marcinkokott).
