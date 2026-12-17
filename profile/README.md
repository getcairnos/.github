<div align="center">

**简体中文** | [繁體中文 (香港)](https://github.com/getcairnos/.github/blob/main/profile/README.zh-HK.md) | [English](https://github.com/getcairnos/.github/blob/main/profile/README.en.md)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg">
  <img alt="成蹊 CairnOS" src="https://raw.githubusercontent.com/getcairnos/router/main/assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# 成蹊 AI 路由器 — 用 AI 少花钱，网络稳得住

</div>

---

> 一句话说清：家里和办公室经过成蹊的 AI 请求，同样的问题不重复扣费，长对话自动用上缓存，花到你自己设的上限就能提醒或停下来；就算网络卡一下、插件出问题，也不会让你多花冤枉钱、多断一次网。

**为 AI 指路的路由系统。** 桃李不言，下自成蹊。路由器的本分是把路选对、把网守稳——不喧哗，不出事，人自然走上来。这句古语，是我们做系统的方式，也是这个名字的来历。

---

## 用 AI 最心疼的几个时刻

- 网络卡了一下，回答断在半截，工具又自动重试，同一个问题被扣了两次钱；
- 长对话每一轮都把前面几万字重发一遍，额度眼看着往下掉；
- 某个脚本或插件陷进死循环，一晚上耗掉一个月的额度，第二天才发现；
- 账单来了，却说不清是哪台设备、哪个工具、哪个模型花的；
- 装个插件全家断网，改个设置把自己锁在门外。

普通路由器只管把数据送出去，不管这一次请求该不该花这笔钱。成蹊站在你和 AI 之间：先帮你省下不该花的钱，再尽量让网络少断。

## 三个记得住的理由

### 省 · 少花、不重复花、花之前有上限

- **不重复花**：经过成蹊的 AI 请求，同一个请求还在跑，你又发了一次，成蹊会并成一次算，只收一次钱；刚答完 10 秒内的重复提问，直接把刚才的答案再给你一遍，不再计费；中途掉线也没关系，请求在后台多等你 20 秒，重连上就能接着拿结果，不用重新付费。
- **少花**：支持提示词缓存的模型，成蹊会自动加上缓存标记，长对话里重复的部分按厂商规则，大约按原价一成计费；同一个对话锁定同一个模型，中途不乱换，缓存才不会白建；还可以按场景给「长回答」设一个字数上限。
- **花之前有上限**：可以按全局、设备、场景、成员、厂商分别设每天、每月的额度，请求发出前先估算，预计超了可以提醒，也可以设成直接拦下来；5 分钟、1 小时内花费突然涨太多，或者反复重试，会给你提醒，也可以设成直接停用；不会偷偷换成更贵的模型，余额不足时也不会一直空转重试。
- **看得明白**：每一笔都记到设备、独立凭据和模型名下；五类异常花费雷达帮你找出钱花在哪了：花费突增、重复请求、思考占比异常、大段提示没用上缓存、缓存只写不读。

*证据：OpenAI 与 Anthropic 双协议本地入口，统一管理云端与本地模型（Ollama / vLLM 等）；Claude Code、Cursor 可复制配置直接接入；单飞去重、10 秒零成本重放、20 秒断线宽限；自动 Prompt 缓存断点与会话黏性路由；日 / 月预算提醒与拦截、花费熔断、价格闸；峰谷与 Batch 精确计账。*

### 稳 · 网络卡、插件崩、设置改坏，都不掉线

- **连着 AI 不掉线**：长回答每隔 15 秒发一次「我还在」的信号，程序就不会误以为超时而重新发请求；两条宽带互为备份，主线连续 3 次没回应就自动切到备线；网络拥堵时自动择优，视频会议和游戏更少卡顿。
- **系统怎么折腾都不崩**：每个插件单独隔离运行，出问题就自动停用，不拖垮整个网络；改设置有快照，改坏了随时能退回；改网络配置有 60 秒确认期，没确认就自动还原；升级后自检没通过，自动回到上一个版本；连续启动异常会自动进入安全模式。

*证据：OpenWrt 生态上的精简核心与插件隔离架构、插件崩溃自动熔断、独立看门狗回滚、升级签名校验与上线自检、连续启动异常自动进入安全模式、双 WAN 主备自动切换、BBR / fq_codel / CAKE 拥塞控制。*

### 智 · 说人话，AI 就能配

开放标准接口与 MCP 能力，管理后台专为 AI 做了结构化识别。不必懂网络参数，用大白话讲需求，AI 直接排查与配置；每一步都看得见、点进去就能核对，改错了随时撤回。

*证据：AI 写操作输出结构化变更回执，聚光灯高亮定位到对应配置，全程可核验、可撤销。*

## AI 怎么用起来

### 团队里谁的额度不够，就从池子里分

一个团队共用 AI，最怕有人不够用、有人用不完。成蹊把额度按成员和设备分好：谁用多少、能用哪些模型，一目了然。

- 6 位码自助配对，新成员领独立凭据（子密钥），不用交换账号密码；
- 每个独立凭据可单独设额度上限与模型白名单；
- 局域网里闲置的电脑能贡献成在线算力节点，不用开放防火墙端口。

*证据：独立子密钥与 6 位码审批、额度上限与模型白名单、桌面算力共享、峰谷与 Batch 精确计账。*

### 在外也能像在办公室一样用 AI

总部、分支、家里、出差路上——通过企业异地组网，用同一套方式接入企业网络与 AI 服务。走的是企业自己的合规线路（持牌运营商专线，或企业自建加密网关），按标准协议接入，终端不用额外配置。

- 局域网内、回家后、外地出差都能用同一套方式接入；
- 多网段隔离、新设备入网审批，访客和设备各走各的路。

*证据：标准多协议接入、WireGuard / IPsec 等主流协议对接、多网段隔离、新设备入网审批。*

## 不只省钱，还能替你造功能

想要的功能不用苦等官方更新，也不用冒险装来路不明的插件。基于开放插件规范，**让 AI 直接为你开发专属功能**：独立运行不污染主系统、不用重刷系统就能更新、随时卸载不留痕迹。应用市场和成蹊 AI 助手是出厂自带的小工具，也能按需停用，让主系统保持干净。

## 名字的来历

- **成蹊**：出自《史记》「桃李不言，下自成蹊」。蹊就是小路——把路选对、把网守稳，用的人自然就来了。
- **Cairn**：登山者在岔路口堆起的路标石堆，正是立在这条小路上的标记，也是我们的英文品牌名。AI 恰好嵌在单词正中间（`C·AI·R·N` = Connected AI Routing Network，互联 AI 路由网络）。
- **CairnOS**：系统、固件与开源仓库的技术代号（如 GitHub 组织 `getcairnos`），不是单独的产品名。

## 谁适合用

- 用 Claude Code、Cursor 等工具通过自有 API 写代码，总觉得额度不够用的开发者；
- 一个团队、一家人共用 AI 账号，想分清谁花了多少、给每人设上限的；
- 受够了插件冲突、动不动就断网的家庭和办公室网络；
- 想让 AI 真正接管配置，又想每一步都看得见、改得回的人。

## 三步开始

1. 光猫或宽带网线接 WAN 口，电脑接 LAN 口（支持无线的型号也可连默认 Wi-Fi）。
2. 浏览器打开管理地址，设置管理员密码和联网。
3. 首页看一眼「100 分 AI 智能守护」看板，或直接告诉成蹊 AI 助手你的需求。

完整步骤见 **[快速上手指南](https://github.com/getcairnos/router/blob/main/docs/QUICK_START.md)**；遇到问题先看 **[常见问题](https://github.com/getcairnos/router/blob/main/docs/FAQ.md)**。

## 生态与入口

- 系统与固件主仓：[`getcairnos/router`](https://github.com/getcairnos/router) · 固件下载与更新日志：[Releases](https://github.com/getcairnos/router/releases)
- 首批支持机型：LinkEase EasePi R1（ARM64，纯有线）、Cudy TR3600（无线）
- 应用市场与插件生态：[`getcairnos/apps`](https://github.com/getcairnos/apps) · 官方索引：[`registry.json`](https://github.com/getcairnos/apps/blob/main/registry.json)
- 电脑助手、浏览器插件：即将推出
- Telegram 官方发布频道：[@getcairnos](https://t.me/getcairnos)，第一时间获取版本发布、更新日志和新机型适配消息
- Telegram 官方交流群：[@getcairnos_chat](https://t.me/getcairnos_chat)，使用答疑与经验交流
- Telegram 自助助手：[@cairnos_bot](https://t.me/cairnos_bot)，查看演示、支持机型和申请试用
- 问题反馈：[Issues](https://github.com/getcairnos/router/issues) · 开源合规与第三方声明：[OPEN_SOURCE_COMPLIANCE.md](https://github.com/getcairnos/router/blob/main/docs/OPEN_SOURCE_COMPLIANCE.md)
