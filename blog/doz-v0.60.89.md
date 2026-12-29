---
title: "Dozable 0.60.89 - the daemon answers in milliseconds again — Dozable blog"
description: "Dozable 0.60.89 is on the stable channel. On a Mac with many sessions from earlier logins, the doz daemon could take several seconds to answer, and requests queued behind each other. Now it answers in a few milliseconds, and fifteen terminals attaching at once take about as long as one."
date: 2026-12-29
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.89
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.89 - the daemon answers in milliseconds again

*29 December 2026 · Release news*

This release fixes one slow thing, and it was slow enough to notice. It's on the
[stable channel](https://dozable.com/docs/install-upgrade-uninstall) now, as 0.60.89.

```sh
doz upgrade
```

## What was slow

Before a doz command does its work, it asks the daemon whether it is running and which build it is. `doz daemon
status` asks the same thing, and so does every terminal that attaches to a held session. On a Mac that has been used
for a while, with sessions left over from earlier logins, that answer could take about four seconds. The requests also
waited for each other: a Deckosaurus window reopening fifteen held tabs took close to a minute before the last one came
back.

The cause was the daemon checking the login once for every session record from an earlier login, one after another,
on every request. Each check ran a small system program, and waiting for that program to finish cost far more than the
program itself.

## What changed

- The daemon checks the login once, keeps the answer and refreshes it in the background, so a request never waits for
  it.
- Running that system program is about ten times faster, which helps every check the daemon makes with it.
- Requests that arrive together share one answer, and each part of the answer has a deadline. A part that misses it
  shows its last known value, and `doz daemon status` names it.
- The note doz prints after an upgrade, when the daemon is still running the previous build, uses a lighter request
  and works with the previous release's daemon too.

On a Mac with 64 session records, `doz daemon status` went from 3.8 seconds to 0.08 seconds, and a Deckosaurus window
reattached 13 held tabs in under a second and a half.

## Seeing it for yourself

`doz daemon status --json` now reports how long each part of the answer took, in milliseconds, under `pingTimings`. A
request that takes 250 ms or more leaves one line in the daemon's log naming its slowest parts, so if it is ever slow
again, the log says where. Nothing to set up: no setting was added or changed.
