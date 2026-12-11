---
title: "Hold an agent from another app's terminal — Dozable blog"
description: "In Dozable 0.60.68 an agent you start with doz hold in another app's terminal can still reach that app, through a small, neutral handoff the app offers."
date: 2026-12-11
topics: [release-news, tips]
url: https://dozable.com/blog/hold-an-agent-from-an-apps-terminal
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Hold an agent from another app's terminal

*11 December 2026 · Release news, Tips and tricks*

Some apps give the terminals inside them a way for an agent to reach the app: a command that opens a file in the
app's editor, a briefing about the window it's in. A program `doz hold` holds runs outside that terminal, in its own
session, so until now the app never knew it was there.

From 0.60.68 an app can offer a **handoff**, and `doz hold` takes it.

## How it works

An app that offers one sets `AGENT_HOST_HANDOFF` in its terminals: the path of a small program of its own. Then, in
one of those terminals:

```sh
doz hold claude      # or agy, or codex
```

Dozable asks the app's program what the agent needs: some variables, a folder for its PATH, a few lines of briefing for
Claude Code's prompt, a model. It checks the whole answer and starts the agent with it, then tells the app which
process the agent is:

```
[doz] connected to <the app>
```

The agent can now reach the app. The app decides whom it lets in; Dozable only hands it the process number.

## It follows you

- **Come back from another of the app's terminals** (`doz hold claude` again, or `doz attach @mac SESSION`) and the
  agent is connected there. Detaching changes nothing.
- **Ctrl-] r** restarts the agent connected to the terminal you're in, on the same conversation. A session that started
  without a handoff tells you so when you attach.
- **An app that restores its terminals** after a restart can attach the session again in the same tab, as one more
  viewer.

## What it never does

- **A fenced session never takes a handoff.** It says "fenced: not connected".
- **Nothing that builds the session itself is taken.** PATH, HOME, your shell's and interpreters' start-up variables,
  git's and Dozable's own are refused. A PATH folder must be yours or the system's, and writable by no one else.
- **Values are never recorded.** A session's record keeps who handed over and the variables' names. The values live in
  a file only you can read, removed when the session is forgotten.
- **It never stops a start.** If the app's program fails, is slow or answers something Dozable refuses, the agent
  starts exactly as before and Dozable says why.

The briefing is passed on the agent's command line, which your other programs can see, so an app must never put a
secret there. To turn the handoff off:

```sh
doz config set mac.terminal_handoff off
```

Upgrade with `doz upgrade`.
[Holding an agent from another app's terminal](https://dozable.com/docs/sessions-on-this-mac#holding-an-agent-from-another-apps-terminal)
in the manual has the details, including what an app's program is asked and must answer.
