---
title: "Dozable 0.60.81 - quieter fenced sessions, and a menu bar app that upgrades cleanly — Dozable blog"
description: "Dozable 0.60.81 is on the stable channel. Fenced sessions stop filling the system log with refusals, doz app install --open replaces a running menu bar app, and the daemon does less work again."
date: 2026-12-15
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.81
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.81 - quieter fenced sessions, and a menu bar app that upgrades cleanly

*15 December 2026 · Release news*

A day after 0.60.76, this release finishes the work on a quiet, small daemon and fixes the upgrade of the menu bar
app. It's on the [stable channel](https://dozable.com/docs/install-upgrade-uninstall) now, as 0.60.81.

```sh
doz upgrade
```

## What's fixed

- **Fenced sessions no longer log refusals.** Each time `doz` or the chat client started inside a fenced session,
  macOS's own start-up check tried to write one line to the system log, and the fence refused it. On a busy Mac that
  came to tens of thousands of refusals a day. The fence now lets a fenced program send to the system logger's
  socket, and only that socket, as Apple's own sandbox base profile does. Everything else stays closed.
- **`doz app install --open` replaces a running menu bar app.** It finds the copy that is running, even after an
  earlier install moved it, asks it to quit, opens the new one and tells you which version is now running.
- **`doz sessions watch` can't hold the daemon up.** An app that stops reading its watch is disconnected after 256
  waiting events. It reconnects and is sent a fresh snapshot, so it misses nothing, and other watchers are never
  slowed by it.
- **Less work for the daemon.** Dozable reused nothing when it read or wrote a date: about 44 places built a new date
  formatter every time, the history index among them every 30 seconds. They now share one per format, with the same
  output as before.

On our own Mac, with 18 sessions held, the daemon now sits at about 23 MB and a few percent of one core.
[A lighter daemon](https://dozable.com/blog/a-lighter-daemon) tells the story of how it got there.

The [0.60.76 post](https://dozable.com/blog/doz-v0.60.76) covers the release before this one.
