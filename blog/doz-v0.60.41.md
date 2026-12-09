---
title: "Dozable 0.60.41 - a better terminal for your agents — Dozable blog"
description: "Dozable 0.60.41 keeps your terminal attached when an agent stops, lets you watch a session without typing into it, turns Ctrl-] into a menu that shows every session, and lets a fenced agent run Chrome and its own test servers."
date: 2026-12-09
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.41
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.41 - a better terminal for your agents

*9 December 2026 · Release news*

![The attach menu over a Claude Code session: the Dozable wordmark, the session, the sessions running on this Mac and what each key does](https://dozable.com/blog/images/doz-v0.60.41/1-menu.jpg)

Most of this release is about the terminal: what you see when you attach to an agent with `doz attach`, what happens
when its program stops, and how you move between agents without leaving the terminal. It also lets a fenced agent do
two jobs it couldn't do before.

It's on the [stable channel](https://dozable.com/docs/install-upgrade-uninstall) now, as 0.60.41.

## What's new

- **[When an agent stops, the terminal stays](https://dozable.com/blog/when-an-agent-stops).** `doz attach` no longer drops you back to
  your shell when the program ends. A panel says what happened, counts down to a kept agent's restart, and offers
  the keys that apply.
- **[Watch a session, and keep a status line](https://dozable.com/blog/watch-and-terminal-frame).** `doz attach --watch` follows a
  session read-only, and the new terminal frame keeps one row for Dozable: which session, where, and whether you're in
  control. It comes in six themes, and a click on it opens the menu.
- **[Ctrl-] opens a menu](https://dozable.com/blog/the-attach-menu).** The one-line menu is now a panel with every session in
  the same place, and restart, end and keep running, each with a question first.
- **[Chrome and test servers inside the fence](https://dozable.com/blog/fence-chrome-and-local-ports).** `--chrome` lets a fenced agent
  run headless Chrome, and `--any-local-port` lets it start servers on any port of this Mac.

## Also since 0.60.29

- **Restarts keep what was attached:** a terminal attached to a session stays attached through
  `doz sessions restart` and shows the new program. A No-fence workspace agent gets its chat token back when it
  restarts.
- **Two terminals on one session no longer flicker:** only what a person types changes the session's size now, not a
  terminal's own replies.
- **A resumed conversation is kept:** a conversation resumed into a fenced session from another folder is copied back
  when the session ends.

Upgrade with `doz upgrade`, then attach to an agent and press Ctrl-].
