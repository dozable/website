---
title: "Dozable 0.60.64 - Antigravity on your Mac — Dozable blog"
description: "Dozable 0.60.64 is on the stable channel with doz hold agy for Google's Antigravity CLI, a one-key copy that hands a session to another agent, the folder in the terminal frame, and fixes for the menu bar dashboard and JetBrains' terminal."
date: 2026-12-11
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.64
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.64 - Antigravity on your Mac

*11 December 2026 · Release news*

This release brings a third agent to `doz hold` and makes it easier for one agent to pick up another's session. It's
on the [stable channel](https://dozable.com/docs/install-upgrade-uninstall) now, as 0.60.64.

```sh
doz upgrade
```

## What's new

- **[Antigravity on your Mac](https://dozable.com/blog/antigravity-on-your-mac).** `doz hold agy` runs Google's
  Antigravity CLI in a session for the folder you're in. Its folder is trusted for that session only, its state shows in
  `doz sessions` and the dashboard, a restart continues its conversation, and it starts full screen with the mouse on.
- **[Copy a session for another agent](https://dozable.com/blog/copy-a-session-for-another-agent).** Ctrl-] then
  **y** copies one paragraph another AI agent can act on to read, type into, wait for and watch the session. A click on
  the session's name does the same, and `doz sessions ref` gives it to a script.
- **The folder in the frame.** The frame now shows where the session works, `claude · @mac · ~/code/app`, and follows
  a shell that changes folder.

## Also since 0.60.55

- **Cmd-Q in the menu bar app's dashboard window quits the dashboard,** not the app. It's Quit Dashboard in the app
  menu: it closes the dashboard window and any chat windows it opened, and Dozable stays in the menu bar. Quit Dozable
  Menu is still in the app menu, without a key.
- **Notices are an orange toast on the frame.** A copy to the Mac's clipboard, or a link or file opened on the Mac,
  slides in as an orange block over the right end of the frame for three seconds, and the rest of the row stays as it
  was. Notices no longer start with "doz:".
- **Leaving an attach in JetBrains' terminal is clean.** The screen no longer freezes until you press a key, and the
  prompt no longer shows a stray `[?2004l` afterwards.
- **Quitting from the Ctrl-] menu no longer turns the program's mouse back on** for a moment before your terminal is
  put back, so a mouse move then can't reach your shell as text.
- **One adapter per agent.** Everything Dozable does differently for Claude Code, Codex or Antigravity on your Mac now
  goes through one adapter per vendor. Claude Code behaves exactly as before.

Upgrade with `doz upgrade`, then try `doz hold agy` in a project folder.
