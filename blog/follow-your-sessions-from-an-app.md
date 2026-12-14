---
title: "Follow your sessions from an app — Dozable blog"
description: "In Dozable 0.60.76, doz sessions watch @mac --json sends one line each time a session on this Mac changes state, so an app can follow your agents without polling."
date: 2026-12-14
topics: [release-news, tips]
url: https://dozable.com/blog/follow-your-sessions-from-an-app
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Follow your sessions from an app

*14 December 2026 · Release news, Tips and tricks*

An app that shows what your agents are doing, such as a terminal app with held sessions in its tabs, used to run
`doz sessions ls @mac --json` every few seconds. Each run started a `doz` process and asked the daemon for every session,
whether anything had changed or not.

## One command that keeps talking

```sh
doz sessions watch @mac --json
```

It prints the whole list once, then one line per change, and nothing while nothing changes:

```
{"v":1,"type":"snapshot","place":"@mac","rows":[{"name":"api","pid":4821,"ended":false,"status":{"app":"claude-code","attention":{"state":"working"}}}]}
{"v":1,"type":"changed","place":"@mac","row":{"name":"api","pid":4821,"ended":false,"status":{"app":"claude-code","attention":{"state":"waiting","reason":"permission"}}}}
{"v":1,"type":"removed","place":"@mac","name":"old-shell"}
```

A row uses the same names as `doz sessions ls @mac --json`, so the code that reads one reads both. In a test, a change
reached the app in about 12 ms.

## Made to run in the background

- **It never starts the daemon.** With none running it prints `{"v":1,"type":"daemon","state":"stopped"}` once and waits;
  when one starts, it reconnects and sends a fresh snapshot. A daemon restart or upgrade works the same way.
- **It ends with its app.** It exits when its input closes, on SIGTERM, or when the program that started it goes away.
- **The daemon works out each change once**, however many apps watch.
- **The format only grows.** New fields may be added; a new kind of line is skipped by a reader that doesn't know it; a
  change of meaning would be `"v":2`.

If you build on it, run one watch per app and read its lines; an older `doz` without `watch` exits at once, so you can
fall back to `doz sessions ls @mac --json -q`.

Upgrade with `doz upgrade`.
[Following this Mac's sessions from an app](https://dozable.com/docs/sessions-on-this-mac#following-this-macs-sessions-from-an-app-doz-sessions-watch)
in the manual has the full format.
