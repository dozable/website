---
title: "Dozable 0.60.55 - a quieter frame for held sessions — Dozable blog"
description: "Dozable 0.60.55 is on the stable channel with doz hold, a new neutral frame for every attached session, a theme picker that shows each theme's colours, and a border line you can turn off."
date: 2026-12-10
topics: [release-news, tips]
url: https://dozable.com/blog/doz-v0.60.55
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.55 - a quieter frame for held sessions

*10 December 2026 · Release news, Tips and tricks*

![Claude Code held by doz hold, asking to edit server.js, with Dozable's neutral frame on the bottom two rows: a thin line, then a dark grey bar with the session's name, this Mac, in control and the key for the menu](https://dozable.com/blog/images/doz-v0.60.55/1-hold-neutral.jpg)

That's Claude Code started with `doz hold claude` in a project folder, waiting for an answer about an edit. Close the
terminal and it keeps waiting. Run `doz hold claude` again in that folder and you're back on the same screen. Both are
on the [stable channel](https://dozable.com/docs/install-upgrade-uninstall) in 0.60.55.

```sh
doz upgrade
cd my-app
doz hold claude
```

The [doz hold post](https://dozable.com/blog/doz-hold) covers the rest: dev servers, test runs, `--watch` and
`doz unhold`.

## A neutral frame

The bottom of every attached terminal belongs to Dozable: which session it is, where it runs, whether you're in
control or watching, and the key for the menu. The new default theme, `neutral`, keeps that out of the way. It's a
dark grey bar with the information on the right, under a thin line when the terminal has 20 rows or more.

Colour only appears when it means something. The bar turns amber when you type while watching (your keys are
ignored), or when you watch a session larger than your window, and red when the program crashes. When the program
ends, the frame stays and says "ended" or "crashed", with the exit code.

If you already chose a theme, you keep it.

## Every theme, side by side

![The theme picker open over the same session: each of the seven themes as a row, neutral first and ticked, each with three colour chips and a preview of its frame](https://dozable.com/blog/images/doz-v0.60.55/2-theme-picker.jpg)

Press Ctrl-] then **t** to open the picker. Each row shows the theme's real frame for your session. The three chips
beside it are its colours for in control, watching, and a key ignored. Move with the arrows, Enter keeps one, and Esc
leaves things as they were. **b** turns the border line on or off for whichever theme you pick.

![The gradient theme: a blue bar fading to the right, with the same thin line above it](https://dozable.com/blog/images/doz-v0.60.55/3-gradient.jpg)

The border line is on by default in every theme. For a one-row frame:

```sh
doz config set ui.terminal_frame_border off
```

## Also fixed

- The animated wordmark on the screen you see when a session isn't running no longer flickers.
- 256-colour terminals show the frame's greys as greys (they came out black), and bar themes reach the last column.
- `doz daemon stop` stays stopped: an open `doz attach` no longer starts the daemon again behind your back, and
  `doz daemon status` only looks.

Upgrade with `doz upgrade`, then press Ctrl-] then **t** in any attached session.
[Terminals and sessions](https://dozable.com/docs/terminals-and-sessions) in the manual has every setting.
