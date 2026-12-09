---
title: "Ctrl-] opens a menu — Dozable blog"
description: "In Dozable 0.60.41 Ctrl-] in doz attach opens a panel with the session you're in, every session in the same place, and keys to switch, watch, keep, restart or end, each with a question first."
date: 2026-12-09
topics: [release-news, tips]
url: https://dozable.com/blog/the-attach-menu
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Ctrl-] opens a menu

*9 December 2026 · Release news, Tips and tricks*

![The attach menu over a Claude Code session: the Dozable wordmark, the session you're attached to, the sessions running on this Mac and what each key does](https://dozable.com/blog/images/the-attach-menu/1-menu.jpg)

Ctrl-] has always been the way out of `doz attach`. Pressed once, it showed a single line of keys over the bottom of
your terminal; pressed twice, it detached. In 0.60.41 the single line is a menu that grows up from the bottom of the
terminal.

## What it shows

The session you're attached to comes first: its program, what the agent is doing (idle, working, done), whether
Dozable keeps it running, and whether you're in control or watching. Under it are the sessions in the same place,
each with its state and folder.

The program's screen is held while the menu is open. Close it and the screen comes back as it was, including anything
the agent drew meanwhile.

## The keys

- **↑ ↓ and Enter**, or **1–9**: switch to another session in the same terminal. **n** and **p** go to the next and
  previous.
- **w** and **c**: watch the session read-only, or take control.
- **k**: keep it running, so Dozable restarts it whenever it exits, or stop keeping it.
- **r** and **e**: restart it or end it.
- **t**: choose the [terminal frame's](https://dozable.com/blog/watch-and-terminal-frame) theme, shown live.
- **d**, or Ctrl-] again: detach. Esc goes back to the session.

When the program uses the mouse, you can also click a line of the menu to choose it.

![The menu asking whether to end the session: Claude Code stops now and stays ended until you start it, with y to end it and n to cancel](https://dozable.com/blog/images/the-attach-menu/2-end.jpg)

Restart and end never happen on one key. Each asks first, in the menu, and says what will happen: Claude Code comes
back with the same conversation after a restart, and an ended session stays ended until you start it. If the agent is
working, the question says that too. **y** does it, and **n** or Esc goes back.

## Any size of terminal

![The menu in an 80 by 24 terminal with the terminal frame on: the keys on one line, the frame's row as the menu's bottom border](https://dozable.com/blog/images/the-attach-menu/3-frame.jpg)

The menu fits itself to the terminal. The wordmark shows when there's room, each key is explained in a tall
terminal, and a short one gets the keys on one line. With the [terminal frame](https://dozable.com/blog/watch-and-terminal-frame) on,
the menu opens from the frame's row. In a very small terminal it's still the old one-line menu.

Attach to any agent and press Ctrl-] to try it. [Terminals and sessions](https://dozable.com/docs/terminals-and-sessions)
in the manual lists every key.
