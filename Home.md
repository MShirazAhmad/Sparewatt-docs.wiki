<p align="center"><img src="images/icon.png" width="128" alt="Sparewatt icon"></p>

<h1 align="center">Sparewatt documentation</h1>

<p align="center">How to use Sparewatt, the macOS menu bar app that shows what your Mac's processor, graphics, memory, storage, battery and power are doing — and helps you keep battery time for the things you actually use.</p>

<p align="center"><img src="images/screenshots/dashboard-overview.png" width="900" alt="Sparewatt dashboard"></p>

This repository holds **documentation only** — no app code. The app itself lives in its own repository.

## Why I built Sparewatt

I used to pay for several small Mac apps, each for a feature or two: one for clipboard history, one for drag and
drop, another for power management. My 16-inch MacBook Pro (2021) has an M1 Max chip and 64 GB of memory, and I work it hard.
As soon as I unplugged it, the battery ran out in about an hour — even though its battery health was above 90%.

So I started listing what I actually needed. When I need the battery to last, which app should I close? Which apps
can keep running without costing much? What is quietly draining it right now? I kept asking an AI coding assistant to
add one more feature, then another, and along the way those small requests became an app of my own.

Today Sparewatt helps the same Mac last **more than five hours on battery**. It also lets me run heavy work safely:
offline AI models that keep the graphics chip at 100%, and MCP servers (the small services AI assistants connect to)
that I turn on and off with **[Switches](Switches)** — and that can switch themselves off when I unplug. When
something power-hungry is running, Sparewatt [shows me which app or service it is](Power#power-per-app-share-of-battery-drain), and I can
[hunt it down and stop it](Who-is-using-it#look-closer-then-quit-or-force-quit).

## Features

**[Every feature in detail](Features)** — purpose, what it does, use cases, benefits, settings and limits, with a
catalogue and everyday scenarios ("a full day on battery", "the battery drops overnight", "running local AI models").

| Area | Page |
|---|---|
| Menu bar: readings, grouped item with outline, hover panels, colours, warnings | [Menu bar](Menu-bar) |
| Processor, graphics, memory | [Processor, graphics and memory](Processor-graphics-and-memory) |
| Temperature and fans, network, storage space | [Temperature, network and storage space](Temperature-network-and-storage-space) |
| Named processes, quitting, background normals, Watchlist | [Who is using it](Who-is-using-it) |
| Battery state, charge plan, wear, overnight drain | [Battery](Battery) |
| Power flow, USB power out, power per app, idle apps | [Power](Power) |
| Energy modes, On Battery settings, Extreme Saver, profiles | [Power controls](Power-controls) |
| Every notification | [Alerts and notifications](Alerts-and-notifications) |
| Latest File, Shelf, caches, Downloads tidy-up, clipboard | [Files and storage](Files-and-storage) |
| Local services on/off | [Switches](Switches) |
| Dashboard, Mac health, history, Startup Items, This App | [Dashboard, history and this app](Dashboard-history-and-this-app) |
| AI Assistant: an MCP server for Claude Code, Codex and other assistants | [AI Assistant](AI-Assistant) |

## Guide

| Page | What it covers |
|---|---|
| [Getting started](Getting-started) | install, first launch, the unsigned-app warning, updating from 1.4 |
| [Menu bar and panels](Using-the-menu-bar) | the menu bar item, hover panels, what each part shows |
| [Battery and power](Using-battery-and-power) | power per app, idle-app suggestions, charge plan, wear, charger and sleep checks |
| [Controls](Using-the-controls) | energy modes, On Battery settings, Extreme Saver, profiles, Watchlist, Switches, alerts |
| [Files and storage](Using-files-and-storage) | Latest File, the Shelf, Downloads tidy-up, caches, folder sizes, clipboard |
| [Dashboard and history](Using-the-dashboard-and-history) | the dashboard window, history charts, battery stretches, CSV export, Mac health |
| [How the estimates work](How-the-estimates-work) | energy impact, watts per app, battery time gained, the idle-app rule |
| [Privacy and permissions](Privacy-and-permissions) | what stays on your Mac, which prompts appear and why |
| [Troubleshooting](Troubleshooting) | hidden menu bar item, missing readings, password and permission prompts |

## Reference

- [Keyboard shortcuts](Keyboard-shortcuts)
- [Where Sparewatt keeps its data](Data-files)
- [Changelog](Changelog)
- [Research](Research) — notes on similar Mac apps and what their users complain about, written while designing Sparewatt

## Screenshots

| Processor | Memory | Temperature & fans |
|---|---|---|
| <img src="images/screenshots/panel-cpu.png" width="260"> | <img src="images/screenshots/panel-memory.png" width="260"> | <img src="images/screenshots/panel-temperature.png" width="260"> |

| Battery | Power | Graphics | Network |
|---|---|---|---|
| <img src="images/screenshots/panel-battery.png" width="200"> | <img src="images/screenshots/panel-power.png" width="200"> | <img src="images/screenshots/panel-graphics.png" width="200"> | <img src="images/screenshots/panel-network.png" width="200"> |

| History | On Battery settings |
|---|---|
| <img src="images/screenshots/dashboard-history.png" width="440"> | <img src="images/screenshots/dashboard-on-battery.png" width="440"> |

Screenshots were taken before the rename; apart from the name, the app looks the same.

## License

Sparewatt is **free to download and use**. It is not open source: its code is private, and all rights are reserved.
You may share the official download unchanged and free of charge; you may not sell it, distribute changed copies, or
reverse engineer it. It comes as is, without warranty. These pages are © 2026 Shiraz Ahmad.
