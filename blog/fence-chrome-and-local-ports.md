---
title: "Chrome and test servers inside the fence — Dozable blog"
description: "In Dozable 0.60.41 a fenced agent on your Mac can run headless Chrome with --chrome, and start servers on any port with --any-local-port, each opening only what that job needs."
date: 2026-12-09
topics: [release-news, tips]
url: https://dozable.com/blog/fence-chrome-and-local-ports
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Chrome and test servers inside the fence

*9 December 2026 · Release news, Tips and tricks*

The fence keeps an agent on your Mac to its own folder, the hosts you allow and the ports you name. Two common jobs
didn't fit inside it: running a browser for tests or screenshots, and starting a server on whatever port is free. In
0.60.41 each has its own option. Neither is on by default, and each opens only what that job needs.

## Chrome, for browser tests and screenshots

```sh
doz run @mac --chrome -- npx playwright test
doz worker add site qa --chrome
```

Without `--chrome`, Chrome stops while it starts inside the fence. With it, the fence lets Chrome do the few things it
needs to start, and lets the session read the browsers Playwright and Puppeteer download. Opening an app stays
refused, so nothing it starts can run outside the fence.

Chrome's own sandbox can't run inside Dozable's fence, so start it with `--no-sandbox`. Playwright already does this. A
browser kept somewhere else in your home needs one setting:

```sh
doz config set mac.fence_read .cache/NAME
```

## Servers on any port

```sh
doz run @mac --any-local-port -- npm test
doz worker add site api --any-local-port
```

A fenced program normally listens only on the ports you name with `--local-port`. Test suites often pick a free port
for themselves, and that failed. With `--any-local-port` the program can start servers on any port of this Mac and
connect to them. Dozable's own ports stay closed to it: the dashboard, the chat server and its default ports.

It's a wider grant, and Dozable says so wherever it shows:

- other programs' local services on this Mac become reachable to it;
- a server it opens on every address can be reached from your network;
- another Dozable store kept beside this one isn't known to it.

## Kept on restart

Both choices are recorded with the session and kept when it restarts. `doz sessions @mac` shows them as
"fenced · Chrome" and "fenced · any local port", so you can see what each agent was given. [Sessions on this
Mac](https://dozable.com/docs/sessions-on-this-mac) in the manual describes the fence and every option.
