---
title: "Dozable 0.60.87 - restart a held session connected, in one step — Dozable blog"
description: "Dozable 0.60.87 is on the stable channel. doz hold has a new flag, --restart-connected, so an app's terminal can bring a session you started elsewhere into the app in one step, and doz hold --list --json says which sessions are already connected."
date: 2026-12-23
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.87
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.87 - restart a held session connected, in one step

*23 December 2026 · Release news*

A few hours after [0.60.86](https://dozable.com/blog/doz-v0.60.86), this small release finishes what it started for
sessions you open from an app's terminal, such as a Deckosaurus deck. It's on the
[stable channel](https://dozable.com/docs/install-upgrade-uninstall) now, as 0.60.87.

```sh
doz upgrade
```

## Restart a held session connected, without the menu

Some apps, Deckosaurus among them, pass their terminal's details to the agent `doz hold` starts there, so the app can
show the agent and talk to it. A session you started with `doz hold claude` in an ordinary terminal never got those
details. Since 0.60.86, opening it from the app's terminal shows the agent with a warning, and Ctrl-] **r** restarts
it connected.

Now there is a flag for the same thing:

```sh
doz hold claude --restart-connected
```

Run in the app's terminal, it restarts a session that started without the terminal's details into the app, and its
conversation continues, then attaches. When there is nothing to restart it attaches as plain `doz hold` does and says
why in one line: the terminal passes nothing on, the session is fenced, its program takes no details, or it was
already started connected. With no session it starts one, as `doz hold claude` always has.

This is what lets Deckosaurus offer a Restart Connected button on its New Tab page when Resume would open a session
started outside the deck.

## Which sessions are connected

`doz hold --list --json` rows now carry `startedWithHandoff`, the field `doz sessions ls --json` gained in 0.60.86.
It is true only when the running program was started, or restarted, with a terminal's details, so an app can offer the
restart before it attaches.

The [manual's page on sessions on this Mac](https://dozable.com/docs/sessions-on-this-mac) has the details.
