---
title: "Copy a session for another agent — Dozable blog"
description: "In Dozable 0.60.64 Ctrl-] then y copies a session's reference, most usefully one paragraph another AI agent can act on to read, type into, wait for and watch that session, and the frame now shows the folder each session works in."
date: 2026-12-11
topics: [release-news, tips]
url: https://dozable.com/blog/copy-a-session-for-another-agent
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Copy a session for another agent

*11 December 2026 · Release news, Tips and tricks*

You have Claude Code working in one terminal and want a second agent to keep an eye on it, or to take over. In an
attached terminal, press **Ctrl-]** then **y**:

```
│ Copy a reference to claude                                                      │
│ ▸ 1  for an agent        A doz session `claude` (Claude Code) runs on this Mac… │
│   2  its commands        doz sessions screen @mac claude · doz sessions send @… │
│   3  the watch command   doz attach @mac claude --watch                         │
│   4  its name            @mac/claude                                            │
│   5  its folder          /Users/you/code/app                                    │
```

Press **1** to **5**, or use the arrows and Enter, or click a row. The panel closes and the frame says what it copied.

## A paragraph for an agent

**For an agent** is one paragraph the other agent can act on as it is:

> A doz session `claude` (Claude Code) runs on this Mac, fenced, in /Users/you/code/app. Read its screen:
> `doz sessions screen @mac claude`. Type into it: `doz sessions send @mac claude --text "…" --enter`. Wait for its
> turn: `doz sessions wait @mac claude --until idle`. Watch it: `doz attach @mac claude --watch`. More:
> `doz skill show doz`.

Paste it into the other agent and it can drive the session from there. **Its commands** is those four commands
alone, **its name** is `@mac/claude` (or `SANDBOX/SESSION` for a sandbox's session), and **its folder** is the full
path. A reference never holds the session's command line, its environment, a secret or a dashboard link. You can copy
while watching, too.

## By click

When the program uses the mouse, as Claude Code does, a click on the session's name in the frame opens the same
choices. Hold Option or Shift and it copies at once: the agent paragraph from the name, the folder from the folder.
Many terminals keep Option- and Shift-clicks for selecting text, so there a plain click and a number is the way, and
Ctrl-] then **y** works everywhere.

## From a script

```sh
doz sessions ref @mac claude                    # the paragraph for an agent
doz sessions ref @mac claude --copy             # ...and on the clipboard
doz sessions ref react19 claude --as commands   # the four commands alone, for a sandbox's session
```

`--as attach`, `--as name` and `--as folder` give the other copies, and `--json` gives them all. On your Mac, a copy
goes to the clipboard. Over ssh, or in a terminal that is itself inside a doz session, it goes to your own terminal's
clipboard instead, if your terminal allows it.

## The folder in the frame

The frame at the bottom of an attached terminal now shows where the session works, after its name:

```
Dozable  claude · @mac · ~/code/app  ● control  Ctrl-] menu ◉
```

For a session on your Mac it's the folder its program is in now, so a shell that changes folder is followed within a
few seconds. On a narrow terminal the folder is shortened from the left, and it's the first thing to go.

Upgrade with `doz upgrade`, attach to any session and press Ctrl-] then **y**.
[Letting another agent drive](https://dozable.com/v/0.60.64/14-letting-another-agent-drive.md) in the manual has more.
