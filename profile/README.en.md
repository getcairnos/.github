<div align="center">

🌐 [简体中文](https://github.com/getcairnos/.github/blob/main/profile/README.md) | [繁體中文 (香港)](https://github.com/getcairnos/.github/blob/main/profile/README.zh-HK.md) | **English**

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg">
  <img alt="CairnOS" src="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# CairnOS — The Smart Routing OS Built for AI

**The routing system that shows AI the way. A waymarker at every fork. Every AI flow takes its own path.**

</div>

---

> **The biggest fear of tinkering with a router is bringing down your entire office or home network.** Traditional router systems suffer from fragile cores and conflicting plugins—one bad install can crash the whole network. **CairnOS solves this from the architecture up:**

## Four Core Pillars

### 1. Microkernel Architecture: Rock-Solid Stability—Tinker Without Breaking the Network
Built on the mature OpenWrt ecosystem, the **CairnOS Microkernel** cleanly isolates the core networking base from upper-layer extensions. With a lean, conflict-free core, configuration snapshots, and one-click undo recovery, your router stays rock-solid and online 24/7 no matter how much you customize it.

### 2. Open Interfaces & Native AI Guidance: Let AI Truly Operate Your Router
On top of the microkernel, CairnOS exposes clean standard interfaces and **MCP capabilities** so AI can directly invoke router controls. Even the WebUI is built with **AI guidance and structured recognition**—describe what you want in plain language to safely diagnose and configure your network, with full white-box visibility, step-by-step verification, and one-click rollback.

### 3. One-Click AI Custom Plugins: Need a Feature? Have AI Build It
Love customizing or need a specialized workflow? No need to wait for official updates or gamble on conflicting third-party packages. Built on CairnOS's open plugin specification, **have AI generate your own custom plugin in one click**—running isolated without touching the core OS, hot-updatable without reflashing firmware, and cleanly removable with zero leftovers.

### 4. Multi-Mode AI Access, Compute Sharing, Long-Connection Protection & Full-Link Cost Control
- **Multi-Mode Access & Desktop Compute Sharing**: Native dual OpenAI and Anthropic local endpoints unify cloud models and LAN self-hosted models (Ollama / LM Studio) for one-click setup in Claude Code, Cursor, Windsurf, and Cherry Studio. Pair with the Desktop Companion to share idle LAN computers as online compute nodes (zero firewall ports opened), with per-device sub-keys and 6-digit self-service pairing across LAN or remote mesh networks.
- **Long-Connection Protection**: Eliminates hard streaming timeouts with 15-second event-boundary-safe SSE heartbeats, single-flight deduplication, disconnect grace resumption, and short-window zero-cost replay—long reasoning runs never drop, and retries never double-charge.
- **Full-Link Cost Saving & Anti-Overspend Guardrails**: Automatic Prompt cache breakpoint injection and sticky session routing maximize upstream cache hits; multi-provider list-price & peak/off-peak/Batch accounting, hard daily/monthly budgets across global/device/scene/account/provider dimensions, and five anomaly & cache-waste radars automatically alert or circuit-break runaway spend.

## Enterprise-Grade Capabilities

- **Ready Out of the Box**: The "100-Point AI Guardian" health dashboard gives instant visibility; both the App Store and Cairn AI Assistant ship as decoupled default core plugins—enabled at factory with hot updates, and freely toggleable on demand.
- **Anti-Drift & Zero-Leak Perimeter**: 1-to-1 exit IP anchoring with sub-second circuit breaking on unexpected drift (prefer clean cutoff over silent drift), 5-minute active witness checks with exportable zero-leak witness reports, bidirectional `MAC↔IP` anti-drift locks, new-device admission approval, and multi-subnet isolation.

## The Story Behind `Cairn`

- **Waymarker at the Fork**: A *cairn* is a stack of stones hikers build at mountain forks to guide travelers safely onto the right trail—silent, steady, and dependable.
- **Built Around AI**: **`AI`** sits naturally at the heart of the word **`C·AI·R·N`**—**C**onnected **AI** **R**outing **N**etwork.

## Ecosystem Repositories

| Repository | Role | Description |
| --- | --- | --- |
| [`getcairnos/router`](https://github.com/getcairnos/router/blob/main/README.en.md) | **OS & Firmware** | CairnOS AI Router firmware releases, documentation, FAQ, and issue tracker |
| [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.en.md) | **Official App Registry** | Pure-white plugin registry (`registry.json`), open plugin schema, and on-demand extensions |
| [`getcairnos/desktop`](https://github.com/getcairnos/desktop) | **Desktop Companion** | Desktop companion tool for LAN device discovery, local status sync, and quick management |
| [`getcairnos/extension`](https://github.com/getcairnos/extension) | **Browser Extension** | Lightweight browser companion for live status overview, quick policy switching, and admin shortcuts |

## Quick Links

- **Firmware Releases**: [`getcairnos/router/releases`](https://github.com/getcairnos/router/releases)
- **Official Plugin Registry**: [`getcairnos/apps/registry.json`](https://github.com/getcairnos/apps/blob/main/registry.json)
- **Quick Start Guide**: [`QUICK_START.md`](https://github.com/getcairnos/router/blob/main/docs/QUICK_START.md)
- **FAQ**: [`FAQ.md`](https://github.com/getcairnos/router/blob/main/docs/FAQ.md)
- **Issues & Feedback**: [`getcairnos/router/issues`](https://github.com/getcairnos/router/issues)
- **Open Source Compliance**: [`OPEN_SOURCE_COMPLIANCE.md`](https://github.com/getcairnos/router/blob/main/docs/OPEN_SOURCE_COMPLIANCE.md)
