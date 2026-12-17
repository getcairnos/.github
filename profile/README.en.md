<div align="center">

[简体中文](https://github.com/getcairnos/.github/blob/main/profile/README.md) | [繁體中文 (香港)](https://github.com/getcairnos/.github/blob/main/profile/README.zh-HK.md) | **English**

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg">
  <img alt="CairnOS" src="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# Cairn AI Router — Stop burning money on AI, and stay online when the network wobbles

</div>

---

> In one line: every AI request at home or in the office goes through Cairn first. The same question is never billed twice, long chats use prompt caching automatically, spending stops at the limit you set, and a network blip or a crashed plugin won't cost you a second charge or knock you offline.

**The routing system that shows AI the way.** Self-evident routing. A router's job is to pick the right path and keep the network steady — no noise, no drama. That idea is how we build the system, and where the name comes from.

---

## The moments that hurt most

- The network blips, the answer stops halfway, your tool retries, and you pay twice for the same question;
- Every turn of a long chat resends the whole history, and your credits drain fast;
- A script or plugin loops overnight and burns a month of quota before anyone notices;
- The bill arrives and nobody can tell which device, tool or model spent it;
- One plugin takes the whole network down, or one wrong setting locks you out.

An ordinary router just forwards traffic; it never asks whether a request is worth paying for. Cairn sits between you and AI: it stops the wasted spend first, then keeps the line up.

## Three reasons to remember it

### Thrifty · Spend less, waste nothing, with a gate before you spend
- **No wasted spend**: send the same request again while it is still running and it joins the first one, billed once; an identical request within 10 seconds of a finished answer is replayed at no cost; if the client drops, the call keeps running for 20 seconds so a reconnect picks up the result without paying again.
- **Spend less**: for models that support prompt caching, Cairn adds cache breakpoints automatically, so the repeated part of a long chat is billed at about a tenth of the input price under the provider's rules; a session stays on one model so the cache isn't thrown away; you can also cap reasoning tokens per scenario.
- **A gate before you spend**: set daily and monthly limits globally or per device, scenario, account or provider; each request is estimated before it goes out and blocked if it would go over; spend spikes over 5 minutes or an hour and retry storms raise an alert or, if you choose, trip a breaker; requests never slip onto a pricier model or from a free account to a paid reseller; and an account that is out of credit isn't retried in vain.
- **See where it goes**: every call is booked to a device, sub-key and model, and a five-signal spend radar points to the leaks: spend spikes, duplicate requests, reasoning-ratio drift, large prompts missing the cache, and caches that are written but never read.

*Evidence: native OpenAI and Anthropic dual-protocol local endpoints, unified cloud and local models (Ollama, vLLM and more); one-click setup for Claude Code and Cursor; single-flight dedupe, 10-second zero-cost replay, 20-second reconnect grace; automatic Prompt cache breakpoints and sticky session routing; daily and monthly hard budgets, spend breakers and a price guard; peak/off-peak and Batch accounting.*

### Steady · Network blips, plugin crashes, bad settings: none of them stop you
- **AI streams don't drop**: long answers send a heartbeat every 15 seconds so clients don't time out and retry; dual-WAN failover switches to the backup line after 3 failed checks; BBR, fq_codel and CAKE cut latency out of the box.
- **The system survives tinkering**: every plugin runs in its own sandbox and is cut off automatically if it keeps crashing; configuration snapshots and undo let you roll back any change; network changes come with a 60-second confirmation window and roll back if unconfirmed; an upgrade that fails its self-check rolls back; repeated failed boots drop into safe mode.

*Evidence: a lean core with per-plugin sandboxes on OpenWrt, automatic circuit-breaking for crashing plugins, an independent rollback watchdog, signed upgrades with post-install self-check, automatic safe mode after repeated failed boots, dual-WAN active/standby failover.*

### Smart · Plain language is enough
Open standard interfaces and MCP, with a web UI built for AI structured recognition. You don't need to know network parameters — say what you need and AI investigates and configures. Every step is a transparent white box you can open and verify, and undo a change when you want.

*Evidence: every AI write returns a structured change receipt, with spotlight jump-to-verify on the exact setting — fully inspectable and reversible.*

## More than saving — build the feature you want

No waiting on the next release, no gamble on mystery plugins. On the open plugin spec, **let AI build the feature you need**: it runs isolated from the core, hot-updates without a firmware flash, and uninstalls cleanly. The App Market and Cairn AI Assistant ship as decoupled default plugins, on by default and easy to switch off.

## Where the name comes from

- **Cairn / CairnOS** is the stack of stones hikers leave at a fork in the trail to mark the way — the waymarker standing on the path. `C·AI·R·N` expands to **Connected AI Routing Network**, with AI sitting naturally in the middle of the word.
- Its Chinese counterpart comes from the *Records of the Grand Historian*: "Peach and plum trees don't speak, yet a path forms beneath them." A path is what a router chooses — get the route right, hold the line steady, and people find their way.

## Who it's for

- Developers on Claude Code, Cursor and similar tools who keep running out of credits;
- Teams and families sharing AI accounts who want to see who spent what and set a cap for each;
- Homes and offices tired of plugin conflicts and random outages;
- Anyone who wants AI to run the configuration but still see and undo every step.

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
