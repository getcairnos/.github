<div align="center">

🌐 **简体中文** | [繁體中文 (香港)](https://github.com/getcairnos/.github/blob/main/profile/README.zh-HK.md) | [English](https://github.com/getcairnos/.github/blob/main/profile/README.en.md)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg">
  <img alt="成蹊 CairnOS" src="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# 成蹊网关（CairnOS）— 专为 AI 打造的智能路由系统

**成蹊 —— 不言自通，多端独立分流 · 为 AI 指路的路由系统**

</div>

---

> **折腾路由器，最怕一顿操作把公司或家里的整个网络全搞瘫痪。** 传统路由器系统底层脆弱、各种插件互相冲突，装错一个功能就可能整机崩溃、全员断网。**成蹊（CairnOS）从底层架构重新解决这件事：**

## 四大核心支柱

### 1. 微内核架构：极度稳定，怎么折腾都不瘫痪
基于成熟广泛的 OpenWrt 生态，打造 **成蹊（CairnOS）微内核架构**，将核心网络底座与上层扩展彻底隔离；底层极简纯净、告别插件冲突，配合配置快照与一键撤回恢复，确保系统极度稳定、刷不死、折腾不崩网，7×24 小时稳稳在线。

### 2. 全面开放接口与原生 AI 引导：让 AI 真正接管路由器
在稳固的微内核之上全面开放标准接口与 **MCP 能力**，支持直接通过 AI 调用路由器各项功能；连管理后台网页都专门做了 **AI 引导与结构化识别**——无需懂复杂网络参数，用大白话告诉 AI 需求即可安全排查与配置，全过程白盒透明、每步可核验、改错一键撤回。

### 3. AI 一键开发定制插件：想要什么功能，让 AI 直接造
喜欢折腾、有个性化需求？无需苦等官方更新，也不用冒险安装来路不明的冲突插件；基于成蹊开放插件体系，**直接让 AI 一键为你开发专属插件**，独立运行不污染主系统、免刷固件热更新、不用随时一键卸载零残留。

### 4. 多模式 AI 调用、算力共享、长连接保护与全链路省钱
- **多模式接入与桌面算力共享**：原生提供 OpenAI 与 Anthropic 双协议本地入口，统一管理云端模型与局域网自建模型（Ollama / LM Studio），支持 Claude Code、Cursor、Windsurf、Cherry Studio 等一键接入；配合电脑助手可将局域网闲置电脑共享为路由器在线算力节点（无需开放防火墙端口），支持局域网/异地组网独立子密钥与 6 位码自助配对。
- **长连接保护**：无流式硬超时截断，内置 15 秒 SSE 事件边界安全心跳、单飞去重、断线宽限续接与短时零成本重放，长推理不断流、重试不花两份钱。
- **全链路省钱与防烧钱止损**：自动 Prompt 缓存优化与会话黏性路由最大化命中上游缓存；支持多厂商刊例价、峰谷与 Batch 精确计账、多维度日/月硬预算上限，以及五重异常消费与缓存雷达自动告警或熔断。

## 更多企业级能力

- **开箱即用**：首页「100 分 AI 智能守护」健康看板一目了然；「应用市场」与「成蹊 AI 助手」作为解耦的默认核心插件，出厂默认启用、支持热更新，也可随时按需停用。
- **防漂移与零泄漏**：1 对 1 出口 IP 锚定与异常漂移秒级熔断（宁可断网绝不乱漂移）、5 分钟主动见证巡检与零泄漏见证报告、双向 `MAC↔IP` 反漂移锁、新设备入网审批与多网段隔离。

## 为什么叫「成蹊」与 `Cairn`

- **中文「成蹊」**：出自《史记》「桃李不言，下自成蹊」。**蹊即小径**——路由器的本分就是选路，不喧哗、不折腾，把路选对、把网守稳，用户自然走上来。
- **英文 `Cairn` / `CairnOS`**：本义是登山者在山间岔路口堆叠的**路标石堆**，正是立在「蹊」上的那个路标；而且 **`AI` 天然嵌在单词正中**，代表互联 AI 路由网络（`C·AI·R·N`）。

## 生态仓库导航

| 仓库 | 定位 | 说明 |
| --- | --- | --- |
| [`getcairnos/router`](https://github.com/getcairnos/router) | **系统与固件主仓** | 成蹊（CairnOS）AI 路由器系统与固件发布、快速上手指南、常见问题与反馈入口 |
| [`getcairnos/apps`](https://github.com/getcairnos/apps) | **官方应用市场与插件生态** | 纯白应用市场索引（`registry.json`）、开放插件规范与按需扩展插件目录 |
| [`getcairnos/desktop`](https://github.com/getcairnos/desktop) | **电脑助手** | 桌面端协同工具，提供局域网设备发现、本地状态联动与快捷管理能力 |
| [`getcairnos/extension`](https://github.com/getcairnos/extension) | **浏览器插件** | 轻量级浏览器伴侣，支持路由状态速览、快捷策略切换与后台直达 |

## 快速入口

- **固件下载与更新日志**：[`getcairnos/router/releases`](https://github.com/getcairnos/router/releases)
- **官方应用市场索引**：[`getcairnos/apps/registry.json`](https://github.com/getcairnos/apps/blob/main/registry.json)
- **新手快速上手**：[`QUICK_START.md`](https://github.com/getcairnos/router/blob/main/docs/QUICK_START.md)
- **常见问题与排障**：[`FAQ.md`](https://github.com/getcairnos/router/blob/main/docs/FAQ.md)
- **问题反馈与功能建议**：[`getcairnos/router/issues`](https://github.com/getcairnos/router/issues)
- **开源合规与第三方声明**：[`OPEN_SOURCE_COMPLIANCE.md`](https://github.com/getcairnos/router/blob/main/docs/OPEN_SOURCE_COMPLIANCE.md)
