---
title: "Run Antigravity on your Mac with doz hold agy — Dozable blog"
description: "In Dozable 0.60.64 doz hold agy runs Google's Antigravity CLI in a session of its own, with its folder trusted for that session, its state in doz sessions and the dashboard, its conversation kept across a restart, and the mouse working full screen."
date: 2026-12-11
topics: [release-news, tips]
url: https://dozable.com/blog/antigravity-on-your-mac
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Run Antigravity on your Mac with doz hold agy

*11 December 2026 · Release news, Tips and tricks*

`doz hold claude` keeps Claude Code running in a session for the folder you're in. Antigravity's CLI, `agy`, now
works the same way:

```sh
cd my-app
doz hold agy             # Antigravity in the session my-app-agy (doz hold antigravity also works)
```

Close the terminal, or press Ctrl-] twice to detach, and agy keeps working. Run `doz hold agy` again in that folder
and you're back on the same screen.

## Set up to get on with the work

`doz hold agy` starts agy with its approval prompts off and its own terminal sandbox off, because that sandbox blocks
the network, builds and `.git`. The session is marked **permissions bypassed** wherever it shows, like any session you
start with a bypass flag. It's the one program `doz hold` starts this way. To keep it inside Dozable's fence (the
folder only, the network through Dozable's proxy), add `--fenced`.

agy's "Trust this folder?" question doesn't come up. The folder is trusted for that session only, in the session's
own settings, and nothing is written to `~/.gemini`. If you'd rather answer it yourself:

```sh
doz config set agent.pre_trust false
doz sessions answer @mac my-app-agy trust    # answers the question while agy shows it
```

## What it's doing

agy's state (idle, working, done, blocked, error) shows in the AGENT column of `doz sessions`, in the dashboard, and
to anything that waits on it. Each start shows "blocked: needs sign-in" for a moment, then idle.

```sh
doz sessions send @mac my-app-agy --text "Make npm test pass" --enter
doz sessions wait @mac my-app-agy --until idle
```

agy's status codes no longer show in your terminal as stray text. They're passed on as they're written, so a terminal
that reads them, such as Deckosaurus, can show what agy is doing in its tab title. Other terminals ignore them.

## Restart keeps the conversation

`doz sessions restart @mac my-app-agy` starts agy again on its newest conversation in that folder (or the one you
started it with, by `--conversation ID`). When another agy session runs in the same folder, the restart starts fresh
instead, and says why: it could otherwise open the other session's conversation.

## Full screen, with the mouse

agy starts full screen, so the mouse works in it. To select text, hold Shift or Option while you drag. To start it
inline, without the mouse:

```sh
doz config set agent.agy_full_screen false
```

A full-screen choice in your own `--settings` after `--` is kept.

## One adapter per agent

Behind this, everything Dozable does differently for one agent on your Mac (what `doz hold` runs, its environment,
restart, folder trust, answers, status codes) now goes through one adapter per vendor: Claude Code, Codex and
Antigravity today. Claude Code behaves exactly as before, and the `agent.pre_trust` setting now covers every agent.
Claude Code and Antigravity also have colour pixel icons in Dozable's icon set, beside their letter icons.

Upgrade with `doz upgrade`, then run `doz hold agy` in a project folder. `doz guide agy` prints the short version, and
[Sessions on this Mac](https://dozable.com/v/0.60.64/34-sessions-on-this-mac.md) in the manual has the rest.
