---
title: "Watch a session, and keep a status line — Dozable blog"
description: "In Dozable 0.60.41 you can attach to an agent read-only with doz attach --watch, and an optional terminal frame keeps one row for which session you're in, where it runs and whether you're in control, in six themes, with a click to open the menu."
date: 2026-12-09
topics: [release-news, tips]
url: https://dozable.com/blog/watch-and-terminal-frame
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Watch a session, and keep a status line

*9 December 2026 · Release news, Tips and tricks*

![A Claude Code session in a terminal with Dozable's frame on its bottom row: the session's name, this Mac, in control, and the key for the menu](https://dozable.com/blog/images/watch-and-terminal-frame/1-frame.jpg)

Attaching to an agent from a second terminal used to mean two keyboards on one program. Every key you pressed went
to the agent, and resizing your window resized its screen for the other terminal too. Two changes in 0.60.41 make a
second terminal safe, and make it obvious which one you're in.

## Watching

```sh
doz attach @mac docs-site --watch
```

`--watch` attaches read-only. You see everything the agent does, live, but your keys never reach it and your window's
size never changes its screen. That's enforced by Dozable's daemon, not just by your terminal, so a watcher can't
type into a session by accident. You're told you're watching when you attach, and again if you type.

To start typing, press Ctrl-] then **c** to take control. **w** goes back to watching.

## The terminal frame

![The same session watched from another terminal: the frame says watching, read only](https://dozable.com/blog/images/watch-and-terminal-frame/2-frame-watching.jpg)

The frame keeps the bottom row of your terminal for Dozable. It shows which session you're attached to, where it
runs, whether you're in control or watching, and the key for the menu. The program is told it has one row fewer, so
nothing it draws is hidden, and the row comes back whenever the program clears the screen.

It's off by default while we try it in more terminals. Turn it on for one attach, or for good:

```sh
doz attach @mac docs-site --frame
doz config set ui.terminal_frame on
```

### Themes

The frame's row comes in six themes, all in Dozable's colours: plain, inverse, gradient, segments, badges and rule.
Attach with the frame on, press Ctrl-] then **t**, and move through the list to see each one. Enter keeps the one you
like, and Esc leaves things as they were. You can also set it directly:

```sh
doz config set ui.terminal_frame_theme gradient
```

### Clicking the frame

When the program in the session uses the mouse (vim with `mouse=a`, tmux with `mouse on`, and most agents), a click on
the frame's row opens the Ctrl-] menu, and a click on a line of the menu chooses it. A mark at the right end of the
row shows whether the program has the mouse on. When it doesn't, your clicks go to your terminal as usual, so
selecting text still works. To turn the clicks off:

```sh
doz config set ui.terminal_frame_mouse off
```

If you try it, we'd like to hear how it looks in your terminal. [Terminals and sessions](https://dozable.com/docs/terminals-and-sessions)
in the manual has the details.
