---
title: "A lighter daemon — Dozable blog"
description: "In Dozable 0.60.76 the daemon no longer grows while fenced sessions run, and its idle CPU fell from about 45% of a core to a few percent."
date: 2026-12-14
topics: [release-news]
url: https://dozable.com/blog/a-lighter-daemon
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# A lighter daemon

*14 December 2026 · Release news*

On a Mac running about twenty agent sessions, the Dozable daemon had grown to 14 GB in under three days, almost all of
it pushed out to swap, and it used about 45% of a CPU core while nothing in particular was happening. On the same Mac
with 0.60.76, an hour after a restart, it uses 21 MB and about 2.5% of a core.

## What was wrong

**Memory.** Fenced sessions are held to their folders by macOS's sandbox, and the daemon reads the system log to show
you what the fence refused. That reader kept every line it read, about 18 KB each, several times a second, including
lines about other programs' refusals. It now asks the log for its own fence's lines only, and frees each one.

**CPU.** Three things added up:

- Every date the daemon read or wrote built a new date formatter, which is slow and takes a system-wide lock. It now
  uses one.
- Each attached terminal asked for the whole list of sessions every five seconds to learn its own folder. It now asks
  for its own session only.
- The list of this Mac's sessions was read from disk three to five times per request. It's now read once, until the
  file changes.

## Getting it

Upgrade, then restart the daemon so the new build runs (it also frees whatever the old one had grown to):

```sh
doz upgrade
doz daemon restart
```

Sessions on this Mac keep running through the restart; running sandboxes hibernate and wake on the new build when you
next use them.
