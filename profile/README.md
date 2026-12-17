<div align="center">

**简体中文** | [繁體中文 (香港)](https://github.com/getcairnos/.github/blob/main/profile/README.zh-HK.md) | [English](https://github.com/getcairnos/.github/blob/main/profile/README.en.md)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg">
  <img alt="成蹊 CairnOS" src="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# 成蹊 AI 路由器 — 用 AI 不白烧钱，网络抖了也不断

</div>

---

> 一句话说清：家里和办公室的 AI 请求都先过成蹊。同一个问题不重复扣费，长对话自动用上缓存，花到你定的额度就先停；网络抖一下、插件崩一下，也不会让你多付一次钱、断一次网。

**为 AI 指路的路由系统。** 桃李不言，下自成蹊。路由器的本分是把路选对、把网守稳——不喧哗，不出事，人自然走上来。这句古语，是我们做系统的方式，也是这个名字的来历。

---

## 用 AI 最心疼的几个时刻

- 网络抖了一下，回答断在半截，工具自动重试，同一个问题被扣了两次钱；
- 长对话每一轮都把前面几万字重新发一遍，积分眼看着往下掉；
- 某个脚本或插件卡进死循环，一晚上烧掉一个月的额度，第二天才发现；
- 账单来了，说不清是哪台设备、哪个工具、哪个模型花的；
- 装个插件全家断网，改个设置把自己锁在门外。

普通路由器只管把数据送出去，不管这一次请求值不值得付钱。成蹊站在你和 AI 之间：先替你挡掉白花的钱，再保证线路不断。

## 三个记得住的理由

### 省 · 少烧、不白烧、烧之前有闸
- **不白烧**：同一个请求还在跑时又发一次，直接并进原来那次，只算一次钱；刚答完 10 秒内的重复请求直接回放，不再计费；客户端掉线后，请求在后台多等 20 秒，重连上来接着拿结果，不用重新付费。
- **少烧**：支持提示词缓存的模型，成蹊自动加缓存断点，长对话里重复的部分按厂商规则约原价一成计费；同一个会话锁定同一个模型，中途不乱换，缓存不白建；还能按场景给「长思考」设 Token 上限。
- **烧之前有闸**：可以按全局、设备、场景、账号、厂商设每日、每月额度，请求发出前先估算，预计超了就直接拦下；5 分钟、1 小时花费突增或重试风暴时告警，也可设成直接熔断；不会悄悄换到更贵的模型，也不会从免费账号溜到付费渠道；账户已经没余额时，不再白白重试。
- **看得清**：每一笔都记到设备、子密钥和模型；五重异常消费雷达帮你找出钱漏在哪：花费突增、重复请求、思考占比异常、大段提示没命中缓存、缓存只写不读。

*证据：OpenAI 与 Anthropic 双协议本地入口，统一管理云端与本地模型（Ollama / vLLM 等）；Claude Code、Cursor 一键复制接入配置；单飞去重、10 秒零成本重放、20 秒断线宽限；自动 Prompt 缓存断点与会话黏性路由；日 / 月硬预算、花费熔断、价格闸；峰谷与 Batch 精确计账。*

### 稳 · 网络抖、插件崩、设置改坏，都不停摆
- **AI 连接不断流**：长回答每 15 秒发一次心跳，客户端不会误以为超时而重试；双 WAN 主备，主线连续 3 次探测失败自动切到备线；BBR、fq_codel、CAKE 开箱降低延迟和卡顿。
- **系统怎么折腾都不崩**：每个插件独立沙箱，崩了自动熔断，不拖垮全网；配置快照加撤回修改，改坏了随时能退回；改网络有 60 秒确认期，没确认就自动还原；升级后自检不过关，自动回到上一版；连续启动异常自动进入安全模式。

*证据：OpenWrt 生态上的精简核心 + 插件独立沙箱架构、插件崩溃自动熔断、独立看门狗回滚、升级签名校验与上线自检、连续启动异常自动进入安全模式、双 WAN 主备自动切换。*

### 智 · 说人话，AI 就能配
开放标准接口与 MCP 能力，管理后台专为 AI 做了结构化识别。不必懂网络参数，用大白话讲需求，AI 直接排查与配置；每一步白盒透明、可点进去核验，改错了撤回修改。

*证据：AI 写操作输出结构化变更回执，聚光灯高亮定位到对应配置，全程可核验、可撤销。*

## 不只省钱，还能替你造功能

想要的功能不用苦等官方更新，也不用冒险装来路不明的插件。基于开放插件规范，**让 AI 直接为你开发专属功能**：独立运行不污染主系统、免刷固件热更新、随时卸载零残留。
应用市场与成蹊 AI 助手作为解耦的默认插件出厂启用，也可按需停用，保持主系统纯净。

## 名字的来历

- **成蹊**：出自《史记》"桃李不言，下自成蹊"。蹊即小径——把路选对、把网守稳，用户自然走上来。
- **Cairn / CairnOS**：登山者在岔路口堆叠的路标石堆，正是立在这条蹊上的标记；AI 天然嵌在单词正中（`C·AI·R·N` = Connected AI Routing Network，互联 AI 路由网络）。

## 谁适合用

- 用 Claude Code、Cursor 等工具写代码，积分总是不够用的开发者；
- 一个团队、一家人共用 AI 账号，想分清谁花了多少、给每人设上限的；
- 受够了插件冲突、动不动就断网的家庭与办公室网络；
- 想让 AI 真正接管配置、又要每步看得见、改得回的人。

## 三步开始

1. 光猫或宽带网线接 WAN 口，电脑接 LAN 口（支持无线的型号也可连默认 Wi-Fi：`OpenWrt` / `OpenWrt-5G`，默认密码 `12345678`）。
2. 浏览器打开管理地址，设置管理员密码与联网。
3. 首页看 100 分 AI 智能守护看板，或直接向成蹊 AI 助手说出你的需求。

完整步骤见 **[快速上手指南](https://github.com/getcairnos/router/blob/main/docs/QUICK_START.md)**；遇到问题先看 **[常见问题](https://github.com/getcairnos/router/blob/main/docs/FAQ.md)**。

## 生态与入口

- 系统与固件主仓：[`getcairnos/router`](https://github.com/getcairnos/router) · 固件下载与更新日志：[Releases](https://github.com/getcairnos/router/releases)
- 首批支持机型：LinkEase EasePi R1（ARM64，纯有线）、Cudy TR3600（无线）
- 应用市场与插件生态：[`getcairnos/apps`](https://github.com/getcairnos/apps) · 官方索引：[`registry.json`](https://github.com/getcairnos/apps/blob/main/registry.json)
- 电脑助手、浏览器插件：规划中
- Telegram 官方发布频道：[@getcairnos](https://t.me/getcairnos)，第一时间获取版本发布、更新日志和新机型适配消息
- Telegram 官方交流群：[@getcairnos_chat](https://t.me/getcairnos_chat)，使用答疑与经验交流
- Telegram 自助助手：[@cairnos_bot](https://t.me/cairnos_bot)，查看演示、支持机型和申请试用
- 问题反馈：[Issues](https://github.com/getcairnos/router/issues) · 开源合规与第三方声明：[OPEN_SOURCE_COMPLIANCE.md](https://github.com/getcairnos/router/blob/main/docs/OPEN_SOURCE_COMPLIANCE.md)
