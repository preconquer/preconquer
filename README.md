<div align="center">

<img src="assets/icon.png" width="128" height="128" alt="Preconquer app icon">

# Preconquer

**End-to-end workplace for AI agents**

Run Claude Code, Codex, Antigravity, Grok, and Muse side by side on your computer. Say once what "done" means — Preconquer runs the agents, checks the results, and keeps every project, live screen, and workflow in one desktop app.

![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-black)
![Agents](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Codex%20%7C%20Antigravity%20%7C%20Grok%20%7C%20Muse-blue)

**[Download for macOS](https://goyodrive.com/download/Preconquer.dmg)** · **[Windows](https://goyodrive.com/download/Preconquer-Setup.exe)** · **[Linux (.deb)](https://goyodrive.com/download/Preconquer.deb)**

[Download](#download) · [Why Preconquer](#why-preconquer) · [How a mission works](#how-a-mission-works) · [Features](#features) · [Feedback & Issues](#feedback--issues)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.png">
  <img src="assets/hero-dark.png" width="100%" alt="Preconquer: missions in the sidebar, an agent terminal in the middle, and the live page it is operating on the right">
</picture>

<img src="assets/demo.gif" width="100%" alt="Preconquer mission demo: one prompt, agents working in parallel, and automated verification">

<sub>Recorded in the desktop app on a demo project.</sub>

</div>

## Download

Download a signed installer (free during early access):

| Platform | Installer | Install |
|---|---|---|
| **macOS** (Apple silicon, macOS 13+) | [Preconquer.dmg](https://goyodrive.com/download/Preconquer.dmg) | Open the disk image, drag **Preconquer** to Applications, and launch it (Apple notarized). |
| **Windows** (64-bit, Windows 10/11) | [Preconquer-Setup.exe](https://goyodrive.com/download/Preconquer-Setup.exe) | Run the installer and open **Preconquer** from Start. |
| **Linux** (64-bit) | [Preconquer.deb](https://goyodrive.com/download/Preconquer.deb) | Install with your package manager and open **Preconquer** from the application menu. |

All installers are also available on the [Preconquer download page](https://goyodrive.com/product/preconquer/#download).

Works with **Claude Code**, **Codex**, **Antigravity**, **Grok**, and **Muse** installed on your machine. Preconquer supports 40 languages and automatically follows your system language.

## Why Preconquer

Running one coding agent is straightforward. Running several at once quickly turns into a coordination problem: scattered terminals, unclear progress, and constant context switching just to see which session needs your input.

Preconquer was built to make working with multiple agents feel calm, visible, and reliable:

- **Decide once, or let it run automatically.** In *Ask* mode, you pick the completion criteria up front; in *Auto* mode, the agent sets them for you. Nothing pauses for unnecessary check-ins after that.
- **Automated verification.** Every criterion comes with a concrete check. Preconquer runs the checks itself and sends any failure straight back to the same session until every requirement passes.
- **Parallel missions from a single prompt.** Large tasks can be split into independent missions, each running in its own isolated workspace while respecting dependencies between steps.
- **See what your agents see.** Every web page and desktop window an agent operates streams live next to its terminal.
- **Zero interference with your screen or keyboard.** Agents interact with browser windows on a virtual display and desktop apps in the background — without moving your cursor, stealing window focus, or overwriting your clipboard.
- **Sessions outlive the app.** Quit, update, and relaunch anytime: your agents and terminals keep running continuously.
- **Light on system memory.** Built as a native desktop app using the system web view, with idle tab sleeping and live memory visibility in the sidebar.

## How a mission works

```
you: describe the goal ─▶ pick completion criteria (Ask or Auto) ─▶ agent works in an isolated workspace
                                                                                  │
         done, with results in a notification ◀─ all checks pass ◀─ Preconquer runs the checks
                                                                                  │ a check fails
                                                                                  ▼
                                                              the same session fixes it automatically
```

Each criterion on a mission page gets an explicit status (`✓` passed, `✗` failed, `–` not checked), so completion is grounded in verified checks rather than self-reported summaries.

## Features

| Feature | Description |
|---|---|
| **Missions** | Isolated workspace per mission with clear completion criteria and automated verification before finishing. |
| **Bots** | Named teammates (such as `@reviewer`) that live inside your projects. Mention one in a channel and it picks up the request as a mission and replies in the same thread — even without an open session. |
| **Live agent screens** | Live streams of agent Google Chrome windows in the right pane's Screens tab. Click directly inside the panel to sign in or complete a handoff whenever needed. |
| **Chrome Browser Use** | Agents operate dedicated windows of your real Google Chrome on a virtual display via screenshots and coordinates, so your existing logins, passkeys, and extensions work without taking over your cursor or focus. |
| **Multi-agent terminals & fallback** | Run plain terminals and multiple AI agents per project. When an agent hits its usage limit, workflows and bots automatically continue on another available account or agent. |
| **Waiting indicators** | Any session that needs your input surfaces a bell in the sidebar, tab bar, Dock, and system notification. |
| **Issues, channels, DMs & docs** | A shared project hub for you and your agents. Track missions on the board, mention agents in channels, and leave inline comments on documents. |
| **Workflows** | Combine shell steps and agent instructions into one-click or scheduled routines (interval, daily, or weekly) that run even while the app is closed. |
| **Calendar** | Unified monthly calendar showing scheduled events, issue due dates, and imported `.ics` feeds. |
| **Persistent memory** | Agents remember your lasting preferences and workflow habits across sessions and projects, with full visibility and control in Settings. |
| **Encrypted vault** | Store logins, SSH keys, notes, and environment variables per project with AES-GCM encryption backed by your system Keychain. |
| **iPhone companion app** | Scan a QR code from your Mac to view projects, missions, issues, and channels on your phone over local Wi-Fi, with push notifications for agent messages and reminders. |
| **Usage & memory monitor** | Keep an eye on agent usage limits and app memory footprint directly at the bottom of the sidebar. |

## Feedback & Issues

This repository is the public home for Preconquer demos, product overview, and community feedback. **Source code is not hosted here.**

Have a bug to report, a feature idea, or feedback on the app?

- **[Report a bug](https://github.com/preconquer/preconquer/issues/new?template=bug_report.yml)**
- **[Request a feature](https://github.com/preconquer/preconquer/issues/new?template=feature_request.yml)**
- **[Browse all issues](https://github.com/preconquer/preconquer/issues)**

---

<sub>Preconquer is proprietary software, all rights reserved. Claude, Codex, Antigravity, Grok, and Muse are trademarks of their respective owners; Preconquer is not affiliated with them.</sub>
