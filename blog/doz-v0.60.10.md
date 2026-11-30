---
title: "Dozable 0.60.10 - the dashboard in your menu bar — Dozable blog"
description: "Dozable 0.60.10 opens the dashboard in the menu bar app's own window, brings back agents you keep after a crash or a restart, and runs your services and schedules for them."
date: 2026-11-30
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.10
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.10 - the dashboard in your menu bar

*30 November 2026 · Release news*

![The Dozable menu, open from its icon in the menu bar: the daemon running at 0.60.10, Start at Login and Open Menu at Login are ticked, then Open Dashboard, Open in Browser and the workspaces](https://dozable.com/blog/images/doz-v0.60.10/1-menu.jpg)

The Dozable menu bar app now opens the dashboard in a window of its own. Choose **Open Dashboard** and one window comes
to the front, signed in, on the page you asked for. Choose it again and the same window comes forward: no new browser
tab each time, no pile of copies to close.

It's on the [stable channel](https://dozable.com/docs/install-upgrade-uninstall) now, as 0.60.10.

## One window, signed in once

![The Dozable Dashboard window in front of a Terminal window, on its Home page](https://dozable.com/blog/images/doz-v0.60.10/2-window.jpg)

The window signs in once with a one-use link from `doz` and keeps that sign-in, so later opens go straight to the page.
A workspace's **Open** in the menu opens its page in the same window. Links that leave the dashboard open in your
browser, and **Open in Browser** is still there if you prefer a tab.

When the app started the dashboard for its window, it stops it again once you quit and no page of it is open. A
`doz ui` you started yourself is never stopped.

## In the Dock while it's open

![The Dock with the Dozable icon running beside Terminal, under the dashboard window](https://dozable.com/blog/images/doz-v0.60.10/4-dock.jpg)

While the window is open, Dozable has its own icon in the Dock and the app switcher; close the window and it goes back
to being a menu bar item. The app opens at login after you install it (untick **Open Menu at Login** if you'd rather
not), and runs one copy at a time.

## It tells you when something needs you

Agents you keep running now come back by themselves after a crash, a lost login or a restart, on the same conversation.
When one can't — it stopped restarting, its account needs you, or Claude Code is asking a question only you can answer —
the menu shows a row that opens it, and the agent's workspace room shows it too, where its manager reads it.

## Also in 0.60.10

- **Services and schedules:** `doz service` keeps a long-running program up for a workspace or for your Mac, and
  `doz schedule` sends an agent a prompt on a timer, with quiet hours in your time zone. They keep going when the
  agent stops: [Services and schedules](https://dozable.com/blog/services-and-schedules) explains them.
- **Managers look after their helpers:** a workspace's manager sees each helper's problems in the room and can restart
  it or find its conversation again.

Upgrade with `doz upgrade`, then open the menu. [The menu bar app](https://dozable.com/docs/the-menu-bar-app) in the
manual has the details.
