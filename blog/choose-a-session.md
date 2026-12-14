---
title: "Choose a session from a list — Dozable blog"
description: "In Dozable 0.60.76, doz attach with no name shows every session with the ones waiting on you first, doz a -w jumps to the one that has waited longest, and the menu bar opens any session in a terminal."
date: 2026-12-14
topics: [release-news, tips]
url: https://dozable.com/blog/choose-a-session
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Choose a session from a list

*14 December 2026 · Release news, Tips and tricks*

Once you're attached to a session, the Ctrl-] menu moves between sessions in a keystroke. Getting there in the first
place meant knowing a session's name, or starting a new one with `doz hold`.

## doz a

`doz attach` with no name, or its short form `doz a`, now fills the terminal with every session you have, on this Mac
and in each sandbox:

```sh
doz a
```

They're in the Ctrl-] menu's order: the ones waiting on you first, the longest wait at the top, then the ones whose turn
it is, then the rest. Each row says where the session runs, what it's doing and how long it has waited.

- **↑ / ↓** (or Ctrl-P / Ctrl-N) choose a row, and **Enter** attaches. The Ctrl-] menu then works as always.
- **Type** to keep only the sessions whose name has what you typed; **Backspace** edits it.
- **Esc** or **Ctrl-C** leaves, and your terminal is as it was.
- With no session at all, it offers to start one in this folder: `h` for a shell, `c` for Claude Code.

## Straight to the one that needs you

```sh
doz a -w
```

`--waiting` (`-w`) skips the list and attaches to the session that has waited on you longest. When nothing is waiting,
it says so and exits with code 2, so a script can tell.

## From the menu bar

The menu bar app lists your sessions too. Under each one, **Open in Terminal** opens a terminal window attached to it,
and **Sessions…** opens the list in a terminal.

The list carries the Dozable wordmark when the terminal has room; `doz a --no-wordmark` leaves it out.

Upgrade with `doz upgrade`.
[Choosing a session](https://dozable.com/docs/terminals-and-sessions#choosing-a-session-doz-attach-with-no-name) in the
manual has the details.
