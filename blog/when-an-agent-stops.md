---
title: "When an agent stops, the terminal stays — Dozable blog"
description: "In Dozable 0.60.41 a terminal attached to an agent stays connected when its program ends, and a panel says what happened, counts down to a restart and offers the keys that apply."
date: 2026-12-09
topics: [release-news, tips]
url: https://dozable.com/blog/when-an-agent-stops
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# When an agent stops, the terminal stays

*9 December 2026 · Release news, Tips and tricks*

![A terminal attached to a kept worker whose program has just failed: under the Dozable wordmark and a countdown bar, a panel says it exited with code 1 and is restarting in 30 seconds, and explains restart now, end and detach](https://dozable.com/blog/images/when-an-agent-stops/1-countdown.jpg)

Until now, when the program in a session ended, `doz attach` ended too and dropped you back to your shell, with a
line saying what happened. For an agent you keep running that was the wrong moment to leave: Dozable was about to
start it again, and you had to attach again to see it.

In 0.60.41 the terminal stays. A panel is drawn over the program's last screen and says what happened and what comes
next. When the next program starts, it appears in the same terminal.

## What the panel says

A kept agent counts down to its restart, and Claude Code comes back with the same conversation. The bar under the
wordmark is the time left. Nothing needs to be pressed: leave the terminal, and the program is back when the bar runs out.

![A session that ended on its own and isn't kept: the panel says it ended normally and explains each key: restart it in this terminal, keep it running, or detach](https://dozable.com/blog/images/when-an-agent-stops/2-ended.jpg)

A session that ended and isn't kept waits for you, and each key is explained where the terminal has room:

- **r restart**: start it again now, in this terminal (the same conversation, for Claude Code).
- **k keep running**: restart it now, and again whenever it exits.
- **e end**: leave it ended, or cancel a restart that's counting down.
- **d detach**: back to your shell. A kept agent still restarts, in the background.

If a restart can't happen, for example because the conversation is open in another Claude window, the panel says
where it's open and offers **f** to start it with a new conversation.

## The wordmark

The panel's Dozable wordmark draws and erases itself, in a different style each time: a game of pong where the word
stood, a starfield it assembles out of, a beetle that nibbles the letters, ants carrying the pixels away, a bulldozer
that shoves it off the edge, a steam train that sets it down before a bullet train tears it away, and ten more.

![The wordmark half-assembled out of a starfield](https://dozable.com/blog/images/when-an-agent-stops/3-wordmark.jpg)

It only moves while someone is watching: the terminal has focus, the Mac is in use and a key was pressed there in the
last five minutes. During a countdown the word stands still and only the bar moves. To choose a style or stop the
motion:

```sh
doz config set ui.wordmark_animation train     # always this style; or random
doz config set ui.motion reduced                # keep it still
```

[Terminals and sessions](https://dozable.com/docs/terminals-and-sessions) in the manual has every state the panel can
show.
