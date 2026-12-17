<div align="center">

[简体中文](https://github.com/getcairnos/.github/blob/main/profile/README.md) | [繁體中文 (香港)](https://github.com/getcairnos/.github/blob/main/profile/README.zh-HK.md) | **English**

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg">
  <img alt="CairnOS" src="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# Cairn AI Router — Let AI run your network, without the crashes or the bill shock

</div>

---

> In one line: a router brave enough to let AI take the wheel, stable enough to survive anything you throw at it, and smart enough to keep your AI spend in check. Tell it what you need in plain language. If something goes wrong, take it back.

**The routing system that shows AI the way.** Self-evident routing. A router's job is to pick the right path and keep the network steady — no noise, no drama. That idea is how we build the system, and where the name comes from.

---

## Three moments you know too well

- Install one plugin and the whole house loses internet — the meeting drops, the kids' class freezes;
- You want to change one network setting, but you're afraid one mistake will lock you out of the admin page;
- Your AI tools get more useful every month, until the bill arrives — and you can't tell where the money went.

A traditional router bets on every plugin behaving. One bad actor takes down everything.
Cairn changes the bet: errors can't reach the core, AI does the work for you, and your spending stays in view.

## Three reasons to remember it

### Steady · Tinker all you want, it won't crash
The core network base is fully isolated from everything on top. A bad plugin can't take down the whole network; configuration snapshots and undo let you roll back any change. Network changes come with a 60-second confirmation window and restore themselves if you don't confirm; an upgrade that fails its post-install self-check rolls back to the previous version. Steady, 7×24.

*Evidence: a lean core with per-plugin sandboxes on OpenWrt, automatic circuit-breaking for crashing plugins, an independent rollback watchdog, signed upgrades with post-install self-check, automatic safe mode after repeated failed boots, dual-WAN active/standby failover.*

### Smart · Plain language is enough
Open standard interfaces and MCP, with a web UI built for AI structured recognition. You don't need to know network parameters — say what you need and AI investigates and configures. Every step is a transparent white box you can open and verify, and undo a change when you want.

*Evidence: every AI write returns a structured change receipt, with spotlight jump-to-verify on the exact setting — fully inspectable and reversible.*

### Thrifty · Use AI without wincing at the bill
Local models running on computers in your home or office (such as Ollama or vLLM) plug in alongside cloud models. Cache hits get optimized automatically so long conversations cost less. Real-time multi-dimensional accounting meets hard budget caps, with alerts or breakers on abnormal spend. Long reasoning doesn't get cut off, and a retry doesn't cost you twice.

*Evidence: native OpenAI and Anthropic dual-protocol local endpoints, unified cloud and self-hosted models (Ollama, vLLM and more), 15-second SSE event-boundary heartbeat, single-flight dedupe, graceful reconnect with short-window zero-cost replay, peak/off-peak and Batch accounting, five-signal spend radar.*

## More than saving — build the feature you want

No waiting on the next release, no gamble on mystery plugins. On the open plugin spec, **let AI build the feature you need**: it runs isolated from the core, hot-updates without a firmware flash, and uninstalls cleanly. The App Market and Cairn AI Assistant ship as decoupled default plugins, on by default and easy to switch off.

## Where the name comes from

- **Cairn / CairnOS** is the stack of stones hikers leave at a fork in the trail to mark the way — the waymarker standing on the path. `C·AI·R·N` expands to **Connected AI Routing Network**, with AI sitting naturally in the middle of the word.
- Its Chinese counterpart comes from the *Records of the Grand Historian*: "Peach and plum trees don't speak, yet a path forms beneath them." A path is what a router chooses — get the route right, hold the line steady, and people find their way.

## Who it's for

- Homes and offices tired of plugin conflicts and surprise outages;
- People who want AI to really manage configuration, with every step visible and reversible;
- Developers and small teams running many AI tools who care about token cost and budgets.

## Start in three steps

1. Plug the modem or ISP line into WAN, your computer into LAN (Wi-Fi models also expose default SSIDs `OpenWrt` / `OpenWrt-5G`, password `12345678`).
2. Open the management address in a browser, set the admin password and connectivity.
3. Check the 100-point AI health dashboard, or just tell the Cairn AI Assistant what you need.

Full steps: **[Quick Start](https://github.com/getcairnos/router/blob/main/docs/QUICK_START.md)**. Stuck: **[FAQ](https://github.com/getcairnos/router/blob/main/docs/FAQ.md)**.

## Ecosystem and links

- System and firmware: [`getcairnos/router`](https://github.com/getcairnos/router/blob/main/README.en.md) · downloads and changelog: [Releases](https://github.com/getcairnos/router/releases)
- First supported devices: LinkEase EasePi R1 (ARM64, wired-only), Cudy TR3600 (wireless)
- App market and plugins: [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.en.md) · official index: [`registry.json`](https://github.com/getcairnos/apps/blob/main/registry.json)
- Desktop companion and browser extension: planned
- Telegram announcements: [@getcairnos](https://t.me/getcairnos) for releases, changelogs and new-device news
- Telegram community: [@getcairnos_chat](https://t.me/getcairnos_chat) for Q&A and tips from other users
- Telegram assistant: [@cairnos_bot](https://t.me/cairnos_bot) for demos, supported devices and trial requests
- Feedback: [Issues](https://github.com/getcairnos/router/issues) · open-source compliance: [OPEN_SOURCE_COMPLIANCE.md](https://github.com/getcairnos/router/blob/main/docs/OPEN_SOURCE_COMPLIANCE.md)
