<div align="center">

[简体中文](https://github.com/getcairnos/.github/blob/main/profile/README.md) | **繁體中文 (香港)** | [English](https://github.com/getcairnos/.github/blob/main/profile/README.en.md)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg">
  <img alt="成蹊 CairnOS" src="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# 成蹊 AI 路由器 — 讓 AI 接管路由，兼顧穩定與開銷

</div>

---

> 一句話說清：這是一部敢讓 AI 直接管理、怎麼折騰都不癱瘓、還能替你管住 AI 開銷的路由器。用日常語言提需求，改錯了可撤回，帳單不再失控。

**為 AI 指路的路由系統。** 桃李不言，下自成蹊。路由器的本分是選對路徑、守穩網絡——不喧嘩，不出事，用戶自然走上來。這句古語，是我們打造系統的方式，亦是這個名字的由來。

---

## 你會遇到的三個時刻

- 安裝了一個插件，全家斷網，視像會議斷線、網上課堂卡頓；
- 想讓某部裝置單獨走一條線路，翻遍後台卻看不懂滿屏網絡參數；
- AI 工具越用越順手，月底帳單卻嚇一跳，還查不出開支花在哪裡。

傳統路由器把"穩"押在每個插件都不出錯上——一處崩潰，全網癱瘓。
成蹊換了個做法：從架構上讓錯誤影響不到主幹，讓 AI 替你操作，亦替你盯緊開支。

## 三個記得住的理由

### 穩 · 怎麼折騰都不崩
核心網絡底座與上層擴充徹底隔離，裝錯插件不會拖垮全網；設定快照加撤回修改，改壞了秒級復原。配合 1 對 1 出口 IP 錨定與異常漂移秒級熔斷，寧願斷網也不亂漂。7×24 小時穩穩在線。

*證據：OpenWrt 生態上的微核心架構、雙向 `MAC ↔ IP` 反漂移鎖、5 分鐘主動見證巡檢與零洩漏見證報告、新裝置入網審批與多網段隔離。*

### 智 · 說人話，AI 就能配
開放標準介面與 MCP 能力，管理後台專為 AI 做了結構化識別。無須懂網絡參數，用日常語言講需求，AI 直接排查與設定；每一步白盒透明、可點進去核驗，改錯了撤回修改。

*證據：AI 寫入操作輸出結構化變更回執，聚光燈高亮定位到對應設定，全程可核驗、可復原。*

### 省 · 用 AI，不心痛錢
區域網絡內閒置的電腦能共享成在線算力節點；自動優化緩存命中，長對話 Token 開銷更低；多維實時精算加硬預算上限，異常消費自動告警或熔斷。長思考不斷流，重試不花兩份錢。

*證據：OpenAI 與 Anthropic 雙協議本地入口，統一管理雲端與自建模型（Ollama / LM Studio）；15 秒 SSE 事件邊界心跳、單飛去重、斷線寬限續接與短時零成本重放；峰谷與 Batch 精確記帳、五重異常消費雷達。*

## 不止省錢，還能替你造功能

想要的功能無須苦等官方更新，也不用冒險安裝來歷不明的插件。基於開放插件規範，**讓 AI 直接為你開發專屬功能**：獨立運行不污染主系統、免刷韌體熱更新、隨時卸載零殘留。
應用市集與成蹊 AI 助手作為解耦的預設插件出廠啟用，亦可按需停用，保持主系統純淨。

## 名字的由來

- **成蹊**：出自《史記》"桃李不言，下自成蹊"。蹊即小徑——選對路徑、守穩網絡，用戶自然走上來。
- **Cairn / CairnOS**：登山者在岔路口堆疊的路標石堆，正是立在這條蹊上的標記；AI 天然嵌在單詞正中（`C·AI·R·N` = Connected AI Routing Network，互聯 AI 路由網絡）。

## 誰適合用

- 受夠插件衝突、動不動就斷網的家庭與辦公室網絡；
- 想讓 AI 真正接管設定、又要每步看得見、改得回的用戶；
- 多工具接入 AI、在意 Token 開銷與預算的開發者與小團隊。

## 三步開始

1. 寬頻數據機或上級網線接 WAN 口，電腦接 LAN 口（支援無線的型號亦可連接預設 Wi-Fi：`OpenWrt` / `OpenWrt-5G`，預設密碼 `12345678`）。
2. 瀏覽器開啟管理地址，設定管理員密碼與連線。
3. 首頁檢視 100 分 AI 智能守護看板，或直接向成蹊 AI 助手說出你的需求。

完整步驟見 **[快速上手指南](https://github.com/getcairnos/router/blob/main/docs/QUICK_START.md)**；遇到問題先看 **[常見問題](https://github.com/getcairnos/router/blob/main/docs/FAQ.md)**。

## 生態與入口

- 系統與韌體主倉：[`getcairnos/router`](https://github.com/getcairnos/router/blob/main/README.zh-HK.md) · 韌體下載與更新日誌：[Releases](https://github.com/getcairnos/router/releases)
- 應用市集與插件生態：[`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.zh-HK.md) · 官方索引：[`registry.json`](https://github.com/getcairnos/apps/blob/main/registry.json)
- 電腦助手：[`getcairnos/desktop`](https://github.com/getcairnos/desktop) · 瀏覽器插件：[`getcairnos/extension`](https://github.com/getcairnos/extension)
- Telegram 官方發佈頻道：[@getcairnos](https://t.me/getcairnos)，第一時間取得版本發佈、更新日誌及新機型適配消息
- Telegram 官方交流群：[@getcairnos_chat](https://t.me/getcairnos_chat)，使用解答及經驗交流
- Telegram 自助助手：[@cairnos_bot](https://t.me/cairnos_bot)，查看示範、支援機型及申請試用
- 問題回饋：[Issues](https://github.com/getcairnos/router/issues) · 開源合規與第三方聲明：[OPEN_SOURCE_COMPLIANCE.md](https://github.com/getcairnos/router/blob/main/docs/OPEN_SOURCE_COMPLIANCE.md)
