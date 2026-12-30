---
title: "Dozable 0.60.92 - see which sessions still run an older doz, and bring them up to date — Dozable blog"
description: "Dozable 0.60.92 is on the stable channel. After an upgrade, a session on your Mac keeps running the doz it started with until it restarts. Dozable now marks those sessions everywhere they show, and one command restarts every idle one onto the new doz, each continuing its conversation."
date: 2026-12-30
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.92
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.92 - see which sessions still run an older doz, and bring them up to date

*30 December 2026 · Release news*

This release is about what happens to your sessions when you upgrade. It's on the
[stable channel](https://dozable.com/docs/install-upgrade-uninstall) now, as 0.60.92.

```sh
doz upgrade
```

## What an upgrade leaves behind

An upgrade never interrupts a session. That's by design: each session on your Mac has a small process of its own, its
holder, which owns its terminal and runs the program. When you upgrade and restart the daemon, the daemon moves to the
new doz, and every holder keeps running, so Claude Code or agy carries on as if nothing happened.

The catch is that each holder keeps the doz it started with. A session started a week ago can still be running a
holder from two releases back, and so can the `doz attach` in a terminal you left open. Until now nothing told you.

## Seeing it

Dozable now marks a session whose holder is older than the doz that's running:

- **In the terminal.** The frame on the bottom row shows an amber `↻` just before the mouse mark. Ctrl-] says which doz
  the session runs and that `r` restarts it on the current one, with its conversation continuing. Click the `↻` and
  the menu opens at that question.
- **In a terminal that's out of date itself.** If the `doz attach` in your terminal is older than the daemon, the `↻`
  shows too, and Ctrl-] tells you to detach and attach again (or reopen the app it runs in).
- **In the list.** `doz sessions @mac` says "on an older doz" in the session's state, and a line under the table names
  the commands that bring them up to date. `--json` carries a `holder` object.
- **In the dashboard.** Sessions shows a small amber "↻ older doz" chip on each one. A click opens the usual Restart.

`doz daemon restart` also ends by counting the sessions still on an older doz, and `doz doctor` lists them as a warning.

## Bringing them up to date

For one session: `doz sessions restart @mac NAME`, or Ctrl-] then `r` inside it. It starts the same program in the same
folder on the doz running now, and an agent continues its conversation.

For all of them at once:

```sh
doz sessions restart @mac --outdated
```

It shows what it would restart and what it skips, asks once, then restarts each one in turn. It is careful about what
it touches:

- **It never restarts a session that is busy.** Claude Code is restarted only when its screen is idle: an empty prompt,
  no turn under way, no question waiting. agy is restarted only when it says it is idle or done. A session that is
  working, waits for you, or has text typed but not sent is skipped, and the list says why.
- **It never guesses about a shell.** A shell or an editor doesn't report what it's doing, so it is listed for you to
  restart yourself.
- **Nothing else changes.** A kept session stays kept, a fenced one stays fenced, and each continues its conversation.
- **It finishes what it started.** The daemon runs it, so stopping the command doesn't leave it halfway.

`--dry-run` only shows the plan. [Sessions on this Mac](https://dozable.com/docs/sessions-on-this-mac) has the details.

Sessions started before this release are recognised by their holder's fingerprint, so they're marked "on an older
doz" without a version number. From now on, every session records the doz it runs, so the next upgrade names it.
