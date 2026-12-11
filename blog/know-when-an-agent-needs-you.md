---
title: "Know when an agent needs you — Dozable blog"
description: "In Dozable 0.60.65 every agent session is working, waiting on you, your turn or idle, and that one answer shows the same way in your terminal's frame and title, in doz sessions and in the dashboard."
date: 2026-12-11
topics: [release-news, tips]
url: https://dozable.com/blog/know-when-an-agent-needs-you
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Know when an agent needs you

*11 December 2026 · Release news, Tips and tricks*

Claude Code and Antigravity tell Dozable what they're doing. Dozable now settles that into one answer to the question
you care about, whether the agent needs you, and shows it the same way everywhere.

## Four states

- **Working:** the agent is at work.
- **Waiting on you:** it asks for a permission, asks you a question, or needs a sign-in.
- **Your turn:** it finished and you haven't looked yet. If it stopped because of an error, it says **stopped with an
  error**, in red.
- **Idle:** nothing to do, including a finished turn once you've looked.

Short blips never show. A prompt counts as waiting after half a second, and a sign-in after four seconds, never in a
session's first five, so agy's sign-in check as it starts stays quiet. A program that reports nothing, such as Codex or
a shell, shows "—".

Looking ends your turn: attaching (watching too), typing a key, your terminal coming to the front with the session in
it, or the session's tab shown in a dashboard window that has the focus. A dashboard tab in the background doesn't
count, and nor does an agent typing with `doz sessions send`.

## In the terminal's frame

The frame at the bottom of an attached terminal says it in words, so colour never carries it alone:

```
                Dozable  claude · @mac  ◆ waiting on you  +2 waiting  ● control  Ctrl-] menu ◉
```

- **◆ waiting on you** flashes for about ten seconds when the agent starts waiting, then stays lit. Attach later and
  you see it lit and steady.
- **◇ your turn**, in a muted green, goes as soon as you look.
- **⠋ working** turns slowly, in a calm blue. It's the first of these words to go on a narrow terminal.
- **+2 waiting** means two other sessions are waiting on you.

Each theme draws them its own way. On neutral, plain and rule the words are coloured; on inverse, gradient, segments
and badges each is a block of its own, amber for waiting on you, so it stands out against the bar. To keep everything
still, with the words lit at once and the spinner standing:

```sh
doz config set ui.motion reduced
```

## Your terminal app hears it too

While the session you're attached to waits on you, your terminal's title starts with `● waiting · `. A bell and a
notification from your terminal ("claude on @mac is waiting on you", plus a request for attention on iTerm2) are there
to turn on. They're off by default because they reach you even when the terminal isn't in front.

```sh
doz config set ui.attention_bell on       # one bell when it starts waiting
doz config set ui.attention_notify on     # one notification from your terminal
doz config set ui.attention_title off     # no "● waiting" in the title
```

None of them ever carries the agent's message.

## In the Ctrl-] menu

The menu's header says what the agent needs, such as "● Claude Code · waiting on you · you are in control", and each
session in its list says the same words. In the theme chooser (**t**), **←** and **→** show every theme's sample in
each state: working, waiting on you, your turn, stopped with an error, idle, and with "+2 waiting". That's a preview
only; **Enter** saves the theme. **Shift-Q** now quits with no question, and **q** still asks first.

## From the command line

`doz sessions` has an ATTENTION column beside AGENT:

```sh
doz sessions @mac                                         # the ATTENTION column
doz sessions status @mac claude                           # attention: waiting on you (question) for 2m
doz sessions wait @mac claude --until waiting,your-turn   # returns when it needs you
```

A managing agent waiting with `--until waiting` gets the same settled signal you do.

## In the dashboard

A session's chip pulses amber while it waits on you, the browser tab's title counts them ("(2) waiting · Dozable"),
and the sidebar says "2 waiting on you"; a click opens the one that has waited longest. Turn on desktop notifications
from the sidebar's **⋯** or in **Settings** (`ui.desktop_notifications`), and you get one when a session starts waiting
while the dashboard's tab is hidden. Your browser asks once, when you turn them on.

Upgrade with `doz upgrade` and attach to an agent's session.
[What it needs from you](https://dozable.com/docs/terminals-and-sessions#what-it-needs-from-you) in the manual has the
details, and the [settings reference](https://dozable.com/docs/settings-reference) lists every setting.
