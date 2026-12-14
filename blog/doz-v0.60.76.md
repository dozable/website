---
title: "Dozable 0.60.76 - pick a session, and a lighter daemon — Dozable blog"
description: "Dozable 0.60.76 is on the stable channel. doz attach with no name lets you choose a session from a list, the daemon no longer grows in memory, and apps can follow your sessions without polling."
date: 2026-12-14
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.76
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.76 - pick a session, and a lighter daemon

*14 December 2026 · Release news*

This release is about getting into your sessions quickly and keeping the daemon small while they run. It's on the
[stable channel](https://dozable.com/docs/install-upgrade-uninstall) now, as 0.60.76.

```sh
doz upgrade
```

## What's new

- **[Choose a session from a list](https://dozable.com/blog/choose-a-session).** `doz attach` with no name (or `doz a`)
  shows every session, the ones waiting on you first; `doz a -w` goes straight to the one that has waited longest. The
  menu bar app gains **Open in Terminal** for each session and **Sessions…** for the list.
- **[A lighter daemon](https://dozable.com/blog/a-lighter-daemon).** While fenced sessions ran, the daemon kept growing,
  by gigabytes a day. It now stays at about 20 MB, and its idle CPU fell from about 45% of a core to a few percent.
- **[Follow your sessions from an app](https://dozable.com/blog/follow-your-sessions-from-an-app).**
  `doz sessions watch @mac --json` sends a line each time a session's state changes, so an app no longer has to ask
  every few seconds.
- **Who is waiting.** The terminal frame names the session waiting on you (`api waiting`, or `+2 waiting: api` for
  several), and the Ctrl-] menu lists the sessions that need you first. `ui.attention_others off` shows only the
  attached session's own state.
- **A fresh store starts empty.** A store made again at the same path no longer lists the old store's ended sessions
  on this Mac.

The [0.60.68 post](https://dozable.com/blog/doz-v0.60.68) covers the release before this one.
