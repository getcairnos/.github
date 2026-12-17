<div align="center">

🌐 [简体中文](https://github.com/getcairnos/.github/blob/main/profile/README.md) | **繁體中文 (香港)** | [English](https://github.com/getcairnos/.github/blob/main/profile/README.en.md)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg">
  <img alt="成蹊 CairnOS" src="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# 成蹊網關（CairnOS）— 專為 AI 打造的智能路由系統

**成蹊 —— 不言自通，多端獨立分流 · 為 AI 指路的路由系統**

</div>

---

> **折騰路由器，最怕一輪操作把公司或家裡的整個網絡全部搞癱瘓。** 傳統路由器系統底層脆弱、各種插件互相衝突，裝錯一個功能就可能整機崩潰、全員斷網。**成蹊（CairnOS）從底層架構重新解決這件事：**

## 四大核心支柱

### 1. 微核心架構：極度穩定，怎麼折騰都不癱瘓
基於成熟廣泛的 OpenWrt 生態，打造 **成蹊（CairnOS）微核心架構**，將核心網絡底座與上層擴充徹底隔離；底層極簡純淨、告別插件衝突，配合設定快照與一鍵撤回恢復，確保系統極度穩定、刷不死、折騰不崩網，7×24 小時穩穩在線。

### 2. 全面開放介面與原生 AI 引導：讓 AI 真正接管路由器
在穩固的微核心之上全面開放標準介面與 **MCP 能力**，支援直接透過 AI 呼叫路由器各項功能；連管理後台網頁都專門做了 **AI 引導與結構化識別**——無須懂複雜網絡參數，用日常語言告訴 AI 需求即可安全排錯與設定，全過程白盒透明、每步可核對、改錯一鍵撤回。

### 3. AI 一鍵開發訂製插件：想要甚麼功能，讓 AI 直接造
喜歡折騰、有個人化需求？無須苦等官方更新，也不用冒險安裝來歷不明的衝突插件；基於成蹊開放插件體系，**直接讓 AI 一鍵為你開發專屬插件**，獨立運行不污染主系統、免刷韌體熱更新、不用隨時一鍵卸載零殘留。

### 4. 多模式 AI 呼叫、算力共享、長連接保護與全鏈路省錢
- **多模式接入與桌面算力共享**：原生提供 OpenAI 與 Anthropic 雙協議本地入口，統一管理雲端模型與區域網絡自建模型（Ollama / LM Studio），支援 Claude Code、Cursor、Windsurf、Cherry Studio 等一鍵接入；配合電腦助手可將區域網絡閒置電腦共享為路由器在線算力節點（無須開放防火牆端口），支援區域網絡／異地組網獨立子密鑰與 6 位碼自助配對。
- **長連接保護**：無串流硬超時截斷，內置 15 秒 SSE 事件邊界安全心跳、單飛去重、斷線寬限續接與短時零成本重放，長推理不斷流、重試不花兩份錢。
- **全鏈路省錢與防燒錢止損**：自動 Prompt 緩存優化與會話黏性路由最大化命中上游緩存；支援多廠商刊例價、峰谷與 Batch 精確記賬、多維度日／月硬預算上限，以及五重異常消費與緩存雷達自動告警或熔斷。

## 更多企業級能力

- **開箱即用**：首頁「100 分 AI 智能守護」健康看板一目了然；「應用市集」與「成蹊 AI 助手」作為解耦的預設核心插件，出廠預設啟用、支援熱更新，亦可隨時按需停用。
- **防漂移與零洩漏**：1 對 1 出口 IP 錨定與異常漂移秒級熔斷（寧可斷網絕不亂漂移）、5 分鐘主動見證巡檢與零洩漏見證報告、雙向 `MAC↔IP` 反漂移鎖、新裝置入網審批與多網段隔離。

## 為何名為「成蹊」與 `Cairn`

- **中文「成蹊」**：出自《史記》「桃李不言，下自成蹊」。**蹊即小徑**——路由器的本分就是選路，不喧嘩、不折騰，把路選對、把網絡守穩，用戶自然會走上來。
- **英文 `Cairn` / `CairnOS`**：本義是登山者在山間岔路口堆疊的**路標石堆**，正是立在「蹊」上的那個路標；而且 **`AI` 天然嵌在單詞正中**，代表互聯 AI 路由網絡（`C·AI·R·N`）。

## 生態倉庫導覽

| 倉庫 | 定位 | 說明 |
| --- | --- | --- |
| [`getcairnos/router`](https://github.com/getcairnos/router/blob/main/README.zh-HK.md) | **系統與韌體主倉** | 成蹊（CairnOS）AI 路由器系統與韌體發佈、快速上手指南、常見問題與回饋入口 |
| [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.zh-HK.md) | **官方應用市集與插件生態** | 純白應用市集索引（`registry.json`）、開放插件規範與按需擴充插件目錄 |
| [`getcairnos/desktop`](https://github.com/getcairnos/desktop) | **電腦助手** | 桌面端協同工具，提供區域網絡裝置探索、本地狀態聯動與快捷管理能力 |
| [`getcairnos/extension`](https://github.com/getcairnos/extension) | **瀏覽器插件** | 輕量級瀏覽器伴侶，支援路由狀態速覽、快捷策略切換與後台直達 |

## 快速入口

- **韌體下載與更新日誌**：[`getcairnos/router/releases`](https://github.com/getcairnos/router/releases)
- **官方應用市集索引**：[`getcairnos/apps/registry.json`](https://github.com/getcairnos/apps/blob/main/registry.json)
- **新手快速上手**：[`QUICK_START.md`](https://github.com/getcairnos/router/blob/main/docs/QUICK_START.md)
- **常見問題與排錯**：[`FAQ.md`](https://github.com/getcairnos/router/blob/main/docs/FAQ.md)
- **問題回饋與功能建議**：[`getcairnos/router/issues`](https://github.com/getcairnos/router/issues)
- **開源合規與第三方聲明**：[`OPEN_SOURCE_COMPLIANCE.md`](https://github.com/getcairnos/router/blob/main/docs/OPEN_SOURCE_COMPLIANCE.md)
