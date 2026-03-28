# Global Entry Appointment Scanner — Wiki

Scan for open Global Entry and NEXUS appointment slots and get notified the moment one appears.

[![CI](https://github.com/JaiminBrahmbhatt/Global-Entry-Appointment-Scanner/actions/workflows/ci.yml/badge.svg)](https://github.com/JaiminBrahmbhatt/Global-Entry-Appointment-Scanner/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/global-entry-scanner)](https://pypi.org/project/global-entry-scanner/)

---

## Wiki Contents

| Page | Who it's for |
|------|-------------|
| [Installation](Installation) | Everyone — get the tool installed |
| [Quick Start](Quick-Start) | New users — up and running in 2 minutes |
| [Configuration](Configuration) | All options in `config.toml` |
| [Notification Channels](Notification-Channels) | Email, Discord, Slack, SMS, Console setup |
| [CLI Reference](CLI-Reference) | Every command and flag |
| [Python API](Python-API) | Use Scanner directly in your own code |
| [MCP Server](MCP-Server) | AI agent integration (Claude Desktop, etc.) |
| [Claude Code Skill](Claude-Code-Skill) | Ask Claude to find slots for you |
| [Developer Guide](Developer-Guide) | Architecture, testing, contributing |

---

## What it does

Global Entry enrollment centers release appointment slots irregularly — they can appear and fill within minutes. This tool polls the CBP Trusted Traveler Program API on a configurable interval (default: every 15 minutes) and fires a notification the moment a new slot appears at any of your selected locations.

```
global-entry-scanner setup   # one-time wizard: pick cities + notification channels
global-entry-scanner scan    # start polling — runs until you press Ctrl+C
```

Supports **console**, **email**, **Discord**, **Slack**, and **SMS** notifications. All channels fire concurrently — one failure never blocks the others.
