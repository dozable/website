---
title: "Dozable 0.60.65 - know when an agent needs you — Dozable blog"
description: "Dozable 0.60.65 is on the stable channel and shows whether each agent is working, waiting on you, your turn or idle, the same in your terminal, in doz sessions and in the dashboard."
date: 2026-12-11
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.65
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.65 - know when an agent needs you

*11 December 2026 · Release news*

This release answers one question at a glance: does an agent need you? It's on the
[stable channel](https://dozable.com/docs/install-upgrade-uninstall) now, as 0.60.65.

```sh
doz upgrade
```

## What's new

- **[Know when an agent needs you](https://dozable.com/blog/know-when-an-agent-needs-you).** Claude Code and
  Antigravity sessions are **working**, **waiting on you** (a permission, a question or a sign-in), **your turn** (it
  finished and you haven't looked) or **idle**. Short blips never show.
- **In the terminal.** The frame says "◆ waiting on you", flashing then lit, "◇ your turn", "⠋ working" with a slow
  spinner, and "+N waiting" for other sessions. The title starts with "● waiting" while it waits, and a bell or a
  terminal notification are there to turn on.
- **In the Ctrl-] menu.** The header says what the agent needs, the theme chooser shows each state with ← and →, and
  **Shift-Q** quits with no question.
- **In `doz sessions`.** An ATTENTION column, the attention in `doz sessions status`, and
  `doz sessions wait --until waiting` or `--until your-turn`.
- **In the dashboard.** A pulsing chip, a count in the tab's title, "2 waiting on you" in the sidebar, and desktop
  notifications if you turn them on.

## Also since 0.60.64

- **A finished turn's message is no longer repeated as a status.** Antigravity's carries its whole answer, which is
  already on the screen, so the chip, the "is done" notice and `--json` leave it out.

The [0.60.64 post](https://dozable.com/blog/doz-v0.60.64) covers the release before this one. Upgrade with
`doz upgrade`, then attach to an agent's session.
