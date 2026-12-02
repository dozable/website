---
title: "Dozable 0.60.19 - workspace groups — Dozable blog"
description: "Dozable 0.60.19 gathers workspaces into groups under one manager, brings agents you already run under Dozable, and keeps your agents working through an upgrade."
date: 2026-12-02
topics: [release-news]
url: https://dozable.com/blog/doz-v0.60.19
image: https://dozable.com/og-image.png
source: "Dozable blog"
---
# Dozable 0.60.19 - workspace groups

*2 December 2026 · Release news*

![Workspace groups, step by step: separate workspaces each with a manager; a group manager arrives on the roof; the workspaces become its floors; a problem in a member's room rises to the group manager and only what needs a person reaches you; the group's defaults, grants and services reach every member; a lead and its helpers split off into a floor of their own](1-group.jpg)

Dozable 0.60.19 adds workspace groups. A group gathers several workspaces under one group manager, an agent that
watches all of them, answers what their own managers can't, and brings to you only what needs a person.

It's on the [stable channel](https://dozable.com/docs/install-upgrade-uninstall) now, as 0.60.19.

## A group and its manager

```
doz group new studio --manager gm
doz group add studio site docs tools
doz group start studio
```

The group manager runs as a kept agent in the group's folder, or takes over one you already have running. It sits in
each member's main room, so a problem with any member's agent reaches it. Settings you give the group with
`doz group edit --defaults` apply to every member, and grants, services and schedules can belong to a whole group.
`doz group show` says who watches each member. [Workspace groups](https://dozable.com/docs/workspace-groups) in the
manual has the rest, including moving helpers into a new workspace with `doz group split`.

## The group, drawn

A group's page in the dashboard draws it as a building: the group on the ground, one floor for each member workspace,
the manager's desk on top. Drag to move it, pinch or ⌘-scroll to zoom, and double-click to fit it again. Each agent is
drawn by the program it runs, with that program's logo on its desk (Claude, Codex, Antigravity, Cursor and Grok), and
clicking one opens its workspace.

## Bring an agent you already run

`doz agent new NAME --from claude:ID` moves a Claude Code conversation you started in a terminal under Dozable. Nothing
changes for it: the same conversation, folder and Remote Control link. Dozable waits for its turn to end before
it moves. [Continue an agent you already run](https://dozable.com/docs/continue-an-agent-you-already-run) explains it.
`doz bot` is now `doz agent`; the old name still works.

## Agents keep working through an upgrade

After `doz upgrade` (or `brew upgrade`) the new daemon adopts every running agent without restarting it, and a message
to a fenced agent arrives straight away. Agents Dozable runs are reached by inbox in their own session, so a question in
a worker's room reaches the worker.

## Also since 0.60.10

- **Fenced workers do their job:** a Fenced Claude Code worker may use every tool without asking, because the fence
  already limits which files and hosts it can reach. A No-fence worker, which acts as you, still asks.
- **No folder-trust stop:** a No-fence Claude agent that you or a trusted agent start no longer stops at Claude's
  "trust this folder?" question.
- **Clearer messages:** a locked login keychain is reported as locked, with how to unlock it, rather than as an
  expired login.

Upgrade with `doz upgrade`, then open a group's page in the dashboard.
