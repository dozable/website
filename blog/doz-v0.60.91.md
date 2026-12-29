---
title: "Dozable 0.60.91 - the attach screens keep their colour — Dozable blog"
description: "Dozable 0.60.91 is on the stable channel. The screens doz attach draws itself (the banner, the Ctrl-] menu, the frame and the panel of a program that has ended) were drawn without colour when the attach was started with -q, which is how Deckosaurus opens its held tabs. They keep their colour now."
date: 2026-12-30
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.91
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.91 - the attach screens keep their colour

*30 December 2026 · Release news*

A small fix, on the [stable channel](https://dozable.com/docs/install-upgrade-uninstall) now as 0.60.91.

```sh
doz upgrade
```

## What was grey

`doz attach` draws some screens of its own around the program you attach to: the Dozable banner, the Ctrl-] menu, the
frame on the bottom row, the panel that shows when a program has ended, and the session picker. With `-q` (`--quiet`)
they were all drawn without colour.

That was the rule for every command: `-q` or `--json` meant plain output, meant for scripts. An attach is not a script,
though, and Deckosaurus started its held tabs with `-q` to skip a check that used to be slow, so every held tab lost its
colour. The programs inside the tabs, Claude Code and agy, kept theirs, because they choose their own colours.

## What changed

`doz attach` and `doz hold` now draw their own screens in colour on a terminal, even with `-q`. `-q` still hides their
notes. Everything else that turns colour off still does:

- `--no-color`, or `--color never`;
- the setting `ui.color` (or `$DOZ_COLOR`);
- `NO_COLOR`, or a terminal that says it is dumb;
- `--json`.

Every other command keeps the old rule: with `-q`, its output is plain. The
[settings reference](https://dozable.com/docs/settings-reference) says so under `ui.color`.

A tab that was already open when you upgraded keeps its old attach until it attaches again. Press Ctrl-] d and run
`doz attach @mac SESSION`, or reopen the app it runs in. The session itself carries on throughout.
